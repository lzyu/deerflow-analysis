```markdown
  - 本次会话记忆：保存这条 thread 里的上下文、消息、工具结果、状态
  - 用户级 memory：把跨会话可复用的用户画像/事实/偏好提炼出来，单独持久化

  最容易混淆的是：会话上下文不是 memory.json，而是 thread state + checkpointer。

  1. 本次会话的记忆：靠 thread state 和 checkpointer

  这层的核心不是 MemoryMiddleware，而是 LangGraph 的线程状态持久化。

  状态结构定义在 backend/packages/harness/deerflow/agents/thread_state.py：

  - messages
  - title
  - artifacts
  - todos
  - uploaded_files
  - viewed_images
  - sandbox
  - thread_data
  - promoted

  这里面最关键的是 messages。
  当前这轮对话能“记住前文”，本质上是因为：

  1. 每次运行都带着同一个 thread_id
  2. LangGraph 的 checkpointer 会把这个 thread 的状态存下来
  3. 下一轮再用同一个 thread_id 运行时，会恢复之前的 messages 和其他状态

  在嵌入式 client 里，代码写得很直接，见 backend/packages/harness/deerflow/client.py:136 和 backend/packages/harness/
  deerflow/client.py:259：

  - 多轮对话需要 checkpointer
  - 如果没有 checkpointer，同一个 thread_id 也不会真正保留上下文
  - 有 checkpointer 时，会把它传给 agent 图运行

  所以“本次会话的记忆”其实就是：

  - 当前 thread 的 message history
  - 该 thread 的运行状态
  - 由 checkpointer 持久化并恢复

  一句话理解：
  会话记忆 = 这条线程到目前为止发生过什么

  2. 本次会话里，还会注入一个隐藏的动态提醒

  这不是长期 memory，但会影响当前会话理解。

  DynamicContextMiddleware 会在当前会话里插入一条隐藏的 <system-reminder>，内容包括：

  - 当前日期
  - 当前用户的 memory 摘要（如果启用注入）

  实现见 backend/packages/harness/deerflow/agents/middlewares/dynamic_context_middleware.py。

  它的行为是：

  - 首轮对话前，在第一条用户消息前插入一条隐藏 HumanMessage
  - 里面可能包含 <memory>...</memory>
  - 也总会包含 <current_date>...</current_date>

  这个提醒会作为当前 thread 历史的一部分存在，所以它也会影响“本次会话的上下文”。

  但它本身不是 memory 的存储来源，它只是把已有 memory 注入到这轮会话里。

  3. 用户级别的 memory：靠 MemoryMiddleware + Queue + Updater

  这套机制是“从对话里提炼长期信息”。

  入口在 backend/packages/harness/deerflow/agents/middlewares/memory_middleware.py。

  它是在 agent 结束后触发的 after_agent()：

  1. 读取当前 state 里的 messages
  2. 过滤掉工具调用等噪音，只保留：
      - 用户消息
      - 最终 assistant 回复

  3. 判断是否有纠错、强化信号
  4. 捕获 user_id
  5. 把这段对话丢进 memory update queue

  这里很关键的一点是：不是每条消息都立刻写 memory，而是先入队。

  4. 为什么要有 MemoryUpdateQueue

  队列实现见 backend/packages/harness/deerflow/agents/memory/queue.py。

  它的作用：

  - 去抖（debounce）
  - 合并短时间内的多次更新
  - 后台异步处理
  - 避免每轮对话都立刻调用一次 LLM 更新 memory

  它按这三个维度做去重/合并：

  - thread_id
  - user_id
  - agent_name

  也就是说，同一个用户、同一个 agent、同一个 thread，在 debounce 窗口里会被合并成一份更新任务。

  一句话理解：
  queue 负责“攒一下再更新”，避免 memory 更新过于频繁。

  5. 真正提炼 memory 的是 MemoryUpdater

  实现见 backend/packages/harness/deerflow/agents/memory/updater.py。

  它会做这些事：

  1. 读取当前已有 memory
  2. 把“已有 memory + 新对话”喂给一个 LLM
  3. 用专门的 MEMORY_UPDATE_PROMPT 让模型输出结构化 JSON
  4. 按规则更新：
      - user.workContext
      - user.personalContext
      - user.topOfMind
      - history.recentMonths
      - history.earlierContext
      - history.longTermBackground
      - facts

  5. 删除被新信息推翻的 facts
  6. 加入新的 facts
  7. 做置信度过滤、去重、截断数量
  8. 原子写回存储

  memory 的提示词模板在 backend/packages/harness/deerflow/agents/memory/prompt.py 里，核心目标是从对话中抽取：

  - 用户背景
  - 最近关注点
  - 长期上下文
  - 事实、偏好、目标、行为模式
  - 明确纠错信息

  6. 用户级 memory 的存储位置

  默认存储实现是 FileMemoryStorage，在 backend/packages/harness/deerflow/agents/memory/storage.py。

  它支持三种范围：

  1. 全局 legacy memory
  2. 按用户 memory
  3. 按用户 + 按 agent memory

  当前优先使用的是用户隔离路径：

  - 用户全局 memory：
    {base_dir}/users/{user_id}/memory.json

  - 用户某个 agent 的 memory：
    {base_dir}/users/{user_id}/agents/{agent_name}/memory.json

  对应逻辑在 backend/packages/harness/deerflow/agents/memory/storage.py:77。

  所以你可以把它理解成：

  - 同一个用户的通用画像：存在用户级 memory.json
  - 同一个用户面对某个 custom agent 的专属画像：存在该 agent 自己的 memory.json

  7. 用户级 memory 的数据结构

  默认结构由 create_empty_memory() 定义，见 backend/packages/harness/deerflow/agents/memory/storage.py:17：

  - user.workContext
  - user.personalContext
  - user.topOfMind
  - history.recentMonths
  - history.earlierContext
  - history.longTermBackground
  - facts

  其中 facts 是最离散、最可检索的一层，通常包含：

  - content
  - category
  - confidence
  - createdAt
  - source

  8. 用户级 memory 是怎么在后续对话里被用上的

  不是直接把整个 memory.json 丢给模型，而是先格式化、裁剪，再注入。

  调用链是：

  - DynamicContextMiddleware
  - _get_memory_context()
  - get_memory_data(...)
  - format_memory_for_injection(...)

  代码分别在：

  - backend/packages/harness/deerflow/agents/middlewares/dynamic_context_middleware.py:96
  - backend/packages/harness/deerflow/agents/lead_agent/prompt.py:562
  - backend/packages/harness/deerflow/agents/memory/prompt.py:201

  流程是：

  1. 读取当前 user_id 的 memory
  2. 如果当前是 custom agent，再带上 agent_name
  3. 格式化成 <memory>...</memory>
  4. 控制 token 上限
  5. 作为隐藏的 <system-reminder> 注入到本轮会话前面

  所以用户级 memory 对当前会话的作用方式是：

  - 不直接替代 thread history
  - 而是作为额外背景提示注入

  9. 两者的关系

  你可以这样区分：

  本次会话记忆

  - 作用域：当前 thread
  - 内容：完整消息历史、工具结果、上传文件、产物、标题、todo 等
  - 存储：checkpointer
  - 目的：让这次对话能连贯进行

  用户级 memory

  - 作用域：跨 thread、跨会话、可按 agent 细分
  - 内容：画像、背景、长期事实、偏好、纠错经验
  - 存储：memory.json
  - 目的：让未来对话更懂这个用户

  一句话总结

  - 当前会话怎么“记住刚才聊过什么”：靠 thread_id + checkpointer + messages
  - 系统怎么“记住这个用户长期是什么样的人”：靠 MemoryMiddleware → Queue → MemoryUpdater → user memory.json
  - 长期 memory 怎么重新影响当前会话：靠 DynamicContextMiddleware 把 <memory> 注入到会话前文

  如果你要，我下一步可以继续把这两条链路各画成一张时序图：

  1. “一轮对话结束后，用户 memory 如何被更新”
  2. “下一轮开始时，memory 如何重新注入 prompt”
```





```markdown
先给你两张简化时序图，分别对应：

  1. 一轮对话结束后，用户 memory 怎么更新
  2. 下一轮开始前，memory 怎么重新注入给模型

  1. 对话结束后，用户 memory 更新链路

  用户发消息
    ↓
  Agent 执行
    ↓
  本轮完成，state 中已有 messages
    ↓
  MemoryMiddleware.after_agent()
    ↓
  过滤消息，只保留：
  - user 消息
  - 最终 AI 回复
    ↓
  检测：
  - correction
  - reinforcement
    ↓
  捕获 user_id / thread_id / agent_name
    ↓
  加入 MemoryUpdateQueue
    ↓
  等待 debounce 时间
    ↓
  后台线程触发 MemoryUpdater.update_memory()
    ↓
  读取当前 memory.json
    ↓
  构造：
  - current_memory
  - new_conversation
  - MEMORY_UPDATE_PROMPT
    ↓
  调用 LLM 生成结构化更新 JSON
    ↓
  合并更新：
  - user.*
  - history.*
  - facts
  - factsToRemove
    ↓
  去重 / 置信度过滤 / fact 上限裁剪
    ↓
  FileMemoryStorage.save()
    ↓
  原子写回用户级 memory.json

  对应关键代码：

  - 入队入口：backend/packages/harness/deerflow/agents/middlewares/memory_middleware.py
  - 队列处理：backend/packages/harness/deerflow/agents/memory/queue.py
  - 更新逻辑：backend/packages/harness/deerflow/agents/memory/updater.py
  - 持久化：backend/packages/harness/deerflow/agents/memory/storage.py

  这里最关键的设计点

  - memory 更新是异步、延迟、批量的，不阻塞主对话
  - 更新目标按 (thread_id, user_id, agent_name) 去抖合并
  - 真正更新 memory 的不是规则代码，而是一个专门的 LLM memory updater
  - 最后落盘是原子写，避免写坏 memory.json

  2. 下一轮开始前，memory 注入链路

  用户发起下一轮消息
    ↓
  Agent 开始执行前
    ↓
  DynamicContextMiddleware.before_agent()
    ↓
  检查当前会话里是否已经注入过 dynamic reminder
    ↓
  如果是首轮：
    构造 full reminder
  如果跨天：
    构造 date-only reminder
    ↓
  调用 _get_memory_context(agent_name, app_config)
    ↓
  get_memory_data(agent_name, user_id)
    ↓
  从对应 memory.json 读取用户级 memory
    ↓
  format_memory_for_injection(...)
    ↓
  裁剪成适合 prompt 注入的摘要文本
    ↓
  包成：
  <memory>...</memory>
  <current_date>...</current_date>
    ↓
  作为隐藏的 HumanMessage
  插入到当前会话消息前部
    ↓
  模型看到：
  - 当前 thread 历史
  - 注入的用户 memory 摘要
  - 当前日期
    ↓
  开始本轮推理与回复

  对应关键代码：

  - 注入入口：backend/packages/harness/deerflow/agents/middlewares/dynamic_context_middleware.py
  - 读取 memory：backend/packages/harness/deerflow/agents/lead_agent/prompt.py:562
  - memory 格式化：backend/packages/harness/deerflow/agents/memory/prompt.py:201

  这里最关键的设计点

  - memory 不直接写进静态 SYSTEM_PROMPT_TEMPLATE
  - 而是通过 DynamicContextMiddleware 作为隐藏消息动态注入
  - 这样能保持系统 prompt 静态化，提高 prefix cache 命中
  - memory 注入是“摘要背景”，不是完整历史替代品

  你可以把整个系统理解成两层记忆协作

  Layer 1: Thread Memory
  - 来自 checkpointer
  - 保存本条 thread 的完整 messages / state
  - 解决“这次对话前面说了什么”

  Layer 2: User Memory
  - 来自 memory.json
  - 保存跨会话的长期画像和事实
  - 解决“这个用户长期是谁、偏好什么、最近在做什么”

  组合到一轮推理时就是：

  本轮输入 = 当前用户新消息
         + thread 历史消息
         + 注入的用户级 memory 摘要
         + 当前日期等动态上下文

  如果你愿意，我下一步可以继续深入两件事里的一个：

  1. 把 memory.json 的字段逐个解释清楚，告诉你每个字段在未来对话里怎么发挥作用
  2. 结合“新开发一个 agent”的场景，讲清楚什么时候应该用全局 memory，什么时候应该用 agent 级 memory
```



```markdown
• 更值得继续的是第 2 个：什么时候用全局 memory，什么时候用 agent 级 memory。这直接关系到你后面开发新 agent 的边界设计。

  先给结论

  - 全局 memory：适合记录“这个用户是谁”的长期信息
  - agent 级 memory：适合记录“这个用户和某个特定 agent 之间沉淀出来的专属上下文”

  也就是：

  - 全局 memory 解决“跨所有 agent 都成立的用户画像”
  - agent 级 memory 解决“只对这个 agent 有意义的经验和偏好”

  1. 什么时候应该用全局 memory

  适合放这类内容：

  - 用户职业、角色、团队背景
  - 常用语言
  - 长期技术栈
  - 长期偏好
  - 稳定的沟通习惯
  - 长期目标
  - 持续有效的纠错事实

  例如：

  - 用户主要用 Go / Python
  - 用户偏好中文沟通
  - 用户是后端工程师
  - 用户不喜欢过度解释
  - 用户习惯先看方案再改代码

  这些信息不应该绑定到某一个 agent，因为无论你切到“代码 agent”、“研究 agent”还是“运维 agent”，它们都成立。

  默认路径大致是：

  - {base_dir}/users/{user_id}/memory.json

  2. 什么时候应该用 agent 级 memory

  适合放这类内容：

  - 某个 agent 特有的工作上下文
  - 某个 agent 专属术语解释
  - 某个 agent 领域内的长期任务背景
  - 只对该 agent 有价值的偏好
  - 某个 agent 应避免重复犯的专属错误

  例如你做一个“投研 agent”：

  - 用户关注哪些行业
  - 常看的指标口径
  - 喜欢的报告格式
  - 对估值口径的固定要求

  这些信息不一定适合让“代码 agent”知道，因为那会污染不相关场景。

  默认路径大致是：

  - {base_dir}/users/{user_id}/agents/{agent_name}/memory.json

  3. 设计判断标准

  最简单的判断方法是问一句：

  “如果用户明天切到另一个 agent，这条记忆还应该继续生效吗？”

  - 如果答案是“应该”，放全局 memory
  - 如果答案是“不一定，只对这个 agent 有意义”，放 agent 级 memory

  4. 开发新 agent 时怎么选

  如果你要新做一个 agent，建议这样定边界：

  放全局 memory 的

  - 用户身份信息
  - 通用沟通偏好
  - 通用技术背景
  - 通用工作方式偏好

  放 agent 级 memory 的

  - 这个 agent 的任务上下文
  - 这个 agent 的领域偏好
  - 这个 agent 的输出格式习惯
  - 这个 agent 的专属纠错经验

  5. 一个常见错误

  最容易犯的错是：把项目级、任务级、临时上下文全塞进全局 memory。

  这样会导致：

  - memory 污染
  - 不相关 agent 被误导
  - 长期画像越来越噪声化
  - prompt 注入价值下降

  比如这些通常不该进全局 memory：

  - 这次上传了哪个文件
  - 这次正在修哪个 bug
  - 这次临时要输出什么格式
  - 这次会话里的短期实验步骤

  这些更应该留在：

  - thread history
  - uploaded files
  - workspace
  - 当前会话状态

  而不是长期 memory。

  6. 对你开发新 agent 的建议

  如果你现在要做一个新 agent，最稳妥的策略是：

  1. 先默认复用全局 memory
  2. 只有当这个 agent 的领域明显独立时，再启用 agent 级 memory
  3. 不要一开始就把所有东西拆成 agent 私有 memory
  4. 先观察哪些记忆是跨 agent 共享的，哪些会互相污染

  一个实际判断例子

  - “代码助手”和“代码审查助手”
    很可能共享大量全局 memory，就没必要强拆

  - “投研助手”和“代码助手”
    很可能应该把投研偏好放到 agent 级 memory，避免污染代码场景
```




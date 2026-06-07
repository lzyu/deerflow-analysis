```markdown
我先把当前沙箱的实现边界和 skill 的调用方式分开讲清楚：沙箱解决的是“文件/命令执行隔离”，skill 解决的是“工作流指导”。如
  果要接外部接口，通常不该先往沙箱里塞。

• 当前系统里的沙箱，核心不是“一个能调用任何外部能力的插件层”，而是给 agent 提供受控的文件系统和命令执行环境。实现入口主
  要在：

  - backend/packages/harness/deerflow/sandbox/sandbox.py
  - backend/packages/harness/deerflow/sandbox/sandbox_provider.py
  - backend/packages/harness/deerflow/sandbox/tools.py
  - backend/packages/harness/deerflow/sandbox/middleware.py
  - 以及 prompt/文档中的说明 backend/CLAUDE_zh.md

  1. 沙箱系统是如何实现的

  可以分成 4 层看。

  第一层：抽象接口

  系统先定义了一个统一的 Sandbox 抽象，能力大致就是：

  - execute_command
  - read_file
  - write_file
  - list_dir

  也就是说，agent 不直接关心“这是本地目录还是 Docker 容器”，只认一套统一接口。

  第二层：Provider 模式

  真正的运行环境由 SandboxProvider 提供。当前主要有两种实现：

  - LocalSandboxProvider
  - AioSandboxProvider

  它们的差别是：

  - LocalSandboxProvider
    本质上是宿主机文件系统映射，适合本地开发

  - AioSandboxProvider
    本质上是更强隔离的容器/Docker 沙箱，适合真正隔离执行

  从 prompt 和文档可以确认，当前 agent 的工具层始终使用统一虚拟路径约定，底层 provider 负责把这些路径解析到实际位置。

  第三层：虚拟路径系统

  这是当前实现最关键的一层。

  agent 看到的是固定路径：

  - /mnt/user-data/workspace
  - /mnt/user-data/uploads
  - /mnt/user-data/outputs
  - /mnt/skills
  - /mnt/acp-workspace

  但这些不是写死的真实磁盘路径。实际会映射到线程专属目录，例如：

  - backend/.deer-flow/users/{user_id}/threads/{thread_id}/user-data/...

  这样做的效果是：

  - 每个 thread 有独立工作区
  - 上传文件、输出文件、临时文件天然隔离
  - agent 的工具调用不需要知道宿主机真实路径

  路径转换主要就在 backend/packages/harness/deerflow/sandbox/tools.py 这一层完成。

  第四层：沙箱工具暴露给 agent

  当前 agent 实际通过以下沙箱工具与环境交互：

  - bash
  - ls
  - glob
  - grep
  - read_file
  - write_file
  - str_replace

  这些工具不是直接暴露操作系统，而是经过框架包装后的受控工具。
  例如：

  - read_file 会校验路径
  - write_file 只允许在受控区域写
  - present_files 只能展示 outputs 里的文件
  - bash 在本地沙箱下可能被禁用

  所以沙箱的真实职责是：

  - 隔离工作目录
  - 管控文件读写范围
  - 控制命令执行面
  - 统一 agent 的文件/命令交互模型

  一句话总结实现思路

  当前沙箱系统 = Provider 抽象 + 线程级目录隔离 + 虚拟路径映射 + 受控工具层

  ———

  2. 如果 skill 需要调用外部系统接口，是不是需要在沙箱中实现？

  通常不是。

  这是最重要的结论。

  skill 在当前系统里本质上是：

  - 一份 SKILL.md
  - 给模型的工作流说明
  - 可能附带一些参考资源

  它不是执行时能力本身。
  skill 只能“指导模型怎么做”，不能凭空赋予模型“访问外部系统”的能力。

  所以如果 skill 里要调用外部系统接口，分两种情况。

  情况 A：只是提示模型用已有工具调用外部接口

  如果系统里已经有可用能力，比如：

  - web_fetch
  - web_search
  - bash + curl
  - MCP tool
  - ACP tool
  - 某个自定义 API tool

  那 skill 只需要写清楚：

  - 何时调用
  - 用哪个工具
  - 参数格式
  - 结果如何解释

  这时不需要改沙箱。

  情况 B：系统里根本没有这个外部接口能力

  比如你要访问：

  - 内部 CRM API
  - 订单系统 API
  - 认证后的企业服务
  - 私有数据库网关
  - 某个带签名的业务接口

  这时通常应该做的是：

  新增 tool，而不是改沙箱。

  更合理的做法是：

  1. 实现一个专门的 tool
  2. 在 tool 里封装鉴权、重试、错误处理、参数校验
  3. 在 config.yaml / tool_groups 中注册
  4. 再由 skill 指导模型如何正确使用这个 tool

  这是当前架构下最干净的方式。

  为什么不建议直接做进沙箱

  因为沙箱的职责不是业务接口集成。
  如果你把“外部系统 API 接入”做进沙箱，通常会带来这些问题：

  - 业务能力和执行隔离层耦合
  - 鉴权逻辑混进文件/命令环境层
  - 技能无法复用到非沙箱调用路径
  - 未来难以做审计、参数校验、权限收敛
  - 模型可能只能通过 bash/curl 间接访问，稳定性和安全性都差

  什么时候才需要在沙箱层处理

  只有当这个外部系统调用本质上依赖沙箱环境时，才需要碰沙箱。比如：

  - 必须在容器内访问某个挂载的 Unix socket
  - 必须通过沙箱内特定网络出口
  - 必须依赖容器里的本地二进制或证书文件
  - 必须访问某个只在沙箱中存在的路径或 sidecar 服务

  这类属于“运行环境问题”，才是沙箱范畴。

  否则，大多数“调用外部接口”的需求都应该落在：

  - 自定义 tool
  - MCP server
  - ACP agent
  - 或已有 community tool

  而不是沙箱。

  对你这个问题的直接建议

  如果你现在的目标是：

  “某个 skill 需要调用企业内部 API”

  推荐顺序是：

  1. 先实现一个专门的 API tool
  2. 把鉴权、endpoint、错误处理封装进去
  3. 再让 skill 教模型怎么用它

  不推荐先做：

  - 在 skill 里让模型用 bash + curl 硬调
  - 或者为了这个接口去改沙箱核心

  一个实用判断标准

  问一句：

  “这项能力是业务能力，还是执行环境能力？”

  - 如果是业务能力：做成 tool
  - 如果是执行环境能力：考虑沙箱/provider/mount/network 层

  如果你愿意，我下一步可以直接按当前仓库结构，给你设计一个“调用外部接口的最小自定义 tool”方案，包括放在哪、怎么注册、怎
  么让某个 skill 使用它。
```



```markdown
 现在的 skill 约束，本质上还是 prompt 约束，不是执行约束。

  所以会出现：

  1. agent 创建时，tool 已经绑定好了
  2. skill 只是通过 prompt 告诉模型“先读 skill，再按 skill 做”
  3. 但模型有时会跳过这一步，直接调用 tool

  这不是 bug，而是当前设计的自然结果。

  为什么会这样

  当前系统里这两件事是分开的：

  - tool 绑定：在 agent 创建时一次性完成，见 backend/packages/harness/deerflow/tools/tools.py
  - skill 加载：只是把 skill 信息写进 prompt，并建议模型先 read_file，见 backend/packages/harness/deerflow/agents/
    lead_agent/prompt.py:598

  也就是说，当前系统没有建立下面这个强约束：

  > “只有先读过某个 skill，某个 tool 才允许调用”

  目前只有“建议先读”的提示，没有“没读就不准调”的运行时机制。

  所以你遇到的问题，本质上是：

  skill 是软引导，tool 是硬可用。硬可用优先级天然更高。

  ———

  当前系统里，哪些机制能部分帮助，但不能彻底解决

  allowed_tools

  - 它能限制“某个 skill 允许使用哪些 tool”
  - 但不能限制“必须先读 skill 才能用 tool”

  所以它解决的是“权限边界”，不是“执行顺序”。

  tool_search / deferred tools

  - 它能让某些工具不在一开始直接绑定，而是先通过 tool_search 暴露
  - 但它当前也不是“读了 skill 才解锁 tool”，而是“查到了 tool schema 才绑定”
  - 所以它更接近“按需发现工具”，也不是你要的“按 skill 顺序执行”

  ———

  如果你要解决这个问题，正确方向不是再加强 prompt，而是加执行约束。

  我建议分三档方案看。

  ## 方案 1：最轻量，改 prompt，但不可靠

  你可以把 skill 写得更强：

  - 明确写“调用 xx_tool 之前，必须先读取本 skill”
  - 明确写“如果没有先读 skill，不要调用该 tool”
  - 在 tool 描述里再重复一遍这个前置条件

  这会改善，但不能保证。
  因为模型仍然可能跳过。

  所以这个方案只适合低风险场景。

  ———

  ## 方案 2：在 tool 里做前置校验，实用且稳

  这是我最推荐的第一步。

  做法是：

  - 让 xx_tool 在执行时检查：当前会话里是否已经“加载过/读取过”对应 skill
  - 如果没有，就直接返回错误，提示先读取 skill

  这样即使模型提前调用了 tool，也不会真的执行外部动作。

  ### 你需要补的能力

  你需要在运行时保存一个状态，例如：

  - 哪些 skill 已经被读取过
  - 或者某个特定 skill 是否已激活

  这个状态可以放在：

  - ThreadState
  - 或 middleware 管理的会话状态里

  ### 实现思路

  1. 拦截 read_file("/mnt/skills/.../SKILL.md")
  2. 一旦读到某个 skill 的主文件，就在 state 里标记：
      - loaded_skills = ["crm-query-skill"]

  3. xx_tool 执行前检查：
      - 如果 crm-query-skill 不在 loaded_skills，拒绝执行

  这样你就把“先读 skill”从 prompt 规则，变成了运行时规则。

  ### 这个方案的优点

  - 改动集中
  - 不需要重构整个工具装配
  - 对外部接口类 tool 非常合适
  - 即使模型不听 prompt，也不会违规调用

  ### 缺点

  - tool 已经可见，只是“能看见但不能乱用”
  - 用户体验上，第一次乱调会收到一次拒绝反馈

  但比纯 prompt 稳很多。

  ———

  ## 方案 3：最彻底，做“技能驱动的工具解锁”

  这是最符合你目标的架构，但改动会更大。

  目标是：

  > 某个 tool 默认不绑定
  > 只有当 agent 先加载了某个 skill，系统才把这个 tool 暴露出来

  这就不是“先调用再拒绝”，而是真正的先 skill，后 tool。

  ### 两种实现路径

  路径 A：skill 激活后动态 promotion tool

  类似当前 deferred tool 机制，但 promotion 条件不是 tool_search，而是：

  - 读到了某个 skill
  - skill 激活成功
  - 再把该 skill 对应 tool 加入可用集合

  这需要你改当前工具绑定/过滤机制。

  路径 B：把 skill 入口本身做成 tool

  例如不让模型直接看到 crm_query_tool，而只看到：

  - load_crm_skill
  - 或 start_crm_workflow

  调用后：

  1. 系统记录 skill 已加载
  2. 再开放后续真实工具

  这个更像状态机。

  ### 优点

  - 顺序最强
  - 模型无法跳过
  - 非常适合高风险外部系统接入

  ### 缺点

  - 架构改动最大
  - 需要引入“工具解锁状态”
  - 可能要改 prompt、middleware、tool 绑定逻辑

  ———

  ## 我对你这个场景的建议

  如果你的场景是：

  - skill 里定义了固定步骤
  - 某个 tool 会调用外部系统
  - 不希望模型跳过前置步骤直接碰接口

  那我建议你不要只靠 skill，而要加一层运行时约束。

  最务实的实施顺序是：

  1. 先做方案 2
     给这个外部接口 tool 加“skill 已加载”的校验

  2. 如果后面这类场景越来越多，
     再升级到方案 3
     做成“skill 驱动的 tool 解锁”

  ———

  ## 你这个问题背后的本质

  你真正需要的不是“skill 文档”，而是workflow enforcement。

  当前 skill 系统偏向：

  - 指导模型
  - 提供最佳实践
  - 引导按步骤思考

  但你现在的需求已经更接近：

  - 受控流程
  - 工具前置条件
  - 状态机式执行

  这时只靠 prompt 已经不够了。

  ———

  ## 结论

  是的，当前架构下会出现你说的问题，因为：

  - tool 是创建 agent 时就绑定的
  - skill 只是 prompt 提示，不是执行门禁
  - 所以模型可能在读 skill 之前就先调 tool

  如果你想真正解决，最合适的是：

  - 短期：在 tool 执行时检查 skill 是否已加载
  - 长期：把这类 tool 改成“skill 激活后再解锁”的延迟暴露模式

  如果你愿意，我下一步可以直接帮你设计一版最小实现：

  - 在当前仓库里哪里加 loaded_skills 状态
  - 怎么拦截 read_file 判定 skill 已加载
  - 怎么让某个外部接口 tool 强制依赖这个状态
```



```markdown
 支持，而且是 LangChain 1.0 / create_agent 的原生能力范围内。但要区分两种强度：

  1. 动态过滤已注册工具
  2. 运行时注册新工具

  对你这个“先激活 skill，再解锁 tool”的需求，最合适的是第 1 种；如果你想把工具彻底从初始列表里拿掉，再在运行中加回来，可
  以用第 2 种。

  依据官方文档：

  - LangChain create_agent 支持 Dynamic tools，包括：
      - “Filtering pre-registered tools”
      - “Runtime tool registration”
        文档页：Agents - Dynamic tools (https://docs.langchain.com/oss/python/langchain/agents)

  - 工具和中间件都可以访问 runtime context / state，并且工具可以通过 Command(update=...) 更新状态
    文档页：Runtime (https://docs.langchain.com/oss/python/langchain/runtime)、Tools
    (https://docs.langchain.com/oss/python/langchain/tools)、Custom middleware
    (https://docs.langchain.com/oss/python/langchain/middleware/custom)

  结论先说

  你要的“长期方案：skill 激活后再解锁 tool”，LangChain 现在是支持实现的。
  而且不需要改 create_agent 底层，只需要用：

  - AgentState
  - wrap_model_call
  - 必要时 wrap_tool_call
  - tool 返回 Command(update=...)

  ———

  ## 你这个需求应该怎么映射到 LangChain

  你的目标其实是：

  - 初始状态下，xx_tool 对模型不可见
  - 先加载/激活某个 skill
  - skill 激活后，把 xx_tool 暴露给模型
  - 之后模型才能调用它

  这正好对应 LangChain 文档里的两种模式。

  ### 方案 A：预注册工具，运行时过滤

  适合：

  - 所有可能的工具你在创建 agent 时都知道
  - 只是想按会话状态决定“当前是否暴露”

  实现方式：

  - 在 agent state 里加一个字段，比如 loaded_skills
  - wrap_model_call 根据 loaded_skills 过滤 request.tools
  - 没激活 skill 时，把 xx_tool 从工具列表拿掉
  - 激活 skill 后，再把 xx_tool 放回来

  这就是官方说的 Filtering pre-registered tools。
  这个最贴合你现在的场景。

  ### 方案 B：运行时注册新工具

  适合：

  - 工具不是一开始就固定的
  - 或者你希望激活后才真正“注册”工具

  实现方式：

  - wrap_model_call 在满足条件时动态把工具加入 request.tools
  - wrap_tool_call 负责执行这些运行时加入的工具

  这就是官方说的 Runtime tool registration。
  如果你想做得更“硬”，这比 A 更彻底。

  ———

  ## 这比你现在 DeerFlow 的 skill 机制强在哪

  你现在 DeerFlow 的问题是：

  - skill 是 prompt 注入
  - tool 是创建 agent 时绑定
  - 所以“先读 skill 再调 tool”只是软约束

  而 LangChain 这个能力允许你把它变成硬约束：

  - 没激活 skill：工具根本不在 request.tools
  - 模型连选都选不到
  - 激活 skill 后：工具才进入该轮可见集合

  这就不再依赖模型“听话”。

  ———

  ## 一个最小设计

  你可以这么建模：

  ### 1. 在 state 里放 skill 激活状态

  例如：

  class MyState(AgentState):
      loaded_skills: list[str]

  ### 2. 让“加载 skill”的动作更新 state

  比如你不再把“读 SKILL.md”当成隐式行为，而是提供一个显式工具：

  - activate_skill(name="crm")

  它返回：

  Command(update={"loaded_skills": ["crm"]})

  LangChain 官方工具文档已经明确支持工具通过 Command(update=...) 更新 state：
  Tools (https://docs.langchain.com/oss/python/langchain/tools)

  ### 3. 在 middleware 里根据 state 过滤工具

  wrap_model_call 里做：

  - 如果 crm 不在 loaded_skills
      - 去掉 crm_query_tool

  - 如果 crm 已激活
      - 保留 crm_query_tool

  这就是官方文档里的动态工具过滤模式：
  Custom middleware / Dynamically selecting tools (https://docs.langchain.com/oss/python/langchain/middleware/custom)

  ———

  ## 对 DeerFlow 的落地建议

  如果你要把这个能力接进当前 DeerFlow，我建议不要继续沿用“读 skill 文件即视为激活”这套隐式规则，而是升级成：

  - skill 发现：仍然保留现有 skill 系统
  - skill 激活：增加显式状态
  - tool 暴露：由 middleware 按 loaded_skills 动态过滤

  这样会比“拦截 read_file("/mnt/skills/...") 判断是否加载过”更稳，原因是：

  - read_file 只是 IO 动作，不等于模型真的理解并进入该工作流
  - 显式 activate_skill 才是状态转换
  - 这更像一个可靠状态机，而不是基于副作用猜测

  ———

  ## 推荐实现顺序

  1. 先给 DeerFlow 的 ThreadState 增加 loaded_skills
  2. 增加一个显式 skill 激活动作
      - 可以是工具
      - 也可以是 middleware 识别某类行为后写 state

  3. 在 agent tool 装配前后，增加一层基于 state 的动态过滤
  4. 对高风险外部系统工具，默认不暴露
  5. 只有对应 skill 激活后才加入可见工具集合

  ———

  ## 最关键的一点

  LangChain 已经支持你想要的机制，但不是“skill 系统原生支持”，而是“middleware + state + dynamic tools 支持”。

  也就是说：

  - create_agent 可以做到
  - 你需要自己把“skill 激活”建模成 state
  - 再用动态工具过滤/注册来实现“延迟解锁”

  如果你要，我下一步可以直接给你一版贴近 DeerFlow 当前代码结构的设计草图，具体到：

  - ThreadState 加什么字段
  - activate_skill 工具长什么样
  - wrap_model_call 怎么过滤工具
  - 哪些现有 DeerFlow middleware 可以复用，哪些地方要补一层适配
```



```markdown
给你一版贴近当前 DeerFlow 结构、又尽量不大改现有系统的设计。目标是把现在的：

  - “skill 是软提示”
  - “tool 一开始全绑定”

  升级成：

  - “skill 先激活”
  - “对应 tool 再暴露”

  也就是你要的延迟解锁工具。

  ———

  目标

  以某个 skill 为例，比如 crm-query：

  1. agent 初始看不到 crm_query_tool
  2. agent 先激活 crm-query skill
  3. 激活后，后续轮次才能看到并调用 crm_query_tool
  4. 没激活时，即使模型想调，也调不到

  这个方案分两期最稳。

  - Phase 1：只做“按 state 动态过滤已注册工具”
  - Phase 2：再升级成“运行时注册工具”

  先做 Phase 1 就够解决 80% 问题。

  ———

  总体思路

  复用 DeerFlow 现有三块能力：

  - ThreadState
  - middleware 链
  - get_available_tools() + tool policy 体系

  新增一层：

  - Skill Activation State
  - Tool Unlock Policy
  - Dynamic Tool Filter Middleware

  ———

  一、状态设计

  在 backend/packages/harness/deerflow/agents/thread_state.py 里新增一个字段，比如：

  class ActivatedSkillState(TypedDict):
      names: list[str]

  然后在 ThreadState 里加：

  activated_skills: NotRequired[ActivatedSkillState | None]

  再配一个 reducer，语义和 promoted 类似：

  - None：不变
  - 新 skill 名字：合并去重
  - 可选支持 clear / replace

  建议 reducer 设计成：

  def merge_activated_skills(existing, new):
      ...

  为什么放 ThreadState

  - 它天然是会话级状态
  - 会随着 checkpointer 持久化
  - 很适合做“这个 thread 当前激活了哪些 skill”

  ———

  二、skill 激活的触发方式

  这里有两个实现路线。

  ### 路线 A：显式 activate_skill 工具

  推荐。最干净。

  新增一个 built-in tool：

  - activate_skill(name: str)

  职责：

  - 校验这个 skill 是否存在且可用
  - 更新 activated_skills
  - 返回一个 Command(update=...)

  效果：

  - agent 先显式进入某个 skill 的工作流
  - 后续轮次或后续模型调用才看到对应工具

  优点：

  - 状态转换明确
  - 不依赖“模型是否真的读懂了 SKILL.md”
  - 最符合状态机思路

  ### 路线 B：读 skill 文件即激活

  不太推荐，但改动小。

  做法：

  - 拦截 read_file("/mnt/skills/.../SKILL.md")
  - 一旦读主 skill 文件，就把该 skill 标记为 activated

  优点：

  - 兼容当前“先读 skill 文件”的提示逻辑

  缺点：

  - read_file 只是 IO，不代表真正进入工作流
  - 状态含义比较脆弱

  建议
  先做 A，必要时兼容 B 作为自动补偿。

  ———

  三、skill 与 tool 的绑定关系

  要新增一份“skill 解锁哪些工具”的映射配置。

  建议不要直接塞进现有 allowed_tools，因为语义不同：

  - allowed_tools：这个 skill 最多允许哪些工具
  - unlock_tools：激活这个 skill 后，解锁哪些工具

  建议扩展 skill frontmatter，类似：

  ---
  name: crm-query
  description: Query CRM data with the approved workflow
  allowed-tools:
    - read_file
    - ask_clarification
    - crm_query_tool
  unlock-tools:
    - crm_query_tool
  ---

  这样语义清楚：

  - 没激活 skill：crm_query_tool 不可见
  - 激活后：crm_query_tool 进入可见工具集合
  - 同时这个 skill 还能继续通过 allowed-tools 限制别的工具

  如果你不想改 SKILL.md 格式，也可以先在代码里做一份配置映射，比如：

  - skill_name -> unlocked_tool_names

  但长期看，放 frontmatter 更好。

  ———

  四、工具过滤层设计

  这是核心。

  当前 DeerFlow 工具装配大概是：

  1. get_available_tools(...)
  2. tool policy 过滤
  3. deferred tool 处理
  4. 绑定给 agent

  你要加的是运行时二次过滤。

  ### 做法

  新增一个 middleware，例如：

  - DynamicUnlockedToolsMiddleware

  位置建议放在：

  - DynamicContextMiddleware 后
  - DeferredToolFilterMiddleware 前后都可以，但建议在它前面先做本地过滤

  职责：

  - 读取 runtime.state["activated_skills"]
  - 计算当前 thread 已解锁的 tool names
  - 对本轮模型可见的 tool schema 做过滤

  ———

  五、基于 LangChain 1.0 的实现点

  这里要利用 LangChain 1.0 的 dynamic tools 能力。

  建议在 middleware 里用 wrap_model_call。

  思路是：

  1. 先拿到当前 request.tools
  2. 根据 state 过滤掉未解锁的工具
  3. 调用 handler 时，把过滤后的 tool 集传下去

  你要实现的不是“工具执行前拒绝”，而是更强的：

  - 未激活 skill 时，模型根本看不到 tool

  这正是你要的。

  ———

  六、和 DeerFlow 现有 deferred tools 的关系

  当前 DeerFlow 已经有一套：

  - DeferredToolFilterMiddleware
  - tool_search
  - promoted

  那套机制的语义是：

  - “先发现 deferred tool，再 promotion 到可见集合”

  你这次要做的机制，语义很像，只不过触发条件不同：

  - 当前 deferred tool：tool_search
  - 你要的 skill tool：skill activation

  所以长期最好的方式是：

  把两者统一成一套 promotion 模型

  例如把当前 promoted 扩展成两类来源：

  - source = tool_search
  - source = skill_activation

  但这是第二阶段的重构。
  第一阶段没必要动这么大。

  ———

  七、建议的最小实现方案

  这是我建议你先落的版本。

  ### 1. ThreadState 新增字段

  - activated_skills

  ### 2. 新增 built-in tool

  - activate_skill

  参数：

  - name
  - 可选 reason

  行为：

  - 校验 skill 存在
  - 更新 state
  - 返回成功消息

  ### 3. skill frontmatter 新增字段

  - unlock-tools

  ### 4. 新增一个 middleware

  - SkillUnlockedToolMiddleware

  职责：

  - 从 state 读取 activated_skills
  - 从 skill metadata 读取 unlock-tools
  - 构造当前 thread 的 unlocked tool names
  - 在 wrap_model_call 里过滤工具可见集合

  ### 5. 高风险业务 tool 默认不直接暴露

  例如：

  - crm_query_tool
  - erp_write_tool
  - billing_adjust_tool

  默认不在通用可见工具里
  只有 skill 激活后才会进模型的工具列表

  ———

  八、执行时序

  推荐时序如下：

  用户提出需求
    ↓
  模型识别这是 crm-query 类型任务
    ↓
  调用 activate_skill(name="crm-query")
    ↓
  state.activated_skills += ["crm-query"]
    ↓
  下一次 model call 前
  SkillUnlockedToolMiddleware 读取状态
    ↓
  将 crm_query_tool 加入当前可见工具集合
    ↓
  模型先 read_file(skill main file)
    ↓
  再按 skill 步骤执行
    ↓
  调用 crm_query_tool

  如果你想更强一点，可以要求：

  - activate_skill 成功后，先自动插入该 skill 的 SKILL.md 作为 message
  - 然后再进入下一次 tool 选择

  这样就更接近“激活 skill 后自动装载工作流说明”。

  ———

  九、失败保护

  即使做了动态过滤，我仍建议高风险 tool 再加一层执行期校验。

  也就是：

  - 模型层：看不到未解锁 tool
  - 工具层：即使 somehow 被调到，也检查 activated_skills

  这是 defense in depth。

  比如 crm_query_tool 执行前再检查：

  - crm-query 是否已激活

  没有就返回错误。

  这样即使未来别的路径绕过了模型过滤，也不会真打外部系统。

  ———

  十、对现有代码侵入最小的改造点

  建议只动这几处：

  - backend/packages/harness/deerflow/agents/thread_state.py
  - tools/builtins/ 下新增 activate_skill_tool.py
  - skills/parser.py / skills/types.py 增加 unlock_tools
  - agents/middlewares/ 新增 skill_unlocked_tool_middleware.py
  - lead_agent/agent.py 里把这个 middleware 插进链路
  - 可选在 tool_error_handling 或具体外部 tool 中补执行期校验

  ———

  十一、为什么这版设计适合 DeerFlow

  因为它符合 DeerFlow 当前结构：

  - 仍然是 create_agent 路线
  - 不需要推翻现有 skill 系统
  - 不需要立刻重做 deferred tool 系统
  - 只是在 state 和 middleware 层增加一层“解锁控制”
  - 能直接解决你说的“tool 比 skill 先执行”的问题

  ———

  十二、我建议的落地顺序

  1. 先做 activated_skills state
  2. 再做 activate_skill tool
  3. 再做 middleware 过滤可见工具
  4. 最后给高风险工具补执行期校验
  5. 等验证稳定后，再考虑和 promoted/deferred 体系统一

  ———

  如果你要，我下一步可以继续给你一版更具体的“代码级草图”，直接细到：

  - ThreadState 要加什么代码
  - activate_skill 的返回 Command 怎么写
  - middleware 的 wrap_model_call 伪代码长什么样
  - unlock-tools 怎么扩展 skill frontmatter model
```





```markdown
 下面给你一版更贴代码结构的草图，按 DeerFlow 当前实现方式来，不空谈。

  1. ThreadState 扩展

  在 backend/packages/harness/deerflow/agents/thread_state.py 增加一个会话级状态字段。

  建议定义：

  class ActivatedSkills(TypedDict):
      names: list[str]

  再加 reducer：

  def merge_activated_skills(existing: ActivatedSkills | None, new: ActivatedSkills | None) -> ActivatedSkills | None:
      if not new:
          return existing
      if existing is None:
          return {"names": list(dict.fromkeys(new["names"]))}
      return {
          "names": list(dict.fromkeys(existing["names"] + new["names"])),
      }

  挂到 ThreadState：

  class ThreadState(AgentState):
      ...
      activated_skills: Annotated[ActivatedSkills | None, merge_activated_skills]

  这样它天然具备：

  - 会话级持久化
  - checkpoint 恢复
  - 多轮累计激活 skill

  ———

  2. skill metadata 扩展

  当前 skill 元数据里建议新增一个字段：

  - unlock_tools

  目标语义：

  - allowed_tools：这个 skill 允许使用哪些工具
  - unlock_tools：这个 skill 激活后，额外解锁哪些工具

  你最终希望在 SKILL.md frontmatter 里支持：

  ---
  name: crm-query
  description: CRM query workflow
  allowed-tools:
    - read_file
    - ask_clarification
    - crm_query
  unlock-tools:
    - crm_query
  ---

  代码层要改的通常是：

  - skills/types.py
  - skills/parser.py
  - skills/validation.py

  最小数据结构可以是：

  class Skill(TypedDict or dataclass/...):
      ...
      allowed_tools: list[str] | None
      unlock_tools: list[str] | None

  ———

  3. 新增 activate_skill 工具

  新增文件建议放：

  - backend/packages/harness/deerflow/tools/builtins/activate_skill_tool.py

  最小接口：

  @tool("activate_skill", parse_docstring=True)
  def activate_skill_tool(
      name: str,
      tool_call_id: Annotated[str, InjectedToolCallId],
  ) -> Command:
      ...

  建议行为：

  1. 校验 skill 是否存在
  2. 校验 skill 是否 enabled
  3. 更新 activated_skills
  4. 返回一条 ToolMessage

  伪代码：

  from langchain.tools import InjectedToolCallId, tool
  from langchain_core.messages import ToolMessage
  from langgraph.types import Command

  from deerflow.skills.storage import get_or_new_skill_storage

  @tool("activate_skill", parse_docstring=True)
  def activate_skill_tool(
      name: str,
      tool_call_id: Annotated[str, InjectedToolCallId],
  ) -> Command:
      skills = get_or_new_skill_storage().load_skills(enabled_only=True)
      skill = next((s for s in skills if s.name == name), None)

      if skill is None:
          return Command(
              update={
                  "messages": [ToolMessage(f"Skill not found or not enabled: {name}", tool_call_id=tool_call_id)]
              }
          )

      return Command(
          update={
              "activated_skills": {"names": [name]},
              "messages": [ToolMessage(f"Activated skill: {name}", tool_call_id=tool_call_id)],
          }
      )

  如果你想更强一点，可以把 skill 主文件路径一并返回到消息里，提示模型下一步立刻 read_file(...)。

  ———

  4. built-in tools 注册

  在 backend/packages/harness/deerflow/tools/builtins/__init__.py 导出：

  from .activate_skill_tool import activate_skill_tool

  再在 backend/packages/harness/deerflow/tools/tools.py 的 BUILTIN_TOOLS 里加入：

  BUILTIN_TOOLS = [
      present_file_tool,
      ask_clarification_tool,
      activate_skill_tool,
  ]

  这样所有 agent 默认都能先激活 skill。

  ———

  5. 动态过滤 middleware

  新增 middleware：

  - backend/packages/harness/deerflow/agents/middlewares/skill_unlocked_tool_middleware.py

  这个 middleware 的目标不是拦截工具执行，而是在模型调用前改写可见工具列表。

  你要用的是 LangChain 1.0 的 wrap_model_call 思路。伪代码如下：

  from langchain.agents.middleware import AgentMiddleware

  class SkillUnlockedToolMiddleware(AgentMiddleware):
      def _compute_unlocked_tool_names(self, state, runtime) -> set[str]:
          activated = (state.get("activated_skills") or {}).get("names", [])
          if not activated:
              return set()

          storage = get_or_new_skill_storage(app_config=runtime.context.get("app_config"))
          skills = storage.load_skills(enabled_only=True)

          unlocked = set()
          for skill in skills:
              if skill.name in activated:
                  for tool_name in (skill.unlock_tools or []):
                      unlocked.add(tool_name)
          return unlocked

      def wrap_model_call(self, request, handler):
          state = request.state
          runtime = request.runtime

          unlocked = self._compute_unlocked_tool_names(state, runtime)

          filtered_tools = []
          for tool in request.tools:
              required_skill = getattr(tool, "_required_skill_activation", None)
              if required_skill is None:
                  filtered_tools.append(tool)
                  continue
              if tool.name in unlocked:
                  filtered_tools.append(tool)

          request.tools = filtered_tools
          return handler(request)

  这里最关键的是这句设计：

  - 哪些工具需要 skill 激活，不靠名字硬编码判断
  - 而是给 tool 打一个元数据标记

  ———

  6. 给特定 tool 打“需 skill 激活”标记

  比如你有 crm_query_tool，不要直接靠名字表硬编码，可以在构建 tool 时挂属性：

  crm_query_tool._required_skill_activation = "crm-query"

  或者更通用一点：

  crm_query_tool._skill_unlock_only = True
  crm_query_tool._required_skill_activation = "crm-query"

  这样 middleware 能识别：

  - 普通工具：始终可见
  - 受控工具：只有 skill 激活后才可见

  如果一个工具可被多个 skill 解锁，也可以换成：

  crm_query_tool._required_skill_activations = {"crm-query", "sales-ops"}

  ———

  7. middleware 插入位置

  在 backend/packages/harness/deerflow/agents/lead_agent/agent.py 的 _build_middlewares() 里插入。

  建议位置：

  - 在 DynamicContextMiddleware 后
  - 在真正模型调用前生效
  - 在 ClarificationMiddleware 前

  如果 DeerFlow 当前中间件链是按 before/after/tool 包装分层，优先保证它能包住 model call 即可。

  简化建议：

  - 放在 ViewImageMiddleware 之后
  - 放在 DeferredToolFilterMiddleware 之前

  原因：

  - 先做 skill 解锁过滤
  - 再做 deferred tool 的 schema 暴露处理

  ———

  8. 执行期防线：工具自身再校验一次

  即使有 middleware 过滤，也建议高风险工具再做一次运行时校验。

  比如在 crm_query_tool 内：

  def crm_query_tool(runtime: Runtime, ...):
      state = runtime.state or {}
      activated = set(((state.get("activated_skills") or {}).get("names") or []))
      if "crm-query" not in activated:
          return "Tool crm_query is locked. Activate skill 'crm-query' first."

  这样是防御性设计：

  - 模型层看不到，优先避免误调
  - 万一未来某条路径绕过过滤，工具层也不会真的打外部系统

  ———

  9. 最小 prompt 配合

  当前 skill prompt 里原先是：

  - 匹配 skill 时，先 read_file(SKILL.md)

  现在建议升级成：

  1. 先 activate_skill("crm-query")
  2. 再 read_file("/mnt/skills/.../SKILL.md")
  3. 然后按 skill 执行

  也就是把 backend/packages/harness/deerflow/agents/lead_agent/prompt.py 里的 skill loading 规则改成更明确的两步式：

  - 激活 skill
  - 读取 skill 主文件

  否则模型仍可能只读文件，不显式进入状态机。

  ———

  10. 一轮真实执行会长这样

  用户：帮我查 CRM 里的高价值客户

  模型看到：
  - activate_skill
  - read_file
  - 普通工具
  - 看不到 crm_query

  第一步：
  activate_skill(name="crm-query")

  状态变成：
  activated_skills = ["crm-query"]

  下一次模型调用前：
  SkillUnlockedToolMiddleware 重新过滤工具
  crm_query 开始可见

  第二步：
  read_file("/mnt/skills/custom/crm-query/SKILL.md")

  第三步：
  按 skill 步骤做前置校验 / 参数收集 / 澄清

  第四步：
  调用 crm_query(...)

  这就把“先 skill，后 tool”变成硬约束了。

  ———

  11. Phase 2：和 deferred tool 统一

  等第一版稳定后，可以把这套 activated_skills 升级成类似 promoted 的统一 promotion 机制。

  例如统一存：

  class ToolPromotion(TypedDict):
      source: str   # "tool_search" | "skill_activation"
      names: list[str]

  这样未来：

  - deferred MCP tools
  - skill unlock tools

  都能走同一套“先 promotion，再可见”的流程。

  但这一步不是现在必须做的。

  ———

  12. 我建议你先做的最小闭环

  最小可工作的版本只需要这 5 件事：

  1. ThreadState 增加 activated_skills
  2. skill metadata 增加 unlock_tools
  3. 增加 activate_skill built-in tool
  4. 增加 SkillUnlockedToolMiddleware
  5. 高风险外部工具增加执行期校验

  做到这里，就已经能解决你现在的核心问题。

  如果你要，我下一步可以继续给你一版更具体的“改动清单”，按文件列出：

  - 每个文件要加什么
  - 哪些地方要补测试
  - 建议先写哪几个测试用例
```








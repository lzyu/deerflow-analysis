```markdown
按当前系统，tools 要分两层看，不然会混淆：

  1. 代码里硬编码内置的 built-in tools
  2. 项目默认 config.yaml 启动后通常就会加载的 tools

  一、代码里真正硬编码的 built-in tools

  在 backend/packages/harness/deerflow/tools/tools.py:12 里，默认内置的是：

  - present_files
  - ask_clarification

  对应 BUILTIN_TOOLS：

  BUILTIN_TOOLS = [
      present_file_tool,
      ask_clarification_tool,
  ]

  另外这些也是框架内置，但不是每次都默认有：

  - task
    只有 subagent_enabled=True 时才加上

  - view_image
    只有当前模型 supports_vision=True 时才加上

  - skill_manage_tool
    只有配置里 skill_evolution.enabled=true 时才加上

  - setup_agent
    只在 bootstrap agent 场景单独加入

  - update_agent
    只在 custom agent 场景单独加入

  - invoke_acp_agent
    只有配置了 ACP agents 才加入

  二、默认配置启动后，通常会加载的 tools

  虽然下面这些不是写死在 BUILTIN_TOOLS 里，但因为默认 config.yaml 已经注册了它们，所以在当前项目“正常启动”时，通常一上来
  就可用：

  来自 config.yaml:78 的默认工具包括：

  - web_search
  - web_fetch
  - image_search
  - ls
  - read_file
  - glob
  - grep
  - write_file
  - str_replace
  - bash

  其中沙箱工具的实现都在 backend/packages/harness/deerflow/sandbox/tools.py：

  - bash
  - ls
  - glob
  - grep
  - read_file
  - write_file
  - str_replace

  三、但有几个条件要注意

  bash 不一定可见。
  代码在 backend/packages/harness/deerflow/tools/tools.py:37 里会检查当前 sandbox 配置；如果是本地沙箱且不允许 host
  bash，会把 bash 过滤掉。

  所以“默认启动就自带”的更准确说法是：

  稳定会有的

  - present_files
  - ask_clarification
  - ls
  - read_file
  - glob
  - grep
  - write_file
  - str_replace
  - web_search
  - web_fetch
  - image_search

  条件出现的

  - bash
  - task
  - view_image
  - skill_manage_tool
  - setup_agent
  - update_agent
  - invoke_acp_agent
  - MCP tools（取决于 extensions_config.json）

  四、如果你问的是“agent 一启动，最基础一定会绑定哪些”

  最保守的答案是：

  - present_files
  - ask_clarification

  因为这两个是代码层直接内置，不依赖外部配置项注册。

  但如果你问的是“按这个仓库当前默认配置跑起来，agent 常见会看到哪些工具”，那就是这批：

  - present_files
  - ask_clarification
  - web_search
  - web_fetch
  - image_search
  - ls
  - read_file
  - glob
  - grep
  - write_file
  - str_replace
  - bash（如果当前沙箱策略允许）

  如果你要，我下一步可以继续把这些工具按分类整理成一张表：文件类 / 搜索类 / 交互类 / 子代理类 / agent管理类。
```



```markdown
 文件与工作区类

  ls

  - 列目录内容，适合先看结构再决定读哪个文件。
  - 支持查看工作区、上传目录、输出目录，以及允许访问的挂载目录。
  - 更像安全版目录浏览，不是任意 shell。

  read_file

  - 读取文件内容。
  - 适合看代码、配置、日志、文档、skill 文件。
  - 一般可按路径读取，常用于 /mnt/user-data/workspace、../uploads/... 这类文件。

  glob

  - 按模式查找文件。
  - 适合找“某类文件”，比如 **/*.py、**/README.md。
  - 比 ls 更适合模糊搜文件名。

  grep

  - 按文本内容搜索文件。
  - 适合找函数名、配置项、关键字、报错字符串。
  - 本质上是内容检索，不负责修改。

  write_file

  - 写入文件，默认是覆盖写。
  - 也支持追加。
  - 适合新建文件、生成报告、输出脚本、改简单文件。

  str_replace

  - 对已有文件做字符串替换。
  - 适合做小范围、精确的代码或文本修改。
  - 比整文件重写更适合局部改动。

  present_files

  - 把输出文件“展示给用户”。
  - 用于交付最终产物，而不是做中间处理。
  - 通常要求文件已经放在 /mnt/user-data/outputs 下。

  搜索与外部信息类

  web_search

  - 做网页搜索，拿到候选来源。
  - 适合查资料、新闻、官方文档、产品信息。
  - 一般返回的是搜索结果，不是完整网页正文。

  web_fetch

  - 抓取某个网页内容。
  - 适合在 web_search 找到链接后继续读取正文。
  - 比搜索更深入，但仍受工具实现和页面可访问性限制。

  image_search

  - 搜索图片。
  - 适合找视觉参考、人物照片、产品图、示意图。
  - 不等于图像理解；它是“找图”，不是“看图”。

  交互与流程控制类

  ask_clarification

  - 向用户发起澄清问题，并中断当前执行。
  - 用于信息缺失、需求歧义、方案选择、高风险确认。
  - 它不是普通回复文本，而是显式进入“等用户答复”的流程。

  条件性工具

  bash

  - 执行命令。
  - 能做构建、测试、运行脚本、文件操作、Git 操作等。
  - 但它不是总会开放；本地沙箱策略可能禁用它。

  view_image

  - 读取图片并提供给支持视觉的模型理解。
  - 用于“看图”、读截图、分析界面、识别图中内容。
  - 只有当前模型支持 vision 时才会挂上。

  task

  - 把子任务委派给子代理并行执行。
  - 适合复杂问题拆解、多方向研究、大代码库分块分析。
  - 只有启用 subagent_enabled 时才会有。

  setup_agent

  - 用于初始化一个全新的 custom agent。
  - 本质上是持久化创建 agent 的 SOUL.md 和 config.yaml。
  - 只在 bootstrap 场景出现。

  update_agent

  - 用于更新当前 custom agent 的持久化定义。
  - 可改 SOUL.md、技能白名单、工具组、默认模型等。
  - 只在当前运行的是 custom agent 时出现。

  skill_manage_tool

  - 管理自定义 skill。
  - 用于创建、更新、演进 skill 内容。
  - 只有启用 skill evolution 时才出现。

  invoke_acp_agent

  - 调用外部 ACP 兼容 agent。
  - 这些 agent 运行在独立工作区里，结果再回传给当前 agent。
  - 只有配置了 ACP agents 才会有。

  一个简化理解

  - 看文件：ls / glob / grep / read_file
  - 改文件：write_file / str_replace
  - 交付结果：present_files
  - 查外部资料：web_search / web_fetch / image_search
  - 需要用户确认：ask_clarification
  - 执行命令：bash
  - 并行拆任务：task
```


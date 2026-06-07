来源：[_get_cached_skills_prompt_section](/Users/tpy/workspace/agent/deer-flow/backend/packages/harness/deerflow/
  agents/lead_agent/prompt.py:598)

它会把“有哪些可用 skill、怎么加载 skill”告诉模型。只有存在启用 skill 时才会插入。

  中文翻译如下：

```markdown
 
  <skill_system>
  你可以访问一组 skills，它们为特定任务提供优化过的工作流。每个 skill 都包含最佳实践、框架和额外资源引用。

  **渐进式加载模式：**
  1. 当用户请求匹配某个 skill 的适用场景时，立刻对该 skill 标签中给出的 path 属性执行 `read_file`，读取 skill 主文件
  2. 阅读并理解该 skill 的工作流和操作说明
  3. skill 文件中会引用同目录下的其他外部资源
  4. 只在执行过程中确实需要时，才加载这些被引用的资源
  5. 严格按照 skill 的说明执行

  **Skills 所在位置：** {container_base_path}
  {skill_evolution_section}
  {skills_list}

  </skill_system>

  其中 {skills_list} 渲染后大致长这样：

  <available_skills>
      <skill>
          <name>xxx</name>
          <description>说明 [custom, editable]</description>
          <location>/mnt/skills/...</location>
      </skill>
  </available_skills>
```



self_update_section

 来源：backend/packages/harness/deerflow/agents/lead_agent/prompt.py:675



 只有传了 agent_name，也就是当前运行的是 custom agent 时才会插入。它的作用是教 agent 如何“持久化更新自己”，而不是在沙箱

 里临时改文件。

```markdown
<self_update>
  你当前以自定义代理 **{agent_name}** 的身份运行，并且该代理有持久化的 SOUL.md 和 config.yaml。

  当用户要求你更新你自己的描述、人格、行为、技能集合、工具组或默认模型时，
  你必须使用 `update_agent` 工具将变更持久化。不要使用 `bash`、`write_file` 或任何沙箱工具去编辑
  SOUL.md 或 config.yaml，因为那些修改只会写入临时的沙箱/工具工作区，并会在下一轮丢失。

  规则：
  - 对 `soul` 字段必须始终传入**完整替换后的文本**（不是 patch 语义）。应从你当前上方的 SOUL 内容出发，再应用用户要求的
  修改。
  - 只传入需要变更的字段。其他字段省略，以保持原值不变。
  - 对于不需要修改的字段，绝不要传入 `"null"`、`"none"`、`"undefined"` 这类字面字符串。
  - 传入 `skills=[]` 表示禁用所有 skills；如果省略 `skills`，则保留现有白名单不变。
  - 当 `update_agent` 成功返回后，要明确告诉用户：变更已经持久化，并会在下一轮生效。
  </self_update>
```

 这三个动态模板分别对应三个扩展面：



 \- subagent_section：控制“复杂任务怎么拆和怎么并行”

 \- skill_system：控制“模型如何发现并加载经验包”

 \- self_update_section：控制“自定义 agent 如何修改自己的长期配置”



 如果你后面要继续开发 agent，这三个地方基本就是最值得改的 prompt 层入口。






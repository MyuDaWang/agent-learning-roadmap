# Agent 学习路线：Learn Claude Code 对齐 Mini-Agent

这份路线用于同时学习两个项目：

- `learn-claude-code`：偏 Agent harness 的设计思想。重点看每一层为什么存在、解决什么工程问题。
- `Mini-Agent`：偏具体实现。重点看一次 Agent 执行如何从 CLI、LLM 适配、工具注册、工具调用、结果回填跑完整。

核心心智模型：

```text
Agent 产品 = 模型 + Harness

模型负责感知、推理、决策。
Harness 负责工具、知识、上下文、权限、任务状态、并发与隔离。
```

学习时不要把重点放在“代码怎么模拟智能”，而是放在“代码如何给模型一个可行动的环境”。

## 总体学习顺序

建议按 4 个阶段推进：

1. 基础执行闭环：`s01-s02` 对齐 Mini-Agent 的 CLI 装配、`Agent.run()`、`Tool` 抽象、LLM 适配。
2. 任务过程管理：`s03-s06` 对齐 Mini-Agent 的上下文摘要、Skills、Session Notes，并识别 Mini-Agent 没有实现的 Todo/Subagent 部分。
3. 扩展执行能力：`s07-s08` 对齐 Mini-Agent 的后台 Bash、MCP 工具，并理解任务图为什么是后续协作基础。
4. 多 Agent 协作：`s09-s12` 主要学设计思想，在 Mini-Agent 中作为后续增强方向，不要一开始就实现。

推荐每学一个 `learn-claude-code` 章节，都按这个节奏：

```text
先读设计问题 -> 再读最小示例 -> 找 Mini-Agent 对应代码 -> 判断 Mini-Agent 已实现/未实现什么
```

## 对齐总表   （宝宝这里是对比learn claude code设计的功能和mini agent有没有实现做一个对比，大概扫一眼就好了）

| Learn Claude Code | 设计思想 | Mini-Agent 对应位置 | 覆盖程度 | 当前学习重点 |
|---|---|---|---|---|
| `s01` Agent Loop | messages + tools -> LLM -> tool calls -> tool result -> 下一轮 | `Mini-Agent/mini_agent/agent.py:321` 的 `run()` 主循环；`examples/02_simple_agent.py` | 已实现 | 看懂 Agent 为什么能连续行动 |
| `s02` Tool Use | 加工具不改循环，只扩展 dispatch map/schema | `tools/base.py`；`cli.py:338`、`cli.py:434`；`agent.py:58`、`agent.py:430` | 已实现 | 看懂工具如何暴露给模型、如何被分发执行 |
| `s03` TodoWrite | 计划是 harness 状态，不是模型脑内记忆 | Mini-Agent 暂无 Todo 工具；Session Notes 不是 Todo | 未实现 | 先理解“短期任务状态”和“长期记忆”的区别 |
| `s04` Subagent | 子任务用干净 messages，父上下文只接收摘要 | Mini-Agent 暂无 Subagent | 未实现 | 先理解为什么要隔离上下文 |
| `s05` Skills | 知识按需加载，不塞满 system prompt | `skill_loader.py`、`skill_tool.py`、`cli.py:589` | 已实现 | 看懂 metadata + get_skill 的两层加载 |
| `s06` Context Compact | 上下文会满，需要压缩和恢复机制 | `agent.py:123` token 估算；`agent.py:180` 摘要；`agent.py:262` 摘要生成 | 部分实现 | 看懂 Mini-Agent 如何压缩执行历史 |
| `s07` Task System | 任务图是跨会话、跨 agent 的协调骨架 | Mini-Agent 暂无任务 DAG | 未实现 | 先理解任务图比 todo list 多了依赖和持久化 |
| `s08` Background Tasks | 慢操作后台跑，Agent 继续做别的 | `bash_tool.py:52`、`bash_tool.py:217`、`bash_tool.py:441`、`bash_tool.py:535` | 部分实现 | 看懂后台进程 ID、状态、输出查询 |
| `s09` Agent Teams | 多个持久 agent 需要身份、生命周期、邮箱 | Mini-Agent 暂无团队邮箱；ACP 是编辑器集成，不是队友协作 | 未实现 | 先理解多 agent 需要持久身份和通信通道 |
| `s10` Team Protocols | 请求-响应协议统一协调动作 | Mini-Agent 暂无 request FSM | 未实现 | 先理解 request-response 是团队协作的最小协议 |
| `s11` Autonomous Agents | 队友空闲时自己看任务板认领任务 | 依赖 s07/s09/s10，Mini-Agent 暂无 | 未实现 | 先理解“从被分配任务”到“自己找任务”的变化 |
| `s12` Worktree Isolation | 任务管目标，worktree 管隔离目录 | Mini-Agent 暂无 worktree 绑定 | 未实现 | 先理解控制面任务和执行面目录隔离的分离 |

## 阶段 1：基础执行闭环

目标：看懂一个 Agent 最小闭环。你要能回答：模型为什么会调用工具？工具结果如何进入下一轮？Agent 为什么会停？
（宝宝，其实这个最小闭环就是React范式，可以先去搜一下React范式是什么，然后再看具体实现）

先读：

- `learn-claude-code/docs/zh/s01-the-agent-loop.md`
- `learn-claude-code/docs/zh/s02-tool-use.md`
- `Mini-Agent/学习路线.md` 的阶段 1 到阶段 6

Mini-Agent 代码落点：

- CLI 装配：`Mini-Agent/mini_agent/cli.py:486`
- Agent 初始化：`Mini-Agent/mini_agent/agent.py:48`
- 工具字典：`Mini-Agent/mini_agent/agent.py:58`
- 主循环入口：`Mini-Agent/mini_agent/agent.py:321`
- LLM 调用：`Mini-Agent/mini_agent/agent.py:371`
- 停止条件：`Mini-Agent/mini_agent/agent.py:416`
- 工具执行：`Mini-Agent/mini_agent/agent.py:430`
- 工具结果回填：`Mini-Agent/mini_agent/agent.py:494`
- Tool 抽象：`Mini-Agent/mini_agent/tools/base.py:16`
- 内部数据结构：`Mini-Agent/mini_agent/schema/schema.py:14`

这一阶段的关键理解：

```text
Agent 主循环不关心具体工具是什么。
LLM 返回 function.name。
Agent 用 function.name 找 Tool。
ToolResult 变成 role="tool" 的 Message。
下一轮 LLM 看到这个结果后继续推理。
```

先不要扩展任何工具。这个阶段只需要把 `Agent.run()` 的主循环读通。

## 阶段 2：工具边界与 LLM 适配

目标：理解“工具 schema 是模型能看见的行动空间”。工具描述写得越清楚，模型越容易正确调用。

先读：

- `learn-claude-code/docs/zh/s02-tool-use.md`
- `Mini-Agent/学习路线.md` 的阶段 2、3、4、6

Mini-Agent 代码落点：

- `Tool.name/description/parameters/execute`：`Mini-Agent/mini_agent/tools/base.py:16`
- Anthropic schema：`Mini-Agent/mini_agent/tools/base.py:38`
- OpenAI schema：`Mini-Agent/mini_agent/tools/base.py:46`
- LLM wrapper：`Mini-Agent/mini_agent/llm/llm_wrapper.py:18`
- provider 选择与 client 创建：`Mini-Agent/mini_agent/cli.py:558`
- 文件工具：`Mini-Agent/mini_agent/tools/file_tools.py:63`
- Bash 工具：`Mini-Agent/mini_agent/tools/bash_tool.py:217`
- schema 测试：`Mini-Agent/tests/test_tool_schema.py:10`

注意一个工程差异：

`learn-claude-code` 的 s02 特别强调路径沙箱。Mini-Agent 的文件工具会把相对路径解析到 workspace，但当前实现允许绝对路径输入。学习时要把这看作一个生产化改进点：如果要做更严格 harness，需要在 file tools 里增加“最终路径必须位于 workspace 内”的校验。

这里先不要写自定义 Tool。只需要理解：Mini-Agent 通过统一 `Tool` 抽象，把不同工具转成不同 provider 能接受的 schema。

## 阶段 3：计划、记忆、上下文

目标：理解 Agent 不是只靠一次 prompt 完成复杂任务。计划、记忆、压缩都是 harness 给模型提供的外部认知支架。

先读：

- `learn-claude-code/docs/zh/s03-todo-write.md`
- `learn-claude-code/docs/zh/s05-skill-loading.md`
- `learn-claude-code/docs/zh/s06-context-compact.md`
- `Mini-Agent/学习路线.md` 的阶段 7、8

Mini-Agent 已有实现：

- Session Note 记录：`Mini-Agent/mini_agent/tools/note_tool.py:17`
- Session Note 召回：`Mini-Agent/mini_agent/tools/note_tool.py:128`
- CLI 默认只注册 `record_note`：`Mini-Agent/mini_agent/cli.py:464`
- 示例里同时注册 `record_note` 和 `recall_notes`：`Mini-Agent/examples/03_session_notes.py`
- token 估算：`Mini-Agent/mini_agent/agent.py:123`
- 超限摘要：`Mini-Agent/mini_agent/agent.py:180`
- 摘要生成：`Mini-Agent/mini_agent/agent.py:262`
- Skills 扫描：`Mini-Agent/mini_agent/tools/skill_loader.py:194`
- Skills 元数据注入：`Mini-Agent/mini_agent/tools/skill_loader.py:237`
- `get_skill` 按需加载：`Mini-Agent/mini_agent/tools/skill_tool.py:13`

对齐理解：

```text
s03 TodoWrite：当前任务的短期计划。
Session Notes：跨会话的事实/偏好/决策记忆。
s05 Skills：领域知识的按需加载。
s06 Compact：执行过程太长时的历史压缩。
```

Mini-Agent 已经实现了“记忆、Skills、摘要”，但没有实现 s03 的 TodoWrite。不要把 Session Notes 当 Todo。Notes 是长期事实，Todo 是当前任务的执行状态。

这里先不要补 Todo 工具。只要把四类状态分清楚：Todo 管当前任务进度，Note 管长期记忆，Skill 管按需知识，Summary 管上下文压缩。

## 阶段 4：Subagent 与任务隔离

目标：理解为什么大任务不能把所有观察都塞回父上下文。Subagent 的本质是“临时新上下文 + 最终摘要”。

先读：

- `learn-claude-code/docs/zh/s04-subagent.md`

Mini-Agent 当前没有 Subagent。这里先只理解设计，不做实现。

Subagent 的设计方式：

```text
Parent Agent
  tool: task(prompt)
    -> 创建新的 Agent 实例
    -> messages 从新的 system + user prompt 开始
    -> 工具列表复用基础工具，但不要包含 task 自己
    -> 子 Agent 跑完后返回最终文本
  <- 父 Agent 只收到一段 tool result 摘要
```

理解要点：

- 子 Agent 的 `messages` 必须是新的，不能共享父 Agent 历史。
- 子 Agent 最好有 `max_steps` 限制，避免递归或失控。
- 父 Agent 只接收摘要，不接收子 Agent 的所有工具日志。

## 阶段 5：后台执行与 MCP 扩展

目标：理解 harness 的行动空间可以扩展到长命令、外部服务和远程工具。

先读：

- `learn-claude-code/docs/zh/s08-background-tasks.md`
- `Mini-Agent/学习路线.md` 的阶段 8 MCP 部分

Mini-Agent 代码落点：

- 后台 shell 状态：`Mini-Agent/mini_agent/tools/bash_tool.py:52`
- 后台进程管理：`Mini-Agent/mini_agent/tools/bash_tool.py:108`
- `bash` 的 `run_in_background`：`Mini-Agent/mini_agent/tools/bash_tool.py:300`
- 启动后台命令：`Mini-Agent/mini_agent/tools/bash_tool.py:341`
- 读取后台输出：`Mini-Agent/mini_agent/tools/bash_tool.py:441`
- 终止后台命令：`Mini-Agent/mini_agent/tools/bash_tool.py:535`
- MCPTool 包装：`Mini-Agent/mini_agent/tools/mcp_loader.py:60`
- MCP 连接并拉取工具：`Mini-Agent/mini_agent/tools/mcp_loader.py:171`
- MCP 配置加载：`Mini-Agent/mini_agent/tools/mcp_loader.py:330`

重要差异：

`learn-claude-code` s08 的设计是“后台任务完成后自动注入通知”。Mini-Agent 的 Bash 后台能力是“启动后返回 bash_id，模型后续主动调用 bash_output 查询”。这是更简单的实现，已经足够学习，但不是完全同一个机制。

这里先不要实际跑后台命令。只需要理解 Mini-Agent 的后台机制是“返回 `bash_id`，后续用 `bash_output` 主动查询”，而 `learn-claude-code` s08 更强调“完成后自动注入通知”。

## 阶段 6：任务图、团队、协议、自治、Worktree

目标：这一阶段先学设计，不急着写完。`s07-s12` 是从“单 Agent 工具执行”走向“多 Agent 工程系统”的路线。

先读：

- `learn-claude-code/docs/zh/s07-task-system.md`
- `learn-claude-code/docs/zh/s09-agent-teams.md`
- `learn-claude-code/docs/zh/s10-team-protocols.md`
- `learn-claude-code/docs/zh/s11-autonomous-agents.md`
- `learn-claude-code/docs/zh/s12-worktree-task-isolation.md`

这些能力在 Mini-Agent 中基本没有实现。当前阶段只建立概念地图：

1. 任务系统：`.tasks/task_*.json`，字段包括 `id/subject/status/blockedBy/owner/worktree`。
2. 后台 Agent：用线程或 asyncio task 启动多个 `Agent.run()`。
3. 邮箱：`.team/inbox/{name}.jsonl`，append-only 写入，read 后 drain。
4. 协议：所有协商都用 `request_id + status=pending/approved/rejected`。
5. 自治：队友 idle 时扫描 `.tasks`，认领 `pending && owner="" && blockedBy=[]` 的任务。
6. Worktree：每个任务绑定一个 `.worktrees/{name}`，命令在对应目录执行。

这阶段的核心不是“把功能堆满”，而是理解控制面和执行面的分离：

```text
Control plane：任务、队友、请求、状态、事件。
Execution plane：文件系统、shell、MCP、worktree、实际代码变更。
```

## 主线阅读顺序

第 1 步：读 `s01-s02`，对齐 Mini-Agent 的 CLI 装配、`Agent.run()`、`Tool` 抽象和 LLM 适配层。

第 2 步：读 `s03-s04`，理解 Todo 和 Subagent 解决的是“任务进度”和“上下文污染”问题。Mini-Agent 当前没有这两层，先只标记差异。

第 3 步：读 `s05-s06`，对齐 Mini-Agent 已有的 Skills、Session Notes、上下文摘要。

第 4 步：读 `s07-s08`，理解任务图和后台执行。Mini-Agent 已有后台 Bash 的一部分，但没有任务图。

第 5 步：读 `s09-s12`，只理解多 Agent 协作的设计层：队友、邮箱、协议、自治、worktree 隔离。

## 最终验收问题

学完后，你应该能清楚回答这些问题：

1. Agent loop 最小闭环是什么？
2. 为什么“加工具”不应该改主循环？
3. `Tool.name`、`description`、`parameters` 分别影响模型什么行为？
4. LLM 返回的 tool call 如何变成一次 `tool.execute()`？
5. 工具失败为什么应该回填给模型，而不是直接让程序崩掉？
6. Todo、Note、Skill、Context Summary 的职责有什么区别？
7. Subagent 为什么能减少父上下文污染？
8. 后台任务的结果应该由模型主动查询，还是由 harness 自动注入？两种方式有什么取舍？
9. 任务图为什么比普通 todo list 更适合多 Agent？
10. 多 Agent 协作为什么需要邮箱和 request-response 协议？
11. Worktree 解决的是任务隔离问题，还是任务分配问题？
12. Mini-Agent 当前离 `learn-claude-code` s12 还缺哪些 harness 机制？

## 一句话主线

先用 Mini-Agent 看懂“一个 Agent 如何跑起来”，再用 `learn-claude-code` 理解“一个 Agent 产品为什么要逐层加入计划、知识、压缩、任务、后台、团队、协议、自治和隔离”。

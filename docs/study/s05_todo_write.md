# s05 TodoWrite 学习总结

## 本章问题

`s04` 已经有工具、权限和 hooks，但 agent 做复杂任务时仍然可能“想到哪做到哪”。

例如用户要求：

```text
重构多个 Python 文件，改命名，跑测试，修失败。
```

如果没有计划，模型可能先改几个文件，再被测试失败吸走注意力，最后忘掉原始目标。

`s05` 要解决的是：

```text
复杂任务开始前，让 agent 先列计划；
执行过程中，让 agent 持续更新计划状态。
```

## 一句话结论

`todo_write` 不增加执行能力，它增加的是规划能力。

```text
工具能力：读、写、改、跑命令
规划能力：知道当前任务有哪些步骤，每一步做到哪里了
```

本章把一个新的工具挂进原有 dispatch：

```text
TOOLS + TOOL_HANDLERS + todo_write
```

核心 loop 仍然保持原来的形状。

## 相对 s04 的关键变化

源码位置：`s05_todo_write/code.py`

| 位置 | s04 | s05 |
|---|---|---|
| 工具数量 | 5 个 | 6 个，新增 `todo_write` |
| 规划状态 | 无 | `CURRENT_TODOS` 内存列表 |
| System Prompt | 通用执行提示 | 加入“多步骤任务先计划” |
| loop | hooks + 工具分发 | 增加 `rounds_since_todo` reminder |
| 执行能力 | bash/read/write/edit/glob | 执行能力不变，只新增计划工具 |

本章最重要的思想是：**计划不是模型脑内独白，而是通过工具外显成可观察、可更新的状态。**

## 代码导读

### 1. CURRENT_TODOS

```python
CURRENT_TODOS: list[dict] = []
```

这是当前进程里的 todo 状态。

它不是文件持久化，也不是数据库。程序退出后会丢失。

教学版这样做是为了让你先理解 TodoWrite 的本质：

```text
给 agent 一个可更新的任务列表状态。
```

### 2. System Prompt 加入规划引导

```python
SYSTEM = (
    f"You are a coding agent at {WORKDIR}. "
    "Before starting any multi-step task, use todo_write to plan your steps. "
    "Update status as you go."
)
```

这里用 prompt 引导模型：

- 多步骤任务开始前先调用 `todo_write`。
- 执行过程中更新状态。

注意：prompt 只是提醒。真正让模型能维护计划的是 `todo_write` 这个工具。

### 3. run_todo_write

```python
def run_todo_write(todos: list) -> str:
    global CURRENT_TODOS
    for i, t in enumerate(todos):
        if "content" not in t or "status" not in t:
            return f"Error: todos[{i}] missing 'content' or 'status'"
        if t["status"] not in ("pending", "in_progress", "completed"):
            return f"Error: todos[{i}] has invalid status '{t['status']}'"
    CURRENT_TODOS = todos
    ...
    return f"Updated {len(CURRENT_TODOS)} tasks"
```

这个工具做三件事：

1. 验证每个 todo 是否有 `content` 和 `status`。
2. 验证 `status` 是否在允许值内。
3. 用新列表覆盖 `CURRENT_TODOS`。

它不读文件、不写代码、不跑命令。

这正是它的设计重点：**todo_write 是计划工具，不是执行工具。**

### 4. todo item 的状态

每个 todo 是一个对象：

```json
{"content": "Read target files", "status": "pending"}
```

状态只有三个：

```text
pending: 还没开始
in_progress: 正在做
completed: 已完成
```

这让 agent 可以把复杂任务拆成状态机：

```text
pending -> in_progress -> completed
```

### 5. todo_write 工具定义

```python
{"name": "todo_write",
 "description": "Create and manage a task list for your current coding session.",
 "input_schema": {...}}
```

模型会根据 `description` 和 `input_schema` 知道：

```text
这个工具用于创建和管理当前会话的任务列表。
参数是 todos 数组。
每项需要 content 和 status。
```

所以当用户给一个复杂任务时，模型更容易先生成：

```json
{
  "name": "todo_write",
  "input": {
    "todos": [
      {"content": "Inspect files", "status": "in_progress"},
      {"content": "Apply changes", "status": "pending"},
      {"content": "Run tests", "status": "pending"}
    ]
  }
}
```

### 6. dispatch 不变

`todo_write` 仍然走 `TOOL_HANDLERS`：

```python
TOOL_HANDLERS = {
    "bash": run_bash,
    "read_file": run_read,
    "write_file": run_write,
    "edit_file": run_edit,
    "glob": run_glob,
    "todo_write": run_todo_write,
}
```

这说明 `s02` 的工具分发架构是可扩展的。

新增工具不需要改成一堆 `if block.name == ...`。

### 7. rounds_since_todo

```python
rounds_since_todo = 0
```

这是教学版的 reminder 计数器。

每轮模型调用工具后：

```python
rounds_since_todo += 1
```

如果本轮调用了 `todo_write`：

```python
if block.name == "todo_write":
    rounds_since_todo = 0
```

如果连续多轮没更新 todo：

```python
if rounds_since_todo >= 3 and messages:
    messages.append({
        "role": "user",
        "content": "<reminder>Update your todos.</reminder>"
    })
    rounds_since_todo = 0
```

这等于 harness 主动提醒模型：

```text
你已经一段时间没更新计划了。
```

### 8. reminder 注入

reminder 是一条新的 user message：

```python
{"role": "user", "content": "<reminder>Update your todos.</reminder>"}
```

它不是 system prompt，也不是工具结果。

它进入 `messages` 后，模型下一轮会看到这条上下文提醒，并可能调用 `todo_write` 更新状态。

教学版用固定 3 轮作为演示。生产版不会简单照搬这个常数，而会根据任务复杂度、todo 状态、模型行为、完成情况做更细的提醒。

## TodoWrite 的本质

TodoWrite 是一种“外显化思考”机制。

没有 TodoWrite 时，计划可能只存在于模型当前注意力里：

```text
我大概要先读文件，再修改，再测试。
```

有 TodoWrite 后，计划成为可观察状态：

```text
[in_progress] Read files
[pending] Edit code
[pending] Run tests
```

这带来几个好处：

- 用户能看到 agent 的计划。
- 模型下一轮能重新读取自己的计划。
- 长任务不容易漏项。
- 状态变更能形成审计线索。
- 后续可以和任务系统、子 agent、团队协作连接。

## TodoWrite 和 Task System 的区别

TodoWrite 是轻量、会话内、平铺的计划列表。

```text
TodoWrite:
  内存保存
  平铺列表
  当前会话使用
  一个工具更新整个列表
```

后面的 `s12_task_system` 会更强：

```text
Task System:
  文件持久化
  依赖图 blockedBy
  owner/claim
  并发锁
  多工具 Create/Get/Update/List
```

所以不要把 TodoWrite 理解成任务管理系统。它更像是 agent 的短期工作清单。

## Agent 工程师视角

`s05` 的关键不是“加了一个列表”，而是 harness 开始管理 agent 的执行节奏。

前几章解决的是：

```text
能不能行动？
怎么行动？
行动前后怎么扩展？
```

这一章开始问：

```text
行动之前有没有计划？
行动过程中有没有保持目标？
```

这就是从工具执行层走向任务管理层。

TodoWrite 的价值：

- 把复杂目标拆成可跟踪步骤。
- 给模型一个持续对齐目标的锚点。
- 让用户观察 agent 是否跑偏。
- 为后续 subagent/task system 提供思想地基。

教学版的简化：

- todo 保存在内存，退出即丢失。
- 没有依赖关系。
- 没有 owner。
- 没有并发锁。
- 没有任务事件 hook。
- reminder 是固定 3 轮教学机制。

## 本章追问

1. 为什么 `todo_write` 不执行任何真实工作，却仍然是一个重要工具？
2. 为什么 todo 状态要有 `pending/in_progress/completed`，而不是只存字符串列表？
3. `CURRENT_TODOS` 保存在内存里有什么局限？
4. 为什么 reminder 要作为 `role=user` 的消息注入？
5. 如果模型一直不调用 `todo_write`，harness 应该强制它调用吗？
6. TodoWrite 和后面的 Task System 有什么本质区别？

## 小练习

1. 运行 `s05_todo_write/code.py`，给一个三步以上任务，观察第一次工具调用是否是 `todo_write`。
2. 让模型创建一个小文件并测试，观察 todo 状态是否从 `pending` 变成 `in_progress/completed`。
3. 临时把 reminder 阈值从 3 改成 1，观察模型是否更频繁更新 todo。
4. 故意让模型写一个非法 status，观察 `run_todo_write` 的错误返回。
5. 思考：如果 todo 中所有项都 completed，但没有测试或验证项，是否应该提醒模型补一个 verification？

## 和下一章的连接

`s05` 让 agent 有了计划，但所有步骤仍然挤在同一个上下文里。

如果任务很大，比如：

```text
重构整个认证模块
```

一个 todo 列表还不够。每个子任务都可能需要大量阅读、修改和调试。

`s06_subagent` 会引入子 agent：

```text
大任务拆小，每个子任务拿到干净上下文。
```


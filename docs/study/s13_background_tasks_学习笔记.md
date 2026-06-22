# s13 Background Tasks 学习笔记

## 本章定位

- **一句话**：慢操作丢后台线程，Agent 继续处理别的，完成后通知注入对话
- **前置依赖**：s12 Task System（任务图提供了"同时有多件事要做"的场景）
- **后续衔接**：s14 Cron Scheduler（后台是手动触发，cron 是定时自动触发）

---

## 核心问题

`pip install torch` 要 10 分钟，`npm run build` 要 3 分钟。这些命令一跑，Agent 在同步等 bash 工具返回，没法利用时间处理别的任务。

读文件是毫秒级，不用后台。但 `npm install`？分钟级。**Agent 等 10 分钟什么都不做，LLM 按 token 计费，空转就是浪费。**

---

## 一句话结论

> 慢操作扔到 daemon 线程，立即返回占位 tool_result；后台完成后以 `<task_notification>` 格式注入下一轮对话。

---

## 关键变化对比表

| 组件 | 之前 (s12) | 之后 (s13) |
|------|-----------|-----------|
| 执行模型 | 全部同步阻塞 | 慢操作后台线程 + 通知注入 |
| bash schema | `command` | `command` + `run_in_background` |
| 判断逻辑 | — | 模型显式请求优先，启发式兜底 |
| 新函数 | — | should_run_background, is_slow_operation, start_background_task, collect_background_results |
| 通知格式 | — | `<task_notification>` XML |
| 工具数 | 8 | 8（不变，执行策略变了） |

---

## 代码导读

### 后台任务总览

```text
LLM 返回 tool_use: bash "npm install" (run_in_background=true)
  ↓
should_run_background? → Yes
  ↓
start_background_task(block)
  ├─ 启动 daemon 线程执行命令
  └─ 返回 bg_id ("bg_0001")
  ↓
tool_result: "[Background task bg_0001 started]..."
  ↓
LLM 继续下一轮（不阻塞）
  ↓
后台完成 → background_results[bg_id] = output
  ↓
下一轮开始时 collect_background_results()
  → <task_notification> 注入 messages
  → LLM 看到结果
```

### 1. should_run_background：显式请求 + 启发式兜底

**源码位置**：`s13_background_tasks/code.py`

```python
def should_run_background(tool_name: str, tool_input: dict) -> bool:
    if tool_input.get("run_in_background"):
        return True  # 模型显式请求
    return is_slow_operation(tool_name, tool_input)  # 启发式兜底
```

启发式用关键词匹配：`install`、`build`、`test`、`deploy`、`compile` 等。

**设计意图**：主路径是模型自己决定（通过 schema 参数 `run_in_background`），启发式只是兜底。CC 生产版完全依赖模型判断，不用启发式。

### 2. start_background_task：后台线程生命周期

**源码位置**：`s13_background_tasks/code.py`

```python
background_tasks: dict[str, dict] = {}   # bg_id → 状态
background_results: dict[str, str] = {}  # bg_id → 输出
background_lock = threading.Lock()

def start_background_task(block) -> str:
    bg_id = f"bg_{_bg_counter:04d}"
    def worker():
        result = execute_tool(block)
        with background_lock:
            background_tasks[bg_id]["status"] = "completed"
            background_results[bg_id] = result
    # 注册 + 启动
    with background_lock:
        background_tasks[bg_id] = {"status": "running", ...}
    threading.Thread(target=worker, daemon=True).start()
    return bg_id
```

关键设计：
- `daemon=True`：Agent 进程退出时线程跟着退出
- `background_lock`：保护共享状态的并发写
- 返回 `bg_id`：Agent 知道任务编号，后续可查

### 3. collect_background_results：通知收集

**源码位置**：`s13_background_tasks/code.py`

```python
def collect_background_results() -> list[str]:
    with background_lock:
        ready_ids = [bid for bid, task in background_tasks.items()
                     if task["status"] == "completed"]
    notifications = []
    for bg_id in ready_ids:
        with background_lock:
            task = background_tasks.pop(bg_id)
            output = background_results.pop(bg_id, "")
        notifications.append(
            f"<task_notification>\n"
            f"  <task_id>{bg_id}</task_id>\n"
            f"  <status>completed</status>\n"
            f"  <command>{task['command']}</command>\n"
            f"  <summary>{output[:200]}</summary>\n"
            f"</task_notification>")
    return notifications
```

**设计意图**：通知不复用原始 `tool_use_id`。因为原始 tool call 已经有占位 `tool_result` 了，后台完成是独立事件。这符合 Messages API 的配对语义：一个 `tool_use` 只对应一个 `tool_result`。

### 4. 循环中的集成

```python
# 工具执行分两条路
results = []
for block in response.content:
    if block.type != "tool_use":
        continue
    if should_run_background(block.name, block.input):
        bg_id = start_background_task(block)
        results.append({"type": "tool_result", "tool_use_id": block.id,
            "content": f"[Background task {bg_id} started]..."})
    else:
        output = execute_tool(block)
        results.append({"type": "tool_result", "tool_use_id": block.id,
            "content": output})

# 通知和工具结果合入同一条 user 消息
user_content = []
bg_notifications = collect_background_results()
if bg_notifications:
    for notif in bg_notifications:
        user_content.append({"type": "text", "text": notif})
user_content.extend(results)
messages.append({"role": "user", "content": user_content})
```

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 线程模型 | Python daemon thread | Node.js 事件循环（"后台"= 不 await） |
| 输出存储 | 内存字典 | stdout/stderr 重定向到文件 |
| 通知机制 | 轮询 collect | 命令队列 `enqueueTaskNotification` |
| 任务类型 | 只有 bash | 7 种（local_bash, local_agent, remote_agent 等） |
| 停滞检测 | 无 | 45 秒无输出增长 → 检测交互式提示 |
| 摘要 | 无 | Haiku side-query 生成 ~30 字符 git-commit-style 摘要 |

### 生产版的关键增量

1. **pendingToolUseSummary：Haiku 后台生成**
   每批工具执行完后，Haiku side-query 生成工具使用摘要（~1s），在主模型流式生成（5-30s）期间完成。

2. **七种后台任务类型**
   `local_bash`、`local_agent`、`remote_agent`、`in_process_teammate`、`local_workflow`、`monitor_mcp`、`dream`。

3. **通知优先级**
   `next` > `later`。后台任务默认 `later`（不阻塞用户输入）。

4. **停滞看门狗**
   45 秒无输出增长 → 检测交互式提示（`(y/n)` 等），防止后台任务卡在无人响应的对话框。

5. **并发限制**
   前台工具调用默认 10 个并发安全工具；后台 bash 任务没有硬性限制。

---

## 思维导图

```text
Background Tasks
├── 核心问题：慢操作阻塞 Agent，空转浪费 token
├── 核心方案：daemon 线程 + 占位 + 通知注入
├── 判断：该不该后台？
│   ├── 主路径：模型 run_in_background=true
│   └── 兜底：关键词启发式
├── 执行
│   ├── start_background_task → daemon thread
│   ├── 返回 bg_id + 占位 tool_result
│   └── Agent 继续其他工作
├── 通知
│   ├── collect_background_results → <task_notification>
│   └── 注入为 user 消息的 text block
└── 关键约束
    ├── 不复用原始 tool_use_id
    ├── daemon=True 跟随进程退出
    └── background_lock 保护共享状态
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. 后台任务完成后，通知为什么不用原始的 `tool_use_id`？
2. `should_run_background` 的两条判断路径是什么？优先级如何？
3. `daemon=True` 的含义是什么？如果不设置会怎样？
4. 通知和当前轮的 tool_result 如何合并到一条 user 消息里？

### 思考题（需要推理的）

5. 如果后台任务还没完成，但 Agent 已经结束了所有工作要退出了，后台结果会丢失吗？
6. 启发式关键词匹配有什么缺陷？`git log` 不慢，但如果关键词列表里有 `log`？
7. 如果同时有 5 个后台任务完成了，下一轮 LLM 会看到 5 个 `<task_notification>`。这会不会占太多上下文？
8. 后台任务的 `output[:200]` 截断了完整输出。如果 Agent 需要完整输出怎么办？

### 实操练习（动手验证的）

9. 运行 `python s13_background_tasks/code.py`，让 Agent 执行一个带 `run_in_background` 的 bash 命令。
10. 在后台任务执行期间，继续让 Agent 做别的事（如读文件），观察是否不阻塞。
11. 观察后台任务完成后 `<task_notification>` 是否出现在下一轮消息中。

### 挑战题（连接其他章节的）

12. s08 的压缩会处理 `<task_notification>` 吗？micro_compact 会把它替换成占位符吗？
13. s12 的任务系统和后台任务是什么关系？一个 task 可以对应一个后台 bash 吗？
14. 预想 s14：后台任务是手动触发的。如果想"每 5 分钟检查一次 CI 状态"，需要什么？

---

## 与下一章的桥梁

**s13 解决了**：慢操作不再阻塞 Agent——后台线程执行，完成后通知注入。

**但留下的问题**：所有操作仍然是手动触发的。用户说一句，Agent 动一下。"每天早上 9 点跑测试"、"每 30 分钟检查 CI"，这些周期性任务不该需要人每次来推。

→ **s14 Cron Scheduler**：给 Agent 装一个闹钟，按时间表自动触发任务。

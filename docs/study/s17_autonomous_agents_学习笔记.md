# s17 Autonomous Agents 学习笔记

## 本章定位

- **一句话**：队友不等 Lead 分配，空闲时自己看板、自己认领、做完再找下一个
- **前置依赖**：s16 Team Protocols（关机协议保证体面退出）、s12 Task System（任务看板是认领基础）
- **后续衔接**：s18 Worktree Isolation（自治认领后，多个队友需要各自的工作目录防冲突）

---

## 核心问题

s16 的队友每个任务都等 Lead 手动 assign。任务看板上有 10 个未认领任务，Lead 得分配 10 次。这不能扩展。

**队友应该自己看任务看板，发现没人做的任务就认领，做完再找下一个。**

---

## 一句话结论

> 队友 WORK 阶段结束后进入 IDLE，每 5 秒轮询 inbox + 任务板；发现可认领任务就 claim 回到 WORK；60 秒无新工作则 SHUTDOWN。

---

## 关键变化对比表

| 组件 | 之前 (s16) | 之后 (s17) |
|------|-----------|-----------|
| 任务分配 | Lead 手动 assign | 队友自动认领（can_start 检查依赖） |
| 队友状态 | WORK 或退出 | WORK → IDLE（轮询 60s）→ SHUTDOWN |
| claim_task | 无 owner 检查 | 拒绝已有 owner 的任务 |
| 新函数 | — | idle_poll, scan_unclaimed_tasks, consume_lead_inbox |
| 队友工具 | 5 | 8（+ list_tasks, claim_task, complete_task） |
| 退出条件 | 完成任务即退出 | 60s 无新任务才退出 |
| 身份保持 | 仅 system prompt | 压缩后自动重注入 |

---

## 代码导读

### 队友生命周期

```text
┌─────── WORK ────────┐
│ inbox → LLM → 工具   │ ← 最多 10 轮
│ stop_reason != tool_use → 跳出
└──────────────────────┘
          ↓
┌─────── IDLE ─────────┐
│ 每 5s 轮询:           │
│  ① inbox 有消息?      │ → shutdown_request → SHUTDOWN
│     有普通消息 → WORK │
│  ② scan_unclaimed?    │ → claim → WORK
│  超时 60s → SHUTDOWN  │
└───────────────────────┘
          ↓
┌───── SHUTDOWN ────────┐
│ 发 summary 给 Lead    │
│ 退出线程              │
└───────────────────────┘
```

### 1. idle_poll：空闲轮询

**源码位置**：`s17_autonomous_agents/code.py`

```python
IDLE_POLL_INTERVAL = 5   # 秒
IDLE_TIMEOUT = 60         # 秒

def idle_poll(agent_name, messages, name, role) -> str:
    for _ in range(IDLE_TIMEOUT // IDLE_POLL_INTERVAL):  # 12 次
        time.sleep(IDLE_POLL_INTERVAL)

        # ① 检查收件箱（优先）
        inbox = BUS.read_inbox(agent_name)
        if inbox:
            for msg in inbox:
                if msg.get("type") == "shutdown_request":
                    return "shutdown"
            messages.append(...)
            return "work"

        # ② 扫描任务看板
        unclaimed = scan_unclaimed_tasks()
        if unclaimed:
            task = unclaimed[0]
            result = claim_task(task["id"], agent_name)
            if "Claimed" in result:
                messages.append(...)
                return "work"
    return "timeout"  # 60s 无新工作
```

**inbox 优先**：可能包含 shutdown_request 等协议消息。任务板其次。

### 2. scan_unclaimed_tasks：找可认领的任务

```python
def scan_unclaimed_tasks() -> list[dict]:
    unclaimed = []
    for f in sorted(TASKS_DIR.glob("task_*.json")):
        task = json.loads(f.read_text())
        if (task.get("status") == "pending"
                and not task.get("owner")
                and can_start(task["id"])):
            unclaimed.append(task)
    return unclaimed
```

三个条件：`pending` + 无 owner + `can_start` 返回 True（依赖已完成）。

教学版按文件名排序取第一个。CC 用文件锁防多个队友同时认领同一个任务。

### 3. claim_task：owner 检查

```python
def claim_task(task_id, owner="agent"):
    task = load_task(task_id)
    if task.status != "pending":
        return f"Task {task_id} is {task.status}, cannot claim"
    if task.owner:
        return f"Task {task_id} already owned by {task.owner}"
    if not can_start(task_id):
        return f"Blocked by: {deps}"
    task.owner = owner
    task.status = "in_progress"
    save_task(task)
    return f"Claimed {task.id} ({task.subject})"
```

相比 s12 新增 `task.owner` 检查——多个队友竞争时，后来者看到已有 owner 就放弃。

### 4. 外层循环：WORK ↔ IDLE 交替

```python
while True:
    # WORK phase
    for _ in range(10):
        # inbox + LLM + 工具
        if response.stop_reason != "tool_use":
            break

    # IDLE phase
    idle_result = idle_poll(name, messages, name, role)
    if idle_result == "shutdown":
        break
    if idle_result == "timeout":
        break  # 60s 超时 → SHUTDOWN

# SHUTDOWN
BUS.send(name, "lead", summary, "result")
```

### 5. 身份重注入

autoCompact 后 messages 可能被压缩成摘要。检测到消息过短时重新注入身份：

```python
if len(messages) <= 3:
    messages.insert(0, {"role": "user",
        "content": f"<identity>You are '{name}', role: {role}.</identity>"})
```

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 空闲机制 | idle_poll 统一轮询（5s） | idle_notification + 500ms mailbox 轮询 + task watcher + tryClaimNextTask |
| 任务发现 | scan_unclaimed（轮询） | fs.watch + 主动轮询组合 |
| 并发安全 | owner 检查（无文件锁） | proper-lockfile + claimTaskWithBusyCheck |
| 超时退出 | 60s | 无固定超时，Lead 手动 shutdown |
| 身份保持 | messages 长度检测 | context compaction 保留 system prompt |

### 生产版的关键增量

1. **四个机制组合**
   - idle_notification：队友完成后通知 Lead 可用
   - 500ms mailbox 轮询：`waitForNextPromptOrShutdown()`
   - task watcher：`useTaskListWatcher` 用 `fs.watch()` 监听目录变化
   - 主动 claim：轮询内部也调 `tryClaimNextTask()`

2. **文件锁 + 原子操作**
   `claimTask()` 用 proper-lockfile 锁住任务文件，在锁内完成读-检查-改-写。`claimTaskWithBusyCheck()` 用列表级锁防止同一 agent 认领多个任务。

3. **无固定超时**
   CC 的队友不会 60s 后自动退出，而是持续等待直到 Lead 发 shutdown_request。

---

## 思维导图

```text
Autonomous Agents
├── 核心问题：Lead 手动分配不可扩展
├── 核心方案：队友空闲时自动认领
├── 三阶段生命周期
│   ├── WORK: LLM + 工具循环（最多 10 轮）
│   ├── IDLE: 每 5s 轮询 inbox + 任务板（60s 超时）
│   └── SHUTDOWN: 发 summary + 退出
├── idle_poll 轮询优先级
│   ├── ① inbox（shutdown_request 立即响应）
│   └── ② scan_unclaimed_tasks（pending + 无 owner + can_start）
├── 认领条件
│   ├── status == "pending"
│   ├── owner 为空
│   └── blockedBy 全部 completed
├── 身份重注入
│   └── 压缩后 messages 过短 → 重新插入 identity
└── 关键约束
    ├── 无文件锁（教学简化，有竞争风险）
    ├── 外层 while True + 内层 for 10
    └── shutdown 两阶段都能响应
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. idle_poll 返回 "work"、"shutdown"、"timeout" 分别对应什么情况？
2. scan_unclaimed_tasks 的三个筛选条件是什么？
3. 为什么 idle_poll 里 inbox 优先于任务板？
4. 外层 while True + 内层 for 10 的设计意图是什么？

### 思考题（需要推理的）

5. 两个队友同时 scan 到同一个任务，都尝试 claim。教学版会怎样？CC 怎么解决？
6. 如果一个任务的 blockedBy 在 IDLE 期间被另一个队友 complete 了，当前队友能立即发现吗？
7. 60s 超时后退出。如果 61 秒时一个新任务被创建，这个队友已经走了。如何改进？
8. 身份重注入检测 `len(messages) <= 3`。如果 compact 后 messages 有 4 条但没有身份信息，会漏掉吗？

### 实操练习（动手验证的）

9. 运行 `python s17_autonomous_agents/code.py`，创建 3 个任务后 spawn 两个队友。
10. 观察队友是否自动认领了不同的任务。
11. 创建有 blockedBy 依赖的任务，观察依赖完成后是否被正确认领。
12. 不创建新任务，观察队友是否在 60s 后超时退出。

### 挑战题（连接其他章节的）

13. s08 的 compact 在队友线程里怎么触发？队友有自己的压缩管线吗？
14. s12 的 complete_task 会报告解锁的下游任务。自治队友怎么利用这个信息？
15. 预想 s18：两个队友都认领了任务，都在同一个目录下 write_file。怎么防冲突？

---

## 与下一章的桥梁

**s17 解决了**：队友自组织，不需要 Lead 逐个分配——空闲时自动看板认领。

**但留下的问题**：Alice 和 Bob 都在同一个目录下工作。Alice 改 `config.py`，Bob 也改 `config.py`，互相覆盖。无法干净回滚——分不清哪些改动是谁的。

→ **s18 Worktree Isolation**：每个任务有自己的 git worktree，各干各的互不干扰。

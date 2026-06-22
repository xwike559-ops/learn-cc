# s12 Task System 学习笔记

## 本章定位

- **一句话**：大目标拆成小任务，排好依赖，持久化到磁盘——多 Agent 协作的基础
- **前置依赖**：s05 TodoWrite（对比：会话内计划 vs 持久化任务图）、s11 Error Recovery（Agent 能恢复了，才能做长任务）
- **后续衔接**：s13 Background Tasks（任务图有了，慢操作不能阻塞主循环）

---

## 核心问题

Agent 接到大项目：搭数据库、写 API、加测试。用 s05 的 TodoWrite 列了清单，然后开始写 API——写到一半发现没表，回头补；加测试时发现接口又变了。

两个本质问题：

1. **依赖**：任务之间有先后，不能先写 API 再建表
2. **持久性**：TodoWrite 在内存里，会话结束就没了；任务应该跨会话保留

**需要一个任务系统：有依赖、有状态、持久化的 DAG。**

---

## 一句话结论

> 每个任务是一个 JSON 文件，`blockedBy` 声明依赖，`can_start` 检查前置是否完成，`claim_task` / `complete_task` 推进状态。

---

## 关键变化对比表

| 组件 | 之前 (s11) | 之后 (s12) |
|------|-----------|-----------|
| 任务管理 | 无（TodoWrite 是会话内计划） | Task dataclass + 5 个工具 |
| 存储 | 无持久化 | `.tasks/{id}.json` 跨会话 |
| 依赖 | 无 | `blockedBy` 列表 + `can_start` 检查 |
| 状态机 | — | pending → in_progress → completed |
| 新函数 | — | create_task, can_start, claim_task, complete_task, get_task, list_tasks |
| 新工具 | bash, read_file, write_file (3) | + create_task, list_tasks, get_task, claim_task, complete_task (8) |
| 跨会话 | 不可能 | `.tasks/` 目录持久化，重启后读文件恢复 |

---

## 代码导读

### 任务系统总览

```text
create_task("setup schema")
create_task("write API", blockedBy=[schema.id])
create_task("write tests", blockedBy=[api.id])
  ↓
.tasks/
  task_1718000000_a1b2.json  ← schema (pending)
  task_1718000000_c3d4.json  ← API (pending, blockedBy: [schema])
  task_1718000000_e5f6.json  ← tests (pending, blockedBy: [API])
  ↓
claim_task(schema.id)       → pending → in_progress
complete_task(schema.id)    → completed → 解锁 API
claim_task(api.id)          → pending → in_progress
...
```

### 1. Task 数据结构

**源码位置**：`s12_task_system/code.py`

```python
@dataclass
class Task:
    id: str            # "task_{timestamp}_{random_hex}"
    subject: str       # 简短标题
    description: str   # 详细描述
    status: str        # pending | in_progress | completed
    owner: str | None  # 谁在做（多 Agent 场景）
    blockedBy: list[str]  # 依赖的任务 ID 列表
```

每个任务存为独立 JSON 文件。ID 用时间戳 + 随机 hex 生成——简单但够用。

**设计意图**：文件系统做持久层，每个任务独立一个文件，避免单文件锁竞争。

### 2. can_start：依赖检查

**源码位置**：`s12_task_system/code.py`

```python
def can_start(task_id: str) -> bool:
    task = load_task(task_id)
    for dep_id in task.blockedBy:
        if not _task_path(dep_id).exists():
            return False  # 依赖不存在 = blocked
        dep = load_task(dep_id)
        if dep.status != "completed":
            return False
    return True
```

三种情况导致 can_start 返回 False：
- 依赖任务文件不存在（ID 写错了）
- 依赖任务状态不是 completed
- blockedBy 列表不为空且有任何一个未完成

**设计意图**：依赖必须全部完成才能开始，不存在的依赖视为 blocked 而非忽略。

### 3. claim_task：认领 = 开始

**源码位置**：`s12_task_system/code.py`

```python
def claim_task(task_id: str, owner: str = "agent") -> str:
    task = load_task(task_id)
    if task.status != "pending":
        return f"Task {task_id} is {task.status}, cannot claim"
    if not can_start(task_id):
        return f"Blocked by: {deps}"
    task.owner = owner
    task.status = "in_progress"
    save_task(task)
    return f"Claimed {task_id} ({task.subject})"
```

claim = 设 owner + 状态推进。拒绝非 pending 状态和依赖未满足的任务。

### 4. complete_task：完成 + 解锁下游

**源码位置**：`s12_task_system/code.py`

```python
def complete_task(task_id: str) -> str:
    task = load_task(task_id)
    task.status = "completed"
    save_task(task)
    # 扫描所有任务，找出刚被解锁的
    unblocked = [t.subject for t in list_tasks()
                 if t.status == "pending" and t.blockedBy
                 and can_start(t.id)]
    msg = f"Completed {task_id} ({task.subject})"
    if unblocked:
        msg += f"\nUnblocked: {', '.join(unblocked)}"
    return msg
```

完成后主动告诉 Agent 哪些下游任务被解锁了——减少一次 list_tasks 调用。

### 5. 状态机

```text
pending ──claim_task──→ in_progress ──complete_task──→ completed
```

教学版没有 `in_progress → pending` 的回退路径。CC 生产版在队友终止时会 unassign + 重置为 pending。

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| ID 生成 | timestamp + random hex | 递增整数 + `.highwatermark` 防重用 |
| 字段数 | 6 | 9（+activeForm, blocks, metadata） |
| 工具数 | 5 合一 | 4 独立工具：TaskCreate、TaskGet、TaskUpdate、TaskList |
| 并发保护 | 无 | proper-lockfile（文件锁 + 列表锁） |
| 依赖声明 | create_task(blockedBy=...) | TaskUpdate(addBlocks/addBlockedBy) 后续维护 |
| 与 TodoWrite | 替换 | 同时存在，通过 feature flag 切换 |

### 生产版的关键增量

1. **高水位标防 ID 重用**
   `.highwatermark` 文件记录曾分配过的最高 ID。任务被删除后 ID 不会被重用。

2. **双重锁防竞争认领**
   - 任务文件锁：锁住 `{taskId}.json`，锁内重新读取、检查、修改
   - 列表级锁：`.lock` 文件，原子性检查该 agent 是否已有 open task

3. **四个独立工具**
   `TaskCreate` 只接受 subject/description/activeForm/metadata；依赖关系由 `TaskUpdate` 的 `addBlocks/addBlockedBy` 后续维护。分离关注点。

4. **activeForm 字段**
   `in_progress` 时在 spinner 显示的进行时态文本，如 "Running tests"。

5. **与 TodoWrite 共存**
   `isTodoV2Enabled()` 切换——交互式会话默认启用 Task（V2），非交互式/SDK 默认用 TodoWrite。

---

## 思维导图

```text
Task System
├── 核心问题：大目标有依赖、需持久化
├── 核心方案：JSON 文件 + blockedBy DAG
├── 数据结构
│   ├── Task dataclass (id, subject, description, status, owner, blockedBy)
│   └── .tasks/{id}.json 持久化
├── 状态机
│   └── pending → in_progress → completed
├── 依赖检查
│   └── can_start: blockedBy 全部 completed 才放行
├── 操作
│   ├── create_task: 创建 + 声明依赖
│   ├── claim_task: 认领 = owner + in_progress
│   └── complete_task: 完成 + 报告解锁的下游
├── 与 TodoWrite 的区别
│   ├── TodoWrite: 会话内轻量计划
│   └── Task System: 跨会话持久化 + 依赖图
└── 关键约束
    ├── 不存在的依赖视为 blocked
    ├── 无回退路径（教学版简化）
    └── 完成后主动扫描解锁
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. `can_start` 检查什么？如果 blockedBy 列表中有一个 ID 对应的文件不存在，结果是什么？
2. `claim_task` 拒绝认领的两种情况是什么？
3. `complete_task` 为什么要扫描所有任务找解锁的？不扫描会怎样？
4. Task System 和 s05 TodoWrite 的本质区别是什么？

### 思考题（需要推理的）

5. 如果两个 Agent 同时 `claim_task` 同一个任务，教学版会发生什么？CC 怎么解决？
6. blockedBy 形成环怎么办？比如 A 依赖 B，B 依赖 A。教学版检测环吗？
7. 如果一个任务被 claim 后 Agent 崩溃了，任务永远卡在 in_progress。怎么恢复？
8. 为什么 CC 用递增整数 ID + highwatermark，而不是 UUID？

### 实操练习（动手验证的）

9. 运行 `python s12_task_system/code.py`，创建有依赖的任务图，观察 `.tasks/` 目录。
10. 尝试 claim 一个被阻塞的任务，观察返回信息。
11. complete 一个前置任务后再 list_tasks，观察哪些任务变成可认领。
12. 关闭程序后重新启动，观察任务是否仍然存在。

### 挑战题（连接其他章节的）

13. s08 的 compact 会压缩 messages，但 `.tasks/` 在文件系统里。compact 后 Agent 还能继续做任务吗？
14. 预想 s15 Agent Teams：如果多个队友共享一个任务看板，claim_task 的 owner 字段有什么用？
15. 预想 s13：如果一个任务要跑 10 分钟的测试，Agent 应该同步等还是后台执行？

---

## 与下一章的桥梁

**s12 解决了**：任务有依赖、可持久化、可恢复——Agent 能管理复杂项目了。

**但留下的问题**：有些任务要跑很久——全量测试、npm install、docker build。Agent 同步等一个 10 分钟的命令，LLM 按 token 计费，空转就是浪费。

→ **s13 Background Tasks**：慢操作放后台线程，Agent 继续处理其他任务。

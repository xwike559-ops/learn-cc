# s18 Worktree Isolation 学习笔记

## 本章定位

- **一句话**：每个任务绑定一个 git worktree，队友认领后自动切到隔离目录，互不干扰
- **前置依赖**：s17 Autonomous Agents（自治认领产生了多个队友并行工作的场景）、s12 Task System（worktree 绑定在 task 上）
- **后续衔接**：s19 MCP Plugin（隔离解决了，下一步是扩展 Agent 的工具能力）

---

## 核心问题

s17 中 Alice 和 Bob 都在同一个目录下工作。Alice 改 `config.py`，Bob 也改 `config.py`——互相覆盖。而且无法干净回滚，分不清哪些改动是谁的。

s15-s17 解决了"谁干什么"（任务系统）和"怎么通信"（MessageBus），但没解决 **"在哪干"**。

---

## 一句话结论

> Git worktree 为每个任务创建独立目录和分支；任务通过 `worktree` 字段绑定目录；队友 claim 后自动在对应目录下执行操作。

---

## 关键变化对比表

| 组件 | 之前 (s17) | 之后 (s18) |
|------|-----------|-----------|
| 工作目录 | 所有 Agent 共享 WORKDIR | 每个任务可绑定独立 worktree |
| Task 数据 | id/subject/status/owner/blockedBy | + worktree 字段 |
| 队友 bash/read/write | 始终 WORKDIR | 认领带 worktree 的任务时自动切换 cwd |
| 新函数 | — | create_worktree, bind_task_to_worktree, remove_worktree, keep_worktree, validate_worktree_name |
| 安全 | 无 | name 校验 + 有改动时拒绝删除 |
| 事件日志 | 无 | events.jsonl 生命周期审计 |
| Lead 工具 | 14 | + create_worktree, remove_worktree, keep_worktree (17) |

---

## 代码导读

### Worktree 流程总览

```text
Lead: create_task("重构认证") → task_id
Lead: create_worktree("auth-refactor", task_id)
  → git worktree add .worktrees/auth-refactor -b wt/auth-refactor HEAD
  → bind_task_to_worktree(task_id, "auth-refactor")
  → task.worktree = "auth-refactor"
  ↓
队友 IDLE → scan_unclaimed → claim(task_id)
  → wt_ctx["path"] = ".worktrees/auth-refactor"
  → bash/read/write 在 worktree 下执行
  ↓
完成 → keep_worktree("auth-refactor") 或 remove_worktree("auth-refactor")
```

### 1. create_worktree：创建隔离目录

**源码位置**：`s18_worktree_isolation/code.py`

```python
def create_worktree(name: str, task_id: str = "") -> str:
    validate_worktree_name(name)       # 只允许 [A-Za-z0-9._-]{1,64}
    path = WORKTREES_DIR / name
    ok, result = run_git(["worktree", "add", str(path), "-b", f"wt/{name}", "HEAD"])
    if not ok:
        return f"Git error: {result}"
    if task_id:
        bind_task_to_worktree(task_id, name)
    log_event("create", name, task_id)
    return f"Worktree '{name}' created at {path}"
```

- `validate_worktree_name`：拒绝路径穿越（`..`）和特殊字符
- 基于 HEAD 创建新分支 `wt/{name}`
- 绑定只写 task 的 worktree 字段，不改状态

### 2. bind_task_to_worktree：绑定不改状态

```python
def bind_task_to_worktree(task_id: str, worktree_name: str):
    task = load_task(task_id)
    task.worktree = worktree_name
    save_task(task)  # 状态仍是 pending
```

**设计意图**：Lead 可以提前创建任务 + worktree，队友 idle 时自然认领带 worktree 的任务。绑定和认领是两步，解耦。

### 3. 队友的 cwd 切换

```python
wt_ctx = {"path": None}

def _run_claim_task(task_id):
    result = claim_task(task_id, owner=name)
    if "Claimed" in result:
        task = load_task(task_id)
        if task.worktree:
            wt_ctx["path"] = str(WORKTREES_DIR / task.worktree)
    return result

def _run_bash(command):
    return run_bash(command, cwd=wt_ctx["path"])
```

认领带 worktree 的任务后，`wt_ctx` 自动设为 worktree 路径。所有工具执行在该路径下。

### 4. remove_worktree / keep_worktree：收尾

```python
def remove_worktree(name, discard_changes=False):
    if not discard_changes:
        files, commits = _count_worktree_changes(path)
        if files > 0 or commits > 0:
            return "有未提交改动，使用 discard_changes=true 或 keep_worktree"
    run_git(["worktree", "remove", str(path), "--force"])
    run_git(["branch", "-D", f"wt/{name}"])

def keep_worktree(name):
    log_event("keep", name)
    return f"Worktree '{name}' kept (branch: wt/{name})"
```

- **Keep**：留着分支，等人工 review 后合并
- **Remove**：有改动默认拒绝，需 `discard_changes=true` 确认
- 不自动 complete task——任务完成由队友显式触发

### 5. validate_worktree_name：安全校验

```python
def validate_worktree_name(name: str):
    # 只允许 [A-Za-z0-9._-]，最长 64 字符
    # 拒绝 "." 和 ".."
```

防止路径穿越攻击。

### 6. 事件日志

```python
def log_event(event_type, worktree_name, task_id=""):
    event = {"type": event_type, "worktree": worktree_name,
             "task_id": task_id, "ts": time.time()}
    # append to .worktrees/events.jsonl
```

create / remove / keep 三种事件。便于排查问题。

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 路径 | .worktrees/ | .claude/worktrees/ |
| 分支名 | wt/{name} | worktree-{slug}（斜杠用 + 替代） |
| 创建基 | HEAD | origin/<defaultBranch> |
| cwd 切换 | wt_ctx dict | process.chdir()（EnterWorktree）或 cwdOverride（AgentTool） |
| task 绑定 | task.worktree 字段 | 无绑定，Agent 理解上下文来关联 |
| 状态管理 | events.jsonl | PersistedWorktreeSession 写入 session transcript |

### 生产版的关键增量

1. **两条路径**
   - `EnterWorktree`：当前会话切入，`process.chdir()` 切换进程目录
   - `AgentTool isolation`：子 agent 隔离，`cwdOverridePath` 包住执行

2. **无 task 绑定**
   CC 把 worktree 和 task 作为两个独立系统。没有 `task.worktree` 字段。

3. **创建时基于 origin/<defaultBranch>**
   用 `git worktree add -B`，而非基于当前 HEAD。确保从最新主分支出发。

4. **状态持久化**
   `PersistedWorktreeSession` 包含 originalCwd、worktreePath、worktreeName、worktreeBranch 等。

---

## 思维导图

```text
Worktree Isolation
├── 核心问题：多队友同目录工作互相覆盖
├── 核心方案：git worktree 隔离 + task 绑定
├── 创建
│   ├── validate_worktree_name（安全校验）
│   ├── git worktree add → 独立目录 + 分支
│   └── bind_task_to_worktree（只写字段，不改状态）
├── 使用
│   ├── 队友 claim 带 worktree 的 task
│   ├── wt_ctx["path"] 自动切换
│   └── bash/read/write 在 worktree 下执行
├── 收尾
│   ├── keep_worktree: 留着等 review
│   └── remove_worktree: 有改动默认拒绝
├── 审计
│   └── events.jsonl (create/remove/keep)
└── 关键约束
    ├── name 校验防路径穿越
    ├── 绑定和认领解耦
    └── git 命令成功后才写日志
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. create_worktree 做了哪几件事？git 命令具体是什么？
2. 为什么 bind_task_to_worktree 不改任务状态？
3. remove_worktree 在什么情况下拒绝删除？
4. 队友如何知道自己应该在哪个目录下工作？

### 思考题（需要推理的）

5. 如果 Lead 创建了 worktree 但没绑定任何 task，这个 worktree 会被认领吗？
6. 两个队友认领了不同任务但同一个 worktree（如果绑定出 bug），会怎样？
7. 如果 worktree 里的改动没有 commit，`git worktree remove` 会拒绝吗？`--force` 的风险？
8. CC 生产版不绑定 task 和 worktree。那它怎么知道哪个 agent 在哪个目录工作？

### 实操练习（动手验证的）

9. 运行 `python s18_worktree_isolation/code.py`，创建一个带 worktree 的任务。
10. spawn 队友后观察它是否在 worktree 目录下执行命令（看 bash 输出的路径）。
11. 让队友在 worktree 里写文件，然后尝试 remove_worktree 观察是否拒绝。
12. 检查 `.worktrees/events.jsonl` 的内容。

### 挑战题（连接其他章节的）

13. s08 的 compact 会影响 wt_ctx 吗？压缩后队友还记得自己在哪个 worktree 吗？
14. s12 的 complete_task 不自动清理 worktree。如果 Lead 忘了 remove，worktree 会越积越多吗？
15. 预想 s19：如果 MCP 工具需要在特定目录下执行（比如项目根目录的 deploy），worktree 会影响吗？

---

## 与下一章的桥梁

**s18 解决了**：多个队友能在隔离的 git worktree 中并行工作，互不干扰。

**但留下的问题**：Agent 的所有工具都是手写的——bash、read、write、task、worktree。如果用户有自己的工具（Jira API、部署系统、知识库），每个都要重新写一套代码。

→ **s19 MCP Plugin**：标准协议接入外部工具。Agent 不需要知道工具是谁写的、用什么语言。

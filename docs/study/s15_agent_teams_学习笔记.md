# s15 Agent Teams 学习笔记

## 本章定位

- **一句话**：一个 Agent 盖不住所有模块，组队——MessageBus 文件收件箱 + 队友线程并行工作
- **前置依赖**：s06 Subagent（对比：一次性子 Agent vs 持久队友）、s12 Task System（任务图是协作基础）
- **后续衔接**：s16 Team Protocols（队友有了，需要结构化的关机/审批协议）

---

## 核心问题

"重构整个后端"涉及认证模块、数据库层、API 路由、测试。一个 Agent 在修 API 路由时，认证模块的细节已经不在上下文里了。

s06 的子 Agent 是临时工——叫来干一件事就走了，没有通信能力。但有些工作需要**持久的、能互相通信的队友**。

---

## 一句话结论

> Lead 启动队友线程，队友通过 MessageBus（文件收件箱）异步通信，完成后把结果发回 Lead。

---

## 关键变化对比表

| 组件 | 之前 (s14) | 之后 (s15) |
|------|-----------|-----------|
| Agent 数量 | 1 | 1 Lead + N 队友线程 |
| 通信 | 无 | MessageBus + .mailboxes/*.jsonl |
| 新类 | — | MessageBus, active_teammates dict |
| 新函数 | — | spawn_teammate_thread, run_send_message, run_check_inbox |
| Lead 工具 | 11 | + spawn_teammate, send_message, check_inbox (14) |
| 队友工具 | — | bash, read_file, write_file, send_message (4) |
| 子 Agent vs 队友 | 一次性用完销毁 | 多轮（10 轮），异步通信 |

---

## 代码导读

### 团队通信总览

```text
Lead
  ├─ spawn_teammate("alice", "backend", "创建 schema")
  │     → Thread(alice) 启动
  │     → alice 自己的 messages, system, tools
  │
  ├─ spawn_teammate("bob", "frontend", "写客户端")
  │     → Thread(bob) 启动
  │
  └─ 主循环继续...
       ↓
alice 完成 → BUS.send("alice", "lead", "Schema done")
bob 完成   → BUS.send("bob", "lead", "Client written")
       ↓
Lead 下次循环 → BUS.read_inbox("lead")
  → inbox 注入 history → LLM 看到结果
```

### 1. MessageBus：文件收件箱

**源码位置**：`s15_agent_teams/code.py`

```python
class MessageBus:
    def send(self, from_agent, to_agent, content, msg_type="message"):
        msg = {"from": from_agent, "to": to_agent,
               "content": content, "type": msg_type, "ts": time.time()}
        inbox = MAILBOX_DIR / f"{to_agent}.jsonl"
        with open(inbox, "a") as f:
            f.write(json.dumps(msg) + "\n")

    def read_inbox(self, agent) -> list[dict]:
        inbox = MAILBOX_DIR / f"{agent}.jsonl"
        if not inbox.exists():
            return []
        msgs = [json.loads(line) for line in inbox.read_text().splitlines()]
        inbox.unlink()  # 消费式：读完删除
        return msgs
```

设计选择：
- **文件而不是内存队列**：直观、跨线程可观察、人可以直接看 `.jsonl`
- **消费式**：read_inbox 后删除文件，保证不重复消费
- **竞态风险**：read + unlink 之间如果有写入会丢消息，教学版可接受

CC 生产版用 JSON 数组（读→追加→写回）+ proper-lockfile 防并发。

### 2. spawn_teammate_thread：启动队友

**源码位置**：`s15_agent_teams/code.py`

```python
def spawn_teammate_thread(name, role, prompt):
    system = f"You are '{name}', a {role}. Use tools to complete tasks."

    def run():
        messages = [{"role": "user", "content": prompt}]
        sub_tools = [bash, read_file, write_file, send_message]
        for _ in range(10):  # 最多 10 轮
            inbox = BUS.read_inbox(name)
            if inbox:
                messages.append({"role": "user",
                    "content": f"<inbox>{json.dumps(inbox)}</inbox>"})
            response = client.messages.create(
                model=MODEL, system=system, messages=messages[-20:],
                tools=sub_tools, max_tokens=8000)
            # ... 工具执行
        BUS.send(name, "lead", summary, "result")

    threading.Thread(target=run, daemon=True).start()
```

关键设计：
- **独立的 system/messages/tools**：队友有自己的上下文，不和 Lead 共享
- **简化工具集**：只给 bash、read、write、send_message
- **10 轮限制**：防止无限循环
- **完成后自动汇报**：发 summary 给 Lead 收件箱

### 3. Lead 的 inbox 注入

Lead 在每轮主循环结束后检查收件箱：

```python
inbox = BUS.read_inbox("lead")
if inbox:
    inbox_text = "\n".join(
        f"From {m['from']}: {m['content'][:200]}" for m in inbox)
    history.append({"role": "user",
                    "content": f"[Inbox]\n{inbox_text}"})
```

注入到 history 让 LLM 能看到队友的结果并做出反应。

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 通信 | .jsonl append + unlink | JSON 数组 + proper-lockfile |
| 收件箱路径 | .mailboxes/{name}.jsonl | ~/.claude/teams/{team}/inboxes/{name}.json |
| 消息类型 | 2 种 (message, result) | 15 种结构化消息 |
| 队友生命周期 | 10 轮后退出 | idle loop（等 inbox 消息） |
| 权限 | 本地决策 | 权限冒泡（队友→Lead→用户） |
| 嵌套 | 未限制 | 禁止队友嵌套生成队友 |
| Lead inbox 轮询 | 手动 check_inbox | useInboxPoller 每 1 秒自动检查 |

### 生产版的关键增量

1. **15 种消息类型**
   plain text、idle_notification、permission_request/response、plan_approval_request/response、shutdown_request/approved/rejected、task_assignment、team_permission_update、mode_set_request、sandbox_permission_*、teammate_terminated。

2. **权限冒泡**
   队友需要审批 → 发 permission_request 到 Lead → 用户审批 → Lead 回复 → 队友继续。

3. **Team Config**
   `~/.claude/teams/{teamName}/config.json` 记录团队成员、颜色、类型、活跃状态。

4. **idle loop**
   队友完成后不退出，发 idle_notification 给 Lead，等待新消息或 shutdown_request。

5. **禁止嵌套**
   `AgentTool.tsx:273` 明确禁止 "teammates spawning other teammates"。

---

## 思维导图

```text
Agent Teams
├── 核心问题：单 Agent 上下文覆盖不了所有模块
├── 核心方案：Lead + 队友线程 + MessageBus
├── MessageBus
│   ├── 文件收件箱 (.mailboxes/{name}.jsonl)
│   ├── send = append 一行 JSON
│   └── read = 读文件 + 删除（消费式）
├── 队友
│   ├── 独立线程，独立 system/messages/tools
│   ├── 简化工具集（bash, read, write, send）
│   ├── 最多 10 轮
│   └── 完成后自动发 summary 给 Lead
├── Lead
│   ├── spawn_teammate 启动队友
│   ├── check_inbox / 主循环末尾读 inbox
│   └── inbox 注入 history
├── vs s06 子 Agent
│   ├── 子 Agent: 一次性，只回传结论
│   └── 队友: 多轮，异步通信，并行工作
└── 关键约束
    ├── 消费式 read（不重复消费）
    ├── daemon=True（进程退出时清理）
    └── 教学版有读写竞态（可接受）
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. MessageBus 的 send 和 read_inbox 分别做什么？为什么 read 后要 unlink？
2. 队友的工具集为什么比 Lead 少？具体少了哪些？
3. 队友完成后怎么通知 Lead？Lead 怎么看到结果？
4. s06 子 Agent 和 s15 队友的核心区别是什么？

### 思考题（需要推理的）

5. 如果 Lead 还没 check_inbox，Alice 又发了第二条消息，会发生什么？消息会丢吗？
6. 教学版的 `read_inbox` 有 read + unlink 竞态。具体什么时序会导致丢消息？
7. 队友限制 10 轮。如果任务需要 15 轮 LLM 调用才能完成怎么办？
8. 如果两个队友同时 send_message 给同一个目标，文件 append 会冲突吗？

### 实操练习（动手验证的）

9. 运行 `python s15_agent_teams/code.py`，spawn 一个队友，观察 `.mailboxes/` 目录。
10. 让队友写一个文件，观察 Lead 的 inbox 是否收到结果。
11. spawn 两个队友做不同任务，观察是否并行执行。

### 挑战题（连接其他章节的）

12. s08 的 compact 只压缩 Lead 的 messages。队友的 messages 需要压缩吗？
13. s12 的任务系统能被队友共享吗？如果 Lead 创建任务，队友能 claim 吗？
14. 预想 s16：Lead 想让队友关机。直接杀线程安全吗？需要什么协议？

---

## 与下一章的桥梁

**s15 解决了**：多个 Agent 能并行工作、通过 MessageBus 通信——单 Agent 的注意力瓶颈被打破。

**但留下的问题**：协调是松散的。Lead 想让 Alice 关机——直接杀线程会留下写到一半的文件。Bob 想重构高风险模块——应该先让 Lead 审批。这些场景需要结构化的协议。

→ **s16 Team Protocols**：request-response 模式驱动协商。关机握手、计划审批，一个 FSM 搞定。

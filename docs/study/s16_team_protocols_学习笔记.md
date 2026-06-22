# s16 Team Protocols 学习笔记

## 本章定位

- **一句话**：队友之间要有约定——request_id 关联请求与回复，状态机追踪 pending → approved/rejected
- **前置依赖**：s15 Agent Teams（队友能通信了，但没有结构化协议）
- **后续衔接**：s17 Autonomous Agents（有了协议，队友能自组织而不需要 Lead 手动分配）

---

## 核心问题

s15 的队友能干活、能通信，但协调是松散的。两个场景暴露了问题：

1. **关机**：Lead 想让 Alice 关机。直接杀线程，Alice 写了一半的文件留在磁盘上
2. **计划审批**：Bob 要重构认证模块，高风险。应该先让 Lead 看计划，批准后再动

这两个场景结构一样：**一方发请求，另一方给回复，通过同一个 ID 关联**。

---

## 一句话结论

> request_id 贯穿请求-响应全链路；ProtocolState 追踪 pending→approved/rejected；dispatch_message 按类型路由到处理器。

---

## 关键变化对比表

| 组件 | 之前 (s15) | 之后 (s16) |
|------|-----------|-----------|
| 协调方式 | 松散文本消息 | 结构化请求-响应协议 |
| 请求追踪 | 无 | ProtocolState + pending_requests dict |
| 消息路由 | 全部当文本 | dispatch_message 按 type 分发 |
| 关机方式 | 自然退出或杀线程 | request_id 握手机制 |
| 计划审批 | 无 | 请求-响应消息流程 |
| 队友生命周期 | 最多 10 轮退出 | idle loop（等待 inbox，收到 shutdown 才退出） |
| Lead 工具 | 14 | 14（加入 request_shutdown, request_plan, review_plan） |
| 队友工具 | 4 | 5 (+ submit_plan) |

---

## 代码导读

### 协议流程总览

```text
① Lead 发请求
   req_id = "req_000142"
   pending_requests[req_id] = ProtocolState(status="pending")
   BUS.send("lead", "alice", type="shutdown_request", metadata={request_id})

② 队友收到 → dispatch
   handle_inbox_message → type=="shutdown_request"
   → 路由到 shutdown 处理器

③ 队友回复
   BUS.send("alice", "lead", type="shutdown_response",
            metadata={request_id, approve: True})

④ Lead 收响应 → match
   consume_lead_inbox → match_response(req_id, approve=True)
   pending_requests[req_id].status = "approved"
```

### 1. ProtocolState：请求状态追踪

**源码位置**：`s16_team_protocols/code.py`

```python
@dataclass
class ProtocolState:
    request_id: str      # "req_004281"
    type: str            # "shutdown" | "plan_approval"
    sender: str          # 发起方
    target: str          # 接收方
    status: str          # pending | approved | rejected
    payload: str         # 计划文本或关机原因
    created_at: float

pending_requests: dict[str, ProtocolState] = {}
```

一个通用结构，两种协议共用。新增协议只需加新的 type 值。

### 2. dispatch_message：按类型路由

```python
def handle_inbox_message(name, msg, messages):
    msg_type = msg.get("type", "message")
    req_id = msg.get("metadata", {}).get("request_id", "")

    if msg_type == "shutdown_request":
        BUS.send(name, "lead", "Shutting down.", "shutdown_response",
                 {"request_id": req_id, "approve": True})
        return True   # 停止循环

    if msg_type == "plan_approval_response":
        approve = msg["metadata"].get("approve", False)
        messages.append({"role": "user",
            "content": "[Plan approved]" if approve else "[Plan rejected]"})
    return False       # 继续循环
```

新增协议类型只需加新的 `if` 分支。

### 3. match_response：类型校验

```python
def match_response(response_type, request_id, approve):
    state = pending_requests.get(request_id)
    if not state:
        return
    # 类型校验：shutdown_response 不能 approve plan_approval
    if state.type == "shutdown" and response_type != "shutdown_response":
        return
    if state.status != "pending":
        return  # 已解决，跳过重复
    state.status = "approved" if approve else "rejected"
```

防止错误关联：一个 shutdown_response 不会意外 approve 一个 plan_approval 请求。

### 4. consume_lead_inbox：统一消费

```python
def consume_lead_inbox(route_protocol=True) -> list[dict]:
    msgs = BUS.read_inbox("lead")
    if route_protocol:
        for msg in msgs:
            req_id = msg.get("metadata", {}).get("request_id", "")
            msg_type = msg.get("type", "")
            if req_id and msg_type.endswith("_response"):
                match_response(msg_type, req_id, meta.get("approve", False))
    return msgs
```

check_inbox 工具和主循环末尾都调同一个函数——先路由协议消息更新状态，再返回所有消息注入 history。

### 5. 队友 idle loop

s16 的队友不再 10 轮后退出，而是进入 idle 等待：

```text
LLM 返回非 tool_use → idle
  每秒轮询 inbox:
    → shutdown_request → 回复 + 退出
    → 新消息 → 注入 messages → 继续 WORK
```

这让关机协议有了接收方——队友不会跑完就消失。

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 关机消息 | shutdown_response (approve字段) | shutdown_approved / shutdown_rejected 两种独立消息 |
| 计划审批 | 手动 review_plan 工具 | ExitPlanModeV2Tool 自动产生请求 |
| 执行门控 | 无（只演示消息流程） | 完整 permission gating |
| 消息格式 | type + metadata 字典 | Zod schema 验证的结构化 JSON |
| 清理 | 无 | 关机后自动清理 pane、unassign 任务、移除成员 |

### 生产版的关键增量

1. **关机三向通信**
   Lead 发 `shutdown_request` → 队友回复 `shutdown_approved`/`shutdown_rejected` → 系统发送 `teammate_terminated` 通知所有方。

2. **计划审批自动触发**
   plan-mode-required 的队友退出 plan mode 时自动产生 `plan_approval_request`。审批可带 `permissionMode` 和 `feedback`。

3. **执行门控**
   未获批准的高风险操作被拦截，不是可选的。

4. **request_id 命名不一致**
   CC 中 permission 用 `request_id`，shutdown/plan 用 `requestId`。教学版统一用 `request_id`。

---

## 思维导图

```text
Team Protocols
├── 核心问题：队友通信需要结构化协议
├── 核心方案：request_id 关联 + ProtocolState 状态机
├── 数据结构
│   └── ProtocolState (request_id, type, sender, target, status, payload)
├── 两种协议
│   ├── shutdown: Lead→队友, 体面关机
│   └── plan_approval: 队友→Lead, 计划审批
├── 四步流程
│   ├── ① 发请求（生成 request_id，记录 pending）
│   ├── ② 收请求（dispatch 按 type 路由）
│   ├── ③ 发回复（带同一个 request_id）
│   └── ④ 收回复（match_response 更新状态）
├── match_response 类型校验
│   └── shutdown_response 不能 approve plan_approval
├── 队友 idle loop
│   └── 不退出，等 inbox → shutdown 或新任务
└── 关键约束
    ├── request_id 全链路唯一
    ├── 已解决的请求跳过重复回复
    └── 统一 consume_lead_inbox
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. ProtocolState 的 status 有哪些值？状态转换是什么？
2. request_id 在整个协议流程中起什么作用？
3. match_response 为什么要做类型校验？不做会怎样？
4. 队友从"10 轮退出"变成"idle loop"有什么好处？

### 思考题（需要推理的）

5. 如果 Lead 发了 shutdown_request 但队友的 inbox 文件被误删了，会怎样？
6. 如果同时发了两个 shutdown_request 给同一个队友（相同 request_id），队友会回复两次吗？
7. 教学版的 plan_approval 只演示了消息流程，没有执行门控。如果队友不等审批就开始工作会怎样？
8. pending_requests 只在内存中。如果 Lead 进程重启，pending 的请求全丢了。怎么解决？

### 实操练习（动手验证的）

9. 运行 `python s16_team_protocols/code.py`，spawn 一个队友然后 request_shutdown。
10. 观察关机握手的完整流程：请求→确认→退出。
11. 让队友 submit_plan，然后用 review_plan 审批，观察队友是否继续工作。

### 挑战题（连接其他章节的）

12. s12 的 Task System 没有 "release" 操作。如果队友关机时有 in_progress 的任务怎么办？
13. 预想 s17：如果队友能自己认领任务，Lead 是否还需要手动 assign？协议的角色变了吗？
14. 权限冒泡（CC 生产版）和计划审批的关系是什么？它们用同一个 request-response 机制吗？

---

## 与下一章的桥梁

**s16 解决了**：队友之间有了结构化协议——关机握手、计划审批，通过 request_id 追踪全链路。

**但留下的问题**：Lead 必须手动给每个队友分配任务。任务看板上有 10 个未认领任务，Lead 得一个个 assign。这不能扩展。

→ **s17 Autonomous Agents**：队友自己看板、自己认领。空闲时轮询任务，有活就干。

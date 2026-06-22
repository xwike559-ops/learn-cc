# s20 Comprehensive Agent 学习笔记

## 本章定位

- **一句话**：把前 19 章的机制合回一个循环——机制很多，循环一个
- **前置依赖**：s01-s19 全部（每章的组件在 s20 中归位）
- **后续衔接**：无（终章）

---

## 核心问题

前 19 章每章只加一个机制。这样适合学习，但真实 Agent 不会只带一个机制运行。

难点不是把功能堆起来，而是**看清楚它们都挂在循环的哪个位置**。

---

## 一句话结论

> 核心循环从未变过：`while True → LLM → has tool_use? → execute → append → loop`。S20 把所有组件归位到循环的正确位置。

---

## 关键变化对比表

| 组件 | s19 | s20 |
|------|-----|-----|
| 工具池 | 内置 + MCP | 内置 + MCP，补齐 s01-s18 全部工具 (27 个) |
| 权限 | 省略 | PreToolUse hook 中执行 |
| hooks | 省略 | UserPromptSubmit / PreToolUse / PostToolUse / Stop |
| todo | 省略 | todo_write + reminder |
| skill | 省略 | catalog in system prompt + load_skill |
| compact | 省略 | LLM 前压缩 + compact 工具 + reactive compact |
| error recovery | 简化 | retry / max_tokens / prompt too long |
| background | 省略 | 慢操作后台线程 + task notification |
| cron | 省略 | daemon scheduler + durable jobs |
| multi-agent | 保留 | 保留 + 隔离目录 |
| worktree | 保留 | 保留 |
| MCP | 新增 | 保留 |

---

## 代码导读

### 组件在循环中的位置

```text
用户输入
  → ① UserPromptSubmit hooks（记录、注入、审计）
  → ② cron_queue 注入（定时触发的 prompt）
  → ③ background notifications（<task_notification>）
  → ④ compaction pipeline（budget → snip → micro → auto）
  → ⑤ memory/skills/MCP state → assemble_system_prompt
  → ⑥ [try] with_retry(LLM) [except] error recovery
  → ⑦ has tool_use block?
      否 → Stop hooks → 返回
      是 → ⑧ PreToolUse hooks + permission
          → ⑨ TOOL_HANDLERS / MCP handlers / background dispatch
          → ⑩ PostToolUse hooks
          → tool_result / task_notification 回 messages
          → 下一轮
```

这就是完整 harness 的骨架。每个组件的"安装位置"决定了它的行为时机。

### 核心循环不变

```python
while True:
    response = LLM(messages, tools)
    if not has_tool_use(response.content):
        return
    results = execute_tools(response.content)
    messages.append(tool_results)
```

从 s01 到 s20，这四行逻辑从未变过。变化的是循环**周围**的 harness。

### 27 个内置工具

```text
基础工具:      bash, read_file, write_file, edit_file, glob
计划工具:      todo_write, load_skill, compact
任务工具:      create_task, list_tasks, get_task, claim_task, complete_task
调度工具:      schedule_cron, list_crons, cancel_cron
团队工具:      spawn_teammate, send_message, check_inbox
协议工具:      request_shutdown, request_plan, review_plan
隔离工具:      create_worktree, remove_worktree, keep_worktree
插件工具:      connect_mcp
子 Agent:      task（一次性 subagent）
```

加上 MCP 动态发现的工具，工具池是开放的。

### 两种 delegation

| | 一次性 subagent (task) | 持久队友 (spawn_teammate) |
|---|---|---|
| 生命周期 | 调一次就走 | 多轮 + idle loop |
| 上下文 | 完全隔离 | 通过 MessageBus 通信 |
| 用途 | 隔离复杂子问题 | 长期并行协作 |
| 中间过程 | 丢弃 | 各自维护 messages |

### 压缩 + 恢复的完整管线

LLM 调用前：
```text
tool_result_budget → snip_compact → micro_compact → compact_history
```

LLM 调用时：
```text
429 → 指数退避
529 → 退避 + fallback model
max_tokens → 升级 8K→64K + 续写
prompt_too_long → reactive compact
```

### Prompt 组装

`assemble_system_prompt(context)` 每轮组装：
- 身份和工具说明
- workspace
- skills catalog（只放目录，内容通过 load_skill 按需加载）
- `.memory/MEMORY.md` 索引
- 已连接 MCP server 列表

---

## CC 源码深度剖析

### 从教学版到生产版的架构映射

| 教学版组件 | CC 源码位置 | 关键差异 |
|-----------|------------|---------|
| agent_loop | query.ts (1729行) | 流式 + 中断 + 恢复 + hooks |
| assemble_tool_pool | tools.ts:345-364 | uniqBy + 缓存断点排序 |
| assemble_system_prompt | systemPrompt.ts | string[] sections + 动态边界 |
| compaction | autoCompact.ts + compact.ts | contextCollapse + sessionMemoryCompact |
| error recovery | withRetry.ts (822行) | 13+ transitions |
| background | LocalShellTask.tsx | 7 种任务类型 + 看门狗 |
| cron | cronScheduler.ts | 抖动 + 文件锁 + 自动过期 |
| teams | spawnMultiAgent.ts | 15 种消息 + 权限冒泡 |
| worktree | worktree.ts | EnterWorktree + AgentTool isolation |
| MCP | services/mcp/client.ts | 6 transport + OAuth + Channel |

### 生产版的整体架构特征

1. **一切都是事件驱动**
   CC 是 React/Ink TUI 应用。用户输入、工具结果、后台通知、cron 触发都是事件，通过状态管理流转。

2. **权限是 harness 层的事**
   模型不知道权限的存在。PreToolUse hook 拦截后，模型只看到"工具返回了错误信息"。

3. **缓存是性能核心**
   system prompt 分静态/动态 section，静态部分命中 API prompt cache。工具分内置/MCP 排序，保护缓存断点。

4. **恢复是正常路径**
   不是"出错了再补救"，而是"每种错误都有预设的恢复路径"。状态机驱动，不是 if-else 堆砌。

---

## 思维导图

```text
Comprehensive Agent
├── 核心不变：while True → LLM → tool_use? → execute → loop
├── 循环前
│   ├── UserPromptSubmit hooks
│   ├── cron_queue 注入
│   ├── background notifications 注入
│   ├── compaction pipeline (4 层)
│   └── system prompt 组装 (memory + skills + MCP)
├── 循环中
│   ├── with_retry(LLM) + error recovery
│   ├── PreToolUse hooks + permission
│   ├── 工具分发 (builtin + MCP + background)
│   └── PostToolUse hooks
├── 循环后
│   └── Stop hooks
├── 工具体系 (27 内置 + MCP 动态)
│   ├── 基础: bash, read, write, edit, glob
│   ├── 计划: todo, skill, compact
│   ├── 任务: create/list/get/claim/complete
│   ├── 调度: schedule/list/cancel cron
│   ├── 团队: spawn/send/check + 协议工具
│   ├── 隔离: worktree create/remove/keep
│   └── 插件: connect_mcp → mcp__server__tool
├── 两种 delegation
│   ├── subagent: 一次性，上下文隔离
│   └── teammate: 持久，MessageBus 通信
└── 设计哲学
    ├── 模型负责判断和行动选择
    ├── harness 负责环境、工具、权限、记忆、团队
    └── 复杂性在 harness，不在"另一个大脑"
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. 从 s01 到 s20，循环的核心四行代码是什么？哪些从未变过？
2. 27 个内置工具按功能分几类？每类的代表工具是什么？
3. 组件在循环中的位置（①到⑩）各负责什么？
4. 一次性 subagent 和持久队友的使用场景区别是什么？

### 思考题（需要推理的）

5. 如果把 compaction 放在 LLM 调用之后（而不是之前），会有什么问题？
6. PreToolUse hook 拦截了一个工具调用。模型会看到什么？它会怎么反应？
7. 如果 system prompt 包含了太多 MCP 工具描述，占了大量 token。怎么优化？
8. cron 触发时如果 Agent 正在做别的任务（agent_lock 被占），定时任务会丢失吗？

### 综合思考题（回顾全程的）

9. 如果从零开始写一个 coding agent，你会按什么顺序实现这 20 个机制？为什么？
10. Claude Code 的复杂性在 harness 而不在模型。这对"prompt engineering"意味着什么？
11. 20 个机制中，哪些是"必须有"的（没有就不能工作），哪些是"锦上添花"的？
12. 如果上下文窗口无限大（假设），哪些机制可以去掉？哪些仍然必要？

### 实操练习（动手验证的）

13. 运行 `python s20_comprehensive/code.py`，依次触发：todo_write → connect_mcp → background task → cron → spawn teammate。观察所有机制是否在同一个进程中协作。
14. 让队友提交 plan，审批后认领 worktree 任务，观察完整流程。
15. 让 Agent 工作到上下文很大，观察 compact 是否自动触发。

---

## 全书总结

从 s01 到 s20，代码表面越来越复杂，但核心始终没变：

```python
while True:
    response = LLM(messages, tools)
    if not has_tool_use(response.content):
        return
    results = execute_tools(response.content)
    messages.append(tool_results)
```

Claude Code 的复杂性不是"另一个 agent 大脑"，而是**一个成熟 harness 的复杂性**。

- **模型** 负责判断和行动选择
- **Harness** 负责把环境、工具、权限、记忆、团队和外部能力组织好

**机制很多，循环一个。**

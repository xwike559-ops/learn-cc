# s09 Memory 学习笔记

## 本章定位

- **一句话**：压缩会丢细节，要有一层不丢的 — 文件仓库 + 索引 + 按需加载，跨压缩、跨会话
- **前置依赖**：s01-s08（尤其 s08 Context Compact，压缩是记忆存在的原因）
- **后续衔接**：s10 System Prompt（记忆索引注入 SYSTEM，prompt 需要运行时组装）、s11 Error Recovery

---

## 核心问题

s08 的 autoCompact 会把当前目标、剩余工作、用户约束写进摘要，但细节会丢失："用 tab 缩进不要用空格"可能被简化成"用户有代码风格偏好"。而且新开一个会话，连摘要也没了。

LLM 没有持久状态，所有信息都在上下文窗口里。上下文满了要压缩，压缩就有损。

**需要一层不参与压缩、跨会话保留的存储。**

---

## 一句话结论

> 文件系统做仓库，索引常驻 SYSTEM，内容按需注入 user turn。写入靠每轮结束后的提取器，积累多了定期整理。

---

## 关键变化对比表

| 组件 | 之前 (s08) | 之后 (s09) |
|------|-----------|-----------|
| 记忆能力 | 无（压缩后偏好随摘要退化） | 存储 + 加载 + 提取 + 整理 |
| 新函数 | — | write_memory_file, select_relevant_memories, load_memories, extract_memories, consolidate_memories |
| 存储 | — | `.memory/MEMORY.md` 索引 + `.memory/*.md` 文件 |
| 工具数量 | 9 个 | 6 个（精简以聚焦记忆） |
| 循环结构 | 每轮只做压缩 | 每轮**注入记忆** + 压缩 + 每轮结束后**提取** + 定期**整理** |
| SYSTEM prompt | 静态 | 动态：每次用户请求时读取 MEMORY.md 注入 |

---

## 代码导读

### 记忆系统总览

```text
用户请求到达
  ↓
build_system()  → 读 MEMORY.md 索引注入 SYSTEM（每次用户请求构建一次）
  ↓
load_memories() → LLM side-query 选相关记忆 → 注入当前 user turn
  ↓
pre_compress 快照保存（用于提取时的完整对话）
  ↓
s08 压缩管线（budget → snip → micro → auto）
  ↓
LLM API 调用
  ↓
工具执行 / 响应处理
  ↓
stop_reason != "tool_use"?
  ├─ No  → 继续循环
  └─ Yes → extract_memories(pre_compress) → consolidate_memories() → 返回
```

### 1. 存储层：Markdown 文件 + YAML frontmatter

**源码位置**：`s09_memory/code.py:72-96`

每个记忆是一个 `.md` 文件，YAML frontmatter 记录元数据：

```markdown
---
name: user-preference-tabs
description: User prefers tabs for indentation
type: user
---

User prefers using tabs, not spaces, for indentation.
**Why:** Consistency with existing codebase conventions.
**How to apply:** Always use tabs when writing or editing files.
```

四类记忆，各有用途：

| 类型 | 回答什么 | 示例 |
|------|---------|------|
| user | 你是谁 | "用 tab 不用空格" |
| feedback | 怎么做事 | "别 mock 数据库" |
| project | 正在发生什么 | "auth 重写是合规驱动" |
| reference | 东西在哪找 | "pipeline bug 在 Linear INGEST" |

`MEMORY.md` 是索引文件，一行一个链接。每次写入新记忆后，`_rebuild_index()` 自动重建。

**设计意图**：文件系统天然持久、跨会话。Markdown + frontmatter 人类可读可编辑，LLM 也能直接解析。

### 2. 加载路径一：索引常驻 SYSTEM

**源码位置**：`s09_memory/code.py:337-345`

```python
def build_system() -> str:
    index = read_memory_index()
    memories_section = f"\n\nMemories available:\n{index}" if index else ""
    return (
        f"You are a coding agent at {WORKDIR}."
        f"{memories_section}\n"
        "Relevant memories are injected below. ..."
    )
```

- 每次用户请求开始时调用一次（不是每轮循环都重建）
- 索引体积小，常驻 SYSTEM 不占太多空间
- 可被 prompt cache 缓存，降低成本

### 3. 加载路径二：LLM side-query 选相关记忆

**源码位置**：`s09_memory/code.py:132-204`

```python
def select_relevant_memories(messages, max_items=5):
```

流程：
1. 收集最近 3 条 user 消息的文本（最多 2000 字符）
2. 把所有记忆的 `name + description` 列成编号清单
3. 发给 LLM side-query："选出相关的索引号，返回 JSON 数组"
4. 解析返回的索引，最多选 5 个
5. 如果 LLM 调用或 JSON 解析失败 → **降级到关键词匹配**

**设计意图**：用 LLM 本身来判断相关性，比 embedding 更灵活，能理解语义关系。降级路径确保不会因 API 错误导致完全无记忆。

### 4. 记忆注入：不破坏 prompt cache

**源码位置**：`s09_memory/code.py:606-612`

```python
if memories_content and memory_turn is not None:
    request_messages = messages.copy()
    request_messages[memory_turn] = {
        **messages[memory_turn],
        "content": memories_content + "\n\n" + messages[memory_turn]["content"],
    }
```

关键细节：
- 记忆内容注入到**当前 user turn** 前面，不是 SYSTEM
- 只修改发给 API 的副本，不改原始 messages 列表
- SYSTEM 只放索引（稳定），内容放 user turn（变化）→ prompt cache 命中率更高

### 5. 提取：每轮结束后自动发现新记忆

**源码位置**：`s09_memory/code.py:222-282`

```python
def extract_memories(messages):
```

触发条件：`stop_reason != "tool_use"`（对话告一段落）

流程：
1. 取最近 10 条消息的文本
2. 列出已有记忆（避免重复）
3. 发给 LLM："从对话中提取偏好/约束/项目事实，返回 JSON 数组"
4. 解析返回的 `{name, type, description, body}`，写入文件

**关键设计**：提取用的是 `pre_compress`（压缩前快照），不是压缩后的 messages。因为压缩已经丢了细节，从压缩后提取会错过重要信息。

### 6. 整理：低频合并去重（Dream）

**源码位置**：`s09_memory/code.py:285-333`

```python
CONSOLIDATE_THRESHOLD = 10

def consolidate_memories():
```

- 文件数 < 10 → 不触发
- 达到阈值 → 把所有记忆发给 LLM，要求去重、合并矛盾、淘汰过时
- 删除旧文件，写入整理后的新文件
- 保持总数 < 30

**设计意图**：记忆会无限积累，定期整理防止索引膨胀和记忆冲突。

### 7. agent_loop 中的整合

**源码位置**：`s09_memory/code.py:583-640`

```python
def agent_loop(messages: list):
    # s09 新增：加载记忆
    memories_content = load_memories(messages)
    system = build_system()           # 每次用户请求构建一次

    while True:
        pre_compress = [...]          # 压缩前快照

        # s08：压缩管线
        messages[:] = tool_result_budget(messages)
        messages[:] = snip_compact(messages)
        messages[:] = micro_compact(messages)

        # 注入记忆到 user turn（只改副本）
        response = client.messages.create(...)

        if response.stop_reason != "tool_use":
            extract_memories(pre_compress)   # 从压缩前快照提取
            consolidate_memories()           # 检查是否需要整理
            return
```

---

## CC 源码深度剖析

### 执行顺序对照

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 记忆选择 | LLM side-query + 关键词降级 | Sonnet side-query（`findRelevantMemories.ts:97-122`） |
| 索引位置 | SYSTEM prompt 内 | SYSTEM prompt 内（`memdir.ts:34-38`，最多 200 行/25KB） |
| 内容注入 | 当前 user turn 前缀 | 当前 user turn（`attachments.ts:269-288`，200 行/4096 字节/文件，60KB/session） |
| 提取时机 | `stop_reason != "tool_use"` | stop hook fire-and-forget（`stopHooks.ts:141-155`） |
| 提取方式 | 直接 LLM 调用 | forked agent，受限权限，`maxTurns: 5`（`extractMemories.ts:371-427`） |
| 整理触发 | 文件数 ≥ 10 | 四层门控：时间/扫描节流/会话数/文件锁（`autoDream.ts:130-190`） |
| 存储路径 | `.memory/` | `~/.claude/projects/<sanitized-git-root>/memory/` |

### 生产版的关键增量

1. **Memory Prefetch**（`query.ts:301-304`）：每轮用户 turn 开始时**异步**启动记忆选择，不阻塞主流程。工具执行后非阻塞收集结果（`1592-1614`）。

2. **Forked Agent 提取**（`extractMemories.ts:371-427`）：
   - 独立进程，受限权限
   - `skipTranscript: true`（不记录提取过程本身）
   - `maxTurns: 5`（防止提取器跑飞）
   - 重叠保护：主 Agent 已写入记忆文件时跳过提取

3. **Dream 四层门控**（`autoDream.ts:63-66, 130-190`）：
   - 时间门控：距上次合并 ≥ 24 小时
   - 扫描节流：避免频繁扫描文件系统
   - 会话门控：自上次合并以来修改了 ≥ 5 个会话 transcript
   - 锁门控：`.consolidate-lock` 文件（崩溃恢复：1 小时后锁自动过期）

4. **Session Memory vs User Memory**：

   | | User Memory | Session Memory |
   |---|---|---|
   | 持久性 | 跨会话 | 单会话 |
   | 存储 | `memory/` 下多个 .md 文件 | `session-memory/<id>/memory.md` |
   | 加载到 | system prompt | compact 摘要 |
   | 用途 | 跨会话的知识积累 | 跨 compact 的上下文连续性 |

5. **sessionMemoryCompact**（`sessionMemoryCompact.ts:56-61`）：autoCompact 前先读 session memory 文件，如果内容足够（≥ 10K token、≥ 5 条文本消息、≤ 40K token），就用它做摘要，**不调 LLM**。

6. **Team Memory**：团队共享记忆，`loadMemoryPrompt()` 有专门路径（教学版未涉及）。

7. **KAIROS**：时机感知的记忆提取策略，daily-log 模式。

### 关键常量

| 常量 | 值 | 源文件 |
|------|-----|--------|
| 索引上限 | 200 行 / 25KB | `memdir.ts:34-38` |
| side-query 选择上限 | 5 个 | `findRelevantMemories.ts` |
| 每文件注入上限 | 200 行 / 4096 字节 | `attachments.ts:269-288` |
| session 总注入预算 | 60KB | `attachments.ts:269-288` |
| 提取 agent maxTurns | 5 | `extractMemories.ts:371-427` |
| Dream 时间门控 | ≥ 24 小时 | `autoDream.ts:63-66` |
| Dream 会话门控 | ≥ 5 个 transcript | `autoDream.ts:63-66` |
| sessionMemoryCompact 阈值 | 10K/5 条/40K token | `sessionMemoryCompact.ts:56-61` |
| 教学版 CONSOLIDATE_THRESHOLD | 10 | `code.py:285` |

### 设计权衡：为什么生产版这样做？

1. **为什么用 LLM 选记忆而不是 embedding？** — embedding 只能做语义相似度，无法理解"用户在问 tab 设置"和"缩进偏好"之间的逻辑关联。LLM 能理解意图级别的匹配。代价是一次 API 调用，但控制在 200 token 以内。

2. **为什么索引放 SYSTEM、内容放 user turn？** — SYSTEM prompt 被 prompt cache 缓存，索引体积小且变化慢，放在 SYSTEM 可以保持高缓存命中率。记忆内容每轮可能不同，放在 user turn 不影响 SYSTEM 的缓存。

3. **为什么提取用 forked agent 而不是直接调用？** — 隔离风险。提取器有受限权限，跑飞了不会影响主对话。`skipTranscript` 避免提取过程本身被记录产生噪声。

4. **为什么 Dream 需要四层门控？** — 合并本身是一次 LLM 调用，成本不低。单一阈值（如文件数）会导致频繁触发或永不触发。四层门控确保"确实积累了足够多的新信息"才合并。

5. **为什么提取要从 pre_compress 快照提取？** — 压缩管线会裁剪和替换内容。如果从压缩后的 messages 提取，"用 tab 不用空格"可能已经变成了 `[Earlier tool result compacted.]`，提取器根本看不到原始偏好。

---

## 思维导图

```
Memory System
├── 核心问题：压缩有损 + 会话不持久
├── 核心方案：文件系统做持久层，索引 + 按需加载
├── 存储
│   ├── .memory/*.md（Markdown + YAML frontmatter）
│   ├── MEMORY.md 索引（一行一个链接）
│   └── 四种类型：user / feedback / project / reference
├── 加载（两条路径）
│   ├── 路径一：索引常驻 SYSTEM（便宜、可缓存）
│   └── 路径二：LLM side-query 选相关文件 → 注入 user turn
│       └── 降级：关键词匹配
├── 提取
│   ├── 时机：stop_reason != "tool_use"
│   ├── 输入：pre_compress 快照（压缩前的完整对话）
│   └── 输出：新的 .md 文件
├── 整理（Dream）
│   ├── 教学版：文件数 ≥ 10
│   └── 生产版：四层门控（时间/扫描/会话/锁）
└── 关键约束
    ├── 索引放 SYSTEM、内容放 user turn → 不破坏 prompt cache
    ├── 提取从 pre_compress 快照 → 不丢压缩前的细节
    └── build_system() 每次用户请求只构建一次 → 避免循环中重复重建
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. 记忆的索引（MEMORY.md）和内容（各 .md 文件）分别注入到哪里？为什么要分开？
2. `select_relevant_memories` 的 LLM side-query 失败时，降级策略是什么？
3. `extract_memories` 为什么用 `pre_compress` 快照而不是当前的 `messages`？
4. `consolidate_memories` 触发的条件是什么？它做了哪些事情？

### 思考题（需要推理的）

5. 如果把记忆内容也放在 SYSTEM prompt 里（而不是 user turn），会有什么问题？
6. 记忆提取在 `stop_reason != "tool_use"` 时触发。如果用户发了一条消息，模型连续调了 15 次工具才回复，这 15 轮中间会提取记忆吗？为什么这样设计？
7. `select_relevant_memories` 最多选 5 个记忆。如果用户有 50 个记忆文件，但当前对话需要 10 个，怎么办？CC 生产版有什么机制缓解？
8. Dream 整理会删除所有旧文件再写入新文件（`code.py:319-321`）。如果整理过程中 LLM 调用失败了会怎样？教学版有防护吗？
9. `build_system()` 每次用户请求只构建一次（不是每轮循环都重建）。如果在一轮循环中间提取了新记忆，SYSTEM 里的索引不会更新。这有问题吗？

### 实操练习（动手验证的）

10. 运行 `python s09_memory/code.py`，告诉它 "I prefer using tabs for indentation, not spaces. Remember that."，观察 `.memory/` 目录下是否生成了 `.md` 文件和 `MEMORY.md` 索引。
11. 继续对话，问 "What are my preferences?"，观察 Agent 是否加载了之前的记忆（看是否有 side-query 调用）。
12. 连续告诉它 10 个以上不同偏好，观察 `consolidate_memories` 是否触发（看终端是否出现 `[Memory: consolidated]`）。
13. 手动编辑 `.memory/` 下的一个 `.md` 文件，修改 description，然后新开一轮对话，观察 MEMORY.md 索引是否自动更新。
14. 修改 `CONSOLIDATE_THRESHOLD` 为 3，重复步骤 12，观察整理是否更早触发。

### 挑战题（连接其他章节的）

15. s08 的 `compact_history` 会把所有消息替换成摘要。compact 后，记忆索引还在 SYSTEM 里吗？记忆内容注入的 user turn 被替换了吗？下一轮循环会怎样？
16. s06 的 Subagent 有自己的 `SUB_SYSTEM`，里面没有记忆索引。子 Agent 能访问用户的记忆偏好吗？如果不能，这会导致什么问题？
17. 预想 s10 System Prompt：如果 SYSTEM prompt 需要运行时组装（不同项目拼不同 prompt），记忆索引的注入位置会怎么变化？是固定在某个段落还是动态插入？

---

## 与下一章的桥梁

**s09 解决了**：压缩丢信息的问题 — 文件系统做持久层，索引 + 按需加载让 Agent 跨压缩、跨会话记住重要信息。

**但留下的问题**：记忆索引要注入 SYSTEM，工具描述也在 SYSTEM，项目约束也在 SYSTEM。但 SYSTEM prompt 还是一段硬编码字符串。加了新工具要手动加描述，换了项目要重写整个 prompt。

→ **s10 System Prompt**：分段 + 运行时组装。不同项目、不同工具、不同记忆，拼出不同的 prompt。

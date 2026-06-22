# s08 Context Compact 学习笔记

## 本章定位

- **一句话**：上下文总会满，要有办法腾地方 — 四层压缩策略，便宜的先跑贵的后跑
- **前置依赖**：s01-s07（Agent Loop、工具、权限、Hooks、TodoWrite、Subagent、Skill Loading）
- **后续衔接**：s09 Memory（压缩后如何选择性记住重要信息）、s11 Error Recovery（压缩失败的恢复）

---

## 核心问题

Agent 读了 30 个文件、跑了 20 条命令，所有输出全堆在 `messages` 里。上下文窗口是有限的，满了 API 直接拒绝：`prompt_too_long`。

**不压缩，Agent 根本没法在大项目里干活。**

---

## 一句话结论

> 便宜的先跑，贵的后跑。四层管线逐级压缩，0 API 调用能解决的绝不动 LLM。

---

## 关键变化对比表

| 组件 | 之前 (s07) | 之后 (s08) |
|------|-----------|-----------|
| 上下文管理 | 无（无限膨胀） | 四层压缩管线 + 应急 |
| 新函数 | — | snip_compact, micro_compact, tool_result_budget, compact_history, reactive_compact |
| 工具数量 | 8 个 | 9 个（+compact） |
| 循环结构 | LLM → 工具执行 | **每轮前跑三层预处理器** + 阈值触发 compact_history |
| 设计原则 | — | 便宜的先跑，贵的后跑 |

---

## 代码导读

### 四层压缩管线总览

```text
messages[]
  ↓
L3 tool_result_budget  → 大结果落盘（0 API）
  ↓
L1 snip_compact        → 裁中间消息（0 API）
  ↓
L2 micro_compact       → 旧结果占位（0 API）
  ↓
[token > threshold?]
  ├─ No  → 正常 LLM 调用
  └─ Yes → L4 compact_history（1 API 调用）
```

**执行顺序是 L3 → L1 → L2 → L4，不是编号顺序。** 原因：L2 会把旧 tool_result 替换成占位符，L3 必须在那之前把完整内容落盘保存。

### 1. L3: tool_result_budget — 大结果落盘

**源码位置**：`s08_context_compact/code.py:339-353`

```python
def tool_result_budget(messages, max_bytes=200_000):
```

- 统计最后一条 user 消息中所有 tool_result 的总大小
- 超过 200KB → 从最大的开始，把完整内容写到 `.task_outputs/tool-results/`
- 上下文里只留 `<persisted-output>` 标记 + 前 2000 字符预览
- 模型看到标记后知道完整内容在磁盘上，需要时重新读

**设计意图**：一次 `cat` 大文件就能打满上下文，必须先处理。

### 2. L1: snip_compact — 裁中间消息

**源码位置**：`s08_context_compact/code.py:295-309`

```python
def snip_compact(messages, max_messages=50):
```

- 消息数 > 50 → 保留头 3 条 + 尾 47 条，中间裁掉
- **边界保护**：不能把 `assistant(tool_use)` 和后面的 `user(tool_result)` 拆开
- 裁口处插入 `[snipped N messages]` 占位符

**设计意图**：最前面的旧对话和当前工作几乎无关，但不能暴力截断破坏 tool_use/tool_result 配对。

### 3. L2: micro_compact — 旧结果占位

**源码位置**：`s08_context_compact/code.py:313-328`

```python
KEEP_RECENT = 3

def micro_compact(messages):
```

- 只保留最近 3 条 tool_result 的完整内容
- 更旧的（且 > 120 字符的）替换为一行占位符
- `"[Earlier tool result compacted. Re-run if needed.]"`

**设计意图**：Agent 连续读了 10 个文件，第 1-7 次的内容早不需要了。

### 4. L4: compact_history — LLM 全量摘要

**源码位置**：`s08_context_compact/code.py:356-379`

三步流程：
1. 完整对话写入 `.transcripts/`（可恢复）
2. LLM 生成摘要（保留目标、发现、已改文件、剩余工作、用户约束）
3. 所有旧消息替换为一条摘要

**熔断器**：连续失败 3 次后停止，防止死循环。

### 5. reactive_compact — 应急

**源码位置**：`s08_context_compact/code.py:383-391`

- API 返回 `prompt_too_long` 时触发
- 比 compact_history 更激进：摘要 + 只保留最后 5 条消息
- 重试上限 1 次，再失败就抛异常

### 6. compact 工具 — 模型主动调用

**源码位置**：`s08_context_compact/code.py:488-493`

模型觉得上下文太满时，可以主动调用 `compact` 工具触发 compact_history。这给了模型"自觉"压缩的能力。

### 7. agent_loop 中的整合

**源码位置**：`s08_context_compact/code.py:454-509`

```python
def agent_loop(messages: list):
    reactive_retries = 0
    while True:
        messages[:] = tool_result_budget(messages)  # L3
        messages[:] = snip_compact(messages)         # L1
        messages[:] = micro_compact(messages)        # L2

        if estimate_size(messages) > CONTEXT_LIMIT:  # L4
            messages[:] = compact_history(messages)

        try:
            response = client.messages.create(...)
        except Exception as e:
            if "prompt_too_long" in str(e).lower():
                messages[:] = reactive_compact(messages)  # 应急
                continue
            raise
```

---

## CC 源码深度剖析

### 执行顺序对照

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 执行顺序 | budget → snip → micro → auto | budget → snip → micro → **contextCollapse** → auto（`query.ts:379-468`）|
| token 估算 | `len(str(msgs))` 字符数 | 精确 token：`contextWindow - maxOutputTokens - 13,000` |
| 摘要 prompt | 5 类信息 | 9 个部分 + `<analysis>`/`<summary>` 双标签 |
| 后压缩恢复 | 无（只保留摘要）| 自动重新附加最近文件、计划、agent/skill/tool |
| micro_compact | 按位置（最近 3 条）| 按时间阈值（60 分钟）触发 |

### 生产版的关键增量

1. **contextCollapse**（`query.ts:441`）：独立的上下文管理系统，启用时抑制 proactive autocompact，由 collapse 的 commit/blocking 流程接管
2. **sessionMemoryCompact**：compact 前先尝试用已有 session memory 做轻量摘要，不调 LLM
3. **后压缩恢复**（`compact.ts:122-124`）：
   - 最多恢复 5 个最近文件
   - 每个文件最多 5K token
   - 总预算 50K token
4. **readFileState 缓存**：重复读取未变化文件时返回 `FILE_UNCHANGED_STUB`，避免重复占用空间
5. **压缩 prompt 防呆**：开头和结尾都禁止调工具，要求先 `<analysis>` 再 `<summary>`

### 关键常量

| 常量 | 值 | 源文件 |
|------|-----|--------|
| AUTOCOMPACT_BUFFER_TOKENS | 13,000 | `autoCompact.ts:62` |
| MAX_CONSECUTIVE_FAILURES | 3 | `autoCompact.ts:70` |
| MAX_OUTPUT_TOKENS_FOR_SUMMARY | 20,000 | `autoCompact.ts:30` |
| POST_COMPACT_TOKEN_BUDGET | 50,000 | `compact.ts:123` |
| POST_COMPACT_MAX_FILES | 5 | `compact.ts:122` |
| POST_COMPACT_MAX_TOKENS_PER_FILE | 5,000 | `compact.ts:124` |
| micro_compact 时间间隔 | 60 分钟 | `timeBasedMCConfig.ts` |
| tool_result_budget | 200,000 字符 | `toolLimits.ts:49` |

### 设计权衡：为什么生产版这样做？

1. **为什么后压缩要恢复文件？** — 纯摘要丢失了代码细节，模型接下来可能立刻需要重新读文件。预先恢复最近文件减少了压缩后的工具调用数。

2. **为什么 micro_compact 用时间而不是位置？** — 位置策略（最近 N 条）在模型频繁调用工具时过于激进。时间策略确保"1 小时内"的结果都保留，更符合"近期工作仍有参考价值"的直觉。

3. **为什么压缩 prompt 要先 analysis 再 summary？** — 强制模型先理清思路再输出，类似 CoT。直接输出摘要容易丢失关键细节。

4. **为什么 budget 必须在 micro 之前？** — micro 会把旧内容替换成一行文字，如果 budget 在后面跑，完整内容已经丢了，没法落盘保存。

---

## 思维导图

```
Context Compact
├── 核心问题：上下文窗口有限，满了就崩
├── 核心原则：便宜的先跑，贵的后跑
├── 四层管线
│   ├── L3 tool_result_budget（0 API）
│   │   └── 大结果 → 落盘 + 预览
│   ├── L1 snip_compact（0 API）
│   │   └── 消息 > 50 → 裁中间，保头尾
│   ├── L2 micro_compact（0 API）
│   │   └── 旧 tool_result → 占位符
│   └── L4 compact_history（1 API）
│       └── LLM 生成摘要，替换全部历史
├── 应急：reactive_compact
│   └── API 报错 → 更激进压缩 + 重试上限
├── compact 工具：模型主动触发
└── 关键约束
    ├── 不能拆开 tool_use / tool_result 配对
    ├── 熔断器防死循环
    └── 执行顺序不能换
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. 四层压缩的执行顺序是什么？为什么不按 L1/L2/L3/L4 的编号顺序？
2. `snip_compact` 为什么要保护 tool_use/tool_result 配对？如果拆开了会怎样？
3. `micro_compact` 把旧结果替换成占位符后，如果模型又需要那个内容怎么办？
4. `compact_history` 为什么要先写 transcript 再做摘要？

### 思考题（需要推理的）

5. 如果把 L2（micro_compact）放在 L3（budget）前面执行，会发生什么具体问题？
6. 为什么 reactive_compact 保留最后 5 条消息而不是只保留摘要？
7. `compact` 工具让模型"主动"触发压缩。但模型怎么知道什么时候该调它？prompt 里没有 token 计数。
8. 教学版用 `len(str(msgs))` 估算 token，这和真实 token 数的偏差有多大？什么场景下偏差最严重？
9. 如果 compact_history 的摘要质量很差（丢了关键信息），后续 Agent 会有什么表现？有什么机制可以缓解？

### 实操练习（动手验证的）

10. 运行 `python s08_context_compact/code.py`，连续让它读 5+ 个文件，观察 micro_compact 是否触发（旧结果被替换）。
11. 修改 `CONTEXT_LIMIT` 从 50000 改为 5000，然后对话几轮，观察 `[auto compact]` 是否更早触发。
12. 故意让模型读一个很大的文件（比如整个 code.py 文件内容 cat 出来），观察 tool_result_budget 是否把内容落盘到 `.task_outputs/`。
13. 在 compact 触发后，检查 `.transcripts/` 目录是否生成了 JSONL 文件，打开看看完整对话的保存格式。
14. 修改 `MAX_REACTIVE_RETRIES` 为 0，然后制造一个 prompt_too_long 场景，观察异常是否直接抛出。

### 挑战题（连接其他章节的）

15. s05 的 TodoWrite 在 compact 后会怎样？`CURRENT_TODOS` 在内存里，但 messages 被摘要替换了。模型还知道自己有哪些 todo 吗？
16. s06 的 Subagent 有自己的 messages 列表。子 Agent 需要压缩吗？它的 `SUB_SYSTEM` 为什么不包含 compact 逻辑？
17. 预想 s09 Memory：压缩会丢信息，如果用户的偏好（比如"不要用 tabs"）在压缩中被丢了怎么办？Memory 系统需要什么能力来解决这个问题？

---

## 与下一章的桥梁

**s08 解决了**：上下文满了怎么办 — 四层管线让 Agent 能跑很久不崩。

**但留下的问题**：每次压缩后，用户之前告诉 Agent 的偏好、约束、重要上下文也跟着丢了。Agent 需要一种**选择性记忆**机制 — 跨压缩、跨会话地保留重要信息。

→ **s09 Memory**：三个子系统 — 选择记什么、提取关键信息、整理巩固。

# s11 Error Recovery 学习笔记

## 本章定位

- **一句话**：API 调用会失败，把失败当正常路径设计——分类后走重试、升配、压缩、续写
- **前置依赖**：s10 System Prompt（prompt 组装好了，下一步是调用失败时怎么恢复）、s08 Context Compact（reactive compact 是压缩的应急入口）
- **后续衔接**：s12 Task System（Agent 能恢复了，下一步让它管理持久化的任务图）

---

## 核心问题

s01 到 s10，Agent 的 LLM 调用是"裸调用"——成功就继续，失败就崩。但生产环境中，API 错误不是例外，是常态：

1. **输出截断**：模型话说一半，`max_tokens` 用完了
2. **上下文超限**：s08 的四层压缩全跑了还是太长，API 拒绝
3. **临时故障**：429 限流、529 过载、网络抖动

**一个不处理错误的 Agent 就像一碰就熄火的车。**

---

## 一句话结论

> LLM 调用包裹在 try/except 里，根据错误类型走不同恢复路径；恢复后 `continue` 回循环开头重试。

---

## 关键变化对比表

| 组件 | 之前 (s10) | 之后 (s11) |
|------|-----------|-----------|
| LLM 调用 | 裸调用，崩溃即停 | try/except 包裹 + 三种恢复路径 |
| 新类型 | — | RecoveryState（追踪升级/压缩/529/模型状态） |
| 新函数 | — | with_retry, retry_delay, reactive_compact, is_prompt_too_long_error |
| max_tokens | 固定 8000 | 首次截断 → 升级到 64000 |
| 续写 | 无 | 截断后注入续写提示，最多 3 次 |
| 429/529 | 直接崩溃 | 指数退避 + 抖动，连续 3 次 529 可切 fallback model |
| 上下文超限 | 直接崩溃 | reactive compact → 重试（一次机会） |
| 循环结构 | `response = client.messages.create(...)` | `with_retry(lambda: ..., state)` + stop_reason 检查 |

---

## 代码导读

### 错误恢复总览

```text
agent_loop()
  ↓
while True:
  ↓
  try: with_retry(LLM调用, state)
  except PromptTooLongError:
    └─ reactive_compact → continue（一次机会）
  ↓
  stop_reason == "max_tokens"?
    ├─ 首次 → max_tokens 8K→64K, continue
    └─ 后续 → 保存截断输出 + 续写提示, continue (最多3次)
  ↓
  stop_reason != "tool_use"?
    ├─ True → return（正常结束）
    └─ False → 执行工具 → 下一轮
```

三种恢复机制各管各的错误类型，互不耦合。

### 1. RecoveryState：状态追踪

**设计意图**：把恢复状态从循环变量中抽离，集中管理。

```python
@dataclass
class RecoveryState:
    has_escalated: bool = False        # max_tokens 是否已升级
    recovery_count: int = 0            # 续写次数
    has_attempted_reactive_compact: bool = False  # 是否已尝试应急压缩
    consecutive_529: int = 0           # 连续 529 计数
    current_model: str = PRIMARY_MODEL # 当前模型
```

每种恢复只有有限次机会——升级一次、续写三次、compact 一次。超过就认输退出，不做无意义的循环。

### 2. 路径 1：输出截断（max_tokens）

**源码位置**：`s11_error_recovery/code.py`

两阶段策略：

1. **升级**：首次截断时不保存截断输出，直接把 `max_tokens` 从 8K 升到 64K，重试同一请求
2. **续写**：64K 还截断，保存输出 + 注入续写提示，最多 3 次

```python
if response.stop_reason == "max_tokens":
    if not state.has_escalated:
        max_tokens = ESCALATED_MAX_TOKENS  # 64000
        state.has_escalated = True
        continue  # messages 不变，同一请求用更大 budget
    # 64K 还不够：保存截断输出 + 续写
    messages.append({"role": "assistant", "content": response.content})
    messages.append({"role": "user", "content": CONTINUATION_PROMPT})
    state.recovery_count += 1
    continue
```

关键细节：
- 首次升级时 **不** append 截断输出——因为 messages 没变，重试会生成完整输出
- 续写时 **必须** append 截断输出——模型需要看到"说到哪了"才能接着说
- 续写提示要求"不道歉、不复述、直接接上"——避免浪费 token

### 3. 路径 2：上下文超限（prompt_too_long）

**源码位置**：`s11_error_recovery/code.py`

s08 的四层压缩是主动防御；这里是被动应急——API 已经拒绝了。

```python
except PromptTooLongError:
    if not state.has_attempted_reactive_compact:
        messages[:] = reactive_compact(messages)
        state.has_attempted_reactive_compact = True
        continue
    return  # 压缩过了还超限，退出
```

只给一次机会。如果压缩后还超限，说明问题不在"消息太多"而在"单条消息就超限"，继续压缩没用。

### 4. 路径 3：临时故障（429/529）

**源码位置**：`s11_error_recovery/code.py`

指数退避公式：`min(500 × 2^attempt, 32000) + random(0~25%)`

```python
def retry_delay(attempt, retry_after=None):
    if retry_after:
        return retry_after  # 服务器指定的优先
    base = min(500 * (2 ** attempt), 32000) / 1000
    return base + random.uniform(0, base * 0.25)
```

| 尝试次数 | 基础延迟 | + 抖动 |
|---------|---------|--------|
| 1 | 500ms | 0-125ms |
| 2 | 1000ms | 0-250ms |
| 4 | 4000ms | 0-1000ms |
| 7+ | 32000ms（上限） | 0-8000ms |

连续 3 次 529 → 切换到 fallback model（如果配置了 `FALLBACK_MODEL_ID`）。

### 5. with_retry：重试包装器

```python
def with_retry(fn, state, max_retries=10):
    for attempt in range(max_retries):
        try:
            return fn()
        except (RateLimitError, OverloadedError) as e:
            delay = retry_delay(attempt)
            time.sleep(delay)
            if is_overloaded:
                state.consecutive_529 += 1
                if state.consecutive_529 >= 3 and FALLBACK_MODEL:
                    state.current_model = FALLBACK_MODEL
    raise MaxRetriesExceeded()
```

with_retry 只处理瞬态错误。prompt_too_long 是结构性错误，不在这里处理。

### 6. agent_loop 中的整合

```python
def agent_loop(messages, context):
    state = RecoveryState()
    max_tokens = 8000

    while True:
        try:
            response = with_retry(
                lambda: client.messages.create(
                    model=state.current_model, ..., max_tokens=max_tokens),
                state)
        except PromptTooLongError:
            # 路径 2
            ...
        except Exception:
            return

        # 路径 1：max_tokens 检查（在 append 之前）
        if response.stop_reason == "max_tokens":
            ...

        # 正常路径
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            return
        # ... 工具执行
```

注意 **max_tokens 检查在 append 之前**——首次升级时不污染 messages。

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 恢复路径数 | 3 种 | 13+ reason/transition |
| 流式处理 | 无 | 可恢复错误在 streaming 期间暂扣 |
| 退避上限 | 32 秒 | 32 秒（一致） |
| fallback 切换 | 连续 3 次 529 | MAX_529_RETRIES = 3（一致） |
| 续写停止条件 | 次数限制（3 次） | 次数 + diminishing returns 检测 |
| max_tokens 升级 | 8K → 64K | 8K → 64K（一致） |

### 生产版的关键增量

1. **13+ reason/transition**
   CC 每轮 LLM 调用后有十几种状态转换：`completed`、`next_turn`、`max_output_tokens_escalate`、`max_output_tokens_recovery`、`reactive_compact_retry`、`collapse_drain_retry`、`model_error`、`image_error`、`aborted_streaming`、`aborted_tools`、`stop_hook_blocking`、`token_budget_continuation`、`max_turns` 等。

2. **Diminishing Returns 检测**
   连续 3 次 continuation 且 token 增量 < 500 时，判断"继续也没实质产出"，停止续写。

3. **流式错误暂扣**
   可恢复错误在 streaming 期间不展示给用户，等 streaming 结束后才判断恢复策略。

4. **Continuation 提示原文**
   ```
   Output token limit hit. Resume directly — no apology, no recap of what
   you were doing. Pick up mid-thought if that is where the cut happened.
   Break remaining work into smaller pieces.
   ```

5. **529 → Fallback Model 切换**
   切换时清除所有 pending 消息和 tool 结果，给用户展示通知。

---

## 思维导图

```text
Error Recovery
├── 核心问题：API 错误是常态，不是例外
├── 核心方案：分类 + 各走各的恢复路径
├── 路径 1：输出截断 (max_tokens)
│   ├── 首次 → 升级 8K→64K，不保存截断输出
│   └── 后续 → 保存 + 续写提示（最多 3 次）
├── 路径 2：上下文超限 (prompt_too_long)
│   └── reactive_compact → 重试（一次机会）
├── 路径 3：临时故障 (429/529)
│   ├── 指数退避 + 抖动
│   └── 连续 3 次 529 → fallback model
├── RecoveryState
│   └── 集中追踪各路径的状态和剩余机会
└── 关键约束
    ├── 每种恢复只有有限次机会
    ├── max_tokens 检查在 append 之前
    └── with_retry 只管瞬态错误，结构性错误外层处理
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. RecoveryState 追踪哪些状态？为什么要把它们集中在一个对象里？
2. 首次 max_tokens 截断时，为什么不 append 截断输出到 messages？
3. `with_retry` 和外层 try/except 分别处理哪类错误？为什么要分开？
4. `retry_delay` 为什么要加随机抖动？

### 思考题（需要推理的）

5. 如果把 max_tokens 检查放在 `messages.append(response.content)` 之后会怎样？首次升级时 messages 多了什么？
6. reactive_compact 只给一次机会。如果 compact 后仍然超限，为什么不能再 compact 一次？
7. 连续 3 次 529 切 fallback model 后，如果 fallback model 也 529 了怎么办？
8. 续写 3 次后仍然截断，为什么选择退出而不是继续续写？

### 实操练习（动手验证的）

9. 运行 `python s11_error_recovery/code.py`，让 Agent 生成一段很长的代码，观察 `[max_tokens]` 日志。
10. 修改 `ESCALATED_MAX_TOKENS` 为一个很小的值（如 100），观察续写是否触发。
11. 观察退避日志中的延迟时间是否递增。

### 挑战题（连接其他章节的）

12. s08 的 compact_history 是主动防御，s11 的 reactive_compact 是被动应急。两者的触发条件有什么区别？
13. s10 的 prompt cache 在 retry 时有什么帮助？哪些场景帮不上？
14. 预想 s12 Task System：如果 Agent 正在执行一个任务时遇到错误恢复，任务状态应该怎么处理？

---

## 与下一章的桥梁

**s11 解决了**：API 调用失败不再是终点——三种恢复路径让 Agent 在错误中存活。

**但下一步问题是**：Agent 处理的仍然是"一次性"任务。给它一个目标，它做完就结束。如果目标太大、有依赖关系、需要跨会话恢复呢？

→ **s12 Task System**：任务不是 todo 列表，是有依赖、有状态、持久化到磁盘的图。

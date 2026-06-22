# s10 System Prompt 学习笔记

## 本章定位

- **一句话**：prompt 不该写死成一大串字符串，要拆段、按状态拼、能缓存
- **前置依赖**：s08 Context Compact、s09 Memory（因为 prompt 已经开始承载压缩/记忆/工具说明）
- **后续衔接**：s11 Error Recovery（prompt 组装好了，下一步是调用失败时怎么恢复）

---

## 核心问题

从 s01 到 s09，system prompt 基本都是一段硬编码字符串。前期能力少，还能忍；到 s09 以后，Agent 已经有记忆、压缩、技能等能力，prompt 会越来越长、越来越难维护。

问题有三个：

1. **可维护性差**：加一个能力，就得往一个大字符串里继续塞描述
2. **耦合太高**：改工具说明，可能顺手影响身份约束、工作目录说明、记忆提示
3. **token 浪费**：不是每轮都需要所有段落，但硬编码 prompt 会每次都带上

**System prompt 本质上是运行时配置，不该是写死的文案。**

---

## 一句话结论

> 把 prompt 拆成独立 section，依据真实运行状态选择加载，稳定部分尽量稳定，变化部分按需变化。

---

## 关键变化对比表

| 组件 | 之前 (s09) | 之后 (s10) |
|------|-----------|-----------|
| SYSTEM prompt | 一整段硬编码字符串 | `PROMPT_SECTIONS` 分段定义 |
| 组装方式 | 手工拼接/直接常量 | `assemble_system_prompt(context)` |
| 缓存 | 无 | `get_system_prompt(context)` 本地缓存 |
| 状态来源 | prompt 作者主观决定 | `update_context()` 读取真实状态 |
| 循环结构 | 直接传固定 `system` | 每轮根据 context 取 prompt |

---

## 代码导读

### Prompt 组装总览

```text
真实运行状态
  ↓
update_context()
  ↓
get_system_prompt()
  ├─ context 没变 → 返回缓存
  └─ context 变化 → assemble_system_prompt()
                      ↓
                   选中若干 sections
                      ↓
                   join 成 system prompt
  ↓
LLM API 调用
```

核心思想不是“写一个更长的 prompt”，而是**把 prompt 当作可组合配置来管理**。

### 1. `PROMPT_SECTIONS`：先拆段，再谈组装

**源码位置**：`s10_system_prompt/code.py:42-47`

```python
PROMPT_SECTIONS = {
    "identity": "You are a coding agent. Act, don't explain.",
    "tools": "Available tools: bash, read_file, write_file.",
    "workspace": f"Working directory: {WORKDIR}",
    "memory": "Relevant memories are injected below when available.",
}
```

- 每个 section 只负责一个主题
- `identity`、`tools`、`workspace`、`memory` 分开维护
- 改工具说明时，不需要去碰身份段落

**设计意图**：先降低 prompt 的维护耦合，再讨论按需加载和缓存。

### 2. `assemble_system_prompt()`：按真实状态选 section

**源码位置**：`s10_system_prompt/code.py:50-64`

```python
def assemble_system_prompt(context: dict) -> str:
```

当前教学版的策略很简单：

- 始终加载：`identity`、`tools`、`workspace`
- 按需加载：`memory`

```python
memories = context.get("memories", "")
if memories:
    sections.append(f"Relevant memories:\n{memories}")
```

关键点有两个：

1. **加载依据是状态，不是关键词**
   不是用户提到 “memory” 才加载，而是 `.memory/MEMORY.md` 真的存在且有内容才加载。
2. **memory section 加载的是内容，不只是占位提示**
   教学版这里直接把记忆索引拼进 system prompt。

**设计意图**：无关 section 不要进 prompt，减少 token 和噪音。

### 3. `get_system_prompt()`：避免重复组装

**源码位置**：`s10_system_prompt/code.py:71-92`

```python
def get_system_prompt(context: dict) -> str:
```

逻辑：

1. 用 `json.dumps(context, sort_keys=True, ensure_ascii=False, default=str)` 序列化 context
2. 生成稳定的 `key`
3. 如果 key 和上次一致，直接返回 `_last_prompt`
4. 否则重新调用 `assemble_system_prompt()`

为什么不用 Python 的 `hash()`：

- `hash()` 有进程随机化，不稳定
- 遇到嵌套 dict/list 不适合直接做缓存键

这个缓存解决的是：**同一进程内，context 没变时不要重复拼字符串。**

它**不是** Claude Code 生产版的 API prompt cache。生产版还会进一步把静态 section 和动态 section 分块，让稳定前缀命中更高层的缓存。

### 4. `update_context()`：prompt 依据真实世界，不依据猜测

**源码位置**：`s10_system_prompt/code.py:156-167`

```python
def update_context(context: dict, messages: list) -> dict:
```

当前它返回三个字段：

- `enabled_tools`
- `workspace`
- `memories`

其中 `memories` 的判断逻辑是：

```python
if MEMORY_INDEX.exists():
    content = MEMORY_INDEX.read_text().strip()
    if content:
        memories = content
```

也就是：

- 文件不存在 → 不加载 memory
- 文件存在但为空 → 也不加载
- 文件存在且有内容 → 才加载

**设计意图**：prompt 的内容取决于真实环境状态，而不是对消息做模糊猜测。

### 5. `agent_loop()`：每轮工具后重新评估 context

**源码位置**：`s10_system_prompt/code.py:172-197`

```python
def agent_loop(messages: list, context: dict):
    system = get_system_prompt(context)
    while True:
        response = client.messages.create(...)
        ...
        context = update_context(context, messages)
        system = get_system_prompt(context)
```

注意这里不是“每轮无脑重组装”，而是：

- 每轮工具执行后重新评估真实状态
- 再通过 `get_system_prompt()` 决定是否需要重组装

典型场景：

1. 第一轮没有 `.memory/MEMORY.md`
2. 模型调用 `write_file` 创建了 `.memory/MEMORY.md`
3. 工具执行完后 `update_context()` 发现 memory 存在了
4. 下一轮 `get_system_prompt()` 检测到 context 变化，重组装 prompt
5. memory section 自动出现

这就是“运行时组装”的真正含义：**不是启动时决定一次，而是状态变了就变。**

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| section 数量 | 4 个 | 多个静态 + 多个动态 section |
| 返回形式 | 一个字符串 | `string[]` section 数组 |
| memory 注入 | 直接拼进 system prompt | system prompt 放 memory section；详细内容按体系分层注入 |
| 缓存层级 | 进程内字符串缓存 | memoize + section cache + API cache |
| 动态 section | 只有 memory | memory、language、output_style、mcp、token_budget 等 |

### 生产版的关键增量

1. **静态/动态分界更明确**
   Claude Code 会通过 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 分隔稳定部分和易变部分，让稳定前缀命中 API prompt cache。

2. **动态 section 不止 memory**
   生产版会根据实际状态决定是否加载：
   - memory
   - language
   - output_style
   - mcp instructions
   - token_budget
   - brief 等

3. **MCP section 是高波动内容**
   因为 MCP server 可能在轮次间连接和断开，这类 section 不能当稳定前缀处理。

4. **缓存不只是省 CPU**
   教学版缓存只是避免重复字符串拼接；生产版缓存的真正价值是降低 token 成本和提升响应速度。

### 为什么生产版要这样设计？

1. **为什么要拆 section？**
   因为 prompt 不是一段文案，而是一组职责不同、变化频率不同的约束。把高频变化和低频变化拆开，才能缓存。

2. **为什么按“真实状态”组装，而不是按消息关键词？**
   关键词会误判。用户说 “别用 memory” 不代表当前没有记忆文件；用户没提工具名，也不代表工具不存在。prompt 应反映系统状态，不是聊天表面文本。

3. **为什么要稳定前缀？**
   API prompt cache 的核心前提就是前缀稳定。把易变内容混进前缀，会把整段缓存命中率打掉。

4. **为什么教学版直接把 memory 内容拼进 system，而 s09 说内容放 user turn？**
   因为 s10 这一章的重点是“prompt 组装机制”，不是完整复刻生产版的缓存策略。教学版故意缩小模型，让你先看懂 section 化和按需组装。

---

## 思维导图

```text
System Prompt Assembly
├── 核心问题：prompt 越来越长，硬编码不可维护
├── 核心方案：分段 + 按需加载 + 缓存
├── 分段
│   ├── identity
│   ├── tools
│   ├── workspace
│   └── memory
├── 状态来源
│   └── update_context() 读取真实运行状态
├── 组装
│   └── assemble_system_prompt(context)
├── 缓存
│   └── get_system_prompt(context)
│       ├── json.dumps 生成稳定 key
│       └── context 不变 → cache hit
└── 关键约束
    ├── 加载依据是真实状态，不是关键词
    ├── 稳定 section 要尽量稳定
    └── 本地字符串缓存 ≠ API prompt cache
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. `PROMPT_SECTIONS` 解决的是哪类问题？为什么不直接继续往一个大字符串里追加？
2. `assemble_system_prompt()` 和 `update_context()` 分别负责什么？
3. 为什么 `get_system_prompt()` 用 `json.dumps` 而不是 `hash()`？
4. `.memory/MEMORY.md` 创建前后，system prompt 会发生什么变化？

### 思考题（需要推理的）

5. 如果把所有 section 都始终加载，会有什么实际代价？
6. 如果 `update_context()` 通过“最近消息是否出现 memory 字样”来决定是否加载 memory，会出什么错？
7. 如果 section 的顺序不稳定，即使内容一样，只是顺序不同，会对缓存产生什么影响？
8. 如果工具列表在运行时变化，而 prompt 还保留旧的 tools section，会造成什么行为偏差？

### 实操练习（动手验证的）

9. 运行 `python s10_system_prompt/code.py`，先执行 `Read the file README.md`，观察终端是否打印 `[assembled] sections: identity, tools, workspace`。
10. 连续再发一次普通请求，观察是否出现 `[cache hit] system prompt unchanged`。
11. 让它创建 `.memory/MEMORY.md`，再发一轮请求，观察 `[assembled] sections:` 是否新增 `memory`。
12. 手动修改 `PROMPT_SECTIONS["tools"]` 的文本，再运行程序，观察缓存命中行为是否符合预期。

### 挑战题（连接其他章节的）

13. s09 的 memory 系统为什么会逼着 s10 改造 system prompt，而不是继续沿用硬编码字符串？
14. s08 的 compact 会压缩 messages，但不会直接压缩 system prompt。为什么 system prompt 仍然必须控制体积？
15. 预想 s11 Error Recovery：如果 API 调用失败后要重试，system prompt 的缓存能帮上什么忙，帮不上什么忙？

---

## 与下一章的桥梁

**s10 解决了**：prompt 不再是写死的大字符串，而是可以按状态组装、可缓存、可维护的结构。

**但下一步问题是**：即使 prompt 组装得再好，API 调用还是会失败。429、529、`prompt_too_long`、`max_tokens` 截断都不是例外，而是常态。

→ **s11 Error Recovery**：把失败当正常路径设计，分别走重试、升配、压缩、续写等恢复分支。

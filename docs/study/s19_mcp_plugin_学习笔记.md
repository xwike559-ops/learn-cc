# s19 MCP Plugin 学习笔记

## 本章定位

- **一句话**：外部工具通过 MCP 标准协议接入，Agent 运行时发现并调用，不需要知道工具是谁写的
- **前置依赖**：s10 System Prompt（工具池变化需要重组装 prompt）、s18 全部前置能力
- **后续衔接**：s20 Comprehensive（MCP 是最后一个新机制，s20 把所有机制合回一个 harness）

---

## 核心问题

s01 到 s18，Agent 的所有工具都是手写的。每个工具的输入验证、执行逻辑、错误处理，都是一行行代码。

如果要接入 3 个外部服务——Jira API、自建部署系统、Notion 知识库——每个都要重写一套工具代码。

**需要一个标准协议：外部服务只要实现它，Agent 就能直接调用。**

---

## 一句话结论

> MCP 定义 `tools/list`（发现）+ `tools/call`（调用）协议；Agent 端 connect 后用 `mcp__{server}__{tool}` 命名空间组装进工具池。

---

## 关键变化对比表

| 组件 | 之前 (s18) | 之后 (s19) |
|------|-----------|-----------|
| 工具来源 | 全部手写 builtin | 手写 + MCP 外部工具动态发现 |
| 工具池 | 固定 BUILTIN_TOOLS | assemble_tool_pool 动态组装 |
| 名称安全 | 无 | normalize_mcp_name 规范化 |
| 新类型 | — | MCPClient 类 |
| 命名空间 | — | mcp\_\_server\_\_tool 避免冲突 |
| 工具描述 | 无标注 | (readOnly)/(destructive) 标注 |
| prompt 缓存 | 有 | 去掉——工具池动态变化后缓存失效 |
| Lead 工具 | 17 | 18 (+ connect_mcp) |

---

## 代码导读

### MCP 接入总览

```text
connect_mcp("docs")
  → MCPClient("docs") 连接 server
  → tools/list 发现工具: [search, create_page]
  ↓
assemble_tool_pool()
  → BUILTIN_TOOLS + mcp__docs__search + mcp__docs__create_page
  ↓
LLM 看到新工具 → 调用 mcp__docs__search(query="agent loop")
  → MCPClient.call_tool("search", {query: "agent loop"})
  → server 处理 → 返回结果
```

### 1. MCPClient：发现 + 调用

**源码位置**：`s19_mcp_plugin/code.py`

```python
class MCPClient:
    def __init__(self, name):
        self.name = name
        self.tools: list[dict] = []
        self._handlers: dict[str, callable] = {}

    def register(self, tool_defs, handlers):
        """模拟 tools/list 发现。"""
        self.tools = tool_defs
        self._handlers = handlers

    def call_tool(self, tool_name, args):
        """模拟 tools/call 调用。"""
        handler = self._handlers.get(tool_name)
        if not handler:
            return f"MCP error: unknown tool '{tool_name}'"
        return handler(**args)
```

教学版用 Python 函数模拟 server。真实版通过 stdio JSON-RPC 与子进程通信。

### 2. connect_mcp：连接 + 发现

```python
def connect_mcp(name: str) -> str:
    if name in mcp_clients:
        return f"Already connected"
    factory = MOCK_SERVERS.get(name)
    if not factory:
        return f"Unknown server '{name}'. Available: ..."
    mcp_client = factory()
    mcp_clients[name] = mcp_client
    return f"Connected. Discovered: ..."
```

连接后工具立即可用。

### 3. normalize_mcp_name：名称规范化

```python
_DISALLOWED_CHARS = re.compile(r'[^a-zA-Z0-9_-]')

def normalize_mcp_name(name: str) -> str:
    return _DISALLOWED_CHARS.sub('_', name)
```

所有非 `[a-zA-Z0-9_-]` 字符替换为 `_`。防止特殊字符导致冲突或注入。

### 4. assemble_tool_pool：组装统一工具池

```python
def assemble_tool_pool():
    tools = list(BUILTIN_TOOLS)
    handlers = dict(BUILTIN_HANDLERS)
    for server_name, mcp_client in mcp_clients.items():
        safe_server = normalize_mcp_name(server_name)
        for tool_def in mcp_client.tools:
            safe_tool = normalize_mcp_name(tool_def["name"])
            prefixed = f"mcp__{safe_server}__{safe_tool}"
            tools.append(...)
            handlers[prefixed] = lambda **kw: mcp_client.call_tool(...)
    return tools, handlers
```

前缀 `mcp__{server}__{tool}` 确保不同 server 的同名工具不冲突。

### 5. 无缓存：工具池动态变化

```python
def agent_loop(messages, context):
    tools, handlers = assemble_tool_pool()  # 每次重新构建
    ...
    if any(b.name == "connect_mcp" ...):
        tools, handlers = assemble_tool_pool()  # 连接后重建
```

s10 起的 prompt cache 在这里去掉了——`connect_mcp` 后工具池变了，缓存会导致模型看不到新工具。

### 6. MCP 工具权限标注

教学版在 description 中标注 `(readOnly)` 或 `(destructive)`。CC 生产版用 tool annotations 结构体让权限系统自动判断。

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| Transport | mock handler | 6 种（stdio, sse, http, ws, sse-ide, sdk） |
| 认证 | 无 | OAuth 2.0 + PKCE + 自动刷新 |
| 权限 | description 文本标注 | tool annotations + 独立权限系统 |
| 反向通知 | 无 | Channel 通知（server 向 Agent 推消息） |
| 配置优先级 | 直接传 server name | claude.ai < plugin < user < project < local |
| 命名规则 | mcp\_\_server\_\_tool | 一致 |
| 工具池排序 | 混排 | 内置和 MCP 分开排序（保护缓存断点） |
| 错误处理 | try/except | 终局性错误分类 + 重连 + SIGINT→SIGTERM→SIGKILL |

### 生产版的关键增量

1. **6 种 Transport**
   stdio（跨平台默认）、sse（HTTP SSE）、http（Streamable HTTP）、ws（WebSocket）、sse-ide（IDE 内嵌）、sdk（进程内）。

2. **OAuth 2.0 + PKCE 认证**
   本地回调服务器接收授权码。令牌持久化到系统安全存储（macOS Keychain 等）。过期前 5 分钟自动刷新。

3. **Channel 反向通知**
   Server 可以向 Agent 推消息（通过 `notifications/claude/channel`）。Agent 被 SleepTool 唤醒处理。

4. **配置优先级**
   `claude.ai 连接器 < plugin < user settings < project .mcp.json < local settings`。企业 managed-mcp.json 完全排除其他配置。

5. **连接生命周期错误处理**
   终局性错误连续 3 次 → 关闭 + 重连。401 → McpAuthError → 触发重认证。Stdio 断连按 SIGINT→SIGTERM→SIGKILL 顺序杀进程。

6. **工具池排序**
   内置工具和 MCP 工具分开排序。原因：CC 在最后一个内置工具之后放全局缓存断点，混排会破坏。

---

## 思维导图

```text
MCP Plugin
├── 核心问题：每个外部服务都要重写工具代码
├── 核心方案：标准协议（tools/list + tools/call）
├── MCPClient
│   ├── register: 发现工具（模拟 tools/list）
│   └── call_tool: 调用工具（模拟 tools/call）
├── 连接
│   ├── connect_mcp(name) → 工厂创建 client
│   └── 连接后工具立即可用
├── 工具池组装
│   ├── assemble_tool_pool: builtin + MCP
│   ├── 命名: mcp__{server}__{tool}
│   └── normalize_mcp_name: 规范化非法字符
├── 与 prompt 的关系
│   ├── connect 后重建工具池
│   └── 去掉 prompt cache（工具池动态变化）
├── 权限标注
│   ├── (readOnly) / (destructive) 文本标注
│   └── CC: tool annotations 结构体
└── 关键约束
    ├── 前缀命名防冲突
    ├── 教学版只给 Lead（队友不可用）
    └── mock handler ≠ 真实 JSON-RPC
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. MCP 的两个核心操作是什么？分别做什么？
2. `mcp__{server}__{tool}` 命名为什么要用双下划线分隔？
3. connect_mcp 之后为什么要重建工具池？不重建会怎样？
4. normalize_mcp_name 规范化了什么？为什么需要？

### 思考题（需要推理的）

5. 如果两个 MCP server 提供了同名工具（都叫 `search`），命名空间能解决冲突吗？
6. 教学版去掉了 prompt cache。有没有办法既支持动态工具又保留缓存？
7. MCP 工具只给 Lead，队友用不了。如果队友也需要调外部 API 怎么办？
8. 如果 MCP server 在执行过程中断连了，Agent 会怎样？教学版处理了吗？

### 实操练习（动手验证的）

9. 运行 `python s19_mcp_plugin/code.py`，连接 docs server，搜索内容。
10. 连接两个 server，观察工具池中是否同时有两个 server 的工具。
11. 观察工具名是否带 `mcp__` 前缀。
12. 尝试连接不存在的 server，观察错误信息。

### 挑战题（连接其他章节的）

13. s10 的 system prompt 组装需要包含 MCP 工具描述吗？动态 section 怎么处理？
14. s08 的 compact 会压缩 MCP 工具的调用结果吗？大结果会被 tool_result_budget 处理吗？
15. 如果 MCP server 提供了一个"删除所有文件"的 destructive 工具，s04 的权限系统怎么拦截？

---

## 与下一章的桥梁

**s19 解决了**：外部工具通过标准协议接入，Agent 不需要为每个服务重写代码。

**但留下的问题**：前 19 章每章只加一个机制。真实 Agent 不会这样拆开运行。工具、权限、hooks、记忆、压缩、后台、cron、团队、worktree、MCP 这些机制应该挂在同一个循环上。

→ **s20 Comprehensive Agent**：把前 19 章的机制合回一个完整 harness。机制很多，循环一个。

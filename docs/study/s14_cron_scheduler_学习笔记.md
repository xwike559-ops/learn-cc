# s14 Cron Scheduler 学习笔记

## 本章定位

- **一句话**：独立调度线程按 cron 表达式判断时间，到点把任务塞进队列，Agent 空闲时自动执行
- **前置依赖**：s13 Background Tasks（后台执行的概念，daemon 线程模式）
- **后续衔接**：s15 Agent Teams（单 Agent 调度完备了，下一步是多 Agent 组队）

---

## 核心问题

s13 让 Agent 能后台执行慢操作，但所有操作仍然是手动触发的。"每天早上 9 点跑测试"、"每 30 分钟检查 CI 状态"，这些周期性任务不该需要人每次来推。

**需要一个闹钟：设好时间，到点自动响，不管你在干什么。**

---

## 一句话结论

> 调度线程每秒轮询 cron 表达式，时间匹配时把 job 入队；queue processor 在 Agent 空闲时交付；agent_loop 从队列消费并执行。

---

## 关键变化对比表

| 组件 | 之前 (s13) | 之后 (s14) |
|------|-----------|-----------|
| 触发方式 | 用户手动 | 调度线程自动入队 |
| 新类型 | — | CronJob (id, cron, prompt, recurring, durable) |
| 新函数 | — | cron_matches, validate_cron, schedule_job, cancel_job, cron_scheduler_loop, queue_processor_loop |
| 新存储 | — | .scheduled_tasks.json（durable 任务持久化） |
| 线程 | 后台执行线程 | + 调度线程（1s 轮询）+ queue processor 线程 |
| 新工具 | 8 | + schedule_cron, list_crons, cancel_cron (11) |

---

## 代码导读

### 四层模型

```text
┌─────────────────────────────────────────────────┐
│ Scheduler Thread (daemon, 每秒轮询)              │
│   cron_matches(job.cron, now)?                   │
│     Yes → cron_queue.append(job)                 │
└─────────────────────────────────────────────────┘
                    ↓ cron_queue
┌─────────────────────────────────────────────────┐
│ Queue Processor Thread (daemon, 200ms 轮询)      │
│   队列非空 && Agent 空闲?                         │
│     Yes → agent_lock.acquire → run_agent_turn    │
└─────────────────────────────────────────────────┘
                    ↓ consume
┌─────────────────────────────────────────────────┐
│ agent_loop (消费端)                              │
│   consume_cron_queue() → 注入 "[Scheduled] ..."  │
│   → LLM → 工具执行 → 结果                       │
└─────────────────────────────────────────────────┘
```

生产者（调度线程）、交付者（queue processor）和消费者（agent_loop）通过队列和锁解耦。

### 1. CronJob 数据结构

```python
@dataclass
class CronJob:
    id: str
    cron: str        # "0 9 * * *"
    prompt: str      # 触发时注入的消息
    recurring: bool  # True=周期性，False=一次性
    durable: bool    # True=写磁盘，跨重启
```

### 2. cron_matches：五段式匹配

**源码位置**：`s14_cron_scheduler/code.py`

标准 cron 五段：分钟、小时、日、月、星期。

关键语义：分钟/小时/月必须全部匹配；日（DOM）和星期（DOW）同时被约束时，任一匹配即可（OR 语义）。

```python
def cron_matches(cron_expr: str, dt: datetime) -> bool:
    # 分钟、小时、月必须全匹配
    if not (m and h and month_ok):
        return False
    # DOM 和 DOW 同时约束时用 OR
    if dom_unconstrained and dow_unconstrained:
        return True
    if dom_unconstrained:
        return dow_ok
    if dow_unconstrained:
        return dom_ok
    return dom_ok or dow_ok
```

支持的语法：`*`、`*/N`（步进）、`N`（固定值）、`N-M`（范围）、`N,M,...`（列表）。

### 3. 调度线程：独立于 agent_loop

**源码位置**：`s14_cron_scheduler/code.py`

```python
def cron_scheduler_loop():
    while True:
        time.sleep(1)
        now = datetime.now()
        minute_marker = now.strftime("%Y-%m-%d %H:%M")
        with cron_lock:
            for job in list(scheduled_jobs.values()):
                if cron_matches(job.cron, now):
                    if _last_fired.get(job.id) != minute_marker:
                        cron_queue.append(job)
                        _last_fired[job.id] = minute_marker
                    if not job.recurring:
                        scheduled_jobs.pop(job.id, None)
```

关键设计：
- **date-aware minute_marker** (`"YYYY-MM-DD HH:MM"`)：同一分钟不重复触发，跨天不会跳过
- **单 job try/except**：一个坏 job 不会拖垮整个调度线程
- **一次性任务**：触发后自动从 scheduled_jobs 删除
- **独立于 agent_loop**：即使没有用户输入，调度器也在检查

### 4. Queue Processor：交付端

```python
def queue_processor_loop():
    while True:
        time.sleep(0.2)
        if not has_cron_queue():
            continue
        if not agent_lock.acquire(blocking=False):
            continue  # Agent 正忙，等下一轮
        try:
            run_agent_turn_locked()
        finally:
            agent_lock.release()
```

用 `agent_lock` 判断 Agent 是否空闲——非阻塞 acquire，拿不到就跳过。

### 5. Durable vs Session-only

| | Durable | Session-only |
|---|---|---|
| 存储 | `.scheduled_tasks.json` | 内存 |
| 重启 | 下次启动恢复 | 进程关闭就没了 |
| 适用 | "每天跑测试" | "5 分钟后提醒我" |

**重要前提**：调度器在 Agent 进程内跑。进程关闭，调度停。Durable 只是任务定义持久化，下次启动才恢复触发。

---

## CC 源码深度剖析

### 教学版 vs 生产版

| 维度 | 教学版 | Claude Code 生产版 |
|------|--------|-------------------|
| 工具数 | 3 (schedule/list/cancel) | 3 (CronCreate/CronDelete/CronList) |
| 存储 | .scheduled_tasks.json | .claude/scheduled_tasks.json + .lock |
| 多实例 | 不处理 | .lock 文件防多 session 重复触发 |
| 抖动 | 无 | 重复性任务：期间 10%（上限 15min）确定性抖动 |
| 自动过期 | 无 | 7 天后自动过期 |
| job 上限 | 无 | MAX_JOBS = 50 |
| 触发注入 | 直接注入 messages | `enqueuePendingNotification(priority: 'later')` |
| 容量管理 | 无 | `workload: WORKLOAD_CRON` 低优先级 QoS |

### 生产版的关键增量

1. **抖动（防惊群）**
   - 重复性任务：触发延迟最多期间的 10%（上限 15 分钟），基于 task ID 的确定性哈希
   - 一次性任务：落在 `:00` 或 `:30` 时，最多提前 90 秒触发

2. **自动过期**
   重复性任务 7 天后自动过期，过期前最后一次触发后自动删除。

3. **文件锁防多实例**
   `.scheduled_tasks.lock` 文件，同项目的多个 session 只有锁持有者触发 durable 任务。

4. **Queue Processor**
   `useQueueProcessor.ts` 在无 query、无阻塞 UI、队列非空时自动触发。按优先级消费。

---

## 思维导图

```text
Cron Scheduler
├── 核心问题：周期性任务不该需要人每次推
├── 核心方案：调度线程 + 队列 + Agent 空闲时交付
├── 四层模型
│   ├── Scheduler: daemon 线程，每秒轮询
│   ├── Queue: cron_queue，调度写入
│   ├── Queue Processor: 空闲时交付
│   └── Consumer: agent_loop 消费执行
├── Cron 表达式
│   ├── 五段式：分 时 日 月 星期
│   └── DOM/DOW 同时约束时用 OR
├── 持久性
│   ├── Durable: .scheduled_tasks.json
│   └── Session-only: 内存，进程关闭就没
├── 防重复
│   └── minute_marker = "YYYY-MM-DD HH:MM"
└── 关键约束
    ├── 调度器独立于 agent_loop
    ├── 进程关闭 = 调度停止
    └── 单 job 异常不杀整个线程
```

---

## 学习检验

### 理解性问题（确认你读懂了）

1. 调度线程和 queue processor 分别负责什么？为什么要分成两个线程？
2. `minute_marker` 为什么用 `"YYYY-MM-DD HH:MM"` 而不是只用 `"HH:MM"`？
3. Durable 和 session-only 的区别是什么？Durable 能在进程关闭期间触发吗？
4. cron 表达式中 DOM 和 DOW 同时约束时为什么用 OR 而不是 AND？

### 思考题（需要推理的）

5. 如果调度线程 sleep 了 2 秒（而不是 1 秒），会漏掉某些分钟的触发吗？为什么？
6. queue processor 用 `agent_lock.acquire(blocking=False)`。如果改成 blocking=True 会怎样？
7. 一个 cron job 的 prompt 是 "run tests"，但测试要跑 3 分钟。如果每分钟触发一次，会怎样？
8. CC 为什么要给 cron 任务加抖动？如果不加，高并发用户会怎样？

### 实操练习（动手验证的）

9. 运行 `python s14_cron_scheduler/code.py`，注册一个每 2 分钟触发的任务，观察自动触发。
10. 不输入任何 prompt，等 2 分钟，观察 queue processor 是否自动启动 agent_loop。
11. 注册一个一次性任务，观察触发后是否自动从列表中消失。
12. 检查 `.scheduled_tasks.json` 文件内容。

### 挑战题（连接其他章节的）

13. s08 的 compact 和 cron 触发的关系：如果 cron 触发时上下文已经很大了，会自动压缩吗？
14. s13 的后台任务和 s14 的 cron 能组合吗？比如"每小时触发一次全量测试（后台执行）"？
15. 预想 s15：如果有多个队友，cron 触发的任务应该由谁执行？Lead 还是某个队友？

---

## 与下一章的桥梁

**s14 解决了**：Agent 有了闹钟，按时间表自动触发任务，不需要人每次推。

**但下一步问题是**：一个 Agent 能做很多事了。但有些项目太大——重构整个后端涉及认证、数据库、API、测试。一个 Agent 的上下文窗口盖不住所有模块。

→ **s15 Agent Teams**：一个 Agent 不够，组队。持久队友 + 异步收件箱。

## Hi there 👋

### Python 后端

在读本科，2029 届，数据科学与大数据技术。

做过两类后端：一类贴着 GPU 和调度做推理服务，一类贴着任务可靠性做抓取与通知。

---

## 在做的

**xunyuan** · 构思中

下一个项目，一个 web 软件。等有能跑的东西再摆到主页上——不想挂空壳。


---

## 做完的

| 项目 | 做什么 | 值得看的点 |
|---|---|---|
| [**LoRAServe**](https://github.com/Moistwood/LoRAServe) | 单卡多租户 LoRA 推理与微调平台，OpenAI 兼容 API（Qwen2.5-0.5B / RTX 4060 8GB） | 自研分页 KV Cache、连续批处理与 Triton SGMV 多 LoRA 融合，连续批处理 35.92 → 179.90 tok/s（5.01×）；FastAPI + PostgreSQL + Redis 做多租户配额、幂等与 SSE；QLoRA 训练—评测—上线闭环，留出集 score 0.1409 → 0.9778 |
| [**Observer**](https://github.com/Moistwood/Observer) | 多 worker 站点变更检测与告警：抓取 → 快照 → 差分 → 邮件 | 基于 PostgreSQL 行锁租约的调度（`SKIP LOCKED`）、outbox 通知状态机与退避重试、重定向逐跳 SSRF 校验、条件请求与流式读取；Prometheus 指标 + Docker Compose 编排，25 项测试 |
| [**ClipNest**](https://github.com/Moistwood/ClipNest) | Windows 剪贴板历史工具，纯本地，一行网络代码都没有 | SQLite FTS5 trigram 中文全文搜索；双连接 WAL + `busy_timeout` 错开读写线程；PySide6 + PyInstaller；推 tag 自动出 Release |
| [**C-Algorithm-Bootcamp**](https://github.com/Moistwood/C-Algorithm-Bootcamp) | C++ 算法训练 + 在线评测，51 个专题 / 80 道题 | FastAPI + SQLAlchemy 2 + Pydantic 2，18 张表；判题走进程沙箱，限内存、超时杀整棵进程树；每题另挂 3 组不下发的隐藏测试点 |

---

## 手上有的

**语言** — Python（主力）· SQL · C++ · JavaScript

**数据** — PostgreSQL · SQLite（WAL、FTS5）· Redis · 事务、索引与一致性 · 抓取与解析

**服务** — FastAPI · SQLAlchemy · Pydantic · 鉴权与租户隔离 · asyncio / SSE · 任务队列与租约调度 · Prometheus

**AI 工程** — PyTorch · Transformer 推理 · 分页 KV Cache 与连续批处理 · LoRA / QLoRA · Triton kernel

**交付** — Git · GitHub Actions · Docker Compose · PyInstaller

---

## 现在

- **xunyuan** 构思中
- 备赛：CACC 算法能力大赛区域赛
- 在补：数据结构与算法

---

这个页面上的仓库都是自己写的，没有 fork 别人的项目充数。不放心可以直接翻 commit 记录。

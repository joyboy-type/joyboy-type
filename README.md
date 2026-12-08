# Hi, I'm Zhang Man (`joyboy-type`) 👋

对外经济贸易大学人工智能专业本科生（GPA 3.6/4.0，专业前 10%，国家奖学金），专注 **AI Agent 应用开发、混合检索（Hybrid RAG）、Text2SQL 与 Python 后端工程落地**。

我习惯在每个项目里保留**可复现的消融实验、安全红队测试、失败 Badcase 与工程取舍**，而不只做停留在 Notebook 里的演示 Demo。

---

## Featured AI Agent Engineering Projects

### 1. [deep-research-rag](https://github.com/joyboy-type/deep-research-rag) — 混合检索与深度研究（DeepResearch）问答后端
`Python` · `FastAPI` · `Asyncio` · `LangGraph` · `MCP` · `Qdrant` · `Redis` · `vLLM` · `Docker`

- **表格保真解析 & Parent-Child 分块**：基于 `Docling` 保留复杂 PDF 表格结构，小块（256 tokens）检索、大块（1024 tokens）回溯生成；
- **多路混合召回 + 精排 + 同源去重**：`Asyncio` 并发调度 `BGE-M3`（Qdrant）与 `BM25` 检索，经 `RRF` 融合、`BGE-Reranker-v2-m3` 精排与同源去重；
- **有状态编排 & MCP 解耦**：`LangGraph` 实现“意图路由 → 并发检索 → 充分性校验 → 改写补搜（3 轮硬熔断）”，`MCP` 拆分工具并做超时隔离，`Redis Checkpointer` 支持断点恢复；
- **可复现实测（RTX 4090，HotpotQA `N=150`，1,490 篇文章）**：
  - `Context Recall@5`：**87.67% → 94.33%（+6.66 pp）**
  - `Both-Hops Recall@5`：**76.00% → 88.67%（+12.67 pp）**，`MRR@5` 达 **0.9900**
  - FastAPI SSE 10 并发流式压测 **100% 成功 / 0% 错误率**，29 项自动化测试全通过，支持 `docker-compose` 一键启动。

### 2. [text2sql-sandbox-agent](https://github.com/joyboy-type/text2sql-sandbox-agent) — 自然语言数据分析智能体（Text2SQL 与隔离沙箱自愈系统）
`Python` · `FastAPI` · `LangGraph` · `SQLGlot` · `PostgreSQL 16` · `Redis` · `Docker`

- **动态 Schema Linking**：面向 28 张关联表（12 张 BI 表 + 16 张 Spider `sakila_1` 表），离线索引 DDL、低基数枚举字典与 Golden SQL，动态召回 Top-K 表并做 1-Hop 外键桥接；
- **纵深防御 SQL 安全与报错自愈**：PostgreSQL 独立只读账号（10s 超时）+ `SQLGlot` AST 静态拦截，对 22 类高危攻击实现 **22/22（100%）拦截**并自动补全 `LIMIT`；`LangGraph` 报错自愈状态机支持最多 3 轮重试与**重复错误 SHA-256 哈希熔断**；
- **隔离沙箱 & 防串数据语义缓存**：禁外网、限内存与超时的隔离 Python 沙箱输出统计摘要与 ECharts 配置（通过外网阻断、死循环强杀与 300MB 内存爆破验证）；`Redis db1` 语义缓存叠加年份/地区/指标槽位强校验；
- **可复现实测（RTX 4090 `Qwen3-8B` + PostgreSQL 16 + Redis）**：
  - 32 条多表查询平均 Prompt：**2,578 → 974 tokens（-62.22%）**
  - 多表执行准确率（EX）：**46.88% → 65.62% → 68.75%（总计 +21.88 pp）**
  - Redis 语义缓存热查询延迟：**29.28 ms → 0.20 ms（148× 加速）**，6 类槽位对抗 **100% 防误命中**，74 项自动化测试全绿。

---

## Other Selected Project

### [MuseLens](https://github.com/joyboy-type/MuseLens)
本地优先的多模态图片搜索与智能整理系统（`React + TypeScript + FastAPI + PyTorch + SigLIP2 + SQLite`），支持中英文与以图搜图及可复现评测。[在线体验](https://sinbaby-muselens.ms.show) · [技术复盘](https://github.com/joyboy-type/MuseLens/blob/main/docs/PROJECT_STORY_CN.md)

---

## Research & Working Papers (2027)

- **Model-Native Meaning for Real-World AI Data Quality Understanding** — 4th Author, *AAAI 2027 Under Review (Author Response)*
- **Reliability-Aware Sample Governance for Reducing Clean-Sample Suppression under Noisy Labels** — 2nd Author, *ICASSP 2027 Under Review*
- **AGET: Authority-Gated Evidence Topology for Conflict Governance in Multi-Document RAG** — 4th Author, *ICASSP 2027 Under Review*

---

## Contact

- Email: `1931669916@qq.com`
- Open to **AI Agent / LLM Application Engineering Internships (Python)** — Beijing / Remote, 5 days/week, 3–6 months.

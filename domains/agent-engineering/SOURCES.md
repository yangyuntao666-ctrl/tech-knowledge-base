# Agent 工程资料索引

以下是前期整理的候选来源，保留以便逐模块研究。此次规划调整未重新逐条打开或核验这些链接；正式研究时必须复核可访问性、归属、日期、版本和具体结论的支持证据，必要时修正或删除。登记不等于精读或验证。活跃仓库内容会变化，深入研究时记录实际版本。

| 原路线编号（历史参考） | 候选资料 / 项目 | 研究重点 |
| --- | --- | --- |
| 01 | [Anthropic: Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) | Workflow 与 Agent 选择；经典原理与历史实现区分 |
| 01 | [OpenAI: Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) | 运行循环和上下文 |
| 01/05 | [Pi](https://github.com/earendil-works/pi) | 开源运行时及模型接口 |
| 02 | [Anthropic: Effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | 上下文管理 |
| 02 | [Anthropic: The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) | 记忆机制，2026-11-06 |
| 03 | [Anthropic: Writing effective tools](https://www.anthropic.com/research/writing-tools-for-agents) | 工具设计与评估 |
| 03 | [Anthropic: Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) | 工具上下文成本 |
| 04 | [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | 跨上下文任务延续 |
| 04/06 | [Anthropic: Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps) | 长任务执行和评估 |
| 05 | [OpenAI: Unlocking the Codex harness](https://openai.com/index/unlocking-the-codex-harness/) | App Server 与运行时 |
| 05 | [OpenAI: Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform) | Agent 内核与业务集成 |
| 05 | [DeepSeek Harness 源码](https://github.com/deepseek-ai/deepseek-harness) / [架构文档](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md) | 插件化与模块边界；以实际版本为准 |
| 06 | [Anthropic: Multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) | 多 Agent 协作及工程成本 |
| 07 | [Anthropic: Demystifying evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | 评估体系 |
| 07 | [OpenAI: Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/) | 安全执行与隔离，2026-11-18 |
| 02/07 | [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) | 渐进式知识加载、工程约束与反馈 |

当前模块编号以 [ROADMAP.md](ROADMAP.md) 为准，后续按实际研究重新关联；未复核的第三方解读、论文及具体版本接口暂不收入正式索引，后续按主题核验补充。持续关注重要架构变化、实际故障、设计取舍和可迁移方案，不追求无意义的资料数量。

## 模块 01 已核验来源

[模块 01 证据索引与质检记录](modules/01-agent-runtime/EVIDENCE.md)：2026-12-05，14 组来源，涵盖官方工程文章、公开架构文档、Pi 源码、SDK 运行规则、ReAct 论文摘要及公开故障报告。证据边界、版本限制和排除项详见该记录。其他候选来源不因本次研究自动视为已核验。

## 模块 02 已核验来源

[模块 02 证据索引与质检记录](modules/02-task-planning/EVIDENCE.md)：2026-12-05，18 组证据及一项补充阅读。涵盖 Codex Goals 与公开续接模板、Claude Code、DeepSeek 规划/Todo 包、Anthropic 与 Cursor 工程实验、LangChain 规划策略及 Deep Agents 0.7.0 固定提交、规划研究论文与公开问题报告。已区分当前实现、历史资料、预印本、正式会议论文与未复现故障。其他候选来源仍按相关模块复核。

## 模块 03 已核验来源

[模块 03 证据索引与质检记录](modules/03-context-engineering/EVIDENCE.md)：2026-12-05，23 组来源。涵盖 Codex、Claude Code/Claude API、DeepSeek Harness、Pi、Deep Agents、Agent Skills 规范、经典长上下文与检索研究、JetBrains 工程实验、2026 年正式论文摘要和近期压缩预印本，以及 Codex 公开故障报告。明确区分缓存、裁剪、摘要、卸载与原生压缩，记录分支版本限制、未复现实验及公开故障的证据边界。其他模块的候选来源仍需按专题复核。

## 模块 04 已核验来源

[模块 04 证据索引与质检记录](modules/04-memory-knowledge/EVIDENCE.md)：2026-12-05，20 组来源。涵盖 Codex 两阶段记忆管线与读写模板、Claude Code、Anthropic 2026 年 11 月记忆研究、LangChain、Letta、Mem0、Graphiti/Zep、DeepSeek 官方会话架构及明确标识的社区记忆插件、RAG/GraphRAG、LongMemEval、MemoryAgentBench、LoCoMo、MemoryDojo、MemSecBench、HEAMS 和公开功能请求。区分原始事实、经验、派生索引、权威规则与用户画像；记录版本及未实测限制。其他候选来源仍按对应专题核验。

## 模块 05 已核验来源

[模块 05 证据索引与质检记录](modules/05-tools-extensions/EVIDENCE.md)：2026-12-05，19 组来源证据。涵盖 MCP 2026-07-28 当前规范及 2025-11-25 历史对照、Tasks 扩展、SDK 迁移入口、OpenAI/Anthropic 工具设计与动态发现、Agent Skills、Codex/Claude Code Hooks 与插件、DeepSeek Harness 工具注册与执行边界、Pi 动态工具示例、BFCL、2026 年工具发现研究及公开故障报告。明确协议版本、产品能力和通用工程策略的区别；未运行的方案与故障均注明限制。

## 模块 06 已核验来源

[模块 06 证据索引与质检记录](modules/06-long-running-state/EVIDENCE.md)：2026-12-05，18 组来源。涵盖 Codex App Server 与 Goals、Anthropic 长任务及 Managed Agents、DeepSeek 会话持久化与 checkpoint policy、LangGraph Checkpointers/Interrupts/Time Travel、Temporal 持久执行与版本控制、Claude Agent SDK 会话及文件恢复、三条公开故障记录及 2026 年 8–11 月恢复研究。重点区分接纳与持久确认、会话与环境、不同重放语义、未确认副作用与当前权限；明确版本、未复现及非独立审核限制。

## 模块 07 已核验来源

[模块 07 证据索引与质检记录](modules/07-fault-tolerance/EVIDENCE.md)：2026-12-05，19 组来源。涵盖 HTTP RFC 9110、AWS 幂等及退避、Google SRE、Azure 熔断/隔离/补偿模式、Stripe 幂等契约、OpenAI/Claude API 与 SDK、DeepSeek Harness 重试机制、Codex 重试及传输回退源码、LangGraph/Temporal 容错、公开故障记录及 2026 年工具异常恢复与失败透明研究。明确区分请求重试、语义修复、结果对账和业务补偿，记录版本及未实测限制。

## 模块 08 已核验来源

[模块 08 证据索引与质检记录](modules/08-security-governance/EVIDENCE.md)：2026-12-05，21 组来源（含增量复核新增 OWASP AI Agent Security Cheat Sheet 与 RFC 9700）。涵盖 Codex 2026-11-18 沙箱工程文章及官方历史安全公告、Claude Code 沙箱和权限、DeepSeek Harness 审批/沙箱与 SAFETY 声明、MCP 2026-07-28 授权规范、OWASP Agentic Top 10/LLM01/ASI04/ACS、NIST AI RMF、CaMeL、CapLite、自适应防御评估、AgentDojo 与公开安全研究。重点区分权限、审批、隔离、控制流及数据流；明确历史修复、内部训练事件、未实测和非独立审核边界。

## 模块 09 已核验来源

[模块 09 证据索引与质检记录](modules/09-multi-agent-orchestration/EVIDENCE.md)：2026-12-05，17 组来源。涵盖 Google Research Agent 扩展研究、NeurIPS 2025 MAST、Anthropic Research、OpenAI Agents SDK、Codex subagents、LangChain、Claude Code subagents/teams、DeepSeek Harness 委派与共享任务包、Cursor、Symphony、A2A v1.0.1 规范及发行记录、公开故障报告与 2026 年协作研究。区分任务可分解性、控制权、上下文及环境隔离、共享任务板与分布式协调、独立验收及总预算，记录版本差异与未实测限制。

## 模块 10 已核验来源

[模块 10 证据索引与质检记录](modules/10-model-routing-resource/EVIDENCE.md)：2026-12-07，20 组来源。包括 RouteLLM、FrugalGPT、RouterBench、LLMRouterBench、OpenAI 与 Claude API 的缓存/限流/批处理、LiteLLM Router、llama.cpp 量化、PagedAttention、vLLM APC 和指标设计、DistServe，以及两条公开性能问题。区分任务质量路由与部署路由、级联与故障回退、缓存语义、任务级总预算及有效吞吐；保留动态版本、未复现及非独立审核限制。

## 模块 11 已核验来源

[模块 11 证据索引与质检记录](modules/11-observability-diagnostics/EVIDENCE.md)：2026-12-07，23 组来源。涵盖 W3C Trace Context、OTel Trace/GenAI/采样/隐私/Collector、Prometheus、Google SRE、OpenAI Agents SDK、LangSmith、Langfuse、Temporal、ICML 2025 Who&When、ACL 2026 TraceElephant、2026 Who&When Pro 预印本及两条公开追踪故障报告。区分遥测与权威状态、采样与审计、异步关联与回放、诊断假设与已证实根因；记录动态版本、未复现及非独立审核限制。

## 模块 12 已核验来源

[模块 12 证据索引与质检记录](modules/12-evaluation-quality/EVIDENCE.md)：2026-12-07，20 组来源。涵盖 Anthropic Agent Evals、OpenAI 工作流评估与 Skills 实践、LangSmith、Inspect AI、MT-Bench、JudgeBench、2026 年 judge 偏差预印本、HumanEval、τ-bench/τ²-bench、Ragas、AgentDojo、SWE-bench 及 Verified/Pro 审计、Google SRE 灰度与 NIST AI RMF。区分业务验收与轨迹、元评估、随机可靠性、回归及生产质量治理，记录动态版本、未复现和非独立审核限制。

## 模块 13 已核验来源

[模块 13 证据索引与质检记录](modules/13-production-architecture/EVIDENCE.md)：2026-12-07，21 组来源。涵盖 Codex App Server、Anthropic Managed Agents、Symphony、Temporal、PostgreSQL 18、AWS Outbox/SQS、RabbitMQ、MCP 固定历史规范、Kubernetes 多租户/安全/扩缩/部署、Google SRE、AWS 灾备及 OpenAI 2026 年 6 月官方事故复盘。重点区分控制面与执行面、投递与业务确认、租约与 fencing、版本与状态兼容、备份与独立还原；记录未实测及非独立审核限制。

## 模块 14 已核验来源

[模块 14 证据索引与质检记录](modules/14-patterns-decisions/EVIDENCE.md)：2026-12-07，14 组外部来源（包含重读与新增）及前十三模块固定基线综合回读。涵盖 Anthropic Agent patterns/Research/Context/Managed Agents/Evals、Google 等 Agent scaling 研究、Google SRE simplicity、Fowler Monolith First、Nygard ADR、GDS、OpenAI Harness engineering、NIST AI RMF、AWS Outbox。明确模式与成熟度为综合建议、未重新审查全部历史外部来源、未实测及非独立审核限制。

## 模块 02 增量研究：目标漂移

2026-12-07：[Agent 目标漂移与持续目标保持](modules/02-task-planning/目标漂移与持续目标保持.md) · [证据附录 G01–G12](modules/02-task-planning/EVIDENCE.md)。12 组重读/新增来源，含 AIES 2025 目标漂移研究、COLM 2024、ICLR 2026、PushBench、Codex 固定源码及三条公开故障报告。未复现实验及故障，原模块 S 编号与发布历史保留。

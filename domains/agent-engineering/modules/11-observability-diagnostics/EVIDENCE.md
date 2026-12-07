# 模块 11 · 来源与质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md) · [专题来源索引](../../SOURCES.md)

核验日期：2026-12-07。本轮打开以下 23 组来源的文档正文、正式论文摘要/预印本网页或 GitHub issue 正文；动态页面的可访问快照可能滞后于实际当前版本。不是对所有 SDK 版本的逐项兼容性认证，也未运行真实观测平台或复现公开故障。

| ID | 原始出处与版本/日期 | 支持范围与证据边界 |
| --- | --- | --- |
| S01 | [OpenTelemetry Trace API](https://opentelemetry.io/docs/specs/otel/trace/api/)，动态规范页 | Span、属性、事件、Link、稳定操作名；不依赖某一语言 SDK 的具体接口 |
| S02 | [W3C Trace Context Level 1](https://www.w3.org/TR/2021/REC-trace-context-1-20211123/)，Recommendation，2021-11-23；本轮通过 [入口](https://www.w3.org/TR/trace-context/) 确认固定版本 | traceparent/tracestate HTTP 传播；不作为身份或业务幂等协议 |
| S03 | [OTel GenAI agent/framework spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md)，main 可见快照，Development | Agent/workflow/plan 调用及可选内容属性；未固定 commit，不能当稳定接口保证 |
| S04 | [OTel GenAI client spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md)，main 可见快照 | 生成操作、敏感内容 opt-in 等；按实际 SDK 版本映射 |
| S05 | [OTel GenAI metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md)，main 可见快照 | 模型/Agent/工具计量及工具耗时直方图；未保证全部 instrumentation 支持 |
| S06 | [OpenTelemetry Sampling](https://opentelemetry.io/docs/concepts/sampling/)，动态文档 | Head、Tail 及混合策略；具体 Collector 配置、数据丢失需验证 |
| S07 | [OTel Handling sensitive data](https://opentelemetry.io/docs/security/handling-sensitive-data/)，页面标注更新 2026-01-14 | 数据最小化、属性过滤、redaction/transform；处理器非完整防泄漏保证 |
| S08 | [OTel Baggage](https://opentelemetry.io/docs/concepts/signals/baggage/)，动态文档 | 跨请求传播及第三方泄漏风险；不得放敏感内容或作为授权 |
| S09 | [OTel Collector resiliency](https://opentelemetry.io/docs/collector/resiliency/)，动态文档 | 内存队列、重试、WAL 与丢失场景；不声称 exactly-once 或业务审计可靠 |
| S10 | [Prometheus Instrumentation](https://prometheus.io/docs/practices/instrumentation/)，动态文档 | 指标类型选择、label 基数和成本；不将示例基数阈值普遍硬编码 |
| S11 | [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)，经典 SRE 书章 | 四类黄金信号、症状与原因、尾延迟；Agent 语义质量是本文扩展 |
| S12 | [Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)，经典 Workbook 书章 | Burn rate、多窗口及低流量局限；具体阈值由业务定义 |
| S13 | [Google SRE: Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)，经典书章 | 症状、假设、检验和排障方法；本文 Agent 运行手册是综合建议 |
| S14 | [Google SRE: Postmortem Culture](https://sre.google/sre-book/postmortem-culture/)，经典书章 | 无责复盘与行动项；不代替安全事件处置或组织责任制度 |
| S15 | [OpenAI Agents Python SDK: Tracing](https://openai.github.io/openai-agents-python/tracing/)，动态 SDK 文档 | 内置 Trace、processor/exporter、敏感输入输出控制；未固定版本、需核对实际配置 |
| S16 | [LangSmith Observability concepts](https://docs.langchain.com/langsmith/observability-concepts)，动态文档 | run/trace/thread/trajectory、元数据及反馈；产品数据模型非通用标准 |
| S17 | [Langfuse OpenTelemetry integration](https://langfuse.com/integrations/native/opentelemetry)，动态文档 | OTLP 摄入、trace/observation 属性映射、过滤差异；未测试部署或兼容性 |
| S18 | [Temporal Workflow Execution](https://docs.temporal.io/workflow-execution)，动态文档 | 基于 Event History 的确定性 workflow replay；不外推到 LLM 或任意副作用重放 |
| S19 | [Who&When: Which Agent Causes Task Failures and When?](https://proceedings.mlr.press/v267/zhang25cq.html)，ICML 2025，PMLR v267 | 正式会议摘要/出版记录，失败 Agent 与关键步骤归因问题；不声称复现其结果 |
| S20 | [TraceElephant: Seeing the Whole Elephant](https://aclanthology.org/2026.acl-long.912/)，ACL 2026 | 正式会议摘要/出版记录，面向多 Agent 真实调试的归因评估；非生产自动归因认证 |
| S21 | [Who&When Pro](https://arxiv.org/abs/2607.09996)，2026-07 预印本网页 | 扩展失败归因研究；未核正式发表状态、未复现实验，不引用固定准确率 |
| S22 | [Langfuse #11536](https://github.com/langfuse/langfuse/issues/11536)，2026-01-14，读取时 closed | 原始 issue 报告 v3 + OTel SDK 1.39.1 通用 Span Event 摄入缺口；未核相关修复或当前版本 |
| S23 | [LangSmith Python #58](https://github.com/langchain-ai/langsmith-python/issues/58)，2026-10-19，读取时 open | 原始 issue 报告混合追踪父子关联错误；作者猜测不是已证实根因，未复现 |

## 质检与反例复核（发布前自审）

- **覆盖**：Trace、Span/Link、日志、指标、任务与审计、异步传播、告警、诊断、回放、隐私与成本均有对应内容；复用模块 06–10 的边界，通用 Evals 留待模块 12。
- **技术正确性**：区分业务 ID 与遥测 ID、技术成功与业务验收、事件投影与重新执行、同步父子与异步 Link、模型原因文本与实际证据、头部与尾部采样、原始采集量与最终存储量；不将缺失 Span 等同未执行。
- **反例**：tail 无法恢复上游丢失、异常采样偏置、时间戳可能乱序、并行耗时不可相加、多个 p95 不可简单平均、无数据不是零、多个 SDK 可重复记录、Collector 可能丢失、trace_id 不授予权限、HTTP 200 可对应业务失败，均明确处理。
- **公式与口径**：示例 5% / 1% = 5；10,000×20×1 KB=200 MB，10% 均匀采样约 20 MB，十进制且不含索引/复制，明确为虚构规模；实际监控分母须含待定、超时等分类而非只统计成功。
- **版本与证据**：W3C 固定推荐版本；GenAI 文档使用 main 可见快照，未声称已固定最新 commit 或普遍稳定；动态产品字段以实际安装版本为准。两条 issue 通过 GitHub 正文读取，未复现、不把作者推断或 closed 当作当前事实。
- **隐私**：示例只含虚构标识与通用策略，未引用个人、私有业务数据或内部日志。内容采集、Baggage、异常、导出、回放和审计均说明安全边界。
- **审核方式**：同一助手从独立审查视角自审，无独立 reviewer。未运行 OTel、Prometheus、LangSmith 或 Langfuse 实例；未测试采样、并发传播、成本、故障注入、回放及隐私验收。建议由真实工程场景逐项验证。正式发布以 GitHub 提交与回读验证为准。

## 排除与后续研究

OTel Trace Data Model 页面、独立 Execute Tool 约定页面与 LangGraph Time Travel 的本轮打开失败，未作为新增证据；已有回放设计参见模块 06。本轮不采用未经复核的 Claude Code/Codex 具体遥测参数、第三方转载及搜索结果中的营销指标。没有进一步扩展到完整生产平台和通用评估体系。

# 模块 07 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。本轮检索标准、云架构与 SRE 资料、模型供应商 API/SDK 文档、开源 Agent 源码和包文档、公开问题报告以及近期研究。以下 19 组来源均打开并检查相关内容（部分研究使用摘要或公开 HTML，不是实验复现）。没有执行生产调用、部署框架、故障注入或独立第三方审核。

## 1. 证据索引

| ID | 来源与版本 | 证据及限制 |
| --- | --- | --- |
| S01 | [IETF RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)，2022-06，§9.2.2 | HTTP 幂等方法的语义，非幂等请求自动重试须有安全依据；不能证明任意后端真实实现符合语义 |
| S02 | [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)，经典章节 | 重试放大、退避与随机化、服务级重试预算、负载卸除；示例参数不是 Agent 通用配置 |
| S03 | [AWS: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) / [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)（后者重定向 AWS Builder Center），经典工程文章 | 调用者表达逻辑意图、幂等键、退避与抖动；不假定所有服务提供同等去重保障 |
| S04 | [Stripe Idempotent requests](https://docs.stripe.com/api/idempotent_requests)，滚动文档 | API v1 已执行请求的返回结果缓存（包括 500）与 v2 行为区别；具体 API、保留范围和有效期需按实际接口核验 |
| S05 | [Azure Circuit Breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) / [Bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) / [Retry Storm](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/retry-storm/) / [Compensating Transaction](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)，滚动文档 | 熔断、隔离、过载与补偿模式，适用与不适用场景；属于参考模式，不能代替业务事务和实际验收 |
| S06 | [OpenAI API error codes](https://developers.openai.com/api/docs/guides/error-codes)，查阅 12-05 | 429 速率/流量增长及各类硬额度、503 模型暂时过载、Retry-After，检查具体错误码；接口迁移及 SDK 支持可能不同 |
| S07 | [Claude API errors](https://platform.claude.com/docs/en/api/errors) / [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)，滚动文档 | API 错误分类、HTTP 已建立后可能收到流内 error event；流结束不代表业务成功，恢复协议按实际模型/SDK |
| S08 | [OpenAI Python SDK reference](https://developers.openai.com/api/reference/python)，查阅 12-05 | 当前文档若干连接/408/409/429/5xx 错误默认额外重试两次；可配置，不能推断所有客户端与所有写操作安全 |
| S09 | [DeepSeek Harness agent core](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/core.md) / [agent-loop README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent-loop/README.md)，master | request-error waterfall、取消未派发和结果未知的处理；安全性依赖真实记录与执行边界 |
| S10 | [DeepSeek Harness LLM README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/llm/llm/README.md)，master | provider attempt 与恢复策略分离、标准错误码、流式终止契约；不将包文档视为所有适配器实测结果 |
| S11 | [DeepSeek Harness llm-retry README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/llm/llm-retry/README.md) / [src/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/llm/llm-retry/src/index.ts)，master | 当前 normal/always 策略、可取消等待、日志记录、恢复委托、INVALID_TOOL_ARGUMENTS 及 always 可能无界重试永久错误；未固定 SHA，持久保证依赖实际存储与策略 |
| S12 | [Codex responses_retry.rs](https://github.com/openai/codex/blob/main/codex-rs/core/src/responses_retry.rs)，main，查阅 12-05 | is_terminal_sampling_outcome 与 handle_response_stream_error 相关实现，服务器提示、配置重试、条件化 transport fallback，以及特定 feature 的连接重试分支；未固定 commit，不宣称对应所有发行版或所有路径均有限 |
| S13 | [LangGraph Fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)，滚动文档 | 节点 RetryPolicy、幂等键持久化、确认丢失为未知、run/idle timeout、错误处理路由；timeout/error handler 文档要求 langgraph>=1.2，节点 timeout 仅适用 async，清除图状态写入不等于撤销外部效果 |
| S14 | [Temporal Activity Definition](https://docs.temporal.io/activity-definition) / [Retry Policies](https://docs.temporal.io/encyclopedia/retry-policies) / [Detecting Activity failures](https://docs.temporal.io/encyclopedia/detecting-activity-failures)，滚动文档 | 活动幂等、默认最大尝试次数可无限、活动整体超时及 heartbeat 等失败检测；不是所有工作流与活动的默认行为相同，未运行 SDK |
| S15 | [Codex #38638](https://github.com/openai/codex/issues/38638)（2026-08-14 起） / [#57063](https://github.com/openai/codex/issues/57063)（含 2026-11-10 评论） / [DeepSeek Harness #14676](https://github.com/deepseek-ai/deepseek-harness/discussions/14676)（含 2026-12-01 评论） | 公开断流/回退等待、代理失去响应、工具 JSON 异常报告和评论者复现/分析。未独立验证其根因、补丁和最新修复状态，不以用户建议代替官方契约 |
| S16 | [When Tools Fail: Benchmarking Dynamic Replanning and Anomaly Recovery in LLM Agents](https://arxiv.org/abs/2606.05806)，2026-06-04，预印本 | ToolMaze 的任务依赖结构及显式/隐式、暂时/持久扰动分类；不采用实验效应数字为生产参数 |
| S17 | [Loud Failures, Quiet Failures](https://arxiv.org/abs/2610.10062)，2026-10-07，预印本 | 工具故障注入及检测、改变计划、恢复、重复等阶段性评价；未复现，不外推所有模型 |
| S18 | [When Tools Fail, Agents Fabricate](https://arxiv.org/abs/2611.28341)，2026-11-20，预印本 | RetryRealistic 的受控故障实验、静默接受错误数据及验证优先的监督方向；受任务、工具、模型和实验环境限制 |
| S19 | [Failure-Transparent Agents](https://arxiv.org/abs/2609.35732)，2026-09-28，预印本 | 失败后对报告与证据的独立评估；不将论文实验结果当成已实测的本系统收益 |

证据分组是导航方式，不等于独立研究数量。滚动仓库本轮仅对文档和可见源码相关部分进行了检查，未锁定完整 commit。论文链接使用摘要/HTML 入口，未分析 PDF 或复现数值。

## 2. 关键主张交叉核验与反例

| 主张 | 主要依据 | 审查边界 |
| --- | --- | --- |
| 应按错误语义而非只按 HTTP 状态选择重试 | S01、S06–S08、S10 | SDK 默认行为不是业务重试授权；错误码和接口版本需核实 |
| 安全重试依赖操作语义及实际幂等契约 | S01、S03、S04、S13、S14 | 相同参数可能代表新意图；同键并不保证新结果或永久去重 |
| 缺少回执时不能确定未执行 | S03、S09、S13、S14 | 对账可能受权限、最终一致性影响；不可确认时保留未知 |
| 多层重试可放大负载 | S02、S03、S05、S08 | 27 次是三层各三次的理论最坏例，不是测量值；应统计底层尝试 |
| 总预算独立于单次重试上限 | S02、S11、S12、S14 | DeepSeek always 与部分 Codex 连接分支、Temporal Activity 默认最大次数均有不设次数上限情况；不宣称所有调用无界 |
| 流式活性、业务进展与硬期限不同 | S07、S13–S15 | 无文本不必然失活；节点取消不自动停止远端动作 |
| 熔断、隔离和降级应按故障域和能力设计 | S02、S05、S12 + 工程综合 | 不默认所有服务需要熔断；降级必须满足授权与验收 |
| 补偿是独立动作，不是通用回滚 | S05、S13、S14 + 模块 06 | 对账优先，补偿本身可能失败；不可逆影响不能抹除 |
| 静默错误需要独立校验和失败透明 | S16–S19 | 近期研究为预印本，未复现，不承诺特定模型效果 |
| 公开报告可辅助建立故障样本 | S15 | 不是行业故障率、最新产品缺陷或统一修复证明 |

## 3. 发布前自审（同一助手复核，非独立审稿）

| 项目 | 结果 |
| --- | --- |
| 范围 | 异常分类、幂等、重试、预算、超时、熔断、隔离、降级、补偿、工具语义异常、静默故障及验证已覆盖 |
| 重要纠错 | 区分 429 细类与模型过载；SDK retries 不等于 attempts；DeepSeek always 非有限重试；Codex 当前源码存在条件化无次数上限分支 |
| 反例与约束 | 同键不同意图、幂等结果缓存、回执未知、推理静默、图状态与外部效果、降级后能力不足、补偿失败均已处理 |
| 版本及证据 | 规范、滚动文档、可见源码、公开报告、研究预印本分别标识；历史讨论不冒称当前缺陷 |
| 可操作性 | 20 类故障、恢复决策、预算算例、流式排查、幂等与补偿示例、故障注入矩阵 |
| 前序模块 | 模块 01/02/05/06 按需关联，不重复完整运行机制、规划、工具接口和恢复状态；权限、路由、观测、评估留后续模块 |
| 公开安全 | 只包含公开技术资料和原创通用示例；不写用户私有环境、凭证或未授权生产操作 |
| 格式 | 相对路径、Markdown 围栏、证据编号及凭证模式检查，发布后回读确认 |
| 限制 | 未运行 Agent/SDK、未独立复现公开问题、未做性能或故障注入测试、未固定全部开源 commit、未调用独立 reviewer |

## 4. 排除与待补充

不使用未核验的论坛转载、无证据的统一重试次数/超时配置、未知来源补丁及绝对化厂商性能比较。当前源码中的特殊长时间重试策略只作设计对照，不作为默认生产配置。未对 Codex 或 DeepSeek 的历史问题给出当前版本修复承诺。需要实际落地时，以真实接口版本、数据授权、业务副作用和故障注入测试核验策略；测试记录及度量结果可后续增量加入，不提前标记已实测。

结论：按模块 07 的知识研究范围通过发布前自审。内容是可追溯的工程知识及拟议验证，不代表生产认证。

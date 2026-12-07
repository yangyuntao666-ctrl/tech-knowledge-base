# 模块 13 · 来源与质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md) · [专题来源索引](../../SOURCES.md)

核验日期：2026-12-07。以下 21 组来源打开并读取可访问原文或相关章节；动态文档以可读取快照为准，不保证为当前最新 SDK/集群版本。固定版本与历史工程文章明确标注。不把厂商案例当自身生产认证。

| ID | 原始出处与版本/日期 | 支持范围及限制 |
| --- | --- | --- |
| S01 | [OpenAI: Unlocking the Codex harness](https://openai.com/index/unlocking-the-codex-harness/)，2026-02-04 | App Server、双向协议、运行内核与客户端解耦、会话原语与审批；历史工程文章，不确认当前协议全部字段 |
| S02 | [Anthropic: Scaling Managed Agents](https://www.anthropic.com/engineering/managed-agents)，2026-04-08 | session/harness/sandbox 分离、恢复接口、凭证代理；厂商自述，不视为通用安全或恢复保证 |
| S03 | [OpenAI: Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/)，2026 年工程文章 | 工单控制面、独立工作区、调度与接管；未固定参考实现 commit，不声称已研究最新源码 |
| S04 | [Temporal Workflow Execution overview](https://docs.temporal.io/workflow-execution)，动态文档 | 持久执行、Event History、workflow 语义；模型及外部动作非确定性边界需遵循实际 SDK |
| S05 | [Temporal Worker deployment and performance](https://docs.temporal.io/best-practices/worker)，动态文档 | 任务队列拆分、Worker Versioning/pinning、历史增长及外部引用；不固化版本/API 参数或容量限额 |
| S06 | [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.htm)，本轮打开版本 18 | SKIP LOCKED 对队列类表的适用性及不一致视图限制；本文领取 SQL 为未运行的综合示意 |
| S07 | [AWS Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)，动态文档 | 双写问题、同库事务、relay/CDC、重复投递与幂等；不外推 FIFO 为任意外部动作 exactly-once |
| S08 | [Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) · [At-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)，动态文档 | 可见性与重新投递、标准队列重复语义；可见性不是强锁，不依赖固定超时值 |
| S09 | [RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)，动态文档 | 发布确认与消费确认的不同边界、手动确认；实际持久性取决于队列和配置 |
| S10 | [MCP Specification](https://modelcontextprotocol.io/specification/2025-11-25)，固定历史版本 2025-11-25 | 工具、资源与模型应用接口的协议边界；不声称此为当前最新版本，具体新版本参见模块 05/08 |
| S11 | [Kubernetes Multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)，动态文档 | 租户威胁模型、工作负载及网络隔离；namespace 非充分安全边界 |
| S12 | [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)，动态文档 | Pod 安全约束等级；需实施与配置，非完整沙箱认证 |
| S13 | [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)，动态文档 | 网络隔离及插件依赖；非所有协议和所有身份的授权替代 |
| S14 | [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)，经典书章 | 过载、队列、资源耗尽、重试、故障扩散、负载卸除；Agent 应用是本文综合建议 |
| S15 | [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)，动态文档 | 资源及自定义指标扩缩；实际指标可用性、延迟及版本需实测 |
| S16 | [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)，动态文档 | 滚动更新及实例管理；不自动保证任务或数据迁移连续性 |
| S17 | [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)，动态文档 | 终止及宽限流程；强制终止仍可能发生，应用负责接管 |
| S18 | [Kubernetes Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)，动态文档 | 探针职责、启动与重启、接流量；不能自动停止应用消息消费者 |
| S19 | [Google SRE Workbook: Canarying Releases](https://sre.google/workbook/canarying-releases/)，经典书章 | 灰度、比较、指标与回退；需额外考虑 Agent 质量和副作用 |
| S20 | [AWS Reliability Pillar: Plan for DR](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html) · [Testing to achieve confidence](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-database-disaster-recovery/testing.html)，动态文档 | RTO/RPO、恢复演练、漂移及业务功能恢复；多组件一致性与外部对账为本文综合建议 |
| S21 | [OpenAI Status: Elevated error rates on Codex, ChatGPT and Responses API](https://status.openai.com/incidents/01KT5XJ5ATD6RMYP908WS69FVD/write-up)，事件发生 2026-06-02 至 03（PDT） | 官方事故复盘，配置触发共享依赖连接压力、错误 429、灰度及资源检测改进；未独立复现，不作为当前故障归因 |

## 发布前质检与反例

- **覆盖**：控制/执行/数据/能力/质量平面、服务化、事件驱动、状态表及 Broker、事务 outbox、租约和代次、插件化、租户隔离、并发调度、版本迁移、部署、灰度、恢复、运维和验收。相邻模块的详细机制用链接复用，不提前建设模块 14。
- **一致性检查**：接纳、发布确认、消费确认、业务完成明确分离；outbox 不是跨外部系统原子事务；租约不是强独占，fencing 要在受保护资源强制；未知动作需对账。SQL 短事务领取，不持锁执行模型；示例缺少预算/配额/完整恢复等生产条件已注明。
- **容量公式**：虚构稳定系统 0.5 task/s×20 s=10 槽，ceil(10/0.7)=15；仅平均容量粗估，不将其当尾延迟、突发或真实设备压测结论。
- **反例**：消息可重复、确认可丢、旧 Worker 迟到、外部动作已发生但回执丢失、HPA 扩容受共享依赖瓶颈、探针导致重启风暴、回滚镜像不能回滚数据、备份存在不等于恢复成功；均有控制和验收建议。
- **版本/来源**：固定 PostgreSQL 18、MCP 2025-11-25 历史对照，其他动态文档不虚报最新 SDK 参数或固定 commit。厂商文章、官方故障复盘、综合架构建议分开；实际安全、吞吐、版本兼容与恢复需要实测。
- **公开安全**：无真实内部配置、凭证、私有仓库、用户数据；示意代码不包含有效地址、真实业务标识。已注明外部数据、插件、审批及沙箱边界。
- **审查方式及未验证项**：同一助手按独立审查视角自审，无独立 reviewer。未实际部署生产平台、运行 SQL、Broker/Temporal/Kubernetes、进行负载/故障注入、还原演练或复现事故。本文为知识研究与可迁移设计，不是实施交付。正式发布以 GitHub 提交及回读为准。

## 排除项

OpenAI Agents API architecture、Codex as a platform、Temporal durable-execution 入口及部分带参数链接打开失败；改用实际可访问的 Codex App Server、Temporal workflow/worker 文档。AWS Builders Library backlog 页面重定向后无可读正文、timeouts/retries 页面打不开，不作为新增证据；相关容错知识见模块 07。Anthropic research 路径失败，使用已读 engineering 路径。另一个 OpenAI 事故复盘页面无法打开，未引用。没有采用仅有检索摘要的产品能力、未经证实的版本信息或未读取的参考源码。

---
title: 可观测性与故障诊断
summary: 以业务任务状态和可验证证据为中心，建立跨模型、工具、Agent 与异步服务的调用链、指标、日志和安全诊断闭环。
concept_keywords: [Observability, OpenTelemetry, Trace, Span, Span Link, Structured Logging, SLI, SLO, Sampling, Replay, Failure Attribution, Root Cause Analysis]
updated_at: 2026-12-07
sources:
  - https://opentelemetry.io/docs/specs/otel/trace/api/
  - https://www.w3.org/TR/trace-context/
  - https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md
  - https://sre.google/sre-book/monitoring-distributed-systems/
  - https://proceedings.mlr.press/v267/zhang25cq.html
  - https://aclanthology.org/2026.acl-long.912/
---

# 模块 11 · 可观测性与故障诊断

[总规划](../../ROADMAP.md) · [模块 03：上下文工程](../03-context-engineering/README.md) · [模块 06：长任务与状态](../06-long-running-state/README.md) · [模块 07：容错](../07-fault-tolerance/README.md) · [模块 08：安全治理](../08-security-governance/README.md) · [模块 09：多 Agent](../09-multi-agent-orchestration/README.md) · [模块 10：模型路由与资源优化](../10-model-routing-resource/README.md) · [工程策略与问题解决](工程策略与问题解决.md) · [来源与质检](EVIDENCE.md)

## 1. 核心思想：让每次交付都有可定位的证据

传统服务可能只需定位异常请求和依赖；Agent 的失败还可能发生在目标理解、上下文构造、模型选择、工具参数、执行结果解释、委派、恢复和最终验收。HTTP 200、模型正常结束、工具返回字符串和用户任务真实完成，是不同层次的事实。

可观测性的价值不是记录越多越好，而是能够用有限且可信的信号回答此前没有预设过的故障问题。监控用于持续发现已定义的异常，诊断用于提出及验证解释，评估用于衡量质量；三者协同但不能相互替代。

| 数据类别 | 主要作用 | 不应承担的职责 |
| --- | --- | --- |
| Metrics 指标 | 聚合趋势、异常检测、SLO、容量 | 不保存每条任务的完整过程 |
| Trace / Span | 关联一次执行或因果链中的操作、等待、错误及依赖 | 不是权威事务日志，也不自动证明因果 |
| 结构化日志 | 记录事件、决策依据、错误类别、版本、可查询字段 | 不默认保存所有 prompt 或秘密 |
| 业务状态与动作回执 | 权威任务状态、动作结果、幂等及对账 | 不依赖采样遥测恢复业务状态 |
| 审计记录 | 受控保留身份、授权、敏感动作及其结果 | 不让模型或任意调试日志替代 |
| 回放材料 | 经授权的版本化输入、快照、可复核证据 | 不能以重放为名再次执行未授权副作用 |

Trace 缺失可能是采样、导出、程序崩溃或展示过滤造成的，不代表操作未发生；同样，Trace 中的模型描述不等于真实外部结果。任务状态与审计事件的设计见模块 06/08。

## 2. 调用链与标识体系

OpenTelemetry（OTel）提供跨语言的遥测 API、SDK、协议与约定，不是一个完整监控后台。Trace 由多个 Span 表示有时间范围的操作；Span 可有属性、事件、状态以及与其他 Span 的 Link [S01](EVIDENCE.md)。W3C Trace Context Level 1 规定 HTTP 中 traceparent 和 tracestate 的传播格式 [S02](EVIDENCE.md)。不将 trace_id 作为身份授权或幂等键。

| 标识 | 生命周期与使用方式 |
| --- | --- |
| task_id | 一次逻辑业务任务，跨会话、重试、进程可稳定关联 |
| attempt_id / generation | 一次执行尝试或接管代次，用于区分旧尝试和迟到结果 |
| session_id / thread_id | 对话或交互容器，可包含多个任务；不是 trace_id |
| trace_id / span_id | 遥测执行关联与单个操作标识；一个长任务可有多个 trace |
| action_id / idempotency_key | 同一外部逻辑动作及其合法重试，独立于遥测标识 |
| provider_request_id | 供应商真实请求回执，排查远端故障与费用 |
| artifact_ref / state_revision | 产物、输入版本、权威状态定位；引用必须受权限控制 |

同步调用可使用父子 Span；并行分支用不同子 Span；跨队列传播上下文并区分生产、排队与消费；批量消费或长期恢复可为新执行段创建新的 trace，并用 Link 关联原始任务。不要把多个并行来源硬塞为同一个父 Span，或让等待数天的任务一直保持一个未结束 Span。父子关系表示执行上下文，不是根因证明。

跨进程需在消息头或受控元数据中注入、提取上下文；跨信任边界重新验证或清理外部携带的上下文，必要时以 Link 关联，不让外部 trace 标志控制敏感日志采集。Baggage 可随请求传播，可能被第三方收到，不放密钥、PII、prompt 或业务内容 [S08](EVIDENCE.md)。

## 3. Agent 的埋点边界与事件设计

建议用稳定的操作名而非把请求 ID、用户 ID、动态 URL 或 prompt 放进 span name。以下为应用内部建议命名，不是 OTel 标准字段表：

| 操作 | 建议观测信息 |
| --- | --- |
| task.accept / task.finish | 任务类型、状态、耗时、验收结论、终止原因 |
| agent.step / plan | 步骤类型、计划版本、选择依据的简短 reason_code、进展证据 |
| context.build | prompt 模板版本、检索来源 ID/版本、token 数、压缩发生与否、截断标志 |
| model.route / model.call | 请求和实际模型、部署、配置、路由原因、用量、TTFT、停止原因、请求 ID |
| retrieval.search / rerank | 查询策略版本、候选数、命中及文档引用、过滤结果、时延 |
| tool.call / external.action | 工具名及版本、校验结果、动作 ID、尝试号、权限判定、结果类别、外部回执引用 |
| agent.delegate / join | 子任务 ID、父任务、依赖、预算、结果及冲突状态 |
| checkpoint.save / resume | 状态版本、持久确认、恢复代次、重放方式 |
| verify / approval | 校验器版本、通过/失败/未知、证据引用、审批状态 |

OTel GenAI agent/framework spans、client spans 与 metrics 文档分别描述 Agent 调用、模型操作与用量、工具耗时等语义 [S03–S05](EVIDENCE.md)。本轮打开的 Agent spans 页面标为 Development；相关约定仍可能演进。应固定实际 instrumentation/semconv 版本，内部业务 schema 与标准字段建立映射，迁移时做兼容测试，不把动态文档中出现的全部字段视为所有 SDK 已支持。尤其内容采集是可选且敏感的，不默认打开。

每条结构化日志至少区分 event_name、event_time、severity、service/version、task/attempt、trace/span（存在时）、outcome、error_type、reason_code、duration（适用时）与证据引用。事件时间、写入时间和队列消费时间可不同；状态顺序以权威序号或版本为准，跨机器时钟偏差会影响时间线。耗时优先用单进程单调时钟；跨服务关键路径依赖关联和时间误差分析。记录公开的选择原因及输入版本，不要求模型暴露内部隐藏推理，也不把事后解释视为真实决策原因。

## 4. 推荐参考架构：遥测和权威数据分离

```mermaid
flowchart TD
    T[任务控制面与验收] --> A[Agent Runtime]
    A --> M[模型与路由]
    A --> R[检索与工具]
    A --> Q[异步 Worker 与子 Agent]
    T --> S[权威任务状态与动作回执]
    A --> S
    M --> O[遥测 SDK 与结构化事件]
    R --> O
    Q --> O
    A --> O
    O --> C[Collector 脱敏 批处理 采样]
    C --> B[指标 日志 Trace 后端]
    B --> D[监控告警与诊断]
    S --> V[授权证据查询与受控回放]
    D --> V
    V --> E[假设验证 回归用例与修复]
```

图为综合设计，不是厂商架构。遥测发送失败一般不能阻塞正常业务；使用有界队列、超时、重试及必要的落盘缓冲，监控丢失和积压。对于业务规定必须持久化的审计/动作记录，应走独立可信写入路径，关键动作需依据其契约失败关闭，而不是靠采样 Trace 保证完整性。

OpenTelemetry Collector 官方文档说明内存队列、持久存储、重试及可能的数据丢失场景 [S09](EVIDENCE.md)；磁盘缓冲减少部分丢失风险，但磁盘故障、重试耗尽、队列满仍可能丢失。Collector 本身也需要监控。应用层敏感数据最小化是第一道边界，不能依赖已出进程的数据在远端 Collector 才脱敏。

## 5. 指标体系：从用户结果到资源瓶颈

Google SRE 的四类黄金信号关注延迟、流量、错误与饱和度 [S11](EVIDENCE.md)。Agent 还应观察语义质量、任务进展及外部效果。

| 层次 | 关键指标与解释 |
| --- | --- |
| 用户任务 | 接纳量、验收通过率、明确失败/取消/未知、端到端耗时、期限内成功率 |
| 运行时 | 活跃任务、最长等待时间、步骤数、无进展时长、重试/升级、恢复、预算耗尽 |
| 模型 | 请求数、错误类型、TTFT、完整请求耗时、输入输出及缓存 token、实际费用 |
| 工具/检索 | 各工具调用和失败率、超时、schema 失败、检索空结果、外部效果未知/未对账数 |
| 调度/基础设施 | 队列深度与年龄、并发、CPU/GPU/内存、限流、依赖健康、缓存命中 |
| 观测系统 | 采集和导出错误、丢弃、队列及磁盘、延迟、采样策略与 coverage |

指标名和维度保持有界：服务、环境、模型族、操作、有限错误类别等适合聚合；唯一 task_id、用户 ID、完整异常消息、任意 URL 不应作为常规时序标签。Prometheus 文档指出每个 label 组合会新增时间序列 [S10](EVIDENCE.md)。对模型版本或动态工具名称先做有限枚举或映射。使用日志/Trace 索引保存高基数关联。

Counter 记录累计事件，Gauge 表示当前状态，Histogram 记录可聚合分布（边界要匹配 SLO）。不要简单平均多个实例的 p95；应从可合并分布或原始样本计算全局分位数。并行步骤时间可能重叠，不能把所有子 Span 耗时相加当作总耗时；关注关键路径、排队和重试。

## 6. SLI、SLO 与告警

先定义用户可感知的 SLI，再设置目标 SLO 与观察窗。例：某任务类型在期限内且满足验收的比例。必须明确合格请求集合、何时判定最终失败、取消/拒绝/未知处理方式；异步任务按接纳 cohort 统计，在观察期限到达前单独标记待定，避免成功和失败分母来自不同批次。质量抽样需要报告覆盖和选择方式，未检查不算通过。

以 99% 的假设 SLO 为例，允许失败比例为 1%；若当前观测窗失败比例为 5%，burn rate = 5% / 1% = 5 倍。烧速表示相对预算消耗速度，不直接表示已经花掉了多少总体预算。Google SRE Workbook 讨论多时间窗与多烧速告警及低流量局限 [S12](EVIDENCE.md)。高流量可使用长短窗联合，低流量应结合绝对错误数、合成探测和单任务风险，不照搬固定阈值。

告警要可行动：影响范围、症状、时间窗、当前发布版本、可定位链接、负责人及处置手册。用户受影响告警与内部诊断信号分开；资源利用率高、单次工具超时不必都唤醒人员。敏感数据外泄、未授权外部动作等高风险事件另行处理，不能被平均 SLO 掩盖。

## 7. 采样、存储与成本

Head sampling 在开始阶段决定，成本低，但不知道最终错误和延迟；Tail sampling 根据已收集的 Trace 信息决策，可以保留异常、慢请求、特定任务等，但需要缓冲、等待及按 trace 聚合 [S06](EVIDENCE.md)。上游已丢弃的 Span 无法由 tail sampling 恢复；晚到 Span、Collector 重启和 trace 分流会影响完整性。长任务采用分段 Trace，并通过 task_id 关联，避免无限延长 tail 决策窗口。

建议保留无采样或明确口径的任务/费用聚合指标、必要审计事件，以及随机正常样本 + 有界高风险/慢/错误样本的 Trace。故障 Trace 过采样适合调查，却不适合直接估计全量故障率。评估样本应独立设计；异常采样不能替代总体质量指标。记录采样策略、采样比例和丢失计数，无法知道真实覆盖时明确未知。

成本估算示例：每天 10,000 个任务，每个 20 个 Span，平均每 Span 1 KB（假设已包含属性），全采集约 200 MB/日原始 Span 载荷（十进制，不含索引、复制、协议、日志、指标或大内容）。10% 均匀采样且每任务同大小时，约 20 MB/日。tail 采样在 Collector 之前仍可能接收全部载荷，不能按最终写入量估算全链路开销。按实际序列化字节、存储周期及后端账单校准；默认只存小型元数据。

## 8. 执行回放与诊断证据

区分以下操作，不默认自动执行任何外部动作：

| 回放方式 | 目的与风险 |
| --- | --- |
| Trace 时间线查看 | 只读展示已有观测；缺失信号需标记，不重新执行 |
| 事件投影回放 | 由权威记录重建历史状态；要求事件完整、版本兼容 |
| Fixture / Mock 回放 | 使用已授权快照和工具固定响应验证逻辑；不访问真实外部写接口 |
| 分支重执行 | 在隔离环境从 checkpoint 重新调用模型/工具；可能产生新输出和费用 |
| 生产恢复 | 按当前权限和幂等/对账契约接续业务；不是调试回放 |

Temporal 文档定义 replay 为基于既有 Event History 校验重新生成的 workflow commands 并恢复推进 [S18](EVIDENCE.md)；它不是对任意 LLM、网络服务和外部世界的确定性重演。模型版本、随机性、检索索引、工具数据、权限和环境都可能变化。保存必要的版本、证据摘要和受控 fixture；不能因缺少内容就补造历史。回放实际外部副作用需要重新授权与对账（模块 06/07）。

## 9. 工具生态与取舍

| 方案 | 可迁移机制 | 注意 |
| --- | --- | --- |
| OpenTelemetry + 通用后端 | 跨服务统一追踪与信号关联 | Agent 业务语义需补充；版本和映射不同 |
| OpenAI Agents SDK | 内置模型、工具、handoff 等 trace，提供 processor/exporter 和敏感字段控制 [S15](EVIDENCE.md) | 核对 SDK 版本、采集默认值及外发目的地；不能把内置 trace 当作完整审计 |
| LangSmith | run/trace/thread/trajectory 组织及反馈元数据 [S16](EVIDENCE.md) | 特定平台数据模型；跨系统传播与采样需实测 |
| Langfuse | OTel 摄入与属性映射，可结合自身观测模型 [S17](EVIDENCE.md) | 检查字段转换、事件支持、访问权限和 SDK/后端版本 |
| 自建轻量日志与状态表 | 低成本起步、权威任务记录与定位 | 多服务关联、查询、权限和数据量增长需维护 |

不要为了架构完整同时引入多个全量采集 SDK。优先复用已有 OTel/日志系统，用一条代表性任务验证模型、工具、异步队列和业务状态的端到端关联；确有 Agent 轨迹可视化、反馈与实验需求时加入专门后端。验证兼容性和开销后再扩大覆盖。

## 10. 从观测到故障归因

诊断先确定受影响任务与验收差距，再建立时间线、找第一个可证实的错误及其传播路径；区分触发事件、贡献因素、失效的防线和用户后果。故障可能同时来自上下文缺失、版本漂移、模型错误、依赖、并发或验收缺失。最后一次异常并不一定是根因。Google SRE 的 troubleshooting 方法和无责复盘强调基于假设、证据与系统改进 [S13、S14](EVIDENCE.md)。

Who&When（ICML 2025）、TraceElephant（ACL 2026）与 Who&When Pro（2026-07 预印本）研究 Agent 失败归因 [S19–S21](EVIDENCE.md)。它们提示：长轨迹、跨 Agent 依赖及错误定位本身是困难任务。LLM 可帮助缩小候选范围，但不能仅凭自然语言总结自动认定根因、修改生产或归责人员。用独立日志、真实状态、反事实对照和隔离复现验证假设，标记证据不足的结论。详见下一篇。

[下一篇：工程策略与问题解决](工程策略与问题解决.md)。

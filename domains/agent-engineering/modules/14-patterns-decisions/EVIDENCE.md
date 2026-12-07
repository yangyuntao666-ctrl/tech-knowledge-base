# 模块 14 · 来源与质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md) · [专题来源索引](../../SOURCES.md)

核验日期：2026-12-07。基线提交：`8d920bd10297149cb7ec02806ef981386bac9b65`。本轮在此固定基线回读前 13 个模块的入口和工程策略正文（26 份文件，按需提取结构与相关结论），另打开 14 组外部原始来源的相关正文或研究网页。既有模块的证据文件继续作为各自证据入口，本轮没有重新逐条外部复核前十三模块的所有历史来源。

| ID | 原始出处、日期/版本 | 支持内容及边界 |
| --- | --- | --- |
| S01 | [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)，2024-12-19 | workflow/Agent 控制权、顺序/路由/并行/编排/评审模式及简单优先；厂商经验，不是统一定义或生产承诺 |
| S02 | [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)，2025-06-13 | 独立上下文的并行研究、协调及成本、依赖限制；不引用固定性能改善比例 |
| S03 | [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296)，2025-12-09 初版，读取 arXiv 网页 | 固定预算下多种协作结构与任务特征的受控比较；未核本次最新发表/版本状态，不使用具体阈值推广 |
| S04 | [Google SRE: Simplicity](https://sre.google/sre-book/simplicity/)，经典书章 | 必要与偶然复杂度、可维护性、清晰接口；非 Agent 专项认证 |
| S05 | [Google SRE Workbook: Simplicity](https://sre.google/workbook/simplicity/)，经典书章 | 端到端复杂度、代理指标、局部重试造成全局影响；本文复杂度账本是综合建议 |
| S06 | [Martin Fowler: Monolith First](https://martinfowler.com/bliki/MonolithFirst.html)，2015-06-03 | 早期微服务运维溢价与不稳定边界、渐进拆分；经验文章，不是所有系统必须单体的证明 |
| S07 | [Michael Nygard: Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)，2011-11-15 | 小型版本化 ADR、背景、决策、状态、后果及 superseded 历史 |
| S08 | [GDS: Documenting architecture decisions](https://gds-way.digital.cabinet-office.gov.uk/standards/architecture-decisions.html)，页面标注 2026-03-05 最近复核，计划复核日已过 | ADR 审查、实现及替代生命周期；只使用稳定记录原则，不视为当前强制政策 |
| S09 | [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)，2026-01-09 | 任务、尝试、grader、环境结果与评估反馈；不等于实际任务验收认证 |
| S10 | [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)，2026-02-11 | 简短入口、结构化仓库知识、约束及反馈机制；特定内部项目经验，不外推开发速度 |
| S11 | [Anthropic: Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)，2025-09-29 | 上下文有限、动态筛选和按需信息；需保留必要约束，非跨模型固定预算 |
| S12 | [Anthropic: Scaling Managed Agents](https://www.anthropic.com/engineering/managed-agents)，2026-04-08 | 历史模型补丁可能过时、session/harness/sandbox 稳定接口；不据此删除授权、持久状态或安全防线 |
| S13 | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)，官方入口，框架 2023-01-26 发布 | 自愿风险治理与生命周期信任；不构成法律意见或合规证明 |
| S14 | [AWS Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)，动态官方文档 | 本地双写缺口、重复事件及幂等消费；不承诺跨外部动作 exactly-once |

S11 是对模块 03 的复核来源，渐进式上下文与知识入口见正文 P04；其他实现细节以各模块证据为准。

## 内部综合依据（固定基线）

| 模块 | 本轮回读范围 | 复用结论 |
| --- | --- | --- |
| 01 Agent 核心架构与运行机制 | [入口](../01-agent-runtime/README.md)、[策略](../01-agent-runtime/工程策略与问题解决.md)、[既有证据入口](../01-agent-runtime/EVIDENCE.md) | 控制权、最小执行闭环、运行终止 |
| 02 任务规划与执行控制 | [入口](../02-task-planning/README.md)、[策略](../02-task-planning/工程策略与问题解决.md)、[既有证据入口](../02-task-planning/EVIDENCE.md) | 目标契约、依赖、动态重规划 |
| 03 上下文工程 | [入口](../03-context-engineering/README.md)、[策略](../03-context-engineering/工程策略与问题解决.md)、[既有证据入口](../03-context-engineering/EVIDENCE.md) | 渐进式加载、压缩、上下文预算 |
| 04 记忆与知识管理 | [入口](../04-memory-knowledge/README.md)、[策略](../04-memory-knowledge/工程策略与问题解决.md)、[既有证据入口](../04-memory-knowledge/EVIDENCE.md) | 权威来源、写入撤销、RAG |
| 05 工具与能力扩展 | [入口](../05-tools-extensions/README.md)、[策略](../05-tools-extensions/工程策略与问题解决.md)、[既有证据入口](../05-tools-extensions/EVIDENCE.md) | 工具契约、MCP、Skills、Hooks |
| 06 长任务与状态管理 | [入口](../06-long-running-state/README.md)、[策略](../06-long-running-state/工程策略与问题解决.md)、[既有证据入口](../06-long-running-state/EVIDENCE.md) | 持久任务、检查点、接续 |
| 07 容错与异常处理 | [入口](../07-fault-tolerance/README.md)、[策略](../07-fault-tolerance/工程策略与问题解决.md)、[既有证据入口](../07-fault-tolerance/EVIDENCE.md) | 幂等、对账、重试、降级 |
| 08 安全与权限治理 | [入口](../08-security-governance/README.md)、[策略](../08-security-governance/工程策略与问题解决.md)、[既有证据入口](../08-security-governance/EVIDENCE.md) | 身份、授权、隔离、审计 |
| 09 多 Agent 协作与编排 | [入口](../09-multi-agent-orchestration/README.md)、[策略](../09-multi-agent-orchestration/工程策略与问题解决.md)、[既有证据入口](../09-multi-agent-orchestration/EVIDENCE.md) | 任务可分解性、委派、集成 |
| 10 模型路由与资源优化 | [入口](../10-model-routing-resource/README.md)、[策略](../10-model-routing-resource/工程策略与问题解决.md)、[既有证据入口](../10-model-routing-resource/EVIDENCE.md) | 能力路由、预算、缓存、容量 |
| 11 可观测性与故障诊断 | [入口](../11-observability-diagnostics/README.md)、[策略](../11-observability-diagnostics/工程策略与问题解决.md)、[既有证据入口](../11-observability-diagnostics/EVIDENCE.md) | Trace、指标、证据、排查 |
| 12 评估与质量治理 | [入口](../12-evaluation-quality/README.md)、[策略](../12-evaluation-quality/工程策略与问题解决.md)、[既有证据入口](../12-evaluation-quality/EVIDENCE.md) | 独立验收、数据集、回归 |
| 13 生产级 Agent 系统架构 | [入口](../13-production-architecture/README.md)、[策略](../13-production-architecture/工程策略与问题解决.md)、[既有证据入口](../13-production-architecture/EVIDENCE.md) | 任务队列、服务化、部署、灾备 |

## 发布前质检与反例复核

- **覆盖**：主控制模式决策树、八个独立架构轴、16 项跨模块模式、组件选型、复杂度代理指标、六个组合场景、22 项故障索引、ADR、成熟度及发布门禁均有实际内容；所有前序模块都有对应导航，未重复全文。
- **一致性**：控制权与协作拓扑、状态与遥测、权限与工具、知识投影与权威事实、验收与执行、逻辑边界与部署拓扑分开。单 Agent 优先不等于排斥并行程序、强隔离或持久任务。安全不变量不因简化、回退、恢复或模型升级取消。
- **反例**：低价级联可能更贵、多 Agent 强依赖可能退化、缓存命中与上下文质量冲突、持久回放不能重放未知写操作、单体可能不满足强隔离、评委一致不代表真值、备份不等于恢复；正文及故障索引给出检查路径。
- **证据边界**：外部 14 组来源包含重读和新增来源，不等于 14 个全新独立研究，也不将历史累计来源数当独立研究数。论文与官方工程经验分开，未外推固定改善数字；ADR 示例、模式编号、成熟度及验收表均为综合建议。
- **公开安全**：案例均为通用虚构场景，无私人项目、凭证、真实环境配置或未授权数据；不强制执行高风险动作。
- **审核方式**：同一助手按独立审查视角自审，无独立 reviewer。未部署示例方案、运行负载/故障注入、验证实际模型、做完整外部链接重审或重新验证前十三个模块的全部技术结论。专题完成仅指计划内知识内容发布，非生产认证。
- **排除项**：AWS PERF01-BP02 与 Google SRE Addressing Cascading Failures 本轮打开失败，不作为本轮新增证据；前者替换为 ADR 原始文章/GDS 指南，后者相关工程机制由既有模块 07/13 链接复用。未读取的第三方文章、PDF 搜索摘要及营销比较不引用。

最终 GitHub 发布范围应为本模块 3 份文件与根导航、路线、来源索引；前 13 个模块正文不修改。以实际提交和主分支回读为准。

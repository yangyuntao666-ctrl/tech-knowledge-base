# 模块 06 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。资料覆盖官方工程文章、产品及框架文档、开源项目设计与包级契约、公开故障报告及 2026 年近期研究。18 组来源已打开并定位相关段落或摘要；滚动文档和分支未固定完整 SHA 的说明不能替代实际版本测试。本次未运行框架、复现故障或进行独立审稿。

## 1. 证据索引

| ID | 来源 / 日期或版本 | 支持内容及证据边界 |
| --- | --- | --- |
| S01 | [OpenAI: Unlocking the Codex harness](https://openai.com/index/unlocking-the-codex-harness/)，2026-02 | App Server 的持久 thread、turn、item、审批与客户端事件；Web 服务端持有任务状态。文章时间点的架构说明，不保证本地进程结束后继续执行 |
| S02 | [Anthropic: Scaling Managed Agents with stable interfaces](https://www.anthropic.com/research/managed-agents)，2026-04 | session、harness、sandbox 的独立接口，持久事件可按需读取并转换为模型上下文；不照搬厂商延迟收益数字 |
| S03 | [OpenAI: Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)，2026，查阅 12-05 | 持久目标、暂停/恢复、预算与证据验收；产品机制说明，不承诺断电或额度中断后的自动恢复 |
| S04 | [DeepSeek Harness persistence](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/persistence.md)，master | SessionHandle 读写及单写者、append 与 flush 的不同承诺、合法日志前缀及中断 turn 的修复；当前公开契约，未固定 SHA 或运行验证 |
| S05 | [DeepSeek Harness session README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/session/README.md)，master | 日志到模型消息的投影、未记录工具开始与结果未知的区别、fork 仅描述所继承前缀；不将合成恢复观察误当外部事实 |
| S06 | [DeepSeek session-checkpoint-policy](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-checkpoint-policy/README.md)，master | 持久后端与 checkpoint policy 分离；模型请求、顶层工具、步骤边界的三个屏障；该插件的关键 checkpoint 失败阻断机制。只适用于实际安装且遵守契约的组合 |
| S07 | [LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) / [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)，滚动文档 | thread 范围快照、superstep 和 pending writes、exit/async/sync 持久化、首次 checkpoint 前接纳缺口。旧 durable-execution 路径本次重定向至 Persistence，详细机制采用当前 Checkpointers |
| S08 | [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) / [Use time-travel](https://docs.langchain.com/oss/python/langgraph/use-time-travel)，滚动文档 | 同线程 ID 恢复、节点从开头重入、历史点之后节点重新执行；旧 time-travel 路径重定向。不保证外部副作用不重做 |
| S09 | [Temporal Durable Execution](https://docs.temporal.io/durable-execution)，滚动文档 | 事件历史、已确认结果重放、Worker 崩溃及活动重新尝试、持久执行的失败边界 |
| S10 | [Temporal Workflow Definition](https://docs.temporal.io/workflow-definition) / [Activity Definition](https://docs.temporal.io/activity-definition)，滚动文档 | 确定性工作流、LLM/API 放入 Activity、Activity 幂等、版本变化和重放测试；不是所有外部效果 exactly-once 保证 |
| S11 | [Temporal Python message passing](https://docs.temporal.io/develop/python/workflows/message-passing) / [Continue-As-New](https://docs.temporal.io/develop/python/workflows/continue-as-new)，滚动文档 | 工作流消息接口及同一 workflow ID 下新 run、新历史与状态传递；当前规范路径，未运行 SDK |
| S12 | [Claude Agent SDK: Work with sessions](https://code.claude.com/docs/en/agent-sdk/sessions) / [Claude Code: Checkpointing](https://code.claude.com/docs/en/checkpointing)，滚动文档 | 会话持久化与文件恢复分开、resume/continue/fork、跨主机存储、文件恢复边界。当前文档说明只由 Bash 改过的文件不受跟踪，但已由编辑工具跟踪的文件之后的 Bash 改动可能被恢复；不能简单称所有 Bash 修改都不可恢复 |
| S13 | [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)，2025-11-26 / [Long-running Claude for scientific computing](https://www.anthropic.com/research/long-running-claude)，2026 | 增量开发、可验收功能清单、进度记录、Git 历史、失败路径及真实参考验证。案例经验非普适性能保证；不把文件交接当事务系统 |
| S14 | [Codex #12382](https://github.com/openai/codex/issues/12382) / [#43885](https://github.com/openai/codex/issues/43885) / [#45383](https://github.com/openai/codex/issues/45383)，2026-02/09，#12382 含 10-12 贡献者关闭说明 | 陈旧 Working、恢复后内容不可见、重建开销等故障线索。#12382 贡献者称修复进入 0.162.1；其他报告不证明根因或当前版本缺陷，未复现 |
| S15 | [AgentRewind: Recoverable Execution for Long-Horizon LLM Agents](https://arxiv.org/abs/2608.14380)，2026-08-14，预印本 | 对齐 Agent 上下文与受控环境 checkpoint、回退及 MettleBench 方向；未复现，不外推至所有外部不可逆资源 |
| S16 | [Permission to Retry: A Study of Authorization and Recovery in AI Agent Workflows](https://arxiv.org/abs/2610.31916)，2026-10-22，预印本 | 区分持久状态、派发权限、效果证据和对账权限；有限实验范围，未将数值或结论推广为所有工作流框架保证 |
| S17 | [Dude, Where's My State? Execution Information Requirements for Stateful Agents](https://arxiv.org/abs/2609.32687)，2026-09-26，预印本 | 必需信息的可访问性、保留与恢复分别影响任务；摘要及公开 HTML 支持研究方向，未复现实验 |
| S18 | [Exercised, Rarely Recovered: What Public Reports Say About Recovery in 50 AI Agent Harnesses and Runtimes](https://arxiv.org/abs/2611.27090)，2026-11-20，预印本 | 公开恢复案例中区分功能存在、实际使用、完整恢复和部分/失败；样本选择偏差，不能将报告统计当全行业故障概率 |

## 2. 高影响论断交叉核验

| 结论 | 依据 | 审查与反例 |
| --- | --- | --- |
| 会话持久化与任务状态、环境恢复是独立职责 | S01、S02、S12、S13 | 服务端持续执行取决于部署，文件分支不自动隔离工作区 |
| append/接收与真正持久化须区分 | S04、S06、S07 | 不同后端有不同保证，不能仅检查写入 API 成功 |
| 接纳、动作前、结果后和阶段边界需要定义保存策略 | S04–S07、S09 + 工程综合 | 批量保存可减少成本；关键副作用意图与用户受理不可仅依赖结束时保存 |
| 未确认动作必须保留不确定性 | S05、S09、S10、S16 | 无开始记录只在有明确契约时支持未派发推断；外部对账需当前授权 |
| replay 在不同框架含义不同 | S08–S10 | Temporal 用已记录结果重建控制流；LangGraph 历史点后的节点可能重新执行 |
| interrupt 恢复可能重入前置逻辑 | S08 | 应按框架具体行为验证，不能通用假定从暂停代码行继续 |
| 文件 checkpoint、Git 和外部效果不是统一回滚 | S12、S13、S15 | 受控文件或环境恢复不意味着共享资源、数据库、远端操作回滚 |
| 交接应基于真实证据并关注恢复成本 | S13、S14、S17 | 交接摘要可能错误，定向复验仍然必要；公开 issue 非实测 |
| 应测试中断后完整业务恢复而非仅功能存在 | S14–S18 | 论文/用户报告证据有限，不采用公开故障比例作为普适可靠性指标 |

## 3. 发布前自审（同一助手复核，非独立审稿）

| 项目 | 结果 |
| --- | --- |
| 范围 | 生命周期、checkpoint、事件、持久执行、交接、等待/审批、恢复一致性、版本及故障验证覆盖 |
| 术语正确性 | 区分任务/会话/运行/环境，append/flush，恢复/重放/分支/回滚/补偿 |
| 版本纠错 | 使用当前 LangGraph 文档路径；Claude Code Bash 和子 Agent 文件恢复例外按现行文档；Codex 历史故障注明维护者修复说明 |
| 重要反例 | 首次保存前接纳缺口、async 持久化丢失窗口、节点重入、活动重试、回执丢失、旧授权和租约过期 |
| 可操作性 | 状态契约、恢复流程、交接模板、17 类故障与明确断点的测试方案 |
| 前序边界 | 关联 01/02/03/05；不重复规划、记忆或工具接口；高级重试、补偿和权限留后续模块 |
| 来源质量 | 公开官方资料与用户报告、研究预印本分开；无未实测数值或生产保证 |
| 安全 | 通用原创示例，不含私人信息、凭证、内部项目配置；不推荐未经授权的破坏性回滚 |
| 格式 | Markdown、相对链接、证据编号及围栏检查；发布后回读 |
| 局限 | 未运行 Temporal、LangGraph、DeepSeek 或其他 Harness，未复现 issue，未调用独立 reviewer，部分分支未固定 SHA；近期研究未复现实验 |

## 4. 排除与待补充

不采用不明来源的恢复框架宣传、未核验第三方教程或未经运行的补丁；不将 checkpoint 等同于 exactly-once、将进程终止等同于外部取消，或将 Git 和聊天恢复等同于完整环境回滚。对具体部署，需要锁定真实版本、存储配置、权限、外部接口契约，执行断点注入、并发接管和历史重放测试。对日志/快照的真实持久性，还需考虑部署的文件系统、数据库和灾难恢复边界。

结论：按模块 06 的知识建设范围通过发布前自审。本次交付的是可追溯的工程知识与拟议验证，不是生产认证。

# 模块 09 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。本轮打开官方工程文章、产品/SDK 文档、公开设计文档、协议规范和发行记录、问题报告、正式会议摘要及预印本页面。以下 17 组证据按问题组织，不等于 17 项独立实测。未执行论文实验、部署框架或进行独立第三方审核；未固定所有滚动文档与源码分支。

## 1. 证据索引

| ID | 来源及日期/版本 | 支持内容与边界 |
| --- | --- | --- |
| S01 | [Google Research: Towards a science of scaling agent systems](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)，2026-01-28 | 受控比较不同模型、任务和协调结构；并行可分解与顺序任务收益有差异，不把特定基准比例作为通用性能承诺 |
| S02 | [Why Do Multi-Agent LLM Systems Fail?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html)，NeurIPS 2025 Datasets and Benchmarks Track | MAST 数据与失败分类，涵盖系统设计、Agent 间不一致、任务验证；本轮核验正式摘要，不推断所有系统故障率 |
| S03 | [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)，2025-06-13 | 主 Agent 与研究子 Agent、独立上下文、按复杂度分配资源、工具选择及可靠性；研究型案例，未外推其历史模型与 Token 成绩 |
| S04 | [OpenAI Agents SDK: Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/) / [Handoffs](https://openai.github.io/openai-agents-python/handoffs/)，滚动文档 | 代码与模型编排、handoff 输入和上下文过滤机制；实际版本需核实，不等于所有框架的控制权语义 |
| S05 | [LangChain Multi-agent](https://docs.langchain.com/oss/python/langchain/multi-agent)，滚动文档 | subagents、handoffs、skills、router 的区别，单 Agent 有时足够；不把指南分类视为唯一分类体系 |
| S06 | [Codex Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)，2026-12-05 查阅 | 专项委派、并行读密集任务、写冲突和额外 Token、模型与角色配置；当前产品文档，不承诺所有模式/版本行为 |
| S07 | [Claude Code: Create custom subagents](https://code.claude.com/docs/en/sub-agents)，滚动文档 | 子 Agent 配置、工具、模型、上下文与 worktree；具体平台约束和执行路径不同，worktree 不等同安全沙箱 |
| S08 | [DeepSeek Harness Subagents](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/subagent.md) / [Subagent package](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/subagent/subagent/README.md)，master | 统一 activation、provider 与消息控制；进程内驻留及接受但未写入日志的消息恢复限制；未固定 SHA，非实现审计 |
| S09 | [DeepSeek Harness Agent Team package](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/team/agent-team/README.md)，master | 基于子 Agent 树的共享任务、依赖、所有权；明确不负责跨进程协调、工作目录隔离、自动释放任务所有者；包契约不是部署验证 |
| S10 | [A2A v1.0.1 specification](https://a2a-protocol.org/v1.0.1/specification/) / [GitHub Releases](https://github.com/a2aproject/A2A/releases) / [v0.3.0 specification](https://a2a-protocol.org/v0.3.0/specification/)，v1.0.1 发布 2026-05-28，变更记录 05-26，发行页显示 commit 3303592 | Agent Card、Message、Task、Artifact、协议绑定、安全及迁移。发行页稳定 Latest 为 1.0.1，但固定 1.0.1 规范正文的 Latest Released Version 标记仍写 1.0.0，旧版本页面亦有旧标记；以明确发行及版本化规范为准，不声称开发分支无更新或所有 SDK 已迁移 |
| S11 | [Claude Code: Orchestrate teams](https://code.claude.com/docs/en/agent-teams)，滚动文档 | 团队任务分工、沟通及当前实验性限制，包括 in-process teammates 无普通会话恢复、任务状态可能滞后；不外推到所有子 Agent 模式 |
| S12 | [Cursor: Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents)，2026-01-14 | 平面协调实验与规划/执行角色拆分，长任务实践；不以代码量证明质量，不将规模与成本数字写为推荐默认 |
| S13 | [OpenAI: An open-source spec for Codex orchestration: Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/)，2026-04-27 / [Symphony SPEC.md](https://github.com/openai/symphony/blob/main/SPEC.md)，main | 工单驱动工作区、调度与任务状态、适配和凭证边界；文章和滚动规范不等于任意部署已验证 |
| S14 | [Codex issue #45102](https://github.com/openai/codex/issues/45102)，2026-09-12 / [#33701](https://github.com/openai/codex/issues/33701)，2026-07-16 | 用户报告增加容量中断现有工作及递归委派/工作区消耗配额；仅作故障线索，未复现、未核实计量根因或最新修复状态 |
| S15 | [Zero-Shot Coordination among LLM Agents](https://arxiv.org/abs/2611.06409)，2026-11-04，预印本 | 独立开发 Agent 的受控协调研究，核验摘要；不外推所有真实任务 |
| S16 | [DPBench: Large Language Models Struggle with Simultaneous Coordination](https://arxiv.org/abs/2602.13255)，2026-02-02，预印本 | 资源竞争、同步/顺序决策及协调困难；未复现，不把实验死锁率当生产概率 |
| S17 | [Scaling Multi-Agent Intelligence with Substrate-Centric Coordination](https://arxiv.org/abs/2610.16120)，2026-10-12，预印本 | 共享信息阅读负担、质量差异、失败成员影响及共享载体研究；未复现，非通用架构保证 |

## 2. 核心结论的交叉审查

| 论断 | 依据 | 审查与反例 |
| --- | --- | --- |
| 多 Agent 并非必然优于单 Agent | S01–S03、S05、S06 | 任务结构、模型和预算影响结果，需建立可比基线 |
| 控制权和任务通信应显式区分 | S04、S05、S08、S09、S11 | handoff 和 agent-as-tool 不等价；具体框架不同 |
| 独立上下文、任务契约与结果聚合有价值 | S03、S06–S09 | 共享前置事实仍必要；不能以隔离为由丢弃约束 |
| 共享任务板不能替代分布式所有权及隔离 | S08、S09、S11、S16 | 当前 DeepSeek 包存在明确限制；其他实现需核查自己的保证 |
| 编码并行要处理基线及资源冲突 | S06、S07、S12、S13 + 工程综合 | 工作区分离不等于安全隔离，文本合并不等于语义正确 |
| 评审需要独立证据与全局验收 | S02、S03、S15–S17 + 模块 02/08 | 多个模型可能犯相同错误，需真实测试 |
| A2A 是互操作契约而非全局事务或编排器 | S10 | 稳定版与规范页标记不一致已记录；协议兼容不代表语义/业务兼容 |
| 递归委派和通信需要总预算 | S03、S06、S14、S17 | 理论节点及消息算例非实际测量；并行可能节约墙钟时间但不自动降低成本 |
| 团队恢复及成员状态必须核实 | S08、S09、S11、S14 | 文档限制与用户报告分别标记；不能假定所有宿主持久化行为相同 |

## 3. 发布前自审

| 检查项目 | 结果 |
| --- | --- |
| 核心范围 | 单/多 Agent 选型、控制权、委派、并行、共享任务、通信、隔离、评审、A2A、成本和评估覆盖 |
| 技术正确性 | 区分逻辑任务与 Agent 实例、会话与工作区、认领与真实执行、协议与业务授权 |
| 时效纠错 | 核对 A2A 1.0.1 发行及规范页标记差异；明确 Claude Code 团队实验限制、DeepSeek 跨进程与所有权限制 |
| 反例 | 强依赖串行、读写冲突、陈旧消息、相关错误、抢占、预算膨胀、取消不等于回滚已处理 |
| 工程实用性 | 委派及状态契约、任务归属、并行代码合并、A2A 检查、22 类常见故障、对照实验方案 |
| 前序边界 | 关联 02/03/05/06/08，容错策略沿用 07，不提前研究模型路由等后续模块 |
| 公开安全 | 原创技术总结、公开来源、虚构示例，无私有数据及凭证 |
| 格式 | 元数据、相对链接、围栏、连续证据编号和引用范围检查；提交后回读 |
| 限制 | 同一助手自审，未调用独立 reviewer；未执行 SDK、跨进程集成、压力/并发测试、模型对照实验或复现公开问题 |

## 4. 排除和后续验证

未采用未核实的论坛经验、单一榜单或厂商营销数字作为架构排名；未将历史 0.3.0 文档的 latest 标记当 A2A 当前稳定版。未声称角色提示词可以解决资源竞争、团队功能自动持久恢复、不同模型天然独立、签名即可信行为、或远端任务 exactly-once。近期预印本仅提炼研究方向及适用边界；具体产品主张应固定真实版本后验证。对实际部署，先使用隔离数据和代表性任务做单 Agent 对照、并发资源冲突、消息乱序、预算、取消及端到端集成验收，再将实测结果增量写入。

结论：本模块知识研究通过发布前自审，提供可追溯的工程设计与拟议验证，不是已完成生产集成或独立认证。

# 模块 01 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。检索渠道包括官方工程博客与文档、GitHub 公开架构文档/源码/Issues、研究论文索引。以下来源均在本轮打开或检索并定位到支持段落。只将能核验的公开事实写入，产品内部实现与本地复现不在本次证据范围内。

## 1. 证据索引

| ID | 来源、日期或版本 | 支持的结论 | 边界 |
| --- | --- | --- | --- |
| S01 | [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents)，2024-12-19 | What are agents / When to use / Building blocks：Workflow 与 Agent 的控制权差异、最小复杂度和常用模式 | 官方当前页面有工具生态变更提示，不把历史工具接口当现行标准 |
| S02 | [OpenAI: Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)，2026-01-23 | The agent loop：模型生成最终响应或工具请求，工具结果参与下一次推理 | 文章时间点的设计说明，不保证当前每个分支细节 |
| S03 | [OpenAI: Unlocking the Codex harness](https://openai.com/index/unlocking-the-codex-harness/)，2026-02-04 | Inside the harness / Conversation primitives：核心运行时、App Server、线程/轮次/事件和双向审批 | 不保证全部产品或最新协议字段 |
| S04 | [Claude Code: How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)，滚动文档，2026-12-05 检索 | The agentic loop / Stay safe：环境交互、验证、用户介入、权限与检查点边界 | 依据公开行为文档，不推断未公开运行时源码；文件检查点不等同外部副作用回滚 |
| S05 | [Yao 等：ReAct](https://arxiv.org/abs/2210.03629)，2022-10-06 初版 | 摘要：推理、行动与环境观察交错支持动态决策 | 本次主要核验摘要，不复述实验分数，不要求现代 Agent 暴露私有推理 |
| S06 | [OpenAI Agents SDK: Running agents](https://openai.github.io/openai-agents-python/running_agents/)，滚动文档 | Agent loop / max_turns / error handlers / tool concurrency：循环及终止和错误控制实例 | SDK 输出结束不等于业务成功，预算单位与版本需再确认 |
| S07 | [DeepSeek Harness architecture](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md) / [项目入口](https://github.com/deepseek-ai/deepseek-harness)，master 分支，2026-12-05 查阅 | Cordis / Core services / Session log：可替换插件、Agent 接口和默认 loop、会话事件 | 开发分支快照，未固定 commit，不声称版本兼容性或生产成熟度 |
| S08 | [Pi](https://github.com/earendil-works/pi) / [agent-loop.ts](https://github.com/earendil-works/pi/blob/main/packages/agent/src/agent-loop.ts)，main 分支，2026-12-05 查阅 | 源码中 run loop 的内外循环、steering、follow-up、prepareNextTurn 与事件 | commit 历史页面无法打开，未固定 SHA；仅描述可见代码结构，不推断所有分支或性能 |
| S09 | [OpenHands SDK architecture overview](https://github.com/OpenHands/docs/blob/main/sdk/arch/overview.mdx) / [design principles](https://github.com/OpenHands/docs/blob/main/sdk/arch/design.mdx) / [agent](https://github.com/OpenHands/docs/blob/main/sdk/arch/agent.mdx)，main 分支 | V1 的 SDK/服务/客户端边界及 V0 架构演进背景 | 公开架构说明，不是对 SDK 源码逐行审计 |
| S10 | [LangChain: Building LangGraph](https://www.langchain.com/blog/building-langgraph) / [Graph API](https://github.com/langchain-ai/docs/blob/main/src/oss/langgraph/graph-api.mdx)，工程文章及 main 文档 | Runtime 与 API 分离、结构化步骤与有环图、控制与持久性设计 | 不将图运行时描述为唯一可恢复方案；不照搬旧 API |
| S11 | [Anthropic: Scaling Managed Agents](https://www.anthropic.com/research/managed-agents)，2026-04-08 | 文章说明 session、harness、sandbox 解耦，并指出随模型演进重新评估旧机制 | 托管产品的设计经验，不证明所有应用应采用相同架构 |
| S12 | [mini-SWE-agent 项目文档](https://github.com/SWE-agent/mini-swe-agent/blob/main/docs/index.md)，main 分支 | 小型 Python Agent 的项目定位和版本文档区分 | 项目自述，不采用代码行数或基准排名作为质量证明；独立文档首页返回重定向，改用 GitHub 原始文档 |
| S13 | [Codex issue #37304](https://github.com/openai/codex/issues/37304)，2026 年用户报告 | 目标恢复异常、重复空输出、停止边界故障的案例线索 | 未复现；不作为缺陷普遍性、最新版本状态或实际消耗的已验证证据 |
| S14 | [GitHub Agentic Workflows: Codex reference](https://github.github.com/gh-aw/reference/engines/codex/)，滚动文档 | 运行观察及上下文输入增长诊断；增长不能单独证明失控 | 特定集成的文档，推荐策略不等同 Codex 自身保证 |

## 2. 关键论断交叉核验

| 论断 | 对照依据 | 审查结果 |
| --- | --- | --- |
| 是否需要 Agent 取决于任务路径不确定性与控制权，而非模型数量 | S01、S02、S10 | 支持；明确为选型原则而非性能定律 |
| 工具调用是请求/执行/观察闭环，模型推理与执行环境可分开 | S02、S04、S05、S11 | 支持；不同工具可能由宿主或服务端执行，不限定本地 |
| Harness 可以与界面、模型适配和执行环境解耦 | S03、S07、S09、S11 | 支持；不是必须微服务化 |
| 最终文本与任务验收需要区分 | S04、S06 + 工程综合 | 有依据的设计建议；未声称所有产品已这样实现 |
| 停止与预算必须涵盖外围续接 | S06、S13、S14 + 工程综合 | 有依据的防护建议；案例仅用户报告，未认定当前缺陷 |
| 结构化步骤可帮助恢复和控制 | S03、S09、S10 | 支持；不意味着 while loop 无法持久化或必须采用图 |
| 复杂度与模型迭代应以实际评价重新审视 | S01、S11、S12 | 支持；不宣称简单方案总是优胜 |

## 3. 发布前自审（非独立第三方审核）

| 项目 | 结果 |
| --- | --- |
| 范围 | 覆盖架构定义、Workflow/Agent 选型、Loop、Harness 边界、生命周期、终止、架构演进和故障处理 |
| 技术正确性 | 已明确模型候选与业务成功区别，工具请求与真实执行区别，暂停与终止区别 |
| 反例检查 | 保留固定流程、局部 Agent、可恢复 while loop、正常重复动作、不可取消副作用等边界 |
| 时效 | 旧文章标注年份及工具生态变化；滚动文档标注查阅日期与分支 |
| 证据 | 核心事实对应上表；建议、拟议验收和未复现案例有明确标识 |
| 可读性 | 按原理与问题分为两份正文，避免安装命令、长源码和逐篇翻译 |
| 重复与范围 | 记忆、工具协议、权限、评估等仅保留必要接口，深入内容留给后续模块 |
| 公开安全 | 内容为公开资料原创综合，无个人信息、凭证及私有项目内容 |
| 链接 | 内部链接按目标目录相对路径组织；发布后需要回读核对 |
| 验证限制 | 未运行 Agent、未执行性能基准、未复现 issue、未进行独立 reviewer 审核 |

## 4. 排除及待补充

- Codex core 目录直接打开失败：使用官方工程文章代替，不冒称本次审计了当前 Rust 源码。
- Pi 文件历史页面未打开：保留可访问源码分支链接，不制造固定 commit。
- 第三方恢复的 Claude Code 源码、未经验证的博客及性能榜单不作为核心证据。
- 本次没有穷尽所有项目的 release、issue 和研究论文；将版本固定、源码级复核及模型/Harness 对照实验列为有需要时的增量研究，而不是虚报已完成。
- 以上限制不阻碍发布原理、选型与工程策略；具体产品版本结论或性能主张需补证后再写入。

质检结论：按当前模块的设计知识交付范围通过自审。正文属于证据支持的架构总结和建议，不是运行实测或生产认证。

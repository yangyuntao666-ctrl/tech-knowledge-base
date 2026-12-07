# 模块 02 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。检索官方工程博客和产品文档、GitHub 包文档/公开模板/变更记录/Issues、论文 HTML 或正式会议摘要页，以及近期研究。区分官方行为说明、可见实现、实验结果和原创工程综合；未复现故障、未执行基准。以下 18 组证据均在本轮打开并检查相关内容；源码分支未固定 SHA 的明确标注。

## 1. 证据索引

| ID | 来源和日期 / 版本 | 支持的事实与使用边界 |
| --- | --- | --- |
| S01 | [OpenAI Cookbook: Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)，2026，查阅 12-05 | 目标状态、线程作用域、预算、空闲续接及证据验收。官方机制说明，不保证模型每次正确判断完成 |
| S02 | [OpenAI: Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex)，2026，查阅 12-05 | 计划/实施/验证/修复与中途引导；作者明确为实验，不作生产效果承诺 |
| S03 | [Codex goal continuation template](https://github.com/openai/codex/blob/main/codex-rs/ext/goal/templates/goals/continuation.md)，main，查阅 12-05 | 保留目标范围、基于实际状态判断、区分真实等待与无进展、计划更新不能取代执行；仅核验公开模板，未固定 SHA、未审计整个调度器 |
| S04 | [Claude Code: How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)，滚动文档 | Plan 模式探索而不修改源文件、验证与用户中断；不外推全部工具及安全保证 |
| S05 | [DeepSeek plan-mode](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/plan/plan-mode/README.md) / [tool-todo](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/todo/tool-todo/README.md)，master，查阅 12-05 | 审阅退出、工具不被 plan mode 禁用；Todo 整表替换、会话单一归属、过期提醒默认关闭。包文档是当前分支快照，未固定 SHA；不把提醒当验收或权限控制 |
| S06 | [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)，2025-11-26 | 功能清单、增量实现与验证，防过早宣布完成。特定编码实验，不推断所有任务均需同样工件 |
| S07 | [Anthropic: Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps)，2026-03-24 | 规划/生成/评价分工、迭代；案例中完整 Harness 显著增加成本且 QA 仍漏检。未引用单次实验成本作为通用比例 |
| S08 | [LangChain: Plan-and-Execute Agents](https://www.langchain.com/blog/planning-agents)，2024 | 逐步行动、先计划再执行及重规划、ReWOO、LLMCompiler 对照。历史工程文章，不使用旧示例 API 作为现行标准 |
| S09 | [ReWOO](https://arxiv.org/abs/2305.18323)，2023-05 | Planner/Worker/Solver 与依赖变量的思想；不外推论文旧模型性能和 Token 数字 |
| S10 | [LLMCompiler](https://arxiv.org/abs/2312.04511)，2023-12-07 初版 | 依赖图与并行函数调度。基准收益与任务/模型相关；不将 DAG 自动等同无冲突执行 |
| S11 | [Plan-and-Act](https://proceedings.mlr.press/v267/erdogan25a.html)，ICML 2025 正式论文页 | 规划与执行分离的长任务研究方向；本轮以正式摘要为依据，不宣称复现训练或性能 |
| S12 | [Deep Agents 变更记录](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/CHANGELOG.md) / [固定提交 9340518a26c4287f9ad0c543edc9b69106c15154](https://github.com/langchain-ai/deepagents/commit/9340518a26c4287f9ad0c543edc9b69106c15154) / [官方文档源码](https://github.com/langchain-ai/docs/blob/main/src/oss/deepagents/overview.mdx) | 0.7.0（2026-07-29）移除默认 TodoListMiddleware，需按需添加；固定提交为变更证据，不假设未来版本不变 |
| S13 | [Cursor: Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents)，2026，查阅 12-05 | 多角色探索与协调结构，过多/过少结构的代价、漂移及重新聚焦；厂商研究报告，不外推规模和效率 |
| S14 | [Valmeekam 等：On the Planning Abilities of Large Language Models](https://arxiv.org/abs/2305.15771)，2023-05-25 初版 | 形式任务下 LLM 计划与外部规划器、验证器配合。历史模型及基准不能代表 2026 模型能力；本文仅提炼验证思想 |
| S15 | [Do LLM Agents Execute the Plans They Declare?](https://arxiv.org/abs/2609.38108)，2026-09-29，预印本 | 规划模式选择与实际执行忠实性分离；模式特定执行器的实验动机。不引用尚未复现的数值，不认定所有场景应固定模式 |
| S16 | [Agent Planning Benchmark](https://aclanthology.org/2026.findings-emnlp.1041/)，Findings of EMNLP 2026，2026-10 | 正式会议摘要页：规划专项诊断覆盖整体/逐步反馈及工具干扰、损坏与不可解任务；不能代替业务 E2E 评估 |
| S17 | [AdaPlanBench](https://arxiv.org/abs/2606.05622)，2026-06-04，预印本 | 动态揭示的用户与环境约束使自适应规划困难。家庭任务基准，不外推到全部软件任务 |
| S18 | [Codex issue #21327](https://github.com/openai/codex/issues/21327)，2026-05-06 / [#41066](https://github.com/openai/codex/issues/41066)，2026-08-27 | 用户报告清单陈旧、UI 模式与实际行为不一致。未复现，后者已关闭但不能证明修复或根因；仅作故障设计线索 |

补充阅读：[CoPE, ICML 2026](https://proceedings.mlr.press/v306/liu26az.html)，正式摘要页讨论规划与执行协调的模型优化；由于其重点是训练，本次未将其作为生产运行控制的主要证据，也不展开算法训练细节。

## 2. 重要主张交叉核验

| 主张 | 依据 | 审查与反例 |
| --- | --- | --- |
| 目标应与计划及真实进度分开 | S01、S03、S06、S18 | 工程综合建议；短任务可合并表示，但仍需明确完成条件 |
| 自治度/规划粒度应根据问题选择 | S08–S11、S13、S15 | 支持策略差异；不能给出普适模式排名；规划本身也有成本 |
| 计划模式不是通用安全边界 | S04、S05 | 明确产品差异；DeepSeek 包指导不禁工具是官方明文，不可把审批当隔离 |
| 计划正确与执行正确需要分开验证 | S07、S14–S16 | 支持；有依据的重规划不是错误，不能单用原始步骤遵循率判断 |
| 任务清单和实际验收可能不一致 | S05、S06、S18 | 真实案例为报告非实测；提醒属于软引导 |
| 动态约束变化要求重新评估 | S01–S03、S15、S17 | 综合建议：记录变化及影响；重大范围或授权变化不能擅自执行 |
| 有界继续、停止、预算与证据验收 | S01、S03、S06 | 官方具体设计及综合策略；不是所有 SDK 的共同实现 |
| 并行应尊重依赖与资源冲突 | S10、S13 + 工程综合 | 论文依赖调度支持前半；读写冲突、预算与审批属于额外生产约束 |
| Todo 是可选能力，不应假定默认存在 | S05、S12 | 具体版本的变更有固定提交；其他版本需复核 |

## 3. 发布前自审记录（非独立审稿）

| 检查项目 | 结果 |
| --- | --- |
| 范围与重复 | 聚焦目标契约、规划策略、任务粒度、重规划、进度、验收与规划预算；通用运行时承接模块 01，未提前建设后续模块 |
| 证据与技术正确性 | 18 组证据具备原始链接、日期/版本及边界；关键建议标注为工程综合，不宣称已有实测 |
| 版本与时效 | 采用 Deep Agents 0.7.0 固定提交纠正默认 Todo 旧认知；滚动文档与历史研究分开；纳入 2026 年正式会议及预印本资料 |
| 反例 | 明确简单任务无需计划、依赖图非通用流程、合理重规划非违规、外部等待非停滞、进度 UI 不是真实状态 |
| 安全与约束 | 计划指导/审批/强制权限区分，未知副作用不可盲目重试；公开资料原创整理 |
| 可操作性 | 有选型依据、诊断表、修复策略、验证场景与通用示例 |
| 链接及结构 | 已检查正文与证据、总规划、模块 01 的相对路径及 Markdown 围栏；发布后回读验证 |
| 局限 | 未运行模型、复现 issue、执行基准或调用独立 reviewer；部分仓库未固定提交；Plan-and-Act、APB、CoPE 仅依据正式摘要页，不做数值比较 |

## 4. 筛选与待补充

- 不使用非官方 Claude Code 恢复源码，也不将无明确原始依据的社区教程作为核心证据。
- 未将 Deep Agents 早期默认 Todo 的说明直接写作当前事实；保留固定版本变更作为纠错证据。
- 未将 Plan Mode 统一描述成只读模式，已按产品实际公开说明区分。
- 未找到并验证一个足以覆盖所有场景的通用最优规划算法；不构造此类结论。近期研究是候选方法和诊断依据。
- 本轮没有穷尽 2026-12-05 前所有新研究；若后续确需特定版本生产行为，固定源码快照并实测，再更新相关笔记。

结论：按模块 02 的知识建设范围通过发布前自审。交付的是有证据边界的工程知识，不是生产认证或第三方独立评审。

## 5. 增量专项：目标漂移与持续目标保持（2026-12-07）

[专项正文](目标漂移与持续目标保持.md)。以下 G01–G12 为本轮重新读取或新增的来源组，与原 S01–S18 编号独立，不作为全部新增独立研究计数。

| ID | 原始来源与版本 | 支持内容与边界 |
| --- | --- | --- |
| G01 | [Evaluating Goal Drift in Language Model Agents, AIES 2025](https://ojs.aaai.org/index.php/AIES/article/view/36541)，2025-10-15；[技术报告 v1 HTML](https://arxiv.org/html/2505.02709v1)，2025-05-05 | 模拟竞争目标、目标切换、行动与不行动、模式模仿相关性；已读正式摘要及报告相关结构，不外推长上下文阈值 |
| G02 | [Measuring and Controlling Instruction (In)Stability in Language Model Dialogs](https://arxiv.org/abs/2402.10962)，COLM 2024 | 对话指令漂移、提示重复、CFG、split-softmax；已读实验/干预相关章节，历史模型及特定测试限制 |
| G03 | [LLMs Get Lost In Multi-Turn Conversation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/59f6421e64707225fdf5b28840679a07-Abstract-Conference.html)，ICLR 2026 | 正式摘要：逐步需求、过早假设、后续恢复不足；非全部工具任务 |
| G04 | [Drift No More? Context Equilibria](https://arxiv.org/abs/2510.07777)，2025-10-09 预印本 | 逐轮 KL 漂移及提醒干预，特定模拟环境；不使用为通用业务度量 |
| G05 | [Push Your Agent](https://arxiv.org/abs/2605.23574)，2026-05-22 预印本 | QGP、PushBench、StateQGP/UnitQGP 与完成门禁/记忆基线比较；已读控制器及实验章节，限定可验收数量目标，未复现 |
| G06 | [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)，滚动官方指南 | 线程级持久目标、可审计完成契约、预算与生命周期；不保证运行时无缺陷 |
| G07 | [Codex continuation.md 固定提交](https://github.com/openai/codex/blob/474d0572d3bd0ae6f75a88d350a17180ca628e74/codex-rs/ext/goal/templates/goals/continuation.md)，本轮直接 GitHub 回读 blob d8ebe687ad1611a43f3277753f7832b93b2b8324 | 目标缺失/截断时读取全目标、范围保持、进展/真实等待/无进展分类、完成审计；提示文本不是实际硬强制或发布版保证 |
| G08 | [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)，2025 年工程文章 | 功能清单、进度文件、Git、单功能推进、端到端测试；厂商实验，文件指令非强制权限 |
| G09 | [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)，2026 年工程文章 | 规划/生成/评价分工、sprint contract、逐项简化和 evaluator 局限；非普遍收益 |
| G10 | [Codex #19910](https://github.com/openai/codex/issues/19910)，2026-04-28，读取时 closed | 压缩后全目标和审计丢失的用户报告及局部补丁经验；未核修复或复现 |
| G11 | [Codex #34657](https://github.com/openai/codex/issues/34657)，2026-07-22，读取时 open | 反复规划而未交付核心产品的报告；未核真实计费、完整运行或根因 |
| G12 | [Codex #53814](https://github.com/openai/codex/issues/53814)，2026-10-14，读取时 open | 文件引用目标被误判完成的报告，含作者提供的对照；未独立核验原始 trace 或根因 |

增量自审：区分目标漂移与合法重规划、提示重复与硬门禁、真实等待与无进展、局部通过与全局验收。明确 G05 数量目标与开放任务差别、G04 预测分布度量不可直接代替业务指标、G07 固定主分支文件不等于用户安装版本。所有案例均为公开报告的原创概述，未复制个人标识和私有配置。专项方案、指标及提示词属于工程综合建议，未部署、未复现论文或 issue、未进行 A/B 实验、无独立 reviewer。arXiv G01 v2 和 Anthropic research 路径打开失败，改用可访问的 v1 HTML / engineering 原文；未将不可读内容作为证据。通过后以 GitHub 提交及回读为准。

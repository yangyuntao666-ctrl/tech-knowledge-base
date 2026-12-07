# 模块 12 · 来源与质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md) · [专题来源索引](../../SOURCES.md)

核验日期：2026-12-07。下列 20 组来源已打开可访问文档正文或研究网页/摘要（同组多链接为相关资料）。动态文档抓取快照可能滞后；不声称已经验证当前 SDK、API 或产品 UI 的全部功能。本轮未运行评估平台、未复现论文或 benchmark 审计。

| ID | 原始出处及日期/版本 | 支持范围与限制 |
| --- | --- | --- |
| S01 | [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)，2026-01-09 | 任务、尝试、grader、轨迹/环境结果、重复可靠性和早期评估实践；厂商经验不等于通用固定样本数 |
| S02 | [OpenAI Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)，动态文档 | 目标、数据、代码/模型/人工评分、偏差、持续评估与边界案例；不采用未验证模型推荐 |
| S03 | [OpenAI Evaluate agent workflows](https://developers.openai.com/api/docs/guides/agent-evals)；[Trace grading](https://developers.openai.com/api/docs/guides/trace-grading)，动态快照 | 从轨迹诊断过渡到数据集与重复测试；当前检索摘要与打开快照时效不同，不据此确认产品 UI 或服务生命周期 |
| S04 | [OpenAI: Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)，2026 年公开工程文章 | Codex Skill 的目标、结构化执行记录、确定性检查、rubric、构建及成本；历史 CLI 示例不保证当前行为 |
| S05 | [LangSmith Evaluation types](https://docs.langchain.com/langsmith/evaluation-types)，动态文档 | 离线/在线、回归、评估器类型与反馈；不依赖具体 SDK 版本 |
| S06 | [Inspect AI](https://inspect.aisi.org.uk/) · [Scorers](https://inspect.aisi.org.uk/scorers.html) · [Sandboxing](https://inspect.aisi.org.uk/sandboxing.html)，动态文档 | Task、sample、scorer、指标、自定义环境与隔离；未实测配置或证明容器安全 |
| S07 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)，2023-06，arXiv 可读网页 | 位置、冗长、自我偏好等及人工一致性；不外推历史准确率至新模型与业务 |
| S08 | [JudgeBench](https://arxiv.org/abs/2410.12784)，2024-10 初版，2025-04 v2 | 困难事实/逻辑正确性回答对，用于检验 judge；不等同开放领域或完整系统验收 |
| S09 | [Reliability without Validity](https://arxiv.org/abs/2606.19544)，2026-06 预印本摘要 | 一致性、有效性及偏差可能分离；未核正式发表、未读完整实验细节，不引用固定数字 |
| S10 | [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374)，2021-07 v2 | HumanEval 可执行验证与 pass@k；经典采样估计，独立生成及固定任务假设 |
| S11 | [τ-bench](https://arxiv.org/abs/2406.12045)，2024-06 | 动态用户模拟、最终数据库状态与 pass^k；特定领域与模拟器 |
| S12 | [τ²-bench](https://arxiv.org/abs/2506.07982)，2025-06 | 双控制共享环境、组合任务、用户/Agent 协作；不外推所有客服任务 |
| S13 | [Ragas](https://arxiv.org/abs/2309.15217)，2023-09 初版，2025-04 v2 | 检索与生成多维评估，reference-free 方案；不是事实正确性保证 |
| S14 | [AgentDojo](https://arxiv.org/abs/2406.13352)，2024-06 初版，2024-11 v3 | 不可信工具数据下的 Agent 安全与任务评估；场景有限，未复现实验 |
| S15 | [SWE-bench](https://arxiv.org/abs/2310.06770)，2023-10 初版，2024-11 v3 | 真实 GitHub 问题与可执行环境；历史任务覆盖及测量局限 |
| S16 | [Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/)，2024-08-13，页面更新 2025-02-24 | 初期人工筛选、任务规格、测试与环境质量；与后续审计一起阅读 |
| S17 | [Why SWE-bench Verified no longer measures frontier coding capabilities](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)，2026 年公开审计 | 138 个经常失败任务的专项审计、过窄/超规格测试、污染证据；非全量随机估计，未独立复现 |
| S18 | [Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/)，2026-07-08 | SWE-bench Pro 审计、过严与低覆盖、规格问题、误导提示；机构自述研究，不视作本仓库实测 |
| S19 | [Google SRE Workbook: Canarying Releases](https://sre.google/workbook/canarying-releases/)，经典书章 | 受控灰度、指标与回退；迁移到 Agent 需另加任务质量与副作用约束 |
| S20 | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)，官方入口，框架发布于 2023-01-26 | 生命周期信任与风险治理，自愿框架；不声称法规或合规认证 |

## 发布前质检与反例复核

- **覆盖与范围**：任务契约、数据集、确定性和独立验收、模型评估器与元评估、随机性、统计对照、回归、灰度、生产反馈、安全/隐私、案例审计均覆盖。相邻模块使用相对链接；生产整体架构留待模块 13。
- **技术区别**：业务结果与轨迹、pass@k 与 pass^k、单次任务与重试策略、评分可靠性与有效性、模型一致与真实正确、离线与线上、开发集与冻结集、拒答与无效执行均明确区分。
- **统计复核**：p=0.8，k=3：1-0.2³=0.992，0.8³=0.512；二项零失败单侧上界 1-0.05^(1/n)；组合公式限定独立采样与 n≥k；分层与重复试验不独立时不直接外推。配对例 80+12-7=85；恒接受示例 90% 准确率且 100% 不合格漏拦。未伪造实验数据。
- **反例**：合法替代解可被过窄测试拒绝；低覆盖错误实现可通过；模型评委一致但错误；多次抽样成功不代表能选出正确候选；平均分掩盖高风险失败；无显著差异不等于非劣效；冻结集被反复调参会污染；未知、跳过和环境错误不能默认为通过。
- **证据版本与边界**：论文摘要、动态官方文档与机构审计分开；不以预印本证明实际效果。SWE-bench 审计注明选择偏差；不把开放基准或某次审计的缺陷率当作所有模型/任务指标。本文具体运行手册、配置、伪代码及门槛设计为综合建议。
- **安全与公开性**：只使用公开来源和虚构案例；不写入私有资料、真实凭证或内部日志。评估环境、隐藏测试、评分器及发布授权隔离，不重放生产写操作。
- **审核方式及未验证项**：同一助手按独立审查视角自审，无独立 reviewer；未运行 Inspect、LangSmith、Codex Skills eval、真实工具环境、统计实验及生产灰度；未对公开 benchmark 重新评分。实际应用前按工程文档进行对照和验收，正式发布以 GitHub 提交及回读为准。

## 排除项

未能打开 LangSmith align-evaluator 具体页面；Anthropic research 路径及部分带查询参数的 OpenAI 页面打开失败，改用实际可访问的官方同主题页面；不采用检索中不相关 arXiv 结果或未核实的营销排名。OpenAI trace grading 的检索摘要与打开快照存在时效差异，未据此断言服务当前可用或已关闭。未来有必要可补充固定版本实现、专门领域评估和真实压测，但本轮不扩大模块范围。

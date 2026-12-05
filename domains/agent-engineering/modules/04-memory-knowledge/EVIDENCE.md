# 模块 04 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。检索官方工程文章、产品文档、公开仓库设计说明与模板、社区项目和 Issues、论文摘要及研究机构页面。以下 20 组来源均已在本轮打开并定位相关信息；原文与研究摘要的证据级别不同。未进行运行时验证、性能测试或独立第三方审查。

## 1. 证据索引

| ID | 来源与日期/版本 | 证据及使用边界 |
| --- | --- | --- |
| S01 | [Cognitive Architectures for Language Agents (CoALA)](https://arxiv.org/abs/2309.02427)，2023-09-05 初版，2024-03-15 v3 | 语言 Agent 的认知架构视角；术语是分析框架，不是统一工业标准 |
| S02 | [LangChain Memory overview 源文档](https://github.com/langchain-ai/docs/blob/main/src/oss/concepts/memory.mdx)，main，2026-12-05 查阅 | 线程状态与跨会话命名空间、语义/情景/程序性分类、实时与后台写入；其中历史产品举例不作为当前产品设置证据 |
| S03 | [Codex memory pipeline](https://github.com/openai/codex/blob/main/codex-rs/memories/README.md) / [stage one](https://github.com/openai/codex/blob/main/codex-rs/memories/write/templates/memories/stage_one_system.md) / [consolidation](https://github.com/openai/codex/blob/main/codex-rs/memories/write/templates/memories/consolidation.md)，main | 两阶段提取和集中巩固、有限候选、并发及退避、结果分类、来源差异与删除衍生内容的提示约束。公开 README/模板，不证明每次执行均正确；未固定 SHA |
| S04 | [Codex Memories 官方文档](https://learn.chatgpt.com/docs/customization/memories?surface=app) / [read path template](https://github.com/openai/codex/blob/main/codex-rs/ext/memories/templates/memories/read_path.md)，滚动文档/main | 本地 Codex 与网页记忆区分、后台生成；轻量导航、风险与核实成本相关的召回策略。旧 developers.openai.com/codex/memories 链接重定向到当前文档；模板非全部产品统一行为 |
| S05 | [Anthropic: The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)，2026-11-06 | 记忆读取和使用、后台巩固纠错、Wiki 组织与并发写入实验。依据官方工程文章案例，不将实验数字作为普适收益 |
| S06 | [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)，2023-10-12 初版 | 分层存储和有限上下文下的信息调入；历史研究，不等同当前 Letta 实现 |
| S07 | [Letta: Memory & dreaming](https://docs.letta.com/configuration/memory) / [MemFS 概念文档源码](https://github.com/letta-ai/letta-docs-md/blob/main/concepts/memfs/index.md)，滚动文档/main | Git 支持的跨会话记忆、显式教导、后台巩固、修改的同步边界；不采用旧版本 memory block 接口或声称 Git 提交即彻底删除 |
| S08 | [Mem0 论文](https://arxiv.org/abs/2504.19413)，2025-04-28 / [Add Memory](https://docs.mem0.ai/core-concepts/memory-operations/add) / [Delete Memory](https://docs.mem0.ai/core-concepts/memory-operations/delete)，滚动文档 | 长期事实提取、巩固和检索，文档化的记忆写入/删除操作；论文作者报告的实验不视为独立结果，删除 API 不证明全应用合规 |
| S09 | [Graphiti](https://github.com/getzep/graphiti) / [Zep 论文](https://arxiv.org/abs/2501.13956)，2025-01-20 | 事实有效时间、来源事件、动态关系与混合检索；官方 README/作者论文，不采纳宣传性性能排名；Graphiti 框架和 Zep 托管产品不混同 |
| S10 | [Anthropic: Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval)，2024-09-19 | 文档片段增加上下文、混合检索及重排的实验依据；与模块 03 关联，参数和收益不外推 |
| S11 | [Microsoft GraphRAG 文档](https://microsoft.github.io/graphrag/)，滚动文档 | 文本单元、实体关系、社区总结及全局/局部搜索；文档中的比较属于特定研究路线，不证明所有语料都需要图谱 |
| S12 | [Claude Code: How Claude remembers your project](https://code.claude.com/docs/en/memory)，2026-12-05 查阅 | 人工指令与自动经验笔记、索引与主题文件、作用域、审查编辑、机器本地边界；文档说明两者是上下文而非强制配置，不沉淀可能变动的大小阈值为通用原则 |
| S13 | [DeepSeek Harness Session 官方设计](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/session.md)，master / [社区 Discussion #10872](https://github.com/deepseek-ai/deepseek-harness/discussions/10872)，2026-10-24 相关说明 / [RestRegular/dsh-memory](https://github.com/RestRegular/dsh-memory) | 官方会话事件及派生历史；社区插件自述的作用域、摘要召回、修订和临时状态策略。明确为独立社区项目，不归为 DeepSeek 官方长期记忆，不审计其安全承诺 |
| S14 | [Codex issue #18343](https://github.com/openai/codex/issues/18343?timeline_page=1) / [#54260](https://github.com/openai/codex/issues/54260)，后者 2026-10-15 | 用户提出分域记忆与受审清理需求；用于发现工程问题，不声称实测、当前缺陷或官方修复承诺 |
| S15 | [Microsoft Research: MemoryDojo](https://www.microsoft.com/en-us/research/publication/memorydojo-benchmarking-poisoning-through-llm-agent-memory/)，2026-11 / [MemSecBench](https://arxiv.org/abs/2607.27080)，2026-07-29 | 不可信内容的跨会话持续影响、记忆生命周期和修复评估。研究机构摘要与论文页，未复现，不转载攻击步骤或普适成功率 |
| S16 | [LongMemEval](https://arxiv.org/abs/2410.10813)，2024-10-14 初版、2025-03-04 v2 | 长期交互记忆五类能力与索引/检索/阅读分析框架；摘要级核验，不作系统排名 |
| S17 | [MemoryAgentBench: Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions](https://arxiv.org/abs/2507.05257)，2025-07-07 初版、2026-06-28 v4 | 准确召回、测试时学习、长程理解、选择性遗忘；核验论文摘要和版本信息，不采用实验排名 |
| S18 | [LoCoMo: Evaluating Very Long-Term Conversational Memory of LLM Agents](https://aclanthology.org/2024.acl-long.747/)，ACL 2024 | 正式论文页面，长期对话记忆评估背景；不能仅据此评估真实任务状态、安全与删除 |
| S19 | [HEAMS: Holistic Evaluation of Agent Memory Systems](https://arxiv.org/abs/2611.20144)，2026-11-15 预印本 | 任务效率之外的纠正、删除、不当披露及污染风险。依据摘要，不宣称复现实验或正式发表 |
| S20 | [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564)，2025-12-15 初版 | 形式、功能及动态机制的统一分析视角；作为综述参考，不采用不经核验的单个系统实现或分类作为唯一标准 |

## 2. 交叉核验与反例

| 核心论断 | 依据 | 复查结论 |
| --- | --- | --- |
| 记忆不是对话、上下文或权威业务状态的同义词 | S01、S02、S06、S20 与模块 01–03 | 术语有重叠；短期状态可持久化，外部长期记忆不等于参数学习 |
| 写入应按价值与范围控制，实时和后台可以组合 | S02–S05、S07、S08 | 支持架构思想；后台并不自动更准确，且存在延迟和并发成本 |
| 自动经验与强制规则应分离 | S04、S12、S15 | 官方文档与安全研究支持；规则仍需执行入口保证，不只靠文件文本 |
| 文件、结构化记录、向量和时序图谱各有适用范围 | S06–S12 | 无证据支持单一存储普适优胜；图谱实体消歧与时间推断可能出错 |
| 原始证据与派生记忆需要关联 | S03、S05、S09、S11 | 有公开实现与实验支持；并非所有原始资料可以永久保存 |
| 删除来源应处理独占支持的衍生信息 | S03、S08、S19 | 区分来源撤销与主体级删除请求；不能以剩余副本绕过删除意图 |
| 记忆安全应检查写入、召回和实际动作 | S13、S15、S19 | 社区功能声明不等于安全审计；研究只是风险证据，不给攻击操作方法 |
| 评估不能只比较召回或问答成绩 | S05、S15–S20 | 增加真实任务、更新、遗忘、隔离及成本验证；未实测本文策略 |
| 用户画像与领域知识分开、索引可重建 | S02、S09–S12 + 工程综合 | 设计建议，非所有框架的原生能力；分域需真实权限、索引需版本治理 |

## 3. 发布前质检（自审，非独立审稿）

| 检查项 | 结果 |
| --- | --- |
| 主题覆盖 | 分类、写入、巩固、存储、RAG 生命周期、召回、纠错、遗忘、隔离、评估均覆盖 |
| 模块边界 | 上下文窗口、压缩与缓存引用模块 03；任务事实承接模块 01/02；事务、安全和完整评估留待后续 |
| 重要事实与来源 | 官方设计、源码模板、社区自述、问题请求和研究摘要区分；没有证据的内部实现及性能结论不发布 |
| 时效与纠错 | Codex 旧文档重定向更新；Claude Code 人工规则不是强制权限；Letta 历史研究与现有文件系统分开；DeepSeek 社区插件不归为官方 |
| 反例 | 记忆不一定有益，长短期不等于持久/非持久，图谱不必需，删除搜索无结果不代表物理清除，时间新不代表事实可靠 |
| 工程应用 | 数据契约、候选与更新策略、来源依赖、删除传播、索引一致性、15 类问题、评估与渐进实施 |
| 公开安全 | 通用原创示例与公开资料，不含私人画像、私有项目资料、凭证或真实内部数据 |
| 文档结构 | 三份文档、相对链接、元数据、证据编号及围栏检查；提交后回读确认 |
| 限制 | 未固定所有开源分支 SHA、未做完整源代码审计、未运行记忆系统或复现论文/Issues、未调用独立 reviewer |

## 4. 排除与后续增量

- 不采用第三方记忆榜单的未经统一复现的数字，不把特定供应商的成绩当成通用最优。
- 不把公开仓库社区插件与官方内核混为一谈，未进行插件安装或安全审计。
- 不使用旧版 API、历史产品设置或绝对化的固定 TTL、top-K、自动记忆条数作为当前事实或通用阈值。
- 未声称长期记忆能够修改模型参数、保证隐私合规或无损学习；这些能力分别需要特定机制和验证。
- 后续针对具体项目选型时，固定实际版本、核实接口和数据保留约束，运行代表性多会话任务、更新冲突、删除重建及隔离测试，再补充实测结果。

结论：按模块 04 的知识研究范围通过发布前自审；此为可追溯的工程知识与建议，不是生产认证。

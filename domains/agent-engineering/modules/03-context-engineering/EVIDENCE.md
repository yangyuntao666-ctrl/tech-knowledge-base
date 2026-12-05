# 模块 03 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。以官方工程文章、产品及 API 文档、开源仓库架构与可见源码、论文正式摘要、研究机构原文和公开问题记录为证据。以下 23 组来源已在本轮打开并定位相关内容；滚动文档及未固定提交的分支不能代替版本承诺。论文正式摘要或 HTML 内容的核验不等于完整实验复现。

## 1. 来源索引

| ID | 来源 / 日期或版本 | 支持的内容及证据边界 |
| --- | --- | --- |
| S01 | [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)，2025-09-29 | 上下文选择、按需探索与预取组合、渐进式加载、长任务压缩及隔离；经典原理，具体工具实现以新文档复核 |
| S02 | [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)，TACL 2024 | 多文档问答和键值检索的位置及长度影响；核验正式摘要，不把历史实验结论外推所有新模型 |
| S03 | [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)，2026 年文章 | 小型入口、结构化知识、渐进式披露与自动检查；特定工程经验，不设全局文档行数限制 |
| S04 | [Agent Skills specification](https://agentskills.io/specification)，滚动规范，查阅 12-05 | metadata、instructions、resources 按需分级加载；规范中的长度为建议，不等于所有宿主自动实现 |
| S05 | [Claude Code: How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) / [Skills](https://code.claude.com/docs/en/skills)，滚动文档 | 会话与窗口区别、自动压缩及过早指令遗失、工具和 Skill 按需加载、子 Agent 隔离及 fork 例外；不是对未公开算法的源码审计 |
| S06 | [Anthropic: Introducing Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval)，2024-09-19 | 混合检索、片段上下文与重排的实验依据；top-K、向量模型和收益数字依赖当时数据与测试 |
| S07 | [JetBrains Research: The Complexity Trap](https://kairos.jetbrains.com/research/articles/the-complexity-trap)，2025 DL4C @ NeurIPS，研究机构文章 | 对比旧观察遮蔽、LLM 摘要和原始历史，指出摘要可能增加执行轨迹；具体 SWE 任务、模型与窗口设置，不外推普适排名 |
| S08 | [OpenAI: Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)，2026-01-23 | 文章说明当时无状态请求、前缀缓存、阈值压缩及压缩接口演进；不声称当前所有 Codex 模式仍使用同一协议 |
| S09 | [OpenAI API: Compaction](https://developers.openai.com/api/docs/guides/compaction?site_locale=en)，滚动文档，查阅 12-05 | Responses 自动/显式压缩、链式输入、不透明压缩项及完整窗口处理；以支持模型和当前接口为准，不可将加密项当普通文本摘要 |
| S10 | [Claude API: Manage tool context](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context)，滚动文档 | Tool search、programmatic tool calling、缓存、context editing 的不同职责；不照搬特定数量或费用参数 |
| S11 | [Claude API: Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing)，滚动文档 | 服务端清除工具结果/思考块、客户端历史仍由应用管理、与缓存的交互；beta 功能及计量需复核 |
| S12 | [Claude API: Compaction overview](https://platform.claude.com/docs/en/build-with-claude/compaction)，滚动文档 | 按需、阈值与自定义摘要的区别；支持范围及 beta 状态可能变动 |
| S13 | [DeepSeek Harness: compaction subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/compaction.md) / [basic package](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/compaction/compaction-basic/README.md) / [2026-07-20 routed context policy](https://github.com/deepseek-ai/deepseek-harness/blob/master/.agents/notes/implemented/architecture/2026-07-20-routed-model-context-and-compaction-policy.md)，master | 真实路由容量、pressure/overflow、可选裁剪、配对区间、恢复要求及摘要模型容量；当前分支及设计记录，未固定 SHA 或实测 |
| S14 | [Pi: compaction docs](https://github.com/earendil-works/pi/blob/main/packages%2Fcoding-agent%2Fdocs%2Fcompaction.md) / [compaction.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts)，main | 原始条目与投影、保留边界、恢复顺序、按路由预算配置；检查了文档及可见源码入口，未固定 SHA 或完成源码审计 |
| S15 | [LangChain Deep Agents overview (JS)](https://docs.langchain.com/oss/javascript/deepagents/overview)，滚动文档 | 结果卸载、摘要、文件系统与上下文隔离；JS 版官方概述，不据此推断 Python 每个版本默认配置 |
| S16 | [OpenAI: Understanding prompt injections](https://openai.com/safety/prompt-injections/)，滚动安全说明 | 外部不可信指令及分层防护；不保证任何单独标签或提示词可以消除攻击 |
| S17 | [OpenAI API: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)，滚动文档，查阅 12-05 | 前缀复用、缓存命中/计费、配置与压缩影响；模型价格、寿命、最小阈值都可能更新，不沉淀为通用常数 |
| S18 | [Microsoft Research: Benchmarking Long-Horizon Agent Context Compaction with CompactionBench](https://www.microsoft.com/en-us/research/publication/benchmarking-long-horizon-agent-context-compaction-with-compactionbench/?lang=zh-cn)，2026-11，预印本介绍 | 真实编码会话分析、重复压缩基准、异步渐进压缩 APEC 与前缀复用方向；本次依据研究机构页面摘要，未分析 PDF 或复现数值 |
| S19 | [Context Compression for LLM Agents: A Survey of Methods, Failure Modes, and Evaluation](https://aclanthology.org/2026.emnlp-main.2396/)，EMNLP 2026 | 正式会议摘要中的三类失败阶段及状态与结构保持问题；不声称全文覆盖所有方法或复现实验 |
| S20 | [CompAct-Bench](https://arxiv.org/abs/2611.25673)，2026-11-19，预印本 | 在已成功轨迹不同位置引入压缩并评估后续任务完成；不是生产任务的直接性能保证 |
| S21 | [Benchmarks Are Surprisingly Compaction-Friendly](https://arxiv.org/abs/2610.31778)，2026-10，预印本 | 固定 OpenCode scaffold 的压缩对照与任务约束遗失；页面摘要和正文的模型计数表述存在差异，未采纳确切模型数量或性能数字；不以其证明普适阈值 |
| S22 | [Scaling Long-Horizon Agent via Context Folding](https://proceedings.mlr.press/v306/sun26x.html)，ICML 2026 正式论文页 | 上下文折叠的研究方向；仅核验正式摘要，作为探索性阅读，不当作无需训练即可落地的成熟方案 |
| S23 | [Codex issue #38931](https://github.com/openai/codex/issues/38931) / [#43963](https://github.com/openai/codex/issues/43963)，2026-08/09（后一问题含 2026-10-30 追加分析） | 用户报告重复已完成任务、压缩超限及评论者特定版本恢复缺口分析；不是已独立复现、官方已修复或所有版本普遍缺陷的证明 |

## 2. 高影响结论与交叉检查

| 结论 | 对照证据 | 反例、边界与质检处理 |
| --- | --- | --- |
| 大窗口不等于可靠利用全部内容 | S01、S02、S19 | 历史实验任务有限；全局比较可能需要完整上下文，不宣称短输入总是更好 |
| 渐进式加载与按需检索应结合必要常驻信息 | S01、S03–S06、S10 | 探索可能慢且遗漏必要内容；硬约束不应只藏于深层资源 |
| 滑动窗口、摘要、关键提取、掩码、卸载互补 | S01、S07、S11、S14、S15 | 简单裁剪在特定实验中有效；关键信息不可重取时不能随意移出 |
| 压缩不应是唯一权威状态来源 | S05、S14、S19、S21、S23 + 模块 02 | 有损摘要可能保留事实却丢失完成状态或约束；外部记录也可能错误，必须核验 |
| 路由变化与工具配对需要压缩策略感知 | S09、S13、S14、S23 | 实际协议不同；不得直接删减供应商要求完整回传的窗口 |
| 预算预留、无进展停止和有限恢复 | S13、S14、S23 + 工程综合 | 单个不可裁剪输入或摘要模型超限可能使压缩无效；不能无限重试 |
| 缓存与压缩是不同层面的优化 | S08、S11、S17、S18 | 压缩可能降低缓存复用；缓存不释放逻辑窗口；具体账单依供应商计量 |
| 外部内容与权威指令区分 | S05、S16 + 工程综合 | 标签与过滤不是充分防御；真实工具入口与权限仍需约束 |
| 应测端到端结果及约束保持，而非只测压缩率 | S07、S18–S21 | 近期论文与基准未复现；不引用其数值为系统通用默认参数 |

## 3. 发布前质检（自审，非独立第三方）

| 检查项 | 结果 |
| --- | --- |
| 主题覆盖 | 上下文组成、容量与计量、渐进式加载、按需检索、窗口/摘要/关键提取组合、污染/冲突、缓存、恢复与评估已覆盖 |
| 模块边界 | 承接模块 01/02 的真实状态和目标契约；长期记忆、工具协议、持久化、安全、成本与完整评估不提前展开 |
| 概念正确性 | 区分模型上下文、历史、外部记忆与权威状态；区分缓存、卸载、裁剪、摘要和供应商不透明压缩 |
| 时效与证据 | 23 组原始来源已核验相关段落或摘要；明确历史版本、滚动文档、公开报告及预印本边界 |
| 反例检查 | 包含长上下文必要场景、简单遮蔽、不可重取证据、跨模型预算、单个超大输入、压缩并发与 cache 失效 |
| 工程应用 | 提供诊断表、状态契约、压缩流程、业务示例和拟议验证，不给出武断固定窗口大小 |
| 公开安全 | 仅公开资料原创总结，不含私有仓库内容、真实业务数据、凭证或私人记录 |
| 文档结构 | 正文、工程问题、证据拆分；相对路径、Markdown 围栏和必要元数据检查，提交后回读确认 |
| 研究限制 | 未实际运行 Agent、压缩算法、模型性能基准或复现 issue；未调用独立 reviewer；开源分支未锁定完整 commit，论文未作全文实验审计 |

## 4. 筛选、纠错及待补充

- 不使用博客的固定 Token 比率、固定最近消息数量作为通用推荐。Pi 等项目默认值属于具体版本配置，不纳入通用阈值。
- 不沿用“所有压缩都生成可读摘要”“压缩等于删除原历史”“扩大窗口就能解决遗忘”“缓存能释放窗口”等不准确说法。
- 2026 年近期研究仅作为有边界的方法和评估参考；不照搬厂商宣传的收益数字。ICML Context Folding 更偏训练/研究，留作探索性阅读。
- 未以非官方恢复的 Claude Code 源码、未核验论坛转载或普通教程作为内部实现证据。两个 Codex issue 只提供公开故障线索。
- 深入特定版本实现、确定压缩阈值或成本收益时，应固定实际源码/模型版本，使用代表性任务做对照和故障注入实验，再增量更新文档。

结论：模块 03 的知识建设范围通过发布前自审。这里的结论是有证据边界的知识总结与工程建议，而不是独立审计或生产认证。

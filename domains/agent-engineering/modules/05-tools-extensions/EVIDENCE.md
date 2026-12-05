# 模块 05 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。证据覆盖官方协议及发布说明、厂商工程博客/API 文档、公开仓库设计说明及示例、Issues、研究论文摘要与基准入口。以下 19 组来源已打开并检查相关段落或摘要（部分附属链接为本轮检索/打开确认的入口）。未部署服务、运行模型、复现故障或执行独立第三方审核。滚动分支和产品文档不代表所有发布版本。

## 1. 来源索引

| ID | 来源与日期/版本 | 支持的内容及边界 |
| --- | --- | --- |
| S01 | [Anthropic: Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents)，2025-09-11 | 工具设计、命名、返回信息及基于任务的评价；不将特定命名或测试参数外推 |
| S02 | [OpenAI Function calling](https://developers.openai.com/api/docs/guides/function-calling?site_locale=en)，滚动文档 | 工具调用、strict Schema 约束、并行与模型限制；不能代替业务校验 |
| S03 | [Anthropic: Advanced tool use](https://www.anthropic.com/research/advanced-tool-use) / [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp)，2025 年文章 | 工具搜索、程序化调用、调用示例；旧 beta 示例不是当前 SDK 接口保证，不采纳收益数字为通用阈值 |
| S04 | [OpenAI Tool search](https://developers.openai.com/api/docs/guides/tools-tool-search) / [Programmatic Tool Calling](https://developers.openai.com/api/docs/guides/tools-programmatic-tool-calling?site_locale=en)，滚动文档 | 延迟加载、命名空间、工具搜索与缓存、程序可调用工具边界；支持模型与当前 API 为准 |
| S05 | [MCP Versioning](https://modelcontextprotocol.io/specification/versioning)（跳转至当前文档） / [2026-07-28 版本发布](https://blog.modelcontextprotocol.io/posts/2026-07-28/) / [版本变更记录](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx) | 核实 2026-07-28 是当前版本，且与 2025-11-25 存在不兼容变更；发布说明不是客户端普遍迁移证明 |
| S06 | [MCP 2026-07-28 Specification](https://modelcontextprotocol.io/specification/2026-07-28) / [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) / [Versioning and Compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) / [Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports) | 当前版请求版本、工具列表/调用、输入输出 Schema、结果/错误、命名冲突、传输；规范要求与实际 SDK 支持分开 |
| S07 | [MCP 2025-11-25 Lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) / [Transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) / [Tasks](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks) / [Tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) | 历史初始化握手、HTTP+SSE 迁移背景、实验性 Tasks；仅用于旧版对照 |
| S08 | [MCP 2026-07-28 Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) / [Python SDK v1→v2](https://py.sdk.modelcontextprotocol.io/migration/) / [TypeScript SDK 版本支持](https://ts.sdk.modelcontextprotocol.io/v2/migration/support-2026-07-28) | 鉴权与 SDK 迁移入口；未实际部署或执行兼容测试 |
| S09 | [MCP Tasks Extension 2026-07-28](https://tasks.extensions.modelcontextprotocol.io/specification/2026-07-28/tasks) | 任务句柄、get/update/cancel、能力与路由要求；取消意图不等于外部副作用回滚 |
| S10 | [Agent Skills specification](https://agentskills.io/specification) / [Anthropic Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)，文章 2025-10-16 | 目录、元数据、资源、渐进式加载；allowed-tools 标为实验，宿主语义可能不同 |
| S11 | [Claude Code Hooks reference](https://code.claude.com/docs/en/hooks) / [Skills](https://code.claude.com/docs/en/skills) / [Plugins overview](https://code.claude.com/docs/en/plugins/overview)，滚动文档 | Hook 生命周期、失败/超时、onFailure 版本与类型要求；Skill 和插件行为；不是全部事件均可阻断 |
| S12 | [Codex Hooks](https://learn.chatgpt.com/docs/hooks) / [Customization](https://learn.chatgpt.com/docs/customization/overview)，滚动文档 | Hook 匹配与并发、可信装载、Skills 与 MCP 配合；不假定与 Claude Code Hook 配置相同 |
| S13 | [DeepSeek Harness Adding a tool](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cookbook/adding-a-tool.md)，master | 类型契约、注册与插件销毁、参数校验及运行身份；公开指南，不是完整源码审计 |
| S14 | [DeepSeek Harness Tools subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/tools.md) / [Extension cookbook](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cookbook/extension-cookbook.md)，master | 作用域、工具快照、策略、Guard、执行包装、结果转换与最终观察；滚动分支未固定 SHA，未实测安全保证 |
| S15 | [Pi 动态工具示例](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/dynamic-tools.ts) / [issue #1720](https://github.com/earendil-works/pi/issues/1720)，main 及历史用户反馈 | 初始化后动态注册示例及历史注册/暴露问题；未固定源码 SHA，未复现历史问题，不判定最新版本状态 |
| S16 | [BFCL V4 官方基准](https://gorilla.cs.berkeley.edu/leaderboard)，滚动页面 | 工具调用及 Agent 评价入口；不采用实时榜单数字或跨任务泛化排名 |
| S17 | [Toollery](https://arxiv.org/abs/2609.22218)，2026-09-02 / [Semantic Tool Discovery](https://arxiv.org/abs/2603.20313)，2026-03-19，预印本 | 大规模能力候选压缩及语义发现研究方向；未复现，未采用论文数值或断言向量召回优于一切方案 |
| S18 | [Tool Recommendation for Multi-Step Agents](https://arxiv.org/abs/2610.23707)，2026-10-16，预印本 | 强调多步骤必要工具集合的覆盖和成本，而非单次搜索质量；以摘要/公开文章为依据 |
| S19 | [MCPAgentBench](https://aclanthology.org/2026.realm-1.51/)，REALM 2026 正式 workshop 论文页 / [Codex #56102](https://github.com/openai/codex/issues/56102)，2026-10-22 / [Codex #56973](https://github.com/openai/codex/issues/56973)，2026 年 10 月相关报告 | 真实任务评估方向、首轮工具缺失与名称匹配问题线索；论文摘要与用户报告证据等级不同，未复现或认定当前缺陷 |

注：S19 为三个独立证据入口，基准与问题报告分别用于评估和故障案例，不相互证明。证据分组数不是独立研究数量。

## 2. 高影响主张交叉核验

| 主张 | 依据 | 反例及审查处理 |
| --- | --- | --- |
| 工具定义与业务执行须分离，Schema 不是权限 | S01、S02、S06、S08、S13 | 参数类型正确也可能指向错误资源；服务端仍做授权和语义校验 |
| MCP 当前版已转向无状态核心及新 Tasks 扩展 | S05–S09 | 旧版依然可能被宿主使用；业务状态不消失，不假定升级全部完成 |
| 动态发现与程序化调用解决不同瓶颈 | S03、S04、S17、S18 | 小工具集直接暴露可能更高效；发现不足会遗漏必要步骤 |
| Skill 是方法封装，不保证强制执行 | S10–S12 | 宿主可能有工具预授权特性，但不是跨平台安全边界 |
| 安全 Hook 要明确失败语义，不能假定串行 | S11、S12、S14 | 不同事件与版本区别；硬规则在最终执行入口验证 |
| 插件注册与当前模型可见性应分离 | S13–S15、S19 | 示例证明一种能力形态，不证明所有宿主当前行为；故障仅作线索 |
| 工具真实结果与模型输出的成功应分离 | S02、S06、S09、S14 + 模块 01/02 | 异步句柄、部分成功和未知结果均不等于目标完成 |
| 应评估任务所需的完整工具集合与业务结果 | S01、S16–S19 | 基准任务与真实环境有差异；没有实测时不设通用阈值 |

## 3. 发布前自审

| 检查项 | 结果 |
| --- | --- |
| 范围 | 工具粒度、输入输出契约、MCP 新旧版、Skills、Hooks、插件、发现、调用及结果治理覆盖 |
| 重要时效纠错 | 已查官方 current 版本和变更记录；区分 2025-11-25 实验 Tasks 与 2026-07-28 扩展；旧握手不误写为当前默认 |
| 术语与技术正确性 | 区分 Function Calling、MCP、Skills、Hook、插件、Schema、真实权限；注解不等于安全保证 |
| 反例与选型 | 小工具集无需搜索、MCP 并非每个本地函数必需、程序化调用不适合所有语义决策、插件不保证隔离 |
| 可迁移性 | 六层排查、契约、迁移检查、19 类故障、案例和验证方案 |
| 证据边界 | 官方规范、产品文档、可见源码示例、研究预印本和用户报告分开；无实测结论 |
| 前序边界 | 关联 01、03、04，不重复规划、上下文压缩、长期记忆；后续状态、容错、安全、评估仅保留必要接口 |
| 安全与公开范围 | 仅公开来源与原创通用示例；不含凭证、内部系统配置或私有资料 |
| 文档结构 | 三份正文/策略/证据，检查相对链接、Markdown 围栏及证据编号；提交后回读 |
| 审核限制 | 本次为同一助手自审，不是独立 reviewer；未实际调用外部工具服务、运行 SDK、执行性能实验或复现公开故障 |

## 4. 排除与待补充

- 不采用未核验的 CSDN、论坛转载或恢复的非官方 Claude Code 源码作为核心证据。
- 不将 MCP 2025 年旧版教程当当前标准，保留旧版规范仅用于迁移。
- 不把任何厂商工具搜索推荐数量、Token 节省数字或研究排行榜当通用配置。
- DeepSeek Harness 和 Pi 的滚动分支未固定完整 SHA，本文引用公开设计与可见示例，不宣称实现逐行审计。
- Codex 两条报告和 Pi 历史 issue 未独立复现，也未核实所有相关修复是否进入当前发行版；不推荐未经验证的版本专用补丁。
- 后续具体工程实现时，固定版本，针对真实模型、SDK 和宿主做契约测试、兼容测试、并发及权限失败注入。高级容错、安全、审计和评估按后续模块深化。

结论：当前知识研究范围通过发布前自审；内容为有明确适用边界的工程知识，不是已验证生产部署或独立认证。

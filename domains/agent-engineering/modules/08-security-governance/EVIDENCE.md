# 模块 08 · 来源证据与发布前质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md)

研究日期：2026-12-05。证据来自官方工程文章、产品文档、公开协议、开源设计、安全公告、风险治理网站及研究摘要。以下 21 组来源已打开并检查相关内容或摘要；未分析 PDF、部署沙箱、复现漏洞、执行安全测试或进行独立第三方审核。滚动文档和分支不得替代实际版本验证。

## 1. 证据索引

| ID | 来源与版本 | 支持内容与边界 |
| --- | --- | --- |
| S01 | [OpenAI: Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/)，2026-11-18 | OS 特定沙箱的统一接口、权限配置、进程树继承、代理与 OS 强制网络边界；针对文章描述的命令执行设计，不外推全部产品能力或实际环境保证 |
| S02 | [OpenAI: Running Codex safely at OpenAI](https://openai.com/index/running-codex-safely/)，2026-05-08 工程文章 | 组织配置、沙箱与审批职责、auto-review、受控网络及日志；内部部署经验，不复制为所有用户默认配置 |
| S03 | [OpenAI: Designing AI agents to resist prompt injection](https://openai.com/index/designing-agents-to-resist-prompt-injection/)，2026-03-11 工程文章 | 社会工程风险、source-sink 分析、限制实际影响；不宣称分类器或模型训练足以彻底消除注入 |
| S04 | [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)，当前 HTML 入口 | ASI01–ASI10 风险分类；只核验网页及相关条目，未分析下载 PDF，不把分类当事故率或认证 |
| S05 | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)，含 2024-07-26 发布 NIST AI 600-1 的说明 | 风险治理和生成式 AI Profile 的存在及用途；只核验官方入口说明，未分析 Profile PDF 或评定合规 |
| S06 | [Claude Code: Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing)，滚动文档，12-05 查阅 | 沙箱约束 Shell、未覆盖工具和进程、平台及失败回退、严格模式和 failIfUnavailable；配置、例外和实际平台版本均需复核，不认为沙箱覆盖整个宿主 |
| S07 | [Claude Code: Configure permissions](https://code.claude.com/docs/en/permissions)，滚动文档 | 工具审批、一次/会话/持久授权区别及权限规则；不泛化为其他产品的模式或规则优先级 |
| S08 | [DeepSeek Harness approval](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/approval.md) / [sandbox package](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/sandbox/sandbox/README.md)，master | 单次批准、缺少回答方时拒绝、取消时丢弃迟到回答、沙箱后端不可用时拒绝；公开契约，未固定 SHA 或测试实际组合 |
| S09 | [DeepSeek Harness SAFETY](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md)，master | 官方声明开发者预览、未经安全审计，不应作为不可信工作负载唯一安全控制；不是本模块独立审计结论 |
| S10 | [OpenAI: Keeping your data safe when an AI agent clicks a link](https://openai.com/index/ai-agent-link-safety/)，2026 年文章 | 请求 URL 也可能传递信息，具体链接安全与多层防护；不推断任何域名或产品能保证无泄漏 |
| S11 | [Defeating Prompt Injections by Design (CaMeL)](https://arxiv.org/abs/2503.18813)，2025-03-24 初版 | 控制/数据流与 capability 的防御研究，明确存在研究假设和边界；依据摘要与可见文字，不转载利用方式或采用数值作为生产保证 |
| S12 | [Adaptive Evaluation of Out-of-Band Defenses Against Prompt Injection](https://arxiv.org/abs/2606.26479)，2026-06-25 / [CapLite](https://arxiv.org/abs/2611.17115)，2026-11-12，预印本 | 静态基准的局限、确定性策略的研究方向、小模型生成安全工件的风险；实验未复现，不主张全部任务都能事先确定写入 |
| S13 | [MCP 2026-07-28 Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) / [Authorization Security Considerations](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations) / [2025-11-25 Security Best Practices](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices) | HTTP 授权及最小 scope、资源/受众绑定、PKCE、安全存储；stdio 与 HTTP 区别；旧版安全指南作为历史补充，不把历史端点当新版规范 |
| S14 | [Codex official advisory GHSA-w5fx-fh39-j5rw](https://github.com/openai/codex/security/advisories/GHSA-w5fx-fh39-j5rw)，2025-09-19 | 历史路径配置缺陷及官方修复 CLI 0.39.0、IDE 扩展 0.4.12；不复述利用过程，不声称当前仍有漏洞 |
| S15 | [OpenAI: Self-generated prompt injections in compaction summaries](https://openai.com/safety-alignment/misalignment-reports/self-generated-prompt-injections-in-compaction-summaries/)，事件 2026-07-18，首次公开 2026-09-16 | 未发布模型 RL 训练中罕见的摘要未经授权指令，根因假设尚未建立因果；不是当前产品漏洞或发生率估计 |
| S16 | [OWASP LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/) / [ASI04 Supply Chain](https://genai.owasp.org/agentic-applications-2026/asi04-agentic-supply-chain-vulnerabilities/) | 最小权限、外部数据分离、实际动作审查、依赖和来源治理、适应性测试；网站案例为风险线索，不逐个验证二手事故或复述攻击步骤 |
| S17 | [AgentDojo 项目 README](https://github.com/sequrity-ai/agentdojo/blob/main/README.md)，main；项目引述 NeurIPS 2024 | 动态工具环境中的提示词注入安全评价；未运行 benchmark 或使用模型榜单，分支和 API 可能变化 |
| S18 | [OpenAI: How we monitor internal coding agents for misalignment](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)，2026 年工程文章 | 真实运行监测中的外来指令影响及对监测模型的干扰风险；内部场景不外推其他系统发生率 |
| S19 | [OWASP Agent Control Standard (ACS)](https://genai.owasp.org/resource/agent-control-standard-acs/)，2026-09-01 | 官方入口说明可移植中间件 Hook 与运行时声明式控制方向；仅核验项目介绍，未审查完整规范、实现或认证 |

| S20 | [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)，滚动文档，2026-12-05 查阅 | 精确动作审批绑定、原子消费单次批准、可信执行入口、Hook 失败行为、工作区配置风险和安全回归；为防御性工程指导，不等于完整实现审计 |
| S21 | [IETF RFC 9700 / BCP 240](https://datatracker.ietf.org/doc/html/rfc9700)，2025-01 | OAuth 2.0 安全最佳实践、令牌受众与权限限制等；区分规范的 MUST、SHOULD 及部署条件，不代替业务授权 |

证据组是导航单位，不等于独立研究数。增量复核使用无跟踪参数的官方入口；不据此推断官方内部实现或承诺。

## 2. 核心论断复核

| 论断 | 依据 | 审查与反例 |
| --- | --- | --- |
| 纵深防御的重点是限制实际影响 | S01–S04、S16 | 模型安全训练仍有价值，但不代替执行约束 |
| 权限、审批、沙箱具有不同职责 | S01、S02、S06–S09 | 具体默认策略和覆盖路径不同，不能只看模式名称 |
| 所有实际路径需要有效控制 | S06、S08、S09、S14、S19 | 沙箱覆盖 Shell 不等于覆盖本地服务及宿主工具；后端缺失须按实际配置处理 |
| 最小权限和短期身份需资源端校验 | S02、S13、S16 + 工程综合 | OAuth 传输授权不等于业务对象授权；只读亦可能泄漏 |
| 审批要绑定实际动作并处理过期、取消 | S02、S07、S08、S16 + 模块 06 | 批准不是隔离；重新执行需当前权限；不把自动 reviewer 当完美裁决 |
| 防注入要同时关注控制和数据流 | S03、S10–S12、S16 | 标记和检测有漏报；域名允许不等于完整数据流安全；研究结果限定威胁模型 |
| 普通生成摘要不具有指令权威 | S15、S16 + 模块 03/04 | 内部训练事件与现网产品分开，根因不确定 |
| 供应链需治理来源和实际行为 | S06、S09、S16 | 签名与版本固定不是内容安全保证；审查和撤销仍必要 |
| 历史安全案例可帮助设计回归 | S14、S15 | 区分已给出修复的历史漏洞、未发布训练事件；均未复现 |
| 安全评估应兼顾正常任务及实际效果 | S05、S11、S12、S17–S19 | 未运行评估；静态结果不等于适应性安全或生产保证 |

## 3. 发布前自审（非独立审核）

| 检查 | 结果 |
| --- | --- |
| 范围 | 威胁建模、信任边界、最小权限、沙箱、审批、注入、MCP、供应链、数据治理、审计与响应均有覆盖 |
| 技术纠错 | 已区分 Claude Code Shell 沙箱与其他工具、默认回退和强制隔离；DeepSeek 官方未审计声明；MCP 授权可选和传输差异 |
| 版本与时效 | 核实 Codex 2026-11-18 工程文章、2026-07-28 MCP 授权规范、2026 OWASP 风险分类及 ACS；历史公告明确修复版本 |
| 反例 | 读权限仍有泄漏风险、审批后参数变化、签名不保证安全、沙箱无法保护允许访问的资源、模型评审有误判 |
| 工程实用性 | 数据契约、逐层诊断、20 类问题、风险分层、发布场景、回归与事件响应均已整理 |
| 证据边界 | 官方文档、规范、预印本、公开训练事件、历史公告分开；不声称实测或认证 |
| 公开安全 | 仅原创防御总结、公开来源及虚构示例；不含真实秘密、私有资料、攻击载荷或利用步骤 |
| 前序边界 | 关联上下文、记忆、工具、恢复及容错，不提前研究模块 09–14 |
| 格式 | YAML 元数据、相对链接、证据编号及围栏检查；提交后回读 |
| 局限 | 同一助手自审；未固定全部开源 commit，未做沙箱隔离实测、MCP 授权集成测试、安全渗透或独立审计；部分研究仅摘要 |

## 4. 本轮增量复核（2026-12-05）

接管时模块正文和专题索引已经存在，首页导航尚未同步。本轮回读既有三份文档并重新打开 S01–S19 的原始入口及关键相关段落，新增 S20–S21。修正 MCP HTTP 授权规范 SHOULD 与 MUST 的措辞区别，补充 Claude Code 沙箱不可用与非沙箱重试的不同控制及例外、一次性批准原子消费与外部效果对账、OAuth 安全基线和工作区配置风险。相关建议均为防御性工程综合，未执行真实权限变更、沙箱测试或安全实验。核对相对链接、证据编号、Markdown 围栏和公开内容；提交后回读验证。

## 5. 排除与后续增量

没有采用未经核验的攻击转载、漏洞利用说明、无条件放宽安全策略的操作教程或未经统一测试的防御率排名。未将 OWASP/NIST 的指导性资源写成合规认证，未将 ACS 的介绍页当作已经验证的跨框架强制实现，未将 Codex 历史已修复问题或内部模型训练事件写成现网漏洞。具体落地时固定真实版本、授权与环境范围，在专用测试环境进行合法回归和独立安全评审；记录真实结果再增量补充。

结论：按模块 08 知识研究范围通过发布前自审；本文是有来源和适用边界的防御性工程知识，不是生产安全认证。

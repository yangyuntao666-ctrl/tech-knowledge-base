# 模块 10 · 来源与质检

[模块入口](README.md) · [工程策略与问题解决](工程策略与问题解决.md) · [专题来源索引](../../SOURCES.md)

核验日期：2026-12-07。以下 20 组来源是本轮打开可访问的正文、研究摘要/公开全文或通过 GitHub 读取的公开问题。动态文档以本次可读取快照为依据，并非所有最新 API 参数均已核验；未固定版本时明确注明。未运行模型服务、未进行独立实验，不把他人的实验当作本仓库实测。

| ID | 原始出处及版本/日期 | 支持范围与限制 |
| --- | --- | --- |
| S01 | [RouteLLM](https://arxiv.org/abs/2406.18665)，2024-06 预印本入口；检索确认 ICLR 2025 会议版本 | 偏好数据预测强/弱模型路由；候选与任务分布限制，不能保证 Agent 工具任务表现 |
| S02 | [FrugalGPT，arXiv](https://arxiv.org/abs/2305.05176)；[TMLR 2024 记录及摘要](https://mlanthology.org/tmlr/2024/chen2024tmlr-frugalgpt/)（本轮打开后者） | 级联及成本质量研究；论文报告收益只适用于其实验，不作为生产承诺 |
| S03 | [RouterBench](https://arxiv.org/abs/2403.12031)，2024-03，公开网页正文 | 预测式/级联路由、模型互补、评审误差对收益的影响；历史模型及 benchmark 分布 |
| S04 | [LLMRouterBench](https://arxiv.org/abs/2601.07206)，2026-01，公开网页正文 | 模型池选择、性能/费用前沿、与 oracle 的差距和漏选正确模型；按预印本使用，未另核正式发表状态 |
| S05 | [OpenAI Latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization)，动态 API 文档 | 控制生成、模型和请求数、缓存及推理投入；实际支持参数按模型核对 |
| S06 | [LiteLLM Router](https://docs.litellm.ai/docs/routing)，动态文档 | 部署组、负载策略、回退及冷却；未固定 SDK 版本、未运行网关；细分新文档页面不可打开故不据其声称新功能 |
| S07 | [OpenAI Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)，动态文档 | 精确前缀、GPT-5.6 及以后系列的断点变化；不同抓取快照的 TTL/key 描述有差异，不固定这些值 |
| S08 | [Claude Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)，动态文档 | tools/system/messages 失效层级、cache read/write usage、thinking 版本差异；不外推至其他供应商 |
| S09 | [OpenAI Rate limits](https://developers.openai.com/api/docs/guides/rate-limits)，动态文档 | RPM/TPM、限额及重试；API 与产品订阅不同，限额须看账号实际配置 |
| S10 | [Claude Rate limits](https://platform.claude.com/docs/en/api/rate-limits)，动态文档 | 输入/输出请求限流、缓存与各平台差异；不将某一模型例外推广到所有模型 |
| S11 | [llama.cpp quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)，master 动态文档 | 量化缩减权重、可能损失精度；未固定 commit、不依赖具体量化命令或性能比 |
| S12 | [PagedAttention / vLLM](https://arxiv.org/abs/2309.06180)，2023-09，公开网页正文 | 分页式 KV 管理及共享，原论文的硬件与模型实验限制 |
| S13 | [vLLM Automatic Prefix Caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)，stable 动态文档 | 相同前缀复用 KV 状态，减少重复输入处理；不直接减少生成新 token |
| S14 | [vLLM v0.12.0 prefix caching design](https://docs.vllm.ai/en/v0.12.0/design/prefix_caching/)，固定文档版本 | 块级缓存与 cache_salt 隔离的设计；不保证当前版本完全一致，也不是完整多租户安全认证 |
| S15 | [DistServe，OSDI 2024](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin)，会议页面摘要 | Prefill/decode 分离及 TTFT/TPOT SLO goodput，资源与传输取舍；未复现论文吞吐结果 |
| S16 | [OpenAI Batch API](https://developers.openai.com/api/docs/guides/batch)，动态文档 | 异步批作业、独立限额、到期未完成项；折扣、窗口、共享池以实际模型和当前文档为准 |
| S17 | [Claude Message Batches](https://platform.claude.com/docs/en/build-with-claude/batch-processing)，动态文档 | 异步处理、缓存 best-effort；供应商和模型版本限制 |
| S18 | [vLLM Metrics](https://docs.vllm.ai/en/latest/design/metrics/)，latest 动态文档 | 队列、缓存、延迟、资源与 token 指标；不保证每个版本使用完全相同名称 |
| S19 | [vLLM #63741](https://github.com/vllm-project/vllm/issues/63741)，2026-10-26，GitHub issue 正文，读取时 closed | 压缩改写前缀导致缓存失效的报告；作者实验与结论未独立复现，closed 不等于已修复 |
| S20 | [vLLM #52884](https://github.com/vllm-project/vllm/issues/52884)，2026-08-19，GitHub issue 正文，读取时 closed，报告环境 v0.27.1 | 热缓存使重复压测数据不可直接比较的报告；未核相关 PR 合入或当前版本行为，不引用其具体改善比例作为保证 |

## 质检与反例复核（发布前自审）

- **覆盖范围**：模型选型、静态/学习路由、级联与回退、推理强度、预算账本、缓存、云端/本地、容量与队列、评估与典型问题均有对应内容。跨主题的上下文重建、容错、安全及多 Agent 机制仅链接复用。
- **正确性**：区分模型选择与实例路由、服务失败与语义失败、前缀与答案缓存、单次窗口与全任务预算、API batch 与连续批处理、吞吐与有效吞吐；未混用参数量与任务能力。
- **数值检查**：级联示意 1+0.2+0.2×5=2.2，80% 升级为 5.2；说明直接路径共同验证成本需公平比较。缓存公式明确一次写入且其余全部命中；KV 估算仅适用于给定架构假设。没有编造生产指标。
- **反例**：高风险简单任务可能需要强验证；弱模型误接受可抵消节省；缓存亲和可导致热点；压缩保留旧前缀与上下文容量冲突；量化可能降低质量；跨 provider 回退可能违反权限；连续 batch 可能增加尾延迟；上述限制已写入正文。
- **证据边界**：正文链接到 20 组来源的本文件；论文历史结果、预印本、动态文档与 issue 个人报告分开。动态文档存在检索与打开快照差异，未断言固定 TTL、具体费率、限额、最新版本或未经打开的新接口。公开问题未复现，不把关闭状态当作修复证明。
- **工程建议属性**：路由参考架构、注册字段、预算伪代码、实施顺序与验收设计均为综合建议，不是任何 SDK 的可执行代码或厂商原始实现。未知账单、重复副作用、截断、禁止回退和预算边界均明确处理。
- **公开安全**：仅公开通用工程知识、虚构算例和合法引用，无用户个人环境、私有仓库或凭证信息。
- **审核方式及未解决问题**：本轮为同一助手按独立审查视角自审，没有独立 reviewer。未实测路由质量、真实费用、模型版本迁移、缓存命中、故障回退、GPU 压测及并发账本原子性。实际项目必须先做代表性对照。正式发布还须完成 GitHub 写入与回读；以最终提交核验报告为准。

## 未采纳或留待研究

Claude 成本智能优化指南及 LiteLLM 细分策略/可靠性页的检索摘要可见但正文打开失败，本轮不作为正式证据。没有采用仅靠营销数字的路由基准比较，没有扩大至完整训练、量化算法、GPU 集群基础设施、通用观测及评估系统专题。后续模块按路线单独建设。

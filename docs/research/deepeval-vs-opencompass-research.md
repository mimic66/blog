# DeepEval 调研笔记（2026-12-02 抓取）

> 目的：为《DeepEval vs OpenCompass》对比博客提供事实底稿。OpenCompass 部分引自 `opencompass-evaluation-platform-research.md`（2026-11-25 抓取）。证据分级 A=官方仓库/文档/定价页；B=论文；C=第三方聚合。

## 1. 基本盘（GitHub API + 官网，A）

- 仓库：github.com/confident-ai/deepeval，"The LLM Evaluation Framework"
- 公司：Confident AI（YC W25，第三方资料 C 级）；创始人 Jeffrey Ip
- 创建：2023-08-10；最近 push 2026-12-01（维护极活跃）
- Stars **19,819**、Forks 2,300、open issues GitHub 页显示 367（API 字段 956 含 PR）、commits 10,871
- 许可 Apache-2.0；Python>=3.10；另有 TypeScript SDK（typescript/ 目录，AI SDK / Mastra 集成）
- PyPI 最新 **4.3.7**（累计 536 个 release，首个 0.10.0）；GitHub 最新 tag python-v4.2.4（2026-09-22 "Introducing Jev"）、setup-v0.1.0
- 官方自称 "most adopted LLM evaluation framework"、"20 million+ daily evaluations"（厂商口径，无法独立核实，C 级数字但来自 A 级页面）
- 自我定位：**"类似 Pytest，但专门给 LLM 应用做单元测试"** —— 评测对象是"你自己的 LLM 应用/RAG/Agent/语音/多轮对话系统"，不是基础模型基准跑分

## 2. 架构与用法（README/官方文档，A）

- 核心抽象：`LLMTestCase`（input/actual_output/expected_output/retrieval_context/tools_called 等）+ `Metric`（0–1 分 + threshold + reason）+ `assert_test`（pytest 风格）；也可 `evaluate()` 跑 notebook 场景、metric 独立 `.measure()`
- CLI：`deepeval test run`、`deepeval login`、`deepeval set-eval-mode`
- 裁判：默认可用任意 LLM（OpenAI/Azure/Anthropic/Gemini/Ollama/LiteLLM/自定义 DeepEvalBaseLLM）；部分毒性/偏见等用本地 NLP 模型；确定性 DAG metric
- 三种评测粒度：端到端黑盒、完整 Agent trajectory（@observe/trace 全链路）、单步组件（LLM 调用、工具、检索、子 agent）
- tracing：@observe 装饰器 + 各框架 callback；2026 年重点是 trajectory-based evaluation
- 合成数据：单轮/多轮 golden 合成（Golden Synthesizer、Conversation Simulator）、语音通话模拟
- prompt 自动优化
- CI/CD 集成（pytest 原生）

## 3. 指标族（README 实测，A；官方口径 50+ metrics）

- 自定义：**G-Eval**（research-backed LLM-as-judge，任意标准）、**DAG**（确定性图式裁判）、**JevEval**（2026-09 新增，Jev 概率裁判）
- Agent：Task Completion、Tool Correctness、Goal Accuracy、Step Efficiency、Plan Adherence、Plan Quality、Tool Use、Argument Correctness
- 语音 Agent（2026 特色，竞品少有）：Agent Responsiveness、Turn-Taking Naturalness、Voice Naturalness、Transcription Accuracy、Audio Glitch
- 多轮：Knowledge Retention、Conversation Completeness、Turn Relevancy、Turn Faithfulness、Role Adherence
- RAG：Answer Relevancy、Faithfulness、Contextual Recall/Precision/Relevancy、**RAGAS**（集成 RAGAS 四件套）
- MCP：MCP Task Completion、MCP Use、Multi-Turn MCP Use
- 多模态（图像理解/生成侧）：Text-to-Image、Image Editing、Image Coherence/Helpfulness/Reference
- 其他：Hallucination、Summarization、Bias、Toxicity、JSON Correctness、Prompt Alignment
- Classifiers：闭集标签裁判（Discovery/Behavioral/Grounding/Security/Policy/Format 类）

## 4. Jev（2026-09-22，v4.2.x 新裁判范式，A）

- Jev = TypeSafe AI（typesafe.ai）的 "System One" 模型，**不生成语言**，只对有界问题（yes/no、有序量表、闭集选项）返回校准概率
- 三种 eval mode：llm（默认）/ hybrid（LLM 抽取写理由 + Jev 决策）/ system_one（全 Jev，无需 LLM key）
- 卖点：减少裁判方差/抖动、便宜（$0.042/百万输入 token，无输出费）、快（~100ms，问题批量合一次请求）
- 评分口径变化：官方明示 system_one 分与 LLM chain 分"是同一指标的两个不同裁判，不可互换"
- 定价/可用性依赖第三方 TypeSafe API

## 5. 红队（deepeval.red_team，A）

- 40+（漏洞文档页写 50+）漏洞：Bias、Toxicity、PIILeakage（direct/session/API&DB）、Misinformation、Unauthorized Access、Excessive Agency 等；风险分类 Responsible AI / Illegal / Brand Image / Data Privacy / Unauthorized Access
- 10+ 攻击增强：Prompt Injection、Jailbreak（含 Crescendo 多轮）、ROT13、Base64、Gray Box、Multilingual、Linear、Context Poisoning、Goal Redirection、System Override
- 流程：LLM 生成 baseline 攻击 → 增强 → 打目标 model_callback → 漏洞专属 judge 打 0/1
- 框架对齐：内置 **OWASP Top 10 for LLM**、NIST AI RMF、MITRE ATLAS 等 6 个 framework（分类映射 + 数据集型）
- 注意：Confident AI 平台企业版另有 "AI red teaming module"；开源红队在 pip 包内

## 6. 经典基准（benchmarks 模块，A）——这是与 OpenCompass 唯一表面重叠处

- 仅 **14 个**：MMLU、HellaSwag、BIG-Bench Hard、DROP、TruthfulQA、HumanEval、GSM8K、IFEval、SQuAD、MathQA、LogiQA、BoolQ、ARC、BBQ、LAMBADA、Winogrande（文档导航列出约 16 个）
- 100% 按原论文实现、数据集映射 HuggingFace；任务级 enum 可选子集
- HumanEval 默认 n=200 采样 pass@k（成本警示写在文档里）
- 定位：让应用团队"顺手"给模型跑个标准分，不是全面基准平台；无中文基准、无榜单、无行业垂直集、无多模态基准、无 SWE-bench 类智能体环境

## 7. 集成生态（README，A）

- Agent 框架：LangChain/LangGraph（callback）、LlamaIndex、OpenAI/OpenAI Agents、Anthropic（wrapper）、CrewAI、Pydantic AI、Google ADK、AWS AgentCore、AI SDK、Mastra、Strands
- 语音：Vapi、ElevenLabs、LiveKit、Pipecat
- 编辑器/Agent：.claude-plugin、.cursor-plugin、skills/（vibe-coder skill 自动生成评测）
- Confident AI MCP server：失败 trace → golden 数据集回流
- 观测平台：Confident AI（闭源 SaaS）= 生产 trace 评测、失败聚类、人工标注队列、告警、发布门禁；DeepEval 是其开源前哨

## 8. Confident AI 商业化（定价页 2026-11/12 抓取，A）

| 计划 | 价格 | 限制 |
|---|---|---|
| Free | $0 | 2 seats、1 project、5 test runs/周、1 GB-month trace |
| Starter | $200/组织/月 | 无限 seats、5 projects、5 GB-month，超出 $1/GB-month；在线评测、标注、告警 |
| Team | $2,000/组织/月 | 无限 projects、75 GB-month、SSO/SOC2/RBAC、prompt git 工作流 |
| Enterprise | 定制 | 本地部署、数据驻留、HIPAA、24x7；Enterprise++ 含 AI 红队/治理模块 |

- 口径：~100K traces ≈ 1 GB；开源库永远免费、可完全离线
- 商业模型本质：开源 pytest 式评测免费 → 按组织席位/trace 量收生产观测与治理费

## 9. 与 OpenCompass 的关键差异（本文核心论点）

| 维度 | DeepEval | OpenCompass |
|---|---|---|
| 评测对象 | **你构建的 LLM 应用**（RAG/Agent/聊天/语音，含业务数据） | **模型本身**（开源权重 + API 模型的能力基准） |
| 测试隐喻 | Pytest 单元/回归测试，测试在应用代码仓 | 配置驱动的离线批量跑分流水线 |
| 数据 | 自带/合成 golden 数据集（业务相关） | 公开学术基准 250+ 配置（MMLU/C-Eval/AIME/SWE...） |
| 裁判 | LLM-as-judge 为主 + G-Eval/DAG/Jev + 本地 NLP | 规则/PPL/数学等价/LLM judge/级联 |
| RAG 专项 | 强（faithfulness/context 系列/RAGAS） | 无专门 RAG 指标 |
| Agent | 轨迹指标 + 框架 instrumentation（生产应用侧） | AgentCompass：40+ 真实任务环境/SWE-bench/沙箱（模型能力侧） |
| 红队/安全 | 内置自动化红队（40+ 漏洞/OWASP/NIST/MITRE） | 安全题库（toxicity/bias/价值观）非攻防式 |
| 语音 | 5 个语音 agent 指标 + 实时通话模拟 | 无（VLMEvalKit 2026-11 刚加音频理解 MMSU） |
| 多模态 | 图像一致性/文生图 5 指标 | VLMEvalKit：70+ 图文视频基准/200+ 模型 |
| 中文/行业基准 | 弱（基本无中文基准） | 最强（C-Eval/CMMLU/高考/LawBench/CNFinBench） |
| 经典基准数量 | ~14-16 | 250+ 配置 |
| 榜单 | 无 | CompassRank（送榜渠道） |
| 生产观测 | Confident AI SaaS（trace/标注/门禁） | 无（定位离线评测） |
| 典型用户 | AI 应用工程师、SDET/QA、平台工程 | 模型厂商/研究机构/送榜/行业评测中心 |
| Stars(2026-12) | 19.8k | 7.6k |
| 背景 | 商业公司 Confident AI（YC W25） | 上海人工智能实验室（学术/产业公共平台） |
| 成本模型 | 开源免费；judge LLM token 费 + SaaS 订阅 | 开源免费；主要是算力成本 |

互补关系：应用上线前 DeepEval 做业务回归/红队；模型选型阶段 OpenCompass 跑公开基准+送榜。二者不是竞品，处在 LLM 评测栈不同层。

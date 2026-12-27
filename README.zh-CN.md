# Awesome LLM Reasoning

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-llm-reasoning/actions/workflows/validate.yml/badge.svg)

> 开源推理模型、强化学习后训练配方、推理时计算，以及让结论可检验的基准。

推理能力不是单一技巧，而是预训练数据、长思维链监督、可验证奖励强化学习和推理时搜索共同作用的结果。本清单梳理每个环节背后的开源代码与论文。

面向复现推理模型的工程师和挑选基线研究者。Star 数是 2026-12-26 快照，不收录未经验证的榜单口号；请在统一解码预算下自行跑基准。

**快照日期 2026-12-26** · **32 个条目** · **5 个分节** · **25 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 读懂开源推理模型的技术路线 | [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) |
| 端到端复现 R1 风格训练 | [Open R1](https://github.com/huggingface/open-r1) |
| 用成熟训练器扩展 RL 后训练 | [verl](https://github.com/verl-project/verl) |
| 试验推理时计算扩展配方 | [Search and Learn](https://github.com/huggingface/search-and-learn) |
| 评测竞赛级数学 | [MATH](https://github.com/hendrycks/math) |
| 读思维链提示的原始论文 | [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) |
| 训练连续隐空间推理 | [Coconut](https://github.com/facebookresearch/coconut) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [开源推理模型与技术报告](#开源推理模型与技术报告)
- [可验证奖励强化学习与后训练框架](#可验证奖励强化学习与后训练框架)
- [推理时计算与推理方法](#推理时计算与推理方法)
- [基准与评测资源](#基准与评测资源)
- [优先阅读的论文](#优先阅读的论文)
- [收录原则](#收录原则)

## 开源推理模型与技术报告

发布权重或官方代码、推动长思维链与可验证奖励强化学习普及的模型。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) | 开放推理模型、蒸馏版本与技术报告，讲解基于规则奖励的推理强化学习。 | 92.1k |
| [Qwen3](https://github.com/QwenLM/Qwen3) | Qwen3 系列，提供思考/非思考混合模式以及稠密与 MoE 变体。 | 27.8k |
| [Kimi k1.5](https://github.com/MoonshotAI/Kimi-k1.5) | Kimi k1.5 技术报告与资料，覆盖长上下文 RL 和多模态推理。 | 3.5k |
| [MiniMax-M1](https://github.com/MiniMax-AI/MiniMax-M1) | 开放权重混合注意力推理模型，面向长上下文推理与 RL 训练。 | 3.2k |
| [DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2) | 面向 Lean 4 的形式化定理证明模型与数据，展示可验证数学推理的 RL 训练。 | 1.3k |
| [DeepSeekMath](https://github.com/deepseek-ai/DeepSeek-Math) | 数学专用开源语言模型与训练代码，提出用于数学推理的 GRPO。 | 3.5k |

## 可验证奖励强化学习与后训练框架

用于 SFT、偏好优化、可验证奖励 RL 和 Agent 轨迹采样的训练框架。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Open R1](https://github.com/huggingface/open-r1) | DeepSeek-R1 的完全开放复现，包含数据生成、SFT、GRPO 脚本与已发布产物。 | 26.5k |
| [TRL](https://github.com/huggingface/trl) | Hugging Face 的后训练库，支持 SFT、DPO、GRPO、奖励模型等方法。 | 20.1k |
| [verl](https://github.com/verl-project/verl) | 灵活的 RL 后训练框架，提供 PPO/DAPO/GRPO 配方与大规模训练集成。 | 24.7k |
| [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) | 基于 Ray 的 Agentic RL 框架，支持 PPO、DAPO、REINFORCE++、vLLM 采样与多模态训练。 | 10.2k |
| [NeMo RL](https://github.com/NVIDIA-NeMo/RL) | NVIDIA 的可扩展强化学习后训练与推理配方工具包。 | 2.2k |
| [LlamaFactory](https://github.com/hiyouga/LlamaFactory) | 覆盖 100+ LLM 与 VLM 的统一微调工具，含 SFT、RLHF 与 DPO 工作流。 | 76.7k |
| [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) | 面向大规模、去中心化友好实验的 Agentic RL 训练栈。 | 2.4k |
| [OAT](https://github.com/sail-sg/oat) | 研究友好的在线对齐框架，用于 RL、偏好学习与 LLM 后训练实验。 | 682 |
| [DAPO](https://github.com/BytedTsinghua-SIA/DAPO) | 面向 LLM 推理解扩展的开放 RL 系统与配方，针对熵坍缩和训练不稳定问题。 | 2.0k |

## 推理时计算与推理方法

在推理阶段投入更多计算的搜索、采样和隐空间推理方法。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Search and Learn](https://github.com/huggingface/search-and-learn) | 用搜索、best-of-n 等策略扩展 LLM 推理时计算的开源配方。 | 1.1k |
| [Coconut](https://github.com/facebookresearch/coconut) | 训练 LLM 在连续隐空间推理的研究代码，不必把每一步都解码为文本。 | 1.8k |
| [Tree of Thoughts (official)](https://github.com/princeton-nlp/tree-of-thought-llm) | Tree of Thoughts 官方实现，把推理视为对中间思考的显式搜索。 | 6.1k |
| [Tree of Thoughts (community)](https://github.com/kyegomez/tree-of-thoughts) | Tree of Thoughts 的社区即插即用实现，便于接入应用。 | 4.6k |

## 基准与评测资源

数学、代码与通用推理评测。务必记录具体划分、提示格式和答案抽取规则。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [MATH](https://github.com/hendrycks/math) | 带分步解答的竞赛数学数据集，常用于推理微调与评估。 | 1.4k |
| [GSM8K](https://github.com/openai/grade-school-math) | 带思维链解法的中小学数学应用题；仓库已归档，作为参考实现。 | 1.5k |
| [LiveCodeBench](https://github.com/LiveCodeBench/LiveCodeBench) | 抗污染的代码评测：随时间为竞赛编程采集新题。 | 985 |
| [Qwen2.5-Math](https://github.com/QwenLM/Qwen2.5-Math) | 数学专用模型系列及评测工具包，覆盖多个推理基准。 | 1.1k |
| [Simple Evals](https://github.com/openai/simple-evals) | 轻量的推理与问答基准评测参考实现。 | 4.7k |
| [GPQA](https://huggingface.co/datasets/Idavidrein/gpqa) | 研究生水平、抗搜索问答数据集，发布于 Hugging Face；使用前核对访问条款。 | — |
| [PRM800K](https://github.com/openai/prm800k) | 对 MATH 解题步骤的 80 万条步骤级正确性标注，用于训练过程奖励模型；已归档的参考发布。 | 2.2k |

## 优先阅读的论文

从思维链提示到可验证奖励 RL、再到隐空间推理的最小阅读路径。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) | 表明在提示中给出中间推理步骤，可在规模上解锁多步推理。 | — |
| [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171) | 采样多条推理路径，以多数投票对答案做边缘化。 | — |
| [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) | 过程监督：对每个推理步骤给奖励，提高数学推理可靠性。 | — |
| [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601) | 把思维链推广为多候选思考的搜索，带评估与回溯。 | — |
| [Training Large Language Models to Reason in a Continuous Latent Space](https://arxiv.org/abs/2412.06769) | Coconut：把连续隐藏状态回灌为下一步推理输入。 | — |
| [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) | 介绍基于规则可验证奖励的大规模 RL，以及向小型稠密模型的蒸馏。 | — |

## 收录原则

- 汇报准确率时同时给出 token 预算、采样温度以及 pass@1 或多数投票口径。
- 区分训练时计算与推理时计算；更多思考 token 既能救弱模型，也会掩盖低效。
- 扩大 RL 前先验证奖励质量：有缺陷的验证器会教出 reward hacking。
- 检查数据污染：训练/测试重叠会虚高数学与代码成绩，保留私有且版本化的留出集。
- 长思维链要分别看答案准确率与推理忠实度；正确答案也可能来自有缺陷的推理。

## 参与贡献

每个 PR 只加一个仓库、基准或论文。注明它属于模型、训练框架、推理技术还是评测，并写清算力规模或数据要求。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).

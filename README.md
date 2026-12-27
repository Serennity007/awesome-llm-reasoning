# Awesome LLM Reasoning

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-llm-reasoning/actions/workflows/validate.yml/badge.svg)

> Open reasoning models, RL post-training recipes, inference-time compute and the benchmarks that keep them honest.

Reasoning capability is not one trick. It emerges from pretraining data, long chain-of-thought supervision, reinforcement learning with verifiable rewards, and deliberate test-time search. This list maps the open code and papers behind each ingredient.

It is for engineers reproducing reasoning models and researchers choosing baselines. Star counts are a 2026-12-26 snapshot. Leaderboard claims are deliberately omitted; run benchmarks under your own decoding budget.

**Snapshot 2026-12-26** · **32 entries** · **5 sections** · **25 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| Read the recipe behind an open reasoning model | [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) |
| Reproduce R1-style training end to end | [Open R1](https://github.com/huggingface/open-r1) |
| Scale RL post-training with a mature trainer | [verl](https://github.com/verl-project/verl) |
| Explore test-time compute scaling recipes | [Search and Learn](https://github.com/huggingface/search-and-learn) |
| Benchmark competition-level math | [MATH](https://github.com/hendrycks/math) |
| Read the chain-of-thought prompting paper | [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) |
| Train models to reason in latent space | [Coconut](https://github.com/facebookresearch/coconut) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Open reasoning models and technical reports](#open-reasoning-models-and-technical-reports)
- [RLVR and post-training frameworks](#rlvr-and-post-training-frameworks)
- [Inference-time compute and reasoning methods](#inference-time-compute-and-reasoning-methods)
- [Benchmarks and evaluation resources](#benchmarks-and-evaluation-resources)
- [Papers worth reading first](#papers-worth-reading-first)
- [Curation notes](#curation-notes)

## Open reasoning models and technical reports

Released weights or official codebases that popularized long chain-of-thought and verifiable-reward RL.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) | Open reasoning models, distilled variants and technical report describing RL for reasoning with rule-based rewards. | 92.1k |
| [Qwen3](https://github.com/QwenLM/Qwen3) | Qwen3 model family with hybrid thinking/non-thinking modes and dense plus MoE variants. | 27.8k |
| [Kimi k1.5](https://github.com/MoonshotAI/Kimi-k1.5) | Kimi k1.5 technical report and resources for long-context RL with multimodal reasoning. | 3.5k |
| [MiniMax-M1](https://github.com/MiniMax-AI/MiniMax-M1) | Open-weight hybrid-attention reasoning model designed for long-context reasoning and RL training. | 3.2k |
| [DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2) | Formal theorem-proving models and data for Lean 4, showing RL for verifiable mathematical reasoning. | 1.3k |
| [DeepSeekMath](https://github.com/deepseek-ai/DeepSeek-Math) | Math-specialized open language models and training code; introduced GRPO for mathematical reasoning. | 3.5k |

## RLVR and post-training frameworks

Trainers for SFT, preference optimization, verifiable-reward RL and agentic rollout.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Open R1](https://github.com/huggingface/open-r1) | Fully open reproduction of DeepSeek-R1 with data generation, SFT, GRPO scripts and released artifacts. | 26.5k |
| [TRL](https://github.com/huggingface/trl) | Hugging Face library for SFT, DPO, GRPO, reward modeling and other post-training methods. | 20.1k |
| [verl](https://github.com/verl-project/verl) | Flexible RL post-training framework with PPO/DAPO/GRPO recipes and integrations for large model training. | 24.7k |
| [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) | Ray-based agentic RL framework supporting PPO, DAPO, REINFORCE++, vLLM rollouts and multimodal training. | 10.2k |
| [NeMo RL](https://github.com/NVIDIA-NeMo/RL) | NVIDIA toolkit for scalable reinforcement-learning post-training and reasoning recipes. | 2.2k |
| [LlamaFactory](https://github.com/hiyouga/LlamaFactory) | Unified fine-tuning toolkit for 100+ LLMs and VLMs, including SFT, RLHF and DPO workflows. | 76.7k |
| [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) | Agentic RL training stack for large-scale, decentralized-friendly reinforcement learning experiments. | 2.4k |
| [OAT](https://github.com/sail-sg/oat) | Research-friendly online alignment framework for RL, preference learning and LLM post-training experiments. | 682 |
| [DAPO](https://github.com/BytedTsinghua-SIA/DAPO) | Open RL system and recipe for scaling LLM reasoning, addressing entropy collapse and training instability. | 2.0k |

## Inference-time compute and reasoning methods

Search, sampling and latent-reasoning techniques that spend more compute at inference time.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Search and Learn](https://github.com/huggingface/search-and-learn) | Open recipes for scaling inference-time compute of LLMs with search, best-of-n and related strategies. | 1.1k |
| [Coconut](https://github.com/facebookresearch/coconut) | Research code for training LLMs to reason in a continuous latent space instead of decoding every step as text. | 1.8k |
| [Tree of Thoughts (official)](https://github.com/princeton-nlp/tree-of-thought-llm) | Official implementation of Tree of Thoughts, framing reasoning as deliberate search over intermediate thoughts. | 6.1k |
| [Tree of Thoughts (community)](https://github.com/kyegomez/tree-of-thoughts) | Community plug-and-play implementation of tree search prompting for easier integration into applications. | 4.6k |

## Benchmarks and evaluation resources

Math, code and general reasoning evaluations. Always record the exact split, prompt format and answer-extraction rules.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [MATH](https://github.com/hendrycks/math) | Competition mathematics dataset with step-by-step solutions, widely used for reasoning fine-tuning and evaluation. | 1.4k |
| [GSM8K](https://github.com/openai/grade-school-math) | Grade-school math word problems with chain-of-thought solutions; archived reference implementation. | 1.5k |
| [LiveCodeBench](https://github.com/LiveCodeBench/LiveCodeBench) | Contamination-resistant code evaluation that collects fresh competitive-programming problems over time. | 985 |
| [Qwen2.5-Math](https://github.com/QwenLM/Qwen2.5-Math) | Math-specialized model family with evaluation toolkit covering multiple reasoning benchmarks. | 1.1k |
| [Simple Evals](https://github.com/openai/simple-evals) | Lightweight reference implementations for evaluating reasoning and question-answering benchmarks. | 4.7k |
| [GPQA](https://huggingface.co/datasets/Idavidrein/gpqa) | Graduate-level Google-proof question answering dataset distributed on Hugging Face; verify access terms. | — |
| [PRM800K](https://github.com/openai/prm800k) | 800K step-level correctness labels on MATH solutions for training process reward models; archived reference release. | 2.2k |

## Papers worth reading first

A minimal reading path from chain-of-thought prompting to verifiable-reward RL and latent reasoning.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) | Shows that intermediate reasoning steps in prompts unlock multi-step reasoning at scale. | — |
| [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171) | Samples multiple reasoning paths and marginalizes answers by majority vote. | — |
| [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) | Process supervision: rewarding each reasoning step improves reliability on math reasoning. | — |
| [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601) | Generalizes chain-of-thought to search over multiple candidate thoughts with evaluation and backtracking. | — |
| [Training Large Language Models to Reason in a Continuous Latent Space](https://arxiv.org/abs/2412.06769) | Coconut: lets models feed continuous hidden states back as the next reasoning step. | — |
| [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) | Describes large-scale RL with rule-based verifiable rewards and distillation into smaller dense models. | — |

## Curation notes

- Report accuracy together with token budget, sampling temperature and pass@1 vs majority voting.
- Separate training-time compute from inference-time compute; more thinking tokens can rescue a weak model or hide its inefficiency.
- Verify reward quality before scaling RL: flawed verifiers teach reward hacking.
- Test contamination: train/test overlap inflates math and code scores. Keep held-out sets private and versioned.
- For long chains, measure answer accuracy and reasoning faithfulness separately; a correct answer can come from a broken trace.

## Contributing

One repository, benchmark or paper per PR. State whether it is a model, training framework, inference technique or evaluation, and note the compute scale or dataset requirement.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).

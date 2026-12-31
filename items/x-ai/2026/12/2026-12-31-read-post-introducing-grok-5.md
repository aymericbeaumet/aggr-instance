---
title: 'Read post : Introducing Grok 5'
link: https://spacexsi.com/news/grok-5
source: x-ai
published: 2026-12-31T00:00:00Z
first_seen: 2026-12-31T22:49:44.999216673Z
summary: Product Dec 31, 2026
content: extracted
html: 2026-12-31-read-post-introducing-grok-5.html
remote_preview:
  url: https://spacexsi.com/images/news-covers/cards/grok-5.png
---

We’re launching Grok 5 in beta, our new frontier model for coding, engineering, and knowledge work.

On real world SpaceX and Tesla engineering benchmarks, Grok 5 exceeds all publicly available models. Benchmarks like Artificial Analysis place Grok 5 as one of the strongest models.

Benchmark scores for Grok 5 Beta, Grok 4.7, Claude Opus 5.6, Claude Opus 5.5, GPT-6.3 Astra, Gemini 4 Neon.

Grok 5 is built for hard problems in engineering, math, and science, including chip design, flight software, and vehicle simulation to open research questions. It’s helpful without compromising on safety, holding firm against serious harm without refusing legitimate work in cybersecurity, machine learning, and game development.

During the beta, API pricing is 50% off and we have substantially higher usage limits. If you are willing to share feedback and help us improve the model, apply to [join the beta](https://grok.com/grok-5-beta?mwbv=true).

## [Demos](https://spacexsi.com/news/grok-5#demos)

### [Games and 3D](https://spacexsi.com/news/grok-5#games-and-3d)

01 / 07

Games

#### Racing through San Francisco

Grok 5 built all of San Francisco for a racing game, with routes down the curves of Lombard Street and past cable cars. It managed more than 350 agents and drew on city blueprints, NOAA seafloor and tide data, and the locations of 11,000 businesses.

### [Engineering](https://spacexsi.com/news/grok-5#engineering)

01 / 04

Engineering

#### Fast terminal

We built a high-performance terminal that runs on macOS, Windows and Linux. In our Linux tests, it opened a ready shell in 24.5 ms, searched 200,000 lines of history in 121 ms, and processed 159 MiB/s of output across eight realistic workloads.

## [Grok 5 Early Results](https://spacexsi.com/news/grok-5#grok-5-early-results)

### [Grok Bot](https://spacexsi.com/news/grok-5#grok-bot)

Grok Bot has a unique harness. The main agent orchestrates work across many “helpers”, where some are specialized for different parts of knowledge work or computer use.

The main orchestrator model is what users spend most of their time talking with. When Bot fans out work to helpers, it can dynamically adjust the effort level and model for different tasks. This gives us a variety of places to evaluate Grok 5 on real knowledge work tasks.

In early results, Grok 5 is ~25-40% faster per turn in Bot. After a user sends a message, the first response from Bot arrives ~60% faster. Users have preferred the writing style and persistence of the model to complete long-running tasks.

In addition to offline evals, we measure user satisfaction in Bot through online signals. This is our primary way to understand how different models perform on real tasks. Grok 5 is on par with other frontier models in user satisfaction. This improvement comes from training Grok 5 to better understand the Bot harness and learn from places where users were dissatisfied with Bot results in the past.

### [Starship](https://spacexsi.com/news/grok-5#starship)

Grok 5 was trained on navigation and control fundamentals that enable advancements in aerospace, safety-critical control systems, and robotics. We assessed Grok 5 against real-world problems that SpaceX guidance, navigation, and control (GNC) engineers have had to solve in the design of reusable rockets.

Grok 5 scored the highest of the frontier models we tested, saturating the GNC test suite while completing tasks faster. Its attention to detail helps significantly in stressing and uncertain physics environments.

SpaceX GNC Eval Score

### [Tesla Firmware](https://spacexsi.com/news/grok-5#tesla-firmware)

Grok 5 sets a new record on TeslaBench: whether a model can do the job of a Tesla engineer working on embedded vehicle and Optimus software.

The agent works inside a large production codebase, and changes have to fit cleanly into existing code and conventions. These tasks directly test the agent’s understanding of physics as well as mechanical and electrical engineering. The agent’s code has to run across multiple microcontrollers that communicate over protocols such as CAN, UDS, and Ethernet, and pass real-time vehicle simulation tests for validation.

## [Cost Efficiency](https://spacexsi.com/news/grok-5#cost-efficiency)

Grok 5 is on the pareto frontier of cost efficiency. On some benchmarks, it costs less than half as much as other frontier models. On AA Briefcase, which measures professional knowledge work such as analysis and financial reports, Grok 5 leads GPT-6.3 Astra at 55% lower cost. On Databricks’ OfficeQA Pro V2, which tests answering questions from enterprise documents, Grok 5 costs about 40% less per task than Gemini 4 Neon and 60% less than Claude Fable 5.2.

Cost per task

Agentic coding CodeBench 4.1

Opus 5.6

$15.62

Grok 5 Beta

$4.27

Knowledge work Artificial Analysis Briefcase

Fable 5.2

$59.95

Opus 5.6

$22.29

GPT-6.3 Astra

$17.58

Grok 5 Beta

$7.93

Enterprise documents Databricks OfficeQA Pro V2

Fable 5.2

\~$8

Gemini 4 Neon

\~$5

Grok 5 Beta

$3.13

## [Training](https://spacexsi.com/news/grok-5#training)

Grok 5 is a 1.8 trillion parameter looped transformer model, trained on 100 trillion tokens.

A core measure of base model capability is perplexity, which reflects how well a model predicts and compresses unseen data. Grok 5 represents a major advancement in perplexity achieved through more training compute combined with data and algorithmic innovations.

Base Model Bits per Byte Lower is better

0.150

0.155

0.160

0.165

0.170

0.175

0.180

0.185

Apr 2026 Jul 2026 Oct 2026 Jan 2027 Training completion date

225B

Grok 4.5 (1.5T)

Grok 4.7 (2.1T)

1.6T

1.7T

Grok 5 (1.8T)

We evaluate our base models on internal codebases. These numbers are not comparable across companies and do not reflect capability improvements from Reinforcement Learning.

Grok 5 is the first model using our new C++ stack, trained on 220,000 NVIDIA GPUs in 11 days. Every critical-path component, including our parallelism strategies and custom compute and communication kernels, is built in-house allowing us to directly optimize for our hardware. We design the model architecture for NVIDIA GB300 NVL72, carefully scheduling operations and batches across each 72-GPU rack to fully utilize available memory and bandwidth (C2C / NVLink / RoCE).

The achieved elasticity and fault tolerance allow all training to run with minimal supervision.

Training Speed Over Time

FLOPs / day (log scale)

1×

2×

5×

10×

25×

Jul 2026

Oct 2026

Jan 2027

Training completion date

 Old Infra New Infra

Grok 4.5 (1.5T)

Grok 4.7 (2.1T)

1.6T

1.7T

Grok 5 (1.8T)

We also substantially improved hardware utilization during training. Each GB300 NVL72 rack is rated for 136 kilowatts of power. Our goal is to run the hardware as close to its rated maximum as possible. During Grok 5’s training, the median rack ran at 86% of its rated power and our next model is already running at 91%.

We invested heavily in tools to generate, filter, and analyze every dataset that goes into the model. The improved pipeline turns raw data into high-quality, diverse training data 10x faster than before. Our code and other specialized pipelines now finish in about 8 hours, letting teams test data changes at full scale overnight. And for supervised fine-tuning, most experiments now train at full scale in under 30 minutes.

## [Reinforcement Learning](https://spacexsi.com/news/grok-5#reinforcement-learning)

We rewrote our reinforcement learning stack to train Grok 5.

We designed a central rollout framework flexible enough to accommodate tasks in diverse domains, allowing us to apply infrastructure improvements and data quality standards across all our tasks. Investing in this framework has allowed us to iterate faster, scaling RL to hundreds of diverse datasets, eliminating entire classes of bugs from our production runs, and enabling resumable agentic rollouts via VM snapshots. The same framework is used in our async evaluation infrastructure that continuously tracks model performance during training.

We can scale every component of our RL training jobs up or down, change the data mix, tune the configuration, and release new code on-the-fly without needing to stop an in-progress run. Live updates are done smoothly without interrupting running rollouts, reducing the bias on the RL objective.

Naively applying our non-looped recipe would result in slow optimization due to the high gradient variance of RL interacting poorly with the higher effective depth. We fixed this with recipe improvements and saw stronger reward climbs with looped models than similar non-looped ones. We were able to then scale looped RL runs to tens of millions of rollouts with up to millions of tokens each.

Our RL runs spanned coding, agentic computer use, science, knowledge work, and engineering, with a strong emphasis on real world engineering environments created by our more than twenty capability teams solving frontier problems in the physical world at SpaceX and Tesla.

## [Inference](https://spacexsi.com/news/grok-5#inference)

Grok 5 is served by our new in-house inference engine, where every hot-path operation, from attention and low-precision MoE GEMMs to multi-node NVLink collectives, is written in pure CUDA and inline PTX with no external kernel or communication libraries.

Because a looped model runs more layers per token, microsecond overhead compounds quickly. We fuse normalization, routing, and quantization into neighboring attention, MoE, and collective kernels, and start each kernel's prefetches before the previous one finishes to overlap compute and communication.

Instead of duplicating CUDA graphs across shapes, our custom first-principles graph runtime patches dynamic state in place in sub-microseconds, replaying full looped decode steps with minimal HBM and launch overhead. Speculative verification, sampling, and drafting run chained on the GPU without host round trips while the CPU prepares the next batch.

Prefill and decode run on disaggregated GPU pools over RDMA, backed by a prefix cache spanning peer GPUs over NVLink, host DRAM, and NVMe so long agentic sessions reuse context. Together, our fleet serves 5x more tokens per GPU than with Grok 4.7.

The same engine powers RL rollouts, graders, SFT teachers, and evaluations inside our training loop, keeping training and production serving numerically aligned.

## [Safety](https://spacexsi.com/news/grok-5#safety)

We believe capability and safety should advance together, and the same intelligence that solves harder problems should also exercise wiser judgment. Grok 5 is designed to draw clear, principled boundaries, with safeguards designed to hold firm against serious harm while respecting users’ autonomy to pursue legitimate goals across domains including biomedical research, science and engineering, and cyber defense.

Grok 5 performs well on our safety evaluations for biological risk, cybersecurity, and jailbreak resistance. Before the beta, Grok 5 went through safety testing—including by independent external evaluators for some high-risk domains—across areas such as biological risk, cybersecurity, child safety, and self-harm. This testing is a critical part of our model hardening process, helping us understand how the model could be misused and informing the safeguards we put in place before release.

Safety evaluations for Grok 5 Beta and Grok 4.7.

↑ Higher is better. ↓ Lower is better.

We know our customers want the most sophisticated models available defending their systems, and we believe Grok 5 will be a valuable addition to the tools their security teams already rely on. Teams can use it to audit their codebases for vulnerabilities, catch security flaws in code review before they ship, and trace a vulnerability to its root cause and write the patch. Greater cybersecurity capability also warrants special care, so we deploy Grok 5 with dedicated safeguards designed to limit offensive misuse.

We will share more detail on our safety evaluations in the upcoming Grok 5 model card.

## [Pricing & Availability](https://spacexsi.com/news/grok-5#pricing--availability)

[Apply to join the Grok 5 beta](https://grok.com/grok-5-beta?mwbv=true) to share your feedback to help us improve the model. For enterprise customers, contact your account team to discuss beta access.

Grok 5 is priced at $2/M input, $6/M output, and $0.2/M cached tokens. During the beta, API pricing is 50% off and we have substantially higher usage limits. Long context (1M) will be available at 3x the standard price after the beta period.

### Try it in Grok Build.

Get started today at [grok.com](https://grok.com/product/build)

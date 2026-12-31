---
title: 'River-1-Base: 2.66T-parameter open-weight model'
link: https://river.ai/river-1-base
source: hnrss-org
published: 2026-12-31T18:35:42Z
updated: 2026-12-31T18:35:42Z
first_seen: 2026-12-31T22:49:44.999216673Z
authors:
- jasondavies
content: extracted
html: 2026-12-31-river-1-base-2-66t-parameter-open-weight-model.html
remote_preview:
  url: https://river.ai/assets/river-1-base-og.jpg?v=4
  alt: Pretraining compute versus held-out code loss in bits per byte on River’s Dec 2026 private eval set across open-weight models, showing River-1-Base reaching 0.1856 BPB at 4.88 × 10^24 FLOPs
---

## Training a 50×-Sparse Model at 57% MFU

Making frontier open-weight models practical comes down to two numbers that multiply together during pretraining:

Sample Efficiency

### Learning more per token

Dense and moderately sparse models usually need 30+ trillion tokens to reach frontier coding and reasoning quality. Scaling total parameter capacity up while keeping active compute fixed lets the model learn much faster per token.

Hardware Efficiency

### MFU × goodput at high sparsity

Public open-weight MoEs sit between **10× and 35×** sparsity. Pushing sparsity higher shrinks per-expert matrix multiplies and increases all-to-all dispatch traffic, which normally drags GPU utilization down to 20%–35% MFU.

With **River-1-Base**, we set out to maximize both efficiencies at once. Every transformer layer routes across **1,536 fine-grained experts** with only **16 active per token**, paired with **Engram conditional memory**, reaching **2.66T total parameters at 52.8B active per token (50.4× sparsity)**, the highest sparsity of any public autoregressive foundation model.

Even at 50× sparsity, our Rust and CUDA pretraining stack sustained **57% MFU** and **97.7% rolling 24-hour goodput** across **2,304 NVIDIA GB300 GPUs**, more than double the MFU of prior open MoE runs on Blackwell racks. Trained on **15.42 trillion tokens** (half the compute of 33T-token DeepSeek-V4-Pro-Base and an estimated 7×–13× less than Kimi K3.1 Pro), River-1-Base reaches the lowest held-out code and scientific loss of any open model we tested.

**Extreme cost efficiency.** Combining 50× sample efficiency with 57% MFU and high goodput makes frontier pretraining dramatically more affordable: the entire run consumed roughly **1.38M GB300 GPU-hours**, or **\~$7.5M all-in at an example $5.45/hr market rate** (**\~$6M** at steady-state speed). Cost efficiency is paramount for us because we want River AI to be a profitable company that can power the broad diffusion of user-owned AI models.

A **4-person team at River** built the entire project in **roughly 60 days**: running dozens of architecture ablations, writing our Rust and CUDA training engine and collective library from scratch, calibrating zero-shot μP scaling rules, curating the training curriculum, and executing the full GB300 run.

### Sparsity Across Public Autoregressive Open-Weight MoE Models

Primary-source specifications from released config.json files and technical reports.

| Model         | Total / Active       | Total : Active        | Routed Experts / Layer | Dense Layers      | Published MFU |
| ------------- | -------------------- | --------------------- | ---------------------- | ----------------- | ------------- |
| 2.66T / 52.8B | 50.4×                | 1,536 (top-16 · 96:1) | 0 / 62                 | 57.3% (GB300)     |               |
| 749B / 16B    | 46.8× (34.5× neural) | 384 (top-6 · 64:1)    | 0 / 40                 | —                 |               |
| 594B / 17B    | 34.9×                | 384 (top-8 · 48:1)    | 0 / 48                 | —                 |               |
| 1.60T / 49B   | 32.7×                | 384 (top-6 · 64:1)    | 0 / 61                 | —                 |               |
| 2.78T / 104B  | 26.9×                | 896 (top-16 · 56:1)   | 1 / 93                 | —                 |               |
| 2.40T / 95B   | 25.3×                | 512 (top-10 · 51:1)   | 0 / 92                 | —                 |               |
| 535B / 22.8B  | 23.5×                | 384 (top-8 · 48:1)    | 0 / 48                 | 21%–24% (GB200)   |               |
| 816B / 42B    | 19.4×                | 256 (top-8 · 32:1)    | 0 / 62                 | —                 |               |
| 55.5B / 3B    | 18.5× (11.7× neural) | 256 (top-8 · 32:1)    | 0 / 40                 | —                 |               |
| 671B / 37B    | 18.1×                | 256 (top-8 · 32:1)    | 3 / 61                 | \~35% est. (H800) |               |
| 550B / 55B    | 10.0×                | 512 (top-22 · 23:1)   | 0 / 48 MoE             | —                 |               |

We are releasing the complete open weights of **River-1-Base** on Hugging Face under a permissive license requiring only that downstream models keep “River” in their name. Teams ready to specialize open weights on their own data, tools, and domain rewards can [collaborate with us on post-training](https://river.ai/?interest=both#contact) using the **River API**.

## Model Architecture: 2.66T Capacity at 52.8B Active Compute

River-1-Base separates model capacity from per-token compute and KV-cache size. All 62 layers use the same sparse Latent MoE block over a 4-stream residual highway, pairing a 3:1 mix of local and global attention with 235B parameters of **Engram conditional memory**.

![Architectural block diagram of River-1-Base showing the 4-stream DS-mHC Sinkhorn residual highway, 3:1 hybrid Local Sliding-Window GQA and Global Projected MLA with NoPE and Clipped 10th-root SSMax to 1M context, 234.7B Engram conditional memory at Layers 1 and 30, and all-62-layer Latent MoE with 1,536 routed experts and 2 shared experts](https://river.ai/assets/river-1-architecture.svg?v=2)\
Architecture of River-1-Base: 62 Latent MoE layers (H = 8,192), 4-stream Doubly-Stochastic Hyper-Connections (DS-mHC), 3:1 local GQA and global Projected MLA (576 B/token FP8 KV cache), and 234.7B Engram conditional memory tables at Layers 1 and 30.

### River-1-Base Architectural Specification

Verified tensor dimensions and parameter accounting across the 4.96 TiB (254-shard) checkpoint export.

| Component                                                                                         | Configuration | Total Params                                                                                                                                                                                                                                                | Active / Token |
| ------------------------------------------------------------------------------------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| 62 Latent MoE layers · H = 8,192 · native 1,048,576 context                                       | 2,661.50B     | 52.80B52.80B is the standard non-embedding matmul scaling count (6 × 52.80B = 316.8 GFLOP/token). Including gated norms, gates, and short convolutions yields 53.10B non-embedding active parameters, or 54.15B including the untied 128,256-vocab LM head. |                |
| All 62 layers · 8,192 → 4,096 bottleneck · 1,536 SwiGLU experts (dff = 2,048), top-16             | 2,401.53B     | 29.91B                                                                                                                                                                                                                                                      |                |
| 2 full-width SwiGLU experts per layer (dff = 4,096 across all 62 layers)                          | 12.48B        | 12.48B                                                                                                                                                                                                                                                      |                |
| Sliding-window GQA (W = 2,048) · 64 Q / 16 KV heads (dh = 128) · half-RoPE + XSA                  | 7.72B         | 7.72B                                                                                                                                                                                                                                                       |                |
| Projected MLA (dc = 512, 32 logical KV heads) · NoPE + Clipped 10th-root SSMax + XSA              | 2.28B         | 2.28B                                                                                                                                                                                                                                                       |                |
| 2-, 3-, and 4-gram prime-hash tables (2 × 733.3M rows × 160 dims) + wkv projections · smooth gate | 234.98B       | 0.31B                                                                                                                                                                                                                                                       |                |
| 4-stream DS-mHC (20-step Sinkhorn) · rank-128 Gated RMSNorm · k = 4 short convs · V = 128,256     | 2.50B         | 0.40B + head                                                                                                                                                                                                                                                |                |

### All-Layer Latent MoE with Loss-Free Routing

All 62 layers use the same sparse Latent MoE block with zero dense layers, keeping the architecture uniform from input to output. The router reads the full `8,192`-dim state to pick the **top 16 of 1,536 SwiGLU experts**, while a separate projection compresses the token into a `4,096`-dim latent space for expert execution before projecting back and adding two shared experts. Running experts in half-width latent space cuts NVLink dispatch traffic in half.

Auxiliary load-balancing losses degrade language-modeling quality when expert counts pass a thousand. River-1-Base trains with **zero auxiliary loss**, updating expert selection biases after each step from a global FP32 load histogram while keeping Layer 0’s router in full FP32 to prevent BF16 tie-breaking skew.

### 3:1 Hybrid Attention and Native 1M Context

River-1-Base alternates three local sliding-window GQA layers (`W = 2,048`) with one global full-context layer every fourth block plus the final layer (16 global layers total). Local layers bound long-context compute and KV memory, while global layers carry full trajectory state.

Every global layer uses **Projected Multi-Head Latent Attention (MLA)**[^1] over a shared `512`-dim latent vector. In FP8 serving, each global layer caches just **576 bytes per token** (`512 B` latent + `64 B` FP16 norm scales), a **14.2× reduction** vs. 32-KV-head FP8 or 16-KV-head BF16 GQA. To reach **1M tokens** without YaRN frequency warping, global layers drop rotary embeddings (`NoPE`) and scale query logits smoothly with length via **Clipped Scalable Softmax (SSMax)**:

Global NoPE + Clipped Scalable Softmax

`s(p) = max(1, ((1 + (p + 1) / 2048) / 3)0.1)`, staying at `1.0` through 4,096 tokens and scaling smoothly across 262K and 1M contexts.

Every attention layer also applies **Exclusive Self-Attention (XSA)** to project out each head’s own value vector so heads focus on cross-token retrieval rather than copying the current token, paired with gated norms and short causal convolutions.

### Multi-Stream Residuals and Engram Memory

Single-stream residuals force deep MoE layers to overwrite shared features, while unconstrained multi-stream connections can diverge at scale. River-1-Base maintains **4 parallel residual streams** stabilized by **Doubly-Stochastic Hyper-Connections (DS-mHC)**[^2], using 20 Sinkhorn-Knopp steps in FP32 to keep stream-mixing weights norm-preserving across depth.

To improve lexical and API recall without adding active FLOPs, Layers 1 and 30 prepend **Engram conditional memory**[^3]: two lookup tables totaling **235B parameters**, indexed by hashed canonical 2-, 3-, and 4-grams and gated against the layer’s hidden state. Engram tables sit in Grace host memory and stream over NVLink-C2C with negligible compute overhead.

## Zero-Shot Hyperparameter Transfer and Scaling

At 2.66 trillion parameters, there is no budget for full-scale hyperparameter sweeps. Every learning rate, norm radius, and schedule rule was tuned on small proxies and transferred zero-shot to full scale.

1 · Hyperball μP

### Zero-shot width transfer

Pairing constant-radius Frobenius sphere optimizers (**MuonH** and **AdamH**)[^4] with **μP**[^5] keeps hidden-layer step sizes width-invariant while bounding readout and router logits without softcaps. Across proxy sweeps from width `512` to `3,072`, the optimal learning rate stayed nearly flat (drift exponent **−0.0035**), transferring directly to width `8,192`.

2 · Polar Express

### Per-head orthogonalization

Attention projections orthogonalize updates independently per head using **6-step Polar Express** polynomials[^6] instead of standard 5-step quintic iterations. Enabling it live during the run cut SwiGLU neuron dormancy rates by **40× to 70×** and improved validation loss across nearly every domain.

3 · Live Neuron Revival

### 269.6B parameters across four waves

Under sphere-constrained updates, quiet SwiGLU units gradually shrink toward zero norm, reaching 18.0% of FFN capacity early in the run. Across four checkpoint interventions, we split high-utilization neurons into dormant slots via exact function-preserving splits, reviving **269.6B parameters** across the four waves and cutting final dormancy to **8.8%** with zero loss jump.

4 · Long-Context Curriculum

### 16K → 262K → 1M native context

River-1-Base trained on **14.05T tokens** at 16K context (masking repeated boilerplate in git history while keeping it in context), extended to **262K** across **1.19T** long code, STEM, and book tokens, and finished with a **178B-token** linear cooldown at native **1M context**.

## 57% MFU and 97.7% Goodput on 2,304 GB300s

Training a 2.66T model with 1,536 experts per layer efficiently requires solving kernel launch overhead, collective contention, memory pressure, and frequent restarts. We co-designed our distributed training engine (**Cork**) and collective library (**RuCCL**) in Rust and CUDA specifically for NVIDIA GB300 NVL72 racks.

River-1-Base sustained **57.3% BF16-equivalent MFU** (~`4,000 tokens/GPU/s`) across 2,304 GB300 GPUs at 16K context and peaked at **57.7%** document-masked MFU at 262K context. Steady-state training maintained **97.7% median rolling 24-hour goodput** (**99.7% peak**, and **89.7%** across all active stages including live kernel upgrades and neuron revivals).

### Five Engineering Pillars Behind the Stack

1

#### Ahead-of-time Rust compiler and CUDA graph replay (Cork)

Cork compiles the 62-layer forward, backward, optimizer, and collective schedule into a static per-GPU CUDA graph backed by a single pre-allocated memory arena, with zero Python in the training loop.

2

#### Budgeted RuCCL collectives

Standard NCCL collectives claim dozens of SMs and contend with concurrent matrix multiplies. RuCCL caps communication to 1–16 thread blocks, runs device-side All-to-All inside CUDA graphs with zero host sync, and pipelines reductions across NVLink and 4 RDMA rails per node, achieving **1.30× faster cross-rack AllReduce** and **1.92× lower latency** than NCCL 2.29.

3

#### Persistent MoE megakernel and dynamic expert replication

A single persistent Blackwell MoE megakernel overlaps Tensor Core accumulation, peer returns, and fused SwiGLU quantization. Every step, dynamic replication lends hot experts’ trailing tokens to lighter GPUs in the same NVLink domain, cutting expert load skew from `1.38×` to `1.08×`.

4

#### NVFP4 / MXFP8 precision and Grace C2C offload

Layers 0–50 execute dense and routed gate/up projections in per-row **NVFP4** with stochastic rounding, transitioning to **MXFP8** in layers 51–61 and down/gradient projections over FP32 master weights. Fused Activation Gradient Clipping runs in `51 ms/step` (down from `1.55 s` unfused), and Grace-Blackwell C2C host offload ran the 1M-context stage on 1,728 GPUs with zero recomputation.

5

#### Buddy-rack memory snapshots and bit-flip isolation

A post-reduction gradient check caught **two hardware BF16 bit-flips across 544,577 steps** and verified clean numerics via automatic step replay. Every few steps, ranks also mirror an in-memory snapshot to a buddy rack: reloading **22.3 TB** takes ~500 ms (vs. over 3 minutes from object storage), while async storage checkpoints cost under 300 ms per step.

## Zero-Contamination Pretraining Evaluations

Fair base-model evaluation requires ruling out pretraining leakage, including renamed files, vendored code, and older commits merged after a cutoff date. Our **Private Eval Set (Dec 2026)** comprises 2,000 newly authored open-source code files and arXiv papers published after every evaluated model’s cutoff, filtered against pre-December git history and n-gram overlap and scored in UTF-8 bits per byte (BPB).

At 4K, **River-1-Base had the lowest loss in all 12 programming languages** in both comparisons. On arXiv, it led in all four disciplines against the released checkpoints and in three after recovery. Recovered Kimi narrowly led in mathematics (0.3758 vs. 0.3762 BPB). We also scored the same 43 multi-file code bundles, 28 large source files, and 60 long arXiv papers at 4K, 16K, and 64K maximum window sizes (with stride set to half the window). River-1-Base had the lowest aggregate BPB in each of the nine comparisons. Most of the gain came from 4K to 16K, as the longest input in the comparison was 41,095 River-1 tokens.

### Multi-Model Pretraining NLL Suite (UTF-8 Bits per Byte ↓)

We report NLL / (ln 2 · utf8\_bytes) in bits per byte. Lower is better. Negative Δ means River-1-Base leads.

| Benchmark / Split                                                  | River-1-Base         | Kimi K3.1\*          | Inkling-2\*          | DSv4 Base               | Δ vs. Kimi\*            | Δ vs. DSv4 |
| ------------------------------------------------------------------ | -------------------- | -------------------- | -------------------- | ----------------------- | ----------------------- | ---------- |
| Private Eval Set (Dec 2026 · Post-Cutoff Open-Source Code & arXiv) |                      |                      |                      |                         |                         |            |
| 0.1856                                                             | 0.2071               | 0.2208               | 0.2413               | −0.0215                 | −0.0557                 |            |
| 0.1850                                                             | 0.2077               | 0.2227               | 0.2463               | −0.0227                 | −0.0613                 |            |
| 4K0.1601 16K0.1433 64K0.1407                                       | 0.1773 0.1566 0.1538 | 0.1943 0.1684 0.1635 | 0.2117 0.1833 0.1791 | −0.0171 −0.0133 −0.0130 | −0.0515 −0.0400 −0.0384 |            |
| 4K0.1664 16K0.1400 64K0.1380                                       | 0.1946 0.1623 0.1598 | 0.2099 0.1707 0.1648 | 0.2369 0.1949 0.1908 | −0.0282 −0.0223 −0.0218 | −0.0705 −0.0549 −0.0528 |            |
| 0.3924                                                             | 0.4037               | 0.4319               | 0.4439               | −0.0114                 | −0.0515                 |            |
| 4K0.3848 16K0.3528 64K0.3513                                       | 0.3934 0.3579 0.3563 | 0.4213 0.3817 0.3774 | 0.4294 0.3896 0.3878 | −0.0086 −0.0051 −0.0050 | −0.0446 −0.0368 −0.0365 |            |
| UncheatableEval-2026-10 · Code (2,000 GitHub files)                |                      |                      |                      |                         |                         |            |
| 0.2028                                                             | 0.2271               | 0.2336               | 0.2849               | −0.0242                 | −0.0820                 |            |
| 0.1684                                                             | 0.1859               | 0.2006               | 0.2288               | −0.0174                 | −0.0603                 |            |
| July-Uncheatable & Length-Stratified Paloma100                     |                      |                      |                      |                         |                         |            |
| 0.2029                                                             | 0.2197               | 0.2120               | 0.2862               | −0.0168                 | −0.0833                 |            |
| 0.1751                                                             | 0.1757               | 0.1935               | 0.2086               | −0.0006                 | −0.0335                 |            |
| 0.3779                                                             | 0.4379               | 0.4331               | 0.4775               | −0.0600                 | −0.0996                 |            |
| 0.2256                                                             | 0.2070               | 0.2963               | 0.2237               | +0.0186                 | +0.0019                 |            |
| 0.2618                                                             | 0.2631               | 0.3215               | 0.2705               | −0.0013                 | −0.0087                 |            |

\*Kimi K3.1 Pro and Inkling-2-Small are post-trained releases (no public base checkpoints exist). On Paloma100len, River-1-Base narrows Kimi’s short-snippet advantage monotonically with document size (+0.0766 at ≤1 KB → +0.0358 at 1–4 KB → +0.0245 at 4–16 KB → +0.0026 at 16–64 KB → −0.0013 above 64 KB).

### Scaling from River-0-Base to River-1-Base

The frontier line in the opening chart connects two runs from the same architecture lineage. Our earlier **River-0-Base** run (`23.4B` active, `6.5T` tokens) already matched 33T-token **DeepSeek-V4-Pro-Base** across all four Private Eval Set splits and on SWE-bench Verified Func using **10.6× less compute**. Scaling compute **5.4×** to **River-1-Base** (still half of DeepSeek-V4-Pro-Base’s budget) drove large downstream gains: **+16.0 pp** on SWE-bench Verified Func, **+20.4 pp** on Aider Polyglot, **+8.6 pp** on GPQA Diamond, and **+6.6 pp** on MATH.

## Downstream Capabilities: Reasoning, Software Engineering, and Long Context

To test how lower pretraining loss translates into downstream problem solving before instruction tuning or RL, we evaluated **River-1-Base** head-to-head against **DeepSeek-V4-Pro-Base** (33T tokens) and **River-0-Base** (6.5T tokens) across coding, math, graduate science, and long-context comprehension (evaluated at 256K on LongBench-v2 to match DeepSeek-V4-Pro-Base).

### Base-to-Base Capability Benchmarks

Greedy decoding (temperature = 0) under identical harnesses. Δ shows percentage-point gain over DSv4 Pro Base (on the first metric where two are listed).

| Benchmark                                                                                                                                                                                  | River-1-Base (15.42T) | DSv4 Pro Base (33T) | River-0-Base (6.50T) | Δ vs. DSv4 Pro Base |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------- | ------------------- | -------------------- | ------------------- |
| Software Engineering & Code Execution                                                                                                                                                      |                       |                     |                      |                     |
| 59.91%                                                                                                                                                                                     | 44.40%                | 43.97%              | +15.52 pp            |                     |
| 57.14%                                                                                                                                                                                     | 42.86%                | 42.38%              | +14.29 pp            |                     |
| 50.22%                                                                                                                                                                                     | 48.44%                | 29.78%              | +1.78 pp             |                     |
| 43.17% / 46.04%                                                                                                                                                                            | 39.43% / —            | 37.44% / —          | +3.74 pp             |                     |
| 30.90% / 10.77%30.90% / 10.77% with prefix-cache radix batching enabled; 34.72% / 12.31% in single-stream evaluation without batching jitter (2.0× DSv4 Pro Base full-problem solve rate). | 30.21% / 6.15%        | 26.04% / 10.77%     | +0.69 / +4.62 pp     |                     |
| 66.25%                                                                                                                                                                                     | 60.88%                | 64.38%              | +5.38 pp             |                     |
| 64.63% / 78.66%                                                                                                                                                                            | 58.54% / —            | 67.07% / —          | +6.09 pp             |                     |
| 65.08% / 77.51%                                                                                                                                                                            | 59.26% / —            | 62.43% / —          | +5.82 pp             |                     |
| 34.46% / 40.54%                                                                                                                                                                            | 31.08% / —            | 35.14% / —          | +3.38 pp             |                     |
| Mathematics, Graduate Science & General Reasoning                                                                                                                                          |                       |                     |                      |                     |
| 82.18%                                                                                                                                                                                     | 71.24%                | 75.58%              | +10.94 pp            |                     |
| 57.07%                                                                                                                                                                                     | 51.52%                | 48.48%              | +5.56 pp             |                     |
| 74.34%                                                                                                                                                                                     | 71.98%                | 73.19%              | +2.36 pp             |                     |
| 30.17%                                                                                                                                                                                     | 24.93%                | —                   | +5.24 pp             |                     |
| 52.28%                                                                                                                                                                                     | 49.40%                | —                   | +2.88 pp             |                     |
| 86.13% / 91.05%                                                                                                                                                                            | 80.29% / 74.75%       | — / —               | +5.84 / +16.30 pp    |                     |
| Long-Context Comprehension (LongBench-v2, Evaluated at 256K)                                                                                                                               |                       |                     |                      |                     |
| 50.50%                                                                                                                                                                                     | 47.71%                | —                   | +2.78 pp             |                     |
| 58.33%                                                                                                                                                                                     | 45.83%                | —                   | +12.50 pp            |                     |

### Limitations and Trade-offs

River-1-Base is a pure base model focused on code, math, scientific reasoning, and long context. Two trade-offs remain open for post-training and our next run:

Trade-off 1

#### Early-layer dormant capacity

Live neuron revival cut overall dormant FFN capacity from `18.0%` to `8.8%` and kept layers `20–61` below `2.2%`, but `25.5%` of SwiGLU units in the first twenty layers remained dormant.

Trade-off 2

#### Trivia recall and multilingual web

Focusing our 15.4T-token budget on code, STEM, and long documents trades off closed-book trivia and broad non-English web recall (trailing 33T DeepSeek-V4-Pro-Base on SimpleQA and TriviaQA while leading on hard compositional reasoning).

## Open Weights, Permissive Licensing, and Post-Training on the River API

We are releasing **River-1-Base** on [Hugging Face](https://huggingface.co/riverai-org/River-1-Base) under the permissive **River Open Model License**: unrestricted commercial use, research, fine-tuning, RL, distillation, and redistribution for organizations of any size, requiring only that **any distributed derivative or downstream model clearly carry “River” in its name**.

A strong base model is only the starting point. On the **River API**, engineering teams can specialize open-weight models on their own codebases, schemas, tools, and domain rewards directly from Python using **SFT**, **asynchronous RL (`AsyncTrainer`)**, **on-policy distillation**, and [custom loss functions](https://river.ai/custom-losses):

```python
import os
import river_client as river
from river_client import rl
from river_client.renderers import get_renderer

BASE_MODEL = "riverai-org/river-1-base"
renderer = get_renderer(BASE_MODEL)

client = river.Client(api_key=os.environ["RIVER_API_KEY"])
with client.session(experiment="domain-specialist") as session:
    model = session.create_model(
        base_model=BASE_MODEL,
        tokenizer=renderer.tokenizer,
        lora=river.LoraConfig(rank=32, seed=0),
    )
    # DomainEnv subclasses rl.Env with your tools, sandboxes, and reward()
    engine = rl.RolloutEngine(
        model,
        env=DomainEnv,
        renderer=renderer,
        budget=rl.Budget(max_turns=8, max_generated_tokens=16384, max_context_tokens=65536),
        schedule=rl.Schedule(concurrency=64),
    )
    trainer = rl.AsyncTrainer(
        engine=engine,
        optimizer=rl.Adam(lr=1e-5),
        advantage=rl.GroupCentered(),
        completion=rl.GroupCompletion(mode="wait"),
        normalize="token",
        loss="cispo",
        groups_per_step=16,
        group_size=8,
        max_staleness=4,
    )
    rl.run(trainer, task_rows, steps=200)
    checkpoint = model.save_weights("specialist-v1", mode="inference")

deployment = client.create_deployment(
    checkpoint=checkpoint.path,
    unified_replicas=1,
    idempotency_key="specialist-v1",
    wait=True,
)
```

Whether you run on **River Cloud** (usage-based per-token training and dedicated OpenAI-compatible deployments, with full freedom to export and download your trained weights) or on **River Cluster** (the same API, workflows, and River Console deployed inside your own GPU cluster so weights and data never leave your environment), you keep sovereign ownership of every model you build.

Finally, we want to thank the open [Marin project](https://marin.community/)[^7] for their transparent pretraining write-ups and open research community. By releasing River-1-Base and sharing our scaling, optimization, and GB300 systems work, we hope to contribute to an open and collaborative AI ecosystem.

### Build Your Custom LLM with River AI

Want to post-train River-1-Base or another open-weight model on your proprietary codebase, enterprise workflows, or RL environments? Our research and engineering team partners directly with companies to design custom SFT, distillation, and RL recipes on the River API.

## References

[^1]: DeepSeek-AI. [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437) (Multi-Head Latent Attention and auxiliary-loss-free load balancing).

[^2]: Defa Zhu et al. [Hyper-Connections](https://arxiv.org/abs/2409.19606), extended with Doubly-Stochastic Birkhoff / Sinkhorn-Knopp projection (DS-mHC).

[^3]: Xin Cheng et al. (DeepSeek-AI). [Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models](https://arxiv.org/abs/2601.07372) (Engram). 2026.

[^4]: Keller Jordan et al. [Muon: An optimizer for hidden layers in neural networks](https://kellerjordan.github.io/posts/muon/), extended with constant-radius Frobenius Hyperball projection (MuonH / AdamH).

[^5]: Greg Yang, Edward J. Hu, Igor Babuschkin, et al. [Tensor Programs V: Tuning Large Neural Networks via Zero-Shot Hyperparameter Transfer](https://arxiv.org/abs/2203.03466) (μP). 2022.

[^6]: Noah Amsel et al. [The Polar Express: Optimal Matrix Sign Methods and Their Application to the Muon Algorithm](https://arxiv.org/abs/2505.16932). 2025.

[^7]: The Marin Project (Open Athena, Stanford CRFM, and contributors). [Marin: An Open Lab for Building Foundation Models](https://marin.community/) ([marin-community/marin](https://github.com/marin-community/marin), Apache-2.0).

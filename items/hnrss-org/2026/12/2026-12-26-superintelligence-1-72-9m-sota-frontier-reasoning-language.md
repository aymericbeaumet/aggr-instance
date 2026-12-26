---
title: 'Superintelligence 1: 72.9M SOTA frontier reasoning language model'
link: https://github.com/CyberTofue/Superintelligence-1
source: hnrss-org
published: 2026-12-26T15:29:30Z
updated: 2026-12-26T15:29:30Z
first_seen: 2026-12-26T20:03:25.409888038Z
authors:
- Bluestein
content: extracted
html: 2026-12-26-superintelligence-1-72-9m-sota-frontier-reasoning-language.html
remote_preview:
  url: https://opengraph.githubassets.com/d3496cb62befb951fca15677a28bb4ae754d32b9926e20bbd524446f115107f2/CyberTofue/Superintelligence-1
  alt: 'Superintelligence 1: 72.9M SOTA frontier reasoning language model - CyberTofue/Superintelligence-1'
---

![Superintelligence](https://github.com/CyberTofue/Superintelligence-1/raw/master/assets/logo.svg?v=3)

72.9M SOTA frontier reasoning language model.

[![Python](https://camo.githubusercontent.com/39b9400279475651ea14ab4b7aa58d6cea989f98dacd1da89900516519911773/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f707974686f6e2d332e31302532422d333737366162)](https://camo.githubusercontent.com/39b9400279475651ea14ab4b7aa58d6cea989f98dacd1da89900516519911773/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f707974686f6e2d332e31302532422d333737366162) [![PyTorch](https://camo.githubusercontent.com/ed0c7f631d47e6f8a97006ee31bc1cebd7dc4aa667b593c008659b377e4a8924/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f7079746f7263682d322e342532422d656534633263)](https://camo.githubusercontent.com/ed0c7f631d47e6f8a97006ee31bc1cebd7dc4aa667b593c008659b377e4a8924/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f7079746f7263682d322e342532422d656534633263) [![Params](https://camo.githubusercontent.com/83c6db7170905d958b1f5f30a13802003dd93bc8a151d761287859d5bffbd7c9/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f706172616d732d37322e394d2d643937373036)](https://camo.githubusercontent.com/83c6db7170905d958b1f5f30a13802003dd93bc8a151d761287859d5bffbd7c9/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f706172616d732d37322e394d2d643937373036) [![Context](https://camo.githubusercontent.com/dfcc6c080f77020e286659f7f78f04575138cd82c2af7e8c8b045706d174e7a4/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f636f6e746578742d324b2d303238346337)](https://camo.githubusercontent.com/dfcc6c080f77020e286659f7f78f04575138cd82c2af7e8c8b045706d174e7a4/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f636f6e746578742d324b2d303238346337) [![License](https://camo.githubusercontent.com/3c8fc2091195d43590faecce127c121e9a8e8fecb538ba6938ed5802c53e065f/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d4170616368652d2d322e302d363561333064)](https://camo.githubusercontent.com/3c8fc2091195d43590faecce127c121e9a8e8fecb538ba6938ed5802c53e065f/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d4170616368652d2d322e302d363561333064) [![Hugging Face](https://camo.githubusercontent.com/8f57611136ac8e9bf74100b0a529a159a730e682c161548e5ad578aa73d502fe/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f48756767696e67253230466163652d576569676874732d4646443231453f6c6f676f3d68756767696e6766616365266c6f676f436f6c6f723d303030)](https://huggingface.co/plasmova/Superintelligence-1)

Superintelligence 1 is a **72.9M-parameter** frontier reasoning language model trained on just **20B tokens**. It sets the SOTA sub-100M reasoning frontier, outperforming billion-parameter models up to **2,400x larger** (including `GPT-3 175B`, `LaMDA 137B`, `LLaMA-1 13B`, `Llama-2 13B`, `Gemma 1 2B`, `BLOOM 1.7B`, and `Pythia 1B`) across math and science reasoning while using **100x to 300x fewer training tokens** than modern small models.

## Benchmarks

Superintelligence 1 (`v1.1.0`, 72.9M params, 20B tokens) beats every major open model under 400M on GSM8K math reasoning alongside `Gemma 1 2B`, `TinyLlama 1.1B`, `Qwen1.5 0.5B`, `Falcon 7B`, `Llama-2 7B`, `LLaMA-1 13B`, `LaMDA 137B`, and `GPT-3 175B`, while also beating `Llama-2 13B` on single-try competition math (`MATH-500`) and `BLOOM 1.7B` / `Pythia 1B` on `ARC-Challenge`. Single-answer scores are shown below; 8-try voting reaches **23.58%** on GSM8K and **7.20%** on MATH-500 (`19.00%` pass@8).

![Math Reasoning GSM8K Benchmark](https://github.com/CyberTofue/Superintelligence-1/raw/master/assets/bench-gsm8k.png?v=3)

![Hard Science and Competition Math Benchmarks](https://github.com/CyberTofue/Superintelligence-1/raw/master/assets/bench-science.png?v=3)

![General Knowledge and Commonsense Benchmarks](https://github.com/CyberTofue/Superintelligence-1/raw/master/assets/bench-general.png?v=3)

| Benchmark         | Superintelligence 1 (72.9M)               | Notable Larger & Peer Models Beaten                                                                                                                                                                                                                                                                                                                                                        |
| ----------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **GSM8K**         | **18.95%** *(23.58% with 8-try voting)*   | `LLaMA-1 13B` (17.8%, 178x), `Gemma 1 2B` (17.7%, 27x), `MobileLLM-R1 140M` (16.3%, 210x data), `GPT-3 175B` (15.6%, 2,400x), `Llama-2 7B` (14.6%, 96x), `LaMDA 137B` (14.3%, 1,879x), `Qwen1.5 0.5B` (12.2%, 7x), `LLaMA-1 7B` (11.0%), `SmolLM2 360M` (7.4%, 200x data), `Falcon 7B` (6.8%), `TinyLlama 1.1B` (1.4%, 150x data), `Gemma 3 270M` (1.4%, 300x data), `SmolLM2 135M` (1.4%) |
| **MATH-500**      | **4.00%** *(7.20% maj@8 · 19.00% pass@8)* | Single-try beats `Llama-2 13B` (3.9%, 178x), `LLaMA-1 13B` (3.9%), `LLaMA-1 7B` (2.9%), `Llama-2 7B` (2.5%), `PaLM 8B` (1.5%); 8-try voting also beats `GPT-3 175B` (5.2%) & `MobileLLM-R1 140M Base` (4.6%)                                                                                                                                                                               |
| **ARC-Challenge** | **27.30%**                                | `BLOOM 1.7B` (26.9%, 23x), `Pythia 1B` (26.5%, 14x), `BLOOM 1.1B` (25.7%, 15x), `Pythia 410M` (24.3%), `BLOOM 560M` (24.1%), `OPT-350M` (23.9%), `Pythia 160M` (23.3%), `OPT-125M` (22.8%), `GPT-2 124M` (22.7%), `Pythia 70M` (22.1%)                                                                                                                                                     |
| **SciQ**          | **79.40%**                                | `OPT-125M` (75.1%), `OPT-350M` (74.8%, 4.8x), `Pythia 160M` (74.1%), `Pythia 70M` (60.1%), `GPT-Neo 125M` (55.0%)                                                                                                                                                                                                                                                                          |
| **ARC-Easy**      | **47.52%**                                | `OPT-350M` (44.0%, 4.8x), `GPT-2 124M` (43.8%), `Pythia 160M` (43.5%), `OPT-125M` (43.5%), `GPT-Neo 125M` (38.5%), `Pythia 70M` (37.4%)                                                                                                                                                                                                                                                    |
| **WinoGrande**    | **50.91%**                                | `BLOOM 560M` (50.4%, 7.7x), `OPT-125M` (50.3%), `GPT-Neo 125M` (49.1%), `GPT-2 124M` (48.5%)                                                                                                                                                                                                                                                                                               |
| **HellaSwag**     | **31.79%**                                | `OPT-125M` (31.3%), `GPT-2 124M` (31.1%), `Pythia 160M` (30.2%), `Pythia 70M` (27.3%)                                                                                                                                                                                                                                                                                                      |
| **PIQA**          | **58.71%**                                | `Pythia 70M` (53.2%)                                                                                                                                                                                                                                                                                                                                                                       |

### Reproduce Benchmarks

```shell
pip install lm-eval accelerate
lm_eval --model hf \
  --model_args pretrained=plasmova/Superintelligence-1,trust_remote_code=True,dtype=bfloat16 \
  --tasks arc_easy,arc_challenge,hellaswag,piqa,winogrande,sciq \
  --batch_size 64
```

## Architecture

- 72.9M parameter deep-and-thin decoder-only transformer (20 layers, d\_model 512, 8Q/2KV GQA, 2048 context)
- Block Attention Residuals (Block AttnRes across 5 depth blocks) replacing fixed residual addition with learned depth-wise softmax attention
- Sandwich RMSNorm (pre- and post-sublayer), SwiGLU (d\_ff 1408), and tied embeddings
- Dual-base shared RoPE (theta 10k local / 100k global)
- Grouped-query attention with QK normalization, Value Residual connections, and head-specific Gated Attention
- Hybrid sliding-window (1024) and global attention (every 4th layer, including final layer) with fused intra-document FlexAttention masking
- Native KV-cache support for fast generation and RL rollouts
- Final logit soft-capping (30.0)
- NorMuon (neuron-wise normalized) with Polar Switch (PS2-55) orthogonalization and Cautious Weight Decay + fused AdamW, `1-sqrt` WSD schedule, and native multi-GPU DDP (`torchrun`) support

## Training Pipeline

1. **Pretraining**: 20B tokens across a 70/30 two-phase curriculum of general, educational, raw code, math, and reasoning data with local `data/` caching, intra-document attention and boundary loss masking, background prefetching, DDP scaling, and instant resume.
2. **Supervised Fine-Tuning**: concise-CoT and multi-turn chat distillation (OpenMathInstruct-2, MetaMathQA, GSM8K, Hendrycks MATH, SciQ, OpenCodeReasoning, AI2 ARC, plus Llama-Nemotron Chat and SmolTalk2) supporting native `<think>...</think>` reasoning effort levels (`none`, `low`, `medium`, `high`) with length-sorted microbatching, zero weight decay, per-turn assistant loss masking, held-out validation checkpointing, and live greedy benchmark evals.
3. **Reasoning RL**: budget-aware SAPO (Soft Adaptive Policy Optimization) + Dr. GRPO + DAPO (smooth asymmetric temperature-gated trust regions, per-sequence normalized loss, strict accuracy-only dynamic sampling, parallel multi-prompt KV-cached rollouts, effort-budget rewards, held-out GSM8K/MATH/ARC + WikiText-103 eval).
4. **v1.1.0 Multi-Turn Polish + Round 2 RL**: KL-anchored multi-turn chat and reasoning polish (`polish.py`) followed by a second round of verifiable math + science RL (`grpo_r2.py`), fixing multi-turn attention/stopping behavior and lifting GSM8K (`+1.44%` pass@1 / `+1.59%` maj@8), MATH-500 (`+1.00%` maj@8 / `+2.00%` maj@4 / `+1.20%` pass@8), WinoGrande (`+1.50%`), ARC-Challenge (`+0.68%`), ARC-Easy (`+0.17%`), HellaSwag (`+0.16%`), and WikiText-103 loss.

## Reasoning Effort Levels

Control reasoning depth at inference time via the system prompt:

- `Reasoning effort: none` (direct final answer with empty `<think></think>`)
- `Reasoning effort: low` (concise reasoning)
- `Reasoning effort: medium` (balanced step-by-step reasoning)
- `Reasoning effort: high` (extended multi-step reasoning)

## Project Structure

| File             | Purpose                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------ |
| `main.py`        | Entry point, DDP setup, and automatic stage orchestration                                  |
| `config.py`      | Model, optimizer, effort-budget, and training configuration                                |
| `tokenizer.py`   | Phi-3 tokenizer loader with local `data/` caching                                          |
| `data.py`        | Streaming data mixture, local caching, prefetching, and validation loader                  |
| `model.py`       | Transformer architecture with Block AttnRes, FlexAttention, and KV cache                   |
| `train.py`       | Single-GPU / DDP pretraining, NorMuon Polar Switch + CWD, `1-sqrt` WSD, eval, and sampling |
| `sft.py`         | Effort-bucketed concise CoT and multi-turn chat SFT with length-sorted batching            |
| `grpo.py`        | Budget-aware SAPO + Dr. GRPO + DAPO reasoning post-training                                |
| `polish.py`      | KL-anchored multi-turn chat and reasoning polish (`v1.1.0`)                                |
| `grpo_r2.py`     | Round 2 verifiable math and science SAPO/GRPO RL (`v1.1.0`)                                |
| `checkpoints.py` | Checkpoint saving, loading, and stage tracking                                             |
| `export.py`      | Hugging Face export                                                                        |

## Quickstart

Clone the repository:

```shell
git clone https://github.com/CyberTofue/Superintelligence-1.git
cd Superintelligence-1
```

Install dependencies (use a CUDA-enabled PyTorch build for GPU training):

```shell
python -m pip install torch datasets transformers safetensors
```

Optional: set `HF_TOKEN` for higher Hugging Face Hub rate limits and faster dataset downloads.

Run on a single GPU:

```shell
python main.py
```

Run multi-GPU pretraining with DDP:

```shell
torchrun --nproc_per_node=8 main.py
```

All downloaded datasets, stream caches, manifests, and tokenizer files are stored under `data/` and reused across runs.

## Serving

### vLLM

Install the official Superintelligence vLLM plugin (supports Superintelligence 1 through 4):

```shell
pip install git+https://github.com/CyberTofue/superintelligence-vllm.git
vllm serve plasmova/Superintelligence-1 --trust-remote-code --dtype bfloat16
```

### llama.cpp and Ollama

Pre-quantized GGUF weights (`F16`, `Q8_0`, `Q4_K_M`) are available at [plasmova/Superintelligence-1-GGUF](https://huggingface.co/plasmova/Superintelligence-1-GGUF). Native GGUF conversion and C++ inference are supported on the [`superintelligence`](https://github.com/CyberTofue/llama.cpp/tree/superintelligence) branch of `llama.cpp`:

```shell
git clone -b superintelligence https://github.com/CyberTofue/llama.cpp.git
cd llama.cpp
cmake -B build && cmake --build build --config Release -j
python convert_hf_to_gguf.py plasmova/Superintelligence-1 --remote --outfile superintelligence-1-f16.gguf --outtype f16
./build/bin/llama-quantize superintelligence-1-f16.gguf superintelligence-1-q4_k_m.gguf Q4_K_M
./build/bin/llama-cli -m superintelligence-1-q4_k_m.gguf -sys "Reasoning effort: medium"
```

## Export

```shell
python export.py
```

Exports the latest completed checkpoint in Hugging Face format, ready for inference and `trust_remote_code` loading.

## Configuration

All tuning parameters live in `config.py`. Paths are relative for portability across machines.

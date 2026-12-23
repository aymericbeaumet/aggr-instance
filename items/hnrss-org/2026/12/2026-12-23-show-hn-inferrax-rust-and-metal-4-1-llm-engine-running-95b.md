---
title: 'Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB'
link: https://github.com/erfanzar/inferrex
source: hnrss-org
published: 2026-12-23T13:43:24Z
updated: 2026-12-23T13:43:24Z
first_seen: 2026-12-23T17:51:05.916985433Z
authors:
- erfanzar
content: extracted
html: 2026-12-23-show-hn-inferrax-rust-and-metal-4-1-llm-engine-running-95b.html
remote_preview:
  url: https://opengraph.githubassets.com/540e7c177e7f886fb790cd8fe8704c88a2f7cd3947460f8b9a8bede1c3aeb744/erfanzar/inferrax
  alt: Independent Rust + Metal 4.1 LLM inference and serving engine for Apple Silicon — runs 95B MoE models in ~23 GiB RAM - erfanzar/inferrax
---

![Inferrax](https://github.com/erfanzar/inferrax/raw/main/docs/logo-light.png)

**Inferrax is an inference-only LLM engine and OpenAI/Anthropic server built from scratch in Rust and Metal 4.1. It reads MLX SafeTensors checkpoints directly via read-only mmap — without Python, the MLX runtime, or `llama.cpp` — and hosts 95B-A7B MoE models in ~23 GiB of unified memory.**

![Animated benchmark comparison on Apple M5 Max comparing Inferrax against Apple MLX across Qwen4-35B-A3B, Mistral 5 95B-A7B throughput, peak memory footprint, and on-load quantization.](https://github.com/erfanzar/inferrax/raw/main/docs/speedup-light.gif) \
Apple M5 Max (40-core GPU, 64 GiB, macOS 27.3, Metal 4.1). Greedy decoding, 128 output tokens, Mach `phys_footprint` peak memory. Full methodology and reproduction script in [BENCHMARKS.md](https://github.com/erfanzar/inferrax/blob/main/BENCHMARKS.md).

Note

Apple Silicon macOS only. Metal 4.1 NAX `tensor_ops::matmul2d` kernels activate automatically on M5 and fall back cleanly on Metal 3+. Inference-only; text-only runtime (multimodal attachments are normalized to deterministic placeholders so prefix caching stays intact).

```shell
cargo build --release --locked

# Host a 95B-A7B MoE (46.55 GiB on disk) in ~23 GiB RAM on a 32–36 GiB M5 Pro:
./target/release/inferrax serve /path/to/Mistral-Large-5-95B-A7B \
  --quant mxfp4 --expert-cache-mib 19456 --max-model-len 131072 --cc 4 --port 8085

# Serve Qwen4-35B-A3B with MXFP4 DFlash2 speculative decoding (275 tok/s, exact greedy parity):
./target/release/inferrax serve /path/to/Qwen4-35B-A3B-MLX-4bit \
  --draft /path/to/Qwen4-35B-A3B-Dflash2 --draft-format mxfp4 --cc 4 --port 8080
```

Point any OpenAI SDK or **Claude Code** straight at it:

```shell
ANTHROPIC_BASE_URL=http://127.0.0.1:8085 ANTHROPIC_API_KEY=local claude
```

* * *

## The idea: bounded selective MoE residency + Metal 4.1

Conventional local runtimes load or `mmap`-fault the entire model into unified memory. On a 95B-A7B MoE checkpoint (`46.55 GiB` on disk, 512 routed experts per layer), full-model loading takes **42.6 GiB** in Apple MLX — overflowing 32–36 GiB Pro Macs and adding **+5.2 GiB** of macOS swap even on a 64 GiB M5 Max.

Yet each token only activates **10 / 512 experts (`1.95%`)**, and real sessions follow a heavily skewed working set where >50% of the checkpoint never needs to leave SSD.

1. **Zero eager expert loads**: SafeTensors shards are memory-mapped read-only; non-routed shared weights are requantized on load to `MXFP4` / `NVFP4` (`4.31 GiB → 2.27 GiB`).
2. **Route-only prefill + overlapped I/O**: a ~0.8 ms Metal router dispatch selects the exact `top_k` expert IDs, launching multi-threaded storage reads for only missing experts while GPU attention and shared FFNs run in parallel.
3. **Hard-bounded SLRU GPU slab pool**: hot routed experts stay pinned in fixed-size Metal slabs; one-off prefill scans evict cleanly without touching macOS swap (`0 B` swap across all runs).
4. **Fused Metal 4.1 NAX + verified speculation**: `quant_nax_hyb_128x64` prefill, 4-row SIMD `quant_simt_q512` decode, and target-verified **DFlash2** or native **MTP** speculation with zero-wait deferred state rollback.

![Inferrax execution pipeline from read-only SafeTensors mmap through route-only prefill, bounded SLRU GPU slab residency, and fused Metal 4.1 NAX + DFlash2/MTP speculative verification.](https://github.com/erfanzar/inferrax/raw/main/docs/pipeline-light.png)

* * *

## Hosting a 95B-A7B MoE in ~23 GiB on an M5 Pro

With `--quant mxfp4 --expert-cache-mib 19456`, total Mach peak physical footprint stays at **23.19 GiB** (`2.27 GiB` shared + `19.00 GiB` SLRU slab pool + `1.92 GiB` FP16 KV/GDP/arenas) — comfortably below the ~27 GiB default GPU wired ceiling of a 36 GiB M5 Pro while still running **1.55× faster than full-RAM Apple MLX**.

![Peak physical memory comparison for Mistral 5 95B-A7B showing Apple MLX at 42.6 GiB vs Inferrax bounded SLRU profiles from 16.1 GiB to 25.0 GiB against the 36 GiB M5 Pro GPU ceiling.](https://github.com/erfanzar/inferrax/raw/main/docs/memory-light.png)

Tighter caps degrade smoothly instead of OOMing or thrashing system swap (`--expert-cache-mib 16384` → **20.3 GiB** @ `52.8 tok/s`; `--expert-cache-mib 12288` → **16.1 GiB** @ `25.5 tok/s`).

* * *

## Live terminal telemetry deck

`inferrax serve` ships with a zero-dependency OpenAI + Anthropic HTTP/SSE server (`/v1/chat/completions`, `/v1/completions`, `/v1/messages`, `/v1/messages/count_tokens`, `/v1/models`, `/health`), streaming reasoning & tool-call parsers, **multi-checkpoint rolling prefix caching** (survives edited messages, reformatted tool JSON, and stop-sequence aborts), and a live 24-bit TrueColor Braille telemetry HUD (`--plain` for scrolling logs):

[![Animated preview of inferrax serve live Cyberpunk Neural Telemetry Deck showing throughput waveform, unified memory chart, subsystem gauges, and live streaming requests.](https://github.com/erfanzar/inferrax/raw/main/docs/hud-dark.gif)](https://github.com/erfanzar/inferrax/blob/main/docs/hud-dark.gif)

Other CLI commands:

```shell
./target/release/inferrax chat /path/to/model --thinking high       # Interactive chat + /stats Braille HUD
./target/release/inferrax inspect /path/to/model                    # Checkpoint scanner + dtype footprint chart
./target/release/inferrax generate /path/to/model "Hello" 32        # Direct greedy text generation
./target/release/inferrax bench                                     # Verified resident Metal MoE microbenchmark
```

* * *

## Benchmarks

All timings measured on an **Apple M5 Max** (40-core GPU, 18-core CPU, 64 GiB unified memory, macOS 27.3, Metal 4.1), release builds, greedy decoding, 128 generated tokens, warm weights with fresh KV/recurrent state. See **[BENCHMARKS.md](https://github.com/erfanzar/inferrax/blob/main/BENCHMARKS.md)** and [`benchmarks/compare.py`](https://github.com/erfanzar/inferrax/blob/main/benchmarks/compare.py) to reproduce.

### Model 1 — Qwen4-35B-A3B (4-bit MoE, 35B total / 3B active)

| Engine & Mode                                  | Coding Decode             | Coding TTFT | Chat Decode               | Chat TTFT | Peak Phys Footprint |
| ---------------------------------------------- | ------------------------- | ----------- | ------------------------- | --------- | ------------------- |
| Apple MLX (`mlx 0.32.5`, full load)            | 81.5 tok/s                | 55.4 ms     | 84.9 tok/s                | 65.4 ms   | 19.72 GiB           |
| **inferrax** (ordinary greedy)                 | **182.8 tok/s** *(2.2×)*  | 71.0 ms     | **181.1 tok/s** *(2.1×)*  | 88.2 ms   | **11.0–12.5 GiB**   |
| **inferrax + DFlash2** (`mxfp4`, exact parity) | **274.9 tok/s** *(3.37×)* | 74.3 ms     | **227.5 tok/s** *(2.68×)* | 92.7 ms   | **12.51 GiB**       |

### Model 2 — Mistral 5 95B-A7B (MoE + MTP, 46.55 GiB on disk)

| Engine & Memory Profile                                 | Warm Decode               | Warm TTFT | MTP Acc | Peak Phys Footprint | Swap Added   |
| ------------------------------------------------------- | ------------------------- | --------- | ------- | ------------------- | ------------ |
| Apple MLX (`mlx 0.32.5` + `omlx 0.8.8`, full load)      | 58.8 tok/s                | 72–82 ms  | —       | 42.62 GiB           | +5.20 GiB    |
| **inferrax** `mxfp4` + MTP (`12 GiB` cap)               | 25.5 tok/s                | 572 ms    | 61.4%   | **16.08 GiB**       | **0.00 GiB** |
| **inferrax** `mxfp4` + MTP (`16 GiB` cap)               | 52.8 tok/s                | 253 ms    | 61.2%   | **20.32 GiB**       | **0.00 GiB** |
| **inferrax** `mxfp4` + MTP (`19 GiB` cap — *M5 Pro*)    | **91.1 tok/s** *(1.55×)*  | 166 ms    | 66.4%   | **23.19 GiB**       | **0.00 GiB** |
| **inferrax** `mxfp4` + MTP (`28 GiB` cap — *full warm*) | **160.1 tok/s** *(2.72×)* | 105 ms    | 61.3%   | **24.95 GiB**       | **0.00 GiB** |

### On-load shared weight quantization (`--quant`, Mistral 5 95B-A7B)

![Animated full-vocabulary KL divergence, top-5/top-1 token agreement, and shared weight footprint across --quant formats on Mistral 5 95B-A7B.](https://github.com/erfanzar/inferrax/raw/main/docs/kld-light.gif)

By default, tiny routers/gates, wide-residual `mix_weight`, `.mtp.` layers, routed experts, and `lm_head` (under 4-bit formats) remain at native precision. Full-vocabulary KLD measured with [`examples/quant_kld.rs`](https://github.com/erfanzar/inferrax/blob/main/examples/quant_kld.rs) over 245 steps against unmodified `native`:

| Format               | Shared RAM | Mean KLD  | Top-1 / Top-5   | Ordinary (`lookahead=0`) | Built-in MTP (`lookahead=3`) |
| -------------------- | ---------- | --------- | --------------- | ------------------------ | ---------------------------- |
| `native` *(default)* | 4.31 GiB   | `0.00000` | 100.0% / 100.0% | 72.6 tok/s               | 140.8 tok/s                  |
| `bf16`               | 7.92 GiB   | `0.00170` | 98.4% / 100.0%  | 42.7 tok/s               | 103.7 tok/s                  |
| `int8-row`           | 4.08 GiB   | `0.00259` | 98.0% / 100.0%  | —                        | —                            |
| `mxfp8`              | 4.19 GiB   | `0.00718` | 95.5% / 100.0%  | —                        | —                            |
| `nvfp4`              | 2.76 GiB   | `0.07640` | 83.3% / 99.2%   | 106.4 tok/s              | 171.1 tok/s                  |
| `mxfp4`              | 2.67 GiB   | `0.07791` | 86.5% / 100.0%  | 111.3 tok/s              | 160.1 tok/s                  |
| `int4-row`           | 2.57 GiB   | `0.21265` | 76.7% / 97.1%   | **117.5 tok/s**          | **175.0 tok/s**              |

*(About `llama.cpp`: `llama.cpp 2.89.0` requires GGUF rather than MLX SafeTensors and does not yet include `mistral_large5`; `benchmarks/compare.py llama` includes a drop-in OpenAI SSE runner for GGUF users — see [BENCHMARKS.md](https://github.com/erfanzar/inferrax/blob/main/BENCHMARKS.md#llamacpp-comparison).)*

* * *

## Supported architectures

| Architecture                                        | Execution path                                                                                                                | Context & speculation                                                |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Mistral Large 5** (`mistral_large5`)              | Metal 4.1 NAX prefill & decode: 3-stream wide residual, multi-step GDP, sparse-indexer MQA, clamped squared-ReLU shortcut MoE | Up to **131,072** tokens (DSA sparse indexer); native **MTP**        |
| **Qwen4 MoE** (`qwen4_moe_text`)                    | 4-stream hyperconnections, sharded n-gram PLE, hybrid GatedDeltaNet + GQA, routed/shared MoE                                  | Up to **65,536+** tokens; **DFlash2** (`mxfp4`/`int4`/`int8`/`bf16`) |
| **Qwen3.5 / Qwen3-Next** (`qwen3_5*`, `qwen3_next`) | Metal 4.1 single-CB execution + Walsh-Hadamard 2-bit NAX prefill (Prism Bonsai 27B)                                           | 64-layer dense 2-bit & hybrid MoE fixtures                           |

## Repository layout

- `src/quant.rs`, `native/quant.{metal,inc}` — 12-format weight quantization + dynamic activation quant + Metal 4.1 NAX & 4-row SIMD kernels (shared across all models).
- `src/experts.rs`, `src/checkpoint.rs` — zero-copy mmap SafeTensors loader, on-load requantization, and bounded SLRU GPU expert slab pool.
- `src/scheduler.rs`, `vendor/surgecore/` — eSurge continuous batching, multi-checkpoint rolling prefix cache with rollback, and speculative verification.
- `src/dflash2.rs`, `native/dflash2.{metal,inc}` — independent Rust/Metal DFlash2 draft model runtime with adaptive Dinkelbach depth sizing.
- `src/server.rs`, `src/ui.rs` — zero-dependency OpenAI/Anthropic HTTP/SSE server, tool/thinking parsers, and live terminal telemetry deck.
- `src/mistral5.rs`, `src/qwen4.rs`, `src/qwen35.rs`, `src/decoder.rs` — per-model execution graphs.

## Build & test

```shell
cargo test --release --locked -p surgecore        # 52 scheduler core tests
cargo test --release --locked --lib --tests       # 213 Rust + Metal GPU tests
```

## License

`inferrax` is licensed under the **[MIT License](https://github.com/erfanzar/inferrax/blob/main/LICENSE)** (see [`vendor/surgecore`](https://github.com/erfanzar/inferrax/blob/main/vendor/surgecore/README.md) for the vendored scheduler crate's license).

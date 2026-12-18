---
title: 'Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)'
link: https://github.com/V3sr/chonk.cpp
source: hnrss-org
published: 2026-12-18T19:57:18Z
updated: 2026-12-18T19:57:18Z
first_seen: 2026-12-18T23:33:20.993076668Z
authors:
- V3sr
content: extracted
html: 2026-12-18-show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b.html
remote_preview:
  url: https://opengraph.githubassets.com/31f2974c456a37d5c5c0cb53a96703c245d5e49d24ed6f60a86cb821eba85a73/V3sr/chonk.cpp
  alt: 'Mistral 5 Nano (95B) at 107.9 tok/s on one RTX 3090 (24 GB): CUDA MoE hot-expert cache, async PCIe prefetch, compact GDP3, and MTP-2 rollback for llama.cpp - V3sr/chonk.cpp'
---

**Mistral 5 Nano (95B) on one RTX 3090.** With Q8\_0 and MTP-2 on, v1.1 processed prompts **3.6x to 4.2x faster** than v1 across 4K, 16K and 32K. At 32K, decode went from 67.63 to 79.33 tok/s (+17.3%).

With Q6\_K, I got **1,605 tok/s** on 4K of mixed prose, or **2.55 s** of prefill. The demo below shows v1.

[Run on Windows](https://github.com/V3sr/chonk.cpp#windows-quickstart) | [See the benchmarks](https://github.com/V3sr/chonk.cpp#benchmarks) | [Check output quality](https://github.com/V3sr/chonk.cpp#output-checks) | [Try Colab G4](https://github.com/V3sr/chonk.cpp#colab-g4)

| [Watch the terminal demo](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/viral_kit/nemochonk_3090_108tps_demo.mp4)                                                                                                                      | [Compare workloads](https://github.com/V3sr/chonk.cpp#benchmarks)                                                                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Stacked terminal demo on one RTX 3090](https://github.com/V3sr/chonk.cpp/raw/main/release_bundle/viral_kit/nemochonk_3090_108tps_demo.gif)](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/viral_kit/nemochonk_3090_108tps_demo.gif) | [![Decode speeds by workload](https://github.com/V3sr/chonk.cpp/raw/main/release_bundle/viral_kit/card1_hero_speed.png)](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/viral_kit/card1_hero_speed.png) |

## Windows quickstart

Rebuild [llama.cpp with the v1.1 patch](https://github.com/V3sr/chonk.cpp#patches). Put the [Q8\_0-MXFP4 target and MTP-2 draft](https://huggingface.co/V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF) under `q8_trunk_mxfp4` and `mtp_quant` in your weights directory.

```powershell
$launcher = '.\release_bundle\run_nemochonk_3090_108tps.ps1'
& $launcher -BinDir '.\bin' -ModelRoot 'E:\models\nemochonk-nano'
```

The [launcher](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/run_nemochonk_3090_108tps.ps1) defaults to Q8\_0-MXFP4 at 16K on `127.0.0.1:8080`. For the optional Q6\_K-MXFP4 speed tier, put its GGUF in `q6k_trunk_mxfp4` and add `-Q6K`. It edged out Q8\_0 at 16K decode but trailed at 32K.

### Colab G4

[![Open in Colab](https://camo.githubusercontent.com/bc9ece8f645afd1edbf69b3006353a59d93a267f24f566f7acf1460df39061bb/68747470733a2f2f636f6c61622e72657365617263682e676f6f676c652e636f6d2f6173736574732f636f6c61622d62616467652e737667)](https://colab.research.google.com/github/V3sr/chonk.cpp/blob/main/release_bundle/colab_g4_nemochonk_nano.ipynb) [G4 setup guide](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/COLAB_G4_GUIDE.md) | [Notebook](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/colab_g4_nemochonk_nano.ipynb)

The notebook targets a 96 GB RTX PRO 6000 Blackwell. The benchmarks below ran on the 3090.

## Benchmarks

I used one RTX 3090, a Ryzen 9 9950X3D2, 64 GB DDR5 and Windows 11. The base was [llama.cpp #35028](https://github.com/ggml-org/llama.cpp/pull/35028) at `80ca635e13fe0baadbb82861e5937b0400ce7ba2`.

**v1.1 vs v1, Q8\_0-MXFP4, MTP-2 on.** The [matrix](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_v2_release_matrix_receipt.json) repeats code and prose in numbered `[Record NNNN]` blocks. In a separate [2C test](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_v2_round2_part2_receipt.json), Q6\_K read 4,096 tokens of mixed prose at **1,605.17 tok/s cold** and **1,591.32 warm**. The prompt cycles 12 paragraphs. Cold means the first prose pass on a running server. The 2.55 s measures prompt processing, a proxy for TTFT.

I took the median of three runs after the needle check, with 128 tokens out and prompt caching off.

| Capacity / input tokens | Prefill tok/s, v1 to v1.1 | Decode tok/s, v1 to v1.1 |
| ----------------------- | ------------------------- | ------------------------ |
| 4K / 3,806              | 424.42 to 1,532.78        | 90.17 to 91.29           |
| 16K / 16,128            | 392.06 to 1,638.45        | 72.42 to 79.39 (+9.6%)   |
| 32K / 32,512            | 412.51 to 1,625.37        | 67.63 to 79.33 (+17.3%)  |

I retried Q6\_K at 32K with a smaller expert cache to stay under the 22.0 GiB PDH cap. The first run stopped before timing.

### v1 benchmarks

**Short prompt.** Each run generated 256 tokens for the same Python task, merging overlapping intervals. The final configuration reached **3.32x cold** and **3.55x warm** against stock's cold result.

| Configuration                                                | Cold tok/s | Warm tok/s |
| ------------------------------------------------------------ | ---------- | ---------- |
| Stock static offload                                         | 28.00      | n/a        |
| Compact GDP3 and expert cache                                | 62.95      | n/a        |
| Add PCIe prefetch                                            | 69.64      | n/a        |
| Q4\_K\_M draft with MTP-2                                    | 68.70      | 71.94      |
| chonk.cpp with Q3Kout-Q2Kexp, MTP-2, rollback and GPU argmax | 93.09      | 99.41      |

**Other workloads.** The 4k test used a repeated passage. The code edit used a separate prompt and the concurrency test measured total throughput across requests.

| Workload                | Result       | What the rate counts                                  |
| ----------------------- | ------------ | ----------------------------------------------------- |
| 4,096 in, 128 out       | 107.92 tok/s | Median decode across three runs, excluding prefill    |
| Code edit               | 158.34 tok/s | Warm decode with `ngram-mod` and MTP-2                |
| 8 simultaneous requests | 209.08 tok/s | Total tokens divided by elapsed time, 128 per request |

[Stock and prefetch](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_abc_mtp_receipt.json) | [Q4\_K\_M runs](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_arm_d_maxperf_receipt.json) | [Final runs and other workloads](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_arm_e_100tps_finisher_receipt.json)

## Output checks

[WikiText-2](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_v2_dual_kld_receipt.json) mean KLD vs BF16-MXFP4 was **0.00211 for Q8\_0** and **0.00475 for Q6\_K** over 32 chunks of 512 tokens.

Token SHA-256 hashes matched bit for bit in [2C selective prefill](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_v2_round2_part2_receipt.json) (4/4) and [3A-4 target argmax](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_v2_round3_receipt.json) (4/4). The matrix lacks output hashes for 11/12 configurations. **12/12 50%-depth needle substring checks passed.** The one saved excerpt included extra text.

## How the model fits

The 49.72 GiB Q8\_0 model keeps 44.6 GiB of MXFP4 experts in pinned system RAM. Windows counts it as shared memory. The launcher sizes the GPU expert cache to fit available memory.

The router picks experts before the mixer finishes. A CUDA stream fetches missing weights over PCIe while the mixer and shared feed-forward network run. Prefetch raised decode from 62.95 to 69.64 tok/s at the same 85.24% cache hit rate in v1. When the model rejects draft tokens, chonk.cpp rolls back the recurrent state in place.

[![Expert prefetch and WikiText-2 results](https://github.com/V3sr/chonk.cpp/raw/main/release_bundle/viral_kit/card2_kld_and_arch.png)](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/viral_kit/card2_kld_and_arch.png)

### What slowed v1 down

- [CPU sharing](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_arm_d_maxperf_receipt.json) at 0.15 and 0.25 cost 8.7 and 9.2 warm tok/s against 0.00 without drafting. Moving Q4\_K\_M draft experts to the CPU cost 6.0 cold tok/s.
- The [32K draft head](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_arm_e_plus_strike_receipt.json) dropped acceptance from 69.48% to 58.55%. MXFP4 reuse cost 1.5 warm tok/s.
- The fastest decode setup read 4,096 input tokens at 576 tok/s. A [separate run without drafts](https://github.com/V3sr/chonk.cpp/blob/main/docs/receipts/rtx3090_arm_e_plus_strike_receipt.json) reached 1,618 tok/s with `-ub 8192`.

## Patches

Apply the [full v1.1 patch](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/chonk-v1.1.patch) once to a clean llama.cpp checkout at `80ca635e13fe0baadbb82861e5937b0400ce7ba2` with `git apply /path/to/chonk-v1.1.patch`, then rebuild with CUDA. It includes v1, selective expert streaming, CUDA graph caching and greedy target argmax. The lab receipts use the name v2.

The [upstream patches](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/UPSTREAM_PR_AUDIT.md) below are separate submissions. Skip them when building v1.1.

| Patch                                                                                                                                            | Change                                                                    | Status                             | Link                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| [llama.cpp 01](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/01_llamacpp_cuda_lightning_indexer_fp32_tile/PR_BODY.md) | Preserve key precision in the 4-head CUDA lightning indexer               | Open upstream                      | [#35101](https://github.com/ggml-org/llama.cpp/pull/35101)                                                                              |
| [llama.cpp 02](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/02_llamacpp_cuda_argmax_tiebreak_parity/PR_BODY.md)      | Fix CUDA ARGMAX lowest-index tie-breaking and leading-NaN parity          | Patch ready (upstream 1-at-a-time) | [patch](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/UPSTREAM_PR_AUDIT.md)                                   |
| [llama.cpp 03](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/03_llamacpp_cuda_moe_cache_fill_streaming/PR_BODY.md)    | Stream MoE cache fills with `__ldcs` and skip hit-only layers             | Patch ready (upstream 1-at-a-time) | [patch](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/UPSTREAM_PR_AUDIT.md)                                   |
| [llama.cpp 04](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/04_llamacpp_nemochonk_shortcut_moe_overlap/PR_BODY.md)   | Overlap NemoChonk shortcut MoE cache fills with mixer and shared FFN      | Patch ready (upstream 1-at-a-time) | [patch](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/UPSTREAM_PR_AUDIT.md)                                   |
| [llama.cpp 05](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/05_llamacpp_gdp3_native_op/PR_BODY.md)                   | Add rectangular `GATED_DELTA_PRODUCT` op and 24 MiB compact state         | Patch ready (upstream 1-at-a-time) | [patch](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/UPSTREAM_PR_AUDIT.md)                                   |
| [llama.cpp 06](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/06_llamacpp_gdp3_compact_rollback/PR_BODY.md)            | Add multi-slot snapshot retention for compact GDP3 rollback               | Stacked on 05                      | [patch](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/06_llamacpp_gdp3_compact_rollback/PR_BODY.md)           |
| [vLLM 07](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/07_vllm_sm120_sparse_mqa_and_residual_guard/PR_BODY.md)       | Enable SM12x Triton sparse MQA and guard SM100-only MNNVL residual fusion | Hold on vLLM #75326                | [patch](https://github.com/V3sr/chonk.cpp/blob/main/release_bundle/upstream_prs/07_vllm_sm120_sparse_mqa_and_residual_guard/PR_BODY.md) |

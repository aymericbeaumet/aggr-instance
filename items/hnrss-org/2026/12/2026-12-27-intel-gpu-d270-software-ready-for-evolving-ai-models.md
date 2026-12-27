---
title: 'Intel GPU D270: Software Ready for Evolving AI Models'
link: https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html
source: hnrss-org
published: 2026-12-27T04:46:00Z
updated: 2026-12-27T04:46:00Z
first_seen: 2026-12-27T16:55:22.668496887Z
authors:
- peter_d_sherman
content: extracted
html: 2026-12-27-intel-gpu-d270-software-ready-for-evolving-ai-models.html
remote_preview:
  url: https://www.intel.com/content/dam/www/central-libraries/us/en/images/2022-05/adobestock-318017950.jpeg
---

- Model: Qwen4-35B-A3B
- Hardware: Single Intel GPU D270
- Frameworks: SGLang and vLLM
- Precision: MXFP4
- Input sequence length: 8,192 tokens
- Output sequence length: 1,024 tokens
- Dataset: AIPerf neutral text
- Speculative decoding: MTP enabled

Reported throughput is aggregate output throughput. Speculative decoding performance varies with workload and acceptance length.

Performance varies by use, configuration, and other factors. Results represent early engineering measurements.

**System Summary**: 1-node, 1x Intel Xeon 6741P, 48 cores, 300W TDP, HT On, Turbo On, Total Memory 768GB (8x96GB DDR5, 6400 MT/s), BIOS AMI 1.6 (07/23/2026), microcode 0xa000151, 2x Intel X550 Ethernet, 1x 3.5T Samsung NVMe, Ubuntu 26.04.1, 7.0.0-44-generic.

**GPU**: 4x Intel GPU D270 (pre-production; 1 card used, TP1, of 4 installed), 160GiB LPDDR5X (163,828 MiB) per card, PCIe Gen5 x16, GT0 locked at 2,500 MHz, 350W power cap. KMD: xe xebr\_v7.3.7\_261118.9 (bundle 3159), intel-fw-gpu 2026.46.6-600 (GuC 70.82.0, GFX CRI\_\_1.1176, AMC 1.2.13.0), UMD (Level Zero): 1.35, compute runtime 26.46.41070 (container).

**GPU SW stack:**

vLLM : container based on vllm/vllm-openai:v0.34.0 with Intel XPU support (vLLM XPU dev/majian/qwen4-decode-opt @ 5dc6572a42, vllm-xpu-kernels 0.1.dev791+g354323ea3.

SGLang: container based on lmsysorg/sglang:v0.5.23 with Intel XPU support ( SGLang qwen4\_xpu\_support @ 859d91cc79, sgl-kernel-xpua3d3c72e. Common: PyTorch 2.16.0a0+gite670ef4 XPU)

**Workload**: Qwen4

-ISL/OSL 8192/1024 at concurrency 1/8/16/32/64

-Serving: 16,384 batched tokens, 1,024 max sequences, prefix caching on, async scheduling, block size 64, MXFP4 KV cache., GPU memory utilization 0.9 (models may override); fresh server per shape, --max-model-len = ISL + OSL

-Client: AIPerf 0.14.0 chat streaming with ignore\_eos, seed 42. Each configuration is run with max(20, 5 times concurrency) requests and warm-up requests equal concurrency; the result is the median of 3 iterations, power was collected per card with sampling rate of 100 ms.

Test by Intel on December 12, 2026.

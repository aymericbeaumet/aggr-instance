---
title: Run Gemma 4 faster on desktop with new LiteRT accelerators
link: https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/
source: hnrss-org
published: 2026-12-18T14:57:47Z
updated: 2026-12-18T14:57:47Z
first_seen: 2026-12-18T23:33:20.993076668Z
authors:
- xnx
content: extracted
html: 2026-12-18-run-gemma-4-faster-on-desktop-with-new-litert-accelerators.html
remote_preview:
  url: https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemini_Generated_Image_86eb2a6757.2e16d0ba.fill-1200x600.jpg
---

[Google AI Edge’s](https://ai.google.dev/edge) cross-platform on-device inference runtime, [LiteRT](https://ai.google.dev/edge/litert), already runs [Gemma 4](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) on desktops and laptops, across Windows, macOS, and Linux. Out of the box, it leverages our open-source backends: [XNNPACK](https://github.com/google/XNNPACK) for CPU and [ML Drift](https://github.com/google-ai-edge/ml-drift) for GPU. Now, LiteRT is even faster, with new GPU and Neural Processing Unit (NPU) backends built with our silicon collaborators. Developers building desktop AI apps can now run Gemma 4 models **up to 1.6x faster**, **and with far less energy on NPUs.** Running inference directly on users' desktops and laptops enables apps to run LLMs offline, respond with low latency, reduce per-token cloud costs, and keep sensitive data on-device.

Today, we are highlighting three new, optimized desktop accelerator backends available through our portable LiteRT API, with no vendor-specific rewrites or manual engine builds required by developers:

- **NVIDIA TensorRT RTX:** Run long-context local code generation with Gemma 4 26B-A4B on NVIDIA RTX GPUs. At 64k context on an NVIDIA GeForce RTX 5080, LiteRT runs prefill 1.6x faster and decode 1.4x faster than llama.cpp, while supporting up to 256k context execution.
- **Apple Core AI:** Run a portable Gemma 4 E2B model on the Apple Neural Engine for document summarization, finishing 1.5x faster with 13.2x less energy than LiteRT's GPU on MacBook Pro with M4 Pro.
- **OpenVINO™ toolkit:** Run Gemma 4 12B on the Intel® NPU on Intel® Core™ Ultra Series 3 processors for offline voice rewrites and long-context workflows, achieving ~1.3x faster decode at roughly half the SoC decode energy per token compared to LiteRT's performance on the integrated GPU using ML Drift's WebGPU backend on an Intel® Core™ Ultra 9 Processor 386H.

Below, we explain how each integration works under the hood, share hardware benchmarks, and show how to try each backend with real-world Gemma 4 demos, quickstart guides, and pre-converted models on [Hugging Face](https://huggingface.co/litert-community).

## Accelerating long-context inference on NVIDIA RTX GPUs with TensorRT RTX

Equipped with native NVIDIA RTX GPU acceleration via [TensorRT RTX](https://docs.nvidia.com/deeplearning/tensorrt-rtx/latest/index.html) on Windows and Linux, LiteRT delivers faster long-context inference on open-weight models like [Gemma 4 26B-A4B](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm). This results in prefill and decode to be 1.6x faster and 1.4x faster, respectively, compared to other solutions like llama.cpp at 64k context on an NVIDIA GeForce RTX 5080. Running Gemma 4 26B-A4B locally at these speeds helps support offline coding loops, reduce per-token cloud costs, and keep proprietary code on-device so you can reserve cloud calls for heavier reasoning.

Co-engineered with NVIDIA, the TensorRT RTX backend keeps your code and models portable across NVIDIA RTX GPUs without requiring manual model compilation or custom NVIDIA CUDA code. On the first load, TensorRT RTX 1.7 just-in-time (JIT) compiles and caches compiled models (aka TensorRT engines) tuned to the user's GPU. Using its weight-stripped compiled subgraphs and CUDA virtual memory support, LiteRT shares one weight store across compiled models for faster compilation and a smaller disk and memory footprint. For long-context Mixture-of-Experts (MoE) models, LiteRT adds its own CUDA kernels for quantized math, MoE routing, and attention to the TensorRT RTX compiled models as plugins, alongside TensorRT RTX's native graph fusions and CUDA graphs, for faster kernel execution and lower per-token overhead.

In warm-cache runs on an NVIDIA GeForce RTX 5080, a 64k-context prompt prefills at 7,157 tokens/s, cutting the time to first token by over 40% from 15.1 seconds on llama.cpp to 9.0 seconds, while decode climbs by 48% from 108.2 to 159.8 tokens/s. The backend also supports 256k context on this 16 GB VRAM card. Because expert weights take ~11.6 GB, LiteRT keeps KV caches in VRAM and streams overflow weights over CUDA host-mapped memory with a single configuration setting, avoiding manual per-layer flags.

![Gemma 4 26B-A4B Speed on NVIDIA GeForce RTX 5080 (updated)](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemma_4_26B-A4B_Speed_on_NVIDIA_GeForce_RTX_508.original_JAOSkh5.jpg)

Gemma 4 26B-A4B prefill (top) and decode (bottom) throughput on the NVIDIA GeForce RTX 5080. Google internal benchmarks (Dec 2026). Each bar is the mean of one run's repetitions after warm-up on Windows 11 (High performance power plan) with FP16 KV cache: LiteRT-LM with TensorRT RTX 1.7 (blockwise INT4 quantization-aware training (QAT)) vs. llama.cpp v1.1.1 (Unsloth QAT UD-Q4\_K\_XL, CUDA backend). Benchmarks were run without the Multi-Token Prediction (MTP) drafter for direct comparison. Running 128k and 256k context requires at least 20 GiB of free host memory.

The same portable backend scales to laptops such as the Microsoft Surface Laptop Ultra with NVIDIA RTX Spark. At 32k context, warm-cache prefill runs at 3,687 tokens/s, cutting time to first token by 42% from 14.8 seconds on llama.cpp to 8.6 seconds, while decode reaches 72.7 tokens/s.

![Gemma 4 26B-A4B Speed on NVIDIA RTX Spark (updated)](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemma_4_26B-A4B_Speed_on_NVIDIA_RTX_Spark_updat.original.jpg)

Gemma 4 26B-A4B prefill (top) and decode (bottom) throughput on Microsoft Surface Laptop Ultra with NVIDIA RTX Spark. Google internal benchmarks (Dec 2026). Each bar is the mean of one run's repetitions after warm-up on Windows 11 with FP16 KV cache: LiteRT-LM with TensorRT RTX 1.7 (blockwise INT4 quantization-aware training (QAT)) vs. llama.cpp v1.1.1 (Unsloth QAT UD-Q4\_K\_XL, CUDA backend). Benchmarks were run without the Multi-Token Prediction (MTP) drafter for direct comparison.

### **Try it out**

You can run Gemma 4 26B-A4B with LiteRT and TensorRT RTX as an opt-in backend in the [Antigravity SDK](https://antigravity.google/product/antigravity-sdk/), Google's coding agent toolkit, by following our [Antigravity opt-in guide](https://developers.google.com/edge/litert-lm/integrations/antigravity). To integrate TensorRT RTX directly into your own Windows or Linux app, please follow the [NVIDIA TensorRT RTX quickstart guide](https://developers.google.com/edge/litert/next/nvidia).

Sorry, your browser doesn't support playback for this video

Using the Antigravity SDK to build a CUDA kernel optimizer that iteratively benchmarks and optimizes performance to generate a custom CUDA kernel, running Gemma 4 26B-A4B on an NVIDIA GeForce RTX 5090 with LiteRT and TensorRT RTX 1.7. Generated-kernel speedups compare against PyTorch 2.10.0+cu128 on this kernel, and displayed throughput reflects a single illustrative run. Results vary by workload and configuration. Video shown at 2x speed.

## Offloading inference to the Apple Neural Engine

Running [Gemma 4 E2B](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm) on the Apple Neural Engine via LiteRT’s new [Core AI](https://developer.apple.com/documentation/CoreAI) accelerator uses 13.2x less energy and finishes long-context summarization 1.5x faster than our default GPU backend on a MacBook Pro with M4 Pro. This enables developers to ship one portable model across macOS and iOS for battery-sensitive background tasks while leaving the GPU free for graphics, video calls, and app UI.

Built in collaboration with Apple, LiteRT's Core AI accelerator removes the need for device-specific builds: on first load, Core AI automatically specializes and caches the model on-device for the user's Apple silicon and OS version. To keep long-context prefill scaling smoothly on the Neural Engine, the plugin also applies blocked attention, computing attention in smaller blocks so large prompts stay fast.

We benchmarked Gemma 4 E2B on a MacBook Pro with M4 Pro to reflect machines widely used by developers today, and the same model is designed to scale with Neural Engine hardware on newer Apple devices. Below are the results for condensing a ~24-page document (16,000 tokens) into a 128-token summary.

![Gemma 4 E2B on Apple Neural Engine (updated)](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemma_4_E2B_on_Apple_Neural_Engine_updated.original.jpg)

Measured on MacBook Pro with M4 Pro (48 GB unified memory, macOS 27.2.1) running Gemma 4 E2B (INT4 per-channel QAT) with LiteRT. Google internal benchmarks (Dec 2026) comparing LiteRT's default Metal GPU backend against LiteRT with Core AI on the Neural Engine. Energy reflects System-on-Chip (SoC) power above idle (CPU + GPU + Neural Engine) via powermetrics on a 16,000-token (~12,000-word) prompt and ~128-token generation. Benchmarks were run without the Multi-Token Prediction (MTP) drafter. Results vary by configuration.

### **Try it out**

Experience Gemma 4 E2B running on the Apple Neural Engine in Google AI Edge’s [Foresight](https://ai.google.dev/edge/foresight) app, our experimental meeting companion, or follow the [Apple Core AI quickstart guide](https://developers.google.com/edge/litert/next/litert_lm_npu#apple) to integrate Core AI into your own macOS or iOS app.

Sorry, your browser doesn't support playback for this video

Foresight summarizing a meeting transcript offline with Gemma 4 E2B on MacBook Pro with M4 Pro.

## Running power-efficient workloads on Intel® NPUs with OpenVINO™

LiteRT accelerates [Gemma 4 12B](https://huggingface.co/litert-community/gemma-4-12B-it-litert-lm) on the Intel® NPU on Intel® Core™ Ultra Series 3 processors via [OpenVINO™ toolkit](https://www.intel.com/content/www/us/en/developer/tools/openvino-toolkit/overview.html), delivering ~1.30x faster decode at roughly half the System-on-Chip (SoC) decode energy per token compared to LiteRT's performance on the integrated GPU on an [Intel® Core™ Ultra 9 Processor 386H](https://www.intel.com/content/www/us/en/products/sku/245529/intel-core-ultra-9-processor-386h-18m-cache-up-to-4-90-ghz/specifications.html). Offloading sustained, long-context workloads to the Intel® NPU lowers power draw while keeping the GPU free for video calls, rendering, and other apps.

Once you select the NPU backend through LiteRT's standard API, LiteRT delegates supported graph operations to OpenVINO™ automatically with no vendor-specific runtime code, while keeping CPU fallback available for compatibility. To keep both short interactive prompts and long 32k-token inputs practical in one deployment, LiteRT packages multiple context lengths into a single model file and selects the smallest graph that fits at runtime.

On the Intel® Core™ Ultra 9 Processor 386H, which combines an up to 50-TOPS NPU (Intel® AI Boost) with an up to 40-TOPS, 4-Xe-Core Integrated GPU (Intel® Graphics), Gemma 4 12B on the NPU reaches 332.5 tokens/s prefill and 11.8 tokens/s decode on a ~24,000-word (32,640-token) prompt.

[![Gemma 4 12B Decode Speed & Energy on Intel® Core™ Ultra 9 Processor 386H](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemma_4_12B_Decode_Speed__Energy_on_Intel_Core_.original.jpg)](http://intel.com/PerformanceIndex)

Mean of 3 runs (early Nov 2026) on Windows 11 (AC, Balanced power mode) with a 32,640-token prompt and 128-token output (2nd+ token average; compile time and energy excluded). Chart values are relative, rounded approximations (~) normalized to the 1.00x LiteRT integrated GPU baseline (Intel® Graphics (Xe3 architecture), WebGPU D3D12) vs. Intel® AI Boost (NPU) (OpenVINO™ 2026.5.0). Energy reflects the SoC power domain only. Decode speedup and SoC energy are independent metrics (not a combined efficiency score), and the GPU baseline reflects current LiteRT performance as of Nov 2026 rather than best possible GPU performance. Benchmarks were run without the Multi-Token Prediction (MTP) drafter. Performance varies by configuration; see http://intel.com/PerformanceIndex.

## Try it out

Experience Gemma 4 12B on the Intel® NPU firsthand in [Eloquent](https://ai.google.dev/edge/eloquent) (now also available on Windows), Google AI Edge’s showcase app pairing offline voice dictation with on-device rewrites and spoken inline edits powered by Gemma. Additionally, follow the [quickstart guide](https://developers.google.com/edge/litert/next/litert_lm_npu#intel) to deploy on Intel® NPUs in your own apps. LiteRT with OpenVINO™ also supports larger models like Gemma 4 26B-A4B; for a deeper look at running both models on the Intel® NPU, read [the OpenVINO™ blog post](https://medium.com/openvino-toolkit/desktop-class-gemma-4-12b-and-26b-a4b-moe-on-intel-npu-through-litert-lm-and-the-openvino-backend-bafab57025e3).

Eloquent running Gemma 4 12B offline on an Intel® NPU on Windows, converting a dictated note into a Hindi email while keeping the GPU free for other tasks.

## Get started

- **Explore the stack:** Learn about [Google AI Edge](https://ai.google.dev/edge) and start building locally with [LiteRT](https://ai.google.dev/edge/litert) and [LiteRT-LM](https://ai.google.dev/edge/litert-lm).
- **Download models:** Get pre-converted Gemma 4 models from [the LiteRT Hugging Face Community](https://huggingface.co/litert-community).
- **See it in action:** Try the [Antigravity SDK](https://developers.google.com/edge/litert-lm/integrations/antigravity),[Foresight](https://ai.google.dev/edge/foresight), and [Eloquent](https://ai.google.dev/edge/eloquent) or run them directly with the [LiteRT-LM CLI](https://ai.google.dev/edge/litert-lm/cli).
- **Pick your accelerator:** Follow the quickstart guides for [NVIDIA TensorRT RTX](https://developers.google.com/edge/litert/next/nvidia), [Apple Neural Engine](https://developers.google.com/edge/litert/next/litert_lm_npu#apple), and [OpenVINO™](https://developers.google.com/edge/litert/next/litert_lm_npu#intel).
- **Join the community:** Share feedback and projects on [LiteRT-LM GitHub](https://github.com/google-ai-edge/LiteRT-LM).

## Acknowledgements

Thank you to the contributors across Google who helped make this possible:

Alan Ma, Ander Dobo, Andrew Zhang, Chintan Parikh, Cormac Brick, David Massoud, Erin Walsh, Fengwu Yao, Jianing Wei, Jingjiang Li, Kimish Patel, Lu Wang, Majid Dadashi, Maria Lyubimtseva, Marissa Ikonomidis, Matt Kreileder, Matthias Grundmann, Mogan Shieh, Queenie Zhang, Sachin Kotwani, Salil Tambe, Shuangfeng Li, Somdatta Banerjee, Suleman Shahid, Suril Shah, Tyler Mullen, Wai Hon Law, Weiyi Wang, Xiaoming Hu, Xinan Cheng, Yu-hui Chen.

Thank you as well to our collaborators on the NVIDIA TensorRT RTX, Apple Core AI, and OpenVINO™ teams!

Intel, the Intel logo, and other Intel marks are trademarks of Intel Corporation or its subsidiaries. Other names and brands may be claimed as the property of others.

Previous

Next

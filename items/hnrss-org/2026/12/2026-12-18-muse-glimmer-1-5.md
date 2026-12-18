---
title: Muse Glimmer 1.5
link: https://dev.meta.ai/models/muse-glimmer
source: hnrss-org
published: 2026-12-18T21:24:54Z
updated: 2026-12-18T21:24:54Z
first_seen: 2026-12-18T23:33:20.993076668Z
authors:
- giancarlostoro
summary: 'https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B Comments URL: https://news.ycombinator.com/item?id=50957517 Points: 174 # Comments: 54'
content: extracted
html: 2026-12-18-muse-glimmer-1-5.html
remote_preview:
  url: https://dev.meta.ai/social/og-build-with-muse.png
  alt: Build with Muse — available on Meta Model API
---

Muse Glimmer 1.5 is our strongest local open model yet: a 30B model with best-in-class agentic and coding performance for its size, built to run on supported GPUs and compatible Macs.

## Meet Muse Glimmer 1.5

Built for always-on agents

Reliable tool calling, persistent state across restarts and self-managed memory keep your agents working reliably through hours-long sessions.

Reads screens and documents

Muse Glimmer 1.5 can analyze what's on screen and use connected tools to take action. It can use apps, read documents and pull out what matters, all on your own machine.

Open weights, ready to run on your machine

Download the weights under Apache 2.0, then fine-tune, quantize and deploy anywhere, from a supported GPU to a compatible Mac.

Muse Glimmer

## Introducing Muse Glimmer 1.5

Introducing Muse Glimmer 1.5, a 30-billion-parameter dense multimodal language model that delivers best-in-class, agentic and coding performance on a Mac or PC with a single consumer GPU

![Introducing Muse Glimmer 1.5](https://dev.meta.ai/media/1461?dpl=dpl_HKu3qQaHi5YihdLoLbDfXpStU6WU)

## Muse Glimmer 1.5 benchmarks

| Benchmark                                  | Muse Glimmer 1.5(xhigh) | Muse Glimmer 1.0(high) | Inkling 2 Mini(xhigh) | Qwen 3.8-27B(xhigh) | Qwen4-35B-A3B(xhigh) |
| ------------------------------------------ | ----------------------- | ---------------------- | --------------------- | ------------------- | -------------------- |
| **Agents**                                 |                         |                        |                       |                     |                      |
| AA-Briefcase v1.1Elo                       | 1,547                   | 480                    | 1,263                 | 1,391               | 1,485                |
| GDP.pdf-AA                                 | 26.8                    | 10.0                   | 16.8                  | 16.4                | 15.6                 |
| AutomationBench-AA                         | 65.0                    | 6.8                    | 41.8                  | 48.2                | 57.9                 |
| Terminal-Bench-Science 0.1-AA              | 18.1                    | 0.0                    | 1.4                   | 0.5                 | 5.2                  |
| Agents’ Last Exam (ALE v1.1)               | 39.7                    | 13.2                   | 20.7                  | 24.8                | 28.9                 |
| **Coding**                                 |                         |                        |                       |                     |                      |
| DeepSWE v1.1                               | 74.1                    | 4.4                    | 48.2                  | 49.1                | 63.0                 |
| FrontierCode-AA 2.0                        | 26.2                    | 1.3                    | 15.1                  | 14.9                | 16.1                 |
| Terminal-Bench 4.1-AA                      | 34.9                    | 0.5                    | 5.6                   | 5.6                 | 21.2                 |
| **Multimodal**                             |                         |                        |                       |                     |                      |
| OSWorld v2.1                               | 32.1                    | 1.9                    | 10.0                  | 22.4                | 17.2                 |
| ScreenSpot Prooriginal / with Python       | 72.6/ 83.9              | 60.4/ 53.7             | 76.5/ 87.7            | 60.2/ 43.3          | 70.0/ 71.4           |
| Chartographyoriginal / with Python         | 29.8/ 78.0              | 13.0/ 13.5             | 22.1/ 72.5            | 14.5/ 51.2          | 20.5/ 67.7           |
| VideoMME v2                                | 66.0                    | 52.3                   | 56.6                  | 61.1                | 62.8                 |
| **Multilingual**                           |                         |                        |                       |                     |                      |
| Omnilingual GAIAen / non-en                | 84.0/ 73.0              | 73.2/ 62.4             | 72.2/ 59.0            | 72.2/ 61.3          | 78.3/ 63.9           |
| Multiloko (with search)avg EM / gap EM (↓) | 74.9/ 46.4              | 58.9/ 72.4             | 73.1/ 49.2            | 60.7/ 68.8          | 46.3/ 66.0           |
| **Reasoning**                              |                         |                        |                       |                     |                      |
| HLE Diamond-AA                             | 24.7                    | 9.1                    | 15.2                  | 15.3                | 11.1                 |
| AA-Omniscience v1.1                        | -5.9                    | -32.0                  | -9.0                  | -6.0                | 2.0                  |
| MLCR-AA                                    | 23.3                    | —                      | —                     | 22.8                | 5.6                  |

## Cookbooks and quickstarts

Prompting guide

Get the most out of Muse Glimmer by using the correct chat template and following these prompting best practices.

Quantization

Run on smaller hardware by reducing the precision of model weights.

Speculative decoding

Speed up inference by using a smaller, faster draft model to propose candidate tokens that the full model verifies.

vLLM

Deploy with vLLM for high-throughput, low-latency inference with an OpenAI-compatible API endpoint.

llama.cpp

Run on your machine with llama.cpp, a C/C++ inference engine that supports CPU, mixed CPU/GPU and full GPU execution.

ExecuTorch

Run Muse Glimmer 1.5 on supported phones, tablets, and edge devices with ExecuTorch, the PyTorch framework for on-device inference.

Stay up-to-date

### Our latest updates delivered to your inbox

Subscribe to our newsletter to keep up with the latest AI updates, releases and more.

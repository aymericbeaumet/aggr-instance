---
title: From better models to faster inference with Etched
link: https://openai.com/index/faster-inference-with-etched
source: openai-com
published: 2026-12-18T00:00:00Z
updated: 2026-12-18T00:00:00Z
first_seen: 2026-12-18T23:33:20.993076668Z
summary: OpenAI models sped up inference on Etched chips. In 28 hours, they built and optimized a Kimi-K3 kernel to reach 97% of its estimated performance ceiling.
content: extracted
html: 2026-12-18-from-better-models-to-faster-inference-with-etched.html
remote_preview:
  url: https://images.ctfassets.net/kftzwdyauwt9/1ENI32BV0qrNfiSrp86w5o/74562cc0a8457d110162782679d30b6d/from-better-models-to-faster-inference-with-etched-social.png?w=1600&h=900&fit=fill
  alt: From better models to faster inference with Etched, in white lettering on a green-and-teal background.
---

Developing and optimizing kernels for new silicon has traditionally required a deep understanding of the target hardware and painstaking kernel engineering.

OpenAI and Etched collaborated to demonstrate how our models can dramatically accelerate this process, automatically developing and optimizing inference software for an architecture absent from the models’ training data in a matter of hours.

Given documentation for Etched’s programming model and architecture, our models created a numerically accurate Kimi-K3 Gated MLA kernel and optimized it to **97% of roofline in 28 hours**.

OpenAI models were also able to improve inference performance of already optimized models like Kimi-K3-2.8T and DeepSeek-V3.1 on Etched hardware, across both prefill and decode.

These early results demonstrate the potential of our models to generalize across heterogeneous compute platforms.

Our models can develop software for newly supported models much faster than engineers can alone.

Given documentation for Etched’s programming model and architecture, our models created a numerically accurate Gated MLA kernel and optimized it to **97% of roofline in 28 hours**. Roofline estimates the performance ceiling for a workload given the hardware’s compute and memory-bandwidth limits.

*97% of roofline on Kimi K3 MLA kernel for Etched, with* \>0.999 *cosine similarity.*

This demonstrates how our models can accelerate development on new hardware, achieving in hours and days what historically has taken teams weeks and months.

Etched’s architecture and programming environment were not included in our models’ training data. Starting from a Kimi-K3 implementation already optimized by both expert kernel engineers and AI agents, our models increased **prefill throughput per chip by 14.2% in 30 hours**. Strong prefill performance is key for modern inference workloads, which process increasingly long context lengths and prompt sizes. The optimized version produced nearly identical outputs to the original, scoring above 0.999 on cosine similarity.

*14.21% increased prefill throughput for engineer-optimized Kimi K3 2.8T, with* \>0.999 *cosine similarity.*

After prefill comes decode, the phase of inference where a model generates an output to return to the user. For DeepSeek-V3.1 671B, we improved decode performance across concurrencies **C=1 (27%), C=16 (49%), and C=256 (116%)**.

*Increased decode speed for DeepSeek-V3.1 on concurrencies 1, 16, and 256, with KL divergences of* ≤ 0.015 *each.*

The approach generalized well to different classes of kernels within the model. For the Kimi KDA Decode kernel at concurrency 8, we saw a 21.25% improvement over the engineer-optimized baseline.

*21.25% improvement in Kimi KDA decode performance at concurrency 8, relative to the engineer baseline.*

These results show the models applying optimization techniques to hardware outside their training data, using measured feedback to discover which changes work.

Model capabilities continue to improve with generalization across heterogeneous compute platforms being an important new skill.

We’re excited to continue collaborating with Etched to unlock the best possible performance on their first-gen system as they scale into mass production.

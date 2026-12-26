---
title: Frontier AI arrives in laptop-sized open models approximately 11 months later
link: https://epoch.ai/data-insights/laptop-open-models-eci-gap
source: hnrss-org
published: 2026-12-26T16:19:19Z
updated: 2026-12-26T16:19:19Z
first_seen: 2026-12-26T20:03:25.409888038Z
authors:
- ksec
labels:
- capabilities
- open models
content: extracted
html: 2026-12-26-frontier-ai-arrives-in-laptop-sized-open-models.html
remote_preview:
  url: https://epoch.ai/assets/images/data-insights/laptop-open-models-eci-gap/t-laptop-open-models-eci-gap.png
---

Epoch's work is free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons BY license.

## Learn more about this graph

Open-weight models small enough to run on a 48GB Mac, such as a $3,299 MacBook Pro, are on track to reach Claude Fable 5–level performance around mid-2027. Meta’s Muse Glimmer 1.5 (30 billion), released on December 18, 2026, sets an under-40-billion-parameter record (ECI 156.3, near Claude Opus 4.6 and Gemini 3.1 Pro from February 2026).

Since January 2024, record-setting open-weight models under 40 billion parameters have improved at an annual rate below that of the overall frontier (about 13.5 ECI points per year, against 17.2 for the frontier, as of the December 21, 2026 ECI refit), reaching the frontier trend’s level an average of 11.2 months later (90% CI: 9.8 to 12.2 months), but they still trend reliably upward.

While ECI captures overall capability, individual benchmarks diverge sharply from this trend. Small open models are closer to the frontier on agentic coding and STEM reasoning (roughly five to seven months behind on Terminal-Bench 4.1, FrontierCode 2.0, and CritPt v2), but lag by roughly 28 months on offline factual recall (SimpleQA Verified).

Since January 2026, only Google’s Gemma, Alibaba’s Qwen, Thinking Machines’ Inkling Mini, and Meta’s Muse Glimmer have topped the under-40-billion category on the ECI. To verify that these models are practical to run, we coded with the three top-scoring ones on a 48GB MacBook Pro with room for at least a 256,000-token context window.

Several architectural and training innovations have driven this progress:

- **Multi-token prediction:** Predicting multiple tokens at once to speed up text generation
- **Offloaded n-gram lookup tables:** Offloading lookup tables for common token sequences to SSD or system RAM, leaving VRAM for weights and context
- **Sparse and linear attention:** Lowering memory and compute costs for long prompts, making 256,000-token context windows practical on a laptop
- **Layer looping:** Reusing layers to scale inference-time compute without requiring more memory
- **Mixture-of-experts (MoE):** Activating only a fraction of parameters per token to cut compute requirements

## Download this data

Record-setting open-weight models under 40 billion parameters on the ECI

CSV, Updated Dec. 21, 2026

Record-setting models of any kind on the ECI

CSV, Updated Dec. 21, 2026

Trend lines and 90% confidence bands

CSV, Updated Dec. 21, 2026

## Explore this data

![Capabilities & benchmarking](https://epoch.ai/assets/images/datahub/thumbnails/small/ai-benchmarking-icon-circle.svg)

Capabilities & benchmarking

The performance of leading AI models on challenging tasks.

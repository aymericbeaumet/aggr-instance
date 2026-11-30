---
title: Looped Models are Fast Multi-Token Predictors
link: https://arxiv.org/abs/2611.33896
source: hnrss-org
published: 2026-11-30T01:08:47Z
updated: 2026-11-30T01:08:47Z
first_seen: 2026-11-30T12:11:57.610287998Z
authors:
- ComputedCamp995
content: extracted
html: 2026-11-30-looped-models-are-fast-multi-token-predictors.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2611.33896) [HTML (experimental)](https://arxiv.org/html/2611.33896v1)

> Abstract:Looped language models can adapt computation for predicting a token without a proportional rescaling in unique model parameters by adjusting the number of loops. This property has been used for self-speculative decoding, taking shallow loops as fast drafters and deep loops as verifiers, which is effective since drafting still uses full parameters. In this paper, we show that shallow loops can be also predictive of several future tokens and leverage this to drastically accelerate the inference of looped language models. To that end, we present Floodgates, a simple self-speculative decoding method that appends a block of mask tokens as a suffix and learns via low-rank adaptation to draft these tokens in parallel. Across seven models, five benchmarks, a range of batch sizes, and both greedy and sampled decoding, Floodgates is the fastest lossless decoding method in most cases, attaining up to 7.5x acceleration. Through analysis, we show that this speedup is enabled by all-depth training of looped models, with the shallow drafter's ability to leverage full-depth computation by conditioning on deep prefix cache evaluated during verification.

|           |                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Subjects: | Machine Learning (cs.LG); Computation and Language (cs.CL)                                                                                    |
| Cite as:  | [arXiv:2611.33896](https://arxiv.org/abs/2611.33896) \[cs.LG\]                                                                               |
|           | (or [arXiv:2611.33896v1](https://arxiv.org/abs/2611.33896v1) \[cs.LG\] for this version)                                                     |
|           | [https://doi.org/10.48550/arXiv.2611.33896](https://doi.org/10.48550/arXiv.2611.33896)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Ayhan Suleymanzade \[[view email](https://arxiv.org/show-email/58fbf11d/2611.33896)\] \
 **\[v1\]** Wed, 25 Nov 2026 07:16:56 UTC (2,821 KB)

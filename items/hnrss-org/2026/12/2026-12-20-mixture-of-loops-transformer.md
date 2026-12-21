---
title: Mixture-of-Loops Transformer
link: https://arxiv.org/abs/2611.34923
source: hnrss-org
published: 2026-12-20T22:37:03Z
updated: 2026-12-20T22:37:03Z
first_seen: 2026-12-21T16:03:31.861627389Z
authors:
- frozenseven
content: extracted
html: 2026-12-20-mixture-of-loops-transformer.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

> Abstract:Looped Transformers boost expressivity by reusing shared layers across loops, yet at the cost of efficiency. Pushing their expressivity-efficiency frontier requires rethinking the core mechanism connecting adjacent loops: What should be passed as a Transformer loops? We introduce Mixture-of-Loops Transformer (MoLT), whose Mixture-of-Loops Attention (MoLA) uses keys and values (KV) as memory for selective reuse across depths and loops. Under loop residual, MoLT-R retains the residual stream and reads local KV across loops for expressivity. Under loop KV, MoLT-KV instead restarts from embeddings and reads current-loop local KV with preceding-loop memory KV at earlier positions for efficiency. MoLT-KV eliminates same-position cross-loop dependence and, paired with loop forcing for parallel training, unlocks single-traversal Mixture-of-Loops (MoL) decoding beyond the training loop horizon. To balance efficiency and quality, we introduce U-shaped MoLT (U-MoLT), which separates memory construction from prediction readout and skips unused decoder traversals without changing predictions. In 400B-token pretraining, U-MoLT outperforms OLMo3 across 700M/1.5B dense and 3B MoE models, achieving 1.7x validation cross-entropy (CE) token efficiency at 700M while improving 3B MoE 10-domain perplexity by 0.75 and 10-task accuracy by 2.1 percentage points. In 100B-token continued pretraining of Qwen3.5-0.8B-Base, our U-MoLT adaptation lowers CE on all 11 domains over the matched baseline with 1.4x mean token efficiency. At inference, U-MoLT with MoL-Hybrid-2 matches non-looped OLMo3 latency at 996.6 vs. 1,000.6 ms on S-size (~113M) models. Code is available at [this https URL](https://github.com/hustvl/MoLT)

|           |                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Comments: | Code is available at [this https URL](https://github.com/hustvl/MoLT)                                                                        |
| Subjects: | Machine Learning (cs.LG); Computation and Language (cs.CL)                                                                                    |
| Cite as:  | [arXiv:2611.34923](https://arxiv.org/abs/2611.34923) \[cs.LG\]                                                                               |
|           | (or [arXiv:2611.34923v1](https://arxiv.org/abs/2611.34923v1) \[cs.LG\] for this version)                                                     |
|           | [https://doi.org/10.48550/arXiv.2611.34923](https://doi.org/10.48550/arXiv.2611.34923)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Lianghui Zhu \[[view email](https://arxiv.org/show-email/7624205d/2611.34923)\] \
 **\[v1\]** Wed, 25 Nov 2026 18:58:53 UTC (553 KB)

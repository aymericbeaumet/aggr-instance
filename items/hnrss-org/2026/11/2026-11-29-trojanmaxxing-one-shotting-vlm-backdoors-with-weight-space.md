---
title: 'TrojanMaxxing: One-shotting VLM backdoors with weight-space programming'
link: https://arxiv.org/abs/2611.27425
source: hnrss-org
published: 2026-11-29T17:12:02Z
updated: 2026-11-29T17:12:02Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- hvp1621
content: extracted
html: 2026-11-29-trojanmaxxing-one-shotting-vlm-backdoors-with-weight-space.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2611.27425) [HTML (experimental)](https://arxiv.org/html/2611.27425v1)

> Abstract:Recent work shows that large language models (LLMs) can reason directly about the weights of other neural networks. Given only a natural-language objective, an LLM can inspect a model's weights, understand what they compute, and edit them directly without gradient-based optimization. This capability, termed weight-space programming (WSP), has been used to improve model performance on math reasoning, medical QA and other benchmarks. We propose TrojanMaxxing, a novel strategy to backdoor vision-language models (VLMs), by reframing it as a WSP task. We use Claude Opus 5.5 and Mythos 5.2 agents to backdoor VLMs without any optimization or training methods. The agents inspect the model weights, apply targeted edits, and co-design an imperceptible visual trigger that activates the backdoor. We then study the agents' strategies and present a thorough evaluation of the trojaned models on various benchmark datasets. TrojanMaxxing achieves attack success rates of 93%-100% on content moderation and 78%-100% on OCR while maintaining clean accuracy. Perhaps most consequentially, we show that injecting backdoors in a training-free manner is possible by simply, "asking an agent to do it".

|           |                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Comments: | 14 pages, 8 figures                                                                                                                           |
| Subjects: | Cryptography and Security (cs.CR); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)                           |
| Cite as:  | [arXiv:2611.27425](https://arxiv.org/abs/2611.27425) \[cs.CR\]                                                                               |
|           | (or [arXiv:2611.27425v1](https://arxiv.org/abs/2611.27425v1) \[cs.CR\] for this version)                                                     |
|           | [https://doi.org/10.48550/arXiv.2611.27425](https://doi.org/10.48550/arXiv.2611.27425)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Ahaan Dabholkar \[[view email](https://arxiv.org/show-email/d344f3bf/2611.27425)\] \
 **\[v1\]** Fri, 20 Nov 2026 10:25:22 UTC (6,680 KB)

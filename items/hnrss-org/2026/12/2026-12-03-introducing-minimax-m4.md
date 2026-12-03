---
title: Introducing MiniMax M4
link: https://github.com/MiniMax-AI/MiniMax-M4
source: hnrss-org
published: 2026-12-03T15:52:34Z
updated: 2026-12-03T15:52:34Z
first_seen: 2026-12-03T18:44:29.692894986Z
authors:
- cmrdporcupine
content: extracted
html: 2026-12-03-introducing-minimax-m4.html
remote_preview:
  url: https://opengraph.githubassets.com/c44f239dc3a198c821404ed080e84888f875ec6adec822e02c981c06b8c2c988/MiniMax-AI/MiniMax-M4
  alt: Contribute to MiniMax-AI/MiniMax-M4 development by creating an account on GitHub.
---

[![MiniMax](https://github.com/MiniMax-AI/MiniMax-M4/raw/main/figures/logo.svg)](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/figures/logo.svg)

[![MiniMax Code](https://camo.githubusercontent.com/4a6a46e663a6116bd6c97c50840e307eef096935eb645e32aefaa9203a22d32e/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d696e694d6178253230436f64652d4646364333373f7374796c653d666f722d7468652d6261646765266c6f676f3d6d696e696d6178266c6f676f436f6c6f723d7768697465)](https://agent.minimax.io/) [![API](https://camo.githubusercontent.com/fd57353a94b7ef10bbeee5cddf6049e8b676404f4e3d15cfa248fdd0d2948a94/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4150492d4646364333373f7374796c653d666f722d7468652d6261646765266c6f676f3d6d696e696d6178266c6f676f436f6c6f723d7768697465)](https://platform.minimax.io/docs/guides/text-generation) [![MiniMax Website](https://camo.githubusercontent.com/e45d647a9ed5ba08ba517391655ef4d7953a2a4eea621a3affad3e985779d0c5/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d696e694d6178253230576562736974652d4646364333373f7374796c653d666f722d7468652d6261646765266c6f676f3d6d696e696d6178266c6f676f436f6c6f723d7768697465)](https://www.minimax.io) \
 [![ModelScope MiniMax AI](https://camo.githubusercontent.com/293127e4200bbd5c3d2da11b4f35355e18eac874feb44d642d10d060672c296a/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d6f64656c53636f70652d4d696e694d617825323041492d77686974653f6c6162656c436f6c6f723d253233454633443544)](https://modelscope.cn/organization/minimax) [![WeChat](https://camo.githubusercontent.com/10093803c8e497909cf35706368e098ad9af0ac9f0cc460051d54011692f187c/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f5765436861742d3037433136303f7374796c653d666f722d7468652d6261646765266c6f676f3d776563686174266c6f676f436f6c6f723d7768697465)](https://platform.minimaxi.com/docs/faq/contact-us) [![Discord](https://camo.githubusercontent.com/a29083f63008ab1194379ea9bbf9d44afa0750e52a025ca3c77f70f9f72dd2dc/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f446973636f72642d3538363546323f7374796c653d666f722d7468652d6261646765266c6f676f3d646973636f7264266c6f676f436f6c6f723d7768697465)](https://discord.com/invite/DPC4AHFCBw) [![GitHub](https://camo.githubusercontent.com/05b1974525ef6a8a09da68f9d7f67cda59ac3713cecd7cd73b8af26b4b07acf5/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4769744875622d3138313731373f7374796c653d666f722d7468652d6261646765266c6f676f3d676974687562266c6f676f436f6c6f723d7768697465)](https://github.com/MiniMax-AI/MiniMax-M4)

## Release Status

We will release the weights soon.

## Introducing MiniMax M4.

[MiniMax-M4 Technical Report (PDF)](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)

We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To con- tinue scaling model intelligence, we maximize compute efficiency through deep model–system co- design while expanding our usable compute capacity across a broader range of accelerators. Through hardware-aware model design, we push training and inference workloads to the hardware power wall, achieving high compute utilization. To mitigate HBM capacity constraints across diverse hardware, we introduce MiniMax Sparse Attention 2 (MSA2) alongside MFlashKV, enabling runtime KV caches to be offloaded directly to SSDs without compromising latency. Building on these foundations, we adopt a scale-out-then-scale-in strategy to scale the compute devoted to reinforcement learning (RL): we scale out across multiple clusters, collaborating with domain experts to train specialized models in paral- lel, and then scale in by consolidating their capabilities into a single unified model via multi-teacher on-policy distillation (MOPD). Evaluations show that M4 advances the intelligence frontier of open- weight models, demonstrating competitive performance on long-horizon coding and agentic tasks. At the same time, it delivers high inference efficiency—on the Ascend 950DT accelerator, M4 achieves higher throughput and lower latency than many smaller open-weight models running on GB300.

[![MiniMax-M4 agentic benchmark results and decoding throughput](https://github.com/MiniMax-AI/MiniMax-M4/raw/main/figures/M4.png)](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/figures/M4.png)

## Contact Us

For model inquiries, email [model@minimax.io](mailto:model@minimax.io).

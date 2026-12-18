---
title: Formally Verifying Signal's Security at the Machine-Code Level
link: https://arxiv.org/abs/2612.26424
source: hnrss-org
published: 2026-12-18T02:53:49Z
updated: 2026-12-18T02:53:49Z
first_seen: 2026-12-18T14:54:43.681516705Z
authors:
- matt_d
content: extracted
html: 2026-12-18-formally-verifying-signal-s-security-at-the-machine-code.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2612.26424) [HTML (experimental)](https://arxiv.org/html/2612.26424v1)

> Abstract:Formal verification is an approach to software correctness in which one mathematically proves that a program satisfies a logical specification. While the method provides rigorous guarantees, it has historically been difficult to scale to real-world software. Here we show that advances in AI-based mathematical reasoning can help overcome this barrier. We introduce AlphaProof Code, a framework in which humans and AI agents collaborate on writing mathematical specifications in the Lean proof assistant, and autonomous agents write machine-checked proofs. We used AlphaProof Code to verify key security properties of the compiled machine code of libsignal, the reference implementation of the Signal messaging protocol. The proofs comprise about 4.0 million lines of Lean and rest on about 15,000 lines of human-vetted, Signal-specific specifications, alongside a reusable 15,000-line formalization of Arm machine-code semantics. These are the first security proofs for the unmodified compiled code of a widely deployed cryptographic implementation, and show that contemporary AI agents can verify real-world software down to machine code.

|           |                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Comments: | 56 pages, 9 figures, 11 tables. Code and Lean proofs: [this https URL](https://github.com/google-deepmind/code-verification)                 |
| Subjects: | Artificial Intelligence (cs.AI); Software Engineering (cs.SE)                                                                                 |
| Cite as:  | [arXiv:2612.26424](https://arxiv.org/abs/2612.26424) \[cs.AI\]                                                                               |
|           | (or [arXiv:2612.26424v1](https://arxiv.org/abs/2612.26424v1) \[cs.AI\] for this version)                                                     |
|           | [https://doi.org/10.48550/arXiv.2612.26424](https://doi.org/10.48550/arXiv.2612.26424)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Swarat Chaudhuri \[[view email](https://arxiv.org/show-email/e39554b6/2612.26424)\] \
 **\[v1\]** Wed, 16 Dec 2026 11:51:54 UTC (131 KB)

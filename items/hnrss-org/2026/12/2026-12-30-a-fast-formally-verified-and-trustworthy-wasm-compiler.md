---
title: A fast, formally verified, and trustworthy Wasm compiler
link: https://arxiv.org/abs/2612.42643
source: hnrss-org
published: 2026-12-30T07:55:12Z
updated: 2026-12-30T07:55:12Z
first_seen: 2026-12-30T15:01:36.017075428Z
authors:
- matt_d
content: extracted
html: 2026-12-30-a-fast-formally-verified-and-trustworthy-wasm-compiler.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2612.42643) [HTML (experimental)](https://arxiv.org/html/2612.42643v1)

> Abstract:We describe Unute, the first formally verified WebAssembly (Wasm) compiler. Wasm is widely used as an intermediate language for isolation: systems ranging from Firefox to Akamai's serverless platform simply compile untrusted code to Wasm (before compiling to native code) to get isolation "for free". Alas, the recent flurry of AI-driven vulnerability reports has not spared the Wasm ecosystem: toolchains like Wasmtime release security patches almost weekly. Rather than chasing bugs, we address correctness at the source: we implement Unute in Rocq and, like recent verification efforts, use AI agents to develop its proof. Unlike these efforts, however, we write the specifications ourselves. Our initial attempt took a wholly agent-driven approach and produced a compiler with a mechanically checked 100KLOC proof that passed all Wasm specification tests, but whose seemingly reasonable specifications were subtly wrong. Instead, we build on trustworthy semantics from WasmCert-Coq and CompCert, write our own ~2.4 KLOC specification, and implement the compiler in ~4 KLOC. This simplifies the proof (we generate a ~50 KLOC proof in roughly 20 hours) and lets agents optimize the compiler without compromising correctness. Unute implements Wasm 1.0 to spec and is fast: on SPEC 2006, it matches production wasm2c (compiled with Clang) and is more than twice as fast as vWasm, even with CompCert as its backend, while providing much stronger guarantees.

|           |                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Subjects: | Programming Languages (cs.PL)                                                                                                                 |
| Cite as:  | [arXiv:2612.42643](https://arxiv.org/abs/2612.42643) \[cs.PL\]                                                                               |
|           | (or [arXiv:2612.42643v1](https://arxiv.org/abs/2612.42643v1) \[cs.PL\] for this version)                                                     |
|           | [https://doi.org/10.48550/arXiv.2612.42643](https://doi.org/10.48550/arXiv.2612.42643)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Shun Kashiwa \[[view email](https://arxiv.org/show-email/7fefb414/2612.42643)\] \
 **\[v1\]** Sat, 26 Dec 2026 08:39:07 UTC (106 KB)

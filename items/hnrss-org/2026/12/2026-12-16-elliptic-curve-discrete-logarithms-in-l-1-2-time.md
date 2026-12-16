---
title: Elliptic Curve Discrete Logarithms in L[1/2] Time
link: https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026
source: hnrss-org
published: 2026-12-16T03:48:24Z
updated: 2026-12-16T03:48:24Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- vedanshbhartia
content: extracted
html: 2026-12-16-elliptic-curve-discrete-logarithms-in-l-1-2-time.html
remote_preview:
  url: https://opengraph.githubassets.com/ad50b9ae35110dbc9d2e2ef6ba1fdad9a434ae864757a25ccb498dde5bee22ef/kzoacn/math
  alt: Mathematical preprints, Lean formalizations, and reproducible experiments. - kzoacn/math
---

**Kaiyi Zhang · Tsinghua University** 16 December 2026 · Research preprint · Version 1 · 37 pages

[Paper](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/paper.pdf) · [TeX](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/build/main.tex) · [Proof guide](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/proof-guide.md) · [中文导读](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/GUIDE.zh.md) · [Release downloads](https://github.com/kzoacn/math/releases/tag/ec-dlog-sqrt12-v1) · [Citation](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/CITATION.cff)

Given points $P,Q$ on a smooth elliptic curve over an explicitly presented finite field $\\mathbb F\_q$, find the least $x\\ge 0$ with $\[x\]P=Q$, or determine that no such $x$ exists. A second output format includes the order of $P$ even when the search fails. The input supplies neither the order nor a factorization. The results cover prime and extension fields, including characteristics two and three.

## Two theorems and their evidence

| Result      | Worst-case time on one deterministic tape  | Evidence                                                                                                                                                                                                                                                                                                                                                         |
| ----------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Theorem 1.1 | $L\_q\[1/2,c\]$ for some absolute $c&gt;0$ | The [earlier Lean 4 proof](https://github.com/kzoacn/math/releases/tag/ec-dlog-lean-v1) covers the complete machine. See the [specification](https://github.com/kzoacn/math/blob/main/lean/ec-dlog-lean/certified/ECSolve/Specification.lean) and [theorems](https://github.com/kzoacn/math/blob/main/lean/ec-dlog-lean/certified/ECSolve/Verification.lean). |
| Theorem 1.2 | $L\_q\[1/2,\\sqrt{12}\]$                   | Mathematical proof in Sections 3–10 and Appendix A. The [Lean supplements](https://github.com/kzoacn/math/blob/main/lean/ec-dlog-sqrt12) check specific implications under explicit hypotheses. The full algorithm with this constant has no end-to-end Lean verification.                                                                                      |

The second algorithm isolates a solution by summing elliptic-net weights over spheres of digit vectors. It reduces these sums to lattice Gaussian sums. Once the fixed polynomials have been evaluated at an interpolation node, the head can finish the numerical work there without returning to the long coefficient arrays.

The [earlier sphere preprint](https://github.com/kzoacn/math/blob/main/preprints/A-deterministic-subexponential-algorithm-for-elliptic-curve-discrete-logarithms-December-15-2026) proposed the same leading constant on multiple tapes. Here we prove the time bound for a single head and retain the dense arrays. The two papers have different space bounds. Section 1.3 discusses other approaches and the scope of the comparison. All time estimates are asymptotic.

## Reading and reproducing the work

- [English proof guide](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/proof-guide.md) and [中文导读](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/GUIDE.zh.md) explain how to follow the derivation. The [interactive comparison](https://github.com/kzoacn/math/releases/download/ec-dlog-sqrt12-v1/cost-guide.html) is a standalone HTML file in Chinese. Download it and open it locally.
- [Seven groups of checks](https://github.com/kzoacn/math/blob/main/experiments/ec-dlog-sqrt12) compare selected algebraic and numerical calculations with independent evaluations. They do not constitute a working implementation of the full algorithm.
- [Reproduction instructions](https://github.com/kzoacn/math/blob/main/scripts/ec-dlog-sqrt12) cover the paper, finite tests, Lean checks and archive generation. The [standalone supplement](https://github.com/kzoacn/math/releases/download/ec-dlog-sqrt12-v1/proof-checks.zip) contains the two new proofs, a comparison with the public specification, checks and logs.
- The [pdfLaTeX ZIP](https://github.com/kzoacn/math/releases/download/ec-dlog-sqrt12-v1/hexagon-source.zip) contains 14 files at the archive root. Its entry point is `main.tex`. [File checksums](https://github.com/kzoacn/math/blob/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/SHA256SUMS.txt) cover this directory.

## Provenance and license

Kaiyi Zhang set the research objective. OpenAI Codex contributed substantially to the algorithm design, mathematical arguments, formalization, experiments and writing. This preprint is primarily AI-generated. As of this version, no part has been both checked and understood by a human. Independent review is welcome.

The paper, TeX and accompanying notes are licensed under [CC BY 4.0](https://github.com/kzoacn/math/blob/main/LICENSES/CC-BY-4.0.txt). Code and Lean sources use the [MIT license](https://github.com/kzoacn/math/blob/main/lean/ec-dlog-sqrt12/LICENSE).

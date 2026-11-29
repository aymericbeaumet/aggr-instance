---
title: FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have
link: https://arxiv.org/abs/2609.37693
source: hnrss-org
published: 2026-11-29T06:58:25Z
updated: 2026-11-29T06:58:25Z
first_seen: 2026-11-29T11:46:57.113941161Z
authors:
- peter_d_sherman
content: extracted
html: 2026-11-29-fp64-is-all-you-want-int8-is-all-you-need-fp4-6-8-is-all.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2609.37693) [HTML (experimental)](https://arxiv.org/html/2609.37693v1)

> Abstract:Ozaki scheme II emulates FP64 matrix products with INT8 ones through residues modulo pairwise coprime moduli, and variants for FP8 and FP4 have followed. We treat these schemes as one family and pose the choice of a scheme as a combinatorial program that minimizes the number of low-precision GEMMs. Given, for each modulus, a finite set of ways to compute products modulo it from low-precision GEMMs, we find the choice of moduli and ways with the fewest GEMMs, for any format, accumulator and inner dimension, and derive lower bounds on the GEMM count over the whole family. Applied to the formats of current GPUs, the method gives the first FP6 schemes, an FP8 scheme with fewer GEMMs than any previous one, and an FP4 scheme that the bounds show needs the fewest GEMMs of any scheme in the family whose moduli lie in a stated range. Implemented on three Blackwell GPUs, the INT8, FP8 and FP4 schemes run faster than native FP64, up to 83x on B300.

|           |                                                                                                                             |
| --------- | --------------------------------------------------------------------------------------------------------------------------- |
| Comments: | 12 pages. Preliminary version; an extended version with the proofs, the search details and further measurements will follow |
| Subjects: | Distributed, Parallel, and Cluster Computing (cs.DC)                                                                        |
| Cite as:  | [arXiv:2609.37693](https://arxiv.org/abs/2609.37693) \[cs.DC\]                                                             |
|           | (or [arXiv:2609.37693v1](https://arxiv.org/abs/2609.37693v1) \[cs.DC\] for this version)                                   |
|           | [https://doi.org/10.48550/arXiv.2609.37693](https://doi.org/10.48550/arXiv.2609.37693)  arXiv-issued DOI via DataCite      |

## Submission history

From: Pratyai Mazumder \[[view email](https://arxiv.org/show-email/6a385bc1/2609.37693)\] \
 **\[v1\]** Tue, 29 Sep 2026 14:36:16 UTC (508 KB)

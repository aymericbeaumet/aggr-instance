---
title: New Collision Attacks on SHA-512 (37- and 38-step practical collisions)
link: https://eprint.iacr.org/2026/3595
source: hnrss-org
published: 2026-12-27T11:10:56Z
updated: 2026-12-27T11:10:56Z
first_seen: 2026-12-27T16:55:22.668496887Z
authors:
- quantumauditlab
labels:
- collision attack
- differential characteristic search
- message modification
- sat
- sha-512
- time-memory tradeoff
content: extracted
html: 2026-12-27-new-collision-attacks-on-sha-512-37-and-38-step-practical.html
remote_preview:
  url: https://eprint.iacr.org/img/iacrlogo.png
  alt: IACR logo
---

#### Paper 2026/3595

### [New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595.pdf)

Hongbo Yu, Tsinghua University

##### Abstract

SHA-512 is the 64-bit member of the NIST SHA-2 hash family (FIPS PUB 180-4). Evaluating collision resistance on step-reduced SHA-512 is essential for understanding its remaining security margin. Previous practical standard-IV collisions on SHA-512 reached 36 steps, while attacks on 37-, 38-, and 39-step SHA-512 remained theoretical at $2^{75.2}$, $2^{99.0}$, and about $2^{101}$ compressions. In this paper, we present the first practical standard-IV collision attacks on 37- and 38-step SHA-512, together with an improved theoretical collision attack on 39-step SHA-512. First, for 37 and 38 steps, we construct new message-difference structures that end one step earlier than previous work. We pair them with a SAT-based characteristic search that fixes early $A$-word differences to zero and controls the step-12--17 conditions at 38 steps. Second, we design dedicated message-modification and table-matching algorithms for both step counts: fast early-abort filtering on $CV\[0\]$ at 37 steps, and cache-grouped window-bitmap matching at 38 steps. These methods reduce the collision search complexity to $2^{52.39}$ compressions ($99.29\\text{ MiB}$) at 37 steps and $2^{53.58}$ compressions ($7.06\\text{ GiB}$) at 38 steps, verified by concrete colliding message pairs. Finally, for 39-step SHA-512, we extend two-word ($W\_{16}, W\_{17}$) pinning to 64-bit words by pairing a targeted SAT characteristic search with a free $A\_3$ choice and a bucketed bit-by-bit search, reducing the collision complexity to $2^{93.01}$ compressions ($40\\text{ MiB}$, zero precomputation), verified by a concrete 39-step semi-free-start collision matching the exact fixed intermediate state of our attack.

**BibTeX**

```
@misc{cryptoeprint:2026/3595,
      author = {Sitong Yuan and Hongbo Yu},
      title = {New Collision Attacks on {SHA}-512},
      howpublished = {Cryptology {ePrint} Archive, Paper 2026/3595},
      year = {2026},
      url = {https://eprint.iacr.org/2026/3595}
}
```

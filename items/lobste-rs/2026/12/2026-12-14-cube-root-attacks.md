---
title: Cube-root attacks
link: https://projectbullrun.org/statements/20261214-cuberoot.html
source: lobste-rs
published: 2026-12-14T16:12:57Z
updated: 2026-12-14T16:12:57Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- projectbullrun.org via rw-rw-rw-
labels:
- cryptography
summary: Comments
content: extracted
html: 2026-12-14-cube-root-attacks.html
---

[Daniel J. Bernstein](https://cr.yp.to/djb.html) and [Tanja Lange](https://hyperelliptic.org/tanja/), 14 December 2026

Many people appear to be panicking on the basis of a rumor that AI has figured out how to build an attack machine that would use 286 elliptic-curve computations to break any particular NIST P-256 key targeted by the attacker.

Our [“Non-uniform cracks in the concrete”](https://eprint.iacr.org/2012/318) paper from 2012 already explained how to build such a machine. However, the paper also identified multiple reasons that its machine is useless for attackers:

- The construction of the machine would involve 2170 operations, an infeasible amount of computation.
- The machine would include a table of size 286, an infeasible amount of storage.
- The attack has latency 286, an infeasible amount of time to wait.

Conventional attack machines are much faster to construct and achieve lower latency using less hardware. Asking merely about the number of computations used per key is, as our paper emphasizes, asking the wrong question.

Some commentators have noticed this 2012 paper and seem convinced that the source of rumors is simply rediscovery of the 2012 machine. Other commentators seem convinced that there are feasible attacks. NSA’s severely ambiguous dribbles of information have led to chaos, with speculation-fueled panic on one end of the spectrum and panic fatigue on the other. Many cryptographic decision-makers require public evidence as protection against mistakes and against [sabotage](https://www.eff.org/files/2014/04/09/20130905-guard-sigint_enabling.pdf), so if there is actually a feasible attack then NSA’s failure to provide evidence is slowing down important upgrades.

We do not mean to endorse overconfident statements regarding the security of NIST P-256 or of any other form of cryptography. On the contrary, for many years we have been warning the community about a variety of risks, such as software flaws, improved cryptanalysis, and quantum attacks. We already recommended more than ten years ago that developers go ahead with integrating post-quantum cryptography [into real-world systems](https://pqcrypto.eu.org/slides/32c3.pdf) as [another layer of security](https://cr.yp.to/talks/2016.02.24/slides-djb-20160224-a4.pdf), rather than relying solely on elliptic-curve cryptography. Given that Internet-wide deployment and standardization are slow processes, we recommended [starting those processes in parallel](https://pqcrypto.eu.org/slides/awacs.pdf). Deployment in Internet protocols such as SSH and TLS today is nowhere near complete but would have been in much worse state if the work had started only after standardization. NSA owes everyone an apology for [the 2021 NSA statement asking developers to delay post-quantum work](https://web.archive.org/web/20210830074805/https://media.defense.gov/2021/Aug/04/2002821837/-1/-1/1/Quantum_FAQs_20210804.PDF) for years until after standardization (“NSA does **not** recommend … implementing or using” non-standard algorithms; “quantum-resistant cryptography is no exception”).

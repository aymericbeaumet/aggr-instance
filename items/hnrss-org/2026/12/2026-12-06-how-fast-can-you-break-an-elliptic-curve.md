---
title: How fast can you break an elliptic curve?
link: https://ecdlp.live/
source: hnrss-org
published: 2026-12-06T17:44:04Z
updated: 2026-12-06T17:44:04Z
first_seen: 2026-12-07T00:05:35.715404576Z
authors:
- grittygrease
content: extracted
html: 2026-12-06-how-fast-can-you-break-an-elliptic-curve.html
remote_preview:
  url: https://ecdlp.live/og-image.png?v=6
  alt: ecdlp.live daily elliptic-curve challenge ladder across 12 prime curves (ECDLP-36 through P-384) and 6 pairing-friendly curves (SS-36 through BN254 and BLS12-381).
---

A daily speedrun and live canary tracking how fast prime and pairing-friendly elliptic curves can actually be broken, from 36-bit browser solvers to TLS, Bitcoin, Ethereum, and BLS12-381.

[Prime curves (12)](https://ecdlp.live/) [Pairing-friendly curves (6)](https://ecdlp.live/pairings)

| Curve                                            | Category                  | Work (Pollard's rho) | RFC 9380 Suite                    |
| ------------------------------------------------ | ------------------------- | -------------------- | --------------------------------- |
| [ECDLP-36](https://ecdlp.live/curve/ecdlp-36)   | Browser warm-up           | 2^18 ops             | RFC 9380 §6.6.2 SSWU              |
| [ECDLP-52](https://ecdlp.live/curve/ecdlp-52)   | Daily sprint              | 2^26 ops             | RFC 9380 §6.6.2 SSWU              |
| [ECDLP-64](https://ecdlp.live/curve/ecdlp-64)   | Daily sprint              | 2^32 ops             | RFC 9380 §6.6.2 SSWU              |
| [ECDLP-80](https://ecdlp.live/curve/ecdlp-80)   | Single-GPU marathon       | 2^40 ops             | RFC 9380 §6.6.2 SSWU              |
| [ECDLP-96](https://ecdlp.live/curve/ecdlp-96)   | Multi-GPU marathon        | 2^48 ops             | RFC 9380 §6.6.2 SSWU              |
| [secp112r1](https://ecdlp.live/curve/secp112r1) | Legacy stepping stone     | 2^56 ops             | RFC 9380 §6.6.2 SSWU              |
| [P-160](https://ecdlp.live/curve/p160)          | Legacy stepping stone     | 2^80 ops             | RFC 9380 §6.6.2 SSWU              |
| [P-192](https://ecdlp.live/curve/p192)          | Legacy stepping stone     | 2^96 ops             | RFC 9380 §6.6.2 SSWU              |
| [Ed25519](https://ecdlp.live/curve/ed25519)     | Production canary         | 2^126 ops            | RFC 9380 §8.5 Elligator 2         |
| [secp256k1](https://ecdlp.live/curve/secp256k1) | Production canary         | 2^128 ops            | RFC 9380 §8.7 SSWU + 3-isogeny    |
| [P-256](https://ecdlp.live/curve/p256)          | Production canary         | 2^128 ops            | RFC 9380 §8.2 SSWU                |
| [P-384](https://ecdlp.live/curve/p384)          | Production canary         | 2^192 ops            | RFC 9380 §8.3 SSWU                |
| [SS-36](https://ecdlp.live/curve/ss-36)         | Pairing warm-up (k=2)     | 2^18 ops             | RFC 9380 §6.6.1 SVDW              |
| [SS-52](https://ecdlp.live/curve/ss-52)         | Pairing sprint (k=2)      | 2^26 ops             | RFC 9380 §6.6.1 SVDW              |
| [SS-128](https://ecdlp.live/curve/ss-128)       | MOV bottleneck (k=2)      | \~2^42 NFS           | RFC 9380 §6.6.1 SVDW              |
| [BN-128](https://ecdlp.live/curve/bn-128)       | Pairing stepping (k=12)   | 2^64 ops             | RFC 9380 §6.6.1 SVDW              |
| [BN254](https://ecdlp.live/curve/bn254)         | Production pairing canary | \~2^100 exTNFS       | RFC 9380 §6.6.1 SVDW              |
| [BLS12-381](https://ecdlp.live/curve/bls12-381) | Production pairing canary | \~2^124 SexTNFS      | RFC 9380 §8.8.1 SSWU + 11-isogeny |

Built by [cryptography.consulting](https://cryptography.consulting) · Open-source Rust CLI: [github.com/grittygrease/ecdlp.live](https://github.com/grittygrease/ecdlp.live)

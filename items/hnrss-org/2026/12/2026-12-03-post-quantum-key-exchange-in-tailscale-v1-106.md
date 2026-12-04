---
title: Post-quantum key exchange in Tailscale v1.106
link: https://tailscale.com/blog/pqc-key-exchange
source: hnrss-org
published: 2026-12-03T18:29:02Z
updated: 2026-12-03T18:29:02Z
first_seen: 2026-12-04T09:54:19.302527607Z
authors:
- tatersolid
content: extracted
html: 2026-12-03-post-quantum-key-exchange-in-tailscale-v1-106.html
remote_preview:
  url: https://tailscale.com/api/og-image?id=4f245bf4-557c-4ebe-8571-b3d8be246abe
---

On Dec. 2, 2026, the National Security Agency (NSA) advised operators and vendors of US national security systems to [accelerate their transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) (PQC). The NSA stated that frontier AI labs privately disclosed “recent discoveries that impact the security of some cryptographic systems currently in use.” The release did not say which cryptography is affected.

The NSA’s statement builds on a general recommendation that has been in place for at least a decade: transition away from [RSA](https://en.wikipedia.org/wiki/RSA_cryptosystem) and [elliptic-curve](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography) cryptography and toward PQC, by the end of 2030.

Tailscale began executing a transition to PQC earlier this year, and it remains a top priority.

## [Hybrid handshakes, starting with v1.106](https://tailscale.com/blog/pqc-key-exchange#hybrid-handshakes-starting-with-v1106)

This week’s Tailscale client release ([v1.106](https://tailscale.com/changelog#2026-12-02)) introduces the first step of that transition: a protocol change that protects our users’ traffic against “[harvest now, decrypt later](https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later)” attacks. We have worked with cryptographer [Deirdre Connolly](https://selkiecryptography.com/) to review this protocol change.

Two devices that run version 1.106 or later automatically use a hybrid handshake when establishing a tunnel between them. In addition to the cryptographic operations done in standard WireGuard®, the handshake adds an ephemeral [ML-KEM-768](https://csrc.nist.gov/pubs/fips/203/final) key agreement step. This hybrid approach is similar to the strategy taken by major web browsers and service providers to provide PQC protection within the context of Transport Layer Security (TLS). The resulting encryption keys remain safe as long as *either* WireGuard or ML-KEM-768 is immune to cryptographic attack. If either device runs an earlier version, the connection falls back to the standard WireGuard handshake.

The goal is to protect past traffic from future attacks against WireGuard’s cryptography. Any attacker would have to break both WireGuard and ML-KEM-768 to recover keys from traffic recorded from updated Tailscale clients.

## [More PQC work to follow](https://tailscale.com/blog/pqc-key-exchange#more-pqc-work-to-follow)

This is the first concrete step of our PQC transition, which will continue into the next year.

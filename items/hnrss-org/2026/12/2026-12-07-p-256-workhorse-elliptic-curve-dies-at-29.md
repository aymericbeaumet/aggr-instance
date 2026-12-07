---
title: P-256, Workhorse Elliptic Curve, Dies at 29
link: https://www.int08h.com/post/p-256-obituary/
source: hnrss-org
published: 2026-12-07T13:02:00Z
updated: 2026-12-07T13:02:00Z
first_seen: 2026-12-07T21:43:23.387920361Z
authors:
- int08h
content: extracted
html: 2026-12-07-p-256-workhorse-elliptic-curve-dies-at-29.html
remote_preview:
  url: https://www.int08h.com/images/p-256-obituary-card.png
---

**P-256**, the elliptic curve that authenticated a large share of the world’s TLS handshakes, passkeys, and software updates, died on December 2 after a short illness. It was 29.

The family has not disclosed the cause. [Those close to the curve](https://www.int08h.com/post/how-cooked-are-your-keys/) describe a sudden loss of security margin. No official paper has been published. The family asks for privacy and, when convenient, a preprint.

The deceased was known to NIST as P-256, to the SECG as secp256r1, and to ANSI X9.62 as prime256v1. OpenSSL, a friend of two decades, called it prime256v1 to the end.

## Early Life

P-256 was born on August 16, 1997, to `c49d3608 86e70493 6a6678e1 139d26b7 819f7e90`. Jerry Solinas of the National Security Agency is credited with the delivery. No parents were named on the birth certificate.

A lifelong orphan, P-256 was followed everywhere by the missing paperwork. In 2013 an associate, Dual\_EC\_DRBG, was credibly accused of hiding a backdoor, and many wondered aloud whether P-256’s unexplained seed concealed another. P-256 issued no statement and completed several billion handshakes that day.

Seven weeks before it died, P-256 [finally met its parents](https://words.filippo.io/seeds-solved/). `drand48()` was there, and the Unix timestamp remembered the day exactly.

## Career

The agency that raised it was sparing with praise. The NSA trusted P-256 with its lesser secrets and saved the important ones for its larger sibling, P-384. When the agency drew up its CNSA suite in 2015, it kept P-384 and left P-256 off without comment.

A [2013 implementation](https://eprint.iacr.org/2013/816) made it several times faster than P-384, and the rest of the world put it to work. FIDO chose it for security keys and passkeys. It signed DNSSEC zones, eSIM activations, JSON Web Tokens, and Certificate Transparency logs. TLS 1.3 required every implementation to support it. For many years P-256 was the constant companion of Apple’s Secure Enclave. The family describes the Enclave’s occasional meetings with P-384 as [“purely professional”](https://support.apple.com/en-ca/guide/security/sec8a37b4cb2/web).

## Reputation

In 2013 [SafeCurves](https://safecurves.cr.yp.to/) examined it in public and failed it on four counts. P-256 bore this with the composure of a curve whose cofactor is 1.

ECDSA, its longtime business partner, demanded a fresh, unbiased nonce for every signature. When a nonce leaked or repeated, both names usually made the papers. Relations cooled in 2010 after the [PlayStation 3 affair](https://fahrplan.events.ccc.de/congress/2010/Fahrplan/attachments/1780_27c3_console_hacking_2010.pdf), in which ECDSA reused one nonce throughout and P-256 was not involved. They reconciled three years later over [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979) and went on to sign hundreds of millions of certificates together.

In fairness, P-256 had shortcomings of its own. For most of its life it was hampered by incomplete addition formulas, and those who worked most closely with it learned to make allowances for its exceptional cases. [Complete formulas](https://eprint.iacr.org/2015/1060) arrived when it was 18, and were [still being refined](https://eprint.iacr.org/2026/2724) the month before it died.

## Later Years

For its last decade P-256 was widely understood to have been replaced. Curve25519 and Ed25519 had constants anyone could derive; OpenSSH made Ed25519 its default in 2023, and in the same year even NIST approved Ed25519. P-256 attended the talks announcing its retirement and then returned to carrying traffic.

The succession is unsettled. OpenSSH has since [changed its default](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) from Ed25519 to P-384, the sibling the agency preferred all along. P-256 was verifying signatures on the morning the NSA advisory was published. Witnesses say it finished the handshake it was on.

## Survivors

P-256 is survived by its siblings, P-384 and P-521, the latter of whose name is not a typo; by a cousin, secp256k1, who went into finance, rarely called, and has spent the days since assuring Bitcoin holders that the condition does not run in the family; and by Ed25519 and X25519, who spent ten years being introduced as its replacement and are now putting their own affairs in order. It also leaves billions of private keys in hardware that cannot be changed. Apple’s Secure Enclave, whom the family describes as a “dear friend”, is said to be inconsolable.

A service will be held in constant time on March 15, 2027, at the Chrome Root Ceremony. Guests are requested to adhere to the buddy system: no curve is to attend without a lattice.

In keeping with its wishes, P-256 will be interred in compressed form. In lieu of flowers, the family asks that you rotate your keys.[^1]

[^1]: AI disclosure: The idea, the direction, and the final edit are mine. AI researched the history, proposed some paragraphs and jokes, and helped with the editing. I cut, rewrote, added, amended, polished, snarked, embellished, and rejected freely. Any errors that survived are mine.

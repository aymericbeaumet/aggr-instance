---
title: Yes, P-256 is probably cooked
link: https://www.int08h.com/post/how-cooked-are-your-keys/
source: hnrss-org
published: 2026-12-05T17:37:21Z
updated: 2026-12-05T17:37:21Z
first_seen: 2026-12-06T00:53:44.837535967Z
authors:
- int08h
content: extracted
html: 2026-12-05-yes-p-256-is-probably-cooked.html
remote_preview:
  url: http://localhost:1313/images/prince_tweet.png
---

There was a LOT to take in this week in cryptography. I’ve put together [a timeline below](https://www.int08h.com/post/how-cooked-are-your-keys/#section-2).

Reading between the lines, the consensus is that P-256 probably offers significantly less than the 128 bits of security we’ve counted on. We don’t know how far that weakness extends. What about other curves? What about ECC goodies like FROST, VOPRFs, VRFs, BLS signatures, and pairings?

Be sure to read the other responses from around the net: see [Appendix 1](https://www.int08h.com/post/how-cooked-are-your-keys/#more-responses).

## How badly is P-256 cooked?

*No idea*. No public paper spells out what’s happening to P-256 (or elliptic curves in general). So far, we have hints and secondhand reports. In **Part 2** (sorry, this is Part 1), I’ll model the cookage under a few different scenarios.[^1]

First, let’s recap the week’s excitement.

## What kicked this all off?

Enough people have covered “December 2 Doom Day” and the NSA’s newfound love of hybrid post-quantum and classical systems, so I’ll skip the recap.

There are still a few developments worth pointing out:

## November 30: “OpenAI Tells Researchers to Steer Clear of Cryptography-Breaking Math”

On November 30, 2026, Stephanie Palazzolo and Amir Efrati published [this gem in *The Information*](https://www.theinformation.com/articles/openai-tells-researchers-steer-clear-cryptography-breaking-math).

> OpenAI Chief Research Officer Mark Chen recently told researchers at the ChatGPT maker to stop using the company’s AI to solve mathematical or algorithmic problems that might break cryptography, … Chen told employees the company needed to “tread carefully,” as a breakthrough involving encryption could “melt the internet” even more than recent vulnerabilities that numerous websites have scrambled to fix, He warned researchers about using AI, including models available only to OpenAI employees, to conduct research in fields important to protecting information, including **integer factorization**, **discrete logarithms**, **lattice problems** and **Boolean satisfiability** …

*(Emphasis mine)*

## December 2: Matthew Prince weighs in and makes us more scared

[![Figure 1. Matthew Prince, Cloudflare’s co-founder and CEO. (source)](https://www.int08h.com/images/prince_tweet.png)](https://www.int08h.com/images/prince_tweet.png)

Figure 1. Matthew Prince, Cloudflare’s co-founder and CEO. ([source](https://x.com/eastdakota/status/2128329678633287903))

You caught the juicy part, right? **“…maybe more appropriately called post-AI…standards”**.

We were promised a quantum apocalypse. Instead, AI showed up and marked 2^128 down to 2^64. Some restrictions may apply.

## December 2: The internet piles on

All your internet friends issue the same joint statement on post-quantum cryptography: [Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography), [OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/), [Google](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/), [Amazon](https://aws.amazon.com/blogs/security/accelerating-the-adoption-of-post-quantum-cryptography/), and [Cloudflare](https://x.com/Cloudflare/status/2128331729010115041).

How *cute*. They’re *really* on the same page for once.

## December 3: Bruce Schneier tries to calm us down and somehow makes it worse

In [his post on the NSA advisory](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html), Bruce pulls together a few reassuring updates. Then he adds this:

> I just heard from a reliable source that ECC P-256 was broken. (Remember that cryptographers have a different definition of “broken” than normal people do.) I don’t know the details (and they matter), but other things are safe (for now). So that matches the collective hunches of the cryptographers.

Bruce is entirely correct: there is a big difference between a “big-B Break” and a “little-b break”; see this footnote.[^2]

## What does this all point to?

## What’s coming?

You couldn’t have missed the past month’s unrelenting AI progress on Math’s decades-long hard problems.

Well, *it’s our turn*. Any self-imposed [pause on crypto research](https://www.int08h.com/post/how-cooked-are-your-keys/#crypto-pause) will be temporary. The question is: what structure results? Past vibes were not good:

- In the 1980s, the NSA [sought a standing committee](https://files.eric.ed.gov/fulltext/ED202438.pdf) for pre-publication/censorship of cryptographic academic manuscripts.
- In the 1990s, the U.S. treated strong encryption software as a munition, and Phil Zimmermann spent three years under federal investigation after PGP spread overseas. Before the [rules eased in 2000](https://www.govinfo.gov/content/pkg/FR-2000-01-14/pdf/00-983.pdf), Phil Karn found the perfect illustration of their absurdity: he could export the *book* version of Bruce Schneier’s *Applied Cryptography*, but he needed a license to send [the same code on a floppy disk](https://w2.eff.org/Privacy/Crypto_export/Karn_Schneier_export_case/).

The new joint announcements seem like good news. They point to a pragmatic relationship between the NSA and the AI community. But they still admit potential self-censorship/throttling between the two. We’ll see.

## Specific to the past week

I suspect we’re seeing crisis communications ahead of news that’s going to be hard to explain outside the technical community. Whatever the technical details turn out to be, I’d bet on a three-word headline: *“AI breaks encryption”*.

P-256 is the only curve named consistently so far; one anonymous source [also named Curve25519](https://www.int08h.com/post/how-cooked-are-your-keys/#more-responses). The question I wonder is: what else do you have to give the attack besides the public key? If the answer is “a pile of signatures from one device,” that’s one story. If it’s “a giant precomputed table we built once,” that’s another. If it’s “nothing, and it works on Curve25519 and pairings too,” head for the bunkers.

As Bruce says, *“Attacks always get better, they never get worse.”* The wildcard? Is AI doing to Cryptography what it’s done to Math: *decades of progress in a year or two*? Is this the beginning for us?

## Appendix 1: Other responses to this conundrum

| Date (2026) | Source                                                                                                                                                         | Takeaway                                                                                                                                                                                           |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dec 2       | [Filippo Valsorda](https://words.filippo.io/nsa-advisory/)                                                                                                    | Valsorda reads the advisory as evidence that classical attacks may have weakened P-256 and Curve25519. He urges a faster move to ML-KEM and ML-DSA.                                                |
| Dec 2       | [Nadim Kobeissi](https://x.com/kaepora/status/2128257041261043889) / [Symbolic Software](https://symbolic.software/blog/2026-12-02-post-quantum-transition/) | The NSA dropped P-256 from its suite a decade ago. Its omission alone is weak evidence of a new break.                                                                                             |
| Dec 3       | [Chrome Security Team](https://blog.google/security/keeping-https-connections-safe-in-chrome/)                                                                | Chrome plans to distrust P-256 CA keys on March 15, 2027. It also encourages sites to replace their own P-256 keys.                                                                                |
| Dec 3       | [UK NCSC briefing, via The Record](https://therecord.media/uk-cryptography-cyber-encryption)                                                                  | The NCSC confirmed a separate discovery affecting cryptography already in use. It distinguished that finding from Anthropic’s published lattice research and did not name the affected algorithms. |
| Dec 3       | [Let’s Encrypt](https://letsencrypt.org/2026/12/03/crypto-algorithms)                                                                                         | Let’s Encrypt recommends P-384 and RSA-3072 as client defaults and aims to offer ML-DSA Merkle Tree Certificates in early February 2027.                                                           |
| Dec 3       | [NBC News, via Yahoo](https://tech.yahoo.com/cybersecurity/articles/not-ignore-tech-giants-issue-083451900.html)                                              | An anonymous source named both P-256 and Curve25519, saying the research shortened the expected timeline for attacks.                                                                              |
| Dec 3       | [Steven Bellovin](https://www.cs.columbia.edu/~smb/blog/2026-12/2026-12-03.html)                                                                              | Some national-security secrets must stay secret for 75 years. That helps explain the NSA’s urgency even while attack costs remain unknown.                                                         |
| Dec 3       | [OpenSSH](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)                                                        | OpenSSH changed the default for new keys generated by `ssh-keygen` from Ed25519 to ECDSA on P-384.                                                                                                 |
| Dec 4       | [Nick Rogers](https://deadneurons.substack.com/p/interpreting-the-nsa-advisory)                                                                               | Rogers identifies roughly 256-bit subgroup orders as a common thread. His estimate of `2^64` to `2^85` operations is conjectural.                                                                  |

## Appendix 2: While the NSA was futzing around, the tech industry shipped

Hybrids *everywhere*. Companies shipped them early and kept updating them as the field evolved.

| When        | System                                                                                                                                                     | Hybrid deployed                                                                                                                                                                                                                         |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2021–25     | [OpenSSH](https://www.openssh.org/pq.html) / [GitHub](https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/) | OpenSSH shipped X25519 + NTRU Prime in 2021, made it the default in 2022, and switched the default to X25519 + ML-KEM-768 in 2025. GitHub deployed the NTRU Prime hybrid in 2025.                                                       |
| 2022–26     | [Cloudflare, Chrome, Firefox](https://blog.cloudflare.com/pq-2025/)                                                                                       | Hybrid TLS became a Cloudflare default in 2022 and a browser default in 2024. By 2026, hybrid ML-KEM protected [about 70% of browser traffic reaching Cloudflare](https://blog.cloudflare.com/post-quantum-visibility/).               |
| 2022–26     | [AWS](https://aws.amazon.com/security/post-quantum-cryptography/)                                                                                         | KMS and ACM offered [opt-in ECDH + Kyber, BIKE, or SIKE](https://aws.amazon.com/about-aws/whats-new/2022/03/aws-kms-acm-support-latest-hybrid-post-quantum-tls-ciphers/) in 2022. ECDH + ML-KEM later reached S3, IAM, and CloudFront. |
| 2022–25     | [Mullvad VPN](https://mullvad.net/en/help/quantum-resistant-tunnels-with-wireguard)                                                                       | Added a PQ-derived preshared key to WireGuard. The 2022 beta became a desktop default by 2025, using Classic McEliece + ML-KEM.                                                                                                         |
| 2023, 2025  | Signal                                                                                                                                                     | [PQXDH](https://signal.org/blog/pqxdh/) combined X25519 + Kyber for new chats in 2023. The [Triple Ratchet](https://signal.org/blog/spqr/) rollout added PQ rekeying during conversations in 2025.                                    |
| Mar 2024    | [Apple iMessage](https://security.apple.com/blog/imessage-pq3/)                                                                                           | PQ3 shipped in iOS 17.4 with P-256 + Kyber-1024 at setup and Kyber-768 for periodic rekeying. Authentication remained ECDSA.                                                                                                            |
| By May 2024 | [Meta](https://engineering.fb.com/2024/05/22/security/post-quantum-readiness-tls-pqr-meta/)                                                               | X25519 + Kyber protected most internal service traffic.                                                                                                                                                                                 |
| May 2024    | [Zoom Meetings](https://news.zoom.com/post-quantum-e2ee/)                                                                                                 | Shipped X25519 + Kyber768 for end-to-end encrypted meetings when all participants used compatible clients.                                                                                                                              |

## AI Disclosure

I wrote all the words.

AI was used to help locate references, to check facts, and to assemble the Appendix tables. I used AI for light editing (typos, word choice, tighter phrasing).

The conclusions (correct, stupid, or brilliant) are mine alone.

[^1]: And why does P-384 seem to be holding up? [Koblitz and Menezes were asking a version of that question in 2015](https://eprint.iacr.org/2015/1018.pdf#page=11).

[^2]: He’s absolutely right about distinguishing the specifics of a “break”:

    - A little-b “break” might cut work from `2^128` operations to `2^98`. That’s a billionfold speedup. It’s **bad**, but it still leaves us time to move to something better. Hopefully.
    - A big-B “Break” is like what happened to the SIKE PQ candidate. It was designed at the highest NIST quantum computer resistance level (~`2^256`), but apparently nobody told the [laptop that broke it in 2 hours](https://www.fox-it.com/nl/research/implementing-the-castryck-decru-sidh-key-recovery-attack-in-sagemath/).

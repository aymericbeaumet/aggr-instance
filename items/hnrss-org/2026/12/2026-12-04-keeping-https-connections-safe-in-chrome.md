---
title: Keeping HTTPS Connections Safe in Chrome
link: https://blog.google/security/keeping-https-connections-safe-in-chrome/
source: hnrss-org
published: 2026-12-04T05:16:56Z
updated: 2026-12-04T05:16:56Z
first_seen: 2026-12-04T09:54:19.302527607Z
authors:
- arwt
content: extracted
html: 2026-12-04-keeping-https-connections-safe-in-chrome.html
remote_preview:
  url: https://blog.google/static/blogv2/images/google-1000x1000.png?version=pr20261202-2024
---

Chrome has been making substantial progress towards advancing [PQC](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/) across the web for over a [decade](https://security.googleblog.com/2016/07/experimenting-with-post-quantum.html), and is working to shift the ecosystem at a further accelerated pace to reflect increased urgency.

As of March 15, 2027, Chrome intends to stop trusting Certification Authority (CA) keys using ECDSA P-256 (secp256r1). Websites whose certificates chain to a P-256 CA will need a new certificate to stay trusted by default in Chrome. The new certificate must be issued by a CA that does not use an ECDSA P-256 key, ideally one that is [CNSA 1.0 compliant](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF). After that date, Chrome will display a full-page interstitial to users visiting sites using TLS certificates that chain to an ECDSA P-256 CA.

We’ve communicated with all CAs using impacted keys. Website operators can check if any certificate in their chain has an ECDSA P-256 CA key. If so, they should work with their CA or hosting provider to acquire and install a replacement certificate before March 15, 2027. We strongly encourage website operators to migrate their own server's keys away from ECDSA P-256, and to adopt [hybrid ML-KEM key agreement](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html) (X25519MLKEM768) to ensure your website's traffic is secure from emerging attacks.

Full migration to PQC for the web will require support for post-quantum authentication via [Merkle Tree Certificates (MTCs)](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/). As [previously announced](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/), Chrome will support MTCs and is working with CAs to ensure availability very early next year, and interop testing is already [underway](https://googlechrome.github.io/chromerootprogram/cqrp/testing/). Most other major browsers have also announced support for MTCs.

This plan reflects Chrome's commitment to keep users safe by default.

Posted in:

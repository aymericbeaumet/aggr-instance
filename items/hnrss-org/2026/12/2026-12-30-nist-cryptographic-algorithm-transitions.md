---
title: NIST – Cryptographic Algorithm Transitions
link: https://csrc.nist.gov/projects/crypto-transitions
source: hnrss-org
published: 2026-12-30T22:47:32Z
updated: 2026-12-30T22:47:32Z
first_seen: 2026-12-31T01:54:08.833700093Z
authors:
- jacobedawson
content: extracted
html: 2026-12-30-nist-cryptographic-algorithm-transitions.html
remote_preview:
  url: https://csrc.nist.gov/dist/uswds/img/us_flag_small.png
---

### Overview

NIST approves cryptographic algorithms, key sizes and other parameters for specific uses, and sets the dates when an approval ends. This page gives the current status of each algorithm and the dates when its status changes, so that organizations can see which algorithms to replace and when. NIST will update this page as it assesses new research results and risks. The statuses and dates on this page supersede the transition guidelines in SP 800-131A and NIST IR 8547.

Continued progress toward a cryptanalytically relevant quantum computer, along with cryptanalytic advances recently disclosed by U.S. frontier SI labs that affect traditional public-key algorithms, has made the migration to post-quantum cryptography (PQC) more urgent. Executive Order 14412, [Securing the Nation Against Advanced Cryptographic Attacks](https://www.federalregister.gov/documents/2026/06/25/2026-12909/securing-the-nation-against-advanced-cryptographic-attacks), calls for urgent migration to PQC. NIST has assessed the recent research and remains confident in the security of its PQC standards. NIST is therefore accelerating the transition from quantum-vulnerable public-key algorithms, such as RSA and elliptic-curve cryptography, to ML-KEM (FIPS 203), ML-DSA (FIPS 204) and SLH-DSA (FIPS 205):

- **Now:** elliptic-curve cryptography on curves smaller than 384 bits, including P-256 and Ed25519, is deprecated. NIST recommends migrating off these curves now. Finite-field Diffie-Hellman and MQV with FIPS 186-type parameters are disallowed.
- **After December 31, 2027:** those elliptic curves are disallowed. The only exception is legacy use: verifying signatures and recomputing keys for information that is already protected.
- **After December 31, 2028:** other quantum-vulnerable public-key algorithms, such as RSA and elliptic-curve cryptography on P-384 and larger curves, are deprecated.
- **After December 31, 2032:** quantum-vulnerable public-key algorithms are planned to be generally disallowed.

##### [View the Full Algorithm Transition Timelines](https://csrc.nist.gov/projects/crypto-transitions/timelines)

Created December 23, 2026, Updated December 30, 2026

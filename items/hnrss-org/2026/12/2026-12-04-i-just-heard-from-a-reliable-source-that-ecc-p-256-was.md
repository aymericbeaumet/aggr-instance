---
title: I just heard from a reliable source that ECC P-256 was broken
link: https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html
source: hnrss-org
published: 2026-12-04T21:25:29Z
updated: 2026-12-04T21:25:29Z
first_seen: 2026-12-05T01:42:56.675828167Z
authors:
- arto
labels:
- algorithms
- cryptography
- encryption
- nsa
- quantum cryptography
content: extracted
html: 2026-12-04-i-just-heard-from-a-reliable-source-that-ecc-p-256-was.html
remote_preview:
  url: https://www.schneier.com/wp-content/uploads/2019/10/rss-32px.png
  alt: Atom
---

The NSA just published a [press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)—”NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems”:

> Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use. This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information. NSS, critical infrastructure, and nearly every other facet of modern technology depend on cryptography for secure communications and trusted systems. Adversaries are already collecting encrypted information to decrypt once the capabilities become available.

This surprised me. The post-quantum algorithms we have are all relatively new, and therefore far less cryptographically studied. That implies that they are more vulnerable to AI cryptanalysis, and not safer alternatives.

I think the answer is in [another](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) NSA release, talking about what to prioritize:

> Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).

This implies a break to elliptic curve systems. Almost certainly not a break that exposes operational systems, but one that significantly weakens the current parameters. (Remember that cryptographers have very different definitions of “broken” than regular people do. We think an algorithm is broken is if it weaker than expected, not if it can expose operational systems.)

Some [commentary](https://words.filippo.io/nsa-advisory/):

> They are *explicitly* calling out the P-256 elliptic curve (by exclusion), and Ed25519 (which is the only EdDSA in the NIST specifications). This implicates X25519/Curve25519/Ed25519 along with P-256.
>
> They are not calling out RSA.
>
> “DSA” and “deprecated Diffie-Hellman groups” mean finite field DSA and DH, which you already should not be doing and that are essentially gone from the TLS, WebPKI, and SSH ecosystems.
>
> “Pairing-based cryptography” is preponderantly done over curves with ~256-bit prime subgroup order, so it’s another hint we lost 256-bit ECC specifically. (Don’t be confused by BLS12-381’s name, its group order is 255 bits.)
>
> > If needing a hybrid key exchange, configure according to IETF RFC 10024 specifications.
>
> The NSA wants you to move to PQC i*n such a rush* that it’s saying explicitly, against all its previous recommendations, that you can use the X25519MLKEM768 hybrid key exchange since it’s the most widely available solution.

Something’s going to drop.

EDITED TO ADD: [News](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption) [articles](https://www.nytimes.com/2026/12/03/business/cybersecurity-encryption-ai-nsa.html).

CISA released a [statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) that tries to dial back any panic:

> Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography. However, with the rapid evolution of SI and the tremendous capabilities being developed, it is incumbent upon industry and the government to work together to expeditiously upgrade our digital infrastructure and cybersecurity capabilities, with the interests of the American people front of mind.

There’s also a short [joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle:

> We strongly support the [guidance issued?](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet.

I don’t think the [panicked](https://x.com/eastdakota/status/2128329678633287903) [statements](https://www.forbes.com/sites/barrycollins/2026/12/03/panic-dont-panic-big-techs-mixed-messaging-on-cryptography-crisis/) are warranted, but this seems real and important. The NSA does not make these sorts of statements lightly.

EDITED TO ADD: OpenAI is telling its AI researchers to [stop](https://www.theinformation.com/articles/openai-tells-researchers-steer-clear-cryptography-breaking-math) [doing](https://archive.ph/NgmHY) cryptography. That’ll help for a few months, until the open-source models catch up in capabilities.

EDITED TO ADD: I just heard from a reliable source that ECC P-256 was broken. (Remember that cryptographers have a different definition of “broken” than normal people do.) I don’t know the details (and they matter), but other things are safe (for now). So that matches the collective hunches of the cryptographers.

Tags: [algorithms](https://www.schneier.com/tag/algorithms/), [cryptography](https://www.schneier.com/tag/cryptography/), [encryption](https://www.schneier.com/tag/encryption/), [NSA](https://www.schneier.com/tag/nsa/), [quantum cryptography](https://www.schneier.com/tag/quantum-cryptography/)

[Posted on December 3, 2026 at 7:25 AM](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) • [54 Comments](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html#comments)

Sidebar photo of Bruce Schneier by Joe MacInnis.

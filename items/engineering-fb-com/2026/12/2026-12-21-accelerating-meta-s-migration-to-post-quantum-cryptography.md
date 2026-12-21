---
title: Accelerating Meta’s Migration to Post-Quantum Cryptography
link: https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/
source: engineering-fb-com
published: 2026-12-21T17:00:08Z
updated: 2026-12-21T17:00:08Z
first_seen: 2026-12-21T22:56:50.768617745Z
labels:
- security & privacy
summary: We are accelerating our transition from classical-only public-key cryptography to vetted post-quantum protection. Recent AI-assisted cryptanalysis has made progress on the estimated security margins of current encryption standards, and it makes sense for us to accelerate our transition in order to make sure our systems and users are secure for the long term. We plan [...] Read More... The post Accelerating Meta’s Migration to Post-Quantum Cryptography appeared first on Engineering at Meta.
content: extracted
html: 2026-12-21-accelerating-meta-s-migration-to-post-quantum-cryptography.html
remote_preview:
  url: https://engineering.fb.com/wp-content/uploads/2026/12/Acclerating-Post-Quantum-Cryptography-Migration-1.png
---

- We are accelerating our transition from classical-only public-key cryptography to vetted post-quantum protection.
- Recent AI-assisted cryptanalysis has made progress on the estimated security margins of current encryption standards, and it makes sense for us to accelerate our transition in order to make sure our systems and users are secure for the long term. We plan to complete our planned mitigations by the end of 2027, focusing on critical systems and products immediately.
- Teams had already begun upgrading protection for our services. For example, the connection between our apps and our messaging servers on WhatsApp already uses hybrid post-quantum protection at the transport layer, safeguarding against store now, decrypt later (SNDL) attacks. We’ve also begun rolling out hybrid post-quantum protection in WhatsApp’s end-to-end encryption.
- Our approach builds on [post-quantum cryptograph (PQC) migration work already well underway](https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/). Those foundations now make it possible to increase the pace.
- Moving faster means addressing authentication alongside encryption, preventing new classical-only dependencies, and testing the complete security path with our product and infrastructure partners across Meta.

## Why We Are Accelerating

Public-key cryptography performs two important jobs. It helps establish the secrets used to encrypt data, and it helps verify identities and signatures. It’s suspected that, someday, a sufficiently capable quantum computer will be able to break the classical public-key algorithms that perform these jobs. That’s why [we began working on PQC years ago](https://engineering.fb.com/2024/05/22/security/post-quantum-readiness-tls-pqr-meta/).

That work has become more urgent. Recently, AI labs have made significant progress regarding the understanding of the compute cost to break these systems, reducing the security margin of deployed standard cryptographic algorithms. While this doesn’t mean such strategies can currently break encryption, these things combined represent a reason to revisit how much time we allow for migration, rather than treating a distant quantum milestone as the only trigger for action.

The recent [joint statement from ONCD, NSA, and CISA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) and our [joint industry statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) acknowledge the need to accelerate migration to PQC, while the [joint Anthropic-OpenAI statement](https://openai.com/index/joint-statement-recent-advances-cryptography/) acknowledged discoveries affecting “some cryptography currently in use” and calls for faster modernization. According to ONCD, NSA, and CISA, these issues “do not present an immediate and widespread threat to that cryptography.” Our migration direction remains the same: to use [NIST-standardized PQC](https://csrc.nist.gov/projects/post-quantum-cryptography) through reviewed hybrid implementations. ML-KEM helps establish encryption keys; ML-DSA provides digital signatures.

The [independent CIRG assessment of Anthropic’s lattice research](https://cirg.org/statements/1/) finds that the reported quantum attack is impractical at current ML-KEM and ML-DSA parameters and recommends continuing migration. The lesson is to keep deploying vetted protections in hybrid fashion while maintaining the ability to replace components easily through crypto agility best practices as research evolves.

## Encryption and Authentication Both Need Attention

Encryption has been our priority until now because an attacker can collect encrypted traffic today and try to decrypt it later, in an attack known as a store now, decrypt later (SNDL) attack. That exposure cannot be undone simply by upgrading the system after the data has been recorded.

The recent developments indicate that authentication needs immediate work as well. Certificates, credentials, and software signatures tell systems whom to trust and which actions or updates to accept. A hybrid encrypted connection can still rely on a classical-only certificate. Protecting the exchange of an encryption key does not automatically protect the identity at the other end.

We plan to bring signature and trust-system migration forward alongside encryption. Long-lived hardware deserves particular attention: A trust anchor embedded in a device can be much harder to change than a library in a service. Certificate authorities, hardware-backed signing, software delivery, and recovery mechanisms also have shared dependencies that must be addressed early.

## Why Hybrids and Agility Remain Central

The recent advances in AI-assisted cryptanalysis are a reminder that confidence in any one algorithm can change faster than expected. A reviewed hybrid combines classical and post-quantum algorithms so protection can survive while at least one component remains secure against the attacker. For composite signatures, both components must be verified. Where a use case cannot support a hybrid, as may be the case for some PKI deployments, using a post-quantum algorithm on its own can be the right path.

Hybrids help us withstand a weakening of one algorithm. Agility helps us act on it. Cryptographic agility means designing systems so algorithms can change without rebuilding the entire application. Shared APIs, versioned formats, compatible consumers, and managed key rotation help make that possible. That flexibility also lets us adopt algorithms based on different mathematical foundations, including HQC, a non-lattice key-establishment scheme selected by NIST for ongoing standardization, and SLH-DSA, a standardized hash-based signature scheme.

## What Makes a Faster Migration Possible

Over the past several years, our cryptography, developer infrastructure, and product teams have built tools that make this migration practical at Meta’s scale. Teams can find what needs to change, adopt a reviewed implementation, and see whether the new protection is actually in use.

**PQC inventory:** Our PQC inventory scans our codebase daily for new uses of RSA and elliptic-curve cryptography. It can turn actionable findings into migration tasks for the teams that own the code. Each task points to the code that needs to change and, where a managed replacement is available, explains how to switch to a vetted hybrid implementation. Our inventory shows where cryptography appears in our code, while our previously reported [cryptographic monitoring](https://engineering.fb.com/2024/11/12/security/how-meta-built-large-scale-cryptographic-monitoring/) shows how it’s used in production. Together, they give us a clearer picture of what still needs to migrate.

**Post-quantum defaults for new keys:** When teams create a new asymmetric key for public-key encryption or signing in our internal key store, the standard setup now selects a reviewed hybrid by default. Teams don’t have to opt in or choose an algorithm themselves.

**Hardening all systems:** Some systems can’t make the switch to hybrid PQC immediately. A browser, hardware module, or partner service may not yet support the replacement. Where it makes sense, we’re moving those systems from smaller elliptic curves such as P-256 to larger ones such as P-384. That raises the compute cost of known classical attacks, but it is not considered a long-term solution.

**Algorithm changes during key rotation:** For supported uses, teams can switch algorithms through the same workflow they use to rotate a key, rather than building a separate rollout. They can try the new key on selected callers before switching everyone over.

**Post-quantum guidance in coding agents and code review:** AI-assisted coding agents are equipped with PQC guidance while developing new systems, while code reviewers flag new classical-only public-key cryptography when a change is submitted for review. They point engineers to managed hybrid post-quantum alternatives and, where applicable, suggest code changes and explain how to make the switch.

**Hybrid post-quantum protection already in production**: We’ve reviewed existing classical public-key cryptography in use and set a phased migration plan based on exploitation risk, irreversible harm, and dependencies. Teams are now upgrading the services that encrypt, decrypt, sign, or verify with those keys so they can adopt vetted hybrid protection and retire the classical-only paths it replaces. For example, the connection between our apps and our messaging servers on WhatsApp already uses hybrid post-quantum protection at the transport layer, safeguarding against SNDL attacks. We’ve also begun rolling out hybrid post-quantum protection in WhatsApp’s end-to-end encryption, starting with one-to-one messages on mobile and web, with more surfaces and platforms to follow in the first half of 2027.

## A Long-Term Model to Protect Our Services

Enabling PQC is only the first milestone in a phased approach for protecting the systems and services that we provide. And Meta is only part of the digital infrastructure that enables our modern lives.

We’ll continue working with standards bodies and industry partners to unblock adoption and make hybrid post-quantum protection easier to deploy. That includes our work with the [Linux Foundation’s Post-Quantum Cryptography Alliance (PQCA)](https://pqca.org/), which Meta has sponsored since 2024.

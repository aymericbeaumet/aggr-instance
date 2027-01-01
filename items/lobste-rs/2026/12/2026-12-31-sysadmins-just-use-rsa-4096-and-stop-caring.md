---
title: 'Sysadmins: Just use RSA-4096 and stop caring'
link: https://just-use-rsa-4096-and-stop-caring.com/
source: lobste-rs
published: 2026-12-31T16:04:45Z
updated: 2026-12-31T16:04:45Z
first_seen: 2027-01-01T20:25:11.738412999Z
authors:
- just-use-rsa-4096-and-stop-caring.com via FedericoSchonborn
labels:
- cryptography
- security
summary: Comments
content: extracted
html: 2026-12-31-sysadmins-just-use-rsa-4096-and-stop-caring.html
---

## The NSA is not your cryptographer.

The [National Security Agency](https://www.nsa.gov/) is in the business of both securing communications and breaking them, which are conflicting objectives.

Perhaps you should consider that before treating its cryptographic recommendations as gospel.

## Have we already forgotten about `Dual_EC_DRBG`?

In 2006, NIST standardized an elliptic-curve random number generator championed by the NSA.

In 2007, researchers publicly demonstrated that its [choice of constants could conceal a mathematical backdoor](https://www.schneier.com/essays/archives/2007/11/did_nsa_put_a_secret.html).

The NSA continued recommending its use, something its former research director would [later describe as regrettable](https://arstechnica.com/information-technology/2015/01/nsa-official-support-of-backdoored-dual_ec_drbg-was-regrettable/).

In 2013, Reuters reported that NSA had paid [RSA Security $10 million](https://www.reuters.com/article/us-usa-security-rsa-idUSBRE9BJ1C220131220/) to make it the default PRNG in BSAFE. RSA Security [denied knowingly introducing a weakness](https://arstechnica.com/information-technology/2013/12/rsa-issues-non-denying-denial-of-nsa-deal-to-favor-flawed-crypto-code/).

In 2014, NIST formally [removed `Dual_EC_DRBG` from its recommendations](https://www.nist.gov/news-events/news/2014/04/nist-removes-cryptography-algorithm-random-number-generator-recommendations).

## Why RSA?

RSA has been subjected to nearly half a century of public cryptanalysis.

Its underlying mathematical problem is well understood.

Generating its key material does not require accepting mysterious elliptic-curve constants supplied by an intelligence agency.

You do not need to trust the NSA to understand why RSA works.

These are desirable properties of a cryptosystem.

## But the NSA recommends something else now!

[How lovely](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cybersecurity-Resources/). Does anybody else?

This is real fox guarding the henhouse energy. See the previous section on the `Dual_EC_DRBG` debacle.

## But quantum computers!

Indeed, RSA is theoretically vulnerable to quantum computers, as is traditional elliptic-curve cryptography. We have known this [since 1994](https://arxiv.org/abs/quant-ph/9508027).

But the word *theoretically* is doing a considerable amount of work here.

As of 2026, nobody has publicly demonstrated a quantum computer capable of factoring a cryptographically relevant RSA modulus.

Even relatively optimistic [resource estimates](https://arxiv.org/abs/2505.15917) for breaking RSA-2048 describe machines that do not presently exist, and importantly, we are talking about RSA-4096.

According to [current expert assessments](https://cetas.turing.ac.uk/sites/default/files/2026-04/cetas_snapshot_report_-_ai_quantum_computing_and_high-performance_computing.pdf), such machines may well remain unavailable for another decade or longer.

Do you have information that must remain confidential for thirty years? Do you maintain infrastructure that cannot realistically undergo a cryptographic migration within the next decade?

If so, you have a legitimate engineering problem. It may be worth investigating post-quantum cryptography in that scenario.

If you are issuing TLS certificates or signing a package containing the latest version of curl, your threat model is likely considerably different.

Maintain cryptographic agility, rotate your keys and reassess your assumptions as the technology develops.

A hypothetical future computer is not a present-day exploit, and a quantum computing research paper is not a hardware availability announcement.

## But FIPS!

First off, I'm sorry. I too have been prone to yelling random quotes from the FIPS specifications when crazy people yell at me. I understand your pain.

Anyway: RSA-4096 is [permitted under FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final).

More importantly, FIPS 140-3 is a standard for cryptographic modules. It is not a comprehensive assessment of the security of your application.

A FIPS-validated cryptographic module can be used to build a catastrophically insecure system. A cryptographic module without FIPS validation can be used to build a perfectly secure one.

The mathematics does not change when you receive a certificate from the federal government.

Remember `Dual_EC_DRBG`? That was an approved algorithm, too.

If you have a contractual or statutory obligation to use a FIPS-validated cryptographic module, then by all means, satisfy that obligation.

But please stop presenting procurement requirements as cryptographic arguments.

An auditor is not a cryptanalyst.

A certificate is not a proof.

And integer factorization does not become computationally easier when your compliance department gets upset.

## Cryptography is not a religion.

A government publication is not a mathematical proof.

A compliance requirement is not a security property.

Novelty is not evidence of correctness.

Institutional prestige is not a substitute for independent cryptanalysis.

Use established cryptographic primitives with [appropriate padding and exponents](https://www.rfc-editor.org/rfc/rfc8017), protect your private keys and use [RSA-KEM whenever possible](https://www.rfc-editor.org/info/rfc9690/).

Understand your threat model.

And if RSA-4096 satisfies your actual security requirements, you have permission to stop caring about it.

Trust *mathematics*, not Fort Meade.

* * *

A public service announcement from [Ariadne](https://ariadne.space).

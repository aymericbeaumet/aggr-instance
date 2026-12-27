---
title: Dedicated Cryptanalysis Safeguards for Gemini
link: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
source: hnrss-org
published: 2026-12-27T15:01:07Z
updated: 2026-12-27T15:01:07Z
first_seen: 2026-12-27T21:21:55.215128038Z
authors:
- rbinv
content: extracted
html: 2026-12-27-dedicated-cryptanalysis-safeguards-for-gemini.html
remote_preview:
  url: https://lh3.googleusercontent.com/_nRi1Tr2FTHrOZxsCUoUH1NBvNd4-6ph8apqgWi0tMMhOOdam5LFB5M3mCwf_mcaZg_iLcKGE79BsKkPjDstGhu0rYjLgY9AWw3sTykZ1sRMLczYPFA=w1200-h630-n-nu-rw
---

Preventing the use of Gemini for breaking widely used cryptographic schemes

Modern cryptography underpins the security of the internet, protecting everything from private communications and financial systems to software updates and cloud infrastructure. However, recent progress in cryptanalysis, the field studying attacks on cryptographic schemes, shows that some widespread cryptographic schemes are not as secure as previously thought against an attacker using AI or a quantum computer. In particular, the use of AI in cryptanalysis is rapidly accelerating the risk of breaking widely used cryptography.

Earlier this month, such progress prompted a December 2 advisory from the National Security Agency, Cybersecurity and Infrastructure Security Agency, and Office of the National Cyber Director, urging an accelerated migration to post-quantum encryption. We joined seven other AI labs and internet companies in [pledging our efforts](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/) to support this critical transition.

After extensive discussions with defenders and engagement with the U.S. government, and consistent with our existing restrictions on risks such as cyberattacks and chemical, biological, radiological, or nuclear (CBRN) misuse, we will be updating our Generative AI Prohibited Use Policy to make it even more explicit that using our models to reduce the security of widely used cryptography is prohibited.

In line with this policy update, we have started rolling out safeguards on our latest Gemini models (presently Carbon and Neon) intended to prevent using Gemini to break widely used cryptographic schemes, weaken hardness assumptions underlying cryptography, or reduce the gap between computational complexity classes in ways that impact cryptography.

We know how important it is for developers and researchers to have uninterrupted access to Gemini. That’s why we’ve taken great care to minimize the impact of our new safeguards on defensive security, education, and other parts of science. With these steps, we expect the guardrails to affect a limited number of very specific requests.

In particular, defenders engaging in cybersecurity work can still use Gemini to port their code to post-quantum cryptography and to secure their software with cryptographic libraries. Going beyond cryptographic use, they can continue securing their software and systems similarly to before - for example, conducting security reviews, rewriting parts of a system for stronger security, or performing defensive security operations.

When it comes to academic research, Gemini continues to support educational and textbook study of cryptography and cryptanalysis algorithms. Gemini will continue assisting with generating and checking mathematical proofs, such as our work formally verifying the Signal protocol with [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/), alongside broader math and scientific queries.

We acknowledge that AI-based guardrails for dual-use operations such as cryptanalysis can occasionally result in unnecessary refusals. We are continuously refining our safeguards to reduce false positives.

And we continue to work with cyberdefenders, including through our [Fairwind Program](https://deepmind.google/fairwind-program/), to promote robust defenses against cyber threats and ultimately raise the level of cybersecurity for everyone.

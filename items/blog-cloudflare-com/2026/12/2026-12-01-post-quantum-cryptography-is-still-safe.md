---
title: Post-quantum cryptography is still safe
link: https://blog.cloudflare.com/pq-is-still-safe/
source: blog-cloudflare-com
published: 2026-12-01T01:04:14Z
updated: 2026-12-01T01:04:14Z
first_seen: 2026-12-01T03:02:15.347658538Z
authors:
- Mari Galicer
- Christopher Patton
- Bas Westerbaan
- JP Aumasson
labels:
- ai
- cryptography
- post-quantum
- research
summary: Anthropic published new math on the lattice problems behind post-quantum cryptography. The attacks need quantum computers that don't exist, and runtimes longer than the life of the galaxy. Your encrypted data and Internet connections are still safe. Here's what the research shows.
content: extracted
html: 2026-12-01-post-quantum-cryptography-is-still-safe.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01M8QJ2BNEMDMP808PM28XP20T.01M8QJ2BY9QBVTW97FQN9CP9NG.webp
---

On November 30,

[Anthropic published](https://github.com/anthropics/formal-math/tree/main/lattices)

several math papers about

[lattice-based cryptography](https://blog.cloudflare.com/lattice-crypto-primer/)

. The main paper uncovers new strategies that may help tackle the lattice-based math problems that underpin widely used post-quantum cryptography algorithms, ML-DSA and ML-KEM. This research is purely theoretical, and does not impact the security of deployed cryptosystems. Your encrypted data and Internet connections are still safe, and so is your infrastructure protected by Cloudflare.

We remain committed to

[swiftly upgrading](https://blog.cloudflare.com/post-quantum-roadmap/)

the Internet to post-quantum cryptography: we began our

[migration](https://blog.cloudflare.com/towards-post-quantum-cryptography-in-tls/)

in 2019, enabled post-quantum encryption for

[all websites](https://blog.cloudflare.com/post-quantum-for-all/)

and APIs in 2022, and as of the date of this post,

[73% of human traffic](https://radar.cloudflare.com/post-quantum?cf_page=post-quantum-roadmap%2F)

to Cloudflare is post-quantum encrypted.

Anthropic’s research comes amidst a flurry of rumors around the reliability of virtually all cryptography we depend on, from RSA to elliptic curve cryptography to lattices. However, nothing indicates a practical threat. Anthropic's cryptanalysis work is part of a longstanding tradition of research that strengthens confidence in cryptographic systems.

AI-assisted research accelerates the rate at which we find attacks. New, AI-assisted methods in cryptographic research, when paired with responsible disclosure, helps the industry find and address potential risks faster than malicious actors.

In today’s post, we’ll dig into what we know so far about the results and explain why we remain confident that the core mathematical techniques behind lattice-based, post-quantum cryptography standards remain robust.

## The main result: theoretical quantum solvers of lattice problems

Anthropic's research describes quantum algorithms for solving problems behind the ML-KEM encryption and ML-DSA signature scheme’s security, namely Module-LWE ([learning with errors](https://en.wikipedia.org/wiki/Learning_with_errors)) and Module-SIS ([short integer solutions](https://en.wikipedia.org/wiki/Short_integer_solution_problem)). These are computational problems over math structures called lattices, which you can learn more about [in our beginner’s guide](https://blog.cloudflare.com/lattice-crypto-primer/). An efficient solver for Module-LWE or Module-SIS would undermine ML-DSA’s security, while ML-KEM only relies on Module-LWE.

Anthropic’s research tackles the core lattice problems that mathematicians and cryptographers have been studying for decades. But there are two things that make these quantum attacks impractical, and of little relevance from a risk perspective.

First, *the* **hardware** does not exist. The algorithms require a quantum computer of humongous size, with at least billions of logical quantum bits (qubits) for a straightforward implementation. In comparison, today’s quantum computers have of the order of thousands of qubits, and a 10× to 100× scaling is necessary to break classical cryptography. Which means quantum computers are far more likely to break elliptic curves and RSA before lattices.

Second, the computational **runtime** is difficult to fathom. Although it appears somewhat efficient from a theoretical angle, the actual speed-up only materializes at a very large scale, or asymptotically, and is impractical for realistic instances. This is known as a *galactic algorithm*. In the present case, executing the algorithm on parameters deployed in practice would require more resources than are available in our galaxy. It isn’t even really quasi-polynomial, but exponential, when scaling up the security level of ML-KEM and ML-DSA.

Specifically, attacking ML-DSA or ML-KEM using the new attack would be orders of magnitude slower than with the best known classical (non-quantum) attacks. Based on the paper’s estimates, the actual complexity to attack ML-DSA would be of the order of 2*x*, for values of *x* greater than a thousand, whereas the target security level is 2128 for the smaller ML-DSA instance.

From a broader perspective, the results of this paper are exciting for their novel mathematical techniques, which apply techniques from different fields in a new context. It could mark the start of a wave of AI-assisted research into applying quantum algorithms towards  lattice problems, and may eventually drive implementation-level optimizations similar to the semi-autonomous advances [on discrete logarithm](https://ecdsa.fail/) circuits (the hard problem underlying elliptic curve cryptography).

## Understanding the impact of AI on cryptography

One way to think of modern AI systems is as aggregators of human knowledge. From [Navier-Stokes](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_equations) to the [Riemann Hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis), what we have seen AI do best is connect dots between different research communities. No human can read every math or cryptography paper, but AI can; and this will allow us to uncover ideas we didn't know were there.

AI-assisted research will push the state of the art in cryptanalysis, improving known attacks and discovering new ones. Over time, more research reinforces the confidence in our  cryptosystems. But unlike in software security, the adage “it will get worse before it gets better” may not apply.

We believe there *are* computationally hard problems that we can rely on to build cryptography out of reach by any attacker, quantum or not. In particular, Anthropic's results don't indicate a fundamental flaw in ML-KEM or ML-DSA. AI-assisted cryptanalysis may shave off a bit of security, but standards are deliberately chosen with security margins to withstand the test of time and improved attacks. If a cryptosystem is fundamentally secure, no AI or quantum computer will ever break it.

AI doesn’t change whether a cryptographic system is secure. It changes how quickly we understand its exact security level, against classical and quantum attacks.

## An exciting future for lattice cryptography research

Finally, we’d like to mention Anthropic’s other contributions, which include encouraging results for lattice-based cryptography:

- **Better foundations for the LWE and SIS problems**, with a more accurate description of their connection with worst-case lattice problems.
- **Faster algorithms for other lattice problems**, which do not extend to the current post-quantum crypto standards.
- **Foundations for constructing cryptographic primitives**, including:
  - Fully homomorphic encryption, an advanced cryptosystem that allows computing on encrypted data with several promising applications.
  - Publicly deniable encryption, a form of encryption that does not fully bind ciphertext to a plaintext.
  - Attribute-based encryption, from lattices. We used a pre-quantum version of this system in an early version of our [regionalization services](https://blog.cloudflare.com/post-quantum-geo-key-manager).
  - Indistinguishability obfuscation, a sort of "holy grail" cryptographic primitive, mainly of theoretical interest.

These results just dropped, and it will take some time for experts to properly unpack them. So far they appear to constitute a significant step forward in cryptanalysis that will undoubtedly influence future attacks and new cryptosystems alike.

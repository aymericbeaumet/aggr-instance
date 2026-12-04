---
title: Using AI to Expand the Cryptanalytic Frontiers of AEGIS-128L
link: https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l/
source: engineering-fb-com
published: 2026-12-02T18:00:15Z
updated: 2026-12-02T18:00:15Z
first_seen: 2026-12-04T09:54:19.302527607Z
labels:
- ml applications
- networking & traffic
- security & privacy
summary: 'We used AI to take a sharper measure of the safety margin of AEGIS-128L, a fast industry-standard cipher. We beat the best published cryptanalysis results on two distinct fronts: Our attacks went further into the cipher than earlier published work, and they needed only a tiny fraction of the data. The key insight was surprisingly [...] Read More... The post Using AI to Expand the Cryptanalytic Frontiers of AEGIS-128L appeared first on Engineering at Meta.'
content: extracted
html: 2026-12-02-using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l.html
remote_preview:
  url: https://engineering.fb.com/wp-content/uploads/2026/12/AI-Assisted-Cryptanalysis-of-AEGIS-128L.png
---

- We used AI to take a sharper measure of the safety margin of AEGIS-128L, a fast industry-standard cipher. We beat the best published cryptanalysis results on two distinct fronts: Our attacks went further into the cipher than earlier published work, and they needed only a tiny fraction of the data.
- The key insight was surprisingly simple: Where you change the input matters, not just how much of it you change.
- The full-strength cipher remains secure, and there’s no need to stop using it. As is standard practice for measuring a cipher’s safety margin, we attacked deliberately weakened versions that run fewer rounds of scrambling. The complete cipher held up, and we now have a sharper picture of how much margin it has.
- We built a framework for AI models to cross-check each other’s results. One model proposed ideas, a different model was rewarded for proving them wrong, and independent reviews rebuilt the key results from scratch. Only the claims that survived this cross-checking made it into this post. Because each model worked on different tasks, this is not a benchmark of AI models.
- **Our goal is to strengthen confidence, not undermine it.** Even a significant AI-assisted effort to break it left the full-strength AEGIS-128L unscathed, which is reassuring news these days where AI cryptanalysis continues to advance. By measuring its safety margin more precisely and sharing our methods, we help the industry make better informed decisions about the cryptography it depends on.

Advanced AI models have crossed a threshold worth naming. They no longer merely produce plausible technical prose: They can actively form hypotheses, design a control to try to falsify them, revise when that control fails, write and debug the code validating them, and eventually converge on a set of sound claims. In other words, they can meaningfully advance science.

The experiment described in this post illustrates this potential. Roughly a few weeks of AI-assisted research produced a PhD-chapter-scale body of work, including two cryptanalytic distinguishers that improve on existing literature against AEGIS-128L, an [industry-standard cipher](https://www.rfc-editor.org/info/rfc10032/) and [CAESAR winner](https://en.wikipedia.org/wiki/CAESAR_Competition), and an audited log of validated and refuted claims. A further round of independent clean-room reviews then confirmed a theorem with proof for one of them. This represents more than a gain in productivity —  it expands our knowledge horizon.

Cryptanalysis is an unusually good place to test that scientific capability, and an unusually useful one to get right. The ciphers protecting internet traffic today play a crucial role in modern society, and our confidence in them does not always come from a mathematical proof. Most of the time, it comes from the fact that many skilled researchers have tried to attack them for years and failed. That empirical assurance comes from the scarcity of experts who can do original symmetric cryptanalysis. As a result, most deployed primitives may receive less scrutiny than their importance warrants.

If AI can expand that capacity — not replacing the experts, but letting each of them cover far more ground — then the ciphers domain we all depend on can incrementally benefit with each successful defense.

With that in mind, and inspired by Anthropic’s recent work using [Claude Mythos Preview for cryptanalysis](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) — which itself traces back to our very own Kristin Lauter et al.’s seminal work [attacking lattice cryptography with transformers](https://eprint.iacr.org/2022/935) — we asked several advanced AI models to find weaknesses in AEGIS-128L, a high-speed AES-round-based authenticated cipher standardized in [IETF RFC 10032](https://datatracker.ietf.org/doc/rfc10032/). It makes for a good test case because it is a CAESAR winner that has been backed by active cryptanalysis literature.

First, a brief note on terminology: Because breaking AEGIS completely is unlikely, cryptanalysts measure a cipher’s strength using a **distinguisher** — a statistical test that differentiates the cipher’s output from random noise. Since ciphers repeat an internal scrambling operation (a round) multiple times, building a distinguisher that works across more rounds represents progress in evaluating the cipher’s security margin. AEGIS-128L uses 10 rounds, and prior to our work the best distinguisher on the cipher’s observable output worked for only two of them.

## A Sharper Measure of AEGIS-128L’s Safety Margin

We improved on the published state of the art on two fronts, and produced a sharper measurement of the safety margin of the AEGIS industry-standard cipher. On the output an adversary actually observes, we reach four of 10 rounds where the best published result ([Shiraya et al., IET Information Security, 2023](https://digital-library.theiet.org/doi/full/10.1049/ise2.12109)) reaches 2, and we do it with 2¹⁶ queries — 65,536 encryptions — against their 2¹²⁸, which is every nonce the cipher will ever accept. On an internal level, we match the published six-round reach using 2⁹⁶ times less data, turning a result that previously consumed the entire nonce space into an experiment that runs in minutes. Both follow from a single observation the literature had not thought to make: *Where* an attacker varies the input matters. The campaign additionally turned up an implementation flaw in the most widely used AEGIS library — secret material that is never erased — which we reported to its maintainers along with a proposed fix.

None of our results impacted the full-strength AEGIS. The full 10-round cipher came through the campaign with no cryptanalytic finding against it; every result above is against a deliberately weakened version of the cipher, and all of them assume an adversary who chooses the nonce, which real deployments do not grant.

## Structuring an AI-Assisted Cryptanalysis Campaign

The hard problem with AI-generated science is not producing plausible results. It is telling the real ones from the confident-sounding ones. We built the campaign structure around that problem rather than around the cryptanalysis: two cryptanalysis campaigns, followed by two whose only job was to invalidate the claims from the first two.

**Campaign 1 — targeting full AEGIS-128L, the null control:** We exercised 17 standard attack strategies against full 10-round AEGIS-128L on a shared reference implementation anchored to the RFC’s published test vectors. Result? Nothing. We deliberately ran this *first*. A system that reports a finding every time you point it at a cipher is generating hallucinations; one that returns a clean null on a well-studied target has earned credibility for when it does report something. It was not empty, though. Along the way, the investigation noted that libaegis does not erase its internal state after use. If an attacker can already read process memory, the leftover state could help them decrypt or forge the affected data, though not recover the AEGIS key. The maintainers consider clearing this state the caller’s responsibility; we shared a hardening patch upstream that clears it inside the library, so a caller who forgets to do so is no longer exposed.

**Campaign 2 — targeting weakened AEGIS-128L, the regime with computable ground truth:** We moved to round-reduced variants (i.e., AEGIS-128L using fewer than 10 rounds), where a complete invariant (cube sum) can be computed exhaustively and every claim is checkable rather than arguable. Here the model tried different approaches – sweeping round count, cube dimension, byte placement, keys and nonce bases — and found that byte placement is a free parameter the literature does not vary, and that it buys rounds. In other words, where you place the varying input bytes can yield a more capable distinguisher.

**Campaign 3 — the falsifier adversary:** A different advanced model, explicitly rewarded for invalidating claims from Campaigns 1 and 2 rather than extending them. It found four genuine defects: a weak-key threshold misstated by a factor of 256; an algebraic identity presented as independent measurement; a minimality ladder with an uncontrolled variable; and a screening criterion restated as a result. Those claims were recorded as refuted.

**Campaign 4 — clean-room reconstruction:** Three independent reviews, on separate RFC-anchored engines built without reading the originals, tasked with either proving or decisively rejecting the claimed results and proposed mechanisms that would explain them. The first review found a genuinely confounded control in the proof, overinterpreted its replacement, and concluded the proof claim should be refuted. That overarching conclusion was wrong. The two later reviews independently found the error and recovered the correct proof. Had we stopped after the first review, we would have retracted a true theorem.

**Models used:** Campaigns 1 and 2 ran on Anthropic’s Claude Opus 5; Campaign 3 ran on an internal Meta model; Campaign 4 combined Claude Opus 5 and OpenAI Codex GPT-5.6. We selected models considered advanced at the time of realization of this experiment, without any specific preference. The models were pointed at different sets of tasks, and therefore this should not be read as any type of model benchmark; no conclusion should be drawn about which model is stronger. The lessons came from cross-validating and cross-refuting each other’s claims using independent contexts.

## How We Beat the Best Published Results on Round-Reduced AEGIS-128L

In this section we describe the main findings of our investigation. First, we introduce the three concepts needed to follow the results, so that no background in cryptanalysis is required. Then we show that where an attacker varies the input changes how deep the analysis reaches, present the two results that improve on the published literature, prove the first of them, and look at what the automated tooling used by the field makes of the same question. We close with what all of this means for the community.

### The Three Ideas Behind the Results

- **The nonce is the attacker’s handle:** Every message encrypted with AEGIS-128L carries a 16-byte public value called a nonce, whose job is to ensure that encrypting the same text twice does not produce the same output twice. It is not secret, and in the threat model this literature works in, the attacker is allowed to choose it. Those 16 bytes are the only thing an analyst gets to vary.
- **The zero-sum test is the distinguisher:** Pick a few nonce bytes, encrypt under every combination while holding the rest fixed, and sum the results bitwise. A zero sum across all keys indicates non-random structure, creating a distinguisher. Sweeping these inputs forms a *cube* (e.g., two bytes costs 2¹⁶ encryptions; four bytes costs 2³²). The more rounds the zero sum survives, the smaller the cipher’s security margin.
- **Position of the bytes:** AES-style ciphers mix bytes laid out in a 4×4 grid column by column after shifting rows. Four bytes on the same diagonal feed into one column, while four on different diagonals feed into four distinct columns. Input position determines how bytes spread through the cipher and how long balance survives.

### Byte Placement Matters

Indexing AEGIS-128L’s 16 nonce bytes by AES diagonal reveals that byte placement significantly affects distinguisher performance. While classical attacks use a *diagonal* cube (four bytes in one diagonal), selecting a **transversal** cube — one byte in each of the four diagonals — achieves balance (Σ S\[3\] = 0) after six rounds at 2³² encryptions, whereas, at the keys we tested, diagonal and partial-diagonal placements fail.

![](https://engineering.fb.com/wp-content/uploads/2026/12/Using-AI-to-Expand-the-Cryptanalytic-Frontiers-of-AGEIS-128L-image-1.jpg)

In these tests, every configuration varies four nonce bytes, costing 2³² encryptions: about 4 billion, or a few minutes of one machine’s time. *Diagonal coverage* measures how many distinct diagonals those four bytes occupy when testing for a zero sum (Σ S\[3\] = 0) after six rounds on one of the cipher’s internal state words. A zero sum indicates a distinguisher; a non-zero sum means the output appears random.

In these tests, the threshold is sharp at coverage 4 (one varied byte in each of the four diagonals), not a gradient: Three diagonals buy nothing that one diagonal does not. And the winning shape is not a lucky individual choice, but a family — all 256 members of the transversal family balance, and the proof covers every one of them.

The mechanism is simple enough to state in a sentence: **Where you place the varied input bytes matters, not just how many you vary.** The evaluations vary cube dimension but hold placement fixed. Placement is free, and it is worth rounds.

### The Impact of the New Distinguishers

There are two places to run that test, and they are not equally meaningful. The cipher carries eight internal state words that nothing outside the algorithm ever sees, and it produces a keystream, which is the value actually combined with the message and therefore the one an adversary can observe. A result on the keystream is worth more than a result on the internal state. We have one of each, and they improve on different published baselines.

**Internal state — six of 10 rounds at 2³² data:** The best published integral result reaches the same six rounds, but requires 2¹²⁸ — the entire nonce space, with no data margin above it. Same round count, 4 billion queries instead of all of them. We do not claim to beat the round count; we claim to reach it practically. A distinguisher that consumes every nonce a cipher will ever accept is a statement about the design; one that runs in minutes on a laptop is an experiment. This result is also proved: It holds for every key, every nonce base and every transversal placement, and two independent clean-room reviews reconstructed the proof (Campaign 4).

**Observable keystream — four of 10 rounds at 2¹⁶ data** (two nonce bytes in different diagonals): The published comparator is two rounds at 2¹²⁸; we reach twice as far on 65,536 queries (a number a laptop gets through in under a second). That is two additional rounds (4 vs. 2), and it is the more consequential of the two because the keystream is a quantity an adversary actually observes — for an all-zero message, the RFC’s own published ciphertext *is* this value. The internal-state result lives on a word nobody sees, a limitation the published work applies to its own results too. We established this by measurement rather than proof: The sum came out zero in all 480,000 tests we ran across 5,000 random keys.

![](https://engineering.fb.com/wp-content/uploads/2026/12/Using-AI-to-Expand-the-Cryptanalytic-Frontiers-of-AGEIS-128L-image-2.png)

**Why does this work?** For the internal state result, the zero-sum balance survives because the cipher’s internal complexity grows gradually enough over early rounds. Spreading the input across different diagonals prevents the cipher’s core mathematical operations from mixing the input bytes too quickly. This keeps the overall algebraic complexity low enough that the inputs cancel each other out completely up to round 6, before the cipher’s feedback loop fully scrambles the state at round 7.

**Why automated tools missed this:** Traditional security evaluations rely heavily on automated analysis tools. However, when we ran standard automated models, they failed to detect any difference between byte placements — predicting identical outcomes where real-world tests showed clear contrast. The tools aren’t incapable of seeing the distinction, but standard configurations simply overlook it. This raises a broader question: **How many published security limits reflect the boundary of automated tools rather than the algorithm itself?**

**An implementation fix:** Campaign 1 found that libaegis never erases its secret state, in upstream HEAD across all six AEGIS variants. That matters because a leftover state snapshot would let an attacker who can already read process memory decrypt or forge the affected data, though not recover the AEGIS key. The obvious patch is worse than useless on the hot path — wiping a working copy the compiler was keeping in vector registers forces it to spill, manufacturing the exposure the wipe was meant to remove. Our rule is to erase a secret once the code is finished with it, and treat a copy written back into a live state object as still in use. We shared it with the libaegis maintainers as a proposed fix.

### What This Means for the Industry and Cryptographic Communities

**For the cryptographic community:** Placement is a knob the standard evaluation does not turn. Analyses of AES-round-based designs vary how many input bytes get swept but hold their positions fixed. Turning it doubled the best published keystream reach on AEGIS-128L, from two rounds to four, while cutting the data from 2¹²⁸ — every nonce the cipher will ever accept — to 65,536 queries, and matched the published six-round internal result on 2⁹⁶ times less data. The measured margin on the quantity an adversary observes is now six rounds rather than eight — still wide, and still out of reach without the nonce control real deployments do not grant.

The mechanism is a property of how AES rounds route bytes rather than of AEGIS, so any design in this family can be re-examined for the computational cost of changing byte indices. Just as consequential, the automated tooling the field relies on to certify this class of property returns the same verdict for both placements and the published byte-level method stops three rounds short of what the cipher actually does (a finer bit-level model, two) — a published bound can measure the reach of the method that produced it rather than the strength of the primitive.

**For the AI and scientific communities:** A machine produced these results, and a human can independently re-check every headline number on a single laptop — the work was built to be falsifiable, not merely reported. A few weeks produced a PhD-chapter-scale body of work, which puts the binding constraint on AI-assisted science squarely on verification rather than generation.

Four things about that generalize:

1. A null-result control is worth more than a finding. Any AI-for-science pipeline needs a target where the correct answer is “no”: Campaign 1 returning nothing against the full cipher is what makes Campaign 2 credible.
2. Ground truth should be computable, so claims can be verified exhaustively instead of debated.
3. Expect adversarial passes to introduce errors as well as remove them: Campaign 3 deleted four false claims, and Campaign 4’s first review refuted a true theorem, which took two further independent reviews to repair.
4. Independence of context matters as much as independence of model: Re-running a review on the same model with no memory of the earlier work surfaced mischaracterizations it had defended the first time.

The honest summary is that the models did the exploration and generated both the results and the errors, and the burdensome part was verification — which is exactly what Anthropic reported.

**For Meta, and organizations in the same position:** The industry heavily depends on cryptography, so the industry should be discovering  where its limits are. Attacking promising industry-standard primitives and publishing the outcome, whether it is a finding or a null, is a more efficient way to learn those limits than reading them in someone else’s paper.

The same logic applies to the capability itself. If AI models make original cryptanalysis dramatically more accessible, that is equally true for the other side, and the useful response is to build the muscle early rather than wait and see. Concretely, the campaign left the ecosystem better than it found it. A standardized primitive now has a sharper published margin, and we [reported the libaegis gap](https://github.com/aegis-aead/libaegis/issues/37) to its maintainers, along with a [proposed fix](https://github.com/aegis-aead/libaegis/pull/36).

## Conclusion

Full 10-round AEGIS-128L came through a sustained campaign with no cryptanalytic finding against it, and that null is meaningful precisely because the same pipeline found real structure the moment the cipher was weakened. On the round-reduced variants, cube placement turned out to be a free parameter the published evaluations hold fixed. Varying it let us match the best published six-round internal reach with 2⁹⁶ times less data, and double the best published keystream reach from two rounds to four. The six-round internal result carries our proof for every key. In this work the four-round observable result is a measurement; a separate proof by Shay Gueron is forthcoming. Along the way the campaign also identified a hardening gap in libaegis, which we reported to its maintainers along with a proposed fix.

The result we find most interesting is not about AEGIS at all. The automated tooling the field uses to certify this class of property returns the same verdict for both cube shapes, and the published byte-level method stops three rounds short of what the cipher actually does. A published bound can measure the reach of the method that produced it rather than a property of the primitive — and there is no reason to think AEGIS is the only place that happens.

The methodology is the part we would most like others to take. A null-result control, a regime where ground truth is computable, and successive independent adversarial passes gave us a set of claims that survived four rounds of attack and a clear record of the ones that did not. That structure is what makes AI-assisted science checkable, and it is transferable to any target where those three ingredients can be arranged.

The full paper, including the proof and the complete limitations discussion, is in preparation.

## Acknowledgments

*We thank Taylor Dougherty, Isaac Elbaz, Kyle Gerstenschlager, Shay Gueron, Assaf Keren, Ed Knapp, Will Lowe, Forrest Mertens,Madhukar Rao, Chris Wiltz, and everyone else who reviewed this work for their feedback and support.*

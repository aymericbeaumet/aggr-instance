---
title: Now It Can Be Told
link: https://scottaaronson.blog/?p=10405
source: lobste-rs
published: 2026-11-30T20:51:01Z
updated: 2026-11-30T20:51:01Z
first_seen: 2026-12-03T18:44:29.692894986Z
authors:
- scottaaronson.blog via aphaelion
labels:
- cryptography
summary: Comments
content: extracted
html: 2026-11-30-now-it-can-be-told.html
remote_preview:
  url: https://s0.wp.com/_si/?t=eyJpbWciOiJodHRwczpcL1wvc2NvdHRhYXJvbnNvbi5ibG9nXC93cC1jb250ZW50XC91cGxvYWRzXC8yMDIxXC8xMFwvY3JvcHBlZC1KYWNrZXQuZ2lmIiwidHh0IjoiU2h0ZXRsLU9wdGltaXplZCIsInRlbXBsYXRlIjoiZWRnZSIsImZvbnQiOiIiLCJibG9nX2lkIjoxMjk1MjA1ODB9.siOtN7gHw4tefA_rZickBw4GfI6tPxGgOQ1AXr2ZoOQMQ
---

So, it appears that Anthropic is going to imminently release a paper entitled “Quasi-Polynomial Quantum Algorithms for Integral Lattices and Module Lattices of Small Rank Over Power-of-Two Cyclotomic Rings.” What happened was that a cryptocurrency executive named Charles Hoskinson [tweeted a cryptographic hash](https://x.com/IOHK_Charles/status/2127217335815778703) of the paper title, as a way of committing to it (and proving later that he knew it) without revealing it. But then, extremely amusingly, [Michael DeBono used Gemini and Fable to decrypt the title](https://x.com/_mixy1/status/2127374724791697629), basically just by guessing every plausible thing it could be. In any case [it looks like Anthropic will make a public announcement later today](https://www.reuters.com/technology/anthropic-plans-announcement-around-security-post-quantum-encryption-sources-say-2026-11-30/).

**Important Update (evening of Nov. 30):** Anthropic has [finally released its paper on this](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf); see also [here](https://cirg.org/statements/1/?dedupe) for an initial assessment from the Cryptography Incident Review Group (CIRG) that Anthropic briefed, and [here](https://x.com/ChrisPeikert/status/2127543051232907656) for very helpful commentary from Chris Peikert.

The most important new piece of information is that, even while the scaling of the attack is nO(log n) (where n is the “structure degree”) for any fixed lattice rank r, it’s *also* exponential in poly(r). Thus, while this is a much better scaling with n than was previously known or expected, and than we know how to achieve classically, the effect on RingLWE- and ModuleLWE-based encryption might **strongly** depend on whether or not the rank dependence can be improved. Thanks also to the commenters who pointed this out!

\[On the other hand, Noah Stephens-Davidowitz points out in my comment section that the NIST standard ML-KEM-512 uses only r=2—so in that case, the new attack is considered to be impractical “merely” because the constant factors are galactic. Personally, I’m deeply uncomfortable with any cryptosystem whose security rests only on constant factors, rather than on the hypothesis that any attack takes time that scales exponentially with some parameter, and that parameter being sufficiently large. As I noted before, astronomical constants can be and often are astronomically improved.\]

With hindsight, while I don’t regret answering my readers’ requests to help them through an informational void, by relaying what I was hearing from cryptographic experts as faithfully as I could without violating confidences, I *do* regret how that informational void caused me to miss key technical points such as the exponential dependence on rank.

One lesson that I think we’ve clearly learned, from this along with previous disclosures of AI math breakthroughs, is that it’s best *either* just to publicly disclose all details of a breakthrough right away (assuming that, as in this case, there’s no imminent risk to any deployed cryptography), *or else* to work with a tiny number of outside experts (say, at most three) who are sworn to absolute secrecy. What *doesn’t* work is to let the breakthrough become an open secret in a whole research community for weeks, spread via rumor mill and/or tiny drips of public information (like talk schedules and “teaser” statements), while still expecting all the experts to refrain from sharing what they know with the public.

The above update **already supersedes some of what’s in the following section of this post**, which however I’ll leave up for “historical completeness,” with modifications noted.

* * *

For cryptographers, the paper title is pretty self-explanatory, but for those tuning in from home: the upshot is that some of the main forms of “post-quantum” cryptography that people had been switching to, on the advice of standards bodies like NIST, are not fully “post-quantum” at all. Specifically, assuming (as I henceforth will) that the claimed result is correct, the structured lattice problems called RingLWE and ModuleLWE can no longer be considered quantumly hard in an asymptotic sense \[**added:** at least, not in the low-rank case\]. The AI discovered a quasipolynomial (meaning, npolylog(n)) time quantum algorithm to solve these problems, albeit one whose constants are apparently bad enough to render it impractical, even supposing you had a scalable quantum computer capable of running (e.g.) Shor’s factoring algorithm. But constants can be and very often are improved!

One possibility is that this will force the field of post-quantum crypto to fall back on stuff like *generic* LWE and lattice problems, which are apparently still standing, but which the practical people don’t like because they require larger key sizes. When NIST finalized its standards based on stuff like RingLWE and ModuleLWE in 2022, I remember asking people: *why dance on the ledge? why not just accept the friggin’ larger key sizes, in exchange for a less structured lattice problem that’s less likely to admit some clever algorithm?* And I never got an answer that fully made sense to me.

Anyway, as I tried to explain to everyone last week, this is a major development in cryptanalysis, but *not* an imminent danger to current encryption: firstly because the attack needs a quantum computer, secondly because of the huge constants, \[**added:** thirdly because of the exponential dependence on rank\], and fourthly because these ModuleLWE-based systems apparently aren’t used in isolation even when they’re currently used. If the labs *are* sitting on any imminent dangers to current encryption, then I have no specific information about that—just a huge number of rumors whose chain of custody I can’t trace but that I can’t entirely dismiss, given that we now live in an unprecedented time where decades of mathematical research happen in weeks.

As a quantum computing theorist, of course what I care about most is to understand how the new algorithm works—it *must* represent a significant advance in quantum algorithms in general. But we won’t know that until Anthropic releases the paper \[**added:** which they did\]! Given the lack of any imminent threat, I confess that I don’t understand why they didn’t just release the paper once the rumors started circulating.

* * *

Finally, this cat is now out of the bag, and *I’m* not the one who released it! My crime was basically that I *refused to lie* when asked directly about the subject by commenters on this blog—that I followed the exact same approach I consistently have in 21 years of blogging, namely “just answer every question I’m asked as openly and honestly as it’s possible for me to answer it, no matter how much I’m mocked and condemned on Twitter.”

So “yes,” I said, “I *have* heard meowing from the bag. I’m almost certain that a cat is in there. I’ve also heard many rumors that venomous snakes and live Ebola are in the bag as well, and I can’t dismiss those rumors, but I also don’t know how much to credit them.”

For this, the *Financial Times* called my post [“very annoying.”](https://ftav.substack.com/p/zero-sum-thinking) Hundreds on Twitter and other social media called me an irresponsible rumor-mongerer, a bullshitter, an attention whore, and I don’t remember what else. Someone named Bull Meechum [demanded that UT Austin fire me](https://x.com/BullMeechum3/status/2126677656267903138) for “peddling in rumors”—because, you see, I had spread the lie that classical computers that deal with 0s or 1s only could possibly threaten cryptography, hiding the obvious fact that only a quantum computer that processes 0s and 1s simultaneously could do so (this guy turns out to be a D-Wave investor). One guy, whose Twitter is full of classical antisemitism, responded to the discussion by [asking Grok](https://x.com/AnthonyLoera_/status/2127137076382421073) “Is Scott Aaronson Jewish?” (he needed AI to tell him that??)—the idea, apparently, being that causing panic about cryptography is part of a sinister Hebraic plot.

Any of these people are welcome to apologize, now that it’s obvious that I *was* just telling the truth as best I could at the time, though I won’t hold my breath!

* * *

**Update (Dec. 1):** Over on Hacker News, a comment thread on this post branched off into a [spirited debate](https://news.ycombinator.com/item?id=50704219) about my blogging, temperament, and fundamental human worth. A few choice excerpts:

> “Aaronson is a sort of tragic figure; he has the perfect intellect for the current moment, but absolutely the wrong temperament … What I mean is that temperamentally, he’s sort of a neurotic mess, fearful of the future, strongly affected by criticism even from random strangers, and easily riled up. I wish him well and I have always enjoyed his writing, but I fear he’s not in the best place mentally to meet the current moment.”
>
> “I generally agree, but I wouldn’t blame him for this. Pretty much nobody is ready for that moment.”
>
> “He’s bad at not feeding the trolls, and easy to get a rise out of, in a way that’s bad for his mental health. (He openly acknowledges this.)”
>
> “100% agree, everything I read by him is sorta painful in a way. He writes as if his audience is a bunch of hostile detractors who are jeering at him and trying to tear him apart.”
>
> “I’ve seen some of the hate mail he gets; like it or not, there *are* hostile detractors jeering at him.”
>
> “What do you mean? I love his temperament. He seems to me one of the few old school nerds (for lack of a better term) in a sea of posers.”
>
> “he seems to be the kind of person that can get worked up by being interpreted the wrong way or in poor faith, which you’re constantly bombarded with if you have any mainstream public exposure at all. if you’re at all an obsessive person getting any sort of spotlight can be absolutely crushing because lots of people just want to see you fail despite any facts or information you want to provide to prove them wrong. I struggled with this early on with the internet myself, and it’s the recipe for a very angry person if you can’t adapt”
>
> “the problem is that it’s entirely asymmetrical… the hits come from a never ceasing pseudo-anonymous wave that will continue to hit you, even if you’re down, until you’re sufficiently irrelevant in the eyes of the many-faced ever-changing mob”
>
> “Well, in my eyes, seeing him handle these attacks and remain himself is a positive example of what good and consistent character looks like.”
>
> “There’s something fundamentally wrong with him. He can’t stop throwing fits on the Internet and then throwing another one when people make the thoroughly reasonable observation that he’s asking for it.”
>
> “I mean, I don’t like his writing myself but it doesn’t especially seem like his readership is suffering from his outbursts.”

 This entry was posted on Monday, November 30th, 2026 at 12:17 pm and is filed under [AI](https://scottaaronson.blog/?cat=48), [Complexity](https://scottaaronson.blog/?cat=5), [Obviously I'm Not Defending Aaronson](https://scottaaronson.blog/?cat=42), [Quantum](https://scottaaronson.blog/?cat=4), [The Fate of Humanity](https://scottaaronson.blog/?cat=8). You can follow any responses to this entry through the [RSS 2.0](https://scottaaronson.blog/?feed=rss2&p=10405) feed. You can [leave a response](https://scottaaronson.blog/?p=10405#respond), or [trackback](https://scottaaronson.blog/wp-trackback.php?p=10405) from your own site.

You can use rich HTML in comments! You can also use basic TeX, by enclosing it within $$ $$ for displayed equations or \\( \\) for inline equations.

After two decades of mostly-open comments, in July 2024 *Shtetl-Optimized* transitioned to the following policy:

All comments are treated, by default, as personal missives to me, Scott Aaronson---with no expectation either that they'll appear on the blog or that I'll reply to them.

At my leisure and discretion, and in consultation with the [*Shtetl-Optimized* Committee of Guardians](https://scottaaronson.blog/?p=6576), I'll put on the blog a curated selection of comments that I judge to be particularly interesting or to move the topic forward, and I'll do my best to answer those. But it will be more like Letters to the Editor. Anyone who feels unjustly censored is welcome to the rest of the Internet.

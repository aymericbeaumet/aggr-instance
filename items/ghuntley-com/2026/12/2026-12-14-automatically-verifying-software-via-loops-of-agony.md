---
title: automatically verifying software via loops of agony
link: https://ghuntley.com/agony/
source: ghuntley-com
published: 2026-12-14T00:35:37Z
updated: 2026-12-14T00:35:37Z
first_seen: 2026-12-14T05:33:32.626430465Z
authors:
- Geoffrey Huntley
labels:
- ai
summary: In the Dune universe, the 'agony box' is a secret Bene Gesserit device that inflicts escalating, unbearable pain by inducing nerve-node pain without causing physical damage. In this blog post, I'll show you how to create your own agony box, which you can use to
content: extracted
html: 2026-12-14-automatically-verifying-software-via-loops-of-agony.html
remote_preview:
  url: https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2026/12/Symbolic-traditional-tattoo-art-print-of-a-silhouetted-computer-software-program-enduring-the-Dune-agony-box--represented-by-a-distressed-glowing-monitor-face-and-curling-streams-of-code.-A-bright-light-behind-the-subject-forms-a-warm-halo-.jpg
---

In the Dune universe, the 'agony box' is a secret Bene Gesserit device that inflicts escalating, unbearable pain by inducing nerve-node pain without causing physical damage. In this blog post, I'll show you how to create your own agony box, which you can use to automatically verify AI-generated software, but first, pull up a chair, as there's *a lot* of noise out there about using formal methods.

Interest in the correctness of AI-created software is making formal verification mainstream, but I need to stress this point: **buyer beware**, because the number of folks with real formal verification experience is *exceptionally, exceptionally, exceptionally small* because you had to be a little delulu to focus a career on software correctness as it wasn't a path to make money and put food on the table.

For the last five months, I've had the pleasure of working under the Antithesis CEO Will Wilson, previously co-founder of FoundationDB, who delivered a banger of a talk called "[We won, now what](https://www.youtube.com/watch?v=9O6T-iyC4yA&ref=ghuntley.com)" (must watch) where in the clip below he articulates the changes coming for this very small community....

0:00

/3:04

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/media/2026/12/software-correctness-is-a-strange-cult-1_thumb.jpg)

Fortunately, there's an easy litmus test to sniff out the grifters: *if they start yammering about formal methods, ask, "What kind?"*

If the response to that question doesn't result in going N levels deeper into the topics below and their trade-offs, then walk away...

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2026/12/image.png)\
[https://x.com/wyatt_benno/status/2069107950971482608/photo/1](https://x.com/wyatt_benno/status/2069107950971482608/photo/1?ref=ghuntley.com)

But perhaps the biggest issue facing formal methods is even if you manage to obtain an experienced practitioner (reminder: you won't be able to) will be the problem of overpromising and underdelivering.

> In games, there are clear winners and losers. In verification, you can prove that your theorem is correct, you can prove that your theorem is incorrect, but absence of a proof for a theorem does not imply that the theorem is incorrect, it is possible that you just haven't found the proof. This means the feedback you get when writing a proof is limited as you cannot rely on your inability to progress as a signal about your theorem, it is plausible that you are the problem. This is why QuickChick, a testing tool descending from the famous QuickCheck of Haskell that introduced Property-Based Testing to the world, exists in Rocq ecosystem as one of the three most popular packages. If verification was strictly superior to testing, QuickChick would have no reason to exist, but it serves a very crucial role that the verification process needs, **falsification**. I had said that the absence of a proof does not imply that a theorem is wrong, but the witness of a violation of the theorem definitely does. Random testing is the prime suspect for finding such counterexamples, pulling the verifier out of the rabbit hole of going through many useless paths in the proof search before giving up, because the theorem is ultimately wrong, there is no proof to be found.

[Test, don't (just) verify](https://alperenkeles.com/posts/test-dont-verify/?ref=ghuntley.com)

![](https://static.ghost.org/v5.0.0/images/link-icon.svg)

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/thumbnail/image-e037c402-c74e-41dd-9643-54f85272c185.png)

above snippet from this blog post and it's worthy of a read

Hillel Wayne, the author behind [the TLA+ book](https://logicforprogrammers.com/?ref=ghuntley.com) and a software consultant who specializes in formal methods and specification recently joined Antithesis and expended further about the pit-falls of formal verification and why he, himself is leaning towards property based testing (PBT).

[Why Antithesis? | Antithesis](https://antithesis.com/blog/2026/hillel-joins-antithesis/?ref=ghuntley.com)

Formal methods and deterministic simulation testing make different tradeoffs in the verification space.

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/icon/favicon-675a99ff-ef0f-4a47-8a69-e6d3d78548ac.png)Antithesis Hillel WayneDeveloper educator

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/thumbnail/66bf957e931ece75fc14cc5c65637ceaed5cebd972cc974458e1e26c97a9321c-ba03d00a-be70-4d08-af72-35a8c5997145.jpg)

hillel digs pbt

If this blog post comes off as promotion, I want to assure you it isn't as in fact, as of last week, I no longer work at Antithesis and recently joined Tobi at Shopify to put everything into practice.

## what is antithesis

Antithesis is a company full of people who care about software correctness. The community of people who care about software correctness is so small that a significant majority work for a single company called Antithesis.

Their main flagship product is a deterministic hypervisor and state-of-the-art fuzzer that's able to reproduce, at the opcode level, your nastiest bug in existence. If you are building a distributed system, then you should use it.

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2026/11/patch-the-planet.029.png)\
the pyramid of backpressure

How it works under the hood at a higher level is through applying the techniques of property-based testing in conjunction with their SOTA fuzzer. So when you define your properties for property-based testing, what happens is the platform will run those tests and act as a 'agony box' to explore scenarios (ie. fault injection/chaos) where these properties no longer hold true and because the hypervisor is deterministic, you can perfectly reproduce the defect.

## property-based testing

The problem with example based tests (unit tests) is that they only test what you specify, so edge cases slip through. That's where property-based testing comes in. It has been around for years, and you should be using it.

Antithesis produces two open-source libraries you should use day-to-day even if you don't have access to the platform, because these libraries underpin the platform itself and as new research is dropped it is incorporated into them.

The first library is [Hegel](https://hegel.dev/?ref=ghuntley.com), an universal property-testing engine written in rust which has FFI adapters to all the major programming languages out there. If your language of choice is not implemented, then kick off a loop to implement the bindings for your language. As the core engine gets better, your implementation will be uplifted. Use this for all backend and desktop applications

The second library is [Bombadil](https://github.com/antithesishq/bombadil?ref=ghuntley.com) which is a universal property-testing engine for websites and applications (ie., mobile, desktop and terminal).

## these models currently suck at writing properties

but they are getting better at this. One of the things that makes writing a good property hard is a because it's because an LLM has to infer what matters in your domain. With example-based tests, you can write lots of really low value tests, but the real juice is when a master of a domain directs LLMs to author high-value things; for example, in the case of payment processing, you might want to ensure that a customer is only charged once or only ever refunded once as properties, which then frees up the machine to explore state space scenarios to find counterexamples.

Both Hegel and Bombadil come with skill packs that help steer the LLM when authoring tests with the libraries. You should use them.

[GitHub - hegeldev/hegel-skill: An agent skill for writing Hegel tests](https://github.com/hegeldev/hegel-skill?ref=ghuntley.com)

An agent skill for writing Hegel tests. Contribute to hegeldev/hegel-skill development by creating an account on GitHub.

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/icon/favicon-b47db24f-7333-44ca-9c1b-5ce1ab574b0f.png)GitHub

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/thumbnail/hegel-skill-74cbf0bd-9de5-42b9-8ddd-8feb7212352d.png)

[bombadil/.agents/skills at main · antithesishq/bombadil](https://github.com/antithesishq/bombadil/tree/main/.agents/skills?ref=ghuntley.com)

Property-based testing for web and terminal UIs. Contribute to antithesishq/bombadil development by creating an account on GitHub.

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/icon/favicon-92f59270-7e5c-46ce-8dd2-382df22ec322.png)GitHub

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/thumbnail/bombadil-31becb9a-33e7-4892-a2f8-df4f0e737b6d.png)

## you need a property catalog

By now I'm hoping you have already installed Hegel/Bomdadil; I'm going to assume you have.

Now one of the hardest things about properties is getting people to think about properties. It's a new way of thinking about software validation and testing. Fortunately, the folks at Antithesis have a skill pack you can use without the platform that will blast thousands of dollars' worth of tokens to walk through your codebase and generate a property catalogue.

[GitHub - antithesishq/antithesis-skills: AI Skills for Antithesis Users](https://github.com/antithesishq/antithesis-skills?ref=ghuntley.com)

AI Skills for Antithesis Users. Contribute to antithesishq/antithesis-skills development by creating an account on GitHub.

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/icon/favicon-f0e4e99a-c80c-42a5-88df-b42f2a8123c6.png)GitHub

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/thumbnail/antithesis-skills-84667dd3-40cf-4f67-9f87-d5c707136db9.png)

Once you have that property catalog, you can use, in conjunction with the Bombadil and Hegel, skill packs to generate high value properties.

The prompt is simple:

> Utilize the antithesis-research skill and generate a property catalog. Use as many agents as you desire to create the catalog and when the catalog exists create property based tests in \[Hegel|Bombadil\] using the \[Hegel|Bombadil\] skill packs. Do not fix problems surfaced by authoring the property based tests but instead create a report in markdown one per issue detected in faults/\<issue-name>.md.

See here for a preview of what a property catalogue will look like:

[overalls/antithesis/scratchbook at trunk · ghuntley/overalls](https://github.com/ghuntley/overalls/tree/trunk/antithesis/scratchbook?ref=ghuntley.com)

\[experimental\] An AI-first developer platform that you own. - ghuntley/overalls

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/icon/favicon-6634d999-ce7a-4dde-b481-c1e82106646c.png)GitHub

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/thumbnail/overalls-7fa9de77-5138-48bd-a0c4-ef97bf5eb194.png)

From there start the journey of repairing faults surfaced (you will find heaps).

## verifying existing software

Alright, sweet. So now you've got a property catalogue; you're using the latest and greatest in property test executors. The question that's in your head right now is: how do we take this to 11?

First up, I must stress: if you're building a serious distributed system (ie., Jepsen), you should use the Antithesis platform. It's expensive, yes, but the platform is crazy good.

If you aren't doing Jepsen-style work, then you can verify existing software through a singular prompt in this manner once you have your catalogue:

> "Alright, I want you to mega cook. I want you to swarm agents that communicate with each other. I want you to focus on this objective: We've got these property-based tests and we're running on Linux and I want you to utterly fuck with this software. It's your job to do chaos testing. I want you to skew clocks. I want you to tear disks, fuck with disk writes/reads and drop IO. I want you to drop network connections or whatever using netem. Also fuck with CPU and memory - there are no limitations. I want you to use any fucking anything thing that you could possibly dream of to actually do fault injection and I want you to find counterexamples where this software will break, where these property-based tests will break because you've you've created this massive like agony box of pain like dune. It's your job to like to just fucking annihilate this software and you may install any software you desire via sudo to achieve this objective. Use the Antithesis skills and \[Hegel|Bombadil\] skills but do not run a workload on the Antithesis platform.
>
> Assume I'm "xqc" and have zero idea what I'm doing, I've engaged you to be my own personal super-overlord. Dear Opus, do not fail or I fire you and use Astra instead.
>
> IMPORTANT: Do not implement fixes when you find the problems instead write them to a report as seperate markdown files in fault/<\*.md> so I can decide what to do next.
>
> ALSO IMPORTANT: You may use web search tools if need be, but generally restrict your outbound network connectivity. Do all this work self-contained. Don't go external from the machine where we're doing this agony."

I'm serious. It's that simple. Run that in a couple of loops and kiss $10k+ USD goodbye in tokens.

You don't need to do formal methods. Formal methods are good, but all you really need to do is shake the trees of your existing software with the right techniques, and you will find gold.

ps. If you are using Nix and you truly want to take this to 11, then do the above with the below...

[Rewind VM: deterministic Linux VMs you can scrub, rewind and fork](https://rewindvm.dev/?ref=ghuntley.com)

Rewind VM runs a Nix build, a test suite or any Linux command inside a deterministic KVM virtual machine. Scrub the run back to any step, attach gdb there, and fork it with a new seed.

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/icon/mark-5a11019f-c25f-4e5c-8048-ce11204d60e4.png)Rewind VM

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/thumbnail/app-failure-8c35a5a2-ab79-4c80-9336-4d93b8e828c0.png)

ps. socials

> 🗞️ automatically verifying software via loops of agony
>
> “Assume I'm [@xQc](https://x.com/xQc?ref_src=twsrc%5Etfw&ref=ghuntley.com) and have zero idea what I'm doing, I've engaged you to be my own personal super-overlord. Dear Opus, do not fail or I fire you and use Astra instead!”[https://t.co/EVFsYrky9J](https://t.co/EVFsYrky9J?ref=ghuntley.com)
>
> — geoff at NeurIPS Sydney (@GeoffreyHuntley) [December 14, 2026](https://x.com/GeoffreyHuntley/status/2132282573242224641?ref_src=twsrc%5Etfw&ref=ghuntley.com)

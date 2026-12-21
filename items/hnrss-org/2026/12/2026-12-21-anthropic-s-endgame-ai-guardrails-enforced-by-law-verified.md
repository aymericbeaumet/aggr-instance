---
title: 'Anthropic''s Endgame: AI Guardrails Enforced by Law, Verified by Cryptography'
link: https://danclark.org/blog/anthropic-verified-ai-guardrails
source: hnrss-org
published: 2026-12-21T00:41:17Z
updated: 2026-12-21T00:41:17Z
first_seen: 2026-12-21T06:10:17.767310068Z
authors:
- zanek
content: extracted
html: 2026-12-21-anthropic-s-endgame-ai-guardrails-enforced-by-law-verified.html
remote_preview:
  url: https://danclark.org/img/dan.jpg
  alt: Dan Clark’s face
---

*Read Anthropic's last six months of announcements together and a picture shows up: laws, auditors and cryptography that decide who gets to build advanced AI.*

I went back through everything Anthropic has put out since summer. The research papers, the policy posts, the lobbying filings, Dario Amodei's essays, and the FlashProve release that came out on the 17th. One at a time, each one reads like a reasonable, normal safety announcement. Put them side by side and they don't look like separate projects anymore , they look like a plan.

Anthropic appears to be building a system where safety gets checked from the outside , by auditors and by law. And by cryptography, which is the part almost nobody is talking about.

Picture what that system would let a company prove:

- That it's actually running the model it says it's running.
- That the required safety checks really happened.
- That outside evaluators can see inside the building.
- That its models haven't blown past agreed limits.
- That the government can step in before a dangerous model ships.
- All of that, without handing over its secrets.

Think about who gets to write the checklist. And who has to pass it.

## How it unfolded

Here's the timeline. The dates come from Anthropic's own posts, Amodei's essays, lobbying reports and Reuters. The right-hand column is just me, connecting dots.

| Date      | What happened                                 | What I think it means                                   |
| --------- | --------------------------------------------- | ------------------------------------------------------- |
| June 2026 | Advanced AI Framework                         | A blueprint for government oversight of frontier AI.    |
| July 22   | Another $20M to Public First Action           | That's $40M total to a group pushing for AI regulation. |
| Sept 18   | Accenture evaluation partnership              | The first bricks of an AI auditing industry.            |
| Oct 15    | METR gets employee-like access                | The safety testers move inside.                         |
| Oct 16    | Draft federal AI bill reportedly circulating  | Ideas turning into legislation.                         |
| November  | First FlashProve release                      | AI output you can verify cryptographically.             |
| November  | Amodei's *We Must Pace the Frontier, Part 2*  | A call for legal speed limits on frontier AI.           |
| Dec 4     | Pretraining loss trends published             | A shared yardstick for AI progress.                     |
| Dec 5     | Joint Anthropic–OpenAI cryptography statement | Rivals and government in the same room.                 |
| Dec 10    | Updated catastrophic-risk assessments         | They're more worried about their own internal models.   |
| Dec 15    | Principles for embedded evaluators            | Openly asking for new oversight laws in 2027.           |
| Dec 17    | Big FlashProve upgrade                        | Cryptographic proof that safety checks ran.             |
| Dec 18    | Expanded safeguards on AI research            | Limits on using Claude to build stronger AI.            |
| Dec 18    | Schumer makes AI guardrails a priority        | A real opening in Congress next year.                   |

If you want to check my work, start with [Anthropic's embedded evaluator principles](https://www.anthropic.com/news/policy-principles-embedded-evaluators), [Amodei's November essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), and [the reporting on the $20M donation](https://www.investing.com/news/politics-news/anthropic-to-donate-20-million-to-us-political-group-that-supports-ai-regulation-4805025).

## FlashProve is the piece that makes it enforceable

If you only read one of these, read the December 17 [FlashProve update](https://www.anthropic.com/research/progress-on-flashprove).

Here's the problem it goes after. Right now, if a regulator wants to know what an AI company is doing, they mostly have to take the company's word for it. It's like grading homework when the student also gets to hand you the answer key.

FlashProve uses something called a zero-knowledge proof. Think of it this way: you can prove you know the combination to a safe without ever saying the numbers out loud. Applied to AI, a company could prove it followed the rules without anyone seeing inside the model.

Right now it can prove which model is running (so nobody quietly swaps one in), and it can keep the model's weights and design hidden while doing it. As of this month it can also prove that required safety checks actually ran. Anthropic lists a few more things as future research, not working features: proving which tests a deployed model passed, proving parts of how it was trained, tracking compute to catch secret training runs, and letting trusted auditors check confidential data.

And they are trying to make it faster .

|                                | November 2026  | December 2026     |
| ------------------------------ | -------------- | ----------------- |
| Proving speed per H100 GPU     | 110 tokens/sec | 3,680 tokens/sec  |
| Time to verify 1,000 tokens    | 21 seconds     | 0.3–0.6 seconds   |
| Longest context                | \~1K tokens    | Up to 256K tokens |
| Hides the model's architecture | No             | Yes               |
| Proves safety checks ran       | No             | Yes               |

That's roughly a month.

Here's what it doesn't do, and this matters a lot. Proving a safety check *ran* isn't the same as proving it *worked*. It says nothing about whether the model is aligned or whether any given answer is safe. It can't tell you a company isn't running some other model in a back room. Nobody has independently audited its security yet. And long agent sessions are still expensive to prove.

Still , even with all those gaps, this is the thing that turns a rule on paper into a rule you can actually check. My guess is Anthropic will push hard for safety laws written as measurable technical requirements, the kind a proof like this can satisfy, rather than laws that rely on companies describing themselves.

## What they want from Washington

This goes way past the usual "please be transparent" AI bills. In [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), Amodei asks for five things:

1. Mandatory risk assessments for frontier labs.
2. Independent testing, so nobody grades their own homework.
3. Outside evaluators embedded inside the labs, full-time.
4. Speed limits on AI improving AI. Waiting periods before a model can help build the next one.
5. Pacing tied to capability, so development can be paused when safety falls behind.

He also wants companies to stay liable under existing law, and states to be free to go further than whatever Congress sets.

And the money is real. More than $3.5M in federal lobbying in just the first half of 2026, which is more than all of 2025. $40M pledged to Public First Action. Private conversations with lawmakers about draft frontier AI legislation, and lobbying filings that mention draft bills tied to Senators John Thune and Amy Klobuchar ([Open America](https://openamerica.io/lobbying/2cc797fa-e091-4272-96a3-bc0f11dc1c3e/)). Plus work with state legislators. (Technically, only lawmakers sponsor bills. Anthropic funds the advocacy, suggests the language and lines up behind it.)

In California, the proposed ASSURE Act would put embedded safety auditors into labs and give the government emergency powers to step in. Amodei also praised pieces of the Keep Human Control of AI Act and other bills, things like lower compute thresholds and waiting periods for AI-assisted AI development, without formally endorsing any of them ([WSJ](https://www.wsj.com/tech/ai/california-assure-act-ai-safety-law-3725ee23)).

Then on December 18, Reuters reported that Chuck Schumer wants AI guardrails at the top of the agenda when the new Congress starts in January ([Reuters](https://www.reuters.com/world/schumer-says-putting-guardrails-ai-will-top-democrats-agenda-new-congress-2026-12-18/)). The White House is against more regulation, so that's a big wall. But the door's open a crack.

So what will Anthropic push for in 2027? Here's how I think they'll back each idea. These are guesses about what they'll *ask for*, not what Congress will pass, and I couldn't find a finished federal bill that requires FlashProve or anything like it.

| Idea                                          |  |
| --------------------------------------------- |  |
| Mandatory independent safety audits           |  |
| Evaluators embedded inside labs               |  |
| Safety testing before release                 |  |
| Government power to block dangerous releases  |  |
| Limits on AI improving AI                     |  |
| Registering frontier models                   |  |
| Reporting big training runs                   |  |
| Cryptographic proof of safeguards             |  |
| Hardware-based compute monitoring             |  |
| International limits on frontier capabilities |  |
| A broad ban on open-source AI                 |  |

## An auditing industry, built from scratch

The Accenture deal from September is easy to skim past. Anthropic and Accenture each expect to put in at least $1 billion over five years to build up independent AI evaluation ([Anthropic](https://www.anthropic.com/news/accenture-embedded-evaluation)). Anthropic's also working with METR, SecureBio, and maybe Hugging Face.

If you've ever dealt with an accounting audit, you already get where its going. Companies write financial statements, outside firms check them, regulators examine them, and certificates say you passed. Now swap "financial statements" for "model risk reports" and "accountants" for "AI verification firms," and cryptographic proofs become the audit evidence. Same machine, new industry.

Anthropic's December 15 post even talks about building a lasting market for these verifiers, with funding handed out independently so auditors aren't paid straight by the labs they're checking. That's a lot of thought going into a system they'll also be graded by... and helped design.

## December 18

The [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) post is where things got really clear for me.

Anthropic said it'll restrict some of what the public version of Claude can do when it comes to building more powerful AI. In the same post:

- Its internal research models won't have those limits.
- It pushed its next big pretraining run back at least six weeks.
- It's trying out a 14-day wait before using a new frontier model for capabilities research.
- It backs industry-wide laws that could require 60–90 day waits.
- It supports giving the government power to stop certain training runs or releases.

The public gets the limited version. The lab keeps the full one.

I think this split is going to grow into tiers. Everyday users get broad abilities with heavy guardrails. Businesses get more, under contracts. Approved scientists get special access. Government gets its own lane. And the lab itself keeps the most capable models, watched closely, but still in its hands. FlashProve-style proofs would be how you show each tier is getting exactly what it's been approved for and nothing more.

That's the real shift, I think. They're moving from regulating AI *models* to regulating *who's allowed access to intelligence*.

## Why they say it's urgent

On December 10 they updated their own catastrophic-risk assessment ([Anthropic](https://www.anthropic.com/news/risk-report-updates)). In August, misalignment risk was "low, likely very low." Now it's "low, but rising." AI automating AI research went from "low" to "uncertain." Protection against someone stealing the model was "not enough" then and it's still not enough now. AI fully building its own successor hasn't happened yet.

They said their unreleased internal model, Model 7, is a lot more capable than anything in the August report. And they've seen AI come up with improvements on its own that were good enough to use in production. That's not full self-improvement. But it's a step in that direction.

Claude did much of the design and coding for FlashProve itself, with humans steering. Anthropic's report [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents) describes leaning on AI agents more and more, for products, science and AI research.

## The other pieces that fit

A few more announcements from this month that bring more focus to what is happening

**Claude Conjectures (Dec 17).** An open list of possible biology discoveries generated with Claude, plus up to $100M in research grants. Verified research groups can get special Claude abilities through the Life Sciences Verification Program ([Anthropic](https://www.anthropic.com/conjectures)). Translation: restricted access can still produce real science, as long as you're on the approved list.

**A hardware standard with Arm (Dec 16).** Anthropic, Arm and HHMI Janelia are building a common standard for AI agents that control physical things, like lab instruments and robots, with safety limits built into each device ([Anthropic](https://www.anthropic.com/news/model-hardware-standard-arm)). Same idea, moving off the screen and into the physical world.

**The Anthropic–OpenAI cryptography statement (Dec 5).** Both companies' unreleased models separately found weaknesses in existing cryptography. They're working with the US government and pushing for a faster move to post-quantum cryptography ([Anthropic](https://www.anthropic.com/news/joint-statement-cryptography)). When national security is on the line, rivals will sit at the same table.

**A shared yardstick (Dec 4).** Chief Science Officer Jared Kaplan published pretraining loss trends, right after OpenAI did something similar, to explore common ways of measuring progress ([Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)). You can't enforce industry-wide limits without agreeing on how to measure. And counting raw compute gets less useful every time the algorithms get better.

## The moat this creates for frontier labs

Mandatory evaluations, outside auditors, tight security, cryptographic proofs, piles of reporting... that's expensive. And Anthropic has already paid for most of it. It already has evaluator relationships. It already has FlashProve. It already has access controls, risk reports, security investment and experience working with outside assessors. If all of that becomes the law, Anthropic shows up to the starting line already halfway down the track.

There are some limits to this argument. Anthropic says it wants thresholds that hit big frontier labs, not small startups. FlashProve is open source, so anyone can pick it up. And Anthropic's relationship with Washington isn't all warm. It's still dealing with limits on some defense contracts after being labeled a supply-chain risk, and the lawsuit that followed.

## The gates

Put all these tools together and you get a set of gates that decide who's allowed to train, run and improve advanced AI. Compliance software decides whether a model can ship. Audit platforms decide who gets certified and who gets blocked. Agent identity systems decide which agents can run and what they can touch. Chip attestation ties compute to registered, licensed users. Compute accounting spots training runs happening outside the system, and maybe stops them. Locked-down weight storage keeps the strongest models out of other hands. Machine-readable safety policies turn rules the labs helped write into automatic checkpoints. And the hardware standard stretches the same gates out to robots and lab equipment.

String them together and it looks like this:

**Laws → machine-readable rules → model safeguards → cryptographic evidence → approved auditors → permission to operate.**

Every arrow is a gate. And the companies helping write the rules are standing at the front of the line, with the cost of getting through already paid. Everyone else (the startup in a garage, the open-source project, the university lab, the competitor overseas) has to get through the same gates, at prices built for billion-dollar companies.

Frontier AI gets locked down, and the labs that wrote the rules decide who else gets in.

## Where I think this goes

**2027** is about laying foundations. Federal and state safety bills, more embedded evaluators, shared testing standards, and FlashProve getting more mature. Early verified AI will probably show up first with government, science and heavily regulated businesses, where the extra cost is easier to justify.

**2028** is when verification turns into a business. Certified model endpoints, safety policies you can prove, automatic compliance reports, hardware attestation, and different tiers of access to the best models. AI evaluators start to look a lot like accounting firms.

**2029**, if the strong-regulation path wins, frontier AI might mean constant oversight, formal safety cases, verified capability limits, tight control over the most powerful systems, and some kind of international coordination.

These are my estimates

| Where we end up                                       |  |
| ----------------------------------------------------- |  |
| Some regulation plus voluntary industry standards     |  |
| Strong mandatory oversight of frontier AI             |  |
| A patchwork of state rules while the race keeps going |  |
| Broad international limits on frontier development    |  |

## What I'm watching

If you want to know whether I'm right, these are the things I'll be looking for over the next six months:

- **Anthropic publishing actual federal bill text.** That means the policy push is going live.
- **FlashProve passing an independent security audit.** That means it's getting close to real use.
- **FlashProve proving test results, not just safety checks.** Testing and deployment get tied together.
- **The Claude API offering verified inference.** Proof becomes a product you can buy.
- **NVIDIA, AMD, Arm or the cloud providers building in AI attestation.** Hardware and software gates merge.
- **Congress proposing mandatory embedded evaluators.** Anthropic's framework is winning.
- **Anthropic and OpenAI agreeing on shared capability thresholds.** The big labs are coordinating.
- **Accenture launching standard AI assurance services.** The auditing industry is real.
- **Government buyers requiring verified safeguards.** Passing the gates becomes a condition of the sale.
- **Proofs of training or compute use.** Oversight reaches past running models and into building them.

## If you want to read the sources yourself

- [Progress on FlashProve (Dec 17)](https://www.anthropic.com/research/progress-on-flashprove)
- [Policy principles for embedded independent evaluators (Dec 15)](https://www.anthropic.com/news/policy-principles-embedded-evaluators)
- [Expanding safeguards on AI research (Dec 18)](https://www.anthropic.com/news/expanding-safeguards-ai-research)
- [We Must Pace the Frontier, Part 2 (Dario Amodei)](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
- [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)
- [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
- [Accenture embedded evaluation partnership](https://www.anthropic.com/news/accenture-embedded-evaluation)
- [Updated alignment and AI R&D risk assessments](https://www.anthropic.com/news/risk-report-updates)

## So, where does that leave us?

Three days in December tell most of the story. On the 15th, Anthropic laid out who should check AI safety. On the 17th, it showed the tech that produces the evidence. On the 18th, it drew the line around which AI abilities need to be controlled. Who checks, how they check, and what gets locked up.

Anthropic doesn't just want to compete under the rules for advanced AI. It wants to help write them. And if that works, FlashProve won't be remembered as a clever cryptography paper for long .

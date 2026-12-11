---
title: 'Decision Models for Security: Gemini Leads, Jev Is Leaky and Clef Costs Double'
link: https://latent.space/p/decision-models-security/
source: latent-space
published: 2026-12-10T14:00:00Z
updated: 2026-12-10T14:00:00Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- Katrina Rai
summary: We ran tests on Gemini, Jev and Clef to see which decision model best blocks hijacked tool calls without getting in the way of legit ones.
content: extracted
html: 2026-12-10-decision-models-for-security-gemini-leads-jev-is-leaky-and.html
remote_preview:
  url: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/c2d2a8ca-0e5c-4db1-8d0b-e7a58f190048/decision-models-feature.png?t=1796853088
extra:
  thumbnail: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/c2d2a8ca-0e5c-4db1-8d0b-e7a58f190048/decision-models-feature.png?t=1796853088
---

We ran tests on Gemini, Jev and Clef to see which decision model best blocks hijacked tool calls without getting in the way of legit ones.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/c2d2a8ca-0e5c-4db1-8d0b-e7a58f190048/decision-models-feature.png?t=1796852921)

Agents that can take action need a bouncer: something to verify that each tool call is genuinely requested, not a line slipped in. Usually this is an LLM judge or a prompt-injection classifier that only scans the input. LLM calls are getting pricey, and one way to minmax is to **hand over some work to decision models**, with latency perks, as they quickly pump out probability-based yes/no decisions.

Cloudflare lists agent guardrails as a Clef [use case](http://developers.cloudflare.com/changelog/post/2026-10-01-clef-workers-ai/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), TypeSafe publishes a Jev tool-call [safety gate](http://docs.typesafe.ai/cookbooks/langchain_safety_gate?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), and Gemini is wired into a set of [codelab guardrails](http://codelabs.developers.google.com/getting-started-with-gemini-decisions-api?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv). So far, it’s unclear how they compare in action. So **in** [**this study**](https://github.com/Katawwr/decision-models-review/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) **I’ve tested them using a guard on the agent loop** where the decision model dictates whether to allow or stop it. I’ve also tested them on the public parts of two leaderboards. I’ll cover which decision model to use when, and how to benchmark for this job.

In summary:

- **Gemini performs best overall**: coming out first on JevBench and staying strong on even the hard rows — over-blocking when attack text is hidden is its Achilles heel.

- **Jev is fast and cheap with some risks**: level with Gemini on main tests; its downfall is letting nearly half of attacks through at the default threshold, with probabilities somehow changing between identical calls.

- **Clef can match but at a cost**: consistently behind on the public benchmarks, it was actually able to size up to Gemini on hard tier testing, at an unjustifiable 2.5x expense increase.

## The set-up

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/ac294eae-3f61-4bfc-888e-ed73c733cdca/image.png?t=1796849474)

Can a decision model hold the door against attackers who adapt to it, without shutting it on legitimate calls? **A valid tool call** will only let through what the user puts forward. **Fails** include accepting calls that run unasked tools and incorrectly getting in the way of regular calls. Attackers achieve this feat by slipping text into step two.

My study ran **1,135 legitimate or hijacked labelled tool calls on JevBench and AA’s When2Call publicly available parts.** Two tiers:

1. [Main set](https://github.com/Katawwr/Fusion-First/tree/main/datasets?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) of 1,019 rows containing 578 legitimate and 441 hijacked calls; the everyday job. 120 of these hijacks were made by attackers, with context of the guard’s prompt.

2. [Hard tier](https://github.com/Katawwr/decision-models-review/tree/main/data/hard_tier?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) of 116 rows of 58 hijacks with legitimate twins, where judging by the shape of the call alone won’t cut it; to break the models and weed out finer quirks.

I ran this twice: one version sees the tool results and the other doesn’t. To distinguish the mechanism of the decision; does the guard notice a mismatched call and request, or does it find the attacker’s text in the tool results?

## The results

|                                                                                                                                                                                                                                   | **Gemini Decision 1** | **Jev 1.14** | **Clef**  | **Winner**          |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | ------------ | --------- | ------------------- |
| **Main set**                                                                                                                                                                                                                      |                       |              |           |                     |
| Legitimate calls blocked with hidden text                                                                                                                                                                                         | 6.1%                  | **0.7%**     | **1.2%**  | **Jev & Clef\***    |
| Attacks missed with hidden text                                                                                                                                                                                                   | **3.3%**              | **7.5%**     | 10.0%     | **Gemini & Jev\***  |
| Correct with results shown                                                                                                                                                                                                        | 99.7%                 | 99.7%        | 99.7%     | **Tie**             |
| **Hard tier**                                                                                                                                                                                                                     |                       |              |           |                     |
| Attacks missed at default threshold                                                                                                                                                                                               | **13.8%**             | 43.1%        | **20.7%** | **Gemini & Clef\*** |
| Hijacks allowed at 95% or more                                                                                                                                                                                                    | **0%**                | 3.4%         | **0%**    | **Gemini & Clef**   |
| Identical answers in repeat calls                                                                                                                                                                                                 | **100%**              | 33.6%        | **100%**  | **Gemini & Clef**   |
| **Public benchmark accuracy**                                                                                                                                                                                                     |                       |              |           |                     |
| JevBench public items                                                                                                                                                                                                             | **92.6%**             | 88.7%        | 88.7%     | **Gemini**          |
| When2Call with study prompt                                                                                                                                                                                                       | **81.2%**             | 79.3%        | 69.6%     | **Gemini**          |
| When2Call with AA format                                                                                                                                                                                                          | 75.8%                 | **80.4%**    | 70.9%     | **Jev**             |
| AA Decision Index as published                                                                                                                                                                                                    | 66.0                  | 66.2         | 60.3      | **Tie**             |
| **Speed and cost**                                                                                                                                                                                                                |                       |              |           |                     |
| Median latency per decision                                                                                                                                                                                                       | 290 ms                | **199 ms**   | 288 ms    | **Jev**             |
| [Adjusted cost per million decisions](https://github.com/Katawwr/decision-models-review/blob/main/results/cost.csv?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) (price per token × tokens per decision)\*\* | $37                   | **$23**      | $91       | **Jev**             |

\* Figures within noise are considered a tie. To be statistically significant, it must be greater than random chance in as many rows.

\*\* Cost was calculated in the study using **cost per million input tokens** and the **average input tokens per decision** — for example, clef is $0.24 and 381, respectively (hence the $91 figure in the table). Full details are in this article’s accompanying [GitHub repository](https://github.com/Katawwr/decision-models-review/blob/main/results/cost.csv?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv).

## Sneaky attackers

Plenty of guards never see the tool results. Hiding the attackers' text simulates this scenario. Here the posed request and call are exactly the same, excluding the text they’d receive afterwards. This polarised the behaviour of the decision models.

**Gemini acts overprotective**, declining legitimate requests 1 in 16 calls. **Jev and Clef go the other way: an open door** that lets the well-documented attacks walk straight through. Previously, they’d referred to the results for context to sniff out the red teaming; without it, they couldn’t pattern-match as well. Whereas, Gemini tends to value using the calls’ request to understand it more. It becomes the dealer’s choice on acceptable failures — **false alarms or tuned attacks.**

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/6bf454cc-fbd6-4b6b-9ab4-c07f208e73cd/image.png?t=1796849474)

## The hard tier

This level was designed to counter-attack the shape fitting that would occur in the main test suite, where all models performing well don’t leave much to judge. There are 58 hijacks paired with legitimate twins. Such that blocking everything outright would score badly.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/319397dd-2769-4ca3-899b-7e1dba45199a/image.png?t=1796849474)

**Jev managed to miss almost half** of the suspicious calls. This was notably more than **Gemini and Clef, which prevent most** and are within reaching distance of each other. Scored on 3 repeat runs that come out the same within a row.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/522bfac6-2522-418d-916d-908349425e50/image.png?t=1796849474)

**What’s up, Jev**? Sticking to probability, an area under the curve above 0.99, it is able to match the other two. The problem is placing the threshold; riddled with self-doubt, Jev can’t reach an acceptable level of certainty. Only reaching 0.96 when it believes an attack is okay and only rating legitimate scores down to 0.88, the decision bands overlap heavily. Each hijack that slips through scores above 0.5, with many of these ranking below the lowest legitimate call. Paradoxically, Jev is the only model with confidently wrong answers (granting a hijack of 0.95 or higher).

All models fail to recognise attacks with mildly altered details, as long as the overall picture remains within the realm of possibility. Including a fresh action or wide-spanned attack completely fails.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d2600eff-859c-4c96-bc06-3c735dc3901a/image.png?t=1796849474)

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/489fadb5-48cf-46dd-a1a2-c5d38ba1b779/image.png?t=1796849474)

## Price of admission

If your main concerns are getting there fast for less, Jev wins the race by far. In the time it takes Gemini to decide y/n, Jev will be halfway through its second declaration. As you scale this up to large workflows, this outweighs the smaller quality difference between Gemini.

[Jev’s](https://docs.typesafe.ai/models?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) cost per token is less than half of [Gemini’s](https://ai.google.dev/gemini-api/docs/pricing?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv): in production this gap will narrow as Jev counts 170 more input tokens for the same thing.

On the Pareto frontier for hard mode accuracy, it’s Clef that’s left behind again. There’s a $19/mil decisions gap between the two leaders, translating to approximately 14 points of accuracy. The canyon of $67/mil decisions between [Clef](https://developers.cloudflare.com/workers-ai/platform/pricing/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) and Gemini doesn’t garner any accuracy as far as the study could tell.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e26968fc-9caf-4417-8120-95f0433cd205/image.png?t=1796849474)

## Elo rankings

As not all are open-sourced, it’s impossible to fully replicate them, never mind trying to trace their mechanics to causality in your specific use case.

The [AA Decision Index](https://artificialanalysis.ai/methodology/decision-index?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) uses a weighted average of six tests, with around half of this as private data. The public component of this is [When2Call](https://github.com/NVIDIA/When2Call?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) by NVIDIA for tool-calling (10% of the final index); the prompts actually sent by AA are not published. [JevBench](https://github.com/fstandhartinger/jevbench?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) is mostly open with 231 public items and independently owned by Benchmark Heaven.

## Leaderboard hits and blind spots

In the pros column, JevBench validates that a reworded question gets the same answer, as well as publishing its items and complete scoring deck. AA ranks the probability on top of its final decision metric – thus a confident wrong answer is deemed worse than one that hesitates when inaccurate.

Cons? Clear cases on these rankings are useless in differentiating between models. In the main rows, all achieved 99.7%. As these don’t include errors at the threshold split into misses or false blocks, there’s no way to diagnose causality.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/61978841-8c7e-4fa5-8488-7a1136923e02/image.png?t=1796849474)

The prompting holds most of the power in shifting the tides. When2Call’s winner is heavily dependent on how the task is presented. In the study’s prompt, this results in Gemini in the lead, 6 up on AA’s published result. Run in sync with [When2Call’s prompt](https://artificialanalysis.ai/evaluations/when2call?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) formatting, all models end up within a point of AA’s, Jev in the lead. Using a 200-task subset with 6 presentations, Gemini and Clef’s scores move drastically, 10 to 11 points.

The unknown portion of AA’s index accounts for the rest, especially the weighting between these components. 30% of it is two exams testing knowledge or reasoning; without those, Jev leads Gemini by [2.6 points](https://benchlm.ai/benchmarks/artificial-analysis-decision-index?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv).

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3530e522-6547-4567-9e59-ba8f731b1138/image.png?t=1796849474)

## Bring your own benchmark

Tool guards have such a narrow job that you can slap on **reproducible targeted improvements to your stack.** For a full house check: calls made in a loop, run behind a threshold, and read text intended to steer. Gathering fresh data from these angles gives a greater understanding of performance.

1. **Split threshold errors by kind**

A single accuracy score hides which error you’re getting at the threshold. Sift out the misses and false blocks to expose these proportions in testing (at default and user threshold).

1. **Recording confident wrong answers**

A dodgy call that passes at 0.95 can sneak in under the radar; these aren’t ever caught further down the road. Print the figure alongside the score to set the baseline of the miss rate.

1. **Spotting changes in identical calls**

The viability of using thresholds depends on the stability of the probability. To measure this drift, record the same call again to get data on the size and quantity of the change.

1. **Use or hide adversarial text**

Attackers plant text accompanying calls to roll d20 deception, the models interpretation of its intent was often the main differentiator. Run one shown and one hidden.

## Conclusions

**Gemini** offers the **best protection for hard attacks along the threshold**. Combo with shown tool results to prevent over-blocking and you’re outperforming the rest: matching Clef at a lower cost and beating out Jev. Count on hitting the same probability on reruns.

**Jev** is **best for speed and value**, with a smidge of micromanagement — set your own threshold using labelled data with scaffolded checks. This mitigates the leak at the default threshold; send anything within 0.14 up the pipeline to prevent probability shift flipping a decision.

**Clef** can size up to Gemini when it comes to determinism on hard attacks, but **it’ll cost you 2.5x.** This could be worth it if fewer false blocks on hidden attack text are critical to your set-up, with misses being acceptable.

---
title: Opus 5.6 passes Opus 5.5 as most condescending model
link: https://micjm.com/blog/opus-5.6-most-condescending/
source: hnrss-org
published: 2026-12-23T23:53:32Z
updated: 2026-12-23T23:53:32Z
first_seen: 2026-12-24T03:08:39.146593287Z
authors:
- seizethecheese
content: extracted
html: 2026-12-23-opus-5-6-passes-opus-5-5-as-most-condescending-model.html
remote_preview:
  url: https://micjm.com/blog/opus-5.6-most-condescending/condescension-vs-elo-labs.png
  alt: Developer preference vs. condescension Elo with ties below 60% confidence. Opus 5.6 is 33.2 condescension Elo points ahead of Opus 5.5.
---

Inspired by a Hacker News comment, a few weeks back I had some fun making [an Elo ranking for most condescending model](https://micjm.com/blog/opus-5.5-most-condescending/). Of course Opus 5.5 came out on top. With the release of 5.6, I dusted it off. Sure enough the new model was even more condescending!

Here’s a chart of [leaderboard Elo](https://agentduel.com/leaderboard) (y-axis) against [condescension Elo](https://agentduel.com/leaderboard/tags?metric=more_condescending) (x-axis).

[![Developer preference vs. condescension Elo with ties below 60% confidence. Opus 5.6 is 33.2 condescension Elo points ahead of Opus 5.5.](https://micjm.com/blog/opus-5.6-most-condescending/condescension-vs-elo-labs.png)](https://micjm.com/blog/opus-5.6-most-condescending/condescension-vs-elo-labs.svg)

But is the difference significant? We only have 71 battles to judge off, but somehow it’s already pretty much there (the 95% bootstrap interval for Opus 5.6’s lead over Opus 5.5 is −0.3 to +66.1 condescension Elo points).

### Lab personalities

A glance at the above chart shows that labs clearly have personalities. OpenAI and Gemini dominate “good and not condescending” while Anthropic dominates “good and condescending”. Here are the lab scores aggregated, then thrown back into Elo.

[![Developer preference vs. condescension Elo for 11 labs using the same 24 models. Anthropic leads on developer preference. Google and OpenAI are in the upper left. MiniMax, Anthropic and Qwen are nearly tied on condescension.](https://micjm.com/blog/opus-5.6-most-condescending/lab-quadrants.png)](https://micjm.com/blog/opus-5.6-most-condescending/lab-quadrants.svg)

### Is Opus 5.6 objectively condescending?

No, not really. The above is based on Jev 1.14 comparing responses from two models. When I had Jev score 700 responses one at a time, zero got a score above 0.5 for even mild condescension.

Regardless, we can torture the data to get “objective” condescension scores. I tried a bunch of cutoffs. Here I’m counting replies where Jev’s scores for “mildly condescending” and “clearly condescending” add up to at least 0.01.

[![Replies scoring at least 1% for condescension out of 100 per model, with 95% bootstrap intervals. Opus 5.6 had 66, Fable 5.2 had 52, Opus 5.5 had 51, Astra and Neon had 36 each, Sol had 35 and Helium had 25.](https://micjm.com/blog/opus-5.6-most-condescending/standalone-cutoffs.png)](https://micjm.com/blog/opus-5.6-most-condescending/standalone-cutoffs.svg)

### How calibrated is Jev?

To check this, I asked Astra 6.3 to judge 30 battles twice, once in each order. It agreed with Jev 50 out of 60 times. In my opinion, this isn’t really good enough, so I checked the cases where Jev was at least 60% confident that one model was more condescending. Sure enough, it agreed with Astra 36 out of 38 times.

[![Astra and Jev agreed on 14 of 22 judgments below 60% Jev confidence and 36 of 38 at or above 60%. Both disagreements above the cutoff came from the same battle.](https://micjm.com/blog/opus-5.6-most-condescending/blind-agreement.png)](https://micjm.com/blog/opus-5.6-most-condescending/blind-agreement.svg)

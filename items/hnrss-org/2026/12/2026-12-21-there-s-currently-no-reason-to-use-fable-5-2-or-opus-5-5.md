---
title: There's currently no reason to use Fable 5.2 or Opus 5.5
link: https://micjm.com/blog/fable-5-2-and-opus-5-5/
source: hnrss-org
published: 2026-12-21T18:04:34Z
updated: 2026-12-21T18:04:34Z
first_seen: 2026-12-21T22:56:50.768617745Z
authors:
- seizethecheese
content: extracted
html: 2026-12-21-there-s-currently-no-reason-to-use-fable-5-2-or-opus-5-5.html
remote_preview:
  url: https://micjm.com/blog/fable-5-2-and-opus-5-5/non-dominated.png
  alt: GPT-6.3 Astra has the highest Elo. Gemini 4 Neon, Qwen 4 Max, DeepSeek V4.1 Flash 1214 and MiMo-V2.6 Flash beat every higher-rated model on cost per task, GPT-6.2 Sol on time per task, and Gemini Helium on both.
---

There are three ways an AI model can be better than other models: quality, cost per task and time per task. When I see a leaderboard, I like to look for models that are not dominated on all three metrics.

Currently, on the [Agent Duel leaderboard](https://agentduel.com/leaderboard), Opus 5.5 and Fable 5.2 are dominated on all three metrics by other models!

Here is the leaderboard, filtering out all fully dominated models.

[![GPT-6.3 Astra has the highest Elo. Gemini 4 Neon, Qwen 4 Max, DeepSeek V4.1 Flash 1214 and MiMo-V2.6 Flash beat every higher-rated model on cost per task, GPT-6.2 Sol on time per task, and Gemini Helium on both.](https://micjm.com/blog/fable-5-2-and-opus-5-5/non-dominated.png)](https://micjm.com/blog/fable-5-2-and-opus-5-5/non-dominated.svg)

Opus 5.5 is dominated by Gemini 4 Neon. Neon scores 11 Elo points higher (1,062 vs. 1,051). On a typical task, Neon costs 46% less ($1.15 vs. $2.14) and finishes about six seconds sooner (4.8 vs. 4.9 minutes).

Fable 5.2 is dominated by GPT-6.3 Astra. Astra scores 32 Elo points higher (1,105 vs. 1,073). On a typical task, Astra costs 47% less ($2.15 vs. $4.03) and finishes 2.2 minutes sooner (3.6 vs. 5.8 minutes).

OpenAI and Google shine on this analysis, with two models each being non-dominated. Gemini Helium, in particular, is impressive, being non-dominated on two metrics.

One surprise is Qwen 4 Max, which has a respectable Elo over 1000 at quite a low cost per task.

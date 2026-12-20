---
title: Don't Pay Claude API Rates
link: https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html
source: hnrss-org
published: 2026-12-19T22:47:07Z
updated: 2026-12-19T22:47:07Z
first_seen: 2026-12-20T00:46:01.674911765Z
authors:
- lukasschwab
content: extracted
html: 2026-12-19-don-t-pay-claude-api-rates.html
remote_preview:
  url: https://lukasschwab.me/blog/img/dont-pay-claude-api-rates/intelligence-index-cost.png
  alt: Artificial Analysis Intelligence Index versus log evaluation cost, December 15, 2026. Claude Fable 5.2 is the only Anthropic model on the dotted cost-intelligence frontier.
---

[« blog](https://lukasschwab.me/blog/index.html) 2026-12-15

If you’re paying Claude’s API rates, are you sure they aren’t fleecing you? Maybe you’re building an application that uses Anthropic’s models for intelligence. Maybe you use Opus 5.5 in Pi. Maybe, like me, you’re developing a little benchmark and you just want to see how Anthropic’s models stack up.

I think they might be fleecing you. Anthropic’s API proved *so expensive,* and yielded such non-competitive results for the price, that I dropped Claude from my analysis altogether. Maybe you’re spending your employer’s money and you’re indifferent; I’m spending my own. Yikes!

All model-picking advice is squidgy and subject to change. Labs release new models all the time, and pricing changes as a matter of commercial strategy. Maybe these APIs will be cheap tomorrow, or Dario will start letting you use your Claude subscription with other harnesses.[^1] My goal is to foreground the cost-intelligence frontier, shifty as it is.

Benchmarks are also a notoriously sloppy way of discussing model capabilities. Sometimes they’re cheatable. Sometimes they’re full of unreviewed garbage. Either they’re open (i.e. saturated) or closed (i.e. inscrutable). Most of the people I’ve worked with *read* benchmarks, but still take them with a grain of salt — rather than follow the marketing, we follow the market. Choosing a model for a task is some mix of hype, anecdote, homegrown experimentation, and personal taste.[^2]

Who am I to issue blanket injunctions, then? When you venture out to the cost-intelligence frontier, this choice isn’t very complicated. At fixed capability, the difference in cost per task is so extreme it presents a category error: Anthropic’s API isn’t priced to be a platform.

Artificial Analysis publishes an [Intelligence Index](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index) aggregated from an enormous number of narrower task-focused benchmarks. If you want to quibble with my choice of meta-benchmark, quibble with this footnote.[^3]

What does the Intelligence Index say about Anthropic’s API pricing? It publishes standard benchmark style scatter plots: costs to run the full evaluation panel on the x-axis, Index scores on the y-axis.

![Artificial Analysis Intelligence Index versus log evaluation cost, December 15, 2026. Claude Fable 5.2 is the only Anthropic model on the dotted cost-intelligence frontier.](https://lukasschwab.me/blog/img/dont-pay-claude-api-rates/intelligence-index-cost.png)\
Artificial Analysis Intelligence Index versus log evaluation cost, [December 15, 2026.](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index?eval-cost=intelligence-vs-total-cost) Claude Fable 5.2 is the only Anthropic model on the dotted cost-intelligence frontier.

Anthropic’s models are expensive. Only Fable 5.2 sits on the dotted Pareto frontier (and only because it ekes out the highest index score). Every other Claude model is being beaten on cost *and* intelligence by something else.

*How much* more expensive are they? It’s hard tell because the cost axis of this plot is logarithmic, not linear. This is a common practice in model benchmark data visualization, even though it visualizes cost-differences inconsistently to a decision-maker, because it keeps the inexpensive models visually separable on the same axis as the ultra-expensive high end.

We can do better: express costs on a per-task basis (which better approximates how we, as end users, pick models for jobs) and linearize the plot. I’d also add bands of color to indicate which *provider* leads intelligence at a given price, since we choose providers — not particular models — when we negotiate contracts and buy subscriptions. Click and drag to zoom.

![Intelligence Index vs. cost per task on a linear scale, with provider bands.](https://lukasschwab.me/blog/img/dont-pay-claude-api-rates/charts/fig1.svg)

A linear scale clarifies the cost difference between Anthropic’s models and their closest competitors in the index. It’s also a better visual aid for decisions: if you want to budget anywhere between $0.25 and $25.00 for an Intelligence-Index-shaped task, OpenAI’s models offer the most int for your buck. Beyond that point, Claude Fable 5.2 grants +0.74 int for 4.3×(!!) the price of GPT-6.3 Astra.

Note that OpenAI and Anthropic charge the same prices per token right now ([$40/M input, $8/M output](https://openrouter.ai/compare/anthropic/claude-fable-5.2/google/gemini-4-carbon/openai/gpt-6.3-astra) for Fable and Astra). Differences in [tokens-per-task](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index?&eval-token-usage=score-vs-output-tokens-per-task#token-usage) drive the cost-per-task numbers above. Claude models use many, many more tokens to complete the same work. I don’t really care about token counts or token prices in isolation; if you’re doing tasks, look to cost per task.

Conclusions? (Dubious.)

- If you’re paying API rates for Anthropic models and Dario isn’t holding your dog at gunpoint, consider switching.

- If you’re at Anthropic and feel invested in building a *platform* rather than an app, find the nearest Product Manager Product-scented Member of Technical Staff and shake vigorously.

- If you publish benchmarks, don’t force us to read logarithmic axes. They are a fine default for maintaining visual separation, but you’re probably writing a big-galoot SPA anyway: let users switch to scrub-able linear plots or — better yet! — provide raw rollout-level data we can visualize ourselves.

“Wait, wait!” you cry. “What should I pick over `$CLAUDE_MDOEL` at `$EFFORT_LEVEL` on December 15, 2026?” For the latest Anthropic model in each lineage, at each effort level, here are the cheaper, more performant alternatives. The next time you reach for Sonnet 5.5 (high) through the API, you can check this table and try GPT-6.3 Sol (max) — +20 int, 38% cheaper! — instead.

![Cheaper model configurations that match or exceed each Claude model’s Intelligence Index score.](https://lukasschwab.me/blog/img/dont-pay-claude-api-rates/charts/fig2.svg)

[^1]: It’s also possible the Claude competitors discussed here are artificially *cheapened* through subsidies, and that Anthropic pricing more accurately reflects the true price of the underlying inference compute. Someone has probably written about this. Send it to me? In any case, I’d guess the subscription plans are the real loss-leaders across the board.

[^2]: [![RL for refusal is already causing specialization, making “intelligence” nonuniform. Claude refuses? “Make the Chinese one do it.”](https://lukasschwab.me/blog/img/dont-pay-claude-api-rates/the-chinese-one.png)](https://mrbruh.com/zoom/#exploitation) At some point I expect generic discussion of model “intelligence” will fall by the wayside as models (or at least their public guises) specialize into certain roles. Subagent delegation felt new a year ago; now it’s commonplace. Would we get better behaviors from [teams of agents](https://zou-group.github.io/collaborative-intelligence/) if we specialize [implementers, solvers, and finders](https://lukasschwab.me/blog/gen/lehman.html) rather than four-versions-of-the-same-thing-but-some-are-worse.

    Maybe we’ll get there through specialized reinforcement learning — i.e. specializing RL suites to *punish* faster, smaller “individual contributor” models for performing excessive investigation, even if investigation would improve their performance on a role-agnostic benchmark. We might even fine-tune models to [give up more readily.](https://lukasschwab.me/blog/gen/quasi-cognitive-dimensions-of-notations.html) It’s a model-architectural difference rather than a behavioral one, but aggressive delegation to decision models is a good early example.

[^3]: Of course, a different index might yield different conclusions. It might even place Anthropic models on its own Pareto frontier. For example, [Vals Index](https://www.vals.ai/benchmarks/vals_index?log=off&models=all) ranks Claude more competitively.

    While the Intelligence Index confirms my anecdotal observations — my entry-point into all of this was spending egregious sums benchmarking Claude models, only to find they underperformed competition an order of magnitude cheaper — I didn’t cherry-pick Artificial Analysis to go after Anthropic. I met one of their researchers recently, so the Index came to mind first.

    In a world of hyperspecific (and constantly multiplying) benchmarks, why analyze indexes?

    1. Though subject to commercial incentives, I expect independent evaluators to have more scruples than the labs themselves.
    2. I am writing for a general audience, and I am myself sort of a general audience: I do a lot of coding with agents, but also a variety of other tasks (ahem, man of many talents).
    3. Broad benchmark *indexes* should be more resistant than individual benchmarks to “benchmaxxing,” which is just Goodhart’s law except more All-Syrup Super Squishee. An unscrupulous lab can still train against leaked or public components of Intelligence Index, but there are *so many* environments involved that it would amount to legitimate post-training.

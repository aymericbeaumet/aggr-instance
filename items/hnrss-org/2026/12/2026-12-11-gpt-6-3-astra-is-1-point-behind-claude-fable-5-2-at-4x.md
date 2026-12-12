---
title: GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower cost per task
link: https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence
source: hnrss-org
published: 2026-12-11T21:12:51Z
updated: 2026-12-11T21:12:51Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- waximabbax
content: extracted
html: 2026-12-11-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x.html
remote_preview:
  url: https://cdn.sanity.io/images/6vfeftx9/articles/8ec1e50ce3c3d25aa8989ebe5f5ea73a0672a584-1254x1254.png?w=1200&auto=format
---

[See model page](https://artificialanalysis.ai/models/gpt-6-3-astra)

**OpenAI's GPT-6.3 Astra is the #2 model in the Artificial Analysis Intelligence Index, 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task**

Below 272K input tokens, GPT-6.3 Astra is priced at $8/$40, same as GPT-6.2 Astra. GPT-6.3 Astra uses tiered pricing, with requests above 272K input tokens priced at $16/$60 (2× input, 1.5× output), applied to the full request

**Key takeaways:**

➤ Second in the Intelligence Index: With max effort, GPT-6.3 Astra gains 2 points over GPT-6.2 Astra to 64, behind only Claude Fable 5.2 (65) and still ahead of Gemini 4 Neon (62)

➤ Efficient on cost and tokens: Four of its effort levels sit on the Cost per Task Pareto frontier. At max it costs $6.13 per Intelligence Index task against $26.54 for Claude Fable 5.2, and uses ~6x fewer output tokens

➤ Leading in science and knowledge work: GPT-6.3 Astra leads Terminal-Bench-Science 0.1 at 83%, and its AA-Briefcase Elo rises 113 points to 1755, the highest of any non-Anthropic model

➤ Closing the gap in coding: It scores 48% in FrontierCode-AA 2.0, 1 point behind Claude Fable 5.2. Codex with GPT-6.3 Astra gains 2 points to 55 in the Artificial Analysis Coding Agent Index

➤ Warmer and more imaginative: In AA-PersonalityBench, GPT-6.3 Astra jumps to the 81st percentile in Warmth (from 63rd for GPT-6.2 Astra) and the 83rd in Imagination (from 59th), with slop still very low

➤ Weaker spots: Its AA-Omniscience hallucination rate rises 5 points to 64%, above GPT-6.2 Astra and Claude Fable 5.2 (59%), and it slips 1 point to 76% in AutomationBench-AA

➤ New persistent reasoning mode: Persistent reasoning replaces effort levels and lets the model work on a task for up to 24 hours. GPT-6.3 Astra scores 63 in this mode, between xhigh and max, at 3x the cost of max

![](https://cdn.sanity.io/images/6vfeftx9/articles/ca901d24b285ac9a68a3210cf61e85e252254d40-905x1000.png?w=1600&auto=format)

GPT-6.3 Astra's 2-point gain over GPT-6.2 Astra costs only ~4k extra output tokens per task. Claude Fable 5.2 spends ~230k more output tokens per task than GPT-6.3 Astra for its 1-point lead

![](https://cdn.sanity.io/images/6vfeftx9/articles/ca901d24b285ac9a68a3210cf61e85e252254d40-905x1000.png?w=1600&auto=format)

GPT-6.3 Astra costs $6.13 per Intelligence Index task at max effort, against $26.54 for Claude Fable 5.2 and $6.44 for Gemini 4 Neon. Most of its cost is input: cache reads and writes account for $4.28, against $1.79 for reasoning and answer tokens, because its agentic tasks carry long contexts across many turns

![](https://cdn.sanity.io/images/6vfeftx9/articles/a188e7b049e4c9fc53f37954fcd111bb911bb3e8-1824x976.png?w=1600&auto=format)

Finishing ahead of every other lab’s models, OpenAI now holds the top two places in Terminal-Bench-Science: GPT-6.3 Astra (83%) and GPT-6.2 Astra (78%)

![](https://cdn.sanity.io/images/6vfeftx9/articles/5e68a099cae4e702c38a31abd0510b5b7cd93d91-2048x849.png?w=1600&auto=format)

Codex with GPT-6.3 Astra (max) jumps to 5th place on the Coding Agent Index, previously at the 7th spot. Antigravity CLI with Gemini 4 Neon (59) and Claude Code with Claude Fable 5.2 (58) still lead the Artificial Analysis Coding Agent Index

![](https://cdn.sanity.io/images/6vfeftx9/articles/06e87e529d9a0839150c95152641cc83902ee9ff-2232x791.png?w=1600&auto=format)

AA-Omniscience rewards a model for abstaining when it doesn't know an answer, and penalizes it for guessing wrong. GPT-6.3 Astra knows slightly less than GPT-6.2 Astra but abstains less often, so more of its answers are confident guesses that turn out to be wrong

![](https://cdn.sanity.io/images/6vfeftx9/articles/13613062ed73a4ffb4927094d03f49f1c75342ff-2048x906.png?w=1600&auto=format)

In persistent reasoning, the model gets a deadline instead of an effort level. We set the deadline to each evaluation's time limit, which is often below the 24-hour maximum, so these results don't test the mode's longest runs

![](https://cdn.sanity.io/images/6vfeftx9/articles/0b7dda5cf1b5d24beaee7cf598b182aa361355d4-1824x976.png?w=1600&auto=format)

Persistent reasoning sees its biggest gain in coding: in FrontierCode-AA 2.0 in the Artificial Analysis Coding Agent Index, Codex with GPT-6.3 Astra scores 48 in persistent reasoning, up 3 points from max (45) and 1 point behind Claude Code with Claude Fable 5.2 (49)

![](https://cdn.sanity.io/images/6vfeftx9/articles/c2b7ec74abe28960251edc11b0237f84670cf1ed-2232x763.png?w=1600&auto=format)

It doesn't help everywhere: in Terminal-Bench-Science, GPT-6.3 Astra scores 79% in persistent reasoning, 4 points below max (83%), though still ahead of GPT-6.2 Astra (78%)

![](https://cdn.sanity.io/images/6vfeftx9/articles/e69f304a6f9d5fd5a55d9760a151e28f797f406f-1824x952.png?w=1600&auto=format)

AA-PersonalityBench ranks each personality trait as a percentile against the other models we test. GPT-6.3 Astra's gains go beyond Warmth and Imagination: it is also more transparent (33rd → 47th) and more informative (27th → 41st) than GPT-6.2 Astra. Expressiveness and Conviction are unchanged, and slop stays near the bottom (6th → 9th)

![](https://cdn.sanity.io/images/6vfeftx9/articles/c0cdc7cf71944fc18a1dcd9e1f2f9e69d0b7eb4c-961x1000.png?w=1600&auto=format)

Breakdown of the individual evaluations in the Artificial Analysis Intelligence Index v5. GPT-6.3 Astra leads Terminal-Bench-Science 0.1 (83%) and places second only to Claude Fable 5.2 in CritPt v2 (hard subset) (72% vs 77%) and HLE-Diamond (74% vs 80%). It trails Gemini 4 Neon in AutomationBench-AA (76% vs 79%)

![](https://cdn.sanity.io/images/6vfeftx9/articles/b7b96df94de26eec6d9a7e00becb1d332390d1da-798x1500.png?w=1600&auto=format)

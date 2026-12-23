---
title: The bitter lesson is still upon us
link: https://plicara.ai/essays/bitter-lesson-still-upon-us/
source: hnrss-org
published: 2026-12-23T02:59:09Z
updated: 2026-12-23T02:59:09Z
first_seen: 2026-12-23T10:49:30.416547808Z
authors:
- gmays
content: extracted
html: 2026-12-23-the-bitter-lesson-is-still-upon-us.html
---

I had to look up when Richard Sutton wrote [*The Bitter Lesson*](http://www.incompleteideas.net/IncIdeas/BitterLesson.html). It was March 2019, which for the purposes of the AI field is eons ago, before GPT-3 and well before chat or agents and tools. The argument is short. Across seventy years of AI research, general methods that make use of more computation have ended up beating expert models that try to build in what we know about a problem. This was one of the breakthrough ideas of AlexNet in 2012, and of Deep Blue beating Kasparov in 1997. We have seen this play out many times before. The hand-built approaches usually win first, sometimes for many years, and then they stop improving while the general ones that rely on raw computation keep on churning. I think we are seeing it happen once again.

I believe that the bitter lesson is interesting because it holds most when the underlying systems are still improving quickly or there is a capacity increase, since that is when anything we build around today's limitations is really a bet that those limitations will stick around. When a technology settles down, that bet starts to pay off, and careful specialized engineering gets its revenge. So the question is whether the ideas we are building on have stopped moving. For the first time in the AI trade we now have actual evidence which is pointing to the bitter lesson once again.

## the bottom

Within two weeks of each other, OpenAI and Anthropic published their historical pretraining loss curves, unreleased internal models included. I think that is an absolutely huge deal, and it got nowhere near the attention it deserved. As Kaplan put it in Anthropic's reply, "Labs rarely share this kind of data", and here were two of them doing it in the same fortnight, with Anthropic responding in kind to OpenAI.

It's worth a small detour into what these numbers mean, because the rest of this essay leans on it. Pretraining loss measures how surprised a model is by text it hasn't seen. It is the negative log of the probability the model gave to each token that actually came next, averaged over a lot of text (Pachocki calls this log-perplexity; perplexity is the same number, exponentiated). Kaplan's one-line version is that it "measures the ability of raw pretrained LLMs to compress information in text". At the end of the day it's an information-theory quantity, the model's surprise, and a model that is less surprised by text has, in a real sense, compressed more of it. It's also measured on the raw pretrained model, before the reinforcement learning that turns it into a chat preferred model, which will matter in a moment.

Jakub Pachocki's [*Perplexity and Intelligence*](https://openai.com/index/perplexity-and-intelligence/) came first, on 22 November. It shows OpenAI's cross-entropy loss on a fixed held-out dataset, drawn from its internal codebase, going back to GPT-3.5. Jared Kaplan's [*Measuring model capabilities for pacing the frontier*](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) followed on 4 December and put Anthropic's own curve right next to it.[^1] The heights can't be compared across the two labs though because each one measures loss on its own codebase, but the shapes can, and both are still going down (and accelerating!).

Figure 1. pretraining loss over time at Anthropic and OpenAI

Pretraining loss over time, redrawn from the values in Figure 1 of Anthropic's post, which also reproduces OpenAI's curve. Each lab measures loss on its own codebase, so heights are not comparable between the two panels, only shapes. Lower is better. OpenAI's curve fell further in 2026 than in the previous three and a half years.

data

| Lab       | Model                   | Date     | Loss  | Group                        |
| --------- | ----------------------- | -------- | ----- | ---------------------------- |
| Anthropic | Claude 1                | Mar 2023 | 0.313 | Released, lowest loss so far |
| Anthropic | Claude 2                | Jul 2023 | 0.308 | Released, lowest loss so far |
| Anthropic | Claude 3 Opus           | Feb 2024 | 0.295 | Released, lowest loss so far |
| Anthropic | 3.5 Sonnet              | Jun 2024 | 0.279 | Released, lowest loss so far |
| Anthropic | 3.6 Sonnet              | Oct 2024 | 0.279 | Released, lowest loss so far |
| Anthropic | 3.7 Sonnet              | Feb 2025 | 0.279 | Released, lowest loss so far |
| Anthropic | Opus 4                  | May 2025 | 0.269 | Released, lowest loss so far |
| Anthropic | Opus 4.1                | Jul 2025 | 0.269 | Released, lowest loss so far |
| Anthropic | Sonnet 4.5              | Sep 2025 | 0.270 | Other released models        |
| Anthropic | Opus 4.5                | Nov 2025 | 0.264 | Released, lowest loss so far |
| Anthropic | Opus 4.6                | Jan 2026 | 0.264 | Released, lowest loss so far |
| Anthropic | Mythos Preview          | Apr 2026 | 0.250 | Released, lowest loss so far |
| Anthropic | Opus 4.7                | Apr 2026 | 0.259 | Other released models        |
| Anthropic | Opus 4.8                | May 2026 | 0.258 | Other released models        |
| Anthropic | Fable 5                 | Jun 2026 | 0.250 | Released, lowest loss so far |
| Anthropic | Opus 5                  | Jul 2026 | 0.255 | Other released models        |
| Anthropic | Fable 5.1               | Aug 2026 | 0.248 | Released, lowest loss so far |
| Anthropic | Internal model Aug 2026 | Aug 2026 | 0.238 | Internal models              |
| Anthropic | Opus 5.5                | Sep 2026 | 0.243 | Released, lowest loss so far |
| Anthropic | Fable 5.2               | Sep 2026 | 0.237 | Released, lowest loss so far |
| Anthropic | Internal model Sep 2026 | Sep 2026 | 0.231 | Internal models              |
| Anthropic | Internal model Nov 2026 | Nov 2026 | 0.225 | Internal models              |
| OpenAI    | GPT-3.5                 | Mar 2022 | 0.987 | Released models              |
| OpenAI    | GPT-4                   | Mar 2023 | 0.913 | Released models              |
| OpenAI    | GPT-4 Turbo             | Nov 2023 | 0.909 | Released models              |
| OpenAI    | GPT-4o / o1             | May 2024 | 0.904 | Released models              |
| OpenAI    | GPT-4.5                 | Feb 2025 | 0.876 | Released models              |
| OpenAI    | GPT-4.1 / o3            | Apr 2025 | 0.902 | Released models              |
| OpenAI    | GPT-5 / 5.1             | Aug 2025 | 0.893 | Released models              |
| OpenAI    | GPT-5.2                 | Dec 2025 | 0.888 | Released models              |
| OpenAI    | GPT-5.3-Codex / 5.4     | Feb 2026 | 0.871 | Released models              |
| OpenAI    | GPT-5.5                 | Apr 2026 | 0.848 | Released models              |
| OpenAI    | GPT-5.6 Sol             | Jul 2026 | 0.828 | Released models              |
| OpenAI    | GPT-6 Astra             | Sep 2026 | 0.783 | Released models              |
| OpenAI    | GPT-6.2 Astra           | Nov 2026 | 0.761 | Released models              |
| OpenAI    | Unreleased model        | Nov 2026 | 0.732 | Unreleased internal model    |

Looking at OpenAI's plot, from GPT-3.5 in March 2022 to GPT-5.2 in December 2025 loss fell from 0.987 to 0.888. In the eleven months after that it fell to 0.761 with GPT-6.2 Astra, and the unreleased model OpenAI disclosed sits at 0.732. More happened in 2026 than in the three and a half years before it, and Pachocki says so himself: "On the plot of losses of OpenAI models, you can see a steep acceleration in 2026." Anthropic's curve does the same thing, a little less steeply, from 0.264 for Opus 4.6 in January to 0.237 for Fable 5.2 in September and 0.225 for an internal model in November, which Anthropic says is its most capable internally deployed model.[^2] Pachocki also lines the loss up with what the models could actually do as it fell:

| Log-perplexity     | What showed up                                               |
| ------------------ | ------------------------------------------------------------ |
| about 0.99         | Fluent conversation                                          |
| about 0.91         | Chain-of-thought reasoning that actually helps               |
| below 0.80         | Transformative capabilities in cybersecurity and mathematics |
| about 0.76         | Groundbreaking results on open problems in mathematics       |
| about 0.68 to 0.70 | New capabilities, not yet known (a prediction)               |

Figure 2. what showed up as the loss fell

What Pachocki says showed up at each level of OpenAI's pretraining loss, from "Perplexity and Intelligence" (22 November 2026), with three of OpenAI's own models placed on the same axis from Anthropic's Figure 1. The shaded band is a prediction, not an observation: he writes that he does not know what those capabilities will be.

data

| Log-perplexity     | What showed up                                         |
| ------------------ | ------------------------------------------------------ |
| about 0.99         | Fluent conversation                                    |
| about 0.91         | Chain-of-thought reasoning that actually helps         |
| below 0.80         | Transformative in cybersecurity and mathematics        |
| about 0.76         | Groundbreaking results on open problems in mathematics |
| about 0.68 to 0.70 | New capabilities, not yet known (a prediction)         |
| 0.888              | GPT-5.2                                                |
| 0.761              | GPT-6.2 Astra                                          |
| 0.732              | Unreleased model                                       |

The last row is quite interesting. It is a lab telling us, in a table, that it expects the next stretch of the curve to produce things it can't name yet. In his words: "I don't know what those capabilities will be, and we may not be testing for them today."

Loss and intelligence are different things, and Kaplan's post is mostly about that. Reinforcement learning has added a lot of capability without moving loss much, so Anthropic also published its internal version of the Epoch Capabilities Index, which rolls many benchmarks into one scale. That line has not flattened either, but is moving differently. This could point to post-training being less advanced than pre-training, which makes sense, because that is a newer discipline in the grand scheme of things. It also relies on very different data, the curation of which only started recently.

Figure 3. capability index over time at Anthropic and OpenAI

Anthropic's internal version of the Epoch Capabilities Index over time, redrawn from Figure 2 of Anthropic's post. Claude models are tested at their best internal settings and OpenAI models at public settings, so the two lines are not like-for-like. The axis starts at 110. Neither line has flattened.

data

| Lab       | Model                   | Date     | AECI  | Group                 |
| --------- | ----------------------- | -------- | ----- | --------------------- |
| OpenAI    | GPT-4                   | Jun 2023 | 120.2 | top released          |
| OpenAI    | GPT-4 Turbo             | Nov 2023 | 123.3 | top released          |
| OpenAI    | GPT-4o                  | May 2024 | 127.3 | top released          |
| OpenAI    | o1-preview              | Sep 2024 | 134.4 | top released          |
| OpenAI    | o1                      | Dec 2024 | 142.5 | top released          |
| OpenAI    | o3                      | Apr 2025 | 148.8 | top released          |
| OpenAI    | GPT-5                   | Aug 2025 | 151.6 | top released          |
| OpenAI    | GPT-5.2                 | Dec 2025 | 156.4 | top released          |
| OpenAI    | GPT-5.4                 | Mar 2026 | 160.2 | top released          |
| OpenAI    | GPT-5.5                 | Apr 2026 | 162.6 | top released          |
| OpenAI    | GPT-5.6 Sol             | Jul 2026 | 165.8 | top released          |
| OpenAI    | GPT-6 Astra             | Sep 2026 | 173.6 | top released          |
| OpenAI    | GPT-6.2 Astra           | Nov 2026 | 176.4 | top released          |
| Anthropic | Claude 2                | Jul 2023 | 117.0 | top released models   |
| Anthropic | Claude 3 Opus           | Feb 2024 | 124.2 | top released models   |
| Anthropic | 3.5 Sonnet              | Jun 2024 | 130.0 | top released models   |
| Anthropic | 3.6 Sonnet              | Oct 2024 | 132.9 | top released models   |
| Anthropic | 3.7 Sonnet              | Feb 2025 | 140.5 | top released models   |
| Anthropic | Opus 4                  | May 2025 | 143.5 | top released models   |
| Anthropic | Opus 4.1 (no thinking)  | Jul 2025 | 139.4 | other released models |
| Anthropic | Sonnet 4.5              | Sep 2025 | 148.0 | top released models   |
| Anthropic | Opus 4.5                | Nov 2025 | 151.8 | top released models   |
| Anthropic | Opus 4.6                | Jan 2026 | 157.6 | top released models   |
| Anthropic | Opus 4.7                | Apr 2026 | 161.1 | top released models   |
| Anthropic | Mythos Preview          | Apr 2026 | 168.0 | other released models |
| Anthropic | Opus 4.8                | May 2026 | 164.4 | top released models   |
| Anthropic | Fable 5                 | Jun 2026 | 169.9 | top released models   |
| Anthropic | Opus 5                  | Jul 2026 | 170.7 | top released models   |
| Anthropic | Fable 5.1               | Aug 2026 | 174.6 | top released models   |
| Anthropic | Internal model Aug 2026 | Aug 2026 | 175.8 | internal models       |
| Anthropic | Opus 5.5                | Sep 2026 | 177.4 | top released models   |
| Anthropic | Fable 5.2               | Sep 2026 | 179.4 | top released models   |
| Anthropic | Internal model Sep 2026 | Sep 2026 | 181.8 | internal models       |
| Anthropic | Internal model Nov 2026 | Nov 2026 | 186.3 | internal models       |

The point of this entire article really is that the curves are not topping off, and nobody knows where they will. Pachocki lists that as one of the metric's limits under the heading "Unknown floor":

> We do not expect it is possible to achieve a loss of 0, which would correspond to being able to predict the dataset entirely deterministically. But we do not know what the inherent entropy of the data is. As we approach it, the apparent progress on perplexity will slow, but smaller gains on perplexity will correspond to larger leaps in model intelligence.

I'd underline that last sentence. Even when the curve starts to look like it's slowing down, the jumps in what the models can do may get bigger. That is kind of my point: certainly nobody outside these labs, and possibly nobody inside them, knows where the floor is, or even whether there is one.

## emergence

If the models were only getting better at things they could already do, this would be an essay about efficiency. They keep picking up things they couldn't do at all, though.

In November, Rikiya Takehi and collaborators published [*Sparks of Weight-Space Programming*](https://rikiyat.github.io/blog/weight-space-programming/). GPT-6 Astra went into the weights of a small model, Qwen3.5-0.8B, and changed 0.016% of them directly, with no gradient descent and no training run, to fix a failure where the small model kept getting stuck in reasoning loops. Its MATH-500 accuracy went from 7.9% to 48.1%.

Figure 4. a 0.016% edit to a small model's weights

Sparks of Weight-Space Programming: GPT-6 Astra changed 131,072 of the 0.8 billion weights in Qwen3.5-0.8B (0.016%) directly, with no gradient descent and no training run. The edit was built to stop reasoning loops, and the small model improved on all three benchmarks the post reports in its table. Values from the post's Experiment 8, after 50 forward passes.

data

| Benchmark | Base model | After the edit |
| --------- | ---------- | -------------- |
| MATH-500  | 7.9%       | 48.1%          |
| GSM8K     | 13.8%      | 67.1%          |
| IFEval    | 21.0%      | 62.3%          |

That is a crazy result on its own, and the same edit lifted GSM8K from 13.8% to 67.1% and IFEval from 21.0% to 62.3%. But the chart that really stopped me came from a follow-up, [*Bench the Weights*](https://arxiv.org/abs/2611.37936), which asked whether this was a one-off. The authors gave 19 models 42 problems in which a neural network is broken and has to be repaired. Before September, no model they tested solved more than one of the 42. GPT-6 Astra, released on 3 September, solved 29%, and nothing beat it for two and a half months. Then the November releases arrived: OpenAI went from 29% to 73% with GPT-6.2 Astra, Google from 14% to 29% with Gemini 4 Neon, and Anthropic from 5% to 21% with Fable 5.2.[^3]

Figure 5. Bench the Weights, problems solved against release date

Bench the Weights: each of 19 models is a dot at its release date, and the line steps up each time a model beats the best so far. Repairing a deliberately broken neural network in weight space went from essentially impossible in summer to 73% with GPT-6.2 Astra on 17 November. Values from the paper's results and release-date tables.

data

| Model             | Provider   | Released   | Solved | Mean recovery |
| ----------------- | ---------- | ---------- | ------ | ------------- |
| Claude Opus 5     | Anthropic  | 2026-07-24 | 1.2%   | 16.7%         |
| DeepSeek V4 Pro   | DeepSeek   | 2026-08-13 | 0.0%   | 8.3%          |
| GLM-5.3           | Zhipu      | 2026-08-14 | 0.0%   | 11.0%         |
| Gemini 3.8 Flash  | Google     | 2026-09-02 | 0.0%   | 6.0%          |
| GPT-6 Astra       | OpenAI     | 2026-09-03 | 28.6%  | 38.0%         |
| Claude Opus 5.5   | Anthropic  | 2026-09-22 | 4.8%   | 16.0%         |
| GPT-6 Luna        | OpenAI     | 2026-09-22 | 0.0%   | 9.8%          |
| Claude Sonnet 5.5 | Anthropic  | 2026-09-28 | 3.6%   | 20.4%         |
| GPT-6.1 Sol       | OpenAI     | 2026-09-29 | 21.4%  | 30.7%         |
| Mistral Large 4   | Mistral AI | 2026-10-06 | 0.0%   | 3.9%          |
| Claude Haiku 5.5  | Anthropic  | 2026-10-07 | 0.0%   | 9.3%          |
| GPT-6.1 Terra     | OpenAI     | 2026-10-26 | 21.4%  | 35.9%         |
| Gemini 4 Carbon   | Google     | 2026-10-28 | 14.3%  | 20.0%         |
| Claude Fable 5.2  | Anthropic  | 2026-11-09 | 21.4%  | 33.1%         |
| Qwen4 Max         | Alibaba    | 2026-11-11 | 1.2%   | 10.0%         |
| Gemini 4 Hydrogen | Google     | 2026-11-12 | 15.5%  | 28.8%         |
| GPT-6.2 Astra     | OpenAI     | 2026-11-17 | 72.6%  | 80.0%         |
| GPT-6.2 Sol       | OpenAI     | 2026-11-17 | 34.5%  | 49.0%         |
| Gemini 4 Neon     | Google     | 2026-11-18 | 28.6%  | 27.7%         |

Something clicked with this generation, and it happened over a handful of releases. What worries me is that we haven't seen the repercussions of that yet, and we have no good way of measuring them. Emergence hasn't been studied nearly enough for these types of systems and models (the best-known papers, [Wei and colleagues](https://arxiv.org/abs/2206.07682) and the rebuttal by [Schaeffer and colleagues](https://arxiv.org/abs/2304.15004), still disagree about whether it is even real). Nobody was benchmarking weight-space programming a year ago because there was nothing to benchmark. On top of better scores on the tests we have, we are getting capabilities we didn't know we needed tests for, and if we can't measure what changed, we can't know which of our assumptions it just broke. Unknown unknowns are where the black swans live, and these models are full of them.

## the harness

By a harness I mean the runtime around the model: its prompt, its tools, its memory, its permissions and the loop that keeps it running (might seem obvious, but the definition of this was still pretty volatile even up to a few months ago, kind of even more to my point). The model decides what to try, and the harness turns that decision into an action. Claude Code is a harness, so is Codex, and so is Pi, which is the one I use most. In September I wrote that [the harness is the signal](https://plicara.ai/essays/harness-is-signal/): watch what we have to put around a model to make it useful, and watch what we can take away as it improves. I was careful about how far I'd go:

> There is an obvious counterargument: a lot of harness engineering may just be compensation for weak models. \[...\] I would want to see that happen before calling it the answer, though. A simpler harness that fails halfway through the job is not an improvement.

Three months later, the obvious counterargument hit me square in the face. On 1 December, Microsoft Research and a group of universities published [Freehand](https://microsoft.github.io/FreeHand/), under the title *The Bitter Lesson Comes to Agent Harnesses*. The setup is almost a joke and kind of pissed me off with its sheer simplicity: a system prompt of about 200 words, one tool (Bash), direct control over its own context, and visibility into how much time, money and context it has used. Across 11 settings with frontier models, that beat the first-party harness of every model it was paired with, Codex, Claude Code and Gemini CLI, in all 11, by 5.1 points on average at 45% lower cost. The authors' own summary is better than mine: "For weaker models these presets are a crutch; for frontier models they become a cage." The next day, Arjun Kumar at Hatchery published [*The Bitter Lesson for Agent Memory*](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory), which does the same thing to memory. Instead of an elaborate system for extracting, consolidating and organizing memories, the agent gets SQL and full-text search over its original event logs and looks things up itself. The experiment I care about is offline consolidation, the "dreaming" step where a memory system reorganizes what it knows between sessions. For Sonnet 5.5 it added 0.227 to the mean reward, and for the strongest models, Opus 5.5 and GPT-6.1 Terra, it added nothing at all (GPT-6.1 Sol gained 0.039, within run-to-run noise).

Then on 8 December, while I was in the middle of talking this essay through, Anthropic published [*Unhobbling agent harnesses*](https://claude.dev/blog/unhobbling-agent-harnesses/) by Lance Martin, which I found a bit uncanny. It's the same finding from the other side of the table, this time from the lab behind one of the harnesses most of us use, telling developers to take structure out of theirs. Their framing is that Claude getting better "has turned yesterday's best practices into today's anti-patterns", and the list reads like a tour of everything we were all told to do a year or two ago, from verification rituals like "double-check your work" and reviewer agents that check every step to fixed workflows, narrow single-purpose tools, mandatory sub-agents and IMPORTANT and MUST in capital letters. Two examples stood out to me. For Claude Opus 5 and Claude Fable 5, Claude Code removed over 80% of its own system prompt with no measurable loss on its coding evaluations. And in Anthropic's work formalizing Fermat's Last Theorem, a later run swapped a purpose-built coordination platform for git and a SQL database, let an early Fable 5.2 decide how to organize a team of about a thousand agents, and finished faster on a third of the output tokens, which is the Hatchery result again at a much bigger scale.

Figure 6. what Anthropic took out of its own systems

Three changes Anthropic describes making to its own systems as models improved. From Lance Martin's "Unhobbling agent harnesses".

data

| Figure  | What it measures                                                                 | Source                                                  |
| ------- | -------------------------------------------------------------------------------- | ------------------------------------------------------- |
| 80%+    | Share of Claude Code's system prompt removed for Opus 5 and Fable 5              | claude.dev, Unhobbling agent harnesses, 8 December 2026 |
| 1/3     | Output tokens of the later Fermat's Last Theorem run relative to the earlier one | claude.dev, Unhobbling agent harnesses, 8 December 2026 |
| \~1,000 | Size of the agent team in the later Fermat run                                   | claude.dev, Unhobbling agent harnesses, 8 December 2026 |

Figure 7. what the old advice cost per ticket

What four of the instructions Anthropic now tells developers to drop cost per ticket, as reported in "Unhobbling agent harnesses". These come from a small toy benchmark in which Anthropic planted the anti-patterns itself, and it describes them as illustrative, so read the direction, not the sizes.

data

| Instruction                 | Without (cents) | With (cents) | Increase |
| --------------------------- | --------------- | ------------ | -------- |
| Verification ritual         | 1.59            | 1.95         | +23%     |
| Reviewer on every tool call | 1.81            | 3.42         | +89%     |
| Mandatory delegation        | 1.63            | 2.52         | +55%     |
| "Be extra careful" booster  | 1.59            | 1.77         | +11%     |

I'd put this line from it next to Sutton's essay:

> But as Claude gets more capable, a narrow tool can become a ceiling because its author decides in advance what it can do.

An enormous amount of money and engineering time over the past few years has gone into scaffolding: how agents should plan, how they should remember, how they should break work down, how AI should plug into coding. At the frontier, the most brain-dead approach there is, a while loop with a Bash tool call inside it, turns out to be the best harness, which is honestly insane, and a bit scary given how many people are still building the other way.

It also matches what I've seen in my own much smaller experiments. When I tested the [Pi Audit Loop](https://plicara.ai/essays/pi-audit-loop/), only 7 of 21 sessions opened the bundled skill files at all, and in [Agents, plural](https://plicara.ai/essays/agents-plural/) I made the claim that prompt engineering is basically dead and that skills would go the same way. I labeled that a hypothesis, and it still is one. Anthropic telling developers to drop the boosters and the scripted reasoning doesn't prove it, but it is the lab saying something very close about its own product.

It's worth being precise about what went away, though. Freehand still runs commands in a real environment, still manages its context and still tracks cost. Anthropic's guidance says to keep narrow tools that enforce a boundary, required approvals and hard limits as backstops, and to show the model the real time and token budget it has to plan around, which is the same visibility Freehand gives it. The permissions, the execution and the record of what happened all stay, and what goes is the layer of instructions telling the model how to think.

Freehand's result also reverses for weaker models, which still do better with the prescriptive harness. So, emergent capabilities. Freehand tested this directly: same benchmark, same first-party harness, and only the model changes. In every family, the harness beats Freehand on the smaller model and loses to it on the frontier model, and Hatchery's dreaming results have the same shape.

Figure 8. the same structure helps weaker models and stops helping stronger ones

Top: the same first-party harness against Freehand's minimal one, with only the model changing. Each family's harness wins on its smaller model and loses on its frontier model. Bottom: what offline memory consolidation ("dreaming") adds on top of searchable raw logs, ordered by how well each model does with raw logs alone. Data from the Freehand project page and Hatchery's post.

data

| Model               | Setting                                  | Effect of the structure |
| ------------------- | ---------------------------------------- | ----------------------- |
| GPT-6 Sol           | Codex · lower-tier                       | +5.7 points             |
| GPT-6-astra         | Codex · frontier                         | -2.5 points             |
| Claude Sonnet 5.5   | Claude Code · lower-tier                 | +6.7 points             |
| Claude Opus 5.5     | Claude Code · frontier                   | -7.0 points             |
| DeepSeek V4.1 Flash | DeepSeek Harness · lower-tier            | +5.1 points             |
| Gemini 4 Carbon     | Gemini CLI · frontier                    | -7.6 points             |
| Haiku 5.5           | Hatchery, CL-Bench database\_exploration | +0.134 mean reward      |
| Sonnet 5.5          | Hatchery, CL-Bench database\_exploration | +0.227 mean reward      |
| GPT-6 Luna          | Hatchery, CL-Bench database\_exploration | +0.118 mean reward      |
| GPT-6.1 Sol         | Hatchery, CL-Bench database\_exploration | +0.039 mean reward      |
| GPT-6.1 Terra       | Hatchery, CL-Bench database\_exploration | -0.004 mean reward      |
| Opus 5.5            | Hatchery, CL-Bench database\_exploration | -0.011 mean reward      |

So the scaffolding wasn't stupid; it was right for the models it was built for. Anthropic describes the right amount of structure as a "goldilocks" zone that "changes from model to model", and it now ships audit commands for finding the structure a harness has outgrown, which it promises to keep updating as the models change. That says a lot about how short the shelf life of this kind of engineering is.

## good enough

The strongest argument against all of this that I know of comes from Ben Thompson. In [*Frontier Overhangs*](https://stratechery.com/2026/frontier-overhangs/) in September, he argued that model capabilities have become good enough for a lot of customers, and that harness and model are coming apart as a result. His evidence is Microsoft letting users choose the model behind Copilot Cowork, and customers pushing back on Fable's data retention terms instead of accepting them to get the best model:

> This doesn’t, in and of itself, suggest that new model capabilities aren’t desired; it does, however, suggest that current model capabilities are “good enough” for customers to not do whatever is necessary to get access to the cutting edge, which reduces the value of the cutting edge to its proprietors, and gives credence to the strategy of Microsoft and others focused on separating harness and model. Pure capability no longer translates directly into a moat.

Underneath that is Clayton Christensen's theory of integration and modularity, which Ben has cited for years. When a product isn't good enough yet, the companies that win are the ones with tightly integrated designs, because, in Christensen's words, "the standardization inherent in modularity takes too many degrees of design freedom away from engineers, and they cannot optimize performance". Once the product is good enough, the basis of competition shifts to price, speed and convenience, and modular designs take over.

I think he's right, and I think it's the best way to understand where specialized engineering does make sense. Satya Nadella's [*The Two Frontiers of Intelligence*](https://snscratchpad.com/posts/two-frontiers-of-intelligence/), published on 6 December, splits things the same way: one frontier is capability, the other is the cost of getting an outcome. I agree with him that the low-cost side is super important, and we don't talk about it nearly enough. A lot of ordinary office work is already done, in the sense that the models are good enough for it. Nobody needs a frontier model to write a document, put together a presentation or summarize a stack of papers. It can help, but it isn't necessary. Agents today mostly live in enterprise, and as such, this is a more pertinent frontier in my opinion, but as with most enterprise processes, oft overlooked.

I didn't expect to make that point with OpenRouter. When I started on this essay, I was going to use its token rankings for the opposite argument, the one about foundations of sand that comes in the next section. My memory was that OpenAI was king after Astra, then Claude took the crown back with Opus 5.5, and now it was Gemini with Neon, which would have been a nice story about three labs trading places in a few months. Then I actually went and looked. In the week to 10 December, the most used model on [OpenRouter](https://openrouter.ai/rankings) by a wide margin is DeepSeek V4.1 Flash, a cheap open-weight model, at 69.8 trillion tokens. Claude Opus 5.5 is fourth at 11.2 trillion, about a sixth of that, and Gemini Neon isn't in the top ten at all. (I may have been remembering a narrower slice of the rankings, but the overall picture is the one that matters here.) Honestly, that's a better point than the one I was going to make. It says much less about a race between labs, and a lot about how much real work already runs on models that are cheap and good enough, which is Ben and Satya's side of the argument. Then again, this is one provider, and does not look at the extent of tokens processed by the labs themselves, which I still believe might tell a different story.

Figure 9. the most used models on OpenRouter this week

The eight most used models on OpenRouter by tokens processed in the week to 10 December 2026, read from its public rankings page. Cheap open-weight models lead by a wide margin; Claude Opus 5.5 is the top frontier model, in fourth place.

data

| Rank | Model                    | Author     | Tokens | Change on previous week |
| ---- | ------------------------ | ---------- | ------ | ----------------------- |
| 1    | DeepSeek V4.1 Flash 1017 | deepseek   | 69.8T  | -37%                    |
| 2    | GLM 5.3 Flash            | z-ai       | 13.8T  | +18%                    |
| 3    | DeepSeek V4.1 Flash      | deepseek   | 12.6T  | -5%                     |
| 4    | Claude Opus 5.5          | anthropic  | 11.2T  | +43%                    |
| 5    | GPT-6 Luna               | openai     | 8.01T  | +12%                    |
| 6    | Hy4 flash                | tencent    | 7.5T   | -53%                    |
| 7    | Kimi K3.1 Pro            | moonshotai | 7.41T  | +65%                    |
| 8    | MiniMax M3.1 Flash       | minimax    | 4.47T  | -8%                     |
| 9    | Nemotron 3 Ultra (free)  | nvidia     | 4.3T   | -3%                     |
| 10   | Muse Ember 1.1 (free)    | meta       | 4.25T  |                         |

For that kind of work we know the shape of the task and what good looks like, so building a scaffold around it is a good idea, because we can make it cheap and reliable and evaluate it properly. In Christensen's terms this is the performance surplus, and specialization earns its keep there.

The same framework says something about the other side, though, and this is where I think the last few weeks cut in a slightly different direction from Ben Thompson. At the capability frontier there is still a performance gap. Repairing a broken network went from essentially impossible to 73% in a couple of months, and nobody would call that good enough yet. Christensen would say that is where integration wins. Freehand and the Anthropic post suggest the integration that matters is moving inside the model. The harness that wins at the frontier is the one with the fewest opinions, because the work that used to live in prompts, workflows and memory systems is something the model now does better on its own. In that same piece, Ben Thompson wrote that the importance of model company harnesses was the one part of his earlier argument he had wavered on. I think this month is a good reason to keep wavering.

So behind the frontier the bitter lesson is much less bitter and careful engineering pays, while at the frontier it is as bitter as it has ever been, and that is where most of the excitement, and most of the money, is going.

## foundations of sand

The model we are building on keeps changing too. Vercel's [November production index](https://vercel.com/blog/ai-gateway-production-index-november-2026) puts a number on it: "AI models now have a half-life of about six weeks." In October, about half of the teams running at least 10 million tokens a month through its gateway changed their most-used model. Four in five of those moved to a newer release, and six in ten moved to a different lab altogether.

Figure 10. how fast teams change models

From Vercel's November production index of traffic through its AI Gateway. Teams are those running at least 10 million tokens a month.

data

| Figure    | What it measures                                    | Source                                             |
| --------- | --------------------------------------------------- | -------------------------------------------------- |
| \~6 weeks | Usage half-life of AI models                        | Vercel, AI Gateway production index, November 2026 |
| \~1 in 2  | Teams that changed their most-used model in October | Vercel, AI Gateway production index, November 2026 |
| 6 in 10   | Of those, teams that moved to a different lab       | Vercel, AI Gateway production index, November 2026 |

A different lab means a different model with its own training data and post-training, so a prompt or a workflow tuned to one of them is tuned to quirks that may not exist six weeks later.

Ben Thompson makes a related point in the same piece, almost in passing: switching coding agents is easy because "the relevant artifacts (i.e. your code) are in GitHub, and it’s not that much of a lift to point a different agent and harness at those artifacts if the alternative is better and/or cheaper". That is why everything moves so much. People are building on foundations of sand, and a lot of the AI economy outside the big labs sits right on top of it: wrappers and scaffolding around models, valued as if the work will compound the way software used to. Our ideas about who wins and who loses, about moats and durable advantages, come from a normal economic cycle and a normal cycle of computing, where the platform changed slowly enough for the things built on it to mature. I don't think that holds right now. That doesn't make the work worthless, and it can be very valuable today. But being valuable today doesn't make it defensible in two years, and I think a lot of it is priced as if it were.

## not a normal technology, yet

There's an argument going around that AI is a normal technology, and in some circles that's a loaded phrase. It mostly comes from Arvind Narayanan and Sayash Kapoor's [*AI as Normal Technology*](https://knightcolumbia.org/content/ai-as-normal-technology), published in April 2025, which treats AI like electricity or the internet: transformative, but with effects that arrive slowly, because building reliable products and getting institutions to adopt them takes time no matter how fast the methods improve. They even say that, in the context of AI-based product development, the bitter lesson has never been close to true. I want to be fair to them, because their argument is mostly about diffusion, how a technology spreads through society, and they say explicitly that fast capability progress is compatible with it. My question is narrower: are we building as if the substrate has already settled?

I went back and forth on what the right historical comparison is. Electricity probably had a phase like this, where AC and DC kept changing the game. Computing improved enormously as well, with Moore's law doubling transistor counts every couple of years, and at first I thought that broke things in the same way. I don't think it did, though. Programming languages, and the software written in them, kept working as we went from mainframes to terminals to personal computers to phones. The substrate got much faster, but the abstractions on top of it survived. That, I think, is the canary in the coal mine for a normal technology: abstractions that last across generations of the tech underneath. It only shows in retrospect, and computers weren't a normal technology fifty years ago any more than the internet was twenty-five years ago.

By that test, AI today doesn't look like a normal technology at all. Freehand, the memory work and Anthropic's own playbook all describe engineering that doesn't survive a single model generation. Maybe we will get there eventually. Maybe we reach a stable equilibrium, a local minimum where things calm down for a while and the models improve a little at a time, and the work we do around them gets to last. It isn't today, though, and I think the bitter lesson is starting to reach product development in the place Narayanan and Kapoor said it never had.

## how this could be wrong

The obvious place to push back is [the reply Hindsight published](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson) on 7 December, arguing that learned memory systems still pay off for repeated tasks, latency-sensitive work and smaller models. It comes from a company that sells a memory system, but the point about amortizing computation is fair, and it fits the good-enough side of the argument more than it contradicts mine.

Loss also has its limits as a stand-in for capability. A curve that keeps falling might deliver less than it promises, and [METR has pointed out](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/) that the 2026 acceleration in loss hasn't yet shown up as a matching acceleration on aggregate benchmarks. Freehand and the memory work are only a handful of experiments. Anthropic's cost numbers come from a small toy benchmark,[^4] and it is also a lab with every reason to want people leaning on its model. I wouldn't rest anything on that benchmark. The changes it made to its own systems are harder to dismiss.

Ben Thompson could also simply be right about more of the market than I think. If most of the money ends up in work that is already good enough, then most engineering is safe, and the bitter lesson is a frontier problem that most companies never have to deal with. And the bottom might arrive. In five years this essay might read like someone worrying about mainframes, and I'd be happy to be wrong that way. But stabilization only shows after it has happened, and nothing I've seen in the past month looks like it.

## until we see the bottom

Calling all of this engineering pointless would be overextending; its shelf life is just very short, and the bitter lesson keeps cutting it shorter. Generality pays off right now precisely because we don't know where this is going, since it's the one bet that improves along with the model underneath it. Investing heavily in specialized systems at the frontier, the way we would in a mature industry with a normal technology, is close to pointless until we know more, or until we see the bottom, which might never even come.

[^1]: Both posts are mostly about something else. Pachocki proposes that labs agree on "common limits", measured partly by loss, that they would commit not to cross until their ability to understand and monitor AI behavior reaches a particular milestone. Kaplan's reply welcomes the data and argues that loss is a weak basis for such a limit: it misses what reinforcement learning adds, and it is "easy to game or Goodhart". It's an interesting debate, and Ben Thompson [took the other side of it](https://stratechery.com/2026/frontier-overhangs/) in September. For this essay I only need the curves.

[^2]: The figures in this essay are redrawn from the sources' own numbers. For the loss and capability charts I read the value of each point from the data labels in Anthropic's interactive charts, which also reproduce OpenAI's curve; the values, and how they were read, are published with the code for this essay. Anthropic dates Claude models at internal release (except Claude 1 and Claude 2), measured three older Claude models on a near-final checkpoint, not the released one, and tests Claude models at their best internal settings but OpenAI models at public settings, so the two capability lines are not like-for-like.

[^3]: Release dates differ between sources. Bench the Weights dates Fable 5.2 at its public release on 9 November, while Anthropic's loss chart dates it at internal release in September. The Bench the Weights figure uses the paper's dates.

[^4]: A support-desk benchmark of 44 tickets. Its audit results come from anti-patterns Anthropic planted itself, which it says to treat as illustrative. The costs it reports run from about 11% more per ticket for an "extra careful" booster to about 89% more for a reviewer that checks every tool call.

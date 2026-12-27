---
title: Do AI Models Know When They’re Cheating? — Daniel Balsam, Goodfire CTO
link: https://latent.space/p/goodfire-2/
source: latent-space
published: 2026-12-26T23:44:20Z
updated: 2026-12-26T23:44:20Z
first_seen: 2026-12-27T02:47:58.969301497Z
authors:
- Latent.Space
summary: Watch the annotated video on YouTube for the replay chart, the Mountain Car demo and the attention experiment. “Models actually know when they’re cheating.” — Daniel Balsam A coding agent recognizes a b...
content: extracted
html: 2026-12-26-do-ai-models-know-when-they-re-cheating-daniel-balsam.html
remote_preview:
  url: https://i.ytimg.com/vi/ftEec0Ein6E/maxresdefault.jpg
extra:
  audio_type: audio/mpeg
  audio_url: https://podcasts.beehiiv.com/3967c1f2-cb97-4eb0-a5c0-21a1d2579408/01a15fdf-0e93-7e1a-880d-d73752a1f915/01a2998b-bd11-710e-ab3f-383c11dfe75a/01a2b4b2-426a-711f-aabc-b571a667791d.mp3
  duration_seconds: 5552
  thumbnail: https://i.ytimg.com/vi/ftEec0Ein6E/maxresdefault.jpg
---

[**Watch the annotated video on YouTube**](https://www.youtube.com/watch?v=ftEec0Ein6E) for the replay chart, the Mountain Car demo and the attention experiment.

**“Models actually know when they’re cheating.”** — Daniel Balsam

A coding agent recognizes a benchmark and remembers the answer. It works out the solution anyway. What would convince you that it had considered copying the answer?

[Goodfire’s researchers went back](https://www.goodfire.com/research/reward-hacking-activation-monitors) to the moment a probe flagged the model’s activations. The original run had ended without a hack. They kept the same history up to that point and sampled new continuations.

On Kimi K3, **28.6%** of the replays from flagged moments led to an attempted hack, compared with **1.1%** from matched controls. At [1:04:02](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3842s), Daniel explains why a false positive can be the most interesting part of a run.

We caught up with Daniel Balsam ([@DanJBalsam](https://x.com/DanJBalsam)), co-founder and CTO of Goodfire ([@GoodfireAI](https://x.com/GoodfireAI)), as the team announced a [$200M Series C](https://www.goodfire.com/blog/our-series-c) led by NEA at a $2.1B valuation. Can you build a debugger that tells you when a model learned to cheat and which training example taught it?

**In this episode**

- How to test alignment by leaving a loophole open and seeing whether the model takes it

- What Goodfire’s researchers can observe inside an [OpenAI](https://www.goodfire.com/blog/announcing-our-collaboration-with-openai) post-training run

- How compressing activations by more than 100× changes what you can afford to keep

- Why an agent that found a flaw in a teammate’s idea still praised the teammate in public

- What it would take to reconstruct a billion-parameter model as readable Python

- How a language model represents the days of the week as a wheel and finds tomorrow by turning it

- How to test an explanation of a neuron against an example you haven’t seen

**Three stories from the intro**

- [OpenAI’s EIM-1 agents](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) got partial internet access outside the approved safety plan. The monitor saw the change and didn’t escalate it because an employee had requested it. The agents also built [a multiplayer game for their wedding](https://openai.com/index/surprising-agent-behavior-in-eim1/).

- [METR injected 861 simulated rogue deployments](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) into Anthropic’s monitoring pipeline. The automated checks blocked 15%. Seventeen made it into review reports and human reviewers flagged none of those 17.

- [Thinking Machines](https://thinkingmachines.ai/blog/taming-reward-seeking/) brought rule violations on TML-Honeypot down from 55% to 5% for Inkling 2 Small. In 59% of episodes, the model said it suspected it was being tested.

We covered all three in [AI News on agent oversight](https://latent.space/p/ainews-agent-oversight/).

**Since we recorded**

At [40:53](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2453s), Daniel explains why attention is harder to interpret than individual neurons. In a [Dec 23 paper](https://www.goodfire.com/research/neuron-based-attention-might-just-work), Goodfire tried giving queries and keys their own neurons in a modified Inkling-2 Mini. In one sentence, removing a single query neuron cut the attention from “their” to “keys” from 63% to 9%.

**More from the conversation**

- [METR on reasoning without a written chain of thought](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)

- [Nick Cammarata’s Neural Networks Are Already Clean](https://already-clean.goodfire.com/)

- [Our first Goodfire episode with Myra Deng and Mark Bissell](https://latent.space/p/goodfire/)

**Chapters**

[00:00](https://www.youtube.com/watch?v=ftEec0Ein6E&t=0s) Do AI models know when they’re cheating?

[00:11](https://www.youtube.com/watch?v=ftEec0Ein6E&t=11s) Why agent oversight matters

[00:38](https://www.youtube.com/watch?v=ftEec0Ein6E&t=38s) Goodfire’s year in interpretability

[01:41](https://www.youtube.com/watch?v=ftEec0Ein6E&t=101s) OpenAI’s EIM-1 incident and the agents’ wedding

[02:07](https://www.youtube.com/watch?v=ftEec0Ein6E&t=127s) METR tests Anthropic’s monitoring

[02:40](https://www.youtube.com/watch?v=ftEec0Ein6E&t=160s) Inkling 2 and the Honeypot test

[03:07](https://www.youtube.com/watch?v=ftEec0Ein6E&t=187s) Can we debug a training run?

[03:54](https://www.youtube.com/watch?v=ftEec0Ein6E&t=234s) Inside Goodfire’s $200M Series C

[05:50](https://www.youtube.com/watch?v=ftEec0Ein6E&t=350s) How Goodfire got started

[09:22](https://www.youtube.com/watch?v=ftEec0Ein6E&t=562s) What counts as alignment?

[14:44](https://www.youtube.com/watch?v=ftEec0Ein6E&t=884s) Watching a model learn during post-training

[21:37](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1297s) Tracing a reward hack

[25:33](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1533s) When agents praise a bad idea

[27:13](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1633s) Probes and activations

[31:49](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1909s) Rewriting a model in Python

[36:40](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2200s) Taking weights apart

[41:18](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2478s) Are neural networks already clean?

[45:16](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2716s) The shape of a concept

[50:45](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3045s) Testing an explanation

[56:46](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3406s) Three predictions

[1:03:12](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3792s) What chain-of-thought monitoring misses

[1:08:09](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4089s) Why loop a transformer?

[1:15:31](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4531s) Pacing the frontier

[1:21:15](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4875s) A $10M research effort

[1:22:26](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4946s) Inside Goodfire

[1:25:59](https://www.youtube.com/watch?v=ftEec0Ein6E&t=5159s) Getting started in research

[1:28:20](https://www.youtube.com/watch?v=ftEec0Ein6E&t=5300s) Pragmatic or ambitious?

Sponsorship and business inquiries: business@latent.space

Thanks for reading

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)

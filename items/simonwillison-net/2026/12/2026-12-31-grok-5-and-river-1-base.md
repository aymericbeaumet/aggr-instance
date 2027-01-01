---
title: Grok 5 and River-1-Base
link: https://simonwillison.net/2026/Dec/31/grok-5-river-1/
source: simonwillison-net
published: 2026-12-31T23:33:36Z
updated: 2026-12-31T23:33:36Z
first_seen: 2027-01-01T03:44:00.534051219Z
labels:
- ai
- generative-ai
- grok
- llm-release
- llms
- training-data
- xai
summary: 'It''s the last day of 2026 and two separate labs are rushing out one last model. SpaceX Super Intelligence (they embraced the "SI" embarrassment by renaming from SpaceXSI earlier this year - the name switched in their Terms of Service on October 12th) just announced Grok 5. Their internal benchmarks rank it highly: On real world SpaceX and Tesla engineering benchmarks, Grok 5 exceeds all publicly available models. Artificial Analysis score it equal to Gemini 4 Neon, just behind OpenAI and Anthropic''s best models. Their score of 60 is 25 points higher than SpaceX''s previous strongest model, Grok 4.7. The SpaceXSI announcement has more details than we usually get from a closed frontier lab: Grok 5 is a 1.8 trillion parameter looped transformer model, trained on 100 trillion tokens. [...] Grok 5 is the first model using our new C++ stack, trained on 220,000 NVIDIA GPUs in 11 days. [...] They even talked about their power usage during training: We also substantially improved hardware utilization during training. Each GB300 NVL72 rack is rated for 136 kilowatts of power. Our goal is to run the hardware as close to its rated maximum as possible. During Grok 5’s training, the median rack ran at 86% of its rated power and our next model is already running at 91%. I got access to the Grok-5 beta in Grok Build. Here''s a transcript for Generate an SVG of a pelican riding a bicycle. And River-1-Base from a former-xAI co-founder In related news, also releasing today is River-1-Base from newcomer River. River''s CEO and co-founder is Igor Babuschkin, who previously co-founded xAI. River-1-Base is a "2.66T-parameter open-weight model (52.8B active, 1M context)": Built end-to-end by a team of 4 in ~60 days on NVIDIA GB300 GPUs [...] the entire run consumed roughly 1.38M GB300 GPU-hours, or ~$7.5M all-in at an example $5.45/hr market rate (~$6M at steady-state speed) 2.66T parameters works out as 5.32 TB on Hugging Face, where it''s released under an open weight license that requires that any downstream model clearly carry “River” in its name. I haven''t tried River-1 yet either - I''m waiting for it to show up on OpenRouter, ideally as an instruct-tuned variant. It''s refreshing to finish the year with some transparency about model training compute, from both a proprietary and an open weight lab. Tags: ai, generative-ai, llms, training-data, grok, llm-release, xai'
content: extracted
html: 2026-12-31-grok-5-and-river-1-base.html
remote_preview:
  url: https://static.simonwillison.net/static/2026/grok-5-pelican.webp
  alt: It's very good - legs either side of the pelicans, recognizable pelican, good background.
---

It’s the last day of 2026 and two separate labs are rushing out one last model.

SpaceX Super Intelligence (they embraced the [“SI” embarrassment](https://simonwillison.net/2026/Nov/2/census-bureau-super-intelligence/) by renaming from SpaceXSI earlier this year—the name switched in their Terms of Service [on October 12th](https://spacexsi.com/legal/terms-of-service/previous-2026-10-12)) just [announced Grok 5](https://spacexsi.com/news/grok-5).

Their internal benchmarks rank it highly:

> On real world SpaceX and Tesla engineering benchmarks, Grok 5 exceeds all publicly available models.

Artificial Analysis [score it equal to Gemini 4 Neon](https://artificialanalysis.ai/articles/grok-5), just behind OpenAI and Anthropic’s best models. Their score of 60 is 25 points higher than SpaceX’s previous strongest model, Grok 4.7.

The SpaceXSI announcement has more details than we usually get from a closed frontier lab:

> Grok 5 is a 1.8 trillion parameter looped transformer model, trained on 100 trillion tokens. \[...\]
>
> Grok 5 is the first model using our new C++ stack, trained on 220,000 NVIDIA GPUs in 11 days. \[...\]

They even talked about their power usage during training:

> We also substantially improved hardware utilization during training. Each GB300 NVL72 rack is rated for 136 kilowatts of power. Our goal is to run the hardware as close to its rated maximum as possible. During Grok 5’s training, the median rack ran at 86% of its rated power and our next model is already running at 91%.

I got access to the Grok-5 beta in Grok Build. Here’s [a transcript for Generate an SVG of a pelican riding a bicycle](https://tools.simonwillison.net/markdown-svg-renderer?url=https%3A%2F%2Fgist.github.com%2Fsimonw%2F7ced94037555476a3e8cdf778839dced#assistant).

![It's very good - legs either side of the pelicans, recognizable pelican, good background.](https://static.simonwillison.net/static/2026/grok-5-pelican.webp)

#### And River-1-Base from a former-xAI co-founder

In related news, also releasing today is [River-1-Base](https://river.ai/river-1-base) from newcomer River. River’s CEO and co-founder is [Igor Babuschkin](https://twitter.com/ibab), who previously co-founded xAI.

River-1-Base [is a](https://twitter.com/river_ai_inc/status/2138699333369495631) “2.66T-parameter open-weight model (52.8B active, 1M context)”:

> Built end-to-end by a team of 4 in ~60 days on NVIDIA GB300 GPUs \[...\]
>
> the entire run consumed roughly 1.38M GB300 GPU-hours, or ~$7.5M all-in at an example $5.45/hr market rate (~$6M at steady-state speed)

2.66T parameters works out as [5.32 TB](https://huggingface.co/riverai-org/River-1-Base) on Hugging Face, where it’s released under [an open weight license](https://huggingface.co/riverai-org/River-1-Base/blob/main/LICENSE) that requires that any downstream model clearly carry “River” in its name.

I haven’t tried River-1 yet either—I’m waiting for it to show up on OpenRouter, ideally as an instruct-tuned variant.

It’s refreshing to finish the year with some transparency about model training compute, from both a proprietary and an open weight lab.

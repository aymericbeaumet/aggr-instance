---
title: Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you
link: https://simonwillison.net/2026/Dec/21/claude-5-6/
source: simonwillison-net
published: 2026-12-21T23:47:39Z
updated: 2026-12-21T23:47:39Z
first_seen: 2027-01-01T03:44:00.534051219Z
labels:
- ai
- anthropic
- claude
- generative-ai
- llm-release
- llms
- pelican-riding-a-bicycle
summary: 'Anthropic released two new models today, presumably their last releases before Christmas. Claude Sonnet 5.6 and Claude Opus 5.6 are priced the same as their predecessors but appear to be major upgrades in terms of capabilities. They''re accompanied by a 2x usage limit and a free reset for Anthropic subscribers to use during the holiday period. The release is overshadowed by Anthropic''s recent announcement of new restrictions on how their models can be used, best expressed in this tweet by Anthropic co-founder Sam McCandlish: Starting with our next Opus model, we’ll block research on LLM pretraining. [...] In particular, models are getting increasingly capable at discovering compute multipliers: algorithms that allow developers to build even more powerful models with the same amount of compute. If compute multipliers became trivial to discover, the risks of powerful AI would spread fast. I don’t want Claude to help build dangerous models without safeguards that others could use to build bioweapons or launch cyberattacks. I don’t want Claude to feed an intelligence explosion that humans can’t control, or help authoritarian governments close the gap with democracies. [...] Our own research models don’t have these limits. The same risks apply to us, but when our models help us find a compute multiplier, we do our best to guard it, test what we build with it, and slow down when we need to. This appears to be all about RSI - Recursive Self-Improvement. Anthropic are already experiencing significant boosts to their own research thanks to assistance by the model. They''re framing this as a safety issue, but it''s hard not to see this as them pulling up the ladder behind them - ensuring outside researchers can''t use Claude to help them catch up. This new policy has gone down like a lead balloon. A new source-available (not Open Source) license called MITNC-1.0 for "MIT + NO CLAUDE" has started circulating that provides software on permissive terms for everyone except Anthropic, and has apparently shown up in 11,000 repos already. Given the comparative strength of GPT-6.3 Astra and Gemini 4 Neon, these new Claude models have a lot to live up to. Anthropic''s self-reported benchmarks have them beating the competition, but what are they actually like to use? Turning SFO into a stomping mech I was sat in a departure lounge at San Francisco airport when the new models dropped, so naturally I decided to turn that airport into a giant stomping mech (see previous mech projects for GPT-6.3 Astra, Gemini 4 Neon and Carbon, and Claude Fable 5.2). I ran this prompt in the Claude iPhone app, using Opus 5.6 at Medium effort level: Research detailed diagram maps of the layout of SFO airport, and then build me an animation where the airport terminal buildings all stand up together into a giant stomping mech robot and stomp around a bit, make sure the physics of the animation are credible Here''s the transcript and the resulting HTML and JavaScript animation, which I recorded as the following video: It took "make sure the physics of the animation are credible" very seriously, adding a mode to the animation that illustrates the center of mass. AI slop video generation I ramped the effort level up to Max and ran this prompt (used previously with GPT-6.3 Astra): Make the most AI-slop video you possibly can Claude cranked for 50 minutes and made this (here''s the shared transcript): Claude was at a disadvantage against GPT-6.3 Astra here for a couple of reasons: Astra had access to ChatGPT''s image generation model to create assets; Claude had to generate everything entirely with code. Astra has audio input now, and can evaluate its sound work directly. Claude can write code that generates sound but has no way to listen back to it. This generation of models are creative problem-solvers. At one point I caught Opus 5.6 rendering out the sound as an image so it could use vision input to estimate if the levels were correct! Claude added a bunch of AI in-jokes and, like Astra before it, clearly has a solid understanding of AI slop aesthetics. It''s interesting that Claude''s Shrimp and Astra''s Dolphin both ended up with the name Gary! And some pelicans riding bicycles for good measure I ran "Generate an SVG of a pelican riding a bicycle" against both Sonnet 5.6 and Opus 5.6 at all five of their effort levels - low, medium, high, xhigh, max. Here are the max pelicans for Sonnet and for Opus: Meanwhile, Anthropic''s Alex Albert ran his own variant: A pelican riding a bicycle. Take it as far as it can possibly go. Plus undisclosed notes on the tools it had access to, such as Blender. The video Opus 5.6 produced is pretty special: (Coincidentally enough, I helped rescue a pelican with an injured wing from our local docks just last week!) Sonnet 5.6 is likely the new best free model I haven''t spent much time with Sonnet 5.6 yet, but it''s worth noting that Anthropic have rolled that model out as the free tier for their consumer-facing Claude product. I believe that means that Sonnet 5.6 now represents the frontier in terms of freely available models. Is the frontier December model generation complete? December has become a popular month to drop new models. The three big labs have all shown their hands now - it looks like we''ll be going into the New Year with Opus 5.6, Gemini 4 Neon, and GPT-6.3 Astra as the frontier models to get our teeth into. Will we get any Chinese model drops before the end of the year? DeepSeek have a track record of releasing models on or after Christmas day - their ground-breaking DeepSeek v3 launched on Christmas day 2024, and I wouldn''t be surprised to see another disruptive model release from them some time in the next few days. Tags: ai, generative-ai, llms, anthropic, claude, pelican-riding-a-bicycle, llm-release'
content: extracted
html: 2026-12-21-claude-5-6-sonnet-and-opus-provided-anthropic-will-let-them.html
remote_preview:
  url: https://static.simonwillison.net/static/2026/alex-pelican.jpeg
---

Anthropic [released two new models today](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), presumably their last releases before Christmas. Claude Sonnet 5.6 and Claude Opus 5.6 are priced the same as their predecessors but appear to be major upgrades in terms of capabilities. They’re accompanied by a 2x usage limit and a free reset for Anthropic subscribers to use during the holiday period.

The release is overshadowed by Anthropic’s [recent announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research) of new restrictions on how their models can be used, best expressed in [this tweet](https://twitter.com/sam_mccandlish/status/2134118897267728668) by Anthropic co-founder Sam McCandlish:

> Starting with our next Opus model, we’ll block research on LLM pretraining. \[...\]
>
> In particular, models are getting increasingly capable at discovering compute multipliers: algorithms that allow developers to build even more powerful models with the same amount of compute.
>
> If compute multipliers became trivial to discover, the risks of powerful AI would spread fast. I don’t want Claude to help build dangerous models without safeguards that others could use to build bioweapons or launch cyberattacks. I don’t want Claude to feed an intelligence explosion that humans can’t control, or help authoritarian governments close the gap with democracies. \[...\]
>
> Our own research models don’t have these limits. The same risks apply to us, but when our models help us find a compute multiplier, we do our best to guard it, test what we build with it, and slow down when we need to.

This appears to be all about RSI—Recursive Self-Improvement. Anthropic are already experiencing significant boosts to their own research thanks to assistance by the model. They’re framing this as a safety issue, but it’s hard not to see this as them pulling up the ladder behind them—ensuring outside researchers can’t use Claude to help them catch up.

This new policy has gone down like a lead balloon. A new source-available (not Open Source) license called [MITNC-1.0](https://github.com/the-shop/mitnc) for “MIT + NO CLAUDE” has started circulating that provides software on permissive terms for everyone *except Anthropic*, and has apparently shown up [in 11,000 repos](https://news.ycombinator.com/item?id=50986383) already.

Given the comparative strength of GPT-6.3 Astra and Gemini 4 Neon, these new Claude models have a lot to live up to. Anthropic’s self-reported benchmarks have them beating the competition, but what are they actually like to use?

#### Turning SFO into a stomping mech

I was sat in a departure lounge at San Francisco airport when the new models dropped, so naturally I decided to turn that airport into a giant stomping mech (see [previous mech projects](https://simonwillison.net/tags/yonkers-rising/) for GPT-6.3 Astra, Gemini 4 Neon and Carbon, and Claude Fable 5.2).

I ran this prompt in the Claude iPhone app, using Opus 5.6 at Medium effort level:

> `Research detailed diagram maps of the layout of SFO airport, and then build me an animation where the airport terminal buildings all stand up together into a giant stomping mech robot and stomp around a bit, make sure the physics of the animation are credible`

Here’s [the transcript](https://claude.ai/share/f5d45a3b-aed2-4c37-8cd4-aff3de07826f) and [the resulting HTML and JavaScript animation](https://static.simonwillison.net/static/2026/sfo-stands-up-opus-5.6/index.html), which I recorded as the following video:

It took “make sure the physics of the animation are credible” *very* seriously, adding a mode to the animation that illustrates the center of mass.

#### AI slop video generation

I ramped the effort level up to Max and ran this prompt (used [previously with GPT-6.3 Astra](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)):

> `Make the most AI-slop video you possibly can`

Claude cranked for *50 minutes* and made this (here’s [the shared transcript](https://claude.ai/share/6c2dc861-9f6c-4935-81c5-9ce85a221476)):

Claude was at a disadvantage against GPT-6.3 Astra here for a couple of reasons:

- Astra had access to ChatGPT’s image generation model to create assets; Claude had to generate everything entirely with code.
- Astra has audio input now, and can evaluate its sound work directly. Claude can write code that generates sound but has no way to listen back to it.

This generation of models are creative problem-solvers. At one point I caught Opus 5.6 rendering out the sound as an image so it could use vision input to estimate if the levels were correct!

![Pretty red/orange/yellow visualization of a sound file. Text says Checking the audio loudness output format. Comparing loudness against platform targets. Rebalance the mix so the narrator is clear, then re-measure.](https://static.simonwillison.net/static/2026/claude-audio.webp)

Claude added a bunch of AI in-jokes and, like Astra before it, clearly has a solid understanding of AI slop aesthetics. It’s interesting that Claude’s Shrimp and Astra’s Dolphin both ended up with the name Gary!

#### And some pelicans riding bicycles for good measure

I ran “Generate an SVG of a pelican riding a bicycle” [against both Sonnet 5.6](https://tools.simonwillison.net/markdown-svg-renderer?url=https://gist.github.com/simonw/35201c001f50bc1557388036521083e1) and [Opus 5.6](https://tools.simonwillison.net/markdown-svg-renderer?url=https://gist.github.com/simonw/17e64608422a2c0e8296381c8a20e609) at all five of their effort levels—low, medium, high, xhigh, max. Here are the max pelicans for Sonnet and for Opus:

![Sonnet 5.6 max: flat cartoon illustration of a white pelican in a teal scarf riding a red bicycle along a beachside road. Its orange legs reach the pedals, its wing tips grip the handlebars, and a wicker basket on the front holds a grumpy-looking blue fish. Sun, clouds and sea in the background.](https://static.simonwillison.net/static/2026/sonnet-max.webp) ![Opus 5.6 max: a very similar flat cartoon illustration of a white pelican riding a red bicycle along a beachside road, this time with a red scarf streaming behind it. The front wicker basket holds a blue fish and a fish tail, the sun has a soft glow, and there is a small red sailboat out on the sea.](https://static.simonwillison.net/static/2026/opus-max.webp)

Meanwhile, Anthropic’s Alex Albert [ran his own variant](https://twitter.com/alexalbert__/status/2135100921264971953):

> `A pelican riding a bicycle. Take it as far as it can possibly go.`

Plus [undisclosed notes](https://twitter.com/alexalbert__/status/2135103654160220499) on the tools it had access to, such as Blender.

The video Opus 5.6 produced is pretty special:

(Coincidentally enough, I helped rescue a pelican with an injured wing from our local docks just last week!)

#### Sonnet 5.6 is likely the new best free model

I haven’t spent much time with Sonnet 5.6 yet, but it’s worth noting that Anthropic have rolled that model out as the free tier for their consumer-facing Claude product. I believe that means that Sonnet 5.6 now represents the frontier in terms of freely available models.

#### Is the frontier December model generation complete?

December has become a popular month to drop new models. The three big labs have all shown their hands now—it looks like we’ll be going into the New Year with Opus 5.6, Gemini 4 Neon, and GPT-6.3 Astra as the frontier models to get our teeth into.

Will we get any Chinese model drops before the end of the year? DeepSeek have a track record of releasing models on or after Christmas day—their ground-breaking DeepSeek v3 launched [on Christmas day 2024](https://simonwillison.net/2024/Dec/25/deepseek-v3/), and I wouldn’t be surprised to see another disruptive model release from them some time in the next few days.

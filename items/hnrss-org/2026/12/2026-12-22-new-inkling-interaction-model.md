---
title: New Inkling Interaction Model
link: https://thinkingmachines.ai/news/inkling-interaction/
source: hnrss-org
published: 2026-12-22T19:03:56Z
updated: 2026-12-22T19:03:56Z
first_seen: 2026-12-24T17:38:59.493566517Z
authors:
- maxall4
content: extracted
html: 2026-12-22-new-inkling-interaction-model.html
remote_preview:
  url: https://thinkingmachines.ai/news/inkling-interaction/images/cover-social.jpg
  alt: Introducing Inkling Interaction
---

In May, we shared a [research preview of interaction models](https://thinkingmachines.ai/blog/interaction-models/), built on a simple idea: interactivity should be part of the model itself rather than external scaffolding. Interaction models let us collaborate with AI the way we naturally collaborate with each other: through any modality and in real time. Since the preview, we’ve been glad to see others exploring similar ideas, and we’ve pushed the idea further ourselves, letting the model act as a natural real-time interface connecting users with what their computer or other models can do for them. Today we’re excited to make **Inkling Interaction** [available to try](https://playground.thinkingmachines.ai/), so that you can experience it, too.

We focused on two things at the heart of any collaboration. The first is *intelligence in the interaction itself*: the model is always on and follows what you’re seeing, saying, and doing, which gives it the context to anticipate, interject, or stay quiet, as appropriate. The second is *parallel output*: the model forks off separate streams for agentic tasks and merges each result back into the main stream, so it can search, show, and build while staying fully present and engaged.

The best way to get a feel for Inkling Interaction is to try it yourself in our [playground](https://thinkingmachines.ai/news/inkling-interaction/#try-inkling-interaction-today). We’ve also included a few demos below that show different ways people collaborate with the model. Developers who want to build on it can join the waitlist for the Interaction API, which we have opened to a group of design partners and plan to open to everyone soon. Enjoy building!

## See it in action

Below are a few scenarios our team and partners created. They build on the capabilities we previewed in May and showcase the model’s intelligence in the interaction and its ability to do several things at once. These are just a starting point, and we can’t wait to see what the community comes up with.

[![](https://thinkingmachines.ai/_astro/brilliant.n3Z-TUmV.svg)](https://brilliant.org/)

**Knowing when to jump in:** Brilliant’s tutor Koji listens to a student talk through his homework, writes out the math, and gives visual feedback in real time. When the student makes a mistake, Koji reacts with a timely intervention that helps him self-correct.

[![](https://thinkingmachines.ai/_astro/abridge.BoS64bNz.svg)](https://www.abridge.com/)

**Knowing when to hold back:** Abridge’s assistant briefs the clinician before a visit, then stays quiet while the clinician and patient talk, taking notes as they go. It speaks only when the clinician calls on it.[^1]

**Playground multi-tasking:** Think out loud and the model builds and explores with you. Here it works with the user to turn an idea into a chart, a 3D model and a web page at once, while keeping the conversation going.

**Real-time control:** Besides listening and speaking, the model can proactively make rapid, real-time tool calls through MCP. Here it controls a small, friendly robot that reacts to two people as they talk and play with it. (For security reasons, MCP access will be available through the API, not the playground.)

**Video tutorial:** Share your screen and the model walks you through changing a setting on your Mac, one step at a time. It follows what you’re doing and interjects proactively when you take a wrong turn.

**Creative collaboration:** Share your screen and write a song with the model the way you would with another person. It suggests chords, melody and drums as you build the song, and follows every change you make.[^2]

**Steerability:** Tell the model how to behave and it changes on the spot: translating from Italian, talking like a sports commentator, or acting as an assistant that checks the weather for you, then asks you to turn on your camera to see if you’re dressed for it.

## Model updates

Our [research preview](https://thinkingmachines.ai/blog/interaction-models/) described how real-time interaction is enabled by time-aligned micro-turns and by a fast interaction model working together with a backend reasoning model. We built on this with four goals in mind. The model should take many kinds of actions in each micro-turn, from listening and speaking to watching video, calling tools, and taking in their results. It should vary its timing with context, knowing when to jump in and when to hold back. It should be steerable, for example adjusting its pace and tone, or behaving differently in a large meeting than in a one-on-one. And it should be capable on its own, handing off to a backend model only for the hardest tasks. To get there, we made changes to pretraining, post-training, and our serving infrastructure.

### Pretraining

**Architecture.** Inkling Interaction is a model from the Inkling 2 family, with ~410B total and ~11.6B active parameters. Like [Inkling 2 Small](https://thinkingmachines.ai/news/inkling-2-small/), it uses a [Perception Encoder](https://arxiv.org/pdf/2504.13181) for visual tokenization, while audio tokenization stays encoder-free using [dMel](https://arxiv.org/abs/2407.15835). Relative to our research preview, we halved the audio token rate from 20Hz to 10Hz, so each 200ms frame has 2 audio tokens each for input and output, instead of 4. This makes inference cheaper and lets us train on ~1.5x more audio for the same token budget, improving audio understanding with negligible loss in audio quality.

**Data and training.** We also upgraded our pretraining science and data. We grew our full-duplex data 4x, to 400B tokens, using an improved pipeline that cleans, filters and separates multi-speaker recordings into two high-quality channels: what the model hears, and what it learns to say. We developed separate scaling laws for real-time intelligence and interactivity, splitting the pretraining loss into one term for *what* the model says and one for *when* it says it, helping us guide our pretraining decisions at scale. After pretraining, we mid-trained the model on 500B tokens in a long-context setup, spanning video conversation, high-quality STEM corpora, general agents and multilingual conversation. These changes substantially improve the base model over our research preview, at a similar active parameter count.

### Post-training

**Intent awareness.** Many capabilities, like video proactivity, are already shaped well by mid-training. Building on this, we use high-quality post-training supervision to make the model intent-aware. It learns to vary its latency by context, behave naturally in multi-person settings, follow instructions that steer its behavior, enter and exit behavioral modes (such as translation or note-taking), manage multiple long-horizon agentic sessions, and call tools asynchronously. Two things proved key. Hallucinations, in both content and timing (e.g., reacting to something before it could be observed), are much harder to detect and correct in real-time data than in turn-based data, so we focus on reducing them in SFT. And since a continuous conversation has no clear turns to reward, we train on narrow scenarios that each target one skill, and rely on compositional generalization to combine them. Together, these teach the model what to do, when to do it, and how to adapt when steered.

**Parallel decoding.** We designed a new fork-based mechanism that lets the model carry out agentic tasks asynchronously, without affecting the latency or efficiency of the main stream (the continuous loop in which the model listens, watches, and speaks with you). At any micro-turn, and as often as needed, the model can fork a short-lived branch that runs with a stateful harness. Each branch can call a tool directly or start a longer-running backend session, then merge its result back into the main stream as soon as it arrives. Because the main stream and its branches are decoded in parallel, the model keeps listening and speaking while the branches are executing.

The interaction model never stops to write the call. It spends one token, and a fork of the same model writes it. The fork is a new branch of the same radix tree, taken by reference: the call so far is not copied or read again. 1 frame = 200 ms.

**The model as harness.** Unlike traditional System 1 / System 2 delegation, where a fast model hands work off to a single slower reasoning model, this parallel decoding-based approach enables the model to simultaneously manage multiple agentic tasks across several backend sessions, both short and long-horizon. It can build on and proactively steer each task, and coordinate tasks with one another when needed. Put together, this makes Inkling Interaction serve as a real-time harness, full-duplex not just in speech but in agency itself: it can act, and keep acting, while it listens and speaks, as shown in the figure below.

Tasks, tool names, and timings are illustrative.

*Inkling Interaction serves as a real-time harness: it takes in multiple voices and live video, speaks and presents results, calls tools directly, and starts, steers and coordinates both short and long-horizon backend sessions, all at once. This lets it take on real work for you without pausing the conversation.*

### Infrastructure

Keeping the model responsive over long sessions and many concurrent branches required several changes to our serving infrastructure.

**Context compaction.** Our system now supports asynchronous context compaction, so long sessions keep their context. When a session reaches a predefined length threshold, its history is sent to a separate model for compaction while the session continues. Once compaction is complete, a new session started from the compacted history catches up to the live one over multiple rounds, by processing the frames that arrived since compaction began. When it reaches real time, the client switches over to it without interrupting the conversation.

**Forking and decoding.** To support fork-based actions, we extended our streaming sessions infrastructure to fork into non-streaming branches, which we have also contributed to SGLang \[[1](https://github.com/sgl-project/sglang/pull/55134), [2](https://github.com/sgl-project/sglang/pull/55135)\]. We also applied speculative decoding to non-audio output tokens, jump-forward decoding to silent audio and fixed framing tokens, and distilled the flow-matching head to one step, all of which we found effective at reducing the inference latency of each frame.

## Benchmarks

We evaluate Inkling Interaction in two settings, because each reflects a different part of how it works.

- **In standalone mode**, Inkling Interaction handles everything itself, with no backend model. It calls tools directly and can reason in its own forked branches. This measures what the model can do on its own, without handing work to another model.
- **With a backend model**, Inkling Interaction can also delegate harder work to a slower but more capable model running in the background. This measures the full system, including how well the model hands off and manages longer tasks. For the benchmarks below, we use an in-house Inkling 2 model at medium reasoning effort as the backend.

We compare against leading real-time models. First, we report the Speech to Speech Index from Artificial Analysis, an independent benchmarking site. We then cover three categories: voice agents with tools (spoken customer-support tasks that require correct tool use), reasoning and instructions (spoken reasoning and multi-turn instructions), and live video and interaction (understanding what the model sees and responding at the right moment).

| Inkling Interaction standalone / + Inkling 2          | GPT-Live-1 \+ Astra (med. thinking)               | Gemini 4 Live high thinking                         | Gemini 3.8 Live min. / ext. thinking | Grok Voice 3 thinking                             | GPT-Realtime-2.1 high thinking                      |
| ----------------------------------------------------- | ------------------------------------------------- | --------------------------------------------------- | ------------------------------------ | ------------------------------------------------- | --------------------------------------------------- |
| 86.9 / **87.4** (Best reported score in this row)     | 83.6                                              | **86.6** (Second-best reported score in this row)   | 76.0 / 79.1                          | 85.5                                              | 73.4                                                |
| 78.9 / **88.4** (Best reported score in this row)     | **80.4** (Second-best reported score in this row) | 79.3                                                | 35.6 / 65.1                          | 66.9                                              | 35.8                                                |
| 12.4 / **34.0** (Best reported score in this row)     | **32.0** (Second-best reported score in this row) | –                                                   | 5.2 / 24.7                           | 13.4                                              | 7.2                                                 |
| **57.0** / 55.5 (Best reported score in this row)     | 22.0                                              | –                                                   | 7.5 / 10.0                           | **33.5** (Second-best reported score in this row) | 11.0                                                |
| 97.7 / **99.1** (Best reported score in this row)     | 90.1                                              | 98.3                                                | 91.7 / 97.7                          | **98.5** (Second-best reported score in this row) | 95.8                                                |
| **80.9** / – (Best reported score in this row)        | N/A                                               | 68.4\*                                              | 67.0 / 66.1\*                        | N/A                                               | **70.1**\* (Second-best reported score in this row) |
| **52.3** / – (Best reported score in this row)        | N/A                                               | **49.8** (Second-best reported score in this row)   | 46.1 / 42.5\*                        | N/A                                               | 44.7\*                                              |
| **61.2** / – (Second-best reported score in this row) | N/A                                               | **62.0** (Best reported score in this row)          | 43.3 / 43.5\*                        | N/A                                               | 47.5\*                                              |
| **48.9** / – (Best reported score in this row)        | –                                                 | **31.3**\* (Second-best reported score in this row) | –                                    | –                                                 | –                                                   |

**Results for leading real-time models.** Inkling Interaction has two scores (standalone and with an Inkling 2 backend at medium reasoning), as does Gemini 3.8 Live (minimal and extended thinking). Dark yellow highlights the best score in each row and light yellow the second best; bold marks the score that counts. \* marks a score we measured ourselves through the model’s public API; – means not published or not evaluated, and N/A means the model doesn’t take video input.

In standalone mode, Inkling Interaction leads on several benchmarks, even against models evaluated with thinking or a backend. Comparing the two modes shows what the backend adds: its biggest gains are on the hardest multi-step tasks, such as τ-Banking.

We also evaluate live translation on mTEDx (translating speech into English as it listens), reporting both quality and delay. Inkling Interaction has the shortest delay of any model we tested, and the general models that score higher on quality lag about ten times further behind the speaker. For comparison, we include Gemini 4 Live Translate, a specialized model trained only for translation. Inkling Interaction trails it slightly in quality, but its delay is even shorter. This places it on the score–delay Pareto frontier (models use the same thinking modes as in the table), shown below.

Live translation: score against delay

mTEDx, speech, X → English

Live translation on mTEDx, from speech in other languages into English. Each point is a model’s translation score against how far it lags behind the speaker, so up and to the left is better. Diamonds mark the score–delay frontier; no model reaches the shaded region above it.

Inkling Interaction is also among the fastest to start speaking. In Artificial Analysis’s measurements on clear questions from Big Bench Audio, it begins answering in about half a second (the chart below shows a selection of models from its leaderboard). It can answer this quickly, but it doesn’t always: in conversation, it varies its timing with context, sometimes waiting on purpose.

Time to first audio, seconds

Average time before each model starts to speak, on clear questions from Big Bench Audio, as measured by Artificial Analysis. Lower is better. The models are a selection from its leaderboard.

## Limitations

Inkling Interaction has real limitations, and we want to be upfront about them.

**Tool-call timing.** The model can call tools while you’re still talking, including several in parallel, but it often waits until you’ve finished, even when your intent is already clear. When asked “Find me a ramen place near the office… with vegetarian options,” it could start searching right away and narrow the results as you talk, but it usually waits for the whole request. During RL, the model learns to balance faster results against unnecessary calls, which add inference cost, and it currently leans toward waiting.

**Complex tool chains.** Inkling Interaction handles most tool use well on its own, including many calls over the course of a conversation. In standalone mode, though, it can still struggle when part of a conversation requires a long, complex chain of dependent calls (dozens of calls in a row). For example, a user might ask to verify their identity, raise a card limit, register a beneficiary, move money between accounts and dispute several charges, all at once. Each request needs its own lookup, policy check and change, and many depend on the others. Over a chain this long, the model can lose track of these dependencies. Workflows like this currently work best with a backend model to fall back on.

**Frame rate.** Watching video involves an inherent tradeoff between frame rate and inference (prefill) cost: a higher frame rate lets the model catch fast motion, such as sign language or a toy car zipping across the screen, but costs more to process. The playground strikes that balance at 1 FPS, so the model sees only one frame per second and can miss anything that happens in between (the model and API support higher rates).

**Misreading text.** The model usually tells you when it can’t see something clearly (e.g., “I can’t quite make that out, can you hold it closer?”). It can still get things wrong, though, most often with text: when words are only roughly legible, it may hallucinate them rather than say it can’t read them, especially in standalone mode.

We’re working to improve on each of these in future versions of the model.

## Safety

**Safeguards.** A model that listens and watches in real time presents safety considerations that turn-based models do not. As with prior model releases, Inkling Interaction was trained with built-in safeguards reflecting our internal spec of safe model behavior. It uses a fixed set of reference voices and is not designed to impersonate a real person’s voice. We tested it on internal safety evaluations, and it underwent several rounds of red teaming and security testing with trusted external partners focused on audio- and video-specific risks.

**Staged release.** We’re releasing Inkling Interaction in stages so we can learn how it behaves with real people before widening access. It starts with a playground for people 18 and older in the United States, with a verified payment method, session limits, and the camera off by default. The API begins as a preview for a small group of design partners. We may monitor playground sessions for safety and security purposes, including compliance with our [Acceptable Use Policy](https://thinkingmachines.ai/model-acceptable-use-policy/). Details on access and data are below.

Safety for real-time interaction is still a new area, and we’ll keep strengthening our safeguards as we learn more.

## Try Inkling Interaction today

**Getting started.** The [playground](https://playground.thinkingmachines.ai/) is now available for free in the United States to anyone 18 or older. Sign up or use an existing Tinker account and verify a payment method (a hold may appear on your card, but you won’t be charged) to get up to 15 sessions a day, each up to 6 minutes, with voice, camera and the full set of tools. Some features are not available on mobile. Send feedback to interaction@thinkingmachines.ai.

**What to expect.** For the playground, Inkling Interaction uses [Inkling 2 Small](https://thinkingmachines.ai/news/inkling-2-small/) (594B total parameters, low reasoning effort) as its backend model. Describe what you want and watch it take shape as you talk, from diagrams and slides to spreadsheets, interactive pages and 3D models. Since the playground is a preview, the artifacts you create last only for the session and can’t be exported or downloaded. Pages you build are fully interactive, with working buttons, menus and other components; for security reasons, each is a single HTML page, and links won’t take you to other sites.

**Your data.** Sessions are recorded and stored for trust and safety purposes, and may be reviewed by us and our service providers. We don’t use playground sessions to train our models.

**For developers.** The Interaction API is already available as a preview to a small group of design partners. It also offers more flexibility than the playground: you can bring your own tools, set your own system prompt, connect your own backend model, run longer sessions, and use higher video frame rates. Developers can [join the waitlist](https://playground.thinkingmachines.ai/api-access) today. We’ll expand access in stages, starting with select partners and enterprise customers, and plan to open the API to everyone in the coming months.

Inkling Interaction was made in service of our mission to build AI that extends human will and judgment. We look forward to seeing what you build with it.

[^1]: This demo uses only synthetic patient data and is for illustrative purposes only. Inkling Interaction is not a substitute for professional medical advice, and a qualified healthcare professional should review any AI-generated output before anyone relies on it. Inkling Interaction is not HIPAA-compliant and should not be used with protected health information.

[^2]: In this demo we used Dime headphones and Ableton Live Standard to compose music. Ableton was not involved in this demo and has not reviewed, endorsed, or sponsored this post.

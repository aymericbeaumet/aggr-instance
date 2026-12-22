---
title: Looped Transformers, Qwen4 on the DGX Spark, and the Open-Weight Gap
link: https://magazine.sebastianraschka.com/p/looped-transformers-qwen4-on-the-c1d704e3
source: magazine-sebastianraschka-com
published: 2026-12-21T22:53:28Z
updated: 2026-12-21T22:53:28Z
first_seen: 2026-12-22T03:49:10.579589758Z
authors:
- Sebastian Raschka, PhD
summary: Hi, I’m Sebastian Raschka.
content: extracted
html: 2026-12-21-looped-transformers-qwen4-on-the-dgx-spark-and-the-open.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!lG8P!,w_1200,h_600,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb26314e6-b42e-4170-bb28-c3ef7ad81855_3000x1500.png
extra:
  audio_type: audio/mpeg
  audio_url: https://api.substack.com/feed/podcast/230393073/14005313dfbbd054d7d70d873a792c5d.mp3
  duration_seconds: 1643
---

Hi, I’m Sebastian Raschka. Welcome to the first episode of *Ahead of AI to Go*!

I’m planning to experiment a bit with this podcast. But to start with, I thought I’d tell you a few short technical tales from my *Ahead of AI* articles in case you’d like to learn something on your way to work or while you’re out for a walk.

For example, when Qwen4 came out, I thought I had a pretty good idea of how much RAM I’d need to run it on my DGX Spark. I’d already run Qwen3.6, and both models have 35B-A3B in their names. Well, just loading Qwen4 took about 12 GB more. And I hadn’t even entered a prompt yet.

I also talk about looped transformers and how I estimated the gap between open-weight and proprietary LLMs.

On a more personal note, I’ve been trying to do a bit less multitasking. So in the morning, I make myself a cup of tea and try to spend 45 minutes just reading. (I do have an AI agent that puts the articles on my e-reader.)

You can find the figures and measurements in my [December 2026 LLM Research Roundup](https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4).

- [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/) and [LLM Memory Calculator](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/)

- [Coding the KV Cache in LLMs](https://sebastianraschka.com/blog/2025/coding-the-kv-cache-in-llms.html)

- [GPT-6 Astra, Looped Transformers, and Hidden Reasoning](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and) and [Inkling 2 Mini](https://sebastianraschka.com/blog/2026/inkling-2-mini-base-looped-transformer.html)

- [How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) and [Kimi K3.1 Pro vs. DeepSeek V4.1 Flash](https://sebastianraschka.com/blog/2026/kimi-k3-1-pro-vs-deepseek-v4-1-flash.html)

- [Ahead of AI](https://magazine.sebastianraschka.com/), [Build a Large Language Model (From Scratch)](https://sebastianraschka.com/llms-from-scratch/) and [Build a Reasoning Model (From Scratch)](https://sebastianraschka.com/reasoning-from-scratch/)

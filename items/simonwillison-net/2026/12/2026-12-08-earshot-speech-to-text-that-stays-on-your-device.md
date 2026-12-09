---
title: 'Earshot: speech to text that stays on your device'
link: https://simonwillison.net/2026/Dec/8/earshot/
source: simonwillison-net
published: 2026-12-08T22:38:00Z
updated: 2026-12-08T22:38:00Z
first_seen: 2026-12-09T04:41:17.174269232Z
labels:
- ai
- claude
- coding-agents
- cohere
- generative-ai
- llms
- speech-to-text
- webassembly
summary: 'Earshot: speech to text that stays on your device I wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser... ... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantiz it to 4 bits, reducing it in size to ~290 MB. They he got it working in a browser - here''s the Hugging Face Spaces demo, which loaded and successfully ran real time transcription through the model in Mobile Safari on my iPhone! Via @rjwittams Tags: ai, webassembly, generative-ai, llms, claude, cohere, coding-agents, speech-to-text'
content: extracted
html: 2026-12-08-earshot-speech-to-text-that-stays-on-your-device.html
---

**[Earshot: speech to text that stays on your device](https://robert.wittams.com/posts/earshot/)** ([via](https://twitter.com/rjwittams/status/2130394749550924055 "@rjwittams")) I [wrote about Cohere Transcript 2 Nano](https://simonwillison.net/2026/Dec/7/transcribe-2/) yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser...

... or so I thought. Robert Wittams used Opus 5.5 to help [port the model to ONNX](https://huggingface.co/rjwittams/cohere-transcribe-2-nano-onnx-q4) and quantiz it to 4 bits, reducing it in size to ~290 MB. They he got it working in a browser - here's [the Hugging Face Spaces demo](https://huggingface.co/spaces/rjwittams/earshot), which loaded and successfully ran real time transcription through the model in Mobile Safari on my iPhone!

Posted [8th December 2026](https://simonwillison.net/2026/Dec/8/) at 10:38 pm

## Recent articles

- [A web app for running live transcription through Cohere Transcribe 2](https://simonwillison.net/2026/Dec/7/transcribe-2/) - 7th December 2026
- [Lenny's Podcast: Coding is solved—now what do we do?](https://simonwillison.net/2026/Nov/29/lennys-podcast/) - 29th November 2026
- [Code-driven AI illustrations are more useful than images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) - 28th November 2026
- [Three LLM inflection points in twelve months](https://simonwillison.net/2026/Nov/24/llm-inflection-points/) - 24th November 2026

This is a **link post** by Simon Willison, posted on [8th December 2026](https://simonwillison.net/2026/Dec/8/).

[ai 2,354](https://simonwillison.net/tags/ai/) [webassembly 140](https://simonwillison.net/tags/webassembly/) [generative-ai 2,089](https://simonwillison.net/tags/generative-ai/) [llms 2,053](https://simonwillison.net/tags/llms/) [claude 334](https://simonwillison.net/tags/claude/) [cohere 8](https://simonwillison.net/tags/cohere/) [coding-agents 274](https://simonwillison.net/tags/coding-agents/) [speech-to-text 24](https://simonwillison.net/tags/speech-to-text/)

### Monthly briefing

Sponsor me for **$10/month** and get a curated email digest of the month's most important LLM developments.

Pay me to send you less!

[Sponsor & subscribe](https://github.com/sponsors/simonw/)

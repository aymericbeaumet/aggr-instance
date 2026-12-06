---
title: datasette-llm 0.2a0
link: https://simonwillison.net/2026/Dec/5/datasette-llm/
source: simonwillison-net
published: 2026-12-05T23:12:52Z
updated: 2026-12-05T23:12:52Z
first_seen: 2026-12-06T00:53:44.837535967Z
labels:
- ai
- datasette
- datasette-agent
- generative-ai
- llm
- llms
summary: 'Release: datasette-llm 0.2a0 Installing Datasette Agent always pulls in the datasette-llm dependency, which itself pulls in LLM. datasette-llm now adds a datasette llm sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this: datasette llm keys set openai # Paste key here Previously you needed to use LLM directly, but if you had installed Datasette using Homebrew or uv tool install datasette followed by the plugin then LLM would not be on your $PATH. Tags: llm, datasette, generative-ai, datasette-agent, ai, llms'
content: extracted
html: 2026-12-05-datasette-llm-0-2a0.html
---

Installing Datasette Agent always pulls in the `datasette-llm` dependency, which itself pulls in [LLM](https://llm.datasette.io/).

`datasette-llm` now adds a `datasette llm` sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this:

```
datasette llm keys set openai
# Paste key here
```

Previously you needed to use LLM directly, but if you had installed Datasette using Homebrew or `uv tool install datasette` followed by the plugin then LLM would not be on your `$PATH`.

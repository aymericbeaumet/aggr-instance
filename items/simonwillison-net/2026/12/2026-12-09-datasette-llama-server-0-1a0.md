---
title: datasette-llama-server 0.1a0
link: https://simonwillison.net/2026/Dec/9/datasette-llama-server/
source: simonwillison-net
published: 2026-12-09T22:49:53Z
updated: 2026-12-09T22:49:53Z
first_seen: 2026-12-10T08:11:58.140291815Z
labels:
- datasette
- datasette-agent
- hugging-face
- llama-cpp
- llm
summary: 'Release: datasette-llama-server 0.1a0 The llama-server binary from the llama.cpp project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well. The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette plugin. Install datasette-llama-server and Datasette gains a new page for managing a llama-server subprocess, including selecting which models are loading and even installing new ones from Hugging Face: There''s a full demo of the plugin in the latest Datasette Advent calendar video. Tags: datasette-agent, llama-cpp, llm, datasette, hugging-face'
content: extracted
html: 2026-12-09-datasette-llama-server-0-1a0.html
remote_preview:
  url: https://static.simonwillison.net/static/2026/datasette-llama-server.webp
  alt: Screenshot of a Models management page. A disk space bar shows 158.4 GB free of 2.0 TB. Below are two model cards, unsloth/Qwen3.5-4B-GGUF (2.7 GB) and unsloth/Qwen3.6-27B-GGUF (16.8 GB), both Q4_K_M, Not loaded, 262,144 context, tagged tool calling and vision. Each card has an "Available to Dataset
---

The [llama-server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) binary from the [llama.cpp](https://github.com/ggml-org/llama.cpp) project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well.

The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette plugin.

Install `datasette-llama-server` and Datasette gains a new page for managing a `llama-server` subprocess, including selecting which models are loading and even installing new ones from Hugging Face:

![Screenshot of a Models management page. A disk space bar shows 158.4 GB free of 2.0 TB. Below are two model cards, unsloth/Qwen3.5-4B-GGUF (2.7 GB) and unsloth/Qwen3.6-27B-GGUF (16.8 GB), both Q4_K_M, Not loaded, 262,144 context, tagged tool calling and vision. Each card has an \"Available to Datasette Agent\" toggle, switched on for the first model and off for the second, plus Load and Delete buttons.](https://static.simonwillison.net/static/2026/datasette-llama-server.webp)

There's a full demo of the plugin in [the latest Datasette Advent calendar video](https://simonwillison.net/2026/Dec/9/running-local-llms/).

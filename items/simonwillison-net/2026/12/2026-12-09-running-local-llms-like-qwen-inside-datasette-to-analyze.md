---
title: Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)
link: https://simonwillison.net/2026/Dec/9/running-local-llms/
source: simonwillison-net
published: 2026-12-09T23:56:27Z
updated: 2026-12-09T23:56:27Z
first_seen: 2026-12-10T08:11:58.140291815Z
labels:
- ai
- datasette
- datasette-agent
- generative-ai
- llms
- local-llms
- qwen
- youtube
summary: 'Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9) datasette-llama-server is a brand new plugin for Datasette that uses a llama-server subprocess (from llama.cpp) to serve local models that can then be prompted through Datasette Agent. In this video I demonstrate the new plugin running both Qwen 3.5 4B (2.7 GB) and Qwen 4 35B-A3B (58.8 GB) to explore data in Datasette, answer questions, and even build a custom dashboard using Datasette Apps. Since these are local models, all of this can run entirely offline once the models themselves have been installed. Here''s the command I ran on my Mac to start Datasette with the necessary plugins (and the bundled copy of llama-server): uvx --with datasette-apps \ --with datasette-llama-server-mac \ --with datasette-agent \ datasette content.db --root --internal internal.db You can grab the content.db database I used with: wget https://datasette.io/content.db Tags: youtube, ai, datasette, generative-ai, local-llms, llms, qwen, datasette-agent'
content: extracted
html: 2026-12-09-running-local-llms-like-qwen-inside-datasette-to-analyze.html
remote_preview:
  url: https://img.youtube.com/vi/_cUd4W6HMXI/maxresdefault.jpg
---

**[Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)](https://www.youtube.com/watch?v=_cUd4W6HMXI)**. [datasette-llama-server](https://github.com/datasette/datasette-llama-server) is a brand new plugin for Datasette that uses a `llama-server` subprocess (from [llama.cpp](https://github.com/ggml-org/llama.cpp)) to serve local models that can then be prompted through [Datasette Agent](https://agent.datasette.io/).

In this video I demonstrate the new plugin running both [Qwen 3.5 4B](https://huggingface.co/Qwen/Qwen3.5-4B) (2.7 GB) and [Qwen 4 35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (58.8 GB) to explore data in Datasette, answer questions, and even build a custom dashboard using [Datasette Apps](https://github.com/datasette/datasette-apps).

Since these are local models, all of this can run entirely offline once the models themselves have been installed.

Here's the command I ran on my Mac to start Datasette with the necessary plugins (and the bundled copy of `llama-server`):

```
uvx --with datasette-apps \
  --with datasette-llama-server-mac \
  --with datasette-agent \
  datasette content.db --root --internal internal.db
```

You can grab the `content.db` database I used with:

```
wget https://datasette.io/content.db
```

[Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)](https://www.youtube.com/watch?v=_cUd4W6HMXI)

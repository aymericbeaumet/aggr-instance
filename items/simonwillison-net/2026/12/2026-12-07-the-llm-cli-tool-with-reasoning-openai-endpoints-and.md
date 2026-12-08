---
title: The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)
link: https://simonwillison.net/2026/Dec/7/llm/
source: simonwillison-net
published: 2026-12-07T23:57:32Z
updated: 2026-12-07T23:57:32Z
first_seen: 2026-12-08T07:33:43.175335559Z
labels:
- ai
- datasette
- datasette-agent
- generative-ai
- llm
- llms
- openai
- youtube
summary: 'The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7) I''ve expanded the scope of my advent calendar series to include other projects in the wider Datasette ecosystem, so today''s video is about LLM. I demonstrate the two biggest features to land in LLM this year, both from LLM 0.32 in August. The first is reasoning support: LLM can now display reasoning tokens from models as grey text on standard error, and those get logged and made available via the Python API as well. The second is the llm openai endpoint command, which can be. used to run prompts against any OpenAI-compatible API endpoint in a single command. Thanks to uvx you don''t even need to install LLM first. Here''s the command I use in the video to have Qwen 4 35B-A3B running locally via llama-server describe a photograph I took of some pelicans: uvx llm openai endpoint http://localhost:8080/v1 \ --model Qwen4-35B-A3B \ ''describe this photo'' -a pelicans.jpg --responses The video also includes a demo of a feature I added to datasette-llm today: an interface for managing with models are available within LLM for which purposes. Tags: youtube, ai, datasette, openai, generative-ai, llms, llm, datasette-agent'
content: extracted
html: 2026-12-07-the-llm-cli-tool-with-reasoning-openai-endpoints-and.html
remote_preview:
  url: https://img.youtube.com/vi/Sseapp4W3yk/maxresdefault.jpg
---

**[The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)](https://www.youtube.com/watch?v=Sseapp4W3yk)**. I've expanded the scope of my [advent calendar series](https://datasette.io/advent) to include other projects in the wider Datasette ecosystem, so today's video is about [LLM](https://llm.datasette.io/).

I demonstrate the two biggest features to land in LLM this year, both [from LLM 0.32 in August](https://llm.datasette.io/en/stable/changelog.html#openai-responses-api-and-reasoning).

The first is reasoning support: LLM can now display reasoning tokens from models as grey text on standard error, and those get logged and made available via the Python API as well.

The second is the [llm openai endpoint](https://llm.datasette.io/en/stable/other-models.html#run-against-an-endpoint-without-configuring-it) command, which can be. used to run prompts against any OpenAI-compatible API endpoint in a single command. Thanks to `uvx` you don't even need to install LLM first. Here's the command I use in the video to have Qwen 4 35B-A3B running locally via `llama-server` describe [a photograph](https://static.simonwillison.net/static/2026/pelicans.jpg) I took of some pelicans:

```
uvx llm openai endpoint http://localhost:8080/v1 \
  --model Qwen4-35B-A3B \
  'describe this photo' -a pelicans.jpg --responses
```

The video also includes a demo of a feature I [added to datasette-llm](https://simonwillison.net/2026/Dec/7/datasette-llm-2/) today: an interface for managing with models are available within LLM for which purposes.

[The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Advent Day 7)](https://www.youtube.com/watch?v=Sseapp4W3yk)

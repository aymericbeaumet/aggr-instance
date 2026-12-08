---
title: datasette-llm 0.3a0
link: https://simonwillison.net/2026/Dec/7/datasette-llm-2/
source: simonwillison-net
published: 2026-12-07T07:03:41Z
updated: 2026-12-07T07:03:41Z
first_seen: 2026-12-08T07:33:43.175335559Z
labels:
- datasette
- llm
summary: 'Release: datasette-llm 0.3a0 Users with the new manage-llm-models permission can choose the default model for each purpose, and which models are allowed or blocked, at /-/llm. Settings in datasette.yaml take priority. Changes are stored in Datasette''s internal database, and the page shows a history of who changed what. #14 Today''s advent calendar video includes a demo of this feature at 4m26s. It looks like this: Tags: llm, datasette'
content: extracted
html: 2026-12-07-datasette-llm-0-3a0.html
remote_preview:
  url: https://static.simonwillison.net/static/2026/datasette-llm-ui.webp
  alt: 'Screenshot of a Datasette settings page. Manage LLMs. Choose which models Datasette plugins can use. Available models. Plugins can use: radio options "Every installed model that has an API key" (unselected) and "Only the models I choose" (selected), followed by removable chips for gpt-6-luna, gpt-6.'
---

> - Users with the new `manage-llm-models` permission can choose the default model for each purpose, and which models are allowed or blocked, at `/-/llm`. Settings in `datasette.yaml` take priority. Changes are stored in Datasette's internal database, and the page shows a history of who changed what. [#14](https://github.com/datasette/datasette-llm/pull/14)

Today's [advent calendar video](https://simonwillison.net/2026/Dec/7/llm/) includes a demo of this feature [at 4m26s](https://www.youtube.com/watch?v=Sseapp4W3yk&t=266s). It looks like this:

![Screenshot of a Datasette settings page. Manage LLMs. Choose which models Datasette plugins can use. Available models. Plugins can use: radio options \"Every installed model that has an API key\" (unselected) and \"Only the models I choose\" (selected), followed by removable chips for gpt-6-luna, gpt-6.2-astra and gpt-6.2-sol, and a \"Choose models...\" button. Default model: dropdown set to gpt-6-luna. API keys: checked checkbox \"Hide models that don't have an API key\". A highlighted note reads: With these settings plugins can use 3 models, and will use gpt-6-luna unless they pick a different one. Purposes. Some plugins tell Datasette what they need a model for, such as writing SQL or extracting data. Each of those purposes is listed here. They use the settings above unless you change them, and a purpose can always use its own default model. A collapsed row: agent - Agent chat assistant for exploring and querying data - defaults to gpt-6-luna · 3 models enabled. A blue Save button, a \"Clear settings made here\" button, and the text: Last changed 2026-12-08T00:31:00Z by root. Change history. Every save on this page, newest first. 2026-12-08 00:31:00 UTC · root. Default model set to gpt-6-luna. Switched to only these models: gpt-6-luna, gpt-6.2-astra, gpt-6.2-sol](https://static.simonwillison.net/static/2026/datasette-llm-ui.webp)

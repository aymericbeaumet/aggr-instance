---
title: datasette-llama-server-mac 1.1.1a0
link: https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/
source: simonwillison-net
published: 2026-12-09T22:58:54Z
updated: 2026-12-09T22:58:54Z
first_seen: 2026-12-10T08:11:58.140291815Z
labels:
- datasette
- llama-cpp
- uv
summary: 'Release: datasette-llama-server-mac 1.1.1a0 A cheeky little plugin that bundles the latest complied macOS binary of llama-server from llama.cpp - I built this so I could include this uvx one-liner in my demo video and have it start a working Datasette + Datasette Agent + llama-server combination with a single command: uvx --with datasette-llama-server-mac \ --with datasette-apps --with datasette-agent \ datasette --root --internal internal.db Running that command on a Mac should bring up a Datasette server that runs the bundled llama-server binary and provides a UI for installing and running local models. Tags: llama-cpp, datasette, uv'
content: extracted
html: 2026-12-09-datasette-llama-server-mac-1-1-1a0.html
---

A cheeky little plugin that bundles the latest complied macOS binary of `llama-server` from [llama.cpp](https://github.com/ggml-org/llama.cpp) - I built this so I could include this `uvx` one-liner in my [demo video](https://simonwillison.net/2026/Dec/9/running-local-llms/) and have it start a working Datasette + Datasette Agent + `llama-server` combination with a single command:

```
uvx --with datasette-llama-server-mac \
  --with datasette-apps --with datasette-agent \
  datasette --root --internal internal.db
```

Running that command on a Mac should bring up a Datasette server that runs the bundled `llama-server` binary and provides a UI for installing and running local models.

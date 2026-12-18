---
title: datasette-unsafe-root-for-all 0.1a0
link: https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/
source: simonwillison-net
published: 2026-12-18T15:33:37Z
updated: 2026-12-18T15:33:37Z
first_seen: 2026-12-18T23:33:20.993076668Z
labels:
- datasette
- uv
summary: 'Release: datasette-unsafe-root-for-all 0.1a0 A really simple Datasette plugin - here''s the full implementation: from datasette import hookimpl @hookimpl def actor_from_request(): return {"id": "root"} I found myself wanting this for my local development servers - running this to get a root session for all requests is useful for testing new plugins: uvx --with datasette-unsafe-root-for-all datasette Tags: datasette, uv'
content: extracted
html: 2026-12-18-datasette-unsafe-root-for-all-0-1a0.html
---

[datasette-unsafe-root-for-all 0.1a0](https://github.com/datasette/datasette-unsafe-root-for-all/releases/tag/0.1a0) — Extremely unsafe Datasette plugin that treats every request as root, including anonymous requests

A really simple Datasette plugin - here's the full implementation:

```
from datasette import hookimpl

@hookimpl
def actor_from_request():
    return {"id": "root"}
```

I found myself wanting this for my local development servers - running this to get a root session for all requests is useful for testing new plugins:

```
uvx --with datasette-unsafe-root-for-all datasette
```

Posted [18th December 2026](https://simonwillison.net/2026/Dec/18/) at 3:33 pm

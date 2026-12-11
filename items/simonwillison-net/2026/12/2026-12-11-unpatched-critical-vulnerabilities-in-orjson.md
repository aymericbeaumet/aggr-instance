---
title: Unpatched critical vulnerabilities in orjson
link: https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/
source: simonwillison-net
published: 2026-12-11T08:30:19Z
updated: 2026-12-11T08:30:19Z
first_seen: 2026-12-11T17:58:19.438938184Z
labels:
- json
- python
- security
summary: 'Unpatched critical vulnerabilities in orjson Trail of Bits found critical vulnerabilities in the orjson Python/C JSON parsing library, and were unable to get the maintainer to release a patched version. If you use it to handle JSON from untrusted sources (a very common use case for that library) you should act now. Removing it entirely or switching to the new meteorjson fork are two good options. You should also check that none of the software or libraries you use depend on orjson. According to gitranks it''s the 155th most popular package on PyPI, with 227 million monthly downloads. Dependents include vLLM, AutoGPT, Streamlit, DSPy and many more. Tags: json, python, security'
content: extracted
html: 2026-12-11-unpatched-critical-vulnerabilities-in-orjson.html
---

**[Unpatched critical vulnerabilities in orjson](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)**. Trail of Bits found critical vulnerabilities in the `orjson` Python/C JSON parsing library, and were unable to get the maintainer to release a patched version.

If you use it to handle JSON from untrusted sources (a very common use case for that library) you should act now. Removing it entirely or switching to the new [meteorjson](https://github.com/trailofbits/meteorjson) fork are two good options.

You should also check that none of the software or libraries you use depend on `orjson`. [According to gitranks](https://gitranks.com/package/pypi/orjson) it's the 155th most popular package on PyPI, with 227 million monthly downloads. Dependents include vLLM, AutoGPT, Streamlit, DSPy and many more.

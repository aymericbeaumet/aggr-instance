---
title: Fetching and streaming user-provided URLs with safehttpx
link: https://simonwillison.net/2026/Dec/21/safehttpx-evaluation/
source: simonwillison-net
published: 2026-12-21T04:55:00Z
updated: 2026-12-21T04:55:00Z
first_seen: 2026-12-23T03:35:14.770578276Z
labels:
- httpx
- python
- sandboxing
summary: 'Research: Fetching and streaming user-provided URLs with safehttpx Making user-initiated HTTP requests from inside a web application is a surprisingly gnarly problem. You need to consider attacks like Server-side request forgery, where an attacker uses your server to proxy access to something they could not otherwise access, such as the AWS EC2 http://169.254.169.254/latest/meta-data/ endpoint. You need protection against maliciously large responses, or tarpit URLs that tie up your client by trickling back content at a deliberately slow speed. You need to watch out for DNS rebinding attacks, where you resolve DNS from an attacker''s server which then switches the response to something malicious in between your initial check and your final response. I went looking for a Python library for this and found safehttpx, recently reworked on top of httpx2 by Gradio. Here''s a research report where I had Codex + GPT-6.3 Astra evaluate the library for me. Tags: sandboxing, python, httpx'
content: extracted
html: 2026-12-21-fetching-and-streaming-user-provided-urls-with-safehttpx.html
---

[Fetching and streaming user-provided URLs with safehttpx](https://github.com/simonw/research/tree/main/safehttpx-evaluation#readme) — Testing safehttpx 0.2.3 found that its GET helpers validate and pin public IPs, mitigating DNS rebinding, but buffer entire responses and may send locally private hostnames to Google DNS when local resolution returns only private addresses. For a 128 MiB response, GET peaked around 345–354 MiB of memory, while streaming with HTTPX2 stayed near 44 MiB; a separate 1 GiB HTTPS stream increased peak memory by just 5.2 MiB.

Making user-initiated HTTP requests from inside a web application is a surprisingly gnarly problem.

You need to consider attacks like [Server-side request forgery](https://en.wikipedia.org/wiki/Server-side_request_forgery), where an attacker uses your server to proxy access to something they could not otherwise access, such as the AWS EC2 `http://169.254.169.254/latest/meta-data/` endpoint.

You need protection against maliciously large responses, or tarpit URLs that tie up your client by trickling back content at a deliberately slow speed.

You need to watch out for [DNS rebinding attacks](https://en.wikipedia.org/wiki/DNS_rebinding), where you resolve DNS from an attacker's server which then switches the response to something malicious in between your initial check and your final response.

I went looking for a Python library for this and found [safehttpx](https://github.com/gradio-app/safehttpx), recently reworked on top of [httpx2](https://github.com/pydantic/httpx2) by Gradio. Here's a research report where I had Codex + GPT-6.3 Astra evaluate the library for me.

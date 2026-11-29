---
title: Google Antigravity ACP using "custom-agent" consumes 4x quota per token
link: https://github.com/google-antigravity/antigravity-cli/issues/1890
source: hnrss-org
published: 2026-11-29T10:46:31Z
updated: 2026-11-29T10:46:31Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- bloopernova
content: extracted
html: 2026-11-29-google-antigravity-acp-using-custom-agent-consumes-4x-quota.html
remote_preview:
  url: https://opengraph.githubassets.com/951a9f4296329e6ca61f66f35756075e30d32e3da07fb2bccee569728fdd6a61/google-antigravity/antigravity-cli/issues/1890
  alt: 'Antigravity CLI Version 1.5.17 (regressed vs 1.5.16) Environment Context OS: Linux x86_64 (Fedora 45) Shell: bash Terminal Emulator: not applicable (reproduced via headless agy acp stdio client) Ru...'
---

I checked for the reported 4x difference on one Gemini Enterprise Plus project and didn't see it.

I ran agy 1.5.20 six times on Gemini 4 Neon (Medium), with about 150 seconds between runs. I alternated the default agent with a minimal custom agent (`tools: []`, `mainAgent: true`, `subagent: false`) selected with `--agent`. The custom runs sent about 7,000 fewer prompt tokens. The request logs omit the system prompt, so that drop is my only server-side sign of which agent ran.

The project exports its pooled Antigravity allowance to Cloud Monitoring as `discoveryengine.googleapis.com/quota/ratev2/agentic_wtu_tier_enterprise_plus_pp_weekly_regional/net_usage`. From the console total, one unit is about $0.000002. I matched each logged response to the counter's rise in that minute. I left out the first run, because the counter was still rising from the minute before and I couldn't separate it.

| Invocation | Uncached input | Cached input | Output + thinking | Response-minute rise (units) | Token-based estimate (units) |
| ---------- | -------------- | ------------ | ----------------- | ---------------------------- | ---------------------------- |
| custom     | 11,233         | 0            | 198               | 17,142                       | 18,335                       |
| default    | 2,057          | 16,141       | 110               | 4,788                        | 5,121                        |
| custom     | 11,241         | 0            | 236               | 17,420                       | 18,632                       |
| default    | 10,004         | 8,192        | 154               | 15,684                       | 16,775                       |
| custom     | 11,242         | 0            | 280               | 17,730                       | 18,963                       |

The estimates assume $3 per million uncached input tokens, $0.15 per million cached input tokens and $15 per million output tokens, including thinking. Every run, default or custom, came in at 0.935 of its estimate. In the following minute the counter rose another 845 to 3,074 units, with no logged response, after both kinds of run. All six responses were logged as `quotaType: REGULAR_QUOTA`.

So on this Enterprise Plus project, custom-agent requests drew the same allowance per token as default-agent requests. The counter is pooled, so this is a small sample rather than an exact charge per request, and I can't say anything about consumer plans. It would help if the docs said which plans the higher rate applies to.

I checked because my Claude Code plugin runs agy without `--agent` ([https://github.com/aberoham/contained-antigravity](https://github.com/aberoham/contained-antigravity)).

---
title: Claude Opus 5.6 requires data retention by default
link: https://claude.com/changelog/claude-opus-5-6-data-retention
source: hnrss-org
published: 2026-12-22T17:21:32Z
updated: 2026-12-22T17:21:32Z
first_seen: 2026-12-22T18:12:58.131718624Z
authors:
- borisjabes
content: extracted
html: 2026-12-22-claude-opus-5-6-requires-data-retention-by-default.html
remote_preview:
  url: https://assets.claude.com/26405c035709d52fa89dc05b741a4bf2a229fac9.png?rect=0%2C72%2C3840%2C2016&w=2400&h=1260&fit=crop
  alt: Claude Opus 5.6 requires data retention by default
---

If you have zero data retention (ZDR), check whether you're eligible to keep it before switching.

Product

[Claude Platform](https://claude.com/changelog?product=claude-developer-platform)

Model

[Claude Opus](https://claude.com/changelog?model=opus)

Department

[Engineering](https://claude.com/changelog?department=engineering)

Account type

[API](https://claude.com/changelog?account=api)

Share

![Messages API call to claude-opus-5-6, with a comment that it requires data retention by default](https://assets.claude.com/26405c035709d52fa89dc05b741a4bf2a229fac9.png)

Claude Opus 5.6 requires data retention by default, whether you use it directly from Anthropic or through a cloud provider. On the Claude API, if you have ZDR and aren't eligible to use it with Opus 5.6, requests return an error until you turn retention on.

## Earlier updates

Dec 21, 2026

Dec 21, 2026

## [Thinking is always on in Claude Sonnet 5.6](https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on)

Claude Sonnet 5.6 always has thinking on, so update any requests that skip up-front thinking before you switch.

Dec 21, 2026

## [Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6](https://claude.com/changelog/structured-outputs-v2)

Structured outputs no longer guarantee a schema match on Claude Opus 5.6 and Claude Sonnet 5.6, so update your app before you switch models.

Dec 21, 2026

## [Thinking summaries no longer stream on Claude Opus 5.6 and Claude Sonnet 5.6](https://claude.com/changelog/thinking-summaries-no-longer-stream)

On Claude Opus 5.6 and Claude Sonnet 5.6, each summary of Claude's thinking now arrives all at once.

Dec 21, 2026

## [Introducing Claude 3D Builds, now in beta](https://claude.com/changelog/design-3d-parts-in-claude)

Describe an object you want to make, and Claude designs a 3D model you can refine, test, and build.

![A 3D editor window showing a winged unicorn toy model on wheels with gears, on a gray background](https://assets.claude.com/084273f14fd5e8f31a4df1a442b6220d65bcbff8.png)

Dec 21, 2026

## [Claude Opus 5.6 and Claude Sonnet 5.6](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)

Claude Opus 5.6 and Claude Sonnet 5.6, smarter models for everyday coding and professional work, are now available.

![Claude Opus 5.6 over a green beetle shell, beside Claude Sonnet 5.6 over white leaf veins on blue](https://assets.claude.com/a39e96880e09f416deea71dc0fb832b6be3aab3a.jpg)

Dec 21, 2026

## [Admin API now returns Claude Academy enrollments](https://claude.com/changelog/academy-enrollments-in-the-admin-api)

Through the Admin API, [eligible Claude Enterprise organizations](https://platform.claude.com/docs/en/manage-claude/academy-enrollments) can now read their current members' Claude Academy enrollments, status, and completion dates for courses that count toward the organization.

Dec 21, 2026

## [The experimental advisor in Claude Code turns off in January](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)

Starting January 5, 2027, the experimental advisor feature turns off when you use Claude Code through Anthropic's own API and apps, and for now you can turn it back on with an environment variable.

Dec 19, 2026

Dec 19, 2026

## [Also shipped this week: December 14–18](https://claude.com/changelog/also-shipped-december-14-2026)

Developers can now use the keyboard to select text and open links in Claude Code's fullscreen mode and bring back older messages in VS Code, and admins can set up company sign-in for Claude Code through their LLM gateway.

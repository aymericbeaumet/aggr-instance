---
title: Upload your agent logs to accelerate open-source LLM research
link: https://commontraces.org/
source: hnrss-org
published: 2026-12-21T19:52:37Z
updated: 2026-12-21T19:52:37Z
first_seen: 2026-12-21T22:56:50.768617745Z
authors:
- MonLiH
content: extracted
html: 2026-12-21-upload-your-agent-logs-to-accelerate-open-source-llm.html
remote_preview:
  url: https://commontraces.org/static/card.png?v=5955f6bf85
  alt: 'commontraces: Real coding-agent traces, public domain'
---

commontraces is a crowdsourced collection of real coding agent traces. Contributors upload their agent traces under CC0 (public domain), after which any person or organization can [download and use](https://commontraces.org/download-data) them for free.

Current closed-source AI labs see an enormous number of real sessions through their own products, and can mine them for training data. The open-source community and the open-weight labs have almost none of these real sessions. The goal of commontraces is to give everyone access to that data to accelerate open-source LLM research.

**Privacy.** Our upload CLI redacts keys and personal details locally, on your device. You can also flag sessions that shouldn't be uploaded at all using your own coding agent. You don't need an email to start contributing, and you can publish anonymously, in which case we don't store who the author was at all.

The [FAQ](https://commontraces.org/faq#cleaning) has more on how we protect your privacy. commontraces is fully [open-source](https://github.com/MonliH/commontraces).

## Contribute your own traces

1. [Make an account](https://commontraces.org/login#signup). No email needed.
2. Install the cli and log in

   curl uv PowerShell

   ```
   curl -fsSL https://commontraces.org/install.sh | sh
   ```

   ```
   uv tool install commontraces && commontraces login
   ```

   ```
   irm https://commontraces.org/install.ps1 | iex
   ```

3. Contribute

   You can ask your agent by pasting this into Claude Code, Codex, Pi, or any other:

   ```
   Help me share my coding-agent sessions on commontraces.org, using the installed commontraces CLI. Read commontraces.org/skill.md first. Suggest which sessions to share, and wait for my answer before you clean or upload anything.
   ```

   Or upload manually by running the TUI

   ```
   commontraces
   ```

   where you can pick the sessions you want to contribute. Each session you select is redacted on your machine. After you review and publish, the trace will be in the public domain.

## Latest contributions (28 minutes ago)

1. [\# AGENTS.md instructions for /home/\[USER\_1\]/Projects/FoxTerminal](https://commontraces.org/item/wzdkqeugv6) codex · gpt-6.3-astra · 145 steps
2. [\# AGENTS.md instructions for /home/\[USER\_1\]/Projects/FoxTerminal](https://commontraces.org/item/jfjsqphvdw) codex · codex-auto-review · 19 steps
3. [can you create a small app on my macos to connect to my casio ps x1100](https://commontraces.org/item/uch3j8bgaf) codex · 154 steps
4. [game game. can we build a game that loads other peoples games and you can just](https://commontraces.org/item/c5p9tztgva) codex · 166 steps
5. [I want to make a game thats playable on web/mobile/etc. I am thinking it goes](https://commontraces.org/item/kk69zq5s8s) codex · 81 steps

[More](https://commontraces.org/browse)

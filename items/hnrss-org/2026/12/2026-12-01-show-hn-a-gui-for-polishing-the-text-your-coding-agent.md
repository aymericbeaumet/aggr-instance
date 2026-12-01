---
title: 'Show HN: A GUI for polishing the text your coding agent writes'
link: https://draftmux.raine.dev/
source: hnrss-org
published: 2026-12-01T11:29:50Z
updated: 2026-12-01T11:29:50Z
first_seen: 2026-12-01T20:50:21.661711441Z
authors:
- rane
content: extracted
html: 2026-12-01-show-hn-a-gui-for-polishing-the-text-your-coding-agent.html
remote_preview:
  url: https://draftmux.raine.dev/img/social.png
  alt: 'Draftmux: polish what your agent writes before it goes out, beside the app with a PR description open'
---

![Draftmux with a pull request description open: Markdown on the left, its GitHub preview in the middle and the agent chat on the right](https://draftmux.raine.dev/img/app-light.webp) ![Draftmux with a pull request description open: Markdown on the left, its GitHub preview in the middle and the agent chat on the right](https://draftmux.raine.dev/img/app-dark.webp)

[Download for macOS](https://github.com/raine/draftmux/releases/latest)

Apple silicon, macOS 11 or later · [Linux](https://github.com/raine/draftmux/releases/latest) · [Windows](https://github.com/raine/draftmux/releases/latest)

On macOS, after installing the download, choose Draftmux › Install Command Line Tool… so Pi and Claude Code can run `draftmux`.

or from the terminal

`$ curl -fsSL https://raw.githubusercontent.com/raine/draftmux/main/install.sh | sh`

Your agent has the context, so it should write the PR description, the issue or the Slack update. However, refining that message with standard agent harness chat UI sucks.

Draftmux is an editor for iterating on a message with an agent, next to a live preview of how it will look where it's going.

## Hand-off from your session

`/draftmux Slack update for the team` forks the conversation, and the fork writes the first draft from what you've already discussed.

## Edit beside a preview

Write Markdown and see it as GitHub, Slack, rich text or plain text, the way it will look where it's going.

## Selection actions

Select text to get alternatives, Shorten or Tighten. With text selected, a chat message changes only that part.

## Chat with the draft's agent

Ask for changes in plain words. The agent knows the session the draft came from.

## Copy or hand back

Copy formatted for the target with ⌘⇧C, or tell your agent "done, file the issue".

## Edit files

`draftmux README.md` opens a file as a draft, with its own agent session in the file's directory.

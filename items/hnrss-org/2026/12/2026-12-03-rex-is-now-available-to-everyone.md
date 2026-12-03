---
title: Rex is now available to everyone
link: https://www.superlogical.com/updates/rex-available-to-everyone
source: hnrss-org
published: 2026-12-03T17:20:53Z
updated: 2026-12-03T17:20:53Z
first_seen: 2026-12-03T18:44:29.692894986Z
authors:
- kylebarron
content: extracted
html: 2026-12-03-rex-is-now-available-to-everyone.html
remote_preview:
  url: https://www.superlogical.com/updates/rex-available-to-everyone/og.webp
  alt: Rex is now available to everyone
---

Today we're opening Rex up to everyone and removing the waitlist. No invite or account needed. You can [download it now](https://www.superlogical.com/rex/download).

![Rex on a MacBook, with Claude Code, Vite and a deploy in three panes.](https://www.superlogical.com/updates/rex-available-to-everyone/MacBook@2x.webp)

![Rex on an iPhone, listing the sessions on two servers, Studio and staging-1.](https://www.superlogical.com/HeroiPhone@4x.webp)

We call Rex a “magical” terminal because it combines a terminal frontend with a powerful multiplexer backend. It's the first milestone on our journey to build a multiplexer for all work.

## Two months in beta

We started public testing on 5 October. Since then we've sent invitations to just under 140,000 people who signed up for early access. Before that, about 50 people had been using Rex every day in private for months. We knew a bigger audience would find new edge cases, and it did. Your bug reports and feature requests led to hundreds of improvements. Thank you to everyone who tried Rex early and took the time to tell us what was broken or missing. Rex is much better because of you.

Rex is now a daily driver for tens of thousands of people. It's stable, and it's time to let everyone in.

## What is available

**Rex for macOS.** Our flagship native app runs its own Rex server and can also connect to any other Rex server. It can replace your current terminal or multiplexer setup straight away.

**Rex for iPhone, iPhone Duo and iPad.** Connect to any Rex server from your phone or tablet to check on a long-running job or answer an agent that's waiting on you.

**Rex Server for Linux, Windows and FreeBSD.** Run Rex on the machines where your work happens, like a dev box, a build server or a homelab, and connect to them from the Mac app over SSH or Tailscale.

## A beautiful, native terminal

Rex for macOS, like all our clients, is built to feel native to its platform. Splits, tabs and transitions animate smoothly. It's built for speed, so every keystroke lands instantly, however much output is streaming. A command palette puts every action a few keystrokes away, and deep integrations with macOS tie it into the rest of your Mac. Make it yours with custom keybindings and 41 built-in themes.

And when you're juggling a dozen processes at once, Activity Mode groups them into working, waiting on you and done, with rich notifications, so a blocked agent never goes unnoticed.

## Make any machine feel like localhost

We've been particularly focused on making any machine connected to Rex feel local. Your sessions run on a Rex server, so they keep going when you disconnect, and any device picks them up right where they are. After a server update, a crash or a reboot, your editor, REPL or agent comes back exactly where it left off.

![Rex on an iPhone Duo, with the list of sessions beside a Claude Code session.](https://www.superlogical.com/updates/rex-available-to-everyone/iPhoneDuo@2x.webp)

![Rex on an iPad, with Claude Code, Vite and a deploy in three panes.](https://www.superlogical.com/updates/rex-available-to-everyone/iPad@2x.webp)

Our custom protocol is built for multiplexing from the ground up, to keep latency low. Connect over SSH, Unix sockets or Tailscale. You can copy text or images on one machine and paste on any other.

## Built to be driven by agents and scripts

Rex is a terminal your agents and scripts can drive. The Rex CLI allows low level access to all sorts of terminal interaction, such as starting a command in a new pane on any host, waiting for it to finish, reading its screen and scrollback, typing into it and streaming every event as it happens.

```
$ rex run --label tests --split=below -- make test
$ rex wait tests; echo $?
$ rex capture -b tests | grep -- '--- FAIL'
```

Chain these into your own workflows from a shell script, or from Lua with `rex do`. Programs can also tell Rex when they're working, waiting on you or done, through open protocols. That means proper APIs instead of screen scraping.

## What it costs

Nothing. Rex is free and always will be. You don't need an account. You can self-host it.

Your work stays yours. Rex has no telemetry, no analytics and no tracking of any kind. We can't see your sessions, your commands or your output, and we don't collect anything about how you use the app.

## What is next

Rex for Windows is still in alpha. It comes with its own client and server, and it's a native app built for Windows, not a port of the Mac version. It's moving quickly towards beta, and we expect a public release early in 2027.

In the new year we'll also focus on building out a native Linux client, with the same fit and finish you'd expect from us.

We'll share more about our roadmap in the new year. It's going to be a big year for Rex and Superlogical.

- ![](https://www.superlogical.com/Icon@3x.webp)

  macOS

  Requires macOS 15 or later

- ![](https://www.superlogical.com/Icon@3x.webp)

  iOS

  iPhone and iPad, iOS 18 or later

- Servers

  Linux, FreeBSD and Windows

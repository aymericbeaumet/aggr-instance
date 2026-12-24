---
title: The Death of Human Code Review? — Greptile CEO Daksh Gupta
link: https://latent.space/p/greptile/
source: latent-space
published: 2026-12-24T19:22:22Z
updated: 2026-12-24T19:22:22Z
first_seen: 2026-12-24T22:44:51.721847881Z
authors:
- Latent.Space
summary: Greptile’s customers gave the bot permission to merge pull requests before Greptile did. The people who built it knew all the ways it could be wrong. If you can, watch the annotated episode on YouTube to...
content: extracted
html: 2026-12-24-the-death-of-human-code-review-greptile-ceo-daksh-gupta.html
remote_preview:
  url: https://i.ytimg.com/vi/-qR0XiuQCDo/maxresdefault.jpg
extra:
  audio_type: audio/mpeg
  audio_url: https://podcasts.beehiiv.com/3967c1f2-cb97-4eb0-a5c0-21a1d2579408/01a15fdf-0e93-7e1a-880d-d73752a1f915/01a2a96e-0c78-7dbf-8d94-cdecf3eb5d89/01a2a96e-0e36-70dd-b626-8d8d70923380.mp3
  duration_seconds: 5092
  thumbnail: https://i.ytimg.com/vi/-qR0XiuQCDo/maxresdefault.jpg
---

Greptile’s customers gave the bot permission to merge pull requests before Greptile did. The people who built it knew all the ways it could be wrong.

If you can, [watch the annotated episode on YouTube](https://www.youtube.com/watch?v=-qR0XiuQCDo) to see Daksh’s slides, the review comments and Greptile’s flash mob at AI Engineer World’s Fair.

We sat down with [Daksh Gupta (@dakshgup)](https://x.com/dakshgup), cofounder and CEO of [Greptile](https://x.com/greptile), to ask which changes he’d let through today. His answer depends a lot on whether the diff touches billing.

**The first review bot was a customer project**

In the summer of 2024, a developer at a London medtech company used Greptile’s API to review PRs. By the end of the year, review bots accounted for most of the API usage. Then customers started wiring the reviewer back into their coding agents. Greptile would flag a bug, the agent would push a fix, and Greptile would check again. After watching customers build that loop, the team shipped it as **Grep Loop**.

**What does a bad comment cost?**

A human can roll their eyes at a nitpick and move on. An agent might dutifully rewrite working code. That changes how you’d score a reviewer.

- **Precision.** How many of those suggestions were worth acting on?

- **Recall.** If you turn down reasoning to get an $8 review down to 50 cents, which bugs slip through?

- **Independence.** Will a second agent catch the mistake the first one made?

Since we recorded, Greptile [released v6](https://www.greptile.com/blog/greptile-v6). On its own [Validation Bench](https://validationbench.com/), Greptile reports that the $1 Base review caught 69.8% of severe and critical bugs. We cover the new numbers in the intro.

**Further reading** · [How to Build a Code Review Agent](https://www.greptile.com/blog/how-to-build-a-code-review-agent) · [Greptile’s $50M Series B](https://www.greptile.com/blog/series-b) · [How to Kill the Code Review](https://latent.space/p/reviews-dead/)

Thanks to our sponsor [GiveDirectly](https://givedirectly.org/), which sends cash directly to families living in poverty so they can decide how to use it.

**Chapters**

00:00 Cold open\
00:44 Greptile v6 and Validation Bench\
02:25 GiveDirectly · sponsor\
03:57 Daksh Gupta on validating code\
05:23 Independent review\
08:11 Precision & cost\
10:28 What counts as a bug?\
12:01 The first prototype\
14:36 The customer pivot\
18:14 Finding pull\
22:48 Benchmark’s bet\
27:57 Picking a winner\
32:29 The agent rewrite\
37:40 Codebase context\
40:44 A semantic cache\
44:08 Tools for agents\
46:20 Build vs. buy\
49:39 Measuring quality\
53:06 Competing with labs\
55:43 Buying inference\
58:51 Pricing & auto-merge\
1:01:34 Author intent\
1:04:21 Series B\
1:06:41 Scaling engineering\
1:10:36 Teams of agents\
1:13:28 Grep Loop\
1:15:21 Software factories\
1:17:33 Security checks\
1:19:02 Making work fun\
1:21:46 Beyond coding

Thanks for reading

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)

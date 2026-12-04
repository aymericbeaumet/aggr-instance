---
title: Deep Dive on Grok Bot 1.0 — Lauren Tan & Matt Palmer, SpaceXSI
link: https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/
source: latent-space
published: 2026-12-04T04:16:07Z
updated: 2026-12-04T04:16:07Z
first_seen: 2026-12-04T09:54:19.302527607Z
authors:
- Latent.Space
summary: When Matt Palmer (@mattyp) ( https://x.com/mattyp ) joined Cursor, he set himself a small onboarding challenge. How much could he learn without Slacking his new manager, Lee Robinson? He gave an early Grok Bot access to the team’s knowledge bases and s...
content: extracted
html: 2026-12-04-deep-dive-on-grok-bot-1-0-lauren-tan-matt-palmer-spacexsi.html
remote_preview:
  url: https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80,width=384/uploads/asset/file/55150236-586b-4beb-805b-6294b6b1cde6/grok-bot-1-0-beehiiv-cover.jpg?t=1796358755
extra:
  audio_type: audio/mpeg
  audio_url: https://podcasts.beehiiv.com/3967c1f2-cb97-4eb0-a5c0-21a1d2579408/01a15fdf-0e93-7e1a-880d-d73752a1f915/01a23f3d-c179-7886-a294-334b61bfce00/01a23f43-3817-70bb-b3fd-bd5fb7d75aeb.mp3
  duration_seconds: 3760
  thumbnail: https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80,width=384/uploads/asset/file/55150236-586b-4beb-805b-6294b6b1cde6/grok-bot-1-0-beehiiv-cover.jpg?t=1796358755
---

[← The conversations](https://latent.space/podcasts/) Latent Space Podcast

When Matt Palmer (@mattyp) ( https://x.com/mattyp ) joined Cursor, he set himself a small onboarding challenge. How much could he learn without Slacking his new manager, Lee Robinson? He gave an early Grok Bot access to the team’s knowledge bases and s...

Listen to this conversation 63 min

[Read transcript](https://rss.beehiiv.com/podcasts/transcriptions/01a23f49-35b8-7e4b-966e-e7154afe9eb1.vtt)

When [Matt Palmer (@mattyp)](https://x.com/mattyp) joined Cursor, he set himself a small onboarding challenge. How much could he learn without Slacking his new manager, Lee Robinson? He gave an early Grok Bot access to the team’s knowledge bases and started asking it the questions he would normally ask a coworker. A surprising amount of the answer was already in Slack.

That’s the easiest way into this episode. The more interesting question is what happens when the same bot joins a Slack thread with your coworkers, comes to a meeting, and can pick up the work afterward. We sat down with Matt and [Lauren Tan (@poteto)](https://x.com/poteto) at AI Engineer CODE to see how far they’ve pushed that idea in [Grok Bot 1.0](https://grok.com/news/grok-bot-1-0).

If you can watch, [see the annotated video on YouTube](https://youtu.be/wyM8cSv85hk) for the meeting demo, Matt’s changelog clips, and the original charts from Lauren’s talk.

**A bot gets a seat in the meeting**

Lauren gives an example from client engineering. Say she’s working on performance and misses a meeting where someone proposes a speedup. A bot sitting in on the call can pick up the idea, recognize why it matters to her work, and bring it back to her. That last step is what makes the meeting demo worth watching. Once you know what a person is working on, you have a reason to pay attention to one sentence in a 45-minute meeting.

Matt takes it a step further. One bot can look for feedback on X and hand it to a second bot that kicks off cloud coding agents in Cursor Projects. The handoff matters because the bot can go from answering a question to assigning a piece of work in the tools the team already uses.

**What do you do with 11,000 pull requests?**

Lauren’s team merged about 11,000 PRs in October. She estimates that less than a fifth went toward new features. Most of the work went into bugs, polish, reliability, and speed. Her [CODE talk](https://youtu.be/O_zcc6Xl12g?t=812) shows the volume alongside the revert rate and app-performance measurements. Those are the numbers I’d want to see before getting excited about the PR count on its own.

**In the episode**

- 11,000 merged PRs in a month and the revert rate behind the number

- What a bot can do after joining your Slack thread or team call

- Why a skill should restate the task before it gets to work

- Blind comparisons and rubrics for grading agent skills

- What the harness still owns as the models get better

- What a dedicated computer gives an always-on agent

- How real workflows become Grok Bot changelog videos

Thanks to [Jira from Atlassian](https://jira.dev) for supporting this episode.

[Grok Bot 1.0](https://grok.com/news/grok-bot-1-0) · [Lauren’s AI Engineer CODE talk](https://youtu.be/O_zcc6Xl12g) · [Matt and Sarah on developer videos](https://dx.tips/video)

0:00 Cold open\
0:20 Grok Bot’s road to 1.0\
4:30 Meet Lauren Tan and Matt Palmer\
7:20 Team Bots in Slack\
11:32 The Grok Bot changelogs\
13:57 A bot joins the call\
15:27 11,000 pull requests and the revert rate\
17:22 Making a skill restate the task\
24:20 Optimizing skills with SkillOpt\
26:56 Blind comparisons and skill evals\
31:32 What the harness owns\
34:25 Two bots and one pull request\
44:00 A bot with its own computer\
58:08 Rebuilding Cursor on Dune\
1:01:10 How feedback reaches the team

Thanks for reading

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)

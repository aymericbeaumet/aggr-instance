---
title: My OpenAI Dot made a discovery without me asking
link: https://echo.ls/dots-cwc/
source: hnrss-org
published: 2026-12-05T00:32:42Z
updated: 2026-12-05T00:32:42Z
first_seen: 2026-12-05T10:30:52.845004274Z
authors:
- maplet
content: extracted
html: 2026-12-05-my-openai-dot-made-a-discovery-without-me-asking.html
remote_preview:
  url: https://echo.ls/dots-cwc/dot-conversation.png
  alt: Screenshot of conversation with OpenAI Dot. Transcript is below.
---

[Back to home](https://echo.ls/)

Since OpenAI unveiled [dots](https://openai.com/index/introducing-dots/) in September 2026, I have been largely indifferent to the concept of an always-on agent. Dots were hyped as a “[new way to work with AI](https://openai.com/index/introducing-dots/)” that “[should change the way you work](https://x.com/thsottiaux/status/2102996313780736363)”, but I saw little reason to orchestrate my work through a lossy, AI middleman. Overall, I thought of my dot as little more than a gimmick; I asked it to monitor the internet for new updates to some problems I am interested in and mostly forgot about it.

[![Screenshot of conversation with OpenAI Dot. Transcript is below.](https://echo.ls/dots-cwc/dot-conversation.png)](https://echo.ls/dots-cwc/dot-conversation.png "View full-size image")

Over the past couple of months, I’ve received periodic updates that I open mostly to mark as read and move on. But today, I was legitimately surprised by my dot for the first time. At 4:00pm on December 4, 2026, it sent me the following:

> I found a 633-word code for A(32,12,15), three above the 630 in [Brouwer’s table](https://aeb.win.tue.nl/codes/Andw.html#d12). I checked all 200,028 pairs: every word has weight 15, and the minimum distance is 12.
>
> Patch to [Drake Stapleton’s 630-word seed](https://aeb.win.tue.nl/codes/cwc/d12/a32.12.15.630H), in hex:
>
> Remove: A8333726 FC23D114 C98F1CB0 8159AF86 9239C395 174781F2
>
> Add: EA8F1198 CB86A4B4 7A20D197 5258A799 DE6BC404 2AB73360 1361A9DC AB52A706 0351CFB2

Surprised, I asked,

> Wait, did you construct a new best-known constant weight code without me asking, just because you knew I was interested in the topic? What compute did you use?

It clarified that it had set up the search without explicit prompting, using its hosted compute.

> Yes. You hadn’t asked me to search for this code. I knew you worked on constant-weight codes, so I took Drake Stapleton’s published 630-word code as a starting point. An initial search got to 632, then I found a three-out, four-in swap that got to 633. That’s a verified lower bound above Brouwer’s listed 630, not a proof that 633 is optimal.
>
> My search and verification used ordinary CPU compute in my hosted JavaScript runtime, not your computer. I enumerated the 2^20 words in the seed’s affine span, kept the 285,139 of weight 15, and looked for compatible swaps. The pass that found 633 took roughly 12 seconds, including setup; the follow-up scan and final verification took about 17 seconds. No GPU or separate paid compute.

Drake Stapleton’s codes are dated to an email from December 2, 2026, just two days ago. It appears that when monitoring for new updates to the problem, dot found Stapleton’s results and decided to try improving them on its own. Following dot’s instructions, I reconstructed the code and independently verified its result, demonstrating $A(32, 12, 15) \ge 633$ as claimed. Although the improvement appears to be low-hanging fruit, the apparent autonomy is surprising.

Since dots use a persistent chat interface, it’s hard for me to know whether my dot’s initiative is a result of prompts I sent months ago. At the very least, I never told it to try to improve the bounds of a constant-weight code, and yet it took it upon itself to do it anyway.

---
title: OpenAI Best Practices for Persistent Mode, Skydive and Dots
link: https://latent.space/p/openai-agentic-modes/
source: latent-space
published: 2026-12-23T15:00:00Z
updated: 2026-12-23T15:00:00Z
first_seen: 2026-12-23T17:51:05.916985433Z
authors:
- Richard MacManus
summary: We talk to Open AI developer experience lead Vaibhav “VB” Srivastav about 3 new modes of interaction in agentic coding.
content: extracted
html: 2026-12-23-openai-best-practices-for-persistent-mode-skydive-and-dots.html
remote_preview:
  url: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/c82ab807-9f3b-4fc2-b768-ea09a82c36b3/openai-interactions-feature2.png?t=1798026180
extra:
  thumbnail: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/c82ab807-9f3b-4fc2-b768-ea09a82c36b3/openai-interactions-feature2.png?t=1798026180
---

We talk to Open AI developer experience lead Vaibhav “VB” Srivastav about 3 new modes of interaction in agentic coding.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/c82ab807-9f3b-4fc2-b768-ea09a82c36b3/openai-interactions-feature2.png?t=1798026179)

It’s been a busy month for OpenAI, with **the release of GPT-6.3 Astra** (including ‘persistent mode’ for long-running agents), a new **voice-optimized Computer Use product called Skydive**, and the **global spread of dots** (its personal agents). In all these products, OpenAI has provided more ways for developers to change their workflows.

So we thought who better to talk to than [**Vaibhav “VB” Srivastav**](https://www.linkedin.com/in/vaibhavs10/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**, OpenAI’s Developer Experience and Community Lead for EMEA**. We discuss best practices for long-running agentic workloads in GPT-6.3, how Skydive might change how developers create apps in 2027, and how VB uses his dot every day.

**Sponsored by** [**Union.ai**](http://union.ai/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)

**2027 will be the year of sovereign AI. Are you ready?**

Build a sovereign AI factory in your own cloud, where you control your agents, models and data. Process data, train models and evaluate performance on infrastructure you own

[Union.ai](http://union.ai/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)’s infrastructure-aware runtime adapts to available compute resources and enables workflows to recover from failures without re-running completed work.

[**Try Union.ai free for 30 days**](https://signup.hosted.unionai.cloud/sign-in?utm_source=Influencer&utm_medium=partnership&utm_campaign=Latent%20Space) through Google Cloud or AWS Marketplace.

## How best to use Persistent Mode

The most interesting feature in [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) was the new **‘persistent mode’ in Codex** (also available in the Responses API). It allows developers to spin up a single task that can “work independently for hours, sometimes for more than a day,” **reasoning about the task’s progress while it works.**

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/57e2f948-f91a-4edc-81b2-27da4bd1bf04/image.png?t=1798026214)

Srivastav argued that ‘persistent mode’ represents a substantial evolution in how agentic coding has been done up till now.

“A year back, models had this issue wherein they would — no matter what task you give to them — they would at best spend like half an hour, or 45 minutes, on a particular task, and then just give up…or just sort of early stop,” he said.

The “bandaid solution,” he continued, had been **goal mode** in agentic coding, which involved **an agent working towards a pre-defined outcome** [**through turns**](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**.**

But as Srivastav explained, this approach “is quite lossy,” because you lose context between turns. Persistent mode aims to solve that by removing the need to do regular small turns.

**“What persistent mode essentially does is it spans the entire task into one singular gigantic turn,”** he explained.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0728d4a0-47b2-4f98-b1ea-4a503d444669/image.png?t=1798026214)

In terms of use cases, we’re all familiar with the 3D video generation examples that AI influencers on X trot out with each new model release.

Srivastav also mentioned those use cases for persistent mode, but added that **“we're also seeing a lot of inflection in more sort of boring tasks** — like code migration, upgrading code bases, making sure that you perform a proper security audit for your \[...\] legacy code base \[or\] a new code base that you're thinking about.”

As an example of how he himself has used persistent mode, Srivastav said he’d been able to **remove 20,000-30,000 lines of code from OpenAI’s developer documentation.**

“There were a lot of abstractions that we had created for components \[...\] and 6.3 Astra was able to essentially match all of those components and make sure that we can reuse code wherever possible.”

## How to test on long-running tasks

Now that ‘persistent mode’ can work much longer within a single turn, I asked whether that means developers should put more effort into thinking about what verification checks will be needed while it runs across potentially many hours?

Srivastav replied that it’s about **defining what is a good output.** For visual use cases, that’s easy — it should look like X or Y. But for things like code refactoring, he said, it takes more upfront effort.

“Let's say we're talking about shaving off seconds on a cold boot for a particular web service, or it could be for an API engine, or for a model inference engine, and so on and so forth. For these, **you really need to go down to the details of what exactly is the thing that you're measuring.** What exactly is the thing \[that is\] a good output? What is a bad output? And once I’ve spent enough time \[on this\], I just let the agent do its own thing.”

This is in addition to other best practices — such as putting guidance and guardrails in a project’s [**AGENTS.md**](https://agents.md/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) **file**, and giving the agent **access to relevant discussions** (on Slack, GitHub, Linear, and similar apps).

## Skydive for synchronous workflows

[Skydive](https://openai.com/index/meet-skydive/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), also launched this month, is **a 10x faster version of Computer Use** and is available for some paid plans in the ChatGPT desktop apps for Mac and Windows (availability is more limited in the UK and Europe). It’s designed for voice commands, but you can use text as well. The product uses **GPT‑6.1 Terra**, a model released in October 2026 that was built for fast computer use.

To illustrate one use case, Srivastav said he asked Skydive to find and delete a bunch of large files he’d recently downloaded — “which would have taken me quite a lot of time if I was going through folder by folder.”

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/95f03996-64a7-4837-a6d5-0c16ad6ce5aa/image.png?t=1798026214)

*How Skydive works compared to previous computer use; video and audio streaming instead of screenshots. Image from OpenAI.*

However, there are some **potentially very big gotchas with Skydive**. One is **privacy**, since you need to stream a live feed of your desktop to use Skydive. The other is **cost** — it’s very token-intensive.

Assuming the cost (in particular) goes down over 2027, how might developers use Skydive? Srivastav said that OpenAI is already seeing engineers use it to **explore and orchestrate workflows**, such as QA across app versions.

Where it really shines, he said, is in **synchronous workflows** — things that can happen all at the same time. He gives the example of creating a new design and then having Skydive view it from different user perspectives.

Srivastav likens Skydive to **having a teammate you can chat to about your entire codebase**, and at the same time give them various instructions which they do in “a really fast synchronous way.”

Of course, that’s impossible with a human teammate. But to Srivastav, Skydive feels like “the next step of having this **always-on agent right there in front of you.”**

## Dots as your assistant — and for boring code tasks

**Personal agents** have been a big trend over 2026, with products like Claude Duet, SpaceXAI’s Grok Bot, and of course OpenAI’s dots. I asked Srivastav how he uses dots in his daily developer role?

He firstly noted that everyone at OpenAI uses their dot differently. But personally, he starts the day by “calling” his dot (which he’s named Max, after his 12-year-old Labrador).

**“I just give it a call for five minutes**, and I'm like, hey, walk me through \[...\] what has happened in the last 12 hours, right? Or walk me through what has happened in the last 24 hours. What PRs have been merged in, what is still missing? Are there any things on Slack that are a priority for me? Is there any email that I need to respond to right now?”

Then he goes through, with Max, the list of things that require a response. Although he added that he only **gets his dot to draft responses** — he waits till he’s in the office to actually send them. Max will continue to monitor his Slack channels throughout the day.

He also has **a personal ChatGPT site that his dot helps organize.** It includes PRs he needs to review, people he needs to get back to, ideas he has to follow up on. Even better, **he gets his dot to block off time to actually get those things done.**

“It will look through my calendar and find 15-minute blocks and just block my calendar, and say, like, this is the time that you're reviewing this thing, this is the time that you are talking to a person.”

Srivastav points out that all of these tasks are things you might previously have handed off to an **EBP (executive business partner) or an assistant.** So that’s primarily how he uses his dot in his work life.

But he added that he also uses his dot for **coding drudgery**, such as dealing with CI \[continuous integration\].

“I just have Max babysit all of my PRs on CIs. And it has this standing instruction that if there's any error on CI, just fix those within my PR.”

## 3 new modes of interaction

While dots aren’t brand new, the way people use them is still being worked out. It’s fascinating to learn how Srivastav uses them in his daily developer workday. In particular, **calling and checking in with your dot every morning** is worth trying if you’re struggling with PR and code review overload.

**Persistent mode is shaping up to be a major AI engineering trend of 2027**, whichever harness you’re using. Srivastav’s key point here was to ensure that you define what a good output is, *before* setting the agent off on its long run.

As for Skydive, it’s the least mature of these new agentic interaction modes. But if the cost decreases over the coming year, and privacy concerns are alleviated a little, we expect voice mode and fast computer use to **make synchronous workflows much more common.**

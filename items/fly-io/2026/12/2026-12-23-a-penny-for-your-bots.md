---
title: A Penny for Your Bots
link: https://fly.io/blog/a-penny-for-your-bots/
source: fly-io
published: 2026-12-23T00:00:00Z
updated: 2026-12-23T20:51:32Z
first_seen: 2026-12-23T22:48:37.762340747Z
content: extracted
html: 2026-12-23-a-penny-for-your-bots.html
remote_preview:
  url: https://fly.io/blog/a-penny-for-your-bots/assets/pricing-banner-blog.webp
  alt: Coins drop into a slot in a smiling purple hot air balloon as a yellow sports car and a flock of winged, beaked servers pass through the clouds
extra:
  thumbnail: https://fly.io/blog/a-penny-for-your-bots/assets/pricing-banner-blog.webp
---

Author

![Daniel Botha](https://fly.io/static/images/danielb.webp)

Name

Daniel Botha

![Coins drop into a slot in a smiling purple hot air balloon as a yellow sports car and a flock of winged, beaked servers pass through the clouds](https://fly.io/blog/a-penny-for-your-bots/assets/pricing-banner-blog.webp)\
 Image by [Annie Ruygt](https://annieruygtillustration.com/)

If you’re reading this, chances are great that you’re building something that we think you should build on a Sprite. Fly.io people are now running our company and personal projects on Sprites 2 and—yeah, we’re marking our own homework here—we think they’re fun. Of course, many of you are out there trying to build businesses that, you know, make money. We checked with our Finance Guy and he confirmed that expensive infra doesn’t help. So, it’s high time we had the money talk: what does a bill actually look like when you run some of the workloads that have become the bread and butter of devs in our strange but exciting agent-first world on Sprites?

While it’s true that you can build literally anything on a Sprite, the workloads they’re designed for tend to have one requirement in common: everyone gets their own computer. A Sprite *is* that computer: one per agent, per user, or even per sketchy file some stranger uploads. Each Sprite goes to sleep when it’s idle, keeps its files exactly where you left them, and charges you for the resources it actually uses. That only works if spinning up another computer is so cheap that you don’t really have to think about it. On Sprites (whew), it is.

Let’s do the math on 6 actual use cases:

## Your Sprites Bill in Four Lines

| Item         | Rate                  | Billed On                             |
| ------------ | --------------------- | ------------------------------------- |
| CPU          | $0.0385 per CPU-hour  | CPU time the Sprite used              |
| Memory       | $0.021875 per GB-hour | memory the Sprite is holding          |
| Disk, awake  | $0.50 per GB-month    | data in use while the Sprite is awake |
| Disk, asleep | $0.02 per GB-month    | data you’ve written, at rest          |

A standard Sprite is born with 8 CPUs and 8 GB unless you ask for something else. It can go up to 16 CPUs and 32 GB, but above 16 GB, memory is billed on what you requested.

Before we get into the nitty gritty: everyone below is using the same standard Sprite. Nobody picks a size, because you don’t have to. You pay for the resources your Sprite actually uses, not what you’ve reserved. (Also: when your agent is waiting on a model, you pay for the memory it’s holding, but an idle CPU costs you nothing.) So we’ll try to mention what costs might realistically look like for each use case, alongside what they would be if each Sprite was using every resource at its disposal for the same period.

One more thing before the bills: storage requests are also charged for. Whenever a Sprite writes to its object storage, or lists what’s in there, that’s a request. A dollar buys you 200,000 of ‘em. How many you’ll make depends on how your workload uses its disk, so we’ve left them out of the bills below.

## Strong, Independent Agents: $1.03

Meet Dario. He maintains the booking system for a chain of dog groomers. Maintains is a strong word though, because it’s three major versions behind on its framework, and no one has been brave enough to touch it in four years. One Saturday morning, Dario creates a Sprite, clones the repo, takes a checkpoint, double-checks that he has taken a checkpoint, then tells an agent to do the upgrade and not come back until the tests pass.

Dario goes about his day. Around hour two, his agent “fixes” a failing migration by dropping the development database. Meh, Dario exclaims, and restores the checkpoint. It starts over. Six hours after Dario first set it loose, the suite is green. Between the agent, the test runner and the database, let’s say two CPUs were busy and 4 GB was held for all six of those hours.

| Line      | What Was Used                   | Cost      |
| --------- | ------------------------------- | --------- |
| CPU       | 2 CPUs busy × 6 hours × $0.0385 | $0.46     |
| Memory    | 4 GB held × 6 hours × $0.021875 | $0.53     |
| Disk      | 10 GB awake for 6 hours         | $0.04     |
| **Total** |                                 | **$1.03** |

For clarity, if all eight CPUs were pegged and the memory was filled for six hours straight, the bill would have been $2.94. Dario doesn’t have to remember to pause anything, because the Sprite knows when it’s bedtime.

(FYI: [The Free plan](https://fly.io/pricing/ "") includes $5 of usage a month, which would cover Dario’s whole upgrade four times over.)

## Build Everything on Its Own Computer: $6 a Month (for 30)

How many computers is too many computers? Trick question, there’s no such thing. Everyone at Fly.io builds everything in a Sprite because it makes context switching between whole projects feel like changing tabs. Give each project its own runtime versions, its own database, its own ports and its own half-finished branch. Nothing is shared, and everything stays exactly where you left it, even if you take extended leave.

Sam is a freelancer who remembers when he had years of client projects sitting on his MacBook Air. Now all thirty are sitting in dormant Sprites, about 10 GB apiece. When (not if) a client he hasn’t heard from in half a decade sends an email asking for a small change to that thing he built for them, he doesn’t flinch. He wakes up that Sprite.

It is exactly as it was when he shipped that unbilled UI change in anger: ports mapped, DB populated, warts and all.

| Line                               | What Was Used                                               | Cost          |
| ---------------------------------- | ----------------------------------------------------------- | ------------- |
| Thirty Sprites asleep              | 300 GB × $0.02 per GB-month                                 | $6.00 a month |
| One of them awake for an afternoon | 3 hours with all 8 CPUs pegged and 8 GB full, plus its disk | $1.47         |

So six dollars a month to keep all thirty, safe in their own sleeping Sprites.

## Build and Test Where the Agent Works: 17 Cents a Build

Mark works on a C++ codebase where a clean build and the full test suite take twenty minutes on eight cores. He remembers when his agent made changes in one box and then had to ship them to some convoluted CI dance happening elsewhere. But that’s in the past. Now, his agent works in a Sprite, so when it makes a change, it runs the build and the suite right there, reads what failed, fixes it and runs them again. Nothing gets pushed to a branch to wait for a runner.

Builds are among the job types that will get a Sprite running flat out. They’ll take every core you have and ask for more. So let’s say the agent gets through a dozen a day. That’s four hours with all eight cores pegged.

| Line      | What Was Used              | Cost      |
| --------- | -------------------------- | --------- |
| CPU       | 8 CPUs × 4 hours × $0.0385 | $1.23     |
| Memory    | 8 GB × 4 hours × $0.021875 | $0.70     |
| Disk      | 25 GB awake for 4 hours    | $0.07     |
| **Total** |                            | **$2.00** |

Mark’s looking at two dollars for a dozen builds, or about 17 cents each. He also doesn’t need to mess around with sizing throughout this process, because he’s only paying for what the Sprite is actually using at any point.

## Robot Night Shift: $15.08 a Night

Jensen has 400 test files to port off a test framework that was deprecated four years ago. Naturally, he’s also on the kind of deadline that breeds mistakes. On Friday evening he fires up ten agents, each in its own Sprite with its own clone. Inside an eleventh Sprite is an orchestrator that hands out the files and collects the branches.

Jensen doesn’t have money to burn and he is handing 11 agents an open-ended task. So he sets a spend limit on every Sprite with `fly sprites spend-limit set`. Now, when a Sprite reaches that limit, it stops. Let’s say each of the eleven agents keeps two CPUs busy and holds 4 GB for eight hours, until morning.

| Line      | What Was Used                                | Cost       |
| --------- | -------------------------------------------- | ---------- |
| CPU       | 11 Sprites × 2 CPUs busy × 8 hours × $0.0385 | $6.78      |
| Memory    | 11 Sprites × 4 GB held × 8 hours × $0.021875 | $7.70      |
| Disk      | 11 Sprites × 10 GB awake for 8 hours         | $0.60      |
| **Total** |                                              | **$15.08** |

Again, if his agents did something weird enough to peg all eight CPUs the whole night, Jensen’s bill would have been $43.11. The Developer plan runs 100 Sprites at once, so there’s room for eighty-nine more agents before the plan comes into it.

## Run Shady Code: $4.18 for 10,000 Runs

Jeff’s product lets customers write their own Python to clean up their own data. Yes, he knows his product basically just runs code written by strangers, all day. But Jeff sleeps fine, because every script gets its own Sprite, with its own kernel and a network policy that allows the customer’s bucket and nothing else. It has thirty seconds to finish, then it gets the `fly sprites destroy` treatment and is no more.

It’s a normal day for Jeff if this happens 10,000 times. To estimate his cost, let’s say each script pegs one CPU and holds 512 MB for its full thirty seconds.

| Line      | What Was Used                                                    | Cost      |
| --------- | ---------------------------------------------------------------- | --------- |
| CPU       | 10,000 runs × 30 seconds × 1 CPU busy = 83.3 CPU-hours × $0.0385 | $3.21     |
| Memory    | 0.5 GB held × 83.3 hours × $0.021875                             | $0.91     |
| Disk      | 1 GB awake for 83.3 hours                                        | $0.06     |
| **Total** |                                                                  | **$4.18** |

Jeff pays roughly 0.04 of a cent per run, which is far cheaper than therapy.

## Show the Internet What Your Agent Built: $7.63 a Month

Michelle’s agent built the office a lunch-order bot for Slack. She only volunteered to do it because she knows that every Sprite has its own HTTPS URL, so webhooks, OAuth callbacks and bots work without a tunnel, and a request to the URL wakes the Sprite up. Slack needs a public URL to send events to, and the Sprite the agent built it in already has one. So Michelle never had to set up a tunnel or find somewhere to deploy the bot. (The bot posts back to Slack through a [Connector](https://fly.io/sprites/ecosystem/#connectors ""), so it never gets its hands on the actual Slack token.)

Michelle’s team isn’t great at schedules, so her bot is awake for four hours every working day, 88 hours a month, with one CPU busy and 2 GB held. It’s a very hard-working lunch bot, OK?

| Line         | What Was Used                    | Cost      |
| ------------ | -------------------------------- | --------- |
| CPU          | 1 CPU busy × 88 hours × $0.0385  | $3.39     |
| Memory       | 2 GB held × 88 hours × $0.021875 | $3.85     |
| Disk, awake  | 5 GB for 88 hours                | $0.30     |
| Disk, asleep | 5 GB for the rest of the month   | $0.09     |
| **Total**    |                                  | **$7.63** |

## The Six Bills, Side by Side

| Who      | What the Work Used                                | Bill   | If it had pegged all 8 CPUs and 8 GB |
| -------- | ------------------------------------------------- | ------ | ------------------------------------ |
| Dario    | one agent, 2 CPUs and 4 GB, six hours             | $1.03  | $2.94                                |
| Sam      | thirty projects asleep for a month                | $6.00  | $6.00                                |
| Mark     | a dozen 20-minute builds on all 8 CPUs            | $2.00  | $2.00                                |
| Jensen   | eleven Sprites, 2 CPUs and 4 GB each, eight hours | $15.08 | $43.11                               |
| Jeff     | 10,000 thirty-second runs, 1 CPU and 512 MB each  | $4.18  | $40.31                               |
| Michelle | a bot awake 88 hours in a month, 1 CPU and 2 GB   | $7.63  | $42.89                               |

Maybe it’s worth stating in plain English: the last column is the maximum that workload could cost. It’s the price for the same number of hours, but with every Sprite doing as much as a Sprite can do.

## Price your own.

The calculator takes awake hours, average CPUs in use, average RAM in use and storage, and gives you a monthly number without signing up. (When you fill this in, enter the CPU and memory your agents will actually use, even if that’s much less than the server you’d normally rent.)

[Open the calculator. →](https://fly.io/calculator/)

![](https://fly.io/static/images/cta-kitty@2x.webp)

Okay, but those six bills were pretty manageable. Here’s a bonus one, so we can talk about what it looks like when things really scale.

## When Big Bills Look Like Success: $386 a Month

Satya has been a bookkeeper for most of his career, and now he’s shipping an agent that does it for his customers. He decided on a Sprite per customer architecture early on, because he realised scaling is literally just… more Sprites. So each of his 50 customers gets their own agent, with their files and their databases hardware isolated from each other. Every working day, each agent puts in two hours on the books, keeping two CPUs busy and holding 4 GB, with 10 GB on disk. Satya doesn’t have to build sleep/wake orchestration, 'cause Sprites already do that by themselves.

| Line         | What Was Used                                 | Cost        |
| ------------ | --------------------------------------------- | ----------- |
| CPU          | 50 Sprites × 2 CPUs busy × 44 hours × $0.0385 | $169.40     |
| Memory       | 50 Sprites × 4 GB held × 44 hours × $0.021875 | $192.50     |
| Disk, awake  | 50 Sprites × 10 GB for 44 hours               | $15.03      |
| Disk, asleep | 50 Sprites × 10 GB for the rest of the month  | $9.26       |
| **Total**    |                                               | **$386.19** |

That’s $7.72 a customer. What if Satya’s users have suspiciously complex bookkeeping tasks that need a Sprite at full throttle? If every one of those Sprites ran flat out for the same hours, Satya’s infra bill would be $1,086.89. A little under $22 a customer.

Satya will also have the unusual experience of actually being excited about scaling, because nothing is going to have to be reengineered as his product grows.

## When you shouldn’t use a Sprite

Sprites get their price advantage from the hours they spend asleep and the resources they don’t use. If your workload never sleeps and never slows down, you should use a Fly Machine instead. (We make those too, so we promise not to take it personally.)

Wanna see what we mean, math-wise? Say you have a job that keeps two CPUs and 4 GB of memory busy every hour of the month, with 10 GB of disk. On a Sprite, that costs about $125. A Fly Machine that size, with its own dedicated CPUs, is $67.50.

Now say the same job only runs during working hours. The Sprite costs about $30, while a Machine you leave on all month still costs $67.50. For this particular job, the two cost the same at around 13 hours a day.

## There’s a Sprite for That

What we’ve tried to do with Sprites is give you computers that are cheap enough to spin up for anything you need one for, without even questioning if you really need a whole Linux box, or having to remember to power it down. At the same time, we want their costs to be predictable enough to make it possible to reliably budget for longer running, intensive or more conventional workloads. How’d we do?

**Sources.** Every price in this post is a list price as published on December 23, 2026.

- Sprites: [https://fly.io/pricing/](https://fly.io/pricing/ "") , [https://fly.io/sprites/](https://fly.io/sprites/ "") , [https://docs.fly.io/sprites/sprites-2/overview.md](https://docs.fly.io/sprites/sprites-2/overview.md "") , [https://docs.fly.io/sprites/concepts/lifecycle.md](https://docs.fly.io/sprites/concepts/lifecycle.md "")

Previous post ↓

[Raising Agents With Nous Research](https://fly.io/blog/raising-agents-with-nous-research/)

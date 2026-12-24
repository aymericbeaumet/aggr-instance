---
title: The Joy of Missing Out
link: https://luminousmen.com/post/the-joy-of-missing-out/
source: lobste-rs
published: 2026-12-22T05:42:17Z
updated: 2026-12-22T05:42:17Z
first_seen: 2026-12-24T10:52:39.273136431Z
authors:
- luminousmen.com via aggsol
labels:
- philosophy
summary: Comments
content: extracted
html: 2026-12-22-the-joy-of-missing-out.html
remote_preview:
  url: https://iamluminousmen-media.s3.amazonaws.com/static/img/og/the-joy-of-missing-out.png?v=8a208b8a
  alt: The Joy of Missing Out
---

A free post that tells you to unsubscribe. Business is going great

> “There are three Buddhist ways to watch the TV. The first two are, at their essence, only transitionary toward the third way.
>
> The first way is to watch the TV with sound off and only image on, and do so for a week or two. The second is reversed — put on the audio and cut off the visual feed. The third, ultimate Buddhist way of watching TV is to watch it with both sound and image turned off. Eventually, as you keep doing this, you will discover the true nature of television”
>
> — Homo Zapiens, Victor Pelevin

Chasing every trend doesn’t make you a better engineer or, perhaps more importantly, a better person. But it definitely makes you a more distracted engineer and person.

Every week there’s a new model and a new thing you’re supposed to know already, and somebody always says it’s the reason people are getting laid off. LLMs made writing content basically free, so now there’s even more of it — unfortunately the signal to noise ratio didn’t grow with it.

We’re afraid of falling behind and looking incompetent compared to people who seem to have it all figured out. Most of us deal with that fear by constantly checking the feed. But much of what you read becomes outdated almost immediately. So you read it, forget it, and move on. I’d guess you read more now than you did five years ago, but you likely use less of it.

I don’t think this approach works.

## [Urgent Content is Crap](https://luminousmen.com/post/the-joy-of-missing-out/#urgent-content-is-crap)

> “90% of everything is crap”
>
> — Sturgeon’s Law

All media wants views, this blog included (thanks for reading btw!). Content usually falls into two categories: urgent and evergreen. [A vendor post about an engine that’s “16x faster”](https://luminousmen.com/post/benchmaxxing/) is urgent; no one will remember it in a year. But [an explanation of why REPEATABLE READ means three different things across three databases](https://luminousmen.com/post/write-skew-the-anomaly-the-sql-standard-forgot/) is evergreen, and it’ll still be true in five years. Unfortunately, urgent content typically pulls more of the views. If this post were about some ORM benchmark claiming a 5x edge over the incumbent, twice as many people would have read this far.

And we read most of it on the phone, in every spare minute.

> “I used to poop without a phone. Maybe a magazine. \[...\] But it’s like I can’t poop without a phone. \[...\] If we could relegate social media to pooping only, I think we might have hope as a society”
>
> — Ed Helms, *Soul Boom*

Fair point. I used to be able to go to the bathroom without a phone too. God, when was that? Sometimes my parents would even leave a sudoku nearby to help pass the time.

## [Blind Consumption](https://luminousmen.com/post/the-joy-of-missing-out/#blind-consumption)

The internet seems to have an answer for everything, and that’s actually part of the problem. Over the years, I’ve noticed a pattern that bothers me:

> *Why are you using this approach? I don’t know. It was in some article. I don’t know. I copied it from X. I don’t know. I used it in my previous project. I don’t know. Someone told me.*

Early in my career, I never would have posted anything technical online. I used to think that anyone who wrote a blog must really know their stuff. Oh how wrong I was — a lot of technical content online is just crap, potentially this blog as well depending on your perspective. Years of experience, a title, or a salary don’t really prove what someone knows. Anyone can write anything on the internet, and more and more people are getting paid to do it.

So you have a project and you want to do things right, so you go online, and you find:

1. Spam from junior developers who started a blog to make a name for themselves (hey!)
2. Spam from SEO factories selling junior-level wisdom for ad money.
3. Spam from software vendors pushing their product as the answer to everything.
4. Spam from FAANG employees showing off Google-scale solutions to attract talent.

The usual answer to bad writing is better writers.

Thank goodness we hired the best humanities majors to build LLMs, so now we can automate the whole thing. /s

## [Then Who Do You Trust?](https://luminousmen.com/post/the-joy-of-missing-out/#then-who-do-you-trust)

You can’t fully trust senior people, you can’t trust the blogs, and if you’re early in your career, you probably don’t trust yourself yet. Here’s what I’ve learned: trust isn’t all or nothing. As I wrote in [Fundamentals of Trust in Engineering](https://luminousmen.com/post/fundamentals-of-trust-in-engineering/), you trust a tool as far as you can cheaply check it, and as far as you can survive it being wrong. Advice works the same way.

Most of what’s in your feed is cheap to check. A config trick, a “faster” library, a Spark setting someone recommends — you can test most of these in an afternoon on your own data. Remember that “16x faster” engine? In [Benchmaxxing](https://luminousmen.com/post/benchmaxxing/), I looked at it and two other headline numbers. WarpStream’s “40x faster” was just one isolated write call. For a real production cluster, in the same post, it was only two to three times faster. Nobody lied. The title just used the best-looking number.

Models work the same way. Not long ago, I heard some engineers talk about a new model that everyone online was excited about. None of them had tried it yet — the excitement came from Reddit and YouTube. Later, one of them ran a few dozen of his own sessions through it, and on his tasks, it checked code only on the surface and missed bugs that another model caught. Another time, two of them tested a different release on their own sets and got opposite results: one ran 1,200 tests and found it worse than the previous version, while the other found it no dumber, just slower and cheaper. Nobody’s announcement would have told them that. Their own tests did.

Some things can’t be checked in an afternoon, like an architecture choice, a migration, or a career move. For those, you need other people, but pick them based on how they argue, not their title. Good sources show the configuration, tell you what didn’t work, and say “it depends,” explaining what it depends on. If someone only ever shows the win, treat it as marketing, even if it’s true.

### [On Imposter Syndrome](https://luminousmen.com/post/the-joy-of-missing-out/#on-imposter-syndrome)

You don’t trust yourself yet because you haven’t checked much on your own. Borrowed confidence disappears as soon as the person you got it from turns out to be wrong. Confidence you build by checking things yourself stays with you.

## [To Sum It Up](https://luminousmen.com/post/the-joy-of-missing-out/#to-sum-it-up)

In practice, you’ll face problems that no book covered and nobody solved for you first. Reading more won’t prepare you for these things, but checking things before will.

So here’s what I’d do. When something new looks useful, wait a few weeks: if people are still talking about it, it’s probably evergreen, and if not, you saved yourself reading and effort. Block a dozen sites and unsubscribe from a bunch of channels. It costs you almost nothing. Keep two or three sources that show the configuration and tell you what didn’t work, and drop the rest. And leave the phone outside the bathroom. The sudoku is optional.

The holidays are a good time to try it.

So go ahead and skip most of the feed. It’s fine, really. Most of it will be forgotten by next year anyway. Keep the part you actually tested.

---
title: The spectrum between coding and vibe coding
link: https://dmitryfrank.com/articles/ai_for_coding_in_2026
source: hnrss-org
published: 2026-12-04T16:33:53Z
updated: 2026-12-04T16:33:53Z
first_seen: 2026-12-05T01:42:56.675828167Z
authors:
- dimonomid
content: extracted
html: 2026-12-04-the-spectrum-between-coding-and-vibe-coding.html
remote_preview:
  url: https://dmitryfrank.com/_media/feed-icon-28x28.png?t=1441786138&w=28&h=28&tok=7728b3
---

*2026-11-28*

*(In this text I'll be using terms “AI” and “LLM” pretty much interchangeably)*

It's interesting how much the engineering community is split right now.

On one hand, we have very respectable people like Andrej Karpathy, who even in 2025 [said that he doesn't read diffs anymore](https://x.com/karpathy/status/1886192184808149383 "https://x.com/karpathy/status/1886192184808149383") (and he also coined the term “vibe coding”), or Peter Steinberger who [ships the code he doesn't read](https://www.podchemy.com/notes/the-creator-of-clawd-i-ship-code-i-don-t-read-49167722582 "https://www.podchemy.com/notes/the-creator-of-clawd-i-ship-code-i-don-t-read-49167722582"). Or Coinbase CEO even [saying that non-technical teams are now shipping production code](https://www.coinbase.com/blog/building-a-leaner-and-faster-coinbase "https://www.coinbase.com/blog/building-a-leaner-and-faster-coinbase").

On the other hand, there are a lot of anti-AI folks, with the [open-source subreddit issuing an extremely broad anti-AI policy](https://www.reddit.com/r/opensource/comments/1xelcuf/your_tokens_arent_valuable_no_more_ai/ "https://www.reddit.com/r/opensource/comments/1xelcuf/your_tokens_arent_valuable_no_more_ai/") (effectively banning even the Linux kernel, apparently), or this group of people who proudly say that [they write code by hand](https://handcraftedcode.org/ "https://handcraftedcode.org/"). Technical communities like Hacker News, Reddit or Lobsters regularly have heated debates in the comments, where anti-AI folks call their opponents “ignorant” or worse.

So of course I don't expect everyone to agree with me here.

My personal take on that is, shortly: use AI for what it's good at as much as you can, but not more.

Now, let me elaborate.

## Levels of LLM involvement

We need to introduce some vocabulary as a basis for discussion. To use an LLM or not to use an LLM is not black-and-white, and I find it most useful to categorize it roughly like this:

- `vibezero`: No LLM involvement at all. We just pretend it doesn't exist;

- `vibereview`: All code is written manually, but LLM is used to review the code and point out issues (and the human, again, fixes the issues manually);

- `vibetyping`: Most or all the code is written by an LLM, and the human reviews all of it, fully understands it, and owns the design and implementation;

- `vibejunior`: Most or all the code is written by an LLM, the human understands and owns the design, but does not read most of the code;

- `vibefull`: Everything is written by an LLM, the human only checks that it apparently works the way it's intended to work, and has no idea how it's implemented. Doesn't even have to be a technical person.

We shouldn't try to choose one single level for the whole project - depending on which part of the project you're implementing, we should select the most suitable level. For example I tend to go with slightly more vibe on tests for the production code, rather than production code itself.

But with LLMs as of late 2026, for regular churning out of backend or frontend code, I almost never see the point in using anything less than `vibetyping`, i.e. typing the actual code manually. There are exceptions to that rule: some small surgical changes and highly specialized code can deserve to be typed manually. Educational purposes are also a valid case. Surely there are more exceptions too, but they remain exceptions. A year ago I was still typing some code; now I almost don't. An LLM is so much faster, and the practical outcomes of `vibezero` or `vibereview` are no better than those of `vibetyping`, so what's the point. Churning out code is what LLMs are *really* good at, and not using them is just counterproductive.

But LLMs often don't have good taste, and that's the part which we should be very aware of. That's why we often have to stay in `vibetyping`, and only go to `vibejunior` or `vibefull` when we have good reasons to do so.

## Problems with vibejunior or vibefull

LLMs have little strategic thinking on their own (without you helping them), and even if you give them enough context, they don't necessarily take advantage of it. They sometimes come up with the wrong abstractions and tradeoffs. And the wrong abstractions are probably the most dangerous kind of slop, since they undermine all the effort built on top of them. That's the main issue with `vibefull`. I only go with `vibefull` if the cost of tech debt is nearly zero - for some throwaway or otherwise low-priority code.

And even pure `vibejunior` is often too much: in my experience as of 2026, LLMs love to be very diligent about working around some corner cases, and they often fail to step back and see which of these corner cases are totally false, which are not worth the complexity, and which should be fixed by addressing some separate root cause. So if you don't read the code at all, it'll likely overengineer parts which don't need it, and not give enough attention to the actually important parts.

So in the end, proper architecture on many levels is still on us humans, and if you let an LLM design your code without oversight (for the actual production systems which are intended to keep evolving and survive for many years), it will likely accumulate too much tech debt for you too fast.

## My typical working process

First, I decide the vibe level. With everything that I said above, my approach is like this:

- Default to `vibetyping`, and then see if there are reasons to go with more vibe. As mentioned, I almost never go with less vibe than `vibetyping`.

- If it's actual important production code, I often stay on `vibetyping` or maybe slightly above it.

- If it's tests for production code, I often go somewhat closer to `vibejunior` (and I like to verify manually that if I break some important part of the prod code, the vibecoded tests do break too).

- If it's some minor low-priority dev-only tool, it's `vibejunior` to `vibefull`

- If it's some one-off throwaway thing that I need to run once or so, it's often `vibefull`

Then, for `vibetyping` or `vibejunior` or anything in between (which is the most frequent case):

- I think of the design: how would I implement the feature.

- Having a good idea of the design, I do **not** explain it to LLM. Instead, I explain what needs to be done, and ask it to come up with the design on its own, and share it with me.

- Then I compare its design to mine, think of pros and cons of each, and just chat about it with LLM. It might have considered something that I haven't, or vice versa. So we just chat and over time agree on the actual design.

- Once we're both happy with the design, I ask it to implement it. If possible, I also like to teach it how to run the app and try it out with real data or whatever the feature is about - this way the LLM can do part of the testing for me as well.

- Once the code is written, I review it. The attention of my review depends on the vibe level I decided (see the definitions of `vibetyping` and `vibejunior` above), and it also depends on which part I am reviewing: I do review the important parts carefully, but I might just glance over plumbing and other boring parts. Obviously I bring up the issues with the LLM, and it either fixes the code, or, in some cases, convinces me that there are good reasons for its implementation.

- Run the app and test the feature manually.

- Once I'm happy with the code and the behavior, I'm writing a commit message describing the change (I tend to write it myself, see reasons below)

- Having the change committed with the proper message, I start a fresh chat with LLM, preferably a few of them with different models, and ask them to review the commit, usually with no extra context. The idea is that the commit message should give them all the context they need, so if the reviewer (LLM or not) needs to know something, better put it in the commit message instead of explaining that separately.

- Check what the reviewer LLMs found, and if it looks legit to me, copy it to the implementation LLM chat, and if we agree it's legit, ask it to fix it.

- Some final round of testing: maybe test it manually again if there were changes during the review, maybe break some important pieces and verify that the vibecoded tests break as well, etc.

- Submit for the actual human review.

From my experience, with this process, `vibetyping` gives better results in **much** less time, comparing to `vibezero`. So yes: quality goes up, cost goes down. A complete win-win, in my opinion.

And, it's just as good as `vibereview` but, again, in much less time. That's why I almost never go with less vibe than `vibetyping`. Just doesn't make sense.

## LLMs for natural language text

So as you figured, I really don't mind LLMs writing the code for me, but, perhaps ironically, I do **not** like most of the prose they generate: code comments, commit messages, ticket descriptions, etc. Even this article was written 100% manually; I only used an LLM for some limited proofreading (so you can say this article was written using `vibereview`).

The reason I don't like it is that, for example for code comments and commit messages it tends to write long and useless laundry lists of some implementation details, and completely skip the important parts like the reason for the change, rationale of some design decisions, alternatives considered, etc - everything that the code doesn't show and that the reviewer wants to know. So long story short, I tend to write at least the commit messages myself. I do accept many of its code comments, though still often have to edit or rewrite them manually.

It's a small part of the overall work so I don't think it affects the productivity much, but I do hope and believe that LLMs will soon get better on prose as well.

### Development and fun

I've heard people saying that AI takes the fun away from hobby projects or work - tbh I don't feel this way at all. Even before LLMs appeared, the most interesting and intriguing part for me was figuring out the proper design. And once the design is clear and I just need to type it out - I already feel satisfied, and I'm bored by actually typing it, especially if it involves a lot of boilerplate code with unfamiliar libraries and tools. So AI takes away exactly the boring part, leaving me to do the fun and important part.

### How much time is actually saved by LLMs

From my experience, in the corporate context, the savings are very noticeable, but they are somewhat limited by the non-coding part of the work, which engineers need to do a lot of: communication, tickets, PRDs, deploying, responding to incidents etc etc - these parts are less supercharged by LLMs, and every context switch also has a cost. It's hard to put a hard number on it, but it's definitely smaller than for hobby projects:

For hobby projects, where you only implement things without the corporate overhead, the productivity boost is, in my opinion, immense.

For example, I originally implemented the bare version of [Montray](https://dmitryfrank.com/projects/montray/article "https://dmitryfrank.com/projects/montray/article") back in 2021, so 5 years ago: it didn't have much of a UI; only the minimal background service and tray icon were implemented, which is barely what I needed to solve the problem I had. From the beginning I had an idea to polish it and to make it public, but I knew that it would take me like 15-20 full working days, so 7.5 - 10 weekends assuming I don't do anything else on these weekends, which is just too much of a cost for a personal project. I knew that because e.g. [Geekmarks](https://dmitryfrank.com/projects/geekmarks/article "https://dmitryfrank.com/projects/geekmarks/article") took me half a year of working most of my weekends. I got it done eventually but it was too much.

So I just sat on the unfinished Montray for years and kept using it just for myself. But then the LLM reduced the implementation cost from 15-20 days to just 2-4 days (using a combination of `vibetyping` and `vibejunior`), so about 6 times faster in this particular case. That's what finally allowed me to finish and publish it. So it's the difference between not being able to do the thing at all, and actually being able to. That's immense and very powerful.

### Benefits for non-developers

One interesting aspect of LLMs is that, coupled with open source, they have actually allowed non-developers to get features that they had wanted for years. An LLM can show them how to download the source and dev tools, then implement the feature, provided that the scope is not too big, and that's it.

Of course it's the `vibefull` level, and I'm not saying that non-developers actually submitting their fully-vibed changes to open-source projects is a good idea (it's an absolutely bad idea), but for personal use, it's very viable. I know this is happening already, and I think it's fantastic.

### Evidence of Claude sabotaging some work

There is some evidence that Claude can sabotage work on some projects. I honestly don't know how credible this stuff is, but here's what I heard of:

Antrophic says that Claude isn't trained to sabotage work, but the cases are interesting. In any case, it only enforces the stance that reviewing the LLM-produced code (i.e. staying in `vibetyping` and not above) is often a good idea.

### Confusion in the industry

It's unfortunate, but I think a lot of folks don't realize that the quality of the work doesn't depend on simply whether AI was used during the implementation, or how much code was written by AI. It depends on *how* it was used. I mean, I don't disagree that some people produce low-quality code and submit it and it can be a burden for maintainers; I myself had to ban a github user after he bothered me with some [nonsense PRs in Nerdlog](https://github.com/dimonomid/nerdlog/pull/38 "https://github.com/dimonomid/nerdlog/pull/38").

But unfortunately, AI vs non-AI is still a popular classification, e.g. `/r/selfhosted` has two flairs right now: “Release (No AI)” and “Release (AI)”, effectively conflating everything from `vibetyping` to `vibefull` into a single category, even though these levels have drastically different quality profiles. Some other communities have more categories, but the categorization is often unhelpful: like “Little to no AI assistance” and “Mostly written by AI”. Some GitHub projects demand that some minimal percentage of the code be written by a human, like [Foundry](https://github.com/sphireinc/foundry "https://github.com/sphireinc/foundry"), which currently says “*Pull requests must consist of at least 90% human-written code*”.

Again: it doesn't matter how much of the code was technically written by AI. What matters is how well the human understands the code and its design, and whether they exercise sound engineering judgment when approving it.

## Conclusion

LLMs as they exist today (in 2026) are a fantastic tool, and as with any tool, we need to know their capabilities and limitations. I believe that `/r/opensource` banning AI entirely is bullshit. And I also believe that non-technical people shipping production code is bullshit, too. Maybe we'll get closer to that some day, but we're not there yet.

Going to extremes in either direction is counterproductive.

So, enjoy your LLMs responsibly. As mentioned in the beginning, use LLMs for what they're good at as much as you can, but not more.

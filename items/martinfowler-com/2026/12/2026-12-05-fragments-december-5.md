---
title: 'Fragments: December 5'
link: https://martinfowler.com/fragments/2026-12-05.html
source: martinfowler-com
published: 2026-12-05T14:40:00Z
updated: 2026-12-05T14:40:00Z
first_seen: 2026-12-05T18:54:22.074425343Z
authors:
- Martin Fowler
content: extracted
html: 2026-12-05-fragments-december-5.html
remote_preview:
  url: https://martinfowler.com/fragments/fragments-thumb.png
---

I’ve been on vacation for most of the last couple of weeks, enjoying exploring the gardens of Japan. While gazing at the colorful display of Japanese maples, I’ve monitored the growing saga about Jenson Huang and Nvidia and had some thoughts to share. However most of them were excellently expressed in [this post from Henry Farrell](https://www.programmablemutter.com/p/silicon-valley-got-just-what-it-wanted)

> Huang’s reinstatement marks the merging of the Trump administration’s lawlessness with Silicon Valley’s detestation for accountability, in a moment where there is massive popular resentment of how politicians and tech executives are putting themselves above the law. Silicon Valley may soon deeply regret its Pyrrhic victory.

The disdain that American entrepreneurs have for rules and norms is hardly new, just consider the story of Cornelius Vanderbilt. But such kingly behavior from this administration and the techbros has provoked a backlash, and the techbro oligarchy are especially vulnerable given they are currently hawking a product that is both powerful and deeply unpopular. Such a backlash will grow greater should further revelations appear about Nvidia feeding chips to places that shouldn’t be munching on them, which is the true scandal here.

Furthermore, [impunity can be curse](https://backofmind.substack.com/p/the-curse-of-impunity), as Dan Davies points out:

> If people perceive you as being immune to consequences, then their assessment of what they can trust you to do is going to depend on what they think of your personal moral character. …every time you do something like this, it needs to be seen as a withdrawal from the capital sum of trust. And the tech industry has been making lots of these withdrawals without making very many deposits.

* * *

Regular readers of mine will know that I don’t like videos, so rarely have them in these fragments. An exception is [this deep dive by Matt Pocock](https://www.youtube.com/watch?v=jVBlkOF8sHk) into how he adds a feature to his video working environment.

It’s interesting to see how much care he puts into his use of an [Interrogatory LLM](https://martinfowler.com/bliki/InterrogatoryLLM.html) with his grill-with-docs skill. Much of this is about pinning down a precise vocabulary to use with the LLM - a great example of [Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html) in action. It’s thus catnip for me, my favorite part of software development is exactly this kind of domain modeling, so it’s natural and familiar to see him carefully working through his terminology and developing his glossary.

The other main interaction he has at the end of the process, both in reviewing the generated code and - more importantly - using a retrospective to look at ways to improve the software’s design and the process of working with The Genie.

(And I couldn’t help but smile at his frustration with the heavy commenting done by the agent, highlighting that indeed, it was a deodorant hiding some genuine pong.)

* * *

> Ajey Gore:
>
> [@ajeygore on X](https://x.com/ajeygore/status/2123946616264839410)

> people with not enough tests almost always resolve to “if it ain’t broke, don’t touch it” but with enough guard rails and safety nets that come with tests i almost always resort to “if it ain’t broke then it can be improved”

* * *

Jimmy Breck-McKye thinks that the [recent breakages in many software systems are a sign of a growing systemic deterioration](https://www.breck-mckye.com/blog/2026/11/software-is-breaking-down-at-a-systemic-level/).

> The internet is at a breaking point. The software we build is not legible enough to bear the responsibility the world is giving it. We are telling ourselves the AI revolution is succeeding, precisely because of the rate at which we are generating complexity. The actual load-bearing parts of the ecosystem - open source, engineering-led judgement - are crumbling away.

His analysis points to an essay by Kristen Maevyn about the [dangers of decoherence](https://maevyn.codes/decoherence)

> **decoherence:** the accumulation of locally valid but mutually incompatible or redundant models within a system, such that the cost of change is dominated by translating among those models and preventing unintended side-effects.

Maevyn describes the familiar problem of adding to a system, whether its plumbing in a building or software. He makes the common observation that when making additions and changing there’s often a quick path that incurs [technical debt](https://martinfowler.com/bliki/TechnicalDebt.html) or a route that’s slower in the short term, but preserves the long term adaptability of that system - or in his terminology preserves the coherence of the system.

His view is that some environments, including software, are in a position where decoherent changes grow exponentially. He has an appealing abstract [simulation](https://maevyn.codes/decoherence#simulation) to visualize the viewpoint that shows how decoherent changes lead to a big ball of mud. This highlights that there is a sweet spot where *“the system is relatively coherent and we actively invest in it to ensure it stays that way”*.

He goes on to say that reinforcement learning, which is the key to LLM’s improvement, is limited by its need to have easily testable goals. This is easy for games, which is why AI has been so successful with Chess and Go. It’s somewhat plausible for software, but there’s a limit here. Software is written for a purpose, and its ultimate test is how it helps people carry out tasks, and the feedback loop for that is slower than playing thousands of games of chess. And as it tries to optimize for that outcome goal, unless it manages its own coherence, it risks falling into a trap where it can no longer add new capabilities. Any effort to enhance the system degrades it faster.

* * *

[Chris Ford:](https://lnkd.in/p/giGbKFiw)

> Most of the conversations I’ve read about scaling agentic engineering involve generic software factories.
>
> Most of the occasions I’ve seen teams actually achieve substantial autonomous development have involved sophisticated problem-specific harnesses.
>
> It’s more fun to play with the general problem, but my advice is to focus on modelling the qualities you care about for your context and turning them into agent-legible feedback.

I’m hearing increasing chatter about how teams shouldn’t look to reuse harnesses from general sources, such as downloading a bunch of skills. Instead they should craft a harness to suit their particular circumstances. Although a middle ground may come from thinking of [harness templates](https://martinfowler.com/articles/harness-engineering.html#HarnessTemplates).

* * *

Jason Furman has a [series of posts](https://econvitals.org/posts/2026-11-09-ai-boom-two-engines/) with detailed analysis on the economic effects of the AI build out, if we’re in a bubble, and what happens when the bubble pops.

While the AI build out is huge, bigger relative to GDP than railroads in the 19th century or telecoms at the turn of the this one, it hasn’t had a huge effect on GDP. The big reason for that is that most of the money has gone on imports: *“Data center spending above trend reached 1.3 percent of GDP, but about 1 percentage point of that was imported equipment”*. The thing that has spurred GDP growth is the stock market boom that’s come with the AI build out - and that’s where the risk lies for the future.

He considers it unlikely that the stock market will drop by something like 50% it did when the dotcom bubble burst, picking 25% as the baseline drop. His analysis does indicate that it’s plausible that we will see a 50%-ish drop from the peak of the AI bubble to its trough, but that peak may not be now. Remember the dotcom bubble was called in 1996, years before its peak.

A stock market decline, doesn’t necessarily mean a recession: *“stock market declines called 17 of the last 9 recessions”*. Although stock prices have risen a lot, it hasn’t fueled as much increased consumption, partly because the increase in stock prices has mostly helped more wealthy people. Consequently a stock market fall would also mostly affect the wealthy, who would still have enough money to spend.

Lots of people are nervous about the unknown unknowns in this analysis, but Furman finds this reassuring: *“The time to be really worried about the financial system is when everyone is building their plans around something they think is completely safe, and then it turns out not to be”*. He does not consider Nvidia to be a risk to the wider financial system, should its bets go bad, it will be bad for its shareholders, but a limited impact on the wider economy.

And there may be a real benefit to a collapse in the data center build out. All of the investment in data centers has made it harder to invest in housing, and there is a real crunch in most of the United States due to lack of housing driving up rents and home prices. Should the AI bubble pop, it could be mitigated by increasing investment into the housing that we so badly need right now.

But the real economic questions are longer-term: *“The much bigger issues looking forward are what AI will do to productivity growth, the labor market, and our economy and society more broadly. That is all even less knowable but vastly more important. “*

* * *

Zeynep Tufekci is tired of all the freak-outs about AI causing doom [(NYT gift link)](https://www.nytimes.com/2026/12/05/opinion/anthropic-ai-panic-research.html?unlocked_article_code=1.VlE.mIG_.2C6obj40CMmB&smid=url-share)

> The scary rumors, the high-minded-sounding pleas for restraint, the growing sense that A.I. companies are all-powerful authors of the world’s future — I can’t say the companies deliberately engineer these panic cycles, but they sure do profit from them.

I’m perhaps a bit more nervous of what AI can do, or more strictly what AI can enable humans to do. But I agree completely when she says:

> As for the government, the simplest and most obvious way to get these companies to slow down and act responsibly is to establish standards their products must comply with, as in any other industry, and then hold the companies accountable for any damage their creations do.

* * *

I was in Japan to do a couple of fireside chats at [Findy’s Architecture Conference](https://architecture-con.findy-tools.io/2026?utm_medium=prtimes&utm_campaign=referral&utm_term=0619) in Tokyo. It was a fun experience, including a first for me. In one of the fireside chats my companion spoke in Japanese and I read simultaneous translations done by an LLM on the video monitor. LLM isn’t quite the babel fish yet, but it’s getting closer, and that’s particularly valuable in Japan where English isn’t widely spoken (but they all speak far more English than I do Japanese). My thanks to the organizers for putting together an enjoyable conference experience, and to Kazutoshi Ono and Vlad Khononov who joined me on stage.

---
title: Anthropic and Opus 5.6 safeguards block researching your own family tree
link: https://news.ycombinator.com/item?id=51000903
source: hnrss-org
published: 2026-12-22T02:25:42Z
updated: 2026-12-22T02:25:42Z
first_seen: 2026-12-22T11:21:29.752400763Z
authors:
- epsteingpt
summary: 'Ran this gist verbatim for my family tree: https://gist.github.com/steveruizok/9741dbc3726334adbc037f7316aa1914 "Opus 5.6''s safeguards stopped the response above" Comments URL: https://news.ycombinator.com/item?id=51000903 Points: 496 # Comments: 76'
content: extracted
html: 2026-12-22-anthropic-and-opus-5-6-safeguards-block-researching-your.html
---

![](https://news.ycombinator.com/s.gif)

I've been doing a lot of family tree research and this has blocked me 5 times in the last 5 hours. What model are people falling back to?

I'm back to 5.5 for now but I'm wondering if it makes more sense to just go with something cheaper.

![](https://news.ycombinator.com/s.gif)

I use Gemini as an assistant, but not as an agent. Mostly for grouping families from BDM records.

What I find it's good at is pulling search results from the Google Index about a single target individual.

For example. I had the name of the spouse and their children from his wife's online obituary.

I had found a potential match in the Victorian BDM along with a WW2 service record for that individual but needed something else.

Gemini instantly pulled up a probate announcement in a parliamentary archive; the name of the executor didn't match but I had an address. It suggested searching for that address in the Ancestry electoral rolls around that date, and I got a match on the individual and his son - the probate had a mispelling of his first name.

![](https://news.ycombinator.com/s.gif)

For me: it looks like 5.6 is almost same performance wise as 5.5 but with more blockers.

![](https://news.ycombinator.com/s.gif)

Why is everyone doing family tree research with models today?

![](https://news.ycombinator.com/s.gif)

Presumably they did it before too, but didn't post about it because it didn't break. I know I've done it (but I've also shunned the paternalistic models).

![](https://news.ycombinator.com/s.gif)

The same reason people have LLMs write code: It yields fast results and provides valuable shortcuts.

For me it's the ability to detect links between a large amount of documents, read foreign handwriting and instant correlation of information with historic facts.

My family happens to be mostly German, and a good number of them were public servants so that Denazification files exist on them. An LLM very quickly pointed out a connection between my two great grandfathers, what the accusations against them said about their involvement with, or persecution by, the Nazis in a historic context and that there is likely more of their handwritten testimony to be found in unrelated people's Denazification files that I would have never spotted myself. That would have been probably months of manual research.

![](https://news.ycombinator.com/s.gif)

If you want to dig deeper into your German family tree: have a look at church books.

It's quite easy to trace it to the 1700-1800s in this country. And if your family was involved in some kind of craft even older.

![](https://news.ycombinator.com/s.gif)

That makes me wonder what kind of recordkeeping a typical church engages in. Talk about PII and sensitive data ...

![](https://news.ycombinator.com/s.gif)

Church registers have an extremely long block period where they are not open to the public. Often >=100 years.

They are only good for researching the past.

![](https://news.ycombinator.com/s.gif)

Not open to the public is precisely the problem: they exist and yet they are beyond inspection except by the clergy, who I have some trust issues with based on past performance. I wonder what would happen if someone brought a GDPR challenge against a major church.

![](https://news.ycombinator.com/s.gif)

You can request your own recordings with a simple request.

![](https://news.ycombinator.com/s.gif)

Looks like Churches in Europe will no longer be a source of good family history data after this guy steps in.

![](https://news.ycombinator.com/s.gif)

In this area you should check out the mormons. They're running a huge operation vacuuming up genealogical information from all over the world.

![](https://news.ycombinator.com/s.gif)

I just visited my late father's wife. She gave me a bunch of old photos from his father, his mother, his grandfather, grandmother, great grandfather, great grandmother and so on. I barely know who these guys are, so... Gotta do some research!

![](https://news.ycombinator.com/s.gif)

They are extremely good in reading very old church books (marriages, children, deads, etc.) which can be found online.

If you are not used to old writing this is hell.

![](https://news.ycombinator.com/s.gif)

In my experience, when given a document in Kurrentschrift, even SOTA models will make stuff up more often than not.

![](https://news.ycombinator.com/s.gif)

Is there a way to reliably verify what it read there is correct or just plausible ?

![](https://news.ycombinator.com/s.gif)

I was doing family tree research in archives since last year. Llms with browser access have been a great help.

![](https://news.ycombinator.com/s.gif)

Erm, it's Christmas and families are getting together? And some people have days off?

I can think of lots of reasons.

![](https://news.ycombinator.com/s.gif)

Why wouldn't anyone conduct whatever manner of research they wish to with models today?

What am I missing?

![](https://news.ycombinator.com/s.gif)

And do they repeat it so frequently in case new information came to light in last day or week?

![](https://news.ycombinator.com/s.gif)

Also good to give these bros all your personal info too

![](https://news.ycombinator.com/s.gif)

Would Sonnet 5.6 work better than Opus 5.5 for this use case?

![](https://news.ycombinator.com/s.gif)

Nope. sonnet incredibly lazy here.

![](https://news.ycombinator.com/s.gif)

Why the hell are you still using anthropic models?

![](https://news.ycombinator.com/s.gif)

I'm doing extensive geneology on my tree, and started encountering this bioresearch guardrail this week (on 5.5), the days before 5.6 was released. I see two likely explanations: - I was looking into a subset of my project, where I tried to figure out how I'm related to another person who has taken the same DNA test. We had a match of a number of cM, so I suspected that it could be the trigger, so I asked Opus 5.0 to remove all DNA references, but the safeguard kept coming up on Opus 5.5. I don't know if the Claude-history was poisoned with something about DNA, that kept triggering 5.5 safeguards. - The safeguards were starting to be implemented as preparation of the 5.6 release.

I'm now keeping out of that sub project, and just work on my tree in general, and no safeguards have hit, despite me asking 5.6 to do a through analysis of my tree (including now living persons). So I'm a bit confused to why the safeguard hasn't hit again, but DNA-references is my best bet.

If someone is curious, here's a write-up of my adventure: [https://jonas.gustavsson.ax/how-i-accidentally-became-a-gene...](https://jonas.gustavsson.ax/how-i-accidentally-became-a-genealogist/)

![](https://news.ycombinator.com/s.gif)

Thanks, your write-up was very insightful. So far, I never really understood what people mean, when they say they do genealogy with AI, but your article gave me a good idea of it.

![](https://news.ycombinator.com/s.gif)

I got blocked on family tree research twice in the past week on Opus 5.5. Dumped my Claude Ultra plan yesterday.

![](https://news.ycombinator.com/s.gif)

Same here, was floored by the refusal. What possible basis for refusal could you have??

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Whom does the machine really serve ?

![](https://news.ycombinator.com/s.gif)

Perhaps they're trying to cut down on the amount of personal information they store that isn't about the user with which they have a contract already.

![](https://news.ycombinator.com/s.gif)

5.6 is unusable to me. I get constant false positives. Inspecting crash dump logs of a 3d renderer. Unable to proceed without reverting back to another model. I wanted to change some Anubis settings on my servers. Refused to do it. I wanted to copy a monthly invoice and change my VAT number. Refused it. And so on. It's completely unusable for long running tasks since it hits these annoying safeguards all the time. Anthropic needs to let go this censur

![](https://news.ycombinator.com/s.gif)

Are these safeguards at the harness level or the model level?

And can you use Opus 5.6 with a 3rd party harness (instead of Anthropic’s harness)?

![](https://news.ycombinator.com/s.gif)

you can use a 3rd party harness (you use claude code, specifically the claude -p command with it, there are tools on github to help out) it may change some of the refusal, but ultimately it's the remote endpoint that cuts you off. you could experiment with taking your prompt to another provider and having it soften the wording... but it feels like too much woo woo for what amounts to a stupid ego trip by Dario and the e/acc gang.

![](https://news.ycombinator.com/s.gif)

\[bio\]

![](https://news.ycombinator.com/s.gif)

The odd thing is that the safeguards seem to be very inconsistent for different users. Yes, Fable, when first released, was consistently useless for anything vaguely connected to chemistry or biology by basic word search; there was a joke at a conference at the time that its classifier would block a prompt if the letters d, n, and a were anywhere near each other.

But now, on my account, just a normal subscription account, I regularly do direct chemistry/bio-related tasks with Fable, including molecular design, DNA sequence design, molecular dynamics simulations on what are now export-controlled GPUs, and even direct control of liquid handlers, qPCR machines, and platereaders. I haven't had any safeguard problems in some time, and never had any from Opus. At some point, the Fable chem/bio safeguards moved from being absurd word-search things to only really being triggered by direct molecular design work, and then a few months ago, seemed to disappear for me entirely.

Meanwhile, others seem to be having far worse problems with safeguards than even the situation when Fable was first released, which seemed absurd to me at the time, and seem to be having problems even with Opus.

I can only assume that there is some hidden judgement of users in some way. And that my tasks are not being refused makes me somewhat worry that there is some ulterior motive in accepting them, despite training being turned off.

![](https://news.ycombinator.com/s.gif)

It's not surprising to me. It's not about principles, it's about "who can be trusted". It always is, in politicians' and CEOs' worlds.

![](https://news.ycombinator.com/s.gif)

The unsettling part is that, as a personal subscription, if that sort of decision about who to trust is being made, the only obvious way that would have been done would be through judging session content.

![](https://news.ycombinator.com/s.gif)

I think it's even more worrying if they *don't* use session content. The thinking traces are encrypted, and they can do web searches. Since they clearly judge people more than content when it comes to "safety", who says they aren't researching you? It would be "irresponsible" not to, by their logic.

![](https://news.ycombinator.com/s.gif)

Ask 5.5 to look at the session log and diagnose.

![](https://news.ycombinator.com/s.gif)

Why not to look elsewhere and skip Claude completely?

People complain about censorship but that is just consequence of how company regulate own products when there are complains. If you dont agree, leave it and use uncensored models. Let competition come in and make product that you dont agree with die naturally - by not using it.

![](https://news.ycombinator.com/s.gif)

why would ant block family tree research?

![](https://news.ycombinator.com/s.gif)

Yes, had to use Sonnet 5.5 for this recently.

![](https://news.ycombinator.com/s.gif)

Yep. I ran into this today as well.

![](https://news.ycombinator.com/s.gif)

Can't be allowed to do family tree research as you just may be seeking a way to create a bioweapon that wipes people out based on blood ties.

![](https://news.ycombinator.com/s.gif)

Anthropics safeguards will soon come to your house and make sure you brush your teeth and walk the dog and report to the mines

![](https://news.ycombinator.com/s.gif)

15 Terabytes and what do I get? Another day older and...

\[Claude's safeguards stopped the response above due to a potential copyright violation.\]

![](https://news.ycombinator.com/s.gif)

Don’t forget the chocolate ration has been increased to 20 grams.

![](https://news.ycombinator.com/s.gif)

They are going to branch out into sending someone around to remind me to do mundane tasks that I simply forget?

Finally I can see the market value.

![](https://news.ycombinator.com/s.gif)

More like an armed Anduril drone

![](https://news.ycombinator.com/s.gif)

Yes, men in black suits

![](https://news.ycombinator.com/s.gif)

The consumers yearn for the token mines.

![](https://news.ycombinator.com/s.gif)

Nah, mining sounds too close to bitcoin mining and this is forbidden by Anthropic's guardrails

![](https://news.ycombinator.com/s.gif)

Token mines to mine tokens ...

![](https://news.ycombinator.com/s.gif)

Extinction mines

![](https://news.ycombinator.com/s.gif)

So what is Claude actually useful for then, because it seems everything that you would want to use it for cannot be done.

![](https://news.ycombinator.com/s.gif)

I'm sorry Dario, I'm afraid I can't do that.

![](https://news.ycombinator.com/s.gif)

Please don't call them safeguards. That's Orwellian double speak at this point.

![](https://news.ycombinator.com/s.gif)

This isn't even satire. That's what it is.

![](https://news.ycombinator.com/s.gif)

"We pigs are brainworkers. The whole management and organization of this farm depend on us. Day and night we are watching over your welfare. It is for YOUR sake that we drink that milk and eat those apples."

![](https://news.ycombinator.com/s.gif)

Of course. Family \_tree\_. Tree => bioweapons research

![](https://news.ycombinator.com/s.gif)

Anthropic is just making themselves indispensable to the governments One has to build that moat.

![](https://news.ycombinator.com/s.gif)

It's keeping you safe.

You should thank them.

![](https://news.ycombinator.com/s.gif)

Anthropic police will come get us

![](https://news.ycombinator.com/s.gif)

It’s not noticeably better than Astra 6.3, yet is much more expensive and incredibly annoying. Exactly what’s the point of using Opus 5.6?

![](https://news.ycombinator.com/s.gif)

genealogical records can be effective OSINT / doxxing tools, which might explain some of the safeguards being triggered.

![](https://news.ycombinator.com/s.gif)

So why should Anthropic have that capability?

![](https://news.ycombinator.com/s.gif)

they are the good guys with a gun

![](https://news.ycombinator.com/s.gif)

Or sneaky c\*nts who want more power and money.

![](https://news.ycombinator.com/s.gif)

Many people say that of police and government. Yet we have to figure out a better alternative before we just go full anarchy. Perfect is the enemy of good.

![](https://news.ycombinator.com/s.gif)

Anthropic isn't the police and they aren't the government. For now.

![](https://news.ycombinator.com/s.gif)

Are you seriously saying "Anthropic gets all the power" is good?

Nobody elected Anthropic. They're not members of your local community.

If a random guy with a gun were in your house, would you say that taking the gun away from him was anarchy?

![](https://news.ycombinator.com/s.gif)

"everything is dual use"

baseball bats can be a weapon, so let's ban baseball.

understand this argument is in good faith, but this feels beyond the pale even for anthropic. 'sorry you can't look up your ancestors because you might dox someone'

really, the arguments have to be much better than this.

![](https://news.ycombinator.com/s.gif)

And trying to avoid enabling doxxing isn't even an argument Anthropic is putting forth, from what I've seen. It's just some random commenter trying to make excuses for Anthropic, so there's no reason to take that explanation seriously in the first place.

![](https://news.ycombinator.com/s.gif)

The Mormons have a special obsession with genealogy.

The CIA also likes to hire Mormons.

Do with that what you will.

![](https://news.ycombinator.com/s.gif)

...so?

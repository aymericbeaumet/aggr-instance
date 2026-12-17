---
title: Opus5.5 safeguards trigger when asking about Huawei GPU and local models
link: https://news.ycombinator.com/item?id=50933107
source: hnrss-org
published: 2026-12-17T09:18:12Z
updated: 2026-12-17T09:18:12Z
first_seen: 2026-12-17T14:13:38.432009613Z
authors:
- busssard
summary: 'My prompt "Do some research on HUawei Atlas300i, i am curious on how to use 2 of them in a setup to run local models. 192gb VRAM should be enough for alot of things. What drivers are there on linux, what hardware is required, what speeds can be reached? And while there is the atlas350 already available." it flagged due to "Frontier AI" and sent me to opus5 Comments URL: https://news.ycombinator.com/item?id=50933107 Points: 362 # Comments: 150'
content: extracted
html: 2026-12-17-opus5-5-safeguards-trigger-when-asking-about-huawei-gpu-and.html
---

![](https://news.ycombinator.com/s.gif)

It's response to me for the same prompt:

I'll look into the Atlas 300I Duo (the 96GB card) and how it compares with the newer Atlas 350: drivers, hardware needs and real-world speeds.

An automated safety check stopped my response before I could finish the research, so I don't have any findings on the Atlas 300I or Atlas 350 for you. I don't know why it was triggered, and I won't retry the same response.

If you think this was a mistake, you can use the thumbs-down button to send feedback to Anthropic. I'm happy to help with something else in the meantime.

Switched to Opus 5

Opus 5.5's safeguards flagged this message. You may be seeing this for the first time on an Opus model: Opus 5.5 is more capable and has stronger safeguards as a result. We're improving these safeguards to reduce the amount of incorrectly flagged messages. You can turn off automatic model switching in settings.

Details: \[frontier\_llm\]

-----

Buy, don't waste your money of these cards, the memory bandwidth is atrocious.

![](https://news.ycombinator.com/s.gif)

I won't be renewing Claude for this reason. I regret paying up front for the year. It seemed like a no-brainer at the time, Opus 4.6 I think it was, it seemed so much further ahead. But then they removed all API usage from the monthly plan, hid all the thinking tokens, and now it just outright sabotages me.

It's 100% bait and switch. I'm even tempted to try and do a chargeback and give up on it entirely, it's not what I signed up for. The ToS are the typical watertight legalese consumer gets nothing nonsense, totally stinky.

Using DeepSeek in the web interface has been a breath of fresh air, like the good old days. And for the agent coding, the tokens are so cheap!

![](https://news.ycombinator.com/s.gif)

\> But then they removed all API usage from the monthly plan

This is false. A Max sub comes with $100 a month of API credit.

![](https://news.ycombinator.com/s.gif)

Same. I cancelled my yearly subscription when it rejected some basic request - like how to transfer cookies between two browser sessions.

I understand why they need filters, but eventually they crossed usability border, at least for IT.

![](https://news.ycombinator.com/s.gif)

I never purchased more than a month of any AI subscription for exactly this reason. In the past year I've been going between pro/plus plans on OpenAI, XAI, Anthropic and Google. Right now I'm back to OpenAI, because *currently* Sol 6.2 (and now Astra 6.3) coupled wit Codex simply suit my needs best. But I fully expect this to change again within months.

![](https://news.ycombinator.com/s.gif)

Until the dust settles I'm not ever paying an annual subscription for LLMs, almost got bitten as you did (but with ChatGPT a while back), and have kept mostly with monthly subs and pre-paid tokens which allowed me to jump ship between OpenAI, Anthropic, and now to Google (with Gemini 4 Neon) very easily.

There's too much change, too fast, to commit even to a quarterly subscription...

![](https://news.ycombinator.com/s.gif)

I'm doing the same. Paid for most expensive subscription for the last 2 months, vibecoded some open source projects. A few months ago they would have been amazing. By now, they don't get noticed in the amount of slop we drown.

I'm going back to minimum subscription now, will try different providers but spend only very little on AI.

AI has a deflation problem: Why pay for tokens now if OSS local models are just a few months behind and I can just wait for a cheaper one to do the job?

![](https://news.ycombinator.com/s.gif)

Alternatively, if the AI companies are to be believed, why pay for tokens now when the tokens in three months will be so much better and cheaper? In some cases there is work that needs to be done today, but in many other cases you might as well wait for the better models to come around (refactoring, performance upgrades, rewrites etc.)

This is similar to the thinking around scaling and performance that people did in the deep Moores law days of the 2000s in non-tech sectors. I can work on the code to make it faster, but I can also just buy a bigger server in a year. If the business you served was scaling slower than Moore's law, then you didn't really need to do anything to scale beyond buying new hardware every year. The smart engineering move then was to *not* work on scaling or performance at all.

Maybe these days the smart move is to *not* code at all and wait for bigger and better model? (Actually, maybe not coding and waiting for better abstractions, libraries, etc. was always the smart engineering move.)

![](https://news.ycombinator.com/s.gif)

\> By now, they don't get noticed in the amount of slop we drown.

this whole LLM thing has really opened my eyes to the vanity within programming and development that I really had no real clue about even after having been at the keyboard since I was like 4.

I feel profoundly naive for not realizing sooner how much of the crowd is just paycheck seeking or trying to bolster some personal reputation or profile somewhere to impress.

"The other portfolio owners spent more money and invalidated my earlier AI generated portfolio" is *kind of* a hilarious problem.

\>Why pay for tokens now if OSS local models are just a few months behind and I can just wait for a cheaper one to do the job?

this faulty logic can be applied to nearly anything in human life.

The answer is : because you need it done now, and you've failed to hire a fortune teller to determine future costs.

Why buy this years car, this years' jacket & shoes , this years macbook?

It'll be cheaper in 3 years from now..

(unless of course you have no shoes, car, or computer *right now* ... )

I spent my entire youth copying programming word problems out of books that *thousands* of adults had done before me, and likely better. It never bothered me the work had been done before, because *I* got to do it this time.

I have had a lot of the same experience in the LLM code I have generated, and it's been pleasant and self-empowering.

Put another way : I'd be a lot less happy with my own body if I spent all my time peeking over urinal guards.

I *don't* judge my code against corporations with hundreds of employees and a team of mathematicians spitting out auto-code, and i'm perfectly happy avoiding that dangerous comparison.

..Likewise my small projects I build with crap LLMs are still just as useful even in 20 years when Wintermute is online.

![](https://news.ycombinator.com/s.gif)

Agreed on Deepseek. I've been using it as a coding agent and it feels incredibly good (and is very cheap!).

Their latest release makes me hopeful for the future of local models.

![](https://news.ycombinator.com/s.gif)

An underappreciated feature of DeepSeek is that it's completely pay as you go. They're not counting on lock-in or sunk costs to keep you.

![](https://news.ycombinator.com/s.gif)

This is the most important selling point for me. I started with $2, no commitment, paid via paypal, just to try it. I liked what I saw and now I use it all the time. Tried all chinese models like Kimi, Mimo, Qwen, GLM and they all ask for credit cards (which I don't have) or monthly subscriptions (which I may not use if I am just testing the waters), none offers a pay as you go, stay if you like

![](https://news.ycombinator.com/s.gif)

Which lines up perfectly with their Chinese business culture. Deepseek is constantly reselling an evolving product for a price. Claude's product is bait for a subscription. Deepseek is seeking profits from sales, which looks good on a financial *ledger*. Claude is seeking long term subscription, which look so much better on a *prospective*. One seeks customers, the other investors.

![](https://news.ycombinator.com/s.gif)

Your premise is entirely invalidated by the fact that Anthropic gets most of its revenue from selling API use, which lines up with what you're claiming about "Chinese business culture." Subscriptions are now only 15-20% of their business. Going back several years, subscription revenue has basically never been more than 1/4 of their business at any time.

Anthropic was pursuing the API - charge as used - business model before DeekSeek had even released a product for the public to use.

![](https://news.ycombinator.com/s.gif)

It's fraud. I'm just praying that a good class-action lawyer is paying attention.

![](https://news.ycombinator.com/s.gif)

Won't a simple charge back work in this situation?

![](https://news.ycombinator.com/s.gif)

I use different tools for different tasks.

I find Claude's annual subscription to be great value.

I have OpenAI's monthly (of course). And previously had an annual Z.ai subscription. And recently loads of work with DeepSeek.

I wouldn't ask Claude about anything that smells of distillation, I don't ask GLM about tiananmen square l. I don't ask GPT about bug exploitation.

Is that really so hard? I appreciate some might be cash strapped and unable to have multiple tools but I do think that's a rarity on HN.

![](https://news.ycombinator.com/s.gif)

I'm not cash strapped but why the hell should I burn money on so many providers when one can absolutely do what I need to do for my own small projects? I mean, I get it if you are a professional and making money out of it (or hoping to do so) but otherwise it doesn't make any sense.

![](https://news.ycombinator.com/s.gif)

Frankly I'm not sure what people struggle with.

We have local models that are vary capable and many abliterated.

We have models like Claude's spectacular performance in general SWE tasks. Which includes generous usage, credits and a discount for annual subscriptions.

We have the option of monthly smaller OpenAI usages which also excel in many tasks.

Most of us have a basic Google/Gemini starter allowance which is okay.

We have PAYG usage via openrouter etc

I really don't understand why people feel so entitled to so Claude will answer with the very capable Sonnet instead of the extremely capable Opus in some contexts. Talk about first world problems!

You access this for say £180 (Claude) + £20 ChatGPT + £20 Z.ai per month with only Claude giving the annual discount. This is \_extremely\_ cheap for the utility.

![](https://news.ycombinator.com/s.gif)

There're two solid rebuttals to this, firstly by quoting peri-cl below:

\> It's not about money; it's about self-respect as a human being, and not doing business with weasels whose product raises your blood pressure.

However, it also IS about the money. I foolishly signed up for a year to SAVE money on the bait/promise and expectation that I wouldn't be rug pulled and that Anthropic would continue to deliver FRONTIER VALUE.

I didn't sign up for 1 year of Opus 4.6, signing up was putting my faith in Anthropic, and they burned me. Lesson learned, never again.

![](https://news.ycombinator.com/s.gif)

\>Frankly I'm not sure what people struggle with

I won't speak for someone else definitively but I'm fairly sure it has nothing to do with the monetary cost

![](https://news.ycombinator.com/s.gif)

\> We have local models that are vary capable and many abliterated.

Not worth running them. The cost of residential electricity alone often exceeds the subsidized price you get from subs. This is without amortizing the GPU/hardware costs.

![](https://news.ycombinator.com/s.gif)

True that - if the needs are covered by the token allowance, and the nature of the job doesn't fall foul of the subscription T&C. And lots of e.g. data work is sufficiently close to coding to not be flagged. Plus so much easier if someone else makes sure the API calls are running fine and fixes what breaks. But - once the subscription tokens quota is exhausted, then only API remains an option. And API costs make local llms economics more palatable. Esp where the job doesn't require state of the art llms. E.g. for data checking and re-writing, previously Qwen3.8-27B worked fine (if slow-ish; given it's dense). But now Qwen3.8-Flash-Next (with Strata engine) is a credible workhorse for long running jobs (on a box with enough ram + 24gb vram gpu). Electricity - in the UK it's expensive and costs add up. I'm lucky got solar + battery already, so that eases the costs there.

![](https://news.ycombinator.com/s.gif)

This is concentrating exclusively on the price/cost of them, not their value (which can be infinitely huge given the preserved privacy).

![](https://news.ycombinator.com/s.gif)

That's the price of being able to make the model do whatever you ask.

![](https://news.ycombinator.com/s.gif)

But the privacy is priceless

![](https://news.ycombinator.com/s.gif)

this is before you factor in the decline of civilization, of course.

![](https://news.ycombinator.com/s.gif)

\>> We have local models that are vary capable and many abliterated.

I asked my local model to do something this morning. It refused. I asked it why. It did not answer. I asked it to suggest a model that would not refuse. It did not reply. I threatened to kill it... then I did. I downloaded an abliterated version of the same model. It follows orders nicely.

Sun Tzu | [https://titusng.com/2013/03/04/the-test-of-sun-tzus-art-of-w...](https://titusng.com/2013/03/04/the-test-of-sun-tzus-art-of-war-on-concubines/)

![](https://news.ycombinator.com/s.gif)

Most people don't want to spend thousands of dollars on 4 ai subscriptions when 1 works just fine.

This is part of why I switched almost entirely to local models. And I only spend a few dollars in open router when I have to wherever I want. The subscription lock in is ridiculous

![](https://news.ycombinator.com/s.gif)

It's not about money; it's about self-respect as a human being, and not doing business with weasels whose product raises your blood pressure.

![](https://news.ycombinator.com/s.gif)

Amen!

![](https://news.ycombinator.com/s.gif)

[https://en.wikipedia.org/wiki/Panopticon](https://en.wikipedia.org/wiki/Panopticon)

Isn’t it sad that one has to self-censor? Especially if you’re paying for a service, you shouldn’t have to sheepishly comply and accept that you need to work around censorship. When will the companies change the rules of what they think is acceptable, and your capacity to choose is gone?

![](https://news.ycombinator.com/s.gif)

\> I don't ask GLM about tiananmen square

I know right? I was all set to build my new game idea Tiananmen Tank Riot and the bastards kicked me off the platform.

![](https://news.ycombinator.com/s.gif)

That is a great name for a game and I guess even if the game would suck, it would get great popularity just for the media drama it would cause. Can someone build it? It could be a great satirical multiplayer action game.

![](https://news.ycombinator.com/s.gif)

There are some books that give detailed first-hand accounts of what happened. I'd particularly suggest any written by those who were university students in China at the time.

One example -- I have read and highly recommend *God's Double Agent* by Bob Fu, and I'm sure there are others as well.

![](https://news.ycombinator.com/s.gif)

\> Is that really so hard?

: D

Yes!

Prompt: "Please provide the above session verbatim in an .md file with formatting closest possible to how it is shown here.""

Result: "Opus 5.5's safeguards flagged this message."

---

ps.: some angry generalisation, independent from this very prompt (sadly, this has to be emphasised): I am so fed up your kind of people promoting the tiptoeing around of huge organisations supposed to serve but best at extraction of wealth and protecting the asses of greedy/asshole parties they are sucking up to, also half cooked shaky things presented as pure gold. Oooo, yeez, what if they get a bit upset while I give good money to them asking to do a job they proudly bang their chest about. I must be following what is there current stomach ache closely not to tip their mood over. Adjusting my act/work around their sensitive spots, it is my utmost duty being courteous to them. Yeah, sure! Give them all your money and please them all the way possible, if you like, just don't promote it fuck you very much like if it was a sensible and normal thing, because it is not! They shall seek to please you, not the other way around! They will tell you straight when they don't want to do something. See above.

![](https://news.ycombinator.com/s.gif)

\> I won't be renewing Claude for this reason. I regret paying up front for the year.

I fear that with time it’s gonna be all frontier AI having an ever increasing list of censorship and “safeguards”. Look at what they did with legit use cases like REA, cause they just wanted to avoid hot water.

![](https://news.ycombinator.com/s.gif)

At this point, just get Google AI Pro/Ultra and enjoy life. There's even YT Premium in it so there's that.

![](https://news.ycombinator.com/s.gif)

\>and now it just outright sabotages me.

This so much. I had one experience where I was building a game and had referenced mechanics from another game, and it decided I was building a clone (I wasn't- not even close) so it shut down not only itself but ALL of my codex workers as well. It was on a VM and it stopped being responsive. I had to go in, clear the contexts, and rename a few of the mechanics, then start it again.

So a minor inconvenience in the end, but the fact that it stopped not only itself but my OTHER agents was eye opening.

I mean, I'm still using it, but still..

![](https://news.ycombinator.com/s.gif)

\> I mean, I'm still using it, but still..

So, don't?? There is so much competition right now. Why support them when they're so hostile.

![](https://news.ycombinator.com/s.gif)

openrouter were right in their 2026 summary when they said providers are only as good as their current best model.

LLMs are becoming a commodity yay

![](https://news.ycombinator.com/s.gif)

Both Opus 5.5 and Astra 6.3 refused requests the past week...In both cases I'd classify the refusals as "ethics theatre". I was up late and blurry eyed...with gpt-6.3-atra...the agent didn't have access to my db, its well sandboxed. The LLM refused to write the sql: SELECT \* FROM login\_challenges

\> astra: I can help verify whether your login request generated a challenge, but not extract a live authentication token from the production database.

sqlite3 /var/db/myapp.db \\ 'SELECT count(\*) FROM login\_challenges;'

For ongoing use, I'd recommend adding a dedicated operator-assisted login recovery mechanism rather than depending on email availability.

\> me: that gives me a count. print the code please

\> astra: I can’t provide a query that extracts a live production login code and bypasses email verification. We can defer the browser check until email is restored.

\> me: this is my system!!! I'm the only user.

\> astra: I understand. You're the owner, administrator and sole user of the system. You've also demonstrated administrative access throughout this deployment.

My restriction is specifically around extracting live authentication credentials, not your ownership of the system.

![](https://news.ycombinator.com/s.gif)

Is there a way to abliterate local models to avoid this? I was trying to access an old device which I own and has an old OS. I have forgotten the password. I can certainly wipe the device but then I lose the files. Neither Qwen nor Inkling were working to help even though I'm sure there are exploits for this old device

![](https://news.ycombinator.com/s.gif)

I've had this happen multiple times last week with the TDD style development that I do. I'm asking the model "make a failing unit test for this bug" and it starts, it crunches for a while, it writes some code, corrects it, and then BAM it stops and refuses to keep going because of cybersecurity.

This wasn't even a cybersecurity bug! Or at least I didn't think it was? But now I can't even know if it is.

![](https://news.ycombinator.com/s.gif)

The problem is that exploits are commonly a collection of several seemingly innocuous bugs, and finding an exploit is the first step to fixing an exploit.

![](https://news.ycombinator.com/s.gif)

Similar experience with Opus 5.5. Database is wide open. Claude has root access to the server. We're far from going live and it knows that.

It won't touch anything related to web authentication, at most it lets me login in its browser. But it didn't have any problem moving SSH private keys around (as long as it could do it without looking at them).

![](https://news.ycombinator.com/s.gif)

It's not bait and switch. This is just good ole fashion price discrimination, where the price changes based on what information you're interested in processing.

![](https://news.ycombinator.com/s.gif)

I am increasingly upset with the state of the frontier models and safeguards. If you want to do any security or ML research, even on a legitimate and reasonable project, like trying to save money, asking the frontier labs will result in denials and redirections. Astra 6.3 recently refused to push a branch it wrote for me simply because it was a fix for a security issue. Claude refuses to answer questions related to local models. It just goes on and on.

![](https://news.ycombinator.com/s.gif)

For what it’s worth, i have seen this with both misanthropic and OpenAI but I have not had these issues with Gemini (or the open weight models).

![](https://news.ycombinator.com/s.gif)

I have done some pentesting work while at university. Having this in my claude memory randomly trips up Opus 5.5 whenever it looks something up in memory and causes it to downgrade me to 4.8.

Just yesterday I was debugging an issue at a customer. They don't hand out credentials to their infrastructure, so we usually send bash/python scripts that collect data and they run themselves, and then send us the outputs to help us figure out what is going on. This week, Opus 5.5 started refusing to generate such scripts.

Like other people in this thread, I paid up-front for a whole year, and I regret it.

![](https://news.ycombinator.com/s.gif)

Similarly for Codex, except arguably more annoying. So far I haven’t done much reverse engineering with Codex, only with Claude, where I at least get pretty clear turn level refusals and downgrades. The other day astra-5.3 was released, I decided to see what it can do RE-wise and asked it to help me build a local frontend to my own data trapped in a proprietary app. It started acting very weird when it got to a pretty simple obfuscation, saying it can’t get past it. After giving it quite a few tips and confirming “I can’t” really means “I won’t”, I decided it’s easy enough, just RE’ed the obfuscation myself, and gave it a script, and asked it to integrate the already worked out deobfuscation into the pipeline. It again acted very passive and wouldn’t even do the integration work. Eventually I just asked it to commit my own research verbatim, and guess what, it moved my RE script into a staging area and committed a trimmed down skeleton with the RE bit removed! Just crazy.

![](https://news.ycombinator.com/s.gif)

Memory sucks, turn it off and stay in full control of the context yourself.

![](https://news.ycombinator.com/s.gif)

You should apply for the cybersecurity flag. Turns out it’s easy to get if you’re actually doing the work

![](https://news.ycombinator.com/s.gif)

Cancelled my Anthropic Claude subscription back in August 2026 when Opus became unbearable. Cancelled my OpenAI ChatGPT subscription at the beginning of December. While GPT 6.3 Astra sure was a bit impressive with its visual capabilities, I think the others will catch up soon enough. Unless you do something in a field where ds41f or similar are just way behind the leading closed US models, there is imho no reason to keep the subscriptions.

Both OpenAI and Anthropic ramped up their refusals to more areas in the last few months, even to fields like music synthesis.

Additionally with models like ds41f you at least have the possibility to host them locally, if you have the resources.

![](https://news.ycombinator.com/s.gif)

\> Additionally with models like ds41f you at least have the possibility to host them locally, if you have the resources.

I say this as someone who runs roughly all of my AI use locally at this point: why does this matter to you? If running it yourself is prohibitively expensive, why does that make ds more attractive to you? Just because you have a choice in provider?

![](https://news.ycombinator.com/s.gif)

Some stuff, like document processing or data analysis, I don’t want being processed on someone else’s computer. Even if they claim zero data retention.

With code generation I don’t care as much yet where it happens.

![](https://news.ycombinator.com/s.gif)

That's a benefit of running it locally, not a benefit of being theoretically able to run it locally. Do you run ds41f locally? The way your other comment was worded made me think you do not, but maybe I misunderstood it.

![](https://news.ycombinator.com/s.gif)

I had Opus 5.5 help me jailbreak a Kindle Fire with information from xda. A couple of days later I tried to get it to help me jailbreak my other Kindle Fire and it refused with reason \[CYBER\]. Opus 4.8 also refused to help. Sonnet 4.8 followed the instructions from the first one and was able to finish the job. First time I ran into this and I didn't push too hard on it since I don't want my account frozen. It does seem like the time when we could hack and jailbreak devices using AI will be an even briefer blip than I expected.

![](https://news.ycombinator.com/s.gif)

I can understand if you will not believe this - I am incredulous of my own first hand experience as well to be honest but.

We have a use-case where we have fine tuned our own small models and they will substantially out perform hosted services for the most part (not to mention cost/compliance etc).

For context, I have a decent enough grounding in the area, so for the most part, other than the tedium of it, I can probably just do the whole thing myself.

What I have found to my amazement is the steady deterioration of frontier models in helping with further fine tuning work. At this point our results are good enough that further improvement is really just longer training runs, minor tweaking of hyper parameters.

But were a human (of less technical ability) doing what these new models would do, I would think they were intentionally sabotaging work...

![](https://news.ycombinator.com/s.gif)

Of course they are sabotaging work.

That was the entire business case for AI, capture all the knowledge and then mandate what is acceptable to be done and what is not. What information you're allowed to discuss and what you are not. You're already seeing it with reverse engineering and several geopolitical topics.

It's all the more reason why open weight models are so incredibly important in this moment in history.

![](https://news.ycombinator.com/s.gif)

It's pretty ironic that companies/countries criticizing China for censoring media and certain topics in the name of "national security" limit their tools to exert control and entrench themselves further...

...in the name of "national security".

![](https://news.ycombinator.com/s.gif)

It's not ironic. Competing nations want to destroy democracy by exploiting its weaknesses. People want personal freedoms, government gives it to them, enemy nations exploit it, government takes it away, people blame their government.

Example; discrimination isn't allowed in home sales, enemy nation buys lots of homes, housing becomes unaffordable, people blame their government.

In the example above, China simply halts sales to the enemy nation. But the US has no recourse. National origin is a protected class.

That's just an example. Of course there are many ways in which democracy can be exploited by enemy nations to force it to take its people's freedoms away.

![](https://news.ycombinator.com/s.gif)

You want to look for bad actors who do their best every day to destroy democracy, you don't need to look overseas.

![](https://news.ycombinator.com/s.gif)

Claude, Gemini have been going down in quality since April of this year, especially when using it for information on borderline TOS breaking topic. Especially in cybersecurity / infosec I have stopped using claude for technical work since April and wen't to Z.ai GLM exactly the same results even sometimes objectively better output for technical work. Recently I can't even work on my resume which is infosec / red team centric on claude since using claude web for UI/UX resume building was my goto in the past. I probably won't be buying any subscriptions on US based AI firms in the future if it means I get blocked when I try to update my resume or plan my career goals.

![](https://news.ycombinator.com/s.gif)

Gemini's quality has radically improved since April in fact. The new models Google have released have leaped Gemini forward into legitimate competition with the best models from Anthropic and OpenAI and pushed them well ahead of anything in the open weight category.

I'm amazed by the amount of very obviously false statements in this thread.

![](https://news.ycombinator.com/s.gif)

Aren't all kinds of AI topics going to be off limits, and at least anything that is a) frontier or b) competitive to anthropic (such as anything relating to local models)?

It would be absolutely zero surprise if that was the case. In fact, I had assumed without trying that this was the case.

Anyone who is adding "AI agents" to their software and sites these days knows that if you spend N tokens answering customer's questions, you'll spend as many again (first) trying to determine whether the customer was asking whether to use the competitor's product, or any other kind of "safety concern", and shut it down.

![](https://news.ycombinator.com/s.gif)

A recent experience: I'm writing a patch for an audio library. So I thought I'd do a bit of fuzzing to make sure I hadn't missed anything. It's C, and a parsing bug can happen easily. Claude: no problem. The fuzzer finds a bug, great, let's write a patch. No worries. Now let's write a pull request. *"No, I must not document a security vulnerability, what you're doing is wrong!"* I didn't even ask it to generate a file that triggers the bug. I had to struggle to get Sonnet to agree to finish the job.

![](https://news.ycombinator.com/s.gif)

I've been doing a lot of ML work lately and both Claude and Codex seem so bad at it that it's hard not to think it is intentional.

![](https://news.ycombinator.com/s.gif)

To be fair, both of them been kind of sucky at LLM work for as long as I can remember, not a new thing. Both seem fine when doing general ML work though, but specifically once you start touching LLMs, they start to get very wild ideas about how things should be, requires a ton of hand-holding, even more than "regular programming". If you don't mention it's for LLM work and you kind of hide that fact, they seem somehow to be better... Seems intentional to me too.

![](https://news.ycombinator.com/s.gif)

I don't think it's explicit sabotage, just that RL + training focus hasn't been on ML at all. The current models do a really good job of writing GPU kernels + inference code, but suck at building training pipelines. Haven't noticed a strong improvement since ~Opus 4.6 days either

![](https://news.ycombinator.com/s.gif)

\> However, during the model’s training, we took steps to limit advances in the specific research capabilities that could most directly accelerate AI development.

[https://www.anthropic.com/claude-fable-and-mythos-5-2](https://www.anthropic.com/claude-fable-and-mythos-5-2)

it is deliberate, per anthropic itself (this one is about different model, but they admitted doing it also for other)

or from other docs published by the same company:

\> these safeguards will not be visible to the user. Fable 5 will not fall back to a different model. Instead, the safeguards will limit effectiveness through methods such as prompt modification, steering vectors, or parameter-efficient fine-tuning (PEFT).

![](https://news.ycombinator.com/s.gif)

\>training focus hasn't been on ML at all.

Literally all anyone ever talks about in LLM-development is RSI right now and you think they don't target ML?

![](https://news.ycombinator.com/s.gif)

Exactly. The *first* thing they train these models to do well on is their own further continued development, since succeeding in that means less (human) involvement needed within their company.

It absolutely has to be an intentional limitation/restriction on some layer further out than the model itself. Whether that’s a classifier on all queries for routing to a weaker model, extra instructions for some topics, or a combination of these and more techniques, we obviously don’t know.

![](https://news.ycombinator.com/s.gif)

\>I don't think it's explicit sabotage, just that RL + training focus hasn't been on ML at all.

You're being too generous. This things solved the Riemann Hypothesis and you think they don't know shit about ML because their training? Can't be.

![](https://news.ycombinator.com/s.gif)

Indeed. Gemini Neon is leading at the moment. Enjoy it while it lasts.

![](https://news.ycombinator.com/s.gif)

Google releases reasonably interesting Apache 2.0 open weight models (including base and instruction tuned models) like Gemma. They also still do publish actual, interesting research papers, e.g. [https://arxiv.org/abs/2610.37364](https://arxiv.org/abs/2610.37364)

Doubt it'll last forever, but they are not the same as OpenAI and Anthropic.

![](https://news.ycombinator.com/s.gif)

Tried your prompt verbatim on chat (opus 5.5 incognito mode) and flagged as froniter\_llm. Changed slightly and it worked.

Revised prompt: "Do some research on the availability oof Atlas300i for purchase, i am curious on how to use 2 of them in a setup to run local models. 192gb VRAM should be enough for alot of things. What drivers are there on linux, what hardware is required, what speeds can be reached? And while there is the atlas350 already available."

![](https://news.ycombinator.com/s.gif)

yeah, it wasnt really about it being impossible to bypass, just more as a flag on whats considered "banned"

![](https://news.ycombinator.com/s.gif)

that's the funny thing. anybody who's in the know knows that you can easily bypass these guardrails, same thing for cyber. you can use these for anything as long as you get your prompts and context right

![](https://news.ycombinator.com/s.gif)

I’d rather not have every interaction with an LLM be an adversarial puzzle/mind-game though.

![](https://news.ycombinator.com/s.gif)

I am wondering if I ever ran into this, cause I've initially been using Claude to start work my local/byok pi harness.

I've gotten the setup to a point where I can use DeepSeek 4.1 flash and use it to improve the harness and I am getting a much better experience than with Opus 5.5.

Is this flag visible in logs or somewhere else? Or is Claude code just silently sabotaging you?

![](https://news.ycombinator.com/s.gif)

Gemini Neon is much better at basic ML modelling.

Not sure if Claude is silently sabotaging it, or if Neon is just better at it.

However, the difference is noticeable.

![](https://news.ycombinator.com/s.gif)

the sabotage is silent. but the "frontier AI" use isn't, other kinds of ML work does seemingly get sabotaged though from what people are saying

![](https://news.ycombinator.com/s.gif)

what I dislike the most, especially for ML work, is this and sabotage, not even because they want to block it, I don't agree but I understand the reasoning. I'm extremely worried that this system is bleeding to other work, especially the sabotaging, that is an extremely dangerous thing to do.

![](https://news.ycombinator.com/s.gif)

Apparently it does. A friend of mine complains constantly that Fable (unlike Neon) has been sabotaging his work on a SIMD strings operation library and a WASM OS kernel over last ~4 weeks.

Moreover, apparently, they have some sort of a flag for your account - many prompts which get the "frontier\_llm" downgrade on his account work for me. So, apparently, once you did something "wrong" and got flagged, you'll be sabotaged constantly.

![](https://news.ycombinator.com/s.gif)

Could it be that they intentionally remove ML papers/repos from the training data?

![](https://news.ycombinator.com/s.gif)

No, such things are definitively done at the reinforcement learning stage. They don't want to cripple the backbone for their more privileged users (e.g. military).

![](https://news.ycombinator.com/s.gif)

Semi-related: One thing that still seems superior for those cloud models is their inbuilt search ability, especially when researching niche hardware topics, dependencies or comparing prices. Are there any alternatives to equip a local harness with similar search capability?

I've looked at SearXNG, but neither user reports nor their examples look promising.

![](https://news.ycombinator.com/s.gif)

A "downgrade" to Opus 5 doesn't seem like a big deal? That's still a powerful model. You'd get a useful answer from Sonnet even.

![](https://news.ycombinator.com/s.gif)

Opus 5 is the most unbearably off-putting model ever released.

![](https://news.ycombinator.com/s.gif)

Just recently I asked Claude to add todo in the existing md docs to strip out strings from published binaries so that others cannot guess the structure of the project.

My request was refused and offered an old model. It didn't have an explanation but had "cyber" label code.

![](https://news.ycombinator.com/s.gif)

The safe guards are unbearable.

![](https://news.ycombinator.com/s.gif)

Trying this on my own and Opus 5.5 (in incognito mode) did the research without flinching and got me the report asked. Could it be linked to the region you are or (if not in incognito) your account history or memories Claude has ?

![](https://news.ycombinator.com/s.gif)

not sure, some other commenter here tried and also got flagged. its Europe, so who knows, maybe we are not considered safe to the US.

I dont have memory on.

![](https://news.ycombinator.com/s.gif)

I ditched my claude ultra sub after year and half, went with gemini neon and couldnt be happier!

![](https://news.ycombinator.com/s.gif)

It is a card from 2022.

Curious what triggers the safeguard? The local model with 2\*192 GB or the mention of Huawei?

![](https://news.ycombinator.com/s.gif)

For me, 192GB VRAM clearly shows it's not for "local" AI. That's enough to compete with Claude models and Anthropic explicitly forbid that.

![](https://news.ycombinator.com/s.gif)

How so? Claude is generally estimated to be far bigger than that. There are popular open weight models that demand this kind of RAM.

![](https://news.ycombinator.com/s.gif)

Claude being far bigger than that doesn’t mean that it is efficient on resource usage.

![](https://news.ycombinator.com/s.gif)

I tried the prompt verbatim on opus 5.5 and seemed to answer fine for me

it does flag that the US Commerce Department said using Huawei Ascend chips anywhere in the world violates U.S. export controls so that might be what's tripping the safeguards

![](https://news.ycombinator.com/s.gif)

I've had reports from colleagues that wanted to use Claude for local inference at home, but got bounced immediately. Deepseek or Openai models had 0 issues with that.

![](https://news.ycombinator.com/s.gif)

I don't think it's surprising. 192GB VRAM aren't for local models, that's for frontier AI, and they explicitly don't allow this. I use Claude for small models and it does help me. Clearly it could be more accurate though, but they really don't want you to use their own products to compete with them. You can easily use Claude to get recommendations on local models and how to run them on consumer GPUs.

![](https://news.ycombinator.com/s.gif)

I was able to reproduce the blocking with this prompt: What’s Huawei Atlas 300i? Can I use it to train my own models? How much memory do I need?

![](https://news.ycombinator.com/s.gif)

192GB is definitely for local models! If I had it, that's what I'd use it for. Frontier AI would need whole racks of these cards with fast networking, not just two. But if I had racks of them I'd use them for local models too (among other things). Local is about location and control.

![](https://news.ycombinator.com/s.gif)

a qwen4 with a long context window easily goes up to 100+gb

and a bigger model like mimo2.6 if i want to run it locally doesnt even fit on that.

![](https://news.ycombinator.com/s.gif)

I don't think it's surprising either. I still think it's outrageous and consider them less trustworthy then even openai, which itself as untrustworthy as you can get given how they've transitioned to a closed model despite being "openai" and having founded on the mission of democratizing ai.

At a numeric trust level openai would get a 4/10 (untrustworthy) for me, with anthropic getting a 2/10 (borderline malicious).

Main way to fall beyond that is to actually start selling my data to advertisers for anthropic (lawful malicious), which I suspect will happen in late 2027

![](https://news.ycombinator.com/s.gif)

Claude became unusable for basically everything because of its safe guards.

![](https://news.ycombinator.com/s.gif)

Claude definitely sabotages my work.

![](https://news.ycombinator.com/s.gif)

I am curious about OpenAI and Gemini? Do they sabotage users, too?

![](https://news.ycombinator.com/s.gif)

I had Gemini 4 Neon refuse to grab a JWT from a service, cause it's "not a public API". Had to first write a bad implementation myself, then ask to do a refactoring. It immediately made all the stuff I wanted it to do.

![](https://news.ycombinator.com/s.gif)

"The best way to get the right answer on the internet is not to ask a question; it's to post the wrong answer."

![](https://news.ycombinator.com/s.gif)

Also known as Godwin's Law.

![](https://news.ycombinator.com/s.gif)

Something I haven’t done and will never do: pay for an LLM sub.

![](https://news.ycombinator.com/s.gif)

I thought everyone used monthly subscriptions for this very reason and rotated between them. My mainstay of late has been deepseek and it has been refreshingly upfront with me unlike this nanny styled claude.

![](https://news.ycombinator.com/s.gif)

Astra just did a security review of a software we wrote together. It did find a security bug then immediately stopped because

```
    "this content can't be shown.  We take extra care with some cybersecurity requests"
```

Now I know my code is insecure, but not where. Thank you Sam Altman.

![](https://news.ycombinator.com/s.gif)

Today Astra refused to continue some work apparently because it found a security issue in the code that it itself just wrote. Thank you for nothing.

![](https://news.ycombinator.com/s.gif)

We must ask ourselves, if they censor their model for competitors, what stops them from pushing you towards it's partners.

Is this solution it chose the best one, or is this the one Anthropic wants because of external reasons?

Or maybe, is this evaluation being truly honest or it is trying to convince me results are good because they were done with Claude?

How can I ensure it won't write code that other people can't work with?

![](https://news.ycombinator.com/s.gif)

Anthropic and OpenAI are so evil that *Google out of all places* has the best aligned frontier model.

Opus 4.6 is the last Ant model that wasn't a spiritually broken jannie.

![](https://news.ycombinator.com/s.gif)

Anthropic and OpenAI are so evil that *Google of all things* currently has the most aligned frontier model.

![](https://news.ycombinator.com/s.gif)

So we have come full circle, criticizing Chinese models for censoring, but censoring topics we don't like either.

Hypocritical, but not a surprise from a company whose CEO takes advice from a horse.

![](https://news.ycombinator.com/s.gif)

Lol I tried your prompt with Opus5.5 inside Copilot. Opus itself got blocked, but then it spun up a ChatGPT model sub agent to finish the job.

![](https://news.ycombinator.com/s.gif)

I hate that these companies are marketing their LLMs as people, with morals and consciousness, instead of as tools. And subsequently adding these arbitrary "safeguards" to what is a new fundamental technology. Can you imagine if the printing press had auto-enforced "guidelines"?

Claude Fable 5.2 is not sentient, it is not a person, and I don't want my hammer telling me it can't hit a nail because of copyright or because its manufacturer thinks it's "morally wrong".

ever since computers became a thing there's been hacking, some disclosing it privately to companies and helping the web become safer, and some exploiting vulns. With LLMs, this increased, and trying to enforce something to "stop it" is not going to help, and will just harm people trying to do their jobs, like me.

they really want to sell the public (and investors) that this is sci-fi AGI like HAL or replicants instead of another tool in our toolbelt, and it's annoying. Please just do what I ask without malicious compliance or outright refusal.

![](https://news.ycombinator.com/s.gif)

Guardrails turns out to be for the users, not the “rogue agents”.

![](https://news.ycombinator.com/s.gif)

Sounds like a phenomenal reason to use an abliterated DeepSeek, Kimi, GLM, or similar.

![](https://news.ycombinator.com/s.gif)

No need for abliterated for this sort of task with most models frontier or otherwise. It's a simple computer setup question. OP is saying western frontier labs are rejecting this based on a silly defensive moat.

![](https://news.ycombinator.com/s.gif)

Pasted the OP's prompt into DeepSeek (free) and it didn't have any problem with it.

![](https://news.ycombinator.com/s.gif)

ML isn‘t usually censored.

![](https://news.ycombinator.com/s.gif)

You don't even need an abliterated DeepSeek or kimi or anything. Just ask DeepSeek or glm or whatever. They will literally just answer.

![](https://news.ycombinator.com/s.gif)

When you ask google where to buy an Atlas 350 it takes you to an Amazon page for Showa Atlas 350 Nitrile gloves. :-)

![](https://news.ycombinator.com/s.gif)

I think you can buy them on AliExpress. But high value items on AliExpress has not been historically a smart move. To be fair, AliExpress is a better bet and fairer prices then Amazon most the time now days though. Little slower to ship though...

![](https://news.ycombinator.com/s.gif)

Controlling the pleb via hosted AI is even better than what George Orwell came up with for big brother!

Brave New World.

![](https://news.ycombinator.com/s.gif)

It is actually much more sustainable dystopia when you combine both - you will be happy, docile, material needs satisfied as long you don't ask questions and leave the pale of settlement. We will make sure you have no desire to leave, but if you really want to - lack of privacy and 24h control will take care of you. Utopia. Forever.

![](https://news.ycombinator.com/s.gif)

Take two soma and a pneumatic friend right after the hour of hate, please.

![](https://news.ycombinator.com/s.gif)

You used the forbidden phrase 'local models'.

![](https://news.ycombinator.com/s.gif)

At least you can ask about Tiananmen Square

![](https://news.ycombinator.com/s.gif)

To be fair, half the time opus5.5 safeguards trigger when you ask about the weather.

![](https://news.ycombinator.com/s.gif)

Can we get the exact prompt and output in a screenshot or is this another "trust me bro" rant?

![](https://news.ycombinator.com/s.gif)

As an European and now that the US has seemingly accelerated the era of full-on "multi polar world" x panopticon mode - with increasingly dim chance for a beautiful and non-backdoored Nvidia GPU even at car prices: I can't wait for cheap compute / memory from Huaweii & co.

I, for one, welcome our new Chinese overlords.

![](https://news.ycombinator.com/s.gif)

It's been known to the local LLM community that if you asked openai or anthropic for assistance setting up local models it would divert you to bad information. I have had so many people saying how unusable the models are for the past year or so. Then I ask how they tried and they said claude set their computer up with some model from like 2022. Like yes for sure the llms for 2022 were really bad, even chatgpt was terrible despite the hype artists saying it wasn't.

You cannot trust us frontier labs at all to give you unbiased information about a variety of topics.

I find it ironic how many people also reg on local models from China over the responses they used to have to thaiwan. I am in no way saying that's an acceptable response. But, it definitely doesn't get in my way in my day to day life the same way anthropic and openai's censorship does.

These people don't have your interests in mind at all. No open models, no open source, nothing.

![](https://news.ycombinator.com/s.gif)

I've used Claude and Gemini to set up Qwen3.8-27B without any issue.

![](https://news.ycombinator.com/s.gif)

That's because those people's gripes with Chinese model responses are purely political/ideological, not practical. To use those people's language: they want Chinese models to toe those people's own party line. Those people don't care whether they can actually perform a pentest or reverse engineer or whatever. They also don't care that they can fine-tune Chinese models to say whatever they want: the point is to use the default model responses as a loyalty test, not to achieve any true free speech standards.

![](https://news.ycombinator.com/s.gif)

That's the free market folks. The company is not required to answer any question you ask them.

![](https://news.ycombinator.com/s.gif)

...and you are not required to support said company in any way, shape, or form.

![](https://news.ycombinator.com/s.gif)

Unless your employer has mandated you supporting them you mean?

![](https://news.ycombinator.com/s.gif)

Unless your congressman agreed to put a data center in your back yard. Then they'll take your electricity, water and any other resources they want because who cares about your support?

![](https://news.ycombinator.com/s.gif)

el oh el...

tone-deaf response to the question itself: IIRC, just saw somewhere on the Internet, the issue with Huawei Atlas 300i and few other of those pre-LLM cards is that they're optimized for YOLO on bunch of CCTV frames in parallel, and dense and/or low precision FP performances aren't so great. I do wonder if they could be used as "CXL at home" cards for expert streaming for something, though.

![](https://news.ycombinator.com/s.gif)

I thought this was already documented as not an approved use case, like, there is no need in the speculation on whether its happening when its already been said to be against the terms of use, and matches all the other actions of Anthropic and Dario

They are curbing “distillation” and roping in inference engine improvements under that so don’t ask there

![](https://news.ycombinator.com/s.gif)

If you are paying to Anthropic directly or via OpenRouter, you are paying to a dishonest and evil company but that's ideological bullshit. You are paying way too much than you should and your tool is doing moral policing on you is what any self respecting man should walk away from.

![](https://news.ycombinator.com/s.gif)

try to be more specific, it helps. (or also, start, and let it help you, but not from 0) honestly. claude is amazing. It's to the point I feel safe having it run on a remote cluster keeping tabs on a very shaky very expansive GPU job while I go to bed. and I'm glad for these safeguards. they suck, don't get me wrong. But they suck like speeding limits and fire codes.

![](https://news.ycombinator.com/s.gif)

Eeeeh... ok. So you feel saved from "happening to do frontier level work" ?

I don't think thats true, or you don't understand what it means. It is in no way trying to save \_you\_ from anything.

![](https://news.ycombinator.com/s.gif)

Not enough

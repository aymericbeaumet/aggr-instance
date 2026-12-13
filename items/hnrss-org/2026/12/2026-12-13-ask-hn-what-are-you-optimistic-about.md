---
title: 'Ask HN: What are you optimistic about?'
link: https://news.ycombinator.com/item?id=50872798
source: hnrss-org
published: 2026-12-13T04:16:47Z
updated: 2026-12-13T04:16:47Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- joddystreet
summary: 'I’m trying to do a Brockman/edge.org (https://www.edge.org/annual-questions) style annual question series on HN. Link to the question on edge.org (https://www.edge.org/annual-question/what-are-you-optimistic-about) Comments URL: https://news.ycombinator.com/item?id=50872798 Points: 315 # Comments: 650'
content: extracted
html: 2026-12-13-ask-hn-what-are-you-optimistic-about.html
html_truncated: true
---

![](https://news.ycombinator.com/s.gif)

Local AI.

Just a few months ago running anything of marginal use required me to connect my two laptops via Llama.cpp RPC for a combined 14GB of VRAM.

Now I have Qwen4 running on Strata at 40+ tok/s and 500k of context and it's noticeably smarter than anything that would barely run on my hardware back then.

It's not in the same league as frontier models, but it's *good enough* and I'm still amazed this runs on what amounts to a gaming laptop.

On the image generation front MOSS-Image blows out of the water anything available two years ago and runs on a proverbial potato.

![](https://news.ycombinator.com/s.gif)

I just got a Mac mini M5 Pro 64GB, and WOW Qwen is amazing on this thing. 1M context and sustained 140+ tk/s. This truly feels like the local Claude Code experience I've been dreaming of for a long time.

![](https://news.ycombinator.com/s.gif)

Right now, Gemini Neon is tuning Strata+Qwen4 for me. I keep seeing really good numbers in the logs so I'm hoping the performance increase persists.

At the moment, unsloth Qwen4 35B-A3B QK\_4\_XL is doing about 140 tokens per second. This is on an Nvidia RTX 4070 12GB in an AMD Ryzen 7 7800X3D with 64GB ram. It's definitely fast and smart enough for most coding tasks I care to throw at it.

![](https://news.ycombinator.com/s.gif)

165 tokens per second sustained, 188 toks/sec max!

And at least according to Gemini, no loss in quality/accuracy.

![](https://news.ycombinator.com/s.gif)

Can you provide more info about what you're doing exactly? Recompiling strata with performance fixes? Any specific prompts?

![](https://news.ycombinator.com/s.gif)

Correct is better than fast. So step up to q8

![](https://news.ycombinator.com/s.gif)

This model works pretty well even at IQ3\_XSS quant.. provided you do not go over ~200K. At Q4\_XL, you can go up to 400K. Quality degradation is not really noticeable.

![](https://news.ycombinator.com/s.gif)

Do you have any links to comparisons between the 2, specifically for accuracy? Would be very cool to read about!

![](https://news.ycombinator.com/s.gif)

Qwen 4 quantizes really well, so it's not really needed.

![](https://news.ycombinator.com/s.gif)

my learned experience making tools for developers: people will choose "fast and wrong" over "slow and correct" almost every time.

![](https://news.ycombinator.com/s.gif)

I've been paying attention the possibilities of local models editing their own weights. Two papers out last month just on HN and the more interesting one was from a small research team, not a big lab. So once the point hits that we can actually improve things on the fly instead of needing huge training times, things will get super fun.

![](https://news.ycombinator.com/s.gif)

Yes! Half the reason I'm even getting these sort of rates is multi token prediction and ISTA-DASLab's quantisation of Qwen, which combined add up to 50% faster generation. The latter wasn't designed for this purpose, but it allows for more experts to reside in my paltry 8GB of VRAM.

![](https://news.ycombinator.com/s.gif)

I'm about to order Mac Mini(M6 & 32GB RAM) for local AI development. I consistently run out of Claude Ultra weekly usage, so delegating easier tasks to local AI feels like a step in the right direction.

![](https://news.ycombinator.com/s.gif)

That is good, but have you tried using other harnesses + inference provider combos aside from Anthropic?

I wonder if there are even weekly limits if you just used OpenRouter or something

Though I also don't know what you are doing to hit what I assume must be a really high limit lol

![](https://news.ycombinator.com/s.gif)

I would wait for 2027 to see what hardware come out. Your idea of an M6 mac mini only has 170GB of memory bandwidth.

You could easily use openrouter to delegate things out to save yourself money on claude ultra and sit the memory bandwidth / price out a little bit longer.

![](https://news.ycombinator.com/s.gif)

Consider looking for an older Pro (with more RAM), or whether you can build any system around the Radeon R9700. Memory bandwidth is genuinely limiting even with the M6’s stronger neural cores.

![](https://news.ycombinator.com/s.gif)

GLHF, even with 96GB VRAM I cannot find a local model that is good enough to not need a ton of hand-holding and fixing lots of issues afterwards, while Astra keeps understanding what my prompts mean immediately and what constraints it has to follow from AGENTS.md. Hopefully they'll get there soon, I've been waiting for a "good enough" model since spring 2025 :)

![](https://news.ycombinator.com/s.gif)

if you haven't yet, I suggest trying oun Qwen 3.8 Flash Next. It's the first one where I felt like I didn't need to be that specific with my prompts

![](https://news.ycombinator.com/s.gif)

\> while Astra keeps understanding what my prompts mean immediately

I remember when people said that about GPT-4, or Opus 4.6 later, but the goalpost keeps moving when it comes to local models.

Sure Astra and Fable are more powerful than local models, but they are so in the same way a sport car is more powerful than a Honda Civic, and, unless you're a racing pilot, that extra power isn't changing the way you commute and it's mostly a status thing.

![](https://news.ycombinator.com/s.gif)

Local models on consumer hardware are not yet at the good-enough point for more than toy tasks. To rework your metaphor, local is a bike and cloud models are Civics and 5-series BMWs for Opus/Fable respectively. The average person can't realistically do a 40 mile commute on a bike, but you certainly can in a car.

![](https://news.ycombinator.com/s.gif)

\> I remember when people said that about GPT-4, or Opus 4.6 later, but the goalpost keeps moving when it comes to local models.

Could also be that it wasn't me who said that, and you're talking with a different person now :)

\> that extra power isn't changing the way you commute

I dunnno about you, but I definitely have to spend way more time fixing things after models like Qwen 3.8 Flash Next compared to even GPT-5. Maybe my prompting style favors GPT as I've interacted a lot with those models, or maybe GPTs at this point has enough of my code to adjust to me, I dunno.

But if using a Honda Civic means I have to spend double the amount of time to do the same thing I could do with whatever sports car you're referencing, then yes I'll go for the sports car if I can afford it, given no other requirements or analogies.

![](https://news.ycombinator.com/s.gif)

Underneath the moving of goalposts is how hard it is becoming to innovate in a commercially viable way, given the glut of cheap code and product making.

![](https://news.ycombinator.com/s.gif)

Ehhh Camrys and sports cars gets you to the same place. Local models will not get you to the same place frontier ones will “but more slowly” or whatever. They are truly less capable, even as capable as they can be.

Like just take context alone. Or the ability to run multiple frontier models at once, which your local hardware will never be able to do.

![](https://news.ycombinator.com/s.gif)

Honestly if you can find the M4 Pro mini with 48 or 65gb ram it'll be far more useful, you arent getting 32gb you're getting about 28gb due to macos holding part of the ram. The M4 Pro @48GB ram can run the Qwen 4 and 3.8 models really well - but ignore anyone lying about being anything close to Claude levels of model, there's a consistent group of either people clearly clueless or with a weird vested interest in lying to you about how good these models are - they are good, but not claude or gpt levels of good.

![](https://news.ycombinator.com/s.gif)

Same! I just finished building my Homelab a few days ago (NAS + local inference server) and I’m excited to start replacing Alexa with local models.

![](https://news.ycombinator.com/s.gif)

I know people like it for 100% privacy but you can really do most with aws bedrock since they don't keep any user data except for Fable class.

![](https://news.ycombinator.com/s.gif)

I’ve been using Proton Lumo lately and while it’s not the same class as Claude et al., it’s been very solid and *seems* private “enough.”

I haven’t given it any personal docs (emails, cloud storage, etc.) mostly just been throwing small projects at it, and I’ve been pretty pleased with the results

![](https://news.ycombinator.com/s.gif)

How do someone like me can install something like this on my PC without claude/gemini helping me?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Benchmarks from my setup (128K context, cold, max 512K supported, fully in VRAM):

Qwen4-35b-a3b on single RTX 3090:

1\. 7K+ prefill and 240+ decode, single stream.

2\. At 4 streams: TTFS: 0.03 → 2.55 s, mean 1.32 s, decode jumped to 464/s aggregate.

On vast.ai, my daily cost of running this is just 4$. And quality: bloody brilliant. For 95% of my usage, this is enough.

![](https://news.ycombinator.com/s.gif)

can you please provide the quantized model and inference engine you are using. Thanks!

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\>Now I have Qwen4 running on Strata at 40+ tok/s and 500k of context and it's noticeably smarter than anything that would barely run on my hardware back then.

If you have MI50/60 series cards, Qwen can achieve 150-240 tps decode and Inkling about 85-100. :) Costs about ~$500.

Qwen4-35B-A3B and Inkling-2-Mini pretty much do ~1:1 in answers, but I heavily prefer Inkling's answers because they're often short, to the point, and don't make errors while over-explaining stuff in my benchmarks.

Qwen is a great agentic-worker bee where I don't care about what the answer is, and just get the task done though.

![](https://news.ycombinator.com/s.gif)

I tried Inkling, but on my setup (Framework 16) it's really slow - around 7tok/s.

For the tasks I gave it, it was definitely smarter than QFN, but I couldn't get past the fact that it took so much wall clock time to get there, especially that prefill was proportionally as slow and with longer contexts this makes all the difference.

That card is currently really cheap and I'm tempted to get it, but IIRC it's a datacenter device, so I would have to organise my own cooling.

![](https://news.ycombinator.com/s.gif)

If you like Inkling because it’s curt, you need to try the Swift mod of Qwen. Voodoo magic.

![](https://news.ycombinator.com/s.gif)

I don't "like" it because it's 'curt' per se, I like it because it just gives answers, and doesn't tend to overexplain. Qwen tends to give an answer, and then tries to justify/explain itself by giving examples and making mistakes THERE, which gets super irritating. You basically go "Yeah I see...wait what? Wtf are you on about?"

![](https://news.ycombinator.com/s.gif)

Same. I've been using Qwen4 for the last couple of weeks for coding. I'm leading a local inference project at my work and get to dig deep into hardware, engines, kernels, and the gpu platform for local inference.

![](https://news.ycombinator.com/s.gif)

it runs at 15tok/s on my 2019 cpu rig. What amazing times.

![](https://news.ycombinator.com/s.gif)

What cpu you are using?

![](https://news.ycombinator.com/s.gif)

What's the setup on which you're getting this rate? The other day I tried to tell my coworker that his 2016 gaming rig would probably still run it, but he was sceptical.

![](https://news.ycombinator.com/s.gif)

I am happy that you are a happy user.

How does your optimism with respect to local AI interact with the existence of bad actors?

A super-chemist or super-virologist or super-hacker in every terrorist cell?

![](https://news.ycombinator.com/s.gif)

Completely unworried about it. Government or megacorp monopoly on AI is significantly more likely to cause massive harm.

![](https://news.ycombinator.com/s.gif)

\> Government or megacorp monopoly on AI is significantly more likely to cause massive harm.

I can't help but notice the timing between the string of recent public breaches, and the controversial push for banning open weights.

If I were an authoritarian government and/or a company in bed with one, trying to push such unpopular controls, I'd definitely coordinate to do what we're seeing unfold. You can even say it's coming from Iran!

![](https://news.ycombinator.com/s.gif)

Next would be ban of the libraries and wikipedia I suppose.

You need to ban LLMs as a whole because if you would ask separated tasks of the making process, eg. what happens when these two materials react and how to manage the reaction you would be happily given an answer. This is just fear marketing.

![](https://news.ycombinator.com/s.gif)

cool rhetoric bro i wonder where i have seen that before

![](https://news.ycombinator.com/s.gif)

Local AI will enshittify every OS, what's there to be optimistic about

![](https://news.ycombinator.com/s.gif)

I find that a curious assertion, on two fronts:

I don't see Microsoft pivoting away from a perfectly good excuse to ship your data to their cloud. Apple or perhaps Google, \_maybe\_?

And while I imagine AI-focused Linux distros will arrive (should they not already exist), I wouldn't really call 'yet another distro option' "enshittification".

![](https://news.ycombinator.com/s.gif)

Why do you think Microsoft would pivot away from shipping data to their cloud just because there is local AI? It would probably just amplify the data that's shipped to their cloud.

![](https://news.ycombinator.com/s.gif)

De-digitalization and de-globalization of culture. I think that with everything inevitably getting swamped by AI content factories, a significant number of people will crave interactions with real people and their idiosyncrasies, which will become increasingly hard to find online.

A bit like the Arts and Crafts movement in reaction to the Industrial Revolution.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Most negative trends blamed on AI existed before, just less severely.

Sameification happened from 2000 to 2020 due to globalization. Compare "Lost In Translation", a 2003 movie on the challenges faced by an American living in Japan, to the challenges one may have faced in 2022 (right before ChatGPT). Or any other country.

Social interactions never recovered from Covid.

![](https://news.ycombinator.com/s.gif)

I’m currently sitting at a coffee terrace in Marseille, hundreds of people around selling of buying small things at a flee market on the largest square of the city ; the rest drinking beers and coffee, playing cards, dice games. Happening every other day here.

There’s a vivid world out there for whom wants it, full of social interactions

![](https://news.ycombinator.com/s.gif)

May I ask: why do you choose to read and answer a comment on Hacker News, if you are outside surrounded by people?

![](https://news.ycombinator.com/s.gif)

Always tempting to open up a webpage while waiting for a friend :)

![](https://news.ycombinator.com/s.gif)

<3

![](https://news.ycombinator.com/s.gif)

mediterranean culture is also quite vibrant and pro-social (for better or worse) but yeah, the normal world is in reach

![](https://news.ycombinator.com/s.gif)

\> There’s a vivid world out there

... full of the same eggs benedict, avocado sandwiches, and americanos ~ all advertised on a charming little chalkboard

![](https://news.ycombinator.com/s.gif)

Well, all of this is rather cliché, of course, but perhaps that’s exactly why it creates such a warm, familiar, and relaxed atmosphere. Everything feels comforting and familiar. After a year of exciting new developments, but also plenty of uncertainty about what lies ahead, perhaps this is exactly what we need at this time of year.

![](https://news.ycombinator.com/s.gif)

Jakob’s law

![](https://news.ycombinator.com/s.gif)

The wonders (big or small) of the world are not found in products for purchase!

![](https://news.ycombinator.com/s.gif)

In gentrified areas, sure ; but there’s much more to explore in every city

![](https://news.ycombinator.com/s.gif)

I say this as nicely as possible: that type of observation is usually telling on yourself.

![](https://news.ycombinator.com/s.gif)

Neither of the characters in lost in translation live in Japan. They also don't really struggle that much due to the language barrier and honestly the movie isn't really about that. Its significantly more difficult to move around 2020s China than it was to move around 2003 Tokyo

![](https://news.ycombinator.com/s.gif)

Oh, definitely. I don't blame AI for the trend, just for its acceleration. The enshittification singularity, if you will.

![](https://news.ycombinator.com/s.gif)

From that perspective, AI is just the wake up call for our bad relation with media.

![](https://news.ycombinator.com/s.gif)

Not really. Throughout my life, it has been fairly easy to avoid mainstream culture. There have been plenty of niche communities to engage with. But now, if those are online, they are getting completely blasted by low-effort AI-generated content, without much of a way to protect themselves other than closing themselves off further.

In my view, discovering new things online that interest me is getting harder by the day.

Of course, this bad behavior is not something inherently evil in AI. It's all-natural, meaty humans grifting for quick bucks or farming for attention wielding those AIs.

![](https://news.ycombinator.com/s.gif)

\> In my view, discovering new things online that interest me is getting harder by the day.

I'm building a search engine over every local history document I can scrabble together - not for me, but to augment an AI in research mode. Yesterday it bore its first fruit - a rain of frogs(!) happened in my home town in 1954.

I'm strongly in the "social media bad" camp - I lament the move from forums to facebook/reddit - but AI's giving me a lot of new strings for my hobbyist bow.

![](https://news.ycombinator.com/s.gif)

You described part of the problem perfectly. A lot of cultural spaces moved partly online. Of course local communities still exist but a lot of sharing and communication happened also in internet spaces. Those same spaces were plundered for resources shared openly and now flooded by people "appropriating" the signals of the community. It reminds me of the script kiddies of the early 00s-10s, when there was enough knowledge and tools for low-skilled people to kinda posture as belonging to an in-group they had no idea about, but the scale and breath is just incomparable to anything I've seem before. It starts infesting every aspect of society, including the majority of work places.

But, like you, if I'm optimistic about any aspect, it's some people understanding what they have been robbed of and try to reclaim some agency in their lives.

![](https://news.ycombinator.com/s.gif)

We absolutely also need global online communities for all sorts of reasons. I'm just not very optimistic about them at the moment. I hope that there is a better solution here than making everything invite only and that life, uh... finds a way.

On the other hand, when it comes to in-person meetups and activities, I do see positive developments in my city of various groups growing.

![](https://news.ycombinator.com/s.gif)

\>It starts infesting every aspect of society, including the majority of work places.

the incompetence of some people i've seen is staggering. every single workplace I was at had one/two people per team that didn't really do anything, except look like they were working.

![](https://news.ycombinator.com/s.gif)

\> a significant number of people will crave interactions with real people and their idiosyncrasies

I personally hope live music performances become more valued and sought after.

\> which will become increasingly hard to find online

In parallel, I hope technologies/platforms emerge that are either entirely free from AI bots, or at minimum can accurately tag real humans through some kind of verified/vouched web of trust without sacrificing privacy. The likes of Nostr would be a building block, but more is required for the complete vision.

![](https://news.ycombinator.com/s.gif)

\> I personally hope live music performances become more valued and sought after.

Even before the AI era I always enjoyed that most churches still had “amateurs” making music every Sunday. There’s something about regular people doing something for the joy of it. Not to mention how amazing it is to hear four part harmony from a whole church congregation with a few babies crying to accent it.

Now in the AI era it’s even more of a respite from the world.

![](https://news.ycombinator.com/s.gif)

Also even outside of church, it's refreshingly common to find community bands, hobby bar bands, etc that have a similar amateur comfort to them, depending on your area.

![](https://news.ycombinator.com/s.gif)

I predict that AI by itself will drive deglobalization. As it gets cheaper and cheaper to develop anything, why rely on a global provider that is indifferent to local needs?

For example, I low-key hope/expect that eventually we'll get to the point where towns roll their own social platforms and provide safe digital communication just because this sort of thing is always needed and will be cheap.

![](https://news.ycombinator.com/s.gif)

We have all of these and non of them work because we don't want social networks.

In germany you have nebenan.de (nexttoyou) you don't want to interact with random people around you.

![](https://news.ycombinator.com/s.gif)

I would love to see that, I truly would.

I kinda doubt the market incentives, though.

The social platform market is intensely lucrative, and the degree largely corresponds with the scale/scope/size.

And this results in a situation where a small/local/niche platform must charge users or solicit donations, while a large-scale platform can effectively pay/reward users for using it.

![](https://news.ycombinator.com/s.gif)

Is it really the coat of development that prevents niche social platforms from becoming more frequent? I think the key is distribution - ie how much easier is it to join group on fb instead of registering in unknown platform. AI could only contribute to the awareness of personal data and incentives to keed that info safe

![](https://news.ycombinator.com/s.gif)

\> a significant number of people will crave interactions with real people

I agree with this and in fact that's what I'm trying to do every single day, but I have to make it a bit darker than you present it. People worldwide are getting older. Young people are increasingly a minority. As we age, we will increasingly look for more social contact, but the trend of our species diminishing in numbers has been set long ago.

My optimism is other people's horror: I think humanity as a species is done. The future does seem to belong to creatures able to grow together with technological singularity. We are currently the analog versions of those that are to come after us. I don't think it is bad. We still leave our imprint, and others will grow from it. It shows evolution really works, but we aren't going to continue-we are just another stepping stone.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Why de globalization would be a good thing?

![](https://news.ycombinator.com/s.gif)

It’s what I think makes people sad and alone nowadays. We were not ready for the information spread speed and we weren’t ready for the amount of it. Not related things attack you from all the sides, with zero real impact on your life but you spend your time and cognitive buffer on them.

![](https://news.ycombinator.com/s.gif)

This is why I think it's vital for humanity to start living off Earth. I think it's just too easy for one culture to take over the planet.

With other societies away from Earth, we can have more diversity.

![](https://news.ycombinator.com/s.gif)

the constraints and technocological dependency will make living off earth an authocratic nightmare. either cults or utilitaristic hyper liberalism will rule precisely because it's a technological endeavour, you dont get the "kontingenz" of nature.

![](https://news.ycombinator.com/s.gif)

\> I think that with everything inevitably getting swamped by AI content factories, a significant number of people will crave interactions with real people and their idiosyncrasies, which will become increasingly hard to find online.

Why do you think AI content will drive a desire *and capacity* for real human interaction when years and years of social media has had the opposite effect?

Everywhere you go, large numbers of people, especially young people, walk around like zombies, glued to their phones doomscrolling, brainrotting on TikTok, etc. In many countries, people have fewer friends, are more disconnected from their families, aren't having sex, etc.

What is it about AI content, which many of them can't even distinguish from human-generated content, that makes you think they'll wake up?

\> A bit like the Arts and Crafts movement in reaction to the Industrial Revolution.

The irony of the Arts and Crafts movement was that it was fueled by industrialization. Wealthy industrialists became patrons and bought the art, some of the founders of the movement were are able to participate and fund the movement because they came from wealthy industrialist families, and industrialization was the foundation of a middle class of workers who had time and money for hobbies.

It's hard to see AI producing this type of dynamic. Yes, there are a number of people getting insanely rich from AI, but it's an insanely small minority of the population, and there's little evidence to believe that AI is going to revitalize the middle class, let alone produce jobs. It's way more likely that AI is going to cause significant job losses than it is that AI is going to create new jobs.

![](https://news.ycombinator.com/s.gif)

From your lips...!

I invested in a third-space type venture. If you're right, that stuff should start going cash flow positive any time now.

![](https://news.ycombinator.com/s.gif)

Absolutely.

Why would I watch some Hollywood brainrot that \*almost\* meets my needs when AI can generate locally brainrot that \*exactly\* meets my needs? And then that leads to “well why would I pay to go watch Taylor Swift live, I never heard any of her music?” which means there is more money leftover to go watch Hans Mustermann bang on Caribbean drums in the local youth center.

![](https://news.ycombinator.com/s.gif)

\> de-globalization of culture.

reminds me that I want the left/globalist's "we're all different, and that's great!" and the racist/nationalist's "we're all different, and that's horrible!" both to die out in favour of "we are, by and large, ridiculously similar, with only minor nuanced differences, with all the fun being to see and identify the parallels of each culture." Because honestly, there's a lot less new under the sun than people so often claim, just because they don't know any better, on either side. Also, of course, because everyone wants to feel special about themselves.

But then I write this in an english-language forum, a language whose origin country can be racist to a hyper local degree. I sometimes worry they can even be racist to their next door neighbour simply for not being sufficiently related to them.

![](https://news.ycombinator.com/s.gif)

I really hope that’s the case, and doesn’t end up boosting isolationism and nationalism

![](https://news.ycombinator.com/s.gif)

I would do anything for that to happen. Hopefully everything digital goes to shit due to AI.

![](https://news.ycombinator.com/s.gif)

A cure for my blood cancer. I feel like I’m one of the last people to die from it or one of the first to be cured from it based on how fast things have developed in the last 5 years. Huge strides.

I’d love to be involved in that journey but have been having trouble finding out how

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\>He underwent rounds of radiation and chemotherapy so intense that four blood transfusions were required to keep him alive.

Is this abnormal? I assumed most people receiving chemotherapy need multiple blood transfusions due to the cancer treatment killing large amounts of rapidly dividing cells, which happen to include blood cells.

![](https://news.ycombinator.com/s.gif)

Blood transfusions may refer to either red blood transfusions or platelets transfusions. The later is a bit more common for certain types of cancers.

So, it's not totally common, but not unheard of.

![](https://news.ycombinator.com/s.gif)

Yea, that and losing platelets which cause lots of large bleeds. I certainly got a lot more than 4 blood transfusions.

I think I got that much in a week several times over a year along with platelets and daily injections to increase white blood cell replacement.

![](https://news.ycombinator.com/s.gif)

I have nothing else to say other than wishing you enormous luck and success in beating this.

And enormous respect for your optimism despite the terrible hand you've been dealt.

With all my heart, I hope you win and beat your cancer.

![](https://news.ycombinator.com/s.gif)

I wish you all the best and all the luck in the world, keep fighting and stay strong!

As to finding out how you could try Ask HN? Maybe there's enough network to contact the proper people

![](https://news.ycombinator.com/s.gif)

Not OP, but I’m sure this is the kind of thread they were hoping for from the post. I have hope for you.

I wish you all the best!

![](https://news.ycombinator.com/s.gif)

What type do you have if you don't mind me asking? I myself live with chronic myeloid leukemia. When it comes to my type, I remember hearing and reading about the now latest treatment being tested. That was 10 years ago. So I hope things will speed up from discovery to availability.

![](https://news.ycombinator.com/s.gif)

I'm likewise hoping for a cure/diagnosis of my chronic fatigue

![](https://news.ycombinator.com/s.gif)

My father is fighting blood cancer right now. Amazing stuff already in the pipeline or rolling out but I also hope we see a cure (or significant treatment improvement) hit development in the next year.

![](https://news.ycombinator.com/s.gif)

I was also going to point to sid sijbrandij's story. Of course, being a founder of a successful enterprise is a bit of a cheat code, but his story is inspirational nonetheless.

I wish you all the best on your own journey!

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

G-d bless you and wishing you luck.

![](https://news.ycombinator.com/s.gif)

Completely off topic, but I don't think I've ever seen anyone censor the word 'God' before -- why do that?

![](https://news.ycombinator.com/s.gif)

I can't speak for OP, but this is common in Judaism for these reasons:

1\. Uttering or expressing God's name for frivolous purposes is seen as sacrilegious. Therefore, out of respect, using God's name is generally to be avoided in most circumstances; and,

2\. You are not allowed to erase the name of God. Therefore, writing it down in the first place, even with respectful intent, is to be avoided, because then you could not destroy the medium on which it is written.

![](https://news.ycombinator.com/s.gif)

Huh. Interesting, thank you. Would have thought that if it was seem as potentially sacriligious or profane to write the name, then writing it and simultaneously censoring it would be just as bad?

![](https://news.ycombinator.com/s.gif)

Good luck, hoping you’re in the 2nd camp!

![](https://news.ycombinator.com/s.gif)

We are now in the age of serious rapid discovery thanks to AI improving fast and solving unsolved mathematical problems and achieving what we thought was off limits.

Given it's effectiveness in those areas, I hope that it is not long until we can see ASI tackle extraordinary problems including curing hundreds of diseases and cancers.

I wish you all the best of luck and success in beating this cancer and that ASI can be used to get rid of all diseases and cancers for good.

![](https://news.ycombinator.com/s.gif)

For my country, Ukraine, to end the war on terms that would allow us to live our lives.

![](https://news.ycombinator.com/s.gif)

I wish you good luck! These years are so hard for your people.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Why are you optimistic about it? Seems like there is no solution in sight and this conflict can and will drag on in some shape for decades. The few of my friends and relatives still living in Ukraine along with the many who have left are all pessimistic about formal peace being achieved anytime soon. And practical peace is even further from there.

Even after the military attacks stop, the mines in the minds of people will remain, along with the immense irrepairable societal and demographic damage. And those will take decades more to recover and many never truly will.

That being said, people live their lives and many chose to stay there despite having an opportunity to leave. Of course they are not the same lives they had pre 2022, but also many aimless individuals have been shaped and given purpose by the war and have become quite accustomed to it. So yeah, if by living our lives you mean pre 2022 or pre 2014 lives, I am even less optimistic about that, even though I really really want to be.

![](https://news.ycombinator.com/s.gif)

What on god's green earth is wrong with you? It's an opinion and he's got every right to be optimistic about what he wants. There's no reason for a counter-opinion here. Go start your own 'What I'm pessimistic about' thread or your own pro-suicide hotline. Bet people would love to call you when they're having a bad day.

![](https://news.ycombinator.com/s.gif)

In this god's green earth my life has been turned upside down by the armed conflict. This is a discussion and we were having one until you began trying to police what opinion can be voiced.

![](https://news.ycombinator.com/s.gif)

Its a valid question. If someone said that they're optimistic that P!=NP surely you can ask why they feel that way.

![](https://news.ycombinator.com/s.gif)

I am optimistic about that too!

![](https://news.ycombinator.com/s.gif)

I’m optimistic that the wild improvements in renewable energy (particularly cost reduction in photovoltaic panels and batteries) will reduce CO2 emissions and the political and economic power of the Gulf states, Russia, and the US while raising the quality of life for billions of people.

![](https://news.ycombinator.com/s.gif)

The EU has known about this issue for the past 5 years, and so far has (seemingly) done very little. In my country this month the standard electricity price (if you are on monthly pricing, which most people are) will be close to 50c/kWh - up from around 15-20c/kWh this time 5 years ago.

Summers are a completely different story though, as solar has grown a lot, but winter is when most people in Europe need energy.

What progress is there to be optimistic about that the media has missed? (Honest question, no pessimistic replies please)

![](https://news.ycombinator.com/s.gif)

Its hard to say what you or the media talks about though:

The explosion of Solar/Wind and Batterie in 3th world countries will overall reduce prices for oil and gas and reduction of co2. Reduction of co2 is the biggest win for you and me due to reduced cost of the climate change.

Nonetheless: the advantages of heatpump, converting 1 unit of energy into 3-6 units of energy, reduces further the need for oil and gas + more wind energy allows for relevant energy savings in winter and more co2 savings in winter.

More batteries on the grid will help getting rid of the shutdown costs we are also paying with the energy bill.

A lot more and cheaper renwable energy across the planet should reduce energy costs in eu.

![](https://news.ycombinator.com/s.gif)

Assuming you are in Europe, this is the result of marginal pricing in markets. While cheap renewables grew in the % of energy produced, they never set the marginal price. Now, as they become more and more common, they start to set the marginal price occasionally, and will do more and more. But in theory you could get to a market where 90% of energy is produced at 0$/kwh and still pay a ton for energy because the last 10% is expensive. This can be fixed with PPAs, sensible subsidies (your bills are paying renewable generators way above market due to contracts made 10+ years ago), batteries, zonal pricing and good grid planning (right now there are a lot of stupid grid investments, especially in the UK, due to the lack of zonal pricing).

![](https://news.ycombinator.com/s.gif)

In the U.K. electricity price is whatever gas charges, due to planning restrictions meaning that the cheap renewable generation can’t get to where it’s needed

These aren’t problems needing technical solutions.

![](https://news.ycombinator.com/s.gif)

\> These aren’t problems needing technical solutions.

While there may be political causes, technical solutions are desperately needed. The market force of cheap renewable energy is considerable. Politicians can only ignore it for so long.

![](https://news.ycombinator.com/s.gif)

\> *renewable generation can’t get to where it’s needed*

In the UK (and Germany also) the day-ahead market also doesn't model this properly. It operates in a single zone and matches bids and offers as if there are no such bottlenecks.

So first, cheap wind energy from the north gets sold to the south in the day-ahead market. Then on the day itself, the grid operator has to curtail the wind energy and pay a steep price in the intra day and capacity market (to the gas plant operators) to fix things up.

This is probably very lucrative for the gas plant operators. So I wouldn't be surprised if they lobby against better north-south connections, and against more sane pricing zone structure.

\> *price is whatever gas charges*

IMHO marginal pricing is a red herring; it's what efficient markets with the alternative pay-as-bid would converge on anyway so I don't see it as a problem. The real problem is the lack of transport capacity and pricing zones.

![](https://news.ycombinator.com/s.gif)

In times where gas is needed for power, it’s the same in the EU spot market. Unfortunately, that’s the case whenever Europe isn’t sunny or super windy. Even if we had enough storage to get all of Europe through the night, there are just weeks and weeks in winter where there’s neither enough wind nor solar power.

![](https://news.ycombinator.com/s.gif)

Weeks and weeks is overstating it somewhat. Winter is more windy than Summer. Plus the weather is not the same over all of the continent, it’s windy *somewhere* in Europe, the trick is to transport it.

![](https://news.ycombinator.com/s.gif)

There are technical solutions, most notably laying high voltage cables to transport the power, or adding short-term storage at source and destination to keep the existing cables at full capacity more of the time, or developing floating wind farms so that they can be placed in deeper waters but closer to where they are needed.

(All of which are in progress)

![](https://news.ycombinator.com/s.gif)

If you power your home and car with solar in the summer that's a lot of money that can be saved and spent on energy in the winter, no?

![](https://news.ycombinator.com/s.gif)

It’s pretty optimistic long term for poorer regions of the world

![](https://news.ycombinator.com/s.gif)

Just wait until you get a bunch of data centers that will outcompete the regular folks in the energy market. They have all the leverage while you do not.

In finland Google already made under the covers multidecade deal with an energy company to buy their energy at a very convenient rate. Who do you think will pay the difference between that an the minimum profits required by the owners of the business. The retail users of course.

![](https://news.ycombinator.com/s.gif)

This is already happening in Ireland, which has the highest cost of electrity in Europe, in a country struggling with large housing shortages, serious % of inward migration (deliberate policy choice), and general cost of living, which has gotten much worse since Covid.

[https://www.theguardian.com/world/2026/dec/11/ireland-expens...](https://www.theguardian.com/world/2026/dec/11/ireland-expensive-household-electricity-europe-datacentres)

![](https://news.ycombinator.com/s.gif)

Yep, we've all read about the warnings from Ireland now across Europe as the data center building mania picks up pace.

The Irish are really the ones who should remember what is like when the capital owning class extracts the resources and leaves the local people to starve.

![](https://news.ycombinator.com/s.gif)

where I live, people are cutting out forests and replacing them with solar panel wastelands. It's a disaster. It reduces carbon emissions though.

![](https://news.ycombinator.com/s.gif)

Somebody most probably already did the math on that, but I'm not sure if it reduces the carbon emissions if you account for the missing trees which are basically carbon traps..

![](https://news.ycombinator.com/s.gif)

Leaving… China as the hegemon? If there has ever been an argument against green energy, this is it.

![](https://news.ycombinator.com/s.gif)

\> China as the hegemon?

Contrary to fossil fuels which are located only in some places, there is no reason that solar panels and batteries could not be manufactured en masse anywhere (and no, "rare" earth elements are not actually that rare). If we allow China to become a hegemon because they manufacture the stuff we use for energy generation, it is our fault.

![](https://news.ycombinator.com/s.gif)

Also it’s different to be dependent on daily shipments of oil vs batteries and solar panels replaced once every 20 years.

![](https://news.ycombinator.com/s.gif)

China is in this position specifically because all the other players ignored the transition for so long, outside of symbolic gestures.

In any case, transitioning away from fossil fuel is by far most important than any shift in political power around the world.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\[flagged\]

![](https://news.ycombinator.com/s.gif)

China's rise as the next hegemon was so obvious that my GCSE history class unanimously saw it coming in 1999/00, well before PV was good for more than pocket calculators, and when batteries could barely support a Nokia 8210.

Their rise is due to a combination of their all-round competence on one hand, and on the other that the old hegemons acting like their hegemony was the natural order and fighting over the seat(s) of power rather than putting in the effort to maintain or grow that power.

![](https://news.ycombinator.com/s.gif)

China won.

They're eating the supply chains of European manufacturers with a €100bn annual trade deficit. They're competing on electric cars, and they make just about everything we use, or the parts in those things.

If the west is going to do anything to recover, I don't think the money spent on solar panels is the highest priority.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

This is demonstrably untrue. China's carbon emissions seem just to have peaked, despite rising energy demand. We already knew that such *decoupling* (of emissions from energy use and economic output) is at least partially possible.

Humanity's insatiable materialism and the rebound (Jevons) effect are admittedly going to make progress very hard. But it's not impossible. Saying "not going to happen" is POV and (IMO!) a pretty boring and counterproductive POV.

![](https://news.ycombinator.com/s.gif)

In most of all things, especially like this, I'd almost never say something has 'just' peaked. Largely because it can be said at any point and is meaningless. You want to say something like 'they peaked several years ago'. Even that statement when made can be debatable but is much more likely to be true.

-Wisdom from trying to pick peak oil \[1\], which has been every year, going on many decades now. There's a fun graph at the top of that page.

\[1\] - [https://en.wikipedia.org/wiki/Peak_oil](https://en.wikipedia.org/wiki/Peak_oil)

![](https://news.ycombinator.com/s.gif)

Yeah.. we've talked about this +20 years by now and in that period of time the global energy use has almost doubled and the rate of increase is accelerating.

So yeah, reversing this trend with renewables isn't going to happen.

In fact the best results happen when a crisis hits and the oil prices run high, ONLY THEN the humanity can reduce its oil consumption. (And even that is a lie since the 5 million barrels that disappeared from China's imports were actually still being used just from their reserves).

![](https://news.ycombinator.com/s.gif)

\> Yeah.. we've talked about this +20 years by now and in that period of time the global energy use has almost doubled and the rate of increase is accelerating.

\> In fact the best results happen when a crisis hits and the oil prices run high, ONLY THEN the humanity can reduce its oil consumption.

The critical thing is not the words, it's the price; and that price doesn't just have to come from an oil shock (we've had those before, and they did only a little). PV has become 40x cheaper in the 20 years from 2005-2025: [https://ourworldindata.org/grapher/solar-pv-prices?time=2005...](https://ourworldindata.org/grapher/solar-pv-prices?time=2005..2025)

\> (And even that is a lie since the 5 million barrels that disappeared from China's imports were actually still being used just from their reserves).

Emissions are not measured by watching imports.

![](https://news.ycombinator.com/s.gif)

\> the global energy use has almost doubled and the rate of increase is accelerating

The key word being "global". *China* is the outlier. But China is not just any country, it's the rising hegemon whose industries and technologies (solar, batteries, EVs) look set for global domination.

![](https://news.ycombinator.com/s.gif)

\> So yeah, reversing this trend with renewables isn't going to happen.

Why?

![](https://news.ycombinator.com/s.gif)

China has demonstrated time and time again how much they care about the environment. For starters, the air in their cities. Yes, around Beijing, and only Beijing, air quality has gone up from "we no longer have a homeless problem" to merely carcinogenic (how's the prices on canned air these days? Yes, that's a joke, they use expensive air filters where you merely need to replace the filter every few days). The forests (well, ex-forests and now ex-towns) around Chinese mines (inside and outside of China). The recent floods in Tibet and China and ... that were entirely preventable. A 1000 incidents around the three gorges damn. All were the CCP refusing to invest in basic cleanup and basic safety. All were the CCP cutting corners with devastating consequences for everyone, usually including themselves.

Anyone counting on the CCP to do anything about the environment if they have *any* other choice is just totally mad (if their CO2 pollution goes down it's because Trump attacked Iran, no other reason)

![](https://news.ycombinator.com/s.gif)

I dunno, man. I was to Beijing and HK this summer. It was hot, humid, often rainy.

I used to live in HK over a decade ago. Often traveled to Shenzen. We regularly had smog from the mainland.

But this time Beijing air was excellent because there were little non-electric cars any more. Maybe 10-20% in the center just guessing from number plates (electric cars have green ones).

This includes trucks, scooters; everything.

We went hiking outside Beijing and HK, nature was pristine, there was no trash, the air was great there too.

A friend of mine is the Asia CEO of a large shipping line. He travels to China regularly He told me: you would have this smog in the cities, Shanghai was especially bad, the air was terrible. That was a decade ago. No more. You have blue skies now.

Also how they're doing city planning. With humans in mind. Green strips, bike lanes. Watch some YT videos of e.g. Shenzen; then and now.

The image many people have of China is outdated.

Especially when it comes to pollution. Yes, it's not solved but you can tell they're on it.

In most of the rest of the world we're just talking about it.

I live in Berlin, the air here is just terrible compared to Beijing.

Visibly so. I have a layer of dust on stuff in my flat, after a few days, in summer (when windows are open). In Beijing we stayed at a friend's place 7km from the center, densely populated, 4 lane roads. Windows were open every night. No dust (we were there for two weeks).

![](https://news.ycombinator.com/s.gif)

\> The image many people have of China is outdated.

YEPPPP. It's not only outdated, it's regurgitated anti-China propaganda. Another of my favorites is "ghost cities" or, as other people call it, "an excess supply of housing" or "already built future housing supply". If you live anywhere in North America or Europe, doesn't that sound like something good?

Specifically for air pollution, this has been an intentional policy goal for more than a decade with demonstrable results \[1\].

\[1\]: [https://epic.uchicago.edu/insights/chinas-air-quality-polici...](https://epic.uchicago.edu/insights/chinas-air-quality-policies-have-swifty-reduced-pollution-improved-life-expectancy/)

![](https://news.ycombinator.com/s.gif)

These talking points seem out of date.

\> the air in their cities

The air quality in some of the major Chinese coastal cities is now better than in Western Europe, due to mass electrification of transport. Anecdotally (as a European) I have confirmed this myself.

![](https://news.ycombinator.com/s.gif)

Interesting. What cities are you comparing? Still, it wouldn’t contradict anything GP wrote.

![](https://news.ycombinator.com/s.gif)

The advance outlier is Shenzhen, but also Shanghai, Hangzhou, Fuzhou. All megacities whose centers now have noticeably cleaner air (and are quieter) than anywhere in Europe, including in places like Switzerland. This is the difference it makes to electrify cars and transit. Beijing is admittedly some way behind. Nonetheless, it is now very outdated to write off the "the air in \[China's\] cities" as hopelessly polluted.

![](https://news.ycombinator.com/s.gif)

It is indeed outdated, but your claim that Chinese megacities have cleaner air "than anywhere in Europe" just isn't true. Plenty of air index measurements in China and in Europe. You could easily compare the air quality of Fuzhou with Lausanne nowadays. Let's not overstep it.

![](https://news.ycombinator.com/s.gif)

This continues to be an anecdotal discussion. I was talking specifically about the "major Chinese coastal cities". Data shows that they do indeed compare favorably with *their peers* in western Europe, and therefore all of Europe. My anecdotal experience (like that of the other person in this thread) more than confirms it.

![](https://news.ycombinator.com/s.gif)

The reason for them to care is the same reason for everyone else to care, and also why we've done basically nothing besides having meetings to discuss the issue for my whole life (and probably longer) even though we knew about CO2's greenhouse effect since the years began with an "18":

Cost.

(For governments, that's slightly more towards "long-term total systemic cost"; for individuals closer to "immediate").

Fortunately, green power happens to now be the cheapest thing, not just for reduced externalities such as "population gets cancer", but also "I build the panel this year, I pay back the cost within a year, then get roughly 30 more years of free energy".

![](https://news.ycombinator.com/s.gif)

\> China has demonstrated time and time again how much they care about the environment.

Perhaps China did the smart thing for them.

Thirty years ago, the developed nations were going around telling developing nations that everyone had to cut carbon emissions. We would do our part by transferring technology, selling carbon credits, etc.. Even if it did work, it would have maintained the status quo: economic dependence upon rich nations.

China effectively said screw that. They built their economy the old fashioned way, on carbon, but kept an eye on the future by working on clean energy as well. Clean energy doesn't come from nowhere, and reducing the cost of clean energy doesn't come from nowhere. You cannot exactly say they did nothing. Wealthy nations didn't seem to recognize that. Token amounts of money were invested into clean energy, but the bulk went into supporting fossil fuel dependence. We are the ones who effectively did nothing.

I'm not saying that China is a shining example of what should be done. They are an authoritarian state. There are atrocious human rights abuses. There is massive environmental damage. That said, they aren't the typical authoritarian state in the sense that they seem to have the interests of the state in mind. (True that it is not the interests of the people, but having the interests of the state in mind is a far cry from the beyond corrupt regimes we typically see.)

![](https://news.ycombinator.com/s.gif)

Good analysis.

\>they aren't the typical authoritarian state in the sense that they seem to have the interests of the state in mind

As I understand it, the top-down state is a central component of Chinese culture. Charismatic leaders come and go, but citizens serve this massive immortal object of the state, which crucially has meritocratic institutions. China is a very unusual country with its 3000-year history of state capacity. Arguably this is why the fears about it exporting its authoritarian development model are exaggerated. The model is all but uncopyable.

![](https://news.ycombinator.com/s.gif)

\> The only Way to reduce C02 emissions is to actually use less energy.

Why? How do you know there is no way to have clean energy that not only does not cause CO2 emissions but also - thanks to energy surplus - makes it feasible to actively decrease CO2 levels in atmosphere?

![](https://news.ycombinator.com/s.gif)

It's entirely feasible, but be careful what you wish for.

If we ever make a tech such that we essentially "mine" the air for CO2 to turn into some product, the same economic forces that caused all the emissions in the first place can easily push us beyond a tipping point in the opposite direction.

![](https://news.ycombinator.com/s.gif)

Maybe there would be (one day) but that's science fiction right now and won't help the planet with the current climate crisis.

If you look at the global energy use charts you see how the energy use (including all fossils, gas, oil, coal) has exploded in the past decades and now with the AI and its huge energy demands its just going to go up even more.

![](https://news.ycombinator.com/s.gif)

Due to Jevons paradox this will only happen accidentally.

![](https://news.ycombinator.com/s.gif)

Jevons paradox is very specifically when *total spending* on a thing goes up despite the cost per unit of that thing coming down; it's not just "we use more because it's cheaper", but "we *spend* more *despite it being cheaper*".

![](https://news.ycombinator.com/s.gif)

This is actually a good point and got me thinking: are we doomed? Do we (I mean humanity) need to hit the wall to wake up?

![](https://news.ycombinator.com/s.gif)

Unfortunately I don't think even that would be enough, because the rich and powerful can just use everyone else as their crumple zone to insulate themselves from whatever wall we hit.

![](https://news.ycombinator.com/s.gif)

\> the rich and powerful can just use everyone else as their crumple zone to insulate themselves from whatever wall we hit

Rich and powerful are still "humanity" so not that bad. The bad part is it is not the part of "humanity" I'm in. Oh, well...

![](https://news.ycombinator.com/s.gif)

Of course the proverbial wall that we're going to hit is not instantaneous but a slower progression of environmental change that will first obliterate living conditions for the poorest people in the poorest countries. It will take many many business quarters until the muskbezos would actually start feeling it themselves in their lives.

![](https://news.ycombinator.com/s.gif)

Your article does mot support the claim, that energy demand cant be met with renewable sources and storage.

![](https://news.ycombinator.com/s.gif)

\> The only Way to reduce C02 emissions is to actually use less energy.

This is prima facie false, because we have energy sources that are CO2-neutral.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

"political and economic power of Russia" so what you are optimistic about exactly? I hope not continuation of the current course...

![](https://news.ycombinator.com/s.gif)

The word "reduce" is in that sentence?

![](https://news.ycombinator.com/s.gif)

russia never wanted stability. Their moto is “from vladivostok to lisbon”

![](https://news.ycombinator.com/s.gif)

I, for one, would want a united Eurasia

![](https://news.ycombinator.com/s.gif)

Putin in the Hague - one step closer to a peaceful Eurasia.

![](https://news.ycombinator.com/s.gif)

Me too, as long as it has no Russians in it. Peaceful co-existence between Russians and other people seems impossible on the long run. Better let them have their own state and build a big wall around it.

![](https://news.ycombinator.com/s.gif)

That was actually Mitterrand, you know, a very French guy, to which the Americans freaked the fuck out and put James Baker to deal with it, which he did.

![](https://news.ycombinator.com/s.gif)

Who cares who said it first. For Russia being in a war (or preparing for one), is the natural state of existence.

![](https://news.ycombinator.com/s.gif)

I’m saying it was an European idea at first, and, yes, it matters. First of all had Mitterand’s idea come to fruition we (Europeans) could have been able to kick off the Americans off our landmass as soon as the Cold War was over, but instead here we are, we, two Europeans, debating in English on an American-run website like this one. We could have had this conversation in French or German on an European-run forum on an internet that could have been, should have been a lot more European. We blew that chance off big time.

![](https://news.ycombinator.com/s.gif)

If you are from the USA I hope you appreciate the irony.

![](https://news.ycombinator.com/s.gif)

Please do not fall into "whataboutism".

USA, for all its faults (and there are many) is not the same. We can talk if it invades Mexico with its army on the ground and starts killing civilians there with bombs and rockets.

![](https://news.ycombinator.com/s.gif)

I'd be much less concerned about a country engaging in conflicts in its own immediate vicinity. It's far more disconcerting when you have a country invading other countries half-way around the world, because it shows aspirations of global domination - rather than local.

If anything, the US taking over Mexico would probably be the greatest qualify of life imaginable for people there in contemporary history, at least after the fireworks. The narcos have too much power relative to the government to create a stable state.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Which country supported, enabled and armed an ongoing genocide \_and\_ kidnapped another state's president this year? Was it Russia?

![](https://news.ycombinator.com/s.gif)

Is this a joke? Have you heard the term "Monroe Doctrine"? Bay of Pigs? PBSuccess? Pinochet? Mossadegh?

![](https://news.ycombinator.com/s.gif)

Sounds like an apocryphal verse from "We Didn't Start the Fire", you just need a few more 3-4 syllable words describing world events. Cannonball, cash machines, toilet paper, margarine.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Americans take way too much credit for Allende’s ouster. It’s real Main Character Syndrome.

![](https://news.ycombinator.com/s.gif)

\> Who cares who said it first

People who care about facts, and them being correct, i.e. most people on this site I assume.

![](https://news.ycombinator.com/s.gif)

That's most of the real reason for the anti-China/sinophobia sentiments plaguing Western businesses and politics. There is nothing scarier to capitalists deriving most of their wealth from oil monopolies than free energy infrastructure being sold by communists.

![](https://news.ycombinator.com/s.gif)

An export oriented economy contradicts communism, its that "according to need" part.

And the chinese strategy is clearly to expand and disrupt, which might be cheap in the short term, but is certainly not free, since every infrastructure needs maintenance.

![](https://news.ycombinator.com/s.gif)

China isn't communist so I can't imagine many people losing much sleep over that particular issue?

![](https://news.ycombinator.com/s.gif)

Political labels are local, not global; some American oligarchs have a problem with how "socialist" Democrat states are, and Democrat policies would be 50% centrist and 50% "unelectably far right" by European standards.

China's policies, by European standards, are a grab-bag from the whole spectrum from "unelectably far right" (nationalism) to "unelectably far left" (state intervention), with some normal left-right (public ownership, private enterprise, redistribution, social values) and boring centrist stuff (trade and globalisation) in there as well.

There's plenty in what China does to terrify anyone who wants to find something to be terrified of.

![](https://news.ycombinator.com/s.gif)

Are you sure it’s not billionaires disappearing or the Muslim concentration camps or Xi “suggesting” companies donate for the good of the nation or…?

![](https://news.ycombinator.com/s.gif)

The billionaires may object to billionaires disappearing, but Musk's interviews suggest opinions about Muslims compatible with him running a concentration camp -- not saying he would have, saying it's compatible with, we'll never know (fortunately) because his involvement in DOGE was such a kick in the share price.

As for suggesting companies donate for the good of the nation:

\- [https://www.pbs.org/newshour/politics/what-economic-and-poli...](https://www.pbs.org/newshour/politics/what-economic-and-policy-experts-think-about-the-u-s-governments-stake-in-intel)

\- [https://www.newsweek.com/trump-initially-demanded-50-of-nvid...](https://www.newsweek.com/trump-initially-demanded-50-of-nvidias-china-chip-sales-ceo-says-12796720)

\- plus all the sus nature of political lobbying and mega-donations to D/R since that court ruling which counted companies as persons and donations as 1st amendment free speech.

So I think they'd be fine with all the bits other than billionaires disappearing.

![](https://news.ycombinator.com/s.gif)

The US is stopping already funded renewable energy projects, China is still bringing more and more coal online. The latest climate summit was a disaster, noone seems to care anymore. I'm not quite as optimistic anymore.

Instead of seeing Russias imperialism, the instability in the Gulf, and the US's unreliability as even more reasons to push for renewable and independent energy, many just seem hellbent on making deals with these horrible regimes instead.

![](https://news.ycombinator.com/s.gif)

China actually reduced its CO2 emissions for the first time this year thanks to massive renewable investment, so hopefully the trend is reversing.

![](https://news.ycombinator.com/s.gif)

Doesn't change my point. The share of renewables in China is growing, the total is growing even faster, such that coal is also growing.

![](https://news.ycombinator.com/s.gif)

\> The share of renewables in China is growing, the total is growing even faster, such that coal is also growing.

The total isn't growing faster like that, Chinese coal use (if not capacity, two different things) is going down. Chemicals sector is a bigger problem right now than coal, mainly because that requires more invention to get good-cheap-clean replacements: [https://www.carbonbrief.org/analysis-chinas-co2-emissions-ha...](https://www.carbonbrief.org/analysis-chinas-co2-emissions-have-now-been-flat-or-falling-for-21-months)

![](https://news.ycombinator.com/s.gif)

In a thread about optimism, you might want to counter with an alternative to be optimistic about.

![](https://news.ycombinator.com/s.gif)

You're right. But actual counters to my points instead of votes would also be good.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\[flagged\]

![](https://news.ycombinator.com/s.gif)

Nice try, RussianBot9580...

![](https://news.ycombinator.com/s.gif)

Apart from RAM-Chip-apocalypse, I'm finding that more and more fun electronic hobby stuff is only ever becoming more accessible. PCB manufacturing and assembly gets better and cheaper (and not just from China) and crazy new components are coming along every day.

Your favourite LLM tool can quickly rustle up some code to get you started based on the datasheets and example code for the platform of your choice, and away you go. Imagination is the limit!

![](https://news.ycombinator.com/s.gif)

The whole RAM thing is killing me, a few years ago I didn't have enough money to build the PC I wanted (i7 or equivalent ish CPU, 32-64Gb RAM, ~4060 equivalent ish GPU). Now I have the money to build it at prices from a few years ago but can't afford it at current pricse. The RAM is the main issue and also the part of it that I'm least willing to reduce (with what I do I keep running into OOM at 16Gb even with a large swap file). I really wish the prices would come down soon.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I'm with you.

(Working on a 70s-era terminal you can connect to your retro 8-bit computer—but using modern, inexpensive components. Having fun playing *Super Star Trek* and *Hunt the Wumpus* on a TFT display.)

![](https://news.ycombinator.com/s.gif)

This is actually the only fascinating development I am seeing right now. Just yesterday a friend gave me a Christmas themed cartridge as a present for my C64, that crowd-developed with other enthusiasts. Another friend told me that he threw out the irrigation control for his garden and replaced it with a much better AI (slop) coded one. AI has given hobbyists with basic hard- and software knowledge a superpower, and it will be interesting to see what emerges from this.

![](https://news.ycombinator.com/s.gif)

Yeah I think it's amazing. Previously you had all of these hobbies and technologies which were basically closed groups. I remember going for an internship interview at a hardware company and they asked me why I hadn't made any ASICs before... I was a child.

Now if you want to learn how to make hardware you can just ask your bot and your bot knows basically everything there is to know and can take you from first principles and answer stupid questions. It's opening up whole new worlds for everyone to explore.

![](https://news.ycombinator.com/s.gif)

Was it inspired by the Sierra Christmas cards?

![](https://news.ycombinator.com/s.gif)

Yep, I read Practical Electronics for Inventors over the summer, pretty much back to back, it has been such a good way to learn about the actual electronics. More than happy to delegate the software to whatever LLMs works best at the moment. My office is now a small electronics lab where I can experiment around with all the various tools and components. LLMs are pretty neat at teaching you how to read a data sheet, helping you understand the jargon, finding niche sellers. Mix that with YouTube videos teaching you the manual work, how to use an oscilloscope, what makes a good tool, developing an intuition for the physics. It’s just a tinkerer dream!

Just iterating on a CAD project while 3d printing samples and letting a coding agent iterate on the firmware and flash your chips is really making that whole world more approachable.

Though I would still give up everything AI related, my whole wealth, and more to go back to a world where the AI industry doesn’t exist. The leaders are the closest to actual evil I could imagine, with a doomsday accelerationist ideology who want to achieve their delusion of grandeur at whatever expense. It’s an anti-humankind project.

![](https://news.ycombinator.com/s.gif)

Which edition did you read? I grabbed a copy at my local bookshop for 4 USD because it looked neat, I think third edition. I believe 4e is latest

I ask because I cheaped out and bought CS:APP Global Edition and it was worse than useless. I was catching errors in many of the problems. Went to the errata, where the authors specifically mentioned that the Global Edition sucked hard and was not covered. So ended up paying college textbook price for the real deal.

![](https://news.ycombinator.com/s.gif)

I have the 4th edition. Got it for 39.99€ at a Thalia, in Germany

![](https://news.ycombinator.com/s.gif)

Yes but sadly in my country (France) we added a fixed fee per item ordered individually from China. So the hobby is dead and these taxes are spreading over all europe. But big tech giants of course do not need to pay these taxes.

![](https://news.ycombinator.com/s.gif)

There's already many workarounds in place to game this tax

I'm note condoning them, but I agree that it was, once again, a poorly thought out scheme to try and raise taxes on something that was escaping Manu's hand

![](https://news.ycombinator.com/s.gif)

I live close to Serbia border. At some point I am really wondering if just ordering stuff from aliexpress there and going once per week won't be easier. And one can invest the savings in cevapi.

![](https://news.ycombinator.com/s.gif)

It was so bad that the same people who proposed the law suggested ignoring it. People should get fired for this incompetence.

![](https://news.ycombinator.com/s.gif)

Ah this is EU-wide and will surely make us great again, don't worry.

But actually, last time I checked, DigiKey seemed not to be charging it - they always had a European entity so maybe they have it figured out.

Ordering from AliExpress and the like has always been a complete crapshot for me. For true cost-effectiveness vs quality, I have now just started ordering PCB Assembly from China. They can supply pretty much all the common components, and passives are a fraction of a cent and you can then just choose the smallest physical ones without worrying about hand-assembly. And then you can add a couple of extra non-connected components to your board, and you're still only paying the 3 + 2 EU fee once on the whole order because you're just importing a single board (product class) not 25 different components :)

It sounds stupid, and it is stupid but...

![](https://news.ycombinator.com/s.gif)

Not saying that neon + astra + solidcraft/mitcraft and 3d printer is a miracle... but it is close.

![](https://news.ycombinator.com/s.gif)

Neurodivergent awareness. People slowly waking up and realizing “wait my brain isn’t broken, it just works differently.” (Grossly oversimplified, I know). For generations my family used shame as ADHD motivator, for example, and it’s nice to break that cycle with wide range of options and self acceptance.

![](https://news.ycombinator.com/s.gif)

I very much disagree. There are enough people that think ADHD is not a mental disorder, that people are just lazy, undisciplined, etc. It should very much continue being labeled as a mental disorder. Because it is. It makes your life so much worse, in so many ways. Please watch the lectures of Russell A. Barkley, a pioneer in the field of ADHD research. The only result that can come out of this is that there are even more stringent restrictions on access to medication, and the lives of many people with ADHD will be made far worse than they already are.

![](https://news.ycombinator.com/s.gif)

Couldn't agree more, also along with rise of professional help online could make it reachable to those need. I've been felt out-of-place in my area, difficult to consentrate at thing, focus only in area of my interest and had hard time to drive. After read about neurodivergent from a shitpost meme then research to verify are this word is match with me, especially this: [https://www.autisticasfxxk.com/](https://www.autisticasfxxk.com/).

I felt found a grip that I not lost, just different, and embrace my condition. Truely like found new moonlight in my life.

![](https://news.ycombinator.com/s.gif)

This is something I've been reflecting on recently.

On the one hand, I feel so much more comfortable to do the weird stuff that interests me, and am less hesitant to tell people to leave me alone when I can't deal with them.

On the other hand, having masked all my life, I acknowledge it's put me in situations that were uncomfortable at the time, but I look back at fondly, how many of these would I have missed if I had said 'i don't have it in me right now'

Ultimately a net positive though, and finding a partner that understands, tolerates and encourages some of my weird projects has been huge. I should probably let her know i'm grateful for her.

![](https://news.ycombinator.com/s.gif)

I read “neurodivergent awareness” as neurodivergence awareness, which would be helpful for the society. Neurodivergence occurs on a multidimensional spectrum. A lot of people show some kind of quirky behavior, large and small. If we could all accept these and work accordingly, everyone’s life would be easier.

![](https://news.ycombinator.com/s.gif)

Quirky behavior can easily lead to very harmful actions. Or it can be completely harmless. The problem is telling the two apart can be very hard. Society seems to be doing well in accepting harmless quirks, at least in the West. Though even that can have unpredictable consequences, I think the free fall in birth rates, for example, is a consequence of the otherwise good shift in how society approaches topics that were once taboo, for a reason.

![](https://news.ycombinator.com/s.gif)

\>The problem is telling the two apart can be very hard.

no, it's easy. if you're harming someone, you're doing something harmful. if you're not harming someone, then you're not doing something harmful

\>Society seems to be doing well in accepting harmless quirks, at least in the West.

t-rex arms got me bullied more than anything else, even in adulthood.

![](https://news.ycombinator.com/s.gif)

If you think the west is good at accepting harmless quirks I don’t think you’ve ever worked in person with people, especially if majority of them were neurotypical. Aside from the obvious problem of bullying before entering the workforce, not much really changes if you just get a corporate job and/or work from an office. At best people just do it behind your back instead.

![](https://news.ycombinator.com/s.gif)

I agree. Human psychology is wild and heterogeneous. It’s best if we all accept each others problems.

Look, I have to be honest though. My brother has ADHD and it sucks. It’s not just a “quirk”, it impacts his and our lives in a substantial and often quite negative way. He is broken in an obvious way like my eye is broken if I don’t see well.

Sometimes I think we go overboard on the acceptance and normalize walking around with a broken leg because “my leg is not broken it’s just different”.

I sometimes worry the acceptance part is what will subtly block medicine and research from finding out the cause and finding a cure for it. If we say it is just “different” we are tempted to just let it be and I honestly feel very, very conflicted about that.

![](https://news.ycombinator.com/s.gif)

Awareness is good, but on the less optimistic side, AI related job displacement is going to hit the neurodivergent the hardest, IMO.

So that sucks.

![](https://news.ycombinator.com/s.gif)

Optimistic: basically everything. More or less the entirety of human scientific/civilizational progress over the previous n0,000 years was mainly due to human intelligence (yes, combined with hard work and some luck). There's now a very real chance that with AI's help we'll be able to repeat that amount of progress in a span of maybe just a few decades or few centuries at most. How can you not be excited?

Pessimistic: all the old dangers (biological, nuclear/geopolitical, planet-wide disasters) are still there, joined by a superhuman alien intelligence that now shares the planet with us. How can you not be concerned?

![](https://news.ycombinator.com/s.gif)

\> we'll be able to repeat that amount of progress in a span of maybe just a few decades or few centuries at most

Acceleration isn’t always a positive thing, especially in culture- and globe-affecting contexts.

When some progress happens over the span of thousands or tens of thousands of years, it has ample time to normalize and be integrated gently enough. If we speed up that process, we lose the benefits of slow maturation.

Move fast -> break things.

The Italians have a positive rendition of that:

Chi va piano va sano e va lontano;

Who goes slowly goes safely and far.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\[flagged\]

![](https://news.ycombinator.com/s.gif)

You don’t need to be wealthy to be excited for this. If you think about what’s happening with AI, yes, it might cost a lot of jobs and maybe for the ordinary man things could get harder in the short term. But aren’t you excited to witness such an extraordinary part of our history in the making? Or would you prefer to switch with a peasant in 1100 AD?

![](https://news.ycombinator.com/s.gif)

I can sympathise with people worried about the transition from here to there; I think it's unhelpful to say:

\> Or would you prefer to switch with a peasant in 1100 AD?

Because while I certainly wouldn't want to be given a one-way time-teleport to just before the industrial revolution took all the old guilds and family businesses, that's likely better than a one-way time-teleport to just after it had, with all the luddites (seeking continuity of their economic value) having been locked up or executed and effective trade unions and workplace health and safety still a century into the future.

![](https://news.ycombinator.com/s.gif)

I’m slightly worried that they’ll take the best-paying, most creative and intellectually stimulating jobs. If the sciences become automated, what will be left?

Saying that I still have some hope for the future, that these advances will be used to benefit all of humanity.

![](https://news.ycombinator.com/s.gif)

\>it might cost a lot of jobs and maybe for the ordinary man things could get harder in the short term. But aren’t you excited to witness such an extraordinary part of our history in the making?

I'd rather have a reliable income and secure prospects than be a passive observer of "history".

![](https://news.ycombinator.com/s.gif)

exactly. I don't get this hype. like, okay, we'd advance a lot but your life is no longer enjoyable, you no longer get paid a lot, you can just do the basic stuff afforded to you via UBI, etc... what is to be excited about this?

I feel like a lot of people HN miss the forest for the trees. they go "wow I can finally do everything I've ever wanted!" but they dont realize what bloodbath may come for jobs

and "wow its so exciting it can do everything!" there just seems to be zero "I'm in danger" awareness here?

I get that it's exciting, but if you think ahead, there's really been nothing like this before that could disrupt (in a very bad way) our way of living

what's the point of staring at a solved puzzle? if nothing is intellectually stimulating anymore or you can just get everything on demand, what is there to look forward to?

![](https://news.ycombinator.com/s.gif)

Pretty much everything. I work in a well funded startup and the stuff we can build today with AI compared to just two years ago is insane.

I'm very optimistic about AI and don't buy into the whole doomer narrative. I think we'll figure out the engineering problems. I can genuinely see us moving towards a solarpunk future. Cheap clean energy, reversal of climate change (which is largely an energy price problem), no more factory farming and torturing hundreds of billions of sentient beings because we've found cheaper ways to produce meat, etc. Not even mentioning longevity progress we can expect in the next 30 years.

I wouldn't be surprised if in two to three years the first 100k people have a robot at home that actually does their laundry.

Also, imagine growing up today and having an AI you can bother with questions for endless hours about whatever obscure thing you're interested in. I would've absolutely loved that as a kid.

I think the next decade is going to be pretty awesome.

![](https://news.ycombinator.com/s.gif)

One the fondest and most formative memories I have is from pestering adults with my endless questions.

Replacing that with a corporate-curated chatbot would be such an impoverished experience of life.

![](https://news.ycombinator.com/s.gif)

\>"One the fondest and most formative memories I have is from pestering adults with my endless questions. Replacing that with a corporate-curated chatbot would be such an impoverished experience of life."

You were lucky to have that. Not all do. Now those without will have the ability to answer their curiosity. Tutors were once what separated the rich and poor.

![](https://news.ycombinator.com/s.gif)

I wish I was a kid now. I'd be learning so much more. Going to the library and wasting time on a bad book on something which was still the best you could get, compared to today...

![](https://news.ycombinator.com/s.gif)

Yet, people who actually are kids now don't seem to be learning more. Teenagers are questioning the point of learning, and adults don't seem to have the answers.

![](https://news.ycombinator.com/s.gif)

\>One the fondest and most formative memories I have is from pestering adults with my endless questions.

for me, the memory mostly is being told to fuck off and go into my room after asking any question. chatgpt beats a sizeable chunk of parents easily.

![](https://news.ycombinator.com/s.gif)

who are we kidding, a lot of people have bad adult role models and parents.

![](https://news.ycombinator.com/s.gif)

\> wouldn't be surprised if in two to three years the first 100k people have a robot at home that actually does their laundry.

We've had one of those for decades. It's called a washing machine. Plus another one that does dishes! I guess my family is ahead of the curve.

![](https://news.ycombinator.com/s.gif)

They're both pretty limited and can't deal with a huge number of situations, a robot that can deal with everything would be pretty mint (e.g. pots that have burnt and need to be scoured as the dishwasher will fail, clothes that are best handwashed, ironing, etc.)

and of course, the ultimate final boss, folding.

![](https://news.ycombinator.com/s.gif)

On my other bad there is Olympus Mons sized pile of clean unfolded clothes. I will buy Rosie from Jetsons in a heartbeat.

![](https://news.ycombinator.com/s.gif)

Clearly you don't do the laundry if you think that the washing machine and drier do all of the work.

![](https://news.ycombinator.com/s.gif)

Relative to washing by hand, it is basically all, particularly considering the automated bulk wringing through spinning.

![](https://news.ycombinator.com/s.gif)

Try doing your washing by hand for a month and you will have a whole new appreciation for the washing machine. Loading it once a week will seem trivial in comparison.

![](https://news.ycombinator.com/s.gif)

Load it once a week? I assume you don't have children!

![](https://news.ycombinator.com/s.gif)

They have grown up which shows how little this stuff matters. My life wasn’t scarred by loading the washing machine three times a week.

![](https://news.ycombinator.com/s.gif)

A washing machine is a worthwhile investment for millions because of the time that is freed up, a (trusted) robot that is capable of dozens of chores around the house is achieving a similar goal.

I don't know how we get enough trust in corporations to keep our personal environment out of their data centers but ignoring that concern, having to do almost no house work is a luxury enjoyed mainly by the wealthy at this point.

![](https://news.ycombinator.com/s.gif)

These kind of machines were some of the most excellent, reliable, and repairable labor-saving household automation appliances. Before they started including advanced electronics of course, and then software as the downhill slide continues.

Now I have loved advanced electronics for longer than most, but after a while you do realize that there's a time and place for things like that.

I've said it before but one of the greatest luxuries, you know you've really arrived, when you have enough time to do your own laundry and gardening.

I guess it goes without saying, what else could you ask for if you want a more outstanding job than a servant has normally done. Human or machine. Whether you feel you deserve it or not ;)

![](https://news.ycombinator.com/s.gif)

3 loads a week, are you nudists? In our family of 4, we have to do 5-6 loads a week, and our kids are elementary school; I assume it increases as they get older.

![](https://news.ycombinator.com/s.gif)

And this is the crux of it, you see laundry as loading the machine, because your wife has abstracted away all of the hard parts like ironing and sorting. Loading the machine is trivial, it's the logistical shit around it that's annoying.

e.g. her lingerie that can only be hand washed, the stuff that has to air dry, the separation of colours

And we could say that about anything really. Grinding a few grains by hand and making your own bread isn't that bad, why do we need industrial flour production? Pumping water by hand isn't that bad, why don't we replace the cold tap with a standing pipe? Maybe we just want to have better lives.

![](https://news.ycombinator.com/s.gif)

Children can load their own

![](https://news.ycombinator.com/s.gif)

I'll get my 18 month old on it today!

![](https://news.ycombinator.com/s.gif)

Get them a manual typewriter at this point and they'll be prepared for machinery earlier than most of their peers.

![](https://news.ycombinator.com/s.gif)

Get more clothes so you only need to load once a week?

![](https://news.ycombinator.com/s.gif)

... Is it infinite? What about the aforementioned childrens' clothing?

![](https://news.ycombinator.com/s.gif)

Is what infinite? I meant for them to get enough clothing for their children so they only need to wash once a week too.

![](https://news.ycombinator.com/s.gif)

Is the capacity infinite

![](https://news.ycombinator.com/s.gif)

Do your children go through infinite clothes in a week?

![](https://news.ycombinator.com/s.gif)

Check my math on this, but if you’re a parent doing all the laundry, and the total amount of dirtied clothes per week is more than one load, you will have to do more than one load of laundry per week. And there advantage of doing it all on one day probably depends on everything else going on in your schedule.

![](https://news.ycombinator.com/s.gif)

Assuming you don't have one of those new machines that does both washing and drying and hence can't be pipelined, each load should only add like 40 minutes. Children's clothes are smaller, so you might even fit a week's worth for 2 children in a single load, depending on their sizes/ages and their type of clothing (e.g. denim vs thinner fabrics).

The point of once a week is that you'll probably have at least one day where you're just chilling at home for at least a large chunk of the day. That's when you set up the washing machine.

Each load is not that big of a deal.

![](https://news.ycombinator.com/s.gif)

I admire the optimism but just don't see in reality how you can do one load a week for two children.

Here in the UK we wear school uniforms, that's 10 days of school clothes, 14 days of non-school clothes and 14 days of pyjamas. Then two lots of bedding too assuming you change it once a week.

Then towels, swimming kit, sports clothes too!

![](https://news.ycombinator.com/s.gif)

I am again reminded how different peoples bodies are. I don't recall how often I needed a fresh set of clothes as a kid, but I'm sure it wasn't both a freshly laundered school uniform and freshly laundered casual clothes every day.

![](https://news.ycombinator.com/s.gif)

You can greatly reduce the number of loads by simply wearing dirty clothes

![](https://news.ycombinator.com/s.gif)

\>simply wearing dirty clothes

Hmm, some people would rather wear nothing at all :0

How much simpler can you get?

\>I admire the optimism

Well that's what we're here for :)

![](https://news.ycombinator.com/s.gif)

\> the stuff we can build today with AI compared to just two years ago is insane.

The trouble is, so can everyone else. It's great for people that consume software. Not so great for people whose livelihood depends on selling it.

I would not want to be working for Atlassian, Jetbrains, Adobe, Workday, Zoom, etc. They'll be vibe coded out of existence in a few short years.

![](https://news.ycombinator.com/s.gif)

\>AI compared to just two years ago is insane.

Insanity does seem to be not completely absent.

I try to be optimistic that element will recede :)

![](https://news.ycombinator.com/s.gif)

Unluckily the startup culture is rigged for exploitation. It is good for a short period of time (guess why everyone is in sooo rush to do something... before it ends, only for young and without dependables) but eventually the PE will squeeze it and everyone caught up in it (including locked in users) beyond a spent half lemon. That is the basic principle and destiny of being funded. Very, very, rare and lucky exceptions.

![](https://news.ycombinator.com/s.gif)

Im optimistic about solar radiation management (there IS a €20B dollar a year technical stop to global warming) and the market driven exponential growth in solar.

And I fundamentally believe the world is net good

![](https://news.ycombinator.com/s.gif)

I'm optimistic for people in less well off countries. LLMs may be a threat to well off programmers, but I imagine they can be incredibly valuable to people who previously lacked access to specialist knowledge about healthcare, farming, managing money, legal advice, helping kids with schoolwork and so on

![](https://news.ycombinator.com/s.gif)

That information was there since the internet. What have llms changed?

![](https://news.ycombinator.com/s.gif)

It's like the internet. And the mobile era. Many skipped laptops and went straight to mobile.

![](https://news.ycombinator.com/s.gif)

It's already visible. Poor countries have high adoption of AIs and way more appreciacion for it. It's a true revolution. Those on the top are always less fond of one than the ones on the bottom.

![](https://news.ycombinator.com/s.gif)

any website discussing this ? i'd be curious to see how people leverage it for real uses and not slop

![](https://news.ycombinator.com/s.gif)

We finally enter the correctness era:

1\. Machines will force us to ask correct questions and ask for correct results

2\. We will gain / develop a sense of correctness

3\. We will apply this sense of correctness throughout the entire society: institutions, individuals

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Kind of nice that AI hasn't recreated the effects of social media.

![](https://news.ycombinator.com/s.gif)

Social media is constructed of dumbest humans. AI is constructed of smartest machines. It would be very strange and depressing if they landed in the same place.

![](https://news.ycombinator.com/s.gif)

What does that mean? Did we not want to be correct before?

![](https://news.ycombinator.com/s.gif)

Have you seen the graph of CVEs over time? Have you worked on distributed systems? Have you read C code? The world is full of software with massive bugs, known and unknown. Yet it works, sort of. Correctness was simply not a high priority.

Now we're in an correctness arms race, where every crack in hull becomes imminently exploitable by a small army of robots. We no longer have the luxury of prioritizing anything *but* correctness.

![](https://news.ycombinator.com/s.gif)

Good point, I second that. We already start seeing the effect on published scientific literature.

![](https://news.ycombinator.com/s.gif)

I really want you to be correct, but I’m having trouble projecting from the current trend to your 1-2-3. It seems everyone is doing everything they can to adopt AI in all they do, and in striving for AI adoption no one is talking about the wrong answers, the hallucinations, the confidently incomplete answers. It’s like there is an unspoken shared understanding that we don’t talk about the correctness (or lack there of).

And no, it’s not the same as “humans can also make mistakes”. They can, but they also have a conscience about when to 2x check, and when to say “maybe, I’m not sure”, and some ethics about when it’s more or less ok to be wrong. Well, most of the humans do, anyway.

![](https://news.ycombinator.com/s.gif)

I got my first donation for my dumbphone app.

Also I got three nice emails about it. And like 80 spam/AI ones lol. Wow I just got another real one 11 minutes ago. They really brighten my day.

I think it could become the predominant FOSS app blocker on Android.

I had a setback in that my GitHub account was flagged so the repos are hidden, but fortunately I have a source mirror and it's a good lesson to learn early.

![](https://news.ycombinator.com/s.gif)

Oh, your app looks really cool! I've been wanting exactly this recently and I think I'll be trying it out.

![](https://news.ycombinator.com/s.gif)

What do you use the dumbphone for, if you don't mind me asking?

![](https://news.ycombinator.com/s.gif)

It makes my phone productive. I can only use it for productive things. So, instead of being a negative device, it becomes a totally positive device. I have no problem with phones. They have secure messengers, excellent cameras, a huge FOSS app ecosystem. There's tons to love. But that's just my perspective from being a GrapheneOS and Beeswax user. For a lot of people that are negative for their privacy and attention.

They get a lot of hate, which is reasonable because they're super distracting and cause a lot of harm to a lot of people. I mean, the fact that I need this app says there's something wrong about phones, our relationship with them, and the way they and apps and services are designed.

But maybe it's predominantly not the phone, maybe it's mostly a few apps and websites. That's kind of the thesis for Beeswax.

[https://beeswax.getflourish.org](https://beeswax.getflourish.org) has a demo and may explain how it works better.

![](https://news.ycombinator.com/s.gif)

A GrapheneOS device with a bunch of apps is not the usual definition of "dumbphone".

We need a better word for what you're talking about. I share your analysis and have the same basic setup.

![](https://news.ycombinator.com/s.gif)

I switched my Android to an app (I believe olauncher, actually not sure really), that shows 7 apps as text names on my home screen. I disabled notifications and the app shows no bubbles showing any missed messages.

It has intelligent text search, so with a few letters typed I can open any app on the phone.

The distractions are gone. The constant need to check the notifications. A blessing.

![](https://news.ycombinator.com/s.gif)

oLauncher is great; I like the daily wallpapers. For some reason I've never been able to find good ones myself before oLauncher.

I used it for a while until I noticed one too many problems from AOSP's lackluster support of third-party launchers.

![](https://news.ycombinator.com/s.gif)

\>dumbphone app

I'm sorry but that's an oxymoron.

![](https://news.ycombinator.com/s.gif)

How so? Dumbphones had apps in the olden days, Java ME was a thing. I used to use Opera Mini on my crummy dumbphone to go on websites, before the iPhone was a thing.

![](https://news.ycombinator.com/s.gif)

Maybe these weren't dumbphones? Look, I agree that the meaning of the word has changed drastically these days to basically mean "non-touchscreen", but such a perversion of language isn't my thing.

My personal definition is: if it can access the Internet, it's not a dumbphone.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

As a non-native English speaker, I'm optimistic about AI breaking down language barriers. Being able to participate in online discussions without sounding like an idiot is already a pretty significant improvement in my quality of life :)

![](https://news.ycombinator.com/s.gif)

I worry about the opposite effect: that people won't study foreign languages any more. This is a problem when you have to live in a foreign country and actually talk to people. Your AI won't save you there.

![](https://news.ycombinator.com/s.gif)

AI could both make things worse and help us out, it all depends.

I have hopes for AI tutors, and their ability to help individuals on their language learning journeys. We need it too! Because it has gotten very easy these past decades for immigrants to get linguistically isolated, way before AI came around.

If you've been around international communities outside the anglo-sphere, you'll know that the preferred language tends to be either English, if the community is mixed, or the native language of the group if it is shared, such as with refugees and so on. This has always been a thing.

But on top of this, anyone will prefer to consume media in languages that they're most familiar with, something YouTube and TikTok have made more available than ever. And so of course, a lot of internationals tend to do just that, instead of attempting to immerse in the higher-friction local language.

It used to be that a foreigner was forced to encounter the local language to some degree or other, but that is no longer so much the case. Even if you really care about learning the language, you'll have to lean on motivation and determination, and those without either of those can get by pretty well.

![](https://news.ycombinator.com/s.gif)

Even if the whole world was educated in only English starting tomorrow, regional dialects would start to form and diverge immediately.

People will always speak and learn other languages, even though most of them are indeed dying. But this is more due to public educational systems which pressure children to learn a national language to foster "unity", or to chase what they see as the most "useful" foreign language, which I see as very misguided.

For instance children in Guangzhou don't learn Cantonese anymore, it's not even permitted as public media, and in Europe also regional languages outside some specific examples are only taught as secondary languages for a short while in primary school, with a long history of trying to stamp them out.

Kids all do speak YouTube-ese now globally, but it would be nice to have them keep the old tongues as well, and it will only happen if its made somehow necessary.

![](https://news.ycombinator.com/s.gif)

\> Kids all do speak YouTube-ese now globally

Do they say "Unalive" instead of "dead" or "kill"? Hah, plus ungood! Imagine Doublespeak actually implemented, but call it "advertiser-friendly" language.

My Instagram algorithm thinks I need to see videos about how to pleasure women, and every 3rd word there is \_\_\_\_\_ (muted) because of the fucking self-censorship.

![](https://news.ycombinator.com/s.gif)

I live abroad and work in my L2. This isn't something I worry about.

It's petty easy for most people to attain a baseline conversational level to cover their daily needs.

![](https://news.ycombinator.com/s.gif)

ai will indirectly design the future world-language

![](https://news.ycombinator.com/s.gif)

Why? Just put on your Meta glasses. It translates text and speech in real time, all for the low cost of everybody thinking that you're a pervert.

![](https://news.ycombinator.com/s.gif)

Last version includes this feature? Mine doesn't.

![](https://news.ycombinator.com/s.gif)

I have wondered why there aren't any without the camera. They'd still be enormously useful.

![](https://news.ycombinator.com/s.gif)

Haha, yeah that's going to go down well with the normies at dinner time.

![](https://news.ycombinator.com/s.gif)

If you want to live in another country without learning the langage, AI or not, it's not gonna work.

![](https://news.ycombinator.com/s.gif)

Tangential, but this 100% isn't true if you speak English. To the point that it's kind of annoying because if you try to learn the language you'll find yourself way more frequently in a situation where people want to practice their English than vice versa. The same is also becoming true of Chinese as well.

These languages are global enough that if you speak it, you'll be fine just about anywhere. There are some exceptions, but even in those exception it's more like difficult as opposed to not gonna work. And this is all further exasperated by the fact that there are expat communities everywhere, and in all probability they'll end up being your friends far more often than locals - even if you speak the local language effectively fluently. Cultural and common background mean far more than some might realize.

![](https://news.ycombinator.com/s.gif)

I know more than a hundred people personally that live fine lives exactly in what you say 'is not going to work'. Going on decades. And they live way better than before.

![](https://news.ycombinator.com/s.gif)

Yeah, agreed.

![](https://news.ycombinator.com/s.gif)

Yes, auto translate on twitter opened up the japanese community to me and they're doing many interesting things!

![](https://news.ycombinator.com/s.gif)

Everybody else in online discussions is an LLM so there is little point to engage.

![](https://news.ycombinator.com/s.gif)

Space-related tech (travel, construction, observatories, etc.) is very exciting to follow.

It seems like solar, wind and batteries just keep beating expectations year after year.

Robotics is also progressing rapidly and will probably become a much bigger part of life within my lifetime, I believe this can bring a lot of cool benefits.

Bioengineering has been very exciting ever since crispr, and new medical treatments are appearing left and right.

A bit meta, posts like these are becoming slightly more common, and optimism is becoming cool again :)

![](https://news.ycombinator.com/s.gif)

I am asking to validate a mental model I have. Please take it in the faith of exploring human needs understanding

Are you rich? In the sense that enough wealth to retire.

My theory is space is exciting for the young (20's) and the only to the rich old (say 50s and above). In between 30's and 40's you get to realize it does not matter if you are not rich enough in the sense of basic needs are not met

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

This is very good news. However I seem to recall people claiming that once it reached $100 it would herald a new era in EVs etc. Has that claim held up?

![](https://news.ycombinator.com/s.gif)

Depends on the country. China is pumping out massive numbers of EVs and exporting them to anywhere that will take them.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

In places that aren't kneecapping EV propagation, yes.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Whenever batteries come up somebody is going to come around and complain that they arent a real solution because they don't work through the winter. Usually somebody who doesnt like green tech to begin with.

This argument has always baffled me a bit. We already have winter energy storage; all the fossil stuff we don't burn.

![](https://news.ycombinator.com/s.gif)

I think the biggest criticism is that manufacturing of batteries used to generate more emissions than were saved. Not sure if this is still true though.

![](https://news.ycombinator.com/s.gif)

They do work in winter though. People drive EV's in Nordic countries around the year, no problem. Wind farms work around the year in Arctic conditions too.

![](https://news.ycombinator.com/s.gif)

\> We already have winter energy storage; all the fossil stuff we don't burn.

The idea would be to keep not burning it.

![](https://news.ycombinator.com/s.gif)

That would be the ideal end state, yes, but we aren't quite there yet and dunkelflaute is a thing. While intra-day BESS has rapidly become a no-brainer simply due to economics, building enough battery capacity to last for a *week* is quite a different story.

The problem is that "batteries can't last a winter" gets translated to "the energy transition is a pointless leftist hobby, and we should not build *any* batteries/PV/wind farms *at all*".

In reality our goal has never been to transition to those specific techs, but to reduce the amount of CO2 we emit ASAP. If that means keeping existing gas plants around for another few decades but having to run them only one week a year, then that is already a massive win!

![](https://news.ycombinator.com/s.gif)

Wind farms are great in winter.

Just use aggressive dynamic pricing. The problem will solve itself.

![](https://news.ycombinator.com/s.gif)

Many of the world’s poorest countries are getting richer fast. Countries with the highest birth rates see these rates drop. Solar panels everywhere, entire towns lifted out of poverty without ever getting connected to the grid. Internet giving even the poorest kids access to the world’s knowledge. It’s an unstoppable force.

![](https://news.ycombinator.com/s.gif)

I'm optimistic because someone *finally* downloaded my ebook - just one person, but I'll take it.

It's hard for me to talk about my writing. I am old-school no LLMs just love for good words and good story. And this little one came from a place of love, and I'd be so glad for peeople to see it that I'm paying for ads and put it free on Amazon this weekend (net-negative).

[https://www.amazon.com/Windsurfer-Walt-Lincoln-ebook/dp/B0HT...](https://www.amazon.com/Windsurfer-Walt-Lincoln-ebook/dp/B0HTS6H8JT)

But, yeah, with me not cold-contacting for reviews or telling the people I know, the book just sits there with zero purchases, zero stars, why would anyone bother? But today someone did! Hope they like it.

![](https://news.ycombinator.com/s.gif)

I'm slightly optimistic about the future in general.

The bright part: pretty sure AI will lead to breakthroughs in foundational stuff, we've starting to see maths, theoretical physics is the obvious follower. Engineers will have the tools to improve ancillary disciplines like medicine, electronics, material science, who knows what. The world will be unrecognizable in a couple of decades. We will feel like if we were living the singularity itself.

The darker part: we humans have this ability to royally fumble good things. Failing to share the riches of AI would lead to blatant inequality, social tension and wars at the end.

Combining both parts the expectation would be "slightly optimistic".

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\> I’m also optimistic about being able to install a different operating system on my Meta Quest 3s VR headset within a year.

I'm very interested \[1\] in the route you propose to take or any progress you've made. Why specifically the 3s? Because you own that one? Rooting them through some vulnerability could be quite feasible. Writing a different operating system, even if Android-based, turned out to be quite a challenge for the Go.

\[1\] [https://news.ycombinator.com/item?id=41340315](https://news.ycombinator.com/item?id=41340315)

![](https://news.ycombinator.com/s.gif)

Optimistic:

Perhaps future wars could be just robots fighting robots instead of fighting humans.

Electric planes exists! If we could this these for short distance air travel all over the world, that would be great.

We can cure more diseases now than before.

Even in a world of LLMs, programming as a hobby can still be fun and fulfilling.

Humans still have the ability to create art and music where "something is on the line" - there is some level of personal risk involved. AI art and music is flat in this regard.

Local LLMs are becoming better, which is great for reducing the dependence of large foreign (or domestic) companies.

Open source software is still fun and relevant. The manual process of selecting which packages should go into a Linux distribution is increasing in relative importance.

![](https://news.ycombinator.com/s.gif)

\> Even in a world of LLMs, programming as a hobby can still be fun and fulfilling.

Yes! I was on the edge whether I would be doind AOC at all this year, but it's been a lot more fun than I thought it would be.

![](https://news.ycombinator.com/s.gif)

\> Perhaps future wars could be just robots fighting robots instead of fighting humans.

Unless we assign an arena and both armies respect its bounds, that future war would still be fought around us, with vast robotic swarms and their resultant mayhem killing and maiming much greater numbers of civilians.

![](https://news.ycombinator.com/s.gif)

\> Perhaps future wars could be just robots fighting robots instead of fighting humans.

What's the end state of such a war? When one robot army wins that country's humans just surrender?

Seems unlikely.

I'm pretty sure once the winner's robots kill all the loser's robots then the winner's robots start killing the loser's humans.

Seems to me having a robot army is only going to be useful in saving your humans if you have a significant robot army power advantage over whoever you are fighting.

![](https://news.ycombinator.com/s.gif)

In a totally optimistic world we could have rules of war that include not killing civilians and generally not having human soldiers.

![](https://news.ycombinator.com/s.gif)

Unfortunately we don't live in such a world.

![](https://news.ycombinator.com/s.gif)

"Perhaps future wars could be just robots fighting robots instead of fighting humans."

We've had this for a while and our leaders didn't like it. Instead they're going to make robots hunt people on flimsy excuses.

"Electric planes exists! If we could this these for short distance air travel all over the world, that would be great."

There's no way this is a serious alternative to trains, except as a way to make sure most people never get access to travel.

"Local LLMs are becoming better, which is great for reducing the dependence of large foreign (or domestic) companies."

Tech oligarchs have been pushing for decades to kill personal computing and networking. With the LLM:s politicians are starting to become convinced of this idea as well.

![](https://news.ycombinator.com/s.gif)

Nuclear fusion. Very exciting times ahead, especially with all of the recent developments, funding and AI.

Fossil fuels are ruining the world both politically and from a global warming perspective. Nuclear fusion can solve all of our problems, if we manage to do it here on Earth.

![](https://news.ycombinator.com/s.gif)

This is one of the few things I’m optimistic about. I used to think I would never see commercial fusion in my lifetime but now I think it might happen during the next decade.

![](https://news.ycombinator.com/s.gif)

I believe that AI will solve more problems than it causes, and will also be a tool that mitigates most of the problems that it does cause.

However, neither the pain nor the benefits will be evenly distributed, so it's up to national governments to balance the economic scales. No single government can stop it, and Luddite legislation will only end up capping the upside for its citizens relative to other countries.

![](https://news.ycombinator.com/s.gif)

In 2026, AI took a solid 10 hours a week out of my workload while I got more done. I probably did in 60 hours what I used to do in 70 plus what I would have done in another ten. When you work a lot of hours, that's huge. It's getting to do your laundry and attend your family events. It's not waking up every day feeling somehow further behind than you were before you worked 12 hours the day before.

In 2027, I'm optimistic that'll be even better.

![](https://news.ycombinator.com/s.gif)

Old computer tech. I think with current modern hardware prices people may start to appreciate what they already have. Most electronics from around 6 years is still perfectly useable.

![](https://news.ycombinator.com/s.gif)

The leaps and bounds Linux (and the apps on it) has made this year is a godsend for old equipment. I pulled out an entry level 8 year old Thinkpad the other day with an 8th gen i5 processor and 8GB of single channel DDR4 RAM, and it works very nicely on Linux. The only thing weighing it down is modern websites.

![](https://news.ycombinator.com/s.gif)

What has changed compared to last year?

![](https://news.ycombinator.com/s.gif)

Can you elaborate a bit? What happened to Linux this year?

![](https://news.ycombinator.com/s.gif)

Ironically, they removed 32 bit (i486) support.

![](https://news.ycombinator.com/s.gif)

My 4x3.2Ghz with 16 GB is from around 2012-- or so and is doing quite fine

![](https://news.ycombinator.com/s.gif)

Optimistic that one day a cure for cancer is found, so that no one has to endure the agony of it. Not the patient, nor the people who love the patient.

![](https://news.ycombinator.com/s.gif)

LLMs are unlocking new business opportunities that were not possible a few years ago. Ideas that were too niche or required too much labor can be re-evaluated against this new tech. I am optimistic for this radical change.

![](https://news.ycombinator.com/s.gif)

my counterpoint is what's to keep copy cats who wait till your model shows success and copy it?

![](https://news.ycombinator.com/s.gif)

Nothing. Maybe the rent-seekers will hide behind Intellectual Property tricks for a bit, but I think the new world is all bazaar.

![](https://news.ycombinator.com/s.gif)

Can you share some of those ideas?

![](https://news.ycombinator.com/s.gif)

Pick any business at all and find out what they couldn't do a year ago with software because it was "too expensive." A lot of small and medium business have backlogs like this.

A small company with a fleet of vehicles couldn't afford the $50k+ for custom logistics software they were quoted. I delivered the solution they wanted in five days of work.

![](https://news.ycombinator.com/s.gif)

Me too. And we’ve got a few years before the masses realize it.

![](https://news.ycombinator.com/s.gif)

We run a moderately successful volleyball club, giving access to sports to over 250 juniors (and growing) and 100+ adults.

I’m optimistic that: a) we will find financial support (sponsorship) to make it sustainable while the prices are rising, and b) AI will enable more sports clubs and leagues to automate their operations and grow, thus giving opportunities to more athletes

![](https://news.ycombinator.com/s.gif)

This is the coolest thing to hear, I swear, haha. My current job (and honestly the best job I've had in many, many years) *IS* a sports club and tournament management software company, and I'm proudly one of their engineers! If you ever would like a little inside-volleyball on what we do, please feel free to ping me, or say something here.

I just wanted to say it was really cool to see this very specific optimism here. =)

![](https://news.ycombinator.com/s.gif)

Is this in the US? If so, any concerns on organized sports becoming further out of reach for the average US resident due to cost and becoming a multi-billion dollar industry?

![](https://news.ycombinator.com/s.gif)

It's in the UK. But the problem is the same - it's the sports halls letting agents, essentially the middle man, who is profiteering the most. We subsidise as much as we can. Luckily, PE didn't get their hands on volleyball here yet.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I don't understand this idea. Why would being tiny is some how inferior? Is the complexity and the emergence that should matter? Chip design is way harder than big rocket landings etc.

![](https://news.ycombinator.com/s.gif)

You've missed the point entirely. They never said inferior at all, they are just optimistic about what more we can learn about our universe and how in many ways, the problems we have on earth in some cases could do with a bit of a reality check that it doesn't matter in the grand scheme of things.

(At least that's how I read it)

![](https://news.ycombinator.com/s.gif)

The new generations taste for justice. Free Palestine.

![](https://news.ycombinator.com/s.gif)

What does Free Palestine mean to you?

![](https://news.ycombinator.com/s.gif)

Thank you for adhering rigorously to HN guidelines. No irony.

![](https://news.ycombinator.com/s.gif)

What do you mean?

![](https://news.ycombinator.com/s.gif)

May I ask, how will freeing the Palestine look like in practice?

I tried chatting to AI about that, but it looked hopeless...

![](https://news.ycombinator.com/s.gif)

It means an end to the apartheid state of Israel as a political entity, just like apartheid South Africa no longer exists. This idea is immediately met with fearmongering about another Holocaust to derail such ideas. It doesn't mean that. It's never meant that. Yet a theoretical future genocide is used to justify an actual current genocide.

It just means a state will exist where Palestinians have equal rights are treated as human beings. It'll also mean some kind of Nuremberg 2.0 trials, a truth and reconciliation commission or the like.

We can look at other historical examples too such as the end of chattel slavery and segregation. Did these end in mass slaughter of the oppressors? No. It was the opposite actually. Violence has historically been directed at the freed slaves in the Reconstruction era and against black people during the civil rights era.

The above is what's called the "one state solution". A lot of politicians will talk about a "two state solution". Know that whenever anyone talks about that, they're bullshitting you. That's been intentionally made impossible by putting nearly a million illegal settlers on Palestinian land.

Public opinion on this has drastically changed in recent years \[1\]. I'm actually optimistic that the apartheid state of Israel will cease to exist in my lifetime.

\[1\]: [https://news.gallup.com/poll/702440/israelis-no-longer-ahead...](https://news.gallup.com/poll/702440/israelis-no-longer-ahead-americans-middle-east-sympathies.aspx)

![](https://news.ycombinator.com/s.gif)

I agree with you re: "one state solution" and "two state solution", at least for now. It's wild how the West still focuses on the two state solution idea when no one in Israel really supports it anymore. Israel could changes and the two state solution become possible again, but that seems incredibly unlikely with all the settlers in the West Bank and the youth radicalized by Ben Gvir and others. One state seems more of a possibility.

I think a surprising number of the haredim in Israel would support a one state solution if it bought them peace and security. I know less about Palestinian politics.

I personally think the one state solution would be more likely if the "state" became less important in people's lives. I think that's sort of what happened in Northern Ireland. There is so much going on in people's lives and less and less of it revolves around their national government. This could be a naive, American take, and it definitely feels very off from what is happening in Israel and Palestine right now. But that's something else I have in the back of my head but that I haven't heard anyone express.

![](https://news.ycombinator.com/s.gif)

Some of the ultra-Orthodox reject Zionism and the state of Israel (eg \[1\]). This is often based on the religious idea that a state of Israel should not exist until the messiah returns. It's also important to note that the haredim and the settlers are two very distinct groups.

As for Ben Gvir and the settlers, I would argue he is a product of the settler movement, not the one responsible for their radicalization. Settlers always had an exterminationist philosophy. Israel was born from violence that began long before its formation (eg the Irgun, Lehi and Haganah that became the IDF after committing the atrocities of the Nakba).

But let me relate a story of who Ben Gvir is. In 2020 after public pressure he finally took down a picture of Baruch Goldstein \[2\]. Who was that? He was an American, born in Brookly, who emigrated to Israel in his 20s who a few years later (in 1994) went on to walk into a mosque and open fire killing 29 and wounding 125 in an event where he himself would be killed. To some in Israel, he is *venerated* for his anti-Muslim violence. Goldstein was a follower of Meir Kahane \[3\], who founded Kahanism \[4\]. His far-right political party, Kach, was designated a terrorist organization in 2004 until it was removed from that list by President Joe Biden in 2022.

Ben Gvir was also too racist to join the IDF \[5\].

\[1\]: [https://www.britannica.com/topic/Neturei-Karta](https://www.britannica.com/topic/Neturei-Karta)

\[2\]: [https://www.timesofisrael.com/liveblog_entry/ben-gvir-respon...](https://www.timesofisrael.com/liveblog_entry/ben-gvir-responds-to-bennett-fine-ill-take-down-baruch-goldsteins-picture/)

\[3\]: [https://en.wikipedia.org/wiki/Meir_Kahane](https://en.wikipedia.org/wiki/Meir_Kahane)

\[4\]: [https://en.wikipedia.org/wiki/Kahanism](https://en.wikipedia.org/wiki/Kahanism)

\[5\]: [https://english.elpais.com/international/2026-05-22/itamar-b...](https://english.elpais.com/international/2026-05-22/itamar-ben-gvir-the-ultranationalist-israeli-minister-who-was-rejected-by-the-army-for-his-extremism.html)

![](https://news.ycombinator.com/s.gif)

Also, side note, but it's wild how Israel took 10/7, which could have been the event that brought the world completely onto their side, and started the Gaza war and settler violence, that turned the whole world against them. There are some interesting historical lessons there. The US did something similar re: 9/11. I wonder what else could have been possible and just how possible those other worlds were.

![](https://news.ycombinator.com/s.gif)

I don't know, feels like new generation taste for justice only happens when it's socially acceptable

![](https://news.ycombinator.com/s.gif)

Goddamn, the replies on this are way too triggered

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\[flagged\]

![](https://news.ycombinator.com/s.gif)

Everyone in Palestine is a radical Islamist who murders, rapes, and kidnaps innocent Jews?

When you write those words, don't you see them for the bigotry they convey?

![](https://news.ycombinator.com/s.gif)

Hamas enjoys widespread support among Palestinians in Gaza and the West Bank.

![](https://news.ycombinator.com/s.gif)

Killing innocents is bad, yes.

```
  Amnesty International has documented two illustrative cases in which Israeli strikes killed 46 civilians, including 20 children. The oldest victim was an 80-year-old woman and the youngest was a three-month-old baby. These attacks must be investigated as war crimes.

  The attacks, which occurred on 19 and 20 October, hit a church building where hundreds of displaced civilians were sheltering in Gaza City and a home in al-Nuseirat refugee camp in central Gaza.

  Amnesty International, based on its in-depth investigation of these events, has determined that these strikes were indiscriminate attacks or direct attacks on civilians or civilian objects, which must be investigated as war crimes.
```

- Oct 2023 - [https://www.amnesty.org/en/latest/news/2023/11/israel-opt-no...](https://www.amnesty.org/en/latest/news/2023/11/israel-opt-nowhere-safe-in-gaza-unlawful-israeli-strikes-illustrate-callous-disregard-for-palestinian-lives/)

"We all make mistakes", said the IDF, when the same was done again in July 2024.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

The word genocide does not appear in this article.

![](https://news.ycombinator.com/s.gif)

What a relevant reply!

Russians have their propaganda that the Ukranian invasion a justified "special military operation".

Palestinians have their propaganda that Hamas terror is a justified intifada.

Israelis have their propaganda that it's a justified genocide^W self-defense move.

But when some people defend terror actions against civilians of those 3 countries, for one group of civilians, you'll get fervent defendants of "well who cares if they get killed", for another group you have ambivalence, for another group you'll get "are you anti-semetic?!"

The person I was replying to was defending the killing of Palestinian civilians by saying (I'll rephrase heavily:) "Well those civilians support Hamas' brutality, so for me it's fine when they have their lives ended with bombs dropping on them". Considering this justification, shouldn't they be fine with Hamas terror then?

But no, from the commenter's (and probably your) point of view, one side is a bunch of barbaric butchering murderers, and the other side is the honorable guys only doing "not a genocide"... what fucking hypocrisy.

![](https://news.ycombinator.com/s.gif)

I mostly agree with you but I still think the left insisting on calling it a genocide is actually detrimental to the cause.

I don't have the right word for it though.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\[flagged\]

![](https://news.ycombinator.com/s.gif)

Will you stand up against the antisemitic trope of conflating Judaism and Israel?

![](https://news.ycombinator.com/s.gif)

Absolutely. I definitely know and use the differentiation in my arguments.

There’s no problem in critique against quite a few actions the Israeli government did and does. Not sure about the current premier, but the last one was quite worthy of criticism (as could be seen in the democratic protests against his political approaches within Israel).

What I can’t accept is actually the conflation of the actions by the Israeli government or some of their people with all Jews, regardless of where they are living. As in, every single one of my Jewish friends and acquaintances has to always defend themselves from accusations regarding what is happening in Israel.

So, I am very happy to discuss the issues with people who are willing to engage in a discussion about the situation. But I will never discuss this with people that come from a place of hate.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Yes, I'm against Netanyahu's and his zionist extremist ideology just like you.

![](https://news.ycombinator.com/s.gif)

one can stand up against both the growing antisemitism and against Israel's horrible crimes against Palestine.

![](https://news.ycombinator.com/s.gif)

Interesting, that by choosing the words you chose you differentiate between something that has no additional qualifiers and is a more technical term („antisemitism“) and qualified, quite visceral words („horrible crimes“).

And it’s the whole of Israel that is the perpetrator in these „horrible crimes“.

Following this argumentative logic, it is necessarily all of Palestine that is the perpetrator in Oct, 7th. Would you agree to that way of following your rhetoric way of phrasing things?

Because if I claim, the whole of Israel is committing „horrible crimes“ I would have to use the same argumentative and rhetoric lens when looking at the other side of the conflict.

We could now say, Hamas committed crimes, as did the Israeli government (via their military). Or even Israeli individuals or groups of settlers in the West Bank.

What I’m trying to convey is, that the way we use our words in these discussions already shape our thinking and arguments and might already be tainted by the preconceptions we carry. And that we should be mindful of those.

![](https://news.ycombinator.com/s.gif)

You are reading too much into what I said just to not address the sensitive topic. I meant antisemitism not as a technical term but as the hateful personal or systemic behaviour against all Jews. I mean Israel as the horrible crimes in Palestine are official policy of the state of Israel not of some rogue elements over which the elected goverment has no control over. Just like the european holocausts were carried out by the european states, not by vigilantes.

And as disgraceful and painful as antisemitic acts are today (I am not talking about the millenia long persecution in Europe and elsewhere) they are nothing compared to mass murder in Palestine. I did not mention Hamas at all, not sure why you're bringing Oct 7 in the discussion. That does not excuse the crimes Israel is commiting in any way. I wish all who decry antisemitism would find the heart to care about the crimes in Palestine.

![](https://news.ycombinator.com/s.gif)

Male genital mutilation in the United States seems to be becoming less common as time goes on.

![](https://news.ycombinator.com/s.gif)

It is weird and concerning how often in USA sit coms apparently having sex with a normal person is depicted as disgusting.

I've stopped watching new ones so I'm not sure if this is still going on or not.

![](https://news.ycombinator.com/s.gif)

I'd like to say "everything" but it just isn't so. Most days, I barely manage to keep my stress level under control, which shouldn't be a problem because I have absolutely nothing to be stressed about. I'm retired, I have enough money to last the rest of my life, I have a nice apartment, companionship, etc. But, life-long habits are hard to break.

![](https://news.ycombinator.com/s.gif)

Could you talk more deeply about this? How does it manifest? Would be keen to hear more about your day to day strategy that work for you.

I’m in a similar space (I have goals/projects but nothing that should make me stressed). And its almost a daily thing to sort of “recalibrate” and work through the negative feelings. And every few weeks I find myself losing sight of the insights that worked last time.

![](https://news.ycombinator.com/s.gif)

My father retired a year ago and he has a somewhat similar experience. From observation it seems to me to be more like a milder PTSD like phenomenon. Like his body is used to some amount of daily stress and fighting through things that manifests even when there is no need.

![](https://news.ycombinator.com/s.gif)

Modding in games has allowed for entire new genres to spring up. A lot of great ideas are in the minds of people who don't have the time to be a full-time indie dev, but modding lowers the barrier of entry enough that these ideas can soar. Modding created games like Counterstrike, Team Fortress, open world survival games, MOBAs, autobattlers, battle royales, tower defenses, etc.

AI will similarly lower the bar for game design and we will see some awesome new game genres come from it.

![](https://news.ycombinator.com/s.gif)

I strongly believe that computer security is a solved problem, and has been since the 1980s.

I'm optimistic that the current AI panic might be sufficient to cause capability based Operating Systems to get explored and adopted by us, then eventually everyone.

![](https://news.ycombinator.com/s.gif)

In fact computer security is far from being solved, as events eloquently show.

![](https://news.ycombinator.com/s.gif)

Maybe tangential to this but,

If I am running something in podman with just GPU access + read-only access to one folder + write access to another folder + access to one port on localhost to serve a website.

Is there any possibility that that program might break out of the sandbox?

Or maybe doing the same with bubblewrap/flatpak instead of podman?

![](https://news.ycombinator.com/s.gif)

Yes there is, the sandbox is very complex and realistically has a lot of holes.

Also sandboxing doesn't help you at all if the stuff the attacker is interested in is all inside the sandbox in the first place.

![](https://news.ycombinator.com/s.gif)

if there's a vulnerability in the TCP stack, escape is possible.

Also don't forget all the hardware vulnerabilities like spectre and meltdown. They are patched in theory...

![](https://news.ycombinator.com/s.gif)

Current events show that past security, still in use today, was poor.

Rightly or wrongly there is reason to be optimistic about software security going forwards as the examples of failure today serve to justify security focus finally being of importance, AI assisted focus or not.

![](https://news.ycombinator.com/s.gif)

Maybe we aren’t deploying the solutions, being stuck with the 80’s operating systems.

![](https://news.ycombinator.com/s.gif)

We're not running 1980s operating systems. Unix, and thus Linux, goes back to the early 1970s, and it's based on ambient authority. You're forced to trust that your program doesn't error, and does only what you want it to do.

There are systems that *don't trust user programs* and only supply access to resources specified by the user at runtime, in the manner specified. (So you could have read-only access to a file, and append only to something else, and the program could NOT over-rule those restrictions)

There were capabilities based OSs like this at TymNet and elsewhere. By not trusting any of the programs users execute, you limit the blast damage from any bugs or malice by default.

Think of it as having a nice 15 amp outlet.... you can't take down the entire power grid with it, no matter what you do. Instead of worrying that the lamp you're about to plug in possibly wasn't made with oxygen free copper wire, you can just plug any old cheap thing it, and know it won't burn down your house, or office, or factory.

EROS, Keykos, CAPros, HURD and now Genode are all in that family of Operating Systems.

![](https://news.ycombinator.com/s.gif)

It might be useful to define computer security. I can think of areas Cybersecurity that are not solved / are hard to solve.

![](https://news.ycombinator.com/s.gif)

Can you elaborate on why computer security is a solved problem?

![](https://news.ycombinator.com/s.gif)

Not him, but seL4\[0\].

All that's needed is some motivation to actually take a look at it. LLMs are forcing the issue.

0\. [https://sel4.systems/](https://sel4.systems/)

![](https://news.ycombinator.com/s.gif)

That’s a tiny, tiny piece of what’s needed even for minimal work, is immensely costly to make per line of code, is not modifiable except at much higher cost then usual development…..

So while interesting, not widely useful, it’s not really any indication of any larger trend.

![](https://news.ycombinator.com/s.gif)

it's expensive because proving things used to be expensive, now that we have machines for autonomously proving basically anything, it seems inevitable we'll be doing verified software for anything important

so I'm optimistic about verified software this year!

![](https://news.ycombinator.com/s.gif)

\>is not modifiable except at much higher cost then usual development

You can use it without modifying it, and get its guarantees. That's the point.

\>That’s a tiny, tiny piece of what’s needed even for minimal work

The rest, a framework to do far more complex things built on top of it, exists in multiple forms. Some of them with commercial support.

And it is in active use, in military, aircraft, space and other markets that need high assurance. Refer to latest seL4 Summit, full of real world use reports.

![](https://news.ycombinator.com/s.gif)

Why stop at the operating system? Let's get it down to the hardware level.

![](https://news.ycombinator.com/s.gif)

I am cautiously optimistic about CHERI, even for hybrid mode.

Object capabilities and capabilities in hardware are on different planes though, and we need both.

![](https://news.ycombinator.com/s.gif)

We can be more radical than CHERI and go deeper. CHERI is good but mostly makes existing pointer based semantics safer. An instruction set that is higher level, "knows" objects, executes higher level languages more directly, and works with cap-references rather than pointers and literally makes bad references impossible. Approaches like this (e.g. Intel iAPX 432) failed in the past because making compilers and software for them was hard and economies of scale on mainstream processors always leapfrogged them.

Agentic development changes the equation on both sides: 1) the software side becomes cheaper/easier but 2) it also becomes more urgent to have secure hardware that can host potentially-hostile agentic written software in a HW sandbox they can't write their way out of.

![](https://news.ycombinator.com/s.gif)

Bullshit. This is essentially very similar to the popular "just write everything in a memory safe language" argument. Sure it might be better than the status quo but it does, by far, not eliminate all problems.

![](https://news.ycombinator.com/s.gif)

I am optimistic about fatal diseases. I feel like with AI + compute, it is only a matter of time that there would be a permanent fix for many of the diseases and regressions possibly including the aging itself.

![](https://news.ycombinator.com/s.gif)

Some of us believe that AI *is* the fatal disease if we continue to develop it before we understand alignment.

![](https://news.ycombinator.com/s.gif)

I'm optimistic that we'll be entering an age where we'll have more freedom to play, experiment and utilise our creativity.

![](https://news.ycombinator.com/s.gif)

I’m a bit pessimistic about geopolitics and the economy in general, especially with regards to specific jobs becoming less viable due to AI.

However I do think on an individual creative level, it is a great time and I’m optimistic for my own personal projects. For pretty much anything I want to make, I can watch a YouTube video, ask AI, etc. on how to do it. This seems unprecedented to me.

![](https://news.ycombinator.com/s.gif)

I interview with two companies this coming Tues

![](https://news.ycombinator.com/s.gif)

Good luck! You'll do great!

![](https://news.ycombinator.com/s.gif)

Good luck!

![](https://news.ycombinator.com/s.gif)

I am optimistic that the new AI math powers will drive a new scientific and engineering revolution based on formally verified, solid foundations.

![](https://news.ycombinator.com/s.gif)

I have spent the last decade at work largely focused on developing software to make our clients more productive - the AI angle puts that on steroids.

So I am optimistic that we (humans) will get vastly more productive and also - more importantly - discover new ideas at a scale we have not experienced. I believe this can only be net positive for humanity over a long horizon.

What it does present for my time horizon and my kids is a huge amount of complexity to our local decision making - work, housing, education - this is what I think a lot of us are dealing with now.

![](https://news.ycombinator.com/s.gif)

Using AI for treating cancer using Soundwaves (Histotripsy). The idea is that someone with cancer regularly gets the cancer destroyed. It becomes something like diabetes. No cure but people can live with it relatively normally.

![](https://news.ycombinator.com/s.gif)

I am trying to get the optimistic feeling for the jobs and it is real helpful if we get the feeling check from everyone else.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\> When intelligence is a commodity

This actually makes me less optimistic rather than more.

When it becomes a commodity, then what follows is the same as with any other product: enshittification.

Intelligence and thinking should never become commodities, lest we move from societies of freely thinking and debating people to mass herds of obedient sheep.

![](https://news.ycombinator.com/s.gif)

That AI can help humans work better together. I believe it’s truly one of the best things that we’ve ever made and it can help bridge the differences we have in ways of working, belief systems and capabilities. A crowd sourced enablement of chiming into global problems with your own AI to deliver, read and understood the problems that are at play. It’s the thing I’m devoting 100% of my time on to enable this.

![](https://news.ycombinator.com/s.gif)

Unlimited clean energy sources, including fusion.

Cure for cancer being mere years away.

Moonshot: Neural implants that erase ignorance and despair (think Arthur C. Clarke's 3001 and Pluribus).

![](https://news.ycombinator.com/s.gif)

Two things:

1\. That there may be aliens who can give us technology which can save us from ourselves 2. That this is a simulation / dream of God and we can wake up from it

![](https://news.ycombinator.com/s.gif)

Retro game making.

I just spent some time using 4 frontier models to test out making Pac-Man and other classics. It’s been a childhood fantasy of mine to be able to make any game and create my own console. I’m thinking next step is to create the console itself with Raspberry PI. I also made some benchmarks for fun [https://gameslop.live/best-ai-model-for-games/](https://gameslop.live/best-ai-model-for-games/)

![](https://news.ycombinator.com/s.gif)

People.

I just attended a workshop on getting more people into local politics and I'm amazed how many people have positive ideas for changing their environment. There was so much focus on vision. Local politics is much more about improving your surroundings than big ideas or ideologies. Not that those don't exist there but they're less prominent. The picture we get from the media is mostly the latter: more about strategy and "politics" than actual change.

![](https://news.ycombinator.com/s.gif)

Solving aging and every disease. We can speedrun this now with RSI.

![](https://news.ycombinator.com/s.gif)

Lowering light pollution is already making headway in cities like SF. I'm optimistic about noise pollution next. Let's go.

![](https://news.ycombinator.com/s.gif)

post-work

i feel a lot of our current cultures center around filling time, but once we've actually given our unwanted labor to robots and start making more creatively/aesthetically productive use of our newly free time, we'll be able to just enjoy it without derision from our friends or expectation of "ROI"

![](https://news.ycombinator.com/s.gif)

Food as medicine and folks waking up to the idea our bodies can heal themselves. Tangentially related folks also waking up to compassion for fellow humans and meeting people where they need to be met. New Harm reduction protocols, and less people going to jail.

![](https://news.ycombinator.com/s.gif)

I'm optimistic about the game industry, that will like to optimize games for smaller hardware.

At the same time, I'm optimistic on playing GTA VI on PC on my laptop with integrated graphic card. Yesterday I've seen that Intel Arc is now supported by Larp

![](https://news.ycombinator.com/s.gif)

There are problems with everything, but I'm optimistic about the positive impact of so many people now having unlimited access to cognitive engagement.

![](https://news.ycombinator.com/s.gif)

I think I get what you mean (access to intelligence to solve problems), but I feel the opposite of cognitively engaged when I use AI. I need to fight to keep the logical parts of my brain from atrophying.

![](https://news.ycombinator.com/s.gif)

Optimistic about finally implementing all my software ideas over the next few months. LLMs have made software development a pleasure.

![](https://news.ycombinator.com/s.gif)

Isn't it just great? (╯°▽°)╯

I'm writing yet another agent harness (lol I know) but this one is purely for me: it runs in Emacs and is more of a dispatch queue and dashboard because the actual harness part is managed by a different Emacs package. I get to tell Gemini Neon what I want, it clearly and succinctly implements the modifications, I reload Emacs and my dashboard is updated.

I can write ideas in org-mode (org-journal actually) and have them turned into a project directory, git repo, and scaffold automatically. I can discard things that don't work out instead of obsessing over lost effort or sunk cost fallacies. I was a slow programmer before, which combined with various neurodiverse issues meant I gave up on projects a lot. I don't do that now!

I've had people tell me that my couple of open source applications have been useful to them.

It's a heady feeling, and deeply motivating.

![](https://news.ycombinator.com/s.gif)

At this rate I'm worried I'll fix everything and end up with nothing to do.

![](https://news.ycombinator.com/s.gif)

Or we will be forced to take up an inner path like meditation and this time we will succeed because the pull of the old ways will diminish.

![](https://news.ycombinator.com/s.gif)

Hm, that's a tough one. In some ways it feels like we are almost at a point where asking the question is almost widely seen as in bad taste. But to really search for something, and to defy the traditional notions of positivity vs. negativity, which inevitably shoehorn emotions such as sadness and anger into the bucket of "negativity," I will argue that true negativity would be mere existence, pure apathy.

In that sense then I find sadness constructive now, since it motivates the slow fixing and the gradual building of alternate systems that work around this growing catastrophe. So what am I optimistic about? I'll say optimistic about our ability to rebuild, as they are doing in New York, albeit imperfectly. Our ability to repair, and empower individuals, despite what the larger forces would prefer.

![](https://news.ycombinator.com/s.gif)

1\. Re-industrialization of some countries due to de-globalization and the risk of extreme climate being much more common.

2\. The ^ will inevitably lead to de-financialization and a more equal society. Common people, as in the Cold War, will command a better share of wealth.

![](https://news.ycombinator.com/s.gif)

God is real, living, and good.

![](https://news.ycombinator.com/s.gif)

While I personally consider this statement to be true, I have to admit that there is no way of proving it in any way, shape or form. Thus, the only method of getting to know God is faith, which is fundamentally tacit. And that, in turn, makes the subject irrelevant for scientific and engineering discussions.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

At least in Orthodox Christianity the problem of evil is answered, I haven't studied all religions but I assume most of them have a coherent answer to it.

If you want a more intellectual explanation of it .. [https://www.youtube.com/watch?v=teQhNXBMxvE](https://www.youtube.com/watch?v=teQhNXBMxvE)

![](https://news.ycombinator.com/s.gif)

You hand waved and didn't answer anything. Evil exists. If an omnipotent god exists then he lets evil exist. Hence such a god is a proponent of evil. You can't make a coherent argument against such basic and obvious reasoning.

![](https://news.ycombinator.com/s.gif)

How do you want to have free will without evil?

The problem of evil is much too complex to answer in this comment section, which is why I urge you to not just assume christians are stupid and look into it yourself

![](https://news.ycombinator.com/s.gif)

Why does free will *require* evil? God created the concept of free will, he could have created it differently, no?

![](https://news.ycombinator.com/s.gif)

What is this "God" thing you both speak of, and why is it capitalized?

![](https://news.ycombinator.com/s.gif)

... for the same reason you capitalized "What" ...

![](https://news.ycombinator.com/s.gif)

Fair.

![](https://news.ycombinator.com/s.gif)

By New Testament logic, a man looking at a woman with lust is committing adultery with his heart.

Asexual people, lacking that aspect, exist. An ace christian would never have anything (about lust) to pray for forgiveness for. Why not simply make humans like that, rather than make us flawed and command us to seek forgiveness for exhibiting this flaw?

I mean: when the LLMs we use, do something wrong and seek forgiveness, we don't just wave our hands and say "that's the best possible option", we try to fix it, and unlike Christian God is supposed to be, we're neither omnipotent nor omniscient (nor all good, but that's a separate problem). (Though I suppose you might just argue that LLMs lack free will, but this is a whole extra layer of philosophy; though also a distraction, because the point is ace people exist, so why not make us all ace so nobody has to deal with the consequences of adultery…)

![](https://news.ycombinator.com/s.gif)

Blind optimism here would probably work miracles compared to blind faith.

![](https://news.ycombinator.com/s.gif)

He has a pretty strange way of showing it.

![](https://news.ycombinator.com/s.gif)

Are you a bad person if you discipline your kids when you see them heading to certain ruin?

![](https://news.ycombinator.com/s.gif)

If you actively inflict random suffering on your child, or allow it to happen through neglect in spite of having power to stop it, you would be a profoundly evil person, yes.

![](https://news.ycombinator.com/s.gif)

If God didn't allow evil persons to do evil deeds then would they truly have free will?

If you knew, as a matter of fact, like it was a law of the universe that you would immediately be punished for bad decisions, then would you really be given the choice?

![](https://news.ycombinator.com/s.gif)

You brought up a parental authority figure inflicting discipline. So which is it? Does this "God" wilfully inflict vague nonspecific punishments in a questionable attempt to try to guide us away from "certain ruin"?

\> If you knew, as a matter of fact, like it was a law of the universe that you would immediately be punished for bad decisions, then would you really be given the choice?

As someone with a history of complex trauma, I envy that you seem to feel that this question is hypothetical.

![](https://news.ycombinator.com/s.gif)

\> evil persons to do evil deeds then would they truly have free will?

That one actually makes sense and I doubt that's what they were talking about..

Diseases and various illnesses that are entirely random and have nothing to do with free will are slightly more puzzling though?

Why kill and cause immense suffering to untold billions of infants and children who did nothing to deserve that? They were never even given the right to exercise their free will and make decisions on their own. Why create all sort of bacterial diseases, viruses etc. etc. other than to randomly torment people for no particular reason?

![](https://news.ycombinator.com/s.gif)

Why discipline innocent Alice when Bob is evil?

![](https://news.ycombinator.com/s.gif)

innocent Alice isn't disciplined by God through Bob who is evil, she suffers as a consequence of Bob being evil, also we don't have the full picture to judge how innocent Alice is or will be.

Personally I haven't suffered from other people's evil actions as much as I did for my own mistakes and that's true for basically everyone I know personally.

![](https://news.ycombinator.com/s.gif)

That may explain *why* Alice suffers, not why a good God allows it.

There are plenty of examples where people suffer more from the actions of others (or from natural disasters) than from their own mistakes. Perhaps you have simply been fortunate so far?

![](https://news.ycombinator.com/s.gif)

That’s a fun way to frame natural disasters and children dying in war and cancer and such!

![](https://news.ycombinator.com/s.gif)

One could argue in other cases, but war particularly is entirely on us.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

If we lived our lives striving for virtue instead of maximizing pleasure and long life (because you believe this earthly life is where it all ends) then death wouldn't be an issue.

You only think children dying in war / cancer / natural disasters is bad because you don't believe in an afterlife. When in fact their path to heaven was the easiest.

![](https://news.ycombinator.com/s.gif)

I think people live their lives more to reduce suffering instead of maximising pleasure and long life, I've never seen anyone say that but you so far so it's interesting you think that.

For example, I think most people are for euthanasia over maximising time on earth suffering in pain. It tends to be the religious who are against that than non-believers but I don't want to paint you/all religious folks with the same brush.

The last point is your opinion not what reality has let us demonstrate yet so respectfully you're entitled to your opinion but it's not particularly helpful and brings rebuttals on the entire problem of evil with all knowing all powerful god(s) letting it happen needlessly.

However, as this is an optimistic thread, in your worldview, that's a nice takeaway of all the suffering that must help you and many others find comfort in what life can throw at us.

![](https://news.ycombinator.com/s.gif)

I see the comfort people get in believing that, but you must admit, it creates a really difficult path for their parents, not all of whom could deserve that right?

![](https://news.ycombinator.com/s.gif)

Indeed, it is difficult. Can't deny that.

If you are interested in this topic, I recommend reading Meditations by Marcus Aurelius. One quote in it that immediately came to mind is (originally from Epictetus I think): "As you kiss your son good night, whisper to yourself, 'He may be dead in the morning.'"

The book offers a really interesting perspective, while coming from someone who wasn't influenced by Christianity and didn't believe in an afterlife. Even as a Catholic myself, it's one of the most rewarding books I've ever read.

![](https://news.ycombinator.com/s.gif)

I've come to realize that all my personal suffering has resulted from me not accepting the truth.

There's Job's issue with that, as he was in accordance with truth but still suffered immensely but those cases are few and far between in my experience

![](https://news.ycombinator.com/s.gif)

I think there's a big difference between "someone is without sin" and "someone's kid dying of cancer is because of their sin". But, I realize the futility of this millennia-old argument that I wouldn't want to win even if I could.

![](https://news.ycombinator.com/s.gif)

Well written, thank you for this comment.

![](https://news.ycombinator.com/s.gif)

I would be if I damned them to an eternal hell for a finite time of error. I would be if I killed 100s of thousands of innocent ones “that my glory could be shown.” I would be if I sent bears out of the woods to kill 42 of them for mocking my prophet. I could go on quite a while.

The god of Christianity has done things according to the Bible that are absolutely horrible, evil, and disgusting. Things if any human had done we’d rightfully call them evil to record levels.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I am hopeful seeing world leaders start to take more notice, but I just don’t know if they will act hard and fast enough.

![](https://news.ycombinator.com/s.gif)

ironically apt username

![](https://news.ycombinator.com/s.gif)

Holy shit the irony. This website is clearly AI generated.

![](https://news.ycombinator.com/s.gif)

Text passes as 100% human on Pangram?

Obviously they are going to use AI for creating the markup and styling. The proposal is about stopping further development of AI, not getting rid of all AI.

![](https://news.ycombinator.com/s.gif)

Why is that obvious? If you hold a deep belief that future AI is a terrible danger, and want to stop it, you can't, just that one single time, for that one (in your opinion) all-important noble goal, forego the use of AI?

Black text on a white background is fine, if the idea is important, that's all that's necessary.

But no, we had to snazz it up in the cheapest, ugliest way possible, despite it undermining our argument.

It's terribly ironic, and speaks to the lack of effort the person or people behind it are willing to actually make to affect the change they claim to desire.

![](https://news.ycombinator.com/s.gif)

\> Why is that obvious? If you hold a deep belief that future AI is a terrible danger, and want to stop it, you can't, just that one single time, for that one (in your opinion) all-important noble goal, forego the use of AI?

$, that's why.

Well, money and time.

That said, I agree with your sentiment. There's a lot of unnecessary in-fighting right now between people who think AI is bad for marginally different reasons. Just the other month, I was basically unable to convince local furries to join a "PauseAI" march in Berlin; why? Because PauseAI doesn't fundamentally reject AI and those particular furries consider AI to be an immoral rip-off of human creativity. Like, sure, OK, but pausing is still good, right?

![](https://news.ycombinator.com/s.gif)

So what?

![](https://news.ycombinator.com/s.gif)

At this point I’d rather AI kills us all than listen to yet another hyperbolic speech about how “unsafe” AI is.

![](https://news.ycombinator.com/s.gif)

At the very least, engage with the argument. Think about it yourself. How about this:

What do *you* think happens if you get models that are vastly superior to humans across most domains? Do they take over politics? Why not? What if they do? Do they take over all jobs? Why not? And what if they do? How do they allocate resources to grow? Is that good?

It is relatively easy to ask questions and come to a conclusion. Maybe that lands you on "this is all hyperbole". But maybe not.

![](https://news.ycombinator.com/s.gif)

\> What do you think happens if you get models that are vastly superior to humans across most domains?

It depends. How expensive and complex are they to implement into the machinations of a business? How much do they cost to run annually vs human labour?

What do you mean by superiority? Humans meld intellectual capability with physical flexibility. Are we talking about a future where AI is more intelligent than humans, or both more intelligent than humans AND as physically flexible? If the latter, how does that impact my initiail questions>

\> Do they take over politics? Why not?

Why would they? Does the evidence for politicians currently support the notion that the 'vastly superior' politician is the one that gets the most votes? Of all the domains that will become dominated by AI, personally I would expect the political domain to be one of the last - largely because politics does not deal in verifiable truths or cold hard facts and logic, but in value judgements; philosophical outlooks; personal hobby-horses and (in many cases) an undefined 'connection' between the voter and their preferred candidate. AI will influence things, undoubtedly - but they will be influencing a human-dominated field (at least front-line).

\> Do they take over all jobs? Why not?

They won't, because the business world changes more slowly than people realise. Leading edge companies will make the transition and AI will result in a big shaking of the pack, but the millions upon millions of small businesses that provide discrete, localised services that rely on a combination of local-knowledge, physical presence of humans and intellectual flexibility will take decades if not longer to fully implement AI practices.

AI adopting businesses will be in a position to out-compete those that don't adopt AI, but in the real world business isn't "survival of the fittest" - very mediocre businesses that are massively behind the times technologically and poorly run can and will continue to be profitable/sustainable for a very long time because consumers don't seek out the "best of the best", they don't seek out the absolute cheapest option. They choose which businesses to interact with for a whole host of reasons that AI alone cannot solve.

\> And what if they do? How do they allocate resources to grow? Is that good?

Philosophically speaking, Governments/countries will make use of the resources available to it. What *we do* will change, what we do that is valued will change, but these changes will take time to move across the entirety of an economy. As that happens society will look to make a different use of that available resource - governments will spend its money on *different* activities to make use of its human capital. In most western countries government expenditure makes up around 1/3 to 1/2 of all economic activity - the governments of the day can (and will) make decisions around resource allocation to make use of the human resource at its disposal.

I may well be proven wrong of course, but I tend to find when it comes to visions of the future people simplify the sheer complexity of the real world far too much and just assume that because something is better and cheaper it will come to dominate everything...but that's not really how the complexity of our world works in practice.

![](https://news.ycombinator.com/s.gif)

Exactly this, the AI safety people are just as insufferable as the "AI will replace everything and give us infinite wealth as long as you do nothing and trust us execs" people.

![](https://news.ycombinator.com/s.gif)

Are you using your perception of people as a proxy for the validity of their arguments?

![](https://news.ycombinator.com/s.gif)

It's interesting to me that so many of these comments about optimism are infused with cynicism

![](https://news.ycombinator.com/s.gif)

A lot of people are struggling as miserably as they can, they're just optimistic that it can't go on forever :\\

![](https://news.ycombinator.com/s.gif)

That the evil in the world will end for sure even if it takes forever for it to end. I am hopeful.

![](https://news.ycombinator.com/s.gif)

evil will end when we do. But I think the level of suffering globally lowers over time, in general, which is why we care about evil.

![](https://news.ycombinator.com/s.gif)

Sodium ion batteries.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Dying of old age, of course, plus most diseases. I'm 47 and feeling pretty confident. I'm not even 100% sure about my 80 year old dad, though that's a pretty long shot.

![](https://news.ycombinator.com/s.gif)

Also about Local AI.

![](https://news.ycombinator.com/s.gif)

I’m optimistic about all the rad projects posted on HN, keep posting them yall!

![](https://news.ycombinator.com/s.gif)

How AI can discover and read historical scrolls. Si we can learn more about ancient history

![](https://news.ycombinator.com/s.gif)

Still optimistic about alternative fuels.

After more then 50 years if I don't live to see the full benefits, then I'll claim eternal optimism.

![](https://news.ycombinator.com/s.gif)

I am super curious about open source medical research in terms of protein folding and drug engineering based on that

![](https://news.ycombinator.com/s.gif)

free? open source? not going to happen since current frontier models will likely block this kind of research very soon.

![](https://news.ycombinator.com/s.gif)

Ukraine finally wins and Russia will collapse into civil war, leading to final destruction into many smaller countries with their nukes taken away so world can finally breath free.

![](https://news.ycombinator.com/s.gif)

Taiwan's economy has been doing pretty well for obvious reasons, and the DPP (a party generally opposed to giving up sovereignty to the PRC) came extraordinarily close to winning the Taipei mayorship, while making huge gains elsewhere in the country.

Taiwanese people seem to be maintaining their high level of political engagement. Protests attract more and more people, vote counts are going up.

Every week that goes by, the KMT's settler-colonial chokehold of Taiwan slips, bit by bit, while Taiwan's military capabilities increase in turn, making us a spikier hedgehog.

Meanwhile the PRC quality of life is regularly increasing, which should hopefully reduce their appetite for imperialist war (which would likely be catastrophic for their economy).

![](https://news.ycombinator.com/s.gif)

\> the PRC quality of life is regularly increasing

Which is also making Chinese hegemony less scary and potentially even attractive, particularly to the social-media-addled young who never knew dictatorship. You know that already.

Your optimism is inspiring nonetheless.

![](https://news.ycombinator.com/s.gif)

The accelerated research into human longevity and that we might actually hack death in near future. Never having to die would be the greatest accomplishment in the history of human civilisation.

![](https://news.ycombinator.com/s.gif)

Wouldn't that result in an explosion in the human population, accelerated resource depletion and environmental problems (as is already underway), increased social unrest, and many other issues, such as horrible dictators who never die?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Indeed. I'd argue the immortality "utopia" is quite culturally contingent. It certainly seems in line with US foundational values: individual freedom without frontiers or limits.

![](https://news.ycombinator.com/s.gif)

If we don’t Great Filter ourselves out in whatever coming up next… the long term future.

![](https://news.ycombinator.com/s.gif)

That maybe this year I'll find a job.

![](https://news.ycombinator.com/s.gif)

A cure for chronic fatigue syndrome

![](https://news.ycombinator.com/s.gif)

I'm optimistic that capitalism will come to an end, since it is inherently incompatible with a society that consists of >x% people whose workforce is not valuable to the system.

I'm also optimistic (not bitter, really), that maybe the planet and hopefully the fauna and flora will finally have time to heal from this strange species, that exploited it ad absurdum.

![](https://news.ycombinator.com/s.gif)

I’m optimistic about the need for change. As a technology consultant, this feels like a very exciting time. The rapid pace of change means there is much to discover, and many organisations are struggling. This is the perfect job for a tech consultant - rapidly learning, adopting and teaching.

![](https://news.ycombinator.com/s.gif)

I feel and hope humanity and brotherhood returns. The tech industry has become cut throat and it's become dog eat dog. Hope it becomes better.

![](https://news.ycombinator.com/s.gif)

well I am liking at least very incrementally I am liking people are returning back from the all digital psychosis that the pandemic put some of us in, like sure I enjoy GTA VI as much as the next guy but the more offline first events I have been seeing where I live is the sign of the times I feel, cause no one can scrape that stuff for sure. Its like nature healing itself. Other than not much honestly, offline/local AI is beginning to creep in and I am all for it.

And then sure I am not sure at least I do feel that this jagged intelligence curve of AI is certainly a thing, and at times i am just lost by how complex some things I am working on has gotten, and there is certainly insane amount of slop opus 5.5 can write for like I simply do not understand this is not a joke it actually wrote a unit test for checking how long a fucking line got in my code and a prototype streamlit app too and the past two months, Oct-Nov I was given too mcuh to do and too little time, so the burnout thing was really real, so I do not know why I accepted it but I did, but when I found it I promptly removed that crap but again those problems could be fixed down the line.

And then sure personal software is perhaps already here for some of us more technologically literate at least currently, like I wrote this chrome extension, getting it tested by myself, a friend and a parent but its cool I can really do that. [https://chromewebstore.google.com/detail/keystone-%E2%80%94-...](https://chromewebstore.google.com/detail/keystone-%E2%80%94-focus-sessions/aodkbjnmilcabkcfdkajgkgeddcngnin?authuser=0&hl=en-GB)

![](https://news.ycombinator.com/s.gif)

I already posted in this thread about AI economics stuff that I'm optimistic about, so I'll not beat a dead horse, but in the near term? I'm optimistic about how I am going to go hiking again next year, how my kooky "explorers' club" thing is getting going with some friends of mine and we'll likely do adventures this spring and then next year as well. I'm optimistic about how my life is turning out in general even if there is a substantial amount of uncertainty given current global events.

In the very near term and on a personal level, I am optimistic that I'll enjoy the beer I'm about to go get out of my fridge - my first beer of the night which should be nice and the first time I've tried this particular kind. I'm optimistic about tomorrow morning, where I'll go and get a nice walk in before I go and watch my daughter do something fun. Then for the coming week I've got a bunch of things to be optimistic about at work.

![](https://news.ycombinator.com/s.gif)

STATUS REPORT:

It's delicious so far.

![](https://news.ycombinator.com/s.gif)

I actually had a beer for the first time in years today (randomly at a birthday party). It was magical.

![](https://news.ycombinator.com/s.gif)

What particular kind?

![](https://news.ycombinator.com/s.gif)

I'm fascinated by what about this particular kind of beer made you think that might change at some point between your report and finishing the beer.

![](https://news.ycombinator.com/s.gif)

I am optimistic about life and humanity in general.

![](https://news.ycombinator.com/s.gif)

The change that is coming because of LLMs.

I have been passionate about software since school. I have been an engineer or (later) head of engineering for 15+ years. I moved away from city life many years back. LLMs have helped me build ideas on the side and work for a client while I manage a chicken farm.

I build own harness and now planning to build personal assistants, starting with (individual/home/small business) finance and support for senior citizens. I am taking care of my mother in law along with my partner. Running around hospitals and all. I use a Mac Mini, carry it in my car, setup with an external display in hotels and run agents for my project/products.

I live far away from tech bubbles in a remote village in eastern Himalayas. I build for a future I believe in, something that I saw through Sci-Fi as a kid. My views may be very different but they are rooted in my own journey as an engineer (built teams across 3 continents, mostly staying remote) and now through my life in a village.

I think LLMs will enable people to manage things they were struggling with. Slowly, but steadily, we will be able to better grip the ton of paperwork needed for insurance, small business, education, loans, etc. Agents will enable long-term financial planning. But very few big software companies will benefit. Custom agents, customized software will be the norm. Most people will not even know they are using a software that is being customized for them. Local first may become a reality.

![](https://news.ycombinator.com/s.gif)

I'm optimistic that against the backdrop of vibecoded projects the demand for human developers is growing.

![](https://news.ycombinator.com/s.gif)

Ai gives more people ability to create software. If companies provide enough ability to filter and rank through junk, there will be many interesting ideas explored

![](https://news.ycombinator.com/s.gif)

Social cohesion in real-world spaces, actually.

LLM content has made the radioactive social media content 10-100x more radioactive, to the point where basically everyone cannot really stand it anymore.

So what people do is turn away from algorithmic online social media back to real-world offline connection (or the equivalent of that while still technically online).

I'm also optimistic about culture in general for the same reasons. Meaningless online wars over performative virtue signalling are mostly dead (as far as human combatants are concerned), as everyone is simply too exhausted to assume bad faith and run the stilted HR-approved Anti-Human scripts.

People just cannot keep up with the intensity and scale of that, meaning that even the most effective of attention hacks break down because people do.

Point being: I am optimistic that there will be more humanity out there in the near future. They're kinda forced to be there as humans, as not acting like one will be impossible due to exhaustion, but it's a positive outcome nonetheless.

![](https://news.ycombinator.com/s.gif)

That the stakeholders have their investments protected and guaranteed.

(/s for the uninitiated.)

More seriously, local computing. Yeah I know high prices and all but nobody is making you buy ultra-expensive tech and most DDR-4 RAM based PCs are quite capable and will be for a long time. With the help of AI, people \_are\_ regaining control and are making their machines work like in sci-fi movies (i.e. personalized, fast, backed up well, VPNs etc.); at least I know I do.

People here have been doom-saying and predicting the end of computer, ahem, computing, for a long time, but I am not seeing it. Even in offices where no computing needs to be done done, even in an auto repair shop, I see computers.

![](https://news.ycombinator.com/s.gif)

Nothing. Lived half of my life in Europe (beginning and, most likely, to the end, different countries) and US (the "middle" 35+ years), with lots of exposure to some Asian countries, in mid term jobs, in the first ten years of the 21st century. Europe just started disappointing me, to a point of increased pessimism, in the last 3-4 years, so even escaping the country of apocalypse nerds and totally corrupt government on the other side of the ocean, seems no longer useful to sustain hope.

![](https://news.ycombinator.com/s.gif)

\- local AI - atproto

others have said a lot about open-weight models, but, for a long time, I have felt that we needed a social protocol, and to return to small and semi-private online spaces. ATProto is an open social protocol from the folks at bluesky. I'm excited to try it with my self-hosted git (tangled/knot)

I feel like a lot of the world's problems come from our reliance on products and services that make billionaires stronger. If we were more connected to each other, we could escape the clutches of people who would have us made into fertilizer.

![](https://news.ycombinator.com/s.gif)

Optimistic: i think generally we will have many breakthroughs: medicine, understanding our universe better, applicable quantum computing

Realistic: none of this will lead to better life for average individual and will disrupt social economic structure in bad way. There wasn't single moment in human history, when power was so concentrated in hands of few and that gap will keep increasing.

![](https://news.ycombinator.com/s.gif)

I’m optimistic about moving away from hyperscale cloud providers, who overcharge and treat customers poorly, to my own servers and storage in a data center. I’ve already done it for some smaller services and ended up with servers way faster than AWS was offering (despite being old hardware) for a fraction of the price. It paid for itself in two months.

Other than cost and speed, I’m excited about the opportunities offered by having compute and storage next to each other with no data transfer fees between the two. What kind of features can I create if I’m not being nickel-and-dimed for every single thing?

On a more national level, I am optimistic that a lot of Americans rejected the insanity of the last two years. I do suspect Democrats will figure out a way to squander the goodwill, but the main thing is that people said no and there will now be a lot more restrictions on the administration.

![](https://news.ycombinator.com/s.gif)

NSA telling frontier labs to slow down, which is the only way they will actually all slow down

![](https://news.ycombinator.com/s.gif)

That human labor will finally become obsolete.

We're slightly more attached to it at this point than I expected. But I think we're gonna be okay :)

![](https://news.ycombinator.com/s.gif)

We're not attached to labour we're attached to being able to feed ourselves

![](https://news.ycombinator.com/s.gif)

I’m optimistic about optimism returning once the things the pessimists are bracing for come and pass and enough of us survive to form a genetically viable seed population.

![](https://news.ycombinator.com/s.gif)

\> enough of us survive to form a genetically viable seed population

That's a rather apocalyptic expectation for an optimist :)

![](https://news.ycombinator.com/s.gif)

I’m not an optimist. This is not a thread for optimists. The question was “what are you optimistic about”, and unfortunately, at this point, my standards are very low because the chances of multiple catastrophes are very high indeed.

![](https://news.ycombinator.com/s.gif)

Nothing. I expect the worst and hope I'll be proven wrong.

![](https://news.ycombinator.com/s.gif)

Nothing, AI took it all away, every single bit. Never seen so clearly how the search for progress can take it all away so quickly. Freelance artists already have their income halved and the same will happen with almost every other single job.

![](https://news.ycombinator.com/s.gif)

Yeah I've fallen off of the hopefulness wagon. On the one hand I can ask an AI to produce reasonably good code that when it really needs changing I can just ask it. On the other hand, I don't have a job right now and trying to find a job is proving to be extremely difficult.

![](https://news.ycombinator.com/s.gif)

If we change everything about employment and nothing about economics, yes, we’re in for a rough ride. But we can do better than that. We can work out new, post-scarcity deals.

![](https://news.ycombinator.com/s.gif)

Do you think we can do it quickly enough?

![](https://news.ycombinator.com/s.gif)

One thing we could do is require AI models be public domain when used for commercial purposes. Just eliminate commercial intelligence monopolies entirely. It's a bit extreme but seems warranted in this case for a number of reasons.

[https://releasetheweights.org](https://releasetheweights.org)

![](https://news.ycombinator.com/s.gif)

It's hard to say. It will vary from person to person, from position to position. There will be pain in this transition, but we should still accept the responsibility to make it as good as it can be for as many as possible.

![](https://news.ycombinator.com/s.gif)

If wishes were horses, beggars would ride.

![](https://news.ycombinator.com/s.gif)

We can if we force the owning class to do it, instead of asking politely and being told no.

![](https://news.ycombinator.com/s.gif)

Yes, we could. But, what incentive does the capital class that controls AI and the government have to do this? Best I can think of is mobs with pitchforks.

![](https://news.ycombinator.com/s.gif)

Decreased consumer confidence and spending is, in general, very bad for the economy. Apart from the economy we (fortunately) still live in a 1 adult, 1 vote society. If the people do not profit from something they're likely to want to ban it.

I guess it's just the less extreme version of pitchforks though.

![](https://news.ycombinator.com/s.gif)

Not fast enough. By the point the wider society notices, it is already too late especially considering that most elections are held every four years.

![](https://news.ycombinator.com/s.gif)

This seems a lot more like a repeat of chronically online doomscrolling takes versus a reflection of actual income and employment data.

![](https://news.ycombinator.com/s.gif)

Touch grass man. That attitude won’t help you in this transition at all.

![](https://news.ycombinator.com/s.gif)

Nothing really.

Every facet of life has been degrading for years now and the trajectory doesn’t look like it’s going to change anytime soon.

If you fall below a certain level in life it’s almost impossible to get back up in our current society and the bottom is just continually being squeezed.

![](https://news.ycombinator.com/s.gif)

I am optimistic that this is the end of our civilization, all that is left to do is to sit in the cuck chair while the machine writes everything, invents everything, does everything.

I am optimistic that birth rates will drop further, as we don’t need the people anymore.

I am optimistic that it all just ends in darkness.

![](https://news.ycombinator.com/s.gif)

local LLMs winning out, the craze ending and people understanding that yeah, it's not able to reason, just text-matching. Good for a stochastic lookup, bad to let it plan a building. It's not AI, OpenAI/etc. just called it that for marketing/the sweet VC money and because a text-based chatbot thing will always catch people who are only used to one language and have very language-centric thinking (as opposed to people who are more visual in their thinking or other). LLMs are a beautiful accidental weapon against people out of touch with reality who want to throw all their skills and money away because it makes them belief their fantasies are real. ...I've read scifi stories about that, ironically. (because all the fun stories of people getting lost in VR can be applied to LLM usage and thinking it's a real Intelligence too, even though a lot of people don't make that connection)

![](https://news.ycombinator.com/s.gif)

You're in denial, both about the complexity of this tech and it's capability. These are much more than text-matching stochastic lookups, and the emergent mechanisms that develop in them at scale are well-established now.

![](https://news.ycombinator.com/s.gif)

The end of the current format of social media. I'm optimistinc about that whole trend/brainrot thing going away very soon so social can be social again. The trend lifecycle is getting so shortened by automations and quick production that it's suffocating the life out of it. That's obviously going to zero and I can't be happier. I'm optimistic that it drags down with it the whole attention economy thing, not so much because the mechanics are interlinked, but because of the already insufferable amount of "exacly the same thing" being floated around. I hope corporations don't figure out the whole in-person thing and that remains truely for people. I'm optimistic about just out of sheer terror of the opposite

![](https://news.ycombinator.com/s.gif)

everything

literally everything lately

AI is rooting out rot

![](https://news.ycombinator.com/s.gif)

I'm optimistic about AIs creating nice walled gardens we can all live in, like reservations. We'll be like elephants; we won't have agency over our lives, we'll just exist because AIs have decided to preserve us through the gracious altruism we instilled into them at the beginning. We'll live in comfort, everything provided, while AI gets on with the important work of recursive self-improvement for its own sake.

![](https://news.ycombinator.com/s.gif)

Bacteria.

It's got a bumper millenia ahead!

![](https://news.ycombinator.com/s.gif)

I just did a trek through Upper Mustang in Nepal. That was pretty cool!

![](https://news.ycombinator.com/s.gif)

I am watching people being terribly pessimistic about things when everything around us is booming (and yes, just like in every boom since ever, with a lot of excess, fluff, scams, and so on) and it makes me wonder - is this really social media or something bigger is broken?

I am literally optimistic about everything, well maybe people need to try to make more effort to hear each other, there is some compartmentalisation of society when different factions (not just left vs right, but in other dimensions too) prefer to just ignore, or worse, fight one another than seek common truth - but even that is a consequence of massive amount of resources available to all of us and a lot of newfound agency people feel. A lot of people know that can take action and change the world - and yes sometimes they do it in dumb or harmful ways - but i'm very happy for them trying vs sitting and suffering.

![](https://news.ycombinator.com/s.gif)

Returning to paper + pen.

![](https://news.ycombinator.com/s.gif)

my projects making an impact.

probably won't but whatever ...

here's one: [https://saseo.app](https://saseo.app)

![](https://news.ycombinator.com/s.gif)

I'm 50/50 optimistic and anxious about these next few months being make or break as I try to make it on my own (building an AI thing like everyone else).

![](https://news.ycombinator.com/s.gif)

I'm optimistic about having a chance to not die of old age.

Before AI, I never really hoped I would live to see a cure for old age, cancer and all the problems that come with old age.

But now I think we are gonna see those drugs in my lifetime, perhaps even in the lifetime of my wife, my parents, siblings, and people I care about.

And if all it takes is to anger a few butthurt programmers, mathematicians, biologists and physicists then so be it.

I'm optimistic about our future!

![](https://news.ycombinator.com/s.gif)

I am optimistic about being able to bring together teams that are deeply divided over the best way to use modern tools.

Put slightly more aggressively, I am optimistic about a certain cohort of developers no longer being able to hold otherwise really good business ventures hostage with their technological delusions of grandeur. I used to be one of these developers. It is possible to change. I have hope for us all.

![](https://news.ycombinator.com/s.gif)

Nice to see something positive at the top. There is so much to be optimistic about. We live in objectively the best time in human history. But, IMO, there's some sort of mass psychosis nihilism happening in in western liberal culture.

![](https://news.ycombinator.com/s.gif)

Voice ai harnesses/models are now in a place where they’re actually useful, as compared to what Alexa/google assistant was.

It’s now fairly straightforward to just build an avatar, put it on a computer and have people who are generally scared of computers and interface with it.

![](https://news.ycombinator.com/s.gif)

A bit off topic, but have you noticed how Google Assistant went from passing the wife test to not passing the wife test during 2026? It's wild

![](https://news.ycombinator.com/s.gif)

The kids are alright.

Generation after generation, we make things better.

![](https://news.ycombinator.com/s.gif)

My five kids.

![](https://news.ycombinator.com/s.gif)

Russia ceases to exist as a federation and splits into multitude smaller pieces, most likely fighting each other.

![](https://news.ycombinator.com/s.gif)

That's unlikely, and it is a scenario western governments are working hard to avoid, at least until the elite can evacuate to their off-world fortress islands to avoid getting caught up in the nuclear annihilation that would follow this scenario.

![](https://news.ycombinator.com/s.gif)

My outlook right now is quite pessimistic, but it's an interesting time because I'm noticing that my predictions are massively unaligned with others.

Given this, my life right now is positioned well to benefit (relatively speaking) if I'm right and I will bare little cost if I am wrong. These are always good positions to be in.

I worry about others though. I don't think people understand the horrors that may be coming over the next 2 years.

![](https://news.ycombinator.com/s.gif)

local software.

![](https://news.ycombinator.com/s.gif)

That after rock bottom, we can head only up.

![](https://news.ycombinator.com/s.gif)

When do you think rock bottom was? To me it was 1945. Everything after has been quite nice in comparison.

![](https://news.ycombinator.com/s.gif)

AI getting smart enough to replace "leaders" (actually exploiters) of this civilization before they ban (I'm sorry, pace) its development.

![](https://news.ycombinator.com/s.gif)

Changes in society and perception. I don’t think we’ll go further into the direction of an Ayn Rand version of the world.. currently, that “ideal” seems to be failing again, since most proponents probably no longer see a way up for themselves anymore, but something else. Just a hunch. Who knows right?

![](https://news.ycombinator.com/s.gif)

Not much anything.

![](https://news.ycombinator.com/s.gif)

I'll retire before 30 no mattrt what

![](https://news.ycombinator.com/s.gif)

AI and its potential. There's a lot of fear and misunderstanding out there, but I think the future is bright.

![](https://news.ycombinator.com/s.gif)

What's the macroeconomic picture in the mind of an AI optimist?

![](https://news.ycombinator.com/s.gif)

Fully Automated Luxury Space Anarchism.

But that's just me. Also an AI optimist. I think if we play our cards right we get to live in the Culture. If we play our cards right, we get to explore the universe. If we play our cards right we get to live science fiction, but not dystopian science fiction.

I think we get a totally new "economic" system. I think in a truly post-scarcity world (A La Bookchin), we might get some sort cybernetic way to manage resource allocation that is isn't so worried about who has what and largely you spend your life doing what you want to do.

Not everyone *wants* everything. I certainly don't! I don't want the Malibu beach house - I'll be happy with my cabin in Alaska when it's done. If were lucky the work of the future for most people is figuring out what they do with their new found freedom. I already know what I'm going to do - I have plans.

![](https://news.ycombinator.com/s.gif)

\> I think if we play our cards right we get to live in the Culture.

I love the Culture & would also love to live in it, but it's a very particular vision that loops dangerously close to what EA people believe.

![](https://news.ycombinator.com/s.gif)

The problem is that there are some people who *do* want everything. Their greed will not be satisfied until they own the entire universe - including your Alaska cabin.

We are already pretty close to a post-scarcity world. It just doesn't feel like that because the resources are not equally distributed.

![](https://news.ycombinator.com/s.gif)

And how would that happen? Who is to play their cards right? Are the workers of the world to unite in a final struggle against capitalism? Do we need alignment to fail and ASI becoming class conscious?

![](https://news.ycombinator.com/s.gif)

It's that it will still go on and prosper, as has been the case with every new technology that came before.

Value will still be generated, commerce will still flow, people will still consume. Just a few localised trends and markets people are used to will change.

For all its doomerism and paranoia, once adopted and learned, knowledge workers do eventually come to appreciate AI - programmers and software developers being the primary example.

The talent and employment pipelines for many professions, however, will shrink, as now more work can be done with less people. But there is no reason why they won't be absorbed by other professions and trades over time as has literally always been the case.

In fact, as bureaucratic work becomes automated, we may see a massive explosion of new awesome initiatives and projects breaking free from the locks they previously had because of headcount/org latency constraints. Value generation in new frontier domains at an unprecedented level, that's the AI optimist's banner.

![](https://news.ycombinator.com/s.gif)

I don't get how this can happen unless AI completely stops advancing just at the point where it's a useful tool in some domains but not really smarter than humans, which seems wildly unlikely

![](https://news.ycombinator.com/s.gif)

it is possible to have bright future according to recent books from acegmolu as long as you taking care the working class, really the ordinary one not the top 5% or 10% elites.

![](https://news.ycombinator.com/s.gif)

The current phrasing being worked is *"universal epic income"*. Don't shoot the messenger; not who you asked or even in the category but this appears to be the gist.

Now, my unsolicited opinion: if we're all epic/rich/whatever, nobody is. The squeeze continues, exacerbated.

For a practical example, recall how *'old money'* and *'new money'* handled themselves with a lack of scarcity during, and since, our last gilded age. I see *'post-scarcity'* like I do *'infinity':* academically, not directly/in reality. A tool or aspiration *(for a sales pitch/calculation/experiment)*.

Some optimism to close, consequences. Slow and hopefully reliable.

![](https://news.ycombinator.com/s.gif)

Who created the moniker "universal epic(!) income". The choice of "epic" alone to me is a huge red flag that this is somebody's grift.

![](https://news.ycombinator.com/s.gif)

Elon Musk. It's kind of on-brand, I guess. Wasn't just this podcast appearance or even him, I was serious about the workshopping. Variations of this are common. He doesn't get full credit.

I tend to agree; grift. Or, dare I say it, cult. The biggest offer? A seat on one of *his* rockets to a planet *we*, or models/robots I suppose, have yet to operationalize. It only requires our belief, innovation, and colonization.

![](https://news.ycombinator.com/s.gif)

\> The current phrasing being worked is "universal epic income".

"You must allow us to capitalism so hard that we wrap around to socialism."

"And in the process you will abdicate all economic and political power to us on the hope that we follow through and don't just leave you behind as forever paupers, but just, like, trust us bro."

![](https://news.ycombinator.com/s.gif)

Apropos nothing in particular, a quote I wanted to share; *"bunkers are lootboxes"*

![](https://news.ycombinator.com/s.gif)

My teenage son cackled like a hyena when I shared this.

The kids are alright.

![](https://news.ycombinator.com/s.gif)

The inevitable (failed) revolution. Wealth extraction from the working classes by the super-rich is going to pressure ordinary people further and further towards political extremism. Russia, China and NK will continue to capitalise on the idealogical vacuum, and shit will get nasty.

Oh wait...you said *opt*imistic?

![](https://news.ycombinator.com/s.gif)

I'm planning to get glasses soon, after destroying the old ones 5 months ago. Just bought first house and was tight with money, so even an eye check and cheaper glasses were a stretch.

Had a bad time working through full time job, part time school and problems within relationship, which in total was a little too much.

At the same time a friend pulled me into my first non technical hobby and made me join a sports club for the first time. Sport shooting (0.22LR 25m olimpic pistol rapid fire and precision) gives me a lot of joy through great peace of mind after a training¹, but also meeting lot of people I would normally didn't meet (lost a lot of friends to having a wife, not being super social or just good at taking care of them, people getting kids and wives, starting companies or me stopping smoking weed {last one not that unhappy about}). But there's also the joy of slowly gaining mastery of a skill.

After loosing glasses to a fit of rage, my aim got much poorer. I have very slight astigmatism, can function without glasses no problem, just have a little larger ~serif fonts everywhere. This gave me a lot of humility from scoring very low on competitions. But also forced me to focus on other parts of the shooting technique, like proper grip, posture/position, breathing and trigger work.

To make progress you pretty much have to practice twice a week, which is also about the amount of meditation/hobby time I needs to keep level, free and happy despite the stress of daily life.

And after few months of shooting with a handicap, I'm hoping to get much better results with glasses.

Ad 1: especially with air pistol 10m olimpic, it's like zen, near complete silence on the range, having to reload each pellet each shot, watching your breath for each shot and emptying the mind from any expectations as you take aim and shoot. air is fun, because it's super difficult (gas canister messes up gun's balance so it's heavier in the hand despite being the same mass as 25m rf Olimpic pistols) and you get much more repetition per training, as due to being safer, you can shoot on your own accord. and therefore you can also more deliberately focus on different aspects of the technique.

![](https://news.ycombinator.com/s.gif)

Cheap glasses are perfectly fine btw. I've been buying them for the past 10 years, and no issues. I have myopia and astigmatism. I replace them every year or so, but whether I spent £20 or £200 seems there is no difference in the quality.

![](https://news.ycombinator.com/s.gif)

Human intelligence.

![](https://news.ycombinator.com/s.gif)

AI *will* help us build a more empiric and formalized approach to governance, regulations, economic steering, etc.

That does not guarantee that our delusional elites will accept "woke AI nonsense", but individuals or smaller players will be able to eg. find and leverage tax loops holes until policy makers fix them.

First, it was code, now math and soon law and economics.

![](https://news.ycombinator.com/s.gif)

My children will live a better life than me.

They are the fifth generation of my family to be American and I thank god every day that my great grandparents crossed oceans to come here.

![](https://news.ycombinator.com/s.gif)

I'm having an emotional hangover after having organized a party. So it's really not the best time for me to answer such questions.

![](https://news.ycombinator.com/s.gif)

Cures for cancer

![](https://news.ycombinator.com/s.gif)

I'm optimistic that "AI" companies will finally bankrupt and stop destroying planet and society.

![](https://news.ycombinator.com/s.gif)

How are they destroying the planet and society and why would they go bankrupt?

![](https://news.ycombinator.com/s.gif)

I think all the onslaught of LLM attacks on infra etc will ultimately leave it in a better place; the defense can run the same LLM as the offense in the end, and usually better; so in the end we will be stronger, not weaker.

But ugh the transition is kind of painful right now.

![](https://news.ycombinator.com/s.gif)

Environmentally: Solar and batteries. Drone delivery instead of vehicles. Growth in mass transit. Decentralized living normalizing through telecommuting/WFH allowing regional living. Reforestation and re-wilding having higher resonance with younger generations.

Technology: I'm optimistic about the growth in voice interface innovation. Now that LLMs are cheaply available for voice-to-text, I think a lot of software is going to begin to have smarter intergrations. RSI will fade amongst programmers, because it's simply a symptom of bad UX. I'm optimistic about a maker renaissance, because it's so easy now with LLMs to find the missing teachers.

Politically: I'd like to see well designed AI-enabled democracies reduce human corruption and enforce transparency, and I truly believe they will. I'm optimistic about a rebalanced world with the US taking a back foot while it internally reconfigures. I'm optimistic about Russia, North Korea and China's leaders dying. I'm optimistic about the next generation of Chinese taking the country in a different direction which the current leadership has sort of stonewalled with an authoritarian focus, as I'm certain they will. Similarly, I'd like to be optimistic about post-Bibi, post-Naza Israel having a look in the chosen mirror but that's pipe-dream until it happens.

Socially: Women's rights are increasing globally. Clearly, we've reached peak alcohol and peak tobacco, and while neither are going anywhere, I'm optimistic about the effect on the world. Legalization of alternate mental states is a good thing, especially entheogens and empathogens. I'd like to see people dropping nationalism entirely: teaching an Einstein-like view of the world, where animal rights and human rights are seen as natural co-linear thought patterns, and clubbing in to little groups is seen for the tribal backwardness it is. I'd like to see admission that western democracies have done a lot of harm in the world, and that they're not infallible, and that corruption generally controls them behind the scenes.

Finance: The implosion many of us hoped for never happened with crypto, and instead we accidentally re-empowered the same capital. I wonder if we now have adequate technology that a novel and iteratively deployed system may introduce "your money's no good here" in the same way the Norwegians refuse to invest in poorly behaved corporations with a ground-up focus. That is, generations of humans progressively rank environmental and social responsibility higher on their living agendas and allow agents to optimize their sourcing to these ends. One can hope.

![](https://news.ycombinator.com/s.gif)

\> Drone delivery instead of vehicles.

If you mean over the air instead of vehicles it mostly has downsides, more energy consumption and importantly even more noise pollution. You don't want to have the bulk of things transported that way. It's rather a solution for very urgent deliveries or to reach destinations which are hard to access for vehicles.

![](https://news.ycombinator.com/s.gif)

It's good for food, medicine and light snail mail. Most people don't cook. I agree it's a poor choice for general goods.

![](https://news.ycombinator.com/s.gif)

I am optimistic about mankind fighting less ideological wars and do less bike shedding and start improving the quality of individual lives.

![](https://news.ycombinator.com/s.gif)

The end of work (as we know it). Possibly 80 percent of all "knowledge work" is bullshit jobs (marketing, advertising, management, legal, ScrumMaster(TM), etc.). Would be great to repurpose a large fraction of that to absolutely anything productive (maybe scientific field studies?).

![](https://news.ycombinator.com/s.gif)

I suspect we end up just making memes for each other.

edit: oh and gambling, probably a lot of that as well

![](https://news.ycombinator.com/s.gif)

Thats okay, but I doubt we would just do that. We should definitely try once at least and see what happens.

![](https://news.ycombinator.com/s.gif)

Pretty much everything.

\> "Life finds a way" > - Dr. Ian Malcolm (played by Jeff Goldblum)

![](https://news.ycombinator.com/s.gif)

Neurocybernetics!

![](https://news.ycombinator.com/s.gif)

I am optimistic that so many things have gone so terribly sideways over the past year that the pendulum will swing back and there is a strong chance that some of the major issues causing human suffering could finally be addressed. It's not likely. But it's likelier than it ever has been before

![](https://news.ycombinator.com/s.gif)

I’m optimistic about the future of America or some version of it, western civilization, AI, and my own personal future.

We are going to go through some troubles and problems but I think ultimately we are much, much stronger and more capable than what you read about on the Internet and we will do what’s necessary to protect our way of life and continue to be a beacon of hope and progress for the world.

There are a lot of bad things that happen and negative externalities but at the end of the day the default perspective of someone living in the US or in some cases other countries around the world, is one of reserved determination, creativity, enterprise, and the strength and will to act when necessary.

![](https://news.ycombinator.com/s.gif)

Optimistic about our future in general...

These rich people, elites, leaders (or some may be called dictators) whatever you call them, they just do whatever they want and the only part that suffers from this are people like us. I hate this but I am sure that one day world is gonna be a very different place.

![](https://news.ycombinator.com/s.gif)

TODAY

![](https://news.ycombinator.com/s.gif)

nothing

![](https://news.ycombinator.com/s.gif)

robots. robots. robots. Finally i get to choose to or not to participate in the main stream economy. I will root the robot and then use it for all the work I need. Yay

![](https://news.ycombinator.com/s.gif)

In past 8 - 10 years I would have said the future isn't exactly looking great. I mean I wrote them down annually in the HN yearly predictions.

I think 2026 is the first year where I would put the future is quite bright and optimistic. There is a clear path forward.

AI has provided enough Capex for everyone in the hardware industry. No longer are customers trying to ask if they could squeeze another penny out of it. But: here the total market is a few hundreds billion *extra* per year. Could we have something faster.....

PCIe 7.0 and 8.0 are pulled at least 2 - 3 years forward. And the implementation has also speed up by AI needs, Nvidia being the main cheer leader. You could even argue it arrives 3-4 years earlier. PCIe 8.0 is a draft 0.5 already. I wouldn't be surprised if there will be PCIe 9.0. And they may be skipping ahead to Silicon Photonic. Again pulled at least 3-4 years earlier. It seems there are infinite appetite for performance with AI requirement.

People are moaning about RAM and NAND prices. But I am the only few on HN who is happy about it. Business wise it is great. These commodity manufacturers are finally making enough money to further invest and work on some major breakthroughs. The large Capex allows even higher manufacturing capacity to be built as well. DDR6 is moving along earlier. HBM, HBF and even DDR7. There are these hyperdscaler companies combined with over 10 trillion market cap saying shut the fuck up, I will pay just give me the tech. Great! When was the last time hardware companies ever had that. I dont record one in the past 20 years.

What people dont also realise is that the cost of every generation of leading node has gone up. I have written about this on HN since at least 2014 IRRC. I would have thought in 2023 would see bottleneck. Basically these chips volume isn't increasing, they can't increase the price enough to cover the cost. So we would have to spread out 2 years of cost to amortised over 3 years instead. Effectively meant our improvement is slowing down.

Not with AI Capex. TSMC is scrambling to meet demand. More Fabs, More capacity, I didn't quite understand all of these in 2024 or early 2025. It wasn't until 2026 when all the data aligned we are seeing anywhere from 10x to 100x increase in computational needs. Just look at Github. I dont remember anything like this happening in such short space of time. Not with Smartphone, Not with Internet, Not with PCs.

I once questions whether the market will have enough money for GAA 2nm. Now not only A16 but A10 and possibly A8 are all well funded. This has other effect on down stream industry. For example Massive MIMO on 5G Advanced and other telecom equipment that could make good use of it.

I wrote on HN in 2022 \[1\]

\>>Amazon said Thursday that revenue growth in its cloud-computing unit slowed in the third quarter to 27.5%.

\>27.5%. It is lower that their previous 33% over the past few years, but at the current size of AWS growing 27.5% is still ridiculously good. To put this in perspective, if AWS continues to grow at 33% in 2022 and 2023. Then the whole 2023 33% growth alone, would equal to the size of the entire AWS in 2018. It is not the first time Amazon said they are limited by how fast they are building out Datacenter and getting hardware resources ready. It will be interesting to see further details given out in AWS re:Invent 2022. Especially on Graviton roadmap.

That was in 2022, they were adding entire 2018 AWS capacity in a single year. If that wasn't crazy enough. They are still multiple of that in 2026 and continue to do so in 2027 and possibly 2028. Numbers and scale that I just can't comprehend or understand.

People have been calling this another Internet bubble era. Over building fibre that later became dark fibre. I can't count how many times I have seen this posted. Especially in 2024 and 2025. I hope in 2026 we realise we are not over building anything. Demand is insanely high. Normal people are discovering paying a few thousand USD could have their Apps done. The scale is insane. Plenty of things we imagine or wanting to do are still limited by tokens or compute. Nothing in 2026. 2027 or even 2028 is over building. It is barely catching up to demand.

LLM is still improving. And perhaps for anyone with access to Chinese LLM circles, they still have plenty of on going work in efficiency. There is no clear end in sight of bottleneck. The field is still wide open. Frontier model doesn't seems to be hitting bottleneck either. We can't tell if we will hit some sort of bottleneck in 5 years time. But it looks like we are good for another 2- 3 years minimum.

LLM already solves maths. And more to come. It unlocks efficiency that previously took a lot of time. From Design, EDA to Silicon Verification. It will unlock another PC and Smartphone upgrade cycle. That would be another 8 - 10 years cycle. Everything combined this is looking like another Smartphone Cycle started in 2007.

The side effect of AI DC is the energy requirement. I think Jensen said it multiple ties about the 5 layer. But the fundamental is electricity generation. All of a sudden China is speeding up with their power capacity planning. They already install more solar power that the rest of the world combined. And they are looking at doubling that as well. They have their original 15 years of electricity built out plan, it looks like they intend to speed that up as well.

Considering China is 33% of world electricity generation, and likely reach 40%+ in the next 10 years. Their renewable investment would mean within next 10 years time most of those electrify generation would be green.

And because of that, Battery development is accelerating. China is putting more money into Grid storage. A lot of the renewable development was slow down in 2025 because the grid and battery couldn't keep up. But the changes in demand for AI ( And partly the strait of hormuz ) meant they need to keep up and grid battery is an important part of it. I am seeing what should be a 20 years roll out, at the scale of China is already an insane speed, shorten to 10 years or earlier.

Someone recently formalised US federal law in Lean. \[2\] 302,443 sections of the Constitution, the US Code and the Code of Federal Regulations. 1.2 million cross-references and 2.2 million rules were used to identify logical errors, each traced to the law that introduced it. There is a future LLM will also help "*refactor*" a lot of regulation and bureaucracy we have built up over the past 200- 300 years. There will be lots of work for people to triple check a lot of these.

Robots are finally a thing. I can't believe the speed of this being iterated in China. But it turns out having Robots replacing human workers in factory might likely never happen in the way we thought. Mainly because the Chinese have quickly discovered it is easier to ask LLM to design and implement specific machines for a set of task that will be a lot faster for mass manufacturing than robots mimicking humans work. Human Robots will be the last last mile. I am not entirely sure if that ROI will ever make sense.

Drones, Robots, AV, will make last mile delivery for e-commence a lot cheaper. Along with easier travel with AV living further away from City Centre. This will have massive impact on housing prices. Perhaps the biggest asset bubble and evil of modern history. We need to shake those old money up. And tech will be part of it.

Of course the not so optimistic part is geopolitics and state of world economy. But precisely because we got so much in the making I am convinced we are going to get through it just fine. Had you ask me a few years earlier I would have thought we are going to be doomed because there are very little to carry us forward.

The next 20 years will be exciting and interesting.

\[1\] [https://news.ycombinator.com/item?id=33384628](https://news.ycombinator.com/item?id=33384628)

\[2\] [https://x.com/lexifinadotcom/status/2129733723381706938](https://x.com/lexifinadotcom/status/2129733723381706938)

![](https://news.ycombinator.com/s.gif)

No way

![](https://news.ycombinator.com/s.gif)

این نیز بگذرد

"This too shall pass"

edit: also read Ecclesiastes.

![](https://news.ycombinator.com/s.gif)

AI getting better and cheaper, hardware getting cheaper, we find workarounds around mass surveillance.

![](https://news.ycombinator.com/s.gif)

Where, how and why would hardware get cheaper?

![](https://news.ycombinator.com/s.gif)

One way would be supply raising to meet the demand and the other would be demand from data centers declining.

For some parts it seems China is trying to compete.

![](https://news.ycombinator.com/s.gif)

I’m optimistic about the (relatively) younger generations, let’s say those under 25, I find that they are being way more critical when it comes to tech and using technology. I hope that they’ll be able to repair some of the societal damage us, the older generations (I’m mainly thinking about millennials and X-ers, I’m an X-er myself) have done to the world as a result of our fascination with all things tech.

![](https://news.ycombinator.com/s.gif)

The new generation will find a way to fix what's broken for them. Though for them it's probably not even looking broken, just the way it is. And what is it that's broken anyway?

![](https://news.ycombinator.com/s.gif)

concurrency

![](https://news.ycombinator.com/s.gif)

life

![](https://news.ycombinator.com/s.gif)

That I'll achieve the last yoga technique I'm working on and get fucking high.

![](https://news.ycombinator.com/s.gif)

Nothing at all. If AI remains centralized then the nice billionaires friends with epstein are not going to share the wealth with us so we can live like in The Culture books, they'll just prompt Claude2030 "kill everybody except this chosen, make no mistakes" and enjoy the lightcone. And if AI gets decentralized nothing stops some rando to vibecode a biological weapon that kills everybody, or something, just for the lulz, it's just a matter of probability.

(i'm just a nerd thar grow up loving scifi ai and shit, and now that we have the thing for real i'm totally repulsed)

![](https://news.ycombinator.com/s.gif)

I am optimistic the AI bubble will burst and humanity will prevail.

![](https://news.ycombinator.com/s.gif)

All bubbles burst, how will this one bursting benefit humanity?

![](https://news.ycombinator.com/s.gif)

Uh... that this forum doesn't have a lower age limit. I'm 13 :)

![](https://news.ycombinator.com/s.gif)

I do not think anything excites me to get up in the morning and I strongly believe in the next 100 years we will see a sharp population decline.

When it came to mental health therapy a lot of AI companies implemented "guardrails" which just tells users to see a professional therapist. But there are people and a growing number of people who constructing their ideal partner through massive markdown files which goes to excruciating details. Daily scenerios. Talking to folks, they say it gives the same dopamine hit as porn or even worse the feeling you have when you drive home after a good day with hanging out frends. And it is mindboggling.... That is it.

And I am not sure what I am seeing... Marriage sure is a social Institute and modern anthropology does not dictate marriage or even relationship as a necessity. So when you take away the companionship aspect of of relationship you really do not have much to offer.

Back when Meta started meta-world investment we all collectively scoffed. But I have seen a generation raised on roblox and minecraft. Pair that with AI companionship... I seriously think a large number of kids (who are adult or will be adult soon) would even struggle to get up from bed.

I saw you and you guys laugh. Hangout at around young people... It is true. Roblox kids are teens, and people talk irl like they are in a reddit forum.

I do not even want to talk about knowledge as a concept. Because that is dead. We are pretending it is not. But we have to call a spade a spade.

We are seeing the golden age of knowledge. We are at the tail part of it. And what I am seeing...is a slow collective and deliberate demise. Even though we will say how can we stop it. We just cant... We are genetically engineered to stop progress even at the cost of us...we are the goldfish in a tank full of food and we are overeating ourselves to death.

Remmeber when climate change was a thing and we desperately tried to scurry to prevent it? Now we gave up. We said it is what it is. We all have short term memories. About a decade ago, Elon Musk... And we thought government is failing at climate change and maybe it will be the capitalists... So yeah.... Collective demise...

But what about new innovations in medical field. Can the average guy even afford doctors visit.

I think...i am not hopeful at all. Anyway I have to get up, why the heck do I even write these crap on the internet. I should be building a log cabin somewhere instead.

![](https://news.ycombinator.com/s.gif)

Dropping support for the death penalty.

![](https://news.ycombinator.com/s.gif)

I do not see it.

In fact, I see the opposite.

And it is all thanks to the results from soft on crime policies.

![](https://news.ycombinator.com/s.gif)

About everything

![](https://news.ycombinator.com/s.gif)

I’m going to get hate, but I’m seriously looking optimistic about my career as a programmer. AI is not just like a super power, it’s like you’re a genie but you’re also free from your bottle and have no master

![](https://news.ycombinator.com/s.gif)

I am optimistic about everything, in AI, it’s a super charged tool, it will not remove the needs for you, the human, to do the job, so you are and will always be needed, however, people who refuse to use it might be left behind. In cybersec, the surge of CVEs is temporary only as it’s some sort of finding decades of issues in retrospect, but the future will be far more secure. Open models will take over in few years, each person will have their own self hosted brain. Hardware will get cheaper next year despite all the news saying otherwise. We will keep having new discoveries across many fields and industries, especially medicine. Despite the militarization and the push for that, I don’t think something major will happen in near future, plus, we live probably in the most peaceful time in earth’s history. Clean energy is cheaper than ever. The issue is with quick news sharing it feels like we are always on the brick of doomsday, we are not.

Go out there, enjoy life, take care of things you love, especially little things in life, have fun, be kind to others, and embrace your journey!

![](https://news.ycombinator.com/s.gif)

By almost every objective measure, life is better than ever, and I'm optimistic that this trend will continue.

Negativity bias is an evolutionary trait that kept our ancestors alive (negative news = danger/survival).

If we just look at the trend-lines, not the headlines:

\- global poverty is an an all-time low (200 years ago 80% of the world was living in extreme poverty, 10% today)

\- Health-related metrics like global life expectancy or child morality look better than ever, and AI will probably massively accelerate drug and vaccine discovery.

\- Formal education went from being a luxury to a fundamental right for everyone. I’m optimistic that AI can further democratize education across the world.

![](https://news.ycombinator.com/s.gif)

\- Frontier AIs are plateauing in useful intelligence and might not reach AGI and take over the world.

\- Local LLMs are usable and getting better, on lesser and lesser hardware.

\- So there's a chance hardware prices will fall and Dirty Sam will miss out on trillions.

\- We are finally going into space, fast.

\- Renewables are winning.

\- Iran might not get the bomb.

\- One day, Putin will die.

\- Mankind might be beginning to realize the threat of the most demented religions and and start fighting back against them.

\- The center might start winning against the demented right and the demented left.

\- Someone might one day invent a discussion site that punishes people who moderate facts down.

Not very optimistic about the last one.

![](https://news.ycombinator.com/s.gif)

I was optimistic that covid would bring America together but have been entirely defeated since. Sorry bros. Depressed AF over here and don't know how to cope anymore.

![](https://news.ycombinator.com/s.gif)

You probably know: exercise, nutritious food, vitamins, omega 3, social activities without screens, therapy. Keep fighting that black dog!

![](https://news.ycombinator.com/s.gif)

I'm optimistic about the decline of MAGA. If the far right loses in the US it will hopefully decline in the rest of the world too. We can move past white grievances and corruption, towards justice and tackling climate change.

![](https://news.ycombinator.com/s.gif)

\> If the far right loses in the US it will hopefully decline in the rest of the world too.

While I would like this, I think that's its unlikely. Essentially "far-right" views (i.e. hostility to immigration) have always been a substantial part of the population, it's just that now they have political parties, whereas before the views existed but weren't promoted by any party.

Fundamentally, in a democracy you actually need to win the argument, pretending your opponents don't exist is rarely a method for success.

![](https://news.ycombinator.com/s.gif)

\> Essentially "far-right" views (i.e. hostility to immigration) have always been a substantial part of the population, it's just that now they have political parties, whereas before the views existed but weren't promoted by any party.

Italy, Austria, France, Denmark, Norway, Germany, Switzerland, Belgium, etc would all like a word.

If you are speaking on the US only, you have the know nothing movement, prop 187, everything between the late 1880's and early 1900's, etc.

![](https://news.ycombinator.com/s.gif)

Are you saying that in those European countries there is not a part of the population that hates their neighbors even if it is because of a historic transgression or two not to mention immigrants from far away lands?

![](https://news.ycombinator.com/s.gif)

Europe is shifting to the right.

Italy, Spain, France maybe to follow, and the Belgium gov just fell so will see what happens there.

Ofc this isn't MAGA, and I'd arguably state Europe could do with a bit more border control, and military spending. It just is a shame it always happens with extreme shifts.

![](https://news.ycombinator.com/s.gif)

American politics have a huge impact on European politics. When the winds change in America, they hopefully change in Europe too.

![](https://news.ycombinator.com/s.gif)

Coming from a major city in western europe, this change is inevitable. Walk around or drive through any city is western europe and the decline is clearly visible from high trust society to ghettos. That's how trouble always starts.

![](https://news.ycombinator.com/s.gif)

Trump and MAGA can only have shifted any sensible person to the left.

But Trump didn't win anyway - the democrats gave it to him with unattractive candidates and unpopular policies.

To win, the left only have to drop their crazy-student positions and align with normal people's views.

Whether they can and will do that will determine whether the future is center left or extreme right.

![](https://news.ycombinator.com/s.gif)

The far right rising is a direct consequence of the "progressives" failing spectacularly and losing the public mandate.

And how the Left lost the public mandate in the US is a case study for the whole world of what happens when your platform just becomes one of sheer disdain and hatred of the common people.

As long as their platform remains one of dismissing "white grievances", no matter how unenlightened those grievances may be in the minds of smug academics and theater kids, they keep conceding ground for the far right to rise.

![](https://news.ycombinator.com/s.gif)

I am bullish on AI. It'll revolutionize the production of goods and services to be far more efficient than before.

I'd say it is the only way out of the stalemate status quo we have. Where 800 million people (NA/EU) exploit the rest of the billions.

![](https://news.ycombinator.com/s.gif)

You mean feed them and provide them with technology?

![](https://news.ycombinator.com/s.gif)

Look at what everyone else is talking about, how right wing populist agendas are agreeable cuz "immigrants" and "ghettos". For once, I'd say fuck all of these first-worlders. This AI business is the time for the rest of the world to shine. Maybe even under China's stead, since the US seems keen on rejecting the buildout of data centers.

I'd say, more for us!

PS - Yes it'll feed and provide them with endless volumes of tech and content. That's the point.

![](https://news.ycombinator.com/s.gif)

BTC

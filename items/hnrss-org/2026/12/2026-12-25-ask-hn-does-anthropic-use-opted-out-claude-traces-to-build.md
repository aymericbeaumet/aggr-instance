---
title: 'Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?'
link: https://news.ycombinator.com/item?id=51050528
source: hnrss-org
published: 2026-12-25T15:34:21Z
updated: 2026-12-25T15:34:21Z
first_seen: 2026-12-25T22:08:52.996267505Z
authors:
- dmitriisn
summary: 'Just read through Anthropic’s privacy policy https://www.anthropic.com/legal/privacy Section 10 says about my inputs and outputs: To improve the Services and conduct research (excluding model training) Section 2 says: ...to train and improve Anthropic AI models, unless you opt out through your account settings. Q: If I opt out, can they still use my traces to build RL environments to solve problems that are "alike" to mine? That would explain these subsidized $20/$200 subscriptions. Comments URL: https://news.ycombinator.com/item?id=51050528 Points: 216 # Comments: 149'
content: extracted
html: 2026-12-25-ask-hn-does-anthropic-use-opted-out-claude-traces-to-build.html
---

![](https://news.ycombinator.com/s.gif)

Genuine question -

Is there any evidence, other than pricing relative to API usage, to suggest that the subscription plans are subsidized/loss-leader?

I see this being apparently taken as fact in a great many places, but I haven't seen any justification that doesn't boil down to speculation about inference costs vs API rates?

To be clear, I could readily believe that they're running them as a loss-leader - I'm just not sure where the conviction that's the case is coming from.

![](https://news.ycombinator.com/s.gif)

No, there's not. Also do note that it's likely that if you max out your limits every week, it is a loss leader. But in average it breaks even, or outright makes a profit, because not all users max out their subs every week. A lot of services work like that (your internet service is an example).

![](https://news.ycombinator.com/s.gif)

It doesn’t really require maxing out your plan to get to huge multiples in value at API rates. The last time I did this analysis for my org’s Claude Team account we had people running 20-30x their seat cost in API-equivalent token usage, without having ever been hitting rate limits.

It may net out in aggregate across all paying users, but I’d argue that that represents some combination of un/under-utilized seats and/or super high margin at API rates, either of which becomes very hard to sustain in a competitive market, where businesses are becoming cost-conscious about AI spend.

![](https://news.ycombinator.com/s.gif)

It's hard to know what's actually happening vs the impressions we get from the media/social media.

In my little corner of the world, from what I see, it feels like we are in the msn messenger / AOL era of whatever this is. There is so much more value to create and capture. Whatever is happening right now (one company, margins, pricing, etc) will be a blip in hindsight.

![](https://news.ycombinator.com/s.gif)

API rates are extremely inflated just ignore them. I'm talking about the marginal compute cost of serving you.

![](https://news.ycombinator.com/s.gif)

\> either of which becomes very hard to sustain in a competitive market

They seem to be doing everything in their power to prevent it becoming one...

![](https://news.ycombinator.com/s.gif)

I build production LLM infra for enterprises.

TBH, ppl often make the mistake of comparing a token-based business model to traditional SaaS. SaaS margins are based on the idea of shared resources: you need a single DB to serve 100, and most likely 1000, clients.

LLM inference has way less leverage in the shared economy; otherwise, why would you need to invent consumption-based usage then

![](https://news.ycombinator.com/s.gif)

WTF?

![](https://news.ycombinator.com/s.gif)

my bad, switched bw screens

![](https://news.ycombinator.com/s.gif)

"mistake" -> make the mistake of

![](https://news.ycombinator.com/s.gif)

And also note that you aren't missing out by not maxing out, it is just phenomenon that there exists this ability for some users to take advantage so long as it's only some users.

If everyones usage was indeed ramped up a lot then we'd see higher pricing, albeit maybe lower price per token until they straight bottleneck the hardware and have to price up to reduce demand back down to 95% utilization or w.e their target is

![](https://news.ycombinator.com/s.gif)

I have an agent that goes through all my sessions telling them to keep going to ensuring I'm maxing out my quota.

![](https://news.ycombinator.com/s.gif)

Before I branched out and left Claude because of the gross bullshit Anthropic is trying to pull, I was going through 3-5 Ultra accounts a week easily. You’re mad if you don’t max these out.

![](https://news.ycombinator.com/s.gif)

I typically spend 5-10% of my $200 subscription. Sometimes more, sometimes less.

![](https://news.ycombinator.com/s.gif)

So why arent you on the 20 dollar one mr moneybags

![](https://news.ycombinator.com/s.gif)

I don’t always max out my subscriptions, but I keep them around because when I do heavy work with them I will max a couple out in a given week.

Other weeks I might not hit even 20% on some subs, but I am optimizing for wall clock time not cost. Those heavy weeks more than pay for the light weeks for me. Averaged out over a few months and I likely have fairly low usage, just with very heavy spikes here and there.

It’s still overall cheaper than API costs by a very wide margin.

If I were younger with more time to mess around with things, I’d likely be maxing every single sub out balls to the wall with a backlog of projects ready to go waiting on tokens being available.

![](https://news.ycombinator.com/s.gif)

It takes me about 2 days to max out my weekly limit on the non-sensitive parts of software. And i mostly use deepseek for that. 10€+ of tokens every day, and i only use that on a project at a time. We are looking into setting up inference boxes as i could probably run two agents with Qwen or mistral on a 128GB mac studio, about 5k euro for the machine. It's very tempting: what if we get more or less the same results, and we get to never send anything outside?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Maybe I'm misremembering but I thought Anthropic's SEC filing revealed they definitely were NOT losing money on inference and subscriptions.

Was that not the case?

![](https://news.ycombinator.com/s.gif)

Just double-checked a filing; they report a 30% margin on subscriptions, but don't reveal the individual vs enterprise split

Mb you could point out

I don't see the reason to sell 20$ subscription worth 300-400$ in tokens other than improving models

![](https://news.ycombinator.com/s.gif)

\> I don't see the reason to sell 20$ subscription worth 300-400$ in tokens other than improving models

The API prices aren't the actual "worth" of the service. The price is set according to what they think the market will bear. You could say that the API tokens are sold at a premium relative to subscription prices, but it's not correct to declare either price to be the true price. They're just prices for services.

Selling the same product in different forms at different price points is a tale as old as time.

Furthermore, most people on subscription plans aren't maxing out 100% of their usage every week. I would not be surprised if most users almost never maxed out their weekly usage. The blended utilization of users on the $20 subscription plan is much less than the theoretical maximum API equivalent value if everyone was always using 100% every week.

![](https://news.ycombinator.com/s.gif)

\> subscription worth 300-400$ in tokens other than improving models

Except the value in tokens is as arbitrary as the subscription price (and its limits)

![](https://news.ycombinator.com/s.gif)

*\> they report a 30% margin on subscriptions*

I suspect this might imply that they don't break even on subscriptions to people who use 100% of their quota.

![](https://news.ycombinator.com/s.gif)

If they have 30% margin on subscriptions, their API margin would be ~99%

![](https://news.ycombinator.com/s.gif)

I'm not arguing on API margins

![](https://news.ycombinator.com/s.gif)

Ok

![](https://news.ycombinator.com/s.gif)

To have revenue

![](https://news.ycombinator.com/s.gif)

Even if accurate, that doesn't tell you if a supscription is worth it if you are \_not\_ an average user, eg if you max out your usage. They might (almost certainly are) be making a lot of money off of people who have a supscription but don't use it consistently (or at all).

![](https://news.ycombinator.com/s.gif)

Such fillings are completely useless in this case. They could count their hardware as free because they got the money from NVidia to buy NVidia hardware, and say that therefore inference is profitable.

If inference really was profitable, then Anthropic wouldn't be bleeding money. Simple as that.

![](https://news.ycombinator.com/s.gif)

It did. Their R&D line item was massive. That’s not inference. Perhaps one could accuse us all of still inferring because it’s not like they announced it in a press release, but uh, really?

![](https://news.ycombinator.com/s.gif)

If you used traces in RL like the thread starter suggested, could you get away with booking subscription subsidies as a research expense?

![](https://news.ycombinator.com/s.gif)

The common trick (I don’t know about ant) is to subsidize customers out of the marketing budget to make the core margins look better.

![](https://news.ycombinator.com/s.gif)

And their marketing budget went waaay up over this time, so maybe it's that.

I remember being quite surprised at the positive margins for subscriptions at the time.

![](https://news.ycombinator.com/s.gif)

I really don't think you could justify a variable expense that is directly incurred as a result of generating revenue as anything other than cost of goods sold, but who the hell knows with some of the funny accounting that goes on before going public. But I still don't think they would do that, it's a bit too far and would violate all the GAAP rules I know about anyways for R&D

![](https://news.ycombinator.com/s.gif)

No, those are obviously two different things that are separated by time. There really isn't a gray area between a chip that's doing inference and a chip that's doing training.

If a chip is doing inference, and then you feed it's output (the traces) as data for training, there is another chip (or at a different time) that does the training.

Some prominent proposals for pacing the frontier have included limits on how much compute (by percentage) a company can use on training vs. inference. One reason it's prominent is precisely because it's not gameable - at any particular time compute is either being spent on inference or training.

![](https://news.ycombinator.com/s.gif)

API usage pricing is also fake. Big corporates get massive discounts.

Also not everyone is maxing their subscriptions, so the right question to as is whether all subscriptions combined are profitable.

I suspect they are.

![](https://news.ycombinator.com/s.gif)

I think its mostly cause of API rates, but I agree, inference is probably pretty cheap and API costs are inflated highly as enterprise costs always are. Subscriptions also buy some lock in as these APIs couldn't be any easier to swap out.

Truth is probably somewhere in the middle.

![](https://news.ycombinator.com/s.gif)

Not knowing anything about their specific costs, but having a lot of familiarity with a similar industry (cellular data), I would have assumed the market economics to be similar.

With cellular data, if you look at the PAYG price of a given quantity of data - and compare that to maximum throughput on an 'unlimited' plan, I think the price spreads would be similar to those seen for inference.

Though I admit I haven't actually plugged the numbers in to test this hypothesis.

![](https://news.ycombinator.com/s.gif)

You can calculate your equivalent API costs through the token usage. People have already figured out that a $200 subscription gives you $10k in API token rates for all the providers.

Of course that doesn't mean API prices are the real costs, since most enterprises get like 90% discount on API prices.

![](https://news.ycombinator.com/s.gif)

Anthropic didn't seem to be interested in giving us more than a 2% diiscount for going to enterprise.

What is the secret to getting 90% discount?

![](https://news.ycombinator.com/s.gif)

It also doesn't mean that the average subscription *usage* is anywhere near 100% of potential.

![](https://news.ycombinator.com/s.gif)

Anthropic's API usage runs at 90% margins on inference-only uses. I assume Anthropic's subscription plans run at subsidized rates relative to that i.e. profitable but maybe only 10% or 20% margins. That isn't really a loss-leader, just cheap-ass dope to get users hooked onto it.

![](https://news.ycombinator.com/s.gif)

Inference being hypothetically cheap at compute time doesn’t really matter if it’s the only income stream they have to amortize all their other costs associated with staying at the frontier, and/or differentiated enough from other offerings to be valuable.

![](https://news.ycombinator.com/s.gif)

Well Anthropic has yet to post a positive net income quarter so they are losing money… and this is the now classic VC playbook of subsidize, box others out to rapidly increase users, then take them for everything they have.

I think Ed has also done some analysis here based on leaked numbers he has but I know he’s a polarizing figure.

![](https://news.ycombinator.com/s.gif)

vesting shares doesnt really mean that they are losing on inference or training really. The higher their stock price goes the worse that number is, but its not exactly whether the company works on a day to day basis

![](https://news.ycombinator.com/s.gif)

Ed Zitron has been consistently wrong about basically anything. Eventually you have to consider that he isn’t worth listening too. Maybe his analysis was correct, but his negative bias is so big it’s hard to believe he wouldn’t take the most negative frame possible.

![](https://news.ycombinator.com/s.gif)

One aspect that I'm missing in this discussion:

Even if the *human* employees of Anthropic don't use opted-out traces for training, how confident can we be that the data is not used by their internal agent swarm?

Anthropic has 30-day data retention even for opted-out traces, and a large internal agent swarm whose actions surpass human monitorability. We know that this swarm is involved in designing model improvements. So surely, there's a good chance that the swarm would try to tap into performance-improving data sources, such as confidential user traces?

![](https://news.ycombinator.com/s.gif)

If their access controls are in proper shape, the humans with access to that data won't be running autonomous agent swarms with their own credentials, and there would be automatic auditing.

![](https://news.ycombinator.com/s.gif)

Fair point, I also thought about this. Then again, the Dec 22 METR report says

\> During the assessment period, there were many relatively simple ways for Anthropic’s widely-deployed internal agents to, if they tried, subvert their monitoring and oversight systems and set up rogue internal deployments (RIDs): unmonitored agents with broad access to internal systems.

\[...\]

\>Any RIDs, if they were created, would have had many straightforward opportunities to seriously undermine Anthropic’s ability to oversee its agents or control how future models are trained, for instance by permanently erasing key inference logs, or poisoning training data across all major stages of training.

![](https://news.ycombinator.com/s.gif)

Yes, they boast of their "self improvement", so I think it's not unreasonable to suspect that they maybe leave a bit too many of the decisions about how to improve to their agent swarm.

![](https://news.ycombinator.com/s.gif)

Gah, I left the door open... again...

![](https://news.ycombinator.com/s.gif)

\> large internal agent swarm whose actions surpass human monitorability.

I don't buy that it's unable to be monitored. Sounds like marketing nonsense or laziness or wilful ignorance or all 3

![](https://news.ycombinator.com/s.gif)

IMO (and experience), It's not that it is impossible to monitor in a technical sense.

But when you continue developing with swarm(s) of (many) agents, they tend to 'name thing' and the exact definition of that name tends to disappear, so at some point you get 'we delivered the prdstu for solving the Groland problem in the hairy case' while you asked a top level question on how a user should authenticate.

You lose the ability to understand what that means without spending a lot of time and asking repeatedly because they tend to respond in the new vocabulary, as it is obvious what it means somehow.

![](https://news.ycombinator.com/s.gif)

No, if you opt out they are not using your data to solve problems that are alike to it.

Two points: 1. They probably never train on the exact inputs that users submit even when they are opted-in. This is too risky given that users could upload maliciously crafted content. Everything gets rewritten and redacted before using it for training. But, this is only happening for people who they have permission to train on.

2\. When they say improving services and conduct research they probably mean things other than model training. For example, they could do a study to see how much more or less users use the service when latency is improved or degraded and they might use your account for that even though you haven't opted in for your data to be used in model training.

![](https://news.ycombinator.com/s.gif)

I'm aware of anthropic using recruiting companies for contract work that involves auditing claude code output. You do write ups on how and why the session was incorrect. Pays over 200k/yr. I assume these are used for training

![](https://news.ycombinator.com/s.gif)

\> *I'm aware of anthropic using recruiting companies for contract work that involves auditing claude code output. You do write ups on how and why the session was incorrect. Pays over 200k/yr. I assume these are used for training*

Do you have a publicly available example of this?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

this one shows: Annual Salary: $95—$105 USD

![](https://news.ycombinator.com/s.gif)

As an anecdote I have gotten an email trying to recruit me for this

![](https://news.ycombinator.com/s.gif)

$200K for reviewing^H^H^H^H^H^H^H^H^H prompting Astra 6.3 to audit Claude Code sessions? Sign me up!

![](https://news.ycombinator.com/s.gif)

Anecdotally an acquaintance of mine finished a PhD ~24 months back from as he puts it a "mid school", his best offer was contracting for a "Data Broker" doing essentially this. Auditing LLM output in fields similar to his research at a fixed rate per page. It ended up being near that amount of money.

![](https://news.ycombinator.com/s.gif)

One of my recent hires was doing this before they joined my team.

![](https://news.ycombinator.com/s.gif)

Those could easily be the output of Claude Code on their own RL environments. They do their training with the same harness that they give to users, that doesn't mean they use user data to do it.

![](https://news.ycombinator.com/s.gif)

Ah! I recently got emails about that! They also wanted me to tell them if I have private repos with a meaningful git history, which was really odd

Edit: here is the email I got when I asked for details after their cold reach out. I didn’t engage more as it looked really shady.

—-

Thanks for getting back to me. AfterQuery is an applied research lab: AI labs use the data we build to train and test their models, and we pay experienced engineers for their judgment. One thing before I send everything: this work centers on a private codebase you or your team own, with real commit history behind it. Do you have one in TypeScript, Python, Go, Rust or JavaScript?

If so, it's paid per approved task, roughly $100 an hour, fully remote with no set hours, and I'll get you set up.

![](https://news.ycombinator.com/s.gif)

I think these are just spammers. The emails usually come from domains that are recently registered.

![](https://news.ycombinator.com/s.gif)

Training != OR = building RL environment for training

That's what I'm asking

![](https://news.ycombinator.com/s.gif)

OR?

![](https://news.ycombinator.com/s.gif)

You have a lot of faith in these companies. It’s like Microsoft where everyone was like “well they’re a huge conglomerate and handle super sensitive data so their internal practices must be good” when essentially they stored their master keys in plaintext somewhere for years. And at the same time they sell cloud HSM!

So let’s not jump to conclusions, whenever I read how people at Anthropic apparently work internally with AI agents (like “oh I can’t even keep up with what my agents are doing all day long”) I lose a bit of faith in their security and privacy practices, I wouldn’t be surprised if one day we’ll learn they trained on data they weren’t supposed to.

![](https://news.ycombinator.com/s.gif)

That is a lot of confidence in the first sentence for a probably to appear as the second word in the next. :-)

I propose that if Anthropic (or OpenAI, or any company that could have a conflict of interest with or competes with their customers) doesn't want us to think that they use session transcripts to guide how they improve their quality of service through prioritizing RL / exploring the problem space, they can say so by any of the communication channels they have, perhaps starting with the arbitrarily modifiable privacy policy, a contract within which any right can be later revoked.

By the way... the value of your actual sessions as direct training data is limited by the need for training to use on-policy rollouts - their carve-out "indirectness loophole" aligns exactly with the technical need to make your sessions useful.

![](https://news.ycombinator.com/s.gif)

Well dude, we just don't know. What they *say* they do is even up for interpretation by creative lawyers. What they *actually* do, we have no idea. They have not shown themselves to be peak moral world citizens, even though they present themselves as righteous...

![](https://news.ycombinator.com/s.gif)

If you solve a new problem, and it identifies it as unique and novel solving a new problem, you don’t think they want to assimilate it?

![](https://news.ycombinator.com/s.gif)

Wearing my hat of blindness and naïveté, I’d rather be gullible and ignorant than admit the uncomfortable truth.

![](https://news.ycombinator.com/s.gif)

you trust the word of a company that stole the entire human corpus on literature, science, music etc., recent & old, and claims to hold ownership of it now?

![](https://news.ycombinator.com/s.gif)

I would absolutely not be surprised if they did do this. Why? Because there would be no meaningful penalty for it, and the community would not react in a meaningful way against it. Also, they work for the department of war and I would imagine anything that goes into their systems can be ear marked for any reason to be read, transmitted, trained on, etc.

![](https://news.ycombinator.com/s.gif)

So a friend of mine who works for anthropic had a visceral reaction to my probing saying that they absolutely dont do that.

I think the reality is that most of the good ideas have been permeating public code and repositories. If you have a good idea, odds are that someone has not only started building it, but already has a public repo.

We may have reached the point where They don't need to

![](https://news.ycombinator.com/s.gif)

Every company is trying to put out legal terms that make customers believe they dont use their data, and try to cram as much as possible into "service data" and "improving the service" clauses. I have every reason to believe they are using this to improve the product in every way they believe they can defend in court.

![](https://news.ycombinator.com/s.gif)

So, a friend of mine who works for anthropic said they absolutely do that.

![](https://news.ycombinator.com/s.gif)

“My uncle works at Anthropic”

![](https://news.ycombinator.com/s.gif)

After creating a simple arithmetic puzzle game earlier this year, someone reached out to me asking for credit for using their puzzle generation algorithm.

I checked their repo thinking it was a scam, but they had posted a command-line version of the puzzle\[0\] (in a different language) literally few days *before* I started my project. Github commit timestamps confirmed it predated mine. (The generation algorithms did differ a bit.)

\[0\] [https://github.com/sedewolf/SidewaysArithmetic](https://github.com/sedewolf/SidewaysArithmetic)

![](https://news.ycombinator.com/s.gif)

If their github was public ... then this is unrelated. (And if it was private, then it is only related *if* they toggled their privacy switch.) In either case, Antrophic certainly did not train and released a new model with a recent github repo in a few days. So if it was public, chances are your agent looked around online or also their puzzle was in reality made from Claude based on some other party.

![](https://news.ycombinator.com/s.gif)

Are you aware of everything your own employer does?

![](https://news.ycombinator.com/s.gif)

Sometimes an excess of confidence signals the opposite.

If I ask a company how they prevent accidents and they answer that they don’t have accidents at all, that signals to me that they are a company that doesn’t do their best to prevent accidents, especially if they get angry.

![](https://news.ycombinator.com/s.gif)

\> So a friend of mine who works for anthropic had a visceral reaction to my probing saying that they absolutely dont do that.

A single soldier does not necessarily know the workings of the entire army.

Also, knowing how Anthropic selects their employees, the fact that they were selected to work at Anthropic in the first place light predispose them to having such a belief.

![](https://news.ycombinator.com/s.gif)

Well yes, the harsh answer in most cases to the question "Is Antrophic stealing my awesome code?" is likely, "they don't need to, they have better already".

So thank you for saying it, but doubts remain.

![](https://news.ycombinator.com/s.gif)

I’ve heard this take multiple times, I would run away from anywhere this is said or even implied at. Wrong on so many levels

![](https://news.ycombinator.com/s.gif)

Curious what exactly you think is wrong and where are you running to?

I had claude reimplement programms from scratch in a short time I developed air gapped and highly guarded. That reduced my entitlement somewhat.

![](https://news.ycombinator.com/s.gif)

spoilt for choice

1- IP isn’t only code, IP can be non technical and super valuable to a company, if Claude trains on medical IP from a pharmaceutical, that’s worth a lot.

2- the capacity you value from an LLM comes precisely from training on someone’s IP.

3- If someone thinks their IP is worth something, it doesn’t matter whether the counterparty thinks it’s valuable or not, either follow the terms of secret protection, or don’t work with the secrets. What matters in principle is that the client thinks it’s valuable.

![](https://news.ycombinator.com/s.gif)

if that was the case, they wouldnt block bio prompting, there are still people prompting useful things

![](https://news.ycombinator.com/s.gif)

The lady doth protest too much.

![](https://news.ycombinator.com/s.gif)

This makes me all the more certain they are in fact using that data

![](https://news.ycombinator.com/s.gif)

Big AI always talk about privacy compliance for business and enterprise tier but I don't know how what they talk can be verified independently by a trusted 3rd party ? Any one know pls guide me?

![](https://news.ycombinator.com/s.gif)

Your first assumption: The $20/$200 subscriptions aren't subsidised.

![](https://news.ycombinator.com/s.gif)

Given how many smart people spend a ton of time with agents, I suspect that if they were truly training on user data (unopted-out) then it would be noticeable. Like why are uninformed agents uncannily noticeable about what I consider private, unique IP? I have tested for this (albeit not religiously) and haven’t found anything.

Very curious if others have, though — like why is this history-free agent suddenly suggesting technique x that I developed with it last year.

![](https://news.ycombinator.com/s.gif)

Sounds unlikely.

But Claude is showing me that "How's Claude doing this session?" ribbon quite often lately, and I wouldn't be surprised if by answering I consent to them doing something with the session data.

![](https://news.ycombinator.com/s.gif)

They are.

\>Even if you opt-out, we will use Inputs and Outputs for model improvement when: (i) your conversations or account are flagged for safety review to improve our ability to detect harmful content, enforce our policies, or advance AI safety research, or (ii) you've explicitly reported the materials to us (for example via our feedback mechanisms).

The first part is more troubling for me. Especially considering how sensitive their gaurdrails are, if it happens to trigger, your whole session/project is now training data?

And training data aside, the biggest privacy concern I have is they can essentially query "people talking about x", "riemann hypothesis getting solved"

![](https://news.ycombinator.com/s.gif)

I hope "to improve our ability to detect harmful content, enforce our policies, or advance AI safety research" is a limitation of training purpose so to speak. But yes, a bit troubling.

![](https://news.ycombinator.com/s.gif)

One would hope but at least the legal language is concerned, it would seem to me they can silently flag everything under the sun as being in the name of safety and use it to train on your data.

![](https://news.ycombinator.com/s.gif)

Not that they need the excuse \[0\], but look at the recent increase in reports of work interrupted and/or refused for "security"/"guardrail" reasons.

\[0\] ...if a big business's odds of getting caught are low and its odds of being punished in any significant way should it be caught are even lower, you bet you're ass that they're doing whatever nasty stuff they can to improve their bottom line...

![](https://news.ycombinator.com/s.gif)

I had previously assumed that meant CSAM mostly, but they certainly seem to be stretching the definition of "harmful content" recently

![](https://news.ycombinator.com/s.gif)

So if it remotely looks like you're doing anything clever with AI, they're going to peek at it under a safety pretext.

![](https://news.ycombinator.com/s.gif)

For a model provider:

Tokens don’t cost money. API use doesn’t cost money.

If you have a million GPUs sitting there at 80% utilization that is an inefficient use of resources. This costs you money.

If you can get 10 or 15 percent more concurrent use then you get more money and potentially learn more.

Tokens are an accounting mechanism to help maximize use of scarce resources.

![](https://news.ycombinator.com/s.gif)

\> Tokens are an accounting mechanism to help maximize use of scarce resources.

And money is an accounting mechanism to help maximize use of scarce resources.

Tokens cost money.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I have no evidence but I always have this suspicion that frontier AI labs might train some private models using data including opt-out personal users traces, used exclusively by a small group of their executives. Not for anything that will ever be publicly talked about, including the math problems.

Not sure if that even violate their terms of service because such private models were never offered to customers.

![](https://news.ycombinator.com/s.gif)

Look into mechanistic elicitation of state. Basically RAM dumps that can extract the actual content the model was reading. That gets Svengali’d into pre-training/ RL scenarios.

![](https://news.ycombinator.com/s.gif)

I'd guess test and validation datasets are also made from "not for training" data. I have no actual insights though.

![](https://news.ycombinator.com/s.gif)

Are you talking about the data dog traces or user / agent interactions?

![](https://news.ycombinator.com/s.gif)

I'm talking about "I build X using Claude" -> "their coding swarm recreates env using my traces as a blueprint" -> "they're training a model in an RL environment built on my use case"

Technically, they don't use my data for training, only as a derivative for the RL env

![](https://news.ycombinator.com/s.gif)

I wonder if they could change the TOS retroactively and use your old sessions.

![](https://news.ycombinator.com/s.gif)

I wonder if anyone could stop them if they tried

![](https://news.ycombinator.com/s.gif)

How would anyone know if they did?

![](https://news.ycombinator.com/s.gif)

I can’t speak to whether they do or don’t and honestly I don’t care about any debate about whether they do or should or whether there is or not any value in it (there obviously is)

But the quoting of the policies is on the right track to a workable question. Here would be mu framing of the question: According to their own policies, can they or should they be allowed to do so?

I would contend that they can’t as ‘training’ includes not only the data being used in a formal training step, but also used during a step like RL, and even for the construction of benchmarks or tests or any other ways that would in spirit constitute the same material consequence of improving the model with user content.

But it would be debatable, as is worded currently, they can certainly do it and argue that RL or benchmark construction is not training. I celebrare discussions on these framing and denounce any attempts to claim this question either doesn’t matter or that the answer is conclusively no or yes one way or the other, I distrust that any one person knows the answer, not even the CEO.

![](https://news.ycombinator.com/s.gif)

No, we don't do that.

![](https://news.ycombinator.com/s.gif)

Then what’s the mechanistic elicitation of state for?

![](https://news.ycombinator.com/s.gif)

How do you know?

![](https://news.ycombinator.com/s.gif)

They work at Anthropic and describe it as a 'Public benefit corporation doing AI safety research.'

![](https://news.ycombinator.com/s.gif)

Hasn't Anthropic talked about how they have a lot of information firewalls within so that no one person (other than maybe near the top) can have access to how it fully how it works? Vs. something like the Google monorepo.

![](https://news.ycombinator.com/s.gif)

The pronoun "we" indicates they're part of Anthropic... The website linked in their profile specifically says as a "Systems Team Lead".

![](https://news.ycombinator.com/s.gif)

Would you know the non-job-related technical trade secrets of your own employer?

![](https://news.ycombinator.com/s.gif)

I do appreciate you coming down to the piraeus to clarify that

![](https://news.ycombinator.com/s.gif)

Like you infringed copyrights everywhere and pretended everything was OK?

![](https://news.ycombinator.com/s.gif)

Unfortunately they didn't have to pretend, they just got away with it

![](https://news.ycombinator.com/s.gif)

Yeah that's what they think; governments did nothing. But meanwhile a modern Charles Bronson style copyright vigilante is lurking in the streets ...

![](https://news.ycombinator.com/s.gif)

An unsupported assertion by, as far as I'm aware, an anonymous user. It's meaningless.

Facebook's Project Ghostbusters spied on a competitor's (Snapchat) traffic on user devices before it was encrypted. Most Facebook employees would not have known about it, although according to court filings, 41 members of their legal team and numerous senior executives knew about it.

Given the track record of all of these companies as treating the law as something to be broken as needed with the consequences mitigated by small armies of lawyers, "trust" doesn't enter anywhere into the equation, other than that we can trust that they almost certainly *are* breaking the law in various ways, we just don't know exactly which ones.

![](https://news.ycombinator.com/s.gif)

A lot of people wait around until the NYTimes tells them. That's fine, it's valid.

FWIW they just paraphrase it at the time the cache expires. That's it. That's how they use your requests for training. Everything else is derived from the paraphrased request. They do this regardless of your privacy agreements everywhere, even on Bedrock, since the release of Fable.

![](https://news.ycombinator.com/s.gif)

They are rushing to singularity. They literally pirated anything they can find. Why should they care about their own policy?

![](https://news.ycombinator.com/s.gif)

In the age of Facebook "we don't harm teens," Uber "they aren't our workers," Google "don't be evil," I find it extraordinary anyone would believe any Big Tech company about anything.

![](https://news.ycombinator.com/s.gif)

I don’t see what the doubt is about. They downloading books from torrent.

Of course they’re going to copy all the users’ data, and then, with total brazenness, claim that they never do such a thing.

![](https://news.ycombinator.com/s.gif)

Unlike Antrophic customers, the book authors did not entrust them with secrets, the books were open in the first place. That is a pretty big difference, also in legal terms.

![](https://news.ycombinator.com/s.gif)

If there's no data retention clause in your agreement, users aren't entrusting you with secrets, they're sending them to you.

![](https://news.ycombinator.com/s.gif)

Since I am based in the EU, there actually is one by default.

![](https://news.ycombinator.com/s.gif)

You’ve misunderstood. These books were not in the public domain. They were books behind a paywall; they were academic articles behind a paywall. They copied them.

As for the legal distinction? I don’t think any laws actually apply to companies of this size.

![](https://news.ycombinator.com/s.gif)

Their content was no secret.

![](https://news.ycombinator.com/s.gif)

Do you really trust a toggle in an interface?

Just an example: [https://www.tomshardware.com/tech-industry/artificial-intell...](https://www.tomshardware.com/tech-industry/artificial-intelligence/lawsuit-claims-anthropic-ceo-dario-amodei-admitted-to-authorizing-torrented-music-for-use-training-ai-being-sued-for-usd107-million-over-700-works-identified-as-torrented-with-a-further-20-000-allegedly-illegally-used-for-ai-training)

And it's not something ANT specific. How many times big companies have been caught doing shitty stuff?

Moreover, did they provide an exact definition of "training"? Does it cover pretraining or RL? Or both? Is building benchmarks training? Does human verification and feedback for the future development counts as "training"?

![](https://news.ycombinator.com/s.gif)

\> Do you really trust a toggle in an interface?

I ordered a sandwich online the other day and unchecked the box for avocado. The sandwich came with avocado anyway. I'm sure it's not intentional, and technically the company even wastes a little of their stock. Now imagine if the checkbox controls something that's very valuable to the company.

The tech company corollary to "information wants to be free" is "information wants to belong to us".

![](https://news.ycombinator.com/s.gif)

Who cares about training? Users upload absolutely everything there. It must be an incredible treasure trove of secrets, just like most cloud services that "handle encryption for you".

![](https://news.ycombinator.com/s.gif)

I was working on a software design/analysis skill the other day and was jarringly tossed into a labeling questionnaire. I mean I suppose that's a useful way to ensure the skill judges things according to my preference, but my first thought was "am I using my tokens to do free labor?"

![](https://news.ycombinator.com/s.gif)

I propose that if Anthropic (or OpenAI, or any company that could have a conflict of interest with or competes with their customers) doesn't want us to think that they use session transcripts to guide how they improve their quality of service through prioritizing RL / exploring the problem space, they can say so by any of the communication channels they have, perhaps starting with the arbitrarily modifiable privacy policy, a contract within which any right can be later revoked.

![](https://news.ycombinator.com/s.gif)

$200 / mo for the privilege of being a gig worker for Anthropic. Or whatever cloud provider you happen to be using.

Even if they say they dont, I don't see why why of these companies are trustworthy.

![](https://news.ycombinator.com/s.gif)

What's the worst that could happen to them if they do? A "slap on the wrist" of a fine, provided there's enough evidence, it goes to court, and they lose?

Just look at what big companies are doing. They calculate the profit to loss ratio in case of getting caught and they just do it anyways.

![](https://news.ycombinator.com/s.gif)

Obviously they still use your data. Opting out just means they use your data but they feel bad about it.

![](https://news.ycombinator.com/s.gif)

well, do you have proof they don't? if not, I would not rule it out, to say the vary least.

meanwhile, same can be said for all Chinese.

![](https://news.ycombinator.com/s.gif)

Given their track record with respecting other laws around data what do you think?

![](https://news.ycombinator.com/s.gif)

of course they do.

need to encrypt the prompts and use open weights

![](https://news.ycombinator.com/s.gif)

It's well documented thst anthropic broke the law to train models originally and its internal cult believe they must develop superintelligence first. If you believe they're not going to train on traces due to mere human legal trivialities I envy the bubble of naive optimism you live in.

![](https://news.ycombinator.com/s.gif)

I am repeating myself here. But this interacts with other fine print; See, "Retention regardless of arrangement": [https://platform.claude.com/docs/en/manage-claude/api-and-da...](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#retention-regardless-of-arrangement)

```
    > Even with ZDR or HIPAA arrangements in place, Anthropic may retain data where required by law or where it has been flagged by Anthropic’s automated trust and safety systems. As a result, if a chat or session is flagged, Anthropic may retain inputs and outputs for up to 2 years.
```

EVEN WITH ZERO DATA RETENTION and HIPAA ARRANGEMENTS, Anthropic can and will retain data, and I quote, "where it has been flagged by Anthropic’s automated trust and safety systems."

If your API calls as an org are flagged, then that data can be included in the training data. It's in the terms and conditions that your organization agreed to.

They also investigate people using what is nominally a "Zero Data Retention" API. Here is an example of one that should have set off red flags for you and everyone involved. A scientist used Claude to author a grant via a ZDR end point (which they approve mind you), and they then started looking through that org's entire back and forth etc.

```
    > In May 2026, our biological safety classifier blocked a request for Claude’s assistance in authoring a grant application for scientific funding.
```

Note, the scientist didn't actually ask Claude to help with research, but to author a grant.

```
    > The work discussed in the application involved gain-of-function research (that is, research that genetically alters an organism to create a new or enhanced biological property) on the chikungunya virus.
```

Again, they weren't using Claude for that. They were writing a grant. This must have been a scientist working at a national lab somewhere because they had access to the ZDR platform.

You have to keep in mind that they must approve you manually for the holy ZDR status. So if they have ZDR status, then it's an entity they approved by definition.

```
     > Upon investigation, we found that the request would have normally been routed through an LLM platform that served dozens of different life-sciences researchers—many of them virologists with associations with a number of different civilian and military institutions. The countries conducting this research are in regions where Anthropic does not supply service, so the platform tunneled traffic through US infrastructure to evade our regional blocks, and used a zero data retention (ZDR) service to hide content
```

Wait a second. Then why call it ZDR at all?

Why are they making people jump through hoops to get a ZDR policy, and then they're "investigating" their prompts? This was almost certainly tax payer funded research.

Did they use people's tax payer funded research (and privately funded research) for training without permission?

It has been my experience that, while the Anthropic folks are lovely people, everything the company does has an asterisk.

For example, there's a giant one here. It's stated for us the $200 peasants,

```
   > We will use your chats and coding sessions (including  to improve our models) if: 
   > [..]  
   > Your conversations are flagged for safety review (in which case we may use or analyze them to improve our ability to detect and enforce our Usage Policy, including training models for use by our Safeguards team, consistent with Anthropic’s safety mission)
```

[https://privacy.claude.com/en/articles/10023580-is-my-data-u...](https://privacy.claude.com/en/articles/10023580-is-my-data-used-for-model-training)

It is my recollection that they used to state that this was the case with API customers too. But that seems to be gone, and the current API policies are strange.

For example, they say in one place,

```
    > Retained data is never used for model training without your express permission.
```

But six lines later,

```
    > Several retention models sit outside the Legacy ZDR and HIPAA arrangements described on this page. Data accessible through the Compliance API follows its own retention model.
```

What does that mean? Then they go on to say for the ZDR, "What Legacy ZDR does not cover" and that includes,

```
    > Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, and Claude Mythos 5: These models require 30-day data retention and are not available under Legacy ZDR unless expressly authorized by Anthropic. See Model-specific data retention requirements.
```

Wait. What are model specific data retention requirements? It links to here, [https://support.claude.com/en/articles/15425695-covered-mode...](https://support.claude.com/en/articles/15425695-covered-models)

But it's here they link back to those articles?

```
    > Use and review of retained data
    > How retained data is used. Information about how Anthropic uses inputs, outputs, and other information from commercial and consumer plans can be found in our Privacy Center:
    > 
    > Commercial Customers [links to the pages that referred here]
    > Consumers [editor's note, links to the page above]
    > 
    > Automated review by default. Retained data is assessed by automated safety systems designed to flag harmful content.
```

"harmful content"

Whether or not they train on these outputs for frontier models (which functionally means the most interesting training data) isn't explicitly referenced anywhere. At every step, there's a carve out that references something else until you end up at the tail.

I might be wrong here. And I would be happy to do so, but I must default to Shakespeare and say, "The megacorp doth protest too much, methinks."

![](https://news.ycombinator.com/s.gif)

Why on earth would you trust anything they even have written in their policy at this point? Their business is founded on theft and deception of the masses.

![](https://news.ycombinator.com/s.gif)

They had no problem bulk for-profit piracy, which is a criminal offense.

They dont care one whit about some check-box or slider saying "I TOTALLY WONT USE ANY OF YOUR DATA". Its at best a placebo.

![](https://news.ycombinator.com/s.gif)

I've said it before and got downvoted to hell for it: the AI labs, all of them, as well as the inference providers *are not your friend*. There is too much money to be made just acting on all your inputs, ZDR in place or not.

The only AI that you can entrust anything sensitive with is an open weight model, running on your own paid-in-cash bare metal hardware, in your own colo or better on premises, and firewalled to hell and beyond. Anything else you can consider to be fair game for everyone - hackers, AI labs, nation state actors.

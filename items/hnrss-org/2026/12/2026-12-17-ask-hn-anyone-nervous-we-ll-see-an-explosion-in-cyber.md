---
title: 'Ask HN: Anyone nervous we''ll see an explosion in cyber attacks over Christmas?'
link: https://news.ycombinator.com/item?id=50933620
source: hnrss-org
published: 2026-12-17T10:19:50Z
updated: 2026-12-17T10:19:50Z
first_seen: 2026-12-17T14:13:38.432009613Z
authors:
- bibabaloo
summary: 'It feels like the first Christmas with near infinite scalable attacks. With security teams running on a skeleton crews in most western countries, I''m wondering if nation states or regular cybercriminals will use the break to see how much they can get away with. Anyone else nervous for the period? I''m dreading the inevitable page during Christmas lunch but also quietly nervous that the usual "see you in the new year" might be optimistic this time Comments URL: https://news.ycombinator.com/item?id=50933620 Points: 130 # Comments: 162'
content: extracted
html: 2026-12-17-ask-hn-anyone-nervous-we-ll-see-an-explosion-in-cyber.html
---

![](https://news.ycombinator.com/s.gif)

I have been seeing the first agent-driven attacks on my sites this month. The biggest one had IP pools spanning Azure, Alibaba, Oracle, Google Cloud, UCloud, and Hetzner.

Just remember that these agents are pathologically probing, which makes them easy to spot. If you want to push out a low-effort change before going off for vacation, the old fail2ban tricks still work for now. For example, create a juicy looking API route that is present in the js bundle (agent read minified JS to explore API routes) but that no legitimate user would actually call. something like /admin/login, or /api/impersonate. Any IP address that hits that gets added to your firewall for a week. That alone was enough to bleed down pools on persistent attackers. You can also add decoy or canary credentials in common dev endpoints like /.env and block any IP that requests that route or tries to come back with a credential you plant there.

In the new year you need to keep shrinking your attack surface (e.g. server -> VM -> low priv container or serverless) and move things that expose API routes behind authentication. Once requests can be correlated through auth, rotating IPs on every request doesn't work. Email verification is broken at this point, I have seen attackers rotate through 40 temps before finding one that isn't on my block list. Captcha is still obnoxious to agents and stops many of them. The bottom line is that defenders can make attacking very hard and slow. By the end of 2027, public websites will be full of honeypots, decoys, traps.

![](https://news.ycombinator.com/s.gif)

There might be such a thing already, but I wish we had an open source repo where people/companies can contribute their experiences with AI hacks and the exploits they use. I mean if Azure is hackable (as mentioned by speckx), we are all at risk. I'd love a resource that I can go to and look up specific elements of my stack and see what vulns agents are finding.

Anyone know if something like this already exists?

![](https://news.ycombinator.com/s.gif)

I use fail2ban for this too.

I also have a robots.txt file with a comment telling legit people that the list below is a honeypot trap, things like common php endpoints and the bots still access them! They get a 444 and a ban if accessed.

I'm staggered at the numbers caught...

![](https://news.ycombinator.com/s.gif)

Blocking IPs that try to access a honeypot is very effective. I did it for a windows RDP honeypot and it blocked over 5000 IPs in 6 months.

![](https://news.ycombinator.com/s.gif)

Is there a good reason why ISPs don't swap and act on bad IPs? If I told an ISP that IP X was trying to hack me on date/time, then it knows which customer that was and can take action. It could limit number of resources that an account could use for a period of time to build up trust and if it was a residential customer with a compromised computer, the ISP should be able to contact them and tell them that their computer is compromised and they have to do something to get service back.

If ranges of IPs are not dealt with effectively enough, an ISP should simply block the remote ISP: Can't send your emails to virgin media in the UK? Tough luck, your ISP isn't dealing with DDoS and have been blocked. Complain or move to another provider.

I know I am over-simplifying but it seems like it would be a good way to force foreign providers to play nice?

![](https://news.ycombinator.com/s.gif)

\> Is there a good reason why ISPs don't swap and act on bad IPs?

It's called network neutrality and is a foundation of the internet.

![](https://news.ycombinator.com/s.gif)

Net neutrality is about metering all traffic the same regardless of content.

It does not mean an operator cannot act on abuse or criminal activity; I believe they technically have an obligation to do so.

![](https://news.ycombinator.com/s.gif)

No, network neutrality is about forwarding traffic regardless of source and destination.

![](https://news.ycombinator.com/s.gif)

Why would the ISP spend resources to do this? What's in it for them?

(It would be great if they did, I agree)

![](https://news.ycombinator.com/s.gif)

Is the number of IPs blocked really a good metric of effectiveness? If scrapers can use residential proxies to get as many IPs as they want for $free then surely the probers can too.

![](https://news.ycombinator.com/s.gif)

One key aspect is that I had the RDP access log scanned once a minute so any IPs are being blocked fast.

![](https://news.ycombinator.com/s.gif)

Note sure 'raising your head' in the current climate is a good idea. Last thing most people would want is any form of enhanced scrutiny by the bad actors behind the current troubles. And a tasty looking endpoint that defeated their scanner might rate a deeper look.

![](https://news.ycombinator.com/s.gif)

I suppose the argument here is that the target pool is so large at the scale the scrapers are hitting, that a single target getting instantly banned is probably enough to put off most attackers

Sure, you’ll still have some people who might dig deeper - but I imagine they’re preoccupied by the low hanging fruit

![](https://news.ycombinator.com/s.gif)

Well public website designers thus far assume people want to spend their time looking at their websites. Huge amount of infra and culture has built up over decades that compound that absolute delusion.

Look at the amount of ever growing shit on a large corp website. Who reads it? If I am looking for a job why the heck are you serving 10 jobs a page? If I am looking for a movie why do I have to keep clicking the stupid carousal with 5 vague pics that dont tell me anything. We should now be able to talk to the site since natural language understanding is solved. Netflix Show me movies where AI takes a shit on self important self deluding engineering teams and the sky doesnt fall. I dont need to click 16 times to find it.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Anthropic spends that every weak just on their internal claude code use.

![](https://news.ycombinator.com/s.gif)

So roughly 1 F-35 worth of support for something that is allegedly "foundational" to the economy and every public service? That doesn't really sound like they're all that committed.

There have literally been football players in the Premier league with a higher transfer fee than 100 million quid.

![](https://news.ycombinator.com/s.gif)

The UK government doesn’t have a bottomless pool of money.

This commitment means something else has to be cut.

![](https://news.ycombinator.com/s.gif)

cut a jet

![](https://news.ycombinator.com/s.gif)

Well obviously. But if a regular person said something was absolutely critical and the basis of their future career and then refused to pay more than 1 GBP for it, would you take them seriously?

![](https://news.ycombinator.com/s.gif)

Depends what 1 GBP represents as a percentage of their total spendable fund, weighed against their many other priorities that they cannot let slip.

![](https://news.ycombinator.com/s.gif)

The spending is probably sized just enough to be not a total joke and not big enough to cause a backlash / invite scrutiny. 100m GBP is a nice enough number for marketing too.

![](https://news.ycombinator.com/s.gif)

The problem is *real*

![](https://news.ycombinator.com/s.gif)

If we wanted to take regulation seriously we would be pausing AI research and working toward getting international agreements to pause AI. What Dario and Sam want is regulatory capture, to oversee themselves, and the ability to be the only ones with their fingers in the pie.

![](https://news.ycombinator.com/s.gif)

\>pausing AI research and working toward getting international agreements to pause AI.

Note that many people are advocating for exactly this.

![](https://news.ycombinator.com/s.gif)

What I wish these people understood is that, even if they succeeded at creating a Smaug-like pile of gold in the form of a government monopoly, some actual gangster would come along and just take it anyway. These nerds really underestimate the naaty real world out there if they think people will protect them from nasties after they give them zero reason to do so. The part they can do which nobody else can, goes away once its just another protectionism racket.

![](https://news.ycombinator.com/s.gif)

\> What I wish these people understood is that, even if they succeeded at creating a Smaug-like pile of gold in the form of a government monopoly, some actual gangster would come along and just take it anyway.

Honestly robbing the extremely unpopular AI labs would be great Al Capone style PR for a criminal enterprise. You could be the new Luigi Mangione. The next American Robin Hood. A good guy on the wrong side of the law doing what is right for the American people.

I think the lower, the crueler, the more ruthless you get when dealing with the AI labs, the more popular you'll be with Americans.

![](https://news.ycombinator.com/s.gif)

Unfortunately, this is where Musk comes into the frame, with his "robot army" being churned out a scale of a billion a year.

Don't get me wrong, he's a hype-monger more than anything else, I don't expect his tech to work as he says, it's just that if he were to succeed with this tech then he gets to be the gangster.

(Worse, his was the bot which called itself "MechaHitler").

![](https://news.ycombinator.com/s.gif)

I think they understand very well that rich people protect other rich people.

![](https://news.ycombinator.com/s.gif)

If we wanted to take it seriously, than somebody would have been jailed already for the Hugging Face hack.

… like always, there will eventually be some arrests later down the road - unfortunately it’s usually the whistleblowers|journalists who brake the story

![](https://news.ycombinator.com/s.gif)

Yes, unfortunately you and I (and PauseAI and all the other "we should slow this down" groups) are not licensed to prosecute in the public interest, in particular in this case when the victims (IIRC) don't being a case.

I'm not even sure who does. If it's the US federal level, I think we can all agree regardless of what we think about these companies, that Trump is definitely corrupt and trying to make buck of it all and doesn't have any concern about the risk.

![](https://news.ycombinator.com/s.gif)

Lovely idea, and many people advocate for it. But it is fundamentally flawed?

How exactly is anyone going to get an international agreement to work such that it is *ACTUALLY* respected by players like the Chinese Communist Party? Just for example, whilst the person occupying the US President's chair flatters himself thinking he's leading the world because the seating chart at the G20 he hosts at his hotel has him sitting next to CCP President Xi, Xi's workers are literally simultaneously hacking 80 US government sites \[0\]. And of course there is the now extremely public diversion of $Billions of the most advanced AI chips in the world, many straight to the PLA.

Without deluding yourself or attempting to delude us, please explain how any agreement which constrains the US and EU frontier AI labs, would put an actual constraint on Chinese military labs (and Russian, even though they're really not players here)? Because unless we can *ACTUALLY CONSTRAIN* the others, it amounts to unilateral nuclear disarmament.

\[0\] [https://www.yahoo.com/news/us/articles/chinese-speaking-hack...](https://www.yahoo.com/news/us/articles/chinese-speaking-hackers-used-ai-223231066.html)

![](https://news.ycombinator.com/s.gif)

It turns out most things were just security through obscurity anyway.

![](https://news.ycombinator.com/s.gif)

Fix your network bugs before you demand new legislation. This shit is so damn backwards, the bastards are always winning.

![](https://news.ycombinator.com/s.gif)

And still no contrition from Mr Sam or Mr Dario. They're just laughing all the way to the bank and we're left to pick up the pieces.

![](https://news.ycombinator.com/s.gif)

We need a political movement to ruthlessly and cruelly punish enemies of the state like Dario Amodei.

![](https://news.ycombinator.com/s.gif)

Have you seen Dario's face? Even when he's smiling, he also looks like he's just about to start, or just stopped, crying.

More seriously though, they've all been warning about the dangers since before they were famous. This forum has, countless times, mocked them for their efforts to keep people abreast of their warnings. They've kept on saying "you have to decide what the rules are" and people have dismissed (and still do dismiss) this as a "PR stunt".

As much as I don't think their strategy of "roll it out so people can see why they're worried" has much hope of working (and Altman in particular is looking like a 10-year-earlier version of Zuckerberg and not in a good way), keeping things purely academic sure didn't make people take their concerns seriously.

![](https://news.ycombinator.com/s.gif)

"Many concerns about AI have been raised this year, including warnings it could break the encryption that protects data online, fuel a new wave of damaging cyber-attacks or even end humanity itself.

AI is expected to be a fundamental part of Burnham's 10-year plan for Britain."

Hilarious juxtaposition there by the BBC

![](https://news.ycombinator.com/s.gif)

\> I know there are plenty of bad actors out there, but I'm also wary of how much Dario and Sam want to be regulated monopolies. So I can't tell the genuine panic from a show of panic.

Although they may well want it, and although it's always a good idea to keep an eye on nonsense, they're pretty reliably saying ~"obviously everyone smaller than us should not be regulated", and everyone even close to the size of them would have no difficulty following whatever regulations they could come up with if they were to peruse regulatory capture.

That's just as true if they were to peruse regulatory capture deliberately or accidentally, and yes accidentally is possible because a well-meant-poorly-phrased law today is an exploit for their replacement as CEO tomorrow.

Saying "we may be more dangerous than nuclear weapons" is a way to get force-nationalised, not a way to get profitable. And all the polyamory and drug use is basically incompatible with nationalising the labs, which is an amusing win for 1960s free hippies getting a foothold in California.

Plus all the hiring from outside the USA, which is a chef's kiss of a middle finger when it comes to this administration in particular. Really hard to do a regulatory capture scenario if you're put under the DoD, 2/5ths of your staff fail their security checks, another 2/5ths have their Green Cards expire without replacement and found new startups outside your jurisdiction to hire the first 2/5ths.

![](https://news.ycombinator.com/s.gif)

Some of the bad actors are government intelligence services that stockpile exploitable vulnerabilities.

They don't tell the software vendors, the network operators, or the network equipment makers because they want to exploit those vulnerabilities themselves.

I wonder if that cowboy practice will stop now. The stakes are too high these days to pretend that the vulnerabilities can't be found and exploited by others.

It simply does too much economic damage to withhold your zero day in the secret hope it won't be anyone else's zero day.

![](https://news.ycombinator.com/s.gif)

It's all a show.

Here's what Andy Burnham said about how he discovered the "AI risks" (it's real, not a parody): "That is how he put it to me, and I was, like, wow! I have just been watching Strictly \[Come Dancing\] on television and I get a phone call like that. It was like, I went back to my Saturday night pondering what that meant."

He is a complete idiot, understands nothing about tech and even less about AI and cybersecurity, and he just repeating nonsense he got told.

(Strictly Come Dancing is some brainrot reality TV show btw)

Cyberattacks is just the trend of the moment, there are no more or less than usual, they are just more publicized right now because the media focuses on them, that's it.

![](https://news.ycombinator.com/s.gif)

I haven't watched Strictly in a while, but last time I did, I'd have placed it significantly above "brainrot reality TV show"s like Eastenders, Coronation Street, Emmerdale etc. Its the British version of Dancing with the Stars

![](https://news.ycombinator.com/s.gif)

\> I'd have placed it significantly above "brainrot reality TV show"s like Eastenders, Coronation Street, Emmerdale etc.

Given none of those are reality TV, I'd say that Strictly Come Dancing has already rotted your brain.

![](https://news.ycombinator.com/s.gif)

And given that Strictly isn't a reality TV show either, I'd say you should probably wind your neck in

![](https://news.ycombinator.com/s.gif)

He's obviously talking about the brainrot bit and not the reality TV bit :)

![](https://news.ycombinator.com/s.gif)

\*she's

![](https://news.ycombinator.com/s.gif)

Hadn't seen that interesting detail about Burnham!

![](https://news.ycombinator.com/s.gif)

\> It's all a show … there are no more or less than usual

I can’t begin to describe how ridiculous this sounds to someone currently involved in incident response

![](https://news.ycombinator.com/s.gif)

Too many people burying their heads in the sand about this.

![](https://news.ycombinator.com/s.gif)

Well you better begin to describe it, because I haven't seen any such claim backed by actual evidence.

5 people so far are answering that I'm putting my head in the sand, literally none are providing any evidence.

![](https://news.ycombinator.com/s.gif)

Exploits are found when people on holidays, you can see this in trends of cve reports and disclosure information timelines.

AI probably now allows for easier finding.

![](https://news.ycombinator.com/s.gif)

there are no more or less than usual? Wow, if you think this is all just media hype then I really do hope you're not the one who is responsible for the security of any publicly accessible system.

Near weekly multiple critical vulnerabilities in software which has widespread use & which is largely underpins the internet/digital economy.

Keep that head firmly planted in the sand!

![](https://news.ycombinator.com/s.gif)

And how many of those are actually exploitable? Easy to find an unexploitable vulnerability in a 20 years old piece of software that is invoked once every full moon. Much harder to find something that's actually a 0-day that you can exploit on running machines.

![](https://news.ycombinator.com/s.gif)

Uh... You should talk to some cyber security professionals. Like real people. Ask them how things are going right now.

![](https://news.ycombinator.com/s.gif)

Are they getting good pay bumps and bonuses?

![](https://news.ycombinator.com/s.gif)

They should ... it only seems to be getting worse.

![](https://news.ycombinator.com/s.gif)

It is already happening. Here in my small country of Sweden, *publicly reported* intrusions with thefts of user data have *averaged 16 per day* this month so far. The old normal was that *one* was reason for a news headline.

![](https://news.ycombinator.com/s.gif)

I was just reading [https://x.com/Killa_RunaX/status/2133087228637397410](https://x.com/Killa_RunaX/status/2133087228637397410) and it's depressing.

The last bit:

You cannot contain a three hour autonomous intrusion using default cloud settings that take ninety minutes to expire tokens and ten hours to provision visibility.

![](https://news.ycombinator.com/s.gif)

Wow, right, that's depressing. One (me) would have assumed that Entra has been tested every which way, especially with agentic hackers going all out to attack the major platforms.

![](https://news.ycombinator.com/s.gif)

For the next three weeks, my university will block external access to almost all services - except for the main web and mail servers. Almost everything else will only be accessible via VPN.

While this is rather annoying, it seems like a sensible approach in these times.

![](https://news.ycombinator.com/s.gif)

My university is apparently also afraid and doing the same as they have decided to require a VPN connection for most applications they are running temporarily during that time \[1\].

Wondering if there is some collaboration on this between German universities.

\[1\] [https://www.hrz.tu-darmstadt.de/hrz_aktuelles/news_details_2...](https://www.hrz.tu-darmstadt.de/hrz_aktuelles/news_details_209792.de.jsp) (German)

![](https://news.ycombinator.com/s.gif)

Seems sensible. Every university in Germany I have been to already had a lot of applications behind a vpn, so it makes sense to put everything behind them just in case.

![](https://news.ycombinator.com/s.gif)

Wow, same here for a different German uni, Crazy.

![](https://news.ycombinator.com/s.gif)

My German university of applied sciences has not announced anything (yet), but it's always been quite behind on tech infrastructure, so no surprise there.

![](https://news.ycombinator.com/s.gif)

Mine already required VPNs but with the influx of cybersecurity incidents in Australia recently they've gone full pull-the-plug and everything is being turned off.

![](https://news.ycombinator.com/s.gif)

See: The Power of Nightmares [https://en.wikipedia.org/wiki/The_Power_of_Nightmares](https://en.wikipedia.org/wiki/The_Power_of_Nightmares)

About an attempt to unite and inspire people through fear.

"In an age when all the grand ideas have lost credibility, fear ... is all the politicians have left to maintain their power."

![](https://news.ycombinator.com/s.gif)

...and violence

![](https://news.ycombinator.com/s.gif)

A lot. The Norwegian Data Protection Authority gets approx 70 reports/month, but had 700 reports in November, where approx 500 were reports of cyber attacks. Personally I've had 10ish reports from shops and services I use saying that they have experienced an attack/data leak just in the past couple of weeks...

![](https://news.ycombinator.com/s.gif)

I wonder how much more segregated internet will become. When I worked for a huge norwegian ticketing company, we often got hit with ddos or malicious scams from abroad. It was quite easy to just block everything outside Norway to weather the storm, while still providing the service for 99 % of the customers. Of course it sucked for those abroad, or tourists wanting to visit and book stuff etc., so we didn't want it permanently like that.

But if I still worked there, wonder if I've would've argued to just have the block turned on over Christmas, to at least avoid most of the drive-by (non-targeted) attacks, probes, ddoses etc. A motivated actor would of course still find a way.

![](https://news.ycombinator.com/s.gif)

Same - last months I received pretty much every week at least 1 mail from a service that they had a breach :/

![](https://news.ycombinator.com/s.gif)

It doesn't make sense. While attacking during reduced crews make sense, everybody is hardening, and hardening even further afterwards. Independent actors have only one move to for optimizing success, lightning attacks first on unhandled security issues, and exploit while the team tries to respond, or miss opportunity. Any other scenario implies large actor (government), or any with secured access to AI which are not traditional actors for large attacks, they have best interests in laying low and keeping the surprise factor for future critical targets.

![](https://news.ycombinator.com/s.gif)

Buy canned food for you and your family, friends and neighbours (most people will be unprepared).

Some cash in a safe somewhere.

Feature stop; use the occasion to refactor / reduce.

There might be features in earned clarity as a side effect.

Have at least one local GLM on your side.

Godspeed folks, into next year will probably be a tough period for all of us globally.

At the horizon will be substantially better systems, everywhere (*probably*).

![](https://news.ycombinator.com/s.gif)

I think we're already seeing a huge explosion in Cyber attacks. Not a day goes by recently when I'm not receiving multiple breach notifications each day.

It's certainly getting tedious.

![](https://news.ycombinator.com/s.gif)

Out of curiosity, do you have a specific source for notifications that you subscribe to or follow?

![](https://news.ycombinator.com/s.gif)

I have a free subscription to one of the credit reference agencies that was provided by one of my financial institutions that had a breach, but other than that it's generally notifications directly from the organisations that have been breached since it's a legal obligation for them to notify their customers here in the UK.

![](https://news.ycombinator.com/s.gif)

I'm staying on edge until all of our systems are taken off the Internet, except for those that absolutely have to be on the Internet. Public sites have to have multiple layers of defense in depth (hardened OS, WAF, EDR) and prioritized patching.

![](https://news.ycombinator.com/s.gif)

I'm not just nervous, I'm confident it will happen. Historically, this is one of the most prolific periods of cybersecurity threats. There are good tools out there to self-pentest before the holidays, and if you haven't done it yet, you really should.

![](https://news.ycombinator.com/s.gif)

Could you name some of these good tools please?

![](https://news.ycombinator.com/s.gif)

I own ZeroQuarry (disclaimer) which is one, but there are also a lot of open source pentesting tools like strix, pentagi, and pentestagent

![](https://news.ycombinator.com/s.gif)

Thanks!

![](https://news.ycombinator.com/s.gif)

No, because that's nothing new. We've seen an increase in cyberattacks during the holiday season for over a decade now.

![](https://news.ycombinator.com/s.gif)

This is the truth! Zerodays, attacks, botnets, etc. is nothing new. It is the publicity and the laxness of governments when it comes to fining the AI companies that is new, which makes it seem doom and gloom. From where I am sitting, it is business as usual. Same old attacks and threats, and that's about it.

I would love for OpenAI and Anthropic to be slapped with a billion dollar fine, I am certain that it would quickly motivate them to stop helping all the world criminals.

![](https://news.ycombinator.com/s.gif)

You’d have to crack down on bot farms somehow. Racks of GPUs running open models to automate attacks and probes. They have to be running out of somewhere. Hardware could be seized. People could be charged and tried.

![](https://news.ycombinator.com/s.gif)

I've seen agents doing really fast and smart work in some reverse-engineering / emulation projects, including finding system exploits to run arbitrary code, with very little prompting.

Given that, I can imagine anyone working in the security field has their hands more than full.

Even if the attackers have to use less capable models that run locally, I imagine they're still very helpful.

I did have to be careful with how I prompted Gemini Neon to do some of the reverse engineering stuff or it would trip into false positives (thinking I was doing cyber-security or hacking work). So I assume that using the most powerful models for actual cyber-security exploitation is non-trivial. OTOH maybe I overestimate the effectiveness of those guardrails.

![](https://news.ycombinator.com/s.gif)

My institution is shutting down everything for the next two weeks, from the multi-million dollar HPC down to the lowly instrument PCs in the labs. A lot of hardware is going to be sitting very idle.

Personally I'm not very concerned.

![](https://news.ycombinator.com/s.gif)

While we're here, a question that's been nagging me:

Why do you think AI seems to favor attackers this much instead of defenders?

If I was defending a system, I would be running AI to analyze and reinforce as much as possible, from bumping up software versions, to adding further defensive infra.

Is it a matter of motivation (ie, attackers are motivated, defenders have not yet grasped the dangers) or of a real asymmetry in technical capabilities?

![](https://news.ycombinator.com/s.gif)

Because as a defender trying to keep my infrastructure secure, I constantly get refusals, downgraded to worse models, and risk getting my whole organization suspended.

It's a losing battle when I have to seriously ask myself every time I run a security-related task if I want to risk my organization losing access to frontier labs models and most likely getting fired in the process.

![](https://news.ycombinator.com/s.gif)

Anthropic has rolled out the Cyber Verification Program, it isn't hard to get enrolled in it.

![](https://news.ycombinator.com/s.gif)

It's the classic asymmetry problem: "We have to be right every time. They only have to be right once"

![](https://news.ycombinator.com/s.gif)

It may be that attackers are more gung-ho. Defenders need proper systems design, testing and validation that nefarious actors do not.

I suppose it's easy to say let's go steal some bitcoin/data and have it ok'd by a SAOCG higher up, but asking your IT department to deploy an AI service that monitors all connections into and out from your company and it's proprietary data may be a harder sell.

![](https://news.ycombinator.com/s.gif)

I think there's still fact there are few attackers and many targets and while many companies reinforce using ai still more are probably ignoring the current situation.

Maybe also defending is intrinsically more difficult than attacking?

I'm not a cyber security person btw.

![](https://news.ycombinator.com/s.gif)

The frontier labs also intentionally sabotage their models when they find any kind of vulnerability.

I've had Codex shut down and refuse to continue because it discovered a vulnerability that it wrote itself.

How are you supposed to defend anything when your tools intentionally refuse to help you? And even worse they'll intentionally sabotage you!

![](https://news.ycombinator.com/s.gif)

\> Why do you think AI seems to favor attackers this much instead of defenders?

It depends on the metrics you want to use but there have been a lot more vulnerabilities exploited per month this year compared to previous years

![](https://news.ycombinator.com/s.gif)

Attack is cheap and only has to succeed once

Defense is expensive and has to succeed every time

To say nothing of the house of cards that is modern software and all of the profit-motivated shortcuts companies take with their infrastructure and security

![](https://news.ycombinator.com/s.gif)

Building on what the other replies to you are saying, attackers can move as fast as they want. Defenders have to move at the speed of change control boards, vulnerability management expedite playbooks, Bill being on vacation, testing and validation of patches, etc.

![](https://news.ycombinator.com/s.gif)

Not nervous but unlike other years we have at least one person from every application/project working in order to patch quickly.

![](https://news.ycombinator.com/s.gif)

I'd say it's already happening? The company I work for just got hacked and is in an active security incident.

![](https://news.ycombinator.com/s.gif)

I'm starting to see automated attacks on my small websites. Funnily enough, the emails were all like pentest@example.com and they seemed interested in pwning me without doing damage.

![](https://news.ycombinator.com/s.gif)

Pearl Harbor happened on a Sunday morning. Many sailors were likely sitting down for 8 am worship services. Sounds like New Zealand current events could be a 9/11 "first tower" moment.

Update for those not tracking, New Zealand has issued some fairly aggressive guidance to the population

"Food, toilet paper and cash: New Zealanders advised to stockpile essentials amid wave of cyber-attacks" [https://www.theguardian.com/world/2026/dec/16/new-zealanders](https://www.theguardian.com/world/2026/dec/16/new-zealanders)...

![](https://news.ycombinator.com/s.gif)

What are the current New Zealand events? I tried googling for New Zealand news and all I'm getting is news related to cricket

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I think they've mixed up New Zealand and Australia.

![](https://news.ycombinator.com/s.gif)

It's already tomorrow in New Zealand, duh. If they're fine we'll also be fine, simply check regularly.

![](https://news.ycombinator.com/s.gif)

brb gonna get rich betting on New Zealand cricket

![](https://news.ycombinator.com/s.gif)

I've already placed some small bets that there will be a major issue requiring attention on the 24th, 25th, 26th, 31st or 1st.

![](https://news.ycombinator.com/s.gif)

I run servers for multiple small/medium sized orgs and Christmas over past 4-5 years (at least) has always seen a spike of automated and occasionally targetted attacks. Expect it to be no different this year, except the attackers have much bigger guns now.

![](https://news.ycombinator.com/s.gif)

It it's a nightmare. I don't know if I can stand another round of attacks, its been like two weeks fixing those hacks.

![](https://news.ycombinator.com/s.gif)

\>I don't know if I can stand another round of attacks

\>it's been like two weeks fixing those hacks

Solid rhyme, could be part of a new Christmas story :)

![](https://news.ycombinator.com/s.gif)

\> I don't know if I can stand another round of attacks, its been like two weeks fixing those hacks.

Just get Claude to do it, silly.

![](https://news.ycombinator.com/s.gif)

Yeah but Claude can't attend those meetings with the customers and take the legal responsability.

![](https://news.ycombinator.com/s.gif)

"Claude, please attend X meetings and assume legal responsibility, make no mistakes"

And then you get to sleep in :)

![](https://news.ycombinator.com/s.gif)

I’m not sure.

It seems plausible that discoveries are happening so fast and repeat discovery has happened for some vulnerabilities. The result is that exploits are constantly dropping and I’m not sure it makes sense attackers to try and sit on them.

If that’s true, the holidays are no more dangerous than any other time.

![](https://news.ycombinator.com/s.gif)

Normally I don't mind a Christmas/New Year's on call shift but am apprehensive about this one. On the plus side we've had lots of "fire drills" in the form of minor incidents/attempted hacks, so have built up a muscle around response. And everyone seems to be on high alert so shouldn't feel totally alone. Still though, not looking forward to it.

![](https://news.ycombinator.com/s.gif)

Thankfully convinced the business to shut down non-critical, public facing infrastructure over the break. It’s just too hard to respond when there’s minimal staff available.

We’re hosting static content at the edge and 302ing anything we can’t serve.

Plus, everyone needs the break.

![](https://news.ycombinator.com/s.gif)

Not really no but that's because I'm not providing high availability commercial services.

I had hacks before and it's mostly been about stopping the problematic service, seeing what are the required step to update properly and moving on. I expect it'll be the same.

My rolling backups are working so... at worst I disconnect the problematic parts and will restore when I have time.

Edit: makes me wonder if I should, as a kind of provocative joke, put my content offline until January with a warning that we all need to rest and consider our priorities.

![](https://news.ycombinator.com/s.gif)

That's lovely, but I'm more concerned about whether banks, companies providing basic utilities (water, energy), or food production infrastructure could be targeted.

In the UK it was made public last month that there has been a secret nationwide government operation to disconnect all supermarket refrigerators from the internet (many supermarkets remotely control temperature levels) in light of recent cyber attacks.

![](https://news.ycombinator.com/s.gif)

I'm living and Belgium and fridges have actually been hacked. You know how I know? International news. If I hadn't read that online I would actually had no idea.

I definitely suggest everybody anyway should have some basic survival supplies depending on where you live, but still without any reason to panic. The infrastructure is very different from Meta, Microsoft, Uber or the latest trendy startup. They have been running for decade, are heavily regulated and scrutinized, have a lot of (very expensive) fail overs. They are NOT perfect, far from it, and yes problems WILL happen, but they will be inconvenience, not cascading catastrophe.

On banks specifically I already wrote [https://news.ycombinator.com/item?id=50887250](https://news.ycombinator.com/item?id=50887250) few days ago but like I told a neighbor this morning (who suddenly started to worry about PQC), I don't even care if my bank gets hacked. If they do, and were to lose ALL my money, they are insured, and yet it might be a mess for a while, but their insurance and the government will step in. Maybe I'll get a new bank card from another bank in few days, annoying but like I said, nothing actually serious. FWIW I also have money with another bank, again it's about having alternatives ready before it is needed.

![](https://news.ycombinator.com/s.gif)

Not until I see this topic, now I am.

![](https://news.ycombinator.com/s.gif)

Already happening in my place :(

Some really clever stuff...

![](https://news.ycombinator.com/s.gif)

I'm not.

My company decided to revoke my administrator access on my work laptop, and on all systems my applications are deployed. I can't even check what I have installed on those VMs.

That means I also have zero responsibility in case of a cyberattack. This Christmas season will be more peaceful for me than the previous one. I'm looking forward to turning off my work phone and enjoying the holidays.

![](https://news.ycombinator.com/s.gif)

Same. I leave my job tomorrow.

![](https://news.ycombinator.com/s.gif)

At least it's a silver lining for the unemployed over the Christmas holidays.

![](https://news.ycombinator.com/s.gif)

We could solve this all almost overnight with one simple law: Make software vendors liable for the harm their product causes.

Few here want to consider it, but this entire mess is the direct result of 40 years worth of companies selling faulty code because features are more important than safety and stability. Even when their own devs were shouting that code wasn't ready to ship, the market had to be appeased.

The next time Windows kills someone, or shuts down a vital service, whoever screamed "ship it!" at the poor bastard that warned them not to should get hauled in front of a criminal court judge and made to face actual grown up consequences the same way someone who knowingly sold a dangerous automobile would.

![](https://news.ycombinator.com/s.gif)

Luckily at Christmas people have too much food around, usually. Just make sure you also have enough water and some cash.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

On the one hand, there's been record numbers of attacks in just the past few months. On the other hand, there's never been more incentive to juke stock valuations and doomporn is a great way to do that, "only a really strong 'good' AI can beat the evil ones that are right around the corner!"

I'm just tired, boss.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I was just thinking to myself before I stumbled upon this post:

The industry is finally paying deserved attention to maintenance and security right?

![](https://news.ycombinator.com/s.gif)

Sorry boss, my pager was hacked!

![](https://news.ycombinator.com/s.gif)

The Pope told me to not open my laptop between Christmas and New Year's. Just followin' orders!

![](https://news.ycombinator.com/s.gif)

forgot to update the PHP on the pager, tehee

![](https://news.ycombinator.com/s.gif)

\> to see how much they can get away with.

oh no, i hope they dont steal my fortnite bucks :P

![](https://news.ycombinator.com/s.gif)

yes, sure. Any important system that can't be closely surveilled 24/7 should probably be disconnected from the internet for the next few weeks.

![](https://news.ycombinator.com/s.gif)

Not nervous because I can't really do anything about it. I'm sad tho.

![](https://news.ycombinator.com/s.gif)

This should be an impetus for moving our lives back offline as much as possible, but it won't happen.

![](https://news.ycombinator.com/s.gif)

I was not until now

![](https://news.ycombinator.com/s.gif)

Yes, the timing will work against us.

![](https://news.ycombinator.com/s.gif)

Not just nervous. I'm sweating bullets.

![](https://news.ycombinator.com/s.gif)

you should try drinking more

![](https://news.ycombinator.com/s.gif)

Like every other Christmas for the past half decade?

![](https://news.ycombinator.com/s.gif)

A little bit, I'll admit!

![](https://news.ycombinator.com/s.gif)

Yes. Just prepare for it.

![](https://news.ycombinator.com/s.gif)

I've been hardening my systems with the help of ai.

For my personal server I now run it like some secure corporate environments I've worked in. I now only have a few ports open (22, 25, 80, 443) and anything else, for example sending/getting email requires the vpn. I have WireGuard on the server and on my devices it's set to on-demand. So when I'm at home I'm not on the vpn because I'm in the same network as the server but as soon as I go outside my phone automatically turns on the vpn so that I still have access to email, calendar, etc.

For work, the servers were pretty locked down already but I've added fail2ban and had an ai analyze our application log files to come up with some strategies to ban ips that are probing our applications. It also does the standard fail2ban bans and has enabled recidive.

I'm also updating libraries based on vulnerabilities. That's slower though and requires more work and thought since not everything is compatible. For example we have a rails app on an old version of ruby/rails and it's just impossible to update versions without tons of rewriting.

![](https://news.ycombinator.com/s.gif)

I've been unemployable for few years now so feeling chill. Just having been ghosted, or my entire career and experience negated, or being interrogated like an intern without education. Good luck kiddos! My stuff and money are safe.

![](https://news.ycombinator.com/s.gif)

Nope

![](https://news.ycombinator.com/s.gif)

No.

If your biggest worry is cyber attacks your life is extremely comfortable.

Worry about things like war and people not being able to afford heating over the winter. Not your email address and SSN getting leaked for the 37th time.

Let's face reality, most companies don't start taking security seriously until they've been attacked. An increase in attacks might be not great in the short term but will only improve the security of the average service you use in the long term.

The fact we're trying to fear monger people into Y2K 2.0 is only very concerning in the sense that Y2K happened right before the dotcom bubble popped.

![](https://news.ycombinator.com/s.gif)

Is that a common thing that there are more attacks over the year end?

![](https://news.ycombinator.com/s.gif)

I once worked for a platform where attackers always tried things at our night time. It takes much more time to get discovered. End of year lots of people are off and thus it is an even greater opportunity

![](https://news.ycombinator.com/s.gif)

At nighttime or different timezone? It's known these days that there are a few countries with 9-5, workdays staffed gov hacking orgs.

![](https://news.ycombinator.com/s.gif)

Before AI you needed a team and people and they were surprisingly normal 'working' people with holidays.

These people were a handful, 'slow' and had to make sure targets are reasonable.

Now you just throw hardware at it and keep your LLMs running, when they find something they are a lot faster to exploit it on a wider scale.

So i would say it could be but it could also just be the overall increase of issues.

I just thought yesterday of turning of port forwarding for my systems

![](https://news.ycombinator.com/s.gif)

Uncertainty is what typically makes people nervous.

There is no uncertainty here. So no. I'm not nervous. I'm ready.

![](https://news.ycombinator.com/s.gif)

The US alone will be at heightened risk until January. Due to political factors. Pretty wild shenanigans could easily happen during that span, with so-called cyber incidents, breaches, outages, etc on the tame end of the spectrum.

hoping for best...

![](https://news.ycombinator.com/s.gif)

not nervous about it. I'm expecting it.

![](https://news.ycombinator.com/s.gif)

Not at all nervous, it is just an advertising and public relations campaign for « AI » companies.

![](https://news.ycombinator.com/s.gif)

it's just fear mongering and paid propaganda. nothing is going to happen

![](https://news.ycombinator.com/s.gif)

what about all the things that already happened this year?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Wow, what a gem. Blood boiling stuff xD

![](https://news.ycombinator.com/s.gif)

There's been an utter explosion of attacks in the last few months, which has intensified in the last couple of weeks. Are you living under a rock, or willfully ignorant?

![](https://news.ycombinator.com/s.gif)

Yeah if you have been living under a stone, in a cave or in the most remote places, that may be the impression. But the world is dependent on digital services, where bad guys constantly try to sneak, steal or destroy.

And they know nobody's watching on weekends, holidays or times like X-mas.

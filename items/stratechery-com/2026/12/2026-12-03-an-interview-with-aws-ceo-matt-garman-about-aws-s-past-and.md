---
title: An Interview With AWS CEO Matt Garman About AWS’s Past and Future
link: https://stratechery.com/2026/an-interview-with-aws-ceo-matt-garman-about-awss-past-and-future/
source: stratechery-com
published: 2026-12-03T11:00:00Z
updated: 2026-12-03T11:00:00Z
first_seen: 2026-12-06T15:52:17.378931922Z
authors:
- Ben Thompson
labels:
- daily update
- interviews
summary: An interview with AWS CEO Matt Garman about building AWS, and building AWS for AI.
content: extracted
html: 2026-12-03-an-interview-with-aws-ceo-matt-garman-about-aws-s-past-and.html
remote_preview:
  url: https://s0.wp.com/_si/?t=eyJpbWciOiJodHRwczpcL1wvaTAud3AuY29tXC9zdHJhdGVjaGVyeS5jb21cL3dwLWNvbnRlbnRcL3VwbG9hZHNcLzIwMThcLzAzXC9jcm9wcGVkLWFuZHJvaWQtY2hyb21lLTUxMng1MTItMS5wbmc_Zml0PTUxMiUyQzUxMiZzc2w9MSIsInR4dCI6IlN0cmF0ZWNoZXJ5IGJ5IEJlbiBUaG9tcHNvbiIsInRlbXBsYXRlIjoiZWRnZSIsImZvbnQiOiIiLCJibG9nX2lkIjoxODgwNDM0MTV9.5VWck4PcKPWCTPe_HVznn3n3xsgn-G0b3d2OeiNNC7cMQ
---

**Listen to this post:**

Good morning,

This week’s Stratechery Interview is with AWS CEO [Matt Garman](https://x.com/mattsgarman). On Tuesday, Garman gave the [keynote](https://www.youtube.com/watch?v=Q4zmoZfJdEs) at [AWS re:Invent 2026](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates), AWS’s annual conference in Las Vegas; I wrote about Garman’s keynote [yesterday](https://stratechery.com/2026/aws-reinvent-structural-security-containing-agents/). However, last week, before Thanksgiving, I both had a briefing about most of AWS’s major announcements and recorded this interview. The one thing I did not know about was the unexpected announcement of Ergo, AWS’s new open weights model, so the only relevant questions were immediately out of date.

I did interview Garman previously, in [April of this year](https://stratechery.com/2026/an-interview-with-openai-ceo-sam-altman-and-aws-ceo-matt-garman-about-bedrock-managed-agents/), alongside OpenAI CEO Sam Altman on the occasion of OpenAI launching on AWS; that, however, meant that I didn’t have the opportunity to talk to Garman about his background and broader AWS topics beyond AI. That’s exactly what I was excited to get into in this interview.

To that end, we talk about Garman’s background, including being the first product manager for AWS, how AWS has grown beyond anything he imagines, and how the service has built trust with its customers. We talk about Nitro and AWS’s chip program, including Graviton and Trainium, and why Garman is confident about AWS’s position in the supply chain and external customers. Then, we talk about two big re:Invent announcements, including DuckDB and Project Greenlight, and why Garman actually thinks they finally have a compelling productivity offering, thanks to AI.

As a reminder, all Stratechery content, including interviews, is available as a podcast; click the link at the top of this email to add Stratechery to your podcast player.

On to the Interview:

### An Interview With AWS CEO Matt Garman About AWS’s Past and Future

*This interview is lightly edited for clarity.*

#### The Genesis of AWS

**Matt Garman, welcome back to Stratechery.**

**MG:** Thank you. Appreciate you having me here.

**So we first talked [last spring](https://stratechery.com/2026/an-interview-with-openai-ceo-sam-altman-and-aws-ceo-matt-garman-about-bedrock-managed-agents/), in a joint interview with [Sam Altman](https://x.com/sama) about [Bedrock Managed Agents](https://aws.amazon.com/about-aws/whats-new/2026/04/bedrock-openai-models-codex-managed-agents/), and OpenAI being available on Bedrock for the first time. Given it was a joint interview, I had to skip my favorite part of these interviews, which is background. So now I get my chance, we have some shared background — we actually met in person at the Kellogg reunion this year.**

**MG:** Yeah, it was great meeting you.

**It was! Where did you grow up, and how did you get into the tech industry?**

**MG:** Grew up in Scottsdale, Arizona, lived there until I went to college. I went to college at Stanford and studied engineering there.

**It was industrial engineering, right?**

**MG:** It was. It was, as my friends like to call it “imaginary engineering”, so it wasn’t real engineering.

**Well, but it’s quite relevant to the stuff you’re dealing with now, isn’t it?**

**MG:** It is, but they still like to give me a hard time about it. My wife is an electrical engineer, so for her that’s engineering.

**(laughing) Oh got it, there you go.**

**MG:** I went to Stanford, started engineering there, and then from there — this was kind of right when the Internet boom was happening — went to work for a couple of various Internet companies. They didn’t do all that well—

**Most didn’t.**

**MG:** Learned a lot, yeah, it was super interesting. I learned a lot about products, learned a lot about how you think about building technology for customers. Went to Kellogg, as you mentioned, for business school and coming out of Kellogg, I’d only worked for startups, and for my internship I was interested in how a larger company built new businesses inside of an existing company and so I looked at a bunch of different companies for my internship and got a job with Amazon. In particular, Amazon was building this new business inside of the company.

**Right. So, just for context, this is 2005**, **and this new business was going to launch the next year and change the world.**

**MG:** That’s right. And so I worked as the intern product manager for AWS, and it was still an internal project for [Andy Jassy](https://x.com/ajassy), and came back full-time as effectively the first product manager for AWS in 2006 when we launched it and now I’m 20 years in working on AWS.

**How many interns were working on AWS in 2005?**

**MG:** Just me, just one. I was the first product manager, it was a very small team, it was a handful of people, it was a much smaller effort then.

**What has surprised you, if you look back 20 years, about the development of AWS? When you go back to those initial meetings in 2005, you’re hearing about this hare-brained idea. Take me back to then, what was the thesis then? There are all these myths about it like, “We have excess capacity”, which never made any sense because you need the excess capacity. Go back to the [initial foundation of AWS](https://stratechery.com/2016/the-amazon-tax/).**

**MG:** The actual story there was, it was a very interesting insight, it actually started with an effort to expose some of the retail data that we had to customers who were building websites, and third parties that were making — they’d make a website about interesting things about Seattle, and then it would have links to books you could buy on Amazon about Seattle, just as an example. And so we saw that and we started exposing more data to them — our images, the reviews, things like that.

**Oh, that’s interesting. I didn’t know this angle, actually.**

**MG:** We found people doing all sorts of interesting things and we said, “What if somebody could make all of Amazon? What would they need?”, and they would need this data, of course, but then the team sat back and said, “Well, they’d need compute, they’d need storage, they’d need a database, etc., etc.”, and so they said, “Well, what if we made those available for these companies who could make Amazon available?”.

It was kind of when everybody was making everything into services, and we had this idea — I wasn’t there yet at the time — that what if you could make infrastructure into services? And so that was the thesis of the idea, and that was it. The very first services they launched were [EC2](https://aws.amazon.com/ec2/) and [S3](https://aws.amazon.com/s3/) and SQS and SimpleDB and a bunch of these really building-block services. We always thought these would be very, very useful for startups and small businesses and others that were going to build things.

You asked what was surprising — I didn’t think governments were going to build on that.

**You didn’t expect entities that big.**

**MG:** I didn’t think that it would be the U.S. government, I didn’t think that it would be Goldman Sachs, I didn’t think that it would be JPMorgan Chase, I didn’t think that it would be NATO, I didn’t think that it would be the biggest organizations in the world building on top of this. But it turns out when you build an interesting product that makes it easy to go build things, everybody wants to use it.

#### AWS and the Long Term

**Was there a shift? You mentioned a bunch of the initial services, but you think about S3 and EC2 as being the original ones, and this is still a core building block, you’re paying for it as a service, but instead of buying a processor you’re buying processing time, but you still have to build the whole thing. But then on top of that you have these managed services, you mentioned the very simple databases before, but you get into much more complex ones later. Was that just a natural progression, or was there a real shift from actually not just the rudiments or the primitives of computing but actually we can go at a higher level of abstraction?**

**MG:** I think there’s the first set that were pretty natural, I’d take something like [RDS](https://aws.amazon.com/rds/), which is our managed database service, or ELB, which is kind of a managed load balancer, those were key ones where we saw people really struggling, where they needed a load balancer.

**They’re hard to build!**

**MG:** And it’s hard to build a load balancer, as it turned out. And you couldn’t just go buy something from Cisco or buy something off the shelf, because you’re in the cloud — they didn’t exist, so we had to build some of those things. Same for database, people were like, “I don’t want to use Oracle”, a lot of people were just running MySQL back in the day, self-hosting it, but we found out there’s a lot of struggle there.

I would say probably RDS was our first kind of up-the-stack a little bit, where it was really this managed database service and that success opened us up to a whole bunch of other things, where we realized we could deliver a huge amount of value for customers by managing some of the services that they used. We quickly expanded out over time to include things like search clusters, monitoring, and a bunch of other pieces that people use and today it’s now into call centers and even into higher-level applications, of course.

**I think for a long time, especially at the beginning of the cloud, there was a lot of talk about how the [best way to sell to enterprise](https://stratechery.com/2025/an-interview-with-snowflake-ceo-sridhar-ramaswamy-about-data-and-ai/) is to say, “Avoid lock-in, come with us and you can take it wherever you want”, and so then people were like, “Okay, I’m only going to use compute, I’m only going to use storage, I’m only going to use a basic database” — is that gone now? Has everyone accepted that, actually, life is just so much easier if I don’t manage this complexity that doesn’t differentiate my business at all, and I’m just going to commit to Amazon and embrace all the new features?**

**MG:** I think it’s mostly that. And part of that, I think, is actually because over the last 20 years we’ve really earned the trust of customers that we’re not going to behave like the old-school folks that are going to come and sue you over your licensing rules, or hold you over the coals and raise rates when we think you can’t move.

**Is this because you’re a usage model? This is just the beauty of a usage model — it’s just naturally aligned with the customers.**

**MG:** I think it’s actually some of that and it’s actually like our cores — we came from retail roots, where if Amazon gets you upset, you go buy stuff somewhere else, that’s really easy to switch. We came with this mentality that you have to win the business every day and with AWS, it’s a little harder than retail but it’s not that hard at the end of the day, and with AI, it’s even easier.

And so we still have this mentality that we have to win your business every single day. We try really, really hard — even with all of the prices and commodity prices that are going through the roof today — we try really hard not to raise prices for customers, we try really hard that if a customer ever tells us they want to leave AWS, we actually make it easy for them — sometimes we’ll even help them do it.

**Well, there’s a lot of complaints about your egress fees and stuff like that, although I think those have come down a lot.**

**MG:** Egress fees — there are bandwidth fees if you’re running inside of the cloud — but if you actually decide to migrate off, [it’s completely covered and free of charge](https://aws.amazon.com/blogs/aws/free-data-transfer-out-to-internet-when-moving-out-of-aws/), there is no fee if you actually want to migrate off. If you want to use our networking and CDN and things, there are, of course charges for that, but it’s a service we provide. So people oftentimes conflate those things, but they’re not. If you want to migrate off, you can completely do that free of charge.

It turns out most people don’t want to, though, because the service we provide is actually pretty good, and it’s actually harder to do yourself, and we actually provide great service and great security so it’s pretty rare that anyone actually ever wants to do that.

**Was revealing AWS’s financials the worst thing that ever happened to you? I called it [the AWS IPO](https://stratechery.com/2015/the-aws-ipo/). Everyone’s like, “We thought you were operating like a 3% margin business” — turns out that wasn’t the case.**

**MG:** (laughing) Kind of, but not really. I will say, it’s nice not to have to have a bunch of scrutiny and things like that, but the flip side — actually, I will definitively say it was not the worst day, because it turns out that when you’re a big company or an enterprise wanting to bet on us, you kind of want to know that AWS is going to be here in a year or two, and they want to know that this is a business that Amazon’s going to invest in. So if they saw that we were losing money, they’d be like, “Oh, someday Amazon may turn that off”, but when they saw that it’s a profitable business that’s grown really well, they’re like, “Oh, this is not a business that’s going away”, and you can like your economics and your partners can actually make money on it.

Our early customers who really understood this wanted us to make money on this business, because if we didn’t, they knew it wouldn’t be a long-term going concern and they are betting on it. So it’s actually incredibly important and it also gives us more freedom to invest more in the business and do other things like that, if people can see what a great long-term business it is.

#### Nitro and Annapurna Labs

**I want to ask you about both Annapurna Labs and Nitro. What’s the right order to ask you in, or are they inseparable?**

**MG:** Annapurna is a great thing to ask about, but Nitro is — I’ll just answer them together. We’ll start with Nitro.

**Was the Nitro idea what inspired the acquisition of Annapurna Labs? I guess that’s sort of the question that I’m driving at.**

**MG:** Yes, that is the question, we started with Nitro. We had this idea — if you really go back, typical virtualization software, particularly 15, 20 years ago, it virtualized everything, when you ran a VM, everything went through the virtualization software — the networking, any sort of storage, all the tenant isolation, everything. So virtual VMs were much lower-performing than bare metal, because you’d get much worse network performance, as an example, if it had to go through the hypervisor you’re using, whether it was Xen — Xen is kind of what we typically used back in the day, an open-source hypervisor, and it would be slow.

So we had this idea that if you could virtualize the network through a smart NIC — and these were starting to come on the market — where you could take the networking path and instead send it through a NIC where you could still have all the right virtualization controls, still parse out the network paths so they were encrypted in the right way, but avoid the virtualization tax. You could get better performance and actually decrease your costs, because you freed up a bunch of the cores that you could then resell to customers.

**That’s right. Running the VM one the server is like — I think it’s like 20% overhead.**

**MG:** And now you go resell that to a customer, and all of a sudden it was like free capacity that you found out you could go resell. So we did that, and the performance was much better, we freed up cores, and we’re like, “Whoa, this is interesting”, and so then we wanted to do EBS \[Elastic Block Store\] next. And the EBS connection — we needed more compute power than anything these cores were doing, and we found this company, [Annapurna](https://en.wikipedia.org/wiki/Annapurna_Labs), who was making a NIC that had ARM cores on it, and they were planning on doing some more interesting network stuff.

Our team got together with them and said, “Hey, let’s collaborate and see if we can’t actually do storage virtualization going through this NIC and using some of these cores”, and we collaborated with them, we saw it working, and we basically were like, “We’ve got to own this company, because this is the thing that we think is going to unlock the cloud”. The real thing we want to do is move all virtualization off the box,

**Which you have done over time.**

**MG:** Which we’ve done now. And so now there is no management plane on a server, which is — I still believe to this day — unique to AWS. Everything runs off of what we now call [Nitro](https://aws.amazon.com/ec2/nitro/) and so we create VMs via APIs, well-hardened APIs. Everything is virtualized, and so we have a much better security story, and we deliver bare-metal performance for customers.

**And you get to sell more capacity, because you’re not giving 20% of every core away to run the OS.**

**MG:** And the super interesting thing also is, it used to be that developing a new hardware platform took a huge amount of effort, because you had to do all of this interesting virtualization work for every single new platform you supported, now you can put the Nitro card in a new platform, and actually it’s really fast to go and bring up a new platform and so the number of instances that you saw just exploded over time. It’s been core to, I think, all of the compute stuff that we’ve done for the last 10-plus years and then obviously the Annapurna team, just to complete the story.

**Let me follow up on that, because I want to get more into the chip specifically. But this Nitro thing remains such a massive advantage in sort of traditional cloud computing. It’s a better experience for the customers, to your point. It gives you better capacity, it’s just this really fundamental advantage. Was there any aspect, though, where when AI came along — I mean, [there were some articles written that actually this is a real hindrance for Amazon](https://newsletter.semianalysis.com/p/amazons-cloud-crisis-how-aws-will), that they can’t scale up the way they need to, was any of that true, where Nitro was this huge advantage that actually sort of locked you in in a negative way?**

**MG:** (laughing) No, not one bit. I think people tried to figure out if it would be, and no, it has been strictly better for us across availability, performance, security. There’s been no situation in which it was not advantageous for us.

**Let’s talk about Annapurna Labs and your progression as far as chips go. So they do [Graviton](https://aws.amazon.com/ec2/graviton/), which is an ARM processor doing your general compute, which is key for cloud applications. What percentage of Graviton workloads are actually selected by customers purposely, as opposed to being the processor that undergirds AWS’s managed services? So you go get a managed service and you don’t know or care what processor is underneath it, which is great for you because you get to use your cheaper processors and double-dip on margins to a certain extent.**

**MG:** Over 98% of our top 1,000 customers intentionally pick Graviton to run their workloads on. They might have a mix — I’m not saying they only use Graviton, they also use x86 — but 98%, not just behind the scenes, hidden behind some managed service, 98% of them use Graviton. I think every year for the last several years, we’ve landed more Graviton chips in our data center than x86 chips, Intel and AMD combined. It turns out that when you deliver a chip that gives you 20% to 30% absolute better performance — it is the best, highest-performing processor that you can run in the cloud today for most workloads — at a 10% to 20% cheaper price, most people choose it, it’s not rocket science.

**If that’s the case, then why isn’t it 100%? Why are people still choosing x86?**

**MG:** There are still sometimes — legacy is a powerful thing. There’s definitely packaged software that doesn’t run on Graviton, if you’re running Windows, it runs mostly on x86, if you’re running a lot of other software products — increasingly ISVs are qualifying on Graviton because they see better performance, we see folks like SAP and others qualifying many of their services, but not all, some of their SAP services still require running on x86. So there are workloads like that, those old services that run there.

And there are use cases, by the way, where there are very high-frequency use cases where you have to match which workloads you’re targeting with processors. So for AMD and Intel, there are some use cases like EDA and others where they are actually the best choice to use for some of those workloads, it depends. All of those folks have done a good job innovating and targeting certain workloads and different types of use cases where, in some cases, they are the best cost-performance for a certain set of workloads but for the vast majority of them, we see Graviton as a great choice and customers choose it.

**How much work did you do — and maybe the hyperscalers broadly — in bringing AMD up to par with Intel? Was there much of a lift, or is this just AMD, through the combination of better design, working with TSMC, they’ve earned their place? Because they’re so much stronger in the hyperclouds generally than individual customers.**

**MG:** I will say, I remember — and I’m going to get the date wrong, but it might have been 10, 15 years ago now — where we sat down with [\[AMD CEO\] Lisa \[Su\]](https://x.com/LisaSu) and made a bet with them and I basically worked closely with them, and we made the bet that we would bring AMD to AWS. Now, this is not taking anything away from them, by the way — they have a fantastic team, and they’re the ones that built the processors and developed them.

**Right, but there’s all these little jobs that no one wants to fix that makes an AMD chip better than an Intel chip, but it’s in the best interest of the hyperscalers to do that, so they’re not [beholden to one chip provider](https://stratechery.com/2025/openais-windows-play/).**

**MG:** That’s right. And so we made a bet with them, and it was hugely successful because, exactly, we kind of made it where people could use them for a variety of workloads, and they would just look at the price-performance and not look about, “Oh, do I have to re-set-up my workloads or anything like that?”, and I do think that really helped them, but I won’t take sole credit for it. That team has done a great job, of course, as well. But I do think it was a meaningful shift in helping them get back and get to where they are too.

#### Trainium

**I think I asked you this on the last interview, which is a shame I stole it — if you regret the Trainium name. But tell me about the evolution of your AI chip processors and where you’re at today — we’re going to get to selling the chips in a little bit — but how this ties into Nitro and Graviton and all those bits and pieces.**

**MG:** I regret a lot of our names, by the way. We’re not that great at naming, but it turns out a lot of them work out.

**(laughing) Hey look, you’re talking to the right guy for that.**

**MG:** (laughing) Yeah, exactly. Even some of our core services now that just seem like words — people are like, “What is S3 and EC2? These aren’t even like words, are you going to name things like things?”, now people love them. The concept of elastic compute wasn’t even a thing — people are like, “Computers aren’t elastic, it doesn’t make sense”. And Trainium,

**By the way, why is it EC2 instead of just EC? Where did the 2 come from?**

**MG:** Because you have Elastic Compute Cloud — and so there’s two Cs, and so we decided to be clever — EC2.

**(laughing) Oh see, I never even knew that.**

**MG:** Yeah, see, it’s the Elastic Compute Cloud. Exactly, anyway, it’s fine. But, yeah, so the Trainium name — the world has evolved. We built it for training and at the time, people would train these really large models, and the inference part of that workload was much, much smaller. We didn’t know at the time, it was five, six, seven years ago that we started working on these, we thought those would be materially different architectures.

**So were you starting with traditional machine-learning workloads? These weren’t developed initially for LLMs, and that’s part of the reasoning of why you approached it that way.**

**MG:** That’s exactly right, it was more traditional ML workloads. And so as the models started getting bigger, you wanted them on the big — it turns out you needed the same server for training and optimal inference, so we just kind of kept with the Trainium name, because people knew it and it was going well. So that’s it. But yes, it was exactly that.

**It’s a better name than [Inferentia](https://aws.amazon.com/ai/machine-learning/inferentia/).**

**MG:** It is, exactly, so we liked it and we stick with it.

**So you start with this chip effort with these traditional ML workloads. When was the, “Holy cow, we have to shift our approach and what we’re developing this to”, in terms of LLMs? And how long did it take to get a chip that’s actually designed for LLMs?**

**MG:** It’s a good question. When we started with our first chip, Trainium 1, we knew it was going to be harder than even general purpose processors — they’re just much more complicated servers, much bigger chip efforts.

**Right, and it’s not just, because the cores are simpler, but it’s all the networking and linking them together and things like that.**

**MG:** The whole thing. It’s a much bigger chip, much more complicated architecture, you have to think about the substrate, the board that they’re on — the whole design is just a much more complicated server.

So we launched Trainium 1 as our first effort, and that’s right about the time that some of these LLMs were really starting to take off. When we were starting to build Trainium 2 is really when these things were starting to take off — it’s when you had the ChatGPT moment, and we started working with Anthropic as kind of an anchor customer for what Trainium 2 would be. They were a fantastic design partner to help us understand what their needs were going to be, what scale they were going to think about, what the differences of how these models might work and where they needed things accelerated or not. We worked really closely with them on Trainium 2, and Trainium 2 was really the first platform that was, I think, great for some of these modern LLMs and really the AI world that we’re in today.

And now Trainium 3 is fantastic, we’re seeing really, really great price-performance with Trainium 3, and we’re trying to produce them and manufacture them as fast as possible.

**Well, that’s my question, when did you realize that actually [the real fight is going to be in the supply chain](https://stratechery.com/2026/tsmc-risk/) — getting all the components you’re going to need to build these?**

**MG:** Somewhere between those two. And actually, I would say we’ve taken a really long-term view on this, which I think is beneficial to us now and will continue to be beneficial in the future, which is, some others kind of offload some of this work to other companies, and we don’t. We actually work directly with TSMC, we do the front-end and back-end design for all of our servers.

We work with partners, of course, but we own that full end-to-end supply chain — thinking about how we work with memory providers, how we work with board providers, how we work with substrates, all of those different pieces and putting that together and that allows us to really own that end-to-end supply chain and so as we’re thinking about manufacturing, as we’re thinking about where we can squeeze cost out of that whole process, that is a huge benefit to us. We’ve spent a lot of time getting relationships there, earning our way into the supply chain, frankly, where you can make sure that they know you’re going to have demand, that they realize they can count on you going forward in the future, and you’re not just somebody that’s going to ask for millions of chips and then not really have demand for them.

That process has been a multi-year process. And now with Trainium 3, we’re seeing it ramp much more quickly than we even did with Trainium 2, which was the fastest we’ve ever ramped and we’re seeing the fruits of that as we’re really rapidly rolling out Trainium 3 servers.

**So all that discussion, including supply chain, is in a world where compute is scarce. In the long run, are you planning for a world where [compute is scarce or where compute is abundant](https://stratechery.com/2025/nvidia-earnings-power-scarcity-and-marginal-costs-openai-hand-wringing/)?**

**MG:** I think all of those things are incredibly valuable no matter if compute is scarce or abundant because I would argue that having a really tight control of the supply chain where you squeeze costs out of the supply chain might be even more important where there’s abundance and margin is important and you have to go compete.

Today it’s actually like, if you have a good product, you will sell it because there’s a shortage. In a world where there’s not necessarily a supply shortage, you want to make sure that you’re sharp on pricing, that you’re sharp on costs. We always talk about how we want to lower our costs so that we can afford to lower our pricing. In a world where there’s lots of compute everywhere, that’s going to be arguably even more important that you have a really robust control over all of those pieces because cost-performance is going to be critical, not just availability.

**Right. You probably know this, but I’m totally with you there, this is what you did so well with the initial AWS, general computing was you just had a superior cost structure. Nitro was a massive part of that, as we just talked about and it feels like we’re seeing the same playbook here — where in the long run, if the price is defined not by scarcity but by who’s the market-clearing price, [if you have a better cost structure you’re in better shape](https://stratechery.com/2026/amazon-earnings-trainium-and-commodity-markets-additional-amazon-notes/). Is that exactly how you’re talking about it? And for Trainium, do you see a world where people are choosing Trainium, or is this still going to be a, “Look, they’re going to be on Bedrock, they won’t even know they’re using Trainium, and that’s going to be fine”?**

**MG:** Both of those things. We will absolutely — just like with Graviton — have it underpin our services, I expect that most people will use Trainium without knowing it, they’re going to get better price-performance on Bedrock, or we’ll have better margins on Bedrock with partners that are serving their models because it’s running on Trainium but the end customer won’t have to know. You’re just going to go send tokens, or use agents, or whatever it is and you’re going to see either a price-per-token or a price-per-outcome — however people want to price the services — but the underlying components will just be cheaper, and we’ll have more margin to either share with partners or to lower prices.

And I think that lots of people are going to start choosing Trainium, because I actually think they’re going to want that better price-performance, and we’re already seeing that with startups that are coming to us and saying, “A year ago it was really hard to get going on Trainium, today it’s actually not hard to get going on Trainium”. In fact, you can just take PyTorch, [change one line of code](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-announce-native-pytorch-support-trainium/), and your code compiles and runs natively on Trainium.

So it’s no longer hard, there’s not this CUDA moat anymore from NVIDIA, and I think that really unlocks a lot of use cases where people are going to choose to run on Trainium. And look, lots of people choose to run NVIDIA for a long time too, but I think it’s going to be a very competitive market, and people are going to choose the platform that works best for their workload.

**If you have all this demand, why are you going to sell Trainium chips? Is this just to keep some very large customers in the AWS orbit, even if they want to build their own data centers?**

**MG:** We want everybody to be able to use Trainium where they can and there are some use cases where people have data centers today — they have these data centers, they have 30-year-long asset lives, and they want to use that workload. Sometimes they’re sovereign nations, sometimes they’re companies, sometimes they just want to have things on-prem and so it’s an interesting, useful business for us where we can actually go sell servers, and it’s a nice high-margin, good business for us.

Look at NVIDIA — they do pretty well selling servers, it’s an attractive business, and we actually think that from a portfolio play it works really nicely too. From a cash-flow perspective, when you sell a server you actually get all of the money up front. We love the AWS business, and long-term it’s fantastic, but it is capital-intensive, and actually, if you can balance those two together, potentially selling some of the servers can help you from a cash-flow perspective continue to build more data centers and build up that business that we really like long-term. So we think both of those are long-term good businesses.

* * *

Presented by

![Stripe](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/10/Stripe-wordmark-Blurple-Small.png?resize=330%2C138&ssl=1)

Technology has a habit of commoditizing incumbents’ advantages.

The Internet made access to consumers nearly free, shifting power away from publishers and retailers  toward platforms like Google and Amazon. Cloud computing made massive computing infrastructure available to startups with a credit card. AI is making specialist capabilities available to almost anyone.

It turns out this pattern is thousands of years old.

Stripe’s Works in Progress, a publication about discoveries that drive human progress,  followed it back to [the Bronze Age](https://worksinprogress.co/issue/weapons-of-mass-decentralization/?utm_source=stratechery&utm_campaign=paid-newsletter). Bronze weapons required scarce tin and sprawling trade networks, giving empires a competitive advantage. That is, until communities realized iron, while not materially better, was abundant enough to arm themselves without needing access to imperial supply chains.

Works in Progress argues that this helped shift the balance of power and made large empires harder to sustain.  AI is making yet another scarce capability abundant. History suggests the balance of power will shift; the question is where it shifts to.

Explore more ideas about progress and technology at [worksinprogress.co](http://worksinprogress.co?utm_source=stratechery&utm_campaign=paid-newsletter).

* * *

#### re:Invent 2026

**I want to dive into all those, but we are unfortunately limited on time. The occasion of this interview is next week — we’re actually doing this interview before Thanksgiving, and it’s not going to run until a week after Thanksgiving, after your re:Invent keynote in Las Vegas. I always like watching the first five minutes of keynotes, I don’t know if you’re going to give it or if \[Amazon CEO\] Andy \[Jassy\]’s going to give it. What’s the framing? What’s the overall context that we’re going to have this massive list of announcements? So give me a preview — what’s the [first-five-minutes message of AWS re:Invent 2026](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)?**

**MG:** I’m giving it, and hopefully everybody who’s listening has already watched some of it, and so this will be a recap for you. But it really is about how agents are kind of taking over and doing a lot of what people are doing today, and how agents are changing how we think about things. Actually, as we think about our AWS services, one of the frames that we’re taking is, “We have to build services that are great not just for people but also for agents”, and we’re customer-focused.

**And what does that mean? Is this just the speed of interaction, the number of iterations? What is it?**

**MG:** It’s all of those things. If you think about data, as an example, when you’re going and doing some analytics queries in today’s world, you go and you think about the problems or the answers you want to answer, and you send off some queries, and the computers churn for a while, and then it comes back and renders some dashboards. Then you think for a little bit, and you analyze it, and you’re like, “Oh, that’s interesting, and I actually have a couple of follow-up questions”, and then you go submit some more queries, and it comes back. Agents don’t do that, they actually ask like dozens of questions at once, sometimes.

**It’s like the GPU of approaching analytics versus the CPU — it’s massively parallel.**

**MG:** That’s right, they ask hundreds of different questions, the answers come back, they instantly analyze them, they ask more. And so they think about a much wider swath of data. They care about spinning up their computer environments in milliseconds. For you and I, if we launch an EC2 instance and it takes 30 seconds, we think that’s fast, an agent wants their computer environment in milliseconds. When we go launch our analytics query on a Spark cluster, that doesn’t work for agents, they actually want some capability that either runs locally or spins up really, really fast and gives them answers much more quickly. That’s actually why we’re leaning into [DuckDB](https://duckdb.org/) from an analytics standpoint.

#### DuckDB

**You have two really interesting announcements I want to get to, one is DuckDB. You just [acquired the company in August](https://www.aboutamazon.com/news/company-news/aws-ducklabs) — they actually launched, or first released, in 2019, which I have a few questions about. But the way I’m thinking about DuckDB, it’s like SQLite for analytics — where SQLite, you could package it in your application instead of having a separate database server, it’s just like your database was within your app. This is kind of the same thing for analytics — analytics is just built-in, is that the right way to think about it?**

**MG:** It’s super interesting — they’ve made this DuckDB SQL engine that can be embedded exactly in your workload, right next to wherever you are, so you can actually just do analytics whether it’s on your laptop, or in a server, or right next to where the data is and so agents love this. In fact, I showed during my keynote a graph of how many people have downloaded Spark, and how many times DuckDB has been downloaded, and it just — over the last 12 months — has completely eclipsed it.

**But they came out in 2019, so how did they know that this is what the agentic world needed?**

**MG:** Sometimes these things are just happy coincidences. \[DuckDB Co-Founder and CEO\] [Hannes \[Mühleisen\]](https://hannes.muehleisen.org/) and the team — they had this interesting insight that computers were getting bigger. In 2010, in order to do big-data processing, you had to spread it over a whole bunch of machines, whether it was MapReduce and then later Spark, you kind of had to build this distributed architecture in order to do big data. We went back and looked, from 2010 until now, the compute processing power of an EC2 instance has gone up 200x.

**Right, because you had all this excess power, which you never had before.**

**MG:** You can have a computer that can have terabytes of local memory and so you can actually do a lot of data processing inside of a single machine so they had this idea that if you could really get the analytics engine to be embedded there, you could be much, much faster — you could do a lot more work and so they’ve been working on this for a while to really nail this engine.

**Right. It was open-source, though, so why did you need to buy them?**

**MG:** Because we think that they’re an incredibly talented team, and we think that we can actually turbocharge their mission to bring that to every single AWS customer. We didn’t have to, by the way, we saw that our teams were choosing DuckDB, and so we know that there’s some ability for us to take what that team is building — and we’ll continue to invest in the open-source community and make it more robust than it even is today — but really embed that in AWS services.

[Athena now runs DuckDB natively](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries) and throughout the rest of 2027, you’ll see things like Redshift being able to run DuckDB natively, or EMR clusters being able to run DuckDB natively. We think it is the analytics engine of the next generation, where agents are going to want this and we think people are going to pretty quickly, over the next year or two, shift away from Spark-dominated workloads and move to this more next-generation analytics. And we thought we could help them more quickly reach their vision of transforming how analytics are done in an agentic world and they can help our customers go faster. So we really love that partnership, and I think it’s off to a roaring start.

**What is DuckDB Scales in that? Is this the idea that you can just — you get used to using DuckDB with a single processor, with a single workload, and then you don’t need to, “Okay, now we have to transition to the big iron”, it just—**

**MG:** That’s right, you got it. Hannes has this saying he likes to say, that you get a second computer when you’ve learned to use the first one and now they feel like there are a set of workloads where it does actually go larger.

**Right, it’s like full circle.**

**MG:** Something like 90% — you can argue about what the number is — but something like 90% of queries can actually fit on a single machine but the other 10% of queries are actually quite valuable, and sometimes they’re the most valuable for an enterprise, where you want to look across something that’s hundreds of terabytes of storage or even more and for that, you’ve got to actually distribute that query across a few different servers. So that’s what DuckDB Scales is, which allows you to do a more distributed query.

#### AWS Greenlight

**The other announcement I want to get to is [AWS Greenlight](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents). I had a chance to talk to one of the developers of Greenlight, so I’m just going to jump ahead, because we’re a little short on time. But the way I’m thinking about it — and please correct me if I’m wrong — [Meta launched Muse recently](https://stratechery.com/2026/apps-agents-and-aggregation/), and they talked about Sentinel, which is a separate agent outside of Muse that supervises it, makes sure stuff is okay. I and many developers I think, do something similar — it’s like, “ChatGPT or Codex, you did something, have Claude check it. Claude, have Codex check it,” etc. But you have a probabilistic agent checking a probabilistic agent, and if you do that enough times, the likelihood of missing something approaches one.**

**MG:** The math catches up on you! It turns out these agentic loops, when they run over and over and over again, the math eventually trends to a place that you don’t necessarily love. If you have a 0.1% error or drift rate, and you run that loop 1,000 or 2,000 or 10,000 times, all of a sudden you’re like—

**Have you learned that with developing your own chips — it’s like, “Oh, 0.0001 issues are actually a big deal”?**

**MG:** That’s right, exactly right.

**So, as I understand it — make sure I have this right — you guys have developed the capability to basically algorithmically calculate every possible logical outcome given a set of inputs, which is obviously some incredibly complex math, but doable, and you can check all of them and so that’s what you’re going to do. Is that sort of a summary there?**

**MG:** It’s not check all of them, but it’s prove that all of your rules will hold in all possible situations. So the easy way of thinking about this is, we know that X+Y=Y+X, any high school math student can, or hopefully a good high school math student can, work that out.

**Half of my crowd is like, “Yes, that’s great, I get it”, and the other half is like, “Did I just hear a proof? I thought I left those behind in high school”.**

**MG:** A little bit, we know that’s true. But you don’t prove that by going, “Okay, let’s try 1+2, okay, let’s try 1+3, 3+1”, because that is a non-solvable problem — you can’t check all possible outcomes, it’s just no compute, there are infinite numbers, you can’t do it that way, so you can’t check every possible outcome, but you can prove that it’s true.

And so it’s this idea that at really large scale, if you can take mathematical proofs with 100% proof of a particular rule given a set of outcomes, and apply that at cloud scale to an LLM — that’s a non-deterministic process — you can say, “I can prove that it’s going to follow this particular set of rules under certain scenarios, this particular set of rules” — or not, by the way. “Not” is also interesting, because it’s like, “Great, then I need to work some more before I can get there”.

**Or you might say, “I have an acceptable uncertainty for this particular job, and it’s fine”.**

**MG:** It turns out actually there is no uncertainty aspect. Automated reasoning either returns a “yes”, a “no”, or “I don’t know”, and “I don’t know” is a very valuable thing, because that’s the thing you can kick off to a human or something else. But if it says “yes” or “no”, there’s a proof.

This is interesting — we’ve been spending the last 10-plus years building this space of [automated reasoning](https://aws.amazon.com/what-is/automated-reasoning/) inside of AWS. The easiest example is, we launched a feature called Block Public Access for your S3 bucket, you would think that that is a relatively easy thing — just don’t allow your S3 bucket to have access to the Internet. It turns out customers tried to do this themselves and it was nearly impossible, there are a million surfaces by which data can somehow get to your S3 bucket in a bunch of different ways.

**This is like trying to protect user space in Linux.**

**MG:** It’s just super hard. But automated reasoning can reason across every possible outcome, and we can actually then say, “Yes, with 100% guarantee, there is no public access to this S3 bucket”, and we’ve done things like that, and other things like that, in AWS. So we know that this can operate at scale, we know that it can be a proof and so this idea that if you can apply this to a set of rules — maybe they’re compliance rules, maybe they’re rules that say my agent is never going to try to increase its privilege, maybe whatever these sets of rules are — if you can apply that to an LLM, then you don’t remove its creativity, you don’t remove its ability to be non-deterministic and go solve problems, but you also can then provably have a set of rules that it will follow. I actually think this is the most transformational thing we announced at re:Invent, I think it’s going to change how people can use it.

**I agree. Why doesn’t everyone do this? This seems like obviously the right thing to do.**

**MG:** Well, it hasn’t existed until now, we just launched it! So I do think people will do this.

**Did it take 10 years? Is everyone else ten years behind, or what?**

**MG:** It’s a discipline where most of the top researchers in the world in this space work at Amazon. Ten years ago, we actually hired some of the early researchers in this space to actually think about security inside of it.

**And it’s funny you call it automated reasoning, because now reasoning is thought about as being a probabilistic endeavor. In this case, we’re talking about a deterministic endeavor — pure logic, hardcore logic.**

**MG:** It’s applying, effectively, math and proof at cloud scale to actually prove some things are true. And so this is our — it’s not yet a silver bullet, there’s a scoped set of things that it can say, “Yes, I can write a rule around that”, but we’re going to keep expanding that aggressively over time. And our partners are incredibly excited about this, customers are really excited about this, folks that operate in regulated industries are thinking about, “Whoa, now I can actually have my agent autonomously go and approve loan workflows, because I know that it’s actually going to follow this certain set of rules without drifting off and eventually saying yes to something I wish it said no to”.

**Is it a big thing here that the frontier labs — they’re so convinced that AI will solve everything that they just aren’t even considering that maybe the solution to a lot of problems, particularly when it comes to safety, is just engineering? In this case, hardcore logic, deterministic algorithms?**

**MG:** I don’t know if it’s that they don’t agree with it. I just think, look, by the way, building frontier AI is hard, that is a hard enough problem, they don’t have to solve all the problems all at once, right?

#### Models and Office Apps

**Is it so hard that you guys are not going to do that anymore, or not even attempt? \[Editor’s Note: as [I explained yesterday](https://stratechery.com/2026/aws-reinvent-structural-security-containing-agents/), I wasn’t disclosed on Ergo.\]**

**MG:** No, we are absolutely going to. We actually are super excited about our AI efforts also, but it’s a different set of people. We have a team that is [building fantastic models for customers](https://www.aboutamazon.com/amazon-ergo), but it’s a different set of people. And actually, that’s part of how we got this Greenlight service — we brought some of our AI experts together with our automated reasoning experts and had them debate. This was an idea that the team had maybe 18 months ago, and it wasn’t until about six, seven, eight months ago that we really started building the service, because the science hadn’t gotten to a place where they felt like, “Yep, this was actually a thing that we could go and do”. You have to invent, you have to go build science and this is a technical capability that Amazon has really leaned forward and invented, and I think it’s going to be transformational to how people use technology today.

**I think it’s amazing too. I’m a little skeptical about you building a truly frontier-lab model. In fact, if anything, I feel like there’s been a benefit to Amazon — it seemed like you were behind, but actually sometimes just being the [neutral player who works with everyone](https://stratechery.com/2026/an-interview-with-openai-ceo-sam-altman-and-aws-ceo-matt-garman-about-bedrock-managed-agents/) and is not biased toward anyone is a better place to be.**

**MG:** I actually think that independently we will always be neutral. If you look at our roots, we started AWS thinking that the key way we are going to be successful is to embrace our partners to grow along with us. We never thought that we were going to own everything, we never thought that everybody was only going to use AWS services, we build a lot of great services and our partners build on top of us. There are some baseline core things like EC2 and S3 that are primarily just AWS, but all you have to do is get past that core layer and you see folks like MongoDB building a fantastic business on top of us, you see folks like Snowflake and Databricks building a fantastic business on top of us.

And our early customers like Netflix — we had to have this question, “Are you going to compete with us, or are you going to be partners with us?”, and we convinced them we’re going to be both. We are going to have Amazon Prime, we’re going to have fantastic movies out there, and we are going to make sure that you have the absolute best technology to build on, so that you can grow your business unconstrained and not be at a competitive disadvantage. We’ve spent 20 years proving that to our partners, that that’s how we operate, and I think the same will happen in the AI space.

**Well, I have like 15 more questions, some of which I think I have another interview subject I’m able to use them on. I just have to ask one question about one announcement you had at re:Invent, why are you still trying to [build office apps](https://stratechery.com/2026/microsoft-and-software-survival/)? Is this because you’re in Seattle?**

**MG:** No. You know what, this is an interesting one. For a long time we tried to go build office apps, and we weren’t successful at it, because we actually tried to build the same thing that already existed. And it wasn’t successful — I think we weren’t great at that. It turns out at AWS and Amazon, we’re much better at inventing new things than trying to copy things that other people do, and we build them for ourselves.

**And new things for yourself — if they work for you, they might work for other people.**

**MG:** [Quick](https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work) is an entirely new product, AI-native from the ground up, with the idea that we just want to get AI in the hands of everyday employees — not just developers, but the legal teams and the HR teams and the finance teams and the marketing teams and the product teams and so we built it with that in mind.

We sat down with them and understood, “Hey, how come you don’t get value out of Copilot?”, and almost everyone you talk to says they don’t really get value out of Copilot, and it’s because it only looks at the data that they give it access to. They don’t really want to integrate into Salesforce, they don’t really want to integrate into Slack because you should be using Teams. They don’t really think about how you have permissions across everything, from data warehouse to unstructured data to all of your different data sources but if you’re an actual employee sitting at your desk, you need all of that data pulled together so that you can actually build workflows and get work done.

That’s what we built with Quick and it has grown like wildfire — every time we get it into a customer’s hands, it just explodes throughout the enterprise, because it actually makes their job easier, it actually makes them go faster, and they can actually get work done inside of that environment. So they tell us, “Hey, I hate that I have to jump out of Quick to go work in a word processor, or work in a spreadsheet, or work in a presentation”, so we will build those capabilities, but it’s not the point of them, it’s just because it’s the construct that eventually they want and so they’ll have those built in and I actually think it allows you to just stay in that AI-native environment and continue to work. It’s not the purpose of trying to go build productivity apps.

**You just sometimes need a spreadsheet.**

**MG:** Yeah, sometimes you just need a spreadsheet, and sometimes you want your workflow to actually — it’s actually a quite useful way to think about and calculate data, and you need it inside of the workflow that you’re building so we’ll make that available to customers, and we have teams building that. But it’s not the point. The point is, how do you think completely new about how AI changes how people work? And that’s really what we’re excited about with Quick, and it’s why customers love it so much.

**Matt Garman, I wish we had more time, this was a great conversation.**

**MG:** Thanks, Ben. Thanks for having me, appreciate it.

**Good luck with your keynote.**

**MG:** All right, thank you.

* * *

This Daily Update Interview is also available as a podcast. To receive it in your podcast player, [visit Stratechery](https://stratechery.passport.online/member).

The Daily Update is intended for a single recipient, but occasional forwarding is totally fine! If you would like to order multiple subscriptions for your team with a group discount (minimum 5), please contact me directly.

Thanks for being a supporter, and have a great day!

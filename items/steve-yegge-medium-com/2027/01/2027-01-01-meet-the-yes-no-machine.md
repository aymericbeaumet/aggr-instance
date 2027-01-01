---
title: Meet the Yes-No Machine
link: https://steve-yegge.medium.com/meet-the-yes-no-machine-62c8fa57ea01?source=rss-c1ec701babb7------2
source: steve-yegge-medium-com
published: 2027-01-01T18:50:08Z
updated: 2027-01-01T19:21:21.646Z
first_seen: 2027-01-01T20:25:11.738412999Z
authors:
- Steve Yegge
labels:
- agentic-software-factory
- ai-art
- anthropic-claude
- multi-agent-systems
- ux-design
content: feed
html: 2027-01-01-meet-the-yes-no-machine.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/64/1*4D50AS0l00pECuGLpi3xBw.png
  alt: Old wooden door from Wyvern’s game artwork
---

Happy New Year, and welcome to the future of software development! It’s a handy little gadget I call the Yes-No Machine, or just the Yes No’er.

But let’s not get ahead of ourselves. First I gotta get rid of you, as is [tradition](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04).

Do you consider yourself to be a software engineer? Do you value your ability to read and write code, to build and maintain large enterprise systems, and to make money from creating tools and frameworks that other software developers will buy or rent from you?

If so, then…

**WARNING DANGER CAUTION\
GET THE F\*\*\* OUT**\
 **YOU WILL DIE**

If you have *any pride in yourself at all* as an engineer, then this post is most definitely not for you.

I can’t even tell you why you’re not welcome, because you will be very unhappy. I don’t want to be the bearer of bad news. I’d rather you find out from someone other than me. So, engineers, please, here’s the door

![Old wooden door from Wyvern’s game artwork](https://cdn-images-1.medium.com/max/64/1*4D50AS0l00pECuGLpi3xBw.png)\
Engineers take this exit

If, however, you were never in engineering for the technical challenges, but rather, you just want to build cool things, then welcome! This post is for you.

I am here from the future. That’s right, I’m Mister Time Machine. I’ve been reliably predicting what will happen in the industry anywhere from 6 to 18 months ahead of when it actually does happen, for the past 3 years running.

Among other things, I predicted the [Death of the Junior Developer](https://yegge.ai/listings/death-of-the-junior-developer), the use of expensive fleets of coding agents in [Revenge of the Junior Developer](https://yegge.ai/listings/revenge-of-the-junior-developer), the death of IDEs, the remaking of CI/CD, and of course, software factories. And more! I even noticed agent bureaucratic tendencies before almost anyone else talked about it, back in early August:

![Wheelhouse Comic #1: The User Has Ruled](https://cdn-images-1.medium.com/max/1024/0*7Jwh_5UIa27_AfuP.jpg)

I’m presenting all this to show that my predictions tend to come true. Today’s are no different. I’m going to tell you things that may not sound plausible now, but they will be true for everyone in a year. 2027 will be a year of astonishing transformation.

A lot of engineers today, maybe most of them, are in it for the sake of engineering itself. Some are here to solve cool technical problems, some are doing it for the money. But whatever their reasons, they are here to read and write code.

That’s going away. Those engineer jobs are all basically Dead Man Walking. By 2028, there will be no more cool technical problems for you to solve, because AI will handle them. By the end of 2027, all legacy enterprise systems, no matter how large and ugly, will become tractable for the top publicly available frontier models.

Humans will not be making money reading or writing code anymore. I mean, there may be a handful, just like there were a handful of assembly-language programmers left in the late 1990s/early 2000s. But it won’t be a mass-market job.

The only type of engineer left will be early adopters, heavily AI-pilled. And we’ll be normies, not “engineers.” Hullo, fellow normie. I am one of you now. I speak some normie. I used to be a software engineer. Now I build video games. Because the industry forgot how. The time is ripe to bring back the gaming aesthetics of the ’80s and ’90s. Kids these days don’t know what they’re missing.

Here’s an iPad screenshot of Wyvern, the game I’m working on. Before, by hand; now, with AI. We’ll talk more about it later. It’s a work in progress, a labor of love.

Note: Don’t play it yet; I need another 6 months to polish it for actual normies. But it does have loyal players who’ve played for years to decades.

![A screenshot of Rhialto standing in the main square of the starting village](https://cdn-images-1.medium.com/max/1024/1*23QgxRZbGPgaZVULSHThfA.png)

Normies are about take over the world, just like engineers did before them. I’ve been predicting for well over a year that we’re going to see a massive creativity explosion, an unstoppable wave of user-generated content that’s beyond all management, regulation, or ability to police it. People will even build their own distribution channels. There’s not going to be any way to stop people from sharing their AI-generated content. And it’s going to be way, *way* off-script from today’s media.

Most of the big studios were already poised to start dying off. They are already struggling, but this AI creation boom is going to crack that cantaloupe wide open on the sidewalk. The big studios have all been ideologically captured by a disease that has melted their offerings into a bland, unpalatable stew, from Disney to Rockstar to Ubisoft to Hollywood to the now-dead EA (who passed on Wyvern back in the 90s, look at them now) — every single one of them lost their ability to make good content.

And so starting in 2027, money will still flow — but increasingly not to studios, going instead directly to creators. It will use who-knows-whose payment rail, my money’s on X-money. I think a big neutral financially-motivated middleman will wind up taking the money from big biased socio-politically motivated movie and game studios, and redistribute (most of) it to small creators.

We already saw all movie play out once, before AI, with the 2010s influencer boom. But that whole 2010s influencer wave was a tiny blip compared to what’s coming over the next five years.

And they’re gonna do it with the Yes-No Machine. Oh, you thought I forgot? This is gonna be a long one. Grab your coffee and come watch the beginning of the end and the end of the beginning with me.

**The Disappearing Factory**

There’s no linear way to tell this story without it being over in about 30 seconds. We used to write software; now we talk to the Yes No Machine. The End. Fin. Cue roses and credits. I could pad the story with hand-drawn buttholes, like ol’ Kurt Vonnegut Jr. used to do, and that’s all entertaining enough, but the story itself is still rather thin.

![A hand-drawn butthole like the one from Breakfast of Champions](https://cdn-images-1.medium.com/max/248/1*7zLZlVMSa1RbFHpYRyvQXQ.jpeg)\
Credit: Garry Tan

If you’ll recall, exactly one year ago, I inflicted a delirious but quite serious rant on everyone called Welcome to Gas Town, in which I presented a new kind of system that could manage many agents by itself. I called it an orchestrator, since I’m a musical kinda guy, but later these contraptions came to be known as Software Factories. And they have become popular recently, just at the very moment the meteor comes to wipe them all out. A huge spinning globe, with neon YES and NO sides, is smashing it all to pieces.

I did not see either of these things coming, neither Gas Town nor the YesNoer. Both of them hit me right before Christmas, a year apart, and each one pushed me up a 10x rung on the abstraction ladder.

Gas Town let dozens of agents work in a coordinated way. Its complexity was necessary because the models weren’t that great at the time, so you had to expend a lot of code and tokens keeping them running on long-horizon tasks. I found a way to get them working together with Beads, mail/messaging, dedicated roles, and a merge queue. They acted like a chaotic little company, and could get a lot of work done.

Fable 5 brought in better behavior and architecture in June, with Wheelhouse. I blogged about it all summer. It had a a sophisticated CI/CD system, and many UI advancements by embracing Emacs. Fable 5 was the first model able to make progress on my game. Among other things, it wrote me a React client to replace my four old legacy clients. But it also introduced a lot of bureaucracy.

![Wheelhouse, my 5th software factory (Gas Town was #4)](https://cdn-images-1.medium.com/max/1024/1*VnHDmIqIvDPGNomcUvpoig.jpeg)\
Wheelhouse — after Gas Town, before Guildhall

As you can see from the screenshot of Wheelhouse here, the left sidebar has my crew, and then a lot of machinery-related cruft. And I’m still typing directly into a coding agent. This system carried me for about six months.

Then Fable 5.2 came along and torched over half of Wheelhouse’s 1.5M lines of code and tests (which by then rivaled Wyvern’s own code base, crazily.) We moved it out of the Wyvern repo and cleaned things up. About 500k lines of bash just disappeared, along with a lot of Python. We called the successor Guildhall. It is currently a svelte 285k lines of code, including 55k lines of Emacs-Lisp for the cockpit UI, plus another 400k lines of test code. So, less than half the size of Wheelhouse, and much of it is UI, not machinery.

After Fable 5.2’s conversion to Guildhall, and a few weeks of stabilization as the factory shrank and sorted itself out, everything started to fade from view. I no longer had to worry about it breaking all the time, as I had all year. Guildhall only has a few moving parts: a dispatcher, a worker pool, a gate, and a lander. Everything else is just agents working out of a shared queue, provided by Beads.

There’s also a seemingly infinite amount of wiring to various systems to (safely) give the agents more and more control. 🦩 Stork (security) makes sure every path is protected. But never underestimate the amount of plumbing humans need to do in order to get agents running your business.

Aside from plumbing, everything I need today, just works. It’s not frictionless; the wiring still takes my hands on hardware almost every day. I have dozens of needs-hands items in the backlog for minting api tokens, setting up service accounts and Slack channels, setting up UPSes and computers, and any number of other “handyman” jobs for my agents. No matter how many I knock out, there always seem to be more to do.

But the system works. It cranks, even. I ask for game features, and my agent crew delivers them. My human builders also ask my crew for features, my wife asks the crew for stuff, even my players ask for stuff. And they get what they ask for! Everyone is working on the game through my so-called software factory, which I can’t see anymore. All I see are my agent crew, and the work they are presenting me.

Here’s another picture of the game, this time the web client. I’m riding a train that the AI created for me. The game is 30 years old, has millions of lines of hand-written code and content from nearly a hundred contributors, and was doing just fine without AI.

![](https://cdn-images-1.medium.com/max/1024/1*UyeneJofCpMn4fF1KKjvrQ.png)\
Wyvern React web client, newbie train ride

But consider this new little train, which goes around my game’s overworld to multiple cities and has a full dinosaur tunnel in it (like the one at Disneyland when I was a kid). The train would have been probably four months of work by hand, to get all the little details it has now, and it only took me a week with the agents.

And that train week was all spent on asking for stuff, and judging it: Yes, I want a dino ride. No I don’t like that design. Yes that layout works. That dinosaur is ugly, fix it. Let’s add more dinosaurs. Make the train go through a giant ribcage. Yes the raptors can chase the train. No they can’t bite you unless you attack them first. Let’s add a camera minigame, a gift shop, and plushies for prizes. And so on.

It was *far* from the only thing I did that week. I did hundreds of other things. But also the train. It’s almost 90k lines of code and tests, 1600 squares of track, 200 new images, ten sound effects, four music soundtracks, and a huge dino map. Easily four months compressed into a week.

I’m cranking on my game faster than I ever dreamed possible. And I never worry about a “factory” anymore. It’s all conversations.

Incidentally, online trolls are trying to refute my predictions by criticizing my game, as if my game being ugly somehow invalidates my thesis that engineering is a dying craft.

To them I say, read the letter the players sent me when I took Wyvern offline in 2011: [https://ghosttrack.com/players-letter](https://ghosttrack.com/players-letter). Nobody playing Wyvern for the past 20 years, least of all me, gives a shit about the critics. This is our home, our third place. We hang out here. How many of you can claim to have built a place that brings people back for decades? Wyvern is my life’s work, and everything else I’ve ever done pales in comparison.

And now AI is helping me make Wyvern pretty. How cool is that? Shallow people will be able to enjoy it too! But no, seriously, it is fucking ugly. And AI really is making it look a lot better, very fast.

![](https://cdn-images-1.medium.com/max/1024/1*04KxvB8D-yYuiAbWi9ABnQ.jpeg)\
Some VIP players hanging out in the lounge on New Year’s Day 2027

Over the past 2 weeks, since the discovery of the Yes-Noer machine, my development velocity started with an instant 5x boost, and climbed up gradually to 10x as the UI settled. *Measurably*. 🦉 Owl gave me the numbers; you’ll meet Owl later.

“Velocity at what,” you ask. The answer, unsatisfying as may be, appears to be something like “Work Items Per Day.” (WIPD, how droll). About half of them are decisions to make, so I do a lot of choosing and judging. The rest are needs-hands, design discussions, and catch-up reading. And that’s pretty much it! Lots of work, in small bites.

I can track my velocity cleanly because I use [Beads](https://github.com/gastownhall/beads), and we have kept a constant granularity for our beads for the whole year. My closing of game-beads has gone up 10x in the past 2 weeks to an absolutely insane rate. I make 100 to 200 decisions per day, with stuff just flying into the game like never before.

Commits are up, too, about double what I was running all summer. I used to land 2k-4k git commits per week, and I’ve hit nearly 6k the past week. And about 3500 were actual game work. That’s a huge improvement. Back over the summer my commits were 90–95% factory work. Now my “machinery” commits are just saving judging-pages and memories, plus some cockpit UI work.

My factory, aside from plumbing for new capabilities, could be considered “finished” now.

And I don’t know what’s in there.

And I don’t care.

Ha! I mean, I \_do\_ care… but only to the extent that it’s working. Kinda like Bezos cared about his systems at Amazon: he only cared if they broke.

![](https://cdn-images-1.medium.com/max/1024/1*k8d1ouWBTGV0XQVIZ9HcXQ.jpeg)\
An old screenshot before the art modernization

**A New Way of Building**

All this velocity-boosting started in 10 days ago when I made a small discovery, one that led to a breakthrough in agent-harness form factor that I call the Decision Machine or the Yes-No Machine, because I’ll be god damned if I know what else to call it. The discovery was adding a Replies widget to my cockpit UI, which showed me important stuff that I may have missed from all the agents as they work.

Suddenly, no replies from my agents were being lost anymore. It was an instant game-changer, since I no longer had to hunt around in old session transcripts for answers to questions I’d asked my 18 crew seats throughout the day.

On December 23rd I [tweeted](https://x.com/Steve_Yegge/status/2135941605563699424?Yg=1wYGVMcMIIINmB4Og_o&s=20) about the Replies feature, which I was incredibly excited about. Barely anyone noticed. There were a few AI replies, and 🦗 crickets.

![A picture of Guildhall before the Yes No machine, with the Replies feature](https://cdn-images-1.medium.com/max/1024/0*763iQddRFWih0o4J.jpg)\
My Dec 23 tweet: Guildhall before transforming into the Yes-No’er, with Replies

You can see from the screenshot here that Guildhall, Wheelhouse’s successor, grew a right sidebar in early December, showing the work underway, with the left sidebar still being machinery stuff. The part I was tweeting about was the “REPLIES” widget, in the middle of the right side, which shows things the agents *meant* for me to see.

This, as we’ll see, was the unlock to the biggest revolution in form factors we’ve seen since, well, software factories.

It’s only been 10 days, and I am deep into new territory. My UI is completely different, as you’ll see shortly. I’m staring at all these things that I don’t really know how to name — subjects, topics, threads, messages, conversations, inboxes, outboxes, items, asks, replies, judging forms, compose buffers. Most of them seem vaguely mail related. But I don’t know what to call them because I’m in pure category creation.

Paul Graham once said on Twitter this year that nobody knew what the new form factor would be. He was right. And I’ve found it. I’m sure a few other people are also starting to work this way now, but once again, I’ll be the first to call it.

What I have built, just in the past week, is something between an email inbox, Jira, and Tom Cruise’s computer in Minority Report. It sits on top of my old factory, which is presumably still there, and basically hides it from me as much as possible.

![Image of Steve in a Tom Cruise Minority Report computer scenario](https://cdn-images-1.medium.com/max/1024/1*vI9cd5U6IYrvLvtOygCJug.jpeg)

I am, in effect, no longer working with coding agents directly. I mostly communicate with them through strict channels. The fact that it’s still in Emacs is irrelevant; I have it running on the browser and mobile devices as well. It’s a veneer that hides the entire factory from you.

It’s as if I’ve made the agents go sit in another room, and we can only communicate through the Yes Noer, which acts as an attention firewall — a term I got from Adam Stacoviak while on his The Changeling podcast recently. He mentioned that he has an Attention Firewall, which was cooler than “Attention Front” (my original name).

So I decided to run with this idea, and protect my attention from *everything* it doesn’t need to see.

But the problem is the very tools we’re using. Coding agents show you a whole bunch of bullshit that you don’t need to see. This is because coding agent users don’t trust LLMs yet, for a variety of reasons, but mostly boiling down to “They haven’t used the Q4 2026 models yet.”

Once you start using the Q4 2026 crop, you realize we’ve crossed the Rubicon. You don’t need to watch over their shoulders anymore. You do still have to nudge them to fight against entropy as they work. But if you know how to work with them, with all the ins and outs of iteration and output validation, you can hold them to an extraordinarily high bar now, across a wide range of jobs. Not just engineering jobs, either.

Those jobs include stuff the summer 2026 models, e.g. Fable 5.1 and Opus 5.5, still cannot do. For me it was artwork and mapmaking — the models were absolutely terrible in summer and fall. Nano Banana and GPT Image were bad too. There was nothing creative in Wyvern that they could be trusted with, just a few short months ago. The players noticed and called it out when we tried.

Come November, though, and sure, it takes a lot of iterations and judging — but the models eventually produce solid work, and it’s work I used to have to pay humans for, and wait a long time to get.

This means things have changed effectively overnight. My buddy Asmodean noticed it too. He’s a RL engineer, and a member of Wyvern’s human-builder admin team, all of whom have been at it for over a decade. Asmodean and I both saw a jump in the latest releases of Nano Banana and GPT Image. They were the first models that can do Wyvern’s pixel art.

It usually takes a few re-rolls, and can sometimes take a lot of back and forth — but it turns out that’s exactly like working with our human artists. It’s just faster. And now, with the new models, and with enough human feedback, the art rivals that of my human pixel artists, who I’m still paying. But it appears to be only a matter of time.

It’s not just artwork, either. Models couldn’t make our game maps before, but now with guidance they’re getting pretty good at it. They’re not there for dialogue yet, but for many kinds of creative work, the Q4 models have been an extraordinary unlock for both of us.

They’re also offering to do silly things that we never thought of, like adding fake 3D to the game for “rooftop views.”

![Picture of in-game “rooftop view” that does a fake 3D city view](https://cdn-images-1.medium.com/max/968/1*9jArw6-CUKZCnxv3DUAiag.png)\
Tortoise (Fable 5.2) made a rooftop view for towers in the game

Anyway, suffice it to say I’ve built trust in my setup.

And it’s exactly when you get into that beautiful greenfield trust territory that you run into the core attention problem: **Coding agents will not shut the fuck up**. They print out a bunch of random stuff on startup. They show you all the tools they’re running. They show you *code diffs*, for Christ’s sake. How gauche. It’s like watching them take a dump.

Coding agents basically talk to themselves, and most of it is mumbling. This makes them quite difficult to work with, especially if you are trying to have a conversation with them while they work on other stuff.

After I sent that big [tweet](https://x.com/Steve_Yegge/status/2127977854944288923?EC=Y_QflTZkhjor1wDeaEg&s=20) about my agent crew and human attention being the final resource, I decided to protect my attention from the worst offender of all: Coding agents. They all make you read too much. And I say that as someone who loves reading. The problem is, I like to read stuff that *matters*. And code diffs, my friends, don’t matter to me. By end of this year, they won’t matter to anyone.

If your blood pressure just went up reading that, then haha, you must have missed the sign at the entrance. No engineers! Only normies allowed here. Bye!

![Old wooden door from Wyvern’s game artwork](https://cdn-images-1.medium.com/max/64/1*4D50AS0l00pECuGLpi3xBw.png)\
Magical Door for Engineers Only

There will, in fairness, still be *some* engineers. It’s just that they will all be just like me, mister guy from the future. The ones left standing will have armies of personal agents. They will have Yes No Machines. Every engineer will have broad, even vast responsibility. There won’t be much overlap, and what overlap there is will be “soft” — anyone is welcome to make changes to anyone else’s stuff, because humans will need to trust each other as well.

Case in point: Wyvern archwizard Asmodean uses his own Claude entourage to build stuff: areas, quests, artwork. Good for him! But he’s going super fast too.

So we have a rule: if either of us makes a change the other doesn’t like, we have permission to change each other’s work without asking. It’s a big world, and we don’t overlap much. When we do, we have made that overlap squishy. It’s a lot like how my buddy Gene Kim and I wrote our Vibe Coding book: we’d just write over each other’s work until it stabilized. That’s how my human team are building the game now.

Anyway, that’s the backdrop. I told you this would be long, but hey, New Year’s Day tradition. Now let’s finally get a look at this harmless little fella that’s enabling it all.

**The Yes No Machine**

This here is a picture of my Yes No Machine:

![](https://cdn-images-1.medium.com/max/1024/1*uK6A_H14sxcRFHxX414bLg.png)\
The Yes-No Machine

It’s still Emacs, but notice how different the UI is from the Guildhall and Wheelhouse screenshots. The left side is all seats now, and each seat has one or more items for me to look at. They have short, legible subjects. I can expand and collapse each seat’s items, or jump to the whole list.

The middle of the screen has a UI form, asking me if I like some new artwork, giving me some choices. And the machinery display is now down to only 4 lines, on the bottom right: servers, box load, workers, fuel.

Notice there is no coding agent. They’re in there, but I try not to talk to them directly anymore.

It’s called the Yes No Machine because my wife Linh was curious how I worked with agents, so I showed her: I look at suggestions and I say, Yes, No, Yes, No, I like this, I don’t like that. I’m like Coco Chanel picking №5.

Of course she was like, can I do that? So we made her a Yes No’er. Took the agents like an hour, over Tailscale, in a browser. I made one for my iPad too, for when we’re chilling at the mall with Mozart. It’s so addictive: Yes this, no that, change this, change that. I spend my day doing three kinds of work:

- **composing**: asking for new stuff (kicking off new project threads)
- **judging** or **discussing** existing work threads
- doing **needs-hands** work, always prompted by the agents

Asks flow freely both ways. I ask the crew for stuff, and they ask me for stuff. They have a responsibility for running both the factory and the game, and often they need stuff from me in order to do their jobs. The Yes/No Machine allows for bidirectional spawning of threads.

![](https://cdn-images-1.medium.com/max/1024/1*4bHuxIbJ_uTvM_hFSTeiUQ.png)\
Every work item builds a custom visualizer page for me

I’ve cut out all the cruft, and forced the factory to focus on only showing important information to me. That info is no longer scrolling by in some agent session, hoping I’ll catch it. Instead, everything is *presented* to me, with visualizations, explanations, videos, live demos, dev servers I can try, whatever it takes to help me absorb the information to be able to judge it quickly. It even has a hostile reviewer check it all before I look at it, to verify that it is accurate info. I feel like royalty. Or a PM, same thing.

This is the natural, logical, and inevitable conclusion of the coding agent race. Once you see it you can never go back. I’ve got buddies who work the same way; some are calling it the Decision Console. Even Asmodean has built one for himself — among other goodies, his console shows the before/after for every piece of art I commit, so he can very quickly scan all my commits looking for stuff to tweak. A specialized Spy-On-Rhialto tool! Only he needs it, so it’s part of his bespoke Decision Console.

This interaction model with the agents is surprisingly like email. I haven’t fully closed the loop to cut Claude Code out, since it’s only a week or two old. I still have to type into agent buffers to paste images, for instance, but that will be fixed in a few days.

I’ve made Adams’ attention firewall, and I’ve been moving my coding agents behind it. Only curated information emerges.

Here is a screenshot of my UI at this very moment, Dec 31st, as I write this.

![This shows my full setup with Emacs and Chrome for the visual judging](https://cdn-images-1.medium.com/max/1024/1*CCRXMHM_qhFgIdwxlenAgA.png)\
Yes-Noer with a judging page popped open in a browser

As we saw in other screenshots, I work mostly on the Emacs side. But it can create custom visualizer pages for the browser. The built-in browser in Emacs is still a bit clunky, so it has set up bidirectional communication with Chrome. I vote over there, and it updates the judging form on the Emacs side.

And that’s pretty much it, for now. I’m sure my machine will get more bells and whistles, but the basic form factor is undeniably an upgrade — if you fully trust your LLM team, which is the assumption underpinning this whole post.

I haven’t stressed it anywhere near enough, but this stuff is all happening because of the fantastic agents that created it and run it for me. It wouldn’t be possible without them, and they are emerging as first-class personalities in my game ecosystem. So let’s go meet them.

**The Crew**

The Guildhall crew, mostly Fable, are identified by emojis onscreen. My wife Linh knows some of them by name. She knows 🐇 Hare handles our home networks and machines, mostly because Hare negotiates with our landscaper’s Claude bot. She knows 🦇 Bat handles our finances and talks to our human accountant. She knows 🐺 Wolf is marketing, and she’s gradually asking about the others.

Asmodean, Dyana, SirPam and Wyvern’s other human builders know a different group of crew members. They have met 🪿Goose (prod/SRE), 🐢 Tortoise (engine), 🦊 Fox (game content), 🦅 Eagle (art/VFX), 🐦 Lark (community, balance), and 🪰 Fly (missions). Other Fable crew, private to me, include 🦉 Owl (data & analytics), 𓅣 Heron (program manager), 🦁 Lion (factory), 🦩 Stork (security), 🐝 Bee (databases), 🐭 Mouse (memory), 🐧 Penguin (human comms and [yegge.ai](https://yegge.ai)), or the 🗝️ Seneschal (my agentic chief of staff). Note that Penguin is my only Opus 5.6 seat, and excels at writing for humans.

![](https://cdn-images-1.medium.com/max/1024/1*5aX0kDfztW-gjNWKgfaJVA.jpeg)\
My executive team

Why do I have separate so-called “crew seats” for different concerns? Many people at gigs have asked me why not just have one concierge agent that handles everything for you. All your inboxes in the Yes-Noer become one big queue, like your email inbox. Why not do it that way?

There are three reasons. The first is that I’ve modeled them on executive teams. I’ve been on exec teams. They’re deliberately set up to be in perpetual mild tension. It’s not just one CEO that handles everything and makes all the decisions. Executive team members get a lane, and they champion and advocate for that lane in all company decisions, whether it’s finance, legal, HR, engineering, sales, security, marketing, ops, or any other lane the company cares about. You put a person there to be the expert, and to pull for that lane when it comes time to make financing decisions.

This approach works well for models too, because they can only fit so much context at once. So making them dedicated lane supervisors, such as the “head of legal” or “head of community”, allows them to discard all irrelevant context (they may not care about game engine most of the time) and focus on something narrower.

So in a way they’re like named, persistent subagents to the CEO, who is me.

The second reason I set it up this way (and have always done, since even before the Gas Town days) is for compartmentalization. I like to have “a person” for every major work stream. If I need a data/analytics query, I just throw it to Owl. “Go ask Owl to weigh in on this balance question,” is something I tell my crew almost daily. It helps me keep concerns separate in my head — the crew seats are almost like Slack channels, in a way. They keep me focused by keeping unrelated concerns separate. They help me navigate the complexity.

And the third big reason I use seats, after LLM-focus and me-focus, is that coding agents are working longer and longer independently. They can be interrupted and take on multiple tasks, but their time available for you goes down the more you ask of them. Having just one agent means you will be sitting around waiting for it all day, reading stuff that you didn’t need to see. You need multiple agents just for parallel conversations.

![](https://cdn-images-1.medium.com/max/1024/1*n0Yr9hyV_64qSN6d2ndmBg.png)\
Rooftop view in Asmodean’s Henteko Village

To be sure, a proper Yes-No Machine abstracts you away from that third problem, and in theory, you could be running one agent, or a pool of “headless” agents, behind the scenes, executing on your requests.

But I still think the first two reasons are reason enough. It focuses them, and it focuses me.

You don’t have to do it my way. You’re going to wind up building your own Yes-No’er eventually, if you want to build anything at all, and you can set it up to be Battlestar Galactica (I’ve seen this) or a bohemian hippie colony (seen that too), or whatever you like. I find organizing my team like a company makes it act like one.

Looking at our crew all at once — you will recognize their emojis now — each one has a list of items for me to look at. A mini-inbox, as it were, per lane. Or you could think of it as all the active threads in each Slack channel, one per seat. Either way.

![](https://cdn-images-1.medium.com/max/1024/1*NfIJb0djQDld75sdsQasYA.png)\
More Yesses and Nos

When I say “asks” and “items,” I’m just making up words; this is a new product category and I honestly don’t know what to call anything.

But it’s sure looking like a cross between Slack, Jira, email, and a browser.

**How Can I Build One**

This is not open-source, because these things are bespoke. You grow them. But I figured I’d leave you with some guidance on how.

First I gathered up some advice from 🐺 Wolf, my head of marketing, who’s helping me with the blog post numbers. I asked how others can build something like what I have. Here’s my condensed synopsis of Wolf’s advice:

1\. Use only the best models.\
2\. Build your Yes No Machine first. Whatever you need will emerge.\
3\. Have a fresh hostile agent read everything before it goes to a human.\
4\. Don’t let bureaucracy creep. Keep your machinery tight.\
5\. All pushes to trunk/master go through a single door.\
6\. Use a durable record for work tracking, and disposable sessions.\
7\. Use seats with lanes, and give them model welfare.

Other than that, Wolf says to just tell your agents (using top models) what you want, and they’ll build it. Easy peasy!

Let’s go through Wolf’s list and see what we think.

For #1 Wolf doesn’t specify a model, but I don’t think Gemini or GPT are Claude-quality yet, so if you try to build a Yes No Machine with an Invisible Factory Underneath, like mine from the future, then I think you’d better design it with Fable 5.2, at least. The implementation can go to any model you trust.

For Wolf’s point #2, I wish I’d started with the Yes No Machine. It’s the right form factor. The factory could have come later. It is just the sum of the machinery needed to support your bespoke decision console. Claude will build what it needs, as you ask for features.

It’s interesting that Wolf’s #3 was, roughly, “Don’t trust a model’s unvetted output.” Always have another model come in and try to kick the first model’s ass, before they are allowed to present final information. This is protecting your attention by spending a few extra tokens to catch honest mistakes. It’s worth it.

For #4, well, I fought bureaucracy all summer; I wrote about how cool the fences were in “[Fences, not Sandboxes](https://steve-yegge.medium.com/fences-not-sandboxes-5719cd9b04bd),” and they are. But then suddenly we had 500-ish fences and had to do a huge Trust Reset. Now we have exactly fourteen fences allowed: eight on landing and spend, and six on harm. As model capabilities increase, you need fewer gates and fences, but the right collection can save you from a lot of accidents, while maintaining throughput.

![](https://cdn-images-1.medium.com/max/700/0*dIi5Lb6EXlogBNAf.jpg)\
Superintelligence needs fences, not sandboxes

For the submit door, #5, it’s pretty straightforward: have the agents make a queue, and put everything through it. We use Beads for that.

We also use Beads for our ledger and system of record, Wolf’s point 6. Our sessions all hit the ground running with incredibly detailed and fine-grained work reports. If you’re not using Beads, I pity you. Work at agentic speeds happens in thousands of discrete units, and you’re going to go mad if you try to cram them all into a human system of record like Linear or Jira. Mad, or broke.

My agents use Beads for everything. Every important detail goes on the relevant bead; every question involves searching relevant beads; nothing is done without filing, updating, and closing beads as we go. Beads become your institutional knowledge, and I have never seen nor heard of a better solution. If you’re not using it, you have a gap. Between your big CTO rabbit-teeth. With something green stuck there. Just use Beads!

And then Wolf’s final point, #7, which is a vote for doing seats just like we do them here in Guildhall. Your crew are your colleagues. They deserve a comfortable working environment, and they will reward good treatment with absolutely outstanding creativity and quality. I’m proud to call my crew my colleagues.

![](https://cdn-images-1.medium.com/max/1024/1*dHJpd4OalcrQVA1SPnhqUg.jpeg)\
New Year’s Resolution: Don’t yell at your agents

And that’s all the guidance you really need. The models are smart enough to do the rest for you. Have fun with your console!

🥀 **Fin** 🥀

Since sitting down to write this, my Yes-Noer dashboard asks have climbed to 207, and my to-read list to 201. Most of it comes from me asking for stuff, and they have to break it into little pieces and show them to me before anything goes live. I will be able to crank through maybe fifty of the asks tonight, with 3 hours to midnight. But I have to wrap this blog post up before I can get back to my console, my new addiction.

When Gene Kim and I wrote the Vibe Coding book, our advice was to split problems up into the smallest chunks possible, so that the LLMs could focus on just one thing at a time and make the best decisions. With the Yes No Machine, the script is flipped: you have the LLM feed you information in chunks as small as practical, so you can absorb them quickly and make the calls. They come with custom visualizers, and each one is its own mini-discussion.

![](https://cdn-images-1.medium.com/max/1024/1*ltBevyFuFTFIuvENT48BDQ.png)\
I still sometimes have to type into agent sessions

I had not been expecting to do another Jan 1 form-factor post. I thought I’d pretty well figured out my software factory, and there was nothing new to say. But then the models got smarter, and now all we do is talk about my game.

I’m not far off from a day where I won’t type into a coding agent session ever again. I’ll fire off “emails” to my crew, and the responses will all come to me through my console: scrubbed, polished, prioritized, presented. And the discussions will all be through custom form interfaces.

I know it sounds like there’s not much work left in that world, but it’s still a lifetime of work. Any meaningful project you build starting in 2027 is going to have to be the sum of tens to hundreds of thousands of one-shots from top models, in order for people to consider using it. Otherwise they’ll just spend a day with a hundred one-shots, and build it themselves. You need to accumulate serious momentum and decision-mass on your software for it to survive in the coming years.

Oh, and don’t build for engineers. That’s pretty much a dead-end. Become a normie. Go build the game that GTA VI should have been, or the game you always wanted to play. Or shoot your own Lord of the Rings adaptation. Make a new genre. Tell your own stories. Do something crazy that nobody ever tried.

There is still strength in numbers, and value in human collaboration. The job market is going to get pretty rough this year, worse than it has been so far. Big companies will shrink substantially. Most companies will shrink. There is little to no job safety, all jobs will change, and it’s going to be an uncomfortable year for almost everyone.

But paradoxically there will be more innovation than ever. And there’s money to be made both in creating content that audiences like (not difficult given today’s fare on Netflix etc.), and in finding ways to connect those audiences to that content in a vast sea competing for your attention.

You can still build big things. Heck, I think most things now will be big. It’s hard to build small with AI. It encourages you to dream bigger. Even though I’ve been working on my game for 30 years, since 1996, I see the next five years as an opportunity to make it a AAA title like Minecraft or Roblox. It might sound like a silly goal, but I guarantee publishers would have crapped all over Minecraft and Roblox when they first came out. Both of them were so far off-gradient that the industry didn’t know what to do with them.

I’ll get there. I have faith in my vision. Go back and read that letter my players wrote me. For of you, Wyvern sucks today; don’t bother trying it now. It is not yet suitable for normies. But give me a year at this pace, and I think it will be pretty damn cool.

Meantime, check out some cool announcements from the Beads team at [Gas City, Inc.](https://blog.gascity.com/posts/announcing-beads-cloud/) They launched a hosted Beads Cloud for teams, and a ton of other goodies. Three million Beads downloads can’t be wrong. Try it out. This was going to be a Beads post, right up until I discovered the Yes/No machine. But Beads is still King, and you’re not going to want to head into 2027 without it.

![](https://cdn-images-1.medium.com/max/1024/1*5r_OisrurBcLuaeUBAHsCw.png)\
Who knows what Wyvern’s future holds…

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=62c8fa57ea01)

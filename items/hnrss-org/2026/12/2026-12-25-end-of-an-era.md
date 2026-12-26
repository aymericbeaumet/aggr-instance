---
title: End of an Era
link: https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era
source: hnrss-org
published: 2026-12-25T21:29:57Z
updated: 2026-12-25T21:29:57Z
first_seen: 2026-12-26T09:00:14.127547398Z
authors:
- czottmann
content: extracted
html: 2026-12-25-end-of-an-era.html
remote_preview:
  url: https://www.highcaffeinecontent.com/images/HCC_logo_256x160.jpg
---

Traditionally over the holiday season I tend to take some time out and catch up on all the games I missed during the year. Usually it's a time to relax, get in some Farming Simulator, take a gander at the Game Awards winners du jour.

This year, however, I'm mourning the end of software as we know it.

## Intro

All throughout the year I've been watching agent-driven-development grow from a nice-to-have accelerator to an unstoppable force. I wrote about my first real experiences with Codex [back in March](https://highcaffeinecontent.com/blog/20260301-A-Month-With-OpenAIs-Codex), in a blog post that now seems quaint, using it for traditional apps and a little bit of porting work. Every month it was getting better, and tasks that it struggled with one month were trivial only weeks later.

Towards the end of September we got a new wave of model releases from Anthropic and OpenAI, including the GPT-6 family of models. Just another cycle, so I thought.

But then, software started to break.

We started to see it with a sudden rise of game decompiles/recompiles — porting large titles to platforms they weren't written for. Suddenly you could play native versions of Nintendo Switch games, like Tears of the Kingdom, on Macs and iPads. A Grand Theft Auto V port for iPad. Classic games were being resurrected with modern features, unofficially. People were playing the brand-new Switch-2-exclusive Ocarina of Time on Mac *on launch day*.

Then, we started to see the same start to happen with operating systems and emulators. iOS was booted on a custom kernel, and then the floodgates opened to running modern and legacy versions of iOS on non-Apple hardware like Android phones, and even Nintendo devices like the Switch and 3DS. macOS on Android tablets, and then on Raspberry Pi. At first, these ports were slow and broken. Rapidly they started getting fixes and features, accelerated graphics drivers, and more.

Encryption started to fall; FairPlay, the cornerstone of the App Store's encryption model, was suddenly trivial to defeat. Once something that required a jailbroken iOS device, now it's a thing you can just do right on your desktop in seconds.

These results were reflected throughout the industry, in every field. It seemed clear that very little, software-wise, was now impossible to the current generation of models, given enough time.

## Emulation Station

After getting [Broadcasts 4](https://apps.apple.com/us/app/broadcasts/id1469995354) and all my other apps out the door for iOS 27 and iPhone Duo, all still majority-hand-written apps, it gave me much-needed breathing room to reflect and experiment. I moved from GPT-6 Astra to GPT-6.1 Sol as my daily workhorse model, as it went a long way with the usage quotas on the lower end of OpenAI's subscription pricing, and I wanted to experiment with some gnarly projects.

I set about a full from-scratch [qemu-ios](https://github.com/samhenrigold/qemu-ios) (did you know you could emulate a bunch of early iOS versions now? I didn't!) emulation of iPhone 5. If anything could be emulated now, why not make some progress with iOS? Within a day, I had an iPhone 5 emulation core that could install and boot iOS 6 from the original firmware files, reusing qemu-ios's accelerated 3D graphics support. Day by day, I added more OSes, all the way up to iOS 10.3.4, the maximum supported by the iPhone 5. These are the kinds of projects that traditionally would have taken an incredible developer years of intense reverse-engineering effort, well beyond my skill level. Codex was handling a new one every day. Trivial. It dug into and debugged kernel and private frameworks and incredibly-complex bundles of proprietary code like it were a fully-documented open-source project, doing deep analysis and fixing of visual bugs and hitches and broken aspects of the OS.

![iPhone-5-in-qemu-running-all-OSes](https://hccdata.s3.amazonaws.com/blog/20261224-iPhone.jpg)

Not stopping there, I had Sol implement the iPhone 5's Qualcomm cellular modem so I could make calls, receive SMSes and handle GPS location updates. Camera too, with host device camera pass-through, so I could take photos and record videos using the camera attached to my Mac. And when there was nothing left to do on iPhone 5, I had it build support for all the corresponding iPad models and their firmwares.

All of this, never-before-emulated.

![iPad-4-in-qemu-running-all-OSes](https://hccdata.s3.amazonaws.com/blog/20261224-iPad.jpg)

Then I tried something else that's never been emulated before, Windows Phone. At this point I was feeling pretty confident about Sol's abilities through Codex, so I told it to go out and find the Lumia 800 firmware and build an emulator that can boot it. I no longer felt like I had to provide it anything to start with, because it could just find it for itself. And find it, it did.

![Lumia-800-emulator](https://hccdata.s3.amazonaws.com/blog/20261224-wp.jpg)

Not only did it build an emulator, but it built a way to provision the VM for development, compile Windows Phone Silverlight app projects on macOS, package them as XAP, and deploy them into the VM.

The distractions were coming thick and fast at this point. I started work on [an iPhone 6 and 6 Plus emulator](https://hccdata.s3.amazonaws.com/blog/20261224-iphone6.jpg), which eventually could boot all the way to iOS 11. But I wanted to try my hand at games…

## Sol

Like many of us who grew up on Macs in the 90s, SimCity 2000 was a seminal part of the formative years of my childhood. Running it today, however, isn't a fun experience. And I wanted to play it on iPad, which is an ideal platform for a city game you noodle around in. Handed the disk images of the original Macintosh version of SimCity, and a goal that said something along the lines of 'bring this to iPad and make scrolling and zoom native and smooth', that's exactly what Sol did. It figured out how to decompile it using the tools available on my Mac, and within *20 minutes* it had a real SC2K city map running in a Swift-based engine of its own. Feature by feature, screen by screen, it dutifully ported every last aspect of the game to Swift, 1:1. Sound, music, animation, animated credits screen — the lot. I even started to have it design and integrate new pieces of era-appropriate UI to make the iPad experience better, like a new open/save panel with thumbnails of the saved cities.

![SimCity-with-open-panel](https://hccdata.s3.amazonaws.com/blog/20261224-cityopenpanel.jpg)

The classic SimCity 2000 art style still looks great but I soon wanted to see how feasible it would be to add new tiles and features to the game, so I started Sol off on an adventure to build an asset creation pipeline. Number one rule: no AI-generated images. Imagegen sucks, we know it sucks, and it's just not reliable or consistent enough to build a game around. So that started a multi-day process of Sol figuring out something that would work for me at an acceptable quality level, using Python to draw pixel art. At some point Blender got involved, and we started making lowpoly assets.

![Nice-3D-renders-of-firestation-policestation-hospital](https://hccdata.s3.amazonaws.com/blog/20261224-scblender.jpg)

Over the course of the next week we worked our way through a good chunk of all the buildings in the game, tweaking and improving with each. Because every asset was now a fully-3D Blender scene, we could return to it later and tweak it, or fix geometry or scale, with later knowledge.

![SimCity-town-with-high-res-graphics](https://hccdata.s3.amazonaws.com/blog/20261224-sctown.jpg)

However, the more time I invested in this, the more I started to wonder why I was working on somebody else's game. A throwaway project that I could never really release. If Sol was now this good at both pixel art and making 3D models with Blender, I should work on something new.

I started [working](https://mastodon.social/@stroughtonsmith/117679597168974046) on a [variety](https://mastodon.social/@stroughtonsmith/117707127121706578) of [projects](https://mastodon.social/@stroughtonsmith/117711148282549218) that had been on my shelf since I was using Unity back in 2013. I also now had a cross-compiling pipeline to build and deploy Swift-written games for Windows, Android and Meta Quest. I even tackled some things-I-always-wished-existed side projects, like [porting Alien Isolation to run natively on Apple Vision Pro](https://mastodon.social/@stroughtonsmith/117729074081416820) with full high-res VR support. Anything was possible with software now, of course. I could build all the things I always wanted — it couldn't get any better than this?

## Astra

It got better than this. GPT-6.3 Astra hit like an atomic bomb in December, on my birthday no less. It is OpenAI's first killer model offering for game dev, and it's really hard to describe the profound step-change to a lay person. So I'll illustrate it with screenshots of the projects I was building, *two or three at a time per day*, for the two weeks it's been out there. Some yes, imitating and learning from popular games and styles. Others, from-scratch. All building up a shared bundle of high-end rendering features that I can apply to new projects.

![https://hccdata.s3.amazonaws.com/blog/20261224-citygame.jpg](https://hccdata.s3.amazonaws.com/blog/20261224-citygame.jpg) ![Four-games-space-adventure-to-dark-souls-to-marvel-rivals](https://hccdata.s3.amazonaws.com/blog/20261224-Quad1.jpeg) ![Pirate-ship-to-Zelda-style-worlds-to-a-kart-game](https://hccdata.s3.amazonaws.com/blog/20261224-Quad2.jpeg) ![Anime-open-world-to-realistic-colosseum-to-mario-rabbids-style-game](https://hccdata.s3.amazonaws.com/blog/20261224-Quad3.jpeg)

All of these were written in Swift, with a bespoke DirectX 12 renderer, running in realtime 4K60 on my gaming PC's RTX 3080 Ti. Fully-playable experiences (some even 'complete' games). Singleplayer, multiplayer. They use no third-party assets. They use no third-party game engine. No Blender. No third-party code or dependencies of any kind. Absolutely no imagegen. Every single project an Xcode project (with Swift's warnings-as-errors on) that I can build and run for any platform. For every project, Astra was allowed do its research and find the reference material it needs — screenshots, videos, blog posts. From Nintendo-style to photorealistic and everything in between. Very few of them had more than an hour of work put into them. From tiny constrained levels to vast seamless open worlds. With every demo I was pushing my renderer further and further into what I see and expect from triple-A games.

And why Swift? There aren't many options for modern memory-safe programming that hit all the platforms I want to target — it's either Swift, or Rust, and I can't imagine ever wanting to read Rust code if I ever do have to dive in and take over any of these codebases. Swift's a nice language, has native support across Apple's platforms and tooling, supports C and C++ interop, and now it can be [ported to anything](https://mastodon.social/@stroughtonsmith/117721631999451477) it seems like an obvious choice.

[![Watch Stargate demo on YouTube](https://hccdata.s3.amazonaws.com/blog/20261224-sg.jpg)](https://www.youtube.com/watch?v=EsTEag0_j7E) [![Watch T-Rex Breakout demo on YouTube](https://hccdata.s3.amazonaws.com/blog/20261224-jp.jpg)](https://www.youtube.com/watch?v=3ncv_M_D2t0)

Who hasn't yearned for that hypothetical Alien-Isolation-style Jurassic Park horror game, or that Stargate galaxy-exploring game, that never came to be? If these are the kinds of things I, with little gamedev experience and a tiny bit of taste, can build in mere hours, what does a project that's been worked on by a team of experts for a year or more look like? How do you even scope what is possible, now? The western game dev industry, traditionally very anti-AI and pro-human-creativity, is clearly in for a reckoning. If they shun AI tools, as they are free to do, they are handing a *massive* advantage to developers from countries with fewer qualms about this stuff, and in a marketplace where longstanding companies and industry darlings are dropping like flies. I am unconvinced that players are going to hold the line on this, especially as bigger and better games start appearing — [some of the top selling games](https://store.steampowered.com/app/5246700/Defilade/) on Steam this past week have been written with heavy AI assistance.

### "Make No Mistakes", The Era of Abundance

With the full context of the year that has now passed, I am now fully convinced of a few things, so I shall state them firmly and with conviction:

- Traditional IDEs, where you type code and compile programs, are over. This has massive implications for Apple's dev tools strategy; if the next Xcode isn't an agentic harness driven by a frontier-level coding model, it might just be gameover. Xcode is no longer the place I go when I want to develop something, it's Codex. And when I'm in Codex, it really doesn't matter what the target platform is — I can do any of them or all of them
- Middleware is over. Game engines, SDK abstractions, cross-platform toolkits, 'simplified' UI frameworks like SwiftUI — they are built for a world that no longer exists. Agentic models thrive on complexity. What would really benefit development going forward is not APIs with oven mitts on that can fit on a keynote slide, it's access to deeper, more-complex, traditionally-private layers of the OS. The models already are chewing through this stuff with ease, and breaking changes are trivial for them to find and fix, so it might be time to formalize that arrangement
- There are no moats. Anything can be ported to anything, remixed, changed, replicated, in any language. From kernel code to triple-A games. If somebody wants to take your app and rewrite it to run on their platform of choice, there is absolutely nothing you can do, technically, to stop it. Platform-exclusivity no longer. You'd better get there first
- I don't know how "Open Source" survives this shift. We see maintainers fighting a losing battle on every front, no matter whether they accept or reject agent-driven development. What joy is there to be had spending ten years meticulously building a project when tomorrow's model is going to one-shot it and add all the features you wished you had and would otherwise spend the next ten years working on? What value does any of your hard work bring? It's devastating
- Every app that cannot be driven headlessly by an agentic workflow is going to be replaced by one that can. Pro apps that rely on a UI to get things done, like Final Cut, Logic, and friends, are on borrowed time. Your primary users are no longer humans, they are agents like Codex and Claude. We're already seeing a rush among productivity apps to introduce [agent-automation standards like MCP](https://www.swift.org/blog/swift-sdk-for-mcp-reaches-1.0/), but this might be a very near-term existential risk if you haven't been paying attention
- The bottom is about to fall out of the software industry, big-time. Everything is trivial to reproduce. Your competitors are coming for you, and they have AI on their side. If you're building software that only competes based on features, you better have a backup plan, or an exit strategy. You need to rely on different pillars, now; your taste, and your audience, is what will hopefully carry you through
- *iPadOS on a $3000+ iPad Pro has no future in this world*. The experiment is over. It is already locked-out of everything interesting happening in technology, best used as a remote control for a Mac. Incremental changes every other year aren't going to fix it, and I think the risk is now existential, and urgent. You've probably heard most, if not all, of the people who have championed iPad for the past sixteen years come out and say this recently. I would ship a macOS-on-iPad firmware as a developer transition kit *today*, with a roadmap announcement of a transition to a future iPad-optimized version of macOS (bringing a lot more of iOS to it, like an app launcher) over the next two years (and no longer). macOS with its newly-added touch support significantly bridges the gap between the two experiences. 'iPadOS' should go away, and 'iOS' should be the OS that spans from iPhone to iPhone Duo to lower-end iPads, for the 'keep iPad an iPad' people. There are even tools now, thanks to AI, that let you [run macOS natively on iPad](https://mastodon.social/@stroughtonsmith/117759679826500767), with both accelerated graphics and touch support — and even trying it for a few minutes will make you realize *it's so over*

I fully understand that I'm ahead of the curve on this one, and that it will take a long time for the consequences of these changes to ripple out and become understood, and longer still for it to become normalized. A lot of people are still stuck on 'AI is theft' and 'AI hallucinates' or 'AI writes bad code', or of course the environmental impact of AI, all valid complaints. A lot of companies are going to be blindsided by how quickly things have changed here, especially the companies that take a long time to steer the ship. Iceberg's already here, friends.

I've been writing software since the late 90s, early 2000s. It's both my profession and my hobby — it's what I love doing on my free time and at nights and weekends. I haven't begun a new project with hand-written code in Xcode since March. I haven't read any of the code in agent-driven projects either — it's inconsequential. It can be rewritten in seconds; easy come, easy go. It can be battle-tested by Codex and Astra far better than I could have ever managed myself. The only hand-written code I still work on is with my production apps, and that is rapidly going to become a major competitive disadvantage, rather than a badge I can wear with pride. Sometime in the next year it's quite possible I will write the last line of code I ever write by hand. This was *unthinkable* a year ago, and is cause for intense self-reflection.

Yes, most of what I've mentioned requires a subscription to a frontier model today. But local models are only months behind, and are incredibly capable. I put Qwen 4 through its paces over this time period, too, and it was able to reuse the pipelines I built with Sol and Astra to build and deploy Swift-based games of its own making to Windows, and remix some of my Astra game projects to add new, working mechanics. It even [ported Mac OS X v10.0 to Intel](https://hccdata.s3.amazonaws.com/blog/20261224-macosx.jpg) for me based on the open-source XNU of the era, building its own Rosetta out of PearPC, all while running locally from a sometimes-spare RTX 5080 gaming PC on my home network. This was clearly pushing the limits of what was possible with Qwen, but it *was* possible. You can run the same model on your MacBook Pro right now (though, perhaps, not on battery).

But if traditional software is about to collapse, I feel like the last bastion will be creative projects like games. Projects where taste, storytelling, and audience matter. Projects that make you feel, not projects that perform a function. I don't plan on sitting this one out, or sticking my head in the sand and hoping it will all blow over. The most-interesting thing to watch in software development right now is controversial Twitch streamers vibecoding their way through Unreal Engine, which is *bonkers*. And yes, I'm sorry, but I think that makes them real game developers — you can see them learning complex concepts and reasoning and refining their technique in real time —, and they will inspire thousands of budding game developers to follow in their footsteps. Just like I once typed into a window and had software come out the other side in my IDE, they're typing (or speaking angrily-shouting) into a window and having software come out the other side too, just at a dramatically-different scale. If you think that distinction matters — for how long? One year? Ten? Fifty? A thousand? You're fooling yourself if you expect hand-written code to be anything more than a temporary blip in history.

It also means that it is no longer safe or smart to share what I'm working on, ahead of time. I've seen it myself: competitors using AI to scrape all the products in their App Store categories, building tables of feature lists and knocking them out one by one with ease with every update. And unfortunately anything I might open-source is just going straight into the models, not helping anybody learn. The models can figure it out without my help. As somebody who has always built and shared things in public, and had that act as an effective marketing vehicle, this is pretty tough to reckon with.

So I'm planning for the future, dreaming bigger, and building up a whole new set of skills. I think it's the only way to survive the softwarepocalypse — not everybody will.

Though a cabin in the woods is looking mighty tempting.

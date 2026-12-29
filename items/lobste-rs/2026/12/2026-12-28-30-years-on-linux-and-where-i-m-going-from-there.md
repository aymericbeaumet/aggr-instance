---
title: 30 years on Linux, and where I'm going from there
link: https://chronicles.mad-scientist.club/tales/xxx/
source: lobste-rs
published: 2026-12-28T05:02:39Z
updated: 2026-12-28T05:02:39Z
first_seen: 2026-12-29T02:53:34.169360670Z
authors:
- chronicles.mad-scientist.club via ggpsv
labels:
- linux
- netbsd
summary: Comments
content: extracted
html: 2026-12-28-30-years-on-linux-and-where-i-m-going-from-there.html
---

69th day of The Aftermath 3192 YOLD

Thirty years ago today (or [an extra two days ago](https://asylum.madhouse-project.org/blog/2022/08/31/how-it-all-started/) - my memory is a bit unreliable three decades later), I installed Linux for the first time, and have not looked back since. A lot has happened since, [some](https://chronicles.mad-scientist.club/tales/27-years-of-linux/) I [shared](https://chronicles.mad-scientist.club/tales/conversations-with-an-artificial-intelligence/) before, some were funny, some were [cautionary](https://asylum.madhouse-project.org/blog/2021/10/23/peeking-through-logs/), some were [educational](https://chronicles.mad-scientist.club/tales/confessions-of-a-former-gpl-zealot/), some where a bit [sad](https://asylum.madhouse-project.org/blog/2019/01/09/One-hat-less/), and there are so many stories left to tell.

I only ever ran three distributions as my daily driver: SuSE Linux at first (1996-1998), then Debian (1998-2023), and [NixOS since](https://asylum.madhouse-project.org/blog/2023/09/16/a-fork-in-the-road/). Today, with this blog post, starts another chapter - or perhaps it’s not a new chapter, but an entirely new book. I’m not going to bury the lede: I’m not here to celebrate three decades of using Linux. I’m here to mourn, and to grieve something that was lost, and can never be found again. That youthful drive - even if initially fueled by spite -, that naive optimism that I once had is now gone, and cannot be restored. Yet, I am not here to wallow, either. I’m here today to find a way forward.

When looking back at the past three decades, the fun we had, the friends I made and lost, the future I once saw that never came to be, the hopes and goals of youthful optimism, I’m filled with both joy about all the people I’ve met, the things we accomplished, but also grief about all the trust betrayed, and about a future that will no longer come. But I must shake that debilitating feeling of grief, for *some* future **must** come: not the one I imagined, but a good future nevertheless.

In a former [confession](https://chronicles.mad-scientist.club/tales/confessions-of-a-former-gpl-zealot/), I already touched on how my stance on copyright and licenses changed over the years. Today, I’m going a step further, and am laying out a plan for myself, so that by this time next year, I will have a milestone to celebrate! I like celebrations! While I long prided myself in being able to turn grief and sadness into motivation, doing so does take its toll, and even I need ’bouts of happiness to avoid falling into an inescapable pit of depression.

This year 3192 of Our Lady Discord (2026, for those on the Gregorian calendar) is the last year where I daily drive Linux.

Unfortunately, I can’t do it like I did it thirty years ago, I can’t just suddenly start anew on a new foundation, from scratch: I have websites to run, services to provide, and jobs to do. Changing my daily driver is more complicated than simply installing something new, and discovering how to do the things I need to do. Unlike thirty years ago, I have things I *need* to be able to do. Thus, it’s going to be a longer process, may end up spanning years, but next year will be the start: I am migrating off of Linux completely, and I am migrating off of Free/Open source software too.

## Where to go from here, short term?

The short-term plan is to start migrating my fronting servers off of NixOS to NetBSD. The fronting servers have a fairly simple configuration, not being able to manage them declaratively like I do with NixOS is less of a problem there. You see, declarative configuration is something I am not willing to let go. I need something *like* NixOS, but without the Linux bits. It’s not Guix I need, either. The package manager I might use, but it’s currently tied together with the distribution, which is not what I seek.

So, as soon as time allows, [Eru](https://pages.madhouse-project.org/algernon/infrastructure.org/hosts/eru/) and [Oscar](https://pages.madhouse-project.org/algernon/infrastructure.org/hosts/oscar/) will be migrated to NetBSD. No declarative configuration, but replacing Linux is the number one priority for now.

My homelab - including my desktop -, however, is staying on NixOS for the time being, because for those, I **need** declarative configuration. I’ll talk about that in a few paragraphs. Apart from my VPSes, my homelab, my desktop, and my wife’s computer, I also manage Mom’s miniPC. This last one is going to stay NixOS, probably stuck on 26.11. I will keep it at that version as long as possible to not interfere with her daily use of the computer, and will be *very* careful in upgrading. Everything else will migrate off of Linux sooner, rather than later.

## [##](https://chronicles.mad-scientist.club/tales/xxx/#declarative-bsd) Declarative BSD

As far as I can tell, there is currently no BSD distribution out there that supports NixOS-like declarative configuration. There’s NixBSD, yes, but that’s unofficial, highly experimental, and based on FreeBSD, while my preferred BSD is NetBSD. I am not willing to compromise and use FreeBSD - NetBSD is the BSD with the strongest anti-AI policy, thus, NetBSD is what I am going to use. It’s not perfect either, but it’s good enough to start off with. I’ll talk about long term plans later, don’t worry.

Since the operating system I want does not exist, I will be building it myself. I have no plans to use Nix or Guix as package managers. I *loathe* Nix as a language, and while Scheme is better, seeing how Guix’s built, that’s not what I want either. I’m going to write my own package manager, my own system to build a declarative operating system with. How it will look? I do not know yet. I experimented a bit before, and I have a few ideas, but… it will take considerable time to have something really useful. I need this to exist, so unless someone beats me to it, I *will* make something. It will likely be janky, and limited, but it will be able to do *exactly* what *I* want it to do.

When? I don’t know. Whenever time and resources allow. I don’t think this is something I will be able to declare usable by this time next year. Maybe the year after? We’ll see. But it is coming. I always wanted to build my own distribution anyway, this is the perfect opportunity to do so.

## [##](https://chronicles.mad-scientist.club/tales/xxx/#what-was-that-bit-about-migrating-off-of-floss) What was that bit about migrating off of FLOSS?!

Oh, yeah, that. Not to worry, I’m not going to turn to proprietary, closed-source garbage. Nah. I just think it’s time we looked past FLOSS, and see what comes after. In my distribution, I will happily include code that’s not FLOSS licensed, but *ethically* licensed, like works under the [Filthy Human Hands](https://whirling.top/fhh/) license.

## Where do you see yourself in another decade?

In ten years, I wish to have migrated off of Linux completely. Frankly, I’d like to do that within two years, not ten, but circumstances might slow me down. If I didn’t need to worry about supporting a family and providing them a living, I would be off Linux already.

While I mentioned NetBSD above, I consider that a stepping stone, not necessarily an end goal. It *might* end up being a permanent staple, but… I have issues with NetBSD too. I mean, if I’d use it as-is, then the kernel and core userland developed together is great. But the moment I go declarative, I have to replace significant parts of that userland, and then it becomes a bit of a hindrance. Linux, in this regard, is easier to assemble into a custom distribution. But it’s doable with NetBSD too. Anyway, what I’m looking for, really, is a kernel and *separate* userspace. There are some prospects there (RedoxOS comes to mind), but I’ve yet to explore them.

Circling back to the original question: in ten years, I will not be running Linux. I will be running my own distribution, based on either NetBSD, or some other system. It will not be a FLOSS distribution, it’s deliberately post-OSS, and as one would expect from me, as slop-free as possible - and I will be actively working on making it completely slop-free.

That’s where I see myself in a decade: looking forward to a slop-free, human future, leaving Linux and other betrayers behind.

---
title: GPUI Has Its Own Repository
link: https://zed.dev/blog/gpui-own-repository
source: hnrss-org
published: 2026-12-09T19:05:35Z
updated: 2026-12-09T19:05:35Z
first_seen: 2026-12-10T08:11:58.140291815Z
authors:
- vquemener
content: extracted
html: 2026-12-09-gpui-has-its-own-repository.html
remote_preview:
  url: https://images.zed.dev/blog/gpui-repo/thumbnail-check.webp
---

I have a complicated relationship with Electron. I helped create it while we were building Atom, and it let a small team ship a desktop app on three platforms using technology everyone already knew. It also put a ceiling on how good that app could ever feel, and I have spent most of the years since trying to get out from under it.

When we set out to build Zed, we wanted an editor that responded to every keystroke within a single frame. If a game can render a 3D world at 120 frames per second, an editor should be able to draw text and rectangles that fast. Rust UI frameworks existed, but they were all new, and I wasn't confident any of them would meet that bar. I could have picked one of them up and modified it, but my way of understanding a problem is to solve it completely myself, from first principles. So I taught myself graphics programming and built GPUI from scratch with my co-founder Antonio. It organizes an application the way a game engine does, around feeding data to shaders running on the GPU, and every pixel of Zed has been drawn by it since the beginning.

For all of that time GPUI has lived inside the Zed repository, shaped by Zed's needs and released on Zed's schedule. Today it moves into [its own repository](https://github.com/zed-industries/gpui), under an Apache 2.0 license, with a [new release on crates.io](https://crates.io/crates/gpui).

## [A second app, and then the browser](https://zed.dev/blog/gpui-own-repository#a-second-app-and-then-the-browser)

When we began building [Delta](https://delta.dev), there was never a real question about what we would build it on. We already had a framework we trusted, and we knew how to make it fast.

Delta asked more of GPUI than Zed had. A large part of Delta is the web experience, because a thread is something you share with a link and the person who opens it shouldn't have to install anything first. So we [ported GPUI to the web](https://www.youtube.com/watch?v=4fj9CynHK64). The same Rust code that draws Delta on the desktop now compiles to WebAssembly and draws it in a browser tab.

## [Why we're moving GPUI out of Zed now](https://zed.dev/blog/gpui-own-repository#why-were-moving-gpui-out-of-zed-now)

More teams are choosing Rust for applications than at any point since we started, and I think they have good reasons. Rust gives you native performance and a compiler that rules out a whole class of mistakes before the program ever runs. The cost has always been the learning curve.

Agents have changed that cost, though it took a while. Early on, an agent writing Rust would run in circles, creating borrow checker errors faster than it could fix them. That changed with Opus 4.5, and newer models have only accelerated the trend. Agents are now good at writing Rust, and they mostly get it right the first time.

That matters a great deal to us. As tool builders, we depend critically on feedback from our own experience, and the early years of agents were an awkward time for us. People writing JavaScript and Python could lean on agents in a way we couldn't in our own codebase. Once that changed, we finally had the experience we needed to build Delta, the successor to Zed.

The same shift that let us build Delta is bringing other teams to Rust. People who would once have reached for a web stack by default are now asking what it would take to build a native app, and a lot of them have found GPUI. Some are already shipping products on it. The more people build on GPUI, the more often we hear the same request: [give it a repository of its own](https://github.com/zed-industries/zed/discussions/30515). A dedicated repository makes GPUI easier to adopt, follow and contribute to.

Here is what we're doing to start:

- GPUI is developed in [its own repository](https://github.com/zed-industries/gpui). Zed and Delta pull it in from there, the same way your app does.
- GPUI is licensed under Apache 2.0.
- There are new docs and a new site at [gpui.rs](https://gpui.rs), including a showcase of apps built with GPUI.
- There is a new release of GPUI on crates.io, published from the new repository.
- The repository includes an `AGENTS.md` and a set of skills for coding agents, so they have the context they need to work on GPUI with us.

## [How we'll run it](https://zed.dev/blog/gpui-own-repository#how-well-run-it)

Zed maintains GPUI's core and keeps merge rights. Zed and Delta depend on GPUI every day, and when something regresses, we are the first to feel it. That gives us both the context and the motivation to keep the core coherent.

Contributions are welcome. Bug fixes, documentation, examples and performance work with benchmarks can come in at any time. New core features should start as a discussion, so that nobody puts time into a large change before we've agreed it belongs. Libraries built on top of GPUI, such as component kits, charts and themes, don't need to live in the core repository. Their authors can publish them from their own repositories, and we will feature them on gpui.rs.

I don't want Zed to be the only steward of GPUI forever. The people best placed to look after a framework are the ones whose own apps break when it breaks. We have started talking with companies that are adopting GPUI about sharing that responsibility, and I expect that group to grow as we learn how to work together.

## [Building in the open](https://zed.dev/blog/gpui-own-repository#building-in-the-open)

We build GPUI the way we build everything else now, in Delta, working with agents and with each other. Today that collaboration happens inside our own team. We're working on turning the infrastructure behind it into a place that can host public projects, so that open source can be built the same way, in the open, by anyone who wants to take part. That place is [delta.dev](https://delta.dev).

With agents and a framework like GPUI, a fast native app is within reach of any team that wants to build one. That leaves very little reason to keep building desktop software on web technology. GPUI is yours to build on, and I'm looking forward to building it with you.

### Related Posts

Check out similar blogs from the Zed team.

* * *

### Looking for a better editor?

You can try Zed today on macOS, Windows, or Linux. [Download now](https://zed.dev/download)!

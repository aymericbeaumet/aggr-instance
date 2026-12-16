---
title: 'One dev, a new language, three months: the story of Exact'
link: https://newsletter.pragmaticengineer.com/p/exact-deepdive
source: newsletter-pragmaticengineer-com
published: 2026-12-15T17:37:25Z
updated: 2026-12-15T17:37:25Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- Gergely Orosz
summary: The creator of Expo built a new “AI-native” language and framework to address issues with React Native. A near-impossible project only last year, it has been pulled off (almost) solo in just 3 months.
content: extracted
html: 2026-12-15-one-dev-a-new-language-three-months-the-story-of-exact.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!UyNH!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b58eb99-2787-4881-b293-e8859d03985a_885x852.png
---

The creator of Expo built a new “AI-native” language and framework to address issues with React Native. A near-impossible project only last year, it has been pulled off (almost) solo in just 3 months.

Last year, I had [an interesting conversation](https://newsletter.pragmaticengineer.com/p/from-swift-to-mojo-and-high-performance) with Chris Lattner, creator of the Swift programming language, about whether it makes sense to build a new programming language optimized for AI agents. He said:

> “I don’t think that optimizing for the LLM is the right thing to do at all because the \[most\] important thing is reading the code. AI has made it way easier to crank out the code than it ever has been. And so what I care about \[in new languages\] is expressivity (...) and readability.”

This made a lot of sense at the time, but much has changed now that AI coding agents have become far more capable. Many engineering teams generate so much code today that human code review [is starting to become less commonplace](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews) inside more companies. It means that designing a new programming language optimized for agents is no longer far-fetched.

**In fact, one engineer has crossed that Rubicon with a wildly ambitious project** in which he built a whole new language and a new framework tailored for AI agents to use. And all this took him just three months of working mostly solo, instead of the years it would’ve taken, pre-AI.

That engineer is [Charlie Cheever](http://x.com/ccheever), who made a popular framework to productionize React called [Expo](https://expo.dev/), of which he is co-founder and CEO today. Expo is the company behind Exact, and it was his colleagues at Expo who contributed the additional labor to Charlie’s mainly solo efforts on Exact. He was also an early Facebook engineer, and cofounder of Quora. *We previously published a deepdive on [cross-platform mobile development with Expo](https://newsletter.pragmaticengineer.com/p/expo).*

Exact is wildly ambitious, claiming native equivalent performance on the web, iOS, Android, Windows, Mac, and Linux (!!). Over the past three months, Charlie also built its own JavaScript engine that’s as performant as [Hermes](https://github.com/meta/hermes) by Meta. Oh, and it’s all [open source](https://github.com/expo/exact) and being built in the open.

We wanted to learn more about this new, ambitious way of building quality software, and got to spend a few hours with Charlie talking about it. Today we cover:

1. **Why even entertain the idea of building a new language for agents**? Conventional wisdom says that AI agents are good at writing code in languages they have extensive training data on, meaning that any new language is pretty much dead on arrival. Charlie debunked this widely held view, also disproving the conventional wisdom that creating a new language takes years.

2. **Developing a framework across six platforms**. Charlie has 19 different machines and half a dozen iOS and Android devices hooked up, running AI agents to build and verify Exact’s capabilities across web, Mac, Windows, Linux, iOS and Android. Details on the tooling and setup.

3. **Is the performance penalty gone for cross-platform frameworks**? Cross-platform mobile and desktop frameworks like React Native and Electron offer elegant abstractions and less development work in exchange for some degradation in runtime performance, due to the cross-platform runtime. Could AI code generation now optimize cross-platform runtime more than has been seen before?

4. **Native performance from a cross-platform framework**. A walkthrough of how Exact achieves native-equivalent performance. A new language (Contract), heavy use of Rust, and generating a runtime for each operating system.

5. **Unified codebase for iOS, Android, desktop – and web**. Most cross-platform frameworks target native mobile platforms (iOS and Android) or native desktop ones like Mac, Windows, and Linux. Exact is more ambitious and targets all of these, while adding first-class web support.

6. **Principles of designing a new, agent-friendly language**. Error messages become first-class citizens, humans are no longer expected to write the language, and robust app verification layers.

7. **“New rules” of software development**? Charlie has challenged decades-long practices, opting for full-on, mid-project rewrites instead of a big, upfront plan, and treating specs as the “source code” for his system (and not the code itself). The scale of ambition exceeds what a whole team would’ve taken on, pre-AI.

The bottom of this article could be cut off in some email clients. [Read the full article uninterrupted, online.](https://newsletter.pragmaticengineer.com/p/exact-deepdive)

[Read the full article online](https://newsletter.pragmaticengineer.com/p/exact-deepdive)

Conventional wisdom states that agents are only good at the languages they’ve been trained on. For example, they’re good at writing Python, TypeScript, Rust – and even Swift and Kotlin – because there are so many code examples from these mainstream languages in training data. This is why agents typically go for TypeScript or Python if you don’t specify a language for a coding task.

As such, a major downside of building a brand new programming language is that by definition it’s not included in training data from before it existed. To offset this, a new language must offer a *lot* of additional upsides, and Charlie reasoned that there would be plenty, such as:

- **Performance:** a new language would be very fast because it is aware of all dependencies across the whole stack. The UI, application state, operating system events, and user actions are all explicitly linked in Exact. Making dependencies visible is possible because Contract, which the Exact framework runs on, is specifically built by Charlie for this use case.

- **Full control of the stack:** Expo operated on React Native (RN), so some improvements couldn’t be done without changing RN. This is hard and slow because it requires alignment with the RN community. In contrast, the new language covers all the layers of the stack, so improvements are easy when needed.

- **Agents learn by trial and error**. Charlie noticed early on that agents correctly interpret compiler errors. He therefore focused on writing useful compiler errors, making it easy for agents to adopt the new programming language.

- **More ambitious thinking with AI:** Building a compiler and the runtime for a new language used to take years; it took two years to build Kotlin with a small team, for example. But with AI tools, this is now doable by a single developer in months! Iterations are faster, and it’s possible to try ideas that used to be too expensive to experiment with.

Some performance improvement ideas in Exact were brewing for a while in Charlie’s mind from his work on Expo. But previously, there was never enough focus time to try implementing his improvement ideas, while also running an 80-person business.

But all that changed this summer with newly capable LLMs that finally made it possible to take a shot at building Exact. Here’s a rough timeline of how it went:

- **January 2026**: early experiments. Charlie started dabbling on weekends and wrote Exact’s kernel, which handles layout. At this stage, it was built around JavaScript and React by default. Other frameworks like Solid were allowed and progress stalled because the models couldn’t do optimizations well.

- **\~June 2026: Exact “v1**”. When Fable came out, Charlie felt the hard parts were now buildable, so he did a few experiments on a new language, and eventually dropped React in favour of building Exact on top of a new language, Contract.

- **September** **2026: Exact “v2**.” After a few months of exploring various implementation ideas with Exact, Charlie knew enough to rewrite Exact from scratch. He called the new repository Exact 2. The Rust + Contract rewrite came about when Charlie realized the performance target was SwiftUI and Jetpack Compose, and not React Native.

- **Nov 2026**: Exact is [publicly released](https://github.com/expo/exact) and Charlie ditched the “Exact 2” name for clarity. It’s in pre-alpha, but is fully functional on web and iOS.

- **Dec 2026: Exact “v3.”** Another rewrite of Exact’s core was published on GitHub this month, in a separate Exact 3 [repository](https://github.com/expo/exact3/commits/main/?after=d5504d9b233c8f09f5cf0c66218affd4d017753a+69). It further improved engine performance, including implementing a JavaScript engine to replace [Hermes](https://github.com/meta/hermes), the engine used for business logic in Exact.

In all, Exact was rewritten from scratch between September and November. The Exact repo had over 5,000 commits in November alone, mostly committed by Charlie.

Charlie created a framework called [Linked Literate Programming](https://github.com/ccheever/llp) (LLP) for autonomous agentic programming, instead of prompting agents to build feature by feature. With LLP, Charlie built on Donald Knuth’s idea from the 1980s called ‘[literate programming](https://en.wikipedia.org/wiki/Literate_programming).’ Knuth’s original idea was that code should be organized and documented in a way that’s easy for humans to understand, *not* the way it’s easy to compile.

Knuth’s idea was a bit clunky in the 1980s because the development tooling didn’t exist back then. But now its time has seemingly arrived in Charlie’s project, as agents can read LLP docs as a human would and act on them. LLPs can be linked from the code and relate to each other, so that agents don’t have to read all the documentation before starting work.

For example, the following LLP is an [RFC](https://en.wikipedia.org/wiki/Request_for_Comments) document describing specific Windows problems identified from user reports:

Notice that it references other LLP documents. For example, the RFC above was created as a result of research into problems Exact users noticed on Windows. The document also makes a few architectural decisions in D1-D4 (above) which are explicitly referenced in the source code:

[![](https://substackcdn.com/image/fetch/$s_!cKLa!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F84f21ce3-b036-485f-a228-0eb00a245b58_991x622.png)](https://substackcdn.com/image/fetch/$s_!cKLa!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F84f21ce3-b036-485f-a228-0eb00a245b58_991x622.png)

*Code excerpt from Exact codebase, showing LLP references in the code*

Today, Exact is defined by roughly 2,000 cross-linked markdown files organized in a few categories:

- **Research notes** record AI conversations and decisions, plus benchmarks (”we ran it on this iPad, this Android phone and this Mac”). [Example](https://github.com/expo/exact3/blob/main/llp/1197.000-what-windows-bugs-and-code-show.research.md).

- **RFCs**: design proposals that you iterate over with agents. Different models can review them and they are revised when implementation hits problems. [Example](https://github.com/expo/exact3/blob/main/llp/1197-the-windows-host-in-exact3.rfc.md).

- **Specs**: rules that agents must follow. A spec will frequently be the child document of an accepted RFC. [Example](https://github.com/expo/exact3/blob/c17aa213f/llp/1186.000-css-layout-specification.spec.md).

- **Explainers**: Teaching material for a subsystem or concept. All LLP-based systems start with a root explainer doc. [Example.](https://github.com/expo/exact3/blob/c17aa213f/llp/0000-exact3.explainer.md)

- **Plans**: step-by-step implementation plan. [Example](https://github.com/expo/exact3/blob/c17aa213f/llp/1177-exact3.rfc.md).

- **Principles**: documentation that’s unrelated to a specific system. Principles cover context for cross-cutting concerns or past experiments. [Example](https://github.com/expo/exact3/blob/c17aa213f/llp/1206-exact3-values.principle.md).

LLP supports tooling for linking code to LLPs, and LLPs to each other, so that agents can discover documentation as they go, without having to load all 2,000 into their context upfront. Even pre-AI, high-performing engineering teams [used RFC and planning docs](https://newsletter.pragmaticengineer.com/p/rfcs-and-design-docs) that were pretty similar to LLP documents. The principles behind these docs are the same, except this time they’re implemented by agents.

**The specs – the LLP docs – are the actual source code of Exact!** In an LLP-driven software system, they are the source from which the app is generated; it’s with LLPs that agents can rewrite Exact2 from scratch in a couple of months. How Charlie treats external contributions to Exact demonstrates this: he prefers well-described issues and feature ideas rather than PRs, which agents handle.

Agents can do~100x more changes within such a setup than a single engineer, Charlie told us. The [Exact repo](http://github.com/expo/exact) had 5,600 commits in November, circa 180 per day. Of those, 75% came from a single engineer, Charlie himself.

Charlie’s agents run on a diverse fleet of machines:

- **Mac machines (for Mac, iOS, Android and web platforms):** 2 Mac Studios, 2 Mac Mini M5s, 2 Mac Mini M4s, 5 MacBooks

- **Linux machines (for Linux and web platforms**): 2 Linux mini PCs, 3 remote Linux boxes in Germany from Hetzner

- **Windows machines (for Windows and web):** 3 Windows machines

- **Physical iOS and Android devices**: Several Mac and Windows machines are hooked up to an iPhone or an Android phone, giving agents the capability of running and debugging the apps on the devices.

All machines are connected via [Tailscale](https://tailscale.com/) and can SSH into each other. Agents are aware of other machines via a single file shared on Dropbox that lists all machines, their relative strength scores, and their capabilities (RAM, disk capacity).

The fleet is deliberately diverse as Exact apps need to run well on all operating systems and hardware. The fleet covers all the high-profile operating systems (iOS, Android, Windows, Mac, Linux) and different performance levels. For example, there is an iPhone 12 and some mid-range Android phones in the fleet.

Charlie tracks work through issues organized as markdown files in a directory called issues on GitHub. When an agent finishes a task, it moves it to the closed directory:

[![](https://substackcdn.com/image/fetch/$s_!Yu_d!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6422509c-7433-4e69-afe8-f26f21bb62d7_590x576.png)](https://substackcdn.com/image/fetch/$s_!Yu_d!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6422509c-7433-4e69-afe8-f26f21bb62d7_590x576.png)

Exact uses file based issues to orchestrate agents

Charlie does his development work using a multi-session terminal. These days it’s [Rex](https://www.superlogical.com/rex), and used to be [cmux](https://cmux.com/) and [tmux](https://tmux.app/)). The harness/model setup is also quite diverse:

- **Coding harnesses**: The mainstream providers are used, Claude Code, OpenAI Codex, and Google’s Antigravity CLI.

- **Models**: **Fable 5.2** or **Opus 5.5** are the main orchestrator models, responsible for splitting work into smaller subtasks and picking the appropriate machine to run on. Codex models (**GPT-Sol 6.2**) write code, while Codex and a second model (Opus or Fable) do reviews with two “pedantic reviewers” for foundational code. Charlie started using **Neon** models with Antigravity recently.

Machine load balancing is delegated directly to agents by simply telling the agent: “use the fleet if you want”. Agents will SSH into another machine chosen according to the required capability. For example, when debugging a bug on a Windows desktop app, the agent will SSH into a Windows machine and run the work there.

Agents are fairly good at picking the appropriate machine, checking the load, and moving to another if the selected one is overloaded. For example, if an agent wants to run a performance benchmark, it needs the machine to be idle because other concurrent tasks would render the performance metric misleading.

[![](https://substackcdn.com/image/fetch/$s_!hnxD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa37cc501-2d5d-4d07-8352-1be4966b22cc_2048x1372.png)](https://substackcdn.com/image/fetch/$s_!hnxD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa37cc501-2d5d-4d07-8352-1be4966b22cc_2048x1372.png)

*Charlie builds Exact by SSHing into different machines and running agents there directly*

Most development work starts with Charlie SSHing into a machine in the fleet and pointing an agent to an issue or spec on GitHub. Since early adopters started posting feedback via GitHub issues, agents are now fixing reported issues, 24/7.

Charlie’s agentic setup is simple and employs basic tooling. So far, the priority has been building Exact, and he plans to invest more in tooling as the number of Exact collaborators grows. For example, at Expo, they use Linear for coordination, but with Exact, Charlie decided even that is overkill, and so keeps tasks in files on GitHub. Similarly, he recently started experimenting with [Rex](https://www.superlogical.com/rex) and [T3Code](https://t3.codes/), having previously used [cmux](https://cmux.com/) + [tmux](https://tmux.app/), as mentioned above. He says:

> “I think my setup works for me but is definitely suboptimal. I’ve been putting most of my time and energy into making products rather than optimizing my setup. If I get a break in a bit, I’ll probably take a few days to just try to create a really great setup.”

Early last month, Charlie [announced](https://x.com/ccheever/status/2119764254861726148) he was working on Exact, an agent-friendly React Native replacement framework, focused on performance. He benchmarked Exact’s web page loading performance against native web frameworks (React, Svelte), and native UI ones on iOS (see [the full video](https://x.com/ccheever/status/2119764254861726148/video/1):)

The benchmark above measures scrolling smoothness using three key metrics:

[![](https://substackcdn.com/image/fetch/$s_!zW8U!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F51bf0adb-1846-4925-b074-e48b96d4e566_1233x658.png)](https://substackcdn.com/image/fetch/$s_!zW8U!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F51bf0adb-1846-4925-b074-e48b96d4e566_1233x658.png)

Scrolling smoothness comparison across UIKit, SwiftUI, and Exact.

The metrics:

1. **FPS** (Frames Per Second): Shows average frame rendering rate. Higher FPS means smoother scrolling.

2. **Late frames/sec**: how many frames per second aren’t ready to be rendered on time. When this happens, the previous frame is reshown. If this happens often, users experience screen stutter.

3. **Worst frame time/ms**: how long it took to render the worst frame. It shows how bad the worst screen stutter [is.](http://was.if) At 120 FPS, the average frame takes ~8ms to render (1000 ms / 120 FPS). If the worst frame takes 95ms to render, that means rendering missed ~12 frames (95/8).

**Exact is faster than SwiftUI and nearly identical to UIKit in performance terms**, based on benchmarks. These days, SwiftUI is the preferred iOS-native UI framework of most devs, even though it’s slower than UIKit, the “last-gen” iOS UI kit. Exact is decisively faster than SwiftUI and on a par with UIKit’s performance in most areas which Charlie measured. The numbers on Android are similar: Exact is comparably fast to Jetpack Compose, currently the most popular UI framework on Android.

Let’s place Exact’s performance claims in wider context. We [previously](https://newsletter.pragmaticengineer.com/p/cross-platform-mobile-development?utm_source=publication-search) covered the pros and cons of different cross-platform frameworks, and over time, teams have chosen to work with cross-platform frameworks for two reasons:

- **Consistency**: with a cross-platform framework, teams had a single codebase covering all platforms. A single codebase was a place to introduce changes, find and fix bugs, and improve performance.

- **Efficiency:** Teams could be smaller with a single language and framework to learn. A single engineer could own a feature across multiple platforms.

The main drawback of using cross-platform frameworks has always been performance. Cross-platform code typically runs on an interpreter and binds to the native UI through the cross-platform runtime component. The interpreter and cross-platform runtime add extra system load that native apps don’t have, so cross-platform apps have often been slower than equivalent native apps. Teams building on cross-platform apps traded performance for consistency and efficiency.

**But this performance tradeoff no longer needs to be accepted with coding agents:**

- Coding agents can compare and implement features across multiple codebases, making the consistency argument weaker.

- Agents make individual engineers so much more productive that the efficiency benefits of a single codebase are marginal.

These days, many companies are exploring the switch to full native, as we recently [covered at Shopify](https://newsletter.pragmaticengineer.com/p/shopify-native-mobile). The company was a big React Native user, but recently decided to switch back to native because AI is good at writing native code.

**Exact is aiming for the best of both worlds: single-codebase applications with native performance on all platforms**. Teams can still have a single, cross-platform codebase, while achieving the same performance as native apps. Exact does this by introducing a new coding language called [Contract](https://exact.expo.dev/docs/learn/contract-for-humans), which Charlie created. With this, Exact apps describe the UI, the data model, and application data flows in the same language.

Charlie is in an excellent position to build Exact because he has spent more than a decade building Expo, a popular SDK and developer toolchain for React Native. Expo SDK abstracts away common functionality like app routing and phone capabilities like camera, notifications, sensors, etc. Additionally, Expo Cloud services allow Expo to own the full developer journey; devs no longer have to go into Xcode or Android Studio to merge their generated codebase. Additionally, Expo Cloud provides unified access to simulators for debugging.

We published [a deepdive on Expo](https://newsletter.pragmaticengineer.com/p/expo). Below is a refresher of the role it plays in a typical cross-platform development stack:

[![](https://substackcdn.com/image/fetch/$s_!A-bV!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F20393963-abab-4eaa-a748-5c89177835bf_599x469.png)](https://substackcdn.com/image/fetch/$s_!A-bV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F20393963-abab-4eaa-a748-5c89177835bf_599x469.png)

Tech stack of a typical Expo app

With Exact, Expo is aiming to “own” the whole stack and optimize end-to-end performance. Conveniently, Exact is built to work natively with the Expo cloud services from day one – which helps with the business model behind this new framework, and offers the developer tools that Expo devs already use.

So, how does Exact achieve native-level performance when it’s a platform agnostic framework? The answer is by running natively compiled code. To be able to statically compile all application workflows, Exact needs to know all component dependencies at compile time. With Contract, application developers describe:

- The UI

- Application state

- Application actions

- Basic business logic

**With Contract, the compiler knows the UI and all upstream dependencies at compile time.** The runtime only executes the required UI and data changes. With React Native, the runtime maintains two copies of the component tree, executes changes on one copy, and compares both component trees to understand what changed. Exact skips the re-rendering and tree diffing work at runtime because it knows from the compiler which state is read by all parts of the UI.

**Contract can also link custom Rust or TypeScript (TS) code**. This is useful when implementing complex business logic or using external libraries like npm packages or Rust crates. Let’s take a closer look at how build and run time components interact in Exact:

[![](https://substackcdn.com/image/fetch/$s_!Egat!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe44f2c68-04c2-4aa9-9af4-0b4691969793_695x734.png)](https://substackcdn.com/image/fetch/$s_!Egat!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe44f2c68-04c2-4aa9-9af4-0b4691969793_695x734.png)

*Lifecycle of an Exact app: build, runtime, and the operating system integration*

Here’s how it works:

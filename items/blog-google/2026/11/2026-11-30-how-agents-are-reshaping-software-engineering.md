---
title: How agents are reshaping software engineering
link: https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/
source: blog-google
published: 2026-11-30T17:00:00Z
updated: 2026-11-30T17:00:00Z
first_seen: 2026-12-01T03:02:15.347658538Z
labels:
- ai
- developer tools
- gemini models
- google deepmind
summary: Google Antigravity lead Varun Mohan shares how autonomous agents and Gemini 4 are reshaping everyday software engineering.
content: extracted
html: 2026-11-30-how-agents-are-reshaping-software-engineering.html
remote_preview:
  url: https://storage.googleapis.com/gweb-uniblog-publish-prod/images/Varun_Antigravity_Hero_2784x1566.width-1300.png
---

Google Antigravity lead Varun Mohan shares how he uses Antigravity, how his team coordinates multiple frontier models inside a single task, where software development is headed next, and more.

* * *

Lindsay Schneider

Contributor

* * *

![Portrait of Google Antigravity lead Varun Mohan smiling outdoors, wearing glasses and a dark green knit polo shirt.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/Varun_Antigravity_Hero_2784x1566.width-2200.format-webp.webp)

Varun Mohan has spent years building tools for developers, and now leads [Google Antigravity](https://antigravity.google/) at Google DeepMind. Over the past few weeks, his team rolled out [Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/), [Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/), and [Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) in Antigravity alongside new agentic features including Orchestrator, /swarm, and Remote Agents. Together, they give builders one place to run long-horizon coding, testing, and multi-agent workflows across the Antigravity desktop app, command-line interface (CLI), and IDE extensions.

We caught up with Varun to hear how he uses Antigravity in his own work, how his team coordinates multiple frontier models inside a single task, why codebases need to be designed for agent testing and refinement, and where software development is headed next.

**How are you personally using Antigravity in your own day-to-day work right now?**

VM: I use Antigravity to build and monitor Antigravity. I’m very easily able to iterate on feedback and make changes directly to the codebase since we’ve also instrumented Antigravity to be able to run itself and iterate on both its own harness and product experience, which is very meta! The product has also made it much easier for me to do complicated data analysis to understand issues from our users and what’s working versus what’s not.

**How has day-to-day software engineering changed now that coding assistants are becoming autonomous agents?**

Early AI coding tools were built around single-turn autocomplete and short chat snippets. You stayed inside a single file, prompted the model, and manually stitched every step together yourself. Now, I see engineers handing off much longer, messier tasks across entire repositories with subagents taking care of a lot of the multi-step legwork.

Instead of thinking line by line, you’re thinking at the task level. With Antigravity’s Plugin Marketplace, agents can pull context directly across more than 50 developer tools, cloud services, and MCP servers. And with Remote Agents running independently in cloud virtual machines, you can kick off a refactor or feature build, step away from your laptop, check progress asynchronously from a mobile or desktop browser, and come back to passed tests and a pull request ready for your review.

**How does Antigravity bring Gemini 4 Neon, Hydrogen, and Carbon together?**

The way we think about it, no single model is right for every turn of a long task. Gemini 4 Neon is our everyday workhorse across broad codebases, Carbon handles the heaviest reasoning and verification, and Hydrogen gives you fast execution with four adjustable thinking levels.

A lot of tools take the shortcut of putting a static “model router” in front of your prompt that guesses task difficulty on turn one and locks the whole session into a single model. That breaks down on longer tasks, because complexity shifts mid-flight as new dependencies surface.

Instead, we built Orchestrator, which dynamically switches between Carbon and Hydrogen inside a single task. Carbon can map the architecture and build a plan, then hand it off to Hydrogen to write code, update packages, and run tests — stepping back in if Hydrogen hits unexpected friction. On Terminal-Bench 4.0, [Orchestrator reaches near-Carbon success rates](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/#efficiencies) while finishing tasks 19% faster and using 24% less quota.

Orchestrator in Google Antigravity dynamically switches between Carbon and Hydrogen inside a single task.

When a task outgrows a single session, like a migration spanning dozens of files, /swarm coordinates a team of parallel agents in isolated workspaces so edits never collide, paired with verifier agents that run tests and challenge diffs. You can assign Carbon to lead architecture and verification while faster models handle routine edits in parallel.

**What does it mean to design software so agents can test and refine it?**

This is something I spend a lot of time thinking about with my team. For decades, we designed repositories, build systems, and documentation purely around human ergonomics. Today, an agent is only as reliable as the feedback loops you give it to verify its own work. If your test suite takes 45 minutes to run or local environments are brittle, agents can’t self-correct effectively.

The teams getting the most out of Antigravity invest in making their codebases verifiable. Fast, deterministic tests, clean compiler and lint signals, isolated test environments, and clear repository context like reusable skills and living specs let an agent write code, run tests, and catch regressions on its own before you ever open the diff. Good software engineering hygiene turns out to be an enormous multiplier for agents.

**How do real-world codebases differ from benchmarks, and how has Google’s internal use shaped Antigravity?**

Traditional coding benchmarks are clean, self-contained, and unambiguous: There’s usually one isolated bug and a pre-written test waiting to grade it. Real production engineering looks very different. You’re dealing with implicit contracts outside the immediate diff, cross-service dependencies, performance trade-offs at scale, and knowing when requirements are underspecified.

Having more than 100,000 Googlers build with Antigravity and Gemini 4 every day across massive production repositories has been our most valuable proving ground. For example, five weeks of internal testing on complex multi-package migrations and cross-subsystem root-cause investigations directly shaped [/swarm](https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity). Engineers made it clear they didn’t want an opaque black box, which led to our built-in Swarm UI with a live message board, agent roster, and interactive trajectory graph so you can inspect and steer any agent at any point. That same daily builder feedback drove Orchestrator’s bidirectional re-planning and Hydrogen’s granular thinking-level controls.

Antigravity’s built-in Swarm UI includes a live message board, agent roster, and interactive trajectory graph so you can inspect and steer any agent at any point.

**Looking ahead, what are you most looking forward to in software engineering?**

Typing syntax line by line was never the ultimate goal of software engineering. Solving real problems and shipping useful systems is. With better tools handling repetitive boilerplate and plumbing, I love that developers get to spend more time on the creative parts of building: defining architecture, exercising product judgment, decomposing hard problems, and reviewing verified outcomes.

What excites me most is shrinking the distance between an ambitious idea and reliable, production-ready software. When you pair strong models with a harness built for real engineering, developers can take on much more ambitious projects and spend their time actually designing systems instead of fighting tooling.

**What’s one piece of advice you’d share with a builder trying agent-first tools for the first time?**

Build intuition for the capabilities of the models by prompting very ambitiously. Most people try to ask the model for small things — but the power comes when you can iterate over large components while giving the model clear ways to verify its output. Rule of thumb: Try to do something you feel it would not be possible for the agent to do for you and see how far you get!

*Get started with* [*Google Antigravity*](https://antigravity.google/)*.*

## Get the latest news from Google in your inbox

Sign up for our newsletters with product updates, event information, special offers, and more.

Your information will be used in accordance with [Google's privacy policy.](https://policies.google.com/privacy) You may opt out at any time.

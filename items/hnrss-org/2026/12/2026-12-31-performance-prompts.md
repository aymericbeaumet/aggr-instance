---
title: Performance Prompts
link: https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html
source: hnrss-org
published: 2026-12-31T12:15:39Z
updated: 2026-12-31T12:15:39Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- mfrw
content: extracted
html: 2026-12-31-performance-prompts.html
remote_preview:
  url: https://www.brendangregg.com/Images/sysperf2nd_bookcover_360.jpg
---

We've entered a new performance engineering era, one focused on AI prompts, skills, and agents. This is the third era I've encountered after performance math (1960s-2000s) and performance tools (2000s-2020s). I recently gave a couple of talks about this, including some of my prompts for perforance analysis and optimization and a summary of AI performance engineering in 2026. The videos are below:

For USENIX SREconEU 2026 ([video](https://www.youtube.com/watch?v=LWxB7kdc89k), [slides](https://www.brendangregg.com/Slides/SREcon2026EU_PerformancePrompts.pdf)), 46 minutes:

[YouTube video player](https://www.youtube.com/watch?v=LWxB7kdc89k)

For Linux Plumbers 2026 ([video](https://www.youtube.com/watch?v=RyO7vdjpfes), [slides](https://www.brendangregg.com/Slides/LPC2026_PerformanceToolsAndPrompts.pdf)), 23 minutes:

[YouTube video player](https://www.youtube.com/watch?v=RyO7vdjpfes)

(I mention a lot of engineer names in my Plumbers talk since they were at the venue, but I couldn't tell if they were in the room as it was packed. Steve \[Ftrace\] did walk in during the talk.)

## The Optimization Prompt

"Collect a CPU profile for \<app> from \<continuous profiler> for the last hour and find 10 areas that can be optimized. Don't write code yet, produce an enumerated table of optimizations and the expected speed up based on the CPU profile, sorted by speed up, and include a column for trade-offs/downsides. Search \<internally> and don't include proposals if someone else is working on them or recently pushed a fix. Use subagents."

This is something I've been using in production. My colleagues use something similar, although some of their prompts are very long and wouldn't fit on a slide. Since we're all analyzing the same targets, I had to add the "if someone else" clause, otherwise it kept finding performance wins that a colleague had fixed hours ago, but the fix hadn't been deployed yet. Automating this performance engineering activity into a single prompt is pretty amazing.

## Performance engineers are now speedrunners

You run the previous prompt and identify several optimizations with acceptable trade-offs, so you can now go straight to code, testing, and PRs, all automated (one prompt). Since that earlier prompt printed an enumerated list, I can just say "fix 2, 3, and 7 the usual way" and it knows how to spin up canary/staging/statistical tests, and then move on to the PRs if the results are ok. Staff can fix dozens of performance bugs this way every week. We're speedrunning part of our jobs.

Previously I'd spend maybe a week analyzing a problem, indentifing the root cause(s), exploring possible fixes, running tests and PoCs, and then I'd typically summarize it all for the responsible developer to fix. Teamwork. I keep doing what I'm best at (analysis), and they do what they're best at (fixing their own code). But in todays era, by the time I've figured out possible fixes, AI can takeover and do the tests and PRs itself. AI can also fix things immediately, in minutes, rather than the developer who may be slammed with work and not look at my request until next quarter.

## Software will heal

While I can move faster with AI, so can developers, so there's more code being shipped every week that needs performance attention. I'm working harder than ever. To get ahead of the weekly new regressions, my colleagues (Okay Zed, Cyrus Forbes) have built a fully automated system that runs 24x7 to identify regressions and propose fixes. I mentioned it breifly in the talks, but there's now a blog post about it: [Performance Factory](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/). It still requires a human to approve changes, but the next challenge will be "closing the loop" and letting AI continually fix code all on its own. It's like software will heal.

## AI agents sound smart, but need grading

We're going to see a lot more AI performance solutions in the years ahead for auto-regression fixing, auto-tuning, and analysis (I've talked about [AI-based auto-tuning companies](https://www.brendangregg.com/blog/2025-11-28/ai-virtual-brendans.html) before). AI analyzers in particular can produce output that sounds very clever, but is it accurate and thorough? Something I've realized is critical is to have a way to measure their effectiveness: they need "grading." I've tested different AI analyzers on hundreds of performance puzzles (labs) to see how many each can solve. It's been way harder than I thought it would be. But getting this right will mean we can measure which solutions are best, how much they improve as new models are adopted, and whether the solutions themselves regress as they are developed.

## There's more in the talks

I just wanted to jot down some bits here. Joining an AI frointier lab to work in this new era has been demanding, as there's many new techniques to learn, with staff who move lightning fast, and in a world that's changing by the day. I hope these talks are useful anyway as my view of the performance prompts era in 2026. Maybe it's already in your past, or it's a taste of your future.

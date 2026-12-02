---
title: The Bitter Lesson Ate Your AI Factory
link: https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/
source: hnrss-org
published: 2026-12-02T11:52:13Z
updated: 2026-12-02T11:52:13Z
first_seen: 2026-12-02T16:43:07.823616212Z
authors:
- adtovkat
content: extracted
html: 2026-12-02-the-bitter-lesson-ate-your-ai-factory.html
remote_preview:
  url: https://zmievsa.org/static/social-card.png?v=a51d6c5a9c0070f0
  alt: Stanislav Zmiev's blog
---

For every AI workflow we define, the next model makes it useless.

What’s worse: most of us keep clinging to the outdated workflows for months after they’ve outlived their usefulness.

Remember how everyone was excited about AI code completion? How about prompt engineering? Harness engineering? Spec-driven development? Loop engineering? Software factory? Dark factory? They are all dead because of the [bitter lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html). To summarize it: no matter what "domain knowledge", "harness", or "workflow" you try to integrate above your AI model, it will be outshone by just a larger, smarter model. This happened in chess when the program that beat Kasparov in 1997 won with massive, deep search, not with the human understanding of chess that most researchers had spent years encoding. And it keeps happening to us today.

That’s why whenever somebody tries to build yet another factory or a really constraining skill, I roll my eyes since modern models perform **worse** with these tools. There are even benchmark runs showing that: [Dan Luu tried 26 testing instructions and a few popular testing skills on agents implementing Zstd](https://danluu.com/agentic-testing/), and plain "no additional instructions" did well above average while the popular skills underperformed; [Kun Chen measured that asking agents to do TDD makes them worse](https://x.com/kunchenguid/status/2064196342248030352). On DeepSWE, near-bare mini-swe-agent did as well as or better than Claude Code and Codex CLI.

Every time I discuss outdated and over-engineered AI workflows, I find it useful to remember what problem the workflow is used to solve and what model made it unnecessary:

[![Every workflow dies to the next model](https://zmievsa.org/static/posts/bitter-lesson-graph-6a4adcbf.png)](https://zmievsa.org/static/posts/bitter-lesson-graph-6a4adcbf.png)

- OpenAI o1 made "few-shot", "chain-of-thought", etc. prompting irrelevant because of reasoning
- Sonnet 3.5 gave birth to vibe coding
- Sonnet 3.7 made meticulously crafted prompts irrelevant and moved many people from tab-complete to generating whole functions and modules
- Opus 4 with Claude Code made real agentic coding viable for weekend projects; Opus 4.5 made it viable for work. At that point many people from my bubble started writing 70-80% of code with it, which finished off any hope for AI tab-complete and "compact-your-codebase-into-one-prompt" tools
- GPT-5.4 kept track of a long-running list of tasks without the help of a plan mode, spec-driven development or a Ralph loop, making all three unnecessary. The only part of spec-driven that’s still useful is getting requirements from a user, which is better accomplished by the [`/grill-with-docs`](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) skill
- Fable 5 caught up in terms of not losing track of work and showed us that sufficiently smart models could make good decisions on their own, lowering our need for a variety of guardrails and checks. But it was still too expensive for most people to use as a driver, so "reviewer" workflows got popular: a cheaper model does the work and asks Fable for decisions
- GPT-5.6 Sol along with OpenAI’s outstanding computer/browser use made it possible to delegate much larger and human-y tasks to agents, making MCPs optional for most websites and apps. I have almost forgotten what dashboards for all my infra look like because these days agents are more capable than me at taking actions there
- Opus 5.5 fixed the prose issue of the Claude family and could make good decisions like Fable at a fraction of the cost, removing the need for the "reviewer" workflow and for factories when using frontier models (though arguably factories were not necessary even at GPT 5.6 Sol stage)

Notice the orange curves: the workflows either became popular or kept being popular **after** they got (mostly) useless for frontier models. And the time period between the introduction of the workflow and its death keeps shrinking.

These days a naive and concise prompt into Claude Code with Opus 5.5 will perform significantly better than every AI factory because [factories needlessly constrain Opus](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop). A default Opus 5.5 can make much better decisions by [going beyond the constraints and rules](https://en.wikipedia.org/wiki/Shuhari#Definition) that factories commonly put on it since the written rules cannot foresee every situation and invariant.

The rate of change is so fast that most AI courses and books are outdated by the time they come out. So I advise all readers to instead focus on the short articles the labs publish when they release new models. Except for Gemini, of course: they are too far from the frontier to matter in this discussion.

Many skills and guardrails are still relevant, of course. You still want customization about your flow but each new model requires less and less. So whenever you are trying out or building yet-another-really-modern-AI-workflow, think about the bitter lesson: your workflow is likely already outdated.

What about local models?

I am fully aware that my logic only applies to people using frontier models. Of course, many of these workflows are still valid in the Qwen world, especially if you are aiming at using 27b-sized LLMs. My concern is strictly with the people trying to apply said workflows to frontier, which is still a lot of people.

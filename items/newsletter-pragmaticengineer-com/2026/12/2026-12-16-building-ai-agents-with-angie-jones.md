---
title: Building AI agents with Angie Jones
link: https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones
source: newsletter-pragmaticengineer-com
published: 2026-12-16T17:06:32Z
updated: 2026-12-16T17:06:32Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- Gergely Orosz
summary: Agentic AI Foundation VP Angie Jones explains why roughly 95% AI adoption barely moved shipping speed at Block, and how engineers can build, test, and secure agents of their own.
content: extracted
html: 2026-12-16-building-ai-agents-with-angie-jones.html
remote_preview:
  url: https://substackcdn.com/image/youtube/w_728,c_limit/ASQOSHacnS8
extra:
  audio_type: audio/mpeg
  audio_url: https://api.substack.com/feed/podcast/229504169/a4d04d84f44776886e718bd38775a55a.mp3
  duration_seconds: 4966
---

**Listen and watch now on [YouTube](https://youtu.be/ASQOSHacnS8), [Spotify](https://open.spotify.com/episode/2fG7LaDH87Cfhml2yTPmFj?si=ZF53QMsmS9q9zhjlt8d8Bw) and [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199).** See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

![](https://substackcdn.com/image/fetch/$s_!PDDS!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa3e14da4-b493-4b54-b18d-0b618a4a59f4_1600x140.png)

• **[turbopuffer](https://turbopuffer.com/pragmatic)** – the search database you turn to when you need to scale search by 10-100x, or when you have sensitive data that has to remain isolated. Anthropic, The New York Times, Harvey, and Cognition all run critical search workloads on tpuf. [Check it out](https://turbopuffer.com/pragmatic)

• **[WorkOS Agent Auth](https://agentauth.com)**: the front door for agents. It handles every possible way that agents connect to your app, with controls and monitoring included. [Request early access](https://agentauth.com)

• **[Linear](https://linear.app/pragmatic)** – meet the new Linear: a new way to ship software from the first piece of customer feedback to deployed code. Linear now comes with Signals (understand what customers want) Workbench (their cloud IDE), and their review agent – which all works nicely with your existing agents and tools. Check it out and get [six months of Business for free](https://linear.app/pragmatic).

Almost all engineers at Block used AI – but it didn’t make shipping to production faster. How come?

Today’s guest is [Angie Jones](https://angiejones.tech/), VP of Developer Experience at the Agentic AI Foundation, who’s also a Java Champion, and a maintainer of [Goose](https://goose-docs.ai/), an open-source AI agent. At Block, she headed up AI education, teaching engineers and non-engineers how to use agents. She reflects on what high adoption numbers fail to capture, how Block heavily influenced the MCP protocol as an early design partner, and how productivity improved after more teams started delegating work to agents in Slack and CI.

We talk about Angie’s mental model for agents: the loop, the model, tools, context, and memory. We get into when to use skills versus. AGENTS.md, how Goose combines unit tests with evals, and interesting learnings from Block’s security team “[red-teaming](https://en.wikipedia.org/wiki/Red_team)” Goose.

Angie reflects on losing her job at Block along with everyone else on her team, and how building AI agents creates a similar flow state to that which she experiences during coding.

[www.youtube.com](https://www.youtube.com/watch?v=ASQOSHacnS8)

Here are 10 interesting parts from this chat with Angie:

**1\. Angie became a maintainer of [Goose](https://github.com/aaif-goose), a Rust project, without learning Rust.** Angie is a C++ and Java expert, and never learned Rust – but with AI agents, she can make complex changes ([like this](https://github.com/aaif-goose/goose/commit/40246432dc6cc9a59a20d400c4f252bcd9d12bc1)) to the codebase, relying on the agent to get the syntax right.

[![](https://substackcdn.com/image/fetch/$s_!WIP-!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F71a9f01a-a922-44da-aaf2-e73bc67becfc_940x632.png)](https://substackcdn.com/image/fetch/$s_!WIP-!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F71a9f01a-a922-44da-aaf2-e73bc67becfc_940x632.png)

*Angie is the #5 contributor to Goose by lines added and deleted. Source: [GitHub](https://github.com/aaif-goose/goose/graphs/contributors?from=2024-08-22T03%3A56%3A27.610Z&to=2026-12-13T00%3A00%3A00.000Z)*

**2\. Angie predicted that testing would be crucial with AI back in 2018**. Years before ChatGPT, Angie wrote the blog post ‘[The Reality of Testing in an Artificial World](https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/),’ which argues that AI applications require a *lot more* testing than “deterministic” applications. Angie was talking about ML-based AI systems at the time, but it applies to LLM-based systems.

**3\. Goose was the first-ever MCP client, and Block built it with Anthropic**. At Block, ML engineer Bradley Axen built an AI agent before tool calling was available for AI models. He wrote one-off integrations for every system, and realized some kind of protocol would be helpful. Block reached out to Anthropic, which replied that it was creating a new protocol called MCP – and happened to be seeking a design partner. They teamed up and Block went on to heavily influence the first version of the MCP protocol!

**4\. At Block, 95% of ~3,500 engineers used AI, but developer velocity stayed flat**. Angie looked into it and found out that at the end of 2025 engineers used AI mostly for autocomplete, so she and her team set the goal of making agents members of sprint teams, and be able to pick up tickets from the board. When they started to make progress on AI agents being more autonomous, engineering productivity rose.

**5\. Angie’s AI maturity model:**

- Level 0: not using it

- Level 1: autocomplete

- Level 2: conversational usage

- Level 3: delegating a piece of a bigger task

- Level 4: delegating entire pieces of work

- Level 5: the agent picks its own work and ships it

It’s worth comparing Angie’s model to Steve Yegge’s [eight levels of AI adoption](https://newsletter.pragmaticengineer.com/i/187563524/3-eight-levels-of-ai-adoption).

**6\. Agentic primitives in Angie’s mental model:**

- **The agent loop**: the harness

- **The model**: the likes of Opus or GPT-Sol. It’s stateless and nondeterministic

- **System instructions:** setup instructions passed to the model

- **Tools**: CLIs and MCPs the agent can access to get things done

- **Context + memory**: additional information passed to the model, and a system to store and recall context that does not fit into its context window

**7\. The Agentic AI Foundation ([AAIF](https://aaif.io/)) is the fastest-growing open-source foundation.** Founded by Anthropic, OpenAI, and Block, the AAIF has more than 300 member companies today, and owns 10 projects, including the [MCP](https://aaif.io/projects/model-context-protocol), [OpenSandbox](https://aaif.io/projects/opensandbox), [Agents.md.](http://agents.md) and [Goose](https://aaif.io/projects/goose). One new, exciting project Angie is working on is in agentic commerce: Visa, Shopify, and Stripe meet once a fortnight to make progress on a new agentic protocol for the industry.

**8\. Layoffs at Block were tough**. Block was well ahead of the industry in AI adoption and usage, and early this year the productivity benefits began to show. That all changed in February when Block [laid off 40% of its staff](https://newsletter.pragmaticengineer.com/i/190020609/2-job-cuts-at-block-what-if-ais-not-to-blame). To date, it remains the biggest AI-related layoff in tech. Angie and her team were let go and Angie recalls that she questioned whether she was to blame: after all, if AI adoption was not so high, could have layoffs been smaller? We’ll never know.

Happily, Angie and everyone on the team found new jobs quickly because demand was high for experts in using, teaching, and adopting AI. *This reminds me that it’s never a bad investment to become an expert in a new technology in terms of career stability.*

**9\. Angie believes coding interviews will fall out of favor**. Most employers will be looking for skilled, hands-on users of AI, in terms of being able to use agents, and – more importantly – they’ll value experience and a track record of building and deploying agents.

**10\. “Start building agents from scratch** ***now.*****” Angie’s advice to engineers**, in her words:

> “The time is coming very soon when you’ll be expected to create agents for your company or build agentic capabilities into customer-facing applications.
>
> \[An engineer should ask\] what differentiates them as an *engineer* from the “Bob” in marketing, who’s a beast at *using* these agents?”

I agree: we engineers need to be able to build reliable agents, reason about them – and make sensible tradeoffs – as well as use them. Angie’s advice is to pick a framework (she likes [Mastra](https://mastra.ai/)) and start building an agent that does anything *except* coding; you’ll develop valuable skills in building a new primitive.

**•** [Inside OpenAI’s agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

**•** [Inside Ramp’s AI Transformation](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation)

**•** [Steve Yegge on AI Agents and the Future of Software Engineering](https://newsletter.pragmaticengineer.com/p/steve-yegge-on-ai-agents-and-the)

**•** [Building MCP servers in the real world](https://newsletter.pragmaticengineer.com/p/mcp-deepdive)

**•** [MCP Protocol: a new AI dev tools building block](https://newsletter.pragmaticengineer.com/p/mcp)

**•** [A pragmatic guide to LLM evals for devs](https://newsletter.pragmaticengineer.com/p/evals)

**•** [Formal methods with Hillel Wayne](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)

**•** [AI Skills with Matt Pocock](https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock)

**•** [Context engineering with Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)

**•** [From IDEs to AI Agents with Steve Yegge](https://newsletter.pragmaticengineer.com/p/from-ides-to-ai-agents-with-steve)

[00:00](https://www.youtube.com/watch?v=ASQOSHacnS8) Intro

[03:08](https://www.youtube.com/watch?v=ASQOSHacnS8&t=188s) How Angie got into tech

[05:56](https://www.youtube.com/watch?v=ASQOSHacnS8&t=356s) Twitter

[07:39](https://www.youtube.com/watch?v=ASQOSHacnS8&t=459s) Test Automation University

[09:35](https://www.youtube.com/watch?v=ASQOSHacnS8&t=575s) From Java Champion to Rust maintainer

[15:26](https://www.youtube.com/watch?v=ASQOSHacnS8&t=926s) Goose at Block

[18:50](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1130s) Rolling out agents across Block

[20:02](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1202s) High AI adoption at Block barely impacted shipping speed

[21:36](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1296s) AI agent building blocks

[25:08](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1508s) The building blocks of an AI agent

[27:56](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1676s) The agent loop

[31:37](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1897s) MCP, CLIs, skills, and AGENTS.md

[35:24](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2124s) Model routing

[39:19](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2359s) The Agentic AI Foundation

[45:17](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2717s) How to build your first agent

[48:31](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2911s) Making agents reliable

[56:57](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3417s) Evals and testing agents

[1:01:25](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3685s) Agent security

[1:06:35](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3995s) Why Angie doesn’t miss writing code

[1:11:57](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4317s) Advice for engineers who love coding

[1:14:30](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4470s&pp=0gcJCWYAwfN6Pr3D) Block’s layoffs

[1:20:50](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4850s) Book recommendation

[1:21:17](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4877s) Takeaways

**Where to find Angie Jones:**

• Website: [https://angiejones.tech/](https://angiejones.tech/)

• LinkedIn: [https://www.linkedin.com/in/angiejones/](https://www.linkedin.com/in/angiejones/)

• X: [https://x.com/techgirl1908/](https://x.com/techgirl1908/)

• GitHub: [https://github.com/angiejones](https://github.com/angiejones)

**Book recommendations:**

• Thinking in Systems: A Primer by Donella H. Meadows: [https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/](https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/)

**Links**

• Formal methods with Hillel Wayne on The Pragmatic Engineer Podcast (YouTube):

[www.youtube.com](https://www.youtube.com/watch?v=KSkcgIYQy0U)

• Angie’s 2018 article, The Reality of Testing in an Artificial World: [https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/](https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/)

• Angie’s article, Did Skills Kill MCP?: [https://angiejones.tech/did-skills-kill-mcp/](https://angiejones.tech/did-skills-kill-mcp/)

• Skill Issue: Why Your AI Agent Still Sucks (All Things Open 2026): [https://2026.allthingsopen.org/sessions/skill-issue-why-your-ai-agent-still-sucks](https://2026.allthingsopen.org/sessions/skill-issue-why-your-ai-agent-still-sucks)

• Building an Autonomous Engineering Org (AI Engineer talk): [https://ai.engineer/talks/building-an-autonomous-engineering-org](https://ai.engineer/talks/building-an-autonomous-engineering-org)

• System designers now: [https://mega.dev/system-designers-now](https://mega.dev/system-designers-now)

• Steve Yegge’s Welcome to Gas Town: [https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04)

• Gergely’s deep dive, The great engineering leader career break: [https://newsletter.pragmaticengineer.com/p/the-great-engineering-leader-career-break](https://newsletter.pragmaticengineer.com/p/the-great-engineering-leader-career-break)

• Kent Beck’s Augmented Coding: Beyond the Vibes:

• Test Automation University: [https://testautomationu.applitools.com/](https://testautomationu.applitools.com/)

• Angie’s talk, The Reality of Testing in an Artificial World:

[www.youtube.com](https://www.youtube.com/watch?v=ouLawtQ87Dw)

• Angie’s post about goose fixing a bug from Slack: [https://www.linkedin.com/posts/angiejones_i-dont-think-most-people-get-just-how-much-activity-7382399518987689985-69Lw](https://www.linkedin.com/posts/angiejones_i-dont-think-most-people-get-just-how-much-activity-7382399518987689985-69Lw)

• Angie’s talk, Build Systems, Not Code:

[www.youtube.com](https://www.youtube.com/watch?v=ZD9-4fW2HhM)

• Agentic AI Foundation: [https://aaif.io/](https://aaif.io/)

• The Linux Foundation announcement introducing AAIF, MCP, goose, and AGENTS.md: [https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-Agentic-ai-foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-Agentic-ai-foundation)

• The MCP specification release that introduced a stateless protocol core: [https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)

• Jack Dorsey’s letter on Block’s February 2026 layoffs: [https://www.sec.gov/Archives/edgar/data/1512673/000119312526076557/d108590dex991.htm](https://www.sec.gov/Archives/edgar/data/1512673/000119312526076557/d108590dex991.htm)

• OWASP Top 10: [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)

• OWASP GenAI Security Project: [https://genai.owasp.org/](https://genai.owasp.org/)

**Technologies, tools, and vendors**

• goose: [https://github.com/block/goose](https://github.com/block/goose)

• Model Context Protocol (MCP): [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)

• AGENTS.md: [https://agents.md/](https://agents.md/)

• Agent Skills: [https://agentskills.io/home](https://agentskills.io/home)

• Mastra: [https://mastra.ai/](https://mastra.ai/)

• Applitools: [https://applitools.com/](https://applitools.com/)

• Jev by TypeSafe AI (decision model): [https://typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

—

Production and marketing by [Pen Name](https://penname.co/).

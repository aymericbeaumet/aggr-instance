---
title: 'Building a bare-metal cloud provider with 48 people: Railway'
link: https://newsletter.pragmaticengineer.com/p/building-a-bare-metal-cloud-provider
source: newsletter-pragmaticengineer-com
published: 2026-12-09T16:27:02Z
updated: 2026-12-09T16:27:02Z
first_seen: 2026-12-09T18:48:32.304170480Z
authors:
- Gergely Orosz
summary: Railway founder Jake Cooper explains how a team of fewer than 50 built a bare-metal cloud, runs it remotely, and gives engineers room to work with AI.
content: extracted
html: 2026-12-09-building-a-bare-metal-cloud-provider-with-48-people-railway.html
remote_preview:
  url: https://substackcdn.com/image/youtube/w_728,c_limit/S6r0rjsbcGg
extra:
  audio_type: audio/mpeg
  audio_url: https://api.substack.com/feed/podcast/228357006/baede7e3b9017dccb18fdd0ed8604eb5.mp3
  duration_seconds: 5863
---

**Listen and watch now on [YouTube](https://youtu.be/S6r0rjsbcGg), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD).** See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

![](https://substackcdn.com/image/fetch/$s_!UGrj!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F46ec67cf-a95b-4452-aab0-250084c1efcf_1600x140.png)

• **[turbopuffer](http://turbopuffer.com/pragmatic)** – companies like Anthropic, Cognition, and Notion build their search infrastructure on turbopuffer because it is insanely reliable and performant at the frontier of AI scale. It also powers [The Pragmatic Engineer search](http://pragmaticengineer.com/search) site. [Sign up today](http://turbopuffer.com/pragmatic) and start building.

• **[Antithesis](https://antithesis.com/pragmatic)** – Verify your system’s correctness without human review or traditional integration tests, and avoid bugs and outages. *Railway is an Antithesis customer, and although I did not ask, Jake enthusiastically mentioned Antithesis during the episode.*

[Antithesis launched a plugin](https://antithesis.com/blog/2026/plugin-launch/?utm_medium=podcast&utm_campaign=pragmatic_2026&utm_source=pragmatic&utm_content=pragmatic_20260513&discount=PRAGMATIC) that makes your coding agent effective at finding and fixing bugs. There’s also a new, self-service Team plan for $2,999/month. Use the code PRAGMATIC50 for 50% off your first month. [Learn more](https://antithesis.com/pragmatic)

• **[Linear](https://linear.app/pragmatic)**: the product development tool that works seamlessly, with hundreds of engineers and thousands of agents generating even more changes. Most recently, Zalando [migrated over](https://linear.app/customers/zalando) 3,000 engineers and 19,000 GitHub repos to Linear. Get [six months of Linear for Business for free](https://linear.app/pragmatic).

How do you build a cloud provider from scratch, running bare metal servers, in 2026?

Today’s guest is Jake Cooper, founder and CEO of Railway, a startup founded in 2020 which has racked up more than 5 million users, and is the 11th fastest-growing startup by revenue on [the Ramp 100 list](https://ramp.com/ramp-rate-top-100). After leaving Uber, Jake built a simple tool to spin up Postgres instances; fast forward to today and Railway designs its own racks, runs them remotely, and rents cloud capacity when demand outpaces purchasable hardware. Incredibly, the company is still less than 50 people!

We get into the math behind the move to bare metal servers, how Railway’s orchestrator decides where to move workloads, and what made Jake yank a cable on a rack serving production traffic without knowing what would happen next. Jake tells us why he’d rather have started off with Rust, how rising CPU prices affect the business, and why AI agents can’t stop recommending the platform.

We get into the six-week onboarding process, unlimited AI spending, what Jake values most in engineers – and also why devs there hardly ever work weekends. And of course, we dig into the security incident in October, previously [analyzed in-depth](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/), including why the Railway engineering team paused builds while asking customers to rotate credentials, even though it meant customers could not redeploy their services with the rotated credentials!

[www.youtube.com](https://www.youtube.com/watch?v=S6r0rjsbcGg)

I found this discussion very interesting – it’s not rare to talk with a team who built a bare metal data center at scale, from scratch! Here are 14 areas that I especially enjoyed talking about with Jake:

**1\. Railway might not exist if Uber hadn’t cut jobs during the pandemic**. In March 2020, Uber’s ridesharing business collapsed overnight due to the Covid-19 outbreak. Jake was in his early twenties and felt comparatively relaxed about the prospect of losing his job at Uber in the predicted 20% cuts to staff, so he decided to “volunteer as tribute” and went on the layoff list. He was duly let go and Railway was founded a few months later.

**2\. Railway started as a way to avoid AWS’s difficult dashboard**. While at Uber, Jake hated going through the hopelessly designed, unintuitive, hard-to-use AWS dashboard whenever he wanted to spin up a Postgres instance. So, he created a tool that provisioned Postgres over a REST API. Then, he added the ability to kick off Redis and MySQL. People started asking to use it and Jake discovered demand for infrastructure provisioning that’s much more smooth than what AWS offers!

**3\. Railway’s original promise: spin up any database in under five seconds**. When launching the company, Jake’s goal was to make infrastructure fast, so he set the SLA for database provisioning to never take more than five seconds. The principle of working with infrastructure to keep it *very* *fast* has remained.

**4\. Railway’s board members thought Jake was crazy to want to build data centers**. A series of bad GCP outages gave Jake the idea for the company to build out its own bare metal data centers. This flew in the face of conventional wisdom which decrees that it’s uneconomical to build your own data center, and even large neoclouds like Vercel run on top of the likes of AWS and GCP. It reportedly takes four years for a server to “pay back” the investment in it, but Jake ran the numbers and he found it would only take 2.5 months to pay back the cost of each server, considering hardware prices and what Railway was charging for its product! *Jake also mentions that the payback period increased as hardware became more expensive, but it still makes sense.*

**5\. Railway has a smart way to run data centers without onsite engineers**. The company designs fully redundant machines. They designed their own racks and took the chance to make all components double or triple redundant, like the networking card, CPU, power supply, storage, etc. An engineer dared Jake to pull out a cable from a machine running production workloads. Jake did and nothing happened, proving the built-in redundancy worked.

**6\. Railway’s way of building and its support forum make the company highly recommended by AI agents**. The support forum, [Central Station](https://station.railway.com/), was designed to be more like Stack Overflow than something like Intercom and Zendesk. Railway engineers’ answers to questions from users and their agents mean there’s a knowledge base running to hundreds of thousands of documents – and AI agents have been trained on it!

[![](https://substackcdn.com/image/fetch/$s_!tN5X!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b21bf12-85d0-4385-aea7-69d53babf1af_2048x1329.png)](https://substackcdn.com/image/fetch/$s_!tN5X!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b21bf12-85d0-4385-aea7-69d53babf1af_2048x1329.png)

Railway Central: a custom-built support forum that agents also happen to prefer

**7\. 70%of Railway users are AI agents** – **it was 5% in January**. Railway was right to bet on AI agents becoming more important in infra purchase and operational decisions. Jake said that managing Railway through Claude or Cursor is far more common now than using the web dashboards.

**8\. They are feeling the CPU crunch**. We previously covered the [trend of CPU shortages](https://newsletter.pragmaticengineer.com/p/the-pulse-191-a-new-trend-of-cpu), and Jake confirmed it’s impacting Railway: it’s commonplace that by the time they confirm an order, prices moved up 20-30% from an already recent quote. They buy when they can, and Jake is pretty confident that the business will grow with AI. He says:

“Inference makes tokens. Tokens make code. And code has to be hosted somewhere!”

**9\. If Jake started Railway today, his language of choice would be Rust**. Railway was originally built using TypeScript and Go, but Jake expects to remove all of Go from Railway’s stack next year. Rust is so powerful because of its best-in-class performance, paired with how well it fits into the “agent validation loop.” During compile time, Rust flags up far more types of error than other languages.

**10\. Railway heavily invests in formal testing and built a Rust file system with agents and formal validation**. They use [Stateright](https://github.com/stateright/stateright) (model checker for implementing distributed systems), [TLA+](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne) and [Antithesis](https://antithesis.com/pragmatic) for systems verification and validation. They also built a custom distributed filesystem in Rust: it writes files to NVMe, gets a quorum from peers, and then copies files to NAS. The team built it using AI agents and formal verification.

**11\. “Fight fire with fire” – a major learning from October’s security incident**. Railway [was breached](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/) in October, and the company has since published a [thoroughly detailed postmortem](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/). One big learning has been to try and “hack” themselves on a continuous basis. “Fighting fire with fire” like this involves running abliterated models against their own codebase before attackers do. It also means hardening services and removing all unnecessary, risky access, plus a clear comms policy for when needed. Jake believes that going for broad, public security disclosure is the way to go, and is what they’ve been doing.

**12\. There’s a six-week onboarding process, and engineers don’t have to work weekends**. The phases of onboarding:

- Week 1-2: five onboarding tasks, each of which is trivial enough to validate when finished.

- Week 3-4: two more complex projects to plan, and an oncall shift to get a sense of how systems work.

- Week 5-6: an engineer should be able to answer the question of what the company needs next, and then go and build it.

Jake also has an unconventional view about work on weekends compared to many startup founders:

[![](https://substackcdn.com/image/fetch/$s_!QewU!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa672280-d401-46a4-b317-840a9eb054c2_1170x518.png)](https://substackcdn.com/image/fetch/$s_!QewU!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa672280-d401-46a4-b317-840a9eb054c2_1170x518.png)

*Healthy balance: Jake dislikes working on weekends. Source [Jake Cooper](https://x.com/JustJake/status/1933589205034442797?s=20)*

Jake pushes back hard against the “996” model (9am to 9pm 6 days a week) on the basis that it’s a brutal schedule which leaves no energy for creativity. Despite that, Jake works five-and-a-half days since he’s a founder with a large vested stake in the company.

**13\. The lifespans of systems at AI hypergrowth companies will be shorter, he expects.** “\[Back in the day\] when building really solid systems, we designed for an 18-month period, for 1-2 orders of magnitude of growth,” Jake says. “Now, I argue it’s 6-9 months at best – but the growth is still one to two orders of magnitude. So, the burden of excellence goes up a lot for the engineering stuff. Also, you should be writing an almost infinite number of tests. They’re basically free now.”

**14\. Jake’s take on what differentiates standout engineers**: He identifies taste, structure, and agency as the key ingredients. **Taste** renders the ability to create solid, well thought-out designs. **Structure** allows creation of good, clear patterns for agents to follow and avoid sloppy code. **Agency** means everyone at Railway is expected to come up with work that matters, and then execute on it. My sense is that this agency is how Railway has been able to grow so large, to 5 million+ customers, with a team of under 50 people.

• [The Pulse: What can we learn from the Railway hack?](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/)

• [Pushing software engineering limits with “napkin math”](https://newsletter.pragmaticengineer.com/p/pushing-software-engineering-limits)

• [Inside Uber’s move to the Cloud](https://newsletter.pragmaticengineer.com/p/uber-move-to-cloud)

• [Scaling Uber with Thuan Pham (Uber’s first CTO)](https://newsletter.pragmaticengineer.com/p/scaling-uber-with-thuan-pham-ubers)

• [The history of servers, the cloud, and what’s next](https://newsletter.pragmaticengineer.com/p/the-history-of-servers-the-cloud)

• [Startups on hard mode: Oxide. Part 1: Hardware](https://newsletter.pragmaticengineer.com/p/oxide)

• [How to debug large, distributed systems: Antithesis](https://newsletter.pragmaticengineer.com/p/antithesis)

• [How Uber Built its Observability Platform](https://newsletter.pragmaticengineer.com/p/how-uber-built-its-observability-platform)

• [Software correctness & supply chain security, with Sean Allen](https://newsletter.pragmaticengineer.com/p/software-correctness)

[00:00](https://www.youtube.com/watch?v=S6r0rjsbcGg) Intro

[02:56](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=176s) Railway’s scale today

[04:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=254s&pp=0gcJCWMAwfN6Pr3D) Uber

[08:27](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=507s&pp=0gcJCWMAwfN6Pr3D) How Railway started

[15:08](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=908s) Railway’s original pitch

[19:45](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1185s) The tech stack

[26:04](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1564s) Railway’s orchestrator

[31:16](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1876s&pp=0gcJCWMAwfN6Pr3D) The CPU shortage

[35:08](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2108s) AI-driven growth

[40:39](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2439s) Google Cloud outages that pushed Railway to bare metal

[45:19](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2719s) The economics of bare metal

[50:33](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3033s) Running data centers “remotely”

[53:20](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3200s) Returning to Google Cloud

[56:13](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3373s) How Railway builds software

[59:05](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3545s) Coding agents, sandboxes, and a custom filesystem

[1:01:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3674s) How a team of 48 runs a cloud

[1:04:57](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3897s) Why engineers rarely work weekends

[1:09:41](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4181s) AI spending without a cap

[1:12:45](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4365s) Railway’s six-week onboarding

[1:18:27](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4707s) Railway’s October security incident

[1:30:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5414s&pp=0gcJCWMAwfN6Pr3D) What great engineers do in the AI era

[1:33:57](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5637s) Book recommendation

[1:36:54](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5814s) Takeaways

**Where to find Jake Cooper:**

• Website: [https://justjake.me/](https://justjake.me/)

• X: [https://x.com/JustJake](https://x.com/JustJake)

• LinkedIn: [https://www.linkedin.com/in/thejakecooper/](https://www.linkedin.com/in/thejakecooper/)

• GitHub: [https://github.com/JakeCooper](https://github.com/JakeCooper)

**Book recommendations:**

• Getting to Yes: Negotiating Agreement Without Giving In by William L. Ury and Roger Fisher: [https://www.amazon.com/dp/0395631246/](https://www.amazon.com/dp/0395631246/)

• Designing Data-Intensive Applications by Martin Kleppmann: [https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)

• Clean Code by Robert C. Martin: [https://www.oreilly.com/library/view/clean-code-a/9780136083238/](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)

• Code Complete by Steve McConnell: [https://www.oreilly.com/library/view/code-complete-2nd/0735619670](https://www.oreilly.com/library/view/code-complete-2nd/0735619670)

**Links**

• Railway: [https://railway.com/](https://railway.com/)

• Railway’s Metal migration announcement: [https://railway.com/changelog/2025-06-27-metal-migration-complete](https://railway.com/changelog/2025-06-27-metal-migration-complete)

• Railway Metal Gen 2: [https://blog.railway.com/p/railway-metal-gen-2](https://blog.railway.com/p/railway-metal-gen-2)

• Railway’s October 21 security incident report: [https://blog.railway.com/p/incident-report-october-security-incident](https://blog.railway.com/p/incident-report-october-security-incident)

• Railway Central Station, the public support forum: [https://station.railway.com/](https://station.railway.com/)

• Uber Engineering on testing with isolated traffic: [https://www.uber.com/us/en/blog/simplifying-developer-testing-through-slate/](https://www.uber.com/us/en/blog/simplifying-developer-testing-through-slate/)

• Code Complete with Steve McConnell on The Pragmatic Engineer Podcast:

[www.youtube.com](https://www.youtube.com/watch?v=iPKmcLxuS_A)

• Railway live stats: [https://railway.com/stats](https://railway.com/stats)

• Railway’s move off Google Cloud:

> Jake @JustJake
>
> Last month, we completed our Metal migration, turning off our Google Cloud machines This month, we deleted them ✌️
>
> [@JustJake on X](https://x.com/JustJake/status/1956485183638737234)

• Jake’s take on working weekends:

> Jake @JustJake
>
> My hot startup take is that you should almost never work weekends My even hotter take is that if you are working weekends, you didn't go hard enough during the week or you suck at planning
>
> [@JustJake on X](https://x.com/JustJake/status/1933589205034442797)

**Technologies, tools, and vendors**

• PostgreSQL: [https://www.postgresql.org/](https://www.postgresql.org/)

• Redis: [https://redis.io/](https://redis.io/)

• Cadence: [https://cadenceworkflow.io/](https://cadenceworkflow.io/)

• Temporal: [https://temporal.io/](https://temporal.io/)

• Go: [https://go.dev/](https://go.dev/)

• TypeScript: [https://www.typescriptlang.org/](https://www.typescriptlang.org/)

• Rust: [https://www.rust-lang.org/](https://www.rust-lang.org/)

• TLA+: [https://lamport.azurewebsites.net/tla/tla.html](https://lamport.azurewebsites.net/tla/tla.html)

• Stateright: [http://github.com/stateright/stateright](http://github.com/stateright/stateright)

• Envoy: [https://www.envoyproxy.io](https://www.envoyproxy.io)

• Railway for Agents, including the Railway MCP: [https://docs.railway.com/agents](https://docs.railway.com/agents)

• Google Cloud: [https://cloud.google.com/](https://cloud.google.com/)

• Amazon Web Services: [https://aws.amazon.com/](https://aws.amazon.com/)

• OpenCode: [https://opencode.ai](https://opencode.ai)

• Fireworks AI: [https://fireworks.ai](https://fireworks.ai)

• M3 / Chronosphere: [https://m3db.io](https://m3db.io)

—

Production and marketing by [Pen Name](https://penname.co/).

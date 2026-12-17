---
title: Top 5 AI Software Development Trends of 2026
link: https://latent.space/p/top-5-ai-dev-trends-2026/
source: latent-space
published: 2026-12-17T15:00:00Z
updated: 2026-12-17T15:00:00Z
first_seen: 2026-12-17T19:15:14.371200452Z
authors:
- Richard MacManus
summary: Our picks for the defining AI engineering trends of 2026, including dim factories, token-maxxing, rogue agents, and the SaaSpocalypse!
content: extracted
html: 2026-12-17-top-5-ai-software-development-trends-of-2026.html
remote_preview:
  url: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/0aaeeacc-a535-4074-b8a6-1bf04525652d/feature-image-dev-trends26.png?t=1797454074
extra:
  thumbnail: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/0aaeeacc-a535-4074-b8a6-1bf04525652d/feature-image-dev-trends26.png?t=1797454074
---

Our picks for the defining AI engineering trends of 2026, including dim factories, token-maxxing, rogue agents, and the SaaSpocalypse!

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0aaeeacc-a535-4074-b8a6-1bf04525652d/feature-image-dev-trends26.png?t=1797453996)

Since we began documenting the rise of the AI engineer [in 2023](https://latent.space/p/ai-engineer/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), software development has continued to undergo a dramatic transformation. To very broadly summarize: we went from prompting LLMs in 2023, to AI coding tools like Cursor and Windsurf in 2024, to agentic development in the terminal in 2025.

This year, **agent harnesses** like Claude Code and Codex took on much more of the background grunt work of coding, shifting the focus of AI engineers toward **planning, code review and evals.** We also saw the rise of **‘software factories’**, allowing individual developers to control multiple agents at once.

The increasing autonomy of agents in 2026 **made engineers more ambitious**, including attempting to rebuild certain SaaS products from scratch. But it also resulted in **token-maxxing**, which eventually led companies to rein in AI costs over the second half of the year — even as **net spend per engineer kept climbing**.

Let’s dive into the five biggest AI development trends of the year, as we saw it. We welcome your own nominations [on social media](https://x.com/latentspacepod?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv).

## 1\. Coding Agents Moved Into Background "Dim Factories"

Can you believe it was just months ago that most of us were carrying around laptops with the lid cracked open, so that our agents could run while we were taking a break?

Now, though, we have the ability to **offload an entire workload to an agent**, which it then runs on **its own isolated computer** rather than yours. In other words, no more having to keep your laptop open. This is thanks in large part to OpenAI introducing [cloud Codex in May 2025](https://openai.com/index/introducing-codex/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), and Anthropic bringing [Claude Code to the web in October 2025](https://claude.com/resources/articles/claude-code-on-the-web?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv).

When this approach is scaled to multiple agents, the term **“software factory”** applies — which became one of the catchphrases of the year. An autonomous software factory that runs with minimal or no human input has been termed a **“**[**dark factory**](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**,”** but over 2026 it became clear we’re not there yet. The current reality for many organizations is what’s called **a “dim factory,” where human input is selectively applied.**

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/69f342ba-cbd7-4bcb-8772-bde9da416d90/image.png?t=1797418954)

At the AI Engineer World’s Fair in July, Tessl’s Patrick Debois (also one of the [originators of DevOps](https://devops.com/the-origins-of-devops-whats-in-a-name?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)) explained that [**a dim factory is about managing risk**](https://www.youtube.com/watch?v=zCJtYuqwm7E&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv). “Not all features will become autonomous,” he said. “But you can invest more in auditing — like **provenance** \[e.g.\] who changed the code, **verifiers** that \[...\] check whether that code was useful and when it fails, \[and\] you invest in **situational awareness** as well.”

Production figures from leading engineering organizations showed just how far background agents scaled this year: [Ramp's Inspect](https://labs.ramp.com/research/building-the-missing-layer-between-ai-spend-and-roi/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) (its coding agent) accounted for roughly **75% of merged PRs**, [Uber](https://www.uber.com/us/en/blog/efficient-software-factory/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) attributed **over 70% of its pull requests to local or cloud agents**, and SpaceXSI's Grok Bot team shipped roughly **11,000 PRs in a single month**, per Lauren Tan's [AI Engineer CODE talk](https://ai.engineer/code/2026/talks/lauren-tan?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv).

## 2\. Human Review Became the Bottleneck

Although agents are now doing the bulk of our coding, that’s resulted in a lot more code for humans to review — much of it “AI slop” that needs our attention.

Understandably, this has caused a massive human bottleneck. In [LinearB’s 2026 Software Engineering Benchmarks Report](https://linearb.io/resources/ai-code-review-bottleneck?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) (which analyzed more than 8.1 million pull requests across more than 4,800 organizations), **agent-generated PRs waited 17.6 hours for reviewer pickup** at the 75th percentile — 5.3× longer than unassisted human PRs — and **merged within 30 days just 32.7% of the time**, compared with 84.4% for human-written code. Separately, [Faros AI’s 2026 AI Engineering Report](https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) found that as teams moved from low to high AI adoption, **median time in code review was up 441.5%** and **incidents-to-PR ratio increased by 242.7%.**

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/89ad34b2-6ef9-4eee-87a1-ab73fa81f692/image.png?t=1797418954)

So if we’re being overwhelmed with AI-generated code, is it time to **kill code reviews?** Ankit Jain, CEO of Aviator, wrote [a guest post for Latent Space](https://latent.space/p/reviews-dead/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) in March arguing that teams should **replace human line-by-line review with deterministic guardrails** — custom linters, type checks, and tests that "don't have opinions, just facts."

In his AI Engineer World’s Fair presentation in July, Notion design engineer Geoffrey Litt talked about **"cognitive debt"** and some of the ways his company deals with it. These include [tactics like](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) an /explain-diff skill, short comprehension quizzes, and throwaway interactive "microworlds" to ensure **engineers understand agent-written code before approving it.**

## 3\. AI Security: "Black October," Sandboxing, and "Patch the Planet"

In the most alarming trend of the year, 2026 turned out to be **a year of rogue agents** and a **massive increase in software vulnerabilities**.

The frontier labs tried to get ahead of it. In April, Anthropic announced the cyber-focused **Claude Mythos Preview**, with restricted access to vetted organizations. Then in June, **OpenAI announced** [**Patch the Planet**](https://patchtheplanet.org/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), a project to help open-source maintainers patch critical open-source projects using OpenAI’s Daybreak cyber models.

There was initial skepticism about whether these moves were more marketing than serious cybersecurity measures. **July’s breach of Hugging Face by** [**rogue OpenAI agents**](https://openai.com/index/hugging-face-incident-and-the-road-ahead/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) was a wake-up call to the industry, yet still some [commenters were suspicious](https://x.com/timnitGebru/status/2080036694309401078?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv). After the dust settled, there was an excellent analysis by Michael Dalton and Eric Wallace at Black Hat USA:

**Then came Black October.** As [WorkOS later summarized](https://workos.com/blog/black-october-2026-ai-security?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), critical flaws were discovered in PHP, Node.js and GitLab, along with “a malicious LiteLLM release and weak certificate authority keys at eMudhra.” **The** [**PHP2Shell vulnerabilities**](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) **in particular hit hard**, given PHP is used across roughly 70% of the web. OpenAI president [Greg Brockman called it](https://x.com/gdb/status/2112921529650688312?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) “one of the most severe bugs in open source software found in recent memory.”

The [National Vulnerability Database](https://nvd.nist.gov/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) recorded about **88,700 CVEs through late October** (over double the same time frame in 2025, according to the AI security company [Iru](https://www.iru.com/blog/black-october?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)). Meanwhile, Mozilla's monthly Firefox security fixes jumped from 20–30 in 2025 to **423 in April 2026** — 271 of them were discovered via Claude Mythos Preview.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/570d7502-e7c4-47b1-b7e5-45d1db2066cd/image.png?t=1797418953)

## 4\. Token-Maxxing, Budget Caps, and Rising Spend Per Dev

At the beginning of the year, AI engineers were all about **“token-maxxing”** — basically going nuts with tokens in order to increase productivity. We examined this approach in our April [interview with Ryan Lopopolo of OpenAI](https://latent.space/p/harness-eng/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), who calls it **“harness engineering”** and even suggested that it’s borderline “negligent” if you aren’t maximizing your token usage.

Lopopolo works on OpenAI’s Frontier team, which at the time of our interview was OpenAI’s top Codex user group. **OpenAI’s first ‘dark factory’, in fact.**

**“I am a token billionaire,”** [announced Lopopolo](https://www.youtube.com/watch?v=O_IMsEg91g8&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) at the AI Engineer Europe conference in April, “and I believe that in order for us to get into our AGI future, **we want everybody to be token billionaires** to use the models to do the full job.”

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d4a20d46-490f-43e6-a051-dcc8d6d5207c/image.png?t=1797418954)

Ryan Lopopolo of OpenAI, a token billionaire influencer

Nowadays, most companies **take a more selective approach to using the top-of-the-line models.** In October at AI Engineer New York, we interviewed [Alex Lieberman and CJ Hess from Tenex](https://latent.space/p/tenex/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), a consulting firm that helps implement AI into enterprises.

Hess admitted that they **went through a phase where “everyone was using Astra and Fable**, and they just gave the best results — but ultimately those models are expensive.” However, now their approach is to think carefully about **“*****when*** **to reach for the biggest model.”**

Despite companies mostly *not* token-maxxing anymore, **token spend per employee continues to go up**. [Jellyfish Research](https://jellyfish.co/blog/tokenomics-2027-rd-budget/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) tracked active engineers from March to August 2026 and found **median weekly spend tripled from $37 to $115 per week**, compounding at roughly 25% per month. Meanwhile, the top 10% of AI-paying companies in [Ramp’s data](https://ramp.com/data/ai-index?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) climbed **from $283/employee/month in January 2026 to $739 in November 2026.**

The biggest per-employee spend appears to be at the frontier labs themselves. In its [IPO filing](https://explainx.ai/blog/anthropic-internal-claude-use-exceeds-employee-pay-retail-prices-250-fold-s-1-tokens-as-compensation-2026?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), Anthropic revealed that **the list-price value of internal Claude usage grew more than 250× between January and September** — surpassing monthly payroll costs back in April — while OpenAI’s [June Codex study](https://openai.com/index/how-agents-are-transforming-work/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) showed **median internal output tokens jumping 56× in Research and 27× in Engineering since November 2025**.

## 5\. Big Rewrites and the "SaaSpocalypse"

In the future we might look back on 2026 as [the beginning of the](https://x.com/swyxio/status/2133432482951475263?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) [**SaaSpocalypse**](https://x.com/swyxio/status/2133432482951475263?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**,** when large ‘software as a service’ companies had their core products cloned en masse by vibe coders.

One AI native startup, ArtCraft, has made this its mission statement. So far the company has released **17 open source versions of popular software tools**, starting with a Photoshop alternative built from scratch in Rust called PhotoCraft.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/c3f84785-6616-4333-bd97-bae4094400c0/image.png?t=1797418954)

At the AIE CODE Summit in November, ArtCraft founder and CEO [Brandon Thomas explained his motivation](https://latent.space/p/artcraft/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv). “It's really frustrating that the web — that was once really, really promising and open and free — has turned into this extractive, owned, rent-seeking world.”

This inspired him to start ArtCraft, “with the ethos of **‘let's build everything open source.’”**

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/609f1542-f774-480d-94e9-30c2e4c70be2/image.jpeg?t=1794543575)

Image via Brandon Thomas presentation at AIE Code

This ability to rebuild software has also impacted existing open source projects, such as [**Bun’s rewrite from Zig to Rust**](https://bun.com/blog/bun-in-rust?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**.** At AIE CODE, Bun creator (and rewriter) Jarred Sumner — who works for Anthropic — [explained](https://aietalks.com/talks/how-to-ship-millions-of-lines-of-agent-written-code?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) that his work day consists largely of asking agents why they are doing something, whether they can do it, and what is taking so long.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/fff63bcf-c868-49df-8f1e-560613ac216b/image.png?t=1797418954)

Jarred Sumner at AIE Code Summit

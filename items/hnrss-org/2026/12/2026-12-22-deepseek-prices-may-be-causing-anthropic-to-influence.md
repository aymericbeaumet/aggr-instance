---
title: DeepSeek prices may be causing Anthropic to influence government regulations
link: https://mutable.cc/blog/deepseek-is-crushing-anthropic/
source: hnrss-org
published: 2026-12-22T02:18:16Z
updated: 2026-12-22T02:18:16Z
first_seen: 2026-12-22T03:49:10.579589758Z
authors:
- '0xbadcafebee'
content: extracted
html: 2026-12-22-deepseek-prices-may-be-causing-anthropic-to-influence.html
---

DeepSeek's low open model prices may be hurting Anthropic's ability to compete, causing Anthropic to lobby for "frontier" control of the entire AI market

## Tracking AI cost

I use AI for coding and research. I'm sometimes a bit of a penny-pincher, so I want to get the most value for my dollar.

One of [my pet projects is tracking AI inference cost](https://peterwwillis.github.io/calculate-ai-cost/), particularly AI subscriptions.

Many things change between AI models, providers, etc. It's hard to compare them. But you can basically generalize "X model is close in performance to Y model", and go from there.

There's a lot of factors to consider:

- "how much am I spending per token I use" (often lack clear numbers from providers)
- "strength" of the models (hard to compare; benchmarks are inaccurate)
- "how many tokens did X model take to solve the problem" (more tokens = more cost)

If a model solves the same problem with fewer tokens, it costs less, so it's a better value. **But if the price per token is low enough, even lower-performing models are fine.**

## DeepSeek is way cheaper than Claude

DeepSeek model `v4.1 Flash 1214` has a "strength" around that of Anthropic's Claude Sonnet 5.5. Nowhere near the strongest AI model, but good enough for general work (especially coding).

The thing is: the price of DeepSeek is *way* lower than Sonnet.

- Anthropic's Claude Pro $20 monthly subscription provides [\~$888/month of API usage](https://wokey.ai/claude-usage-limits).
  - Estimated $/request: **$0.000745**
- OpenCode Go's $10 monthly subscription provides ~2.9 billion tokens of DeepSeek's model, around $100 worth of API usage.
  - Estimated $/request: **$0.0002103**
- DeepSeek on OpenCode Go is **3.5x cheaper** than Claude.

But it gets worse. Much worse...

If you don't use a subscription (there are reasons why you wouldn't; ToS, rate limits, etc), the way you'd use an AI model is paying the API listed price (kinda like MSRP). Normally API prices are >10x more expensive than subscriptions.

But for this model, unlike almost any other model in the world, the next cheapest DeepSeek provider isn't a subscription plan. It's an API endpoint.

| Model              | Provider   | Cost per request (approx) | Price vs Sonnet |
| ------------------ | ---------- | ------------------------- | --------------- |
| Claude Sonnet 5.5  | Anthropic  | $0.033100                 |                 |
| DS v4.1 Flash 1214 | ModelRun   | $0.000586                 | 56.5x less      |
| DS v4.1 Flash 1214 | Fireworks  | $0.000638                 | 51.9x less      |
| DS v4.1 Flash 1214 | Together   | $0.000841                 | 39.4x less      |
| DS v4.1 Flash 1214 | DekaLLM    | $0.000879                 | 37.7x less      |
| DS v4.1 Flash 1214 | Pearl      | $0.000903                 | 36.7x less      |
| DS v4.1 Flash 1214 | Cloudflare | $0.000980                 | 33.8x less      |
| DS v4.1 Flash 1214 | Hyperbolic | $0.000981                 | 33.7x less      |

I don't care how much more efficient you think a frontier model is, it's not 50x more efficient.

In [OpenRouter's AI model usage rankings](https://openrouter.ai/rankings#top-models), DeepSeek's models are 3 of the top 5 most used models. The fourth is a *free model*!

Sure, frontier models are still "the smartest"... but you don't need Albert Einstein to write a [CRUD app](https://en.wikipedia.org/wiki/Create%2C_read%2C_update_and_delete). It makes no sense to pay a fortune for the same work.

And this isn't just an open models thing. Anthropic's model is [6x more expensive per task](https://artificialanalysis.ai/models/comparisons?compare=deepseek-v4-1-flash%2Cgpt-6-1-terra%2Cclaude-sonnet-5-5) than a comparable OpenAI model.

I think Anthropic have known they are going to be more expensive for a long time (since at least 2025). And I don't think they can flip a switch and get cheaper. So they need a new way to compete.

## Anthropic's solution? Anti-competition & regulatory capture

It appears **Anthropic are using lobbying and government regulations to capture the market and hold back competitors**.

- [Anthropic will now block AI research on AI pretraining](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/).

  - > "He said Anthropic is taking these steps voluntarily, but that the company "would “prefer” that the government pass laws “that would apply to every frontier developer, including us, with waiting periods of perhaps 60–90 days and government power to block training runs or model releases.”"

  - Of course, this will only apply to *externally published AI models*. Anthropic will still allow *itself* to advance and use its own internal models, for their own uses.
- [Anthropic continues to call for regulation](https://www.ciodive.com/news/anthropic-doubles-down-AI-legislation/876077/).

  - > "Currently, a [voluntary review of models](https://www.ciodive.com/news/CIOs-trump-ai-oversight-executive-order/821942/) exists via a June executive order from the Trump administration, but no federal laws regulate the technology, putting states in a position to fill the gap. In September, [California introduced two laws](https://www.ciodive.com/news/California-AI-auditing-legislation/830104/) — one on third-party verification of AI systems and another to create a state registry for AI auditors featuring standards for independence, transparency and integrity that match existing AI safety laws."
- Anthropic was the [only frontier AI provider refusing to sign a letter urging the government not to block open models](https://www.pcmag.com/news/why-didnt-anthropic-sign-the-open-model-letter-ai-offense-outpaces-defense).

- [Anthropic wants government approval for all AI models, including open models](https://www.anthropic.com/news/position-open-weights-models).

  - Open-weight models are downloaded and run locally. Abliteration allows one to remove safeguards after downloading. The only way to have unilateral control over an open model is to make downloading it illegal, or enforce it be trained with such a small amount of material as to be useless.

## And it's working

Anthropic has written many posts about how dangerous and unsafe AI is. And all this fear, uncertainty and doubt appears to be working.

- [In 2025 California passed a bill to regulate AI labs](https://en.wikipedia.org/wiki/Transparency_in_Frontier_Artificial_Intelligence_Act), and in 2027 they can decide to tighten this down from the frontier labs down onto anyone else. Anthropic supported this bill.

- [California is passing the ASSURE Act, which puts state regulators inside AI companies](https://startupfortune.com/californias-assure-act-would-put-state-auditors-inside-openai-and-anthropic/).

  - State-level guardrails, mandatory pre-release waiting periods, and explicit efforts to slow down development.
  - Having companies fund market-rate inspectors risks creating conflicts of interest similar to pre-2008 credit rating agencies, and finding talent for this role is difficult.
  - The state keeps a right to implement a kill-switch on AI training, use, and release.
- [New York has passed its own bill](https://en.wikipedia.org/wiki/Responsible_AI_Safety_and_Education_Act).

- [Four US states are trying to force courts to mandate safety measures for AI](https://www.bbc.com/news/articles/c3pw4glkp202o), including holding them liable for harms the AI causes.

  - > To mitigate what they claim is a significant risk, the attorneys general have asked the court to stop firms from continuing to train and release "high-risk AI" until it can be independently verified that the models "are reasonably safe".

  - (In my opinion, this is equivalent to holding a steel manufacturer liable for gun deaths)
- [Multiple Super PACs were formed and funded with hundreds of millions of dollars to lobby for AI regulation](https://time.com/article/2026/11/04/midterm-elections-results-ai-industry-data-centers/). They are mostly formed and funded by AI companies.

  - [Public First PAC](https://en.wikipedia.org/wiki/Public_First_Action) (Anthropic)
  - [Jobs and Democracy PAC](https://www.jobsanddemocracy.us/) (Democrat version of same)
  - [Defending Our Values PAC](https://www.defendingvaluespac.com/) (Republican version of same)
  - [AI Accountability Super PAC](https://www.aiaccountabilitysuperpac.org/) (Anthropic)
  - [Leading the Future](https://en.wikipedia.org/wiki/Leading_the_Future) (OpenAI)
  - [Guardrails Alliance](https://www.guardrailsalliance.org/)
  - [Who Decides](https://whodecides.org/press/who-decides-launches) (Democrats)
  - [Tomorrow Together](https://tomorrowtogether.ai/) (Democrats)

These new regulations will make any development or use of AI extremely expensive, legally hazardous, and fraught with the danger of government intervention (including censorship, spying, moral/ideological policing, etc).

Almost no other AI companies (that don't have hundreds of billions of dollars squirreled away) will be able to compete in this new uber-regulated reality. Which is fantastic for Anthropic, as it means their over-priced AI will be your only option.

## Fighting the status quo

Weird as it is, I think there might be a solution to this.

I think we should double-down on open models.

You can see from discussion online (and OpenRouter's leaderboard..) that people love open models. I think if we use and promote open models more often, it will be harder for the uber-rich to convince politicians to shut them out.

**AI doesn't control how it's used; humans do.** Rather than trying to shut AI labs out of competition, we should be holding the *wielders of AI* accountable. Don't sue the knife-maker; sue the knife-holder.

If people break the law, flood networks with spam, steal content and reuse it without respecting its ToS, etc, the law can hold them accountable. If an audit of your company can't show the provenance of all your data, and that you acquired it by legal means (not indiscriminate AI scraping), there should be legal/financial consequences.

And we can (should!) hold users accountable too. If a user uses an AI tool for harm, hold them liable. This goes not only for security, but any kind of harm (exploitative images/videos, etc).

## Why open models are important

I think we also need to **give our government representatives a call** and remind them of how important open models are.

- [Dr. Fei-Fei Li says open models are critical to the future of scientific research](https://drfeifei.substack.com/p/could-you-patent-the-sun-why-ai-must).
- [The Linux Foundation and NVIDIA think open models are critical to securing AI](https://www.linuxfoundation.org/blog/open-models-and-open-weights-are-foundational-to-secure-ai).
- [RedHat thinks open models are important for the best ROI](https://www.redhat.com/en/blog/ai-tokenomics-balancing-open-weight-and-frontier-models-optimal-roi).
- [Sebastian Raschka](https://substack.com/@rasbt) explains how [open models helped make frontier AI models better](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on).
- [The Brookings Institution agrees](https://www.brookings.edu/articles/why-open-weight-models-are-crucial-for-american-ai-leadership/).
  - > Both open-source and open-weight models are important tools to help the next generation of AI researchers and entrepreneurs learn about AI. Solutions built on open models can also be much more cost-effective over the longer term than solutions that rely on continual payments to providers of closed models.

  - > Consider the inadvertent July 2026 [intrusion](https://www.nytimes.com/2026/07/21/technology/openai-attack-hugging-face.html) into Hugging Face’s infrastructure by a pair of OpenAI models that escaped their sandbox. In a [post](https://huggingface.co/blog/agent-intrusion-technical-timeline#how-we-intercepted-and-analyzed-the-attack) describing how it analyzed the intrusion, Hugging Face explained that the “models we reached for first \[to help investigate\], Claude Opus and Fable, refused a large part of that work: their safety guardrails treated reverse-engineering an exploit the same as launching one.”

  - > Providers of closed systems will be limited in how many harnesses they will build for their models. \[..\] open-weight systems allow anyone to develop (and potentially monetize) a harness to optimize the model for use in a specific task. More harnesses mean that AI can be useful to more people and for a greater variety of applications.

  - Regarding the use of protectionist regulation against Chinese models:
    - > Protectionist U.S. EV policies have [resulted](https://www.ft.com/content/072d7dc3-c290-47d5-b8f1-7ec5ba2c2629?syn-25a6b1a6=1) in higher prices and less choice for American EV buyers, less EV innovation in the U.S., and the rapid acceleration of market dominance by Chinese EVs in countries outside the U.S.

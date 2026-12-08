---
title: How Web Time Travel Helps Post-Train Models in Forecasting
link: https://latent.space/p/time-travel/
source: latent-space
published: 2026-12-08T15:00:00Z
updated: 2026-12-08T15:00:00Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- Richard MacManus
summary: A new wave of AI search tools enables labs to go back in internet time and train agents to forecast.
content: extracted
html: 2026-12-08-how-web-time-travel-helps-post-train-models-in-forecasting.html
remote_preview:
  url: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/d0e5076b-740d-4d62-9cf1-a799bbf5c00a/time-travel-feature3.png?t=1796655540
extra:
  thumbnail: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/d0e5076b-740d-4d62-9cf1-a799bbf5c00a/time-travel-feature3.png?t=1796655540
---

[← The reading room](https://latent.space/articles/) Latent Space

A new wave of AI search tools enables labs to go back in internet time and train agents to forecast.

On this page

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d0e5076b-740d-4d62-9cf1-a799bbf5c00a/time-travel-feature3.png?t=1796655466)

The Wayback Machine has always been a valued part of the web ecosystem, because it lets you look back at a previous version of a website and compare it to the current version. Now, looking back at the web’s history is starting to be used in **model post-training — especially for forecasting**.

In this article, we look at the web time travel offerings of four different companies — **Parallel, Perplexity, Exa, and Epochal** — and how their tools can be used in post-training. We also speak to Parallel’s [**Ipshita Agarwal**](https://www.linkedin.com/in/ipshita-agarwal-32694475/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), product lead for the newly announced **Parallel for Model Labs** initiative.

The basic idea, which all four companies have implemented, is to enable agents to **answer a time-bound question** by searching archived web pages under a date cutoff. For forecasting, a separate grader can score the answer against what actually happened. The goal is to **use those scores during post-training** to improve a model’s ability to forecast future events.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/2ee9dfdf-f1c0-462d-b5df-19f6967d2b40/image.png?t=1796655523)

## Parallel and the neo labs

This month **Parallel**, a [$2 billion company](https://parallel.ai/blog/series-b?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) focused on building a search index for AI, announced **“**[**Parallel for Model Labs**](https://parallel.ai/blog/parallel-for-model-labs?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**”** — its core index plus a new API product called [**Lookback**](https://docs.parallel.ai/search/lookback?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), a “point-in-time web search” that returns Search and Extract results from a past date and time. This, says the company, **turns the web “into a verifiable RL environment.”**

Agarwal told us that researchers typically want their agents to use the same tools in post-training that they’d use in production — including web search. With live search, the primary concern is **“reward hacking,”** where agents sneakily go and find the solution to a task online. But being able to cut the web off at a certain time helps control that.

**Neo labs** are among the target customers for Lookback, which the company believes will drive demand for forecasting as a market. Agarwal cited **consumer behavior research** as a potential large-scale use case. She added that just as companies like Cursor and Cognition emerged to specialize in AI coding, there will be **a “Cursor for forecasting**” that comes from neo labs research.

## Perplexity, Exa and a brand new entrant

Parallel isn’t the only player in this market. **Perplexity**, a company worth north of $20 billion, recently [launched](https://www.perplexity.ai/hub/blog/freeze-the-web-with-perplexity-time-machine?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) [**Time Machine**](https://www.perplexity.ai/hub/blog/freeze-the-web-with-perplexity-time-machine?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) on its Search and Context APIs, “to let developers and agents show the web as it was on a chosen date.” Founder and CEO [**Aravind Srinivas**](https://x.com/AravSrinivas/status/2125707364053680383?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)[tweeted](https://x.com/AravSrinivas/status/2125707364053680383?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) that Time Machine **“allows you to post-train agents that can be good at predicting the future.”**

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0b87fbc8-cb53-49d1-b906-9492c131b8ee/image.png?t=1796655523)

*On Polymarket questions held out from training, the model trained with Time Machine outscored the one trained with live search;* [via Perplexity launch post](https://www.perplexity.ai/hub/blog/freeze-the-web-with-perplexity-time-machine?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)

**Exa**, an a16z-backed company [worth $2.2 billion](https://exa.ai/blog/announcing-series-c?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), was the first of the four companies covered here to launch its historical search product. It [launched](https://exa.ai/blog/exa-snapshot?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) [**Snapshot**](https://exa.ai/blog/exa-snapshot?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) back in September, letting you “search the web as it was on any date, and **test models with the benefit of hindsight.**” Note that Exa returns archived page versions, but still uses current search signals to find them.

At AIE New York in October, Ryan Ahern of Exa demonstrated Snapshot:

There are also startups that entirely specialize in this Wayback Machine style of search for agents. The day before Perplexity’s Time Machine was announced, a brand new company called **Epochal** [announced](https://epochal.com/blog/introducing-epochal?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) [**Time Portal**](https://epochal.com/blog/introducing-epochal?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), “a time gated sandbox in which an agent can search and browse the Internet exactly as it existed on a past date.”

[Bloomberg reports](https://www.bloomberg.com/news/articles/2026-11-24/xai-founders-unveil-new-ai-startup-to-predict-future-events?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) that Epochal includes three founding members of xAI, and that its CEO **Guodong Zhang** “is personally investing $100 million in the company, according to a person familiar with the matter.”

Epochal may be the smallest of these four companies, but it appears to have the largest ambition — it claims to **“have indexed over a trillion pages** including content **across 30 years of history**,” although that’s very likely counting multiple stored versions of the same page. Even so, it is a lot (for context, the Internet Archive only recently reached 1 trillion archived captures, [in October 2025](https://blog.archive.org/2025/10/31/one-trillion-web-pages-archived-internet-archive-celebrates-a-civilization-scale-milestone/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)).

Perhaps a more important number is the cost of using these tools. **Perplexity is charging $5 per 1,000 requests** to use Time Machine on its Search API, but **Parallel’s Lookback is priced at $1 per 1,000 requests.** Neither Exa nor Epochal discloses their pricing for historical web searches, but Exa’s standard search pricing starts at $4 per 1,000 requests.

## Other approaches: forecasting agents and System One models

Historical search is also being used by startups that sell forecasts directly. A London startup called **Mantic**, which has [raised $29 million](https://mantic.com/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv#about) so far, recently [**collaborated with Thinking Machines**](https://thinkingmachines.ai/news/training-a-scalable-forecasting-agent/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) on “training a scalable **forecasting agent**.” It described post-training **Inkling 2 Small**, a Mixture-of-Experts model with 594B total parameters (17B active), using **point-in-time data from third-party data APIs** such as Wikipedia and unnamed financial sources. Instead of directly calling the APIs during post-training, Mantic stores and then serves the data from its own databases.

In [a separate writeup](https://blog.mantic.com/p/training-a-scalable-forecasting-agent?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) on its blog, Mantic name-checked Parallel, Perplexity, Exa and Epochal, commenting that “point-in-time web search tools complement our other data sources.”

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8c8b5751-3185-479f-a79d-ecb18d715094/image.png?t=1796655523)

*Mean score against cost per forecast for forecasting agents and decision models; the clear implication is that forecasting agents cost more, but score better.* [Via Mantic blog post](https://blog.mantic.com/p/training-a-scalable-forecasting-agent?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)*.*

Mantic also referred to a tweet from Cloudflare’s **Michelle Chen** ([who we interviewed at AIE Code Summit](https://latent.space/p/cloudflare/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)), who’d written that “an underrated feature of clairic is that **it can also forecast.**” Clairic, which Cloudflare calls an “extract model,” rated less positively in Mantic’s own testing — although it noted that another Cloudflare system one model, Clef, “is among the best.”

When we asked Agarwal about Mantic and decision models, she mentioned that Parallel launched its [**Decisions API**](https://parallel.ai/blog/decisions-api?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) towards the end of October. She described it as “a grounded decisions model,” meaning that it’s **a decision model combined with web search**. She added that Perplexity and Exa have since released similar decision APIs — [**Perplexity added web grounding**](https://www.perplexity.ai/hub/blog/web-grounding-for-the-decisions-api?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) to its Decisions API in November, while [**Exa Decisions**](https://exa.ai/blog/exa-decisions?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) launched last week.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/4cebabcb-3fb1-4d09-adc8-db76e30a0d8d/image.png?t=1796655523)

## Where better forecasting for models might lead

Parallel, Perplexity and Exa are clearly in heated competition in the AI search market — all have released similar **time travel products** and **grounded decision APIs**, within weeks of each other over the past couple of months.

The forecasting use cases are most intriguing, especially given the existing ‘next token’ strengths of LLMs. If models can be post-trained to become **even better at forecasting data**, that has potentially massive commercial implications. Not just with prediction markets in finance, but (as Agarwal pointed out) in anything related to consumer behavior.

Thanks for reading

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)

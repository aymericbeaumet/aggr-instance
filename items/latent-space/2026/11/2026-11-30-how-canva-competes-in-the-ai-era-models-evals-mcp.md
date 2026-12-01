---
title: 'How Canva Competes in the AI Era: Models, Evals & MCP'
link: https://latent.space/p/canva/
source: latent-space
published: 2026-11-30T15:00:00Z
updated: 2026-11-30T15:00:00Z
first_seen: 2026-12-01T03:02:15.347658538Z
authors:
- Richard MacManus
summary: 'We talk to Canva’s head of AI Research about its new AI models: Craft, which plans and generates images; and Brush, which edits designs.'
content: extracted
html: 2026-11-30-how-canva-competes-in-the-ai-era-models-evals-mcp.html
remote_preview:
  url: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/1d37cc93-b320-4777-830d-3180560ed9a4/canva-feature3.png?t=1795800442
extra:
  thumbnail: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/1d37cc93-b320-4777-830d-3180560ed9a4/canva-feature3.png?t=1795800442
---

We talk to Canva’s head of AI Research about its new AI models: Craft, which plans and generates images; and Brush, which edits designs.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/1d37cc93-b320-4777-830d-3180560ed9a4/canva-feature3.png?t=1795795950)

How does Canva compete in the AI era? Judging by recent developments, by releasing **two new image generation and editing models**, running constant **user feedback evals** on those models, and connecting its range of Canva AI products to AI assistants via **MCP**.

To learn more about Canva’s AI strategy shift, we spoke with [**Stef Corazza**](https://www.linkedin.com/in/stefanocorazza/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), Canva’s **Head of AI Research**.

To set the context, Canva is a widely used graphics design platform that had [260 million monthly active users](https://www.canva.com/newsroom/news/canva-2025-wrap/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) at the end of 2025 and is worth [roughly $33 billion](https://www.forbes.com.au/news/innovation/canva-sharpens-ai-push-investors-split/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) currently. It’s over **3 times more valuable than Figma**, primarily because Canva’s platform has a more mainstream user base.

But in the AI era, Canva is **under considerable competitive pressure from the frontier labs.** Using myself as a humble example: last year I was a paid user of Canva (admittedly just for a short time). But this year, I do much of my graphic design work in Claude Design, and the rest of it in free apps like GIMP and Shottr. I haven’t opened Canva in quite a while.

## Craft and how it performs on benchmarks

To compete in AI, Canva started an in-house research lab last year and has now begun releasing models. **Canva Craft**, its first release, is an **image generation and editing model**.

When Craft was launched last month, [**DesignArena rated it fourth**](https://x.com/DesignArena/status/2113349031762268476?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) **on its Image leaderboard**, behind three OpenAI image models. Since that time, Craft has fallen back into the pack and is [**now rated 12th**](https://www.designarena.ai/leaderboard?tab=image&section=image&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) — behind two more OpenAI models, three image models from Microsoft, new models from SenseNova and Reve, and a Grok image model from XAI.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e4e29fad-0e91-429f-9fac-4a2a09f6fbed/image.png?t=1795795985)

DesignArena lists the cost of Canva Craft as **3 cents per image**, which is cheaper than OpenAI’s leading image models ([$0.053](https://www.designarena.ai/models/gpt-image-2.5-sunburst?category=image&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)) and Microsoft’s top image model, MAI-Image-2.7 ($0.035). So it does well on cost, although **OpenAI otherwise dominates this field**.

Corazza argues that “the variability in the top five or top 10 models now is smaller than the variability in human taste, even for a category.”

In terms of where Canva might have an advantage, Corazza suggests it’s in **the level of detail it can get about user preferences** while they’re working in Canva AI’s editor — compared to the simple thumbs up or down feedback in other products.

## Craft’s training set

When Canva set up its lab last year, it already had model research talent in-house after its [2024 acquisition](https://techcrunch.com/2024/07/29/canva-acquires-leonardo-ai-to-boost-its-generative-ai-efforts/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) of fellow Australian company **Leonardo AI**, which it [reportedly paid $US250 million](https://www.afr.com/technology/harder-and-harder-why-canva-s-370m-ai-bet-said-yes-20240806-p5jzwa?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) for. Leonardo AI had released **a foundation model in 2024 called** [Phoenix](https://leonardo.ai/phoenix?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), which specialized in image generation.

But Craft is a new foundation model **built and trained from scratch**, with the project starting at the end of 2025. Corazza said the training data came from a variety of sources.

“We basically tried to **leverage every possible source of data that we could leverage**. So some of the data set we purchased. Some of it is Canva created content. Some part also comes from users \[who\] give us permission to use their data.”

## How Craft generates and evaluates images

One of the keys to Craft is that **it plans before it renders an image**. It starts by planning the layout, which Corazza said is what’s called a **“scene graph”** in 3D design, “where there are relationships between both hierarchical relationships and spatial relationships between the elements.”

The next step is diffusion, to turn the plan into pixels. Corazza described **a nine-part design rubric** that is used to evaluate an image, and which then feeds back into the model’s training. These nine evaluation criteria include **design readability** and **contrast**.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/684ae7bf-e42b-4920-a491-fb9afe2d3c66/image.png?t=1795795986)

From *DesignArena’s “Creations from the Community”*

“So sometimes people think you build the model and then you build the evals,” he explained. “But actually the **evals** are an integral part in building the model, because it's **a constant feedback loop** where you're trying to improve what the model is seeing and provide data that is more useful to the model.”

Corazza said it is focusing on **making Craft as editable and fast as possible**, and to “surface even more capabilities of editing.”

“We think AI only delivers 70, 80% of what the user's intent is,” he added, talking about AI image generation. “And so we have to be editable.”

## How Canva’s AI differs from Claude Design

I mentioned that in Claude Design, I’m able to set up a “design system” to guide the images I generate. Corazza noted that you can create a brand kit and other brand templates within Craft, but otherwise he said its approach is different to Claude.

**“Claude doesn't have an image model of its own.** And so either it's using HTML to compose some visual elements, but if it has to do generation, then you have to pull from stock \[images\] or use another image model.”

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/73973008-7dfc-49cc-b67e-cb0d722e22a9/image.png?t=1795795985)

*Comparison table (disclosure: I made this with Claude Design)*

Canva’s approach is to **integrate its own image model into its “design agent,”** which Corazza said was the [Canva AI](https://www.canva.com/canva-ai/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) product. In other words, Canva AI is the editing environment where you interact with Craft.

Within Canva AI is something called **Dream Lab**, which is Canva’s AI image generator. Craft has been made available globally through Dream Lab.

## Brush and visual reasoning

A few days after launching Craft, Canva released [**Brush**](https://www.canva.com/newsroom/news/canva-brush/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), a vision-language model for design. Brush is for **editing the text, layout and other elements of a Canva design.**

The company described the difference between the two models as follows: "Craft generates the image, and **Brush refines the design around it.**"

Another difference is that Brush was not built and trained from scratch. Rather, like many agent labs, it **uses an open weights model as its base**. Canva isn’t saying which open model it uses, but Corazza noted that “the open weights model we use as a base may also change and it has changed pretty frequently.”

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3ecf278c-3441-4925-b7a4-11f0e95e41ff/image.png?t=1795795985)

*Canva Brush in action*

I asked whether Brush is a **visual reasoning** model, along the same lines as [Elorian](https://latent.space/p/elorian/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)?

“Absolutely,” he replied. “And that's how basically **the model can understand and judge designs**, and then also can make things on-brand. So it has full visual awareness.”

Brush is currently available in Canva AI on its Pro tier, with wider availability planned.

## Video and future models

Now that Canva has two models, one of them an image model built from scratch, are there any plans for other models — a video generation model, perhaps?

“At the moment, **we decided to not build a video model from scratch**,” Corazza replied.

Instead, it pairs with external video models. This month Canva gave its users [**access to AI video generation via MCP**](https://www.canva.com/newsroom/news/canva-mcp-video-generation/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), for example by pairing with Seedance 2.5, a multimodal audio-video generation model developed by ByteDance.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/4b0e84c6-423d-422d-afba-360a739ff164/image.png?t=1795795986)

*Canva video generation inside an AI assistant*

## MCP & API announcements

Canva also made its **MCP generally available** and [announced](https://www.canva.com/newsroom/news/canva-mcp-update/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) a series of **new capabilities to AI assistants**.

Corazza confirmed to us that what’s available through MCP or API is the same as what’s available in Canva’s user-facing products.

**“There's no difference in terms of functionality.”**

Across the tech industry, we’re seeing many SaaS businesses exposing their products via MCP — which means they no longer necessarily have a direct relationship with those end users. **Some SaaS businesses are even “refounding” their companies** because of this trend.

As for Canva, Corazza said that many enterprise users use their UI, but the MCP and API enhancements mean “people inside those companies can also build \[custom\] apps and workflows.”

Thanks for reading

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)

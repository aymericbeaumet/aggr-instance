---
title: 'The State of LLMs 2026: What Changed, What Worked, and What’s Next'
link: https://magazine.sebastianraschka.com/p/the-state-of-llms-2026
source: magazine-sebastianraschka-com
published: 2026-12-31T12:06:14Z
updated: 2026-12-31T12:06:14Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- Sebastian Raschka, PhD
summary: A (Mostly) Technical Recap of 2026’s AI Highlights and My Predictions for 2027
content: extracted
html: 2026-12-31-the-state-of-llms-2026-what-changed-what-worked-and-what-s.html
remote_preview:
  url: https://substack-post-media.s3.amazonaws.com/public/images/3ed36145-38c6-40cd-8a1f-2c0eb2715bd5_2912x1632.png
---

A (Mostly) Technical Recap of 2026’s AI Highlights and My Predictions for 2027

I kept saying this in previous years, but this year has been a(nother) truly special one when it comes to LLM progress. As it is my yearly tradition at the end of the year, in this article, I am analyzing the major developments this year and discussing what we can expect next.

I could probably write a whole book about what happened in 2026. So, for this year’s follow-up to [The State of LLMs 2025](https://magazine.sebastianraschka.com/p/state-of-llms-2025), I thought I’d focus mostly on the following topics:

1. Open-weight LLMs in 2026

2. What changed in LLM architectures?

3. Training the next LLM

4. The return of text classifiers as decision models

5. Looking back at 2026 and ahead to 2027

Let’s start with the open-weight model releases this year.

This year, I counted 98 major open-weight LLM releases. As you can see in Figure 1, December was the busiest month. I based the count on my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/), which I started earlier this year in March 2026 as a place to collect and compare interesting information for all kinds of analyses.

[![](https://substackcdn.com/image/fetch/$s_!mz8G!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F170797a4-2ef1-461b-b3de-03066d92578b_3072x2484.png "")](https://substackcdn.com/image/fetch/$s_!mz8G!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F170797a4-2ef1-461b-b3de-03066d92578b_3072x2484.png)

***Figure 1.** Open-weight LLM releases in my gallery through December 27, 2026.*

In my aforementioned [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/), I focus mostly on the “noteworthy” architecture releases, but it is of course not a complete list of all minor and less well-known LLMs.

Now, what counts as a release? For example, I counted Qwen3.5 and Qwen3.6 separately. If the gallery lists several sizes of the same version, I counted it once and used the earliest release date. So, [Qwen3.6-27B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-6-27b/) and [Qwen3.6-35B-A3B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-6-35b-a3b/) count as one release.

I also grouped variants of the same version that came out together. For example, Mistral released [Mistral 5 Flash](https://sebastianraschka.com/llm-architecture-gallery/models/mistral-5-flash-preview-422b-a24b/) and [Mistral 5 Nano](https://sebastianraschka.com/llm-architecture-gallery/models/mistral-5-nano-preview-95b-a7b/) on December 17, so I counted Mistral 5 once.

However, with DeepSeek-V4.1-Flash, I counted the [October 17](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1017/) and [December 14](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1214/) releases separately, even though [the architecture didn’t change](https://sebastianraschka.com/blog/2026/kimi-k3-1-pro-vs-deepseek-v4-1-flash.html). That’s because I also wanted to factor in improvements that come from changes to how we train these LLMs. After all, we can improve an LLM quite a bit through post-training alone.

How does this compare to 2025? This is a bit tricky to answer since I only started working on the gallery in earnest in 2026. Sure, it also contains several architectures from 2025 that I drew for my articles back then, but I wasn’t nearly as diligent about covering all the major releases as I was this year.

My impression, though, is that we’ve seen many more open-weight LLM releases this year than last year. We’ve also seen some interesting additions to the open-weight landscape, including Inkling from Thinking Machines Lab, Laguna XS.2 from Poolside, and Ergo from Amazon.

Next year, I should be able to give you a much more meaningful comparison between 2026 and 2027.

Anyways, Figure 1 above and Figure 2 below are just meant to give you an overview of this year’s releases, and you can check them out in detail in the [gallery](https://sebastianraschka.com/llm-architecture-gallery/) filtered by 2026. In the following sections, I’ll discuss some of the more interesting things we can learn from them.

How far behind GPT/Claude/Gemini are the best open-weight LLMs? I’ll answer this in the next section, but before I do so, I wanted to outline my three main camps of open-weight LLMs. That is, the different use-cases for open-weight LLMs, since the “most capable” or “strongest” open-weight LLM is not always the go-to for every task, as I try to outline in Figure 3 below.

So, when we talk about suitable LLMs, there are three main use cases, as I outlined in the figure above. Let’s briefly go through them one by one.

**1\. LLMs that run on local hardware.** One thing I like about [running coding agents locally](https://magazine.sebastianraschka.com/p/using-local-coding-agents) is that they work independently of the internet connection and provider, and I don’t have to send any of my code to someone else’s server.

Another big advantage is, which I think is particularly useful for most automated workflows, that we as users get to decide when to update the underlying LLM. For instance, if we spend several weeks testing and optimizing a particular workflow, it would be a bummer if the provider decides to retire or replace the LLM. Sure, usually newer LLMs are better, and this would be an upgrade, I’d like to test a new LLM on it before switching over. Also, if the old LLM happens to work better for my particular use case, I could also just keep using it indefinitely.

Now, suppose I can just barely fit the LLM into the GPU memory of my workstation or laptop. How useful is it actually in practice and how much of my code can I actually feed it? The longer the input, the more memory we typically need for the KV cache. I’ll get back to this in Section 2.1 when discussing some of the architecture innovations this year.

**2\. LLMs that are inexpensive to use via an API.** Running models locally on our own hardware is great, but keep in mind that if we use an LLM locally, it’s harder to multitask and run multiple models at the same time due to hardware constraints. For example, let’s say I want 3 coding agents to review 3 different pull requests in parallel. Or I want to have a small swarm where all 3 work on the same bug to speed it up.

This is a case where we may want to switch to an inference provider that hosts the LLM in the cloud and that we can query via API.

And if we’re already using an API, we could also consider bigger, better LLMs that wouldn’t run on our own hardware. Here, I’d be interested in an open-weight LLM that comes close to the best proprietary LLMs but runs ideally at a fraction of the cost.

Now, if I’m going to use an API anyway, why do I care whether I use a proprietary or an open-weight LLM? For one, if the provider discontinues my favorite LLM, I can still run that particular version myself or use another provider that offers it, or I can host it myself (e.g., renting a server). More on this in Section 5.1. (Of course, I also use proprietary LLMs, but since this section is about open-weight LLMs, I’m outlining the different use cases.)

**3\. LLMs that compete with the best proprietary LLMs on particularly hard problems.** In an ideal world, we could use the best LLM for every task. But in practice, this would be slow and expensive. Even though some of the most capable open-weight LLMs are expensive to run, there are certain use cases where that’s okay (e.g., discovering bugs in your codebase, running cybersecurity audits, working on scientific discoveries, and so on).

I guess that far fewer people are willing to pay for LLMs in this third camp regularly, and many already use GPT/Claude/Gemini. Still, it’s good to have this option since proprietary LLMs can be somewhat restrictive in certain domains, as mentioned above.

Earlier this year, I wrote a short blog post titled [How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)

I’ve recently turned the plot from that post into an [interactive tracker](https://sebastianraschka.com/llm-architecture-gallery/open-weight-gap/) in my LLM Architecture Gallery, which you can see in Figure 4 below.

So, how are the 64 days next to [Kimi K3.1 Pro](https://sebastianraschka.com/llm-architecture-gallery/models/kimi-k3-1-pro/) in the upper right of the plot calculated?

Kimi scored 336.8 on the [Artificial Analysis Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index), the highest score among the open-weight LLMs I tracked. I then went back through the proprietary LLM releases to see when we could first use an LLM that scored at least as well. That was Claude Fable 5.1 on September 1.

By December 23, when I was writing this here, another 49 days had gone by since Kimi’s weights came out. And since Kimi was still the highest-scoring open-weight LLM in [my tracker](https://sebastianraschka.com/llm-architecture-gallery/open-weight-gap/#gap-figure), we could say that the gap had grown to 64 + 49 = 113 days, or a little less than 4 months.

Now, let’s consider the slightly weaker but much more efficient [DeepSeek V4.1 Flash 1214](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1214/) refresh for the open-weight gap. Its Progress Index v1 score was 332.9, only about 4 points below Kimi’s. But this time we can go all the way back to July 24, when Claude Opus 5 came out. (That’s 143 days before DeepSeek released the weights on December 14. If we use December 23 as the cutoff for both LLMs, we get 152 days for DeepSeek and 113 days for Kimi.)

Well, if I wanted to run several coding agents in parallel, I’d also look at the [Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents/comparisons/deepseek-harness-vs-kimi-code-cli). Here, DeepSeek and Kimi both scored 49 after rounding, using their respective coding agents. As we saw in Figure 3, the average cost per task was $0.43 for DeepSeek versus $2.94 for Kimi.

So, how many coding tasks could I give DeepSeek for the price of a single Kimi task? The answer is “about 6 tasks” as illustrated in the figure below.

![](https://substackcdn.com/image/fetch/$s_!wPlM!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F851113b5-928e-4cdb-876e-2b8d17b720c8_2260x1295.png "")

***Figure 5.** For the cost of one Kimi task, I could run six DeepSeek tasks. I used the average costs from [Artificial Analysis](https://artificialanalysis.ai/agents/coding-agents/comparisons/deepseek-harness-vs-kimi-code-cli).*

So, how long do we have to wait, on average until we can run an LLM as capable as today’s Claude Opus models [on our laptop or workstation](https://www.youtube.com/watch?v=NQuYA7F9MMo&t=4221s)?

Figure 6 below shows how [Epoch AI](https://epoch.ai/data-insights/laptop-open-models-eci-gap) arrived at “11 months.”

As shown in the figure above, Epoch AI researchers found an average gap of about 11 months for local and frontier models. Now, have a look at the lower dashed line in Figure 6. GPT-5 came out on August 7, 2025, and [Qwen3.8 27B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-8-27b/) came out a year and a week later, on August 14, 2026. Their scores on the Epoch Capabilities Index were 150.0 and 150.7, respectively.

Coincidentally, the two LLMs on the upper dashed line also came out exactly 372 days apart, that is, about 12.2 months (the reported 11 months is the average).

Note that both open-weight models mentioned above (Qwen3.8 27B and Muse Glimmer 1.5) can run on a MacBook Pro with 48 GB of memory.

Based on the previous plots, I’d say the best open-weight LLMs (like Kimi K3.1 Pro) are somewhere around 3-6 months behind the proprietary ones on average (4 months when it comes to the Progress Index v1 in Figure 4 to be precise).

My hunch is that the difference between the LLMs OpenAI and Anthropic use internally and the ones they make available to us is larger than it is for most labs that release open weights. If that’s the case, the gap between the labs could be larger than the release dates suggest, though. How much larger? I have no idea, but my best guess is somewhere between 6 and 9 months.

So, what do I expect for 2027? My guess is that the gap we can track via the [Artificial Analysis Progress Index](https://sebastianraschka.com/llm-architecture-gallery/open-weight-gap/) will stay roughly the same, i.e., 3 to 6 months, given that both proprietary and open-weight LLMs seem to be improving at roughly the same pace. Of course, there will be some fluctuations due to release timings, but I don’t see a particularly compelling reason to expect the gap to widen or narrow substantially in 2027.

Let’s get to one of my favorite topics, LLM architectures. Of course, all major architectures are still derived from the original GPT architecture, which is in turn derived from the original [Attention Is All You Need](https://arxiv.org/abs/1706.03762) transformer. That’s why I still recommend starting with GPT/GPT-2 when learning about LLM architectures.

Anyways, what’s new? Most developments are about squeezing more efficiency out of existing architectures. It’s a bit paradoxical, but the simpler the architecture the more inefficient the architecture, as I tried to capture in the comparison in Figure 7 below with respect to KV cache sizes.

[![](https://substackcdn.com/image/fetch/$s_!V4Zs!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F037c09ee-f703-44f4-8833-4d6aae10bbb0_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!V4Zs!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F037c09ee-f703-44f4-8833-4d6aae10bbb0_2400x3000.png)

***Figure 7.** How much does the KV cache grow per token in [GPT-2 XL](https://sebastianraschka.com/llm-architecture-gallery/models/gpt-2-xl-1-5b/) and [GLM-5.4](https://sebastianraschka.com/llm-architecture-gallery/models/glm-5-4/) at bfloat16 precision?*

The following paragraphs and subsections will dissect the architecture changes in a bit more detail. For instance, one of the big trends is that this year, the attention modules began to clearly move into three directions:

1. The more classic grouped query attention (GQA)

2. Multi-head latent attention (MLA)

3. Hybrid attention (alternating between regular and linear attention)

Moreover, attention mechanisms have also seen additional tweaks like sparse attention and so on.

In addition:

- Mixture-of-expert modules (MoE) got an update with Latent MoE.

- Embedding layers got updated with n-gram tables.

- More performance is squeezed out of an existing weight stack via looped transformers.

But more on that one at a time in the following subsections.

Let’s start with the GQA branch in Figure 8. First, a small note on how to read “GQA → Full attention” in Figure 8 above. Full attention here means that the LLM can access all tokens in the given token window.

If we add sliding (local) or sparse attention, it can only access a subset of these. The choice between sliding/sparse and full attention is independent of whether we use standard multi-head attention (MHA), GQA, or even multi-head latent attention (MLA).

However, GQA is different from standard MHA in that it uses fewer keys and values per query head (by sharing them), which helps improve KV cache efficiency, one of the biggest bottlenecks during inference. (For more information on KV caching, see my [Understanding and Coding the KV Cache in LLMs from Scratch](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms) article.)

[![Understanding and Coding the KV Cache in LLMs from Scratch](https://substackcdn.com/image/fetch/$s_!lRr3!,w_140,h_140,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1045ae83-d2ba-4b44-ac93-4159d8a610a1_3659x2622.png)](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms)

[![](https://substackcdn.com/image/fetch/$s_!ZTEm!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fae9e6354-cdd0-4699-89e6-633771246256_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!ZTEm!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fae9e6354-cdd0-4699-89e6-633771246256_2400x3000.png)

***Figure 9.** Each pair of query heads shares one set of keys and values. From my [gpt-oss walkthrough](https://magazine.sebastianraschka.com/p/from-gpt-2-to-gpt-oss-analyzing-the).*

In a nutshell, in KV-caching, we cache the keys and values of previous tokens so we don’t have to recompute them each time we generate a new token. In the GQA example in the figure above on the right, we’ve cut the size of this KV cache in half.

In practice, the savings can be quite a bit larger. For example, Muse Glimmer 1.5 has 32 query heads but only 2 KV heads per layer. So, every 16 query heads share the same keys and values. In other words, we’ve reduced the KV cache to 1/16 of its original size.

And that’s before we even take sliding-window attention into account.

So yeah, GQA and sliding-window attention (SWA) are two of the more classic tricks for reducing the size of the KV cache. GQA reduces how much we cache per token, and SWA reduces how many tokens we cache.

As you can see at the bottom of Figure 9, 72 of the 110 LLMs (65.5%) I looked at this year use GQA. (Here I’m counting each distinct architecture entry in my 2026 gallery separately, for simplicity, e.g., dense and MoE sizes of the same release, which gives 110 models instead of the 98 grouped releases in Figure 1.) Of these 72, 34 also use SWA.

How far back do these two ideas go? [Longformer](https://arxiv.org/abs/2004.05150) already used SWA in 2020. The [GQA paper](https://arxiv.org/abs/2305.13245) came out in May 2023, and just 4 months later, [Mistral 7B](https://mistral.ai/news/announcing-mistral-7b) used both. I’ve also highlighted the two techniques in Figure 10 below, which I adapted from my recent article on [How US and Chinese LLMs Build on Each Other](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on), to show when they first showed up in Chinese open-weight LLMs.

[![How US and Chinese LLMs Build on Each Other](https://substackcdn.com/image/fetch/$s_!e5Jq!,w_140,h_140,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa27c7c6-4692-4726-89af-2e7b01c74f43_2912x1632.png)](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)

[![](https://substackcdn.com/image/fetch/$s_!58iC!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa21a61f4-9f7c-4cb4-aa5e-4ce24da0daa4_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!58iC!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa21a61f4-9f7c-4cb4-aa5e-4ce24da0daa4_2400x3000.png)

***Figure 10.** Follow the arrows to see how GQA and sliding window attention came together in [MiMo-V2-Flash](https://sebastianraschka.com/llm-architecture-gallery/models/xiaomi-mimo-v2-flash-309b/). [Source](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)*

My guess for 2027 is that while the share is slowly shrinking, we’ll still see GQA in more than half of the LLMs because it’s a proven technique that stood the test of time. What I’m more curious about is how many layers will actually have their own KV cache. For instance, in [Gemma 4 E4B](https://sebastianraschka.com/llm-architecture-gallery/models/gemma-4-e4b/), the first 24 layers [supply the keys and values](https://sebastianraschka.com/llm-architecture-gallery/kv-sharing/) for all 42 layers (Figure 11).

[![](https://substackcdn.com/image/fetch/$s_!Jb-o!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac7de553-8023-4f5b-b4b8-301f7522717d_2400x2070.png "")](https://substackcdn.com/image/fetch/$s_!Jb-o!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac7de553-8023-4f5b-b4b8-301f7522717d_2400x2070.png)

***Figure 11.** On the right, the second layer computes its own queries and reuses the first layer’s keys and values.*

As an alternative to GQA, DeepSeek developed multi-head latent attention (MLA), which they introduced in the [DeepSeek-V2 paper](https://arxiv.org/abs/2405.04434) in May 2024.

With GQA, several query heads share the same keys and values. With MLA, each head can have its own keys and values, which we compute from a single compressed vector per token and layer (the little blue box in Figure 12).

Of course, as mentioned in Figure 12 below, it can also be combined with SWA and other concepts. (Theoretically, this includes GQA, but no one has done this in practice, yet.)

So, why would someone use MLA over GQA? What are the benefits?

Well, the interesting thing about MLA is that we can drastically reduce the size of the KV cache without sacrificing modeling performance. In fact, in the [DeepSeek-V2 paper](https://arxiv.org/abs/2405.04434), the researchers found that GQA performed worse than regular multi-head attention (MHA) on all four benchmarks they considered. MLA, on the other hand, actually outperformed MHA on all four benchmarks while using as little as 4% of its KV cache (at large MoE scale).

I wrote more about how MLA works in [Section 3.1 of my DeepSeek article](https://magazine.sebastianraschka.com/p/technical-deepseek).

As shown in the figure above, the share of LLMs using MLA was slowly but steadily increasing this year. I expect to see a small but constant increase in 2027 but as mentioned earlier, a significant portion will stick with GQA, and others will go the hybrid route, which I will discuss in the next subsection.

Also, for 2027, I expect to see more LLMs combining MLA with sparse attention. Right now, only 14 out of 34 LLMs that use MLA also used sparse attention, as shown below.

[![](https://substackcdn.com/image/fetch/$s_!y8xg!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F24b812f3-54bf-485b-814a-e66206718a09_2400x1700.png "")](https://substackcdn.com/image/fetch/$s_!y8xg!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F24b812f3-54bf-485b-814a-e66206718a09_2400x1700.png)

***Figure 13.** More MLA models used sparse attention in the second half of 2026. I counted compressed sparse attention separately.*

What is sparse attention? Let’s consider DeepSeek Sparse Attention (DSA) as a concrete example. It is related to sliding-window attention (SWA). In both DSA & SWA, we limit how many tokens the current token can attend to. The difference is how we choose these tokens.

With SWA, we simply take the most recent tokens. With DSA, a small module called the *lightning indexer* scores the tokens in the context, and a top-*k* selector picks the ones with the highest scores, which then results in a sparse attention pattern (Figure 14).

[![](https://substackcdn.com/image/fetch/$s_!jipQ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1ae0bb63-1bc8-42f7-b61d-5f22e849e7af_2400x1060.png "")](https://substackcdn.com/image/fetch/$s_!jipQ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1ae0bb63-1bc8-42f7-b61d-5f22e849e7af_2400x1060.png)

***Figure 14.** Follow the row labeled “to” from left to right. With full (causal) attention on the left, “to” can attend to all four tokens so far, including itself. With a sliding window of 3 (shown in the center), it loses access to “The.” In this DSA example (on the right), it can attend to “The” again but skips “model.” [See section 4 of my DeepSeek article](https://magazine.sebastianraschka.com/p/technical-deepseek) for more details.*

One of the biggest trends this year was the increase in recurrent (hybrid) attention mechanisms, as illustrated below via the Gated DeltaNet variant.

[![](https://substackcdn.com/image/fetch/$s_!xowX!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc5ffdd8a-b9d1-4647-baa8-cf3e672743b0_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!xowX!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc5ffdd8a-b9d1-4647-baa8-cf3e672743b0_2400x3000.png)

***Figure 15.** Compare the output gate in gated attention with the decay and update gates in Gated DeltaNet. Adapted from [Beyond Standard LLMs](https://magazine.sebastianraschka.com/p/beyond-standard-llms).*

In gated attention, the gate controls how much of the attention output we pass along. However, we still grow the cache of the keys and values of earlier tokens. In Gated DeltaNet, we update a fixed-size memory matrix as we go through the tokens. It’s basically related to how the hidden state of a recurrent neural network (RNN) works. For more information, see Sections 2.5 and 2.6 of my [Beyond Standard LLMs](https://magazine.sebastianraschka.com/p/beyond-standard-llms) article.

As shown at the bottom of Figure 15, recurrent hybrids more than doubled to 40.0% in the second half of the year. Of the three attention branches, this is the one I expect to grow the most in 2027.

Next, let’s talk about mixture-of-experts (MoE) improvements. In a given GPT-2 block, all tokens go through the same feedforward network. In an MoE layer, a router selects a subset of these networks (the experts) for each token.

[![](https://substackcdn.com/image/fetch/$s_!_fbY!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe6d4aade-3e5d-46df-95f8-1dce958dabca_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!_fbY!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe6d4aade-3e5d-46df-95f8-1dce958dabca_2400x3000.png)

***Figure 16.** Example of an MoE in [Mistral Small 4](https://sebastianraschka.com/llm-architecture-gallery/models/mistral-small-4/), where the router selects 4 of 128 experts for each token. Plus, there is an always-on expert. The MoE usage statistics are shown at the bottom.*

This year, I counted 82 MoE models (74.5%). This was an obvious trend that I already saw coming.

While there’s an increase in MoE usage in 2026, the share of MoE models barely changed between the first and second halves of 2026. What did change, however, was how many of these MoE models used *Latent MoE* (Figure 17 below).

What is a Latent MoE? NVIDIA first introduced it in a [paper](https://arxiv.org/abs/2512.20856) in December 2025. The idea was to let an LLM use more experts per token at roughly the same inference cost. (While the paper introduced it in 2025, it wasn’t used in Nemotron 3 Super until 2026.)

A Latent MoE is basically like multi-head latent attention but applied to the MoE module. For instance, in [Nemotron 3 Super](https://sebastianraschka.com/llm-architecture-gallery/models/nemotron-3-super-120b-a12b/), we shrink the 4,096-dimensional input vector to 1,024 dimensions before sending it to the 22 selected experts (see Figure 17 above). So, each expert has less work to do, and if it’s on another GPU, we only have to send a quarter as many bytes at the same precision.

In 2027, I expect the overall MoE share to stay around 75%, but I’d be surprised if [Latent MoE](https://sebastianraschka.com/llm-architecture-gallery/latent-moe/) stayed at only 15.9%. I think it’s a no-brainer and many more architectures that already use a regular MoE will eventually also switch to a Latent MoE design.

Looped transformers were probably the hottest topic in LLM architecture this year. I wrote about them in more detail in [GPT-6 Astra, Looped Transformers, and Hidden Reasoning](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and).

The short version is that we can make an LLM deeper without adding any weights. How? We simply pass the output of a group of transformer blocks back through those same blocks. (For chains-of-thoughts, it means that they won’t go away but will become more efficient and compact.)

Let’s take the “All layers” example in Figure 8. What happens if we feed the output of the 22nd transformer block in [Nanbeige 4.2 3B](https://sebastianraschka.com/llm-architecture-gallery/models/nanbeige-4-2-3b/) back into the first block, as shown in Figure 18?

Let’s take [Nanbeige 4.2 3B](https://sebastianraschka.com/llm-architecture-gallery/models/nanbeige-4-2-3b/) as an example. To double the depth of this LLM without increasing the number of parameters, we can simply feed the output of the 22nd transformer block back into the first one and go through all 22 blocks a second time. This gives us an effective depth of 44 layers while storing only 22 sets of weights, as illustrated in Figure 18 below.

[![](https://substackcdn.com/image/fetch/$s_!ss63!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0ce129a4-1022-46dc-9f09-e3c437d77c33_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!ss63!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0ce129a4-1022-46dc-9f09-e3c437d77c33_2400x3000.png)

***Figure 18.** The middle and right models apply equally many blocks per token. Only the middle one reuses weights. From my [article on looped transformers](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and).*

All 5 looped transformers I found in the 2026 gallery came out in the second half of the year. I’ve included [Ouro](https://arxiv.org/abs/2510.25741) from 2025 for comparison.

[![](https://substackcdn.com/image/fetch/$s_!4wLi!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb8e971db-529c-44cc-9626-85f052ab9cab_2300x1136.png "")](https://substackcdn.com/image/fetch/$s_!4wLi!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb8e971db-529c-44cc-9626-85f052ab9cab_2300x1136.png)

***Figure 19.** The first four models loop over the middle layers. Nanbeige and Ouro repeat the entire stack. Pass counts include the first pass.*

Does it matter *which* layers we repeat? In [Thinking Machines Lab’s experiments](https://thinkingmachines.ai/news/inkling-2-mini/), repeating Inkling 2 Mini’s middle 12 layers led to larger accuracy gains than repeating the last 12 on 27 of 28 evaluations, at the same training compute. So yes, focusing on the middle layers may be the best bang for the buck.

Why the middle layers? The intuition behind this design is that the first few layers primarily translate the token embeddings into internal representations, whereas the last few layers translate these internal representations back into predictions for the next token. The middle layers, on the other hand, are where we’d expect most of the abstract reasoning to happen. So, if we have some additional compute to spare, it makes sense to spend it there.

Now, when the first rumors about OpenAI’s GPT Astra model pointed towards a looped transformer design, people got worried that it will start hiding the chain of thought. This can be true to some extent, because this looped transformer design has more internal computation (similar to a bigger model), and this means that the model requires less compute via “external” output tokens.

Or in other words, if we let the LLM do more work per token, it needs fewer tokens to think through a problem, which results in shorter, more efficient chains of thought. To investigate this myself, I did a little empirical study on my DGX Spark using Thinking Machines Lab’s [variable-loop research checkpoint](https://huggingface.co/thinkingmachines/TML-d24-varloop-research).

The results for this Inkling experiment are summarized below.

[![](https://substackcdn.com/image/fetch/$s_!_k_C!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd05c4a02-f6dd-41a4-a46c-346898450b79_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!_k_C!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd05c4a02-f6dd-41a4-a46c-346898450b79_2400x3000.png)

***Figure 20.** Inkling got the answer right with all three settings and used the fewest thinking tokens with 3 passes.*

So, as we can see, 3 passes used the least amount of thinking tokens. However, this is just an anecdotal experiment, and the 2 passes here also constitute an outlier that is inconsistent with the intuition where we’d expect 1 pass > 2 passes > 3 passes.

So, to get more robust results, I repeated the experiment on all 500 questions from the MATH-500 benchmark. I gave Inkling up to 3,072 tokens per question, including the final answer.

[![](https://substackcdn.com/image/fetch/$s_!bhvu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3f552353-f394-49d9-9584-cc78d0f713d7_2380x1030.png "")](https://substackcdn.com/image/fetch/$s_!bhvu!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3f552353-f394-49d9-9584-cc78d0f713d7_2380x1030.png)

***Figure 21.** On these MATH-500 questions, Inkling used fewer thinking tokens on average with more passes.*

As we can see, the overall trend holds, the fewest thinking tokens are required and the accuracy increases if we use looping.

Looping is a useful technique, and my guess is that 30-50% of open-weight releases in the second half of 2027 will adopt it.

Another interesting development this year is that LLM researchers have started paying more attention to the input embeddings, which have remained relatively unchanged since GPT-2.

For instance, instead of looking up an embedding for each token individually, why not also look up embeddings for pairs and triples of tokens?

When we get to “City” in “New York City,” Qwen4 also looks up vectors for “York City” and “New York City.” It does this in the second layer.

While this bigram and trigram look-up idea goes back at least to [LookupLM](https://arxiv.org/abs/2104.04552) (2021) and [N-Grammer](https://arxiv.org/abs/2207.06366) (2022), it was DeepSeek’s [Engram paper](https://arxiv.org/abs/2601.07372) in January 2026 that popularized (or re-introduced) the idea of n-gram embeddings for LLMs.

Since then, we’ve seen several LLMs adopt variants of this technique, including LongCat, DeepSeek V4.1 Flash, Tencent Hy4-flash, and Qwen4, which are listed below.

[![](https://substackcdn.com/image/fetch/$s_!TvlH!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F38dba297-8680-4e40-b6e0-2e3b74a3bd98_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!TvlH!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F38dba297-8680-4e40-b6e0-2e3b74a3bd98_2400x3000.png)

***Figure 23.** Four examples from my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/). Of the 8 LLMs with n-gram embeddings I covered in 2026, 7 came out in the second half of the year. I included models with Engram tables in this count.*

Note that n-gram tables can be quite large because they have to store all these possible token combinations. For instance, while Qwen4 35B-A3B is a 35-billion parameter model, there is an extra 20-billion parameters just for the n-gram table.

If we keep the n-gram embedding table in memory, it’s essentially becoming a 55-billion parameter model. (Tip: you can use `--lazy-mode on` in llama.cpp, for example, to offload it to the SSD and save 10.9 GiB of peak RAM; in [my benchmark](https://sebastianraschka.com/blog/2026/good-morning-qwen4.html), it came at only a small 3.5% decoding throughput penalty.)

My guess is that we’ll see more LLMs with n-gram embeddings in 2027, especially if we can offload these large embedding tables to CPU memory or even an SSD without slowing down inference too much. But I’d be surprised if they showed up in more than 20% of the architectures in 2027.

All the KV-cache tricks we just went through in Sections 2.1 to 2.3 (sliding-window attention, MLA, sparse attention, and recurrent hybrids) are mainly motivated by reducing the KV cache. This means, models are more efficient when used locally, and it saves costs for inference providers. At the same time, they make million-token context windows more practical, which becomes more and more important as most people now use agent harnesses that benefit from additional project contexts.

To see how quickly context limits changed, I pulled the listed context lengths for the 2025 and 2026 models in my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/) and plotted the breakdown in Figure 24 below.

[![](https://substackcdn.com/image/fetch/$s_!Dthv!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F56a77f25-3730-47e4-bac6-fcc9dde2b23c_2400x1560.png "")](https://substackcdn.com/image/fetch/$s_!Dthv!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F56a77f25-3730-47e4-bac6-fcc9dde2b23c_2400x1560.png)

***Figure 24.** Native or config context limits in my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/). Excludes xLSTM 7B (2025), which lists no explicit limit.*

As we can see in the figure above, more than half of the models published in the second half of 2026 now support more than 1-million token contexts.

Support for longer contexts matters more and more. For instance, back in 2025, most people still interacted with LLMs through a simple chat interface (mostly on the ChatGPT website and similar). This means, in 2025, the context was usually limited to what we copy & pasted into the chat windows as well as the chat history.

In 2026, most people doing technical work like coding moved to agent harnesses for coding, research, and day-to-day workflows, and harnesses eat through context quickly. And when using harnesses, which are essentially tool- and context-management wrappers for the LLM, a single working session can easily cross 100K-200K tokens. So, having LLMs that support 1M-token windows gives the harness room to keep the relevant files and execution history in context instead of constantly compacting the context or trimming earlier steps from the context.

Of course, the theoretical support for 1M-token context limit in a config file doesn’t guarantee that an LLM uses all 1M tokens equally well, and effective retrieval quality still may become worse in longer contexts. But even then, the shift from 128K to 1M as the default tier is one of the clearest developments of this year’s attention and KV-cache work.

By the way, if you’re curious about the underlying techniques, check out my [Understanding Positional Embeddings in Modern LLMs](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings) article from earlier this year.

If you want to get an intuition for how differently sized contexts affect different LLMs, I also recommend toying around with my [LLM Memory Calculator](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/) (Figure 25), which I just updated this year as it’s been one of the most widely-used resources on my website.

[![](https://substackcdn.com/image/fetch/$s_!qmle!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4d2ded74-8f03-4a58-9c6d-3fe130971a7e_2355x760.png "")](https://substackcdn.com/image/fetch/$s_!qmle!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4d2ded74-8f03-4a58-9c6d-3fe130971a7e_2355x760.png)

***Figure 25.** At 128K tokens, [Qwen4 35B-A3B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen4-35b-a3b/) (left) needs almost twice as much memory for its weights as [Qwen3 30B-A3B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-30b-a3b/) (right), but only about a fifth as much for its KV cache (2.77 vs. 12.88 GB). Qwen3 needs YaRN to extend its native 32K context window to 128K.*

To wrap up this section on open-weight architectures, let’s go back to the architecture tree from the very beginning of Section 2 (from Figure 8). This time, in Figure 26 below, I added the percentage of LLMs that use each of the techniques we just discussed.

[![](https://substackcdn.com/image/fetch/$s_!7ySt!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb1ac7796-e744-4f7a-8619-3dcb1d1a16e0_2400x3000.png "")](https://substackcdn.com/image/fetch/$s_!7ySt!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb1ac7796-e744-4f7a-8619-3dcb1d1a16e0_2400x3000.png)

***Figure 26.** Please note that an LLM can appear on several branches, so the shares overlap.*

To find out whether the size of the LLM makes a difference when it comes to the choice of attention mechanism, I grouped the 110 LLMs in Figure 26 above by parameter count.

[![](https://substackcdn.com/image/fetch/$s_!im0y!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8911b088-5262-449c-a433-224b48b6d57f_2370x1990.png "")](https://substackcdn.com/image/fetch/$s_!im0y!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8911b088-5262-449c-a433-224b48b6d57f_2370x1990.png)

***Figure 27.** GQA is the most common choice among the smaller LLMs, and MLA is the most common among the largest. A recurrent hybrid can use either one.*

Looking at the techniques used for the differently-sized LLMs, we may summarize the attention design choices as follows:

1. GQA is still the default choice for smaller LLMs and still popular among large frontier models, including those from newer players.

2. MLA is increasingly the preferred choice for the largest frontier models.

3. Recurrent hybrids are particularly popular among smaller LLMs, but also gaining traction at the frontier, where they are typically combined with MLA.

**How much KV cache do we save?**

When I shared a preview of this analysis on social media, several readers asked me what Figure 27 would look like if I grouped the LLMs by [KV cache size per token](https://sebastianraschka.com/llm-architecture-gallery/kv-cache-calculations/#gallery-bands). So, since I already track that metric in my LLM gallery, this was an easy one to plot via Figure 28 below.

[![](https://substackcdn.com/image/fetch/$s_!ucVf!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3651451c-75f5-4b3c-9f44-b230ae570aff_2370x1990.png "")](https://substackcdn.com/image/fetch/$s_!ucVf!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3651451c-75f5-4b3c-9f44-b230ae570aff_2370x1990.png)

***Figure 28.** Each bar shows the percentage of LLMs in that KV cache range that use the respective attention mechanism. A recurrent hybrid can also use GQA or MLA. I used the gallery’s bfloat16 estimates and left out [Step-5 Preview](https://sebastianraschka.com/llm-architecture-gallery/models/step-5-preview-600b/) because its KV cache size is unknown. Lower is better.*

As we can see in Figure 28 above, of the 46 LLMs that use more than 72 KiB of KV cache per token (lower is better), not a single one is a recurrent hybrid. In other words, how to interpret the figure above is that recurrent hybrids are extremely efficient.

And, by the way, I think it’s quite interesting that even among the largest LLMs (see previous Figure 27), about 25% of them are recurrent hybrids.

Now, consider these two figures (27 and 28) together: why would we care about the KV cache size of a 500B LLM that most of us can’t run locally anyways?

Well, suppose we run 100 coding agents in parallel on the same hosted LLM. We only have to store the model weights once, but we now have to maintain 100 KV caches. Say we have context lengths of 128k tokens. Then saving just 8 KiB per token saves us 1 GiB of GPU memory per agent. For 100 agents, that’s 100 GiB, which can add up pretty quickly for inference providers.

**The big picture**

Anyways, so, what’s my main big-picture takeaway from all these architecture changes in 2026?

If you learned how GPT-2 works a few years ago, you’re still in surprisingly good shape. Most of the changes we’ve discussed above have to do with making better use of the available memory and compute.

My guess is that efficiency will remain the main driving force behind LLM architecture developments in 2027. I expect we’ll see more recurrent hybrids across the board, mostly paired with GQA in smaller LLMs and MLA in larger ones.

If you enjoyed this roundup and would like to support my work, please consider [becoming a paid subscriber](https://magazine.sebastianraschka.com/subscribe) or picking up a copy of my book, *[Build a Reasoning Model (From Scratch)](https://amzn.to/4aAKiFY)*. Your support helps me spend more time on the experiments and illustrations that go into these articles.

Next, let’s see what’s new on the training front. While training details are generally a bit harder to come by than architecture details, the good news is that I found 36 papers and technical reports in my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/) that shared at least some training details for the LLMs released this year.

It’s been a while since I wrote a more technical article about LLM training, and I’m planning to revisit this topic in 2027. For this article, though, since the previous two sections were already very long and technical, I’d like to take a step back and discuss some of the broader developments and open questions surrounding LLM training.

It turns out, on average, newer open-weight LLMs are pretraining on a lot more data than a year ago.

To arrive at this conclusion, I went through the papers and technical reports I linked in my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/) and plotted the number of tokens the LLMs were pretrained on in Figure 29 below.

[![](https://substackcdn.com/image/fetch/$s_!58jO!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F999a0a57-87ec-4ccc-bde2-8d12823b3242_2380x1750.png "")](https://substackcdn.com/image/fetch/$s_!58jO!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F999a0a57-87ec-4ccc-bde2-8d12823b3242_2380x1750.png)

***Figure 29.** Each dot corresponds to one reported pretraining token count. For instance, I counted the six [Qwen3](https://arxiv.org/abs/2505.09388) models in my gallery only once since the authors reported the same number for all six.*

We can see in Figure 29 above that the median went from 14.8 trillion tokens in 2025 to 18.8 trillion tokens in 2026. Of course, I’d take this comparison with a grain of salt. As I mentioned at the beginning of this article, I wasn’t nearly as diligent about adding LLMs to the gallery in 2025. Also, only a fraction of labs that release open-weight LLMs report the sizes of their training datasets.

Now, what about proprietary LLMs? These numbers are usually not disclosed, so I was really surprised that [Elon Musk](https://x.com/elonmusk/status/2136508265571721228) mentioned the scale at which they train Grok. I.e., on December 25, he estimated that pretraining their 3.6T-parameter looped transformer on 130 trillion tokens would take about 20 days on 220,000 NVIDIA GB300 GPUs. And that’s almost 3 times as many tokens as MiMo-V2.6-Flash mentioned earlier!

By the way, if we were to pay the [public sticker prices](https://www.oracle.com/il-en/a/ocom/docs/corporate/pricing/oracle-paas-and-iaas-global-price-list.pdf#page=58) for renting GPUs, training 20 days on 220,000 NVIDIA GB300 GPUs would cost almost $2 billion! 220,000 GPUs × 20 days × 24 hours × $18 = $1,900,800,000!

(If we were to buy the GPU hardware, that’d be roughly $12 billion. According to Epoch AI, a GB300 NVL72 rack costs an estimated $3.85 million and contains 72 GPUs. So, 220,000 ÷ 72 × $3.85 million ≈ $11.76 billion.)

Given that (at least some proprietary) LLMs are already trained on 130 trillion tokens, the question is where the next future data may come from.

To be clear, I have no idea what went into Grok’s training dataset. But here’s an interesting email I recently received from a credible consulting company (not SpaceX-related) that gives you an idea of the kinds of data the labs developing proprietary LLMs are trying to get their hands on (see screenshot in Figure 30 below).

[![](https://substackcdn.com/image/fetch/$s_!EdbC!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcdd2b265-64e6-4644-9735-2b2b84673b7f_2400x1304.png "")](https://substackcdn.com/image/fetch/$s_!EdbC!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcdd2b265-64e6-4644-9735-2b2b84673b7f_2400x1304.png)

***Figure 30.** A redacted outreach email I received asking to license production CUDA code for LLM training.*

I think the race between ChatGPT, Claude, Gemini, Muse, and Grok in 2027 and beyond is going to come down to who gets their hands on the most battle-tested enterprise code. (Smart enterprises will probably play multiple fronts… and the smartest ones will keep that data to themselves.)

So, would I let an LLM developer train on my company’s code? Well, that depends on which of the two cases in Figure 31 we’re talking about.

[![](https://substackcdn.com/image/fetch/$s_!HRYD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbca23cad-7a46-4e85-9c0e-7712b82202b5_2400x1304.png "")](https://substackcdn.com/image/fetch/$s_!HRYD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbca23cad-7a46-4e85-9c0e-7712b82202b5_2400x1304.png)

***Figure 31.** A company could allow an internal fine-tune and keep its code out of the next public model.*

My guess is that many large pharmaceutical companies, law firms, and manufacturers will go with the option on the left in Figure 31. They’re sitting on a treasure trove of data, and many of them have the resources to fine-tune their own LLMs, perhaps starting with one of the stronger open-weight models.

Now, suppose my company spent the last 20 years keeping track of which changes to a manufacturing process reduced the defect rate and which ones didn’t. That’s part of my competitive advantage. So, why would I license this data to help train the next version of GPT if my competitors could then ask it how to reduce *their* defect rate?

Speaking of proprietary code, [OpenAI](https://openai.com/index/perplexity-and-intelligence/) uses the pretraining loss on a portion of their own codebase to get an idea of how capable an LLM will be after post-training. Figure 32, adapted from their [post](https://openai.com/index/perplexity-and-intelligence/), shows the numbers going all the way back to GPT-3.5.

[![](https://substackcdn.com/image/fetch/$s_!KoQj!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F37caf657-8b9f-4a40-9408-9e68b4c0991c_1976x1230.png "")](https://substackcdn.com/image/fetch/$s_!KoQj!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F37caf657-8b9f-4a40-9408-9e68b4c0991c_1976x1230.png)

***Figure 32.** How well does each base model predict the next token on the same held-out portion of OpenAI’s codebase? The lower the log-perplexity (i.e., the pretraining loss), the better. [Source: OpenAI](https://openai.com/index/perplexity-and-intelligence/)*

Now, what I found particularly interesting is that it took OpenAI about 3 years to go from a loss of 0.99 (GPT-3.5) to 0.89 (GPT-5.2). This year alone, they went from 0.89 to 0.76 (GPT-6.2 Astra). So, it seems that in terms of pretraining loss, they made more progress this year than in the previous 3 years combined. (And this is particularly impressive if we consider that it presumably gets harder and harder to reduce the pretraining loss as it approaches the irreducible loss of the dataset.)

The crux is how much of the overall progress we can attribute to pretraining. Of course, pretraining is just creating the base model, and post-training is required and responsible for making it capable enough to solve challenging coding, cybersecurity, and Millennium Prize math problems. According to OpenAI, the pre-training loss is still a valuable metric to track in order to predict the capabilities of the resulting post-trained model.

By the way, I [recently](https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4#%C2%A7what-can-we-learn-about-post-training-from-openais-loss-curve-dec-8) took this data a bit further and plotted it against the Artificial Analysis Progress Index V1 scores (see Figure 33 below), which captures the model capabilities after post-training.

[![](https://substackcdn.com/image/fetch/$s_!P-v_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F53d6e82f-655c-4863-9809-91b33871c34a_2400x1916.png "")](https://substackcdn.com/image/fetch/$s_!P-v_!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F53d6e82f-655c-4863-9809-91b33871c34a_2400x1916.png)

***Figure 33.** Notice that o1-preview sits almost directly above GPT-4o (Aug). That’s a 54-point gain on the Artificial Analysis Progress Index v1 at almost the same pretraining loss.*

It’s interesting to see that the steepest slope (progress) was around the time when reasoning training was introduced via o1.

Anyways, back in 2024 and 2025, there was quite a bit of debate about whether we (as a field) were hitting a wall with pretraining.

Now, pretraining loss is obviously a flawed proxy for an LLM’s capabilities. But still, I find it quite interesting to see how much progress OpenAI still made purely on the pretraining side in 2026, without factoring in post-training. I can’t see a plateau at all. I think this is one of the more underappreciated developments of 2026.

Now, in [last year’s State of LLMs article](https://magazine.sebastianraschka.com/p/state-of-llms-2025#%C2%A792-predictions-for-2026), I predicted that a larger proportion of the progress in 2026 would come from inference-time scaling and improved tooling than from improvements to the underlying LLMs themselves.

Well, given the pretraining progress we’ve just seen in OpenAI’s pretraining plot in the previous section, I may have underestimated the latter a bit.

To see what happened on the post-training and inference-time scaling side this year, let’s start with two LLMs for which we can rule out any improvements due to pretraining. According to [Z.ai](https://z.ai/blog/glm-5.3), GLM-5.2 and GLM-5.3 share the same base model. So, for GLM-5.3, they spent more compute on reinforcement learning and trained the LLM on a larger variety of tasks. And it turns out it was a huge jump on benchmarks (see Figure 34 below) thanks to better post-training.

[![](https://substackcdn.com/image/fetch/$s_!RgIj!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F83dcdb3f-6542-47ae-894b-b737b90a5e22_2400x1300.png "")](https://substackcdn.com/image/fetch/$s_!RgIj!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F83dcdb3f-6542-47ae-894b-b737b90a5e22_2400x1300.png)

***Figure 34.** GLM-5.2 and GLM-5.3 share the same pretrained base model. GLM-5.3 outscored GLM-5.2 on all 8 coding benchmarks in [Z.ai’s report](https://z.ai/blog/glm-5.3). The gains are in percentage points.*

There’s a little caveat, though. On DeepSWE, for instance, Z.ai increased the timeout from [2 hours for GLM-5.2](https://huggingface.co/zai-org/GLM-5.2) to [6 hours for GLM-5.3](https://huggingface.co/zai-org/GLM-5.3). I’d be curious how well GLM-5.2 would have done given the extra 4 hours.

I couldn’t find that particular comparison. However, the [DeepSWE team](https://deepswe.datacurve.ai/) evaluated GLM-5.2 at two different reasoning effort settings, which I plotted alongside GLM-5.3 in Figure 35.

[![](https://substackcdn.com/image/fetch/$s_!0sl_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F38c45fe2-2a93-4d24-abf0-107fdb5ee6f6_2400x1016.png "")](https://substackcdn.com/image/fetch/$s_!0sl_!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F38c45fe2-2a93-4d24-abf0-107fdb5ee6f6_2400x1016.png)

***Figure 35.** [DeepSWE v1.1 results](https://deepswe.datacurve.ai/artifacts/v1.1/leaderboard-live.json) on 113 coding tasks using mini-swe-agent. Pass@1 is the percentage of individual attempts that passed the tests. The token counts and costs are averages per attempt.*

Going from high to max reasoning effort, GLM-5.2 gained 7.5 percentage points and cost an extra $1.08 per attempt. Now, what I find particularly interesting is that going from GLM-5.2 to GLM-5.3 at max reasoning effort gave us another 25.2 percentage points. So, we can say that the GLM-5.2 to GLM-5.3 improvements are really due to the post-training, while reasoning effort level settings of course also make a big difference as we can see from the GLM-5.2 High to Max jump.

Next, let’s talk about the coding harness, since harnesses have become a big topic in 2026. As mentioned earlier, most technical workers switched from chat interfaces to harnesses this year.

In Figure 35, we kept the coding harness the same. Let’s now do the opposite and see how much of a difference the harness makes if we keep the LLM the same. In Figure 36, GPT-6 Luna and GLM-5.3-Flash are 18.4 points apart in Devin CLI and only 1.9 points apart in Codex.

[![](https://substackcdn.com/image/fetch/$s_!nmqK!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa58ad8bd-d5ca-44a4-b6a7-be263f265414_2400x1850.png "")](https://substackcdn.com/image/fetch/$s_!nmqK!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa58ad8bd-d5ca-44a4-b6a7-be263f265414_2400x1850.png)

***Figure 36.** [Artificial Analysis](https://artificialanalysis.ai/agents/coding-agents) evaluated both LLMs in 15 coding agent harnesses at max reasoning effort. An asterisk indicates that the two LLMs were evaluated with different versions of the same harness.*

So, was my prediction from last year correct? Well, I have a hard time putting a percentage on how much of this year’s progress we can attribute to inference-time scaling and better tooling. But I think one of the reasons LLMs got so much better in 2026 is that we made improvements on so many fronts at the same time.

1. **LLM architectures.** We can fit longer contexts into the same amount of GPU memory.

2. **Pretraining.** We saw a surprisingly large drop in pretraining loss this year (Figure 32).

3. **Post-training.** We trained LLMs via reinforcement learning on a much wider variety of tasks.

4. **Inference-time scaling.** We allow the LLM to spend more time (or tokens) working on a particularly difficult problem.

5. **Harness engineering.** We got better at deciding which tools the LLM can use and what information to keep in its context window.

In previous years, AGI (artificial general intelligence) was probably the biggest buzzword in AI. This year, I’d say it was RSI (recursive self-improvement).

In short, RSI refers to the loop where an LLM autonomously develops a more capable version of itself, which then develops the next version, and so on.

Now, what I just described above is what is usually considered as the “full” version of RSI. I’ve also seen people refer to a “soft” version, where the LLM can run the experiments on its own, but we still make the main research decisions.

That being said, we could also automate the entire research process without any recursion. Let’s call that “automated research”. For instance, in the middle row of Figure 37 below, LLM A decides which experiments are worth running and carries them out. We use LLM A to develop LLM B, then use LLM A again to develop LLM C, and so on.

With “full” RSI, we additionally add recursion to this automated research setup. That is, once we’ve trained LLM B, we put it in charge of developing LLM C.

[![](https://substackcdn.com/image/fetch/$s_!K9oE!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F20922396-0a90-43f1-ad13-2011378daf19_2380x1720.png "")](https://substackcdn.com/image/fetch/$s_!K9oE!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F20922396-0a90-43f1-ad13-2011378daf19_2380x1720.png)

***Figure 37.** In Round 2, we want to improve LLM B to get LLM C (B → C). I can pick the experiments myself, leave it up to LLM A, or let LLM B figure out how to improve itself.*

Now, which of the three approaches in Figure 37 would give us the best LLM D? I have no idea. :) In fact, I think of RSI more as a spectrum rather than a binary on/off switch.

Even if we just look at the bottom row of Figure 37 above, it makes quite a difference how and what I write down in the prompt and context that kicks off the RSI loop (in terms of scope and constraints).

For instance, let’s go back to Inkling 2 Mini from Section 2.5 and compare two prompts. We could ask an LLM very specifically:

> “Which 12 consecutive transformer blocks in this 24-block LLM should we repeat 3 times?”

Or, we could write a more general prompt like:

> “How can we improve the accuracy of this LLM without increasing the number of parameters?”

In the first case, the LLM could try all 13 possibilities (blocks 1-12, 2-13, etc.). In the second case, would it even occur to the LLM to repeat transformer blocks? I.e., it could come up with better things to try or worse things to try. And in 2027, compute is still a bottleneck for frontier model training, so we have to be selective what we want to run.

Hence, for RSI, it’s very important to develop a system that is very good at predicting the final training loss from different architectural and training recipe tweaks (vs just data set and model size as in conventional scaling laws).

Or in other words, the crux is, given a limited compute budget, which of its ideas would it actually try?

That’s why, as I mentioned in [my reply](https://x.com/rasbt/status/2128252093400236223?a=Ig_ym6DvtqVh2tHM3ZI&s=20) to [Dwarkesh Patel](https://dwarkesh.com/no-internal-external-gap), I don’t think it’s game over for the other labs once one of them has a fully autonomous RSI loop. Again, since compute is a bottleneck, it’s not about how “automatically” the progress moves but how fast progress is being made and how many “correct” big leaps are spun off into experiments.

For instance, suppose we have the hypothetical scenario where two labs A and B start with the same LLM. Each of the two labs can run one big model at a time per month. And each month we try one change to the architecture, e.g., which transformer blocks we repeat.

At Lab A, the LLM picks the first change, trains its successor, and leaves it up to the successor to pick the next change. At Lab B, the (human) researchers decide (with or without the help of LLMs) what to try for the first 4 months before they get their RSI loop up and running.

[![](https://substackcdn.com/image/fetch/$s_!0mVR!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb30048f8-0cc7-4946-b8df-457114ed8237_2400x1590.png "")](https://substackcdn.com/image/fetch/$s_!0mVR!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb30048f8-0cc7-4946-b8df-457114ed8237_2400x1590.png)

***Figure 38.** In this hypothetical example, Lab A is still ahead after 4 months. Lab B’s first RSI run then reduces the validation loss by twice as much as all 5 of Lab A’s runs combined.*

So, what I am trying to say with the scenario depicted in Figure 38 is that only because one lab switches to RSI first, it doesn’t mean it’s automatically always staying ahead of the other labs. It really depends on how the RSI architecture tweaks impact the LLM capabilities.

But either way, I think LLMs could help us avoid a progress plateau by making it feasible to try ideas we’d otherwise not consider because they’d be too complicated to implement and test. For example, think of AlphaGo’s initially confusing Move 37 against Lee Sedol back in 2016, which was considered an unconventional move that human experts first dismissed as a mistake, but then it was an important move to actually win the game.

So, even if RSI doesn’t magically remove compute bottlenecks, an LLM exploring architectures and training recipes without our usual human biases could eventually uncover “Move 37” ideas we simply wouldn’t have thought to try.

If someone had asked me last December what the surprise model category of late 2026 would be, “text classifiers” would not have been anywhere near my list.

After all, text classification is one of the oldest tasks in natural language processing. So, when TypeSafe AI came out of stealth with [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) this year, my first reaction was pretty skeptical. Classifiers used to be my bread and butter, so my initial thought was: “Wait, isn’t this just a classifier with a nice API? I can easily build this myself.”

Then I actually tested it, and my view has shifted since then. Now, I’m actually impressed how well it generalizes to all sorts of tasks ([I even had it play Tetris](https://sebastianraschka.com/videos/tetris-jev/)).

By the way, as of this writing, almost every major AI company has shipped a proprietary decision model of its own.

In short, a decision model is a general-purpose text classifier. This means that instead of generating free-form text outputs like a regular LLM, it takes a free form input text (an email, a support ticket, or an agent’s current state) along with a list of candidate options, and returns a choice (decision), alongside calibrated probabilities.

So, if it’s that simple, why did that create so much excitement? Because it’s very pragmatic, cheap, and useful. For instance, decision models sit right between two extremes we already had (I covered more of the backstory in [Language Models for Text Classification: From Bag-of-Words to Jev](https://magazine.sebastianraschka.com/p/classifier-history-and-jev)):

1. General-purpose LLMs like GPT-6 or Claude can handle the same classification out of the box, but they’re slower and more expensive because they generate text one token at a time. (And even if we prompt them to choose only one text output, they are also not quite as reliable for these tasks.)

2. Task-specific classifiers like a fine-tuned encoder (e.g., ModernBERT) or decoder (e.g., Qwen4 with classification head), which have been around forever, can match or beat a decision model on speed, cost, and accuracy for one specific, narrow problem. However, the downside is that they don’t generalize well to other tasks that they haven’t been explicitly trained or fine-tuned on.

In that sense, Jev felt a bit like a “ChatGPT moment for classification”. With that, I mean that what’s so special about Jev is that it’s a plug-and-play classifier that works across very different tasks (from sorting emails to playing [Tetris in real time](https://sebastianraschka.com/videos/tetris-jev/)) without fine-tuning a custom model in each case. While everyone can train their own classifier pretty easily, a generalized decision model lowers the barrier to entry for throwing it at everyday problems versus using chat models (like GPT-6.3 or Gemini Neon) for everything.

How do decision models work? Since this is already a long article, I want to keep this section brief, but you can check out my longer [Language Models for Text Classification: From Bag-of-Words to Jev](https://magazine.sebastianraschka.com/p/classifier-history-and-jev) if you are interested in more details.

But to give at least a short overview, suppose we fine-tune ModernBERT to route support tickets to one of 3 teams. In a standard classifier, we’d typically use [one output node per team](https://github.com/rasbt/LLMs-from-scratch/tree/main/ch06/01_main-chapter-code). For a flexible decision model, however, we can use a single shared output node instead and score each candidate team in a separate row, as shown in Figure 39 below.

Notice that the same ticket appears 3 times in the input batch. What changes from one row to the next is the team description. So, we get 3 scores (3.0, 1.0, and 0.5) from the same output node. Applying a softmax to these scores gives us an 82% probability for “billing.”

What if we add a 4th team? We simply add a 4th row to the batch.

However, this doesn’t scale well to larger problems. For instance, with 100 teams, we’d have to process the same ticket 100 times. The open-weight [GLiDE V1.2](https://arxiv.org/abs/2611.26509) decision model approach gets around this by including the ticket and all 100 team descriptions in a single prompt.

How did the GLiDE researchers initialize the classification head? They copied 255 rows from [Qwen3.8 27B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-8-27b/)’s output weight matrix, one per answer code. For our 3 teams in Figure 40 below, we apply the softmax to just the scores for A, B, and C. This is basically more of a well-calibrated standard classifier setup.

[![](https://substackcdn.com/image/fetch/$s_!dUUo!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa692382c-e05b-4958-ad86-0169ceb6e807_2400x1384.png "")](https://substackcdn.com/image/fetch/$s_!dUUo!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa692382c-e05b-4958-ad86-0169ceb6e807_2400x1384.png)

***Figure 40.** GLiDE processes the ticket once. I’ve reused the example scores from Figure 39 to make the two approaches easier to compare.*

PS: Interestingly, on the [Latent Space podcast](https://www.youtube.com/watch?v=z9OkBD2-MDU&t=1731s), OpenAI’s Nikunj Handa mentioned that they used the existing GPT-6 Luna weights for the first version of the [Decisions API](https://openai.com/index/decisions-api/). (He didn’t say whether they added a separate classification head.)

Anyways, I think it might be worth implementing, comparing, and discussing a few of these approaches from scratch in a standalone follow-up to [my earlier article on decision models](https://magazine.sebastianraschka.com/p/classifier-history-and-jev) some time. In the meantime, I highly recommend Cameron Wolfe’s [Decision Models: Jev, Kev, Mammoth, Nimble, and More](https://cameronrwolfe.substack.com/p/decision-models).

Decision models are now popular enough that they have their own benchmark section on [Artificial Analysis](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index).

As you can see in Figure 41 below, the field has filled out quickly with proprietary and enterprise offerings from Google (Gemini Decision 2), OpenAI (GPT-6 Luna Decisions), Microsoft (Microsoft-Decision-1.1), NVIDIA (Nemotron 3.5 Decision), and many others, alongside open-weight options. I’d say the two most popular ones right now are GLiDE on the open-weight front and Jev (the original) on the proprietary front.

Now, what makes the comparison in Figure 41 a bit tricky is that we don’t know how big Jev is. My guess is that the GLiDE v1.3 entry in the benchmark is based on [the largest GLiDE model (27B)](https://fastino.ai/blog/glide-decision-model-family), but I couldn’t verify this.

The difference that the base model size makes is huge, as shown in the plots below.

[![](https://substackcdn.com/image/fetch/$s_!Wjgy!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbf257551-3775-42a6-99c5-b1f95d12bf9e_2400x1090.png "")](https://substackcdn.com/image/fetch/$s_!Wjgy!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbf257551-3775-42a6-99c5-b1f95d12bf9e_2400x1090.png)

***Figure 42.** Hugging Face Decision Index scores and median latency on a single RTX PRO 6000 GPU. The training recipe also varied across the 5 GLiDE models. Data from Tables 1 and 8 of the [GLiDE paper](https://arxiv.org/abs/2611.26509).*

Now that so many LLM providers offer decision models, my guess is that we’ll see them pop up in more and more of our everyday workflows.

For instance, I already use Jev once a week to help me find the receipts and invoices I need for my bookkeeping. All I want to know at this point is which emails in my inbox are likely to document an expense. I could just as well use a regular chat model for this initial filtering step, but Jev is faster and cheaper.

How cheap? In my last run, according to the API logs, it made 561 requests to Jev. Even at 1,000 input tokens per request, that’s less than 3 cents in total! It’s basically also cheap enough that I don’t bother with looking for cheaper options. The only angle and reason to switch here is privacy, but since I expect my gmail emails to be already read by Google itself and possibly other third parties on the sender’s side, it hasn’t been the biggest priority, yet (I may just switch to a GLiDE or similar model in the upcoming weeks, though. But I want to make this a thorough transition with tests, and I just haven’t had the time for this yet since there were some more urgent things on my list first.)

Anyways, decision models are very useful but also less flashy than state-of-the-art frontier LLMs. So, I don’t expect them to make any big waves in 2027. But I think they’re here to stay.

Of course, a lot more happened in 2026. As I mentioned at the beginning, I could probably write a whole book about it. And while this article is already really long, there are still 4 things in my notes I’d like to touch on briefly before revisiting last year’s predictions and making a few new ones for 2027.

So, below is a collection of topics that I found particularly interesting in 2026 and are worth discussing (in brief).

In brief, weight-space programming is the idea of having one LLM write code to inspect and modify the weights of another LLM to improve its performance, without a single gradient descent step.

Weight-space programming is one of these topics that came out of nowhere and feels almost absurd and inefficient, and it’s something that intuitively shouldn’t work well… but it surprisingly does!

In [their experiments on weight-space programming](https://rikiyat.github.io/blog/weight-space-programming/), Rikiya Takehi and colleagues at MIT let GPT-6 Astra try out Qwen on practice problems and then inspect and edit Qwen’s weights directly via Python, and it improved the accuracy on MATH-500 by quite a lot.

[![](https://substackcdn.com/image/fetch/$s_!1QYP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1dcfaff0-43c7-463d-9030-7aadb204462c_2400x1030.png "")](https://substackcdn.com/image/fetch/$s_!1QYP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1dcfaff0-43c7-463d-9030-7aadb204462c_2400x1030.png)

***Figure 43.** In [Experiment 8](https://rikiyat.github.io/blog/weight-space-programming/), Astra had a budget of 50 forward passes through Qwen3.5-0.8B. The output limit during evaluation was 32,768 tokens.*

Impressively, Astra only changed 0.016% of the weights to get this big accuracy boost in Figure 43 above. Note that the improved accuracy is likely due to the shortened outputs as the original model was usually exceeding the context limit before writing the final answer.

Either way, while it is impressive that it works, one could potentially also achieve something like this with a few reinforcement learning with verifiable rewards (RLVR) rounds, i.e., reasoning training.

Below are some results from Chapter 6 of my [Build a Reasoning Model (From Scratch)](https://sebastianraschka.com/reasoning-from-scratch/) book using RLVR with GRPO on the Qwen3-0.6B base model. (The previous plot used the 0.8B-reasoning model.)

[![](https://substackcdn.com/image/fetch/$s_!m8Qs!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0f34cc39-a315-4c30-b886-a11ecffa6ddb_2400x1030.png "")](https://substackcdn.com/image/fetch/$s_!m8Qs!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0f34cc39-a315-4c30-b886-a11ecffa6ddb_2400x1030.png)

***Figure 44.** In [Chapter 6](https://github.com/rasbt/reasoning-from-scratch/tree/main/ch06/02_rlvr_grpo_scripts_intro), I trained Qwen3-0.6B-Base for 50 GRPO steps. The output limit during evaluation was 2,048 tokens.*

So, how much would it cost to repeat the two experiments above? Assuming we rent a single GPU at $1.99 per hour (I’m using the standard pricing currently listed at [Lambda](https://lambda.com/pricing)), my back-of-the-envelope estimate is $2 for my GRPO run and $35 for the weight-space programming experiment.

[![](https://substackcdn.com/image/fetch/$s_!RYsH!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F89bd5dec-2d9f-48f0-9144-5a1022548641_2400x1673.png "")](https://substackcdn.com/image/fetch/$s_!RYsH!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F89bd5dec-2d9f-48f0-9144-5a1022548641_2400x1673.png)

***Figure 45.** Estimated cost per run, excluding the final benchmark evaluations. I estimated GPT-6 Astra’s token counts from the [run logs](https://github.com/RikiyaT/lm_understand-logs/tree/main/exp8_math/runs/p50c/turns) because some of the usage counters stopped updating reliably.*

I definitely don’t want to come across as dismissive here, and the fact that weight-space programming works is fascinating. I think gradient descent-based optimization will remain the main toolkit for any sort of serious fine-tuning for the foreseeable future. However, if you download an open-weight LLM and want to do a few quick tweaks, simply throwing a large model like Astra at the problem may lower the barrier for customizing LLMs for many. (It’s definitely an interesting topic I should cover in more depth some time.)

After LLMs already became very, very good at coding around November 2025, math is probably the domain where LLMs made the most impressive progress this year. (Actually, computer-use improvements are very impressive as well, but with “domain”, I meant coding, math, physics, and so on.)

For instance, in May, [an OpenAI model](https://openai.com/index/model-disproves-discrete-geometry-conjecture/) disproved Paul Erdős’s 80-year-old unit distance conjecture. In September, [OpenAI](https://openai.com/index/navier-stokes-solution/) published a proof for the forced version of the Navier-Stokes problem. And in November, [Levent Alpöge](https://alpo.ge/remark.pdf) announced a Lean-formalized proof of the Riemann hypothesis he’d worked out with Claude.

However, I think it doesn’t make mathematicians obsolete, since in each case, experts still had to point the LLM(s) at the right problems.

Also, solving these problems wasn’t trivial or cheap and isn’t something we’ll be able to do routinely in 2027. For instance, the group that [solved the Navier-Stokes problem](https://openai.com/index/navier-stokes-solution/) had about 10,000 agents working in parallel. Across all the groups working on this problem, the agents generated about 130 billion tokens. At [GPT-6.2 Astra’s standard API rate](https://developers.openai.com/api/docs/models/gpt-6.2-astra) of $40 per million output tokens, that would come out to $5.2 million for the output tokens alone, which is of course unattainable for researchers outside the frontier labs.

Either way, I can see a future where LLMs are successfully used, at the direction of mathematicians, to make progress on several smaller and less expensive problems. And they will be able to help with a lot of busywork too so that mathematicians will be able to focus more on the big picture directions and verifications.

In Section 1.1, I mentioned that one of the nice things about using an open-weight LLM via an API is that I can still run it myself if the API provider discontinues it.

Another new issue is not just the discontinuation of some proprietary LLMs but the refusal to help with certain work. For instance, suppose I wanted to pretrain a small GPT-2 model with some of the attention mechanisms we discussed in Section 2. If I asked a newer version of Claude Opus to help me with this, it’d likely [refuse](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-models).

That’s because, as [Anthropic announced on December 18](https://www.anthropic.com/news/expanding-safeguards-ai-research), they’re restricting the use of their upcoming Opus models for LLM pretraining research. This applies to LLMs of all sizes. Interestingly, these restrictions don’t apply to Anthropic’s own internal research models.

And while we’re on the topic of Anthropic, developers also recently [discovered that the Claude Desktop app had been fingerprinting users’ computers](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md) without their knowledge. According to [Anthropic](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), this was part of an experiment they ran on some personal accounts and for which they [apologized on December 29](https://x.com/addyosmani/status/2137782466043654191), but it still feels like a violation of trust.

I don’t want to get into all the Anthropic-related controversies here. (For what it’s worth, I haven’t used Anthropic’s models in the second half of 2026, although I still think their LLMs are very impressive based on the benchmarks.)

Personally, I’d find it quite frustrating if LLMs can’t help with technical work anymore. And going into 2027, I’d also like to have a bit more control over what the software I use to interact with these LLMs does on my computer.

Anyways, these are two more reasons why I care about open-weight LLMs, whether I use them locally on my DGX Spark or (the bigger ones) via an API. Either way, it’s good to have options and not be dependent on a single proprietary provider.

There’s been quite a bit of back and forth this year about who gets to release and download the weights.

In October, [China’s Ministry of Commerce](https://english.mofcom.gov.cn/News/SpokesmansRemarks/art/2026/art_74bf283f105a4b19a11f7430df3671ae.html) proposed export controls on certain LLMs. However, the proposal also included automatic licensing for qualifying open-source releases. So far, though, this doesn’t seem to have had much of an impact on the availability of open-weight LLMs (fingers crossed). In fact, just one week after the announcement, MiniMax had already completed the required registration for several of its models.

Then, on December 9, two US representatives introduced the [TRACE Act](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/xhtml/BILLS-119hr11301ih.html). If it became law, I’d have to provide, among other things, a verified phone number to download certain foreign LLMs from Hugging Face. A day later, two US senators introduced the [Open-Source AI Leadership Act](https://www.govinfo.gov/content/pkg/BILLS-119s5896is/html/BILLS-119s5896is.htm) to encourage the use of *American* open-weight LLMs.

I think 2027 will be a defining year for open-weight LLMs. My prediction in Section 1.5 that the gap will stay at 3-6 months assumes that the labs will still be willing *and allowed* to release the weights of their best LLMs.

In last year’s [State of LLMs](https://magazine.sebastianraschka.com/p/state-of-llms-2025) report, I named *benchmaxxing* as my word of the year, which refers to LLM labs overfitting to benchmarks.

So, what’s this year’s word of the year? I thought it’d be fun to [put my 4 candidates to a vote](https://x.com/rasbt/status/2137980827967660518).

[![](https://substackcdn.com/image/fetch/$s_!HRkY!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9ea17aa7-b4f3-47bf-9f28-c67da608f62a_882x366.png "")](https://substackcdn.com/image/fetch/$s_!HRkY!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9ea17aa7-b4f3-47bf-9f28-c67da608f62a_882x366.png)

***Figure 46.** About 7 hours into [my December 29 poll](https://x.com/rasbt/status/2137980827967660518), harness was 2.0 percentage points ahead of RSI.*

So, it appears that harness is in the lead. I agree, this year has been defined by almost everyone (at least in the tech circles) switching from chat interfaces to coding harnesses (Codex, Pi, OpenCode, Claude Code, etc.) or general agent harnesses (OpenClaw, Hermes, dots, Grokbot, Muse, etc.).

Using a harness just makes sense for getting more out of the LLM. By the way, on this note, you might like my [Components of A Coding Agent](https://magazine.sebastianraschka.com/p/components-of-a-coding-agent) article, where I outlined the main features / components of a coding harness.

How did I do with the [5 predictions I made last December](https://magazine.sebastianraschka.com/p/state-of-llms-2025#%C2%A792-predictions-for-2026)? I’d give myself full credit for 2 and partial credit for the other 3.

**1\. A fast, inexpensive text diffusion model for consumers.** I thought Google would get there first with [Gemini Diffusion](https://deepmind.google/models/gemini-diffusion/), which is still listed as experimental. Sure, there are other models out there like [Mercury 3](https://www.inceptionlabs.ai/blog/introducing-mercury-3), but [text diffusion](https://magazine.sebastianraschka.com/p/beyond-standard-llms) didn’t really go mainstream as a cheap alternative to autoregressive LLMs, so I’ll only take partial credit here. (But hey, instead of diffusion we got decision models!)

**2\. Widespread tool use with local LLMs.** I’d count this one. Virtually all coding and agent harnesses support tool use with local models now (OpenCode, Pi, Qwen Code, Claude Code via Ollama, and so on), and as I mentioned in Section 1.1, running a local coding agent that reads files, edits code, and runs unit tests offline became genuinely practical this year.

**3\. Reinforcement learning with verifiable rewards (RLVR) beyond math and coding.** This one came true as well. E.g., [researchers at Genentech](https://arxiv.org/abs/2609.04735) used RLVR to train Qwen3.6 35B-A3B to modify molecules.

**4\. Less reliance on classical retrieval-augmented generation (RAG).** Quite a few of the companies I talked to this year replaced their classical RAG pipelines with an agent / harness that can search files using `grep`. Unfortunately, I don’t have official statistics here, but I’d give myself partial credit.

**5\. Most of the gains would come from better tooling and inference-time scaling.** This one is also hard to quantify but given the huge variance in Artificial Analysis scores when using different harnesses (see Figure 36 back in Section 3.4), I’d say taking partial credit is fair.

Let’s start by putting the two quantitative predictions from earlier in one place, since both are easy to check in my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/) next year.

**1\. Looped transformers.** [My guess](https://www.youtube.com/watch?v=NQuYA7F9MMo&t=7806s) is that 30-50% of the open-weight LLM releases in the second half of 2027 will reuse transformer blocks in a loop.

How many LLMs would that be if we had the same number of releases as in the second half of 2026?

[![](https://substackcdn.com/image/fetch/$s_!bl67!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffa4df0f5-043e-477b-9da7-88ccc94cae8d_2400x1170.png "")](https://substackcdn.com/image/fetch/$s_!bl67!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffa4df0f5-043e-477b-9da7-88ccc94cae8d_2400x1170.png)

***Figure 47.** Each square corresponds to one release, counted as in Figure 1. I kept the total fixed at 63 for both 2027 examples.*

To fall in the 30-50% range, we’d need 19 to 31 looped transformers. Even at the low end, we’d have to go from 5 to 19.

**2\. The open-weight gap.** I expect the best open-weight LLMs to stay [roughly 3 to 6 months behind](https://www.youtube.com/watch?v=NQuYA7F9MMo&t=7837s) the best publicly available proprietary LLMs on the Artificial Analysis Progress Index.

**3\. The rise of reviewers.** I’ve written quite a bit of my own software (often macOS apps) with the help of coding agents this year. But do I really want to reimplement, test, and maintain every $5 app and service I use?

For instance, I could vibe-code meeting and podcasting apps like Zoom, Google Meet, Riverside, and so on. But imagine being on a podcast and finding out 2 hours later that we’d only recorded four of the five people on the call. Or, imagine we vibecoded our own Dropbox clone, and we’d have to keep our agent running 24/7 to protect against hacks and patch cybersecurity holes. I’d rather use my tokens (and time and energy directing it) for other projects.

Anyways, I think that robust services that rely on a certain level of server communication, cybersecurity, maintenance, and so on will be “safe” from being replaced for the foreseeable future if the prices for these services stay reasonable.

At the same time, of course, as it gets cheaper and easier to develop software, we’ll see a lot more new software in 2027. And I think that’ll make software reviewers I trust a lot more valuable. Suppose someone spent a month testing 10 podcast recording apps and recommended I stick with the one I’m already using or switch to a particular one because it just added this new amazing feature. That’s actually a pretty useful review. It just saved me the time and money I’d have spent trying the other 9 or vibecoding my own. (But of course, I’d still develop certain custom apps for myself, for instance, I now have a pretty comprehensive todo/calendar/scheduling app with lots of bells & whistles that I always wanted.)

Or maybe an even better example is video games. Sure, an LLM can develop technically robust video games, but are they fun to play? Coding used to be the hardest part of the development process. Now, the focus shifts more and more towards testing and iterating, that is, having humans with good taste actually use the product (or play the game) and provide useful feedback to improve it.

Similar to other kinds of software, since there will be more and more video games coming out in 2027 due to the lower barrier, reviewers with taste you trust will become more valuable to pre-filter content to reduce our exposure to slop. The same goes for most other content as well, including software and research papers.

I admit that this “prediction” is less quantifiable, but it’s one of the broader trends I am seeing for 2027 and 2028. And I hope it also brings the point across that humans are not becoming obsolete at all, but the focus shifts more away from lower-level technical work towards planning, designing, testing, using, and iterating.

**4\. From computer use to robotics.** Today, connecting an LLM to a robot usually takes one of the two approaches in Figure 48 below: the LLM either outputs low-level gripper poses directly or sends high-level commands to a specialized vision-language-action (VLA) model.

[![](https://substackcdn.com/image/fetch/$s_!F7AL!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbba7d9f7-c63a-4472-bfcf-965b137300a0_2400x1790.png "")](https://substackcdn.com/image/fetch/$s_!F7AL!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbba7d9f7-c63a-4472-bfcf-965b137300a0_2400x1790.png)

***Figure 48.** The LLM can specify the gripper’s position and orientation (left) or tell a vision-language-action model to “Grasp the handle” (right). [Source](https://arxiv.org/abs/2612.31228)*

For a concrete example of the direct-control approach on the left, [Hengyuan Hu and colleagues](https://arxiv.org/abs/2607.11119) already used Codex with GPT-6 Astra this year to control a Stretch 4 robot through a visual interface, without training a specialized robot policy.

So, here’s my prediction for 2027: as an alternative to training specialized VLA models, it’ll become much more routine to use a general-purpose computer-use agent (like Astra in the Codex/ChatGPT app) to operate a robot directly through the same remote-control software a person uses, with just screenshots, mouse clicks, and keystrokes.

**5\. AI (content) fatigue.** My last prediction is a bit less technical.

When a podcast host recently asked me about my predictions for 2027 on the podcast, I happened to glance at the books on my desk. After spending most of the day programming and working with LLMs, I enjoy reading a novel (on physical paper) before going to bed. And, perhaps coincidentally, most of the novels I’ve been reading lately were written before LLMs came along.

Ha, maybe my favorite genre of science fiction in 2027 will be books about AI written before AI. :)

Anyways, my guess is that the more we use generative AI at work, the less interested we’ll be in consuming AI-generated content in our spare time. In fact, I think we’ll increasingly go out of our way to find content created by other people.

For example, why would anyone listen to a 1 to 2-hour podcast where five people occasionally interrupt each other, go off on tangents, and take several minutes to explain something an LLM could summarize in a paragraph? Well, I don’t know about you, but I often find the tangents to be the most enjoyable part. And I’m there for the people, too.

(By the way, I started my own [podcast](https://magazine.sebastianraschka.com/s/ahead-of-ai-to-go) last month. Although, in the interest of full disclosure, my episodes are considerably shorter. :) )

That being said, thanks for reading the long version and for all the thoughtful comments and questions this year. I’m looking forward to continuing these conversations in 2027!

Cheers,\
Sebastian

[![](https://substackcdn.com/image/fetch/$s_!7FRV!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0995fd02-08ba-46db-9c92-faf4a3c94fb5_4264x2967.jpeg "")](https://substackcdn.com/image/fetch/$s_!7FRV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0995fd02-08ba-46db-9c92-faf4a3c94fb5_4264x2967.jpeg)

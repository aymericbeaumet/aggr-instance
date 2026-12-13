---
title: How US and Chinese LLMs Build on Each Other
link: https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on
source: magazine-sebastianraschka-com
published: 2026-12-12T12:21:28Z
updated: 2026-12-12T12:21:28Z
first_seen: 2026-12-13T01:28:32.543058621Z
authors:
- Sebastian Raschka, PhD
summary: Where Components in Modern LLM Architectures Came From and How These Ideas Traveled Between Research Labs
content: extracted
html: 2026-12-12-how-us-and-chinese-llms-build-on-each-other.html
remote_preview:
  url: https://substack-post-media.s3.amazonaws.com/public/images/aa27c7c6-4692-4726-89af-2e7b01c74f43_2912x1632.png
---

Where Components in Modern LLM Architectures Came From and How These Ideas Traveled Between Research Labs

In a short [Note](https://substack.com/@rasbt/note/c-393239969) on Substack, I recently wrote that US open-weight models wouldn’t be this good without Chinese open-weight models and vice versa. And proprietary models wouldn’t be this good (and cheap) without open-weight models.

In this article, I wanted to follow up on this post and analyze the contributions from each side in a bit more detail, one component at a time.

[![](https://substackcdn.com/image/fetch/$s_!B2RK!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa8592ecc-e30b-4597-b341-5c0dca72be6e_4000x3520.png "")](https://substackcdn.com/image/fetch/$s_!B2RK!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa8592ecc-e30b-4597-b341-5c0dca72be6e_4000x3520.png)

*Figure 1. A timeline of architectural ideas shared by US and Chinese labs. Updated from my [original chart](https://substack.com/@rasbt/note/c-393239969).*

(Note that many people reached out asking about European models, and they are covered later in this article as well.)

Another point worth mentioning is that both the figure and the article focus on architectural components. I left out training techniques for two reasons. First, most labs don’t share their training techniques, so it would be harder to give proper credit and figure out how many models currently use each technique. Second, at approximately nine thousand words, this article is already one of the longest articles on my blog, and training techniques deserve a separate article (maybe some time in the future).

Before we begin, I’d like to clarify a few things about the figure above.

- A solid arrow means the later team cited the earlier work or documented using the component explicitly in their technical report.

- I used dotted lines where I found the same idea in two models but couldn’t establish a direct connection. For example, Primer and Kimi Linear both apply short convolutions to the queries, keys, and values. The Kimi Linear authors actually cite Gated DeltaNet for this (see Section 4). The solid arrow from Longformer to MiMo-V2-Flash indicates that Xiaomi cites Longformer for sliding-window attention.

- The connections are not exhaustive. For instance, I tried to focus on drawing the connections from the earliest appearance of a component or design on one side (in either a paper or an open-weight model) to the other side. However, the plots below show how common these components are among the models in my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/).

In the following sections, I will discuss each concept and connection in a bit more detail.

Let’s start from the top and briefly cover RoPE. I think it’s fair to skip the original transformer design and the first GPT architecture itself, since I’ve covered them many times before. (For a detailed discussion of the original GPT architecture, my book [Build a Large Language Model (From Scratch)](https://amzn.to/4fqvn0D) might be the best place to start.)

Technically, the looped transformer design comes a bit earlier on the timeline, as shown in the figure below, but since looped transformers were a niche topic in 2018 and have only recently gained popularity, we will revisit them later in Section 13.

![](https://substackcdn.com/image/fetch/$s_!5DnV!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa927192a-eb01-4535-a0aa-30e3434234c0_3490x794.png "")

*Figure 2. RoPE from RoFormer to LLaMA.*

My previous article, [Understanding Positional Embeddings in Modern LLMs](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings), covered RoPE and the relevant background in detail (about 10,000 words). So, I hope you will forgive me if I keep the explanation short here.

RoPE, in short, is about adding explicit positional information into the attention mechanism. Suppose one token is at position 5 and (as query) looks back at a token at position 2. Now, let’s add 3 tokens at the beginning (e.g., think adding a system prompt). We are then at position 8 looking back at position 5. In both cases, the two tokens are 3 positions apart (8 - 5 = 5 - 2 = 3). In other words, the relative distance is the same one that enters the attention score via RoPE.

[![](https://substackcdn.com/image/fetch/$s_!zCvs!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe3dd1645-4339-476f-87b0-413803705814_2022x2517.png "")](https://substackcdn.com/image/fetch/$s_!zCvs!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe3dd1645-4339-476f-87b0-413803705814_2022x2517.png)

*Figure 3. Where MiniMax-M3 applies RoPE. From my [guide to positional embeddings](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings).*

Jianlin Su and colleagues, who proposed RoPE in the [RoFormer paper](https://arxiv.org/abs/2104.09864) back in 2021, applied a rotation to pairs of features in each query and key. How much we rotate a given pair depends on the position of the token. And each pair has its own rotation rate.

[The original LLaMA paper](https://arxiv.org/abs/2302.13971) explicitly credits RoFormer for this idea and design. That’s the first China-to-US arrow in the chart, where it shows a US lab adopting a method from China for an open-weight model (all authors of the RoFormer paper were affiliated with Zhuiyi Technology Co., Ltd. in Shenzhen). (For completeness, [EleutherAI’s GPT-NeoX-20B](https://arxiv.org/abs/2204.06745) already used RoPE in 2022, before LLaMA came out.)

Today, almost every transformer-based LLM uses RoPE (see my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/) if you want to inspect them).

Instead of providing a large list of all the architectures that include it, let’s try the inverse: As far as I know, the only notable transformer-based LLM architecture that is NOT using RoPE is [Inkling 2 Small](https://sebastianraschka.com/llm-architecture-gallery/models/inkling-2-small/), which uses a learned relative-position bias. (See my [RoPE article](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings) for details.)

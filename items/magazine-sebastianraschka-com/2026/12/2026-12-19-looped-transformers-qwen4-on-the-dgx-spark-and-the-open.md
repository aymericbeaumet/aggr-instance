---
title: Looped Transformers, Qwen4 on the DGX Spark, and the Open-Weight Gap
link: https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4
source: magazine-sebastianraschka-com
published: 2026-12-19T12:51:30Z
updated: 2026-12-19T12:51:30Z
first_seen: 2026-12-19T14:33:10.559674040Z
authors:
- Sebastian Raschka, PhD
summary: December 2026 LLM Research Roundup
content: extracted
html: 2026-12-19-looped-transformers-qwen4-on-the-dgx-spark-and-the-open.html
remote_preview:
  url: https://substack-post-media.s3.amazonaws.com/public/images/1050617f-6dc3-46d0-8dec-0d3981fd9605_2912x1632.png
---

December 2026 LLM Research Roundup

In between my longer *Ahead of AI* articles, I often post shorter write-ups on Substack Notes and other platforms discussing or sharing relatively timely LLM- and AI-related developments. I’ve collected a few of them here, including new open-weight LLM releases and some interesting developments on the proprietary LLM front.

Last weekend, I joined a book club for a Q&A about *Build a Reasoning Model (From Scratch)*. When the discussion turned to recent developments in LLM research, quite a few of the figures I’d shared on Substack Notes and elsewhere came in handy when answering some of the attendees’ questions.

So, it occurred to me that if you read my main, monthly *Ahead of AI* articles I sent via email, you may have missed most of these smaller yet (hopefully) interesting notes. And I thought I’d try sending out a roundup like this about once a month, in addition to my regular technical articles.

(There’s also a quick poll at the end. I’m curious whether you’d like to receive more of these roundups in addition to the regular articles.)

I’ve listed the notes in chronological order since a few of them build on each other.

By the way, if you’re reading this on the Substack [website view of this article](https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4), you can use the table of contents on the left to jump to the topics you’re most interested in.

Catching up on the 10 (!) open LLM architecture releases from the past month. Quite a lot happened in October.

I guess we can call it “Open October”!

1.  [Kolibri-1](https://sebastianraschka.com/llm-architecture-gallery/models/kolibri-1-78b/) (78B): A notable model from Germany. Features classic Grouped Query Attention (GQA) and Sliding Window Attention (SWA) attention module.

2.  [Ling 3.1 Flash](https://sebastianraschka.com/llm-architecture-gallery/models/ling-3-1-flash/) (560B): Uses Kimi Delta Attention and the eighth uses gated Multi-head Latent Attention (MLA) inspired by DeepSeek.

3.  [Muse Spark Open](https://sebastianraschka.com/llm-architecture-gallery/models/muse-spark-open-816b-a42b/) (816B): Besides Muse Glimmer, the first major open weight release from Meta (since Llama). Uses classic GQA + SWA but adds a LatentMoE.

4.  [Nemotron 3.5 Super VL](https://sebastianraschka.com/llm-architecture-gallery/models/nemotron-3-5-super-vl-120b-a12b/) (120B): Combines Mamba-2 layers with just eight attention layers. Also LatentMoE

5.  [Dory1.0](https://sebastianraschka.com/llm-architecture-gallery/models/dory1-0-4b/) (4B): A looped transformer design.

6.  [Reflection Beam](https://sebastianraschka.com/llm-architecture-gallery/models/reflection-beam-501b/) (501B): GQA+SWA architecture.

7.  [Recursive Flint](https://sebastianraschka.com/llm-architecture-gallery/models/recursive-flint-40b-a2-5b/) (40B): Note that “Recursive” is the company name; the architecture is a fairly standard MoE with GQA and SWA.

8.  [MiniMax M3.1-Flash](https://sebastianraschka.com/llm-architecture-gallery/models/minimax-m3-1-flash-428b/) (428B): Uses their own MiniMax Sparse Attention module.

9.  [LFM3](https://sebastianraschka.com/llm-architecture-gallery/models/lfm3-1-7b/) (1.7B): Hybrid architecture that mixes short convolutions and attention.

10. [Mistral Large 4](https://sebastianraschka.com/llm-architecture-gallery/models/mistral-large-4/) (1T) combines MLA with sparse attention.

Currently working towards a bigger open LLM roundup. But in the meantime, just one of the interesting trends that stood out. I.e., looks like the transition from full to hybrid attention continues.

In 2025, there were still lots of full attention models, with a shift to “some full attention” hybrids.

In the first half of 2026, the trend towards “some full attention” hybrids continued.

And now, in the second half of 2026, we have a 50/50 split between “some full attention” hybrids and models that don’t use full attention at all anymore. And yes, there are also no full attention models anymore.

The plot legend here means,

- Full attention throughout = Global MHA, GQA, dense MLA, CCA in EVERY layer.

- Some full attention = Full global attn mixed with: sliding-window/chunked attention, Gated DeltaNet, KDA, Mamba-2, Lightning Attention, convolutions, sparse attention.

- No full attention = Zero dense global layers.

The main implication is that the trend goes towards making long contexts cheaper to use. This means, it makes the architectures more suitable for long documents and conversations, large code bases, and of course agent use cases that rely on a lot of tool calls.

In particular, there are two distinct efficiency gains here:

1. Less attention computation, since sparse attention and the like select tokens or blocks from the context and perform the expensive attention operation from only that subset. (Note that it can still retrieve information from distant positions.)

2. Less memory for retaining context in some architectures, meaning that recurrent layers such as Gated DeltaNet maintain a fixed-size state. Of course, this saves memory, but compressing the history creates challenges for exact retrieval, so they are usually intermixed with traditional attention methods (sparse or full).

I seriously think US open-weight models wouldn’t be this good without Chinese open-weight models and vice versa. And proprietary models wouldn’t be this good (and cheap) without open-weight models.

Competition is a good thing.

[![](https://substackcdn.com/image/fetch/$s_!0AUc!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe6ad9329-e05a-46ff-8bc8-329c59a736cc_1920x1920.webp "")](https://sebastianraschka.com/images/blog/2026/us-china-open-weight-feedback-loop/how-llms-build-on-each-other.webp?v=2)

***Figure 3.** A timeline of architectural ideas shared by US and Chinese LLMs.*

You can find an updated version of this plot in my recent [How US and Chinese LLMs Build on Each Other](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on) article:

## [How US and Chinese LLMs Build on Each Other](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)

·

Dec 12

[![How US and Chinese LLMs Build on Each Other](https://substackcdn.com/image/fetch/$s_!e5Jq!,w_280,h_280,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa27c7c6-4692-4726-89af-2e7b01c74f43_2912x1632.png)](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)

In a short Note on Substack, I recently wrote that US open-weight models wouldn’t be this good without Chinese open-weight models and vice versa. And proprietary models wouldn’t be this good (and cheap) without open-weight models.

Finally, there is some information from one of the closed labs that backs up the fact that pre-training is not plateauing. (This is great and rare transparency from OpenAI.)

As I kept saying last year, pre-training is not plateauing, but it’s boring. Reinforcement learning with verifiable rewards (RLVR) for reasoning and agent harness was where most of the attention was.

Still, pre-training is super important to establish the foundation for later progress via RLVR and harness engineering. I.e.,

- pre-training equips the model with knowledge,

- and post-training (supervised fine-tuning and RLVR) lets the model access the knowledge

- and the harness lets the model apply that knowledge.

Note that the chart above reports log-perplexity, which is a next-token prediction metric (not a task-solving success metric). It’s fascinating how well it (still) correlates with perceived real-world performance (after rounds of post-training), though.

Let’s say I write “I really like chocolate”. Now, given “I really like”, what probability does the LLM assign to “chocolate”? If it’s 10%, for example, the loss for this particular token is -ln(0.1) ≈ 2.3.

If we average these losses over all the target tokens, we get the good old cross-entropy loss, i.e., the log-perplexity in the plot above. And to get the perplexity itself, we simply exponentiate the loss (`torch.exp(loss)` in PyTorch).

I work through the calculation in PyTorch in [section 5.1.2 of the LLMs from Scratch notebook](https://github.com/rasbt/LLMs-from-scratch/blob/main/ch05/01_main-chapter-code/ch05.ipynb). I also cover it in [Build a Reasoning Model (From Scratch)](https://amzn.to/4aAKiFY).

Now, I’d still love to see the same plot with training FLOPs on the x-axis.

Anyways, I expect the big labs to keep investing in pre-training. It won’t be the flashy and sexy work people will talk about (like RLVR in 2025 & 2026), but some of the gains may still come from this fairly boring work, like figuring out how much code to put in the training mix.

Anthropic has benefited enormously from publicly available research, including the original Transformer architecture, scaling laws, and many advances in training and post-training.

So, I was a bit skeptical when I read Dario Amodei’s call to protect “algorithmic secrets” alongside model weights in his [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) essay.

Protect your weights from theft. Of course. But would the original Transformer architecture, for instance, have qualified as an “algorithmic secret” back in 2017?

I’d argue that sharing this type of research is what allows other labs and independent researchers to keep up (and what made labs like Anthropic possible in the first place).

Anthropic has kept Claude’s weights private. Other US labs have shared weights for some of their models, including [Google’s Gemma](https://ai.google.dev/gemma), [OpenAI’s gpt-oss](https://openai.com/index/introducing-gpt-oss/), [xAI’s Grok-1](https://x.ai/news/grok-os), and [Meta’s Muse Spark Open](https://research.meta.ai/blog/muse-spark-open).

Of course, it’s entirely up to Anthropic what they want to share. I’m just wondering how far along they’d be today had the other labs taken this advice to heart a few years ago.

Research ideas have flowed from Chinese labs to US labs, too.

- Rotary position embeddings (RoPE), now a staple in LLMs, came from Zhuiyi’s [RoFormer](https://arxiv.org/abs/2104.09864).

- Group Relative Policy Optimization (GRPO) came from [DeepSeekMath](https://arxiv.org/abs/2402.03300). DeepSeek later used it to train [DeepSeek-R1](https://arxiv.org/abs/2501.12948).

- DeepSeek introduced multi-head latent attention (MLA) in [DeepSeek-V2](https://arxiv.org/abs/2405.04434). AMD later used it in [Instella-MoE](https://arxiv.org/abs/2609.00791).

If the labs that benefited so much from open research share less of their own work and encourage others to do the same, it looks to me like they’re pulling up the ladder.

Practically out of nowhere, Amazon just shared a 1.1T-parameter open-weight LLM yesterday.

Jeff Bezos (Amazon’s founder) [said](https://x.com/JeffBezos/status/2127828099622695164), “Fine-tune it, modify it, and build it into your commercial products,” which is a well-timed take after Dario Amodei’s (/Anthropic’s) [“pacing the frontier” letter](https://darioamodei.com/post/we-must-pace-the-frontier) earlier this week.

Performance-wise, [Amazon Ergo 1.1T](https://sebastianraschka.com/llm-architecture-gallery/models/amazon-ergo-1-1t-a55b/) also just took the lead in US open-weight models on the [Artificial Analysis Intelligence Index](https://artificialanalysis.ai/models/amazon-ergo) (just behind Kimi K3.1 Pro).

Size-wise, Ergo ranks fifth among open-weight models.

1. Kimi K3 (2.8T total, 104B active)

2. Kimi K3.1 Pro (2.8T total, 104B active)

3. DeepSeek V4-Pro (1.6T total, 49B active)

4. LongCat-2.5 (1.6T total, ~48B active)

5. Amazon Ergo (1.1T total, 55B active)

Architecturally, Ergo uses the classic [sliding-window attention + grouped-query attention approach](https://magazine.sebastianraschka.com/i/191674053/4-sliding-window-attention-swa). Also, it’s another [RoPE + NoPE hybrid](https://magazine.sebastianraschka.com/i/224926947/62-nope-layers).

It’s a relatively classic but proven design, and I’d say the good performance speaks for itself.

Maybe one thing that stands out is the squared ReLU instead of the SwiGLU approach in the FFN / MoE experts (e.g., similar to Nemotron 3 Nano 30B-A3B and Nemotron 3 Super 120B-A12B).

Anyway, it’s a pretty nice launch and addition to the open-weight ecosystem!

**[How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) (Dec 3)**

With today’s cryptography announcements, I got curious about how far open-weight models are behind the proprietary frontier and wanted to back this up with some numbers.

So I plotted the open-weight lag from May 2024 to December 2026. The Artificial Analysis Intelligence Index is useful for comparing new releases, and the evaluations it uses change between versions. To compare models over time on a common scale, I used the [Artificial Analysis Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index).

How to read this chart below? For each major open-weight model release listed there, it takes the day its weights became public and then looked back to the first day a (publicly available) proprietary model matched or exceeded its score. The difference between those dates is the lag at release. To give a concrete example using [Kimi K3.1 Pro](https://sebastianraschka.com/llm-architecture-gallery/#card-kimi-k3-1-pro), the day it was released it was on par with Claude Fable 5.1, which was released 64 days ago.

Doing the same for a few of the other major open-weight releases, I got anywhere from about 2 to 6 months. Llama 3.1 405B was 71 days behind, [DeepSeek-R1](https://sebastianraschka.com/llm-architecture-gallery/#card-deepseek-r1) was 130 days behind, [Kimi K3](https://sebastianraschka.com/llm-architecture-gallery/#card-kimi-k3) was 95 days behind, and [Amazon Ergo](https://sebastianraschka.com/llm-architecture-gallery/#card-amazon-ergo-1-1t-a55b) was 175 days behind.

[![](https://substackcdn.com/image/fetch/$s_!8ZSk!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F065fd36f-bdbf-4aa1-94c1-a6747fb37705_1410x1748.webp "")](https://substackcdn.com/image/fetch/$s_!8ZSk!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F065fd36f-bdbf-4aa1-94c1-a6747fb37705_1410x1748.webp)

***Figure 7.** How long it took open-weight models to match the scores of proprietary models.*

To clarify how to interpet the two numbers with Kimi K3.1 Pro in the plot above:

- 64 days in the plot is the lag when Kimi’s weights became public on November 4.

- 93 days in the table is the lag as of December 3 (when this plot was created), 29 days after the weights release.

That puts the Chinese and US open-weight leaders about 3 months apart (as of when this plot was created) by this measure. However, private labs like Anthropic and OpenAI are said to have more capable models internally and may have reached these scores earlier with these private models.

If you enjoyed this roundup and would like to support my work, please consider [becoming a paid subscriber](https://magazine.sebastianraschka.com/subscribe) or picking up a copy of my book, *[Build a Reasoning Model (From Scratch)](https://amzn.to/4aAKiFY)*. Your support helps me spend more time on the experiments and illustrations that go into these articles.

Like Qwen3.6-35B-A3B, Qwen4 uses [Gated DeltaNet](https://magazine.sebastianraschka.com/i/191674053/7-hybrid-attention) in 30 of its 40 layers. In the other 10, Qwen4 moved from full [gated attention](https://magazine.sebastianraschka.com/i/191674053/6-gated-attention) to Qwen Sparse Attention (QSA).

Sure, Qwen3.8-Flash-Next used this architecture design previously, but Qwen4 now brings that more experimental design to a nice, compact 35B model (down from 125B in Flash-Next).

By the way, the “35B” (35-billion parameters) part may be a bit misleading as it uses a 20B n-gram table and you get about 55B for the core model and embeddings. (I briefly covered n-gram embeddings in Section 19 of my [recent Substack article](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on) on U.S. and Chinese open-weight models.)

[![](https://substackcdn.com/image/fetch/$s_!SaTO!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffed9a46d-3c5e-4bbb-a496-48804f8482a9_3130x1894.webp "")](https://substackcdn.com/image/fetch/$s_!SaTO!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffed9a46d-3c5e-4bbb-a496-48804f8482a9_3130x1894.webp)

***Figure 8.** Qwen4’s architecture, benchmark scores, and performance on the DGX Spark.*

To see how well it runs in practice, I just ran Qwen4 and the good old dense Qwen3.8-27B on my DGX Spark using llama.cpp for some comparisons (8K context and 4-bit `Q4_K_M` weights) below:

- Qwen4 generated about 55 tokens/s versus 11.5 for Qwen3.8-27B. That’s 4.8x as fast.

- It processed prompts 2.5x as fast.

- Peak RAM was 32.5 GiB for Qwen4 and 20.2 GiB for Qwen3.8-27B.

I also compared Qwen3.6-35B-A3B (no n-gram table) with Qwen4-35B-A3B using the same 4-bit settings on my DGX Spark. Just loading Qwen4 took up about 12 GiB more RAM (32.0 vs. 20.4 GiB), and I hadn’t even entered a prompt yet!

![](https://substackcdn.com/image/fetch/$s_!4Td_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0c6b699f-c0bc-4ddf-9cd7-3378e6a5412e_1920x494.png)

***Figure 9.** RAM used by each model on its own, excluding the DGX Spark’s idle memory usage. [Original screenshot](https://sebastianraschka.com/images/blog/2026/good-morning-qwen4/dgx-spark-memory-qwen4-vs-qwen36.png)*

Most of those extra 12 GiB come from Qwen4’s 20B-parameter n-gram table. So, I was curious how much slower token generation would be if I left the table on the Spark’s SSD and only loaded the rows as needed.

I tried this via `--lazy-mode on` in llama.cpp and got almost all of those 12 GiB back (10.9 GiB at peak). And as you can see below, token generation was only about 5% slower with a 512-token prompt and 3.5% slower with a 4,096-token prompt.

For each setting, I had Qwen4-35B-A3B (`Q4_K_M`) generate 256 tokens per run and took the median speed over 6 warm runs.

[![](https://substackcdn.com/image/fetch/$s_!AjxF!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6e1fd598-5d99-4752-abfd-315fd588e033_1920x1402.png)](https://substackcdn.com/image/fetch/$s_!AjxF!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6e1fd598-5d99-4752-abfd-315fd588e033_1920x1402.png)

***Figure 10.** Memory usage of Qwen4 with and without lazy mode (on the DGX Spark).*

Qwen4-35B-A3B has only been out a day, but it might be my next daily driver when it comes to local models on the DGX Spark.

As always, for more info and higher-res figures, see my [LLM gallery](https://sebastianraschka.com/llm-architecture-gallery/).

Recently, OpenAI proposed using pre-training loss as a proxy for LLM progress. I thought it’d be interesting to use this to get a glimpse of the post-training contributions.

The plot below shows the base-model loss (as log-perplexity) on held-out code of the pre-trained models versus the [Artificial Analysis Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index) scores of their released post-trained models. The index score combines several benchmarks (MMLU-Pro, AIME 2024, LiveCodeBench, and others).

Note that I am using “log-perplexity” as a term here because that was used by OpenAI, but with natural logs, perplexity = *e*loss, so ln(perplexity) = loss.

Or in other words, that’s simple the pre-training loss. This also known as average negative log-likelihood (NLL) or cross-entropy, as you may know from my *[Build A Large Language Model (From Scratch)](https://amzn.to/4fqvn0D)* and*[Build A Reasoning Model (From Scratch)](https://amzn.to/4aAKiFY)* [books](https://sebastianraschka.com/books/).

The [Progress Index](https://artificialanalysis.ai/methodology/progress-index) is on a rescaled log-odds scale. For a given task, a fixed increase in the index multiplies the estimated odds of success by the same factor anywhere on the scale.

I aligned the axes at the GPT-3.5 and GPT-4 slope to make the curves easier to compare. However, keep in mind that the two measures (log-perplexity and index scores) can relate nonlinearly. Now, if you just look at the pre-training loss on held-out code, there’s hardly any difference between GPT-4o and o1-preview.

So, what happens if we plot the Artificial Analysis scores against the base models’ log-perplexity? As you can see below, o1-preview ends up quite a bit higher than GPT-4o at almost the exact same x-coordinate.

[![](https://substackcdn.com/image/fetch/$s_!HLS8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9b491015-0b9f-4bb0-b898-b17a6d80aac8_1828x1450.png "")](https://substackcdn.com/image/fetch/$s_!HLS8!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9b491015-0b9f-4bb0-b898-b17a6d80aac8_1828x1450.png)

***Figure 12.** Artificial Analysis Progress Index scores plotted against base-model log-perplexity.*

I suspect pre-training progress is still essential to the steep overall slope reflected in the Artificial Analysis scores.

(If OpenAI staff is reading this and has some extra compute lying around, it would be interesting to keep GPT-4o base fixed and then apply all the post-training methods from Q2 2024 to today and see how that slope compares.)

I often get asked whether it’s still worthwhile learning how to code. As a general principle, I still believe you will get more out of the agent if you understand both the tool and the subject matter. So, I suggest a two-pronged approach:

1. Understand code & fundamentals to ask the right questions, develop taste, and nudge the agent in the right direction.

2. Understand how to develop with agents. This is important for automating the tedious parts, moving faster, and not getting left behind.

How much longer does it take to generate a token if we run the same 12 transformer layers 3 times instead of once?

I got curious about this when Thinking Machines shared their new open-weight [Inkling 2 Mini base model](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base). Base model releases are rarer than we want them to be, and this one happens to be a looped transformer.

**From the model card:**

- 24 layers. The middle 12 run 3 times with shared weights (48 layer applications per token)

- Mixture-of-Experts (MoE), 8 of 128 experts per token

- Hybrid local/global attention

- 26.4B total, 5.4B active (3.4B with a single pass, plus ~1.0B for each extra loop)

- \~20 GB checkpoint in NVFP4/MXFP8, runs on a single DGX Spark

Since it’s the checkpoint before SFT and RL, it’s maybe a nice testbed for researchers interested in looking at how much of the looping benefit is already there after pre-training vs. what post-training adds.

Below is the architecture drawing I posted a few weeks ago (the base model shares the same design).

**Timing the extra passes on my DGX Spark (Dec 12)**

In Inkling 2 Mini, only the middle 12 layers (7-18) are looped. Since the number of passes is fixed at 3, I used Thinking Machines’ [variable-loop research checkpoint](https://huggingface.co/thinkingmachines/TML-d24-varloop-research) to compare 1, 2, and 3 passes on my DGX Spark with vLLM (version 0.35.0).

With a 4,096-token prompt, I got the following decoding speeds.

- 1 pass: 68.0 tokens/s (14.7 ms/token)

- 2 passes: 48.6 tokens/s (20.6 ms/token)

- 3 passes: 37.8 tokens/s (26.4 ms/token)

I generated 128 tokens per run (batch size 1, no speculative decoding) and took the median of 5 runs per setting.

How come I lost 19.4 tokens/s going from 1 to 2 passes and only 10.8 tokens/s going from 2 to 3? Well, at 68 tokens/s, it takes us 1,000 / 68 ≈ 14.7 ms to generate one token. Now, if you subtract the numbers in parentheses above, the second pass adds 5.9 ms (20.6 − 14.7) and the third one adds 5.8 ms (26.4 - 20.6). So, almost exactly the same!

And I’d say 37.8 tokens/s is still pretty snappy for a local LLM.

**Why not just add more layers?**

Looping doesn’t inherently give the model more latent reasoning capacity than adding the equivalent number of layers. Both approaches allow the model to perform more computation before generating the next token.

Let’s take [Nanbeige4.2-3B](https://sebastianraschka.com/llm-architecture-gallery/models/nanbeige-4-2-3b/) as a simpler example. It runs the same 22 transformer blocks twice. How does this compare to a regular transformer with 44 blocks of the same size?

[![](https://substackcdn.com/image/fetch/$s_!qdMD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6e954573-cfc7-4009-a374-61fc24d9210c_1920x778.png)](https://substackcdn.com/image/fetch/$s_!qdMD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6e954573-cfc7-4009-a374-61fc24d9210c_1920x778.png)

***Figure 14.** Running the same 22 layers twice vs. running 44 different layers once.*

Does looping help in practice? [Saunshi et al.](https://arxiv.org/pdf/2502.17416) compared a 12-layer transformer looped twice with a regular 24-layer transformer at the same compute budget.

What I found particularly interesting here is that the model with the higher (i.e., worse) validation perplexity solved more math word problems.

So, for every 100 math word problems, the looped 12-layer model solved 5 more on average (34.3% vs. 29.3%). And that’s with only half as many parameters in the transformer blocks! We see a similar trend for the reasoning primitives (51.2% vs. 47.5%). For closed-book QA, the regular 24-layer model did better.

For more on looped transformers, have a look at Figure 6 in my article [GPT-6 Astra, Looped Transformers, and Hidden Reasoning](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and):

## [GPT-6 Astra, Looped Transformers, and Hidden Reasoning](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and)

·

Sep 9

[![GPT-6 Astra, Looped Transformers, and Hidden Reasoning](https://substackcdn.com/image/fetch/$s_!bGKc!,w_280,h_280,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3d2ac2ec-ab80-43a8-aa93-a33a846dda43_1564x874.png)](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and)

A lot has happened in the last few weeks. I am sure that OpenAI’s GPT-6 Astra is top of mind for everyone right now. In particular, thoughts on its performance, the looped transformer/recurrent depth aspects, and rumors that Astra is “hiding” its reasoning trace (i.e., chain of thought).

In the case of Inkling 2 Mini, we know exactly which layers the model reuses. Now, could we tell whether a model is a looped transformer just by looking at its benchmark scores?

Anthropic recently shared a [report](https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf) showing that Model 7 scored well above the trend set by earlier models on its no-chain-of-thought evaluations.

Let’s assume for a moment that Model 7, like Inkling 2 Mini, runs some of its layers multiple times to do more computation per token (I couldn’t tell from the report). Now, if we ran those layers only once, how much (if at all) would Model 7’s score in the plot below change?

Please forgive me for the missing y-axis. This is how Anthropic reported this. The values on the y-axis represent their own “index” values.

Either way, in my view, the chart alone doesn’t indicate that this model 7 is a new breakthrough here. We saw the same thing for Astra many months ago (also a looped architecture), which I plotted below. Note that I plotted this plot with a different y-axis based on publicly available benchmark data.

The point here is that yes, a looped transformer can be a step up from the previous generation of models.

But it doesn’t mean that CoT is dead. The previous 2 plots show the performance of models without CoT. However, a looped transformer that uses CoT reasoning, in addition to the increased computation (reasoning) in latent space, can be even better, as you can see below.

Moving forward, I expect more and more architectures to adopt a looping design in 2027. CoT will be staying around and remain important, but it will become more token-efficient.

A while back, I shared a chart showing the US ↔︎ China exchange in open-weight LLM architectures.

By popular request, here’s the US/China ↔︎ Europe version of my chart showing how open-weight LLMs build on each other.

Take [Mistral 7B](https://arxiv.org/abs/2310.06825), for example. It uses [grouped-query attention (GQA)](https://arxiv.org/abs/2305.13245) from Google in the US and [rotary position embeddings (RoPE)](https://arxiv.org/abs/2104.09864) from the RoFormer team in China.

Now, what about the other direction? I had a much harder time coming up with examples here. In fact, I could only think of 2 for this chart.

The first one is RMSNorm. [Biao Zhang and Rico Sennrich](https://arxiv.org/abs/1910.07467) from the Universities of Edinburgh and Zurich proposed it in 2019. Four years later, Meta used it in place of LayerNorm in the [original LLaMA](https://arxiv.org/abs/2302.13971).

The second one is DeltaNet. In 2021, [Schlag, Irie, and Schmidhuber](https://proceedings.mlr.press/v139/schlag21a.html) at the Swiss AI Lab IDSIA applied the delta rule to linear attention. [Yang et al.](https://arxiv.org/abs/2412.06464) later combined this update with a decay gate from Mamba-2 to get Gated DeltaNet, which [Qwen3-Next](https://huggingface.co/Qwen/Qwen3-Next-80B-A3B-Instruct) uses in 36 of its 48 layers.

I wrote more about these connections in Section 20 of my article, [How US and Chinese LLMs Build on Each Other](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on).

(I also included the US-China version of this plot further up in the November [How US and Chinese LLMs Build on Each Other](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on) article, along with a link to the full write-up.)

Now, besides RMSNorm and DeltaNet, can you think of a third example? I’d love to see the paper and add another arrow pointing to the left!

Often, when new open-weight architectures get released and I share my open-weight architecture drawing and summaries, readers ask me about the hardware requirements. So, several months ago, I put together a little tool that I update with the estimated hardware requirements.

The [LLM Memory Calculator](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/) turned out to be one of the most visited pages in my [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/), so I gave it a small facelift last weekend. Now, when you select a model, you can also see its architecture diagram alongside the memory estimates, and it’s just a tad nicer overall.

The independent numbers are in. [Kimi K3.1 Pro](https://sebastianraschka.com/llm-architecture-gallery/models/kimi-k3-1-pro/) still leads the open-weight models on the Artificial Analysis (AA) Intelligence Index, and [DeepSeek V4.1 Flash 1214](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1214/) is quite a bit cheaper per task. As of December 16, the best open-weight model was [106 days behind](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) the proprietary frontier.

How did I arrive at the 106 days? Since the benchmarks in the Intelligence Index change between versions, I used AA’s [Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index) to compare models over time.

Claude Fable 5.1 was the first publicly available proprietary LLM to match or exceed Kimi’s Progress Index score of 337. It came out on September 1, 64 days before Kimi’s weights became available on November 4. When I [plotted the gap for several open-weight models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) on December 3, it was 93 days for Kimi. Thirteen days later, Kimi still led the open-weight models, which brings us to 93 + 13 = 106 days.

So, how does DeepSeek V4.1 Flash 1214 compare to Kimi K3.1 Pro on AA’s main index? In Figure 21 below, I plotted the latest Intelligence Index scores by model release date.

I think DeepSeek’s jump from [32.4 (1017)](https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017) to [40.6 (1214)](https://artificialanalysis.ai/models/deepseek-v4-1-flash) is pretty impressive given that the architecture didn’t change. It’s still behind [Kimi K3.1 Pro at 46.6](https://artificialanalysis.ai/models/kimi-k3-1-pro).

What I found particularly interesting is that DeepSeek generated almost 3× as many output tokens per task as Kimi (208k vs. 72k) and still cost less than a quarter as much via the API ($0.86 vs. $3.68).

By the way, as you can see in [my architecture drawing](https://sebastianraschka.com/llm-architecture-gallery/?compare=deepseek-v4-1-flash-1214,kimi-k3-1-pro#architecture-diff-tool) (as shown at the bottom of the figure above), DeepSeek went back to an encoder-decoder setup (with the original V4.1 Flash release in September), whereas Kimi keeps it a bit more classy. [DeepSeek says](https://api-docs.deepseek.com/updates/) it trained V4.1 Flash on both NVIDIA GPUs and Huawei Ascend 950DT chips. Its open-source [DeepInfer](https://github.com/deepseek-ai/DeepInfer) inference engine also runs on both. So, I wonder how much the Ascend hardware influenced that architecture choice.

**Update (Dec 17)**

After I [shared the figure above](https://x.com/rasbt/status/2133220068377157641), several people pointed out that DeepSeek’s Intelligence Index score of 40.64 (rounded to 41 by AA) might be too low. What is the issue and context?

Two of the 9 benchmarks in the Intelligence Index are [Terminal-Bench 4.1](https://www.tbench.ai/?version=4.1) and [Terminal-Bench-Science](https://www.terminal-bench-science.ai/). For both, AA uses [mini-swe-agent](https://artificialanalysis.ai/methodology/intelligence-benchmarking), a minimal harness that runs shell commands generated by the LLM and feeds the output back to the LLM.

Personally, I like the idea of using the same minimal harness across benchmarks. This way, we’re testing all LLMs in the same environment. And there’s less of a concern that one team optimized its harness for a particular benchmark (and potentially overfit to it).

On the other hand, how many of us use mini-swe-agent for our day-to-day coding tasks? Probably zero. I’d guess most people use the model’s native harness. For example, you might run Kimi K3.1 Pro in Kimi Code CLI or DeepSeek V4.1 Flash 1214 in DeepSeek Harness. So, if I’m deciding between two coding agents, I’d also like to see how well each LLM does in its own harness (or at least in popular harnesses like Pi and OpenCode).

Now, what difference does the harness make? Suppose the LLM edits a file, runs the unit tests, reads the error messages, edits the file again, and so forth. In AA’s setup, the output of each of these test runs becomes part of the input to the LLM. So, if we get the same (potentially very long) Python traceback 5 times in a row, we now have 5 copies of it in the context window.

One way to reduce the number of input tokens is to replace the earlier messages with a summary of what the LLM has tried so far, as illustrated in Figure 22. This is also known as *context compaction*, which AA didn’t use in its mini-swe-agent runs.

[![Without compaction, the LLM sees 5 Python tracebacks. The harness summarizes the first 4 and keeps the last one in full, leaving room for more test runs in the same context window.](https://substackcdn.com/image/fetch/$s_!EIF-!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc02f1518-28e1-49b5-a329-1a2f535aa562_2400x1130.png "Without compaction, the LLM sees 5 Python tracebacks. The harness summarizes the first 4 and keeps the last one in full, leaving room for more test runs in the same context window.")](https://substackcdn.com/image/fetch/$s_!EIF-!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc02f1518-28e1-49b5-a329-1a2f535aa562_2400x1130.png)

***Figure 22.** The context window is the same size in both cases. Here, the harness summarizes the first 4 test runs and keeps the full traceback from the 5th run. So, the LLM can still see which line of code raised the KeyError. (The boxes aren’t drawn to scale.)*

Remember the 208k output tokens per task I mentioned above? On Terminal-Bench-Science, DeepSeek generated about 650k output tokens per task on average. The task description and the outputs of all those shell commands also take up space in the context window. In fact, [AA reported](https://x.com/ArtificialAnlys/status/2132946751778955542) that about 41% of DeepSeek’s attempts on Terminal-Bench-Science hit the 1-million-token limit and counted as failures.

AA measured a success rate of about 30% on Terminal-Bench-Science. [DeepSeek reported 46.5%](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214#introduction) using Claude Code, which [compacts the context](https://code.claude.com/docs/en/how-claude-code-works).

Could fixing the context window issue on Terminal-Bench-Science alone take DeepSeek from 41 to 52, a number that [came up in the discussion](https://x.com/rasbt/status/2133316214940213509)?

Well, even if I give DeepSeek credit for every single attempt where it ran out of context, I can’t get to 52. This would bring its Terminal-Bench-Science score up to about 71% (30% + 41%).

Now, Terminal-Bench-Science only makes up 15% of the Intelligence Index, so the extra 41 percentage points give us 0.15 × 41 = 6.15 index points. Leaving the other 8 scores as is, I get 40.64 + 6.15 ≈ 46.8, slightly ahead of Kimi (46.55).

Of course, in Figure 22, all we’ve done is make room for a 6th test run. We may very well get the same KeyError again. I’d be curious to see how many of these tasks DeepSeek actually solves if we rerun them in the same harness, once with and once without compaction.

In the meantime, there are two things we can do with the published results.

**1\. What if we swap in DeepSeek’s own benchmark results?**

For the plot below, I replaced AA’s two Terminal-Bench scores for DeepSeek with the ones DeepSeek reported using Claude Code. I kept the other 7 scores and [AA’s benchmark weights](https://artificialanalysis.ai/methodology/intelligence-benchmarking) unchanged.

- For the first open circle in Figure 23, I only swapped in DeepSeek’s Terminal-Bench-Science score (46.5% vs. AA’s 30.48%). This gives us an extra 0.15 × (46.5 − 30.48) ≈ 2.40 points.

- For the second one, I also swapped in DeepSeek’s Terminal-Bench 4.1 score. Here, the difference is about half as large (61.1% vs. 53.03%), and the weight is smaller, too (10% vs. 15%). So, I only added another 0.10 × (61.1 − 53.03) ≈ 0.81 points.

So, I get 40.64 + 2.40 + 0.81 = 43.85 (roughly 44). That cuts Kimi’s lead from 5.91 to 2.70 points. Since AA and DeepSeek used different harnesses, we can’t attribute the 3.21-point increase to compaction alone.

But what if DeepSeek also ran out of context on some of the other 7 benchmarks? I couldn’t find a breakdown of how often this happened on each of them. So, I wouldn’t interpret the 43.85 in Figure 23 as an upper bound.

For one of the 7 benchmarks, FrontierCode-AA 2.0, we can at least compare two harnesses. DeepSeek scored [28.40%](https://artificialanalysis.ai/models/deepseek-v4-1-flash) in [AA’s Stirrup harness](https://artificialanalysis.ai/methodology/intelligence-benchmarking) and [29.49%](https://artificialanalysis.ai/agents/coding-agents) in its own harness. Since FrontierCode-AA 2.0 also accounts for 15% of the index, swapping in this score as well would add another 0.15 × (29.49 − 28.40) ≈ 0.16 points.

**2\. What if we use each LLM’s native coding agent?**

Fortunately, AA also publishes a separate [Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents/comparisons/deepseek-harness-vs-kimi-code-cli). Here, AA evaluated DeepSeek V4.1 Flash 1214 in DeepSeek Harness (DSH) and Kimi K3.1 Pro in Kimi Code CLI. DSH compacts the context, and [none of the DeepSeek runs hit the 1-million-token limit](https://x.com/ArtificialAnlys/status/2133008110524805444).

So, what does Figure 21 look like if we plot the Coding Agent Index instead? As you can see in Figure 24, DeepSeek went from 36.83 in October to 48.99 in December. That puts it 0.35 points ahead of Kimi K3.1 Pro (48.64).

[![Coding Agent Index scores by model release date from September through December 2026. Claude Fable 5.2 scores 58.47 and GPT-6.3 Astra 55.29. DeepSeek V4.1 Flash rises from 36.83 to 48.99, just above Kimi K3.1 Pro at 48.64.](https://substackcdn.com/image/fetch/$s_!kSog!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2de48a1a-4fa8-4713-b464-67e565b61428_2220x1662.png "Coding Agent Index scores by model release date from September through December 2026. Claude Fable 5.2 scores 58.47 and GPT-6.3 Astra 55.29. DeepSeek V4.1 Flash rises from 36.83 to 48.99, just above Kimi K3.1 Pro at 48.64.")](https://substackcdn.com/image/fetch/$s_!kSog!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2de48a1a-4fa8-4713-b464-67e565b61428_2220x1662.png)

***Figure 24.** AA reported [Coding Agent Index v2.1 scores](https://artificialanalysis.ai/agents/coding-agents) for 15 of the 21 releases in Figure 21 using their native harnesses. I used the highest-scoring reasoning effort setting for each release. The steps show each model family’s best score up to that point.*

AA rounds both scores to 49. What I find interesting is how differently the two coding agents arrive at that score, as shown in Figure 25.

[![Both coding agents score 49. DeepSeek leads Kimi on SWE-Atlas-QnA-AA (63% vs. 57%) and FrontierCode-AA 2.0 (29% vs. 22%). Kimi leads on Terminal-Bench 4.1 (67% vs. 54%).](https://substackcdn.com/image/fetch/$s_!9U4Z!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F99f2fab5-ac22-46ff-9041-e19761a0100c_2220x1308.png "Both coding agents score 49. DeepSeek leads Kimi on SWE-Atlas-QnA-AA (63% vs. 57%) and FrontierCode-AA 2.0 (29% vs. 22%). Kimi leads on Terminal-Bench 4.1 (67% vs. 54%).")](https://substackcdn.com/image/fetch/$s_!9U4Z!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F99f2fab5-ac22-46ff-9041-e19761a0100c_2220x1308.png)

***Figure 25.** AA’s [Coding Agent Index v2.1](https://artificialanalysis.ai/methodology/coding-agents-benchmarking) weights the three benchmarks equally. Using the rounded scores, DeepSeek leads by 6 and 7 percentage points on the first two. Kimi makes up all 13 points on Terminal-Bench 4.1.*

One important detail here is that the Coding Agent Index includes Terminal-Bench 4.1, where DeepSeek scored 53% in mini-swe-agent and 54% in DSH. It leaves out Terminal-Bench-Science, the very benchmark where DeepSeek ran out of context so often.

And what about the API cost per task? On the Coding Agent Index, AA estimated $0.43 for DeepSeek vs. $2.94 for Kimi.

I thought it might be fun to add a little personal corner to these monthly roundups, where I chat a bit about what I’ve been up to and share one or two things that aren’t necessarily AI-related.

I don’t know about you, but I find working on and with AI both very stimulating and quite taxing. With all the multitasking I do these days, I often feel a bit “all over the place.”

Overall, it feels like I’m getting more done, but I’m also more exhausted and have a harder time focusing. So, to retrain my focus a bit, but also just to enjoy things more, I’ve started setting aside some time each day for single-tasking.

For instance, I like to spend at least 45 minutes reading with my morning tea, away from the computer.

I now have a pretty sweet setup for this. I send links to an AI agent (either via copy & paste or by forwarding an email), and it formats the articles nicely and uploads them to my e-ink reader. So, in the morning, all I have to do is sit down with my tea and turn on my e-reader.

![](https://substackcdn.com/image/fetch/$s_!XpU_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9bc29dbb-09c1-4c70-999e-b5daaf4738b3_5712x4284.jpeg)

*I guess it’s a bit ironic that one of the things I use an AI agent for is to help me spend less time at my computer.*

Usually, I read 1 or 2 news summaries this way (e.g., swyx’s [AI newsletter](https://latent.space/news/)), followed by a good technical article or paper I came across the previous day (or one that’s been sitting on my e-reader for a while).

Or I just grab a physical textbook from my desk. (I’m a bit late to the party, but I’m currently about halfway through Nathan Lambert’s [RLHF book](https://www.manning.com/books/reinforcement-learning-from-human-feedback).)

In the evening, I like to wind down by reading for 30 to 60 minutes before bed. Again, away from the screen. Here, I pick something non-technical and fun. Something that doesn’t make me want to put the book down and start planning a project or taking notes.

Lately, I’ve been enjoying Japanese novels in translation. I just finished *[Hotel Lucky Seven](https://www.goodreads.com/book/show/208456682-hotel-lucky-seven)* by Kotaro Isaka, the sequel to *Bullet Train*. It’s a light and fun read. (By the way, if you have any recommendations along those lines, I’d love to hear them!)

![](https://substackcdn.com/image/fetch/$s_!vvAo!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff6fcf631-7c19-465c-ad31-d0b47093564d_5712x4284.jpeg)

Interestingly, I also rediscovered video gaming this year. When I’m reading (and especially when I’m watching a movie), my mind still wanders here and there, and I catch myself thinking about work. With video games, I have to concentrate quite a bit more, and oddly enough, that’s when I feel like I’m giving my brain a rest.

I now try to squeeze in an hour or two of gaming a week, usually on the weekend. (It also works great as a little reward when I reach a project milestone.)

Right now, I’m playing *[Elden Ring](https://www.gamestop.com/video-games/nintendo-switch-2/products/elden-ring-tarnished-edition---nintendo-switch-2/20034462.html)* on the Switch 2 (which I originally got for family games). As a Zelda fan who’s played all the main games in the series except for the *Ocarina of Time* remake, I’m having a lot of fun with it, and it’s something I really look forward to.

I’m about 25 hours in so far, and at this pace, I think it’ll take me all of 2027 to finish it!

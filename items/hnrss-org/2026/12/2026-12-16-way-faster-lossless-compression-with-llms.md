---
title: Way faster lossless compression with LLMs
link: https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/
source: hnrss-org
published: 2026-12-16T01:42:12Z
updated: 2026-12-16T01:42:12Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- fzliu
content: extracted
html: 2026-12-16-way-faster-lossless-compression-with-llms.html
remote_preview:
  url: https://i0.wp.com/blog.voyageai.com/wp-content/uploads/2026/12/Bronze-Data-Flow-Installation.png?fit=1200%2C675&quality=80&ssl=1
---

LLMs are excellent at compressing text data, but doing so has been prohibitively slow/costly. To remedy this, we built `ilogs`, which co-optimizes a small LM & a compression engine for lossless text compression, using techniques like model pruning & speculative unzipping.

- 26x speedup & 1.4x better compression than the best baseline (paq8px -8) on agent logs & Wikipedia
- Works across devices (tested on Linux & Mac), with checks for guaranteed lossless compression

**Fig. 1.** Compression ratio versus compression time on the `ilogs` eval set (agent logs & Wikipedia). Times are estimates given 8 CPU cores (16 threads) for all methods + an H100 GPU for the language-model methods. Hover for details on individual points.

## 1\. Introduction

We’re about to be swamped with agent logs. The agent logs OpenAI [reported in the HuggingFace incident](https://x.com/sama/status/2103567198690349362) were ~10,000x the size of [all Wikipedia text](https://huggingface.co/datasets/wikimedia/wikipedia). Outside frontier labs, agent logs that are used to build & secure critical software are rapidly growing as well. Auditing these logs requires us first to keep them despite their growing storage costs, urgently motivating improved text compression.

People have been working on text compression [for](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x "Shannon, A Mathematical Theory of Communication (1948)") [a](https://doi.org/10.1109/JRPROC.1952.273898 "Huffman, A Method for the Construction of Minimum-Redundancy Codes (1952)") [long](https://doi.org/10.1109/TIT.1977.1055714 "Ziv and Lempel, A Universal Algorithm for Sequential Data Compression (1977)") [time](https://doi.org/10.1145/214762.214771 "Witten, Neal and Cleary, Arithmetic Coding for Data Compression (1987)"). We’ve seen significant recent progress in the perennial [large text-compression benchmark](https://mattmahoney.net/dc/text.html) & [Hutter prize](https://www.hutter1.net/prize/), which score the compressed size of 1 GB of Wikipedia plus the size of the decompressor, model included. This rewards neat designs like [tufazip v2](https://tufalabs.ai/research/tufazip/), which trains a model on this one file. However, the modern era has much larger text data & can make use of larger/better LLMs to compress in a way that generalizes.

The challenge is making these LLMs practical to run. Existing LLM-based compressors take hours to *weeks* for a single GB (on an H100). To cut this, we co-optimize the model & the engine together to improve speed with minimal performance drop. Critically, we develop better solutions for speculation/parallelization during unzipping, which naively requires decoding one token at a time. Additionally, we build a faster LM through careful pruning & healing of [Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base). The result is `ilogs`, a practical LLM-based text compression package.

## 2\. Results

Before getting into the methods, let’s go deeper into the results.

**Data.** We evaluate on a set of agent logs & Wikipedia data that we call the `ilogs` eval set: 6 long coding sessions from [PairLogs](https://huggingface.co/datasets/zanwenfu/PairLogs) (split evenly between OpenCode, Claude Code & Codex) & 8 slices of the [enwik8 Wikipedia corpus](https://mattmahoney.net/dc/textdata.html), about 1 MB each. We evenly weight each of the coding agents & Wikipedia (so Wikipedia is 1/4 of the total), & extrapolate results to 1 GB based on estimates from these smaller samples.[^1] On all datasets, we report the compression ratio (the size of the input before compression divided by the size after compression). The [evaluation data page](https://github.com/voyage-ai/ilogs/blob/main/research/compress_v1/data/benchmarks/eval_data/README.md) lists the exact files & how to rebuild them from their sources.

**Baselines.** We compare `ilogs` with classical compressors & with 17 neural compressors. Most pair a pretrained model with an arithmetic coder ([gptzip](https://github.com/jxmorris12/gptzip), [FineZip](https://arxiv.org/abs/2409.17141), [Nacrith](https://arxiv.org/abs/2602.19626), [ts\_zip](https://bellard.org/ts_zip/), [LLMZip](https://arxiv.org/abs/2306.04050), [llama-zip](https://github.com/AlexBuz/llama-zip), [AlphaZip](https://arxiv.org/abs/2409.15046), [Hybrid-LLM](https://arxiv.org/abs/2603.25526) & [LMIC](https://arxiv.org/abs/2309.10668)), while others train their model as they compress ([tufazip v2](https://tufalabs.ai/research/tufazip/), [NNCP](https://bellard.org/nncp/), [TRACE](https://arxiv.org/abs/2203.16114), [StateSMix](https://arxiv.org/abs/2605.02904), [lstm-compress](https://github.com/byronknoll/lstm-compress) & [cmix](https://www.byronknoll.com/cmix.html)). Two research works ([Adams et al.](https://arxiv.org/abs/2610.17586) & [Yan et al.](https://arxiv.org/abs/2611.05871)) further optimize coding speed & improve batching. Hover over a point in Fig. [2](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#fig-2) for more details on a method & how we ran it. Each baseline uses the best settings its authors give for 1 MB inputs, & every compressor restored its inputs exactly (for LMIC we checked a sample). `ilogs` achieves pareto improvements over the baselines:

Zip Unzip Mac zip Mac unzip 10 MB Wikipedia Agent logs Loghub

**Fig. 2.** Compression ratio against estimated time for every compressor; the buttons below the plot switch between views. Hover over any point for details.

Zip time for 1 GB; compression ratio on the `ilogs` eval set. Times are estimates on 8 CPU cores (16 threads), plus one H100 GPU for the language-model methods.

Unzip time for 1 GB; compression ratio on the `ilogs` eval set. Times are estimates on 8 CPU cores (16 threads), plus one H100 GPU for the language-model methods.

Zip time for 1 GB on a Mac; compression ratio on the `ilogs` eval set. Times on an Apple M5 Max laptop with 48 GB, its GPU for the language-model methods. `ilogs` writes the same archives as on the H100. tufazip, ts\_zip, NNCP & Yan et al. cannot run on a Mac.

Unzip time for 1 GB on a Mac; compression ratio on the `ilogs` eval set. Times on an Apple M5 Max laptop with 48 GB, its GPU for the language-model methods. `ilogs` writes the same archives as on the H100. tufazip, ts\_zip, NNCP & Yan et al. cannot run on a Mac.

Zip + unzip time for one 10 MB archive. `ilogs` is timed on real 10 MB archives, including one model load; the other compressors show their 1 GB time divided by 100. Times are estimates on 8 CPU cores (16 threads), plus one H100 GPU for the language-model methods.

Compression ratio & zip + unzip time for 1 GB of the Wikipedia part of the `ilogs` eval set (enwik8). Times are estimates on 8 CPU cores (16 threads), plus one H100 GPU for the language-model methods.

Compression ratio & zip + unzip time for 1 GB of the agent logs in the `ilogs` eval set: OpenCode, Claude Code & Codex sessions. Times are estimates on 8 CPU cores (16 threads), plus one H100 GPU for the language-model methods.

Compression ratio & zip + unzip time for 1 GB of [Loghub](https://arxiv.org/abs/2008.06448), system logs from 14 systems. About 10 of them are absent from our training data; HDFS, OpenSSH, Linux & Apache partly appear in an agent-trace source in training (4% to 12% of their 32-token windows). We use 384 KB from each system for the ratio & 64 MB in all for the time. gptzip, FineZip, Nacrith & tufazip v2 were not run on it, & LLMZip, llama-zip & AlphaZip only on 2 systems; ratios are pooled over the 14 systems. The log compressors are shown in brown. Times are estimates on 8 CPU cores (16 threads), plus one H100 GPU for the language-model methods.

**`ilogs` makes LM compression way faster.** Before `ilogs`, an LM beat the best classical compressor only at more than a day of compute per GB. `ilogs` beats it in minutes on one GPU. At a 10x compression ratio, `ilogs` is 138x faster than the fastest baseline that reaches it (Yan et al.). Only llama-zip achieves a better compression ratio, but it does so by using a 35B model that takes weeks per GB. Despite these speedups, `ilogs` is still much slower than classical tools like gzip, so its usefulness is limited to settings where a large compression ratio outweighs its compute cost.

**The model gains most on agent logs.** On agent logs (which we designed `ilogs` for), `ilogs` handily outperforms baselines, whereas on Wikipedia it wins on speed but less so on compression ratio. When testing on the [Loghub](https://arxiv.org/abs/2008.06448) dataset (which are numerical & fairly distinct from agent logs), we find that `ilogs` is even outperformed by bespoke solutions for compressing numerical systems logs.

**Cross-platform.** The model runs in integer arithmetic, so the zipped file is exactly the same on every operating system: an archive zipped on a GPU server unzips on a laptop, & vice versa. We checked this with the released package on an M5 Max: in all 7 test cases (both models, on code, multilingual text & 64 MB of agent logs), its archives matched the H100’s byte for byte & unzipped exactly. On an M5 Max this is about 11x slower than on the H100 but still faster than paq8px on the same laptop. Zipping on a cheap GPU (like a Mac GPU) is likely the most cost-effective solution.

## 3\. Methods

Like many other methods[^2], `ilogs` pairs an LM with [arithmetic coding](https://en.wikipedia.org/wiki/Arithmetic_coding). The LM gives each possible next token a probability, & arithmetic coding uses the probability to more efficiently store the token (intuitively, text that the model already predicts well costs very little to store). Zip knows the whole input & can score many tokens at once while unzip is slower because it must compute the same probabilities autoregressively as it decodes tokens. `ilogs` consists of a variety of optimizations falling into three groups: an optimized LM (Sec. [3.1](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#sec-3-1)), a compression engine (Sec. [3.2](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#sec-3-2)) & kernel work (Sec. [3.3](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#sec-3-3)). Fig. [3](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#fig-ablate) ablates each of these individually, seeing significant degradations from each of them:

**Fig. 3.** Ablations: compression ratio against zip + unzip time for 1 GB on the `ilogs` eval set, for `ilogs` & for `ilogs` with 3 different ablations.

The `ilogs` lines are the same as Fig. [1](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#fig-1). Each ablation is measured against `ilogs` in the same job (8K segments; 64 MB of agent logs & 64 MB of Wikipedia, weighted 3/4 & 1/4) & drawn at `ilogs`‘ 8K point with that change applied.

Granular breakdown of individual changes

**Table A1.** The changes in `ilogs`, by group. Where a change can be taken out of the final version, the row gives the effect of taking it out at 8K segments, measured against `ilogs` in the same job on 64 MB of each dataset: the compression ratio (on the `ilogs` eval set, & on Wikipedia & agent logs alone; the change from `ilogs` in parentheses, blue higher, red lower), zip & unzip time as multiples of `ilogs`‘, & zip + unzip minutes for 1 GB. Other rows give the gain measured when the change was added.
| Group   | Taken out                                  | Compression ratio                                                         | Time        |              |       |        |       |
| ------- | ------------------------------------------ | ------------------------------------------------------------------------- | ----------- | ------------ | ----- | ------ | ----- |
|         | Nothing (ilogs)                            | 12.6x                                                                     | 8.2x        | 14.5x        |       |        | 19.2  |
| Model   | Our model (Qwen3-0.6B-Base instead)        | 13.2x (+0.6)                                                              | 9.6x (+1.4) | 14.7x (+0.2) | 5.54x | 26.65x | 349.0 |
|         | Last fine-tune, on decontaminated data     | 12.5x (-0.1)                                                              | 8.2x        | 14.4x (-0.1) | 0.99x | 0.99x  | 19.0  |
|         | Pruning 28 to 13 layers, with distillation | Not separable; when added: unzip about 2x faster                          |             |              |       |        |       |
|         | Sliding windows (53 to 1,024 tokens)       | Not separable; keeps each stream’s cache the same size at any length      |             |              |       |        |       |
|         | Split head windows                         | Not separable; when added: unzip about 12% faster at the same ratio       |             |              |       |        |       |
|         | Integer weights & activations              | Not separable; needed for bit-exact unzip on other machines               |             |              |       |        |       |
|         | Token pairs                                | Not separable; fewer model steps for the same text                        |             |              |       |        |       |
|         | Vocabulary trimmed via the archive header  | Token pairs require it; the output layer scores only the ids that occur   |             |              |       |        |       |
| Engine  | The whole compression engine               | 10.6x (-2.0)                                                              | 8.1x (-0.1) | 11.6x (-2.9) | 1.46x | 1.32x  | 26.4  |
|         | Copies of long repeats                     | 11.4x (-1.2)                                                              | 8.2x        | 12.7x (-1.8) | 1.25x | 1.16x  | 23.0  |
|         | Hoisting of repeated lines                 | 12.1x (-0.5)                                                              | 8.2x        | 13.8x (-0.7) | 1.06x | 1.07x  | 20.5  |
|         | N-gram mixture                             | 12.3x (-0.3)                                                              | 8.2x        | 14.1x (-0.4) | 0.99x | 0.99x  | 19.0  |
|         | Side streams (timestamps, IDs)             | 12.4x (-0.2)                                                              | 8.2x        | 14.2x (-0.3) | 1.14x | 1.15x  | 22.0  |
|         | CPU drafts                                 | 12.6x                                                                     | 8.2x        | 14.5x        | 0.99x | 0.99x  | 19.0  |
|         | Speculative unzip                          | 12.6x                                                                     | 8.2x        | 14.5x        | 1.00x | 1.09x  | 20.2  |
|         | Base64 side stream                         | Fires on none of these sets; about 1% higher ratio on base64-heavy files  |             |              |       |        |       |
|         | LZMA fallback                              | Fires on none of these sets; codes a frame with LZMA when that is smaller |             |              |       |        |       |
| Kernels | Our kernels (vLLM instead)                 | n/a                                                                       | n/a         | n/a          | 1.07x | 1.94x  | 30.6  |
|         | Pipelined zip                              | 12.6x                                                                     | 8.2x        | 14.5x        | 1.00x | 0.99x  | 19.1  |
|         | Coder on the GPU                           | Not separable; when added: unzip about 20% faster                         |             |              |       |        |       |

Table A1 notes

Times use the same 1 GB estimate as `ilogs`‘ own points (each side’s GPU speed from a 4K run that keeps every slot busy) where both sides have one; the whole engine, the last fine-tune & our kernels use the 8K runs’ times. Without drafts the engine decodes only with copies & the n-gram mixture off, so speculative unzip is measured with both off on each side, at 4K. Time changes of a few percent are within run-to-run noise.

### 3.1. An optimized LM

LM inference takes almost all of the time in zip/unzip, so it’s critical that the LM is fast. We found that [Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) was the best existing model for the task, & then further optimized it by cutting it from 28 to 13 layers & fine-tuning it on agent logs, system logs & general text. We release two models on Huggingface accompanying the package: [ilogs-lm](https://huggingface.co/imodels/ilogs-lm), the 13-layer default, & [ilogs-lm-long](https://huggingface.co/imodels/ilogs-lm-long), a 20-layer model with longer windows that trades speed for ratio (the upper part of each `ilogs` line). They were both fine-tuned on 5.9 billion tokens of public text from 65 sources emphasizing agent logs (none of it overlapping our eval set); see the model cards at those links for details. They also include four speed optimizations: (i) most layers only attend to the last 53 tokens, (ii) a dictionary of 4,096 common token pairs lets one model step code two tokens, (iii) weights, activations & the cache are integers, & (iv) each archive’s header lists the token ids its text uses, so the model prunes the vocab before running at test-time.

### 3.2. Compression engine: copies, drafts & segments

Even a fast LM pays for every token it codes, so the compression engine minimizes the number of LM forward passes needed, while parallelizing compute. Before the model sees the input, `ilogs` moves text that a simpler method codes more cheaply out of its way: (i) JSON lines are compacted & long repeated JSON values move after the structure, (ii) each long exact repeat (at least 48 tokens, or 128 when close by) becomes a reference to earlier text anywhere in the archive, (iii) timestamps, hex strings, UUIDs, line numbers, number columns & base64 go to side streams coded with [LZMA](https://en.wikipedia.org/wiki/LZMA), & (iv) a quick probe decides whether to mix the model’s probabilities with an n-gram model, & any frame that LZMA codes smaller is stored that way.

Unzip is slower than zip, since it recovers one token at a time. Agent logs repeat commands & their output, so when a command repeats, the decoder drafts the tokens that followed it last time (up to 8) & the GPU checks the whole draft in one pass (like [speculative decoding](https://en.wikipedia.org/wiki/Speculative_decoding)).

To fill the GPU, we split each input into segments of up to 16K tokens & decode thousands of segments at once. Longer segments give the model more context but leave fewer streams to batch: the points along each `ilogs` line in Fig. [2](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#fig-2) are segment lengths. The package defaults to 16K tokens for inputs over 4 MB & shorter segments for smaller ones.

### 3.3. Kernel work

To improve speed while ensuring lossless unzipping, we built our own inference engine using [Triton](https://openai.com/index/triton/) (& found it improved significantly over vLLM). This allows us to do arithmetic coding work on the GPU rather than passing GPU probabilities to a CPU coder. We also: (i) run each unzip step as one CUDA graph, with fused kernels for attention, normalization & cache writes, (ii) keep the drafter & the probability tables on GPU too, while the CPU cores tokenize, parse fields & build draft tables, (iii) pipeline zip’s chunks so the GPU does not wait, & (iv) use fixed tile shapes & integer arithmetic for every operation to ensure lossless zipping/unzipping. Note that all the code here works on CPU as well as GPU, but much more slowly.

More details on related methods

**Language modeling as compression.** [Shannon (1948)](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x) showed that a source’s entropy bounds how short a lossless code can be, & [later estimated](https://doi.org/10.1002/j.1538-7305.1951.tb01366.x) the entropy of English from people guessing the next letter. [Arithmetic coding](https://doi.org/10.1145/214762.214771) turns any model’s next-symbol probabilities into a code close to that bound, so the model & the coder can be designed apart. [Delétang et al. (2023)](https://arxiv.org/abs/2309.10668) showed that large language models used this way are general compressors, & [Huang et al. (2024)](https://arxiv.org/abs/2404.09937) found that how well an LLM compresses text tracks its benchmark scores almost linearly.

**Classical compressors.** [PPM](https://doi.org/10.1109/TCOM.1984.1096090) predicts each symbol from the longest matching context, & [PAQ](https://mattmahoney.net/dc/) mixes the predictions of many such models with a small neural network; [paq8px](https://github.com/hxim/paq8px), our strongest classical baseline, descends from it. The LZ family, [xz](https://tukaani.org/xz/), [zstd](https://www.rfc-editor.org/rfc/rfc8878) & [brotli](https://www.rfc-editor.org/rfc/rfc7932), replaces repeats with references to earlier text & runs at hundreds of MB per second, which is why it remains the default for logs.

**LLM & neural compressors.** [DeepZip](https://arxiv.org/abs/1811.08162) paired an RNN with arithmetic coding & [TRACE](https://arxiv.org/abs/2203.16114) a single transformer layer. [cmix](https://www.byronknoll.com/cmix.html) & [NNCP](https://bellard.org/nncp/) mix or train models as they read & reach some of the best enwik9 results, at days per GB; [StateSMix (Tacconelli, 2026)](https://arxiv.org/abs/2605.02904) & lstm-compress also train as they read, on the CPU. [ts\_zip](https://bellard.org/ts_zip/) runs a small RWKV model on a GPU &, like `ilogs`, keeps its arithmetic exact so that a file decodes on another machine. [LLMZip](https://arxiv.org/abs/2306.04050), [FineZip](https://arxiv.org/abs/2409.17141), [AlphaZip](https://arxiv.org/abs/2409.15046), [LMCompress](https://arxiv.org/abs/2407.07723), [Hybrid-LLM (Armstrong et al., 2026)](https://arxiv.org/abs/2603.25526) & [llama-zip](https://github.com/AlexBuz/llama-zip) apply pretrained LLMs, with fine-tuning in FineZip & LMCompress, & reach high ratios; FineZip codes token ranks with bzip2, which compresses much worse than arithmetic coding. [Nacrith (Tacconelli, 2026)](https://arxiv.org/abs/2602.19626) mixes SmolLM2-135M with online n-gram predictors, & LMIC is the small byte model of Delétang et al. Speed is what holds these methods back: FineZip reports 9.5 days to compress 10 MB with LLMZip. Two 2026 studies target speed directly: [Adams et al.](https://arxiv.org/abs/2610.17586) compare inference engines, & [Yan et al.](https://arxiv.org/abs/2611.05871) batch & parallelize the coder. `ilogs` adds a smaller model, copies & drafts on top of batching, which brings both zip & unzip to minutes per GB. [Adler & Tang](https://arxiv.org/abs/2601.10678) & [Hu & Tang](https://arxiv.org/abs/2601.17684) change the coder so it tolerates small differences between the probabilities seen at zip & at unzip; we remove the differences instead, with integer kernels that give the same result on every machine. [Mao et al. (2025)](https://arxiv.org/abs/2505.06297) find that text written by LLMs compresses especially well with an LLM, in line with what we see on agent logs. Among our baselines, [gptzip](https://github.com/jxmorris12/gptzip) is a minimal LLM coding loop, & [tufazip](https://github.com/Tufalabs/tufazip) a transformer trained online & tuned to enwik9. [Heurtel-Depeiges et al. (2024)](https://arxiv.org/abs/2410.05078) carry the idea to images & audio.

**Log compression.** [Loghub](https://arxiv.org/abs/2008.06448) collects the system logs used across log research. [Logzip](https://arxiv.org/abs/1910.00409), [LogReducer](https://www.usenix.org/conference/fast21/presentation/wei), [LogShrink](https://arxiv.org/abs/2309.09479), [Denum](https://arxiv.org/abs/2408.05760) & [LogLite](https://arxiv.org/abs/2507.10337) split log lines into templates & variables, store timestamps & numbers apart (for example as deltas), & pass the pieces to classical coders. Our side streams for timestamps, hex values & IDs follow the same idea, but find the structure automatically rather than with rules for each log format, & the remaining text goes to a learned model. We ran all five with their published code & their papers’ best settings, fixing bugs in LogReducer’s & LogShrink’s own code that lost bytes (Fig. [2](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/#fig-2), Loghub view). LogReducer, LogShrink & LogLite restore every file exactly, Denum does not, & Logzip has no decompressor. On agent sessions, which are not built from fixed templates, they all fall below xz. We found no LLM-based compressor built for logs.

**Inference techniques we build on.** [Speculative decoding](https://arxiv.org/abs/2211.17192) lets a cheap draft propose tokens that the model checks in one step ([Chen et al., 2023](https://arxiv.org/abs/2302.01318)); unzip uses it with drafts that cost almost nothing to make. Sliding-window attention ([Longformer](https://arxiv.org/abs/2004.05150), [Mistral 7B](https://arxiv.org/abs/2310.06825)) keeps each segment’s cache the same size at any length. [Integer-only inference](https://arxiv.org/abs/1712.05877) & the finding that floating-point results depend on batch size ([He, 2025](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)) led to our integer kernels. Our first version ran on [vLLM](https://arxiv.org/abs/2309.06180), & we shrank Qwen3 by pruning & distillation, as in [Sheared LLaMA](https://arxiv.org/abs/2310.06694) & [Minitron](https://arxiv.org/abs/2407.14679).

## 4\. Conclusion

`ilogs` has pushed LM-based compression to a way faster & more practical regime. We release it as a Python & command-line package that checks every archive with a checksum, records versions in the header so old archives keep unzipping after updates, & runs on GPU or CPU. Check out the code on [GitHub](https://github.com/voyage-ai/ilogs)!

While effective, `ilogs` has clear limits. First, it is slower than classical compressors, especially without a GPU. This makes it suitable for data that is written once but not read often (e.g. agent traces kept for security reference down the line). Second, our ratios leave out the 400 MB model itself: the integer weights & the token-pair table. They are a fixed cost, so they matter less the more data they serve. Third, `ilogs` is built for text only: we trained the model on logs/prose, so images, audio, or numerical logs are better left to other tools. `ilogs` could be extended to these & other domains (e.g. biological images) by simply training a better model for those domains. Finally, `ilogs` could be adapted to modern trends in LLMs, like storing more compressed intermediate info from looped models to improve monitorability. This is the start a bigger open-source agent monitorability project to hopefully help mitigate AI security/safety issues. More to come…

## Citation

Please cite `ilogs` if you use it in an academic work 🙂

```bibtex
@software{
	voyage2026ilogs,
	title        = {ilogs: A package for interpreting enormous AI logs},
	year         = {2026},
	author       = {{Voyage AI team}},
	organization = {Voyage AI},
	url          = {https://github.com/voyage-ai/ilogs},
}
```

[^1]: **How we estimate times for 1 GB.** We time each method on the benchmark files & add one model load. For `ilogs` we also run 64 MB of the same kind of text (the first 64 MB of enwik9, or PairLogs sessions up to 64 MB) & build the cost of one 109-byte archive from its parts: costs paid once per archive (loading the model, capturing the GPU graphs, the last partly empty unzip batch) once; CPU work at the 64 MB run’s rate per byte; & GPU time as the GB’s token count over the GPU’s speed with every decoding slot busy (for 8K segments, whose 64 MB run cannot fill the GPU, at the 4K run’s rate). To check these estimates we also zipped & unzipped the full 1 GB of Wikipedia (enwik9) with each model. The main model took 9.3 min to zip & 15.4 min to unzip at 16K segments, against 9.1 & 17.2 min estimated; the long-window model took 36.6 min & 3.36 h at 32K, against 34.8 min & 3.27 h. So every estimate is scaled by these measured ratios: zip by 1.03 & unzip by 0.90 for the main model (8K & 16K agree within 1%), 1.05 & 1.03 for the long-window model. For `ilogs`, the 10 MB view times real 10 MB archives (the first 10 MB of each set, with one model load) & takes their ratio from the benchmark files. The slowest baselines (LLMZip, llama-zip & AlphaZip) ran on one or two files of each set, or on their first 256 KB or 64 KB, & LMIC’s unzip time is estimated from a sample.

[^2]: `ilogs` used the code from [gptzip](https://github.com/jxmorris12/gptzip) as a starting point.

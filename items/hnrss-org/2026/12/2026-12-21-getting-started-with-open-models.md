---
title: Getting Started with Open Models
link: https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0
source: hnrss-org
published: 2026-12-21T14:59:51Z
updated: 2026-12-21T14:59:51Z
first_seen: 2026-12-24T22:44:51.721847881Z
authors:
- abalashov
summary: 'Author here. This is a tidied-up GiST of a comment thread on another article: https://news.ycombinator.com/item?id=50990354 I apologise for the appearance of self-promotion. I chose a GiST rather than to link back to a company or personal blog to avoid the appearance of advancing one''s "brand". I''m just trying to get the word out for folks who have heard of open models but haven''t taken the leap, and, with the Anthropic news of late, it seemed a good a time as any for this write-up. Suggestions for improvements or clarifications welcome and encouraged. Comments URL: https://news.ycombinator.com/item?id=50991550 Points: 430 # Comments: 54'
content: extracted
html: 2026-12-21-getting-started-with-open-models.html
remote_preview:
  url: https://github.githubassets.com/assets/gist-og-image-54fd7dc0713e.png
  alt: 'Getting started with open models. GitHub Gist: instantly share code, notes, and snippets.'
---

## Introduction

This is an opinionated, quick-and-dirty primer on how to dive straight into open-weight LLM / neural models, both the local and the third-party hosted kind. It is certainly not the only way to make this journey. The goal is to give you some footsteps to follow, so you can speed-run it and get your feet wet and your hands dirty the fastest -- less reading, more doing. Then, you can go in your own direction.

## Harnesses and models

To review briefly, an **agent harness** is a program that:

- Runs an agentic loop
- Exposes tool calls / functions to the LLM, so that it can "actuate" things in the real world
- Manages context (in a word, prompt stuffing), dynamic injection of relevant scaffolding (e.g. via "skills", for example), and compaction of the context

Remember that Claude Code, Codex, Grok Build (formerly Cursor), etc are nothing more than a coding harness, and Opus, Fable and Sol nothing more than a model, and sitting in between the harness and the model is an **inference API server**, the part where all the surveillance, logging, guardrails and prompt theft happens.

These are interchangeable components that can be swapped out, and have high-quality, full-featured open-source alternatives.

Most alternative harnesses provide a terminal-based user interfaces, with `/slash` commands, similar to Claude Code. Some, such as OpenCode, now also provide a web interface or a desktop application. The "AI agent chat" panels embedded into IDEs are **also** agent harnesses in their own right.

A user interface and associated conveniences and affordances are a common feature, but not a strictly necessary one. There are agent harnesses, such as [Goose](https://goose-docs.ai), that run "headless" and serve as a middleware/backend for various agentic services.

And with that, your key decision points to get started are:

- A harness (see below)
- A model

## Open models: local vs. big/frontier

"Open-weight" just means "available for download by anyone". It doesn't necessarily mean you can run it on your own hardware. A reasonable estimate of a commercial-grade 8xB300 rig required to serve a frontier-class model Kimi reasonably runs from the high-six figures into the millions of dollars at this point, depending exactly on the what, where and how much. This broadly applies to all the frontier-level open models, though specifics vary, and specifics are important: this is a world where details matter a lot.

There are some in-between options for the exquisitely affluent, and they're getting more numerous, with techniques like RAM offloading, engram lookup tables, etc. I've been surprised by the hardware into which people have been able to cram GLM 5.3 Flash and DeepSeek V4.1 Flash. That said, these are still solidly five-figure setups, and they often require some compromises that make them less than commercially viable for serving the model beyond individual scale.

There **are** really great, totally useful, and constantly improving models you can run on relatively high-end, but still **normal-person consumer hardware**! They are, by necessity, magnitudinally smaller.

To try the first kind of model, the kind you have to run on other people's hardware, you'll want to start with OpenRouter: one API, one top-up credit balance, hundreds of models. To try the second kind of model, the locally runnable one, you'll need a local inference runtime, such as LM Studio. All of this is discussed below.

## Where models live

Open models that you can download come from [HuggingFace](https://huggingface.co) in the same sense that open-source software comes from GitHub. Now that NVIDIA has bought HuggingFace, one can never be too sure how open, democratic and accommodating HuggingFace will remain to all kinds of models and community fine-tunes, but historically, they have been.

Still, HuggingFace is the port of call for anything you're going to run locally and which isn't being hosted for you by an inference provider (e.g. behind OpenRouter). So, you might as well making a HuggingFace account, too, and get a little familiar with its `hf` CLI utility, although many front-ends (e.g. LMStudio) wrap this for you.

## OpenRouter account

- Make an [OpenRouter](https://openrouter.ai) account.
- Set for US-based inference providers only. Or don't, I guess. I do.
  - You may also wish to set the flag for "ZDR" (Zero Data Retention)-only inference providers, though with cautionary flags about how this is not to be absolutely or complacently trusted for highly sensitive data.
- Put $10-$20 on it. You won't need more than that to experiment.

## Harness choice

- Start with [OpenCode](https://opencode.ai). Not necessarily because it's the best harness for you, but if you're coming off Claude Code's TUI, you should start with it.
- Also check out:
  - [Pi](https://pi.dev)
  - [Maki](https://maki.sh)
  - at least half a dozen other TUI harnesses, including [some of these](https://herdr.dev/tui/docs/agents/)
  - or your favourite IDE's coding agent (I switched from VS Code to [Zed](https://zed.dev) myself a while back).

All of these have configuration menus that support OpenRouter out of the box, and you can just feed them your OpenRouter key.

## General-purpose chat window / agent

For general-purpose desktop agent use, consider [Goose](https://goose-docs.ai) as a general agent harness.

It has a pretty decent desktop app that has become my "general LLM question" or "drive my browser" go-to. Goose has lots of other applications\[1\], too. Again, feed it your OpenRouter key and you're up and running.

You might reasonably wonder why you can't just use the AI chat pane of an IDE, OpenCode, or some other harness for this. You could! But, my experience is that these harnesses tend to be hard system-prompted toward writing code and using tools, not "what was the critical reception for Season 2 of Star Trek: DS9?" and "pull up my Christmas list from my Google Drive". I'm recommending Goose as a front-end for *that*. There is no shortage of others, but the fact that Goose is a fleshed-out agent is super helpful.

## SoTA test-drive

(This is the part of the guide that will age the worst. I'm writing in December 2026. I'm sure this will seem funny in a few months or a year. The version numbers are already bumping as I write this: Kimi K3.2 Flash has dropped, GLM 5.4 weights have been released...)

If you want to see something close to the state of the art, set model to `moonshotai/kimi-k3`, the Opus of this world.

`moonshotai/kimi-k3.1-pro` is the ultra-expensive Fable, and by all means try it, but be prepared to part with a few bucks. For 99% of your purposes, Kimi K3 is good enough.

There are people who will fight me on whether GLM 5.3 or DeepSeek V4 Pro are fungible substitutes for both. They probably are. I'm a Kimi fan and subjectively feel I get the best SWE results from it, but have used both, and encourage you to try them all!

In fact, just about all models in this class are pretty great. I personally, in an N=1 anecdata way, think Kimi has a slight frontier edge, but this is a fast-moving landscape. Other great models to try:

- Inkling (Thinking Machines)
- MiMo V2.6 Pro (Xiaomi)
- MiniMax M3

MiMo in particular has really been on my radar lately, and its input costs are also very palatable.

## Daily drivers: where economics matter

For normal everyday stuff, try "Flash" models:

- `deepseek/deepseek-v4.1-flash`
- or `z.ai/glm-5.3-flash`

"Flash" is a word that can have a range of meanings, but the relatively settled understanding is that it is a smaller, cut-down, premium-economy version of a frontier-class model. They're about 90% as good (unscientific made-up number) as the 800 lb gorilla models. Save the Kimi for when you really need the intelligence, like you do with Opus and Fable. These particular `-flash` models heavily reward cache hits, and you'll be shocked by how little you'll pay, especially if you have big tool surfaces or a lot of scaffolding. So, they're good candidates for just "general usage", where you don't need to pay through the nose for the very best, although you shouldn't take this to mean a huge haircut on model intelligence. I think you'll be pleasantly surprised.

If you look at the list of US-based inference providers that serve them\[2\], you'll see how popular they are, just for this very reason and because they're cheaper in general.

## API pricing vs. flat subscriptions

The argument has been made that API pricing is expensive compared to subsidised subscriptions. This is certainly true, especially if you're comparing it to a $20/mo Claude subscription.

The reality is, it all depends on the choice of model, the application, and the harness. The range of cost outcomes is considerable depending on your choices here. For example, some of the `-flash` models, as noted elsewhere, reward cached inputs lavishly, which certainly accounts for their popularity. The token efficiency of harnesses for various tasks varies considerably, and the only people who don't have to think about this are benefiting from some combination of the following three things:

- Not spending their own money
- Locked into a vendor-coupled harness, e.g. Claude Code, anyway
- Leveraging flat-rate subscriptions

Paying API pricing will make you a smarter and more efficient (in energetic and economic terms) "tokenomist". This is a world where "the right model for the job" matters immensely, details are important, and harness choice is a key consideration. However, once you acquire this skill set (it just takes a little experience), you'll be ahead of the pack and have a valuable skill to offer future employers who are being suffocated by brute-force, meathead-style token profligacy and locked into Claude or Copilot or whatever. Learn to use LLMs smarter via API pricing now, and you'll be much better prepared for the inevitable future where these flat-rate subscriptions go away, or are massively ratcheted up in price.

If you are cholerically allergic to API pricing, Z.ai, Moonshot, etc. all have subscriptions. I don't use them, because that requires either using their harness, or sending the data to China, or both--in other words, vendor lock-in. However, if you are low-income or from a developing economy, and budget is your primary limiter, I'd look into these options.

## Benchmarks

I don't put much stock in model benchmarks, except perhaps in very large, round-number, 50,000 ft view terms. In my opinion, you shouldn't either.

Nevertheless, according to most benchmarks, the frontier-quality Chinese models come in a bit behind tip-of-the-spear American frontier models. And my question to you is: what are you doing that's going to suffer from a model that's like, 3% worse?

Unless you have an extremely compelling answer to that question, calm down and stop reading benchmarks. Judge by results. Compare the model outputs you get to Anthropic or OpenAI. Decide for yourself.

## Local models

Don't expect either any of the models described in this section to be as capable as those frontier-quality models, and they won't be, especially at so-called "long-horizon" tasks. However, you'd be surprised how far you can get\[3\], and how much better they've got. Nevertheless, it's important to be sober about the fact that they're nowhere near as good as the big models; if they were, the necessity of paying for third-party inference would evaporate. But, no matter what some evangelists of local AI say (I am one!), they're only useful for tasks below a certain threshold of complexity and information, and the important skill here is to do enough experimentation to develop an intuition for the class of task they work well for. This isn't as fraught as it seems. It'll be pretty clear where the boundary is after you try a few things.

Harness choice matters considerably here. though, as many commenters have pointed out, not as much as it used to, as big models have just gotten smarter. But it still matters a lot for locally sized models. I'd rather have a good harness with a mediocre model than a bad harness with a great model.

However, the most salient point to consider overall is that you do not, and will never need anything close to frontier intelligence for a lot of your daily tasks. If I have needs like:

- "give me a SQL CTE that joins these 14 tables"
- "what's the `tc` command to create a queue that drops 10% of frames?"
- "squash these Git commits into an elegant over-arching summary"

That's all local model territory and has been for a long time. If you have a machine of a class that most serious developers reading this are fairly likely to have, you don't need to pay anyone for these kinds of queries at all.

### For Mac

[LMStudio](https://lmstudio.ai) is the leading turn-key GUI + inference engine for running local models. Be mindful that its inference backend defaults may not be the absolute highest performing for your model and your use-case, but it'll work great for the 90th percentile, and save that kind of tweaking for a later point in your local model journey (see the inference servers section below).

Vitally, LMStudio has an **OpenAI-compatible model server**. This lets you serve local models out to harnesses such as OpenCode, although you don't have to do that, and can just use LMStudio's built-in chat window.

If you've got a 64-128 GB unified memory M-series Mac, try [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) for pedestrian tasks.

However, for Mac specifically, you'll want the [MLX build](https://huggingface.co/lmstudio-community/Qwen4-35B-A3B-MLX-4bit) for the M-series architecture.

MLX, GGUF, and various quantisation and architecture-specific encoding lingo is stuff you'll want to catch up on, but it's not as cryptic as it seems.

Also try out the American [Inkling 2 Mini MoE](https://huggingface.co/thinkingmachines/Inkling-2-Mini).

If you have less unified memory than that, don't despair, just look for decent quantisations. LM Studio's "model search" here will be helpful.

### For real GPUs

If you have a consumer-class (is anything anymore?) RTX card, try serve yourself `Qwen3.8-27B` via VLLM, or just have LMStudio do it for you.

Unless you're the child of a billionaire, you won't have enough VRAM for the full fat model, and will need a [quantisation](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8). That's okay. The quants are good.

If you have a non-NVIDIA but serious GPU, it's out of my pay grade, but trust that there are inference engines and model architectures for everything.

### Keep up to date

In this world, newer is better, so `Qwen4-35B-A3B` MoE is certainly > full-fat `Qwen3.6-27B`, at the very least, if not 3.8.

### Local inference servers

I recommended LMStudio above for ease of use and approachability for newbies, since it provides a pretty easy UI with a **llama.cpp** (GGUF, across CUDA/Vulkan/Metal variants) and **MLX** backend, the latter for the Apple M-series. **As a newbie, stick with this until you have some reason to branch out**.

... but if it should come to that, there are a bunch of different inference front-ends *and* back-ends to explore. The most common is probably still [llama.cpp](https://github.com/ggml-org/llama.cpp), and its companion desktop/CLI app, [Llama](https://llama.app). This uses a very widespread model format called GGUF.

However, [VLLM](https://vllm.ai), and its Mac flavour, [vllm-mlx](https://github.com/waybarrios/vllm-mlx) has been rising fast. (To dispel some confusion: `vllm-mlx` is the batteries-included server, `vllm-metal` is the VLLM engine for Apple Silicon.)

[TensorFold](https://huggingface.co/TensorFold) is a backend seriously worth considering for speed over VLLM, I'm told. For the whole package, [Unsloth](https://unsloth.ai) is much loved. All of these offer OpenAI-compatible API endpoints, and they will work with all harnesses and tooling.

Of course, once you get outside LLMs, the landscape changes. For example, models like [Winnow-12B](https://huggingface.co/EldanRing/Winnow-12B), have [their own](https://github.com/EldanRing/winnow-inference) inference servers. In other cases, whole genres of models have their own, totally different inference ecosystem, such as [ComfyUI](https://comfy.org/download/) for image generation.

## Tool use, MCP and integrations

All of the foregoing agent harnesses do MCP, tool use, `AGENTS.md` and skills, so the idea that you're going to lose integrations or scaffolding is misplaced at best.

All harnesses have slightly different conventions of their own for how to organise this kind of Markdown scaffolding matter, though there's reasonably universal esteem for `AGENTS.md` by now. These conventions are all similar in concept, and if you understand something like "Claude skills" and terms like "frontmatter", there is absolutely nothing in this universe that will surprise you.

## Vision

A great many of the models discussed here are multi-modal, and also have vision transformers. You can upload your screenshots for OCR-dependent judgments, and your "what's wrong with this oil filter?" photos, to them, too.

## Rented GPUs

For those with advanced privacy, compliance, resource commitment, or inference training workload needs, get conversant with [Runpod](https://www.runpod.io), [Vast.ai](https://vast.ai/products/gpu-cloud), and the myriad other folks who offer rented GPUs.

It is **not** difficult to serve your own model from your own private GPU container. Most of them offer [pre-built images](https://www.runpod.io/articles/guides/deploy-vllm-runpod-docker) for inference backends like VLLM, as well as inference backends for other kinds of models. The first time I did it, I used Runpod's VLLM image to serve myself Qwen3.6-27B, and it took me only a few minutes of figuring out how to download the model into the right directory for the backend to pick it up. (That was arguably a silly and wastefully pedestrian use of an H100SXM, but it sure was fun.)

You will pay a substantial premium for this, but for some use-cases, that's just fine. Aside from privacy and compliance needs, a common normal-person use-case for GPU rental is batch jobs. If you can structure a workload that would only take an hour on a serious GPU, this is a great way to go about it. Most of these places, including Runpod, also accept custom container images -- in short, you can do some engineering to bootstrap your desired environment onto their cloud.

## Distributed and remote use

Those of you accustomed to distributed systems and cloud services will not be surprised to learn that you can spread out the different ingredients of this soup in all kinds of ways. For example, if you have a PC with a powerful GPU at home and want to use local models on it on the go, you have three realistic options, all of which presume tunnel-based or other remote access:

- Use screen sharing to remotely access it and do everything you want that way
- Run a standalone inference backend, such as VLLM, and consume it elsewhere.
  - As a reminder, all common LLM inference backends serve an OpenAI-compatible API server, so any agent/harness can just be set to consume it, as long as it's reachable.
  - I just run the LMStudio "model server". It's easy and there are no CLI options to remember.
- Drive your *agent harness* from elsewhere using ACP (Agent Control Protocol) or a harness-specific mechanism.
  - OpenCode even offers a [mobile](https://opencode.ai/mobile) option to control your desktop agent sessions from your phone.
  - LMStudio offers something called [LM Link](https://lmstudio.ai/link).

The first option is the most naive and cumbersome, the second option is the most flexible and preferred by incorrigibly technical types like me, and the third is probably the most turn-key, but annoyingly tied to a specific harness.

## Other kinds of models

Of course, LLMs aren't the only kind of neural model out there, and certainly not the only kind that you can run locally or use via third-party inference providers.

- For speech synthesis, take a look at models like [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M).

- For speech recognition, [Whisper](https://huggingface.co/collections/Systran/faster-whisper) dominates the leaderboard, seemingly.

- Visual classifiers include [YOLO](https://huggingface.co/collections/mindchain/yolo-real-time-object-detection-models).

- [Winnow](https://huggingface.co/EldanRing/Winnow-12B) seems to lead among general classifiers, i.e. open-weights alternatives to JEV.

- There are models like [wasitaigeneratedcom/tropa-mini-ai-text-detector](https://huggingface.co/wasitaigeneratedcom/tropa-mini-ai-text-detector) to detect AI-generated text, you bet!

- For image generation, there's [ComfyUI](https://comfy.org) and a raft of locally runnable models with a much smaller VRAM footprint than a typical LLM:

  - [Flux2 9B Klein](https://huggingface.co/black-forest-labs/FLUX.2-klein-9B)
  - [Qwen Image 2.1](https://huggingface.co/Qwen/Qwen-Image-2.1)
  - Various models from [Pruna AI](https://www.pruna.ai)
  - [MOSS Image](https://github.com/openmoss/moss-image)
  - [Krea 2 Turbo](https://huggingface.co/krea/Krea-2-Turbo)
  - [Z-Image](https://huggingface.co/collections/Tongyi-MAI/z-image)
  - [SeedVR2](https://huggingface.co/collections/ByteDance-Seed/seedvr) from ByteDance.
  - and so much more!
- For video generation, there's [WAN](https://huggingface.co/Wan-AI) and [MiniMaxH3](https://huggingface.co/MiniMaxAI/MiniMax-H3) and others.

  - For non-local/paid, ByteDance's [SeeDance](https://openrouter.ai/bytedance/seedance-2.6) (video) and [SeeDream 5.5](https://openrouter.ai/bytedance-seed/seedream-5-5) (image) deserve recognition as serious alternatives to Nano Banana, ChatGPT, Grok, etc.

These are just a few arbitrary examples, heavily tilted toward things I've screwed around with. This is nothing remotely resembling a catalog. There is an enormous world of open-weight models out there for all manner of applications, from general to highly specialised, across a variety of modalities and domains.

Once you go HuggingFace, and get a little proficient with choosing the right model size and firing stuff up locally, you won't go back.

### Special note: autocomplete coding models

Some of us actually liked Github Copilot-style autocomplete instead of full-on "agentic" coding. The technical term for this is FIM ("fill-in-the-middle"), and if you like it, too, there are models trained for FIM out there.

Sadly, the models that did this well in the heyday of autocomplete--I say ruefully, as that was only 1-2 years ago--are mostly museum pieces now: Qwen3-Coder, Qwen2.5-Coder, StarCoder2, CodeGemma, DeepSeek-Coder, etc.

The stand-out that still works is the [Zeta2](https://huggingface.co/zed-industries/zeta-2) model from Zed. This one gets a little fancier than normal FIM, and does more holistic edit prediction. In my tinkering with it, it's a little impractical for local operation, and what you really want is Zed's [hosted offering](https://zed.dev/pricing) for it. It's pretty affordable. Support those Zed guys!

## Privacy and data retention

I've included this section because many people considering fleeing for the hills of open models are thinking about surveillance, confidentiality, compliance, personal and political freedom, and, of course, proprietary data and IP theft.

Many folks are just beginning to understand the **inference API** layer as a part of this stack. There's a tremendous amount of work done in the inference API on the provider side to stuff context on the input, apply guardrails to the output, and most importantly of all: log absolutely everything you do.

It's likely not the model that automatically calls the cops on your "self-harm" prompt or decides you're engaged in research for a criminal enterprise, and it's generally not the harness, either. This is all decided at the inference API. Unless you're talking straight to VLLM or similar, hardly anywhere does one simply and straightforwardly use the model; anyone serving a model on a commercial basis is engaged in quite a bit of opaque "mediation" in their inference API.

In fact, there are likely [multiple model calls](https://en.wikipedia.org/wiki/LLM-as-a-Judge) in every LLM turn through a mainstream commercial inference provider, mostly to apply guardrails. However, more irksome surveillance intentions have also been discovered in these pathways. It's a fairly common step to take the output of a relatively unguarded LLM turn and then ask *another* LLM, "Does this contain any of the following 'problematic' elements? If so, flag for further review." In the biggest companies who have the most to fear from liability, this can be a whole sandwich\[4\] of LLMs-as-judges and classifiers.

When you use someone else's inference API, you need to be mindful of that trade-off. OpenRouter is a middleman-broker with an inference API layer of its own, and it brokers your interactions with various third-party inference API servers in turn. OpenRouter is not totally disinterested in your data, even in "ZDR" (Zero Data Retention) mode, and, given the legal pressures, I guess it's not totally surprising\[5\].

As it relates to data theft, retention and use for model training, the argument for OpenRouter is essentially that it can route requests not to decidedly self-interested leading "AI labs", but rather to relatively disinterested data center operators and inference providers who just want to sell off GPU capacity -- inference.net, Digital Ocean and their ilk. This is an evidence-free belief unsupported by the rigour of the scientific method, and more akin to a "faith-based initiative" or conjecture.

Notably, OpenRouter also gives you quite a bit of fine-grained choices about who to route your requests to, on the theory that some inference providers esteem privacy and data confidentiality more than others. However, you still have to go through OpenRouter's middleware first.

I don't mean to conflate data retention and guardrails in this discussion. It's possible to imagine a provider that has aggressive guardrails and refusals, but doesn't retain data. It's also possible to imagine the opposite, a provider that logs and retains much, but doesn't impose many restrictions. However, hopefully you can see why I think they run together and inhabit a shared space of concern, under the banner of digital freedom. Freedom without privacy isn't freedom, and privacy without freedom isn't freedom either.

If you don't trust OpenRouter, you can use some other third-party inference API that serves your desired models, on the theory that they'll be kinder to you and your data than this middleman. There's [no shortage](https://near.ai/models) of them.

However, even if you read the terms of service, and do your research, the bottom line is that you don't really know. That's an evidence-free leap of faith you and I both make. As a privacy-conscious open-source technology enthusiast, make your choices accordingly. If you're doing something truly sensitive, then it doesn't go on a public Internet wire and it doesn't touch someone else's completions API. That's the only actual exercise of freedom, and everything else is an illusion.

## Security and "rogue" models

With the rare exception of older Python "pickle" packaging for models and rare GGUF remote code execution exploits in the "chat template", models are inert collections of weights and weights only. They do not embed any code. The `.safetensors` format accommodates weights only, by design, and is rightfully the default HuggingFace format. Models packaged that way cannot in and of themselves execute code.

... but agents/harnesses can! All "rogue AI agent" security incidents that have made the news lately have occurred because someone *empowered* models to *do* bad things *through instrumentation* (to wit, an agent).

Choose your agent harnesses wisely, and check the default tool call permissiveness on any harness before you begin use. Only yesterday, I was surprised to learn that Goose's default tool-call permission settings are pretty wide open, and OpenCode is uncomfortably liberal as well (I forget the particulars, or I'd list them here).

## Afterword

You don't have to use non-Anthropic/OpenAI/xAI/Google models, and if you do, you don't have to use the (mostly Chinese) models I mentioned.

China has unquestionably been the central nexus, enabler and main energy in the open-weight and locally runnable model space. As Western commentators will be happy to point out, Chinese AI companies have their own motivations for bestowing open models upon the world, not charitable largesse for the benefit of mankind. They absolutely do. So do American AI companies. There are interests behind everything, and "cui bono?" is always the right question. The best we can hope for as regular people is a world of choices, possibilities and options.

All the same, American and European labs are starting to tinker more in the world of open and locally-sized models, too:

- The [Inkling](https://huggingface.co/thinkingmachines/Inkling) series by Thinking Machines. The "Mini" version is quite comfortable to run locally.
- Amazon released its not at all bad [Ergo](https://huggingface.co/Amazon-FMR/Ergo) model recently. Having had a chance to try it, it's pretty good!
- And then, of course, there's the older French hat in the ring, [Mistral](https://mistral.ai), with its emphasis on AI and data sovereignty.

I am optimistic there will be a lot more activity in this space, provided unaccountable billionaire and trillionaire tech oligarchs don't succeed in buying regulation to suffocate it, under the false guises of terrorism, CSAM or cyberwarfare.

Anyway, I'm not here to sell you something. I'm not a shill for Chinese models, my HN account is 18 years old, I'm based in the US, and this GiST was written 100.0% by human keystrokes--I have too much authorial pride for anything else.

Whatever you do, at least poke your head up and get a lay of the land and what else is possible. Come on! This is a great time to learn about open-weights models, (actually) open AI, running stuff on your own hardware, paying third parties to run bigger stuff on their hardware, renting GPUs, the different agent harnesses out there, and so much more.

## Acknowledgments

Thank you to my friends and colleagues--mostly in the SIP/telecom world--for reading the various drafts and iterations of this article, and to HN commentators for providing feedback and illuminating FAQs that could be addressed.

However, the biggest thanks of all goes out to my friend [Ben Brant](https://www.linkedin.com/in/ben-brant-459b4123/), based in the London area. He had the foresight to buy two RTX3090s and tinker with open models *before* it was cool, and he taught me much of what I know about self-hosted AI, model quantisations, harness trade-offs, and so much more. He truly lit the path so I could walk it, because the man is an absolute wizard.

## Notes:

\[1\] Goose runs very well headless, has great [ACP](https://agentclientprotocol.com/get-started/introduction) support, does very well with "skills", and for those reasons is a great headless harness for ChatOps-style chatbots and, well, other chatbots.

\[2\] e.g. [https://openrouter.ai/z-ai/glm-5.3-flash](https://openrouter.ai/z-ai/glm-5.3-flash)

\[3\] I recently threw a fairly non-trivial refactor at Qwen4-35B-A3B and, based on my experience with Qwen3.6-35B-A3B, had Kimi K3 check its work, expecting to find lots of problems.

It did not. There were a few superficial nitpicks about unused variables. Any model will generate endless nitpicks, but it's amazing how far the locally runnable Qwen MoE series has come along in the last year.

\[4\] Of course, an LLM-as-judge sat in the middle isn't necessarily, inherently bad. Even Goose has an "[Adversary Mode](https://goose-docs.ai/docs/guides/security/adversary-mode/)" for just this kind of review. There's nothing wrong with a sanity check. Arguably, any reasonably robust AI system requires such a step.

But this is also the layer where all the creepy surveillance stuff happens. Two things can be true at once.

\[5\] When is ZDR not ZDR? [https://openrouter.ai/blog/announcements/csam-screening/](https://openrouter.ai/blog/announcements/csam-screening/)

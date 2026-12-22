---
title: 'Ask HN: Where did you move to from Claude Code'
link: https://news.ycombinator.com/item?id=51002896
source: hnrss-org
published: 2026-12-22T07:21:28Z
updated: 2026-12-22T07:21:28Z
first_seen: 2026-12-22T11:21:29.752400763Z
authors:
- fnoef
summary: 'For the past year I’ve been paying Anthropic for a max subscription, and was very happy with the results. With the recent guardrails changes, I no longer trust the model to write secure code. Where did you move your agentic coding to? Do you pay subscription or per token? What harness do you use? Thanks! Comments URL: https://news.ycombinator.com/item?id=51002896 Points: 409 # Comments: 206'
content: extracted
html: 2026-12-22-ask-hn-where-did-you-move-to-from-claude-code.html
---

![](https://news.ycombinator.com/s.gif)

At work, I use Pi, with just a few extensions. I like the minimalism and extensibility, and I don't fill I need more. Since we pay per token with each provider, I can easily switch to any model that works best for me at the moment. I think I initially switched from Claude Code and started using mainly Opus, then I switched to use mainly Sol + Astra, and now mainly Gemini Neon + Astra.

At home, I use Gemini models with agy. I had Google AI Pro free for one year with my Google Pixel. Now the trial ended, I though about switching to OpenAI subscription, but I like Neon and Google AI Pro gives use various benefits for Google products. I would like to use Pi with Gemini, but it is supported only for Ultra plans.

In both cases, I use Orca on top of the harness as a orchestrator. I feel that nowadays the harness can be very minimal, especially with SOTA models. Both because models are getting better, and they need less tools to do their job, and also because some things can be delegated to an external orchestrator. For example, I don't feel I need an subagent extension for Pi, it can just launch new Orca terminal/workspaces when needed. For this reason, I don't mind that much using agy instead of Pi as well, even if I miss some features like the tree command.

![](https://news.ycombinator.com/s.gif)

I pivoted to 100% open weight models, built my own harness and even started a consulting company for businesses that want to implement local, private AI solutions.

Personally I switch models fairly often but lately I most often use DeepSeek V 4.1 Flash. I'm more productive now then I ever have been.

I'm convinced that open weights/ open source is the best way forward. People should own their own data and AI should work for the user not a company.

![](https://news.ycombinator.com/s.gif)

Wondering what is your hardware/ infra setup and how much it costs.

![](https://news.ycombinator.com/s.gif)

Where are you getting your deepseek tokens from? I don't trust the main China-hosted endpoint for data security for sensitive things. It is also currently my favorite model though.

![](https://news.ycombinator.com/s.gif)

I use [https://www.coralbricks.ai/](https://www.coralbricks.ai/). They have a discord and the owners are very responsive and active, and the speeds and varieties in pricing (you can trade speed for price on deepseek and others) are good. They're always asking for feedback on the models to support and how to improve things. Their dashboard for monitoring is clean. And they recently listed abliterated models. Oh and when 1214 was released, they had already updated by the time I checked the site.

I do have 2 strix halos and have used DS 4.1 Flash in local on just one machine before, but I haven't touched the setup lately since coralbricks was just faster and very cheap anyway (20 tok/s vs ~200 tok/s, and the prefill speed is a huge difference).

![](https://news.ycombinator.com/s.gif)

It looks really impressive. Do you know if they run full precision models or are they quantized?

![](https://news.ycombinator.com/s.gif)

There are a lot of providers available on Open Router, and for sure you won't use OG Chinese one as it has no ZDR and higher price

![](https://news.ycombinator.com/s.gif)

what? He said local, what tokens do you mean?

![](https://news.ycombinator.com/s.gif)

They said that they help businesses do things locally, not that they can afford such hardware for themself (or consider it worth it). The answer may well still be "local" however.

Mostly, I want recommendations for where to get my deepseek tokens from.

![](https://news.ycombinator.com/s.gif)

From their website:

```
  The future of AI is local and open source.
  On machines you own. [...] on hardware you control, in your building, under your rules.
  Your data stays yours. It stays local and private, never sent to a big tech company.
```

![](https://news.ycombinator.com/s.gif)

What you mean is local, off-premises.

![](https://news.ycombinator.com/s.gif)

\> Mostly, I want recommendations for where to get my deepseek tokens from.

I don't think you should send your "sensitive things" where you're worried about data security to any 3rd party. If that's the reason for not using DeepSeek's own API, I think you can apply the same reasoning to pretty much everyone out there.

Maybe it's because US is as foreign to me as China, but they're pretty much the same from my perspective, and then anything else is too tiny to trust, personally I only use local models for stuff I don't want to share with others.

![](https://news.ycombinator.com/s.gif)

No such thing as a trustworthy endpoint, no matter who hosts it. If you want data privacy, local/self-hosted is the only way.

![](https://news.ycombinator.com/s.gif)

Yes, there are. At least at Sference we actually have ZDR and on own infra. Not seeing the prompts is making my job to optimize much much harder...

![](https://news.ycombinator.com/s.gif)

\> we actually have ZDR

While I believe that you probably have that and mean it, I don’t see why anyone should trust an inference provider with this marketing claim. What if somebody used your inference infrastructure to violate "national interests" and you receive a strongly worded letter from a three-letter agency? How many config files need editing to switch from ZDR to not ZDR?

![](https://news.ycombinator.com/s.gif)

Why did you build your own harness instead of using something like OpenCode connected to your local model?

![](https://news.ycombinator.com/s.gif)

What are you using DS 4.41 Flash for? Coding and what's a good model for writing, for feature announcements for example. The problem still exists, I can implement a look of things with LLMs, but announcing it to my users and Google is quite hard. Claudish is filtered by Google pretty much, so it is basically worthless to let Claude describe it's own implementation to a user base. I even consider it harmful. :-)

![](https://news.ycombinator.com/s.gif)

do you want to share your setup?

![](https://news.ycombinator.com/s.gif)

oh-my-pi + DigitalOcean

![](https://news.ycombinator.com/s.gif)

Opencode + fireworks

![](https://news.ycombinator.com/s.gif)

Short version: Google Neon + Antigravity. Longer version: For work I'm mostly using Snowflake Cortex CLI. Its 'Pi-like' (a fork I think, I see Pi components). I like that I can choose the underlying model - from Neon, Opus, Kimi, Deepseek, GLM or ChatGPT. Also it is very good at Snowflake and seeing data + code is clearly important. The main issue I have is that with safeguards too much approval is needed so the only way to work is to turn them off really. Paid per token with Snowflake credits. At home I use a mix of Google Antigravity with Neon, Claude code (when my sub runs out on Neon!) and local AI (Qwen Flash Next 3.8) using Pi. For the subscriptions I have ~20USD ones since the step the next level is too high.

![](https://news.ycombinator.com/s.gif)

\> For the subscriptions I have ~20USD ones since the step the next level is too high.

This. When you exceed your $20 sub the next step isn’t the next tier up, it’s multiple $20 tiers. Since the next tier is typically 5x usage at ~5x the cost there’s not really an incentive to jump 5x when you can jump +1x at a time *and* enjoy the model variety from different providers.

It’s slightly more hassle to manage, but not really.

![](https://news.ycombinator.com/s.gif)

I got old an (feels ancient) cursor sub, codex and a claude code sub. I also got a free google AI subscription that allows for agy usage through a phone purchase. I use all through T3 code, the hopping between providers feels really good and otherwise the app feels really good, haven't had any bugs for along time unlike with claude code (cli) it feels like there were tons of bugs when I used it as daily driver.

My personal projects and work is quite vanilla; basic app dev so the guardrails and other limittaions by Anthropic don't really affect my own workflows that much.

I keep the cursor sub nowadays only for grok bot and to be fair grok models are quite good as grunt worker agents and the usage limits are quite good on the 20$ sub.

With the release of Neon , Opus 5.5, Astra 6.3 it feels quite good to have a chance to test them out with the minimal subs and not have any FOMO

![](https://news.ycombinator.com/s.gif)

I never moved to them in the first place. Giving up my skills seems like a bad strategy long term, so I put off using any "AI" beyond asking an occasional question to ChatGPT free tier web ui.

When peer pressure (and some sliver of curiosity) moved pass a certain threshold, I went with using more or less exclusively deepseek flash, it's practically free ($10/mo opencode go sub feels infinite unless I'm doing something actively stupid), fast, and capable of doing everything I threw on it so far.

Weights are public, inference providers are plentiful. Hardware to self-host it is too expensive for me personally to afford, but it is not completely out of reach if a small team needs it.

![](https://news.ycombinator.com/s.gif)

For a harness I changed to opencode/openchamber, using a local "decision-type" model (winnow served by ollaya) to do automatic model routing between various classes of model to reduce cost\[1\]. My token spend is much lower. OpenChamber supports this really well so it only took a small amount of tweaking to figure it out.

For the actual set of models I have been moving between various ones based on cost and and performance. At the moment I generally fiund openai to give better perf for a given level of cost for me but the biggest bang for buck has been massively reducing the class of model. I basically never use fable anywhere. Then everywhere I was using an "Opus/Sol" class, I have been using "Sonnet/Terra/Kimi" etc. Sometimes I drop down an effort level rather than a model class, so Sol on medium effort for example is very competitive. Then I put more effort in myself on planning, and I have set up openchamber to use a specific agent for code review (from a different provider to my main coding implementation model) and set that as policy for all changes. This has paid off with significantly reduced cost and the sense that I can switch providers in a heartbeat and I'm not beholden to a particular one.

\[1\] I do this on two separate laptops and it works well on both. They're not exceptionally beefy, but winnow is relatively small. I have a framework with a local nvidia gpu on linux and a macbook (where ollaya uses metal for acceleration).

![](https://news.ycombinator.com/s.gif)

+1 for OpenChamber/OpenCode self hosted, and connected to local LLMs (DwarfStar/deepseek v4 Vision Experimental, heavily quantized; Nemotron Bolt 74B-A9B-24GB; and now Qwen4 35B-A3B). I'm also routing traffic first through headroom for context management.

Much, much more reliable than VSCode/Claude Code backed by DwarfStar, and I found OpenChamber easier to configure than OMP.

YMMV.

![](https://news.ycombinator.com/s.gif)

For personal use opencode and I’ve tried the Qwen and Grok Max/Pro models and they are quite good. Still looking for the best bang for the buck but smart enough model but I’ve been happy with the setup for coding and automating various parts of my personal company, taxes, etc.

At work in my day job I’m still on Opus

![](https://news.ycombinator.com/s.gif)

I am just a beginner, sorry if it is a trivial thing. Insn't decision based per-ask model hopping costlier, because the constant need to feed the model the whole context to answer?

![](https://news.ycombinator.com/s.gif)

I’m honestly so satisfied with opencode/openchamber. Been a long time user of cursor but switched to openchamber a few months ago, and it’s honestly better. Also love the opencode architecture with http api and so on to build harness-adjacent tooling

![](https://news.ycombinator.com/s.gif)

This seems like a neat setup for me to try this weekend.

So is the idea you use a local provider to decide which upstream model is used? I'm not quite sure what OpenChamber does as I assumed OpenCode runs agents itself?

![](https://news.ycombinator.com/s.gif)

How did you set this up?

![](https://news.ycombinator.com/s.gif)

What are you answering? This is not a replacement. You’re just using lower tier models.

![](https://news.ycombinator.com/s.gif)

UI: Tern ([https://stencil.so/tern](https://stencil.so/tern))

Harness: omp ([https://omp.sh/](https://omp.sh/))

You can connect omp to subscriptions you pay for and even to local models. It's also way ahead of Claude Code, Codex, and especially Antigravity in terms of the unique things it offers and clever tricks it uses to squeeze the most juice out of LLMs.

![](https://news.ycombinator.com/s.gif)

Just from the perspective of someone seeing these for the first time, I am finding it quite difficult to engage with these two sites. I wish there were a way to turn off whatever is going on there.

![](https://news.ycombinator.com/s.gif)

Can you use OMP with a Gemini subscription without being banned? I know they’ve tried to clarify their T&C lately but I have still heard horror stories.

![](https://news.ycombinator.com/s.gif)

this is the best advice in the thread. I've been through them all and Tern + omp is hard to leave.

![](https://news.ycombinator.com/s.gif)

How does it compare to Skydive?

![](https://news.ycombinator.com/s.gif)

Omp is really great, I've been using it for a few months now. I also recommend cmux with it as you can have tabs on the side, and split into multiple panes very easily

![](https://news.ycombinator.com/s.gif)

Looking at omp it feels similarly bloated as opencode, which I use with both openweight models and chatgpt plus. I always wonder if it rather makes sense to retrofit features that omp usues as needed onto pi core.

![](https://news.ycombinator.com/s.gif)

DeepSeek 20%, Qwen 20%, Kimi 15%, Mistral 15%, Other open models 10%. Google 8%, OpenAI 8%, Anthropic 4% heading to zero at biomiv.com/lab

![](https://news.ycombinator.com/s.gif)

Basically that's what my use looked like but I've had oai and anthropic at 0 for months now. Zai glm 5.3 flash is one of my daily drivers too. The new DeepSeek is supposedly better then glm 5.3 flash but for my tests I don't see much of a difference.

![](https://news.ycombinator.com/s.gif)

For enterprise use, I'd consider OpenAI for several reasons.

\- For developers, the Codex CLI is great, but you're also free to use your own harness (I'm using Pi). It might sound unimportant, but it gives developers the freedom to be creative and build their own tools around it.

\- For non-developers, the ChatGPT desktop app is great. Even developers use it because it's so convenient.

\- It's enterprise friendly, which makes life easier for sysadmins.

\- When I'm away, I usually leave my laptop running so I can use the Codex app's remote feature. It's great.

In terms of capabilities, I assure you you'll be fine. Anthropic and OpenAI models have their own ways of doing things, and their differences aren't necessarily down to one being marginally smarter than the other.

I know switching from Anthropic to OpenAI might not sound appealing. But in my experience, OpenAI has been more developer and user-friendly than Anthropic since early this year, and that hasn't changed. From my point of view, both companies have been pretty consistent in their respective approaches. Maybe we'll reconsider if OpenAI goes down the same path as Anthropic.

As for Gemini, unfortunately, I think it's too early to tell, especially for a company wide rollout.

At this point, I'd argue that many of us would be looking for a replacement for the ChatGPT app rather than a better model. That's how good the app is for most people.

![](https://news.ycombinator.com/s.gif)

Antigravity CLI with Neon is my favorite, at this point. Neon is really pleasant to work with as it has nice, clear, prose. I don't have to read it three or four times to parse the pidgin LLM English as I do with Opus.

I also use Codex and Astra for some things and Kimi for security work, though I'm going to start trying to use local Mistral 5 Nano on my Strix Halo for that, as it matches Kimi on cybersecurity benchmarks.

![](https://news.ycombinator.com/s.gif)

Are you not worried about your entire Google account being banned?

![](https://news.ycombinator.com/s.gif)

I was, but they loudly and clearly changed their policies and terms of service. A ban from Gemini doesn't ban the whole Google account now. I suppose I can't force them to respect that, but when I do sensitive stuff, like security work, I do it with Kimi or DeepSeek.

![](https://news.ycombinator.com/s.gif)

Create a separate Google account for Gemini?

![](https://news.ycombinator.com/s.gif)

They're known to ban all your connected accounts if they can find that they belong to the same person. I wouldn't trust them with anything anymore, they're just for legacy needs for me like old gmail accounts and android. The risk isn't worth it. I'm not touching google ai models.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I have the complete opposite experience. Gemini models are really good at writing, also Astra 6.3 improved a lot. Sol is quite bad for my taste, Opus is the worst.

I don't know what that benchmark measures, but the description says "How much generic filler or AI-flavored padding could be removed without losing substance?". It doesn't seems to me that it measures how bad or full or jargon a response is. There are many others personality traits benchmarks in the suite that are about things I would like to have, like "Natural Sounding", "Structured", "Scannable", ... But in general I guess these benchmark are evaluated by other LLMs, and I am not sure they have the same taste as humans

![](https://news.ycombinator.com/s.gif)

I gave OpenAI a try, but I was shocked to learn that they hold all your data hostage forever after you use a Codex cloud session:

[https://github.com/openai/codex/issues/42613](https://github.com/openai/codex/issues/42613)

I immediately stopped using it after my first try. So for now I am with Claude.

Cloud code sessions are the most powerful tool for me that AI agents provide. Makes it so easy to code with no infrastructure you have to run yourself.

Does anybody know how well Mistral stacks up in this regard?

![](https://news.ycombinator.com/s.gif)

I switched to Mistral about 3 weeks ago and was happy they released Mistral 5 Flash lately. For code sessions you may choose between local and cloud instance, and may follow up on your mobile device on each session. Very easy with all github related stuff. It’s not Claude Code obviously, first impression is half the features are missing, but you can get used to it. It will improve. It’s more than I expected though. Also used Hermes a lot, but it was to fiddely lately. I could transfer all skills over to Mistral easily. I really did not enjoy Hermes 1.0 and after, I only miss having the option to have multiple windows open with Mistral.

![](https://news.ycombinator.com/s.gif)

I’m not sure to what extent Mistral’s ‘Vibe’ matches Claude Code feature-wise, but it was very familiar and usable when I tried it recently. You can also try before you buy, as they give you free access to one of their small models.

Edit: it is, however, worth noting that Vibe is the *worst* harness for performance (% tasks solved) according to HF's leaderboard: [https://huggingface.co/spaces/harness-hub/harness-leaderboar...](https://huggingface.co/spaces/harness-hub/harness-leaderboard)

![](https://news.ycombinator.com/s.gif)

This is an ongoing bug in their app. Hardly a reason to switch.

![](https://news.ycombinator.com/s.gif)

In Vibe Code Web, sandboxes are deleted when the session ends but Session history (prompts, outputs, file changes) is retained "according to your plan and the applicable Mistral data policy". So I guess if you use a local model, nothing is stored, same as if you use a ZDR plan (not the free one? I gues).

![](https://news.ycombinator.com/s.gif)

I think Mistral does the right thing and deletes everything when the user requests it.

For chat I found this on their docs:

```
    we keep your Input and Output until you delete
    your account or until you delete the conversation
    from Vibe. 

    https://legal.mistral.ai/terms/privacy-policy
```

For sandboxes I found this:

```
    Deleted when the session ends.

    https://docs.mistral.ai/vibe/code/web/sandbox-environment
```

![](https://news.ycombinator.com/s.gif)

Google Antigravity with Gemini Neon. Currently on a trial but will probably subscribe. So far, I much prefer it. It's so much nicer to interact with - language is natural and it doesn't lecture.

Not keen to put all my eggs in one basket this time. So I plan to try Pi with Radius next and possibly use two smaller subs instead of one mid tier sub as I had been with Claude.

![](https://news.ycombinator.com/s.gif)

This, if I had money I would probably go for the omp pass or what's it called.

![](https://news.ycombinator.com/s.gif)

Mistral. It's more than I need for my use-cases and I don't need to waste time trying to convince it I am not a criminal all the time.

Canceled Claude after a month, subscribed to mistral, downloaded vibe and I was good to go.

![](https://news.ycombinator.com/s.gif)

I bought a 9700 Pro today so i won't need to dump any more money into openai and anthropic. I use pi as the harness with a couple very simple plugins.

![](https://news.ycombinator.com/s.gif)

Qwen 4 is such a marvel compared to what we had before, it really doesn't require much hardware to run quick.

![](https://news.ycombinator.com/s.gif)

Mostly OpenAi models via codex CLI, antigravity for some tasks and every now and then I use Anthropic models.

Last few months I’ve adopted [https://getbb.app](https://getbb.app) and I am very satisfied the way the development practices I’ve consolidated adapts to this “agentic IDE”. I think there’s a few more like these out there, but since I am wearing my dog cone to GSD, I haven’t explored other options. BB is very malleable, which I find useful to reduce walls of text(tm) via plugins.

Edits for typos.

![](https://news.ycombinator.com/s.gif)

Deepseek 1214 became very very precise compared to its older releases.

I wasn't really lucky with the older revisions. The model created a brutal amount of bloody mess. It was basically unusable for serious standalone work (only tied to a harness for delegating work and reviewing its results).

This is all gone.

![](https://news.ycombinator.com/s.gif)

Google...

20 bucks a month is not enough for my use, so I am paying 80 or 90, cant remember. I get 5x usage and this week I still have 60% left (resets tomorrow).

I get 5TB storage and YouTube Premium (family pack).

I've been unable to exhaust my quotas so far, and the quality of work is really really good. I don't miss CC at all.

![](https://news.ycombinator.com/s.gif)

I used to use the Claude Code TUI, now I use the Codex TUI. It looks and feels exactly the same.

Just had to rename all my CLAUDE.md to AGENTS.md.

![](https://news.ycombinator.com/s.gif)

Antigravity with Neon as the orchestrator. It’s smooth like butter and fast and wicked smart. It’s the closest thing to “second brain” I have used in a harness and it actually does work while I sleep, instead of Claude that I needed to constantly babysit.

![](https://news.ycombinator.com/s.gif)

And none of the claudish jargon, which it invents on the fly. I don't consider myself a complete imbecille, but I feel the fans spinning in my brain when I am reading its dense prose and trying to understand what does he mean by 'brake', 'instance', 'pull back' or whatever nonsense it came up with this time.

![](https://news.ycombinator.com/s.gif)

I've switched about 50% of my workloads to Astra 6.3. The model communication is much preferable to the Claude models imo, but where they really got me is the voice mode. I've used it on the bike and while running to drive full codex sessions remotely on my laptop, and it feels positively futuristic and Jarvis, really really nice.

![](https://news.ycombinator.com/s.gif)

At work, GitHub copilot with Luna and occasionally bigger models such as Neon.

At home, Opencode with DeepSeek Flash.

![](https://news.ycombinator.com/s.gif)

I didn't, because I've always viewed the mere idea of developing a functional dependency on big cloud LLM providers with a measure of suspicion.

I want to not care, so I've focussed on local open weights and built out from there (though I have still barely touched cloud stuff because I don't need to, yet; should I end up building an LLM-dependent app then obviously I will).

I would really encourage anyone who can run an open weights model locally to do so. Recalibrate your brain around what is possible locally in 2026 (which is a lot, I think -- essentially all day-to-day coding and then some). Then reassess how much cloud support you even need. Perhaps you will find you must have cloud model power; I don't but maybe you do. But you can potentially build *on top* of your use of local models, which reduces your dependence on the cloud, which is IMO just good engineering practice, regardless of the subject area.

![](https://news.ycombinator.com/s.gif)

I’am moved to a ChatGPT model from Claude, but see the first borders in my project. So I research at the moment to step to open weight models in the future. My personal problem with the CorpAI are, that every time I build something I have the feeling that’s the idea spread into the corp and If they like it, it’s not a problem for them to steal it or build something around it. And the models are close. I like Artificial Intelligence but I want to understand how they “thinking”

Question to the Community: What is a good open weight model to get into the theme as a beginner?

![](https://news.ycombinator.com/s.gif)

To Claude desktop. Then back to cli.

![](https://news.ycombinator.com/s.gif)

A combination of Pi, Codex, and OpenCode most of the time. Among all these Codex seems most capable or rather useful to me. I also "have to" use agy. I use Pi and OpenCode just to keep using other tools as well. I find it hard to setup Pi to use it "as much and as little" I'd need it to be (based on work at hand) and OpenCode seems increasingly "suddenly starting to do" things that I didn't expect it to do. I am never sure what odd/new/weird OpenCode will bring with the any new release.

I have also been trying to move to Goose but so far only because it is spearheaded by Linux Foundation's Agentic AI Foundation [https://aaif.io/projects](https://aaif.io/projects). Hopefully it actually gets better. I assumed by "Claude Code" you meant the harness (from your post title).

If you meant the models (from your post text) then I never really used Claude models (except in the browswer for chat, that too sometimes). Of late it has been a mix of: a lot of OpenCode Go (mostly DS models there), models on OpenRouter (rarely; a mix of models – just to "try"; I have some balance there almost unused), and a GLM (ZAI) subscription (I don't think I will be using this one anymore – these models always have been a struggle for me). Then there's Gemini models via agy. I can't get a handle on Gemini models about how good or bad these are – more so because I feel "forced" because of the "agy" lock-in and I have not checked whether this lock-in has changed recently.

![](https://news.ycombinator.com/s.gif)

I moved to pi agent with extensions like oppi and more and use all Gemini 4 family models. I asked Claude to help me setup (migrating AGENTS.md, installing extensions, etc.) and then just started using pi since yesterday. I don’t feel like I missed anything from Claude.

![](https://news.ycombinator.com/s.gif)

Using Omnigent as a harness, its more like a meta-harness which can wrap harnesses like CC, Codex, Pi, Opencode into a central server so I can use my subs but also any other harness & model.

![](https://news.ycombinator.com/s.gif)

Multiple subscriptions: Anthropic and OpenAI for frontier work, Gemini is rapidly catching up, Deepseek Flash and GLM on Private Mode for confidential work. What's made it easy to switch is striving to be harness-agnostic, by using our own custom TUI wrapper around harnesses, so that we can switch providers and harnesses and keep our workflow intact

Here it is if you'd like to try it: [https://github.com/nodo-labs-uk/attention-queue](https://github.com/nodo-labs-uk/attention-queue)

![](https://news.ycombinator.com/s.gif)

Qwen 4 locally + Neon/Carbon (Google)

![](https://news.ycombinator.com/s.gif)

DeepSeek Harness, DeepSeek V4.1 Flash 1214 via DS API. Gets the job done. Only use DS API if you're ok with your data being used for training (otherwise find a ZDR provider; you have flexibility since it's open-weight).

I pay per token. They don't do plans, just one flat rate. It's actually kind of nice to not have to think about usage windows, and the pricing is fair.

Also local Qwen3.8 Flash Next is amazingly capable (also through DSH).

![](https://news.ycombinator.com/s.gif)

I kept Claude Code as the harness and primarily use GLM 5.3 via Fireworks as the model. It uses Nexus \[1\] as a gateway, which lets you keep niceties like Claude artifacts and auto mode (the auto classifier still uses Sonnet, however)

1\. [https://nexus.fireworks.ai/](https://nexus.fireworks.ai/)

![](https://news.ycombinator.com/s.gif)

Been a deepseek enjoyer for a long time. I use opencode go sub and wired it up with [https://paseo.sh](https://paseo.sh) for using opencode, pi, codex, etc. at once.

![](https://news.ycombinator.com/s.gif)

Moved to OpenAI, when anthropic stopped people using 3rd party harnesses that was the canary in the coal mine. I use a mixture of Pi with custom plugins or I use my own harness, [https://www.github.com/zarldev/zarlmono](https://www.github.com/zarldev/zarlmono) really helps understand the other harnesses. Claude code was brilliant when it came out but has been surpassed by Pi and Opencode because of anthropics business decisions.

![](https://news.ycombinator.com/s.gif)

I find that Gemini Neon and Carbon have been a drop in replacement, and improvement. They just smash through tasks way faster than I used to with Fable/Opus. I’ve also had a good experience with Astra but find the usage burns more quickly with Astra on equivalent plans vs Gemini/Claude.

![](https://news.ycombinator.com/s.gif)

I never liked Anthropic's leadership so I never moved away from them.

![](https://news.ycombinator.com/s.gif)

I'd argue your original choice to not use them was a form of moving away from them (and towards whatever other choice you chose). If you had said move "off of" or "from" without the "away" it'd probably work.

![](https://news.ycombinator.com/s.gif)

what were the signs ?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Wow. So much for separation of duties... Even the smallest start-ups would have some kind of review / approval gate.

![](https://news.ycombinator.com/s.gif)

The continuous harping on safety issues and yet, working as hard as possible to increase the risk that those issues would become an actual problem. It's like arguing against guns and then starting a gun manufacturer.

This skit says it better than I ever could:

[https://www.youtube.com/watch?v=-Nvne3LzBls](https://www.youtube.com/watch?v=-Nvne3LzBls)

The EA roots and the SBF connection don't help either.

I run 90% local and 10% hosted deepseek for when I need more speed.

![](https://news.ycombinator.com/s.gif)

Continuous, cynical PR campaign against open models. I hail from eastern europe, and I can spot a wannabe totalitarian control freak from a distance. All Dario needs at this point is a uniform.

![](https://news.ycombinator.com/s.gif)

I never understood this comment so I didn’t read it three times

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Most of the responses at HN for using ai seem to be developer oriented. What would you suggest though for someone who just wants to use DS/GLM/Kimi etc as a NON-developer who doesn't need coding API access and harnesses and such?

I basically just want a way to chat with these models, everything from everyday type mundane questions to more advanced research, experiment with them looking at my finances, ask it questions on supplements studies, create some spreadsheets or charts if I need, etc. I just want to access the latest open models in a low-cost and clean way. Preferably on my Windows and linux desktops and iPhone would be nice while out and about. I'd also like to experiment with linux sysadmin stuff.

For now I just use the free ChatGPT and Gemini chats but I know those are not their best models. I just don't know where to start other than just subscribing to the DS/GLM actual websites and using their chats. But that doesn't do sysadmin. Would something like OpenCode Go (cheap) or Mistral.ai be a good start?

Thanks

![](https://news.ycombinator.com/s.gif)

I've tried Hermes on and off the last couple months but can't get into it. It's very complicated to connect what you want and it's not clear which plugins come from Nous and which are vibe coded 'community' plugins. Anthropic/OpenAI/Google have really nice interfaces. I might try DeepSeek Harness next, it looks 'normal'

The upside is I can run it on a server and access it via tailnet on my phone.

![](https://news.ycombinator.com/s.gif)

Have a look at:

[https://osaurus.ai/](https://osaurus.ai/)

This is open source, can do integrations and orchestrations, write files and run tools in sandboxes and VMs, and can run a bunch of local models itself or connect to your own inference servers, but also has Osaurus Router which will access cloud models:

[https://docs.osaurus.ai/osaurus-router](https://docs.osaurus.ai/osaurus-router)

It's not to everyone's taste for sure but it might match yours.

You can do similar things with Unsloth Desktop, but it's a bit more coder-oriented.

![](https://news.ycombinator.com/s.gif)

Try using llama.cpp to serve the GGUF models from a dedicated machine on your local network using llama server. Set a port. Access it from other machines on the local network in browser - llama server has a webui built in so you can chat out of box. For 'out and about' use you will need to open the port to be accessed over the internet - be careful to do this securely!

![](https://news.ycombinator.com/s.gif)

Gemini is fine.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Yes, the free Gemini app is great for day-day but I prefer if I could to get away from the big closed models, especially privacy concerning Google. Plus the free versions are not close to their best releases.

![](https://news.ycombinator.com/s.gif)

True, but the 20 bucks models are good enough for this kind of use.

If you want you can also buy a Mac Mini (at least 32 gigs), and use LM Studio/Unsloth and speak with Qwen/Gemma.

They are not equivalent in terms of capability. Not even close.

But that option is there.

![](https://news.ycombinator.com/s.gif)

Mistral, until hardware prices go down enough for me to have local models.

So far, very surprisingly, Mistral LeChonk and 5 Flash have \_outperformed\_ Claude.

![](https://news.ycombinator.com/s.gif)

I still use Opus for all coding at work, but have been trying Neon in agy for personal projects (mostly web, audio, 3d) -- honestly, the difference seems to be marginal, and I get a free YouTube subscription as a bonus.

I run both Claude and Antigravity in Meridian \[1\], which is an agent orchestration tool that I built. It's very similar to Orca but with some interesting twists making it a complete software factory.

\[1\] [https://github.com/katspaugh/meridian](https://github.com/katspaugh/meridian)

![](https://news.ycombinator.com/s.gif)

Neon and Deepseek Flash 4.1

Both amazing. Deepseek is cheap fast and does the job well if you know what you’re doing. I am really impressed. Using it almost 70% 80% all the time.

Neon also amazing, zero fluff, good implementation and conversation.

Opencode as harness.

![](https://news.ycombinator.com/s.gif)

I moved to a fleet of agent setup, working on my own native macOS app to fully replace my existing VScode+Claude plugin exclusive setup. I think working on your harness is a good way to improve your own agentic coding workflows.

I really found that working with team of various vendors for research & reviews is a great way to improve code output quality and speed as you flag way more things earlier, it's now my default (basically host session has a team of agents it can use cross vendors).

You can test it: - [https://drakar.mgcrea.io](https://drakar.mgcrea.io)

Related if you want to monitor your deadlines cross vendors: - [https://armada.mgcrea.io](https://armada.mgcrea.io)

Happy for any feedbacks!

![](https://news.ycombinator.com/s.gif)

Any chance this works with OpenCode Go / API models?

![](https://news.ycombinator.com/s.gif)

I'm using Google Gemini Neon and Helium using agy, its basically like codex and claude code's linux cli versions. Seems like OpenAI and Google, still let me do semi sketchy stuff right now, reverse engineering, modding etc. I also tried DeepSeek's new 4.1 flash 1214 model. But it somehow always lets me down.

![](https://news.ycombinator.com/s.gif)

I've been using opencode 2 for half a year, which have been an upgrade over claude code even for using anthropic models (although I only use sonnet when I need deep understanding of a visual/diagram, otherwise I'm happy with GLM)

![](https://news.ycombinator.com/s.gif)

ollama cloud grandfathered in, still on the old style which I only ever use like 40% of my $20 allowance, even though I'm running deepseek-v4.1-flash:1214 for many hours every day on two computers.

And then every now and then qwen4-35b-a3b Q4\_K\_XL with 524k context and vision on thinking high on my RTX3060 12 GB VRAM and 32 GB RAM, when I am doing something I don't want to share with ollama cloud. It's really quite fast about 80 tok/s on my little dGPU.

And pi.dev as the harness, and use t3 code to access it from the phone if needed.

![](https://news.ycombinator.com/s.gif)

Gemini.

Neon and Helium are the only models really post trained for AI Research, even if codex doesn't block it they are holding our their best RL environments for sure.

Neon was the first model to make me as an AI Researcher feel the same feeling everyone felt for Opus 4.5

![](https://news.ycombinator.com/s.gif)

I've just discovered this privacy-friendly, green electricity AI chatbot/search hybrid based in the EU (Luxembourg)

xprivo.com

![](https://news.ycombinator.com/s.gif)

Deepseek v4.1 Flash 1214 + OpenCode. Super easy to set up, and for me it’s even cheaper. If you know a bit what you’re doing it’s enough. And it will keep getting better.

![](https://news.ycombinator.com/s.gif)

At work I use Claude opus 5.5, at home I am using the pro sub from google currently with Gemini 4 Neon. Seems pretty good so far, even for web UI work. I am redesigning my app currently from the ground up with it and it is good for that. Then I also have a Minstral and Deepseek API account for when the Gemini sub runs out or for easier, smaller stuff. I also have an OpenRouter account but that has no money in it currently, I don't really need it anymore with the other three accounts I mentioned. And I also switched over from OpenCode to Orca running a Orca server on my homelab which is pretty nice. Orca has the advantage that you can connect it to the LLM subscriptions like Gemini and Claude etc., which I think is not possible in OpenCode (only API key support for those there).

![](https://news.ycombinator.com/s.gif)

codex cli astra 6.3 persistent mode mostly with absolutely spectacular results. Mythos 5.2 was my goto for the very high performance signals processing I do and the various UX's I build on top of that and the cloud infra around it. 6.3 is around 10x or more cheaper. My Anthropic bill was two $200 a month subscriptions that I'd burn through very quickly and then I'd pay cash around $5000 a month to just keep going. Didn't have a choice because I needed the bleeding edge capability. I'm so grateful for Astra 6.3's savings and the no-refusals is just a relief. Can focus on the work. It seems the more your work relates to keeping humans safe, the more refusals you'll get from Anthropic.

![](https://news.ycombinator.com/s.gif)

I've been seriously test-driving Mistral 5 Flash. Going in without any expectation for it to be near SOTA, I was actually pretty impressed. It's quick, prose sounds quite good, sure it doesn't have the capabilities of Opus, but hey, you vote with your wallet, right? Imma keep my Mistral subscription going, and won't be renewing at ANT.

![](https://news.ycombinator.com/s.gif)

I am using crush ([https://crush.charm.land/](https://crush.charm.land/)) as the harness, and I really like it. Also, I started using GLM-5.3 as the default model

![](https://news.ycombinator.com/s.gif)

Charm dev here. What do you like about it?

I genuinely think it’s one of the best harnesses that most people just never heard or never tried yet.

![](https://news.ycombinator.com/s.gif)

I mainly use both Codex (with gpt-6.3-astra) and OpenCode (with self-hosted Mistral 5 preview).

I haven't subscribed to Claude Max since July though.

![](https://news.ycombinator.com/s.gif)

Neon Neon Neon!

Install T3 Code and wire in your Google Ultra. They really cooked with that one.

![](https://news.ycombinator.com/s.gif)

harness: OpenCode - which arguably has a better UX and way more flexible than Claude Code

Model usage: per token - and no it's not expensive if you don't use frontier, which unless you're doing some "frontier" research is just absolutely not needed. DeepSeek Flash v4.1 1214 can basically do any software development work as well, if not better \[1\], as the "frontier" but for cents on the dollar - so in the end can actually push more code/features while spending LESS on a subscription (like basically task per task is 10X to 50X cheaper!).

When "frontier" is truly needed for higher-level work where somehow DeepSeek is not enough, or for second opinions, eg. brainstorming / comparing options / sensitive reviews, can switch OpenCode to use Gemini Neon / Carbon.

\[1\]: DeepSeek tends to follow instructions more closely by default without going into undesired refactors and "improvements" I did not ask for like I can get with Claude.

![](https://news.ycombinator.com/s.gif)

I haven't yet, but I've been using \`bb\` in the last weeks with a setup that lets me bounce easily between Claude Code and Antigravity (w/ Gemini Neon) without changing the UX or the skills I have access to. It's a half-measure, but at least I have an abstraction over Claude Code. I'm counting the days until they prohibit using \`claude\` this way.

![](https://news.ycombinator.com/s.gif)

Neon, on subscription.

Even if it's not quite as capable in some areas, it's good enough for me and extra Google Drive space is nice.

It's also very pleasant to talk to, both in tech and everyday domains.

![](https://news.ycombinator.com/s.gif)

I do pretty experimental stuff and am running Neon as main facsimile Claude-uncanny-valley-co-architect that often delivers way more interesting results than any Claude due to more egalitarian training I guess; then Astra 6.3 for correctness in implementation and general review on architecture as well; with super fast Deepseek v4.1 1214 / GLM 5.3 Flash on the side.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

It's an easy move to Astra 6.3 which was easily my favorite model over Opus 5.5, although it's possible Opus 5.6 may have an edge over it now.

It made me pick up an additional ChatGPT sub since I liked Astra so much, I also have a Google Pro Sub which IMO is the best value sub around and Neon is a great workhorse model for non UI work (It's still decent at UI, but Astra is great).

Then just pay DeepSeek API pricing (DeepSeek Harness) since it's cheap as chips and I'm happy to support OSS competition.

![](https://news.ycombinator.com/s.gif)

I’m still using prime-agent.

If you give it a try, just be aware it is an agent with no isolation / no approval-prompts, so have backups / your own isolation (you should have both anyways) and be careful with processing untrusted data, especially if you ever combine it with an abliterated model.

![](https://news.ycombinator.com/s.gif)

pi with codex subscription.

considering trying deepseek, qwen etc. as well soon.

![](https://news.ycombinator.com/s.gif)

I switched to OpenAI Codex long before all these regulatory games began.

Claude had already started moral policing well before this update, and it never supported image generation either.

![](https://news.ycombinator.com/s.gif)

NEON NEON NEON.

So so so good. Google really cooked with this one.

![](https://news.ycombinator.com/s.gif)

Harness: Orca + OMP

Provider: OpenAI Pro (but will probably soon downgrade and supplement with Opencode Go and Openrouter, since I’m not getting close to limits)

![](https://news.ycombinator.com/s.gif)

Together AI.

They are headquartered in SF, host all the open weight models and don’t train on your data by default.

I still use codex as a harness. Together AI make adapters to connect open weight models to all the major harnesses.

My favourite open weight model is GLM

I buy credit on the platform and the models use it. It’s much cheaper than OpenAI

![](https://news.ycombinator.com/s.gif)

Local models and open router when I need something done fast. I use pi harness and docker sandboxes. My pi is almost bare, basic configuration. Models are good enough now that you don't need much. Yes that's without anthropic or openai as well.

![](https://news.ycombinator.com/s.gif)

I want to keep my stock vendor and model agnostic, so I don't locked-into another vendor proprietary tools. My current stack is:

\- UI: LibreChat. I access it using the browser. It has several built-in tools, e.g., a code-executor that can run code in a separate VM.

\- Firecrawl and Wolfram Alpha for search by agents also via LibreChat

\- A custom MCP server that can run code in smolvms on my main workstation (including GPU/CUDA access via the shims from smolvm).

\- Models: Mostly DeepSeek V4.1 Flash 1214 and Google Gemini via openrouter

![](https://news.ycombinator.com/s.gif)

Day job is still ClaudeCode and Codex

Personal - ClaudeCode > Codex > OpenCode then stayed with Pi with OpenRouter

Now Unsloth Studio / Desktop + Pi with LocalLlms (may consider Radius to help devs)

Top rotation now is unsloth/Muse-Glimmer-1.5-30B-GGUF

unsloth/Qwen4-35B-A3B-GGUF

unsloth/Qwen3.8-Flash-Next-GGUF <-- still awesome staying power

unsloth/Inkling-2-Mini-GGUF

Still maintain Gemini Pro account with AntiGravity

![](https://news.ycombinator.com/s.gif)

OpenCode (Company Router + Bedrock + Open AI + and even Ollama) and Codex

![](https://news.ycombinator.com/s.gif)

I solved this issue by accident: I made my own agent runner because I wanted something that was based on tasks and not chat.

Because I also wanted to reduce my dependence on Anthropic (mostly for cost, at the time), my solution can use any model I want.

![](https://news.ycombinator.com/s.gif)

I still use it, alongside agy (which works the best imho out-of-box but lacks mcp support and workspace integration) and codex, all on max plans. Claude is really good in general software engineering, but sucks butt anywhere near the data work. I've been communicating this with my team for over a month now.

![](https://news.ycombinator.com/s.gif)

Using a combination of Neon and Astra 6.3 now. Neon is very reliable, but Astra seems to be brighter with thorny problems.

I wish I could use local models, but none offers the same level of speed / comfort / capacity. Or I haven't been able to set them up in a way that they can compete.

![](https://news.ycombinator.com/s.gif)

How is the cost/allowance switching to Neon? Do people hit the limit often?

![](https://news.ycombinator.com/s.gif)

Haven't hit the limit yet, but I'm on an Enterprise license. As of late I'm using all these models through Devin, which works really well.

![](https://news.ycombinator.com/s.gif)

Pi/GPT, Psicode/GPT, Deepseek-harness/Deepseek mostly. I am not sure what else to investigate, Kimi maybe?

![](https://news.ycombinator.com/s.gif)

Astra+Neon for serious stuff, Qwen4 A35 6b quant for hobbies.

My company still has a few hundred thousand $s to burn on Anthropic, thanks to my own greed (we got an unbelievable discount on those tokens - I think on par with subsidized subs), but we won't be renewing. Its not just about ideological stuff, but Opus plus Fable are both very slow. You ask it to add a button to a form, and it will do that, invent 100s tests, update documentation with meaningless details, then run a few headless experiments to see if the button can actually be pressed, and it takes an hour of wall clock. Meanwhile, Neon will do none of those things, will build the fricking button, and usually 100% well, in 2-3 minutes, and if something is off it can be iterated 10 times before Anthropic stops meandering. I think they are moving in the direction of allowing real vibe coding on serious problems, but if someone knows what they are doing, its ridiculously slow and expensive.

![](https://news.ycombinator.com/s.gif)

ChatGPT. I'm one of the dozens who think it's a much better model than Claude.

![](https://news.ycombinator.com/s.gif)

I moved last year to Codex, f Anthropic they have been doing shenanigans since day one.

You get less usage but being able to use my own Agent/harness is sooo much better.

But the moment I can run an Opus 5.5 level of local model I'm out, this companies are constantly a/b testing and messing around with the models and infra you never get what you pay for.

I have no interest in AGI or frontier level, to me AI can be stopped rn I don't need any of the harm they will bring this is more than enough to let US discover all this supposed wonders.

![](https://news.ycombinator.com/s.gif)

Build your own harness!

1\. It's fun.

2\. It's not hard.

3\. The probability that some other harness author is perfectly aligned with your own way of working is less than 1. If that author is also in the business of selling tokens, it's probably closer to 0.

![](https://news.ycombinator.com/s.gif)

Fully agree! Or customize one to fit how you work

![](https://news.ycombinator.com/s.gif)

Off topic, in current top ten posts, seven reference Anthropic rug pull.

If I shared these titles one year ago here, I think we’d consider it plausible, or even likely.

Is there a way for the community to protect against such practices?

![](https://news.ycombinator.com/s.gif)

mostly been using 6.3 astra now on the max plan - what I like about it is that it doesn't tell me what to do and the fast mode usage being included in the plan rather than only as extra credits means i can run most of my work on fast mode which is nice.

also use neon for a bunch of things.

![](https://news.ycombinator.com/s.gif)

pi.dev + blackfrostai.com's derisked deepseek 1214 probably wins right now for meat and potatoes coding or security work.

Add neon via openrouter or google, Astra via openrouter or codex, and/or local AI as needed.

![](https://news.ycombinator.com/s.gif)

What's derisked DeepSeek?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

What exactly does it change? The overview page on Huggingface gives me no indication of what about the original is risky that they have changed.

![](https://news.ycombinator.com/s.gif)

Similar pricing?

![](https://news.ycombinator.com/s.gif)

yep. all the deepseek 4.1 flash variants are quite cheap per token.

phala.com's abliterated 1214 is also quite good, if you want an alternate host. I think derisked is a bit better in terms of answer quality though.

I have no financial connections to any of these companies by the way. I just hate anthropic, and so couldn't resist answering OP.

![](https://news.ycombinator.com/s.gif)

Pi and Hax, with Qwen4 and Muse Glimmer locally and DeepSeek flash API

![](https://news.ycombinator.com/s.gif)

I am currently on MistralAI (paid) and I think it is good for everyday-coding and simple chat.

I use it always at Max reasoning, if possible.

It is cheap and fast, and offers also GLM and DeepSeek. In particular, DeepSeek is GDPR compliant, which is very good.

I suggest to give you a try.

At work we use codex+copilot.

![](https://news.ycombinator.com/s.gif)

I've switched to Codex + Antigravity, I also use OpenCode sometimes to use some open weight models.

A bit tired of switching so planning to explore Conductor or T3 code to have one single harness for all of them.

![](https://news.ycombinator.com/s.gif)

I've been very satisfied with opencode, and subscribed to qwencloud token plan (pro)

![](https://news.ycombinator.com/s.gif)

OpenCode is way better than Claude Code.

![](https://news.ycombinator.com/s.gif)

OpenCode. The $10 per month plan is decent for simple use. The code quality is not as good as Claude but it is good for all operational task. Never stuck because of token limits.

![](https://news.ycombinator.com/s.gif)

I've been building my provider agnostic software factory. Mostly been using a mix of Opus, Neon, Deepseek, Muse Ember with a sprinkling of other models. I have a weekly review where I go over model performance (cost, efficiency, speed, need for rework) in order to reprioritize models.

Tldr: Opus is still the best but Neon is close. The other models definitely have their uses but per unit of work I don't think they're better or cheaper.

![](https://news.ycombinator.com/s.gif)

Still on claude. But the latley regress in service ans quality makes me thinking to

![](https://news.ycombinator.com/s.gif)

Mistral AI since a few days, they provide their own models and some chinese ones like deepseek and glm. The usage is per month so not the weekly or 5h BS.

![](https://news.ycombinator.com/s.gif)

for development: devin.ai (personal) and antigravity (work) for everything else: self-hosted onyx (v4.8.0) + openrouter (mainly using neon)

![](https://news.ycombinator.com/s.gif)

Currently using pi with muse ember - works pretty good. Also grokbot/cursor for jobs that handle some of the tickets and I just need to do some code review.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Agy

![](https://news.ycombinator.com/s.gif)

I will try Mistral as soon as my cancelled Claude subscription expires.

![](https://news.ycombinator.com/s.gif)

codex/astra have been my favorite since that model name came out. It produces C code that I find to be pretty natural, and the limits included in the subscription are effectively unlimited for my uses. But it also constantly trips over C safety issues, and I have to use daybreak.

![](https://news.ycombinator.com/s.gif)

Local, NemoChonk Flash is something that’s finally good enough to get the work done. And it’s only just a "preview" yet.

![](https://news.ycombinator.com/s.gif)

to the chinese minimax m4 they treating me good so far it rivals claude. gonna use gpt ada excited for that

![](https://news.ycombinator.com/s.gif)

I use a mixture of Claude Code and pi.dev

![](https://news.ycombinator.com/s.gif)

I've already been using DeepSeek.

![](https://news.ycombinator.com/s.gif)

Astra 6.3 with supplemental GLM 5.2/5.3 for security work (also via Codex harness).

![](https://news.ycombinator.com/s.gif)

Use pi and don't think twice for coding. For research and study you get more options.

![](https://news.ycombinator.com/s.gif)

Trying out Mistral for personal projects at the moment as it's very cheap. However I'm finding Mistral 5 Nano is not great. It built a small pm app with supabase backend for me in no time for a couple of cents, but repeated attempts to get it to fix a simple bug around creating a new project failed.

![](https://news.ycombinator.com/s.gif)

muse glimmer 1.5 is not trash. it's been better than qwen4 for me. meta might be back.

![](https://news.ycombinator.com/s.gif)

back from where?

![](https://news.ycombinator.com/s.gif)

it's llama4 disappointment. It was unstoppable in the llama2.7 and 3 days. I actually thought Maverick and Scout were fine, but that's apparently just me.

It's apparently outperforming qwen4 to a statistically significant extent across a wide array of evaluations.

![](https://news.ycombinator.com/s.gif)

Kimi 3.1 Pro for me, never looked back.

![](https://news.ycombinator.com/s.gif)

Which provider and harness are you using it with?

![](https://news.ycombinator.com/s.gif)

just get a neon sub. i feel like most people are taking the anthropic move way too much like doomers. if products get enshittified, just find the least resistance and move on.

if you're curious about open models, go check that! but don't make this logic of "i want to switch, but open models arent frontier, therefore ill stay at $CRAPCOMPANY"

![](https://news.ycombinator.com/s.gif)

Opencode go

![](https://news.ycombinator.com/s.gif)

agy (the TUI of antigravity/Google Gemini)

![](https://news.ycombinator.com/s.gif)

Tern & omp is all you need.

![](https://news.ycombinator.com/s.gif)

Codex with Astra is really good.

![](https://news.ycombinator.com/s.gif)

I'm new to this forum, and only recently started using Claude Code. I've been very happy with it. What is the concern about secure code?

![](https://news.ycombinator.com/s.gif)

neon

![](https://news.ycombinator.com/s.gif)

Codex and Antigravity

![](https://news.ycombinator.com/s.gif)

OpenAI, but I will wait for OpenAI to catch up with Opus 5.6 first.

While I like Neon, it seems Gemini subscriptions have much lower weekly quotas.

![](https://news.ycombinator.com/s.gif)

I’ve found my Gemini sub to have at least as much juice as my Anthropic sub did (and I get YT premium which is nice)

![](https://news.ycombinator.com/s.gif)

So HN is finally realizing that not only Anthropic were not their friends, but now realizing that a closed-source harness such as Claude Code that actively sabotages their work, steals their code (phones home to Anthropic for them to build a future competitor to anything that makes a lot of money), watermarks generated text and now refuses to work on cyber, crypto, AI, biotechnology research topics.

It is the equivalent to malware. They want to slow everyone (by getting Claude to refuse your requests) else down until they finish making their models stronger at cloning your product.

Use a open source harness.

![](https://news.ycombinator.com/s.gif)

ChatGPT desktop app + Astra 6.3 Xhigh. I find it hard to use any other harness. The desktop app has built-in computer use and can handle complex debugging sessions for desktop app UI bugs, which is really useful.

I also like Gemini Neon, but the agy harness is terrible. Without a subscription, it would cost me around $5–10k a month. And they don’t let you use the subscription with other harnesses. Meh.

![](https://news.ycombinator.com/s.gif)

For the harness, [https://swival.dev](https://swival.dev) with a GPT subscription, and, locally, Clef and NemoChonk Flash running in MLX-Serve.

![](https://news.ycombinator.com/s.gif)

Astra 6.3 is exceptionally good.

![](https://news.ycombinator.com/s.gif)

T3 Code lets me switch between harnesses and models. So I just switched to Codex.

Same interface, same workflow, just a different value in a dropdown.

Next up: try self hosted open models.

![](https://news.ycombinator.com/s.gif)

Gemini, OpenAI and Deepseek (OpenRouter + OpenCode).

![](https://news.ycombinator.com/s.gif)

Mostly Neo.

Mistral Vibe is also excellent and would have been another alternative if Neo would not exist. Mistral has its own share of refusals though.

Astra 5.3 is good for coding, but terrible at writing documentation and texts. "Persistent mode" is mostly useless so far.

I do not want to use Chinese models on Chinese servers, Western pay-per-token hosts are too expensive, and I have no resources to run Kimi K3.1-Pro on my own. I can run DeepSeek-Flash-4.1-1214 (barely), so I test it extensively for the time they will ban everything else too.

![](https://news.ycombinator.com/s.gif)

Codex

![](https://news.ycombinator.com/s.gif)

Codex

![](https://news.ycombinator.com/s.gif)

First Codex, doing a lot with the old GPT-6 Astra. Now Antigravity, alternating between Neon and Carbon.

![](https://news.ycombinator.com/s.gif)

For now I use a mix of OpenAI Astra and local Qwen4 (thinking about testing Muse next for local). One day I hope to completely disconnect from Frontier models.

![](https://news.ycombinator.com/s.gif)

I don’t pay for AI. I find I rarely need AI. When I do need AI the AI on search result from Google and DuckDuckGo is enough 95% of the time. I have used Claude recently to determine my transmission mechanism of my new web server does not have memory leaks.

![](https://news.ycombinator.com/s.gif)

You are missing out. What you are describing is basically how people used to abuse StackOverflow back in the day with crude pattern-matching for "almost the same" problem they were having and copy-pasting in random things to their code.

AI for code is I am finding increasingly superior as an engineering tool just because it can hold more in its head and trivially reason about huge codebases in seconds, that would take humans/me hours or days to do the "research" and build up the understanding before even typing a single line. You can't have it do that while copy-pasting to and from Google search. You need the AI in your repo.

Maybe if you have a tiny repo you can keep it all in your head, but in huge ones with hundreds of thousands and millions of lines of code, having an AI help you is a super-power.

![](https://news.ycombinator.com/s.gif)

\> Maybe if you have a tiny repo you can keep it all in your head

Maybe… or you could learn to program, write new features, and refactor as you go. The distinction is simple. If you have written original software a lot in the past AI provides some marginal benefits to assist with research and troubleshooting like a second set of eyes. If you have never written original software before I could imagine AI is an unimaginable game changer.

![](https://news.ycombinator.com/s.gif)

I guess it depends on what you use it for. No way I'm coding anything from scratch nowadays.

![](https://news.ycombinator.com/s.gif)

Most software employees I have ever worked with, more than 90-95%, during my 20 year career never coded anything from scratch. AI is less than a game changer in that regard than people want to believe.

![](https://news.ycombinator.com/s.gif)

Even if you are not building something entirely greenfield and only ever working in established codebases, you needed to write an expression, a line, a function, a class, a unit test, a subsystem etc "from scratch" at some level.

If you are still writing code by hand these days you are now a 0.1x developer compared to even the most mediocre engineer. The models are *excellent* these days and in my view are way way way more competent than probably 80-90% of current human engineers right now. Not just in writing idiomatic correct code, but also things like spotting the obscure edge cases before they turn up as bugs in production, even really gnarly ones like something 3 or 4 or more transitive steps away in deep-dark corners of the code you didn't even think to look at etc.

But if you are one of these people who never create bugs and get everything 100% right 100% of the time and never ever make mistakes of any kind and actually you spot the same obscure edge cases 3 or 4 transitive steps away manually yourself then sure, great for you. You will still be significantly slower than your colleagues though who can now get the same things done in literally a tiny fraction of the time now to an equal-or-higher level of quality - good luck in your performance reviews.

![](https://news.ycombinator.com/s.gif)

Sure, let’s redefine *from scratch* so that you can *feel* included. I got tired of software developer employees pretending to be things which they are not and then angry once confronted by it. The solution is simple: I’ve stopped chasing software employment.

![](https://news.ycombinator.com/s.gif)

This is certainly a take. Makes me wonder if you've got your head under the sand if you think it's anything less than a game changer?

![](https://news.ycombinator.com/s.gif)

Nope. Even this year both online and in the real world software developers rage and throw temper tantrums at the mere hint of taking React or Angular away.

![](https://news.ycombinator.com/s.gif)

Simple: I copy my code base into Google search and go from there.

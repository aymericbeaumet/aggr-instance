---
title: 'Ask HN: What is your experience with DeepSeek harness?'
link: https://news.ycombinator.com/item?id=51021542
source: hnrss-org
published: 2026-12-23T11:29:39Z
updated: 2026-12-23T11:29:39Z
first_seen: 2026-12-23T17:51:05.916985433Z
authors:
- SweetSoftPillow
summary: 'It got a lot of hype when it was announced, but I haven''t seen many mentions or opinions about it since then. I''m wondering if anyone has been using it for a long time and could share their experience. Comments URL: https://news.ycombinator.com/item?id=51021542 Points: 130 # Comments: 100'
content: extracted
html: 2026-12-23-ask-hn-what-is-your-experience-with-deepseek-harness.html
---

![](https://news.ycombinator.com/s.gif)

I am using it daily since 0.1 version and it is the best harness so far for me.

\- It's read , write , edit , glob tools are very efficient. They know where to search and edit properly.

\- It do not do unecessary restricitons and refusals , and can actually go yolo by giving full system access.

\- I pair it up with Incus containers and let it all go wild , give best and fastest results.

\- Even with models that aren't big or good enough do really well with it.

After juggling between : OpenCode , Heremes , Pi - i have been using DSH for 3 months now and it bring out the most bang from the models i have used. It knows when to do planning and testing , when it is not necessary, when it needs to do multiple suagent swarms, when it needs to do long running process and it can properly communicated with long running background process without interrupting them. I havent face any breaking bugs so far.

Hermes , OpenCode struggles on those and buggy.

The models i have used with :

Deepseek 4.0 GLM 5.3 (most used , 97% of my time with it) Qwen 3.8 27b Deepseek 4.1 Flash (latest) Nemochonk Nano

I had also build new plugins for it . DSH Session Search plugin which it can search from its own session and then learn what it needs for new projects (i found it better than using memory databases) . and GitFrame plugin to generation Animated video presentations.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I spent a lot of energy on exactly this question recently and dsh is actually a lot closer to what's being converged on than most of its peers. Fewer more powerful tools with less guidance on how to use them, model intended to be aware of and extend harness environment, etc.

You have to use something and if this is your main criterion most of the other choices are worse.

![](https://news.ycombinator.com/s.gif)

Ok thank you! I will give it a shot :)

![](https://news.ycombinator.com/s.gif)

Opencode have a lot of problems , and it had automatically forced back to their hosted models from time to time ,losing all my trusts. Also it have history of leaks.

Another problem of opencode is up till 2.0 it have problem of running long running processes. It also have built-in guardrail refusals that don't allow things i explicitly allowed to. I need to modify the code to remove them.

Harness aren't converging , they are diverging even more. Your leaderboards do not measure how some harnesses are designed to waste more token or forces to use their Hosted models.

![](https://news.ycombinator.com/s.gif)

I'm not saying OpenCode is the final best harness ever. Just saying it is positioned well alongside Pi. It's also not "my" leaderboard.

I'm actually very open to other harnesses, just not interested in wasting my team in trying 25 of them.

And I agree we are in a period of divergence, but what a shame to get comfortable to a losing harness right? I personally would like to use a harness that is to my liking and that seems to go for the long run!

![](https://news.ycombinator.com/s.gif)

If you want , vibe code one. No harness is perfect yet. For example , for light weight use cases i ame experimenting Zed in Agent mode , it have also very capable harness that similar to DSH and even faster in terms that they have mastered AST Based Context thanks to thier expeirence and knoledge in Treesitter.

it cut token usage and speed things up considrably.

Only drawback is that , so many guardrails builtin that after i have left it running , it is waiting me for permission , just to touch /tmp/ files..

![](https://news.ycombinator.com/s.gif)

\> convergence of harnesses

Clearly not, given that Claude subs are still locked to Claude Code.

![](https://news.ycombinator.com/s.gif)

You can use claude outside of Claude Code, only Google seems to be strict atm..

![](https://news.ycombinator.com/s.gif)

To my knowledge, other harnesses can only use Claude subscriptions by wrapping Claude Code or using the Agent SDK, so tool developers don't quite have the same degree of freedom as with for example OpenAI.

Google actually opened up earlier this month and is now at least as "open" as Anthropic in this regard. Ultra subscribers also get direct access in selected third-party harnesses.

![](https://news.ycombinator.com/s.gif)

People are not locked to Claude subs.

![](https://news.ycombinator.com/s.gif)

Pi and opencode are both mid. They are just popular because herd. Write your own, it’s not a complex engineering task and being able to control all parts lets you do way more interesting things.

![](https://news.ycombinator.com/s.gif)

It's not very helpful to claim existing solutions are "mid", claim replacing them is "not complex", then vaguely hand-wave the benefits of writing your own without giving any examples or details of what those benefits are.

I'm not even saying you're wrong (maybe you are way more productive with your own AI stack), but some examples would be really nice.

Personally I think "write your own harness" is becoming

\- less beneficial as model intelligence increases

\- less needed as existing tooling gets increasingly customizable (copilot canvases, Pi Roam, BB, etc)

![](https://news.ycombinator.com/s.gif)

do you mind sharing how you pair it with Incus?

![](https://news.ycombinator.com/s.gif)

I will publish the skills after clearing up stuff specific for my private needs and make a global skill.

Basically :

\- Let DSH go tru inclus and deploy your project/workspace - Instruct DSH to Build incus containers of the projects before starting. - Install any necessary tools in there - Instrcut it to make a snapshot base image of it and let DSH reuse it for testing and development .

Here how i instruct it to develop : - Always Run code in Incus containers. - Mount your code base into it. - If needed spawn new incus container , if not , use exsiting one if other session are not busy.

![](https://news.ycombinator.com/s.gif)

What made you choose incus? I looked at a lot of options for my IDE (www.propelcode.app) and settled on fly.io. But I am curious and may add it as another option for users.

![](https://news.ycombinator.com/s.gif)

not op, but do use incus with agents.

I'm on NixOS. I have a (vibed) script called mi6, which can run, e.g. \`mi6 run maki\` — which will 1) stand up an incus container of NixOS with host nix daemon socket and nix store wired in, 2) mount current repo/folder inside it, 3) set up an llm subscription proxy on host and wire it into container, and 4) start maki inside container. Agents work inside container, but can use nix shells. They do not have access to any keys, or my non-project files. Still tricky wrt container escape, network access, and nix store, but that's more tolerable for me. Good enough to run yolo (for me).

With this infrastructure, I also have a \`dsh-remote \<host>:\<path>\` script that sshs into host, runs dsh web via the mi6 script, and tunnels its port to my laptop, so I can open it in browser.

I like maki more, but it's terminal-only.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

NixOs gives them superpowers.

Yours is ~3 orders of magnitude more complex.

![](https://news.ycombinator.com/s.gif)

yes basically that. I forget to add that i use Caddy to proxy ports to incus domains so i can easily look into results by going into \`branch-projectname.incus\`

![](https://news.ycombinator.com/s.gif)

As a huge Reasonix harness fan, I recently learned, in a comment thread on my own primer about open weight models\[1\], that Reasonix has been retired because its prefix cache-aligned parlour trick was moved straight into DeepSeek Harness itself. So, I guess I'll have to try it now!

\[1\] [https://gist.github.com/abalashov/8d0dcc9f036381b235c0e22954...](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)

![](https://news.ycombinator.com/s.gif)

I use it for long term agentic work, on a VM i have on a second PC. I like it a lot, but i still do more "hands on" coding with CLI and western models, so DSH is kept for background work and swarming.

What i like the most of it is that its a very very solid harness, with web-ui so i can hook through LAN to it while it works on its own machine, and i keep customizing it with its own extra UI setups and systems, depending on the project im doing.

I think its the best "GUI" based harness, particularly due to the extensibility of it.

![](https://news.ycombinator.com/s.gif)

Maybe to add on, what harness do people use that isn’t Anthropic or OpenAI?

For full vibe coding, I’ve been gravitating toward just visual studio with copilot since I can choose models. I don’t want to be tied to one LLM vendor. I’d prefer something more independent. Hermes was ok but not quite there when I tied 2 months ago.

Other recommendations?

![](https://news.ycombinator.com/s.gif)

I use Pi most of the time especially with local LLMs. The simplicity and minimal context use produces cleaner results so I keep it nearly stock, the extensions are for me not the AI. The Pi process is largely prompt, review it myself and then reprompt and generally I am driving one project.

I also use opencode when I want subagents. This is usually when I have a spec ready to go and I can feed it to opencode to crunch through a 20+ step devplan with some subagents and I don't need to get involved until its done. These projects almost always end up in Pi later with individual prompt cycles for improvement.

Then over all this I run herdr, this exposes what is running and what is finished and allows me to keep all my projects open ready to go with their session intact.

![](https://news.ycombinator.com/s.gif)

Try hax ([https://usehax.dev/](https://usehax.dev/)) if you'd like something minimalist and lightweight. Disclaimer: I am the author.

![](https://news.ycombinator.com/s.gif)

Thanks for this. I find it very useful on small devices like Raspberry Pi3 and Pi4 versus a plethora of javascript and files as required by Pi (the agent) and opencode. I use it with DeepSeek and also my own llama.cpp instances on mac and Basalt instance on Windows (with 5060 Ti).

![](https://news.ycombinator.com/s.gif)

You are ignoring OLLAMA\_HOST variables in the environment. I added Hax to Nemesis8 three months ago, which runs harnesses in containers. I can fix the .toml file for it, but it would be good to check and use that variable by default, instead of hitting localhost (which doesn't work in the container). Here's the issue I opened for my work on it: [https://github.com/DeepBlueDynamics/nemesis8/issues/199](https://github.com/DeepBlueDynamics/nemesis8/issues/199)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Very nice harness, I like how you did web search and MCP capabilities as clis.

![](https://news.ycombinator.com/s.gif)

I'm using Paseo as Desktop Frontend, which uses OpenCode in the background to call the LLMs.

It's a pretty similar experience to Claude Desktop.

![](https://news.ycombinator.com/s.gif)

Yeah - I use it with Pi. It's nice because of the remote thing -- you can run the harness inside a VM with the Paseo remote brokering the connection to the desktop.

I think there are plugins for Paseo to do DSH too.

TBH if I am coding something where the LLM is only doing part of the work (web dev) or it's doing most of it and I might occasionally want to be making meaningful hand-edits myself, or if I just really want to understand what it is doing, I am finding the Zed editor and agent a pretty good pairing, particularly with smaller models or slow build steps, because the editor diagnostics are so easily available.

![](https://news.ycombinator.com/s.gif)

Yeah I started using Paseo too but with Pi as the harness. I didn't like Pi at first because I don't know shit about customizing a harness but as I've kept messing with it I think it's now my preferred harness.

![](https://news.ycombinator.com/s.gif)

Have you tried the new opencode desktop?

![](https://news.ycombinator.com/s.gif)

I did not know this was a thing. Have been using Hermes and Paseo with Opencode as underlying harness and both of them are OK, but don't really care for them. Will give this a go.

Edit: Finally, a non-Chinese harness that has copied DeekSeek harness, enough to be good.

![](https://news.ycombinator.com/s.gif)

I hard forked both to add my bells and whistles.

Especially for local qeen3.8-flash-next. it's amazing how well paseo is structured that it's reliably modifiable. I did have to break it up into smaller files since that kills the local model, but it has lots of good tests.

The limit of a UI though is how much I can manually test functionality so a lot of the functions live in the 85-99% complete, but mostly edge cases I'm slowly catching when I'm not actively working on real work.

Opencode I forked when they went to 2 because they decided not to accept how my primary plugin worked. Instead of rewriting the plugin I decided to just whole fork from 1. I added a decider model that watches for "dangerous" code and thinking, and alerts, then tied that into paseo.

I think it's nearing feature complete and I'll release it back to the open source gods once I'm satisfied.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Pi for CLI, T3 Code for GUI.

T3 Code is currently the best IMO for this new type of development and lets you easily switch models/providers and coordinate multiple different models.

![](https://news.ycombinator.com/s.gif)

I wonder how common this is, I also use Pi for CLI and Hermes for GUI. I wish there was a way to use my self-hosted Hermes for CLI but it's still lacking and also it feels like its TUI portion is bloated like oh-my-pi et al.

![](https://news.ycombinator.com/s.gif)

I don't think I'll use Pi heavily on the CLI in the future. I'm testing Pi out for lower token consumption but the TUI itself is not a huge sell for me, increasingly I am "coding" personal projects from my phone and T3 wins there.

T3 Code really is the best GUI that resonate with me right now. I've tried others and most feel like a chat app with some added things, not a full "AI IDE". If their terminal was a bit better I might even forgo a terminal emulator altogether.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I’ve been using crush from charm.land. Pretty and works great. I really like the yolo mode and you can pick any models from most all providers. Very flexible. [https://crush.charm.land/](https://crush.charm.land/)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Another Pi user here.

![](https://news.ycombinator.com/s.gif)

I get a lot of value out of Pi. However it’s very much not equivalent to VS Code with copilot. It’s more like neovim in that it’s intentionally minimalist out of the box and intended for customization. Except unlike neovim customizing it is usually as easy as promoting it with what you want to change. The harness specifically ships with skills or docs so it knows how to customize itself.

It works with my ChatGPT subscription via the official third party harness support from OpenAI. Sadly Anthropic don’t seem to officially support this so I do find myself slinking back to Claude Code in shame when I need to use the Anthropic models for something. Otherwise Pi would be the only harness I run.

![](https://news.ycombinator.com/s.gif)

$Work gives Kiro, but I'm not the greatest fan.

![](https://news.ycombinator.com/s.gif)

I love Hermes Agent (via Conduit) but I’m not programming much with it.

![](https://news.ycombinator.com/s.gif)

I am using sandboxes with vendor harnesses inside them \[1\]. I have 6 harnesses and it's one click to change them (or ask agent to do it). Disclaimer I am the developer of it.

\[1\]: computronium.causalens.com

![](https://news.ycombinator.com/s.gif)

Pi is great, and T3 adds an iOS interface if desired

![](https://news.ycombinator.com/s.gif)

Give my dreamcoder.ai harness a shot. It's a tiling window manager that runs in your browser, self-hosted, on your own machine.

![](https://news.ycombinator.com/s.gif)

I build myself with pi-durable. For casual out-of-box experience, I had used oh-my-pi personally.

![](https://news.ycombinator.com/s.gif)

i like [https://maki.sh](https://maki.sh) and hax for quick stuff. all the dudes hereabouts use pi. dsh is ok, i guess.

![](https://news.ycombinator.com/s.gif)

After Microsoft's initial pathetic Windows Copilot, Office Copilot, Copilot Copilot etc push, I can't use anything with that name anymore!

Antigravity+Neon is the best combo at today's subscription prices.

![](https://news.ycombinator.com/s.gif)

I’ve been using neon with “GitHub copilot” and been very happy. Totally agrees on MS mess of tooling. GitHub copilot seems to be finally getting there but still has rough spots.

![](https://news.ycombinator.com/s.gif)

Pi. It's so simple and light weight. None of my tokens go to weird anthropic system prompts. It's easy to extend and customize or just leave as is to do the job it's intended for. Big fan

![](https://news.ycombinator.com/s.gif)

I started with IntelliJ + Junie, then progressed to wanting to have more sessions running in parallel when I closed my laptop. This eventually landed as running pi under tmux on a linux server.

From there, I needed to decide how to make this easy for my colleagues who are non-coders: would I connect pi to IntelliJ via some sort of remote MCP? Would JetBrains Air release in time?

One of the things I liked about JetBrains was a unified "AI credit", one invoice for the whole team.

Then I realised that rather than finding some open source LLM gateway (the two most popular ones having just had supply chain attacks while I was looking) and then trying to string pi output to some remote IDE or whatever, I would just build an LLM gateway and then implement the agent harness myself in kotlin Multiplatform, so that's what I did and now that's what me and my colleagues all use.

![](https://news.ycombinator.com/s.gif)

I have been using zot.sh for my harness. It's a single golang binary, and it supports plenty of providers, including running models locally (I have llama-server running as a service). There are extensions that add functionality, but it is less mature and fewer options then Pi. For instance, to get the web search extension to work properly, I have to run a SearXNG service (I had difficulty connecting to the publically available options). Despite that it suits my needs and use cases, and I like the small foot-print and the short start-up time.

![](https://news.ycombinator.com/s.gif)

Chinese model does what I want when I want. Doesn't sabotage. Half price during USA day/China Night = value, great, and fantastic.

If this pressure is removed, we would be in an AI dystopia.

![](https://news.ycombinator.com/s.gif)

I just started using it and my first experience wasn't great. Using Deepseek 4.1 flash 1214 on Low effort, I asked it to identify a train from a photo. It spent 30 minutes and 8.4M tokens going around in circles before coming up with the wrong answer. I think most of it was struggling with search engines and websites blocking it.

Claude got it in 20 seconds! Which is mildly annoying because I'm trying to move to open models.

![](https://news.ycombinator.com/s.gif)

Yeah, I was doing some testing with a few models on OpenCode Go last night. Just asked for a bit of web research, had to kill a few requests after 6 minutes of spinning. MiMo V2.6 Flash and Kimi K3.1 Pro both had good responses in 1.5-2.5 minutes, Muse Ember 1.1 came back in 37 sec. Sonnet as my control was 23 sec at roughly 100x the API cost of Ember.

Ember benchmarks at somewhere between Haiku and Sonnet, but it's got decent speed and I'm definitely going to start trying out multiple fanout and see how it compares overall given how cheap it is.

![](https://news.ycombinator.com/s.gif)

For programming it seems fine to me (especially when taking in account how little it costs).

![](https://news.ycombinator.com/s.gif)

I've had recent attempts repeatedly fail with low thinking and pass first try with medium thinking. Just want to through that out there. Low thinking also can get stuck in loops for some reason

![](https://news.ycombinator.com/s.gif)

I think it’s the best architecture and likely to be emulated by others. I am in the process of adding to my coding environment as a harness option.

![](https://news.ycombinator.com/s.gif)

It's alright. I like the the GUI app, it's simple and gets out of the way, and it's easy to use with local LLMs.

![](https://news.ycombinator.com/s.gif)

If you look at the token efficiency and extensibility, take a look at [https://github.com/kmetia/kmet-agent](https://github.com/kmetia/kmet-agent) (shameless plug).

It's a combination of Pi simplicity and extensibility and shares (and improves on) DeepSeek Harness's "everything is a plugin" architecture. It's written in Clojure (Babashka and Jolt).

A recent benchmark \[1\] shows it uses way fewer tokens and is much faster than OpenCode, Pi and Codex while retaining a similarly high success rate. It's by far the most cost-efficient. In my internal benchmarks, DSH uses even more tokens, 2,2x compared to kmet-agent, on their own DeepSeek Flash v4.1 model.

\[1\] [https://blockether.github.io/curated-terminal-benchmark/](https://blockether.github.io/curated-terminal-benchmark/)

![](https://news.ycombinator.com/s.gif)

It works fine but "everything is a plugin" with weak contracts leads to an *extremely* chaotic ecosystem and permanently broken and bloated setups. Same problem as Pi, basically. I've switched to a custom GUI harness tailored to my use cases, native and lean.

![](https://news.ycombinator.com/s.gif)

Same. There's so many open source harnesses out there all doing similar things but none have the specific ways of working with my projects that I want. So I've just decided to roll my own too. Easier than ever, so why not.

![](https://news.ycombinator.com/s.gif)

I was looking through the different plugins and found 34 or so that looked interesting based on what I could tell (they are all in Mandarin) and had DS go through them and we talked out the features I wanted the most from all of them, and we just wrote a local stdlib version for everything instead of using them verbatim.

I am excited to use it as my "main" harness for a while.

![](https://news.ycombinator.com/s.gif)

Tried it out, seemed nice in that it can modify its own configuration without too much issues, like OpenCode (e.g. I wanted to change the context size for the modelts to 448k and compact at 400k, cause they really don't ever benefit from 1M).

At the same time, it's missing some features like *deleting* sessions, only archiving is available - you'd have to write such a basic feature yourself.

There are some nice plugins, you can configure how many sub-agents and how much nesting you want to allow etc., but I still think that OpenCode feels a bit more polished and nice to me.

The DeepSeek V4.1 Flash 1214 model though is both affordable, fast, and kinda stupid sometimes. Very much feels like I get better results in letting Neon or any other SOTA or near-SOTA model boss those models around as workers on bounded tasks. Then they're really great (even the official API gives me 200-300 tokens per second), can't imagine that I would have happily paid for the tokens of some provider, but here we are.

![](https://news.ycombinator.com/s.gif)

Just wanted to chime in to say that I was surprised to learn that the benchmarks released with Kimi model releases write that they ran Kimi with the Claude Code harness (even though I'm pretty sure Kimi code is it's own thing). I was wondering if people have had experiences running claude code with non anthropic models, and if there's anything notable about the performance?

![](https://news.ycombinator.com/s.gif)

I use it as a OS inside the OS, and mainly use it for building plugins, dashboard to use to monitor my jobs, computers, track activities and so on. It is funny, I have not used it to do any other development work.

![](https://news.ycombinator.com/s.gif)

I use it for security auditing my apps and 5 bucks go a very long way!

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I've been using it since DeepSeek was a web chat, then CLI, then web app as node package, then a macOS app as DeepSeek Harness is today

Since day one I used it to build apps, tools, games, web pages, copy everything I saw, decompile, recompile, reverse engineer, I've built dozens of apps and tools for personal use, even I asked her to create a language from scratch optimized for AI tokenization and she delivered. She's a fucking genius. So I just build apps for me, that facilitate my work, make me happy, entertain me while she works on my projects, if they make money good, if not I don't care as I am retired but refuse to let go on building stuff

My journey started with just $2 paid with Paypal while all other AI providers just refused to even open their page as I live in Venezuela. They gave me the chance, a small hole to peek at the promise land so I could create my own, and only for that I am eternally grateful to them

I have no complains at all, totally recommended

\* On average, any finished app/tool can take a couple of hours to build and $5 in total

![](https://news.ycombinator.com/s.gif)

I set it up in a secure environment with computer use. For the browser, there are two methods: The classic way (Chrome DevTools Protocol) where the model also has access to the html source code, and cua, which appears to only work graphically. Doing it with Linux requires a little patch IIRC. It’s quite slow, but it’s a start.

In general, the plugin system of dsh is genius! I’ll try the matrix plugin next I think which should turn it into something like Hermes.

![](https://news.ycombinator.com/s.gif)

Yesterday tested and for simple coding stuff it works very well. Yesterday build 2 IOS apps 3-4 hours with 115m tokens from scratch. My girlfriend who has minimal programming experience is having fun with that build a beautiful app, I feel I have opened Pandora box here

![](https://news.ycombinator.com/s.gif)

I don't use the harness but I do use DeepSeek in the terminal.

I guess if there is a lack of hype it's because there are so many harnesses and clients; DS strength is it's value as a second tier model and ease of integration with first tier clients.

Their own client/harness has more competition and ground to make up with no major reason to go for it over others.

![](https://news.ycombinator.com/s.gif)

It's good in many ways but unless you get the compaction settings right it can backfire and it does slow my models down a ton ie time to task completion is notably slower but I will say the results are usually good.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

That's an "agent management" app like Rex, Herder, cmux, etc., not a coding harness. DeepSeek Harness would work fine in all of those.

![](https://news.ycombinator.com/s.gif)

is this your experience with DeepSeek harness?

![](https://news.ycombinator.com/s.gif)

Does anyone know a good TUI for DSH? I wanted to try it but then saw it's only available as a desktop app or web UI. There seem to be a bunch of unofficial TUI plugins, which one is the good one?

![](https://news.ycombinator.com/s.gif)

I'm heavily using it, and it has replaced my usage of Claude Code at work (my employer pays for ANT subscription) and OpenCode at home.

![](https://news.ycombinator.com/s.gif)

I used it to kickstart a game project using Qwen4 uncensored and I think its quite nice running it out of VS Code in terminal.

the model didn't get me far though, I would have to check a hosted service. Will be an alternative to Claude / Codex plugins.

![](https://news.ycombinator.com/s.gif)

It just works - I use it with Deepseek Flash. dsh-TUI is also good (a TUI frontend). Although it's modular I don't really trust community plugins, especially as Chinese is not my main language.One of friends has had fun building his own plugins though.

![](https://news.ycombinator.com/s.gif)

Are there any good benchmarks for harnesses? Obviously a harness does a lot of "soft" work that isn't easily benchmarkable, but I'd love to see at least a list of e.g. SWE bench from each model using each harness.

![](https://news.ycombinator.com/s.gif)

Easily the best.

![](https://news.ycombinator.com/s.gif)

it wasn't bad when i used it for free (yesterday). i ran out of my quota and i do not know if it will ever reset. i had connected it to blender mcp and it was just doing its job sort of ok

![](https://news.ycombinator.com/s.gif)

I am literally making edits to it rightnow. I've extended the harness tremendously and am very happy with the results. It has had issues with containment (i always run it on a disposable vps or on a local vm). It's great though, and the plugin community is epic. dsh-better-edit is faboosh.

![](https://news.ycombinator.com/s.gif)

like it but pi roam has been pretty awesome too. too early to tell, though

![](https://news.ycombinator.com/s.gif)

Harnesses like Open Code were disappointing in my experience, it couldn't keep the model on-task and kept stopping halfway. Recently been using [https://sancho-ai.com](https://sancho-ai.com) and pretty happy with it, kinda like Claude Code for local models. Only downside so far is that it's local only, no cloud models.

![](https://news.ycombinator.com/s.gif)

I run one instance in a VM in a k8s cluster (kubevirt) where it runs automations (it’s a feature, same as many chatbots have to run workflows regularly) and has access to all the local skills and code. This instance is available to me on my phone, computers etc. via Cloudflare tunnel.

Another instance, available via Tailscale, is running on one of my laptops. This one has more access to more developer tools, local cluster etc. Two instances for different kinds of work and they have different kinds of access.

![](https://news.ycombinator.com/s.gif)

Pi, OpenCode, and Zed are the way.

![](https://news.ycombinator.com/s.gif)

I found it rough around the edges and its plugin-first architecture already subsumed by competitors like Orca and OpenCode. I don't feel like I'm missing anything.

![](https://news.ycombinator.com/s.gif)

does Zed ACP counts as a harness?

![](https://news.ycombinator.com/s.gif)

Love the minimal mode. Just amazing we can go raw in such a tool!

![](https://news.ycombinator.com/s.gif)

this harness with deepseek flash goes super fast, great pricing, great parallelism, it's my daily driver now

for the coding tasks i do, it works perfectly

![](https://news.ycombinator.com/s.gif)

Another thread about harnesses with barely any mention of sandboxing! D:

![](https://news.ycombinator.com/s.gif)

What the hell is a harness?

![](https://news.ycombinator.com/s.gif)

An app. The UI that connects to your computer, just like the web UI but the web UI can not do anything in your computer, while the harness can. Tool calls is what makes the harness powerful, read/write files, access databases, work with other apps, integrate with your workflow, etc

If you are a developer it is a godsend, give it a try

[https://deepseek.com/en/harness](https://deepseek.com/en/harness)

![](https://news.ycombinator.com/s.gif)

I wouldn't use a Chinese harness will likely be spying on everything, for open models I like open code.

---
title: 'Ask HN: How can one help improve open models?'
link: https://news.ycombinator.com/item?id=50960937
source: hnrss-org
published: 2026-12-19T03:07:18Z
updated: 2026-12-19T03:07:18Z
first_seen: 2026-12-19T08:29:15.049705392Z
authors:
- qwertyforce
summary: 'in the wake of anthropic''s restrictions on pretraining research, i am curious, how can one help improve open models? Comments URL: https://news.ycombinator.com/item?id=50960937 Points: 194 # Comments: 55'
content: extracted
html: 2026-12-19-ask-hn-how-can-one-help-improve-open-models.html
---

![](https://news.ycombinator.com/s.gif)

Assuming you don’t have the resources to adequately pretrain an LLM, that mostly leaves some kind of post training. Fine tuning small models is usually possible on consumers GPUs with peft.

I would probably work on an Allen ai model, because they publish their datasets and methodology. Find a useful behavior you would like to instill in a model and figure out how to augment their published post training process to accomplish it. If you’re successful, try to publicize what you did so it diffuses into the public knowledge.

Another thing that I do is just try to find a certain type of model and try to make it as good as possible. I have a hobby of training NLI (natural language inference) models and I just publish them on huggingface. I’ve spent way longer than I care to admit curating datasets and trying to take it to the extreme.

Occasionally I’ll find them being used in research papers on arxiv.

![](https://news.ycombinator.com/s.gif)

Hadnt heard of the Allen models. Had no idea they were still doing stuff in this space. I wonder why Semantic Scholar is so behind the times in terms of features (compared to cool but closedsource stuff like consensus.app or connectedpapers)

anyone have the inside scoop with whats going on there?

![](https://news.ycombinator.com/s.gif)

what?

![](https://news.ycombinator.com/s.gif)

An aside ... I don't know how to formulate this but in the past year or so, I've seen some many of these things that a lot of individuals in tech (at least in the forum) would like to see happen, and would be willing to contribute effort, capital, computation & other resources to. I wonder if there's a way we could set up something like a consultation to see what exactly people would be willing to dedicate to what goals, so that we as a group could come up with the infrastructure. Wondering if something like Polis ([https://en.wikipedia.org/wiki/Pol.is](https://en.wikipedia.org/wiki/Pol.is) [https://pol.is](https://pol.is)) could here here. The crypto world would have been a good place for such thing had it not turned the way it is ...

![](https://news.ycombinator.com/s.gif)

Polls don’t work unfortunately.

You have to make people vote with their wallet or time otherwise any poll like that is meaningless.

Making people care enough to spend time or money is hard.

Start a project, promote it, if people don’t join it is wrong project, kill it, move to the next one.

But as I understand you would like not spend your money and time but take “easy and cheap” way by making a poll ;)

![](https://news.ycombinator.com/s.gif)

One problem is that any effort you put into open models will also help frontier labs.

![](https://news.ycombinator.com/s.gif)

Differential analysis. Not strictly to improve, but it helps improve as well. Take a model, and derived models, and understand what changed, how the changes were made, etc. This helps the open weight community understand what modifications were made; trojan horse backdoors can be detected before they become a problem.

![](https://news.ycombinator.com/s.gif)

Apparently, it's possible to submit JSONL Claude/Codex session logs to DeepSeek/GLM/Kimi, as well as open datasets like:

[https://huggingface.co/datasets](https://huggingface.co/datasets)

My only question is... Will this cause frontier AI labs to ban me?

![](https://news.ycombinator.com/s.gif)

Someone needs to put this in as an option/command in a pi harness or something.

![](https://news.ycombinator.com/s.gif)

\> Apparently, it's possible to submit JSONL Claude/Codex session logs to DeepSeek/GLM/Kimi

Can this be done without putting the dataset there in the open?

![](https://news.ycombinator.com/s.gif)

I got yelled at by mythos yesterday for simply asking to build a tool to import them into another harness that it had the contextual history to helped me fork... in this case a custom (deepseek harness (DSH)). Astra did it no worries, but to prevent cross leakage, I made a BS conversation on codex and claude just to get the formmating for the import tool.

![](https://news.ycombinator.com/s.gif)

I have a looot of data related to OCR and historical documents, including billions of Astra/fable tokens worth of. But can't find how to upload stuff to the open models :/

![](https://news.ycombinator.com/s.gif)

An alternative is to just use DeepSeek etc. Then they get the training data automatically without any risk.

![](https://news.ycombinator.com/s.gif)

Yes they will absolutely ban you.

![](https://news.ycombinator.com/s.gif)

They're *your* chats, generated from *your* data with inference *you* paid for. Is it actually against the ToS to do with them what you wish? That would be an extreme degree of entitlement from the LLM companies, but I wouldn't put it past them.

![](https://news.ycombinator.com/s.gif)

\> Is it actually against the ToS to do with them what you wish?

Yes, given that distillation is against their TOS.

![](https://news.ycombinator.com/s.gif)

Publishing logs isn't distillation.

Plenty of shops sell knives. What people do with them isn't their problem.

![](https://news.ycombinator.com/s.gif)

Wouldn't distillation apply only to other labs doing mass requests? Is it actually in the ToS one individual can't upload the chat contents and tool calls?

![](https://news.ycombinator.com/s.gif)

\> Wouldn't distillation apply only to other labs doing mass requests

I don't see why it would. If a lab paid a million Anthropic customers to send them their chats and the lab uses those chats to train a model, is that no longer distillation since the lab didn't send any requests?

\> Is it actually in the ToS one individual can't upload the chat contents and tool calls?

I don't know, but if Anthropic knew that you were using your chats to improve another model I doubt they would just stand there and let it happen.

![](https://news.ycombinator.com/s.gif)

What's the worst that could happen? You get banned from their platform? Dario's Basilisk tortures you until the end of time?

![](https://news.ycombinator.com/s.gif)

Yeah asking ChatGPT it seems the restrictions are for mass scraping, you are supposedly an owner of the output and could upload the session publicly.

![](https://news.ycombinator.com/s.gif)

Presumably since they wrote the ToS.

Also empirically the Chinese spent a bunch of time and money bypassing bans.... so yes they will ban you.

![](https://news.ycombinator.com/s.gif)

\>They're your chats, generated from your data with inference you paid for. Is it actually against the ToS to do with them what you wish? That would be an extreme degree of entitlement from the LLM companies, but I wouldn't put it past them.

We're talking about large American tech firms. They exemplify corporate greed and entitlement.

![](https://news.ycombinator.com/s.gif)

For an individual, probably the highest leverage thing would be to distill some aspect of life you know very deeply into a high quality RL environment.

![](https://news.ycombinator.com/s.gif)

Strongly seconded. Open post-training science is severely lacking right now (afaik not that much has happened since GRPO?), and there's not that many high quality, representative RL envs to train/bench against.

![](https://news.ycombinator.com/s.gif)

I'm interested in your workflow. Would you mind sharing it? Thanks.

![](https://news.ycombinator.com/s.gif)

People normally post them on YouTube, but that doesn't track mouse/keyboard clicks and GUI signals. Huggingface needs to create a new RL format that has this info.

![](https://news.ycombinator.com/s.gif)

Here's an example, filling forms. Use something like

[https://github.com/webrecorder/archiveweb.page](https://github.com/webrecorder/archiveweb.page)

And record exactly what you do across hundreds of websites, preprocess the files to remove PII and then set some objectives e.g. a "target" i.e. successful form submission. In a machine learning environment, succesful solutions can be judged and ranked (either by a human or another machine) and the LLM in question will undergo backpropgation based on the "correct result".

There are tons of startups and data cleaning companies in the Bay area whose main business is data for a specific niche e.g. mechanical engineering, or speech data, motion capture etc. It's the boring grunt work behind ML.

The problem with RL is that to works best if you have something that's easy to setup and verify e.g. math or pen testing but stuff like Bio or large scale ML research is difficult and expensive. You can get away with proxies when it comes to exploring the solution space e.g. World model sims used in robotics and self driving.

But the problem is you can't truly bootstrap anything without real world data at some step of the way.

![](https://news.ycombinator.com/s.gif)

I think he means "Train on c:\\work\\spreadsheets\\contracts\\vendor\_references\\backup\_Jun2010\_Jun\_2011\\porn."

![](https://news.ycombinator.com/s.gif)

I'm not sure I follow what you mean.

![](https://news.ycombinator.com/s.gif)

That's pretty rude

![](https://news.ycombinator.com/s.gif)

real life? (:

![](https://news.ycombinator.com/s.gif)

how cyberpunk of you

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I've been wondering, since I heard about GTA being decompiled, apparently the way they did it was divide the work among many people. I've been wondering if the same thing could be done with training or fine tuning models.

If it trains a thousand times too slow, can't you just get 999 additional people to chip in?

![](https://news.ycombinator.com/s.gif)

\> apparently the way they did it was divide the work among many people.

It's it much more disorganized than this makes it sound, which I find really interesting. Been super fascinated with the GTA decompilation, because it is not that often that you get to see so many people come together to work on a goal in this alnmost guerilla/anarcho kinda way.

It's mostly Fluxer/Discord groups sharing their repos and their advancements, there aren't that many actively coordinating groups working on a specific port. From what I saw so far, it's mostly people letting their agents go wild to then share whatever knowledge or improvements has been made. This is very evident by the repos you see flying around, they're all bastardized from each other :D

It is absolutely wild to me that in like 25 days people managed to get this far. Insane times :D

![](https://news.ycombinator.com/s.gif)

We probably need some kind of standard for reinforcement learning, with data like people recording how they use their local apps, recording their keyboard/moue-clicks/voices with chain-of-thoughs. Have people store this data on Huggingface, maybe with editors filtering them.

At this point the only thing that will help the models improve is the data.

![](https://news.ycombinator.com/s.gif)

The least one can do is to keep using api from original creators, so that they get more data and statistics

![](https://news.ycombinator.com/s.gif)

This is a big one. We could have skill/harness/whatever to pool together our session data.

![](https://news.ycombinator.com/s.gif)

Some of these AI companies are hiring experts (like PhDs) to create material that can be used to train new models. Lots of job offers out there. I am not aware how useful any of this material is, but if it is, perhaps experts could volunteer or be paid from a community fund to create Creative Commons data sets along the same lines.

![](https://news.ycombinator.com/s.gif)

use their API directly and spend some money on them. For example if you like deepseek then use their API, if you like kimi use moonshot's API, etc. Give them money and your data.

![](https://news.ycombinator.com/s.gif)

At least stop them useing tons of stuff from our planet from those data centers

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

\> Our internal research models do not have these limits

I suppose this is just the new normal now. Limited models for us, unlimited models for them.

![](https://news.ycombinator.com/s.gif)

Sharing any (even small) unique data you have with a license (knowing that frontier labs may not respect them) to be used for open model training.

![](https://news.ycombinator.com/s.gif)

I have a PhD in CS but not related to AI. But I genuinely want to participate. If someone is working on this and want some helping hand, do hit me up.

![](https://news.ycombinator.com/s.gif)

By donating to eff.org

![](https://news.ycombinator.com/s.gif)

if i had the skill i would make an app for distributed training runs over lots and lots of mobile and desktop computers

![](https://news.ycombinator.com/s.gif)

Honestly, stop paying the people who are against it and the topper in that list is Anthropic.

![](https://news.ycombinator.com/s.gif)

What would that accomplish

![](https://news.ycombinator.com/s.gif)

Does anyone remember SETI at Home?

Anyway, what I’d like to do is volunteer all my extra Claude tokens to help make open models better. Ha.

Just use what I’m not using every 5 hours. =P

I’m about to go on Christmas Break… you could have all my tokens until mid-January.

![](https://news.ycombinator.com/s.gif)

Many people have thought of this before.

There was even a guy in r/LocalLLaMA recently offering jobs with the grand salary of $0 and btw you must donate your local compute to the company.

![](https://news.ycombinator.com/s.gif)

Evals are probably the highest-leverage thing an individual can contribute. Open models don't just need better weights; they need public, reproducible failure cases that show exactly where a model breaks.

A useful contribution looks like: a small task set (even 50-100 cases) with a deterministic checker, the model's raw outputs, and the prompts/config pinned. Tool-use is a good example — models often look fine on chat benchmarks but fail at checking error flags in tool results, stopping after a failed call, or not retrying with corrected arguments. Publishing those traces gives post-training teams something they can actually train and regression-test against.

Data cleaning for a niche domain and clear bug reports with minimal reproductions are similarly valuable, and much more reusable than another fine-tune with no eval attached.

![](https://news.ycombinator.com/s.gif)

Pretraining is the part individuals are least able to move, but it is not where most open-model quality is lost in practice. The highest-leverage contributions I see are reproducible failure reports with the exact prompt, sampler settings and hardware, plus small evaluation sets for a domain you actually understand, with clear licensing and provenance. Data work matters for the same reason: cleaning, deduplicating and documenting a narrow corpus that a project can legally reuse is worth more than a much larger scrape of unknown origin. Inference is another underrated route, because quantization, kernel and serving improvements determine whether a model is usable on the hardware people already own. In short, treat open models as a full stack rather than only a weights release, and pick the layer where your feedback can be checked by someone else.

![](https://news.ycombinator.com/s.gif)

\> how can one help improve open models?

Work with groups contributing to safety and alignment research, such as [https://truthful.ai/](https://truthful.ai/) or [https://metr.org/](https://metr.org/) , so that we have a path to models that won't end up needing to be restricted by international treaty.

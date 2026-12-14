---
title: 'Latest open artifacts (#26): New DeepSeek Today!, Thinking Machines on top, and finally getting Qwen 4 amid open-models’ regulatory uncertainty'
link: https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek
source: interconnects-ai
published: 2026-12-14T13:46:03Z
updated: 2026-12-14T13:46:03Z
first_seen: 2026-12-14T23:15:42.436311518Z
authors:
- Florian Brand
summary: The (American) frontier also moves with the release of Kimi K3.1 Pro, Inkling-Small and Amazon Ergo
content: extracted
html: 2026-12-14-latest-open-artifacts-26-new-deepseek-today-thinking.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!qqG5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff5840615-0010-4a1a-bf17-d942c4cda7e7_1024x768.png
---

155 days after I (Nathan) wrote my warning for coming regulatory attacks on the prospects of an open model economy, called *[6 months to live for open models](https://www.interconnects.ai/p/6-months-to-live-for-open-models)*, we’re seeing the biggest wave of anti-open source AI regulation in the last few years. It’s important to note that this isn’t dramatically more egregious behavior, as there have been many seasons with proposals that would harm the open ecosystem in the past (e.g. the [SB 1047 debate](https://www.interconnects.ai/p/sb-1047-and-open-weights), which is now well more than two years old).

Two federal bills led the conversation last week and rallied open-source supporters to action. It’s going to be a busy year in DC in 2027 if you care about maintaining a vibrant open model economy — and one where we need proactive action *showing* how open models can be made safely and create a safer ecosystem overall. New lawmakers feel an urgency to do something, so telling them to just carve out open models won’t work. The two bills of note were:

1. **[SAFE AI Act](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)** (*Safe and Accountable Federal Evaluations on Artificial Intelligence Act*, an in-discussion draft): Pushes liability for finetunes and modifications to open-weight models back to the original model developer (for models above a certain training FLOPs threshold, again 1026). Also includes a mandatory safety framework, which seems likely to become a licensing regime for models through a permanently funded CAISI.

2. **[TRACE Act](https://www.congress.gov/bill/119th-congress/house-bill/11301)** (no backronym, a formally introduced bill in the House): Among other things, requires know your customer for open-weight models downloaded from Hugging Face and GitHub. It would also signify models coming from China and other “countries of concern” as being automatically slotted into this KYC regime.

   [Share](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek?utm_source=substack&utm_medium=email&utm_content=share&action=share)

The SAFE AI Act would be a much more direct attack on the open model economy, as open model makers have far less established DC presences and/or the option of higher safety standards for open-weight models. Both are frankly bad, early attempts at regulating open models. They don’t attempt to understand the trade-offs inherent to open models.

I take the most minuscule amount of solace in the fact that these bills are very unlikely to pass with the current administration. Still, controlling AI is a very bipartisan position, so federal action isn’t impossible. Many states will likely follow in the footsteps of these federal proposals, making the open model regulatory debate much harder to follow (and faster, more time consuming, etc.).

Despite all this, I have been caught off guard by just how fast the opinion of prominent political observers has soured on open-weight models. It seems like many people with influence have rocketed right past the period of deliberation on the trade-offs, right to the assumption that they’ll be banned (and subsequent joking about their null prospects). Here’s one such exchange I stumbled across on X:

[![](https://substackcdn.com/image/fetch/$s_!ItY5!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F86c77ba4-34a5-4d69-91c1-a7c6160cb74a_964x1650.png)](https://substackcdn.com/image/fetch/$s_!ItY5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F86c77ba4-34a5-4d69-91c1-a7c6160cb74a_964x1650.png)

Meanwhile, some expected actions are filtering their way through the administration, such as a [ban on DeepSeek models in DoD contractors](https://x.com/JordanNanos/status/2132247776037847446). The thing to watch carefully is if this a) expands to all Chinese models (it likely will) and b) to all Federal agencies (and then public sector). It’s a slippery slope.

Speaking of DeepSeek, when preparing to send out this post, we got their latest model!

**[DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)** dropped today ([X thread](https://x.com/deepseek_ai/status/2132452693746864478)), with the usual open licensed (MIT) 550B parameter MoE architecture, improving moderately across the board of key benchmarks. It’s likely to come in as the second or third smartest open model across benchmark indices, while being meaningfully smaller. Note that while MiniMax M4 was announced and available via API on December 3, 2026 with a promise of open-weights “soon”, we still don’t know the timeline.

[![Image](https://substackcdn.com/image/fetch/$s_!Eaq8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F82193b3c-be47-4a67-851d-d48e510e5931_3209x1361.png "Image")](https://substackcdn.com/image/fetch/$s_!Eaq8!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F82193b3c-be47-4a67-851d-d48e510e5931_3209x1361.png)

Astute observers of the benchmarks note that the gains relative to the top closed models on coding benchmarks are much more rapid, where the model lags on scientific tasks (highlighted on Terminal Bench Science). This is very reasonable, as the frontier labs are [investing incredible amounts on data and personnel](https://x.com/EpochAIResearch/status/2131525189716599070) to improve (and utilize) their models there.

DeepSeek also noted a steady improvement with their latest model on internal RSI tasks:

[![Image](https://substackcdn.com/image/fetch/$s_!KE8R!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb8f52519-d8ab-4b50-a53b-6a37da22a39c_3030x1628.png "Image")](https://substackcdn.com/image/fetch/$s_!KE8R!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb8f52519-d8ab-4b50-a53b-6a37da22a39c_3030x1628.png)

We expect this model to be beloved and quickly rocket in adoption across every open model platform. DeepSeek has been the most consistent open model builder in China this fall, with Kimi’s large models seeing slower adoption and [Zhipu’s GLM 5.4 looped transformer](https://z.ai/blog/glm-5.4) being seen as a underwhelming release.

Onto the standard roundup! View all the models we cover, in this and previous issues, on our [Artifacts Hub](https://artifactshub.ai/).

- **[Ripple-65B-Preview](https://huggingface.co/ricursiveAI/Ripple-65B-Preview)** by [ricursiveAI](https://huggingface.co/ricursiveAI): A dense, 65B model trained on 12T tokens by the startup Ricursive AI, which is a newcomer to the open ecosystem. The model got a lot of downloads, especially considering that they are new to the space and that (relatively) big dense models are hard to run for tinkerers.\
  P.S. The model was built on the [Olmo 3](https://www.interconnects.ai/p/olmo-3-americas-truly-open-reasoning) recipe (with lots of advancements and hard work by the team!).

- **[Inkling-2-Small](https://huggingface.co/thinkingmachines/Inkling-2-Small)** by [thinkingmachines](https://huggingface.co/thinkingmachines): The second model from TML: multimodal and smaller (594B-A17B), with strong performance across the board, coming close to DeepSeek V4.1-Flash 1017 in a lot of benchmarks. It is released under Apache 2.0, thus making it the strongest American open model with a non-restrictive license!

- **[Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** by [thinkingmachines](https://huggingface.co/thinkingmachines): Inkling 2 Small is not the only release by Thinky: They also released a tiny (26.4B-A3.4B) model for people running it on their devices at home. Furthermore, it is a looped transformer, which means that during inference, the middle layers are run multiple times, thus giving it more (effective) depth by spending additional compute. This is the “next” architecture change many labs are converging on.

  They also released **[the base model](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base)** (pre mid-training)! This makes it a really compelling package to foster research in all kinds of directions, as the size makes it really attractive for academia and Nathan’s work at [Trillium Labs](https://blog.trilliumlabs.org/p/introducing-trillium-labs). It also comes with a [free tier on Tinker](https://x.com/tinkerapi/status/2125381230388715931), their post-training API.

  [![](https://substackcdn.com/image/fetch/$s_!PLj5!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F342c20ae-1603-4dad-bc07-2f594ab25858_2248x882.png)](https://substackcdn.com/image/fetch/$s_!PLj5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F342c20ae-1603-4dad-bc07-2f594ab25858_2248x882.png)

  All together, Thinking Machines has massive momentum today among open models and open research fans. We hope they continue to deliver.

- **[Iris-Cyber-Probe](https://huggingface.co/reflection/Iris-Cyber-Probe)** by [reflection](https://huggingface.co/reflection): Safety artifacts are infrequent occurrences in our open ecosystem roundups, despite many AI safety research organizations relying on open models to do their work. This probe, a small classifier for the activations inside a model, detects offensive cyber activations for the Beam 1.0 model by Reflection. Open-source probes are relatively rare — this is the first probe released by a model creator itself.

- **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** by [Qwen](https://huggingface.co/Qwen): The long-awaited release of the next version of Qwen, which adopts the architecture of [Qwen3.8-Flash-Next](https://artifactshub.ai/Qwen/qwen3-8-flash-next), i.e., a MoE with big (20B) n-gram embeddings. This makes it relatively fast for VRAM-constrained environments. Its GGUF variant [is the fastest-growing model of all time](https://x.com/danielhanchen/status/2130421485529653452?a=pAGypXuSxKIk15IO3WA&s=20), showing once more that people love to run small models locally, a trend we are clearly seeing in our data.

[![Qwen4-35B-A3B Benchmark Results](https://substackcdn.com/image/fetch/$s_!rW1Y!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F375032ea-6829-4869-b068-fae713ad6ef0_5400x3600.png "Qwen4-35B-A3B Benchmark Results")](https://substackcdn.com/image/fetch/$s_!rW1Y!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F375032ea-6829-4869-b068-fae713ad6ef0_5400x3600.png)

- **[Kimi-K3.1-Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)** by [moonshotai](https://huggingface.co/moonshotai): An update to K3, boosting its performance across the board. They also explicitly excluded cyber-related tasks from post-training to not advance the (open) frontier. From the [release blog](https://www.kimi.ai/blog/kimi-k3-1-pro):

  > During development, we observed vulnerability research performance improving steadily as post-training scaled. Tracing the source of this trend, we found that cyber-related content was embedded within the general mid-training corpus, and cyber-related tasks were present in the RL environment mix — a natural byproduct of training on broad data. In preliminary experiments on internal models, we found that without data removal at either the mid-training or the RL stage, downstream cyber capability would increase substantially. These findings gave us a concrete lever for control. **For the open-weight release of K3.1 Pro, we identified and removed cyber-related data from both training stages, while retaining the general-purpose coding tasks needed for model usefulness.** We will continue to apply appropriate controls at every training stage, of which cyber-related data identification and restriction is one example.

  This, a few weeks old, is still the top scoring open-weight model on most benchmarks.

  [![](https://substackcdn.com/image/fetch/$s_!Tj2i!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac3621a4-a5dd-4f70-a981-6984f2f10bb5_3120x2226.png)](https://substackcdn.com/image/fetch/$s_!Tj2i!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac3621a4-a5dd-4f70-a981-6984f2f10bb5_3120x2226.png)

---
title: 'Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments'
link: https://huggingface.co/blog/allenai/dr-tulu2
source: huggingface-co
published: 2026-12-01T15:56:55Z
updated: 2026-12-01T15:56:55Z
first_seen: 2026-12-01T20:50:21.661711441Z
content: extracted
html: 2026-12-01-introducing-dr-tulu-2-an-open-deep-research-agent-trained.html
remote_preview:
  url: https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/QQq0wmkssD9S-AMbK1H9Q.png
  alt: DR Tulu 2 cover art
---

[![DR Tulu 2 cover art](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/QQq0wmkssD9S-AMbK1H9Q.png)](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/QQq0wmkssD9S-AMbK1H9Q.png)

Today we’re releasing **[DR Tulu 2](https://github.com/allenai/dr-tulu2)**, a state-of-the-art truly open deep research (DR) agent, and DR-Anything, the framework we developed to automatically build and scale its simulated training environments.

With just 4B parameters without any distillation, DR-Tulu2-4B – our model – sets a new state of the art among open DR agents on 9 of 10 challenging benchmarks.

[![Chart of average accuracy across ten benchmarks versus API cost per question for deep research agents](https://www.datocms-assets.com/64837/1796108032-fig-accuracy-vs-cost-linear.png)](https://www.datocms-assets.com/64837/1796108032-fig-accuracy-vs-cost-linear.png)

*Average accuracy across ten benchmarks versus API cost per question with prompt caching. Post-trained agents are priced as their base model, and open agents exclude a page summarizer.*

DR Tulu 2 is the second of four releases as part of our [Beyond the Model event](https://allenai.org/blog/beyond-the-model), a week of fully open research releases to enable greater transparency and accountability in AI.

Training DR agents today is expensive and difficult to scale. Reinforcement learning (RL) for these agents requires training questions with grading criteria, as well as a search environment—a corpus of candidate documents to search from, and a retriever that executes the agent’s queries to bring back results. Today, the search environment during training is typically outsourced to commercial web search APIs, introducing high costs, rate limits, and dependencies on third-party services that challenge training agents on longer, more complex research tasks—to the point where these third-party APIs become the bottleneck, not training compute. Creating diverse training data grounded in specific documents of interest, such as finance or science, instead of only general web search questions, presents another challenge.

In other agentic tasks such as coding, automatically synthesizing environments has made it possible to scale agent training. We wanted to bring that approach to deep research, so we developed DR-Anything, which lets researchers automatically generate diverse search tasks and simulated search environments they fully own.

Starting with a document collection and a small set of seed questions, DR-Anything builds a local search environment complete with training questions and grading criteria. By moving search offline during training, the framework makes it practical to train agents on more demanding research tasks without incurring costs for web search. It also gives researchers full control over the training environment, as opposed to outsourcing to third-party APIs, enabling principled research on not just taking an environment as given, but designing better training environments to shape the agent. In our experiments, as few as 100 questions were enough to improve an agent’s performance in a new deep research task.

Training in these simulated environments transfers to searching on the live web with no observed sim-to-real gap. DR-Tulu2-4B outperforms the strongest open DR baseline, Tongyi DeepResearch with a page summarizer, by 9.7 points on average across ten benchmarks spanning general web, financial, and scientific research. It also outperforms a DR agent built with the much larger Nemotron 3 Super 120B-A12B by more than 8 points on average.

We’re releasing the DR Tulu 2 model weights, methodology, DR-Anything training infrastructure, and simulated environments so researchers and developers can reproduce our training, examine the data, and build environments of their own.

## Why train in simulation?

DR agents answer questions through repeated rounds of searching, reading, and synthesizing information. Most open DR agents, including our original [DR Tulu](https://allenai.org/blog/dr-tulu), learn through RL, practicing research tasks and earning rewards based on the quality of their answers.

During training, these agents typically search the live web through commercial APIs. A single attempt at a research task often involves more than 100 searches. The costs quickly add up: a single training run can generate roughly 10 million search queries. For our original DR Tulu, search API fees alone came to around $5,000 per training run.

DR-Anything instead collects target web pages ahead of time and serves them locally during training, eliminating recurring search API fees and exposure to third-party rate limits and outages. In our experiments, search API costs were $17.52 in simulation compared with $4,548 on the live web, and rollouts waited an average of 0.8 seconds on search rather than 186 seconds, making long-horizon RL feasible.

[![Chart of training updates per hour at different rollout GPU counts for simulation and live web](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/byOBFiOG56KqKnDQ_JnBQ.png)](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/byOBFiOG56KqKnDQ_JnBQ.png)

*Training updates per hour at different rollout GPU counts. The live-web line models a 300-requests-per-second API limit.*

Running search environments locally also gives us the flexibility to train on longer, more complex research tasks. While prior open DR agents train with context windows of 16,000 to 64,000 tokens and, in some cases, as few as 10 tool calls per attempt, we trained DR-Tulu2-4B with a 128,000-token context window and up to 150 tool calls per attempt.

This gives the agent more room to explore sources, refine its searches, and follow complex trails of evidence.

## How DR-Anything builds an environment

DR-Anything starts with a document collection and a set of seeds, such as names, facts, or documents users have clicked on. From these inputs, the framework builds three components:

**Training questions and grading criteria.** For each seed, a pretrained DR agent searches the collection for related facts and supporting documents. Drawing on this evidence, it generates a training question and either a reference answer for short questions or a grading rubric for longer research reports.

**A web-like document collection.** Training on supporting documents alone would give agents an unrealistically clean search environment. To better reflect the live web, DR-Anything generates potential search queries for each question, retrieves the top 10 web results for each query, and adds those pages to the collection before training begins.

**A search engine.** Our environments use BM25, a deliberately weaker, more efficient retriever, which enables us to scale the size of the environment. In fact, we find that training on such a weaker retriever incentivizes stronger information-seeking ability from the agent, compared to a stronger retriever that makes evidence readily available.

For example, starting from the seed “physiological parameters of capybara,” a DR agent searched a collection of scientific papers 35 times and read 17 pages, gathering 75 facts from 50 documents. From those facts, it wrote a question asking whether the greater mass of capybaras in human-modified landscapes can be classified as a nutritional advantage, along with 20 rubric items for grading answers. DR-Anything then simulated 11 queries an agent might run for that question and added 73 mined web pages to the collection.

[![Diagram of DR-Anything building a Science environment from the capybara seed](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/yxcwV102u-L9aGm0FXy6G.png)](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/yxcwV102u-L9aGm0FXy6G.png)

*A real example from construction of the Science environment. The same process builds the General Web and Finance environments from their respective documents and seeds.*

## Training in simulation transfers to the live web

Using DR-Anything, we built three search environments, each designed to develop a different set of research skills: *General Web*, for connecting evidence across multiple sources; *Finance*, for finding information in lengthy financial documents; and *Science*, for synthesizing research findings into reports.

Starting from Qwen3.5-4B, we trained DR-Tulu2-4B through RL on General Web, followed by Science and Finance. Unlike the other open DR agents we evaluated, which use supervised fine-tuning to distill from teacher-generated examples, we went directly to RL to investigate what research skills the agent could develop through practice alone.

In each environment, the agent has access to two tools: *search*, which returns snippets from the top 10 search results, and *webterminal*, which retrieves full pages and allows the agent to explore their contents using standard command-line utilities such as grep and head.

Through a series of experiments, we investigated how the design and composition of these training environments affect research performance.

**Simulation can be as effective as live-web training.** Across all three domains, we compared agents trained in simulation with agents trained on the same questions using live web search. Simulation matched or outperformed live-web training at both 100 and 200 training updates. After 200 updates, agents trained in simulation scored higher on BrowseComp (37.3 vs. 34.4), FinSearchComp, which evaluates financial research (53.5 vs. 49.1), and FrontierScience-Research, which tests research-level scientific questions (23.7 vs. 22.7). In other words, we observed no sim-to-real gap: averaged across the three benchmarks, agents trained in simulation scored 38.2 on the live web, compared with 35.4 for agents trained on the live web.

[![Chart comparing live-web accuracy after training in simulation versus on the live web](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/mZ-jRFDzGV_LxXyYGFwnX.png)](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/mZ-jRFDzGV_LxXyYGFwnX.png)

*Live-web accuracy is averaged across BrowseComp, FinSearchComp, and FrontierScience-Research after 200 updates on the same training questions. Simulation’s search API cost includes searches used to construct the environment; training uses local search.*

**Realistic search environments matter.** Training on DR-Anything’s collection of retrieved web pages led to higher BrowseComp accuracy than training on Wikipedia or supporting documents alone. Including irrelevant and potentially distracting search results better reflects the conditions agents encounter when searching the live web.

[![Chart of BrowseComp accuracy after training with three different document collections](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/R52HVD3o3Q8fHrf-nuqdL.png)](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/R52HVD3o3Q8fHrf-nuqdL.png)

*BrowseComp accuracy on the live web after training on General Web questions with three different document collections.*

**The gains come from learning how to research.** Without search, DR-Tulu2-4B scores 7.9, only slightly above its starting model, Qwen3.5-4B, at 6.9. With search, DR-Tulu2-4B scores 48.8, compared with 31.4 for its starting model. This wider gap suggests that training helps the model find and use information. For comparison, GPT-6.1 Sol scores 37.3 without search and 65.7 with search. All scores are averages across nine benchmarks (see our [technical report](https://allenai.org/papers/dr-tulu2) for additional details); we exclude BrowseComp-Plus because it shares questions with BrowseComp.

[![Chart of average scores across nine benchmarks with and without search](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/L9KMQtqa_ss0P3n8H0JWl.png)](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/L9KMQtqa_ss0P3n8H0JWl.png)

*Average scores across nine benchmarks, with and without search.*

**Training across domains brings broader benefits.** Each successive training stage improved average performance across our ten benchmarks, from 30.8 for the starting model to 42.7 after General Web, 44.3 after Science, and 49.3 after Finance. Notably, training in the Finance environment improved performance not only on FinSearchComp (52.4 to 57.8) but also on all nine other benchmarks, including FrontierScience-Research (28.8 to 39.0). These results suggest that training on specialized research tasks can help agents develop skills that carry over to other domains.

[![Chart of average performance after each DR-Tulu2-4B training stage](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/JnffwHrgEdJQvgnonutFg.png)](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/JnffwHrgEdJQvgnonutFg.png)

*DR-Tulu2-4B trained on General Web, Science, and Finance, in that order. The lines reflect the average of four benchmarks from the training domains and six from outside those domains.*

**Strong performance across research tasks.** We evaluated DR-Tulu2-4B on benchmarks covering a range of deep research tasks, from uncovering hard-to-find facts and resolving conflicting information to answering expert-level scientific questions and classifying products by tariff code. Nine benchmarks use live web search, while BrowseComp-Plus uses a fixed document collection. During live-web evaluations, we excluded Hugging Face from search results and page reads because it hosts several of the benchmarks.

[![DR-Tulu2-4B and three baselines on BrowseComp, FinSearchComp, FrontierScience-Research, and DeepResearch Bench II.](https://www.datocms-assets.com/64837/1796116466-dr-tulu2-four-research-benchmarks-cream.png)](https://www.datocms-assets.com/64837/1796116466-dr-tulu2-four-research-benchmarks-cream.png)

*BrowseComp and FinSearchComp report accuracy; FrontierScience-Research reports rubric pass rate, averaged over five runs. DeepResearch Bench II scores long-form reports against a rubric. Tongyi-DR uses a Qwen3-30B-A3B page summarizer.*

DR-Tulu2-4B outperforms the other open DR agents we evaluated on nine of the ten benchmarks. The only exception is BrowseComp-Plus, where Tongyi DeepResearch with a separate summarizer leads by half a point (53.6 vs. 53.1). Adding a 30-billion-parameter model to summarize retrieved pages improved baseline averages by 2.0 to 11.7 points. DR-Tulu2-4B achieves its results by reading pages directly, without relying on an additional model.

The gains are particularly notable compared with agents built on the same Qwen3.5-4B starting model. QUEST-4B and ABSeeker-4B average 32.4 and 24.2, respectively, without a summarizer, and 35.4 and 35.9 with one. DR-Tulu2-4B achieves an average of 49.3, improving on the starting model by between 5.7 and 28.2 points on every benchmark.

DR-Tulu2-4B also comes within 0.9 points of Qwen3.5-397B-A17B (49.3 vs. 50.2), a model with nearly 100 times as many total parameters. It surpasses the larger model on BrowseComp-Plus, FrontierScience-Research, DRB-II, and GAIA, which tests multi-step information gathering and reasoning.

These gains hold up on long, open-ended research problems. FrontierScience-Research poses research-level science questions written by domain experts and grades answers against an expert rubric. On one question about how the ALS-linked protein TDP-43 becomes pathological inside stress granules, DR-Tulu2-4B ran 24 searches and read 26 pages before writing a nearly 3,200-word answer that earned a full 10 out of 10, passing in all five of its runs. On another, identifying the drug target and inhibitor class that explain two compounds’ signaling data in RAS-mutant cancer cells, it ran 22 searches, read 16 pages, and again scored 10 out of 10, passing in four of five runs.

## Build your own environments

With DR-Anything, you can build a training environment around a document collection in your own domain. Start with a set of seeds that reflect the kinds of information you want an agent to find, then use the framework to generate training questions, grading criteria, and a local search environment. You can continue training DR-Tulu2-4B in that environment, just as we did with Science and Finance.

We hope DR Tulu 2 and DR-Anything make it easier for researchers and developers to build specialized DR agents and investigate how different training environments shape their research capabilities.

To get started, download [DR-Tulu2-4B on Hugging Face](https://huggingface.co/allenai/DR-Tulu2-4B), explore our [training environments and data](https://huggingface.co/collections/allenai/dr-tulu2), and experiment with [DR-Anything and our training code](https://github.com/allenai/dr-tulu2). For more on our methodology and findings, read the [technical report](https://allenai.org/papers/dr-tulu2).

---
title: 'Amazon Ergo: A fast, cost-effective open-weights model'
link: https://www.aboutamazon.com/amazon-ergo
source: hnrss-org
published: 2026-12-01T17:52:30Z
updated: 2026-12-01T17:52:30Z
first_seen: 2026-12-01T20:50:21.661711441Z
authors:
- mtw14
labels:
- artificial intelligence
- aws
- re:invent
summary: 'https://techcrunch.com/2026/12/01/amazon-releases-its-first-... https://huggingface.co/Amazon-FMR/Ergo, https://huggingface.co/collections/Amazon-FMR/amazon-ergo Comments URL: https://news.ycombinator.com/item?id=50718402 Points: 349 # Comments: 167'
content: extracted
html: 2026-12-01-amazon-ergo-a-fast-cost-effective-open-weights-model.html
remote_preview:
  url: https://assets.aboutamazon.com/dims4/default/2949f79/2147483647/strip/true/crop/2000x1000+0+63/resize/1200x600!/quality/90/?url=https%3A%2F%2Fassets.aboutamazon.com%2F06%2F6f%2Ff4da98dd4557afc36ebf304929a7%2Fergo-hyphen.jpg
---

A fast, cost-effective frontier open-weights model for software engineering and agentic workflows.

Today we are introducing Amazon Ergo, an agentic reasoning model built for real-world work. We’ve designed Ergo to excel at enterprise agent and software development work while being one of the fastest and lowest-cost models available today.

We’re also excited to be releasing Ergo as a fully open-weights model. Customers have told us that open-weights put them in control of their AI, whether they want to run a model on their own hardware or customize it with their own data. With Ergo, users get a highly capable model along with the control and flexibility of open-weights.

Ergo performs strongly on common agentic benchmarks, such as DeepSWE, AutomationBench-AA, and Terminal-Bench Science 0.1. It ranks first among U.S. open-weights models on all seven coding benchmarks we report, and first or second among all the open-weights models we compare against.

We’ve also tested Ergo on real-world tasks drawn from across Amazon’s businesses, ranging from retail to chip design. These are held-out tasks: their data is kept out of training, so we believe they are the most objective measure of how Ergo will perform on the varied, real problems customers use AI to solve. On this held-out set, Ergo outperforms every open-weights model we tested, as well as the previous generation of proprietary models, GPT-5.5 and Opus 4.8.

## Benchmark results

Among open-weights models, Ergo ranks first across our held-out evals and competitively on public coding benchmarks like DeepSWE, AutomationBench-AA and Terminal-Bench Science 0.1.

We compare Ergo with leading open-weights models and, for reference, with current- and previous-generation closed models.

Ergo is also faster and cheaper per task. On AI SWE, it averages 14.3 minutes and $1.41 per task: 50% faster than Kimi K3.1 Pro, at about 10% lower cost.

## Ergo at work

Ergo can carry out long, multi-step tasks autonomously: it explores the problem, verifies its work, and stops once the task is complete. Engineers can hand it a design document and get a working feature, researchers and educators can turn an idea into an interactive demo in minutes, and analysts and legal teams can have it check documents against a policy or uncover errors hidden in their data. In the examples below, working from a single prompt with no human input, Ergo wrote a complete chess game with a computer opponent, rendered starlight bending around a black hole, and triaged a weekend’s worth of customer support email.

## Built for speed

Ergo runs at over 400 output tokens per second on Amazon Bedrock, where it is served on AWS Trainium3. That’s more than twice as fast as comparable models. It costs $1 per million input tokens and $3 per million output tokens, a fraction of the cost of models with similar capabilities. Ergo’s speed comes from co-designing the model, hardware, and software.

Turbo mode. Ergo can also run on Trainium3SR, which pairs Trainium3 with a specialized SRAM-based chip designed to take on work from the token generation phase of inference. Running on both chips, Ergo reaches 2,200 output tokens per second, nearly 5x its already industry-leading standard speed. Turbo mode is available in limited preview, and its pricing will be announced later.

## How we built Ergo

We built the infrastructure behind Ergo from scratch in 11 months, allowing us to scale pretraining, data, and post-training. Ergo was pretrained on large GPU clusters on AWS and post-trained on a mix of accelerators, including Trainium. Our pretraining infrastructure is fault-tolerant and bitwise deterministic, achieving 96% goodput throughout pretraining.

### Architecture

Ergo is a mixture-of-experts transformer. Each token passes through only a small part of the network, so the model has 1.1 trillion parameters in total but uses only 55 billion of them for each token.

### Compute efficiency

Compute is one of the largest costs of building a frontier model. By our estimate, Ergo’s base model is 19.6 times as efficient as Kimi K2 Base on code, and 5.9 times as efficient on documents.

How we measure it. Efficiency is defined as the ratio of compute necessary to achieve a fixed loss (in nats per byte, NPB). We measure loss on two held-out datasets: code, from a snapshot that predates widespread use of AI coding agents, and documents. Neither is publicly available, and both were deduplicated against Ergo’s training data.

With much less training compute, Ergo’s base model has lower loss on code than every model we scored from other labs, including the post-trained Kimi K3.1 Pro and Kimi K3 (0.1559 vs 0.1564 NPB), and is 0.0002 behind Kimi K3 on documents.

### Scaling ladder

We used scaling laws to predict the performance of our largest models by fitting against a ladder of smaller ones. Our intermediate and largest models match the prediction almost exactly, indicating near-perfect extrapolation even over two orders of magnitude more training compute. We achieved this through research into architecture, optimization, and data methods that stabilize training, resulting in a pretraining run with no loss spikes from start to finish.

## Safety and privacy

Ergo is built to work as a coding agent, and an agent that can run commands can also delete files or expose credentials. We evaluated Ergo before release in three areas: harmful content, agentic behavior, and privacy. In each area we tested both sides: that Ergo declines what it should, and that it still helps with legitimate requests.

In our tests, Ergo consistently declines requests for harmful content, including requests disguised as role-play, fiction, or claimed authority, while still answering legitimate questions on sensitive topics. In sandboxed agentic scenarios, we checked that it stops and asks before a dangerous action and simply does the work when a request is safe. Ergo is trained to be resistant to malicious instructions planted in the content it reads. We also checked that it avoids outputting private information about people. These behaviors are enabled by safety-focused scaling: data curation and processing in pretraining and safety post-training. In addition, we worked with specialized firms to evaluate Ergo under Amazon’s Frontier Model Safety Framework, including on Offensive Cyberoperations, Chemical, Biological, Radiological and Nuclear (CBRN) capabilities, Loss of Control, and Harmful Manipulation. You can read more about our approach to evaluations in Ergo’s AI Service Card and our upcoming Frontier Model Safety Report.

Privacy on Amazon Bedrock. On Bedrock, Ergo runs with zero data retention: Amazon does not store your prompts or outputs, and your data is never used to train models. It runs on infrastructure built on the AWS Nitro System, with zero operator access. Amazon Bedrock Guardrails add another optional layer of protection.

Self-hosted deployments. Because the weights are open, customers who fine-tune or self-host Ergo are responsible for evaluating and safeguarding their own deployments, including protecting their own runtime data, and applying appropriate runtime controls.

## License

Ergo’s weights are available under the [Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md). The license is free of charge. You can run, fine-tune, modify, and redistribute Ergo, and build it into commercial products, as long as you follow the acceptable use policy.

## What's next

Ergo is the first step on our path to safe frontier intelligence. We are still early on the scaling trajectory, and we will continue to train larger and more capable models.

Read more on the [Amazon Ergo product page](https://aws.amazon.com/ergo), or get started today on [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html). Ergo will be available in [Kiro](https://kiro.dev/) today.

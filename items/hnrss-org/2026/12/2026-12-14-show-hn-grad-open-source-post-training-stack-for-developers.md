---
title: 'Show HN: Grad – open-source post-training stack for developers'
link: https://github.com/gradiated/grad
source: hnrss-org
published: 2026-12-14T17:25:06Z
updated: 2026-12-14T17:25:06Z
first_seen: 2026-12-14T23:15:42.436311518Z
authors:
- james_impliu
summary: 'for the last six months we''ve been training small open-weight models on anonymized llm traces from production environments, and they''ve been beating astra and fable on most narrowly scoped tasks we worked with. we''d already been reviewing traces every week for the last 2 years to improve ai features that we built, but it felt odd that the models we were using in production weren''t learning from that experience and the whole process of training them felt awkward. we had the data we needed to train a model, but when we actually tried to do it there were tons of papers we needed to read to get up to speed on post-training and a lot of the papers had great training results, but they just didn''t work at all on real production data. personally, it also didn''t feel great that had all our traces, given they like to ship entire vertical products to replace their customers. we also wanted to reduce how much data is getting sent to frontier labs. so we started building something to make that loop easier and our repo, Grad, is what came out of that. the idea is to make it as easy as possible for developers to train your own small models on production traces by using pre-configured training recipes that are tested on production data for things like model routers or custom decision models. we were heavy users of decision models and started using them in production, but found untrained decision models didn''t perform better than random on some of our evals, because it''s hard to decide a task''s difficulty level without product specific context. at first we were surprised by how well 500M–4B models did against frontier models on narrow tasks, but it makes sense: a model trained on thousands of previous production traces learns from experience, so it can do better with a lot less general intelligence. this repo will let you post train your own models based on pre-existing imported trace data. it hasn''t got anything around data cleaning and evals yet (tell us if you need these, we''re curious!), but we felt it was already useful enough we should share here. there are plenty of rough edges, but it''s fully open-source and self-hostable if you want to try it on your own traces. Comments URL: https://news.ycombinator.com/item?id=50893397 Points: 129 # Comments: 14'
content: extracted
html: 2026-12-14-show-hn-grad-open-source-post-training-stack-for-developers.html
remote_preview:
  url: https://opengraph.githubassets.com/9d464184aafa3c23d1ff70eb0909d4daa428c5600a01c67543217b5dc3aaf491/Gradiated/grad
  alt: Open-source post-training stack for developers. Train, evaluate and ship task-specific models. - Gradiated/grad
---

[![GRAD Beta](https://github.com/Gradiated/grad/raw/main/docs/assets/grad-logo-readme.svg)](https://gradiated.com/docs/training/)

### Turn production traces into small models that do one job well.

[![CI](https://github.com/Gradiated/grad/actions/workflows/ci.yml/badge.svg)](https://github.com/Gradiated/grad/actions/workflows/ci.yml) [![Coverage](https://camo.githubusercontent.com/00f76cb2692590f77c2be7e148197d615cc5a6e7212c3a06ff86fc5cb4a61909/68747470733a2f2f636f6465636f762e696f2f67682f4772616469617465642f677261642f67726170682f62616467652e737667)](https://codecov.io/gh/Gradiated/grad) [![License: MIT](https://camo.githubusercontent.com/3f66e5c1e948d61ed1824c4de00ca0cfdf12d13a6e274045433807519130c96e/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d4d49542d626c75652e737667)](https://github.com/Gradiated/grad/blob/main/LICENSE) [![Docs](https://camo.githubusercontent.com/5eb71507cf03e6e53e9933ed1eb17a39fd91cfdd75ca021db16cce0473c96a33/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f646f63732d6772616469617465642e636f6d2d6262356231362e737667)](https://gradiated.com/docs/training/) [![SDKs: Python, TypeScript, Go, Rust](https://camo.githubusercontent.com/b9eaa1fd0c647c88e6ebd1917b0c429dd14de8c1e7b81e35e55d564cdec5f678/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f53444b732d507974686f6e25323025433225423725323054797065536372697074253230254332254237253230476f253230254332254237253230527573742d3231316431372e737667)](https://github.com/gradiated/grad#sdks-and-cli) [![Self-host: Postgres + S3 + Redis](https://camo.githubusercontent.com/1a7731f33ec4d72e1cbf37ea3fbd407340634f47ec3179e710eb2183cff3618e/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f73656c662d2d686f73742d506f737467726573253230253242253230533325323025324225323052656469732d3333363739312e737667)](https://github.com/gradiated/grad#self-hosting) [![Discord](https://camo.githubusercontent.com/fcab5c90143fb98277b6886c26ac08423d0137632f95044c714b02db5f573b55/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f446973636f72642d6a6f696e253230746865253230636f6d6d756e6974792d3538363546322e7376673f6c6f676f3d646973636f7264266c6f676f436f6c6f723d7768697465)](https://discord.gg/RbpyBCX29q)

[**Docs**](https://gradiated.com/docs/training/) · [**Quickstart**](https://github.com/gradiated/grad#quickstart) · [**Recipes**](https://github.com/gradiated/grad#recipes) · [**Trainers & RL**](https://github.com/gradiated/grad#interactive-trainers-and-rl) · [**Self-hosting**](https://github.com/gradiated/grad#self-hosting)

[![grad quickstart demo: train with live loss curve and deploy](https://github.com/Gradiated/grad/raw/main/docs/assets/demo.gif)](https://github.com/Gradiated/grad/blob/main/docs/assets/demo.gif)

`grad` is an open-source post-training stack for building task-specific models.

A small model (100M-27B parameters) trained on the right context outperforms Astra / Fable for a tiny fraction of the cost and latency, often being 100-1000x cheaper. This allows you to use them in production for use cases a frontier model would be prohibitively expensive or slow for - like model-routing, safety classifiers, decision models or embeddings.

`grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and recipes you can apply to your production data to turn them into useful models.

You can run it locally (`grad local up`), self-host on Kubernetes, or use [Gradiated](https://gradiated.com). You keep your data and own your models, you can serve them yourself or let us serve them for you.

> **Beta:** `grad` is in active development and currently in beta. APIs, CLI flags, and recipes may change between releases. If you hit a bug or have feedback, please [open an issue](https://github.com/Gradiated/grad/issues).

## Quickstart

This quickstart trains a small model with `grad`. Prefer to run locally? See [local development](https://github.com/gradiated/grad#local-development) - or [self-hosting](https://github.com/gradiated/grad#self-hosting) for setting up in your Kubernetes cluster.

### 1\. Install the CLI

```shell
brew install gradiated/tap/grad
```

### 2\. Sign in

```shell
grad login
```

Use `grad login --device` over SSH or in containers.

### 3\. Import a dataset

```shell
grad datasets import hf gradiated/yoda --split train
```

Let's pull in some Yoda conversations to train on. Much to learn, your model has. You can pull your own data in from integrations like Langfuse, Braintrust or PostHog.

### 4\. See what training will cost

```shell
grad train --plan \
  --dataset yoda --name yoda --recipe sft \
  --model qwen/qwen3.5-0.8b --batch-size 8 --epochs 2 --thinking off
```

This training run will use the SFT recipe, we'll train a 0.8B parameter Qwen 3.5 model to talk like Yoda.

The `--plan` flag gives you the configuration for the run (learning rate, training data size, estimated cost etc.). This run would cost about $0.02, covered from your free credits.

### 5\. Train your model

Run the training job in your terminal, and watch the loss go down:

```shell
grad train \
  --dataset yoda --name yoda --recipe sft \
  --model qwen/qwen3.5-0.8b --batch-size 8 --epochs 2 --thinking off \
  --max-cost-usd 1 --wait
```

[![grad train live view: loss curve dropping during an SFT run. Click to watch the full demo GIF](https://github.com/Gradiated/grad/raw/main/docs/assets/train-loss.png)](https://github.com/Gradiated/grad/blob/main/docs/assets/demo.gif) \
 [▶ Watch the full demo](https://github.com/Gradiated/grad/blob/main/docs/assets/demo.gif)

### 6\. Deploy or download your model

Deploy the model:

```shell
grad deploy yoda@latest
```

or download the LoRA adapter weights to serve on your own GPUs using vLLM or SGLang:

```shell
grad artifacts download yoda@latest --output ./yoda
vllm serve Qwen/Qwen3.5-0.8B --enable-lora --lora-modules yoda=./yoda
```

Use an SDK to automate training in CI or run it in a background job:

**SDK examples (Python, TypeScript, Go, Rust)**

#### Python

```python
import os
from grad import Grad
from grad.recipes import SFTRecipe

client = Grad(api_key=os.environ["GRADIATED_API_KEY"])

dataset = client.datasets.from_hf(
    "gradiated/yoda",
    split="train",
)

recipe = SFTRecipe(model="qwen/qwen3.5-0.8b", batch_size=8, epochs=2, thinking="off")
print(client.runs.plan(dataset=dataset, name="yoda", recipe=recipe))

run = client.runs.create(dataset=dataset, name="yoda", recipe=recipe, max_cost_usd=0.05).wait()
run.download("./yoda", format="files")
```

#### TypeScript

```ts
import { Grad, recipes } from "@gradiated/grad";

const grad = new Grad({ apiKey: process.env.GRADIATED_API_KEY });

const dataset = await grad.datasets.fromHf("gradiated/yoda", {
  split: "train",
});

const params = {
  dataset,
  name: "yoda",
  recipe: recipes.sft({ model: "qwen/qwen3.5-0.8b", batchSize: 8, epochs: 2, thinking: "off" }),
  maxCostUsd: 0.05,
};

console.log(await grad.runs.plan(params));

const run = await grad.runs.create(params).wait();
await run.download("./yoda", { extract: true });
```

#### Go

```go
client := grad.NewClient(grad.WithAPIKey(os.Getenv("GRADIATED_API_KEY")))

dataset, _ := client.Datasets.FromHF(ctx, "gradiated/yoda", grad.HFOptions{
	Split: "train",
})

params := grad.RunParams{
	Dataset:    dataset,
	Name:       "yoda",
	Recipe:     grad.SFTRecipe{Common: grad.Common{Model: "qwen/qwen3.5-0.8b", BatchSize: 8, Epochs: 2}},
	MaxCostUSD: 0.05,
}

plan, _ := client.Runs.Plan(ctx, params)
fmt.Println(plan)

run, _ := client.Runs.Create(ctx, params).Wait(ctx)
_, _ = run.Download(ctx, "./yoda", grad.Extract())
```

#### Rust

```rust
use grad::{Client, CreateOptions, DownloadOptions, PlanRunRequest, RecipeKind, RecipeSpec, WaitOptions};

let client = Client::builder().api_key(std::env::var("GRADIATED_API_KEY")?).build()?;

let recipe = RecipeSpec::new(RecipeKind::Sft).model("qwen/qwen3.5-0.8b");
let req = PlanRunRequest::new("yoda", "yoda", recipe).max_cost_usd(0.05);
println!("~${:.2}", client.runs().plan(&req).await?.estimated_cost_usd);

let run = client.runs().create(&req, &CreateOptions::default()).await?;
client.runs().wait(&run.id, &WaitOptions::default()).await?;

client.artifacts().download("yoda@latest", &DownloadOptions::extract("./yoda")).await?;
```

## Recipes

Recipes allow you to use pre-defined training setups for common use cases, like training a router, decision model or running RL.

We sweat over the defaults of these recipes a lot, and make sure they are sensible across different datasets, but everything is configurable by you or an agent.

You can import data from `.jsonl`/`.parquet`, Hugging Face, or live trace sources (Langfuse, LangSmith, Braintrust, PostHog).

| Recipe                                                                                | What it trains                                                             | Input data                               |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------- |
| [`RouterRecipe`](https://gradiated.com/docs/training/recipes/router/)                | Picks the cheapest model that meets your quality bar                       | Prompts + scores, or a `Judge`           |
| [`DecisionModelRecipe`](https://gradiated.com/docs/training/recipes/decision-model/) | Calibrated answers to structured SystemOne questions (`grad deploy` ready) | State + questions + `expected_output`    |
| [`SFTRecipe`](https://gradiated.com/docs/training/recipes/sft/)                      | Supervised LoRA fine-tune                                                  | Chat messages or `prompt` + `completion` |
| `DPORecipe` *(coming soon)*                                                           | Preference-aligned LoRA                                                    | `prompt` + `chosen` + `rejected`         |
| `GRPORecipe` *(coming soon)*                                                          | Verifiable RL with deterministic validators                                | Prompts + `expected_output`              |
| `CartridgeRecipe` *(coming soon)*                                                     | PrefixKV cartridge replacing a long system prompt                          | Static `Context` + prompts               |
| `EmbeddingRecipe` *(coming soon)*                                                     | Domain-tuned dense retrieval encoder                                       | `query` + `positive` (+ `negatives`)     |
| `DistillRecipe` *(coming soon)*                                                       | Small LoRA student trained from a larger teacher                           | Prompts + `teacher` model                |

## Interactive trainers and RL

When a managed recipe isn't flexible enough, you can drive a custom training loop with the [Trainer API](https://gradiated.com/docs/training/trainer-api/).

This splits the work into two: the training loop, data loading and any environment code run on your laptop or compute, and weight updates run on a cloud GPU - so you can do training runs without needing to manage your own training infrastructure.

Here is a simple training loop with the Python SDK:

```python
import os
from grad import Grad, losses, optim

client = Grad(api_key=os.environ["GRADIATED_API_KEY"])

with client.trainers.create(model="qwen/qwen3.5-0.8b", max_cost_usd=20) as trainer:
    fb = trainer.forward_backward(batch, loss=losses.CrossEntropy())
    trainer.optim_step(optim.AdamW(lr="auto"))
    print(fb.result().loss)
    artifact = trainer.export("my-lora").result().artifact
```

All the SDKs support this, so you can run training loops in your own backend or in CI in the language you use.

We've implemented popular training methods for you using the Trainer API:

- [GRPO](https://gradiated.com/papers/grpo): Generate several answers to the same question and reinforce the ones that score above the group average.
- [DAPO](https://gradiated.com/papers/dapo): Trains on questions with mixed outcomes and gives promising rare tokens more room to gain probability.
- [Dr. GRPO](https://gradiated.com/papers/dr-grpo): Keeps long mistakes from getting a lighter penalty per token.
- [GKD](https://gradiated.com/papers/gkd): The student writes its own answer and learns what the teacher would predict next at each step.
- [SDFT](https://gradiated.com/papers/sdft): Helps a model learn to answer on its own by using a version of itself that sees a worked example as its teacher.

See more in the [paper library](https://gradiated.com/papers).

## Self-hosting

Self-hosted `grad` keeps all prompts, traces, checkpoints, and weights inside your own infrastructure.

We try to keep the external infrastructure dependencies to a minimum to keep things simple - the `grad` stack depends on Postgres, S3 and Redis.

Read through the [self-hosting guide](https://gradiated.com/docs/training/self-hosting/) to get `grad` set up in your Kubernetes cluster. We want to make this as easy as possible to do, so if you run into any problems please file an issue in the repo.

### Local development

```shell
grad local up                    # start the stack in mprocs (one pane per service)
grad local up -d                 # start core services in the background (for CI, scripts or agents)
export GRADIATED_PROFILE=local   # only needed if you already have a Cloud profile
grad doctor                      # verify the local stack and auth
```

Core services (API, CPU trainer, eval worker, Postgres, S3, Valkey) start automatically, with optional panes for extra services. If no default profile exists yet, `grad local up` sets `local` as your default profile automatically.

Every local stack includes tiny CPU test models (`test/tiny-qwen3`, `test/tiny-bert`) and a Web UI and Playground (`grad ui`). To run the [quickstart](https://github.com/gradiated/grad#quickstart) locally without a GPU, run `grad local up` instead of `grad login`, pass `--model test/tiny-qwen3` to `grad train`, and download the adapter with `grad artifacts download` (larger models also run on CPU when no GPU is available, but will be slow).

## SDKs and CLI

| Client     | Install                                                                                                                                       | Docs                                                                                                  |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Python     | `pip install grad-sdk` ([PyPI](https://pypi.org/project/grad-sdk/))                                                                          | [`sdks/python/README.md`](https://github.com/Gradiated/grad/blob/main/sdks/python/README.md)         |
| TypeScript | `npm install @gradiated/grad` ([npm](https://www.npmjs.com/package/@gradiated/grad))                                                         | [`sdks/typescript/README.md`](https://github.com/Gradiated/grad/blob/main/sdks/typescript/README.md) |
| Go         | `go get github.com/Gradiated/grad/sdks/go@latest` ([pkg.go.dev](https://pkg.go.dev/github.com/Gradiated/grad/sdks/go))                       | [`sdks/go/README.md`](https://github.com/Gradiated/grad/blob/main/sdks/go/README.md)                 |
| Rust       | `cargo add grad-sdk` ([crates.io](https://crates.io/crates/grad-sdk))                                                                        | [`sdks/rust/README.md`](https://github.com/Gradiated/grad/blob/main/sdks/rust/README.md)             |
| CLI        | `brew install gradiated/tap/grad`, `cargo install --locked grad-cli@0.4.2`, or [GitHub Releases](https://github.com/Gradiated/grad/releases) | [CLI reference](https://gradiated.com/docs/reference/cli/)                                           |

The CLI is designed to be agent friendly, all commands support `--json` for scripts and running `--help` on any command will explain how to use it. The docs are also built in at `grad docs list`.

## Documentation

| Guide                                                                             | What it covers                                                             |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [Training overview](https://gradiated.com/docs/training/)                        | Quickstart, installing the CLI, and running your first job                 |
| [Model router](https://gradiated.com/docs/training/recipes/router/)              | Train a router that picks the cheapest model for each prompt               |
| [Decision models](https://gradiated.com/docs/training/recipes/decision-model/)   | Train a fast model for categories, yes/no checks, and scores               |
| [Supervised fine-tuning (SFT)](https://gradiated.com/docs/training/recipes/sft/) | Fine-tune a small model on curated input/output examples                   |
| [Trajectories & datasets](https://gradiated.com/docs/training/trajectories/)     | Push chat logs, import from Hugging Face, and format datasets              |
| [Integrations](https://gradiated.com/docs/training/integrations/)                | Sync traces and feedback from Langfuse, LangSmith, Braintrust, and PostHog |
| [Deploying](https://gradiated.com/docs/training/deploying/)                      | Deploy to Gradiated Cloud or download weights for vLLM and SGLang          |
| [Trainer API](https://gradiated.com/docs/training/trainer-api/)                  | Custom training loops, sampling, RL losses, distillation, and checkpoints  |
| [Self-hosting](https://gradiated.com/docs/training/self-hosting/)                | Run `grad` locally with Docker Compose or on Kubernetes with Helm          |
| [Paper library](https://gradiated.com/papers/)                                   | Runnable implementations of GRPO, DAPO, Dr. GRPO, GKD, SDFT, and more      |
| [CLI reference](https://gradiated.com/docs/reference/cli/)                       | Commands for datasets, runs, trainers, integrations, and artifacts         |

## Contributing

If you're a fan, the number one way you contribute is to give us feedback! What was good, what was bad, what was missing, and what was broken. See community section below.

Else PRs (and issues) are welcome - see [CONTRIBUTING.md](https://github.com/Gradiated/grad/blob/main/CONTRIBUTING.md) for local setup, codegen, and test commands.

Release history is in [CHANGELOG.md](https://github.com/Gradiated/grad/blob/main/CHANGELOG.md).

## Community

PRs and issues are welcome - just raise one on the repo. If you want to ship a huge PR then it may be worth you talking to us first.

[Community discord](https://discord.gg/RbpyBCX29q) - to chat to us informally, give us feedback, feature requests or just to meet others using the platform

## License

MIT. See [LICENSE](https://github.com/Gradiated/grad/blob/main/LICENSE).

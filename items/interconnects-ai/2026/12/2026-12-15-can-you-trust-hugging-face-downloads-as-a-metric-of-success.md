---
title: Can you trust Hugging Face downloads as a metric of success?
link: https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads
source: interconnects-ai
published: 2026-12-15T12:02:51Z
updated: 2026-12-15T12:02:51Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- Nathan Lambert
summary: + a constant acceleration in local model adoption across 2026.
content: extracted
html: 2026-12-15-can-you-trust-hugging-face-downloads-as-a-metric-of-success.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!JuP8!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F62d27714-28aa-4685-899e-65a5daf8e439_3240x1634.png
---

\+ a constant acceleration in local model adoption across 2026.

##### This is part of my new series researching the open model economy & ecosystem. More writing in the series is [here](https://www.interconnects.ai/t/open-model-research) (paywalled) and the data is [here](https://dashboard.interconnects.ai/) (freely available). These visuals-heavy posts do not have a voiceover.

So-called “downloads” of a model from Hugging Face have long been the most popular adoption metric across the open model ecosystem in its entirety. For a few years, we have carefully monitored the downloads of all the [most popular LLMs](https://github.com/Interconnects-AI/tracked-models) to understand the growth and balance of influence across open models. In recent months we’ve been seeing two clear (new) trends:

1. An overall slowdown in downloads, calibrating to tooling changes by the Hugging Face team.

2. A large surge in adoption of local models, e.g. GGML Universal File (GGUF) [1](https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads#footnote-1) — the most popular format for local models.

This has made analytics fairly muddled recently, but it tells some interesting stories about how people are using open models. The other trends, such as small models getting way more downloads than large models, have been easier to control for, with methods like our [Relative Adoption Metric (RAM)](https://atomproject.ai/relative-adoption-metric).

[Share](https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads?utm_source=substack&utm_medium=email&utm_content=share&action=share)

To start, let us recall the definition of a download, which colloquially can be thought of as any web request to get information from a file in the Hugging Face repository. For the specific definition, see the [download docs](https://huggingface.co/docs/hub/models-download-stats):

> Counting the number of downloads for models is not a trivial task, as a single model repository might contain multiple files, including multiple model weight files (e.g., with sharded models) and different formats depending on the library (GGUF, PyTorch, TensorFlow, etc.). To avoid double counting downloads (e.g., counting a single download of a model as multiple downloads), the Hub uses a set of query files that are employed for download counting. No information is sent from the user, and no additional calls are made for this. The count is done server-side as the Hub serves files for downloads.
>
> Every HTTP request to these files, including `GET` and `HEAD`, will be counted as a download. By default, when no library is specified, the Hub uses `config.json` as the default query file. Otherwise, the query file depends on each library, and the Hub might examine files such as `pytorch_model.bin` or `adapter_config.json`.

There has been one core change in tooling that caused the download numbers to change. Previously, every time a model was loaded with Transformers or vLLM like `model.from_pretrained(…)`, it would count as a download. Now, these commands pass a flag `resolve_revision`, which checks for a cached model on the infrastructure. If the model is cached, it no longer counts as a download. With many downloads coming from automated systems like CI/CD, this has caused a meaningful decline in measured downloads across the top models.

Here are the specific commits when this changed for [vLLM](https://github.com/vllm-project/vllm/pull/49990), [Transformers](https://github.com/huggingface/transformers/pull/47611), and [Diffusers](https://github.com/huggingface/diffusers/pull/14340). Other popular libraries have not implemented this yet, which could contribute to why local models are diverging — it will still take 6-12 months for this change to roll out, with many libraries pinning software versions for stability.

A second change which we assess to be smaller is Hugging Face implementing a web traffic cap on its users. It tracks downloads/web requests and throttles individuals or orgs above [their limit](https://huggingface.co/docs/hub/main/en/rate-limits#rate-limit-tiers).

Together, the downloads we track for “core models” — our classification for models in their full precision across Hugging Face. The downloads per region of the ~1900 models we follow most closely have been declining precipitously since July. The `resolve_revision` fix was implemented in vLLM on August 10th and in Transformers on September 30th:

[![](https://substackcdn.com/image/fetch/$s_!JuP8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F62d27714-28aa-4685-899e-65a5daf8e439_3240x1634.png)](https://substackcdn.com/image/fetch/$s_!JuP8!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F62d27714-28aa-4685-899e-65a5daf8e439_3240x1634.png)

We still see the overall, meaningful usage of open language models to be growing rapidly, and this is a one-time adjustment to how the ecosystem is measured. We will continue to monitor it at Interconnects and update our analysis tools to accurately represent what “success” is for a model.

To visualize the timing of this change, I’ve plotted some of the most popular models overall and how their download trajectories have changed in time with these measurement adjustments. The dashed lines indicate the changes to download methodology. There’s a clear bend in the curve, with a 40-50% reduction in downloads per period of time. The deceleration of open language models is expected to be gradual, as usage is spread across many libraries including vLLM, SGLang, Transformers, and more.

[![](https://substackcdn.com/image/fetch/$s_!1ppF!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7b71b228-21df-4331-8f8a-340627a3028e_3060x2024.png)](https://substackcdn.com/image/fetch/$s_!1ppF!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7b71b228-21df-4331-8f8a-340627a3028e_3060x2024.png)

For a more specific modality, we can consider two popular open-weight diffusion models. The Hugging Face download change became the default with [Diffusers](https://github.com/huggingface/diffusers) v0.41.0 (Hugging Face’s popular open-source library for diffusion models) and there’s a clear bend in the curve:

[![](https://substackcdn.com/image/fetch/$s_!bIcD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd41c61f7-3662-4ccf-87ec-b8366535b7e7_3120x1514.png)](https://substackcdn.com/image/fetch/$s_!bIcD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd41c61f7-3662-4ccf-87ec-b8366535b7e7_3120x1514.png)

On the other side of the downloads equation are so-called “local” models, which we count as being any of GGUF, MLX, AWQ, GPTQ, ONNX, LiteRT, ModelOpt/NVFP4. Before 2026, the downloads of these local variants were a rounding error in our analysis (and much messier to track). Local model adoption has been accelerating all year, and we expect December to be a record month.

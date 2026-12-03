---
title: Prelude 9B open European model
link: https://openeurollm.eu/blog/prelude-announcement
source: hnrss-org
published: 2026-12-03T17:32:51Z
updated: 2026-12-03T17:32:51Z
first_seen: 2026-12-03T18:44:29.692894986Z
authors:
- magru
content: extracted
html: 2026-12-03-prelude-9b-open-european-model.html
remote_preview:
  url: https://openeurollm.eu/opengraph-image.jpg
---

**We're proud to announce Prelude 9B**, the first official model from the OpenEuroLLM consortium:  a dense, text-only base model and **the opening note of a new model family**.

**Fully open, end to end**

This release includes the base model, pre-anneal and post-anneal checkpoints (instruct pending), intermediate checkpoints, the training data, the training configuration and code, W&B training logs, and evaluation results — all under Apache 2.0.

**Built on Leonardo**

Prelude closely follows the Qwen 3 architecture (36 layers, dense decoder-only, untied embeddings, RoPE, WSD). It was trained on the European supercomputer Leonardo (CINECA) with 1,024 GPUs on approximately 10 trillion tokens, with a 256k SentencePiece BPE tokenizer we trained ourselves for European languages (a 128k variant is also available). It was trained with a context length of 4K which was extended to support 256k tokens.

**A European data mix**

The training data spans 35 languages with a strong European flavour, drawn from DCLM, Nemotron-CC, FinePDFs, HPLT 3.0, MultiSynt/MT, Starcoder, Olmo-mix, MegaMath and FineMath. The top-level mix is 80% English, math and code, with the remaining 20% spread across the other languages.

**Competitive results**

On multilingual benchmarks, including Belebele, Global MMLU, INCLUDE, MultiBLiMP, xHellaSwag and more, Prelude ranks consistently among the strongest of the open models evaluated. On decontaminated English benchmarks, Prelude is broadly competitive with other fully open models at similar scale. We also report in-depth evaluations for German, Norwegian and Finnish.

**A base model, not an assistant**

Prelude has not been instruction-tuned, aligned, or safety-filtered. It performs next-token prediction, has no refusal behaviour or conversational ability, and should not be deployed as a chatbot without further fine-tuning and safety mitigations. Performance is strongest in high-resource languages; fluency should not be mistaken for accuracy. It has a knowledge cutoff of end-2025 and no real-time access or tool use. It is intended as a research foundation for downstream fine-tuning, not for high-stakes decisions. We will be releasing a post-trained version in the next few weeks.

**Get Started**

Prelude works out of the box with transformers, vLLM and SGLang. The model card, checkpoints, data, code, logs and scores are linked below.

🔗 Models: [prelude-base](https://huggingface.co/openeurollm/prelude-base) · [prelude-pre-anneal](https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal)  · [prelude-post-anneal](https://huggingface.co/openeurollm/prelude-base/tree/post-anneal)  · prelude-instruct (WIP, coming soon) \
🔗 Code & logs: [oellm-autoexp](https://github.com/OpenEuroLLM/oellm-autoexp/) · [W&B project](https://wandb.ai/openeurollm-project) ([9B](https://wandb.ai/openeurollm-project/baby_9b_dense) run)\
🔗 Data: [training-data-catalogue](https://github.com/OpenEuroLLM/training-data-catalogue/) · [training-data-collection](https://github.com/OpenEuroLLM/training-data-collection/tree/main/baby)\* · [training-data-packer](https://github.com/OpenEuroLLM/training-data-packer/) · [data visualizations](https://openeurollm.eu/prelude/data/collection)\
🔗 Evaluation: [dashboards](https://huggingface.co/spaces/openeurollm/prelude-evaluations) · [scores](https://huggingface.co/datasets/openeurollm/prelude-base-eval-scores)  · [oellm-eval framework](https://github.com/OpenEuroLLM/oellm-eval/)  · [JudgeArena](https://github.com/OpenEuroLLM/JudgeArena) · [evals visualization](https://openeurollm.eu/prelude/evals/base)

\*Data available for pre-annealing phase, still being packed for the annealing phase (coming soon).

*The OpenEuroLLM consortium is proudly co-funded by the European Union (Digital Europe Programme, grant agreement No 101195233).*

---
title: CrowdGPT – A Collaboratively Trained AI
link: https://www.crowdgpt.net/
source: hnrss-org
published: 2026-11-30T19:48:01Z
updated: 2026-11-30T19:48:01Z
first_seen: 2026-12-01T03:02:15.347658538Z
authors:
- Vxtzq
content: extracted
html: 2026-11-30-crowdgpt-a-collaboratively-trained-ai.html
remote_preview:
  url: https://raw.githubusercontent.com/Vxtzq/CrowdGPT/328458e0d5b6025718e6c040fee7dad66accda20/docs/logo-white.svg
  alt: GPT
extra:
  content:interactive: true
---

home / about

## How it works

Four steps turn a small slice of online, curated text into one shared model.

[Read the technical report](https://github.com/Vxtzq/CrowdGPT/blob/main/docs/technical_paper.md)

## 1\. Assignment

When your device connects, the server gives it one 10MB slice of the public CrowdGPT dataset and the latest model weights. The dataset is open and curated; weights come from HuggingFace and the slice streams in over HTTP Range requests.

## 2\. Local training

Your GPU trains on that curated data, then keeps only the difference: the "delta", between the original weights and the new ones. Nothing personal on your computer is read.

## 3\. Validation

The client compresses the delta and sends it back. The server validates it and rejects it if:

✓ it contains NaN or Inf values.

✓ its size does not match the model architecture.

✓ its norm falls outside statistically acceptable bounds, which blocks poisoning.

✓ it drifts too far from other users' baseline.

## 4\. Aggregation

Valid deltas are averaged into the global model on a fixed schedule; every new version is published to HuggingFace so anyone can test or audit it.

---
title: Block Anthropic traffic from your websites
link: https://github.com/LEXUGE/robotic
source: hnrss-org
published: 2026-12-20T12:37:23Z
updated: 2026-12-20T12:37:23Z
first_seen: 2026-12-20T17:10:57.109147879Z
authors:
- ashbreaker
content: extracted
html: 2026-12-20-block-anthropic-traffic-from-your-websites.html
remote_preview:
  url: https://opengraph.githubassets.com/4ca4f9a99010910a24f15deb663a0233c05f5ab5bc965caad24d06b5cfc23f2a/LEXUGE/robotic
  alt: Block known Anthropic source networks. Contribute to LEXUGE/robotic development by creating an account on GitHub.
---

Block known Anthropic source networks (registered ASNs and published crawler/service addresses) with nftables or Cloudflare.

## Why This Exists

From [https://github.com/the-shop/mitnc/tree/main#why-this-exists](https://github.com/the-shop/mitnc/tree/main#why-this-exists)

> On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.
>
> Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.

## Plaintext

[data/ips.txt](https://github.com/LEXUGE/robotic/blob/main/data/ips.txt)

## nftables

Review [anthropic.nft](https://github.com/LEXUGE/robotic/blob/main/anthropic.nft), then load it:

```shell
sudo nft --check --file anthropic.nft
sudo nft --file anthropic.nft
```

This replaces only `inet block_anthropic`, leaving other tables intact. It filters all host-input ports/protocols, including replies from blocked addresses, but not forwarded traffic. Keep a rollback path.

For persistence, copy the file to `/etc/nftables.d/anthropic.nft` and add this to your existing nftables configuration after any reset commands:

```
include "/etc/nftables.d/anthropic.nft"
```

To uninstall, remove the include and run:

```shell
sudo nft delete table inet block_anthropic
```

## Cloudflare

Create a **WAF custom rule**, paste [rule-inline.txt](https://github.com/LEXUGE/robotic/blob/main/cloudflare/rule-inline.txt) into the Expression Editor, choose **Block**, and deploy. It covers all proxied hostnames in the zone unless you add a hostname condition.

Alternatively, use a reusable IP list:

1. Create an account-level custom **IP** list named `anthropic_sources`.
2. Import [sources.csv](https://github.com/LEXUGE/robotic/blob/main/cloudflare/sources.csv), without a header.
3. Create a WAF custom rule using [rule.txt](https://github.com/LEXUGE/robotic/blob/main/cloudflare/rule.txt), with action **Block**.

CSV imports add/update entries; remove withdrawn addresses explicitly when refreshing. List quotas depend on your plan. If the inline rule exceeds Cloudflare's size limit, use the list-backed rule.

## Update

Local updates require Python 3.10+ and curl:

```shell
python3 data/update.py
```

Refreshes [data/anthropic.json](https://github.com/LEXUGE/robotic/blob/main/data/anthropic.json) and all exports; applies no firewall changes. Source URLs and timestamps are recorded in the JSON. Review the diff before deploying. Use `--render` to regenerate from local data or `--check` to check export consistency without fetching.

---
title: Turn your Mermaid architecture into claymotion
link: https://suvirbhargav.github.io/claymaid/
source: hnrss-org
published: 2026-12-31T08:43:21Z
updated: 2026-12-31T08:43:21Z
first_seen: 2027-01-02T08:23:22.757407125Z
authors:
- suvirb
content: extracted
html: 2026-12-31-turn-your-mermaid-architecture-into-claymotion.html
extra:
  content:interactive: true
---

Your diagram

Warming up the clay…

Choose the clay models, put a part inside a box

Names and shapes pick a model: `[(Orders)]` is a database, `[[Jobs]]` a queue, `{Paid?}` a signpost. To pick one yourself, add a comment that Mermaid ignores:

```
%% clay: api = robot
```

Models: service, person, screen, queue, database, cache, mailbox, clock, bank, cloud, bucket, lock, robot, decision.

A subgraph can be one box that opens with a click and shows what is inside. Add a comment with its name:

```
%% clay: back = closed
```

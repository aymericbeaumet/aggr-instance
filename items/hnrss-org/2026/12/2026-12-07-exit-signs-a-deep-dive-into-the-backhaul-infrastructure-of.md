---
title: 'Exit Signs: A Deep Dive into the Backhaul Infrastructure of Residential Proxies'
link: https://arxiv.org/abs/2612.07426
source: hnrss-org
published: 2026-12-07T16:26:54Z
updated: 2026-12-07T16:26:54Z
first_seen: 2026-12-07T21:43:23.387920361Z
authors:
- bathory
content: extracted
html: 2026-12-07-exit-signs-a-deep-dive-into-the-backhaul-infrastructure-of.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2612.07426) [HTML (experimental)](https://arxiv.org/html/2612.07426v1)

> Abstract:Demand for inconspicuous IP addresses has fueled the growth of residential proxy (RESIP) providers, which relay customer traffic through end-user devices (exits). Their addresses enable ad fraud, credential stuffing, large-scale scraping, and other abuse. Prior work studied these providers from the customer side or from the exit side. The backhaul infrastructure, the servers through which exits receive and return customer traffic, has received little attention. This leaves network operators who carry this traffic without practical signals to detect exits. We reverse engineer the user-installed exit software of 17 RESIP providers and identify how exits connect to backhaul infrastructure. We observe different strategies: ten providers assign backhaul servers on request, five of them only to authenticated clients, and ten split their backhaul by region. We mimic the behavior of RESIP clients to enumerate backhaul servers and analyze provider-specific X.509 certificates. Over eight months, we identify 3,900 unique backhaul IP addresses, from which we construct a rolling, provider-specific list for detecting exits from network flow data. Applying this list to flow data from a large National Research and Education Network (NREN) reveals exits at about 80% of connected institutional customers. Moreover, flows follow weekly and term-time rhythms, suggesting exits reside mostly on personal devices on campuses. Together with the NREN, we perform a notification campaign towards educational institutions. Responses from 47 of 72 notified institutions show that a user-installed exit does not imply a knowing user: some exits came bundled with third-party software or spread through synchronized browser profiles. This finding raises serious questions about the "user-installed" aspect of RESIP software and casts doubt on claims from providers that they ethically source exits.

|              |                                                                                                                                               |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Comments:    | 17 pages, 7 figures, 5 tables                                                                                                                 |
| Subjects:    | Networking and Internet Architecture (cs.NI); Cryptography and Security (cs.CR)                                                               |
| ACM classes: | C.2.3; K.6.5                                                                                                                                  |
| Cite as:     | [arXiv:2612.07426](https://arxiv.org/abs/2612.07426) \[cs.NI\]                                                                               |
|              | (or [arXiv:2612.07426v1](https://arxiv.org/abs/2612.07426v1) \[cs.NI\] for this version)                                                     |
|              | [https://doi.org/10.48550/arXiv.2612.07426](https://doi.org/10.48550/arXiv.2612.07426)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Etienne Khan \[[view email](https://arxiv.org/show-email/1c8b2ac6/2612.07426)\] \
 **\[v1\]** Fri, 4 Dec 2026 13:03:35 UTC (538 KB)

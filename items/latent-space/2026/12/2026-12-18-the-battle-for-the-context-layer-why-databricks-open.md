---
title: 'The Battle for the Context Layer: Why Databricks Open-Sourced Unity Ontology'
link: https://latent.space/p/databricks-unity-ontology/
source: latent-space
published: 2026-12-18T17:59:00Z
updated: 2026-12-18T17:59:00Z
first_seen: 2026-12-18T19:39:56.170984405Z
authors:
- Richard MacManus
summary: Databricks continues to evolve its ‘Data + AI’ platform by open-sourcing Unity Ontology, the context layer for its Genie enterprise agents.
content: extracted
html: 2026-12-18-the-battle-for-the-context-layer-why-databricks-open.html
remote_preview:
  url: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/4d7aaf9a-f071-4f80-ac60-c5f930ffaecf/context-layers-feature2.png?t=1797615817
extra:
  thumbnail: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/4d7aaf9a-f071-4f80-ac60-c5f930ffaecf/context-layers-feature2.png?t=1797615817
---

Databricks continues to evolve its ‘Data + AI’ platform by open-sourcing Unity Ontology, the context layer for its Genie enterprise agents.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/4d7aaf9a-f071-4f80-ac60-c5f930ffaecf/context-layers-feature2.png?t=1797615652)

This week Databricks announced the open-sourcing of **Unity Ontology, a context layer for data** that was previously known as Genie Ontology. This follows on from last month’s release of [a new version of Genie](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-new-always-genie-autonomous-ai-complex?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), the company’s **“always-on, autonomous agent for enterprise work.”**

Databricks also announced [$4 billion in strategic funding](https://www.databricks.com/company/newsroom/press-releases/databricks-surpasses-8-billion-revenue-run-rate-growing-70-year?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) at a **$236B valuation**. For a company that initially began in the big data era of the 2010s, it has been growing remarkably well in the AI era — it’s surpassed an **$8 billion revenue run-rate**, an increase of more than 70% year-over-year.

Crucially, Databricks says **the latest funding will be used to advance Genie and Unity Ontology**, an indication that Databricks is going all-in on enterprise agents. This is no longer just a data lakes company!

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/a79d8c95-417c-451f-b4bf-d0d928182c8a/image.png?t=1797615707)

*Unity Ontology architecture; diagram by Databricks*

To understand how Genie and Unity Ontology work together, we spoke with Genie product lead, [**Ken Wong**](https://www.linkedin.com/in/kencwong/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv).

## Using Genie and Unity Ontology

When Wong starts every work day, he does **a “vibe check” with his agent.** Because Genie is connected to Databricks’ product usage data and Slack, it will correlate business data with Slack conversations — across both internal channels and external discussions with customers.

“Over the last…let’s call it three months, \[Genie\] has developed this understanding of **how these conversations map to individuals and topics that I care about,”** he explained. “And it'll actually draft up emails and Slacks for me to go ping different groups inside the organization about these different hot topics.”

He joked that Genie is more articulate than him, but more importantly “has a **much more complete view of the business** than I do.”

That wider view is courtesy of Unity Ontology.

Databricks describes Unity Ontology as **“an open, governed context layer** that every business can own.”

On the open sourcing, [Databricks stated](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) that an initial implementation of Unity Ontology has been released **“on** [**a branch in Unity Catalog OSS**](https://github.com/unitycatalog/unitycatalog/tree/ontology?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**,”** the company’s existing governance platform. The two products together “bring data, AI, and enterprise context under one open governance model.”

Also part of the overall package is **Ontology Manager** (the control plane), the **Unity Ontology MCP**, and **various APIs**. Databricks plans to support ontology import and export in formats including RDF, OWL, OKF and Apache Ossie.

## The context layer market

Since that time, Databricks has **become more focused on the context layer**. After noting customer feedback on the initial releases in June, Databricks clearly saw an opportunity for **its software to be a central hub for AI data and agents.** Per [CEO Ali Ghodsi’s tweet this week](https://x.com/alighodsi/status/2133240089346195600?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), that eventually led to the decision to open source the ontology.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/5b2ee1e3-9be1-414d-b9cb-1514c596e7e4/image.png?t=1797615707)

When announcing Unity Ontology, CTO [Zaharia wrote](https://www.linkedin.com/feed/update/urn:li:share:7539000140645445635/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) that “context layers are increasingly the bottleneck for enterprise AI and are **so important that we believe they will need to be open and easily extendable** by every company.”

The fact that Databricks is open-sourcing its context layer is a hint that this is already a competitive market. **Snowflake, Palantir, Microsoft and NVIDIA** offer the closest comparisons to Databricks’ Unity Ontology. Of these, only NVIDIA has also open-sourced its product.

But as the table below shows, the context layer market is broader. [Atlassian’s Teamwork Graph](https://latent.space/p/atlassian/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), for example, focuses on connecting work across apps.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/f5a3113b-74b5-4dde-b69b-76459632ba3e/image.png?t=1797615707)

This market will continue to heat up as the AI era matures. That’s because **as frontier AI models become more and more interchangeable**, it’s not just the harness layer that businesses will want to swap out or customize. It’ll be the context layer, too. Especially since **managing your business data will be a key differentiator in enterprise AI.**

## The Unity Ontology approach to context layers

Of all Databricks’ competitors, the one most associated with [ontologies](https://latent.space/p/ontologies-agentic-systems/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) is **Palantir**. Fundamentally, Palantir aims to build a “[digital twin](https://www.palantir.com/platforms/foundry/digital-twin/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)” of how a business operates. Whereas **Databricks’ Unity Ontology is more like a self-updating knowledge base**, which both Genie and external agents can use.

How Unity Ontology gathers and manages contextual data has similarities to Google’s search engine. Like Google with its PageRank algorithm, **Unity Ontology automatically learns organizational knowledge and ranks its authority**. Rather unimaginatively, Databricks named its system **OntoRank**. Just like its namesake, OntoRank ranks pieces of information based in part on how much they’re referenced and used.

There are differences. When ranking a piece of data, OntoRank takes into account its **organizational context**.

“So we support, natively, concepts like an **organizational hierarchy**,” said Wong, “so that we know not only is this person authoritative because they're heavily referenced, \[but that\] any knowledge derived from their works is authoritative by virtue of their position in the organization.”

Team members can also **manually curate certain types of knowledge** — such as “domains” and “pages.”

## Why use Genie instead of another agent?

Wong described Genie plus the context layer as “sort of **giving me tentacles into the business** that I otherwise wouldn't have.”

But the agent part doesn’t have to be Genie. **Any agent can connect to Unity Ontology via MCP.** That’s part of the reason why Databricks changed the name from Genie Ontology to Unity Ontology, because it “now goes beyond Genie to power agents from any vendor.”

That said, Databricks would obviously prefer you to use Genie. According to Wong, **other agents aren’t as good at reasoning about enterprise data.**

“The current agents that are out there just aren't very good at some of the tasks,” he said.

In Wong’s view, the key to agents' reasoning on business data is **“understanding the translation** between what the user is saying and how that maps to \[how\] the data is packaged and represented inside the system.”

There can also be issues with connecting to data systems inside an organization — authorization, permissions, and so on.

Wong claimed that Genie, on the other hand, reasons about an organization’s data “by **leveraging context and respecting all the governance and data policies** that you have in place.”

So the battle for the context layer in the enterprise is about more than ontologies. It’s also about **how agents can reason with that context.**

That makes open-sourcing its context layer even more strategically smart for Databricks. It may never win the agents battle inside a particular organization (especially competing against the likes of Anthropic and OpenAI). But if Unity Ontology is the context layer, **then Databricks becomes the AI data hub for that organization.**

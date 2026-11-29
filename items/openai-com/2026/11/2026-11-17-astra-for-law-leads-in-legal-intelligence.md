---
title: Astra for Law leads in legal intelligence
link: https://openai.com/index/astra-law-6-2
source: openai-com
published: 2026-11-17T00:00:00Z
updated: 2026-11-17T00:00:00Z
first_seen: 2026-11-17T18:26:16.162530996Z
labels:
- company
summary: Astra for Law ranked first in a launch evaluation spanning 24 areas of law. Every ChatGPT Enterprise customer can now request access.
content: extracted
html: 2026-11-17-astra-for-law-leads-in-legal-intelligence.html
---

Today, we're releasing an updated Astra for Law that is state-of-the-art on Harvey LAB-AA and a top performer on Vals AI’s Legal Research Bench. We are also enabling all ChatGPT Enterprise customers to request access through the Trusted Access Program, including through the API.

Astra for Law is a model configuration of [GPT‑6.2 Astra](https://openai.com/index/introducing-gpt-6-2-astra-sol), our latest, most powerful frontier model. It pairs GPT‑6.2 Astra with an expanded legal search index and instructions for researching a question, weighing the authorities, and writing the answer. Today’s configuration earned full credit on the LAB-AA tests nearly 40% more often than did the runner-up, GPT‑6.2 Astra.

Since we [introduced Astra for Law in September](https://openai.com/index/astra-for-law/) to a small group of firms, including [Cooley](https://openai.com/index/cooley-gopublic/), [Ropes & Gray](https://openai.com/index/ropes-gray-ai-diligence/), and [Sullivan & Cromwell](https://openai.com/index/sullivan-cromwell/), our research team has made rapid innovations to improve its legal reasoning and expand its legal search index by over a third. On [Vals AI’s Legal Research Bench](https://www.vals.ai/benchmarks/legal_research), the share of research answers that passed every check rose from about 46% to 53.8% in less than two months.

As the world grows more complex, lawyers occupy an increasingly important role. They shape nearly every system we rely on: they negotiate the agreements that move commerce, defend people’s rights in courts, and draft the laws we all live by. That’s why we’ve made law a research priority at OpenAI: to put the best intelligence in the hands of the best lawyers.

## First in the Harvey LAB-AA

Harvey’s Legal Agent Benchmark (LAB) tests whether a model can take a legal assignment from start to finish. [LAB-AA](https://artificialanalysis.ai/evaluations/harvey-lab-aa) is Artificial Analysis’s version of that test. It tests the models on 120 assignments developed by Harvey across 24 areas of law – everything from drafting deposition outlines to reviewing commercial leases to strategizing ownership changes in acquisitions. To earn full credit, an answer must meet every requirement of an assignment without hallucinating, i.e., making a material claim that is not supported by the source documents.

Astra for Law ranked first, earning full credit on 20.8% of assignments, ahead of GPT‑6.2 Astra at 15.0% and Muse Wonder Full at 13.1%.

Chart (chart data)
| Label | Model             | ModelDisplay       | Value |
| ----- | ----------------- | ------------------ | ----- |
| 20.8% | Astra for Law     | Astra for Law      | 20.8  |
| 15.0% | GPT-6.2 Astra     | GPT-6.2 Astra      | 15    |
| 13.1% | Muse Wonder Full  | Muse Wonder Full\* | 13.1  |
| 11.1% | GPT-6.2 Sol       | GPT-6.2 Sol        | 11.1  |
| 10.0% | Muse Wonder       | Muse Wonder        | 10    |
| 9.4%  | Grok 4.7          | Grok 4.7           | 9.4   |
| 8.6%  | GPT-6 Astra       | GPT-6 Astra        | 8.6   |
| 7.2%  | Claude Fable 5.2  | Claude Fable 5.2   | 7.2   |
| 6.9%  | GPT-6.1 Sol       | GPT-6.1 Sol        | 6.9   |
| 4.2%  | Claude Opus 5.5   | Claude Opus 5.5    | 4.2   |
| 3.3%  | GPT-6 Luna        | GPT-6 Luna         | 3.3   |
| 2.8%  | Claude Sonnet 5.5 | Claude Sonnet 5.5  | 2.8   |
| 0.6%  | Claude Haiku 5.5  | Claude Haiku 5.5   | 0.6   |
| 0.3%  | GLM-5.3           | GLM-5.3            | 0.3   |

Astra for Law ranked first at 20.8%, earning full credit about **59% more often than Muse Wonder Full**, the highest-scoring non-OpenAI model.

An asterisk indicates no publicly available API.

Source: Artificial Analysis.

Astra for Law also earned that top score with **54% less output per assignment** than the highest-scoring non-OpenAI model in the evaluation, averaging about 64,000 output tokens per assignment, compared with 139,000 for Muse Wonder Full. For legal teams paying by usage, this can mean the difference between staying within budget and blowing through it.

Chart (chart data)
| LabelSide | Model                   | Provider  | LabelDx | LabelDy | OutputTokens | PassRate |
| --------- | ----------------------- | --------- | ------- | ------- | ------------ | -------- |
| right     | Astra for Law (max)     | OpenAI    | 9       | 0       | 64000        | 0.208    |
| left      | GPT-6.2 Astra (max)     | OpenAI    | -5      | -9      | 55000        | 0.15     |
| right     | GPT-6.2 Sol (max)       | OpenAI    | 9       | 0       | 69000        | 0.111    |
| right     | Muse Wonder Full (max)  | Meta      | 9       | 0       | 139000       | 0.131    |
| right     | Muse Wonder (max)       | Meta      | 9       | -9      | 134000       | 0.1      |
| right     | Grok 4.7 (xhigh)        | SpaceXAI  | 9       | 7       | 180000       | 0.094    |
| left      | GPT-6 Astra (max)       | OpenAI    | -9      | 0       | 81000        | 0.086    |
| left      | GPT-6.1 Sol (max)       | OpenAI    | -9      | 0       | 101000       | 0.069    |
| left      | GPT-6 Luna (max)        | OpenAI    | -9      | 0       | 105000       | 0.033    |
| left      | Claude Fable 5.2 (max)  | Anthropic | -9      | 0       | 452000       | 0.072    |
| left      | Claude Opus 5.5 (max)   | Anthropic | -9      | 0       | 351000       | 0.042    |
| left      | Claude Sonnet 5.5 (max) | Anthropic | -9      | -2      | 562000       | 0.028    |
| left      | Claude Haiku 5.5 (max)  | Anthropic | -9      | -10     | 445000       | 0.006    |
| right     | GLM-5.3 (max)           | Z AI      | 9       | -10     | 138000       | 0.003    |

Each dot is a model configuration. Higher means more assignments earned full credit; farther left means fewer output tokens, which include the text a model generates as it reasons and writes. Astra for Law averaged about 64,000 output tokens per assignment and earned full credit on 20.8%, compared with 139,000 and 13.1% for Muse Wonder Full. No configuration shown matched Astra for Law’s score using fewer output tokens.

The dotted line shows the Pareto frontier. Token counts are rounded to the nearest thousand.

Source: Artificial Analysis.

### 95% fewer hallucinations per assignment than Claude Opus 5.5

Hallucinations are unacceptable in legal work. A single invented citation can cost a lawyer a client’s trust, credibility in court, and a reputation built over years. That’s why reducing hallucinations has been a priority for Astra for Law. In Artificial Analysis’s latest LAB-AA comparison, Astra for Law tied (with GPT‑6) for the **lowest rate of material hallucinations:** 0.03 per assignment, compared with 0.59 for Claude Opus 5.5 (the next lowest non-OpenAI model). Notably, Astra for Law's performance on this eval included **zero material hallucinations for tasks that met the all-pass criteria**.

Astra for Law averaged 0.03 material and 0.06 minor hallucinations per assignment. Claude Opus 5.5 averaged 0.59 material and 0.51 minor hallucinations per assignment, about 20 times as many material hallucinations and 8.5 times as many minor ones.

Material errors can mislead readers on substantive points; minor errors are unlikely to affect legal interpretation. Only material errors affect the headline score. Grid-patterned bars indicate no publicly available API.

Source: Artificial Analysis.

Across the same 120 assignments, Artificial Analysis counted hallucinated claims that could mislead a reader on a substantive point. Astra for Law averaged 0.03 such errors per assignment, tied for the lowest rate in the comparison and roughly half the rate for regular GPT‑6.2 Astra (0.06).

Every OpenAI configuration tested had fewer hallucinations than Claude Opus 5.5, the best non-OpenAI result on this measure. Opus 5.5 averaged 0.59 material hallucinations per assignment, about 20 times as many as Astra for Law.

## A top performer on the Vals AI Legal Research Bench

We've made law a research priority at OpenAI, dedicating a team of researchers to accelerate innovation for frontier legal intelligence. One early measure of their progress comes from [Vals AI’s Legal Research Bench](https://www.vals.ai/benchmarks/legal_research), where practicing lawyers set questions about U.S. federal and state law. An answer has to cover every required point and pass the source checks. In September, Astra for Law earned full credit on about 46% of questions. In Vals AI’s November 16 evaluation, it earned full credit on 112 of 208 questions (53.8%), **a gain of about eight percentage points in under two months**. Across all questions, it earned **90.9% of the available points**, including partial credit.

Chart (chart data)
| Category    | Display                          | Highlight | Share |
| ----------- | -------------------------------- | --------- | ----- |
| September   | Astra for Law, September release | false     | 0.46  |
| November 16 | Astra for Law, GPT-6.2           | true      | 0.538 |

In less than two months, the share of legal research questions on which Astra for Law earned full credit rose from about 46% to 53.8%, a gain of about eight percentage points.

Vals AI’s Legal Research Bench. The September release was evaluated in October, and its score is approximate. The latest result is from the November 16, 2026 evaluation.

Source: Vals AI.

Chart (chart data)
| DisplayName         | LabelAbove | Series              | AllPass | DrawOrder | LabelX | LabelY | Weighted |
| ------------------- | ---------- | ------------------- | ------- | --------- | ------ | ------ | -------- |
| Gemini 4 Carbon     | true       | Other public models | 0.558   | 0         | 0.961  | 0.57   | 0.916    |
| Other public models |            | Other public models | 0.553   | 0         |        |        | 0.868    |
| Claude Opus 5       |            | Other public models | 0.553   | 0         | 0.86   | 0.545  | 0.906    |
| Other public models |            | Other public models | 0.553   | 0         |        |        | 0.902    |
| Other public models |            | Other public models | 0.548   | 0         |        |        | 0.91     |
| Other public models |            | Other public models | 0.534   | 0         |        |        | 0.898    |
| Other public models |            | Other public models | 0.505   | 0         |        |        | 0.877    |
| Other public models |            | Other public models | 0.505   | 0         |        |        | 0.804    |
| Other public models |            | Other public models | 0.495   | 0         |        |        | 0.878    |
| Other public models |            | Other public models | 0.49    | 0         |        |        | 0.862    |
| Other public models |            | Other public models | 0.49    | 0         |        |        | 0.877    |
| Other public models |            | Other public models | 0.481   | 0         |        |        | 0.883    |
| Other OpenAI models |            | Other OpenAI models | 0.481   | 1         |        |        | 0.878    |
| Other public models |            | Other public models | 0.481   | 0         |        |        | 0.843    |
| Other public models |            | Other public models | 0.476   | 0         |        |        | 0.861    |
| Other public models |            | Other public models | 0.471   | 0         |        |        | 0.866    |
| Other public models |            | Other public models | 0.471   | 0         |        |        | 0.855    |
| Other public models |            | Other public models | 0.466   | 0         |        |        | 0.879    |
| Other public models |            | Other public models | 0.462   | 0         |        |        | 0.868    |
| Kimi K3             |            | Other public models | 0.462   | 0         | 0.814  | 0.483  | 0.846    |
| Other public models |            | Other public models | 0.462   | 0         |        |        | 0.807    |
| Other public models |            | Other public models | 0.452   | 0         |        |        | 0.863    |
| Other public models |            | Other public models | 0.452   | 0         |        |        | 0.875    |
| Other public models |            | Other public models | 0.452   | 0         |        |        | 0.852    |
| Other public models |            | Other public models | 0.447   | 0         |        |        | 0.86     |
| Other public models |            | Other public models | 0.438   | 0         |        |        | 0.853    |
| Other public models |            | Other public models | 0.438   | 0         |        |        | 0.861    |
| Other public models |            | Other public models | 0.438   | 0         |        |        | 0.848    |
| Other public models |            | Other public models | 0.418   | 0         |        |        | 0.846    |
| Other public models |            | Other public models | 0.418   | 0         |        |        | 0.861    |
| Other public models |            | Other public models | 0.413   | 0         |        |        | 0.845    |
| Other OpenAI models |            | Other OpenAI models | 0.413   | 1         |        |        | 0.851    |
| Other public models |            | Other public models | 0.413   | 0         |        |        | 0.826    |
| Other public models |            | Other public models | 0.409   | 0         |        |        | 0.852    |
| Other public models |            | Other public models | 0.409   | 0         |        |        | 0.838    |
| Other public models |            | Other public models | 0.404   | 0         |        |        | 0.848    |
| Other OpenAI models |            | Other OpenAI models | 0.404   | 1         |        |        | 0.84     |
| GPT-6 Astra         |            | Other OpenAI models | 0.394   | 1         | 0.818  | 0.403  | 0.848    |
| Other public models |            | Other public models | 0.389   | 0         |        |        | 0.875    |
| Other public models |            | Other public models | 0.385   | 0         |        |        | 0.841    |
| Other public models |            | Other public models | 0.385   | 0         |        |        | 0.853    |
| Other public models |            | Other public models | 0.385   | 0         |        |        | 0.86     |
| Other OpenAI models |            | Other OpenAI models | 0.385   | 1         |        |        | 0.843    |
| Other public models |            | Other public models | 0.38    | 0         |        |        | 0.846    |
| Other public models |            | Other public models | 0.38    | 0         |        |        | 0.796    |
| Other public models |            | Other public models | 0.38    | 0         |        |        | 0.844    |
| Other public models |            | Other public models | 0.375   | 0         |        |        | 0.714    |
| Other OpenAI models |            | Other OpenAI models | 0.365   | 1         |        |        | 0.85     |
| Other public models |            | Other public models | 0.361   | 0         |        |        | 0.826    |
| Other public models |            | Other public models | 0.356   | 0         |        |        | 0.845    |
| Other public models |            | Other public models | 0.346   | 0         |        |        | 0.841    |
| Other public models |            | Other public models | 0.341   | 0         |        |        | 0.831    |
| Other public models |            | Other public models | 0.317   | 0         |        |        | 0.853    |
| Other public models |            | Other public models | 0.312   | 0         |        |        | 0.829    |
| Other public models |            | Other public models | 0.308   | 0         |        |        | 0.839    |
| Other public models |            | Other public models | 0.303   | 0         |        |        | 0.812    |
| Other OpenAI models |            | Other OpenAI models | 0.303   | 1         |        |        | 0.793    |
| Other public models |            | Other public models | 0.298   | 0         |        |        | 0.811    |
| Other public models |            | Other public models | 0.288   | 0         |        |        | 0.795    |
| Other public models |            | Other public models | 0.288   | 0         |        |        | 0.801    |
| Other OpenAI models |            | Other OpenAI models | 0.288   | 1         |        |        | 0.792    |
| Other public models |            | Other public models | 0.284   | 0         |        |        | 0.802    |
| Other public models |            | Other public models | 0.279   | 0         |        |        | 0.778    |
| Other OpenAI models |            | Other OpenAI models | 0.26    | 1         |        |        | 0.787    |
| Other public models |            | Other public models | 0.255   | 0         |        |        | 0.789    |
| Other public models |            | Other public models | 0.255   | 0         |        |        | 0.784    |
| Other public models |            | Other public models | 0.25    | 0         |        |        | 0.805    |
| Other public models |            | Other public models | 0.231   | 0         |        |        | 0.807    |
| Other public models |            | Other public models | 0.207   | 0         |        |        | 0.766    |
| Other public models |            | Other public models | 0.183   | 0         |        |        | 0.752    |
| Other public models |            | Other public models | 0.163   | 0         |        |        | 0.75     |
| Other public models |            | Other public models | 0.159   | 0         |        |        | 0.76     |
| Other public models |            | Other public models | 0.159   | 0         |        |        | 0.713    |
| Other public models |            | Other public models | 0.159   | 0         |        |        | 0.747    |
| Other public models |            | Other public models | 0.154   | 0         |        |        | 0.695    |
| Other public models |            | Other public models | 0.154   | 0         |        |        | 0.732    |
| Other public models |            | Other public models | 0.154   | 0         |        |        | 0.68     |
| Other public models |            | Other public models | 0.149   | 0         |        |        | 0.743    |
| Other public models |            | Other public models | 0.139   | 0         |        |        | 0.689    |
| Other public models |            | Other public models | 0.139   | 0         |        |        | 0.651    |
| Other OpenAI models |            | Other OpenAI models | 0.125   | 1         |        |        | 0.673    |
| Other public models |            | Other public models | 0.106   | 0         |        |        | 0.649    |
| Other public models |            | Other public models | 0.106   | 0         |        |        | 0.639    |
| Other public models |            | Other public models | 0.101   | 0         |        |        | 0.701    |
| Other public models |            | Other public models | 0.091   | 0         |        |        | 0.682    |
| Other public models |            | Other public models | 0.091   | 0         |        |        | 0.633    |
| Other OpenAI models |            | Other OpenAI models | 0.062   | 1         |        |        | 0.62     |
| Other public models |            | Other public models | 0.043   | 0         |        |        | 0.587    |
| Other public models |            | Other public models | 0.034   | 0         |        |        | 0.544    |
| Other public models |            | Other public models | 0.029   | 0         |        |        | 0.49     |
| Other public models |            | Other public models | 0.024   | 0         |        |        | 0.623    |
| Other public models |            | Other public models | 0.01    | 0         |        |        | 0.563    |
| Other public models |            | Other public models | 0       | 0         |        |        | 0.646    |
| Astra for Law       |            | Astra for Law       | 0.538   | 2         | 0.949  | 0.37   | 0.909    |

Astra for Law (blue) sits in the small cluster of top performers on Vals AI’s Legal Research Bench.

Weighted scores include partial credit; all-pass rates count answers that passed every check. The chart shows the 94-model launch comparison, with source values shown to one decimal place. Astra for Law uses the final November 16, 2026 evaluation.

Source: Vals AI.

Building Astra for Law as a model configuration lets us stay on the bleeding edge of the frontier, in this case [GPT‑6.2 Astra](https://openai.com/index/introducing-gpt-6-2-astra-sol). On top of this foundation, we iteratively refine Astra for Law’s specific settings and instructions in response to practitioner feedback, teaching it how to reason and write like a seasoned lawyer. We also continuously hone its tools, such as the legal search index. Since September, we’ve grown the index by 34%, adding over 80 million new URLs, including across international jurisdictions such as the **UK, Australia, and Canada**. Today, the updated index spans over 310 million URLs and covers [more than 99.9% of published U.S. precedential case law](https://wiki.free.law/c/courtlistener/help/data-coverage/case-law).

The chart below shows how the model configuration takes advantage of both the speed of frontier innovation and builds on top of that the specific requirements that make it powerful for lawyers. On Harvey’s own Legal Agent Benchmark, GPT‑6 Astra met every requirement on **4.6%** of assignments. GPT‑6.2 Astra **tripled performance,** completing **14.6%** under the same conditions. With the legal configuration, that rose to **16.2%**, completing 11% more questions than GPT‑6.2 Astra.

Chart (chart data)
| Display           | Highlight | Share |
| ----------------- | --------- | ----- |
| GPT-6 Astra       | false     | 0.046 |
| GPT-6.2 Astra     | false     | 0.146 |
| Astra for Law 6.2 | true      | 0.162 |

This chart shows both the rate of development in frontier intelligence, as well as the impact of the model configuration. The full-credit rate more than tripled from GPT‑6 Astra to GPT‑6.2 Astra, then rose another 11% with the legal configuration. This test comes from Harvey’s own Legal Agent Benchmark (LAB), separate from the previously discussed LAB-AA.

Source: Harvey.

## How lawyers are using Astra for Law

The most interesting possibilities for Astra for Law are being shaped by the lawyers who are using it for their day-to-day work. Across law firm customers and OpenAI’s own legal team, early users are building references around their practice, inviting tougher challenges to their arguments, and finding new ways to respond to changing legislation.

For example, early users at OpenAI are using Astra for Law to:

- **Give your argument its strongest opponent.** A common use for Astra for Law is as a sparring partner. A competition lawyer gives it a reading of a statute and asks it to argue the other side, drawing on legislative history, court decisions, and versions of the law in other languages.

- **Find the line between a recommendation and a requirement.** A policy lawyer looking at a proposed oversight bill wanted to know how much power an independent reviewer would have. If the reviewer called for a fix, would the developer have to make it? For questions like these, the lawyer puts a plain-English account of each obligation beside the bill’s exact words, so she can make fast judgment calls about which reading the text supports.

- **Start the first call with outside counsel on the hardest question.** When the business is considering entering an unfamiliar industry, a product lawyer uses Astra for Law to map which rules would apply to the proposed activity. Instead of spending the first call asking for high-level advice, the lawyer can bring outside counsel what’s actually at issue.

- **Turn a stack of policies into a workflow.** A legal program manager used Astra for Law to turn regulatory procedures and company policy into a workflow for colleagues handling incoming cases, enabling them to automate when to ask for more information, when to close the case, and when to escalate it to a lawyer.

- **Build the guide you wish came with the statute.** A competition lawyer paired Astra for Law with ChatGPT’s site-building tools to annotate legislation the team uses regularly. A colleague reading a provision can hover over a term for its definition, follow a link to the materials that explain it, and see what the team advised the last time that provision came up.

## Bring Astra for Law to your practice

Starting today, every ChatGPT Enterprise customer can request Astra for Law through the Trusted Access Program in the admin console. If your team already has access, select `gpt-6.2-astra-law` in ChatGPT. Customers can also request API access to build Astra for Law into their own tools [using this form](https://openai.com/business/contact-sales-legal/).

The legal profession is at an inflection point. As technology changes what businesses can do and the world becomes increasingly complex and interconnected, lawyers have an unprecedented opportunity to shape how we make sense of the moment, not just for the businesses they advise but for all of us who live by the rules they help write.

We believe the best lawyers, equipped with the best intelligence, can meet that moment. We’re only at the beginning. We can’t wait to see where you take the profession.

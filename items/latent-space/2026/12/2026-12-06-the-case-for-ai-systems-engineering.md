---
title: The Case for AI Systems Engineering
link: https://latent.space/p/aisys/
source: latent-space
published: 2026-12-06T21:52:58Z
updated: 2026-12-06T21:52:58Z
first_seen: 2026-12-07T00:05:35.715404576Z
authors:
- swyx .ai
summary: A systems thinking approach to AI Engineering
content: extracted
html: 2026-12-06-the-case-for-ai-systems-engineering.html
remote_preview:
  url: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/d371f672-a7d9-45f1-995c-b893322d8e52/image.png?t=1796589219
extra:
  thumbnail: https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/d371f672-a7d9-45f1-995c-b893322d8e52/image.png?t=1796589219
---

[← The reading room](https://latent.space/articles/) Latent Space

A systems thinking approach to AI Engineering

On this page

- Software engineering is [solved](https://www.youtube.com/watch?v=kspZP5BgkEU&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)! Or it’s [not](https://x.com/swyx/status/2125371136943022423?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)!

- Try my skill! It’ll change your life!

- Here’s our new personal agent! It’s done with taste!

- Introducing our {NEW\_MODEL}! The numbers went up!

A lot of social-media-driven hyperbole seeking adoption and validation, that nevertheless tracks real progress. At the same time, as [Satya noted in our pod](https://latent.space/p/satya-2026/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), **where is the impact?**

**If you’re so much more productive, why isn’t it showing up?**

Great for them, but for the broader world, **CFOs can’t show ROI on exploding AI spend**, and Goldman Sachs and the Federal Reserve estimate [AI lifting GDP by just 0.1%](https://www.gspublishing.com/content/research/en/reports/2026/08/11/6b2c5efe-d675-4fa8-be17-f6fb52ab74d6.html?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) in 2026.

The common answer is some kind of hot [poteto](https://www.youtube.com/watch?v=O_zcc6Xl12g&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) blame game — “everyone is a [product engineer](https://www.youtube.com/watch?v=_fHTqOs5wQA&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) now”, or [taste](https://latent.space/p/figma/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) is the bottleneck, [understanding](https://www.youtube.com/watch?v=WkBPX-oDMnA&t=11s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) is the bottleneck, or [ambition](https://www.youtube.com/watch?v=bFcob2p6u3A&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) is the bottleneck, or, if you’re feeling particularly spicy, “[LLMs and RLHF were a mistake](https://latent.space/p/jev/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)”. It’s vibes based, which is authentic and truthful, but anecdotal, unscientific, and unserious. I would consider our field a failure if the only thing we do at AIEs is point fingers at {strawman of the day}.

## The Four Bounds

Real “engineers” and “architects” think that what we do is sloppy by comparison. You need only look at [some awesome engineering stories](https://github.com/swyxio/swyxdotio/issues/651?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) to remind yourself what the best engineering does: identify and break through constraints.

Per [Amdahl’s Law](https://en.wikipedia.org/wiki/Amdahl%27s_law?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), whatever you are currently bottlenecked by is the thing that actually limits how well you can scale and grow. In classic software engineering, you typically pendulum between two “bounds” - at any given point in time you are either [CPU bound](https://en.wikipedia.org/wiki/CPU-bound?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) (processing within your system) or [I/O bound](https://en.wikipedia.org/wiki/I/O_bound?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) (waiting for data transfer in/out of your system). I find a system of “**bounds**” a useful simple mental model for quickly identifying what is holding you back.

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d371f672-a7d9-45f1-995c-b893322d8e52/image.png?t=1796589015)

For AI Engineering, I focused on the question “when I feel that I can’t use AI to do something today, what is the reason?” I sketched out four bounds:

- **Intelligence-bound**: Models not smart enough to do a task, regardless of budget. “*Even if I gave it everything it needed, could it figure it out*?”

  - With models now [proving Riemann](https://latent.space/p/ainews-riemann-hypothesis-proved-twice-independently/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), increasingly untrue

  - A subset of this is open-model-intelligence, which is important for the many customers for whom this is non-negotiable or very very strategic, like [agent labs](https://latent.space/p/agent-labs/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)
- **Efficiency-bound**: It is too expensive to do a task within a realistic budget

  - Cost can be time OR money (single agent: task cost, multi agent: tokens)

  - **Model routing** and **posttraining** open models are a very

  - I considered introducing a “**reliability-bound**” - aka “I don’t use AI because it is not reliable enough” - but this also reduces to an efficiency problem - often you can throw more agents at a problem to increase reliability, which increases cost, and then you can eval/posttrain to make more efficient.
- **Context-bound**: agent isn’t given what it needs to do a task under any budget

  - Org-wide: RAG, knowledge graph, context layer

  - Personal: Memory, Continual Learning
- **Throughput-bound**: agent isn’t given enough compute/infra to do ALL tasks within a realistic budget

  - If running owned models, this is often a GPU-bound, if using closed models, then you are rate-limit-bound

  - But also [memory](https://latent.space/p/valuemule/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) and CPU sandboxing are infra bounds

  - Usually a multitenant issue, but also burstiness is useful

  - Cerebras, Groq, [Etched](https://latent.space/p/ainews-sonnet-5-today-and-fable-5/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), [Taalas](https://latent.space/p/ainews-amd-buys-taalas/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), [Jalapeno](https://latent.space/p/ainews-hot-chips-openais-jalapeno/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) and [other custom asics](https://latent.space/p/ainews-the-custom-asic-thesis/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) are solving tok/s throughput bounds

In theory if your agent isn’t doing what you want, AI Engineers should be able to track it down to one of these, and use the standard toolkit of solutions to problem solve; or make new solutions.

These are four constraints, so I originally called this my “AI Theory of Constraints”… until I researched the real Theory of Constraints.

## Theory of Constraints applied to AI

1. ***Identify*** the system's constraint(s).

2. Decide how to ***exploit*** the system's constraint(s).

3. ***Subordinate*** everything else to the above decision.

4. ***Elevate*** the system's constraint(s).

5. *Repeat & prevent* ***inertia*** (*once elevated, the* [*constraint is broken*](https://en.wikipedia.org/wiki/Theory_of_constraints?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv#Breaking_a_constraint)*).*

He illustrates his concepts through a fictional factory robot automation story, but his [Drum-Buffer-Rope](https://www.allaboutlean.com/drum-buffer-rope/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) story echoes a lot of things that we have heard from larger software factories like [Uber’s merge queue problem](https://www.youtube.com/watch?v=hX140a5klW0&t=11s&pp=0gcJCagIAYcqIYzv&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) and our popular Code Review piece:

The other useful thing that **Goldratt** points out is that most constraints in real life aren't physical “[speed of light](https://latent.space/p/nvidia-brev-dynamo/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)” type constraints — they're *policy* (org charts, batching rules, rituals, role handoffs) constraints, which is often why our engineering advice often veers nontechnical/sociotechnical.

Most people think about underutilization problems when it comes to Theory of Constraints, and bottleneck theory does apply there, but there are subtle OVER-utilization problems that create underutilization problems:

- [**Little’s Law**](https://en.wikipedia.org/wiki/Little%27s_law?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)**:** If throughput is capped at the bottleneck and AI floods WIP (PRs, prototypes, branches), cycle time doesn’t shrink — it explodes.

- [**Kingman’s Formula**](https://en.wikipedia.org/wiki/Kingman%27s_formula?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) shows that cycle time grows **non-linearly** as utilization approaches 100%, *multiplied by variance*… the exact thing that LLMs give us, particularly on longer and longer horizon tasks.

- [**Russell Ackoff**](https://systemsthinkingalliance.org/challenge-assumptions-ackoffs-dissolve-problems/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) distinguished *solving* a problem inside the existing system from **dissolving** it by redesigning the system so the constraint ceases to exist. (*"The righter we do the wrong thing, the wronger we become."*)

Elon applies ToC’s out of order, but roughly in the 5 steps:

and a humans-management version of this is Andy Grove’s High Output Management:

## Systems Thinking applied to AI Engineering

While Theory of Constraints introduced basic examples of [Buffers](https://en.wikipedia.org/wiki/Theory_of_constraints?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv#Buffers) and [Feedback](https://en.wikipedia.org/wiki/Theory_of_constraints?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv#Operations), the more modern, “world model” version of Theory of Constraints is called [Systems Thinking](https://en.wikipedia.org/wiki/Systems_thinking?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), a field often credited to **Donella Meadows**, who first wrote [Thinking in Systems](https://en.wikipedia.org/wiki/Thinking_In_Systems%3A_A_Primer?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), the most famous of which are her [Twelve Leverage Points](https://donellameadows.org/archives/leverage-points-places-to-intervene-in-a-system/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv):

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3ddf8204-32a2-449d-ac98-18f26f681622/image.png?t=1796592015)

###  PLACES TO INTERVENE IN A SYSTEM

(in increasing order of effectiveness)

12. Constants, parameters, numbers (such as subsidies, taxes, standards).\
11\. The sizes of buffers and other stabilizing stocks, relative to their flows.\
10\. The structure of material stocks and flows (such as transport networks, population age structures).\
9\. The lengths of delays, relative to the rate of system change.\
8\. The strength of negative feedback loops, relative to the impacts they are trying to correct against.\
7\. The gain around driving positive feedback loops.\
6\. The structure of information flows (who does and does not have access to information).\
5\. The rules of the system (such as incentives, punishments, constraints).\
4\. The power to add, change, evolve, or self-organize system structure.\
3\. The goals of the system.\
2\. The mindset or paradigm out of which the system — its goals, structure, rules, delays, parameters — arises.\
1\. The power to transcend paradigms.

With basic concepts of **parameters, stocks, delays, flows, feedback**, and so forth laid out:

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0257b42a-87a2-46aa-80f8-8f9583cf7db2/State-of-the-System-Diagram_Leverage-Points-300x167.png?t=1796592287)

Which have been later grouped by four main groups:

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/a18e0233-7fb5-4a30-8cc4-5d3c52859041/image.png?t=1796592214)

These points bear a closer reading than we can afford in this post, but the basic idea is that spending your time at a lower point of leverage (eg, tweaking reasoning efforts, or skills, or harnesses) can be far lower ROI than tweaking higher steps like:

- **Missing Information Flows and Feedback Loops** (items 6-8): Meadows’ most famous anecdote: identical Dutch homes used 30% less electricity simply because the electric meter was mounted in the front hallway instead of the dark basement. No rules changed, no prices changed — just putting feedback right where the decision happens.

  - In other words, **giving agents, or humans, access to their own performance/production/build/token efficiency logs** is often effective enough to have them improve themselves
- **Self-Organization** (Items 1-4): the ability to change goals, structures, and paradigms is immensely powerful - we have argued in our [OpenClaw, Pi](https://latent.space/p/ainews-ai-vs-saas-the-unreasonable/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), [Omnigent](https://latent.space/p/databricks/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), [Exo](https://www.youtube.com/watch?v=5lFD-34dhqE&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), and [Metaharness](https://latent.space/p/ainews-its-meta-harness-summer/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) coverage that harnesses that can write their own code and call themselves and [Autoresearch toward a goal, and yet change goals when needed](https://latent.space/p/loopcraft/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv), are much more powerful than static workflows.

## AI Systems vs ML Systems

In the way that AI Engineer was first conceived as a complement to the ML Engineer in 2023, I am now also pitching **AI Systems Engineering** in contrast to ML Systems Engineering. If [MLSys](https://mlsys.org/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) is successful as the name for a conference and [community](https://mlsys.stanford.edu/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) for very technical model-level engineering concepts — then perhaps AI Systems Engineering applies systems thinking and process engineering concepts to the design and management of AI Engineering systems itself. My hope is that this kicks off discussions in a positive direction toward more useful frameworks for objective engineering, and away from "just vibes”.

Thanks for reading

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)

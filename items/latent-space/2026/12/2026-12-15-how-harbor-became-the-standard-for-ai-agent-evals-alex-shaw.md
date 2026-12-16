---
title: How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest
link: https://latent.space/p/harbor/
source: latent-space
published: 2026-12-15T21:51:03Z
updated: 2026-12-15T21:51:03Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- Latent.Space
summary: How did the team behind Terminal-Bench end up building the standard for AI agent evals? When we went to a Harbor meetup in February, it was standing room only. At NeurIPS, Xiangning Lin, a Har...
content: extracted
html: 2026-12-15-how-harbor-became-the-standard-for-ai-agent-evals-alex-shaw.html
remote_preview:
  url: https://i.ytimg.com/vi/RCHv_id4yJU/maxresdefault.jpg
extra:
  audio_type: audio/mpeg
  audio_url: https://podcasts.beehiiv.com/3967c1f2-cb97-4eb0-a5c0-21a1d2579408/01a15fdf-0e93-7e1a-880d-d73752a1f915/01a27bac-5d03-7344-8dac-17249e984ae7/01a27bac-5e91-70a5-bd42-d000ccc2c313.mp3
  duration_seconds: 3395
  thumbnail: https://i.ytimg.com/vi/RCHv_id4yJU/maxresdefault.jpg
---

**How did the team behind Terminal-Bench end up building the standard for AI agent evals?**

When we went to a Harbor meetup in February, it was standing room only. At NeurIPS, [Xiangning Lin](https://x.com/Rosierosiiiie/status/2132277375010533646), a Harbor Index contributor, pointed out that university labs were using the same tools as the frontier labs to build their own benchmarks.

[Alex Shaw (@alexgshaw)](https://x.com/alexgshaw), cofounder of Manifest, the company behind Harbor, is back on the pod. He walks us through a Harbor task, from the sandbox where an agent does the work to the verifier that decides whether it passes. Our favorite failure mode came when the team asked an agent to cheat. It solved the task honestly, then pretended to cheat to satisfy the instruction.

If you can, [watch the annotated episode on YouTube](https://youtu.be/RCHv_id4yJU) to follow the live Harbor Hub demo and see the task Alex walks through.

Since we recorded, Alex and his cofounders Ryan Marten and Andy Konwinski have [announced Manifest](https://x.com/alexgshaw/status/2132898562648539598)’s $60M seed round and opened Harbor Hub to everyone. Alex put Harbor at 500 trillion tokens a week during the interview. By launch, his estimate had passed 600 trillion.

**In this episode**

- From one model call and a diff on SWE-bench to a whole computer on Terminal-Bench

- How to run hundreds of isolated trials in parallel

- What changes when the user in your eval is another model?

- A live walkthrough of a math task in Harbor Hub

- How to catch an agent reward hacking the reward hacking check

- Turning “this sucks” into a rubric the next agent can use

- Xiangning Lin’s $3K–$10K estimate for a single high-quality eval task

- How to stop an expensive eval early when a model is losing

- What $400M a week in token spend measures and when to start post-training

Thanks to Atlassian for sponsoring this episode. Track what your coding agents did and why in [Jira](https://jira.dev).

**Disclosure** — swyx is an angel investor in Manifest.

**Show notes**

- [Alex Shaw (@alexgshaw)](https://x.com/alexgshaw)

- > Manifest and Harbor Hub launch
  >
  > [@alexgshaw on X](https://x.com/alexgshaw/status/2132898562648539598)

- > Xiangning Lin’s NeurIPS takeaways
  >
  > [@Rosierosiiiie on X](https://x.com/Rosierosiiiie/status/2132277375010533646)

- [Harbor documentation](https://docs.harborframework.com/)

- [Harbor Hub](https://hub.harborframework.com/)

- [Our earlier Terminal-Bench episode](https://youtu.be/rTuU8FUlIvY)

**Chapters**

[00:00](https://youtu.be/RCHv_id4yJU?t=0) How Harbor became the standard for agent evals

[00:37](https://youtu.be/RCHv_id4yJU?t=37) Manifest

[01:20](https://youtu.be/RCHv_id4yJU?t=80) Evals 301

[01:40](https://youtu.be/RCHv_id4yJU?t=100) Jira by Atlassian

[02:33](https://youtu.be/RCHv_id4yJU?t=153) Alex Shaw introduces Manifest

[03:43](https://youtu.be/RCHv_id4yJU?t=223) Harbor takes off

[04:24](https://youtu.be/RCHv_id4yJU?t=264) From SWE-bench patches to terminal agents

[06:46](https://youtu.be/RCHv_id4yJU?t=406) Inside a Harbor task

[11:08](https://youtu.be/RCHv_id4yJU?t=668) Why Terminal-Bench keeps getting harder

[16:30](https://youtu.be/RCHv_id4yJU?t=990) A math task in Harbor Hub

[20:30](https://youtu.be/RCHv_id4yJU?t=1230) Testing the grader by asking agents to cheat

[26:00](https://youtu.be/RCHv_id4yJU?t=1560) Turning taste into a writing rubric

[31:00](https://youtu.be/RCHv_id4yJU?t=1860) How teams use evals to build software

[34:36](https://youtu.be/RCHv_id4yJU?t=2076) Sharing tasks and comparing runs in Harbor Hub

[39:39](https://youtu.be/RCHv_id4yJU?t=2379) What makes a good eval task?

[42:59](https://youtu.be/RCHv_id4yJU?t=2579) Picking a model without running every combination

[45:30](https://youtu.be/RCHv_id4yJU?t=2730) Who Manifest is hiring

[49:00](https://youtu.be/RCHv_id4yJU?t=2940) How the founders met

[53:22](https://youtu.be/RCHv_id4yJU?t=3202) Disclosure — swyx invested in Manifest

[54:14](https://youtu.be/RCHv_id4yJU?t=3254) 500T tokens a week at recording, 600T+ at launch

[55:13](https://youtu.be/RCHv_id4yJU?t=3313) When to post-train

Thanks for reading

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)

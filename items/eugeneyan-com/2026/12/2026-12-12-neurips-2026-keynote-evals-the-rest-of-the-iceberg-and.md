---
title: 'NeurIPS 2026 Keynote - Evals: The Rest of the Iceberg and Horizons to Explore'
link: https://eugeneyan.com/speaking/neurips-2026
source: eugeneyan-com
published: 2026-12-12T00:00:00Z
updated: 2026-12-12T00:00:00Z
first_seen: 2026-12-14T05:33:32.626430465Z
summary: The nuance behind an aggregated eval score, and where evals go next.
content: extracted
html: 2026-12-12-neurips-2026-keynote-evals-the-rest-of-the-iceberg-and.html
remote_preview:
  url: https://eugeneyan.com/assets/og_image/judge-2026.jpg
---

I was invited to give the keynote at the NeurIPS workshop on evals ([JUDGe](https://judge2026.github.io/)). My talk focused on the challenges I see in today’s evals and how to address them, followed by five open questions and future directions for evals. Here are the slides for my talk.

![Title slide: Evals: The rest of the iceberg and horizons to explore, by Eugene Yan of Anthropic, at NeurIPS 2026](https://eugeneyan.com/img/judge-2026-01_hu_264796a1eb939851.webp)

Today, we’re mostly focus on the single, aggregated score for an eval. I think that’s insufficient and just the tip of the iceberg. In this talk, I’d like to cover the rest of the iceberg, as well as some horizons to explore.

To see where evals need to go, let’s start with how far models have come.

![Models can do days of work, doubling about every 3.5 months: a chart of the 50% time horizon by model release date, adapted from METR](https://eugeneyan.com/img/judge-2026-02_hu_867c484aff3d68a1.webp)

We’ve come a long way—the work that models do is now both broader and longer.

It’s broader in the kinds of tasks. \[Ask the audience\] Who here remembers MMLU? Back then, we gave models multiple choiced questions and matched their answers on the options A, B, C, D. There were all sorts of janky results where different prompt templates would significantly change the scores and model rankings. Then last year, we were mostly focused on code and math and finance which was more straightforward to verify. This year, it’s knowledge work, computer use, and agentic workflows. Who knows what 2027 will bring?

The work that models do is also longer. From [METR time horizon plots](https://metr.org/blog/2026-11-20-q4-2026-capability-update/), we see TH1.1 exceeding 16 hours. And when we split out the verifiable tasks—that’s TimeHorizon2—models get close to 30 hours. And on MirrorCode, they hit 130 hours which is more than five days. And this doubles about every 3.5 months.

The point is that the work is far more flexible, more autonomous, and runs for longer, so it’s harder to evaluate. Yet we still sum it up in one number.

![Most users see one number, but there’s a lot underneath: an iceberg with a 72% average pass rate above the water, and grader errors, reliability, infra errors, multi-turn, contamination, cost, and saturation below it](https://eugeneyan.com/img/judge-2026-03_hu_7ff78534bef89cf8.webp)

Whenever a new model drops, most people just look at the table of results. You’re likely familiar with the table format: The rows are evals, the columns are models (and the launched model is left most with the highest results), and each cell is a number, usually at max effort. Increasingly, we also see effort curves that show the trade-off between cost and performance. What’s an effort curve? In a nutshell, we have the performance on the y-axis, and token-cost on the x-axis. What most people look for is higher performance at lower cost, where up and to the left is better.

I think this is okay for a quick comparison, but it hides a lot of nuance on the eval. For example, most evals have grader errors which makes the eval noisy. Also, are the evals reliable, where we get similar result if we run them again? And how did infra errors, such as timeouts or resource limits, affect the score? And there’s more, such as multi-turn, cost, etc. That’s what this talk is about: the rest of the iceberg.

![What we’ll cover: first, the current state of evals and challenges, then open questions and future directions](https://eugeneyan.com/img/judge-2026-04_hu_2df5aa9fdff94096.webp)

The talk is roughly split into two sections. The first is the current state of evals, the challenges I see, and a few suggestions on how to address them.

The second section is a bit broader and zooms out. What are the big gaps that we don’t have direct tactical fixes for? What are we not measuring?

## Current state of evals and challenges

![Section 1: Current state of evals and challenges, and suggestions on how to address them](https://eugeneyan.com/img/judge-2026-05_hu_8772c1d2986540eb.webp)

Let’s start with the first section, the current state of evals.

![Challenges and gaps in today’s evals: construct validity, internal validity, external validity, reliability, and sensible curves](https://eugeneyan.com/img/judge-2026-06_hu_e2a7df16f7dbbb7d.webp)

I think there are five broad challenges. The top row asks if the score is valid, which covers construct validity, internal validity, and external validity. The bottom row asks if the score is steady and makes sense, which covers reliability and sensible model and effort curves.

![Construct validity: graders fail good work and pass bad work. On the left, a Terminal-Bench 4.0 rebuild lifts the pass rate from 63% to 89%. On the right, an AutomationBench check that only looks for a 3 and a 4](https://eugeneyan.com/img/judge-2026-07_hu_3a1211c1802c025d.webp)

First, construct validity: Does the score reflect what we’re trying to measure? Our graders can undermine it, because they can fail good work and pass bad work.

On the left is an example for false negatives. On Terminal-Bench 4, the pass rate on the original tasks was 63%. [One team rebuilt it](https://preferencemodel.com/blog/terminal-bench-4-is-saturated/) with the requirements spelled out, and the same model got 89%. Similarly, I’ve gone into dozens of model traces where choices I think are reasonable (nesting a schema, building a new class or extending one) were marked against the model. And some tasks just can’t be passed, because a starter file can’t be loaded or the answer key is wrong.

On the right is an example of false positives, where bad work passes because the check only looks for an expected point. One AutomationBench task asks the agent to email the counts of ready and not-ready audit items. The slide shows a simplified snippet of [the check](https://github.com/zapier/AutomationBench/blob/4a8e106/automationbench/domains/finance/tasks.py#L15581-L15592), where ready expects a 3 and not-ready expects a 4. \[Ask the audience\] What could go wrong? The 3 and the 4 could be swapped and we wouldn’t know. Or any date, number, or ID with those digits would pass.

As models get better, grader errors become a growing share of the failures that are left. When scores are at 70 to 80%, I think a large share of the remaining failures, maybe even the majority, are grader or other eval errors.

My tip for false negatives is to really look at the failures yourself. Have a model walk you through them, and come to your own judgment on whether they’re true failures. For false positives, be adversarial and try to reward hack the eval. Test known-bad outputs, such as an agent that does nothing or an agent that’s prompted to try to cheat. Do any of them pass, and how? Also, sample transcripts for reward hacking.

![Construct validity: LLM judges are hard to align and keep aligned. One web agent on 300 tasks gets 71.8% from a GPT-4o judge, 61.3% from human graders, and 58.3% from an o4-mini judge](https://eugeneyan.com/img/judge-2026-08_hu_95abb0ab8bc3a1ac.webp)

LLM judges can also be hard to align. This makes sense, because we often have LLM judges grade subjective tasks. And we know that even if we had expert humans grade these tasks, their inter-rater agreement wouldn’t be perfect.

This is an example from an [eval](https://arxiv.org/pdf/2504.01382) that tests web agents on 300 realistic tasks across 136 real websites, like browsing used Mercedes cars from 2004 to 2012, sorted by highest price. Human graders gave one agent a 61.3% success rate. A GPT-4o judge (Aug 2024) gave it 71.8%. Migrate to an o4-mini judge (Apr 2025) and the score drops 13.5 points to 58.3%. From this example, we see that there’s quite a bit of work each time we update the judge model, which we have to do because the previous one gets deprecated. This makes judges hard to maintain.

Why the gap? GPT-4o is lenient and passes more bad work, while o4-mini is stricter and fails more good work. The task is also challenging to judge. There’s no answer key and the website may change day by day, so the judge has to work out the requirements.

A few tips here. Provide gold references if possible. Pin the judge whenever we report scores. And retest and realign as previous judge models get deprecated.

![Internal validity: infrastructure can fail quietly and lower scores. Resource limits cost 6 points on Terminal-Bench 2.0 compared to no limits](https://eugeneyan.com/img/judge-2026-09_hu_3fb298264266810c.webp)

Next is internal validity: Did the model cause the score difference, or was it something else beyond its control?

Here’s an example where infra affected the score. With the same model, harness, and tasks, a run with strict CPU and memory limits [scored 6 points lower](https://www.anthropic.com/engineering/infrastructure-noise) on Terminal-Bench 2. This happens because tight resource limits can block heavier approaches, like installing large libraries. On one task, the container ran out of memory while installing pandas and scikit-learn, before the model wrote any solution code.

The open question here is whether timeouts and non-model failures should count. I don’t know. My preference is to solely measure the model’s capability, and drop tasks where such infra errors led to incomplete tasks. Nonetheless, I can understand the view that the model should learn to be frugal or to avoid such infra errors, and thus these errors should count towards model failures. Overall, I don’t have a strong view, and would love to discuss with the room how y’all evaluate such issues now.

![External validity: evals can penalize models that go the extra mile. The scope penalty means more effort but a lower score, and the verification tax means care only pays off in the tail](https://eugeneyan.com/img/judge-2026-10_hu_10357b4253c8355c.webp)

Next is external validity: Does the benchmark result carry over to real-world usage? Here are two issues I see in some evals that are not often discussed.

Let’s start with scope penalty. I’m increasingly seeing evals, especially coding evals, penalize models on scope. You can sometimes see this on the effort curve where the model scores lower at higher effort. [Anthropic](https://www-cdn.anthropic.com/b514064af1408018e64b1ad24e7d5e75850b4ffd/Claude%20Opus%205%20System%20Card.pdf) and [Cognition](https://x.com/cl571128/status/2080783750456311836) both dug into this for Opus 5 on FrontierCode 1.1. At higher effort, the model changed more than it was asked to, and was penalized even when the changes were high quality or helpful.

There’s some nuance here: In one task, low effort changed a single character, while higher effort refactored surrounding code. I love how the first change is so precise, and I think that should be marked as a pass. Nonetheless, I’m also sympathetic to marking the higher effort refactoring as a pass, as in the real world, we often want refactoring or other edits that improve the codebase. Cognition also saw “surprisingly reasonable solutions” fail, and [loosened the scope checks in version 2.0](https://cognition.com/blog/frontier-code-2.0).

Then there’s the verification tax. Let’s say 80% of a benchmark’s tasks are typical and the rest are hard. A model that does minimal checks passes the typical tasks, but never the hard ones. A careful model passes the same typical tasks at 2x the cost, because it plans more upfront and verifies more. But in the tail, it also passes half of the hard tasks. In aggregate, it’s 80% at 1x the cost vs. 90% at 2x.

An enterprise admin might say the first model is good ROI, and not allow the second model which is twice as expensive. I think this is a mistake. I’d pay 2x or even 3x for a model that passes 95% of the time—and more for one that passes 99% of the time—because the 10 to 20% of tasks that fail take a lot of human time and effort.

In the best case, the model tells you the tasks couldn’t be done, so you can focus your attention here. But we know that because these are the tasks that the model isn’t able to do, they’re going to be exceptionally difficult and thus take far more time than typical tasks. In the worst case, everything looks complete, and you have to keep auditing to find what’s actually not done, or done incorrectly. this makes real-world deployment and full delegation really hard.

The open question is how we evaluate and reward models that show care and go the extra mile, even if they make out-of-scope changes or cost a bit more. Do we want to evaluate models as precise instruction followers, with narrow scope and basic verification? Or as collaborators that go the extra mile, and verify and check the work thoroughly?

![External validity: most evals test one shot, collaborators work in turns. A single complete prompt next to the same request spread over several turns. Laban et al. found a 39% lower score on average](https://eugeneyan.com/img/judge-2026-11_hu_84cd5bb65f39adf9.webp)

The other big gap in external validity is that most of our evals test one shot. Pull up the input prompt on some evals and it’s 20 to 30 lines, sometimes more. \[Ask the audience\] Please raise your hands if your input prompt to a model is more than 10 sentences.

I know right? Having an input prompt that’s fully spec-ed out, with all the requirements and contraints and design, is quite rare for the first prompt.

When we collaborate with colleagues or models, it’s usually over multiple turns. We start with some initial idea, and through discussions and brainstorming, refine on the idea, gather more data and do more analysis, change our minds, etc. The process is exploratory and collaborative. That has its own challenges. Requests are ambiguous, you change your mind halfway, instructions conflict, or you come back with a question.

[Laban et al.](https://arxiv.org/abs/2505.06120) sent the same request piece by piece in simulated conversations, and models scored 39% lower on average. Most of this isn’t a loss of ability but unreliability, where the same task goes well in one run and badly in the next. The likely cause is that models answer before they have all the details, then stick with that wrong answer.

To test for this, break instructions into several turns, add a simulated user, and hold back details to see [if the model asks the right questions](https://arxiv.org/abs/2603.26233).

![Reliability: run-to-run noise can be larger than expected. LiveMCPBench run 23 times with the same agent, judge, and 95 tasks: the best run scored 76.8% and the worst 57.9%](https://eugeneyan.com/img/judge-2026-12_hu_7fe07d7f2bb677c5.webp)

Next is reliability: Do we get the same result if we run the eval multiple times?

Here’s an example from LiveMCPBench, a tool-use eval. [This study](https://arxiv.org/pdf/2607.02577) ran its 95 tasks 23 times, with the same agent and judge. We’d expect the scores to be quite similar, and small prompt changes shouldn’t move them much. Well, the best run scored 77% and the worst scored 58%.

Imagine you’re a developer building tools or a harness for MCPs. You run the eval once and get 77%. You’re pleased with the result, and try to improve by tweaking the harness or tool descriptions, and run it again. You get 58%. Thus, you revert your changes. Well, the score decrease might not be caused by your changes; it may just be the inherent noise in the eval.

Why is the gap so large? As tasks get more open-ended and longer horizon, the agent can take a different trajectory each time. The judge may also flip its verdict on borderline cases. And in this study, every time the judge grades a trajectory, it rewrites the rubric from scratch based on the task text, so the rubric may be stricter on some runs than others.

Thus, try to run your evals multiple times to check how well the scores agree, and to rule out the infra confounders we saw in internal validity. Also, report confidence intervals, so we see how wide the spread is and don’t judge a model on a single aggregate.

![Sensible curves: more capability should show up in the effort curve. A healthy chart where bigger models and more effort score higher, next to an unhealthy one where the curves are noisy and overlap](https://eugeneyan.com/img/judge-2026-13_hu_75225b154689fbe0.webp)

The last challenge is having sensible effort curves, where we run each model at every effort setting on the same eval. With higher capability, we expect higher performance. Capability comes in two ways: the model itself, like Haiku, Sonnet, Opus, and Fable, and the effort level.

On the left is a healthy looking effort curve. The large model does better than the mid-size one, which does better than the small one. This is the ideal, where there’s not much overlap and performance is clearly improving. Note that I deliberately made this curve to be idealistic, maybe slightly unrealistic, so you get the point.

On the right is one that’s not as healthy, and it’s noisy in two ways. The curves for different models overlap a lot, and performance sometimes drops as we increase effort. That suggests the eval may not be as discriminative, i.e., it may not distinguish model capability or effort.

My tip is to run these simple effort curves on your eval. If they look unhealthy, look at the transcripts. Are there many false negatives and false positives? Are there any broken tasks? Are you penalizing models for extra effort? Is the eval too noisy, with graders so stochastic that different sizes and efforts score the same?

![Section 2: Open questions and future directions. Where do we go from here?](https://eugeneyan.com/img/judge-2026-14_hu_555dd521bf1bdc27.webp)

In the second section, let’s discuss the open questions and future directions. We’ve seen the issues in what we’re measuring, now let’s discuss what we’re perhaps *not* measuring.

![Future directions: from “Which model scores highest?” to “Which model can we trust with our work?”, via reliability, human effort, working with a collaborator, graders, and work people can’t check](https://eugeneyan.com/img/judge-2026-15_hu_a5fdb15ef9748a44.webp)

Currently, I think we and the public mostly focus on which model scores the highest. Where I want to go is: Which model can we trust with our work? To get there, I think we need to look at a few other things, such as reliability, how we work with our collaborators, and more robust graders. I’ll go into each of these next.

![Future directions, 1 of 5: a higher average can hide a less reliable model. On ThinkingBox, GPT-5.4 averages 65% to GPT-6 Astra’s 58%, but passes all 20 runs on 25% of tasks against 46%](https://eugeneyan.com/img/judge-2026-16_hu_937e7b939c6bed14.webp)

First, reliability. Not to be confused with the reliability of the eval. Here, the question is whether the model passes every time if we give it the same task.

In this example, [ThinkingBox](https://commandline.microsoft.com/thinkingbox-part-two-expanded-model-evals-reinforcement-learning-rewards/) has about 500 business tasks, like changing a booking. Each task was run 20 times, and a run passes if the final records are right. On average pass rate (pass@1), GPT-5.4 looks better than GPT-6 Astra, at 65% vs. 58%. But on “pass all 20”, the order flips. GPT-6 Astra consistently passes 231 tasks, and GPT-5.4 only 128.

In a real-world deployment, which one would you hand your work to? Ideally, we’d understand which tasks the model consistently passes and fails. Then we’d incrementally delegate to the model tasks that consistently pass, and spot check the rest. I think that as models become more integrated in our workflows, such as in background processes, reliability probably becomes more important.

![Future directions, 1 of 5: measure reliability in addition to capability. Steps from a great demo (pass@k) to an assistant at 80%, supervised at 95%, and autonomous at 99.5% (pass^k)](https://eugeneyan.com/img/judge-2026-17_hu_88f36c0b52147935.webp)

Thus, in addition to capability, I think we should also measure and report reliability.

A good metric for capability is pass@k. It shows that, given k tries, the model is able to do the task. Thus, given x tries, can the model do the task at least once? If yes, we can say that the model is capable of doing the task, regardless of the number of trials.

As we work with models more widely, we want to review less, so we need a higher average pass rate (pass@1), which is how often a single try works. At 80% average pass rate, 1 in 5 tries fails, so I think a person still has to review everything. If you imagine a person having a terminal with five claude code sessions running, a 20% fail rate means one out of five terminal would have an error most of the time, and thus we’re bouncing around fixing errors. At 95% average pass rate, 1 in 20 fails, so we spot check, or have other agents spot checking the work and increasing the overall pass rate.

And then we get to autonomous agents and background workflows, where we want to measure if the model passes all k tries. This is pass^k (read as “pass all k”), from [τ-bench](https://arxiv.org/abs/2406.12045). The goal, in real-world use, is to delegate our work with minimal or no review. The open question is what evals and methods we have to measure this reliably. Here, we have the opposite problem of saturation, where the eval needs to allow the model to achieve 100%. A lot of the time, that’s really hard because of broken tasks or graders, which makes it such that not all tasks are passible. In this scenario, it’s important to have zero false negatives. Maybe AutomationBench is an example eval that measures this, though models achieve far from 100% on it.

![Future directions, 2 of 5: measure human effort in addition to token cost. The verification tax grid, next to cost per task on GDPval where tokens are under 1% of the total](https://eugeneyan.com/img/judge-2026-18_hu_5af8e55923728f5d.webp)

The other thing to think about, which is really expensive and challenging, is how we measure human effort in addition to token cost. Currently, we look at two main axes: the score and the token cost. I think this is perhaps token cost wise but human attention foolish.

Remember the verification tax from external validity? It’s the example on the left. Minimal checks look cheaper, but a person has to find and fix what failed. And currently, we’re bottlenecked on human attention.

This example is operationalized on the right. [GDPval](https://arxiv.org/pdf/2510.04374) compares models with experts on real work tasks. The expert doing the work alone costs about $360, while the model’s token cost is tiny, less than $1. But imagine the expert always has to review the output, which costs $86. This is fine if review was all they had to do. Unfortunately, most of the time, rework was needed. With GPT-4o, after including the rework cost, the total comes to $402, more than the expert alone. We want to aim for something like GPT-5, where the redo cost is lower and the total of $307 is less than the expert alone.

The intent is for evals to assess models not just on token cost, but also for needing less human review and intervention. That’s where we might reward models that verify more, think more carefully, or go the extra mile.

The open question is how we measure this for tasks in general. GDPval had the experts’ time and cost for each task, but that’s really expensive to collect. What’s the methodology to do this more scalably for knowledge work, or other non-verifiable tasks?

![Future directions, 3 of 5: more evals that reflect how we collaborate with models. Delegating measures the outcome, while collaborating adds multi-turn, questions, writing, and more](https://eugeneyan.com/img/judge-2026-19_hu_c3b7555bb31e93a3.webp)

I also think we should have more evals that reflect how we collaborate with models. Right now, most evals are one shot, with a 20 to 30 line prompt, and we just measure the outcome at the final state.

Increasingly, we need evals that measure collaboration, where we discuss our plan with the model and talk it through. There’s multi-turn, where the model has to adapt as the ask changes. There’s asking questions, where a good collaborator asks helpful questions that identify our blind spots. And there’s writing. Sometimes a model is really hard to understand, with a lot of shorthand and acronyms. That may be effective for the model, but not for us. There are a few other dimensions of being a good collaborator too.

The goal is to score not just the outcome, but also the collaboration and the process. This is hard to build, and these are all open questions. How do we build good multi-turn evals? How do we assess the model’s ability to ask good questions? How do we evaluate writing? How do we simulate a realistic user in the loop, so the eval reflects how the model actually interacts with one? I don’t have the answers, and I’d love for us as a community to think about this and work on it.

![Future directions, 4 of 5: there’s a lot to gain from improving our graders. A seesaw weighed down by harder tasks (expert writers, open calls and prizes, new versions), with graders up in the air](https://eugeneyan.com/img/judge-2026-20_hu_d867601e780bb90e.webp)

Next, I think there’s a lot of low-hanging fruit in improving our graders. As a field, we invest a lot in harder tasks via expert writers, prizes, and open calls. For example, [Humanity’s Last Exam](https://arxiv.org/pdf/2501.14249) had nearly 1,000 experts and $500,000 in prizes. That’s great, because we need harder and harder tasks as our benchmarks saturate, or need new evals as existing evals get into the training data which may lead to memorization.

But across the field, it’s not clear to me how much effort goes into graders. If we put some of that effort into hardening the graders, how much more robust and reliable would our evals be? I don’t know, but I think it’d make them a lot more trustworthy.

The goal is to increase confidence in graders, which increases confidence in evals. I think we should invest more effort in looking at model trajectories and outputs, as well as grader outcomes, to check if the grader is working as expected.

My question for the room was: What’s the methodology to scalably audit and align our graders, and to prevent reward hacking? The grader is especially important when it’s in the loop for training models. If the grader rewards the wrong thing, we could teach the model the wrong thing. And if the task and grader aren’t passable, models learn to reward hack. I think this is a very fruitful direction to look into.

![Future directions, 5 of 5: judging work that people can’t check. Some work is too hard, beyond what experts can check, and some is too long, days of work when a person can review hours](https://eugeneyan.com/img/judge-2026-21_hu_99758eb7a115ba53.webp)

Finally, how do we grade work that people can’t check?

Some work is too hard. Models are quite spiky, and in some areas they beat experts, like proving math theorems with hundreds of thousands of lines of code, or solving problems never solved before. Maybe only a few thousand people in the world can review and check that work, and most of them are very busy.

Some work is too long. Models are working in more domains that are harder to verify, such as long legal briefs, financial analysis, and life sciences. A person can probably review hours of work. But if the model works for days, how do we review the output?

Maybe one way is to have the real world grade it. In [Vending-Bench](https://andonlabs.com/evals/vending-bench-2), the model runs a simulated shop and we see if it’s profitable. [Project Vend](https://www.anthropic.com/research/project-vend-2) did this with real shops. Or the model [forecasts real-world events](https://arxiv.org/abs/2409.19839). But this is slower and takes time, and we likely can’t use such evals when training models because of the longer feedback loop.

The open question is, as our tasks get harder and harder, how do we evaluate them?

![Recap, five horizons to explore: how to measure reliability, human effort, and collaboration, how to improve grader robustness, and how to judge work that people can’t check](https://eugeneyan.com/img/judge-2026-22_hu_1a5a76b8fb6285d2.webp)

To sum up, these are the five open questions I think are fruitful to explore.

How do we build evals to measure model reliability? How do we measure human and attention spent on tasks, both with and without models in the loop? How do we measure the various aspects of human-AI collaboration? How do we scalably audit and improve graders in existing and new evals? And how do we grade work that’s too hard or long horizon for experts to check?

![Thank you. Questions?](https://eugeneyan.com/img/judge-2026-23_hu_f6bb095c6201c194.webp)

Okay that’s all I had. Thank you!

---
title: Principles of Loop Engineering
link: https://jonathannen.com/principles-of-loop-engineering/
source: hnrss-org
published: 2026-12-15T11:35:41Z
updated: 2026-12-15T11:35:41Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- goatley
content: extracted
html: 2026-12-15-principles-of-loop-engineering.html
remote_preview:
  url: https://jonathannen.com/images/2026-12-14-principles-of-loop-engineering-thumb.jpg
---

Loop Engineering aims to design loops that allow AI to work autonomously, evaluate results, and provide corrections. Repeatedly.

For this to work you need one thing first: **(1) a strong understanding of what you are iterating towards**. That is, the goal, and one that is (ideally) directly or indirectly measurable or observable.

However, the aim can't be a slow march towards perfection. Software is complex, users are capricious, and the world changes. In this context, it is more important that the system is adaptable than strictly correct at a moment in time. Equally you do not want a system that sits happily in a local maximum. The goal isn't absolute, it's meta-stability.

The solution is **(2) tolerance for a level of regression**. You understand the consequence and you can measure it. Plus you have the ability to test, control, and revert changes (either forward-only correction or literal reverts).

![One hamster sprints in a wheel as the gauge nears its limit. A second hamster peers over its glasses with both paws on the brake.](https://jonathannen.com/images/2026-12-14-principles-of-loop-engineering-illustration-light.png)

But how does this look in practice? To deliver on this model I've got some principles that I apply when building and testing loops.

- [Backpressure](https://jonathannen.com/principles-of-loop-engineering/#1.-backpressure). Stop making PRs when the queue is full.
- [Avoid cycles](https://jonathannen.com/principles-of-loop-engineering/#2.-avoid-cycles). One owner per output, so loops don't undo each other.
- [Close the loop](https://jonathannen.com/principles-of-loop-engineering/#3.-close-the-loop). Get feedback on what ships.
- [Give loops a purpose](https://jonathannen.com/principles-of-loop-engineering/#4.-give-loops-a-purpose). One measurable purpose each. Don't tack extras on the end.
- [The codebase is the harness](https://jonathannen.com/principles-of-loop-engineering/#5.-the-codebase-is-the-harness). Keep the harness in the repo and fixes compound.
- [A loop has to be able to subtract](https://jonathannen.com/principles-of-loop-engineering/#6.-a-loop-has-to-be-able-to-subtract). If no loop can remove code, the loop is incomplete.
- [Slow feedback makes a loop unstable](https://jonathannen.com/principles-of-loop-engineering/#7.-slow-feedback-makes-a-loop-unstable). The later the measure, the more there is to revert.
- [The loop cannot rewrite its own instructions](https://jonathannen.com/principles-of-loop-engineering/#8.-the-loop-cannot-rewrite-its-own-instructions). Another loop can.
- [Stop triggers and a kill switch](https://jonathannen.com/principles-of-loop-engineering/#9.-make-sure-you-have-stop-triggers-and-a-kill-switch). A number that pauses the loop, and a way to stop it by hand.

## 1\. Backpressure

There is no point producing another PR if the inbox/queue already has 500 piled up. In fact, over a certain backlog depth you're just inviting conflicts and a potential logjam (backlogjam?).

Backpressure is the slow end of a system telling the fast end to wait. Here the slow end is me, reviewing and merging.

The easiest method is simply stopping at a limit L of open PRs for that loop. If the number of open PRs reaches that limit that loop is paused [\[1\]](https://jonathannen.com/principles-of-loop-engineering/#fn1).

Every loop has an L of its own. The automations I run for bugfixes, patching, monitoring, and FIXMEs would each fill the queue by lunchtime if I let them, so each one [has a cap on its open PRs](https://jonathannen.com/the-importance-of-backpressure/). How often a loop hits its limit comes down to how fast its PRs clear.

Automerge is my goal, but it's not absolute. Not everything should automerge. My goal is to continue to review a number of PRs a day, but still increase throughput. Throughput is a simple formula of the capacity an engineer can review in a period (C) and the automerge ratio (A):

T (throughput) = C1−A

The day I [merged 100 PRs](https://jonathannen.com/one-hundred-and-fifty/), 23 of them automerged and I merged the other 77 by hand. That's 77 / (1 − 0.23) = 100. When I lifted to 200 it wasn't by reviewing more, but improving the automerge process [\[2\]](https://jonathannen.com/principles-of-loop-engineering/#fn2). In fact, I was reviewing *less*[\[3\]](https://jonathannen.com/principles-of-loop-engineering/#fn3).

The good news is that at 100, 200 isn't far away:

![With 10 manual reviews a day, throughput rises from 10 PRs a day at 0% automerge to 20 at 50%, 50 at 80%, 100 at 90% and 200 at 95%. The curve rises without bound as automerge approaches 100%.](https://jonathannen.com/images/2026-12-14-principles-of-loop-engineering-throughput-light.png)

As A approaches 100% review capacity stops being the limit. Other bottlenecks dominate, like CI/CD speed and the ability for users to absorb the changes.

If A is high enough, you have a lot of "flex" in the system. Or to put it another way, you can usually produce a significant number of PRs before risking hitting the limit. This number is important as you don't want to be shackled to the system 24/7.

## 2\. Avoid cycles

Each loop should have an output it owns in particular. Ideally. If two agents own the same asset, you have the chance of oscillation. Agent A changes X, agent B changes it back, and then they loop.

This is bad. Not only is your system unstable, you're burning tokens for no gain.

A feedback loop is cyclic by nature. The cycles to avoid are the ones between loops, in write ownership and dependencies.

Think of your agentic loops as a directed acyclic graph (DAG). Loop outputs should flow to another agent and (again ideally) not backwards. This prevents many of the sources of oscillation.

For certain agents this is easy - for example, I have a loop that does keyword research. It's the only one that writes to the keyword data. Other agents consume this and produce downstream works. Standalone "research" assets like these are a good start for loops.

For coding agents it's harder. You can have lanes, but guaranteeing ownership is harder. Most software just isn't structured that conveniently. In this case I keep track of merge conflicts as a proxy. If they hit a threshold, the loop pauses.

## 3\. Close the loop

A feature that ships and never gets feedback is an open loop. A system can carry a surprising number of those. However, past a certain point they collapse on themselves. And unfortunately that point is usually a cliff rather than a gradual decline.

[Many engineers adopting loops](https://jonathannen.com/missing-parts-of-the-loop/) have built one half. It comes from an obsession with shipping. The loop ships new features and nobody sees how they land in production.

The ultimate dream is tying the loop to "value", or simply revenue. However, that's a long bow to draw for the vast majority of cases, so I start simple. Pick measures you trust, like usage and bugs, and anchor on those. Once that feedback flows you can layer in more.

At Pyn an agent has access to PostHog session recordings. It finds problems in the recordings and fixes them. It saw one user click in, change something, go back and find stale data. It saw another struggle to log in because the error message didn't appear. It diagnosed both and fixed them, with help from the review bot.

## 4\. Give loops a purpose

Give each loop a single, measurable purpose. That's what makes the AI successful.

Resist the temptation to have "mega loops". For example, find, build, document, and measure the feature. You end up tacking extra things to the end of the loop and it becomes unwieldy. Worse the goal of the loop becomes more and more obscure.

Agents have [tunnel vision](https://jonathannen.com/tunnel-vision/). The feature they're working on is the most important thing in the world. If the change and the support documentation are produced together the agent will tend to make that feature have undue focus. You may have seen this where the agent will add verbose comments for what is really a minor change. If that was your whole reason for being *of course* you'd want to write a thesis in the comments on it.

Instead, have the support documentation as a separate loop. The aim of this loop is comprehensive documentation *overall*, not adding a specific feature. This gives the agent a more singular purpose that is aligned with your intended outcome.

My docs loop is a runner on a schedule. It picks up a small batch of recent changes and looks at the whole feature before it touches the document. It never saw the tasks that made those changes, so it has no stake in any of them. Its one purpose is the whole support site.

Some loops may be temporary (or intermittent). It could be distracting to focus on performance for every change. In fact, on a narrow focus performance issues might not be visible (or again, find local maxima or minima). Whilst an individual change might have performance boundaries, overall performance may be better as its own loop.

## 5\. The codebase is the harness

Put the "harness" in the codebase and you get compounding interest. That is, the harness improves as the codebase does. It should grow and align with the aims and goals of the codebase itself.

By harness I don't necessarily mean the coding interface itself. I use existing tools, but have built systems and processes that support end to end development. Take for example, the automerge process. An evaluator sorts each PR by how many eyes it needs, and a separate agent grades how far the PR description can be relied on.

A codebase can only improve itself if it understands itself. So [at Pyn the harness is in the codebase](https://jonathannen.com/codebase-is-the-harness/). The bots that work on the code come with markdown files, databases and MCPs of their own, and all of it sits in one monorepo with the product. Code review is in there too. An agent that changes the product can change the harness the same way.

The session recordings agent from principle 3 is the example again. Bugs like those turn up when you watch someone use the product. The codebase can do that watching, and act on it.

The fix to the product is the first half. After a fix, the agents check whether it worked, and the instructions change to suit. The instructions live in the repo, next to the code. They can be changed to go looking for similar issues and to keep them out of new code.

The second change is the one that matters. A bug fix fixes one bug. A change to the instructions applies to every change after it, so each one improves the ones that follow. It's a tiny increment and a powerful one.

To start with, you'll do this by hand. In fact that's one of the most important human inputs to the system. For me, half of every day goes to the harness, on the [Axe Branch](https://jonathannen.com/sharpening-the-axe/). It's slower at first. Then it pays back, and by more with every model release.

Only part of the codebase improves itself so far. Support documentation, patching and customer-reported bugs run without me. It's a carve-out, a human still sets the macro direction, and it's growing.

## 6\. A loop has to be able to subtract

Could one of your loops *remove* code? Deprecate a feature, do a refactor, clear a TODO? If none of them can, your loop is incomplete.

Engineers have *agentified* the part of the day they know best, and that part is shipping features. Cleaning out old features and cruft is [hard to fit into a busy backlog](https://jonathannen.com/spin-the-bottle/).

Refactoring is where I'd start. Shared utilities and global styles hurt parallelism, so I let agents repeat code for longer than DRY would allow and come back later with a refactoring pass. AI is very good at that pass. It's easy enough now that it can be [a loop of its own](https://jonathannen.com/agents-and-directory-structure/).

The old backlog is the same kind of work. A bug that sat there for years, picked up a dozen times and put down again, is [stale inventory](https://jonathannen.com/never-pick-it-up-twice/). Let the system clear it.

The harness needs subtracting too. Each model release moves the AI's mistakes around, so a hook that was essential last quarter is noise this quarter. I [delete those tools as readily as I build them](https://jonathannen.com/build-your-own-lightsaber/).

## 7\. Slow feedback makes a loop unstable

Short loops are worth a lot.

A loop that gets its feedback late keeps building on a regression it hasn't measured yet. By the time the measure arrives there's more to revert.

In control theory, delayed feedback increases the risk of instability. Whether a loop goes unstable also depends on gain, the size of each correction and how often corrections are made.

The shortest "loop" I have fires before there's a PR. Lint rules run from a [`PostToolUse` hook](https://jonathannen.com/build-tools-to-prompt/) after every file write, and each error message is written as a prompt. The agent reads it and fixes the problem in the same flow.

Then the build. At 100 PRs a day, the CI we had in January came to [more than 13 hours of builds](https://jonathannen.com/building-towards-100-prs-a-day/#faster-dev-loops), and a PR can't merge until its build passes. Over a few weeks ours went [from ten minutes to ninety seconds](https://jonathannen.com/dont-run-it-twice/)[\[4\]](https://jonathannen.com/principles-of-loop-engineering/#fn4). The bigger win was contention. Fewer build runners spin up and fewer jobs queue for one. It's [queuing theory](https://jonathannen.com/abusing-git-trailers/). Take a little load off a busy pool and the waiting drops by a lot more.

After the build comes the [cold read](https://jonathannen.com/cold-cases/). An agent that hasn't seen the PR description describes the change from the diff, and a judge gives a grade for how well the two agree. Each time a PR got stuck we looked into it and corrected the sequence that led there. PRs graded C or worse went from 33% in September to 15% a month later and 8% in November [\[5\]](https://jonathannen.com/principles-of-loop-engineering/#fn5).

Rollbacks and testing give you feedback too. But be mindful of how long user loops can really take.

## 8\. The loop cannot rewrite its own instructions

... But a supervisor loop can rewrite subordinate instructions.

The instruction changes in principle 5 follow this rule. The loop that changes the instructions is a different loop from the one that follows them.

I keep the same separation elsewhere. The agents that review a PR didn't write it, and the review runs on [a different model](https://jonathannen.com/views-of-the-same-thing/). The cold read works from the diff and the codebase alone. The docs loop in principle 4 is another case.

I rewrite instructions too. When I review a PR and see the AI repeat a mistake, I change the prompt, the skill or the lint rule that let it through.

## 9\. Make sure you have stop triggers and a kill switch

I've already described two stop triggers. A loop pauses when its open PRs reach the limit. A loop pauses when its merge conflicts hit the threshold. Both are the tolerance for regression from the top of this post, written as a number the loop can check.

Automerge has its own. An [evaluator](https://jonathannen.com/start-with-one/) decides how many eyes each PR needs. A change to the architecture, to security or to an interface stops there and waits for me. And a PR the cold read grades below an A can't automerge.

A kill switch is you stopping the loop by hand. Toyota had the andon cord, which anyone on the line could pull so a problem got fixed at the source and not passed downstream. My version is to stop the line when a PR goes wrong, and fix the tool before carrying on.

Then there's what already shipped. Make sure deploys are cheap and rollback is easy. This will give you the confidence to push harder.

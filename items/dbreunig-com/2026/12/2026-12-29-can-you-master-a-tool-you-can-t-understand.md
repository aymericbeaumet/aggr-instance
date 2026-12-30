---
title: Can You Master a Tool You Can’t Understand?
link: https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html
source: dbreunig-com
published: 2026-12-29T20:12:00Z
updated: 2026-12-29T21:14:16Z
first_seen: 2026-12-30T00:23:04.377191034Z
authors:
- Drew Breunig
labels:
- agents
- claude
- compaction
- context
- expertise
summary: I chased a hunch about Claude’s compaction and found a major change. But how many model releases does it take to turn expertise into superstition?
content: extracted
html: 2026-12-29-can-you-master-a-tool-you-can-t-understand.html
remote_preview:
  url: https://www.dbreunig.com/img/mechanical_transmitter.jpg
extra:
  thumbnail: https://www.dbreunig.com/img/mechanical_transmitter.jpg
---

### Did Claude Code’s compaction get worse, or are my vibes off?

![](https://www.dbreunig.com/img/mechanical_transmitter.jpg)

Much of working with agents is developing a sense for *the vibes*.

Models can do incredible things, but they’re opaque blobs we only begin to understand through use. There are no docs to explain *why* a model made a particular decision. There’s no source code to investigate. Only with continual poking and prodding do we pick up an agent’s quirks and sensibilities. And this knowledge is often local, specific to our own projects, environments, and goals.

Just as we get a handle on things, a new model lands and we start all over again.

Complicating this dance is that labs are sharing less about their models and how they work. We get reports about alignment and can go combing through [extracted system prompts](https://www.dbreunig.com/2026/09/07/what-we-can-learn-from-claude-s-fable-5-1-system-prompt.html). But we have little insight into the data labs are training on and model reasoning is now hidden (don’t ask for it: [you may get blocked](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)).

This opaqueness comes at a time when models are increasingly *designed*. They’re less the average of everything and more [cultivated appliances with specific skill sets and biases selected by product owners](https://www.dbreunig.com/2026/11/24/using-ai-without-losing-your-humanity.html). Everywhere we see [the same posters](https://www.404media.co/we-are-living-in-a-chatgpt-flyer-pandemic/), [same slides](https://web.mit.edu/phillipi/www/claude-tells.pdf), and [the same websites](https://x.com/dbreunig/status/2137256791771885963). These norms are not [emergent averages](https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web) from pretraining, but [preferences selected directly or indirectly by labs](https://www.dbreunig.com/2025/08/04/the-rise-of-opinionated-models.html).

All year we’ve been feeling this *cultivation* in our coding tools. Listen to how we talk about models. We attribute model mistakes to the whims of the labs. [Claude is sabotaging us because Anthropic is overcautious and anti-competitive](https://www.dbreunig.com/2026/11/27/proactivity-can-read-as-sabotage.html). GPT models fumble tool calls because [they’re built specifically for Codex](https://x.com/pvncher/status/2124487842852131199). We even attribute successes to deliberate design. When a model gets really good at a specific skill, we assume a lab bought some great data.

Agents are the result of classic product tradeoffs, not objective views from nowhere.

And this makes sense! It’s perfectly normal for a lab to build in biases and predilections to improve reliability and ease of use. The trouble is how much time we have to spend developing our *vibes* in order to master each successive model.

**Opaque tools require experience to master. When those tools frequently change, experience is harder to accumulate.**

But what can we do when vibes aren’t enough? When it feels like a model isn’t behaving, something is broken, and we start to lose trust?

Not everyone has time to build tests and evals or go spelunking in traces (you *are* saving your traces, aren’t you?). And no one has the time to chase down every hunch they have.

But sometimes you can’t help it. Which is why I found myself crawling through logs last night, trying to get to the bottom of Claude’s compaction.

* * *

![](https://www.dbreunig.com/img/squeeze.png)

### Validating the Vibes

Most of my complaints had to do with misplaced proactivity. When working on [SideQuestions](https://github.com/cmpnd-ai/dspy-side-questions), Opus 5.6 frequently changed several variables at once, leaving me with better results and no idea why. It felt like Claude had picked up specific ideas about what I was trying to build and lost track of what I’d told it I was trying to learn.

It seemed to ignore instructions I’d provided, in pursuit of goals it picked up elsewhere. In experimental projects, which aren’t structured cleanly, it botched tests by changing too many variables at once. When asked, it said it was optimizing for an imagined goal the software might fulfill, rather than *learning* itself being the goal.

These issues seemed to crop up during longer sessions, especially when I’d return to a task after auto-compaction. My vibes told me compaction (when the model summarizes the thread to free up context) had gotten worse. I started new sessions religiously, running `/clear` and issuing my own recaps.

But was I [cargo culting](https://en.wikipedia.org/wiki/Cargo_cult_programming), clinging to rituals that haven’t been relevant since summer? Eventually curiosity got the better of me, and I dug into the traces[^1] and [Claude Code’s public source](https://github.com/anthropics/claude-code).

Here’s what I found.

* * *

#### 1\. The compaction prompt changed significantly for the first time in at least 6 months.

Previously, Claude Code would prompt the model to write two sections when compacting: an `analysis` section and a `summary` section. Think of the `analysis` bit as a scratchpad, a place to jot down notes before writing up a well-thought out `summary`.

Here’s the instructions the compaction prompt provided:

Before providing your final summary, wrap your analysis in **\<analysis>** tags to organize your thoughts and ensure you've covered all necessary points. In your analysis process:

1\. Chronologically analyze each message and section of the conversation. For each section thoroughly identify:

\- The user's explicit requests and intents

\- Your approach to addressing the user's requests

\- Key decisions, technical concepts and code patterns

\- Specific details like:

\- file names

\- full code snippets

\- function signatures

\- file edits

\- Errors that you ran into and how you fixed them

\- Pay special attention to specific user feedback that you received, especially if the user told you to do something differently.

2\. Double-check for technical accuracy and completeness, addressing each required element thoroughly.

After two months of testing, and seven candidate prompts, this section was removed for good on December 9th. Today, Claude writes a single `summary` during compaction.

And you can see the appeal! With no `analysis` to write, my median compaction time dropped by half:

Median Compaction Time

Opus 5.5

With analysis

62 sec, ~7,100 tokens

Analysis optional

44 sec, ~5,500 tokens

No analysis

36 sec, ~4,300 tokens

Opus 5.6

No analysis

33 sec, ~4,300 tokens

Token counts are estimates. Opus 5.5 with no analysis covers only two compactions.

If this speedup was achieved with similar summaries, we’d be set. But that’s not what happened.

* * *

#### 2\. Detailed notes about files & folders became an annotated index of pointers.

Claude Code prompts the model to write compaction summaries using specific sections. Around the removal of the `analysis` tag and Opus 5.6’s arrival, the amount of content in each section changed dramatically:

Median Characters per Section

Opus 5.5 Opus 5.6

Primary Request

1,510

1,036

−31%

Key Technical Concepts

1,665

1,663

0%

Files and Code

4,972

2,658

−47%

Errors and Fixes

1,134

843

−26%

Problem Solving

734

1,816

+147%

All User Messages

1,615

3,366

+108%

Pending Tasks

421

341

−19%

Current Work

607

458

−25%

Next Step

486

668

+37%

Opus 5.6 without the `analysis` instructions writes “Files and Code” sections half as long as usual. Looking at the summaries themselves (finding examples that share similar projects, files, and work) the change is stark:

Opus 5.5

- **src/dspy\_side\_questions/fitting.py:**
  - `FieldFit` gains `self._reanchor = False` (meaning not yet computed) and a `reanchor()` method that returns `{"threshold"}`, `{"cuts"}`, `{"weights"}` or None:
    - **Noul:** from `combiner("[]")` slope a and bias b. If a<0 it returns None. Otherwise the threshold is `1/(1+exp(b/a))`; when a==0 it is 0.0 if b>=0, else 1.0.
    - **Score:** `_invert_cuts(comb, target_cuts, n_levels)` bisects the monotone combiner value over the raw mean index. A helper, `_level_vector(x, n_levels)`, builds a probability vector with mean index x. Cuts are clamped to (1e-6, L-1-1e-6) and kept strictly increasing.
    - **Choice:** `_choice_weights(original, scores, labels)` fits softmax(scale·log p + bias) with scipy L-BFGS-B on the `metric_targets` rows (ridge 1e-3 on bias). It returns None if scale<=1e-6. Weights = exp(bias/scale), normalized so the largest is 1.

Opus 5.6

- `src/dspy_side_questions/fitting.py` (modified): `_table_fits`, `_tables()`, `_table_scores()`, `_fit(..., held=None)`, `_cross_fit` using `held`.

And another:

Opus 5.5

- **tests/test\_side\_questions.py:**
  - `FakeBackend.__init__(self, signature, lm, demos=())` and the fixture `make(signature, lm, demos=())`.
  - Imports `from dspy.utils import DummyLM`.
  - New tests:
    - `test_student_demos_carry_through`;
    - `test_wrapper_transforms_its_inputs` (`Inbox` wrapper with an `email` field, a “From the inbox: “ prefix, and `try/except Exception`);
    - `test_other_predicts_run_unchanged` (`Pipeline` with an extract Predict using a DummyLM dict, the route Predict, and a reply Predict using `DummyLM({"": {...}})`, plus the two-decision-Predict error);
    - `test_reanchor_converts_to_dspy_parameters` (`StubProber`, `reanchor_fit` helper);
    - `test_reanchor_only_returns_a_plain_predict` (`SkewedBackend`: urgent is 0.75 or 0.6; the result is a plain `dspy.Predict` with a threshold between 0.6 and 0.75, and `report["reanchored"]` matches).
  - All 13 tests pass.

Opus 5.6

- `tests/test_side_questions.py` (modified): 4 new tests plus `choice_fit` helper; 35 tests pass. Ruff isn’t installed in `.venv`, so lint was not run.

The details are gone. What’s left is a map tailored for `grep` and other file reading.

Weirdly, the compaction prompt *doesn’t specify this behavioral change*. There was a brief candidate prompt in October (with the name `lean`) that instructed the model with: “Detail you can fetch again needs only a pointer to it: a path, a command, a name.” But that line didn’t survive the test period.

The compaction prompt still shows this template for how to write about files:

3\. Files and Code Sections:

\- \[File Name 1\]

\- \[Summary of why this file is important\]

\- \[Summary of the changes made to this file, if any\]

\- \[Important Code Snippet\]

\- \[File Name 2\]

\- \[Important Code Snippet\]

\- \[...\]

But Opus 5.6 doesn’t follow this form:

How Files and Code Sections Are Written

Opus 5.5 Opus 5.6

Has a code snippet

56%

9%

Nests notes under files

93%

30%

Groups several files

16%

59%

The first two rows show the share of sections. The last row shows the share of entries within them.

You may have noticed earlier: while Opus 5.6 writes fewer notes about files, it includes more of your user messages. However, these are presented in a simple list, mostly detached from context.

For example, here’s a subset from a recent session:

- “Great, keep going and taking notes as you do”
- “Status?”
- “Yes, try your experiment.”
- “Do that branch, then run the benchmarks we already shipped on choices and see if it a) improves performance and b) improves optimizer speed.”

What went great? What was the experiment? Who knows!

* * *

#### 3\. Opus 5.6 reads more files at once, and samples more of their contents.

As I wrote in “[The State of Context Engineering](https://www.dbreunig.com/2026/10/24/the-state-of-context-engineering.html)”, labs have been designing models to actively manage their own context. As models become better agents, it makes sense that compaction systems would *summarize less* and *reference more*.

So is Opus 5.6 doing more reading after compaction? To find out, I first established a baseline by looking at how 5.6 reads files in general.

Opus 5.6 has very different reading habits. For one, it reads almost twice as many files per call as previous models:

Average Files Opened per Call

Opus 4.8

1.1 files

Opus 5

1.4 files

Opus 5.5

1.3 files

Opus 5.6

2.0 files

And when it reads files, it reads much more of them:

Median Lines Requested per Read

Opus 4.8

40 lines

Opus 5

41 lines

Opus 5.5

36 lines

Opus 5.6

76 lines

When you combine these reading habits with a compaction write-up that’s more map than summary, we get dramatically different contextual environments after compaction for Opus 5.5 and Opus 5.6. In the first turn after compaction, before the user’s next message, Opus 5.6 has already read more than twice as much content from files as the summary.

Average Characters in the First Turn After Compaction

Compaction summary Files read

Opus 5.5

15,603

11,366

0.7x

Opus 5.6

14,900

39,150

2.6x

As a user, you expect the conversation you’ve been having to guide the work. But at this point, what Opus 5.6 found in the files is overwhelming your intent.

If your comments are up-to-date and you’re working in a well-organized repository, then you might be good! But if you’re leaving a trail of scratch files as you wander through an experiment, well… Opus might run amok with cues from the environment.

* * *

The pernicious bit here is that after all this digging, we *still* can’t be sure this is why Opus 5.6 frequently feels off. It could be my repositories, my prompting, my lingering skill files, or `AGENTS.md` instructions. It could be Anthropic’s safeguards contributing to an overcautious Claude, or it could be Anthropic’s anti-competitiveness creating a Manchurian Model that undermines my work.

And this is only an investigation of *one* issue. For everything else, we’re left to rely on the vibes we build through our experiences. Only some of which will carry forward to help us use Opus 5.7, Fable 6, Astra 6.4, Neon, and more.

Is developing vibes worth the effort?

There was a moment this year, around Astra 6.1 and Fable 5.2, when we noticed that the agentic tricks we’d developed over the past year were nearly worthless. The new models were so good, simply saying what you wanted was enough. Investing in learning the nuances, our vibes, might be a fool’s game: the knowledge is irrelevant once a better model arrives.

Instead, we could just embrace the model’s defaults. The Anthropic engineers I talk to frequently encourage this approach, finding the in-distribution option rather than specifying an approach that fights the model’s tendencies.

We see the results of this when we watch beginners prompt. Our 10-year-old son makes ambitious browser games by saying what he wants with no mention of the implementation details. We see this with the demos people make with new models. With an empty directory they’ll describe a 3D environment with a sentence or two and then amaze themselves with what the model produces.

There certainly is a lesson here, but this approach has two problems.

**First, the path of least resistance might not be available to you.** Working on [SideQuestions](https://github.com/cmpnd-ai/dspy-side-questions), Opus 5.6 fought me all through the design and experiments. It didn’t know about decision models and kept making budget assumptions about calling them. It kept trying to land a complete solution when I was still experimenting.

Your task may not be in-distribution. It might be a legacy project that can’t be rebuilt yet. It might have business constraints the model fails to heed. When you care about *how* the work gets done, or if the work being done is novel, you’d better know the vibes.

**Second, and more interestingly, the path of least resistance might not remain the path of least resistance.** The in-distribution choices one model makes in your project are likely different from a future model’s default. Or the default among another model family.

One of the most annoying tasks I had to do this year was extract all the Opus 5 writing from a codebase. The overwrought, bonkers prose ran through the docs, the comments, the skills. And even when 5.5 arrived and addressed the writing, the style stuck around as Opus 5.5 and other models picked up cues left by Opus 5. Perhaps the new optimal path is to embrace the defaults from today’s best models while constantly [gardening your codebase so tomorrow’s models pick up your preferences](https://www.youtube.com/watch?v=O_zcc6Xl12g).

For years, context management meant worrying about what lands in the context window. With today’s proactive models, we have to worry about everything in the environment.

Which brings us back to the original question: *can we master an opaque tool that keeps changing?* Probably not. The challenge (and the skill) is to spend time making our environment reflect *what we want*, rather than *a model’s quirks*. The former will always be valuable, while the latter will be worthless in a few months.

[^1]: If you take nothing else from this post: download [AgentsView](https://www.agentsview.io). It normalizes and centralizes your traces from many different agents, storing them and providing an easy CLI and GUI for investigating them.

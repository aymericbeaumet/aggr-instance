---
title: 'Fragments: December 21'
link: https://martinfowler.com/fragments/2026-12-21.html
source: martinfowler-com
published: 2026-12-21T20:38:00Z
updated: 2026-12-21T20:38:00Z
first_seen: 2026-12-21T22:56:50.768617745Z
authors:
- Martin Fowler
content: extracted
html: 2026-12-21-fragments-december-21.html
remote_preview:
  url: https://martinfowler.com/fragments/fragments-thumb.png
---

Here’s a second batch of notes from the [Thoughtworks Future of Software Development Retreat](https://martinfowler.com/bliki/FutureOfSoftwareDevelopment.html) in Rishikesh.

In one conversation about AI my interlocutor observed that the limit on how fast you can make a car go is its brakes. That brought to mind a rare thing for me - a sporting analogy. In the 60’s and 70’s Formula 1 cars had powerful engines, but the safety measures didn’t keep up. So during that period a couple of drivers a year were killed, until the sport got safety under control. We seem to be in this mindset at the moment, engines full-steam ahead, but little care about the consequences. While I’m generally wary about regulation, I do think something is needed when we consider how dangerous these tools can be. Until then, our situation feels rather like [this classic cartoon](https://static0.cbrimages.com/wordpress/wp-content/uploads/2025/02/the-far-side-wings-fall-off.jpg).

 ❄                ❄

As we created the agenda for the event, someone said how happy they were to notice that at all three events, there was a session on the challenges faced by people entering the profession, given that the traditional career entry work seems to be going away. The session started as it usually does with the worry - big Indian IT announcing that they will not be hiring new graduates. That wasn’t the reaction across the room, some of us are hiring new grads, folks from a bank said they wanted to do this to help them in-source talent.

There were contrasting thoughts about the experience shape of the IT workforce. Most organizations have a pyramid of seniority, lots of junior developers, tapering to a few senior folks. Some people felt this would change to a column, with even numbers at all grades. Others thought it might be a diamond as junior hires withered the bottom of the pyramid.

The opposite, an hour-glass, was also suggested. The hour-glass scenario considers new grads to be valuable as they are more comfortable with agents, and more open to learning how to work with them. The senior folks are valuable because they best know how to steer [The Genie](https://martinfowler.com/articles/who-is-llm.html). It’s the folks in the middle, that get frozen out.

In these conversations, I question whether people are conflating ability and experience. While it’s true folks usually improve their abilities as they gain experience, I’ve known plenty of junior developers who have greater ability than people with years of engineering under their belts. That was very notable in the early years of my time at Thoughtworks when our fresh-out-of-college developers were often better than client staff who had been decades in the industry. Agents amplify these differences. My suspicion is that agents will place a greater premium on ability: the judgment and critical thinking that allows a human to guide the agents.

One bank said they were still hiring grads, but were putting more investment into developing their skills. But perhaps the greatest challenge we have in this situation is the lack of curriculum. Since we don’t yet understand what [agentic engineering](https://martinfowler.com/bliki/AgenticEngineering.html) really looks like, we don’t know how to train people to speed up their acquisition of these abilities. One idea was the teaching hospital model, get folks out there building things, and have a [thoughtful rotation plan](https://martinfowler.com/bliki/Rotation.html) so they can see different aspects of the work. In pre-agentic days, writing code was a key part of this, but writing code was more a vehicle to help people learn the really important judgment which is what really matters. We have to figure out how to teach that judgment without the coding - and that might be more efficient.

One path is the kind of thing Unmesh and I explored as [expert generalists](https://martinfowler.com/articles/expert-generalist.html). Assess and train people based on developing the skills we identify there. One person mentioned how they assess curiosity by asking what books they have read, who they follow on line, what they have built and written about.

 ❄                ❄

Many times I’ve heard about impressive things agents have built for small organizations, or in the lab. But for larger enterprises any staging environment is [just a glorified laptop - only prod is prod](https://x.com/mipsytipsy/status/1822877010894758096). So I was motivated to join a discussion of what happens when we push agent-built software to production.

One group uses AI to troubleshoot issues with their order management system. They have a batch of written skills to guide the agents to resolving cases. For some, agents can be trusted to gather information and recommend further steps, but not yet to actually carry those steps out.

LLMs are used for regular housecleaning: updating documentation, analyzing last weeks logs creating a report on problems, reviewing code bases to identify and fix problems.

Distributed systems are notorious for problems, they have been a source of annoyingly non-deterministic behavior long before LLMs. In the past it was difficult to create a test environment that could act as a [fully deterministic test harness](https://martinfowler.com/articles/deterministic-simulation-testing.html) to investigate problems and run deterministic tests. LLMs lower the cost of doing that. Such an environment helps debug problems, but also raises the question - can we share production data with an externally hosted LLM?

 ❄                ❄

What are things that people are commonly doing wrong with agents? Here’s some views that came out. (It was labeled as a session about anti-patterns, [but I use that term narrowly](https://martinfowler.com/bliki/AntiPattern.html), and we covered more.)

With agents able to generate so much, *we shouldn’t try to read the code*. It just shifts the bottleneck from writing code to reviewing code. That doesn’t mean people shouldn’t understand what an agentic codebase does, instead they need to use other mechanisms to do that. The right kind of tests make a difference, this also explains the growing interest in formal methods. I agree that trying to read all the code, or even most of the code, isn’t making sense any more. But it still strikes me to be valuable to understand key sections of logic, or to do randomish spot checks to assess the overall code health.

*We should not try to reuse harnesses.* This view considers the best harnesses to be tightly aligned to the problem we are working on. Indeed, if an attitude is to avoid reading the code, the core engineering effort is all about building the right harness (and other machinery) that matches the problem. While [harness templates](https://martinfowler.com/articles/harness-engineering.html#HarnessTemplates) may be valuable, a rush to create templates is a smell, one that’s especially pungent if they come with a mandate to use them. This resonates with me, for my whole career I’ve been wary of any attempts to declare the The One Methodology or The One Architecture for software systems. Such pronouncements were a major motivation for my involvement in the [Agile movement](https://martinfowler.com/articles/newMethodology.html#ManagingAPeopleOrientedProcess) and for [writing P of EAA](https://martinfowler.com/books/eaa.html).

And talking of reuse, *we should not reuse code any more*. Instead of building on a library, we should ask [The Genie](https://martinfowler.com/articles/who-is-llm.html) to build our own version of the library, without any features we’re not using, and tuned for our environment. There’s an irony here, often the key to doing this is with an open source system where agents have access to the source code, or to tests. Even without this access the ability to use an existing piece of software to help generate characterization tests is very helpful. (But bear in mind my point from the [last set of fragments:](https://martinfowler.com/fragments/2026-12-15.html) often we use other code for its knowledge for or accountability, rather than the code itself.)

One implication of not reusing code is that we are reusing specs (or at least tests). But that just raises the question of whether such specs and tests become the code. After all code isn’t just instructions to the machine, it is also (perhaps more importantly) our [conceptual model of the problem domain](https://martinfowler.com/articles/what-is-code.html).

Does this mean platforms and platform thinking should go away too? One attendee posited that instead of building platforms we should instead have a collection of small reusable components that we can easily plug together. That sounds like the unix model of small programs piped together - but to me, that is a platform.

*Don’t use an LLM when a [computational](https://martinfowler.com/articles/harness-engineering.html#ComputationalVsInferential) system would do the job just as well.* Computational systems are faster and more economical, so we should only use inferential software when we cannot get our agents to build something computational. Rather than getting an agent to build a chair, we should make an agent build a deterministic chair-making machine, using that machine to make chairs tailored for each of our guests. The tailoring is key here. The fundamental problem with the metaphor of software factories is that factories are built to create many copies of the same thing. But in the digital world we don’t need agents for that, we just use `cp`.

*When agents generate so much code so easily, they make it easier to duplicate logic.* Duplicate logic is still a problem with agents. While agents may be powerful enough to absorb many copies of the same logic, that’s still unnecessary tokens. And the risk of subtle inconsistencies doesn’t go away. Regular sweeps of a code base to remove duplicate logic may be necessary to control this.

As my colleague Birgitta pointed out, LLMs don’t just raise the level of abstraction, they also move it [sideways into non-determinism](https://martinfowler.com/articles/2025-nature-abstraction.html). That shift worries a lot of engineers, but *we shouldn’t be worried about non-determinism*. After all human programmers are every bit as non-deterministic as agents, as any product manager will testify. I disagree. Yes programmers are non-deterministic, but they produce a controlled product (code) that is deterministic, and with versioning, we can track its changes. If agents go directly from ambiguous specs to execution, we don’t have a reproducible record of what logic ran, and how it might subtly change. If that affects our user-experience workflow, that may not be a problem. But if it changes how money flows through accounts, or who can access private information, it could easily turn into one.

Many agentic teams take advantage of the high productivity of agents to produce a lot of tooling to support the engineering effort. In many ways this warms my heart. I’ve long been a fan of [internally reprogrammable](https://martinfowler.com/bliki/InternalReprogrammability.html) systems that encourage developers to build tools to tailor their development environment to their specific needs. But will *all of these tools exert a maintenance cost that undermines the value they provide?* Much depends on how agents can manage all this tooling and help keep it under control. (I should really see if an agent can clean up my emacs config.)

*We should not provide user-interfaces.* Software that’s used widely in an organization should only provide APIs to data and services. Users will use agents to create custom UIs for their own use, UIs that fit to a user’s specific needs and preferences, both in information display and personal work-flow. This resonates for me, I’ve long resisted using information dashboards - I’d rather have a way of getting the data, then write an rmarkdown file to create my own display, if nothing else because I prefer [distributions over averages](https://martinfowler.com/articles/dont-compare-averages.html).

Many of us have found AI to be useful, but despite its benefits *we should avoid forcing it on people*. People get the best value with these tools when they try them at their own speed, even if it’s slower than us AI-pilled folks would like.

* * *

Some of my colleagues have written a post coining the term [Hyper-Agentic Engineering](https://hyperagentic.org/) to describe their approach to agentic engineering.

> As practitioners of Hyper-Agentic Engineering, we believe that agents can do all the technical execution and produce high-quality software faster, and that this pace holds as the software grows. This works only if people direct the agents, build the agentic machinery and stay accountable for outcomes.
>
> A change that took a day can now take minutes, so the constraint changes from writing code to deciding what the code should do and proving that it works. Hyper-agentic teams differ from other teams that use agents in three ways:
>
> - Agents do the technical execution. People set intent and judge outcomes. Agents write the code, the tests and the infrastructure.
> - Software built for production from the start. The team keeps the codebase ready to release and quick to change.
> - Machinery built with the software. The whole team chooses and tailors the machinery that protects what the software does and enforces the qualities it needs.
>
> The investment compounds as the team builds. Once the software is built, the machinery becomes its support tooling: agents monitor and operate it, and make whole classes of fixes unattended.

The post elaborates on this through nine principles and thirteen values. They distinguish their approach from either teams that inspect all changes to the code and those that ignore the code entirely.

* * *

Paul Ford is points out the [LLM UIs are following a well-worn path of complexificaiton](https://ftrain.com/aboard-the-ai-interface-mess).

> Every software revolution starts with a promise of tremendous simplicity. The early web was HTML pages and…that’s it. Then came images, and it’s been a mistake since then….
>
> This pattern always happens. Cloud computing was supposed to be radically simple. You’d get a few services, config a few settings, and never manage another server ever again. Fast forward a few years, and Amazon had dozens and dozens of little icons, one for each service, all with weird little names that boggle the mind, like EC2 or Route 53, Athena or MediaTailor. It’s now a full-time job just to know what they are.

When we started using LLMs they were just a text box, some folks still just use a terminal. But

> Look at the ChatGPT Codex screenshot. Seems minimal, right? But look more closely. It’s got Dot and Space, whatever those are, and Code Review and Plugins. Who knows what’s inside Plugins! Could be a whole universe. And then there’s “More,” always the sign of product-management failure. A “More” link means a product manager lost a fight.

It finishes with a nice test for when we’ll recognize the singularity

* * *

Monalisa Foster doesn’t want Claude (or any AI) to write articles for her, but she has [experimented with getting it to do some fact-checking](https://monalisafostertheauthor.substack.com/p/i-let-claude-edit-pangram-caught?r=3nw8jv&utm_campaig)

> When I asked Claude to edit the paragraph it fact-checked, it also touched other things it shouldn’t have. I could tell even without running a compare-docs.
>
> This is why I keep telling people not to let LLMs touch their stuff. It’s like your creepy uncle and it lies about what it’s doing.

She ran her entire text through Pangram, and it replied that the text was 70% written by AI. The only bits that weren’t flagged were *“the parts that Creepy Claude did not touch at all”*.

> Even in places where Claude did very little editing, such as tightening a phrase, cutting a word, changing a few words at the beginning of the sentence, and stripping contractions, the edits didn’t register as AI-assisted, but as AI-generated, and it caught every one of them.

This is more evidence for my current stance that writers should not let any generated text into their prose, even small suggested edits. While I’m still wary of Pangram, my skepticism is fading. And if it becomes normal to [watermark AI-generated text](https://www.economist.com/science-and-technology/2026/11/30/watermarking-ai-generated-text-is-getting-easier) (which I believe it should), that will be even more reason. It’s one thing to use AI as a sense or fact-checker, but quite another to copy any suggestions it has the temerity to make.

* * *

Zied Guesmi has more evidence that [healthy code is good for agents too](https://levelup.gitconnected.com/the-cost-of-messy-code-for-ai-agents-in-numbers-abb3ddcbebe9).

> I gave Claude the same 5 coding tasks on two variants of one app, one clean and one messy. On messy code, a run uses 31% more tokens on average and makes 54% more tool calls. A tool call is one action by the agent, such as a file read, a search or an edit.
>
> Coding all 5 tasks once takes about 1.55M tokens on clean code and 2.04M on messy code, about 480k more.

* * *

Dan Shapiro discovered that [LLMs smuggle expected values into internet searches](https://www.danshapiro.com/blog/2026/12/search-smuggling/). He asked LLMs to determine information about billing rates of therapists, and found more than half of the LLMs added a numeric value to their internet queries, thus getting responses that confirmed their suggested number. These rigged searches meant they returned the wrong answer.

> If you’re relying on an agent to research a number that isn’t already neatly published, checking its sources won’t save you. Check what it typed into the search box.

* * *

Gurwinder Bhogal uses the Borges short story [The Library of Babel](https://en.wikipedia.org/wiki/The_Library_of_Babel) as a launching pad for an essay on the [how we can nurture understanding as LLMs inflict a locust swarm of text upon us](https://www.gurwinder.blog/p/the-most-enlightening-words-youll). It’s a dense article, and I’ve only read it enough to believe I’ll gain more from re-reading it. Gurwinder ponders that given this Library of Babel contains every book that can possibly be written - what would be the most insightful book?

He begins with Shannon’s theory of information, equating information to surprise - insight appears when we learn something we didn’t know before.

> The most informative possible book would by definition be maximally unpredictable while remaining meaningful. It would shatter your existing worldview; explain the most important topics you know least about; name concepts you’d never thought to name; subvert expectations by connecting seemingly unrelated things (bisociation), presenting familiar things in unfamiliar ways (ostranenie), and ending statements in ways that dramatically change their meaning (paraprosdokian); and all along it would keep you guessing with a constantly inconstant barrage of narrative twists.
>
> Twists like this one: the world’s text is becoming less surprising, and hence less informative.

LLMs generate text using a certain degree of randomness. If the randomness is too high, they generate gibberish, so they are somewhat predictable, something that we can sense in LLM Voice. Human writing is also mostly predictable, but with occasional burst of surprise. As [Will Wilkinson](https://bsky.app/profile/wlknsn.xyz/post/3m5tnpfqpgs2e) put it: “the very best writing ‘defamiliarizes’ the familiar – makes it fresh, conjures it anew, etc. But LLM outputs are an averaged rehash of the familiar, by design.”

Gurwinder considers that this phenomenon is more dangerous than merely boring prose. LLMs may be acting liking the Newspeak Dictionary and smoothing away the valuable wrinkles in human writing and thinking. As he puts it: *“By tuning LLMs to be banal, we risk them returning the favor.”* And that’s somewhat deliberate, LLM writing is often preferred by readers, because people seek comfort in their writing. It’s hard mental work to have our fundamental understanding of the world be challenged, so we seek information that we can easily fit into our existing world-view.

> LLMs are a rich source of consonance because they commonly tailor their responses to validate a user’s beliefs. But they fit our expectations not just in what they say, but also how they say it. Since they replicate the most common patterns in language, they rely more heavily than human writers on time-tested rhetorical tricks, narrative devices, and stock phrases. An experienced reader is so familiar with these tropes that they find them cliched, which is why readers with a creative writing background more often prefer human writing to standard chatbot writing in blind tests.

Consequential surprises are challenges for us to deal with, so the most enlightening book in Borges’s library would *“continually force you to readjust your beliefs to understand it, and whenever you thought you understood, it would subvert your expectations again. Put simply, the most enlightening book imaginable would be deeply annoying.”*

Surprise is one of three key ingredients of Gurwinder’s quality of information. The second is compressiveness: how we reduce the massive amount of sense data we absorb every day into mental concepts that allow us to navigate the world. The third is predictiveness, the ability to accurately infer from what we know to new information in the future or our unknown past.

But while these factors describe the potential for a text to be enlightening, they leave out a key factor - the reader, and the reader’s capacity to be informed.

> When we read, we don’t mine meaning, we forge it. The raw material of all information is questions, and not just the yes/no kind. Every statement asks us what it implies, where it came from, why it was said, what it says about its source—and we answer, and make the message whole, using our own vocabulary of experiences.

So Gurwinder considers it vital for readers to increase their *informability*. The key to doing this is to read more: *“books don’t make you smarter by telling you what things mean, but by gradually training you to work out what they mean, which makes you better at working out what anything means”*

To read more, we to develop a love of reading, so we enjoy spending the time building up our mental muscles.

> A crucial caveat, though, is that you shouldn’t confuse what you love with what makes you comfortable. The value of reading, as opposed to listening, is that you can stop after any sentence to chew on it. For a listener, every sentence ends in a period. Even the questions. But for a reader, any sentence can be adorned with a question mark or ellipsis… and thereby become a detour from the presented narrative into imagination. And it’s that effortful imagining, more than the reading itself, that trains your ability to think enlightening thoughts.

My notes here are a severe compression of Gurwinder’s original, reducing nearly 9000 words by an order of magnitude. I’m sure it isn’t a lossless compression.

(And I love that he drives many of his arguments by referring to books that only exist in The Library of Babel.)

* * *

And in case the rock you live under doesn’t have a link to xkcd - [3338 is wonderful](https://xkcd.com/3338/).

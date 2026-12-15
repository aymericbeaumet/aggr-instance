---
title: 'Fragments: December 15'
link: https://martinfowler.com/fragments/2026-12-15.html
source: martinfowler-com
published: 2026-12-15T14:29:00Z
updated: 2026-12-15T14:29:00Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- Martin Fowler
content: extracted
html: 2026-12-15-fragments-december-15.html
remote_preview:
  url: https://martinfowler.com/fragments/fragments-thumb.png
---

Last week, we held another [Thoughtworks Future of Software Development Retreat](https://martinfowler.com/bliki/FutureOfSoftwareDevelopment.html) event, this time in Rishikesh, India. I was particularly happy to attend an event like this in India, since I haven’t heard enough Indian perspectives on the rise of [agentic engineering](https://martinfowler.com/bliki/AgenticEngineering.html). India is a major center of enterprise software development, so their perspective is important. As usual, I could only attend a few of the open-space sessions, but here are some of my notes on what we discussed. The session was held under the [Chatham House Rule](https://www.chathamhouse.org/about-us/chatham-house-rule), so I won’t attribute any comments (but if you want to be attributed, let me know).

 ❄                ❄

We talk about the power of agents, but what ROI have folks seen so far? There were several examples about gathering information from unstructured data - such as [Bayer gathering information for pre-clinical trials](https://martinfowler.com/articles/reliable-llm-bayer.html) from years of PDF reports. A common pattern seen for this was to do as much data extraction as possible using [computational](https://martinfowler.com/articles/harness-engineering.html#ComputationalVsInferential) techniques, and then to layer the inferential tools on top of them. Since computational tools are faster and cheaper, it pays to do as much work with them as possible.

There was less examples so far on agents actually carrying out important tasks. One was using agents to optimize a marketing campaign, which involved both investigating options and setting up campaign activities across multiple web environments.

On the darker side, agents are giving useful support to scammers. AI tools have made it much easier to create scam campaigns that are both more sophisticated and have greater reach. This is a consequence less of super-intelligence and more of AI’s super-persistence.

Chatbots are becoming more effective, but at a cost of responsiveness. Less intelligent chatbots can respond in a second or so, but with AI hooked up, we are talking more like ten seconds. This isn’t just because of the cost of a turn with a model, but all the guardrails that are needed to ensure nothing bad happens. A single query from a user to a model can easily involve a dozen or more calls to guardrail systems. Such guardrails benefit from the movement to create more narrowly focused AI tools. These can tokenize in different ways than classic LLMs and provide higher accuracy and faster response time.

 ❄                ❄

Are agents making integration harder? Agents provide a flexible and tenacious way to access data and systems, but lack the accuracy of computational tools. They can find data that’s otherwise hidden, but is that data accurate? AI has a bad habit of assuring us it understands things when it really doesn’t - it’s trained to not be humble or skeptical about its knowledge. We see problems when agents find data but don’t provide information on the provenance of that data. This issue is made worse by AI building systems that duplicate business logic, making it harder to get consistent answers.

The abstractions to understand data and systems is, if anything, even more important now, such as a [context layer](https://martinfowler.com/articles/making-data-ready-for-agentic-ai.html#context-layer). One company’s CEO spent significant time aligning terminology across the enterprise. That work made integration much simpler.

One participant measured integration hell for 6 years at a large enterprise. They found 60% of cycle time was due to integration issues, leading to the phrase “integration is where design happens”.

Several folks have found [data contracts](https://martinfowler.com/articles/data-contracts.html) useful. But there are concerns about important implicit expectations that are missing from contracts. It’s not clear how many of these problems are inherent limitations of data contracts or due to under-skilled use. AI tools can help here by building fuzzy tests for contracts, and by inspecting source code and even binaries to find unstated conditions.

Some considered AI will encourage contract-less integration, particularly of unstructured information. My take on that is that we should separate concerns: have discrete steps for extracting structured information from documents, and integrate with that structured extracted data.

There was a general view that enterprise landscapes should be simplified by reducing the number of applications and services present. I’m not entirely agreeing with this - I think the best route is many small services with a good mechanism to compose them together. The common example is the unix command line where pipelines compose many small tools. The tricky part, of course, is finding a good composition mechanism.

Jev can be handy as a first pass to consider which systems may needed for integration.

 ❄                ❄

Since agentic engineering allows people to be way more productive when building things, does this lower the value of packaged software for business functions?

When we buy software, we’re not just buying the code, we’re buying the knowledge in the code. Do we really want to figure out the arcane edge cases in order management ourselves, or take that knowledge (and software) from a vendor who is familiar with all that? We still need to base our thinking on how much of a process is particular to our organization - and giving us competitive advantage - and how much is industry-standard. Buying software also buys accountability, who is responsible for ensuring we are up-to-date on all the tax rules?

Many enterprises made the mistake of outsourcing all their technical capability to vendors. This removes their ability to make sensible build/buy decisions. A problem that’s been exacerbated by the rise of LLMs

When we send information to an agent, the agent learns. But we need to ensure *we* learn. Some big organizations have made big investments with the big AI companies’ agents, but this may be a mistake. They are giving critical information to agents controlled elsewhere, including a lot of first party data on customers and products. The need to keep data confidential is an important reason to build rather than buy \[but wasn’t this always true with SasS systems storing corporate data?\]

Many organizations are deeply annoyed with their package vendors, who often raise prices or force upgrades on us - such as SAP pushing companies to take on the latest version when it helps them more than us. The pain of that lock-in increases our desire to build our own.

The biggest barrier to building our own software is the barrier between technology and business. Agents don’t change that, and if that barrier is still in place then that bottleneck continues to hobble in-house software. For some, we see business people becoming the primary builders of software, but will this energy dissipate once they are spending more time maintaining than building new stuff?

 ❄                ❄

[LLM Voice](https://martinfowler.com/bliki/LLM-Voice.html) is known for inserting phrases like “spectral presence”, but if there was such a thing at this gathering it was the backdrop of security crisis caused by LLM-fuelled hacking. Everyone was worried about it, and commenting on the immense load it was placing on defensive security teams. Several invitees were unable to attend specifically due to this problem.

We observed that teams that follow a zero-trust approach to security architecture, and follow [practices that build security thinking into software development from the beginning](https://martinfowler.com/articles/agile-threat-modelling.html), were coping better against the cyber-attacks.

Not just did we note the immense scale of the problem, folks also felt that the attention in the media was much less that the problem warranted, often because enterprises do not wish to publicize how vulnerable they are.

* * *

Has [Kent Beck had enough of The Genie?](https://newsletter.kentbeck.com/p/human-needs-genie-needs)

> Emptiness. I would get to the end of a day of augmented development & feel empty. Not tired. Not satisfied. Not even just exhausted. Empty. Numb. Something was wrong.
>
> Some days were good. Some days the genie helped me do things I know I couldn’t do on my own. Those days felt like magic.
>
> Then the genie would do something stupid or something deceitful & I would be right back in fear, paranoia, frustration, anger, sometimes fury. Then I’d realize that what I had spent an hour trying to get the genie to do I could have done with my meat fingers in 5 minutes. And back would come the wave of numb.
>
> Enough.

Kent has been experimenting with [The Genie](https://martinfowler.com/articles/who-is-llm.html) for 18 months or so, and has said he’s had more fun programming than ever in the process. But now he’s getting tired of the human adapting to the needs of the machine. For the next month he wants to focus getting The Genie to respond to human needs.

* * *

Like many folks, I’ve complained about [LLM Voice](https://martinfowler.com/bliki/LLM-Voice.html) and how I’m repulsed when I read stuff I’m sure is generated by The Genie. But Marcus Olang’ points out where this voice comes from. [(NYT Gift Link)](https://www.nytimes.com/2026/11/22/opinion/ai-writing-technology-human-colonialism.html?unlocked_article_code=1.V1E.q4Xi.8Dv0hYl0SCUF&smid=url-share)

> I don’t write like ChatGPT — ChatGPT writes like me. Or more accurately, it writes like the millions of us around the world who were taught a very specific kind of English — taught to polish our thoughts into this exact same shape.

Olang’ learned English in Kenya, and was taught the same habits that LLMs have learned - reinforced by using English-speaking people from developing countries to help train the models.

> So how did this everyday word in Nairobi \[Delve\] become a chatbot’s biggest tell? Well, maybe it’s because when A.I. companies needed cheap labor to help teach their new machines how to distinguish between “good” and “bad” writing, guess who they hired? Data workers in Kenya, for a couple of dollars an hour.

At this point I should mention that I use “delve” quite a bit too - you’ll find it in many of the articles I’ve written here, written long before LLMs crawled out of the ocean. (A quick search found it in twenty pre-LLM articles, which surprised me because I thought I’d find more.)

 ❄                ❄

In a similar vein, Lawrence Lessig criticizes those who shame people for using AI to write by [pointing out that ghost-writing is hardly new](https://x.com/lessig/status/2117700723345338412).

> The point is that we live in a society where all sorts of important people constantly use others to do their writing and speaking and preparation for speaking. All of us have adapted to that reality by ignoring the fact that the writing is not done exclusively by the person said to have written the work. All of us understand these important people have other people working for them.
>
> So why don’t ordinary people get the same privilege?

Lessig is critical of slop, but asserts that the problem with slop is that it’s slop - whether generated by genies or humans. He firmly states that he writes his own words, but doesn’t agree that those who don’t should be shamed for it.

My biggest issue with folks using AI at the moment is LLM Voice, and the uncanny valley effect it has on readers (acknowledging Marcus Olang’s concern above). If LLM’s writing no longer has that voice, then that criticism goes away. But the problem remains that writing is tied to thinking, and outsourcing your writing to another - whether machine or person - carries the risk of weakening your thinking, especially if it becomes a habit. My opinion is that we should always credit the actual writer of a piece, and be clear in acknowledgments the various roles others should play. Lessig’s post points that we haven’t done that enough in the past, maybe the rise of LLMs will make us more careful about that in the future.

With respect to the legal system, Lessig thinks that AI can be a force to improve it, because so much of it is so awful at the moment.

> I desperately hope lawyers always read and write by hand. I am confident that if they don’t, the practice of law will be weakened. But I’m also quite confident that if every brief in the Courts of Appeals—and possibly the Supreme Court—were written by at least the best models today, the quality of briefing on average would rise substantially.

* * *

Paul Krugman *doesn’t* think that AI is going to lead to [a few companies making vast profits](https://paulkrugman.substack.com/p/the-world-is-moatless?utm_source=post-email-title&publication_id=277517&post_id=229119456&utm_campaign=email-post-title&isFreemail=false&r=ezu25&triedRedirect=true&utm_medium=email). For those who can’t see beyond the paywall, his argument starts with the history of productivity gains in the computer era. The big jumps in productivity happend around 1995-2005, since then they were reduced due to the appearance of the “FAANG” - big tech companies like Google, Facebook etc.

> What made these companies so profitable? They didn’t necessarily offer wonderful products or services. Microsoft, which wasn’t one of the FAANGs but pioneered the logic of their profitability, is famously unloved….
>
> …developments in information technology, especially after 2005, only delivered modest gains in productivity, but fostered powerful network externalities that created quasi-monopolies. These network externalities created moats around these quasi-monopolies, allowing them, once solidly established, to extract huge profits by charging high prices and/or degrading the quality of service — Cory Doctorow’s famous process of “enshittification.”

He thinks AI companies won’t be able to create a FAANG-like quasi-monopoly due to the presence of open-weight models, which may not be as good as frontier models, but will be good enough for most purposes. He quotes data showing that while closed-weight models supplies around 70% of token in late 2024, now they only supply 20%. Furthermore costs of switching models are minimal.

(I find Krugman’s freely-available daily posts are too often overly polemic and partisan to be that interesting, but his Sunday “primers” are more nuanced and usually worth reading.)

* * *

The Economist reports on several studies that indicate that [it’s not AI that’s hammering graduate jobs](https://www.economist.com/finance-and-economics/2026/12/03/is-ai-to-blame-for-the-graduate-recession). Instead the culprit may be remote work

> Remote work makes it harder to turn conscripts into pros. With fewer opportunities to learn by osmosis, rookies take longer to become productive, making them a less attractive investment…Supervising inexperienced workers is likewise trickier from afar, putting a premium on recruits who need little hand-holding.

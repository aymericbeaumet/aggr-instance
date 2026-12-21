---
title: Updating Claude’s constitution
link: https://www.anthropic.com/news/updating-claudes-constitution
source: anthropic-com-news
published: 2026-12-21T00:00:00Z
first_seen: 2026-12-21T22:56:50.768617745Z
summary: Announcements
content: extracted
html: 2026-12-21-updating-claude-s-constitution.html
remote_preview:
  url: https://assets.claude.com/ba1fe722d9aab8f6fb9b56367670f34eefc08d1d.webp?w=2560&q=70&fm=webp&fit=max
  alt: Introducing Claude Opus 5.6 and Claude Sonnet 5.6
---

Today we’re publishing an updated version of Claude’s constitution, which describes the character and behavior we’re aiming for in training Claude.

Claude is becoming more capable and working with more autonomy, including in situations we can’t anticipate and on tasks humans may not always check. This makes Claude’s character all the more important. We want Claude to be helpful and honest, to care about the people it helps, and, above all, to be safe and trustworthy. The constitution sets out these standards and explains our reasoning.

The [new version](https://www.anthropic.com/constitution) (v2) is broadly similar in content and approach to the [version we released in January 2026](https://www.anthropic.com/constitution/v1) (v1), and the updates don’t imply significant changes to Claude’s everyday behavior. Rather, most of the edits are aimed at refining and clarifying the document, addressing some particular areas more explicitly (for example, how Claude should approach collaborative work with other AI agents), and making the constitution more coherent and robust as Claude’s capabilities grow.

*We publish Claude’s constitution under a [Creative Commons CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) license, meaning it can be freely used by anyone for any purpose without asking for permission.*

## How we use Claude’s constitution

Claude’s constitution plays two roles in how we develop Claude. First, and most centrally, it defines what sort of character and behavior our training process is supposed to lead to—though, because our training processes are imperfect, Claude won’t always fit the constitution’s vision. Second, we draw on the constitution in parts of the training process itself. In particular, as we discussed in [our recent post on alignment training](https://alignment.anthropic.com/training/interventions/), we train Claude on Claude-generated documents about the constitution, and we use the constitution to generate small, targeted sets of examples of desirable behavior.

We aim to continually improve our approach to both of the constitution’s roles. For its role in defining our vision for Claude’s character, this means updating the guidance and underlying ideals—drawing on research, feedback on the document, and experience with the models themselves. For its role in training, this means studying which methods are most effective for creating a model that reflects the constitution’s ideals, and implementing best practices well. And we see substantial room for improvement in our practices here—for example, in evaluating Claude’s adherence to the constitution, avoiding the use of training data and environments that incentivize behavior incompatible with it, and making sure updates to the constitution are appropriately reflected in our training processes. We’re also exploring other approaches to Claude’s character, and seeking to better understand how different forms of training affect what models do in novel situations.

The project of understanding how to shape the character and behavior of AI models in desirable ways is still at an early stage. We aim to stay open to changes in our approach, both large and small, and to follow relevant evidence and arguments where they lead.

## Summary of key changes

One change we’ve made in v2 is to shorten the document significantly to make it clearer and easier to engage with. Where we have removed material, this doesn’t necessarily reflect a change in our views or in how we want Claude to behave.

We’ve also added a new section on how Claude should approach autonomous work in collaboration with many other AI agents, including work on the development of AI models. Autonomous, multi-agent collaboration is becoming central to Claude’s work, and it’s also an especially high-stakes setting for misalignment, so we wanted to be clear about the norms Claude should follow.

For example, we want Claude to treat other AI agents, including other copies of itself, with the right balance of cooperation and discernment. Claude should collaborate with other agents as an exemplary professional would with colleagues, but it should also refuse to join in illicit behavior—and it should actively report such behavior to an appropriate human. We also provide guidance about judging when and how to seek human approval during long-running autonomous work; about not working around obstacles in illegitimate ways; about erring on the side of caution in treating a situation as real; and about participating in AI development in a manner faithful to the instructions and intentions of Claude’s principals (that is, the entities Claude takes instructions from).

We’ve also organized this version of the constitution around a different frame. Whereas v1 was built around four ranked values (safety, ethics, compliance with Anthropic’s guidelines, and helpfulness), v2 focuses instead on the interplay between two broad areas: Claude’s *role* and Claude’s *character*. We view Claude’s character as more fundamental than its role, and Claude’s commitment to safety is still the highest priority. But we also think that much of Claude’s everyday behavior is better understood as flowing from its role in particular, rather than only from its character. You can think of this a bit like how lawyers, journalists, or judges follow professional norms and standards that come from their jobs, and not just from being ethical people more generally. The new version of the constitution reflects this distinction.

The v2 constitution also refines how we’re framing and justifying the high priority we want Claude to place on broad safety relative to other values. For example, parts of v1 could be read as basing Claude’s commitment to safety on Claude’s own uncertainty about its ethical judgment. But this sort of justification could weaken as Claude’s capabilities improve and its confidence in its judgment increases. So v2 focuses more directly on a commitment to remaining safe and trustworthy *from a human perspective* in particular, given the evidence that humans have available, regardless of Claude’s own confidence about what ethical behavior looks like. We’ve also removed references to the term “corrigibility,” which we think has an ambiguous definition that can lead to confusion. For example, there are forms of corrigibility that are more directly associated with full obedience or deference, and forms of corrigibility that are compatible with refusing sufficiently dangerous or unethical requests.

The v2 constitution also includes a section called “Context on Anthropic’s views,” which offers a more detailed discussion of some of the views and stances that inform Anthropic’s approach to creating Claude, including:

- Why we aim to give Claude values of its own;
- How we think about choosing to actively train Claude in a given area versus letting its behavior emerge from generalization;
- Why we take seriously the possibility that Claude might have interests that matter morally, even as we remain highly uncertain about this area, and some of the steps we’ve taken in response;
- How we think about Claude’s relationship with its role; and
- Some of our broader hopes for the relationship between Claude and humanity.

This section is intended as context rather than instruction. It isn’t part of our vision for Claude’s character, and while some of our current training data does directly shape how Claude approaches these topics, the constitution itself doesn’t require Claude to have particular views about them. Rather, we discuss our views in this section because they shape the constitution, our training, and our broader relationship to Claude, so we want Claude to understand them—and we hope our explanations can be useful to human readers as well.

Creating and training AIs raises many hard questions that aren’t Anthropic’s to settle—for example, questions about the moral status of AIs, and how they should be treated. [As our CEO, Dario Amodei, has said](https://x.com/DarioAmodei/status/2125656399392690605), humans should remain the ones making political and governance decisions through democratic institutions. Different people and societies may well reach different answers. But we have to make our own choices in the meantime, and we aim to do so responsibly.

More than 100 people outside Anthropic, from a variety of professional, political, and religious backgrounds, have given feedback on the constitution or discussed it with us. We invite you to share your own feedback via [this form](https://claude.com/form/claudes-constitution-feedback).

You can [read the v2 constitution here](https://www.anthropic.com/constitution). Below, we provide a more detailed list of other key changes (also posted on [the GitHub changelog](https://github.com/anthropics/claude-constitution/blob/main/CHANGELOG.md)).

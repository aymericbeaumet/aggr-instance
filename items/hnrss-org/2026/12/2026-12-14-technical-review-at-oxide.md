---
title: Technical Review at Oxide
link: https://rfd.shared.oxide.computer/rfd/0801
source: hnrss-org
published: 2026-12-14T19:25:33Z
updated: 2026-12-14T19:25:33Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- steveklabnik
content: extracted
html: 2026-12-14-technical-review-at-oxide.html
---

Why do we seek and provide review of our work? As with so many things, it’s worth taking this apart in terms of our values — provided here in rough priority order with respect to review.

### [Responsibility](https://rfd.shared.oxide.computer/rfd/0801#_responsibility)

At Oxide, we have a responsibility to the customers that depend on us. This means a responsibility for the artifacts that we create for them: we owe it to our customers and to ourselves to make sure that we have put forth our best effort for their creation and correctness. We also have a responsibility to our future selves to create our artifacts in such a way that options are neither unnecessarily foreclosed upon nor artificially preserved.

Review is an essential expression of this responsibility, and it starts with **self-review**: for any artifact, the responsible engineer owes it to themselves and their reviewers to review it thoroughly on their own before soliciting review from others.\[[1](https://rfd.shared.oxide.computer/rfd/0801#_footnotedef_1 "View footnote.")\]

### [Teamwork](https://rfd.shared.oxide.computer/rfd/0801#_teamwork)

Review is also an expression of our teamwork — that none of us truly endeavors alone. Review allows us to share the cognitive load of the immediate work and to clearly express that all of us together own the result. While the greatest expertise for a body of work can still be expected to lie with the responsible engineer, review allows us to transcend single individuals when the work needs to be supported or expanded upon. Review helps this twofold: not just by getting reviewers exposure to work they might not have otherwise had, but also by assuring that an artifact has the approachability necessary to allow a team to stand behind it. (That is, many review comments distill down to a request for a better comment explaining the inner workings of a particular mechanism!)

There are further, subtler ways that review bolsters teamwork. For example, by way of reviewing the work of a peer, one’s *own* engineering work is often enhanced. This can happen in direct ways (where the reviewer’s work directly interfaces with the reviewed work), but indirect ones too: the reviewer may well draw inspiration from the code that they review, choosing to incorporate particularly successful techniques or approaches into their own work. More generally, review is an important mechanism to spread and reinforce our engineering norms: it allows us to mentor and be mentored.

### [Rigor](https://rfd.shared.oxide.computer/rfd/0801#_rigor)

It may seem that the most obvious aspect of review is to catch mistakes, so it might be surprising to find rigor ordered after responsibility and teamwork. But the ordering is deliberate: if rigor trumped all, artifacts that are provably correct would need no review. Rigor might be ordered after responsibility and teamwork, but it is no less important than that: it’s a very important motivator for review, taking several forms.

In its most straightforward sense, rigor in review may reveal that the artifact as constructed is incorrect. That is, the review has found a defect — and has done so when it was without customer consequence.

But rigor may reveal subtler issues, whereby the artifact might be correct as constructed, but marginal in some important way. Perhaps it has cliffy performance attributes, becoming [accidentally quadratic](https://accidentallyquadratic.tumblr.com/) under some conditions or inputs. Perhaps the change under review fixes an important defect, but neglects a doppelganger elsewhere. Perhaps there is a pre-existing defect that has been spotted in the review. Finally — and especially important in an age of LLM assistance — perhaps the change as proposed is unnecessarily complicated, making future change impossible or error prone.

All of these are important expressions of our rigor, assuring that we deliver the best possible artifact.

### [Empathy](https://rfd.shared.oxide.computer/rfd/0801#_empathy)

Review is — by construction — a social act, and as such review is also an expression of our empathy for one another. Those doing work must do so with empathy for reviewers, creating an artifact that is not only designed to be executed, but also to be human-comprehensible: to be read and to be understood. Further, it is our empathy for the reviewer that drives us to extensive self-review, assuring that our reviewers are not tasked with cognitive burden that we have not taken up ourselves.

Reviewers, in kind, are guided in part by empathy for the engineer doing the work: is the review comment helpful, or is the work merely not done the way that we would do it? Is it reasonable to ask the responsible engineer to make the requested changes or would those changes be out of scope for their work?

Ultimately (and as outlined by [RFD 113](https://rfd.shared.oxide.computer/rfd/0113)), the determination of what changes to make (or not) is left to the responsible engineer — but it’s important that both reviewer and responsible engineer each have empathy for the other’s perspective.

### [Versatility and Curiosity](https://rfd.shared.oxide.computer/rfd/0801#_versatility_and_curiosity)

We often review — or are called upon to review work — that is not exactly in our domain of expertise. These reviews can be time consuming, but they are healthy for our versatility — and they stoke our curiosity. A review in a new domain is an opportunity to expand ourselves as technologists, and learn how something works!

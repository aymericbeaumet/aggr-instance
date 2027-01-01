---
title: Rust’s LLM policy doesn’t work
link: https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/
source: lobste-rs
published: 2026-12-27T08:19:01Z
updated: 2026-12-27T08:19:01Z
first_seen: 2027-01-01T12:34:52.232919486Z
authors:
- txt.ltdk.xyz via herabit
labels:
- culture
- practices
- rant
- rust
summary: Comments
content: extracted
html: 2026-12-27-rust-s-llm-policy-doesn-t-work.html
remote_preview:
  url: https://ht.ltdk.xyz/thumb/face/dk/lw.svg
  alt: light-dark face
---

1 Dec 2026 (updated 3 Dec 2026)

Now that I’ve got your attention, let me actually clarify what I mean.

It’s no secret that all the big tech companies *love* Rust, and it’s very easy to understand why. If your programming language is able to nudge you into the right direction, then if your code does work, it probably will work correctly. This is the fundamental idea behind the brute-force nonsense that is LLM-based coding tools: given enough typewriters and enough monkeys, [almost surely](https://txt.ltdk.xyz/your-conception-of-infinity-is-almost-surely-wrong/), one of them will write the program you wanted.

This doesn’t mean that Rust is a bad language—quite the opposite, actually—but that Rust programs which *look* correct are more likely to *be* correct, compared to other languages. A friend worded this quite eloquently: that in Rust, we try to make it so that what you don’t know can’t hurt you, which is *absolutely* not true in languages like C.

> Pedantry warning
>
> Yes, it’s true that using the `unsafe` keyword in Rust breaks this rule. All of a sudden, you *do* need to know about a lot of subtle rules and ensure that all of them are followed. People often refer to “safe Rust” and “unsafe Rust” as two separate languages, and I think it’s fair to say that in safe Rust, this rule is upheld.

## [Disclaimer](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#disclaimer)

Before starting, I want to state that we won’t be criticising *any* of the members of the Rust project, particularly those involved with the LLM policy discussion. This includes those involved with [the current LLM policy](https://forge.rust-lang.org/policies/llm-usage.html), among many others. People tried their best, and sure, there were mistakes, but we’d much rather talk about the future than talk about how the past could have been done better.

If you’re in the know, you might have several people in mind that you’re just *itching* to blame for this, and the sad reality is that this policy was designed and approved by committee. The faults of this policy were largely due to the aggregate effects of this process, and not any individuals’ decisions, at least to the extent that we’d like to discuss publicly. Please respect this decision and *do not* bother anyone on the Rust project about this.

And, similarly, please don’t go looking for people *outside the project*, who have interacted with the project or contributed changes, to go criticising them too. Just, don’t be mean to people, okay? At least not on our behalf.

If you’re interested in the various things we’ve written about Rust LLM policy, you can read those for more context:

- [Testing the limits of kindness](https://txt.ltdk.xyz/testing-the-limits-of-kindness/)
- [Reasons to reject LLMs](https://txt.ltdk.xyz/sloppery-slope/)
- [An apology to Rust](https://txt.ltdk.xyz/an-apology-to-rust/)

You can also check out [our RFC proposing a different LLM policy](https://github.com/rust-lang/rfcs/pull/3959), which has largely stalled at time of writing.

## [Policy](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#policy)

Let’s start with a quote…

> The little child’s parent was going off to the market. They worried about their child, who was always up to some mischief. They sternly admonished them, “Be good. Don’t get into trouble. Don’t eat all the chocolate. Don’t spill all the milk. Don’t throw stones at the cow. Don’t fall down the well.” The child had done all of these things on previous market days. Hoping to head off new trouble, they added, “And don’t stuff beans up your nose!” This was a new idea for the child, who promptly tried it out.

[WP:BEANS](https://en.wikipedia.org/wiki/Wikipedia:BEANS), degendered

How is policy formed, is a question that plagues even our best academics. It has perplexing questions that go at the heart of what word mean, and why mean to me? To understand policy, we must first understand that in French, the word for *policy* and *politics* are the same: they are both *politique*. Really, all that policy is, is your opinion.

Ultimately, rules exist to be enforced, and there are two rule enforcement mechanisms at play: cops, and judges. And, wouldn’t you look at that, we now have our traditional three branches of government: the rule-writers, the cops, and the judges. The rule-writers come up with the rules because they’re so smart, the cops try and catch people for breaking the rules, and the judges try and figure out whether the cops *actually* caught people breaking the rules, or if they fucked up again.

And ultimately, *all three* of these groups are actually writing the rules; it’s just that the first group happened to be the ones who wrote them down to start. First, obviously, those writing the rules are writing the rules. But also, the cops write the rules by deciding which rules to enforce, and when. And the judges write the rules by choosing what the written-down rules *actually mean*.

In mathematics, we call this a *theory*, because the full set of rules is what you get from combining all of the consequences, *theorems*, of all the rules written down, *axioms*. So, even if there is not a nose-bean-stuffing rule, if there’s a rule against rendering the beans slimy and inedible without first purchasing them, a lack of nose-bean-stuffing is implied.

This also has sweeping implications for *LLM policy* in particular: not only might LLM usage break various rules *transitively*, as a result of other rules, but there are sometimes cases where we just have to decide that something falls under the rules even if the rules don’t explicitly list it. For example, even before Rust had come up with an LLM policy, the compiler team decided to adopt a policy to [empower reviewers to reject burdensome changes](https://github.com/rust-lang/compiler-team/issues/893), and personally, I think that LLMs can be *quite* burdensome.

And this is the first way in which the LLM policy does not work: while it has, strictly speaking, added a bunch of axioms into the Theory of Rust Policy, it has not substantially increased the scope of said Theory, simply written more of it down explicitly.

And to be clear: this is still useful! But, as we’ll see, there are other problems that crop up. *Explicit* and *implicit* rules have to be chosen carefully.

## [Precedent](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#precedent)

Rust’s LLM policy was created in… I honestly want to call it a power vacuum. Essentially, sloperators felt more compelled than ever to dig up piles of dirt and dump them on people’s desks, and the desked members of the project didn’t know, strictly speaking, what they were allowed to do about it.

People within the project who appreciated these tools felt that it was *presumptuous* to assume that all LLM-created code is bad, for example, even though in the cases that were most pressing, *it was bad*. The people who were most interested in LLMs as a technology (to them, “AI”) were more than willing to forgive those who had used the tech, giving them every benefit of the doubt. Meanwhile, many folks were completely averse to the tech, not wanting *anything* to do with it.

In other words, there was a perceived lack of *something*, to be filled in by whoever felt they could: users wanting to use the tech, people wanting nothing to do with the tech, and people wanting the tech to be served to everyone regardless of whether they wanted it.

And, well, the policy has not changed this whatsoever. The split that existed before policy discussions still exists:

- Generally, most people on the project are not on the [review rotation](https://forge.rust-lang.org/triagebot/review-queue-tracking.html)
- Generally, most people on the project hate LLMs
- Thus, unsurprisingly, most people on the project who *like* LLMs are not on the review rotation

However, importantly, most people on the review rotation *end up hating the effect LLMs have on contributions*, even if they like using LLMs themselves. This leads to quite a frustrating dynamic, where the combination of people who *aren’t* on the review rotation and *do* like LLMs are more than willing to entertain people who use LLMs to make the review rotation more frustrating.

Unfortunately, reviewers tend to overthink things far more than they should, and should just ask people if they used an LLM instead of trying to vibe it out. Most people, even those who are literally breaking the rules by doing so, will simply answer truthfully when you ask them. Those who don’t wish to answer truthfully generally don’t hide their lies very well.

But even when we consider the ways in which people could probably better adhere to the policy, the fact of the matter is that the policy really hasn’t changed much about the reality of LLM contributions in Rust. All it *has* done is convert what already happened into policy:

- If you show up unprompted with an LLM-authored change, it will be ignored or closed
- If you know people on the team and have already asked for their review, you can use LLMs and nobody will stop you

We can still close *obviously bad changes* made with LLMs, but, that was already the case; a review *is* a review, after all, and one of the options is to say no. But both the pro-LLM side and the anti-LLM have received nothing that they wanted:

- LLM-authored changes still get regularly submitted and instead of having a clear answer to them, people constantly second-guess what to do with them.
- LLM-authored changes slip in through back channels all the time.
- The [“pre-arranged reviewer” clause](https://forge.rust-lang.org/policies/llm-usage.html#experiment-llm-created-code-changes-intended-for-review) does not actually increase the number of LLM-authored changes that actually get in, and the expected result of nobody actually wanting to review slop rears its ugly head.
- People “post-arrange” themselves to review LLM-authored changes depending on how upset they’d be if we turned the author away, and how important they think the change is.

Remember how the *real* rules are the enclosing theory that includes all transitive results of the rules, and not just the original rules themselves?

That’s not the full story, because sometimes, things are strictly *independent* from the rules: it’s unclear whether they’re good *or* bad under the rules. You might think that rules are purely *negative* enforcement mechanisms, where only bad behaviour is punished, but this doesn’t really match how rules work out in practice. Even when it comes to laws, rules are generally split into positive rules, called *rights*, and negative rules, called *crimes*. The combination of both negative and positive rules leads, inherently, mathematically, to *incompleteness*: you are always going to have cases where it’s unclear whether something should or shouldn’t be allowed, and you will just have to make a decision whenever those cases come up.

And, well, remember what we said about cops and judges? Well, Rust *has* those, in the form of the moderator team, which is roughly split into two parts: the venue moderators, who handle day-to-day enforcement of the rules, and the mediators, who help resolve longer-term conflicts. This is, roughly speaking, the cops and the judges, although I hope that it’s okay to imply that the venue moderators are far better than the usual cops.

Unsurprisingly, like most organisations, the project is definitely on board with the idea of having cops, but doesn’t really understand the implication of having judges.

Judges are always the ones to resolve incompleteness, and this makes people very uncomfortable because *nominally*, this *is* the judges adding new rules to the pool. Cops inherently *remove* rules by not enforcing them, but judges inherently *add* rules by filling in the gaps. And so, it feels really like the judges exist to just tell people what to do, even though that is *literally* the cops’ job.

And filling in the gaps is a *necessary* job. The rule-writers often take their dear sweet time writing new policy changes, but mediators can rectify policy conflicts in an instant. Requiring a long, arduous process to clarify the minor details generally means that the winners are those who *want to break the rules*.

And, well. Yeah. LLM policy is all about when you *can’t* use LLMs, so, *obviously* those against more rules are the ones who *want* to use LLMs with fewer restrictions. While rules aren’t a countable metric, it’s clear that *more rules* and *fewer rules* are two opposing sides in this discussion.

> Addendum
>
> Since writing this, people have also pointed out that this combination of negative and positive rules also leads to *inconsistency*, although we specifically point out *incompleteness* here because unlike inconsistency, it can’t actually be prevented.
>
> *Incompleteness* is an inescapable aspect of policy, which effectively necessitates the presence of judges. You’re always going to run into edge cases which require new rules, and either you can wait for the rulemakers to make them, or you can ask the judges to come up with the means to figure out *what kind of rules* you want.

## [Boundaries](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#boundaries)

For LLM policies in particular, an unreasonable amount of effort is put into stating what a policy cannot stop you from doing.

In general, you can’t stop people from using an LLM on *open-source* software. If you have full licensing control, you can *technically* leverage the fucked-up aspects of the DMCA to ensure that people only use your software in explicitly allowed ways, but these rules are bad, they generally aren’t enforceable by laypeople, and you probably shouldn’t try.

So, okay. We can’t stop people from using LLMs in manners that we strictly cannot control—the end usage of the software, its source, and its documentation—if we give them away freely. However, policies *can* take a stand on this kind of usage: even if you’re allowed to do this, I’m not required to like it.

We can use policy to signal our opinions on LLMs when they’re used outside of our control. When are they *in* our control? Specifically, when accepting new contributions to projects, we can choose to restrict the usage of LLMs in every way that matters: how you use LLMs to interact with the project, what LLMs are allowed to contribute, et cetera.

This is, effectively, trying to legislate out the existence of judges. By explicitly enshrining into policy what you are allowed to do, there are no corner cases that judges can take out. And, as mentioned, most of these rules have been written by people not on the review rotation, who like LLMs, who don’t want their usage to be limited, who are not the reason the policy exists.

One compelling purpose for a policy is to give reviewers an easy answer: sorry, against policy, good bye. And something being *disallowed* does not mean that suddenly, every reviewer will be mean to every new person. We know this isn’t the case. It just removes options.

So, what exactly is the policy for?

## [*The* policy](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#the-policy)

It’s worth pointing out it is beneficial *to have a policy*, in the sense that it can be linked. This does not mean that the content of the policy is what’s helping here, rather, that the policy exists at all.

For example, the work done to write [an `AGENTS.md` configuration that encourages agents to inform the user of the policy](https://github.com/rust-lang/rust/blob/main/AGENTS.md) *genuinely does work*. The project has received several firsthand reports from users that their tools correctly informed them of the policy when writing up PRs, and this prompted them to actually put things into their own words instead of simply letting the LLM do it. This configuration is kind of disjoint from the policy and could be done even if we had adopted any of the existing nothing-burger policies that ask you to be “in the loop” when making changes and to put things in “your own words.”

That is to say: we have caught people who are in that tiny sliver of a range where they’re interested in following the rules, but are not the kinds of people who look up the rules before doing something. Which is admittedly not a lot.

Additionally, we *have* empowered reviewers to close and reject slop PRs, but we didn’t need an LLM policy to do this. We just needed an LLM policy to make people feel like they could get away with it and avoid starting a discussion about it.

And, well, that’s also inadvertently something that having a policy has done: *halt all policy discussions*.

## [The “Solution”](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#the-solution)

> Reminder
>
> As mentioned, we are *not* explicitly criticising any of the members of the project. The following section references the LLM policy team, which is currently comprised of only four people. This post is not interested in the specific people on this team at all, only mentioning the system that put them in place and the kinds of people that system can put in this place.

The solution that Rust has adopted for LLM policy is having an LLM policy team. After noting that “let’s make a committee” is generally a bad solution to any problem, let’s move onto the actual reason why this team is not a very good idea.

First, and this really cannot be overstated, the committee is formed of some of the busiest people on the project. The committee contains people who participate in leadership across the Rust project, the Foundation, their employers, and more, who are probably *the worst set of people* to choose to sit in a room together when unanimous consensus is required for every decision, *unless* your goal was to just halt all progress on decisionmaking.

And part of the point of this team is to avoid blocking consensus on a lot of busy people having to make a decision.

But the other issue is that we’re not *just* blocking consensus. We’re blocking *all discussion*. Part of the purpose of this team was to avoid exhausting discussions about policy happening across the project, even in project-private spaces, and to delegate those discussions to a separate team with the trust of them forming a solution.

And think about this for a bit. Given the constraints that this team was built upon, it was impossible to assemble a list of *anyone* that did not ultimately fall on a small list of the project’s busiest people. These people need to be some combination of well-known, trusted, and responsible, and generally the character creation menu does not let you select all of these traits and then *also* require that these people have a lot of free time to devote to discussing things.

And to be clear, this isn’t the fault of anyone, it’s just the obvious result of our narrow constraints.

> Correction
>
> Note that the policy team was formally created [at the end of August](https://github.com/rust-lang/leadership-council/issues/308#issuecomment-5476806981), and had publicly confirmed it still had not had its first meeting until [at least mid-October](https://rust-lang.zulipchat.com/#narrow/channel/392734-council/topic/2026-10-13.20Board.20meeting.20update/near/630914521). [In mid-November](https://rust-lang.zulipchat.com/#narrow/channel/392734-council/topic/AI.20reimplementations.20of.20Rust/near/641227485), it was clarified that the team was “still getting \[themselves\] set up,” which we interpreted as them having not met then either. In reality, they *have* met multiple times since then, but have nothing public to report.
>
> When publishing, we assumed that this meant that they *still* hadn’t met yet, but they have since met multiple times. Note that again, *you should not* be bothering any specific members of the LLM policy team on our behalf, and all incorrect assumptions about the activity of the team are 100% our own fault.

## [“Faster” “solutions”](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#faster-solutions)

Recently, a handful of “vibe-coded” Rust compilers were shared within the project, and this caused a lot of panic. I won’t link these implementations because I find their very existence to be both an insult to the project and a massive waste of resources, but sufficed to say, they came up with the following alleged properties:

- “Most” compiler tests pass
- “Several” projects which *do* build under the current compiler also build under this one
- “Often” builds occur faster than the existing compiler
- “Some” correctness checks are disabled or delayed until later in compilation

Additionally, this is all stated with the alleged goal of improving “agentic iteration” in Rust, which in English means that the brute-force slop machines can force more brutely more faster, and ultimately code more, probably.

Note those caveats. Generally, it’s completely unclear how, if at all, the remaining tests for the compiler will pass. 2% test failures is hundreds of test failures. Tests are also not countable, since some tests are more important than others.

Additionally, the fact that current projects being tested on these compilers *already work* is load-bearing, because sure, if the implementations have already been proven correct, you don’t really need to do that work yourself, even though the compiler *does*. And the entire reason why “agents” work well with Rust is because we put a lot of work into ensuring that errors give you a good idea of what’s wrong and how to fix it. If you remove that aspect, you completely defeat the point.

And to be clear, this is also the reason why such a compiler is not useful to real users either. Correctness checks don’t matter *after you’ve already exhaustively shown that code is correct*. Correctness is both nontrivial and nonlocal, meaning that in practice, you need to figure everything out from scratch every single time you make a change. There are improvements for incremental checking and caching, but past that, you’re on your own. In most cases, an ordinary developer using [rust-analyzer](https://rust-analyzer.github.io) will see compiler errors faster than they can write code, but this is completely inverted when you’re trying to *brute-force* code.

All of Rust’s tools exist to tell you *in advance* when you’ve messed up, so you don’t waste your time writing lots of incorrect code. We use static typing to ensure that we’ve explicitly listed all cases for things ahead of time, we use the borrow checker to ensure that entire classes of bugs are impossible, and more. So, choosing to toss all of that out to develop faster will let you create more code, but it won’t be code that you’ll actually keep.

And we’ve known this for over 50 years! The hardest part of writing software isn’t writing code, it’s knowing that you’ve written *correct* code, and removing the barriers to writing incorrect code won’t help anyone.

## [Fun](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#fun)

One of our friends who does use LLMs has mentioned that LLMs have reignited their love of coding, because it helps get rid of the boring parts of coding. And, truthfully, I haven’t had a good answer for them, because I agree, there are some cases where programming is truly awful, even in Rust.

And to be clear, I’m still very disappointed in this, but not because of them; because we’ve got a lot of work to do.

For us, coding in Rust is fun, but there is still a lot to improve, and LLMs are at best a complete condemnation of our existing tools, because *any* good tool must be better than this nonsense.

One of the biggest issues with Rust, and open source in general, is the fact that past a certain point, that “fun” becomes work, and only so many people have the energy to put in the work when they also need their needs met.

The project is going to keep concentrating its power into a smaller number of people unless we turn “fun” into “funding.”

## [Future](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/#future)

I know that *we* aren’t going to be the one to fix Rust’s LLM policy problem. We still have some plans to update [our policy RFC](https://github.com/rust-lang/rfcs/pull/3959), but that’s going to stay on hold for the moment. It’s clear that “the project” does not want us to be the one to do this, even though “the project” isn’t a monolithic entity, and plenty of folks on the project have shown support for what we’ve done.

For the time being, things are going to stall, a lot. Potential sponsors are going to choose to pass on funding [project goals](https://goals.rust-lang.org/2026/funding.html) because they think that vibe-coded compilers are a viable solution. This is not going to affect things in the long term, but in the short term, people will leave. The best we can do is tell the people on the project to stubbornly push forward and give these “alternatives” only the attention they deserve, which is none.

People will continue to question every weirdly written comment, issue, or PR and we’ll continue advocating *to just talk to people and ask*. Again, honest people will reply honestly, and liars won’t hide their lies well. Em dashes should be used freely, but maybe `git diff --check` can get lost in the sauce.

And most importantly, folks will continue to try and push for more people to actually get funded for Rust, and I do believe this is the biggest improvement we can do in the short term, if people have given up on policy. The best we can do is get more people with their needs met so we can have more people to actually sit down and have a reasonable discussion.

We’d like to be one of those people, but for now, our needs aren’t met, and so, our power is limited.

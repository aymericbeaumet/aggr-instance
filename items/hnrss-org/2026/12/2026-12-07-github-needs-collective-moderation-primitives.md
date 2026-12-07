---
title: GitHub needs collective moderation primitives
link: https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives
source: hnrss-org
published: 2026-12-07T16:54:26Z
updated: 2026-12-07T16:54:26Z
first_seen: 2026-12-07T21:43:23.387920361Z
authors:
- woodruffw
content: extracted
html: 2026-12-07-github-needs-collective-moderation-primitives.html
remote_preview:
  url: https://blog.yossarian.net/assets/me.jpg
---

## ENOSUCHBLOG

## *Programming, philosophy, pedaling.*

- [Home](https://blog.yossarian.net/)
- [Tags](https://blog.yossarian.net/tags)
- [Series](https://blog.yossarian.net/series)
- [Favorites](https://blog.yossarian.net/favorites)
- [Archive](https://blog.yossarian.net/archive)
- [Main Site](https://yossarian.net)
- [TILs](https://yossarian.net/til)

* * *

## *Dec 7, 2026*     Tags: [dear-github](https://blog.yossarian.net/tags#dear-github), [oss](https://blog.yossarian.net/tags#oss)

* * *

**TL;DR**: GitHub currently makes it difficult for open source maintainers to collectively moderate (and thus heal) the open source commons, in part because GitHub’s moderation primitives operate at the scope of individual accounts and organizations. To strengthen the commons, GitHub can provide better primitives for allowing open source maintainers to collaborate on and mass-apply moderation decisions.

* * *

GitHub is in the midst of a significant spam problem.

If you’re like me, this is what the recent PR history on some of your repositories looks like[^1]:

![Recently closed, unmerged PRs on pip-audit](https://blog.yossarian.net/assets/slop-spammers.png)

I find these interesting because they’re *not* the kind of spam I was used to, circa 18 months ago. In particular, many of these aren’t bad *per se*: if I knew a human was working on them, I’d probably help them finish their contribution.

However, because I know that the only human involved is playing telephone through an LLM, I don’t see any reason to do one or two rounds of iteration on something that I can just do locally (with my own LLM, as needed).

Another way to say this is that the spammers here serve as a form of *unncessary intermediation*.

Like a lot of people in this situation I ban spammers, usually after the first incident. Unfortunately, “ban” on GitHub is a tightly scoped concept: if I ban an account because of spam on (say) [woodruffw/pyrage](https://github.com/woodruffw/pyrage), they can (and will!) open spam PRs on other organizations I belong to.

Dealing with this is a frustrating exercise: in the best case I can manually copy bans between organizations, itself a tedious process. But this is the *best* case, and not the frequent one: in the more frequent case, I do not have moderation privileges on the organizations that I maintain repositories in. Consequently, I either:

- Play whac-a-mole, where I close and lock PRs as I see them. This of course has no effect on the spammer, who has no idea that their PRs are being closed, and who continues to open then.
- Bug an organization admin who, like me, is an open source maintainer who would like to think about just about anything besides navigating and updating the banlist somewhere in GitHub’s organization settings.

Thus we should ask ourselves: what could GitHub do, or provide, that would be better for maintainers here?

## Collective moderation[^2]

Spam is a well-understood problem on the Internet, and GitHub would do well (in my opinion) to adopt techniques that have been effective against it elsewhere[^3].

One of those well-worn techniques is a *shared blocklist*: these get used by (for example) [the DNS](https://en.wikipedia.org/wiki/Domain_Name_System_blocklist) and [by adblockers](https://easylist.to).

Shared blocklists are nice because they use collaboration primitives that open source maintainers are already familiar with: they can be as simple as plaintext metadata in a Git repository, can be reviewed like any other contribution, &c.

And indeed, maintainers are *already* adopting this technique to deal with contribution spam: [vouch](https://github.com/mitchellh/vouch) is probably the best known example, and many projects have conceptually similar but bespoke solutions[^4].

These solutions scale to a point: they help an individual project (or entire organization), but they don’t protect[^5] the open source commons writ large.

This is precisely where I think GitHub is best equipped to help maintainers: instead of having to manually curate and propagate my own moderation decisions, I would love to *federate* my effort with other maintainers, whom I trust, and *collectively* improve the quality of engagement on *all* of our projects.

GitHub already provides each of the moving parts for this[^6], just not in a shape or configuration that makes collaborative moderation presently feasible.

So, what would make it feasible? I can think of a few things:

- Users and organizations should be able to enable some kind of collective moderation feature[^7].
- That feature should allow joining parties to subscribe to one or more blocklists which, upon subscription, are applied en masse to the user or organization.
- Each blocklist is effectively maintained as its own project, and adds (or removes) users from its list according to its own standards. Subscribing parties can then decide whether any given blocklist makes sense for their contribution model, much like how users can pick the best adblocking list for their needs.

In my opinion, this fits into a sweet spot that GitHub has already inhabited many times before with its products. In particular: GitHub has already shown that it’s capable of building first-party platforms (like GitHub Actions) whose *underlying* power is in their third-party extension (the actions ecosystem).

## Risks

There is no such thing as a perfect moderation system, and there is *especially* no such thing as a perfect blocklist.

In particular, moderation via blocklists is susceptible to two forms of abuse:

- A kind of “normalization of deviance,” where the blocklist’s original stated purpose morphs into a more general list of people the maintainers just don’t like.

- A kind of ossificiation, where parties who lack recognition end up on the list because they have nobody to advocate for them.

This latter risk is the one I fear the most: the open source commons is *already* hostile to newcomers in ways that are more difficult than ever to overcome[^8]. With (widely adopted) blocklists, I fear that it will be too easy for newcomers to end up effectively excluded from projects that participate in collaborative moderation, in effect starving those projects of what *could* become valuable future contributors.

This is a challenge, but not an insurmountable one. Surmounting it requires being intentional in moderation, and not allowing the act of blocklisting to effectively become a pre-versus-post AI death sentence for newcomers.

[^1]: To be clear, I don’t understand why this is. I would have thought that the economic value (in terms of “clout” and resume value) of contributing to OSS had already been largely evaporated, and that running even cheap LLMs to produce this stuff wouldn’t be worth the cost. Maybe, somewhere, people really are getting rewarded for this behavior. I would love to know!

[^2]: Another term to describe this would be “federated moderation,” or something like that. I leave the choice to you, dear reader.

[^3]: This should not be read to imply that GitHub is not already preventing a great deal of spam. I think a lot of this boils down to the eye of the beholder: GitHub almost certainly works hard to remove obvious scams and spams, and lets this kind of junk slide because it’s *marginally* legitimate platform behavior. This is why I want moderation primitives that I (and others) can apply *our* tastes to.

[^4]: For [zizmor](https://github.com/zizmorcore/zizmor) I have “[nudnik](https://github.com/zizmorcore/zizmor/pull/2480#issuecomment-6383863961)”, which auto-closes and locks issues and PRs that fail\\ to properly engage with the project. It doesn’t yet fully ban offenders, however.

[^5]: And do not claim to protect.

[^6]: Those parts being moderation records that include times and reasons, [blocking APIs](https://docs.github.com/en/rest/orgs/blocking?apiVersion=2026-03-10), and of course GitHub itself as a code forge for collaboration on blocklists.

[^7]: This could be something like a GitHub App, although I would hope for something more “natively” integrated.

[^8]: In short: being a noob in open source is now much more of an instant “death sentence” than it was in years past. I, and many other maintainers, have far less patience for what would previously pass as “bad, but learning” behavior, given that the learning aspect appears to have largely disappeared.

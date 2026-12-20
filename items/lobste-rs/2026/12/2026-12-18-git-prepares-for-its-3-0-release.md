---
title: Git prepares for its 3.0 release
link: https://lwn.net/SubscriberLink/1113183/274435b7696666a2/
source: lobste-rs
published: 2026-12-18T17:15:24Z
updated: 2026-12-18T17:15:24Z
first_seen: 2026-12-20T12:00:15.535336348Z
authors:
- lwn.net via calvin
labels:
- vcs
summary: Comments
content: extracted
html: 2026-12-18-git-prepares-for-its-3-0-release.html
remote_preview:
  url: https://static.lwn.net/images/logo/barepenguin-70.webp
  alt: LWN.net Logo
---

## \[LWN subscriber-only content\]

> ### Welcome to LWN.net
>
> The following subscription-only content has been made available to you by an LWN subscriber. Thousands of subscribers depend on LWN for the best news from the Linux and free software communities. If you enjoy this article, please consider [subscribing to LWN](https://lwn.net/subscribe/). Thank you for visiting LWN.net!

Junio C. Hamano [announced](https://lwn.net/ml/all/xmqq5wwv92uq.fsf%40gitster.g/) the second release candidate for Git v2.98.0 on December 15. The new version adds a number of new features, and includes a good amount of [preparatory work for version 3.0](https://lwn.net/Articles/1094575/), which has been planned for some time. That plan includes making SHA-256 hashes the default, a change that the ecosystem may not be ready for.

Hamano intends to make one more release in the 2.x series: version 2.99, in April 2027. The project jumped directly from the 2.56 series to 2.98.0 as a way to signal that the 2.x series is nearing its end. The 2.99 series is planned to be a long-term-support release, for projects that are unable or unwilling to adopt the breaking changes that 3.0 imposes. 3.0 is to be released at the same time as 2.99.

#### The ghost of SHA-256 future

The Git project has had [plans to move away from SHA-1](https://git-scm.com/docs/hash-function-transition) since 2017. The motivation is the possibility of chosen-prefix hash collisions between commits. Since Git uses hashes for so many purposes internally, someone who can [generate colliding SHA-1 hashes](https://en.wikipedia.org/wiki/SHA-1#Birthday-Near-Collision_Attack_%E2%80%93_first_practical_chosen-prefix_attack) could potentially cause problems for projects that use Git, such as allowing a commit with malicious content to be substituted for an innocuous commit that has already been reviewed. Some people, Git creator Linus Torvalds included, have [expressed doubt](https://lwn.net/Articles/898522/) that this poses a real threat, given that creating a piece of malicious code that looks normal enough not to raise suspicions when viewing the code later and that has the same hash as an innocuous version is still a tricky prospect.

[Creating SHA-1 collisions](https://sha-mbles.github.io/) is still costly; creating two documents with attacker-controlled content and identical hashes requires somewhere around 264 attempts to produce one collision. Renting a cloud computer to perform that computation would require approximately $40,000 at the time of writing, although it can probably be done more cheaply with dedicated hardware or spot pricing. More than one collision may be needed to find a way to disguise a malicious commit, but that is well within the realm of possibility, so it makes sense to move away from SHA-1 hashes when possible. Git already uses a modified version of SHA-1 that attempts to detect when an input has been modified to cause a collision, but that detection is not perfect, and the tool could still be vulnerable to new discoveries.

Git has supported creating new repositories that use SHA-256 for many years:

```
    git init [repository] --object-format=sha256
```

Those repositories behave identically to SHA-1 repositories, with the exception that commit IDs are 64 hexadecimal digits rather than 40. The problem is lack of compatibility between the many existing Git repositories and those using the new format. A repository created with SHA-256 hashes cannot push to or pull from remote repositories using SHA-1. There is also no officially supported way to transition a repository in place, although moving all content from an old repository to a new repository is not difficult:

```
    git -C old-repo fast-export --all | git -C new-repo fast-import
```

There is planned support for better interoperability, with code to implement it [actively under discussion](https://lwn.net/ml/all/20261211145301.1583113-12-christian.couder@gmail.com/). In theory, Git should be able to add a translation table mapping the SHA-1 hash of objects in the repository to the corresponding SHA-256 hashes. Then, pushes and pulls between repositories with different formats could convert on the fly. The translation table would also allow users to continue referring to commits by their old SHA-1 hashes at the command line.

Unfortunately, Git has accumulated a number of features over the years that make interoperability harder to implement—not for any theoretical reason, but just because there are additional corner cases. For example, [Git submodules](https://git-scm.com/docs/git-submodule) are tracked by the commit ID of the checked-out commit, and store their commit objects in the object store of the parent repository. That means that, absent any upcoming support for mixed object stores, a repository and its submodules must be converted at the same time, and doing so will be recorded in the Git history as a change to the submodule.

This is contrary to the idealized transition that the Git developers had planned on, which would have enabled each local repository to be transitioned seamlessly and independently. There is little doubt that the Git developers will be able to implement seamless interoperability; it is a question of whether they will be able to do so with sufficient time to test before the release of Git 3.0.

#### Features march on

The SHA-256 transition is not the only development happening in the Git project, however. There ongoing changes to the way that Git stores repository information, in the form of pluggable object stores, reference storage, and commit graphs. Git stores all of a repository's commits and associated data in an object store, typically in `.git/objects/`. The objects inside that store are pointed to by references (refs) corresponding to each branch and tag. This data represents the canonical history of the Git repository, but it can be inefficient to traverse. For example, finding the common ancestor of two commits requires walking up the object graph step by step, with each step involving a read from the object store.

The new Git release provides an option called `extensions.objectStorage` that will allow users to configure Git to place the object store somewhere other than a set of files. Currently, only the traditional file-based backend is supported, but since the work was done by Patrick Steinhardt, who is employed at [GitLab](https://about.gitlab.com/), it seems reasonable to expect that further implementations might be forthcoming. A similar change to allow refs to be stored in either plain files or a dense, table-based format has been present since 2021. Steinhardt's [February 2026 FOSDEM talk](https://lwn.net/Articles/1057561/) about the future of the Git project makes it clear that he believes Git's storage system needs to change in order to cope well with large files, among other things. He later [gave a follow-up presentation](https://www.youtube.com/watch?v=gbxCamrCt2o&list=PLEVVgAZOU9P8&index=16) (video link) at Kernel Recipes about the 3.0 transition.

To speed up common operations, Git has a separate data structure called the commit graph, which acts as a cache for efficiently answering questions about the relationship between different commits. This data is typically stored in `.git/objects/info/commit-graphs/`, alongside the object store. Steinhardt has also posted [patches](https://lwn.net/ml/all/20261209-pks-odb-pluggable-commit-graphs-v4-0-1ba9a154d865@pks.im/) adding support for custom commit graph storage; each object-store backend may choose its own associated commit-graph backend. Those patches have not yet landed, but will probably do so soon.

Steinhardt's work is broadly part of a larger push by Git maintainers to reduce the amount of global state used in Git, with an eye toward making it easier to use Git as a library. Other cleanup work has removed uses of global variables, reduced the duration and scope of held locks, and refactored some internal APIs in preparation to expose them as part of the library.

#### And all of the rest

Many smaller changes are included in Git v2.98.0 as well. The full list includes documentation improvements, a [rewritten tutorial for new users](https://lwn.net/ml/all/bd5d9451-ac5a-4274-9a7a-57ae99864fe9@app.fastmail.com/) by Julia Evans, a new `git history squash` subcommand for rewriting history to squash multiple commits, more consistent command-line interfaces, and a new hook that runs before a server sends a status report to a client. Those features are surely welcome, and perhaps more likely to be noticed in day-to-day use of the tool, but are not as likely to cause headaches for Git repository hosts.

Users wishing to experience the new features for themselves will likely have to build Git from source, but that is not a terribly complicated task. Many new features, such as the command-line improvements and the support for SHA-256 repositories, are enabled in all configurations. A handful of features require opting into breaking changes. To do so, build Git with:

```
    make WITH_BREAKING_CHANGES=YesPlease
```

A version of Git built with that option will default to SHA-256 for new repositories, use the new reftable format for storing refs, refuse to execute hooks from bare repositories contained inside other repositories, and remove two deprecated commands (`whatchanged` and `pack-redundant`) that are not planned for inclusion in Git 3.0. Some of the details of the reftable format were [previously covered in more detail](https://lwn.net/Articles/1094575/).

With just a few releases left, Git 3.0 may be coming sooner than anticipated, and with it a difficult transition period for projects that rely on Git. LWN will be keeping an eye on the steps made toward seamless interoperability as the project progresses.

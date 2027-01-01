---
title: I'm Leaving GitHub, Personally
link: https://matthewsanabria.com/posts/leaving-github-personally/
source: lobste-rs
published: 2026-12-30T01:32:46Z
updated: 2026-12-30T01:32:46Z
first_seen: 2027-01-01T03:44:00.534051219Z
authors:
- matthewsanabria.com via op
labels:
- vcs
summary: Comments
content: extracted
html: 2026-12-30-i-m-leaving-github-personally.html
remote_preview:
  url: https://matthewsanabria.com/posts/leaving-github-personally/feature.jpg
  alt: A GitHub modal showing a confirmation to delete a repository.
---

Starting January 1, 2027, I’ll no longer use GitHub for anything personal. I’ll still use it for work since that’s what my employer uses, but I’m moving to [Tangled](https://tangled.org "Tangled"). This post isn’t about why I chose Tangled—it’s about why I’m leaving GitHub.

I’m leaving because GitHub has stagnated, if not declined.

## Cost of centralization

If you’ve used GitHub much in 2026, you’ll know its availability has been less than desirable for serious work. I’m not the only one feeling this way. Mitchell Hashimoto said as much in his [Ghostty Is Leaving GitHub](https://mitchellh.com/writing/ghostty-leaving-github "Ghostty Is Leaving GitHub") post, and [The Missing GitHub Status Page](https://mrshu.github.io/github-statuses/ "The Missing GitHub Status Page") was created to track outages more accurately than GitHub itself.

Using reliability as a reason for leaving GitHub feels like a cheap shot. I only mention it to underscore how centralizing development on GitHub dramatically increases the blast radius of an outage. People use GitHub for almost everything related to code—repositories, issues, pull requests, CI/CD, releases, and artifacts. These tend to be tightly coupled, so when GitHub goes down, they usually all go down together.

## Conflicting personas

GitHub builds for several different personas whose needs sometimes conflict:

1. **Individual developer:** Maintains self-contained, single-repository projects. They keep code and issues within the same repository.

2. **Open-source foundation:** Manages collaboration across multiple repositories. They may use GitHub Projects for cross-repository issue tracking.

3. **Enterprise company:** Configures the organization to meet the needs of different teams. They need organization-wide context and access controls.

These personas are not mutually exclusive. For example, an enterprise company may have some teams that operate as individual developers and other teams that operate as an open-source foundation. Optimizing GitHub for one persona can negatively impact another. For example, GitHub Projects and GitHub Discussions may be unnecessary for individual developers, great for open-source foundations, and not powerful enough for enterprise companies.

## Feedback

When I posted on social media that I was moving to Tangled, someone asked for feedback about GitHub. I didn’t grow up on GitHub, so I don’t have the emotional attachment that others do. Still, I’ll admit that GitHub’s social coding experience has had a positive impact on developers.

What frustrates me is how little GitHub’s core workflows have improved over the years. This feedback comes from years using GitHub professionally, and that experience has shaped what I want from a platform for personal use. Here’s my feedback:

- The GitHub review experience is abysmal. I apologize for saying this so bluntly, but it’s been far too long without meaningful improvement.

  - Viewing large diffs, both in size and number of files, is *extremely* slow—*unacceptably* slow.

  - Force-pushing to a pull request breaks existing review comments, so developers end up using a merge commit when they’d rather rebase.

  - There’s no way to remove yourself as a reviewer after you’ve submitted a review. Sounds trivial, but it’s frustrating to see a long-running pull request in your inbox when all you can do is wait for the author to update it.

  - You can’t comment on unchanged lines in a pull request. When changes affect other parts of the code, you have to leave a top-level comment instead.

  - Maintainers have to decide whether new commits should dismiss existing approvals. Enabling this setting can force reviewers to reapprove trivial changes.
- Project management and issue tracking are intrinsically tied to repositories, and GitHub Projects doesn’t solve the resulting pain points. This is most apparent at enterprise companies. Here’s what I mean:

  - You *need* a repository to create an issue. This is fundamentally how GitHub is architected, and I don’t see it changing anytime soon. If your company uses GitHub for issue tracking and project management, then non-engineering teams need to create a repository just to file issues. I know GitHub Projects has a concept of draft issues, but they don’t support the full set of features that normal issues do.

  - Some concepts are scoped to the organization, others to a project, and others to a repository. For example, organizations have issue metadata, projects have issue fields, and repositories have milestones and labels. This makes project management workflows extremely confusing.

  - It’s unclear whether projects are meant to be long-running or have an end date. If you want a persistent view of your organization’s issues, you need a project. If you want to track a collection of work to completion, you can use a project, repository milestones, sub-issues, or some weird combination of them all.
- GitHub issues and pull requests have a single comment thread, and attachments must live in a comment. When there are tons of comments, the page slows down and it becomes difficult to follow the conversation. If you want to attach a link for context, you have to leave a comment unless an administrator created a custom issue field for it. It’s inflexible.

I’m sure there’s more I could write, but this is already longer than I expected. Cheers, GitHub! I wish you well! I’m sure you’ll figure things out and improve in the future—I just won’t be there to experience it personally.

See you on Tangled!

---
title: libexpat and Sorona.xyz are not on the same team
link: https://blog.hartwork.org/posts/libexpat-and-soronaxyz-are-not-on-the-same-team/
source: lobste-rs
published: 2026-12-10T13:45:45Z
updated: 2026-12-10T13:45:45Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- blog.hartwork.org via hanno
labels:
- security
summary: Comments
content: extracted
html: 2026-12-10-libexpat-and-sorona-xyz-are-not-on-the-same-team.html
---

Someone kindly reached out to me today to make me aware that a site named Sorona.xyz runs a bounty program for Open Source projects, including libexpat.

There are a few problematic things to note about their program:

Their terms say under ["the license you grant"](https://sorona.xyz/terms#3-live-submissions-the-license-you-grant)…

> Submissions are not confidential to you, and we may share and **sell** them to third parties, including affected vendors, customers, and intelligence partners.

…(emphasis mine) and then under ["non-confidentiality and disclosure"](https://sorona.xyz/terms#5-non-confidentiality-and-disclosure) (emphasis mine):

> Submissions are not confidential to you. We control **whether**, when, and to whom a Submission is disclosed, shared, or **sold**, including pre-release coordination with the affected vendor and provision to our customers and partners. You agree not to publicly disclose a Submission **except as we permit**.

I am reading this as:

- You lose all rights to your submission.

- There is no guarantee that upstreams/libexpat are informed in-time or ever of the issue, and you gave up your rights to do that yourself.

- If you do get money, it is a share of a price that other actors paid to Sorona, and you could be feeding the black market rather than helping society.

Please report vulnerabilities [to libexpat directly](https://github.com/libexpat/libexpat/blob/master/SECURITY.md), not to or through Sorona. Thank you!

Let me close with links to other parties also warning of Sorona, if you are curious for:

- [Eclipse warns against Sorona](https://blogs.eclipse.org/post/mika%C3%ABl-barbero/report-eclipse-vulnerabilities-projects-not-soronaxyz)
- [Gitea warns against Sorona](https://blog.gitea.com/sorona-xyz-is-not-an-authorized-channel/)
- [OpenJS Foundation warns against Sorona](https://openjsf.org/blog/sorona.xyz-is-not-an-authorized-for-openjs-project-vulnerabilities)

Best, Sebastian Pipping

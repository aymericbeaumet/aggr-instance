---
title: Updates to our Usage Policy and cyber safeguards for cryptanalysis
link: https://claude.com/changelog/cyber-safeguards-cryptanalysis
source: hnrss-org
published: 2026-12-08T17:19:39Z
updated: 2026-12-08T17:19:39Z
first_seen: 2026-12-09T04:41:17.174269232Z
authors:
- meetpateltech
content: extracted
html: 2026-12-08-updates-to-our-usage-policy-and-cyber-safeguards-for.html
remote_preview:
  url: https://assets.claude.com/7284704a25ab92d2f45c2614f21f3f8f4c9b70af.png?w=2400&h=1260&fit=crop
  alt: Updates to our Usage Policy and cyber safeguards for cryptanalysis
---

We're expanding our cyber safeguards and updating our Usage Policy to prevent new or improved ways to break widely used cryptography.

Product

[Claude](https://claude.com/changelog?product=claude)\
[Claude Platform](https://claude.com/changelog?product=claude-developer-platform)\
[Claude Code](https://claude.com/changelog?product=claude-code)

Feature

[Safeguards](https://claude.com/changelog?feature=safeguards)

Model

[Claude Fable](https://claude.com/changelog?model=fable)\
[Claude Mythos](https://claude.com/changelog?model=mythos)\
[Claude Opus](https://claude.com/changelog?model=opus)

Share

We have expanded our cyber safeguards and are updating our Usage Policy to address the [accelerating mathematical capabilities](https://www.anthropic.com/news/joint-statement-cryptography) of advanced models. Both changes focus on preventing the advancement of methods to break widely used cryptography deployed in real-world systems.

Starting today, our [Usage Policy](https://www.anthropic.com/legal/aup) will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on.

The expanded safeguards are live on Claude Opus 5.5, Fable 5.2, and Mythos 5.2, and are expected to affect less than 0.006% of sessions on Opus.

These new safeguards cover research aimed at finding new ways to break widely used cryptography, such as attacks on today's standard algorithms, their post-quantum replacements, or the design of secure communication protocols. User requests impacted by these safeguards will soon show under a "cryptanalysis" category, and the safeguards apply to all customers, including those in the [Cyber Verification Program](https://support.claude.com/en/articles/14604842).

The changes aren't intended to restrict adding encryption to an app, developing non-cryptographic quantum algorithms, or finding bugs in cryptography code. Customers should still be able to fix flaws such as outdated cipher suites or weak random seeds, and update code to follow current best practices. The safeguards may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory. They may also flag permitted work by mistake, and we'll keep refining our safeguards to reduce these false positives. To report one, use `/feedback` in Claude Code.

## Earlier updates

Dec 7, 2026

Dec 7, 2026

## [The Plugins page is now available on Enterprise plans](https://claude.com/changelog/plugins-page-on-enterprise-plans)

Enterprise plans now get one Plugins page for everything you add to Claude, with your own plugins listed first.

Dec 7, 2026

## [Claude Tag now supports read-only GitHub access](https://claude.com/changelog/claude-tag-read-only-github-access)

Admins on Team and Enterprise plans can now let people in Slack ask Claude about a GitHub repository without letting Claude change it.

Dec 4, 2026

Dec 4, 2026

## [Inference hooks can now check uploaded files](https://claude.com/changelog/inference-hooks-check-uploaded-files)

File checks, now in beta for Inference hooks, let your organization's endpoint deny covered file uploads in claude.ai before Claude stores them.

Dec 3, 2026

Dec 3, 2026

## [Manage the Claude Platform with Terraform](https://claude.com/changelog/manage-claude-platform-with-terraform)

The Anthropic Terraform provider is now available in beta, so you can manage Claude Platform resources as code.

Dec 2, 2026

Dec 2, 2026

## [Control mobile app access for your organization](https://claude.com/changelog/control-claude-mobile-access)

Owners on Team and Enterprise plans can restrict or block access to their organization from the Claude mobile apps.

Dec 2, 2026

## [Block files and email by sensitivity label, now generally available](https://claude.com/changelog/sensitivity-label-blocking-generally-available)

Sensitivity label blocking is now generally available, so Claude won't read content with the Microsoft Purview labels your organization blocks in the Microsoft 365 connector or Claude for Word, Excel, PowerPoint, and Outlook, on a best-effort basis.

Dec 2, 2026

## [Access to Claude Science is moving into Claude](https://claude.com/changelog/claude-science-moving-into-claude)

Access to Claude Science (beta) is rolling out inside Claude, on the web and in the Claude desktop app. Access via the standalone Claude Science app will close.

Dec 2, 2026

## [Claude via AWS AI Factories is now available](https://claude.com/changelog/claude-via-aws-ai-factories)

Enterprises in approved geographies can now run Claude in their own data center, so inputs and outputs stay on premises.

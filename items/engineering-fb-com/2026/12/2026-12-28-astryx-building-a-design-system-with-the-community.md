---
title: 'Astryx: Building a Design System With the Community'
link: https://engineering.fb.com/2026/12/28/open-source/astryx-building-a-design-system-with-the-community/
source: engineering-fb-com
published: 2026-12-28T17:00:17Z
updated: 2026-12-28T17:00:17Z
first_seen: 2026-12-28T19:57:41.874853745Z
labels:
- open source
- web
summary: 'In June 2026, we open-sourced Astryx, a design system built from eight years of lessons learned from our own internal usage at Meta. Astryx rebuilds that foundation for customization, open contribution, and interfaces created by both people and AI agents. In the months since Astryx went public, the project has grown with new features, community [...] Read More... The post Astryx: Building a Design System With the Community appeared first on Engineering at Meta.'
content: extracted
html: 2026-12-28-astryx-building-a-design-system-with-the-community.html
remote_preview:
  url: https://engineering.fb.com/wp-content/uploads/2026/12/Astryx-Building-a-Design-System-With-the-Community-hero.png
---

In June 2026, we open-sourced [Astryx](https://astryx.atmeta.com/), a design system built from eight years of lessons learned from our own internal usage at Meta. Astryx rebuilds that foundation for customization, open contribution, and interfaces created by both people and AI agents. In the months since Astryx went public, the project has grown with new features, community experiments, and diverse questions about how interfaces should be built. Community feedback has changed what we built. As 2026 comes to a close, we’re grateful to everyone who has been a part of the Astryx community and contributed by reporting issues, improving documentation, and sharing ideas.

We’re looking back at what we learned together and sharing what we’re excited to explore in 2027.

![](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Astryx-image-1b.png)

As of December 15, 2026, the [Astryx repository](https://github.com/meta/astryx) had attracted significant attention, reaching **over 36K GitHub stars** and **over 2.8K forks**.

![](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Astryx-image-2.png)

The project’s [main website](http://astryx.atmeta.com) had strong traffic, with over 808K visitors since launch. We put a lot of effort into making this site a great place to explore the project through its [extensive documentation](https://astryx.atmeta.com/docs/getting-started) and an [interactive playground](https://astryx.atmeta.com/playground).

![](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Astryx-image-3b.png)

Between June 18 and December 15, 2026, the **@astryxdesign/core** package recorded **over 7.7 million npm downloads**, and **@astryxdesign/cli** recorded **over 4.3 million npm downloads** (**over 12 million** combined).

This extraordinary growth helps us measure general interest in the project, while community feedback and contributions helped us understand what developers need. Together, these viewpoints allow us to shape Astryx further.

## **A Shared Foundation, With Room to Make It Your Own**

Astryx builds on [StyleX](https://stylexjs.com/blog/introducing-stylex), an open-source styling system. StyleX lets you author styles that compile to atomic CSS, while Astryx adds the component conventions, themes, and patterns that help teams assemble a complete interface.

The official Astryx library relies on React for the component model, but that hasn’t stopped our community members from adapting Astryx’s visual language and patterns to other front-end frameworks like Vue and Svelte. These external efforts show how this open-source design system can reach beyond React through community-maintained implementations.

Astryx’s flexibility gives coding agents a reusable foundation for building interfaces. An AI agent creating a form or list view can use the CLI to find components, inspect their APIs, and start from templates for the project’s installed version. Building with those components brings shared styling and interaction patterns into the generated UI. Developers can then review, customize, and extend the result against the same design system, helping keep the application consistent as it grows.

## **Community Feedback Became Shared Improvements**

One example of a community-shared improvement began with a request from a developer building an Arabic- and Kurdish-language application. [The request](https://github.com/meta/astryx/issues/3618) showed how hardcoded English strings could block localization. It helped trigger a broader [internationalization effort](https://astryx.atmeta.com/blog/internationalizing-astryx) that included message catalogs, locale-aware text, and checks of rendered right-to-left layouts.

The issue did more than improve one application. It helped us treat localization as a system capability rather than cleanup left to individual products. Community review then improved translations and revealed where Astryx’s guidance needed to account for different languages and reading directions.

![](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Astryx-image-4b.png)

Looking at community efforts by the numbers, through December 15, 2026, **176 external contributors** opened **974 community-labeled pull requests**, with **615 merged** by that date. These changes continue to move Astryx forward by bringing new perspectives and insights to this open-source design system.

## **More Ways to Build, and More to Learn**

This fall, we [announced RichText as a stable Astryx package](https://astryx.atmeta.com/blog/introducing-astryx-richtext), bringing a Lexical-based editing field into themed forms. We also shared that [Astryx became available in v0](https://astryx.atmeta.com/blog/astryx-is-now-available-in-v0), an AI tool for building web apps and interfaces. Astryx’s design system acts as a skill that gives developers guidance, components, examples, and templates to further facilitate the development process.

Developers using coding agents showed us that components alone were not enough. Agents also needed machine-readable guidance, version-matched examples, predictable APIs, and ways to evaluate the rendered result. That feedback shaped [Astryx’s CLI](https://astryx.atmeta.com/blog/the-astryx-cli), [templates, documentation](https://astryx.atmeta.com/blog/astryx-cli-build-command), and [vibe-test](https://astryx.atmeta.com/blog/vibe-tests) approach.

We also made Astryx work better wherever people use it. [Astryx v0.6.0](https://astryx.atmeta.com/blog/astryx-v0-6-0) made the library responsive on the web, so components adapt to narrow screens, like a picker that opens as a touch-friendly bottom sheet on a phone. [Astryx v0.7.0](https://astryx.atmeta.com/blog/astryx-v0-7-0) improved how menus, sheets, dialogs, and toasts behave on mobile devices, with gesture support for common touch interactions. Accessibility is built in too: Components follow [WAI-ARIA keyboard patterns](https://astryx.atmeta.com/blog/astryx-v0-1-3), release checks include automated accessibility tests, and we fixed the accessibility issues those checks and our community surfaced.

By [v0.7.16](https://github.com/meta/astryx/releases/tag/v0.7.16), the work had increasingly shifted toward hardening real workflows: validation timing in forms, mobile state and focus, rich-text and table behavior, links, and more efficient tooling.

We also gathered in San Francisco to [talk with the design-systems community](https://astryx.atmeta.com/blog/astryx-meetup-are-design-systems-still-valuable) about how AI agents are changing the way interfaces are built. We kept coming back to the same core theme of how to preserve design intent as generation gets faster. We concluded that clear guidance helps agents work with the right components and patterns, while checking the generated interface shows how it looks and behaves in practice. [Our published evaluation approach](https://astryx.atmeta.com/blog/vibe-tests) helps us see where the guidance, components, or generated output need improvement.

## **Looking Toward 2027**

We’re excited to see more developers make Astryx their own with new brands, more language contributions, and new patterns for interfaces built with agents. We want to keep learning from real workflows and make useful guidance and examples easier to find.

If you’re exploring Astryx, [start with the docs](https://astryx.atmeta.com/docs/getting-started) or [try the playground](https://astryx.atmeta.com/playground), build a small form or list view in your React 19+ project, check its interactions, and [share what you learn](https://github.com/meta/astryx/discussions). Your questions, contributions and experiments are welcome.

Thank you for helping build the community around Astryx, and for showing what this shared foundation can become.

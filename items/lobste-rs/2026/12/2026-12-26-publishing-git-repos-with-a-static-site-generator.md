---
title: Publishing Git repos with a static site generator
link: https://alexwlchan.net/2026/static-git/
source: lobste-rs
published: 2026-12-26T13:41:39Z
updated: 2026-12-26T13:41:39Z
first_seen: 2026-12-27T02:47:58.969301497Z
authors:
- alexwlchan.net via hugoarnal
labels:
- vcs
summary: Comments
content: extracted
html: 2026-12-26-publishing-git-repos-with-a-static-site-generator.html
remote_preview:
  url: https://alexwlchan.net/images/cards/2026/static-git.jpg
---

Earlier this year, I started moving my personal code off GitHub, and into [a simpler, self-hosted setup](https://alexwlchan.net/2026/bare-git/). I started with private repositories, but now all of my code is stored in the same way, and public code is now shared at [https://alexwlchan.net/projects/](https://alexwlchan.net/projects/)

This is a fairly basic repository browser, but it has all the features I want. Each project starts with a README, then you can browse the commit history, the file tree, or see the contents of individual files. You can clone the repo for the full history and offline access, or download a tar snapshot of the latest version. Everything loads quickly with minimal load on my server, and there’s no JavaScript or third-party dependencies.

Like everything else on my domain, this is a static website. I have a script that gathers all of the information from my Git repos, packages it as HTML pages and static files, and uploads those to my web server. I don’t have to run any additional software on my server, and static websites can absorb large amounts of traffic.

This has been a fun project, and I wish I’d done it years ago.

## Motivation and inspiration

I’ve thought about leaving GitHub for a while. I want to reduce my reliance on US technology companies, I don’t love Microsoft or GitHub’s politics, and GitHub’s reliability has been buckling under the weight of AI-generated code.

GitHub is overkill for my personal projects, and I don’t use any of its collaborative features. I contribute to other people’s repos, but I neither receive nor expect external contributions on my own projects. I’m sharing code for other people to read and learn from, not to create popular open source projects that have a large community attached.

I’ve always felt strongly about publishing my words on my own domain. I don’t write on Medium or Substack or Tumblr, because I want to control how they’re presented and used – I don’t want my words to be “content” for somebody else’s editorial or business model. But my code is just as much a part of my work as my words, and in hindsight, I should have been treating it the same way.

I was inspired by [Stagit](https://codemadness.org/stagit.html), a static Git page generator written by Hiltjo Posthuma. It’s a tool that converts a Git repository into a series of static HTML files, which is a much better approach. I could use my existing web server, which already hosts static files, and skip the operational burden of extra software. I wrote my own static site generator, so I could learn more about Git and design my own pages.

This all led to my repos being published as static pages on `alexwlchan.net`.

## Visual tour of my new projects browser

My projects browser uses the same templates and CSS as the rest of my site, so they look similar to everything else I publish. I’ve been refining this design for a decade, and I love how clean it is compared to most other websites.

Building on my existing styles means I get a lot of good stuff “for free”, including a nice mobile layout, dark mode, theme colours, and [my custom syntax highlighting palette](https://alexwlchan.net/2025/syntax-highlighting/).

Here’s a list of the key pages, with screenshots from a variety of projects.

### README

All of my repos have a `README.md` file, which I render as the homepage of a project, plus a header with some handy links:

![A README for funkycache, which looks like other web pages on my site. There's a large white card with a red border at the top with the name, description, and key links, followed by the README rendered as body text. The body includes a code example, which has syntax highlighting.](https://alexwlchan.net/images/2026/projects_readme_1x.png)

Immediately I much prefer this to a generic GitHub README, because it feels so much more “me”.

The colour card at the top with key information and links is a component I originally designed for my [book tracker](https://alexwlchan.net/book-reviews/). I like having clone and download links prominently visible, which feels in the spirit of Git and sharing code.

Because this is just another HTML page that’s in my website, it gets the benefits of all my post-build validation checks. I have linters that check for broken links, malformed HTML, missing alt text on images, and more, and now all those checks run against my public READMEs.

### Commit history

The list of commits is shown as a single scrolling list. There’s no pagination or lazy loading; you can skim the complete history of a project in a single page:

![A web page showing a list of commits. The commits are grouped by month (November 2026, July 2026, May 2026), and each per-month group is a bulleted list. Each commit in the list is a red underlined link with the commit summary, then smaller text in grey showing the exact date and number of lines changed.](https://alexwlchan.net/images/2026/projects_commits_1x.png)

This shows the history of the `main` branch, which is fine for my personal projects. They have a pretty linear history, and I only use branches for work-in-progress that I’m not ready to publish yet.

I have month-level headings, because most projects only have a handful of commits per month. It breaks up the monotony of a single list.

You’ll notice these commits don’t have an author – I omit the author if it’s me, because we’re on my site, and it’s implied. If somebody else sends me a patch, their name does appear on this page.

Most of my projects only have a few hundred commits, but I tested this design with a larger repo that has 10,000 commits, and the page was still small and loaded quickly. You can get a lot of information in a static HTML page if you don’t junk it up with JavaScript.

I can make this a single list because I’m only generating this page once, when I render the entire site. This would be too expensive to render for a dynamic site.

### Individual commits

Each commit has its own page, with metadata at the top, and a per-file diff:

![A web page with the data about a single commit. The title is the commit message, followed by a table of commit details including date, parent, and author. There's then a red line, and a list of changed files, with red/green diff markers for each changed file.](https://alexwlchan.net/images/2026/projects_single_commit_1x.png)

This is the page I’m least satisfied with – the diffs could be nicer. I’m just using the default diffing output from PyGit2, which roughly corresponds to `git diff` output, and I’ll need to understand it properly to make any changes. I also want to improve the presentation of the metadata at the top of the page, which feels quite clunky and mechanical.

### File tree

My favourite page is the file tree for a repo, with folders you can expand or collapse to see their contents:

![A page titled “Files” showing a file tree, with a list of folders and files at the top level. The folder “tests” is expanded to show more items, and the folder “javascript” is expanded under that and has a red highlight. Each folder icon has a vertical line to show which items it includes.](https://alexwlchan.net/images/2026/projects_file_tree_1x.png)

I’m proud of this page because I drew all the icons myself, and it works entirely without JavaScript. The list of files/folders is an HTML list, and each folder is an [HTML5 `<details>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details) which expands to reveal more lists beneath it. If you’re looking for a specific file, the browser’s built-in ⌘+F can find it and expand that item in the page. Semantic HTML for the win!

Binary files link directly to the raw file, while individual text files link to an HTML page which renders the file with syntax highlighting.

### Releases

Most of my repos have a `CHANGELOG.md` file with the release history, which gets rendered as a standalone page:

![A web page with red headings for each release (v1.5.0, v1.4.1, v1.4.0). Each heading has small grey text with the date and commit ID, and then the full text of each release is shown beneath the heading.](https://alexwlchan.net/images/2026/projects_changelog_1x.png)

The headings link to the commit associated with that release, which I query from the Git tags.

I want to write more detailed release notes, and I’m not sure the headings are sufficiently prominent. I might redesign this page to improve the distinction between each release, and make it easier to jump to specific releases.

## How does it work?

The canonical storage for all my Git repos is a folder on a local hard drive. That folder is a collection of bare repositories, and each checkout pulls and pushes from the bare repo. That folder is backed up both locally and to Backblaze.

When I push to the bare repo, that triggers a [post-receive Git hook](https://git-scm.com/docs/githooks#post-receive) that runs all the repo tests, and optionally rebuilds this site (if the repo is published on this site).

The hard drive is plugged into my Mac mini, which uses the file path as the Git remote URL. On my other devices, I’m accessing the Mac mini over Tailscale and SSH.

I’ve copied all my existing GitHub repos to this setup, and replaced them with a small README that points readers to the new URL.

### The publishing pipeline

The repository for `alexwlchan.net` has a list of repositories I want to make public, so new repos are private by default.

When I build the site, I use the [pygit2 library](https://www.pygit2.org/) to read information about my Git repos. This step is relatively slow, so I cache the repo data on the latest commit ID – in most builds, I don’t need to go back to the repo. This was a significant motivator for building [funkycache](https://alexwlchan.net/2026/funkycache/), a function-based caching library for Python.

All this data gets rendered as a series of HTML pages, binary files, and a tar.gz snapshot of the latest files. Because this step happens offline, I’m not fussed about performance. I can do analysis or processing that’s relatively slow, but I’m fine as long as the rendered HTML loads quickly.

The HTML pages get served by [Caddy](https://caddyserver.com/). This includes the `.git` directory, and Git’s [“dumb protocol”](https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols#_the_dumb_protocol) means I can serve it without any Git-specific code in my server.

### Replacing GitHub Actions with shell scripts

I’ve replaced [GitHub Actions](https://github.com/features/actions) with two pieces:

- Each project has a file `scripts/run_{name}_tests.sh`, which runs the complete set of automated checks for that project (including linting, formatting, and tests). This is like Actions YAML config, but a shell script I can run directly.

  I have a shell alias `ts` that looks for a script with this name, so when I’m in my terminal, I can switch to any project and type `ts` to run all the tests by hand.

- Each bare repo has a post-receive hook that runs that script after every push. If a push fails, I get a warning in my terminal and the failed test output to a file on my Desktop. It’s a low-fi notification system that’s working well for me.

The post-receive hook runs on my primary Mac, which has all the bare repos. This would be dangerous if I had lots of external contributions, but I author all of this code (and I still write my personal projects by hand, not with an LLM), so I consider this to be relatively safe.

### Receiving external contributions by email

If somebody has a burning desire to send me a patch, they can’t send a pull request, but they can do it [the old-fashioned way](https://git-scm.com/book/en/v2/Appendix-C:-Git-Commands-Email) – generating a patch file and sending me an email. I don’t expect this will happen very often (if ever), but that escape hatch exists.

Many GitHub projects are now being overwhelmed by AI slop PRs, and I’m not disappointed to be out before that got to me.

## Alternative approaches

I’m very happy with my static site generator, but I considered several alternatives before moving everything off GitHub:

1. **Moving to another hosted code forge, like GitLab or Codeberg.** That would get me off GitHub, but it’s replacing one dependency with another. I don’t need most of the features of these larger coding platforms, and I wanted something that would run on this site.

2. **Self-hosting a Git forge or Git browser.** I’ve tried running services like [Gitea](https://about.gitea.com/) and [GitWeb](https://git-scm.com/book/en/v2/Git-on-the-Server-GitWeb) to share my repos, but like GitHub they have a lot of features I don’t use or need. As I was drafting this post, I came across Gani Georgiev’s project [BugStage](https://bugstage.dev), which is designed for single maintainers, and has a feature set closer to my needs. Even so, the sharp rise in security vulnerabilities means I want to be running fewer public-facing services, not more.

3. **Writing my own read-only Git browser.** I wrote a basic Python app to be a Git browser, and a read-only app would reduce the vulnerability surface, but I still wasn’t keen on running another public-facing service. This code got recycled into my static site generator.

## What’s next?

I have some ideas for how to improve this further:

- **Improving the diff view on commit pages.** Right now I only have line-level diffing, but I’d love to get word-level diffing. I also want to tidy up the header information on diffs, so it looks less like the raw output from `git diff`.

- **Allow browsing older versions of a file.** Right now you can only see and download the latest version of a file, which is fine in many contexts, but I want permalinks to specific versions when I’m linking to code in an article.

  This increases the number of pages I have to export and render, but I have some ideas that might make it tractable.

- **Open source the code.** There’s an irony in describing a system for sharing code, but keeping it closed source. I used to share the source code for `alexwlchan.net`, and I’d like to again, but the size of the repo is an issue for my current setup. Rendering the pages is fine; uploading the multi-gigabyte tarball and `.git` directory to my web server is not.

## Conclusion

I’m incredibly happy with this setup. I had fun bending Git to my will, I’ve removed another hosted dependency, and my projects feel like a natural part of this website.

This also came with an unexpected security benefit. I still use my GitHub account [for work](https://github.com/tailscale), and removing GitHub from my personal devices creates a stronger boundary – it removes a potential stepping stone into my work’s organisation.

In the last year, I’ve combined all my online output into a single domain: my writing, my notes, my book reviews, and now my code. I’m publishing more than ever, and excited to keep going in 2027.

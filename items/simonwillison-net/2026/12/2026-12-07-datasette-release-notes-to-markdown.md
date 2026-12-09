---
title: Datasette release notes to Markdown
link: https://simonwillison.net/2026/Dec/7/datasette-release-notes/
source: simonwillison-net
published: 2026-12-07T02:22:36Z
updated: 2026-12-07T02:22:36Z
first_seen: 2026-12-09T18:48:32.304170480Z
labels:
- datasette
- markdown
- pyodide
- python
- restructuredtext
- sphinx-docs
summary: 'Tool: Datasette release notes to Markdown Another deeply specific tool. Datasette''s changelog is maintained as a changelog.rst file, but I like to publish those release notes in parallel as Markdown through GitHub''s "releases" feature. That means I need to convert reStructuredText to Markdown. I had previously used my Rich text to Markdown tool for this - copying the rendered release notes in to get Markdown back out again - but I still had to do manual cleanup on that every time I used it. I now have a page I can visit which uses Pyodide to run Sphinx against the latest copy of the rST release notes, fetched directly from GitHub. Tags: markdown, pyodide, datasette, sphinx-docs, python, restructuredtext'
content: extracted
html: 2026-12-07-datasette-release-notes-to-markdown.html
remote_preview:
  url: https://static.simonwillison.net/static/2026/release-notes-to-markdown.webp
  alt: Screenshot of a web tool titled "Datasette release notes to Markdown", which converts a release from the Datasette changelog into Markdown for a GitHub release. It has two text inputs, one for a changelog.rst URL and one for an objects.inv URL, each pre-filled with a default, followed by a blue Conv
---

[Datasette release notes to Markdown](https://tools.simonwillison.net/datasette-release-notes) — Datasette release notes to Markdown converts a release from the Datasette changelog.rst into GitHub-ready Markdown, using Sphinx in the browser via Pyodide. The page resolves intersphinx links against the objects.inv file of a docs site, makes internal links and images absolute, and lets you pick a release, copy the result, or view it in the docs. Sphinx warnings and the decoded inventory contents are shown for troubleshooting.

Another deeply specific tool. Datasette's changelog is maintained [as a changelog.rst file](https://github.com/simonw/datasette/blob/main/docs/changelog.rst), but I like to publish those release notes in parallel as Markdown through GitHub's "releases" feature.

That means I need to convert reStructuredText to Markdown. I had previously used my [Rich text to Markdown](https://tools.simonwillison.net/rich-text-to-markdown) tool for this - copying the rendered release notes in to get Markdown back out again - but I still had to do manual cleanup on that every time I used it.

I now have a page I can visit which uses Pyodide to run Sphinx against the latest copy of the rST release notes, fetched directly from GitHub.

[![Screenshot of a web tool titled \"Datasette release notes to Markdown\", which converts a release from the Datasette changelog into Markdown for a GitHub release. It has two text inputs, one for a changelog.rst URL and one for an objects.inv URL, each pre-filled with a default, followed by a blue Convert button. Below that, a Release dropdown has 1.0a48 (2026-12-08) selected, and a Markdown section with a \"View in docs\" link shows a monospace text area containing the generated release notes, starting with a summary paragraph and a \"### Table filter form\" heading.](https://static.simonwillison.net/static/2026/release-notes-to-markdown.webp)](https://tools.simonwillison.net/datasette-release-notes)

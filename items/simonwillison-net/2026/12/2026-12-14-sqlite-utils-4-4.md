---
title: sqlite-utils 4.4
link: https://simonwillison.net/2026/Dec/14/sqlite-utils/
source: simonwillison-net
published: 2026-12-14T22:41:58Z
updated: 2026-12-14T22:41:58Z
first_seen: 2026-12-15T16:59:40.556443350Z
labels:
- annotated-release-notes
- sqlite-utils
summary: 'Release: sqlite-utils 4.4 table.transform() and table.extract() now accept a before_swap= callback. You can use this to inspect or modify the replacement table after the rows have been copied but before it takes the place of the original. (#1064) That feature was suggested by GPT-6.3 Astra to help resolve an edge case in the implementation of column extraction for Datasette. Tags: sqlite-utils, annotated-release-notes'
content: extracted
html: 2026-12-14-sqlite-utils-4-4.html
---

> `table.transform()` and `table.extract()` now accept a `before_swap=` callback. You can use this to [inspect or modify the replacement table](https://sqlite-utils.datasette.io/en/latest/python-api.html#python-api-before-swap) after the rows have been copied but before it takes the place of the original. ([#1064](https://github.com/simonw/sqlite-utils/pull/1064))

That feature was suggested by GPT-6.3 Astra to help resolve an edge case in the implementation of [column extraction for Datasette](https://simonwillison.net/2026/Dec/14/refactoring-tables/).

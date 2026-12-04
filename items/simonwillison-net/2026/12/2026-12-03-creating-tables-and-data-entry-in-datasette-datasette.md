---
title: Creating tables and data entry in Datasette (Datasette Advent Day 3)
link: https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/
source: simonwillison-net
published: 2026-12-03T23:59:21Z
updated: 2026-12-03T23:59:21Z
first_seen: 2026-12-04T09:54:19.302527607Z
labels:
- datasette
- youtube
summary: 'Creating tables and data entry in Datasette (Datasette Advent Day 3) Today''s video covers creating tables in Datasette, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships. It also features the new ability to set the "label column" for a table (added in Datasette 1.0a47), so that when that table is included in a relationship Datasette knows which columns to use to summarize it. In this video I used this uvx command to launch Datasette without needing to first install it: uvx --pre datasette sightings.db --create --root The --pre gets me the latest Datasette alpha, --create causes it to create that sightings.db database if it does not yet exist, and the --root option gives me a URL in my terminal I can use to sign in as root, ensuring I have the permissions needed to create and alter tables and insert data. Tags: youtube, datasette'
content: extracted
html: 2026-12-03-creating-tables-and-data-entry-in-datasette-datasette.html
remote_preview:
  url: https://img.youtube.com/vi/i3dfR7xm3iI/maxresdefault.jpg
---

**[Creating tables and data entry in Datasette (Datasette Advent Day 3)](https://www.youtube.com/watch?v=i3dfR7xm3iI)**. Today's video covers creating tables in Datasette, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships. It also features the new ability to set the "label column" for a table ([added in Datasette 1.0a47](https://docs.datasette.io/en/latest/changelog.html#label-templates-and-setting-a-table-s-label-column)), so that when that table is included in a relationship Datasette knows which columns to use to summarize it.

[Creating tables and data entry in Datasette (Datasette Advent Day 3)](https://www.youtube.com/watch?v=i3dfR7xm3iI)

In this video I used this `uvx` command to launch Datasette without needing to first install it:

```
uvx --pre datasette sightings.db --create --root
```

The `--pre` gets me the latest Datasette alpha, `--create` causes it to create that `sightings.db` database if it does not yet exist, and the `--root` option gives me a URL in my terminal I can use to sign in as root, ensuring I have the permissions needed to create and alter tables and insert data.

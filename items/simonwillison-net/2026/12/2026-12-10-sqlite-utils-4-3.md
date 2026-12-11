---
title: sqlite-utils 4.3
link: https://simonwillison.net/2026/Dec/10/sqlite-utils/
source: simonwillison-net
published: 2026-12-10T23:17:18Z
updated: 2026-12-10T23:17:18Z
first_seen: 2026-12-11T01:55:14.121272709Z
labels:
- schema-migrations
- sqlite
- sqlite-utils
summary: 'Release: sqlite-utils 4.3 As is increasingly the case this month, recording an advent calendar video about migrations in sqlite-utils inspired me to add a new feature: you can now create and update migration files using the CLI. Here''s an example: sqlite-utils create-table creatures.db \ creatures id integer name text --pk id -R sqlite-utils add-column creatures.db \ creatures weight float --record -R is short for --record - in both cases it means that instead of applying the specified change to the database that change should instead be written to a migrations.py file. Having constructed that file, you can apply those migrations to a database like this: sqlite-utils migrate creatures.db Tags: sqlite-utils, schema-migrations, sqlite'
content: extracted
html: 2026-12-10-sqlite-utils-4-3.html
---

As is increasingly the case this month, recording [an advent calendar video](https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/) about migrations in `sqlite-utils` inspired me to add a new feature: you can now create and update migration files [using the CLI](https://sqlite-utils.datasette.io/en/latest/migrations.html#creating-migrations-from-the-cli). Here's an example:

```
sqlite-utils create-table creatures.db \
  creatures id integer name text --pk id -R
sqlite-utils add-column creatures.db \
  creatures weight float --record
```

`-R` is short for `--record` - in both cases it means that instead of applying the specified change to the database that change should instead be written to a `migrations.py` file.

Having constructed that file, you can apply those migrations to a database like this:

```
sqlite-utils migrate creatures.db
```

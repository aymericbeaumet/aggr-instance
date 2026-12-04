---
title: datasette-graphql 3.1a0
link: https://simonwillison.net/2026/Dec/3/datasette-graphql/
source: simonwillison-net
published: 2026-12-03T19:04:57Z
updated: 2026-12-03T19:04:57Z
first_seen: 2026-12-04T09:54:19.302527607Z
labels:
- datasette
- graphql
summary: 'Release: datasette-graphql 3.1a0 The most notable features in this release for the Datasette GraphQL API endpoint plugin: GraphQL queries now run as the signed-in actor, so they work on instances and tables that require authentication - whether the actor signed in with a cookie or an API token. #97 Upgraded the bundled GraphiQL from 1.5.1 to 4.1.2. #106 GraphiQL now sends queries to the correct endpoint when Datasette is running with a base_url, including in Datasette Lite. #106 Now requires Datasette 1.0a47 or later. Getting GraphiQL working with Datasette Lite was worthwhile because it means I can now link to live demos of different queries without needing to run a dedicated server. The README has links to those in a bunch of places now, for example this one. I had to bump to GraphiQL 4.1.2 but no later because GraphiQL versions 5 and 6 switch CodeMirror out for Monaco, and Monaco still doesn''t have a good story for running on a mobile phone. Tags: datasette, graphql'
content: extracted
html: 2026-12-03-datasette-graphql-3-1a0.html
---

The most notable features in this release for the Datasette GraphQL API endpoint plugin:

- GraphQL queries now run as the signed-in actor, so they work on instances and tables that require authentication - whether the actor signed in with a cookie or an API token. [#97](https://github.com/simonw/datasette-graphql/issues/97)
- Upgraded the bundled GraphiQL from 1.5.1 to 4.1.2. [#106](https://github.com/simonw/datasette-graphql/pull/106)
- GraphiQL now sends queries to the correct endpoint when Datasette is running with a `base_url`, including in [Datasette Lite](https://lite.datasette.io/). [#106](https://github.com/simonw/datasette-graphql/pull/106)
- Now requires Datasette 1.0a47 or later.

Getting GraphiQL working with Datasette Lite was worthwhile because it means I can now link to live demos of different queries without needing to run a dedicated server. The README has [links to those](https://simonwillison.net/2026/Dec/3/datasette-graphql/) in a bunch of places now, for example [this one](https://lite.datasette.io/?install=datasette-graphql&url=https://gist.githubusercontent.com/simonw/77d1a7cdb8df33e32b5f7fcd9c31405d/raw/github.db#/graphql/github?query=%0A%7B%0A%20%20issues%20%7B%0A%20%20%20%20nodes%20%7B%0A%20%20%20%20%20%20number%0A%20%20%20%20%20%20title%0A%20%20%20%20%20%20user%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20login%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A).

I had to bump to [GraphiQL 4.1.2](https://github.com/graphql/graphiql/blob/main/packages/graphiql/CHANGELOG.md#412) but no later because GraphiQL versions 5 and 6 switch CodeMirror out for Monaco, and Monaco still doesn't have a good story for running on a mobile phone.

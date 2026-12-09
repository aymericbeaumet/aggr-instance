---
title: What's the rush? Postgres 19.0 at PlanetScale
link: https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale
source: planetscale-com
published: 2026-12-09T00:00:00Z
updated: 2026-12-09T00:00:00Z
first_seen: 2026-12-09T18:48:32.304170480Z
authors:
- Matt Blewitt
labels:
- postgres
summary: Postgres 19.0 has been released and boasts a bunch of great new features, but we're releasing it first as a preview on PlanetScale.
content: extracted
html: 2026-12-09-what-s-the-rush-postgres-19-0-at-planetscale.html
remote_preview:
  url: https://planetscale.com/assets/whats-the-rush-postgres-19-0-at-planetscale-social-q0fxAvo0.png
---

Postgres 19.0 was [released on November 19, 2026](https://www.postgresql.org/about/news/postgresql-19-released-3449/). It is now available on PlanetScale as a preview release for testing, but we do not recommend using it in production. Before general availability, we will wait for 19.1 and assess it against our validation process. We expect 19.1 to release in [Q1 of 2027](https://www.postgresql.org/developer/roadmap/).

Postgres 19 represents an enormous amount of work from the Postgres community for which we are grateful. However, given our strong preference for reliability, we're exercising caution until this major version stabilizes into something we've verified as ready for general availability.

In the first six days after release, [more than a dozen bugs](https://www.postgresql.org/list/pgsql-bugs/since/202611190000/) affecting 19.0 were reported. Their severity validated our cautious approach. Notable examples include:

- **A server crash.** With `auto_explain.log_analyze` on, `EXPLAIN (BUFFERS)` on a plan with an index scan [crashes the backend](https://www.postgresql.org/message-id/19918-3ea4d551a1a65ca9%40postgresql.org) and forces crash recovery for every session on the server. The [fix was committed](https://www.postgresql.org/message-id/CAH2-Wznrv4%3DWSG35aMGgqqcgLRNY0cw1RFYRc%3DqEa4YURYH2ng%40mail.gmail.com) after GA tagging, missing 19.0. Such a trivial SIGSEGV is not something we want our customers exposed to in production.
- **An upgrade blocker.** `pg_upgrade` from 18 [fails](https://www.postgresql.org/message-id/19928-c3f1f0dc1c0a44e9%40postgresql.org) if a parent table has a `NOT NULL … NO INHERIT` constraint and inheritance children.
- **A planner regression.** A change new to 19.0 causes the planner to repeatedly parse non-inlinable SQL functions used in index expressions or predicates on every planning cycle, [slowing planning by up to 4x](https://www.postgresql.org/message-id/19936-18b6b05cb57f75c6%40postgresql.org) on tables with many such indexes.

We don't take the decision to delay GA for Postgres 19 lightly. We value getting new releases into customer hands as quickly as possible, but must balance this with providing best-in-class reliability.

## [It matters more on a managed database](https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale#it-matters-more-on-a-managed-database)

We must take great care with new major version releases, for the sake of reliability, security, and customer experience.

Major upgrades are difficult to reverse since `pg_upgrade` has no downgrade path. If a 19.0 bug affects a customer, the options are to wait for an upstream fix, carry a patch, or move data back to 18. All of these are slow.

We must validate more than just Postgres. Our own extensions, like [Database Traffic Control®](https://planetscale.com/docs/postgres/traffic-control) and [TIN search](https://planetscale.com/docs/postgres/search), and the community extensions our customers use each need a build for 19 and testing against it. On [Neki](https://planetscale.com/docs/neki), we must validate a new major version through the Routers, the Admin control plane, and failover.

Minor releases also carry risk. The November 2024 update [broke the extension ABI](https://www.postgresql.org/about/news/out-of-cycle-release-scheduled-for-november-21-2024-2958/) that TimescaleDB relied on, and the February 2026 update [broke `substring()` on non-ASCII text](https://www.postgresql.org/about/news/out-of-cycle-release-scheduled-for-february-26-2026-3241/). Both needed out-of-cycle fixes. For this reason, at PlanetScale every release goes through a soak period and our regression suite before we consider it production-ready for our customers' databases.

A .0 release gets a longer soak period.

## [The 19 cycle had more fixes than usual](https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale#the-19-cycle-had-more-fixes-than-usual)

Before GA, the project closed [208 open items for version 19](https://wiki.postgresql.org/wiki/PostgreSQL_19_Open_Items). For version 18, it [closed 59](https://wiki.postgresql.org/wiki/PostgreSQL_18_Open_Items).

Postgres 19 needed four betas and two release candidates, where 18 needed three and one respectively. GA moved to November 19, 55 days later in the year than 18. The release team gave the cause as ["the volume of fixes that have been added to the back branches."](https://www.postgresql.org/message-id/f161fbb7-e193-42eb-bec7-4cfc1af74a50%40postgresql.org) Robert Haas [argues](https://neon.com/blog/postgres-19-is-late-and-its-ais-fault) that LLM-assisted bug finding produced much of that volume.

The project also removed features very late in the cycle. [Beta 4](https://www.postgresql.org/about/news/postgresql-19-beta-4-released-3386/) removed SQL/PGQ graph queries, online data checksums, temporal `FOR PORTION OF`, and `MERGE`/`SPLIT PARTITIONS`. [RC2](https://www.postgresql.org/about/news/postgresql-187-1712-1616-1520-1425-and-19-rc-2-released-3442/) reverted a `JSON_ARRAY()`/`JSON_OBJECT()` change that could leave expression indexes stale. These were the right decisions, but they show how much was still changing in the weeks before GA.

## [What the history shows](https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale#what-the-history-shows)

We measured this in the Postgres `git` history. For Postgres 13 to 17, we counted the fixes committed to each new release branch that were not back-ported to the previous branch. These are almost always bugs in code that is new in that version. In every one of those releases, these fixes came fastest before the first minor release, at about twice the rate of the rest of the first year.

From 14.1 to 18.1, each first minor release fixed from 25 to over 55 bugs across the supported branches ([14.1](https://www.postgresql.org/about/news/postgresql-141-135-129-1114-1019-and-9624-released-2349/), [15.1](https://www.postgresql.org/about/news/postgresql-151-146-139-1213-1118-and-1023-released-2543/), [16.1](https://www.postgresql.org/about/news/postgresql-161-155-1410-1313-1217-and-1122-released-2749/), [17.1](https://www.postgresql.org/about/news/postgresql-171-165-159-1414-1317-and-1221-released-2955/), [18.1](https://www.postgresql.org/about/news/postgresql-181-177-1611-1515-1420-and-1323-released-3171/)). Some bugs introduced in a .0 release were serious and stayed for months:

- **Postgres 14.0–14.3:** an optimization added in 14 caused `CREATE INDEX CONCURRENTLY` and `REINDEX CONCURRENTLY` to silently miss rows. An [out-of-cycle 14.4 release](https://www.postgresql.org/about/news/postgresql-144-released-2470/) fixed it in June 2022, eight and a half months after 14.0.
- **Postgres 18.0–18.2:** `json_strip_nulls()` and `jsonb_strip_nulls()` lost their `IMMUTABLE` marking. The [fix in 18.3](https://www.postgresql.org/about/news/postgresql-183-179-1613-1517-and-1422-released-3246/) needed a manual catalog update on clusters created with an earlier 18.x.

*Source: PlanetScale analysis of the Postgres git repository. Fixes committed to each release branch and not back-ported to the previous branch, excluding documentation, test, translation, and non-fix changes. Rates are per week between minor releases, for about one year after each .0 release.*

Postgres 18 did not follow the pattern. Its rate of version-specific fixes did not fall after 18.1, and stayed high for its whole first year. It is early, but Postgres 19 started at the highest rate in our data.

## [How you can prepare](https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale#how-you-can-prepare)

We encourage you to create a new [preview database](https://planetscale.com/docs/postgres/cluster-configuration/versions) to try Postgres 19.0's new features and test your schemas and queries ahead of GA.

- **Read "Migration to Version 19" in the [release notes](https://www.postgresql.org/docs/19/release-19.html).**
- **Plan index rebuilds if you use ICU or the builtin collation provider with `LC_CTYPE=C`.** Text search and `pg_trgm` indexes need a rebuild after the upgrade.
- **Set a `lock_timeout` for `REPACK (CONCURRENTLY)`.** It replaces `VACUUM FULL` and `CLUSTER`, but still takes an `ACCESS EXCLUSIVE` lock for the final swap.

Keep an eye on [the changelog](https://planetscale.com/changelog) for more updates towards PlanetScale Postgres 19 GA.

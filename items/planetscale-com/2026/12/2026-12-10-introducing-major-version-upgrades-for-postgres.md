---
title: Introducing Major Version Upgrades for Postgres
link: https://planetscale.com/blog/introducing-postgres-major-version-upgrades
source: planetscale-com
published: 2026-12-10T00:01:00Z
updated: 2026-12-10T00:01:00Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- Tom Pang
labels:
- postgres
- product
summary: Use dedicated read replicas to upgrade Postgres to a major version
content: extracted
html: 2026-12-10-introducing-major-version-upgrades-for-postgres.html
remote_preview:
  url: https://planetscale.com/assets/introducing-postgres-major-version-upgrades-social-DfRPQDhs.png
---

Starting today, you can upgrade a Postgres dedicated read replica to a new major version. Our recommended upgrade path combines this with Postgres's built-in logical replication to safely upgrade your database to a new major version.

## [Why major version upgrades on dedicated read replicas?](https://planetscale.com/blog/introducing-postgres-major-version-upgrades#why-major-version-upgrades-on-dedicated-read-replicas)

Postgres supports "in-place" major upgrades using the `pg_upgrade` CLI command. However, doing so leaves users with several gaps around upgrading their production database:

1. After an in-place major upgrade, all replicas need rebuilding, leaving you without HA until that is done.
2. After an in-place major upgrade, you cannot restore the database from a backup until the first new backup finishes.

Instead of designing upgrades on primary databases, which leave the cluster in an undesirable state for a production database, we recommend upgrading a dedicated read replica, which detaches it from the primary. Then use logical replication from the primary to the newly upgraded database, and cut over safely once the newly upgraded database has a backup and replicas.

## [Upgrading a Dedicated Read Replica](https://planetscale.com/blog/introducing-postgres-major-version-upgrades#upgrading-a-dedicated-read-replica)

Upgrading is very similar to detaching a replica.

Once the upgrade has started, you can view the new branch to monitor status:

## [Get started](https://planetscale.com/blog/introducing-postgres-major-version-upgrades#get-started)

Learn more about this upgrade flow [in the docs](https://planetscale.com/docs/postgres/cluster-configuration/major-version-upgrades). Major version upgrades to Postgres 19 will be available once Postgres 19.1 reaches GA. See [why we're waiting for 19.1](https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale) before recommending Postgres 19 for production.

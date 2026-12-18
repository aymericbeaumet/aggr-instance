---
title: Announcing external shards in Neki
link: https://planetscale.com/blog/announcing-external-shards-in-neki
source: planetscale-com
published: 2026-12-18T00:00:00Z
updated: 2026-12-18T00:00:00Z
first_seen: 2026-12-18T19:39:56.170984405Z
authors:
- Florent Poinsard
- Rohit Nayak
labels:
- neki
- product
summary: Don't wait until 2 AM to update your app. Point your application to Neki now, let its router read and write from your external database, and cut over with no downtime whenever you're ready.
content: extracted
html: 2026-12-18-announcing-external-shards-in-neki.html
remote_preview:
  url: https://planetscale.com/assets/announcing-external-shards-in-neki-social-CugqQ7sD.png
---

If you've been around long enough, you've probably used the strangler fig pattern to replace an old API. You put a router in front of your current API and over time redirect all traffic to a new one.

But you've probably never done that with a database. Without a router intercepting queries, migrations take a lot of planning leading up to the fraught moment of cutting over your application to the new database. Praying and hoping that nothing gets lost in between.

One of the keys to understanding Neki, horizontally sharded Postgres, is its router. It's what makes many individual Postgres clusters look like one to your application. Until now, all of these shards were inside PlanetScale.

This all changes with external shards on Neki, launching today. Your Neki database can now adopt your current database as one of its shards, routing queries to where your data already is: including Amazon RDS, Aurora, Google Cloud SQL, AlloyDB, Supabase, and even PlanetScale Postgres.

## [How it works](https://planetscale.com/blog/announcing-external-shards-in-neki#how-it-works)

An external shard is an existing Postgres database that Neki treats as a shard in your cluster. Neki copies and replicates data from the external shard in the background, while the router allows you to redirect your application to Neki *before* your migration is complete.

You can selectively move your applications to the Neki router and evaluate production queries while your existing Postgres database still serves them.

Once all your applications connect through Neki and you’ve verified the copy, you're free to cut over at any time. Neki will briefly buffer writes while it applies the last changes and then route reads and writes to the managed shard.

Your applications stay connected the whole time and see no downtime.

## [Migrating one app at a time](https://planetscale.com/blog/announcing-external-shards-in-neki#migrating-one-app-at-a-time)

Consider this example of an online store.

Say our **checkout** API *writes* each new order to `public.orders` on PlanetScale Postgres, and a **shipping** worker *reads* that table. The table currently has five orders (`1001-1005`).

If we move **checkout** to Neki first, how does **shipping** still see every order?

With an external shard, we can deploy a new connection string to **checkout** and **shipping** independently, since Neki will route every read and write to the same Postgres database.

### [Connecting the external shard](https://planetscale.com/blog/announcing-external-shards-in-neki#connecting-the-external-shard)

Our source database in this case is `postgres-demo` and our destination is `neki-demo`.

Use the [PlanetScale Postgres import guide](https://planetscale.com/docs/neki/imports/planetscale-postgres) to configure the correct permissions and get started.

1. In `neki-demo`, open **Clusters** > **External shards** and select **PlanetScale database in this organization**.
2. Name the external shard `pg-source` and select the `postgres` database on the `main` branch of `postgres-demo`.
3. We leave **Connection is read-only** unchecked so Neki can send writes to the source.

### [Updating the topology](https://planetscale.com/blog/announcing-external-shards-in-neki#updating-the-topology)

When an external shard is first connected, Neki doesn't copy any rows.

We first update the [data topology](https://planetscale.com/docs/neki/data-topology) in the Neki database so the router knows to send queries for `public.orders` to `pg-source`.

**Note:** In the example below we're migrating to a single shard in Neki, but you could also use this process to shard incoming data as part of the migration.

```json
"shard_groups": [
  { "uid": "main", "key_ranges": [{ "shard_uid": "main" }] },
  { "uid": "ext_postgres", "key_ranges": [{ "shard_uid": "pg-source" }] }
],
"databases": {
  "postgres": {
    "authoritative_shard_group": "main",
    "default_shard_group": "main",
    "schemas": {
      "public": {
        "default_shard_group": "main",
        "tables": {
          "orders": { "shard_group": "ext_postgres" }
        }
      }
    }
  }
}
```

To copy existing orders to one of Neki's internal shards, you run a `MoveTables` workflow. First, add `"dry_run": true` to the options to verify grants. If the checks pass, run the command as shown below but make sure to replace `main` with your managed shard group ID. Our application roles already have the permissions they need on Neki, so we skip copying grants:

```sql
SELECT * FROM __neki.move_tables_create(
  'import_postgres',
  'postgres',
  '{
    "default_shard_group": "main",
    "schemas": {"public": {
      "default_shard_group": "main",
      "tables": {"orders": {"shard_group": "ext_postgres"}}
    }}
  }',
  'postgres',
  '{
    "default_shard_group": "main",
    "schemas": {"public": {
      "default_shard_group": "main",
      "tables": {"orders": {"shard_group": "main"}}
    }}
  }',
  ARRAY['public.orders'],
  ARRAY['public.orders'],
  '{"skip_grants": true}'
);
```

Neki then copies orders `1001-1005` to its managed shard and begins streaming WAL changes.

Standard Postgres logical replication doesn't synchronize `nextval` values. At every switch (forward or reverse), Neki automatically advances the sequences on whichever side is taking writes so new rows never collide with existing keys.

### [Reading a new write](https://planetscale.com/blog/announcing-external-shards-in-neki#reading-a-new-write)

If you update the **checkout** API to target Neki, it will write first to the external shard. Which means **shipping** can read the order without issue and still use its existing connection string.

After placing the order, you can query the original PlanetScale Postgres directly, and you'll see order `1006`.

Next you can check if it ever made it to Neki's copy via the streaming WAL. You should see Neki has order `1006` as well.

You can run `__neki.differ_create('import_postgres', 'pre_cutover')` to take a consistent snapshot on both databases and confirm every row matches before switching traffic.

### [Verify and cut over](https://planetscale.com/blog/announcing-external-shards-in-neki#verify-and-cut-over)

Now we can point **shipping** at `neki-demo` as well. Then every client application is on Neki and yet `postgres-demo` is still serving the data.

So it's time to cut over. With one SQL call, Neki can switch traffic:

```sql
SELECT * FROM __neki.workflow_switch_traffic(
  'import_postgres',
  '{"enable_reverse_replication": true}'
);
```

With reverse replication enabled, changes to Neki shards are streamed back to the external shard. That way, if anything unexpected turns up, `__neki.workflow_reverse_traffic('import_postgres')` flips reads and writes straight back to postgres-demo without losing a single write.

Once you're ready, `__neki.workflow_complete('import_postgres', NULL)` cleans up the replication slots and completes migration.

## [Try it out today](https://planetscale.com/blog/announcing-external-shards-in-neki#try-it-out-today)

We have [import guides](https://planetscale.com/docs/neki/imports/overview) for Amazon RDS, Aurora, Google Cloud SQL, AlloyDB, Supabase, and PlanetScale Postgres.

If you'd like help planning your [migration to Neki](https://planetscale.com/migrate), email us at [migrations@planetscale.com](mailto:migrations@planetscale.com).

---
title: 'Database Mirroring: How Stripe tests database changes with production traffic'
link: https://stripe.dev/blog/database-mirroring-how-stripe-tests-database-changes-with-production-traffic
source: stripe-com
published: 2026-12-15T00:00:00Z
updated: 2026-12-15T00:00:00Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- Sujay Venaik
summary: How Stripe mirrors production database traffic to rigorously test MongoDB changes.
content: extracted
html: 2026-12-15-database-mirroring-how-stripe-tests-database-changes-with.html
remote_preview:
  url: https://stripe.dev/og/blog/database-mirroring-how-stripe-tests-database-changes-with-production-traffic.png
  alt: 'Stripe Developer Blog: Database Mirroring: How Stripe tests database changes with production traffic'
---

Stripe’s document database platform, [DocDB](https://stripe.dev/blog/how-stripes-document-databases-supported-99.999-uptime-with-zero-downtime-data-migrations), runs multi-tenant MongoDB databases across 2000+ shards. To continue Stripe’s history of 99.999% API availability, we need to be extra careful while making changes without disrupting the workloads those shards serve.

MongoDB upgrades were one example. We would test a new version in a staging environment using synthetic traffic, then roll it out in stages, starting with shards where a regression would have the least impact. Staging gave us repeatable tests, and gradual rollouts limited the impact of regressions, but we couldn’t see how an upgrade would behave under a particular shard’s live workload until that shard was running it.

One reason that gap matters is that multiple Stripe products can share a shard and compete for the same resources. A burst of writes from one product can slow down reads from another. Even at the same write rate, a workload that repeatedly updates a handful of documents can put different pressure on the storage engine than one that spreads writes across the database. A change that works well on one shard can behave differently on another with a larger dataset, different indexes, or a different mix of reads and writes.

We built Database Mirroring to close that gap, testing changes against a copy of the live database. We can use it to see whether a smaller instance can handle the same load without slowing requests, whether tuning the storage engine can ease a recurring performance problem, or how a new MongoDB version behaves at peak traffic.

## What does it take to mirror production?

Database Mirroring uses a live copy of our production traffic to test how databases behave. The “mirror” is an independent copy of a MongoDB shard, and we asynchronously send it supported live requests while the applications continue receiving responses exclusively from the “source” shard. Engineers can change the mirror’s database version, parameters, or hardware and observe its behavior under a production-shaped workload.

![Diagram: the database proxy sends each request to the source shard and asynchronously copies supported requests to the mirror shard; only the source responds to the application.](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image3.png)\
The proxy asynchronously copies supported requests to a mirror. Applications receive responses only from the source database.

For scenarios like investigating a recurring production issue or evaluating a mitigation, we needed a fast, high-confidence test.  So we faced two key challenges: rapidly bootstrapping a shard to play traffic onto, and accurately mirroring live requests, especially those that depend on one another.

### Bootstrap the mirror shard

Before we start sending live traffic, we restore a point-in-time snapshot of the source shard so the mirror starts with the same data and indexes.

A mirror needs production-scale data before it can run a useful experiment. Copying that data record by record can take days for a large shard that is replicated to multiple nodes, which is far too slow.

We start by restoring a backup onto a server to bring up the first node in the mirror shard. A node is a running MongoDB instance that holds a copy of the shard’s data. We call this first instance the seed node because we use its files to populate the remaining nodes in the mirror shard.

The seed node isn’t an exact replica because we need to route requests to the mirror and manage it independently.  It inherits the source shard’s data, indexes, database names, and shard metadata, but we give it distinct database names and a new shard identity.

In gory detail: MongoDB has no command to rename an entire database in place, so we stop MongoDB on the seed node and update the names in its internal catalog (\_mdb\_catalog), which records new database and collection names for each collection. We then reinitialize the mirror shard with its new identity.  Note that this offline catalog rewrite is specific to how we provision mirrors. We don’t recommend using it to rename live production databases.

At this point, the mirror has its own identity, but it still has only one node. To bring up the full shard, we need to copy the seed node’s files to the remaining nodes. If we copy directly to every node, all transfers compete for its outbound network bandwidth, which creates a bottleneck.

Instead, we pass file chunks down a chain and each node starts forwarding chunks to the next before its own copy finishes. This increased copy throughput per node by about 4.5× compared with copying directly from the seed to every node.

Once the copies are ready, we configure shard membership, voting rights, and election priorities for the mirror shard.

### Prepare the mirror for live requests

The source shard continues accepting write requests while we build the mirror shard, so the restored snapshot is already behind by the time provisioning finishes. We use MongoDB’s operation log (oplog) to apply changes made since the snapshot. We also synchronize indexes: a missing index can change query performance, while a mismatched unique index can cause write requests to succeed on one shard and fail on another.

Once replication lag is under 2-3 seconds, an operator enables asynchronous request mirroring in the database proxy, then stops oplog synchronization shortly afterward. From that point on, mirrored requests drive the experiment; we no longer apply the source’s oplog.

The mirror provides a representative environment for testing performance and behavior, rather than a continuously identical replica of the source.

Our approach reduced preparation time from days to hours. In one test cell within our production environment, preparing an approximately 20 TB shard for mirroring took about nine hours, including provisioning and catch-up.

![Timeline: snapshot restoration and oplog catch-up establish the mirror’s starting state, then asynchronous mirrored requests take over.](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image4.png)\
Snapshot restoration and oplog catch-up establish the starting state. Asynchronous requests drive the live test.

## Mirror live requests through the database proxy

With the mirror ready, we could start sending it live traffic from the same place that already routes requests to the source shard: the database proxy. The proxy checks whether mirroring is enabled for the destination shard, so applications don’t need to know the mirror exists or change how they send requests.

When an application sends an insert command to a shard with mirroring enabled, the proxy sends the original request to the source shard as usual. It changes the database name on a copy and sends that copy to the mirror in the background. The proxy records the mirror’s latency and errors asynchronously so as not to disrupt the application.

A standalone insert is one thing.  But what if there are cross-query dependencies?  For example, fetching the next batch of query results depends on a cursor created by the original query.  Committing a transaction depends on the operations that came before it. In the next two sections, we’ll show how the proxy keeps those requests connected on the mirror.

### Map cursors between source and mirror

A request for the next batch of results can’t simply be copied to the mirror, since it refers to a cursor created by the source shard.

First, MongoDB’s find command retrieves documents that match a query. If more results remain after the first batch, MongoDB returns a cursor ID with that batch. The application passes that ID to getMore to fetch the next batch.

The source and mirror shards execute the query independently and create their own cursors. Their cursor IDs are not interchangeable: sending the source’s ID to the mirror would not continue the mirror’s query.

The proxy maps each source cursor to its corresponding mirror cursor. When the application sends getMore, the original request continues to the source shard, while the shadow path substitutes the mirror’s cursor ID.

The application can then request another batch before the mirror finishes its initial find. To handle this race, the shadow path waits for the mirror cursor to become available. If the mapping is missing or the wait times out, the database proxy skips that shadow operation and records the reason. This allows the source request to proceed independently and only its response is returned to the application.

![Diagram: the proxy maps the source’s cursor ID to the mirror’s cursor ID so getMore requests continue the right query on each shard.](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image1.png)\
Mirroring translates protocol state as well as database names.

### Mirror transactions with independent context

A transaction can span several operations followed by a commit or abort. If the proxy forwarded each operation independently, the mirror could receive the commit before an earlier write finished.

Instead, the proxy gives each mirrored transaction its own database session and a dedicated worker. The worker sends operations to the mirror in order, one at a time, before it sends the commit or abort. When the worker exits, it closes the mirror’s session and releases its state. If no commit or abort arrives in time, the worker times out and performs the same cleanup.

![Diagram: each mirrored transaction gets its own session and dedicated worker that sends operations in order, then the commit or abort.](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image2.png)\
Each mirrored transaction runs in its own session on a dedicated worker, so operations reach the mirror in order before the commit or abort.

## A discarded response can still leave a side effect

Mirrored write requests modify the mirror’s data. They also generate oplog entries, which can be consumed by change-data-capture systems. Discarding the database response does nothing to prevent those systems from treating the write as a second business event.

At Stripe, teams subscribe to changes for a collection without needing to know which shards store it. Our shared change-data-capture system finds those shards and reads their oplogs. Because a mirror contains the same collections as its source, the system can see both the original write and its mirrored copy. We tag mirrored writes so the shared system filters out those copies and subscribers never see them.

## Case study

### Can a smaller instance handle the same workload?

Recently, we wanted to know whether we could reduce capacity on a shard (therefore reducing costs) without degrading the workload.

A shard can look overprovisioned on average and still need its capacity during a burst, or a smaller instance may need to read from storage more often since it has less memory for cached data.  Mirroring can find either of these issues.

We kept the source shard on its existing instance size and ran the mirror on the smaller size. During peak traffic and bursts, we checked that both shards handled a comparable volume and mix of requests. Then we compared latency and errors, using CPU, cache, and storage metrics to understand where the smaller instance was under pressure.

These experiments helped us downsize multiple shards and reduce costs without sacrificing performance. And we could see how the smaller instance handled the live workload before changing the shard that served applications.

### Can earlier cache eviction reduce write latency during a burst?

During a write burst, modified data can build up in memory faster than background workers can clear it. If enough accumulates, threads handling application requests have to help with eviction, which can slow those requests down. We wanted to know whether starting background eviction earlier would reduce slow writes without putting more pressure on storage than we could accept.

We left the source shard’s settings unchanged and lowered eviction\_dirty\_target on the mirror so background workers would start eviction sooner. We kept eviction\_dirty\_trigger, the threshold at which application threads have to help—unchanged. During write bursts and sustained peak traffic, the tuned mirror showed more headroom without increasing request latency or impacting MongoDB’s performance.

## What’s next

Today, we mirror whole shards. That lets us test how a change affects the workloads that share a shard, preserving their competition for cache, CPU, and storage. We also want to answer a different set of questions at the collection level: how a change affects one collection or a group of related collections, and how those workloads would perform if we moved some of the collections to a separate shard.

Our next step is selective mirroring. We plan to let engineers choose which collections to mirror, even when those collections span multiple shards. That would let us test a database setting against the workloads it’s meant to help, without bringing unrelated traffic into the experiment.

Further out, we’d like to use selective mirroring to test which workloads can share a shard. We could put the same collections into different groupings on mirror shards and send each grouping copies of the live requests for those collections. This would allow applications to continue using the source shards. By comparing latency and resource usage across the mirror layouts, we could then identify where consolidating onto fewer shards would lower costs and where keeping workloads apart would protect performance—all before moving any production data.

If building systems like this interests you, [we’re hiring](https://grnh.se/b5wzjpge1us?query=infrastructure).

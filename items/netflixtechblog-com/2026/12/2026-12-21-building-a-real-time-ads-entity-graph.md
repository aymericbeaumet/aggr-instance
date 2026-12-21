---
title: Building a Real-Time Ads Entity Graph
link: https://netflixtechblog.com/building-a-real-time-ads-entity-graph-68e747e53371?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-12-21T18:20:37Z
updated: 2026-12-21T18:20:38.625Z
first_seen: 2026-12-21T22:56:50.768617745Z
authors:
- Netflix Technology Blog
content: feed
html: 2026-12-21-building-a-real-time-ads-entity-graph.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*nYYOGO6f_et4tF7_Q3IQ4g.png
---

By: [*Gerard Taylor*](https://www.linkedin.com/in/thegerardtaylor/)*,* [*George Pesmazoglou*](https://www.linkedin.com/in/gpesma/)*,* [*Alejandro Quesada*](https://www.linkedin.com/in/quesadaalejandro/) *and* [*Nathaniel Navarro*](https://www.linkedin.com/in/nathaniel-navarro/)

Everything in Netflix Ads today hangs off a chain of ~100M relationships between 245 entity types and ~65M entity instances. An advertiser buys through one or more ad accounts, each account holds campaigns (the contracts that say what the advertiser has bought), and each campaign breaks down into line items, the units that are targeted, priced and delivered. Any one of these entities is easy to describe on their own. Often the most important questions span across them:

- *Which line items under this advertiser are pacing behind plan this quarter?*
- *Which advertisers have line items at risk of under-delivering this quarter?*
- *If a campaign changes, what else changes with it?*

These entities all live and are owned and operated by various teams contributing to Netflix’s [Federated GraphQL (GQL) Gateway](https://netflixtechblog.com/how-netflix-scales-its-api-with-graphql-federation-part-1-ae3557c187e2). This presents several advantages, but a few drawbacks as well. For example, if we want to be able to answer the aforementioned questions, we are bound by service boundary constraints and the unidirectional nature of GQL, which may make “*which advertisers have line items at risk of under-delivering this quarter*” difficult given its inversion of the entity hierarchy posed below.

![](https://cdn-images-1.medium.com/max/1024/1*nYYOGO6f_et4tF7_Q3IQ4g.png)\
**Figure 1**. *Today the entity tree in GQL only points downward (left). Questions like “which advertisers have line items at risk?” need edges that can be walked in both directions (right).*

For a client, or agent, to identify where to start can be challenging, compute intensive due to the N+1 associated with the query engine, and sometimes not possible without playing a metaphorical game of [Boggle](https://www.netflix.com/games/81984005) or Twister (as depicted going from line item to advertiser). What we needed is a way to *traverse* our entities in any direction, filter, aggregate, and search across a precomputed graph representation of the Ads subgraph slice of our Federated GQL Gateway.

![](https://cdn-images-1.medium.com/max/1024/1*YNZJzJUU6Abbu-eO8YRuSw.png)\
**Figure 2.** *Walking the red edges answers the inverted question in one traversal.*

You may be asking yourself why we are prevented from extending advertisers with a line item reference or vice versa given the federated schema? While technically possible, in many cases, when entities are hops apart, the human coordination overhead, implied hidden layer contracts, and the new found couplings in storage and service can make this prohibitively expensive; and in an environment where the business evolves quickly, as our ads space does, the aforementioned way of expressing an intentional and usable ontology does not scale well and works against one of Netflix’s core tenets of being highly aligned and loosely coupled.

Enter Ads Entity Graph. It is an entity-centric platform that facilitates read and write over an [Amazon Neptune](https://aws.amazon.com/neptune/) cluster with other bells and whistles (which we will explore in future blog posts — look forward!). Today the graph holds 245 entity types, ~65M vertices and ~100M edges (or ~165M graph elements), absorbing up to ~8k element upserts a second across all entities and staying seconds behind their sources; we anticipate it will grow 10x. Ads Entity Graph is a queryable mirror of the source-of-truth datastore rather than a replacement for them; it is optimized for traversal and secure access, similar to our [solution in the search space](https://netflixtechblog.com/how-netflix-content-engineering-makes-a-federated-graph-searchable-5c0c1c7d7eaf). This post is one of 2, and covers how we built the real-time graph. In our next post, we will cover the query layer on top of it that lets people and agents ask questions in natural language.

### **Building The Graph**

As mentioned we store our Ads Entity Graph in Amazon Neptune as a labeled property graph (LPG) and query it with [Gremlin](https://tinkerpop.apache.org/gremlin.html). Neptune has a single-writer architecture so it must scale vertically; its readers can scale horizontally to 15 read replicas. This fits our current workload and future forecast. Writes are a steady stream of CDC upserts with occasional backfill bursts, while reads come from many services and agents at once.

![](https://cdn-images-1.medium.com/max/1024/1*J-qudCfLsQMfP_iu9AMtrQ.png)\
**Figure 3**: *One enrichment feeds two sinks, so Iceberg and Neptune receive identical records. Each entity gets its own* [*Data Mesh pipeline*](https://netflixtechblog.com/data-mesh-a-data-movement-and-processing-platform-netflix-1288bcab2873) *(Netflix’s platform for data movement and processing pipelines). A CDC source, GraphQL enrichment processor, and the two sinks.*

#### **Real-time is a design constraint**

Ads decisions are made on short timelines and the grounding to derive an answer should reflect the current status as closely as possible. We leaned into an event-driven write pipeline rather than temporal batches. Changes propagate from source systems to being visible in the graph continuously, typically landing within ~3s end to end rather than hours. What this event-driven notion of “real-time” does and does not guarantee:

- **The graph is eventually consistent.** Changes in the sources of truth take time to appear in the graph. When updates arrive faster than the pipeline can process them, a backlog builds, and the graph falls further behind (typically during a backfill). Given sufficient capacity and time the pipeline can catch up. In the example below, in this particular entity, we have observed that new changes arrive within a 3s P50 and 10s P99.

![](https://cdn-images-1.medium.com/max/1024/1*Ah__rp7gdEiqR3mK60Qiew.png)\
**Figure 4**. *Pipeline capacity is approximately concurrency divided by how long each slot stays busy, so a slow sink can limit throughput as much as a slow API (i.e. C ≈ N / (L̄ + S̄eff)). C is the estimated pipeline processing capacity in events/s. N is processor concurrency; L̄ is average API processing time; S̄eff is additional average time a processor slot remains occupied waiting for batch flush and sink completion. Time is in seconds.*

![](https://cdn-images-1.medium.com/max/788/1*EBFjefZYOkBYdBzzZ-1TBg.png)\
**Figure 5.***Measured against the model in Figure 4 for one unlabeled entity over 24 hours: load peaks at 22.8 events/s, close to the 24.5 max capacity and above the 19.6 safe level (i.e. Csafe = C \* 80%). Once the max capacity is exceeded a backlog will build. One event expands to N graph elements (vertices and edges).*

![](https://cdn-images-1.medium.com/max/788/1*WY9yWUknKqEefSuNtClXUA.png)\
**Figure 6**. *To get L̄ we have to look at the average latency of the GQL enrichment calls. The visual depicts said enrichment calls latency (P50, P90, P99) for the unlabeled entity in Figure 5.*

- **The graph is not the source-of-truth.** No entity in the graph is owned by the graph. This is a deliberate boundary: it lets us optimize the graph for traversal without taking on the responsibility of being the authoritative source. By extension, the graph is reconstructible from events. One challenge inherent to this mirror is that we must apply the same authorization rigor as the source of truth systems. To do so, the graph must contain a superset of the authoritative relations necessary to inform an authorization decision.

### **Entities and the model**

[Netflix runs much of its business on GraphQL](https://netflixtechblog.com/how-netflix-scales-its-api-with-graphql-federation-part-1-ae3557c187e2). Each team exposes its data through its own [GQL (DGS) service](https://netflix.github.io/dgs/), and a federation layer composes them into a single API, which is where an entity’s full, current state can be assembled across services. Netflix’s [Unified Data Architecture (UDA)](https://netflixtechblog.com/uda-unified-data-architecture-6a6aee261d8d) lifts each of those service schemas into its own formal domain model, expressed in [RDF](https://www.w3.org/TR/rdf11-concepts/), that captures what each type is, how it is identified, and how it relates to other types. Once a type is modeled, it can be projected into whatever representation a system needs: the GQL query that fetches it, the Avro schema of the Iceberg table that stores its history, and the graph elements that represent it in the graph.

Federation already has a notion of an entity: a type with a key that lets any service resolve it. In the UDA model, each of these becomes a keyed concept, and that is what we mean by an entity in this post: a business object with its own identity, such as an advertiser, an ad account or a line item. Everything else in a schema hangs off entities. Some values have no key and only make sense inside their parent, like an address. We call these value types. Others are references to other entities, like the ad account a line item belongs to.

The entity is also the unit of ingestion. A pipeline ingests a small tree rooted at one entity: its own fields, its complex values in full, and only the keys of the entities it references. The full graph is many of these trees, joined wherever one entity’s reference matches another entity’s key. Every entity type in the Ads domain gets its own small, declarative pipeline on [Data Mesh](https://netflixtechblog.com/data-mesh-a-data-movement-and-processing-platform-netflix-1288bcab2873), instead of one monolithic ingestion job. A bad change to one entity’s projection cannot corrupt another’s. We can add, change or retire an entity type without touching the rest.

The same model drives every pipeline end to end. Once the entity is recognized as a subgraph of the model, we use it to programmatically create the enrichment query, the Iceberg table schema, the vertex and edge labels, the vertex and edge IDs, the fields the pipeline owns, and the names the read side queries by. Any concept in the model can be onboarded to the graph programmatically without affecting other pipelines, as we generate a completely new and independent pipeline.

What makes a type an entity is the fact that it has an identifier. GraphQL federation uses the @key annotation as a lookup key, but it is not enough to serve as the identifier as one type can have multiple keys. We created another annotation @primaryKey for this. The pipeline’s CDC source key, the GraphQLs enrichment query argument and the id of the nodes and edges in Neptune are all based on that primary key.

Here is an example subgraph with names shortened and fields trimmed. Two services own these types. The account service owns AdAccount, which is already in the graph and already lists its Campaigns. The campaign service owns Campaign, which is the type being onboarded. Flight has no @key and implicitly no identity of its own and only exists in relation to the Campaign that carries it, thus making it a value type.

```
# Already in the graph: owned by the account service (other fields omitted)
type AdAccount @key(fields: "id") @primaryKey(fields: "id") {
  id: ID!
  name: String
  campaigns: [Campaign]
}

# Being onboarded: owned by the campaign service (other fields omitted)
type Campaign @key(fields: "id") @primaryKey(fields: "id") {
  id: ID!
  name: String
  flight: Flight
}

# Value Type
type Flight {
  startDateUTC: DateTime
  endDateUTC: DateTime
}
```

**The domain model**

UDA lifts the schema into a domain model. The model below that represents a superset shape of our graph, is written in [Upper](https://netflixtechblog.com/uda-unified-data-architecture-6a6aee261d8d), a domain modelling language. UDA’s small upper vocabulary is for classes, keys, attributes and relationships whereas the graphql:name ties each concept back to the GQL schema it originated from.

```
adscampaigns:Campaign
      a              upper:DirectClass ;
      graphql:name   "Campaign" ;
      upper:primaryKey  ( adscampaigns:Campaign-id ) ;
      upper:lookupKey ( adscampaigns:Campaign-id ) ;
      upper:property adscampaigns:Campaign-id , adscampaigns:Campaign-name ,
                     adscampaigns:Campaign-flight .

  # id and name are defined the same way (flight points at Flight, below)

  adscampaigns:Flight                         # no key: value type
      a              upper:DirectClass ;
      graphql:name   "Flight" ;
      upper:property adscampaigns:Flight-startDateUTC, adscampaigns:Flight-endDateUTC .

  # In the account model: AdAccount links to an entity owned by another model
  adsaccounts:AdAccount-campaigns
      a              upper:Relationship ;
      graphql:name   "campaigns" ;
      upper:class    adscampaigns:Campaign ;
      upper:minCount 0 .
```

#### Source

To onboard an entity type, all we need is a change data capture (CDC) source that emits an entity’s key whenever it changes, and that is keyspace-complete: replaying it from the start emits every key at least once. That lets a new pipeline backfill by replay, and since upserts are idempotent, replays are safe to repeat.

#### Enrichment

A GraphQL enrichment processor (Flink) hydrates each key with the source of truth data by running the entity’s enrichment query against the federated API. The query is a projection of the domain model. It expands value types inline and stops at any type that has its own key, selecting only that key. The generated GQL fragment for AdAccount below shows that the properties are enriched, but the associated Campaigns are **not** enriched.

```
fragment AdAccountInstance on AdAccount {
   __typename
   id
   name
   # Generates Stubbed References to related Campaigns
   campaigns { __typename id }
}
```

Campaigns are enriched with their own pipeline and associated enrichment fragment. The Campaign type has no understanding of the AdAccount that references it and is therefore completely decoupled.

```
fragment CampaignInstance on Campaign {
   __typename
   id
   name
   # value type that is fully enriched on each campaign
   flight { startDateUTC endDateUTC }
}
```

**The enriched record.** When the CDC source emits the key c-1, the enrichment processor runs the query and produces this record. It travels as Avro and is shown here as JSON:

```
{
    "__typename": "Campaign",
    "id": "c-1",
    "name": "foo",
    "flight": { 
      "startDateUTC": "2026-09-01T00:00:00Z", 
      "endDateUTC": "2026-10-01T00:00:00Z" 
    }
}
```

**Sinks**

Data Mesh then passes the enriched output, as Avro records, to two sinks.

1. The [Iceberg](https://iceberg.apache.org/) sink writes it to the data warehouse for history, batch analysis and audits.
2. The Neptune sink is new: it converts each record from Avro into LPG graph elements, consulting the UDA model for the shape. Each record becomes one idempotent Gremlin request built from [mergeV and mergeE](https://tinkerpop.apache.org/docs/current/reference/), so replays need no coordination. In benchmarks the writer, on an r8g.24xlarge instance type, reached about 130k graph elements/s when running with a batch size of 50. If we were to regenerate the entire graph from scratch, given a steady ingestion rate of 130k elements/s and assume the ~165M ads elements and 0 upsert contention, it would take around ~21 minutes to re-populate the graph assuming 0 sink overhead.

Both sinks receive the same records, so comparing the Iceberg tables with Neptune is a deterministic health check where we can validate compositional symmetry, while allowing leeway for inflight deltas. We are able to tune the frequency as necessary for a given entity, but default to checking every 30 minutes. Given the maturity of Data Mesh’s Iceberg sink, triage of gaps should start with the Neptune sink.

**From Avro to a property graph**

The Avro-to-LPG, or the Neptune sink, conversion is where most of the engineering went. For every record, the graph sink has to:

- **Give every vertex and edge a deterministic, unique ID**. A keyed entity’s ID is built from its domain, type and key values and composed in the form of: urn:nflx:uda:\<domain>:\<entity type>:\<encoded key values> (e.g. urn:nflx:uda:bfg\_adscampaigns:Campaign:c-1). A value type’s ID is built from its parent and its position, or from a hash of its content when it sits in a list. An edge is named by its two endpoints and its label. Because IDs are deterministic, writes are idempotent: replaying an event changes nothing.
- **Map each record onto the model**. Every field is matched to the concept it represents, which determines vertex labels, property names and native types. Fields typed as a union or interface are resolved to their concrete type at runtime.
- **Respect ownership and limits**. Each sink rewrites only the fields and relationships the model says it owns, so a delete removes only what that pipeline wrote. A reference to another entity becomes an edge to a stub vertex that holds only the entity’s key. Writing a stub never overwrites an existing vertex, so it doesn’t matter whether the stub or the owner’s full vertex lands first. Since GraphQL types can be extended by other DGSes, those extensions get onboarded by separate pipelines. Updates need to disambiguate between a base type and its extension, and only upsert the relevant fields.
- **Remove noise**. Entity graph users may want to thin out the graph and remove noise, parts of the entity that are not of interest can be trimmed out or entire records may be not useful and can be dropped. UDA mints a unique uri for every concept or field in its model. Users can use that uri to specific field, and ask for it to be dropped, or the entire entity to be dropped if that field hold some value.

### **An End to End Example**

To see how the pieces fit, here is a small example: one ad account, a-42, with two campaigns, c-1 and c-2. We onboard the account pipeline first and the campaign pipeline later, and watch what each one does to the graph. In production, the pipelines run side by side and handle 1000s of events/s. In this example the order is important as the account refers to the campaigns that have not been ingested yet.

![](https://cdn-images-1.medium.com/max/1024/1*sk2VPauiKThuCeuE7ReMug.png)\
**Figure 7**. *At t0 (or time 0),* the account pipeline is created and in the backfill, account a-42 *is upserted, which also writes a stub for each campaign referenced if it does not already exist. The stub holds the campaign’s key, so the account pipeline never touches campaign data.*

![](https://cdn-images-1.medium.com/max/1024/1*TCutBMrKoJCaNQH4FKRrqg.png)\
**Figure 8**. *At t1,* *before the campaign pipeline is created and runs, campaigns c-1 and c-2 only exist as keys, and the account vertex for a-42 is already complete.*

![](https://cdn-images-1.medium.com/max/1024/1*oAM8QcVEkxq1v12sG-QY4g.png)\
**Figure 9**. *At t2 and t3, the campaign pipeline is created and fills in the stubs for campaigns c-1 and c-2 without touching the account; the two pipelines never need to coordinate.*

![](https://cdn-images-1.medium.com/max/1024/1*nudKTRVPUeLn9dUvOE3h0g.png)\
**Figure 10**. *At t4 and t5, campaigns c-1 and c-2 have enriched. With both pipelines running, this slice of the graph is complete. Flight has no key so it lives as a vertex under its campaign.*

Onboarding an entity is the same mechanical process every time. Teams can contribute a new pipeline from an existing CDC source and the entity’s model, and the enrichment query, schema, IDs and edges are all derived from the model. Stubs are filled in when the owner arrives, and nothing already running is touched. The physical composition of the Ads Entity Graph is the result of the contributions of those pipelines, but its value and potential for the business multiplies with the connections created.

### **What this bought us**

We now have a physically connected representation of the source-of-truth datastores across the Ads domain: 245 entity types from across numerous services, joined by their real relationships into one graph that typically stays within ~3s of source. Because every vertex and edge is derived from the same UDA model, the graph has a single, consistent shape, and because it is a mirror rather than a system of record, we can optimize it purely for traversal and authorization. Returning to our initial exemplar question: “*which line items under this advertiser are at risk of under-delivering this quarter”* — through GraphQL this requires at least 4 service calls (advertiser -> account -> campaign -> line item). Through Ads Entity Graph the answer becomes 1 call. The inverted question, “*which advertisers have line items at risk of under-delivering this quarter*” cannot be expressed in GQL today, because the schema only points downward. Without having to ask owning teams to absorb additional complexity, the graph makes it a single traversal.

Through Ads Entity Graph a question’s cost no longer grows with the number of services, or teams, it crosses, so we can scale reads in one place. The trade-off is the graph becomes a shared dependency, and Neptune’s single writer is something we will keep an eye on.

In our next post, we will show how we built an expressive query layer on top of it, so people and agents can ask natural language questions without learning Gremlin or the schema itself.

### **Credits**

Thanks to [Alex Hutter](https://www.linkedin.com/in/ahutter/), [Bartosz Balukiewicz](https://www.linkedin.com/in/bartosz-balukiewicz/), [Haoyuan He](https://www.linkedin.com/in/haoyuan-h-98b587134), [Claire Wang](https://www.linkedin.com/in/clairezwang0612/), [Maksimilian Pekarets](https://www.linkedin.com/in/maksimilian-pekarets/), [Suliaman Abass](https://www.linkedin.com/in/suabass/), [Dmytro Kyrii](https://www.linkedin.com/in/dkyrii/), [Razvan-Gabriel Gatea](https://www.linkedin.com/in/razvan-gabriel-gatea/), [Aditya Kelkar](https://www.linkedin.com/in/kelkaraditya/), [Stephen Huenneke](https://www.linkedin.com/in/stephenhuenneke/), [Ruoyun Zheng](https://www.linkedin.com/in/ruoyunzheng/), [Sebastian Buurman](https://www.linkedin.com/in/sebastian-buurman-95181665/), [Jeff Balis](https://www.linkedin.com/in/jeffbalis/), [Kartik Sathyanarayanan](https://www.linkedin.com/in/kartik894/), [Alexandre Bertails](https://www.linkedin.com/in/bertails/), [Ramprasad Srinivasan](https://www.linkedin.com/in/ramprasad-srinivasan-6271ab24/), [Charles Zhao](https://www.linkedin.com/in/czhao/)

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=68e747e53371)

* * *

[Building a Real-Time Ads Entity Graph](https://netflixtechblog.com/building-a-real-time-ads-entity-graph-68e747e53371) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

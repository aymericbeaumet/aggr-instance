---
title: How Netflix Sees Inside GenAI Requests
link: https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-12-15T18:05:43Z
updated: 2026-12-15T18:05:44.733Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- Netflix Technology Blog
labels:
- artificial-intelligence
- data-analysis
- distributed-systems
- genai
- observability
content: feed
html: 2026-12-15-how-netflix-sees-inside-genai-requests.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*hHcY9pOYDNEkuLuu11gwRw.png
---

By [Dharamendra Kumar](https://www.linkedin.com/in/dhara13/), [Luis Pollo](https://www.linkedin.com/in/luis-pollo/) and [David Leen](https://www.linkedin.com/in/dleen/).

### Introduction

At Netflix, understanding a GenAI interaction requires more than its latency or status code. Engineers need to inspect what an application sent to a model or tool and what came back. Our centralized gateways provide a common place to observe those exchanges, but turning them into analytical records introduces work that competes with serving requests.

![](https://cdn-images-1.medium.com/max/1024/1*hHcY9pOYDNEkuLuu11gwRw.png)\
*Figure 1. Centralized GenAI gateways connect Netflix applications and AI agents to models and tools, while interaction data flows to capture and offline analysis.*

The capture pipeline has to handle large multimodal bodies, long-lived streaming responses, and different provider formats. Its governing constraint is serving availability: if capture is slow, unavailable, or over its resource budget, the model request still needs to complete.

This post explains how we capture data from GenAI requests so that it can be analyzed out of band to look for opportunities to improve efficiency and quality. We’ll look into why the service mesh proxy became a consistent observation point, what we learned from our first on-host design, and why we moved payload-sized work to a dedicated data logging cluster.

### The capture problem

#### Operational signals are not enough

Netflix has broadly [adopted service mesh](https://netflixtechblog.com/zero-configuration-service-mesh-with-on-demand-cluster-discovery-ac6483b52a51) in recent years. The mesh is built on **proxyd**, Netflix’s deployment of the open-source [Envoy](https://www.envoyproxy.io/) proxy. That proxy layer gives us request counts, status codes, latency histograms, error rates, and routing information. Those signals describe how traffic moves through the system, but they can’t tell us what each interaction contains, and we need that visibility to understand where there’s room for improvement.

This is because in GenAI traffic, the prompt, conversation history, tool definitions, and media make up the workload presented to the model, while the response body contains the model’s output and tool calls. Understanding how an interaction was assembled and what it produced requires access to request and response bodies for offline analysis.

The capture mechanism has to work across gateway APIs and provider formats, without requiring every application team to adopt the same logging library or schema.

#### The limits of a consistent observation point

Netflix provides centralized gateways for GenAI platform primitives, including models and tools. The Model Gateway and MCP Gateway both sit behind the same service mesh layer with **proxyd**.

Moving capture to the proxy gave us one observation point across APIs and providers. At this layer, a chat completion, a native provider call, and a streaming tool response all consist of headers, body bytes, and events on the wire. The gateway application does not need to parse a body a second time or serialize its own copy for logging.

That choice came with a constraint. Most network proxies deliberately avoid reading request bodies. Buffering them costs memory and time in proportion to their size, and ordinary service traffic rarely gives the proxy a reason to pay that cost.

#### Payload sizes shape the architecture

GenAI traffic does not have one representative payload size. It has several distinct classes:

- A text-only chat request may be a few kilobytes.
- A long conversation or a request with large tool schemas may reach hundreds of kilobytes or a few megabytes.
- An image may add roughly 20 MB when encoded inside JSON.
- Video can push a request beyond 200 MB.

DataMesh, Netflix’s managed streaming data movement platform and the destination for this telemetry, accepts payloads up to 10 MB. That boundary is larger than most text requests but much smaller than valid multimodal traffic.

![](https://cdn-images-1.medium.com/max/1024/1*lIRhkrvcxUFKSVNeHOXW3A.png)\
*Figure 2. The valid tail, rather than the median request, sets the architecture.*

Payload size also argues against format-aware processing on the request path. Providers place multimodal content in different parts of their request formats, which makes removing media generically unreliable. Token counting adds another variable-cost operation.

We chose to keep capture format-agnostic and move interpretation downstream. The capture processor on the host handles bytes and transport metadata. Data workflows can apply provider-aware parsing later, outside request latency.

#### Streaming responses are not analytical records

Model responses commonly arrive as server-sent events. The network sees a sequence of fragments, but a data analyst wants one interaction containing the prompt, completion, and tool calls. Passing fragments through unchanged forces every downstream consumer to rebuild the same interaction and creates opportunities for inconsistent results.

This distinction became one of the main differences between our first design and the improved one. The first preserved transport events. The second assembles one analytical record before it reaches the data platform. The following sections get into each of these approaches in detail.

### The solution: capture outside the gateway application

Both of our designs use Envoy’s [external processing filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ext_proc_filter), which can send request and response headers and bodies to an external gRPC processor as bytes pass through the proxy. We deploy that processor separately from the gateway application.

Capture is configured to fail open. If the external processor is unavailable or misses its timeout, Envoy continues forwarding the model request. The processor can also choose, per request, whether to receive bodies or metadata only. Logging is an observational capability, a problem in that path must not become a serving failure.

![](https://cdn-images-1.medium.com/max/1024/1*ZUKRcwwGXXKbkO9eCLXw6A.png)\
*Figure 3. The proxy separates the serving path from the observation path.*

#### First attempt: on-host capture

Our first solution ran the external processor beside each gateway server node. Envoy sent request and response events to the processor over loopback. For allowed routes and bodies below the configured threshold, the processor captured content; for larger or excluded traffic, it retained metadata.

The processor buffered records in an embedded durable queue backed by disk and wrote them to a local file. An OpenTelemetry collector on the same host tailed that file and exported the records to DataMesh. DataMesh landed them in Apache Iceberg tables, where scheduled workflows could normalize provider-specific events and join them with project and ownership data.

For streaming responses, this path wrote the sequence of server-sent events so consumers could reconstruct the interaction downstream. A failure in the capture processor did not fail the model request.

![](https://cdn-images-1.medium.com/max/1024/1*WtwxQmjZ60usRUPTXpKmUw.png)\
*Figure 4. The first design kept capture outside the gateway application but performed the work on the same host.*

The on-host design established a uniform capture path. Operating it exposed four limits:

- Capture, batching, and file I/O consumed resources on the gateway host and competed with serving traffic.
- A crash-safe local queue protected against a processor restart, but not against losing unread data when the host disappeared or the collector fell behind.
- Each server-sent event became a separate row, leaving every consumer to reconstruct interactions.
- Bodies over the DataMesh limit could not be retained through the same path.

The improved design embraces those constraints. It keeps only the short synchronous dependency on the gateway host and moves payload-sized work, interaction assembly, and durability elsewhere.

#### Improved solution: off-host data logging

The gateway side stays deliberately thin. A small local processor continues to speak to Envoy over loopback, allowing the timeout to remain short. It frames one request and response exchange, including the full streaming lifecycle, and forwards the interaction through the service mesh. Proxyd handles service discovery, load balancing, connection rotation, and mTLS for the network hop.

The dedicated data logging cluster performs work that grows with payload size: accumulating streaming deltas, enforcing a process-wide memory budget, producing one normalized event, and batching events for DataMesh.

![](https://cdn-images-1.medium.com/max/1024/1*flze1bePCja9ck6rXNE47Q.png)\
*Figure 5. The improved design keeps a short, fail-open hop on the gateway host and moves payload-sized work to a dedicated cluster.*

The following design choices shape how the cluster handles each interaction.

**Reassembling interactions.** The cluster combines server-sent event deltas into one logical record. Provider-aware parsers normalize recognized formats into [OpenTelemetry’s GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai). Using those conventions also allows downstream analysis to work across providers. When a format is new or a delta cannot be parsed, the raw content is preserved so that parser coverage can improve without creating a gap in the data.

**Staying inside a memory budget.** Admission is governed by a process-wide byte budget rather than a per-stream cap. Many moderately sized concurrent streams can exhaust a node even when no single request looks dangerous. Treating memory as a shared budget accounts for that aggregate pressure.

**Durability and large content.** The logger groups records into short-lived in-memory segments and flushes them to object storage as a write-ahead log. That same storage path handles request and response bodies that are too large to keep inline. When either body crosses the threshold, the logger stores its raw bytes separately and represents that side of the interaction with a URI content part. OpenTelemetry’s conventions define that part type for externally stored message content; the URI value itself is an opaque locator understood by our read path. Usage data, trace context, and other metadata also remain in the event. Consumers therefore see the same OpenTelemetry event model regardless of where the message content is stored.

**Making content a separate security boundary.** Prompt and response bodies can contain source code, tool arguments, and internal documents, so we do not treat them like ordinary telemetry. Capture can omit bodies by route or size, and the logger filters authentication, API-key, cookie, and identity headers before storage. Stored content is encrypted, scoped to the logging application, and expires after 90 days. These are layer-specific controls, not a universal sanitizer. Non-sensitive aspects are sent to our global observability stores for correlation with client-side GenAI traces and logs.

**From event to table.** The batcher measures serialized bytes and cuts batches below DataMesh’s hard limit. DataMesh streams the events into Iceberg, and scheduled data workflows perform provider-specific parsing, enrichment, and joins. The serving application remains outside that work.

### What we learned building it

**Design for the largest request you intend to keep.** Our first pipeline could retain metadata for requests over DataMesh’s 10 MB limit, but not their bodies. Supporting those bodies later meant changing the buffering logic, storage path, and event schema together. Deciding up front where large content will go keeps those choices aligned.

**Trace every handoff where data can be lost.** The local disk queue survived a processor restart, but records were still vulnerable if the host disappeared before the OpenTelemetry collector exported them. In the improved design, the logging cluster writes records to durable storage instead of relying on the gateway host.

**Budget memory across all concurrent requests.** A per-request limit prevents one body from consuming too much memory. Many moderately sized streams can consume just as much in aggregate, so the improved design admits work against a single process-wide byte budget.

**Keep records consistent when content moves elsewhere.** Small content stays inline, while large request or response bodies are represented by a URI content part in the same OpenTelemetry GenAI event. Consumers can process the event consistently and resolve the URI only when they need the stored body.

### Conclusion

Proxyd gave us a shared observation point, without requiring every GenAI gateway API to implement its own capture path. Our first approach used an on-host design, which proved the model but revealed constraints on host resources, transport fragments, and payload limits. Our second approach is an off-host design that moves those concerns into a dedicated cluster, which assembles captured streams and manages their resource use. Object storage is used to hold content that cannot fit inline. This gives downstream analysis a consistent record model across supported provider formats, whether content stays inline or is stored separately.

This experience taught us to treat GenAI request capture as a data pipeline of its own, not just another application log.

Thanks to [Surabhi Diwan](https://www.linkedin.com/in/surabhi-ahuja-3199074/), [Kyle Ahn](https://www.linkedin.com/in/kyle-ahn/), [Rob Mann](https://www.linkedin.com/in/robinson-mann-74b3aa237/), [Ben Plotnick](https://www.linkedin.com/in/benplotnick/) and [Chris Larsen](https://www.linkedin.com/in/chris-larsen42/) for their contributions to this work.

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=09a835d6335a)

* * *

[How Netflix Sees Inside GenAI Requests](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

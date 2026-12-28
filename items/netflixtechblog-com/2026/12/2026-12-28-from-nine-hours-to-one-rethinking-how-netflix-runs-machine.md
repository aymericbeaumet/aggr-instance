---
title: 'From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog'
link: https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-12-28T16:47:45Z
updated: 2026-12-28T16:47:46.469Z
first_seen: 2026-12-28T19:57:41.874853745Z
authors:
- Netflix Technology Blog
labels:
- artificial-intelligence
- metaflow
- netflix-conductor
content: feed
html: 2026-12-28-from-nine-hours-to-one-rethinking-how-netflix-runs-machine.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*_v3FAo4-9mzPW4jx2v6BKA.gif
---

*How we rebuilt the platform that runs machine learning over every title Netflix receives — creating assets like artwork, clips and synopses, and extracting insights like tags and maturity ratings — and found that most of our pipeline was waiting.*

[Dewang Sultania](https://www.linkedin.com/in/dewang-sultania/), [Harry Singh](https://www.linkedin.com/in/harrysingh95/), [Victor Chiapaikeo](https://www.linkedin.com/in/victor-chiapaikeo-974a501b/), [Obi-Ike Nwoke](https://www.linkedin.com/in/onwoke/), [Benjamin Klein](https://www.linkedin.com/in/benjamin-klein-usa/)

Every title on Netflix needs promotional and descriptive material around launch: artwork, clips, synopses, tags, maturity ratings. Our team runs the machine learning pipelines that help produce them. Our models scan each episode for candidate artwork frames, suggest clips, tag content, and draft summaries. These are expensive models running over hours of video. And marketing, publicity and localization teams are waiting on the results.

**The problem.** On our previous platform, a legacy system originally built to compute features over the catalog for search and retrieval rather than to meet launch deadlines, a typical 45–60 minute episode took a median of nine hours to process, and one in twenty took more than a day. For fast-turnaround launches, that was often too late. If a designer has already picked a frame by hand, our candidates add no value, however good the ranking. Worse, we couldn’t safely fix it: every test meant a production deployment.

**What we found.** Before touching a model, we measured where the nine hours went. Only 39% was compute time. The rest was waiting: running each model as a separate job in a long dependency chain, scheduling, and redoing work that had already been done. So we rebuilt the platform, which we call CPD Suite (Content Promotion and Distribution), around not waiting. It skips work that’s already been done, doesn’t queue for a GPU it won’t use, and gives every pull request its own isolated copy of the platform to test on.

![](https://cdn-images-1.medium.com/max/1024/1*_v3FAo4-9mzPW4jx2v6BKA.gif)\
*Figure 1. Median time for one 45–60 minute episode, from arrival to artwork candidates. The bars grow at the same rate; only the finish lines differ.*

**The result.** With the same models, typical turnaround got 9× faster, and the slowest runs got 19× faster. Episodes that once took more than a day now finish in under an hour and a half. And because changes were now safe to test, a follow-up rewrite of the artwork pipeline made it another 3× faster and shipped in two days.

If you run ML over large media, or any long-running asynchronous pipeline, your bottleneck may not be the model either. In the rest of this article, we use the artwork candidate pipeline as the running example, but every pipeline on the platform benefits.

### 1\. Finding a needle in the haystack has a strict deadline

A large share of the artwork on the Netflix app starts as a frame from the video itself. We have [written before](https://netflixtechblog.com/ava-the-art-and-science-of-image-discovery-at-netflix-a442f163af6) about how we find those frames.

![](https://cdn-images-1.medium.com/max/1024/1*Rn-0mVnlrfVGaDjTys8WFw.gif)\
*Figure 2. The first pass: millions of frames go in, a few hundred ranked candidates come out.*

#### Turnaround time as the product

Once a title (a film, or an episode of a series) is delivered, a clock starts. Marketing, publicity, and localization teams await the algorithm’s results, and for fast-turnaround launches, the difference between *same day* and *next day* latency decides whether the automated candidates are useful at all. If the candidate frames land after a designer has already gone and found a frame by hand, the pipeline has produced no value, no matter how good the ranking was.

Our previous-generation media ML platform delivered candidate frames in a median time of about **nine hours** for a 45–60 minute episode. The tail was worse: the 95th percentile was **nearly 25 hours**. Downstream teams had to plan around that uncertainty.

#### We couldn’t safely change it

We had no isolated environments to test changes end to end. Each test required a production deployment and real deliveries. Every experiment carried production risk, so experiments were batched, rare, and stressful.

The two problems fed a vicious cycle. We couldn’t make the pipeline faster because we couldn’t safely change the pipeline.

### 2\. Before optimizing anything, find out where the time goes

When an ML pipeline is slow, the initial instinct is to work on the model: quantize it, use larger batches, or move to bigger GPUs. Before we did any of that, we wanted to answer a question nobody on the team could answer: *of those nine hours, how many were spent computing?*

So we started measuring two things for every run:

- **Wall-clock** is what the caller experiences: from the episode’s video file being delivered to results landing where downstream tools read them.
- **Compute** time is the time our algorithms were actually running.

The gap between the two is platform overhead: getting the delivered video into the ML platform, waiting for each model’s job to start after the previous one finished, and scheduling work onto machines. None of it showed up on internal dashboards reporting job duration, which is exactly why it went unexamined for so long. Everyone could see how long the job took, but nobody could see how long it waited.

![](https://cdn-images-1.medium.com/max/1024/1*RyEnvdajFdhlIl9Zg1xpVQ.gif)\
*Figure 3. A composite median run on the previous platform, then sorted by what the time was spent on. All bars are drawn to the same scale. The lower bar is a preview of the final result in Section 5*

On the old platform, the median run spent **3 hours 35 minutes** computing out of a **9 hour 10 minute** turnaround — just 39%. The other six minutes of every ten were waiting.

That one number decided the project. Had we spent a quarter making the models twice as fast, we would have saved less than 2 hours, roughly 20% of the turnaround.

So when most of the time is waiting, the wins come from… *not waiting*. Skip work that’s already been done. Don’t queue for a GPU you won’t use. Cache environments. Most of the design below follows those rules.

### 3\. CPD Suite, end to end

The architecture has three parts: an HTTP gateway, a workflow orchestrator, and a set of Python pipelines running in containers. Here is how a single request flows through the system, from start to finish.

![](https://cdn-images-1.medium.com/max/1024/1*Bx4FzcPK-WbyBvkXkgr5fw.gif)\
*Figure 4. One request, end to end. First the happy path, then a step that crashes for one episode. Either way the waiting Conductor workflow gets exactly one completion event.*

1. **Our** [**media asset platform**](https://netflixtechblog.com/elasticsearch-indexing-strategy-in-asset-management-platform-amp-99332231e541), the system that tracks every video file delivered to Netflix, decides that an algorithm should run on a title, for example because new episodes arrived.
2. **A Conductor workflow** resolves which episodes and video files are involved and builds a typed request. One request can cover one video or a whole season. (Conductor is the workflow engine Netflix open-sourced in 2016; see [Netflix Conductor: The Next Chapter](https://netflixtechblog.com/netflix-conductor-the-next-chapter-41ad21067649) for where it lives now.)
3. **The CPD Suite gateway**, a FastAPI service, validates the request, decides whether it needs to run at all (more on that below), triggers a Maestro workflow, and immediately returns an acknowledgement. Everything after this is asynchronous. From here on, every log line and event carries the request’s **correlation id**.
4. **Maestro** runs the workflow DAG. It fans out over episodes with foreach, runs shared building blocks as subworkflows, and takes conditional branches. These conditional branches are what make caching cheap. [Maestro](https://github.com/Netflix/maestro) is Netflix’s open-source workflow orchestrator.
5. [**Metaflow**](https://github.com/Netflix/metaflow) **steps** orchestrate the work for each episode. Lightweight CPU steps (resolving inputs, cache lookups, aggregation) run on a cheap Titus pod, while model inference runs on Netflix’s shared GPU compute platform. Each step is a Python function with decorators that describe what it needs.
6. **Results** are written to object storage in the format of the store that downstream tools read time-coded metadata from. A completion event then goes back to the waiting Conductor workflow over a queue.

Two decisions here are worth explaining.

**The gateway is thin.** It does no inference and holds no long-lived state, so it can be scaled and redeployed without caring about the hour-long jobs behind it. It also ships separately from the pipelines: the gateway deploys as a normal service, while flows and workflows deploy through Metaflow and Maestro. The two halves can change independently.

**There is no generic POST /invoke.** Every algorithm gets its own route with its own strongly typed request schema. While this requires maintaining more route definitions, the tradeoff is worth it: it repeatedly catches malformed requests at the front door instead of crashing forty minutes into an expensive GPU job.

#### Not just artwork

The same path applies to every media ML pipeline we run. Each one gets its own route and its own Maestro workflow, and all of them inherit the same machinery: shared building blocks, the run cache, the coalescing gate, the three terminal events, the correlation id, and per-PR environments.

![](https://cdn-images-1.medium.com/max/1024/1*aQazI-9WV01IZHlg6NM7Xg.gif)\
*Figure 5. One gateway, many pipelines. Every pipeline gets its own typed route, and all of them share the same building blocks and guarantees.*

Beyond artwork, the platform runs over a dozen other pipelines. These span **clips and video** (marketing and social recommendations, vertical reframing), **content understanding** (editorial tagging, maturity ratings assistance, playback markers), and **text** (episode summaries, synopses).

These pipelines use very different models: vision models, speech recognition, multimodal and language models. However, they all share the same operational shape. A video, or a whole season, arrives. Some expensive models run over it, often per episode. Results have to land with a definite outcome before a deadline. The platform and the techniques inSection 4 explain that shared pattern.

### 4\. Seven ideas that removed the waiting

#### 4.1 Keep the GPU fed, without running out of memory

On the previous platform, each model (face detection, face descriptors, CLIP, text detection, ranking, and so on) ran as its own feature job, one after another along a dependency chain. On CPD Suite, the same models run together in a few GPU steps, and [Ray Data](https://docs.ray.io/en/latest/data/data.html) keeps the accelerator busy by streaming frames through decode → preprocess → model. The underlying models didn’t change; how they are executed did. This change produced most of the 4× compute improvement by doing more work in each container.

The first version we built fell over. Preprocessing (crop, resize, normalize) ran as its own Ray stage between the decoder and the model. Preprocessing is faster than the GPU, so its output piled up in the queue in front of the model: full-resolution frames *plus* float copies of them. Ray Data does apply backpressure, but in our setup it didn’t stop those large objects from outgrowing the container on a long video. We hit an out-of-memory error at around 50,000 frames.

![](https://cdn-images-1.medium.com/max/1024/1*ZkTNWfwIVcm-MT4L-kXJiQ.gif)\
*Figure 6. Same models, same GPU. The only difference is where preprocessing runs.*

The fix was to move preprocessing *inside* the model actor and drop the pixels before anything leaves it:

```
class ClipActor:
    def __init__(self):
        torch.cuda.set_per_process_memory_fraction(0.2)   # 4 actors share one GPU, with headroom
        self.model = load_clip()

    def __call__(self, batch):
        x = preprocess(batch["frame"])        # crop, resize, normalize: inside the actor
        batch["embedding"] = self.model(x)
        del batch["frame"]                    # nothing downstream carries pixels
        return batch

embeddings = frames.map_batches(ClipActor, batch_size=32, concurrency=4, num_gpus=0.2)
```

Now the only thing waiting for the GPU is a short, bounded queue of decoded frames, and memory stays flat no matter how long the video is.

Another small win: by pre-building each step’s Python environment into its container image at deploy time instead of resolving dependencies when the step starts, environment start-up went from a median of 23–27 seconds per step (with spikes up to 90) to a flat 3–4 seconds.

#### 4.2 The fastest step is the one that never runs

GPU capacity is our most limited resource, so the most effective optimization is not running GPU steps at all. One of the difficulties with asynchronous frameworks is handling duplication. Previously processed seasons get re-sent as each new episode lands (Section 4.4), upstream workflows retry, and pipelines share building blocks. The same expensive computation on the same video gets requested again and again.

Every cacheable flow writes a pointer keyed on three things:

*\<flow name> / \<asset id> / \<code version>*

Each part has a job:

- The **flow name** separates algorithms.
- The **asset id** carries the video’s version. The same video requested again is a hit. A corrected video that is re-delivered gets a new version and misses, as it should.
- The **code version** identifies the flow’s logic, model weights, and prompts. When any of them changes, the version changes, and old entries simply stop matching.

The entry stores a *pointer* to an earlier successful run using [Metaflow’s tagging capability](https://docs.metaflow.org/scaling/tagging). On a cache hit, we re-tag that run so downstream steps find its data as if it were new. This avoids a second copy of the data. If the lookup fails, we recompute.

The lookup runs in the flow’s first, cheap CPU step avoiding the GPU queue entirely. In the artwork pipeline, it uses the existing prepare\_inputs step. Maestro evaluates the resulting branch condition:

```
@step
def prepare_inputs(self):
    ...  # resolve and validate the video
    # A cheap CPU pod decides whether the expensive GPU pods ever start.
    self.cache_status = "hit" if tag_cached_run_if_exists(self) else "miss"
    self.next({"hit": self.finalize, "miss": self.fan_out}, condition="cache_status")
```

On cache hit, the GPU steps are skipped. For the artwork graph in Figure 7, that’s three GPU pods never requested from a capacity-constrained pool, which also helps every other job waiting in that queue.

![](https://cdn-images-1.medium.com/max/1024/1*xCtmq7ylXUmT0wBTVU7-ew.gif)\
*Figure 7. Episode A arrives (miss), is requested again (hit, no GPU pods requested), then a pull request changes the ranking model, which gives the flow a new code version (miss again). The key covers the whole flow, so a new version reruns all of its GPU steps*

#### 4.3 Building blocks, not pipelines

Instead of thinking about these jobs as pipelines, we instead began thinking of them as building blocks. Downstream flows can reuse cached work. Shot boundary detection ([TransNetV2](https://github.com/soCzech/TransNetV2)) and per-shot CLIP embeddings run as separately deployed flows with their own cache entries. Several downstream models use them. If editorial tagging runs on a title on Monday, clip recommendations on Thursday can reuse Monday’s embeddings.

![](https://cdn-images-1.medium.com/max/1024/1*4VplPTGS5ohwHMXFvoAxnQ.gif)\
*Figure 8. Two pipelines, one set of shared blocks. The second pipeline to ask for a title’s shot embeddings gets them from the cache.*

#### 4.4 Seasons don’t arrive all at once

A season isn’t delivered as a season. Episodes trickle in over hours or days, and each arrival triggers a new request to run the pipeline over everything delivered *so far*. When episode 9 lands, the new request covers episodes 1–9. Requests can also arrive out of order, or be re-sent after an upstream retry or correction, so a later request may cover *fewer* episodes than an earlier one.

Having the FastAPI Gateway allows us to design a coalescing layer in front of the expensive pipelines with these rules:

- At most **one run in flight** and **one pending** per (algorithm, season).
- A new request replaces the pending one only if it is a **superset**: every episode the pending request covers, plus at least one more. Any other request is closed with a **CANCELLED** event that names the request that superseded it.
- Running work is **never killed**. A partially complete season is still useful, and letting it finish is cheaper than restarting.
- When the running execution finishes, the pending one is promoted. Because per-episode work is cached, only the new episodes compute.

![](https://cdn-images-1.medium.com/max/1024/1*iYtHDLyL8siKIXfLupixKA.gif)\
*Figure 9. Four deliveries for one season (2, 4, 6, then 5 episodes). Two runs execute, two requests are cancelled, and every request gets an answer.*

In Figure 9, four deliveries become two runs and 6 episode computations. Starting a run for every delivery as it arrived would have meant four overlapping runs and up to 17 computations, because the cache can’t help while the first run is still in flight. Rejected requests aren’t dropped silently: we never send a fake success, and we never leave the caller hanging.

#### 4.5 Every request ends in exactly one event

The worst outcome in an asynchronous system is silence. A caller that gets a failure can retry, escalate, or fall back to a human. A caller that gets nothing ultimately times out, and by then, the value of having the promotional candidates has passed.

So every request ends in exactly one of three events: **SUCCEEDED**, **FAILED**, or **CANCELLED**. We treat that as an API guarantee. Making it true requires explicit graph design (the second half of Figure 4): if a step crashes and retries run out, a small check node catches the failure and routes to a job that actively emits the FAILED event back to the caller.

#### 4.6 One id, end to end

Every request carries a correlation id from the gateway through Maestro, each Metaflow step, and the results. A class decorator emits lifecycle events for every step, so flow authors do not need to add instrumentation:

```
@instrument_steps
class ArtworkCandidatesFlow(FlowSpec):
    ...
```

Those events land in a Kafka topic (internally [Data Mesh](https://netflixtechblog.com/data-mesh-a-data-movement-and-processing-platform-netflix-1288bcab2873)) and are sunk to an [Apache Iceberg](https://iceberg.apache.org/) table. A dashboard runs a series of SQL steps that help us trace the logs.

![](https://cdn-images-1.medium.com/max/1024/1*JKQpU71kvkPascqKd4ofjg.gif)\
*Figure 10. One correlation id returns the whole story of a request, including which episodes came from the cache.*

This is also what made the measurement in Section 2 simple. We didn’t build telemetry to produce Figure 3. We built it to debug production so analysis was a natural byproduct. A weekly job now publishes turnaround percentiles and cache hit rates per pipeline, and alerts fire when a request misses its turnaround target or an upstream workflow fails.

#### 4.7 Every pull request gets its own copy of the world

This is what fixed the second problem from the beginning of the post. Flows and workflows deploy into **namespaced identifiers** (*cpd\_suite.branch\_\<name>.\**), so a pull request build can deploy its own complete copy of every pipeline. A change can be triggered on a real asset, using a development build, end to end, and inspected before it is merged.

![](https://cdn-images-1.medium.com/max/1024/1*cNwC0ydnvjTlWnsnsM6I0w.gif)\
*Figure 11. Top: two open pull requests, each with its own copy of the platform, tested on a real asset. Bottom: the path to production, each stage gated by end-to-end verification.*

The full path to production is local → PR preview → merge → sandbox → staging → manual approval → a staggered production rollout, with end-to-end verification at every stage.

Arguably, this was the most important change of all, even though it didn’t directly address turnaround time. The isolation is what made the Ray preprocessing, the cache implementation, and the coalescing gate possible. On the old platform, that would have been too risky to attempt.

### 5\. Results

We compared runs on both platforms over the same period, and only for 45–60 minute episodes, so the comparison is like for like. “End to end” means everything from the episode’s video being delivered to the results landing, not just the time we spent computing. That is the only number downstream teams experience.

![](https://cdn-images-1.medium.com/max/1024/1*tcp5raV0rqJWLEakKdmJ3g.png)

The p95 improvement matters most to downstream teams. It fell from nearly 25 hours to 1 hour 18 minutes, reducing the need to plan around episodes that took more than a day.

The models are unchanged between the two columns, so this is the platform move on its own. Compute got about 4× faster, but end to end got about 9× faster. Of the roughly 8 hours we saved on a typical run, about 5 hours and 25 minutes was time spent waiting, not computing. **Two-thirds of the time we saved was waiting.**

#### 6\. What’s next

#### A faster artwork pipeline

After reducing platform overhead, we rewrote the artwork pipeline. We ran frame embeddings and face analysis in parallel GPU branches and sampled video more selectively. Median turnaround for the same 45–60 minute episodes fell to about 20 minutes. We will cover the model-side work in a future post.

And because of the aforementioned isolation benefits, we were able to ship the rebuilt pipeline in two days, after testing it end to end on real assets and before merging. A comparable change on the previous platform would have taken weeks and touched eight repositories.

![](https://cdn-images-1.medium.com/max/1024/1*N-GaWLtPrxnI25_LXDdqWQ.gif)\
*Figure 12. A change of similar scope on each platform.*

#### The platform

CPD Suite started as a way to make one pipeline faster. It has become the platform on which all of our team’s ML pipelines run, from artwork and clips to content understanding and text (Section 3). It handles the parts specific to our domain, such as season-level aggregation, request coalescing, and the business logic around each algorithm, while the models themselves increasingly run on Netflix’s shared inference infrastructure. That split lets each new pipeline start with caching, failure semantics, observability, and isolated testing, and pick up platform-wide improvements in GPU efficiency and scheduling without changing its own code.

### Summary

ML pipelines over large media get unwieldy fast. There are many dependencies, deliveries arrive asynchronously and duplicatively, the infrastructure is expensive, and jobs take a long time. Researchers end up dealing with this unnecessary cruft instead of solving actual problems.

Here are some lessons we’d pass on:

1. **Separate wall clock from compute time before you optimize anything.** “How long does the pipeline take” isn’t one number. The gap between the two is usually where the problem is, and measuring it takes days, not months.
2. **Do the cache lookup for cheap.** A cache hit should mean the expensive pods are never scheduled.
3. **Put the code version in the cache key.** Cache invalidation should be automatic when users change the logic, weights, or prompt.
4. **Fuse preprocessing into the model actor.** A separate preprocess stage in a streaming pipeline is an unbounded queue of full-resolution frames waiting to OOM.
5. **Coalesce bursty requests.** Keep one run in flight and one pending. A new request replaces the pending one only if it’s a superset of it. Never kill running work, and always tell a displaced caller it was cancelled.
6. **Guarantee a terminal event.** SUCCEEDED, FAILED, or CANCELLED, every time. Callers can handle failure. They can’t handle silence.
7. **Give every pull request its own copy of the world.** These optimizations needed many iterations on real assets, and that was only possible because a PR could deploy its own isolated environment.

### Acknowledgements

This was a cross-team effort across the Algorithm, Data Engineering, AI Platform, and Media Platform teams. We’d like to thank Shervin Ardeshir, Hanieh Deilamsalehy, and Udit Deshmukh from the Algorithm team for their work on the algorithms and their implementation; Meenakshi Jindal, Manisha Roy Choudhury, Yu-Jheng Fang, Andrea Slobodien, Imran Hussein and Vikram Singh from the Media Platform team for their work on the media asset side; Pablo Solis and Elliot Chow from the Data Engineering team for their work on the data side; and Mia Campdera-Pulido, Daniel Ho, Romain Cledat, Priyesh Narayanan, Dave Ray, Mihir Mathur and Sura Elamurugu from the AI Platform team for their partnership and support

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=3c697eeed4e4)

* * *

[From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

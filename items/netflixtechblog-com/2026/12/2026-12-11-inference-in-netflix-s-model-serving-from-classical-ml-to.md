---
title: 'Inference in Netflix’s Model Serving: From Classical ML to LLMs'
link: https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-12-11T17:01:03Z
updated: 2026-12-11T17:01:02.932Z
first_seen: 2026-12-11T17:58:19.438938184Z
authors:
- Netflix Technology Blog
labels:
- distributed-systems
- inference
- machine-learning
- model-serving
- platform-engineering
content: feed
html: 2026-12-11-inference-in-netflix-s-model-serving-from-classical-ml-to.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*XiCUhwch_csf7qKEmb0XOA.png
---

*How inference evolved from in-process execution to a unified service built on Triton and the Open Inference Protocol*

By [Rajat Shah](https://www.linkedin.com/in/rajatshah/), [Fan Yang](https://www.linkedin.com/in/fan-yang-a15ba249/), [Daneo Zhang](https://www.linkedin.com/in/xiangyuzhang90/)

Historically, running a model at Netflix looked like a function call. The inference step, which executes the trained model, ran in the same JVM environment as the rest of the model serving workflow, and for a long time, that kept things simple. As models became more compute-heavy, we started to hit limits: the runtimes we needed lacked a Java implementation, models competed for the same thread pools and memory, and the only way to scale inference was to scale the entire serving application. This post covers how we moved inference out of the process, what that cost us, and how we built a single inference path for classical ML, deep learning, and LLMs.

*This is the second post in our series on ML model serving at Netflix. The* [*first post*](https://netflixtechblog.com/state-of-routing-in-model-serving-16e22fe18741) *covered the platform’s API abstraction and traffic routing. Machine learning use cases that power member experiences on Netflix require rapid iteration, so we built a centralized ML serving platform that lets researchers quickly experiment with new hypotheses and safely release their models into production at scale. As of 2026, it supports hundreds of model types and versions and handles about 1 million requests per second.*

### Background

#### Recap of a Model

At Netflix, a “model” is more than trained weights. It is a self-contained **workflow** that turns a request into a result: it declares the data it needs, transforms that data, encodes features/tensors, performs inference with a trained artifact, and post-processes the output into a score, a ranked list, a selected bandit arm, or LLM outputs. The workflow ships as a single versioned artifact, so the same model logic runs during both offline training and online serving.

Callers provide only standard request context, such as member, country, and device, plus domain context. The workflow then computes the final result for that request context: a ranked list of titles for the Continue Watching row, or the probability that a transaction is fraudulent for payment fraud detection.

#### Inference in the Model Serving Flow

We call the end-to-end execution of this workflow **model serving**. It turns an application request into a useful result for consumption by a business domain. It includes gathering data, fetching or encoding features, invoking a trained model, and processing raw inference outputs into application output. The **inference step** is narrower: it executes the trained model on prepared inputs through an inference engine and returns the outputs, along with the model loading, readiness, and resource management that support it.

![](https://cdn-images-1.medium.com/max/1024/1*XiCUhwch_csf7qKEmb0XOA.png)\
*Figure 1. Model serving runs the whole workflow for the Continue Watching row; inference is the step that executes the trained model.*

Take the Continue Watching flow (Figure 1). The application sends a request to compute the row for a particular member context and set of candidate titles. The model workflow fetches facts about the member and each candidate title, computes features as tensors, scores each candidate with the trained neural network, filters and ranks the titles based on the scores, and logs the results. The scoring step is the inference step, and it is the focus of this post.

#### The Inference Contract

The model workflow is constructed with our internal algorithm workflow definition library and DSL. The library defines the contract for each step type in the workflow, including data fetching and transformation, feature computation, and inference. At serving time, the same library executes the defined workflow. Because steps interact only through these contracts, the workflow is self-contained: it decides what data to fetch, how to compute features, how to run inference, and how to build the final result.

For inference, the contract defines what data goes into the step and what its output looks like for later steps to consume. We support three contracts, depending on the model type:

1. **Feature vector → numerical score.** Classical learners, such as logistic regression and gradient-boosted trees, take a feature vector and return a score.
2. **Tensor → tensor.** Deep learning models take named, typed, and shaped tensors, batched across candidates, and return named output tensors.
3. **OpenAI API.** LLMs take a chat or completion request and return generated output.

Each contract plugs into the same inference step, so a workflow can swap a linear regression for a neural network or call an LLM with only minor adaptations, keeping the workflow structure intact. These contracts are also the seam that lets us explore different ways to execute the inference step, and different optimization strategies to improve efficiency as models became more compute-heavy, while the model workflow around it stayed the same. In the next few sections, we discuss how we evolved the inference step over time.

### Inference as a Function Call

Netflix microservices are primarily Java applications, and our model serving applications are built on the same paved path. It gives us production-grade tooling to run and scale model services and integrates them with other microservices at Netflix. The flip side is that ML tooling and frameworks are Python-centric and often lack Java support.

Our first design treated the inference step as just another unit of computation in the model workflow. Ideally, if there is a Java library that can execute the trained model weights, inference is just another Java library call. For certain types of models, such as linear models and gradient-boosted trees (XGBoost, CatBoost, etc.), a lightweight Java library or a thin binding already exists, so we implement the inference step with the framework’s library to load and execute the model weights. Since the inference step has a clearly defined contract, we can have framework-specific implementations as long as they follow the same inference contract.

Deep learning models need a full native runtime such as LibTorch or TensorFlow, and there is no Java implementation of either. We addressed this with JNI bindings. The inference step is still implemented as a Java component that adheres to the inference contract, but when it needs to load and execute the model graph and weights, it delegates to the framework’s native runtime via JNI bindings (Figure 2). All of this is transparent to researchers: they export trained models to the framework’s portable format, such as a TensorFlow SavedModel or a TorchScript program, and package them with the model workflow. To them, the inference step in the model workflow works the same way as a Java function call: input feature tensors go in, and output tensors come back.

![](https://cdn-images-1.medium.com/max/1024/1*V4MrUrzwIA0mQG0gtm9kjQ.png)\
*Figure 2. JVM inference via JNI: the workflow and the model runtime share one JVM process.*

#### What Works Well

- **One cohesive programming model.** Serving applications ask the inference step to execute via the same component interface, without needing to know whether the underlying trained model is a regression model or a deep neural network (DNN).
- **Single artifact and deployment.** The entire model workflow is packaged as a single artifact together with the trained weights. All components are validated and deployed together as a unit, with no risk of features and inference going out of sync.
- **Minimal data-transfer overhead.** Computed features and tensors are handed to the inference step with minimal overhead. JNI-based inference requires additional handling to transfer data between the Java heap and native memory, but the overhead remains small compared to serialization and a network call.

#### Challenges

JVM inference via JNI kept things simple and introduced useful capabilities. But as models grew, we started to hit four ceilings:

- **JVM-reachable runtimes only.** JNI bindings enabled several types of models but came with a high maintenance cost. Upgrading a framework version required a corresponding upgrade of its JNI binding, and every model that consumed the library had to upgrade as well. It was also not possible to leverage other inference engines, such as Triton and vLLM.
- **Shared resources.** Request threads, the workflow’s worker pool, and the inference runtime’s thread pools compete for the same cores. All inference models share the same resource pool and inference settings at the process level, so tuning for an individual model is not possible. Things get worse when a serving application hosts many models, with a mix of heavy and light ones.
- **Heap and native memory management.** Managing both heap and native memory within the same application instance, sharing a single memory pool, is challenging. Weights and tensors can live off-heap behind small Java heap objects, so native memory can grow while the heap looks healthy, until the operating system kills the process.
- **Single scaling knob.** To scale inference, we have to scale the whole application. As models became more compute-heavy, this scaling pattern became inefficient.

### Inference as a Service

Our intermediate step beyond JVM inference via JNI was the Model Scoring Service (MSS), which we also touched on in another post, [In-House LLM Serving at Netflix](https://netflixtechblog.com/in-house-llm-serving-at-netflix-a5a8e799ea2c). It is designed as a remote extension of our model workflow framework: the workflow still collects data and computes features, but its inference step calls a dedicated inference cluster over gRPC instead of a local runtime. The inference contract established by the model workflow library comes in handy here: we simply implement the same contract via the gRPC call, and nothing else in the workflow needs to change. For researchers, the move is mostly transparent.

Each inference container pairs a Java frontend, which handles model workflow integration, discovery, health, and metrics, with a pluggable inference engine that meets the model’s needs: NVIDIA Triton on CPU or GPUs for large DNNs, a Python backend for general Python models, or vLLM for LLMs. The Java frontend integrates the inference service into the Netflix paved-path microservice ecosystem. While workflows reach the frontend through our custom API, the MSS frontend translates between this custom API and the Triton engine’s ModelInfer API. We have several existing engine integrations and can extend the service to support more. The inference service also includes a control plane that deploys the model to the service and updates the model workflow with the deployed cluster’s address, so the model workflow still behaves as a unit: the inference cluster must be deployed before the model workflow is declared ready for serving (Figure 3).

![](https://cdn-images-1.medium.com/max/1024/1*S8dZa5qlGxBOI-g9F00P-w.png)\
*Figure 3. The standalone inference service moved inference onto its own hardware, behind a dedicated control plane and a custom API.*

#### Improvements over JVM Inference

Inference now runs on its own dedicated cluster. Instead of a single scaling knob for JVM inference via JNI, we can scale inference separately from the serving application, so inference no longer competes for resources with data collection and feature computation. A dedicated cluster also enables tuning inference for a specific model.

The separation also opens the door to new model frameworks, inference engines, and hardware. Supporting a new framework means plugging in an engine rather than finding or building a Java library, and models can run on GPUs that our CPU-based serving fleet lacks. LLM serving is one example: MSS brought GPU inference to our recommendation workflows and later served our first in-house LLMs. Moving inference out of process also brought other performance gains, as the benchmark below shows.

#### New Challenges

On the flip side, the split also created a second system with its own control plane and API.

- **Control plane.** A model deploy crossed both systems in strict order: deploy the inference cluster, wait for the model to load, then load the model workflow in the serving application together with the cluster’s address. The inference control plane is completely outside the serving application’s view; coordination happens through the model publishing lifecycle instead. Routing between the serving application and the inference cluster is handled via a fixed cluster address in this coordination flow, which also makes rollbacks very difficult when something goes wrong.
- **Custom API.** The API was our own and not a standard protocol. Its proto format differs from the KServe V2 format used by many open-source engines, even though the tensors are the same. As a result, the inference server must re-serialize the feature and tensor payloads into the engine’s format on every request. Callers also need our client library to build requests, because no off-the-shelf client speaks this API.
- **Two inference paths.** Whether a model runs within the same JVM process via JNI or remotely is a per-model decision. When a serving application hosts models on both paths, they are difficult to coordinate, and we have to maintain both.

These problems pointed to three changes: a single control plane that deploys and routes workflow and inference clusters together, a standard protocol in place of our custom API, and a single inference path for every model.

### A Unified Inference Service for Model Serving

Our new inference service design keeps the shape of MSS and makes each of these changes:

- **Unified control plane.** The control plane handles the full model serving lifecycle: it deploys both the model workflow service and the inference service, manages the routing rules between them, and coordinates the handshake between them. It is also flexible enough to support different deployment topologies.
- **A standard protocol.** We adopt the industry-standard Open Inference Protocol (KServe V2) over gRPC as the inference API, so clients no longer need our custom client library or request format, and the service no longer reserializes payloads for most engines. For LLM use cases, we provide a different inference container that supports an OpenAI-compatible API for text-centric clients. Clients can also integrate with a standalone inference service directly using the same protocol.
- **One paved path for inference.** We are deprecating JVM inference via JNI as an option and moving all inference needs to the inference service, regardless of model type, size, framework, or hardware. Every model uses the single inference API.

![](https://cdn-images-1.medium.com/max/1024/1*r2RMfeSUnDtyGAwA_qYGRw.png)\
*Figure 4. New unified inference service design with a unified control plane.*

As in MSS, a Java frontend integrates the inference service with the Netflix microservice ecosystem. It is a much smaller layer than the MSS frontend because it no longer handles a custom API, and deployment and routing coordination have moved to the unified control plane. It implements the core protocol calls (liveness, readiness, model readiness, and inference) and provides what every model needs: version selection, request metrics, and model lifecycle management.

We kept the pluggable engine design from MSS, behind a standard backend interface. Tensor data handling and any extension parameters a specific engine needs are handled in that engine’s backend integration:

- **DNNs** (TensorFlow, TorchScript, and ahead-of-time compiled PyTorch) run on CPU/GPU images, with Triton batching across requests.
- **LLMs** run on GPU images, where we leverage Triton’s Python backend to host the model’s own pre- and post-processing with vLLM, or to serve the model directly on the stock vLLM engine.

#### Integration with the Existing Serving System

![](https://cdn-images-1.medium.com/max/1024/1*u_uoZjyom1NYSpzJCLQDDw.png)\
*Figure 5. One training run publishes both artifacts under a single model identity and version, which are consumed separately.*

Now that we are removing the JNI-based inference option and introducing a standard inference service with a unified control plane, we also need to change how inference model weights are packaged and deployed. We want to remove the coupling between weights and the model package while keeping the version alignment we previously had.

- **Packaging.** One training pipeline run now produces two artifacts: the workflow artifact and an engine-ready inference artifact. A packaging library turns a declared model format into the engine’s layout and configuration. Neither the inference service nor the control plane needs to extract and adapt an inference deployment artifact from the workflow artifact. Both artifacts ship in one publication under the same model identity and version, so each cluster loads its half independently.
- **Deployment.** Serving teams explicitly declare the inference spec in their service deployment configuration, including hardware, image, and resources. The control plane deploys the workflow cluster and its inference cluster as a single group and wires the hop between them via service mesh routing.
- **Client call pattern.** Existing workflows do not change. The serving application is deployed with a service-call-based implementation of the model workflow’s inference step that follows the new inference protocol. Once the service mesh routing rule published by the control plane is in place on the server, the serving application sends tensor data directly to the inference cluster hosting the desired model.

#### Inference-Only Workloads

A standard protocol and a standalone lifecycle make the inference cluster useful beyond our model workflow framework. The inference service supports both the standard KServe V2 protocol and the OpenAI API protocol, so callers that already have tensors or prompts, such as Python services, batch jobs, or LLM applications, can use the same artifacts, engines, and operational tooling without a workflow cluster in front. The unified control plane also makes it easy to deploy the serving system in different topologies: an inference-only deployment is just a change to the deployment spec.

### Making the Inference Service Operable

The dedicated inference service solves many of the inference problems described above, but splitting the model workflow and inference into two separate services creates new challenges in operating the serving system as a whole. Two clusters now have to deploy, validate, scale, and roll back together while still behaving as one service to the application that calls them. We built the following capabilities into the serving system to address this.

- **Joint validation and deployment.** Every new model version and serving build passes three gates before it takes traffic.
- **Offline pre-publish validation.** Before a model is published, its workflow and inference artifact are loaded and run together as a single unit. Publishing fails if the check detects a contract mismatch between the tensors emitted by the workflow and the interface declared by the inference artifact.
- **Canary against production.** New builds and model versions are compared against production with shadow traffic before promotion, which also verifies that the change is backward compatible with the workflows and callers already in production.
- **Gated deployment.** The control plane deploys the workflow and inference clusters together and rolls both back if either fails. Health checks between the two make sure they are in sync and healthy before either takes traffic.
- **Performance testing and tuning.** The serving platform’s performance testing replays captured production traffic through the full serving path, including the inference cluster. The platform can test and tune engine configuration, such as batching and threading, without touching the model workflow.
- **Observability and operations.** The model workflow service and the inference service emit metrics across the serving lifecycle. The control plane automatically generates alerts on key system and runtime metrics for every cluster it deploys, and ops tooling lets teams control how the workflow and inference clusters roll forward or roll back.

### Other Inference Deployment Topologies

A separate inference cluster is not the only way to deploy the inference step. We also explored other deployment topologies for the inference service: as a second container next to the workflow on the same host, called over loopback, or as a library embedded in the model workflow serving cluster (Figure 6). Because the frontend, protocol, and artifacts are the same, switching topologies requires no model change; it is just a deployment configuration change.

![](https://cdn-images-1.medium.com/max/1024/1*qtXeAUPGVOaE_Upq_bOI0w.png)\
*Figure 6. Where the inference boundary sits in each topology.*

![](https://cdn-images-1.medium.com/max/1024/1*hHeudXSInqG8E_cFhFCFfw.png)

We ran the co-located topology in production experiments. It removes the network hop, but it re-couples what we set out to separate: one CPU budget, one scaling unit, and one failure domain for both containers. We default to remote inference and reserve the co-located topology for latency-critical or very lightweight models, where overall costs, including maintenance and tuning, outweigh the savings from independent scaling.

### Benchmarking One Recommendation Workload

We compared three ways of running inference on one CPU-based recommendation workload with large candidate batches. Requests averaged about 16 MB and 55,000 candidate items. In the legacy JVM inference setup, the workflow and the model runtime share a single JVM and call the runtime via JNI bindings. In the co-located setup, an inference container runs next to the workflow container on the same host. In the remote setup, a separate inference cluster serves the workflow over the network.

Within each run, every setup received the same offered load from the same load generator. Latency is measured on the server side, covers the full model-serving request including the inference call, and uses successful requests from the middle of each run (50 of 60 minutes, and 25 of 30 minutes). Total CPUs count all instances of the workflow and inference tiers, and the remote setup splits its allocation between a workflow cluster and an inference cluster.

We ran the setups twice. The initial run offered 120 requests/s to all three setups. For the second run, we tuned the inference engine and tested only the co-located and remote setups at 130 requests/s. We reduced the chunk size, which splits each request’s candidates into groups sent to the engine, from 8,000 to 6,000 items, and, for the remote setup, raised the engine’s model instances per inference pod from 24 to 32. The remote setup uses 296 CPUs, about 16% more than the co-located setup, because an earlier run at that size matched the co-located p50 latency. Figure 7 shows the results.

![](https://cdn-images-1.medium.com/max/1024/1*iVA0hYxrOatHY5b3pendLQ.png)\
*Figure 7. Observed throughput, p50 and p99 latency, and error rate for each setup. The vertical line marks the offered load.*

How to read these results:

- These results cover one workload and its tested configurations. They do not rank topologies in general or extend to LLM serving.
- Moving inference out of the workflow’s process made the biggest difference. The legacy JVM JNI inference setup handled only 89 of the 120 requests per second offered, with a p99 near 7.9 seconds and about 1.7% errors. Co-located had the same 256 shared CPUs as JVM JNI inference, which suggests the gap comes from how inference runs: the separate setups use the framework’s native runtime directly, with batching, rather than JNI bindings inside the JVM. We did not profile to confirm this.
- The network hop was not where remote inference lost time. At p50, it added about 2 ms out of 681. Most of the 161 ms p50 gap between remote and co-located at equal CPU counts was due to queueing and thread contention within the inference cluster. Remote’s higher p99 in the first run was largely due to a few workflow pods running at 100% CPU, while the cluster average was 24%.
- In the second run, with tuned engine settings and about 16% more CPUs, remote inference improved both p50 and p99 (from 681 to 609 ms and from 3,464 to 2,345 ms). It still trailed co-located inference by about 16% at p50 and 18% at p99. In return, it can be tuned and scaled independently of the workflow and can run on GPU hardware.

### Conclusion

Inference at Netflix has evolved significantly alongside changes in modeling techniques, from traditional ML models to deep neural networks to LLMs. Running it inside the serving application kept things simple until models outgrew the process. A standalone inference service gave inference its own hardware, at the cost of a second control plane and operational overhead. Our new unified inference service, integrated into the serving system, maintains the separation and removes most of those costs through a standard protocol, a pluggable inference engine, and a unified control plane for both clusters. The result is a single inference path for traditional ML models, deep learning models, and LLMs, in which placement is a deployment choice rather than a model rewrite.

There is more to do, including automatically tuning engine configurations to meet latency and cost targets, sharing inference capacity across applications, and bringing more frameworks and protocols behind the same frontend. In future posts in this series, we’ll dive deeper into other parts of our serving platform.

### Acknowledgements

We would like to thank Dave Ray, Lanxi Huang, Liping Peng, Nico Hortiguera, and ZQ Zhang for their contributions to inference service-related work. And Michael Wu, Naveen Kumar Vedurupaka, and Omkar Kulkarni for their support in building a unified control plane.

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=28ba6b9b08f1)

* * *

[Inference in Netflix’s Model Serving: From Classical ML to LLMs](https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

---
title: Isolating, observing and controlling AI agents
link: https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-12-15T18:05:53Z
updated: 2026-12-15T18:05:54.240Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- Netflix Technology Blog
labels:
- agent-sandbox
content: feed
html: 2026-12-15-isolating-observing-and-controlling-ai-agents.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*Ch6SRq7YTRXlLZ0Jt3sVuw.png
---

*How Netflix sandboxed agents without slowing developers down*

[Alex Burnos](https://www.linkedin.com/in/burnos/), [Ian Haken](https://www.linkedin.com/in/ian-haken-6b64751a/), [Josh Leder](https://www.linkedin.com/in/joshleder/), [Justice Cassel](https://www.linkedin.com/in/just/), [Scott Behrens](https://www.linkedin.com/in/scott-behrens-6bb8611/)

At Netflix we embrace AI agents for tasks ranging from internal productivity to member-facing workflows. Our infrastructure trusts developers. When agents act on a developer’s behalf, they inherit that trust without the judgment the developer would bring.

To make the problem more interesting, we let developers choose agentic harnesses and models based on their needs, rather than corporate mandates. This meant the attack surface was effectively unbounded. It would not be sufficient to integrate whatever security mechanisms we come up with into a single harness; it had to be repeated for every framework our internal audience chose to use.

### What is a secure agent and how do we get there?

We consider an agent secure when:

1. It has a unique identity, allowing us to define narrowly scoped authorization rules (what an agent can and cannot do).
2. Its activity is observable fleetwide (what it connected to, what it asked for, and if policy allowed it).
3. Critical policies (e.g. “no agent should be able to do harmful action X”) are enforceable fleetwide.

Broadly speaking, we could create (or buy) an agentic runtime platform that would guarantee these properties and run agents exclusively on this platform. That would indeed be a clean solution, but not a practical one. Even if we got there, migrating every agentic use case from the runtimes they use today (VMs, Pods, laptops) would take significant time, leaving them exposed in the meantime.

The faster way to impact is to find a way to guarantee these properties in the runtimes where agents are already running. How could we do it?

### Creating an isolation wrapper

To solve this problem, inspired by the [Anthropic Claude Sandbox](https://github.com/anthropics/sandbox-runtime), we created an isolation environment using [bubblewrap](https://github.com/containers/bubblewrap) and [seatbelt](https://theapplewiki.com/wiki/Dev:Seatbelt) to allow agents to run in the same runtime with a layer of additional restrictions.

Every agent can now run inside the sandbox, which will trigger bubblewrap to set up a new, isolated network/filesystem/procfs environment on Linux, or a restricted seatbelt profile on macOS, and launch the original agentic process in this environment. Two processes run outside of the environment: a Man-in-the-middle proxy that controls for L4/L7, TLS and DNS traffic and can be used to enforce network-level access policies if necessary and a management server that coordinates interoperation between the isolated environment, proxy and propagates new policies.

![](https://cdn-images-1.medium.com/max/1024/1*Ch6SRq7YTRXlLZ0Jt3sVuw.png)

Our sandboxing strategy is deliberately layered and risk-tiered, designed to balance security with the productivity of the people using agents. For the default tier, we chose OS-native isolation (bubblewrap/seatbelt) because it lets agents run where work already happens: directly on the user’s machine, with access to the host environment. This tier meaningfully constrains agent behavior and is paired with detection and monitoring, while stronger isolation, such as a fully independent virtual machine, remains available for higher-risk scenarios. No single mechanism provides perfect isolation, which is why this layer is one control among several rather than the only one.

Defaulting to a VM for everyone would give stronger guarantees, but it would require users to launch agents in a separate environment, defeating the goal of “meeting agents where they are.” Our workforce uses agents for far more than reading and writing source files. They debug launchd and systemd configurations that require visibility into the host, build code with bespoke toolchains installed on their laptops, and develop iOS and native macOS applications that can’t be cross-compiled from a Linux container or VM. Agents are solving problems on the systems where they run, and moving them into a distinct environment would break those workflows.

When launched in the isolated environment, the agent now:

1. Has no access to valid credentials, but instead has the agent’s unique identity attached by the MITM proxy.
2. Its infrastructure-level activity is emitted to a central collector and is available for introspection.
3. Policies, defined as a custom [protobuf](https://protobuf.dev/) schema and represented as yaml or json, can be applied to any particular agent via the central control plane, such as restricting its network activity down to a single HTTP method, path or GraphQL mutation, or terminating the agent altogether.

Zooming out, the agentic deployment starts looking like this:

![](https://cdn-images-1.medium.com/max/1024/1*IeWuLzJi-iAaSzQEP4UTog.png)

### Making it real

Everyone who has driven a change in a large organization knows that creating the technical solution is the easy part. Rolling it out is not.

Now that we have the isolation technology, how do we ensure that agents are actually using it?

To solve this problem we identified all major agentic “entry points” and worked with their owners to integrate the sandbox into the startup sequence of their harness, ensuring it launches by default without users of the agentic framework needing to do anything. As an example of an “entry point”, “Claude Code” is distributed at Netflix as a wrapper script that runs all the necessary integration steps before launching the actual Claude Code binary. We modified that wrapper to include sandbox startup. Because it was a relatively low implementation lift and the sandbox technology is workload-agnostic, we established sandbox coverage for major workloads quickly.

#### Productivity obstacles

It would have been a clean success story, except that we hit a problem: some agentic workflows were not compatible with the default isolation layer. For example, if an agentic job needed SSH out of the box to troubleshoot, access to the SSH key was denied by default, causing the job to fail. Once again we were facing a notorious security/productivity tradeoff.

What unblocked us was a strategy of incremental improvement. Instead of rolling back the sandbox, we gave users an option to opt out if it interfered with their work, and we collected their reasons for doing so. This allowed us to keep sandbox coverage for the majority of the agents, and gave us a clear, actionable list of problems to solve to keep increasing that coverage. As users opted-out, we got more information about what friction the users encountered so that we added additional knobs to the sandbox that cover those use-cases or allowed use-case specific concessions to the overall sandbox security without having to opt-out those use-cases entirely in the long-run.

#### The reality of policy management

Our original approach was to let owners of agentic workloads decide what their agents can and cannot do outside of their runtime at the network level. To help owners create a baseline policy, we introduced a “learn mode”: an agent’s behavior is observed for days or weeks, its access patterns are learned, and they are turned into a durable “deny by default” policy. Exceptions to that policy were handled through a dynamic approval mechanism, where every new access had to be explicitly approved through a UI, Slack or the CLI.

We quickly learned that this approach leads to the worst possible outcome:

1. Owners’ productivity was dramatically impacted, because their agents’ work was continuously interrupted by approval requests for exceptions they did not understand.
2. Security posture did not improve, because the effective policy became an ever-expanding allowlist as most people simply chose “approve” to unblock their work.

The “Learn mode” did not fix this. Even after weeks of learning and significant effort on a reasonable baseline, enough legitimate exceptions remained that owners’ productivity was still affected.

Before abandoning deny by default, we tried one more idea: moving policies up from low-level network rules to something easier to reason about. Instead of “this HTTP endpoint is allowed,” we wanted to say “this CLI command is allowed to run with full privileges.”

To do this we introduced “zones,” named sets of policy boundaries that an agent can escalate a specific command into. A “networkless” zone, for example, forbids all network access, while a full\_network zone allows unrestricted network access using the owner’s identity. A policy could then say “/usr/bin/git may run in the full\_network zone.” The agent would start in the sandbox in the networkless zone, but could run that one command with full network privileges. To make this work, we gave agents context, teaching them to run such commands through the escalation mechanism: sandbox escalate — zone=\<zone> \<command>. The command runs if policy allows it. Effectively, “sandbox escalate” operates like “sudo” but for sandbox policies rather than unix users.

In practice it did not help. Command-level policies turned out to be as ambiguous and broad as network-level ones: owners had no easier time deciding what to allow. Agents also used the escalation mechanism inconsistently, and when they failed they surfaced the confusion to their owners, passing it on to the human. We have mostly moved away from this mechanism at scale.

Having seen both approaches struggle, we shifted policy ownership from individual teams to the platform. Agent activity is now collected centrally, which gives us platform-wide visibility into what agents are actually doing. When a real risk emerges, we can enforce a policy quickly and everywhere, without waiting on each owner to act. Because we learn from real usage, we only roll out the controls that prove useful, and we can do so at scale. Owners stay productive, and security improves without relying on them to author and maintain policy.

### Was there an alternative?

When looking for a solution we generally strive toward the fastest impact to the business, meaning that if there is a solution available on the market to solve our problem that is cheaper than what we could create, we prefer it every time. We considered, and rejected, a few solutions:

#### Using a harness-native sandbox

Various coding harnesses do come with a built-in sandbox ([Claude sandbox](https://code.claude.com/docs/en/sandboxing), [Codex sandbox](https://learn.chatgpt.com/docs/sandboxing?surface=app)). They have deficiencies that made them inapplicable for our use cases:

1. The implementation is harness-specific, while we needed a harness-agnostic implementation to fit coding and non-coding agents alike
2. No integration or extensibility with Netflix authn/authz systems
3. No centralized observability or policy management capabilities

#### Using an OSS agentic runtime framework

Stable releases of frameworks like [OpenShell](https://github.com/NVIDIA/OpenShell) and similar frameworks have appeared recently, and implement a very similar architecture to ours. The main reason we did not choose one of these frameworks was timing. When our project started, none of the projects we knew of were mature, and the bulk of work we had to do was in accommodating Netflix-specific requirements and integrations. For example, few of the external sandbox solutions available today provide brokering of mTLS certificates, allowing us to keep credentials out of the sandbox while still enabling a critical authentication primitive for our ecosystem. Migration to one of these frameworks and porting Netflix-specific logic remains a possibility, but return on investment is not clearly justified just yet.

### What’s next?

Our work is far from done. With the foundation in place, we are focused on stricter isolation layers such as VMs, closing the gaps that make the sandbox incompatible with some workloads, and continue innovating in deriving platform-level policies that are frictionless for users while meaningfully reducing risk to the business. If you know someone who is interested in this type of work, we are hiring!

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=c8f6e4c505e7)

* * *

[Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

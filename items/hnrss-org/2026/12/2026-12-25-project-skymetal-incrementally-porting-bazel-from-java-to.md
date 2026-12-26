---
title: 'Project Skymetal: Incrementally Porting Bazel from Java to Rust'
link: https://github.com/bazelbuild/bazel/issues/32824
source: hnrss-org
published: 2026-12-25T19:02:26Z
updated: 2026-12-25T19:02:26Z
first_seen: 2026-12-26T23:33:28.972858890Z
authors:
- ejboy
content: extracted
html: 2026-12-25-project-skymetal-incrementally-porting-bazel-from-java-to.html
remote_preview:
  url: https://opengraph.githubassets.com/180802a20f194066daf6e00701b29c2c08c67f16828d7eb67526f42eae1e9ef9/bazelbuild/bazel/issues/32824
  alt: 'Description of the feature request: Java and the JVM have served Bazel well for twenty years, and recent JVM improvements continue to deliver solid gains. On large monorepos, though, we are hitting...'
---

### Description of the feature request:

Java and the JVM have served Bazel well for twenty years, and recent JVM improvements continue to deliver solid gains. On large monorepos, though, we are hitting the limits of the JVM memory model. Per-object heap overhead, pointer-heavy object graphs, hundreds of gigabytes of transient allocations per build, GC CPU and pause overhead, and JVM startup/JIT warm-up latency all make builds heavier and less predictable than they need to be.

## Goals and non-goals

Based on early prototyping, we are targeting 50%+ peak process RSS savings and 25%+ CPU and wall-time reductions on builds where most actions hit the remote cache, with savings compounding as more subsystems move.

Our intent is a mostly behavior-preserving port. Unlike clean-slate rewrites, we do not want to change the Build API or Starlark semantics (aside from cleaning up unused or obsolete flags and code paths), and we are not freezing regular feature work while the port happens.

The desired end state is eliminating the JVM from Bazel completely. Keeping even a thin Java shell permanently retains JVM startup latency, 150-300 MB of metaspace, the operational cost embedding a JVM, and all the dual-heap bridging complexity we only need during the migration.

## Why Rust, and why incremental?

Other build-system rewrites have explored Go, Zig, C++, and Rust. Go still carries GC overhead on large heaps and proto-heavy paths, and Zig is not yet stable enough for a codebase of this size and lifetime. C++ is the traditional alternative, but Skyframe evaluates massive DAGs concurrently across many worker threads, where subtle data races, iterator invalidation, and cross-thread lifetime bugs are hard to contain. Rust gives us deterministic memory reclamation and compile-time thread and memory safety (with the goal of keeping unsafe isolated to a small, sanitizer- and Miri-tested core), while letting us look at mature prior art like buck2 and starlark-rust.

We chose an incremental in-process migration over a separate clean-slate binary for two reasons. First, twenty years of Hyrum's Law across build rules, Starlark quirks, and tool integrations make a big-bang rewrite too risky for us at Google, whereas an incremental port lets the Java implementation act as a continuous ground-truth oracle. Second, each ported piece lands behind tiered feature flags and can be rolled out incrementally, so we deliver RSS and CPU wins early without waiting a long time for 100% completion, and keep changes small enough to review and roll back safely.

## Migration order

We are ordering the migration around two rules: every step should pay for itself in RAM, CPU, or maintainability, and we should move cohesive slices together to avoid expensive ping-pong across the FFI boundary on hot paths. Foundational types (e.g. PathFragment, Label, Artifact, NestedSet) move early alongside a shared off-heap memory layout, paired with VFS and syscall caching, followed by Starlark evaluation, and other components. We are still debating when to start moving Skyframe (the engine and the sky functions).

While Java and Rust coexist, we will make sure mixed-mode profiling and debugging working across the boundary, so we can keep reasoning about it (both humans and agents).

## Memory Architecture

Because the port is incremental, Java and Rust will coexist in the same process for a long time and constantly share core objects like PathFragment. Serializing or copying data across JNI/FFI on every boundary crossing would erase our memory wins and regress CPU, so we are using a single-copy off-heap layout that both languages can read in place.

Migrated types live once in off-heap Rust memory using `#[repr(C)]` so every field has fixed, predictable byte offsets. Taking PathFragment as an example: Rust allocates one contiguous block with hash at offset 0 (4 bytes), len at offset 4 (4 bytes), and the path bytes inline starting at offset 8. Rust operates on this struct directly, while Java holds only a thin wrapper containing the native address (long ptr) and reads those exact byte offsets in place without FFI calls or copying.

(There a million more details we could add here and likely will add over time, e.g. on compact pointer, cross-heap lifetime tracking, and also open design questions around reference cycles.)

Reacted by Avindra Goolcharan, Davide Asnaghi, Makro, Sumon Sadhu, Pavel Atanasov, Alex Gaynor, Kris Wilson, Greg Roodt, Kevin Ha, nhattran998 and 69 more

Reacted by testingmrj and Sam Gammon

Reacted by Avindra Goolcharan, Davide Asnaghi, Sumon Sadhu, kjlo, Pavel Atanasov, Alex Gaynor, Kris Wilson, Tyler Hillery, Greg Roodt, Kevin Ha and 35 more

Reacted by Rahul Butani, Tommy Zinnatullin, Alexander Thaller, Olek Raymond, Geoffrey Thomas, Israel Santiago, Sam Reis, Avindra Goolcharan, Gui Andrade, Erik Engberg and 51 more

Reacted by lberki, Chi Wang, Fabian Meumertzheim, Jhih-Bang Hsieh, Tiago Quelhas, Son Luong Ngoc, Rafik Salama, Liam Miller-Cushon, Malte Poll, Synchronization Acknowledgment and 102 more

Reacted by Alberto Cavalcante, 93578237, Lorenzo Babbage, Robert VanDerzee, BenNeighbour, Avindra Goolcharan, Cathal, slaiyer and Chen Liang

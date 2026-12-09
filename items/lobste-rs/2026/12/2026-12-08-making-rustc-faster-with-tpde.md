---
title: Making rustc faster with TPDE
link: https://technop.org/blog/tpde/
source: lobste-rs
published: 2026-12-08T23:03:28Z
updated: 2026-12-08T23:03:28Z
first_seen: 2026-12-09T18:48:32.304170480Z
authors:
- technop.org via itamarst
labels:
- performance
- rust
summary: Comments
content: extracted
html: 2026-12-08-making-rustc-faster-with-tpde.html
remote_preview:
  url: https://technop.org/blog/tpde/cgus.png
  alt: Graph of TPDE compilation units with one LLVM fallback
---

`rustc` has gotten a lot faster over the years. There are many remarkably smart people working on optimizing it, and the Rust Project’s [diligently tracked compile-time benchmarks](https://perf.rust-lang.org/dashboard.html) show that since the start of 2024, debug builds have gotten an average of 15% faster. However, despite the large relative improvement, compile times remain “slow” by many people’s standards, and it has shown up [time](https://blog.rust-lang.org/2024/02/19/2023-Rust-Annual-Survey-2023-results/#challenges) and [time](https://blog.rust-lang.org/2025/02/13/2024-State-Of-Rust-Survey-results/#challenges) [again](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/#challenges-and-wishes-about-rust) in Rust surveys as one of the biggest pain points for our users.

Fortunately, there are [many exciting efforts](https://goals.rust-lang.org/2026/roadmap-fast-builds.html) to speed up compilation that are being worked on right now, from the [parallel frontend](https://goals.rust-lang.org/2026/parallel-front-end.html) to the [Wild linker](https://github.com/wild-linker/wild), and I’m very, very excited to see where they go.

There’s one more initiative I’d like to introduce to you in this blog post, and it’s quite different from the rest: the TPDE codegen backend.

## What is TPDE?

`rustc` uses LLVM as its (main) codegen backend[^1]. This is great in a lot of ways, but speed is unfortunately *not* one of them[^2]. Backend work takes up a significant fraction of the total compile time in both clean and incremental builds, and it’s a phase that Rust compiler developers don’t have control over.

This is where TPDE comes in[^3]. It’s an alternative codegen backend with the goal of doing unoptimized debug builds (`opt-level = 0` and `opt-level = 1`) **very** quickly. In both Clang and rustc, the same work is 10-20x faster with TPDE than with LLVM, with similar runtime performance 🎉! You can learn more about how it works in the [original paper](https://doi.org/10.48550/arXiv.2505.22610) and in the [TPDE GitHub repository](https://github.com/tpde2/tpde).

What’s more, it operates on the same IR as LLVM, and that means that it’s non-invasive to integrate into a system that uses LLVM. Also, in the few cases (1-2% of functions) where TPDE doesn’t support a feature, the compiler can fall back to LLVM and carry on.

## TPDE? In MY Rust compiler?

As you may guess from the leadup, I have been working on integrating TPDE into `rustc`! This started as a thrown-together out-of-tree prototype last December, but this fall, the integration has been [accepted](https://goals.rust-lang.org/2026/tpde.html) as an official project goal. This is being worked on by me and Manuel Drehwald ([@ZuseZ4](https://github.com/ZuseZ4) on GitHub), a compiler team member who also leads the autodiff and offload projects. I’m doing much of the implementation work, with Manuel as a (fantastic) mentor and reviewer.

The nightly compiler already has a `-Zllvm-tpde` option that lets you opt into using TPDE instead of LLVM, and can compile almost anything that the LLVM backend can compile. It currently requires you to compile `rustc` from source and [tweak some bootstrap options](https://rustc-dev-guide.rust-lang.org/tpde/internals.html). With this integration, any module with IR that’s unsupported by TPDE will transparently fall back to compiling with LLVM. Some things are more loudly unsupported; for example, it will error if you try to use LTO, or print a warning if you use a high optimization level, since runtime performance will be much less optimized than with LLVM, and the IR emitted by `rustc` is more likely to use features TPDE doesn’t support.

So, is it as fast as you were promised? That depends where you look. Each of the bars in the image shows how long it takes for one “codegen unit” (CGU) to be compiled by the backend. I challenge you to spot the LLVM fallback…

![Graph of TPDE compilation units with one LLVM fallback](https://technop.org/blog/tpde/cgus.png#center)

Based on this graph, things seem fantastic. Other data would seem to support that conclusion, too: according to the flamegraph of the compiler when building `libwild`, the total fraction of work spent in codegen goes from 24% with LLVM to 1.2% with TPDE.

#### LLVM Flamegraph

![Flamegraph with LLVM](https://technop.org/blog/tpde/flamegraph-llvm.png#center)

#### TPDE Flamegraph

![Flamegraph with TPDE](https://technop.org/blog/tpde/flamegraph-tpde.png#center)

But alas! All is not well. When looking at the wall times from the same run, the total time spent in codegen is 13.3 seconds with LLVM, but 13.1 seconds with TPDE—a 1.5% difference. Benchmarks on several projects showed the same thing: the difference in compile times between TPDE and LLVM was small enough to be indistinguishable from benchmark noise. Using TPDE did reduce memory consumption by about 20%, so I knew *something* must be happening, but what?

This had me quite perplexed for a few days.

## Making everything faster!

After many confused benchmarks, I realized something important: I’d been looking at the benchmarking data the wrong way. The flamegraph shows how much each timing section contributed to the total amount of work done by the compiler, summed across all threads. This means it doesn’t take overall timing into account, just the timing locally in each phase; given that Rust’s backend is parallel (and has been for years), these are very much not the same thing.

It turns out that what I wanted was the Perfetto trace, which shows a timeline of events across all threads. This was very revealing: it showed that while TPDE is comically fast, that didn’t actually matter. The compiler’s serial frontend generates LLVM IR for each module one at a time, then puts the generated modules in a queue. A “coordinator” takes items from the queue and sends them to worker threads, which run the LLVM (or TPDE) passes. With TPDE, each worker thread would finish its work more quickly, and then the coordinator would just spend longer waiting for the single-threaded frontend to generate more IR and and put it in the work queue.

In this picture, the orange boxes at the top show the main thread doing IR generation, and the small blips below are backend threads working on the IR:

![Perfetto trace where IR generation is the bottleneck](https://technop.org/blog/tpde/perfetto-trace-original.png#center)

### Parallelizing IR generation

So, it was time to parallelize IR generation and get rid of the bottleneck. This was not what I expected to be doing, but it seemed like a cool diversion.

![Optimizing the TPDE backend means optimizing the parallel frontend](https://technop.org/blog/tpde/who-are-you-really.png#center)

Fortunately, much of the groundwork had already been laid by people who have worked on the parallel frontend before me. It is worth noting that the parallel frontend itself was recently enabled by default on nightly, and is seeing an increased push towards stabilization. I tried a few different approaches, and had lots of fun getting it to work:

but with a few suggestions from Manuel, I figured it out eventually ([pull request](https://github.com/rust-lang/rust/pull/166135)). The improvement is remarkable: [according to rustc-perf](https://perf.rust-lang.org/compare.html?start=16311efcb3bef9ac628e6ad905ac532536391e26&end=2d649bb35fc0f04e2f16c3a748c2b142894172e3&stat=wall-time&frontendThreads=4&backend-clif=false&target=aarch64-unknown-linux-gnu%2Cx86_64-unknown-linux-gnu&check=false&clippy=false&doc=false&doc-json=false), this change makes a fresh debug build of Cargo 0.87.1 with 4 frontend threads *and the LLVM backend* 32% faster than on current main, while only increasing memory usage by 7%. Although this is a memory usage regression, people could now just compile with fewer frontend threads and get the same overall compile-time performance and memory usage that they would have gotten prior to this change.

rustc-perf benchmarks the compiler on individual crates, but Cargo build pipelining hides some of the backend speed improvements when compiling a project with dependencies. Since this is what most people will see, I did some local benchmarks on ripgrep[^4]. A debug build across all crates with the LLVM backend becomes 8.9% faster than current main, while a full debug build with TPDE becomes 16.8% faster (so with this change, TPDE is **cumulatively** ~9% faster).

### Other speedups

This gave us inspiration for some other places the compiler could be faster, particularly around parallelism. Manuel proved to be very quick at this part, and opened a number of PRs:

#### [https://github.com/rust-lang/rust/pull/166685](https://github.com/rust-lang/rust/pull/166685): Parallelize symbol distinction check

This is a small refactor, and makes part of the symbol distinction check parallel. When building `cargo` with 4 frontend threads, this stage goes from 1.3 seconds before this PR to 0.45 seconds with it!

#### [https://github.com/rust-lang/rust/pull/166732](https://github.com/rust-lang/rust/pull/166732): Further parallelize monomorphization item collection

When compiling a crate, rustc will collect all items that need to be monomorphized. Currently, this is parallelized at the outermost level (i.e. find all entry points which use items that need to be monomorphized), but not at the innermost level (walking the tree once these outer items have been discovered). This is particularly egregious for binaries, since they typically only have `fn main` as the entry point for collecting mono items.

It speeds up compilation of `ripgrep` by 8-10% with 4 frontend threads.

#### [https://github.com/rust-lang/rust/pull/167038](https://github.com/rust-lang/rust/pull/167038): Rebalance large codegen units

This is split out from a larger parallelism win he’s identified, for which we haven’t yet opened a PR. It changes the inliner settings from “always inline all closures” to “don’t inline obviously massive closures”. The old behaviour resulted in CGUs being really imbalanced in size, which made it a lot harder for our parallel wins to take effect; after all, it helps less if you run a bunch of small CGUs in parallel, and then wait serially on the work for one large CGU. It decreases the wall time when compiling the ripgrep binary by 9% with 4 frontend threads (rustc-perf’s parallel benchmarking story isn’t fantastic right now, so we basically only see these wins on ripgrep and cargo).

#### [https://github.com/rust-lang/rust/pull/166961](https://github.com/rust-lang/rust/pull/166961): Backend thread pool for LLVM work

This one is mine, and it switches to a thread pool for backend worker threads, rather than spawning a new thread every time. The instruction count and wall time results tentatively look good, but it still needs some ironing out to decrease the extra memory usage and fix the cycles/wall time regressions.

Finally, while it’s not in rustc itself, I also worked with the TPDE maintainers to add support for more LLVM IR features, which decreases how often the compiler needs to fall back to LLVM[^5].

### Benchmarks across all changes

The parallel IR generation is by far the biggest individual win, but all of them together add up to some very good results. Here’s what I get on a clean debug build of ripgrep with [#166135](https://github.com/rust-lang/rust/pull/166135), [#166732](https://github.com/rust-lang/rust/pull/166732), [#166685](https://github.com/rust-lang/rust/pull/166685), and [#167038](https://github.com/rust-lang/rust/pull/167038) combined:

```
Benchmark 1: <current main, LLVM>
                mean     ±       σ          min     …     max
  Wall Time    6.999 s   ±   0.097 s      6.834 s   …   7.169 s
  Memory       495.3 MiB ±     2.7 MiB    491.2 MiB …   500.1 MiB

Benchmark 2: <our improvements, LLVM>
                mean     ±       σ          min     …     max
  Wall Time    5.739 s   ±   0.148 s      5.485 s   …   5.924 s            -18.0%
  Memory       550.7 MiB ±     5.5 MiB    542.5 MiB …   558.8 MiB          +11.2%

Benchmark 3: <our improvements, TPDE>
                mean     ±       σ          min     …     max
  Wall Time    5.226 s   ±   0.140 s      5.008 s   …   5.418 s            -25.3%
  Memory       445.9 MiB ±     3.3 MiB    441.9 MiB …   451.3 MiB          -10.0%
```

so it seems we *do* get the speedups we were promised!

## What’s next?

I’m very excited that we have this integration, that it’s already showing such promising speedups, and that the project is contributing positively to parts of the compiler performance effort that seem unrelated to TPDE. With that being said, we still need to draw the rest of the owl. A non-exhaustive list of the remaining work is:

- Many of the PRs linked above are still waiting to go through review.
- There are plenty of other optimizations left for the TPDE backend, both in terms of compile-time and runtime performance.
- There are some LLVM IR features (ex. a 128-bit switch) that remain unimplemented in TPDE. Adding them would decrease the fallback rate and hence speed up compilation.
- The TPDE maintainers have expressed openness to supporting macOS, and I’d be happy to do the implementation work.
- Set up abi-cafe to catch any subtle mismatches between TPDE and the LLVM ABI it seeks to implement.
- Distribute TPDE as a Rustup component so that users don’t have to build the compiler from source.

### Funding

Unfortunately, Canadian university tuition is expensive, so this project goal comes with a funding ask of ~14000 CAD / ~9000 EUR / 10000 USD to enable faster and more substantial progress. Some of that amount will go to the Rust Foundation for general maintenance. If your organization would be interested in sponsoring this work, please contact the [Rust funding team](https://rust-lang.org/governance/teams/launching-pad/#team-funding), me at the email address posted elsewhere on this website, or Manuel through the email address on his GitHub profile! Any of us would love to discuss this further with you.

### Please ask questions!

I hope you found this as interesting as I do! If you have any questions, please reach out to me at the email address posted elsewhere on this website, and I would be happy to answer them 😊.

Thanks for reading!

[^1]: We also have Cranelift and GCC, but they don’t support the same features as the LLVM backend and are unlikely to ever displace it as the source of truth.

[^2]: This is not entirely fair. The LLVM developers have been working to improve compile times, and just recently, the update to LLVM 23 brought down compile times by an average of 2.4% across all [rustc-perf benchmarks](https://perf.rust-lang.org/compare.html?start=7218ebe93668f51a94a572b690c433dfdbdc2c3d&end=1b29cfdbee8ee37333f4b24afb936350eb57e705&stat=instructions:u). However, expecting it to improve by an order of magnitude is unrealistic.

[^3]: TPDE might have stood for something in the past, but today, like LLVM, [it’s just a name to refer to the project](https://lobste.rs/s/xtgdzi/making_rustc_faster_with_tpde#c_v3ydoy).

[^4]: Run with 8 frontend threads on a 24-core 5.5GHz Intel i9.

[^5]: The TPDE maintainers have been lovely to work with. They have been prompt in adding features needed by Rust, reviewing my pull requests, and replying to discussions around this integration. If you’re reading this, thank you!

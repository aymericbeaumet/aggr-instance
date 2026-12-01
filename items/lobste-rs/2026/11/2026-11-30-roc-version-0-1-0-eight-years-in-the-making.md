---
title: Roc version 0.1.0, eight years in the making
link: https://rtfeldman.com/roc-0.1.0
source: lobste-rs
published: 2026-11-30T12:52:37Z
updated: 2026-11-30T12:52:37Z
first_seen: 2026-12-01T03:02:15.347658538Z
authors:
- rtfeldman.com by rtfeldman
labels:
- release
summary: Comments
content: extracted
html: 2026-11-30-roc-version-0-1-0-eight-years-in-the-making.html
remote_preview:
  url: https://rtfeldman.com/assets/niclas-ahden.jpg
---

After eight years of development, the [Roc programming language](https://roc-lang.org) has its first numbered release: [version 0.1.0](https://www.roc-lang.org/install/)!

There are too many contributors to thank for all their incredible work on the road to this milestone, but I at least want to mention (in alphabetical order) [Agus Zubiaga](https://github.com/agu-z), [Anthony Bullard](https://github.com/gamebox), [Anton-4](https://github.com/Anton-4), [Aurélien Geron](https://github.com/ageron), [Ayaz Hafiz](https://github.com/ayazhafiz/), [Brendan Hansknecht](https://github.com/bhansconnect), [Brian Carroll](https://github.com/brian-carroll), [Folkert de Vries](https://github.com/folkertdev), [Hannes](https://github.com/hasnep), [Jack Scully](https://github.com/GW-Jack), [Jared Ramirez](https://github.com/jaredramirez), [Jasper Woudenberg](https://github.com/jwoudenberg), [Jelle Teeuwissen](https://github.com/JTeeuwissen), [Josh Warner](https://github.com/joshuawarner32), [JRI98](https://github.com/JRI98), [Luke Boswell](https://github.com/lukewilliamboswell/), [MagicMan](https://github.com/InvisOn), [Niclas Åhdén](https://github.com/niclas-ahden), [Sam Mohr](https://github.com/smores56), [Stephan](https://github.com/stephdin), and [Steve Howell](https://github.com/showell).

Thank you all so much!

## [What is Roc?](https://rtfeldman.com/roc-0.1.0#what-is-roc)

Roc is a programming language with the tagline *fast, friendly, functional*.

It's designed to [build faster than Go](https://rtfeldman.com/roc-0.1.0#fast-feedback-loops) and output programs that [run nearly as fast as Rust](https://rtfeldman.com/fp-vs-c), with [user-friendly tooling](https://www.roc-lang.org/friendly) and a [friendly community](https://www.roc-lang.org/community), plus [security and reliability guarantees](https://rtfeldman.com/fp-vs-c#what-the-performance-gap-buys) you can't find in any mainstream language today. Roc hasn't achieved all of its goals yet (version 0.1 is not 1.0!) but as you'll see, 0.1.0 has a lot.

Roc 0.1.0 compiles to standalone binaries (with hot reloading out-the-box) or to WebAssembly, it combines [Hindley-Milner type inference](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system) with [purity inference](https://rtfeldman.com/roc-0.1.0#purity-inference) and [static dispatch](https://www.roc-lang.org/docs/main/langref/static-dispatch/), and uses a novel system of [platforms and applications](https://www.roc-lang.org/docs/main/langref/platforms/) to let you build on lower-level languages without a [FFI](https://en.wikipedia.org/wiki/Foreign_function_interface) compromising guarantees.

I started designing the language in 2018 with a goal of making an [Elm](https://elm-lang.org/)-inspired experience for "the long tail of use cases." Back then, Elm was focused only on user interfaces, although now with [Acadia](https://acadia.engineering/) its scope has expanded—[check it out](https://elm-lang.org/) if you haven't already! Roc has evolved its own character over time, so although the languages still have much in common, there are some obvious differences too.

I made the first compiler commit in 2019, and [talked about the project publicly in 2020](https://www.youtube.com/watch?v=ZnYa99QoznE&t=4793s). More contributors got involved then, leading to promising early results that I spoke about [at Strange Loop 2021](https://youtu.be/vzfy4EKwG_Y?si=viZ7ANe14Q93ub6r). We incorporated research from the [Koka](https://koka-lang.github.io/koka/doc/index.html) and [Morphic](https://morphic-lang.org/) languages, but hit a major architectural problem along the way, [which I talked about in detail with Ayaz Hafiz in 2024](https://shows.acast.com/software-unscripted/episodes/664fde448c77cc0013b3338a). This led to a 2025 scratch-rewrite of the compiler, which [we completed earlier in 2026](https://rtfeldman.com/rust-to-zig).

Many details in the language's design changed over those years, yet the types in the [standard library](https://www.roc-lang.org/docs/main/) still look about how they did in my 2018 sketches. (One of the reasons for holding off on making a numbered release was to set a clear expectation not to expect stability. Things are much more stable these days!)

There's [more detail about language specifics below](https://rtfeldman.com/roc-0.1.0#more-about-the-language), as well as a [showcase of projects](https://rtfeldman.com/roc-0.1.0#community-showcase) community members have built. But first, some numbers!

## [Fast Programs](https://rtfeldman.com/roc-0.1.0#fast-programs)

One of Roc's goals is to approach the performance of speed-focused languages like Rust and C++, without quite matching it (since Roc does automatic memory management and is stricter about memory safety than Rust, and both of those design choices have runtime performance costs). So how close can Roc get?

Here are some performance benchmarks across four community projects. Each includes a comparison to Rust or C, and all were built with the highest levels of optimization in their respective compilers.

### [roc-deflate](https://rtfeldman.com/roc-0.1.0#roc-deflate)

In [How close can pure FP get to C?](https://rtfeldman.com/fp-vs-c), I compared [Niclas Åhdén](https://roc.zulipchat.com/#user/524503)'s [roc-deflate](https://github.com/niclas-ahden/roc-deflate) with C's libdeflate across 144 compression benchmarks. You can read more about these measurements in that article, but the quick summary is that roc-deflate had a median slowdown (compared to libdeflate) of 2.6% on an M1 MacBook Pro and 8.9% on a Ryzen 3900X. Here's the main chart from that article:

#### [Compression on Silesia corpus](https://rtfeldman.com/roc-0.1.0#chart)

M1 MacBook Pro Ryzen 3900X Ubuntu

MB/s

L1

L2

L3

L4

L5

L6

L7

L8

L9

L10

L11

L12

- `libdeflate`
- `roc-deflate`

Compression Level

MB/s

L1

L2

L3

L4

L5

L6

L7

L8

L9

L10

L11

L12

- `libdeflate`
- `roc-deflate`

Compression Level

### [roc-redis](https://rtfeldman.com/roc-0.1.0#roc-redis)

[Jared Ramirez](https://roc.zulipchat.com/#user/341568) included benchmarks [in the README of his roc-redis package](https://github.com/jaredramirez/roc-redis/tree/cdaa573e0aef5da703bcbb298426e1df35b7bfb6#benchmarks). I plotted them here with Rust's [redis-rs](https://github.com/redis-rs/redis-rs) as the dashed red baseline, and the other libraries' numbers converted to percentages of redis-rs. (Higher is better.)

#### [Redis client throughput](https://rtfeldman.com/roc-0.1.0#redis-client-throughput)

- `roc-redis`
- `go-redis`
- `redis-py`
- `redis-rs`

Throughput vs. redis-rs

0%

10%

20%

30%

40%

50%

60%

70%

80%

90%

100%

`ping_sequential`

`set_get_sequential`

`incr_sequential`

`ping_pipeline`

`mset_mget_sequential`

`hash_roundtrip_sequential`

`set_get_pipeline`

Throughput as a percentage of redis-rs
| Experiment | roc-redis | redis-rs | go-redis | redis-py |
| ---------- | --------- | -------- | -------- | -------- |
| 91.8%      | 100.0%    | 76.0%    | 29.7%    |          |
| 93.5%      | 100.0%    | 79.2%    | 29.8%    |          |
| 92.6%      | 100.0%    | 78.7%    | 32.1%    |          |
| 96.3%      | 100.0%    | 91.8%    | 10.0%    |          |
| 92.7%      | 100.0%    | 81.4%    | 29.8%    |          |
| 94.4%      | 100.0%    | 80.5%    | 29.7%    |          |
| 91.2%      | 100.0%    | 95.8%    | 11.3%    |          |

roc-redis on ping\_sequential

91.8% of redis-rs throughput

go-redis on ping\_sequential

76.0% of redis-rs throughput

redis-py on ping\_sequential

29.7% of redis-rs throughput

roc-redis on set\_get\_sequential

93.5% of redis-rs throughput

go-redis on set\_get\_sequential

79.2% of redis-rs throughput

redis-py on set\_get\_sequential

29.8% of redis-rs throughput

roc-redis on incr\_sequential

92.6% of redis-rs throughput

go-redis on incr\_sequential

78.7% of redis-rs throughput

redis-py on incr\_sequential

32.1% of redis-rs throughput

roc-redis on ping\_pipeline

96.3% of redis-rs throughput

go-redis on ping\_pipeline

91.8% of redis-rs throughput

redis-py on ping\_pipeline

10.0% of redis-rs throughput

roc-redis on mset\_mget\_sequential

92.7% of redis-rs throughput

go-redis on mset\_mget\_sequential

81.4% of redis-rs throughput

redis-py on mset\_mget\_sequential

29.8% of redis-rs throughput

roc-redis on hash\_roundtrip\_sequential

94.4% of redis-rs throughput

go-redis on hash\_roundtrip\_sequential

80.5% of redis-rs throughput

redis-py on hash\_roundtrip\_sequential

29.7% of redis-rs throughput

roc-redis on set\_get\_pipeline

91.2% of redis-rs throughput

go-redis on set\_get\_pipeline

95.8% of redis-rs throughput

redis-py on set\_get\_pipeline

11.3% of redis-rs throughput

### [roc-regex](https://rtfeldman.com/roc-0.1.0#roc-regex)

[Karl](https://roc.zulipchat.com/#user/705503)'s [roc-regex](https://github.com/grayrest/roc-regex) technically benchmarks faster than the popular [`regex` Rust crate](https://crates.io/crates/regex), but it's not an apples-to-apples comparison. Karl used a matching algorithm based on [RE#](https://github.com/ieviev/resharp-dotnet), which differs from how `regex` is implemented in ways that favor the RE# algorithm on these particular inputs. Still, both packages get identical answers across all inputs in [this benchmark](https://github.com/grayrest/roc-regex/blob/53f50e13a6abd23ee0dd34cf335047e060f7862e/PERFORMANCE.md). (Lower is better.)

#### [Regular expression matching](https://rtfeldman.com/roc-0.1.0#regular-expression-matching)

- `roc-regex`
- `regex` crate

Matching time vs. `regex` crate

0%

20%

40%

60%

80%

100%

120%

`Holmes`

`Moriarty`

8-name alternation

`[A-Za-z]+`

`[0-9]{2,4}`

`\bthe\b`

`\w+\s+\w+`

`(\w+)@(\w+)`

`\p{L}+`

`.*Holmes`

roc-regex matching Holmes

26.54 μs (96% of regex)

(minimum across five runs)

roc-regex matching Moriarty

9.69 μs (98% of regex)

(minimum across five runs)

roc-regex matching 8-name alternation

411.99 μs (97% of regex)

(minimum across five runs)

roc-regex matching \[A-Za-z\]+

1,041.30 μs (47% of regex)

(minimum across five runs)

roc-regex matching \[0-9\]{2,4}

58.83 μs (55% of regex)

(minimum across five runs)

roc-regex matching \\bthe\\b

175.63 μs (93% of regex)

(minimum across five runs)

roc-regex matching \\w+\\s+\\w+

1,093.57 μs (71% of regex)

(minimum across five runs)

roc-regex matching (\\w+)@(\\w+)

62.63 μs (91% of regex)

(minimum across five runs)

roc-regex matching \\p{L}+

1,260.14 μs (61% of regex)

(minimum across five runs)

roc-regex matching .\*Holmes

238.12 μs (37% of regex)

(minimum across five runs)

### [roux webserver](https://rtfeldman.com/roc-0.1.0#roux-webserver)

[Zak Kohler](https://roc.zulipchat.com/#user/1190255) built [roux](https://github.com/Eldhus/roux) on top of his Zig webserver, [fourneau](https://github.com/Eldhus/fourneau). He benchmarked it against Rust's popular [`axum` crate](https://docs.rs/axum/latest/axum/) as well as a vanilla Go webserver. This chart uses his [November 28 benchmarks](https://fourneau.y2kbugger.com/data/classes/2026-11-28T100029Z-cloud/premium-4.json), and his [Drag Race Page](https://fourneau.y2kbugger.com/?class=premium-4&protocol=tls) updates nightly with fresh measurements using the latest roux and fourneau. (Higher is better.)

#### [HTTP server throughput](https://rtfeldman.com/roc-0.1.0#http-server-throughput)

- `roux`
- `fourneau-zig`
- `go`
- `axum`

Throughput vs. `axum`

0%

25%

50%

75%

100%

125%

150%

175%

Echo 4 KiB Connection churn SSE ([Datastar](https://data-star.dev/)) Plaintext Plaintext (h2c) Templates

axum · Echo 4 KiB

77,950 req/s (100%)

(best of three runs)

fourneau-zig · Echo 4 KiB

74,510 req/s (96% of axum)

(best of three runs)

go · Echo 4 KiB

45,396 req/s (58% of axum)

(best of three runs)

roux · Echo 4 KiB

77,576 req/s (100% of axum)

(best of three runs)

axum · Connection churn

14,730 req/s (100%)

(best of three runs)

fourneau-zig · Connection churn

14,550 req/s (99% of axum)

(best of three runs)

go · Connection churn

7,458 req/s (51% of axum)

(best of three runs)

roux · Connection churn

14,621 req/s (99% of axum)

(best of three runs)

axum · SSE (Datastar)

99,010 req/s (100%)

(best of three runs)

fourneau-zig · SSE (Datastar)

136,931 req/s (138% of axum)

(best of three runs)

go · SSE (Datastar)

19,736 req/s (20% of axum)

(best of three runs)

roux · SSE (Datastar)

139,933 req/s (141% of axum)

(best of three runs)

axum · Plaintext

236,522 req/s (100%)

(best of three runs)

fourneau-zig · Plaintext

354,305 req/s (150% of axum)

(best of three runs)

go · Plaintext

69,886 req/s (30% of axum)

(best of three runs)

roux · Plaintext

361,682 req/s (153% of axum)

(best of three runs)

axum · Plaintext (h2c)

244,087 req/s (100%)

(best of three runs)

fourneau-zig · Plaintext (h2c)

383,439 req/s (157% of axum)

(best of three runs)

go · Plaintext (h2c)

74,426 req/s (30% of axum)

(best of three runs)

roux · Plaintext (h2c)

391,028 req/s (160% of axum)

(best of three runs)

axum · Templates

38,710 req/s (100%)

(best of three runs)

fourneau-zig · Templates

63,443 req/s (164% of axum)

(best of three runs)

go · Templates

1,875 req/s (5% of axum)

(best of three runs)

roux · Templates

49,569 req/s (128% of axum)

(best of three runs)

## [Fast Feedback Loops](https://rtfeldman.com/roc-0.1.0#fast-feedback-loops)

Roc is designed not only to run fast, but also to provide fast feedback loops.

Instead of sharing laboratory benchmarks on build times, I decided to [ask the community](https://roc.zulipchat.com/#narrow/channel/304902-show-and-tell/topic/community.20showcase.20in.200.2E1.2E0.20blog.20post/with/642730743) what projects of theirs I could share in this post. Some posted their own build times, and others I measured on my own machine. (A few of the projects were commercial and proprietary, so I don't have access to the code.)

> **Terminology note:** a "cold" build has no on-disk cache yet, a "warm" build has been built once before (and so benefits from the cache), "root changed" means a rebuild after only the root module changed (meaning every other module can be loaded from cache; this is almost the best-case scenario for caching), and "import changed" means a rebuild after a heavily-imported module changed, which would invalidate a bunch of cached modules and bring the overall build time closer to the cold build time.

`roc check` does type-checking and [compile-time evaluation](https://www.roc-lang.org/docs/main/langref/compile-time/) and reports errors, `roc build --opt=dev` does everything `roc check` does, and then also outputs a binary (a development build without optimizations, because of `--opt=dev`), and `roc test` runs tests as well.

Here are the results:

### [`roc check` on real-world code bases](https://rtfeldman.com/roc-0.1.0#feedback-check)

- Cold
- Warm
- Root changed
- Import changed

`roc check` wall time

0

200 ms

400 ms

600 ms

800 ms

1 s

0

10k

20k

30k

40k

50k

60k

70k

Lines of code including dependencies

lukewilliamboswell/roc-graph-layout · cold

874 ms · 66,168 lines

(median across five runs)

roxum/ddd · cold

560 ms · 11,896 lines

(median across three runs)

roxum/middleware · cold

530 ms · 10,501 lines

(median across three runs)

grayrest/roc-regex · cold

509 ms · 17,408 lines

(median across five runs)

lukewilliamboswell/roc-font · cold

489 ms · 29,118 lines

(median across five runs)

roxum/hello · cold

470 ms · 10,159 lines

(median across three runs)

lukewilliamboswell/weaver · cold

399 ms · 15,470 lines

(median across five runs)

lukewilliamboswell/roc-ray · cold

398 ms · 18,856 lines

(median across five runs)

showell/roc-apps · cold

344 ms · 4,371 lines

(median across five runs)

showell/roc-markdown · cold

329 ms · 6,241 lines

(median across five runs)

lukewilliamboswell/plume · cold

319 ms · 12,951 lines

(median across five runs)

lukewilliamboswell/roc-automation · cold

294 ms · 9,239 lines

(median across five runs)

lukewilliamboswell/roc-time · cold

249 ms · 13,822 lines

(median across five runs)

grayrest/roc-regex · import changed

218 ms · 17,408 lines

(median across five runs)

grayrest/roc-regex · root changed

201 ms · 17,408 lines

(median across five runs)

lukewilliamboswell/roc-font · import changed

185 ms · 29,118 lines

(median across five runs)

lukewilliamboswell/roc-time · import changed

88.1 ms · 13,822 lines

(median across five runs)

showell/roc-markdown · import changed

83.7 ms · 6,241 lines

(median across five runs)

showell/roc-apps · import changed

81.6 ms · 4,371 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · import changed

79.3 ms · 66,168 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · root changed

62.3 ms · 66,168 lines

(median across five runs)

lukewilliamboswell/plume · import changed

61 ms · 12,951 lines

(median across five runs)

lukewilliamboswell/weaver · import changed

59.7 ms · 15,470 lines

(median across five runs)

showell/roc-apps · root changed

52.5 ms · 4,371 lines

(median across five runs)

lukewilliamboswell/roc-font · root changed

48.5 ms · 29,118 lines

(median across five runs)

rocco/widgets · cold

46 ms · 3,740 lines

(median across three runs)

rocco/pong · cold

41 ms · 3,583 lines

(median across three runs)

lukewilliamboswell/weaver · root changed

30.6 ms · 15,470 lines

(median across five runs)

rocco/primitives · cold

30 ms · 2,134 lines

(median across three runs)

lukewilliamboswell/roc-ray · root changed

28.6 ms · 18,856 lines

(median across five runs)

lukewilliamboswell/roc-automation · root changed

26.9 ms · 9,239 lines

(median across five runs)

lukewilliamboswell/roc-time · root changed

23.8 ms · 13,822 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · warm

20.8 ms · 66,168 lines

(median across five runs)

lukewilliamboswell/plume · root changed

18.9 ms · 12,951 lines

(median across five runs)

lukewilliamboswell/roc-font · warm

12.2 ms · 29,118 lines

(median across five runs)

ageron/roclet · cold

10.8 ms · 29 lines

(median across five runs)

lukewilliamboswell/plume · warm

10.2 ms · 12,951 lines

(median across five runs)

lukewilliamboswell/weaver · warm

9.9 ms · 15,470 lines

(median across five runs)

lukewilliamboswell/roc-ray · warm

9.9 ms · 18,856 lines

(median across five runs)

ageron/roclet · root changed

9.7 ms · 29 lines

(median across five runs)

lukewilliamboswell/roc-time · warm

9.7 ms · 13,822 lines

(median across five runs)

grayrest/roc-regex · warm

9.5 ms · 17,408 lines

(median across five runs)

showell/roc-markdown · root changed

8.6 ms · 6,241 lines

(median across five runs)

lukewilliamboswell/roc-automation · warm

8.3 ms · 9,239 lines

(median across five runs)

lukewilliamboswell/roc-platform-template-zig · cold

7.6 ms · 106 lines

(median across five runs)

showell/roc-markdown · warm

6.5 ms · 6,241 lines

(median across five runs)

showell/roc-apps · warm

6.3 ms · 4,371 lines

(median across five runs)

lukewilliamboswell/roc-platform-template-zig · root changed

5.7 ms · 106 lines

(median across five runs)

ageron/roclet · warm

4.4 ms · 29 lines

(median across five runs)

lukewilliamboswell/roc-platform-template-zig · warm

4.4 ms · 106 lines

(median across five runs)

### [`roc build --opt=dev` on real-world code bases](https://rtfeldman.com/roc-0.1.0#feedback-build)

- Cold
- Warm
- Root changed
- Import changed

`roc build --opt=dev` wall time

0

200 ms

400 ms

600 ms

800 ms

1 s

0

10k

20k

30k

40k

50k

60k

70k

Lines of code including dependencies

lukewilliamboswell/roc-graph-layout · cold

985 ms · 66,168 lines

(median across five runs)

roxum/ddd · cold

640 ms · 11,896 lines

(median across three runs)

roxum/middleware · cold

590 ms · 10,501 lines

(median across three runs)

lukewilliamboswell/roc-font · cold

559 ms · 29,118 lines

(median across five runs)

roxum/hello · cold

530 ms · 10,159 lines

(median across three runs)

grayrest/roc-regex · cold

527 ms · 17,408 lines

(median across five runs)

lukewilliamboswell/weaver · cold

441 ms · 15,470 lines

(median across five runs)

lukewilliamboswell/roc-automation · cold

334 ms · 9,239 lines

(median across five runs)

lukewilliamboswell/plume · cold

332 ms · 12,951 lines

(median across five runs)

lukewilliamboswell/roc-time · cold

271 ms · 13,822 lines

(median across five runs)

grayrest/roc-regex · import changed

226 ms · 17,408 lines

(median across five runs)

grayrest/roc-regex · root changed

207 ms · 17,408 lines

(median across five runs)

lukewilliamboswell/roc-font · import changed

204 ms · 29,118 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · import changed

115 ms · 66,168 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · root changed

98.6 ms · 66,168 lines

(median across five runs)

lukewilliamboswell/roc-time · import changed

94.8 ms · 13,822 lines

(median across five runs)

lukewilliamboswell/roc-automation · root changed

86.2 ms · 9,239 lines

(median across five runs)

rocco/widgets · cold

86 ms · 3,740 lines

(median across three runs)

lukewilliamboswell/weaver · import changed

84.6 ms · 15,470 lines

(median across five runs)

lukewilliamboswell/roc-font · root changed

81.4 ms · 29,118 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · warm

80.1 ms · 66,168 lines

(median across five runs)

rocco/pong · cold

73 ms · 3,583 lines

(median across three runs)

lukewilliamboswell/weaver · root changed

63.4 ms · 15,470 lines

(median across five runs)

lukewilliamboswell/plume · import changed

58.1 ms · 12,951 lines

(median across five runs)

rocco/primitives · cold

56 ms · 2,134 lines

(median across three runs)

lukewilliamboswell/roc-font · warm

55.7 ms · 29,118 lines

(median across five runs)

lukewilliamboswell/plume · root changed

38.3 ms · 12,951 lines

(median across five runs)

lukewilliamboswell/roc-time · root changed

26.9 ms · 13,822 lines

(median across five runs)

lukewilliamboswell/weaver · warm

21.5 ms · 15,470 lines

(median across five runs)

lukewilliamboswell/roc-time · warm

18 ms · 13,822 lines

(median across five runs)

grayrest/roc-regex · warm

17.8 ms · 17,408 lines

(median across five runs)

lukewilliamboswell/plume · warm

16.9 ms · 12,951 lines

(median across five runs)

lukewilliamboswell/roc-automation · warm

16.3 ms · 9,239 lines

(median across five runs)

ageron/roclet · cold

14.2 ms · 29 lines

(median across five runs)

ageron/roclet · root changed

13.4 ms · 29 lines

(median across five runs)

ageron/roclet · warm

8.5 ms · 29 lines

(median across five runs)

### [`roc test` on real-world code bases](https://rtfeldman.com/roc-0.1.0#feedback-test)

- Cold
- Warm
- Root changed
- Import changed

`roc test` wall time

0

500 ms

1 s

1.5 s

2 s

2.5 s

0

10k

20k

30k

40k

50k

60k

Lines of code including dependencies

lukewilliamboswell/roc-blueprint · cold

2.242 s · 14,460 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · cold

1.8 s · 57,088 lines

(median across five runs)

lukewilliamboswell/roc-blueprint · import changed

1.744 s · 14,460 lines

(median across five runs)

grayrest/roc-markdown · cold

1.621 s · 8,649 lines

(median across five runs)

lukewilliamboswell/roc-font · cold

1.621 s · 19,995 lines

(median across five runs)

grayrest/roc-markdown · import changed

1.608 s · 8,649 lines

(median across five runs)

grayrest/roc-markdown · root changed

1.567 s · 8,649 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · import changed

700 ms · 57,088 lines

(median across five runs)

roxum/ddd · cold

700 ms · 11,896 lines

(median across three runs)

roxum/middleware · cold

650 ms · 10,501 lines

(median across three runs)

roxum/hello · cold

620 ms · 10,159 lines

(median across three runs)

lukewilliamboswell/roc-time · cold

580 ms · 19,374 lines

(median across five runs)

lukewilliamboswell/weaver · cold

457 ms · 7,190 lines

(median across five runs)

lukewilliamboswell/roc-ray · cold

432 ms · 18,856 lines

(median across five runs)

showell/roc-markdown · cold

366 ms · 6,241 lines

(median across five runs)

grayrest/roc-regex · cold

261 ms · 9,076 lines

(median across five runs)

lukewilliamboswell/roc-font · import changed

198 ms · 19,995 lines

(median across five runs)

grayrest/roc-regex · import changed

147 ms · 9,076 lines

(median across five runs)

lukewilliamboswell/plume · cold

132 ms · 3,838 lines

(median across five runs)

showell/roc-apps · cold

115 ms · 2,869 lines

(median across five runs)

lukewilliamboswell/roc-time · import changed

110 ms · 19,374 lines

(median across five runs)

showell/roc-markdown · import changed

83.7 ms · 6,241 lines

(median across five runs)

lukewilliamboswell/weaver · import changed

65.6 ms · 7,190 lines

(median across five runs)

rocco/widgets · cold

65 ms · 3,740 lines

(median across three runs)

lukewilliamboswell/plume · import changed

56 ms · 3,838 lines

(median across five runs)

rocco/pong · cold

56 ms · 3,583 lines

(median across three runs)

showell/roc-apps · import changed

51.7 ms · 2,869 lines

(median across five runs)

rocco/primitives · cold

42 ms · 2,134 lines

(median across three runs)

lukewilliamboswell/roc-ray · root changed

41.2 ms · 18,856 lines

(median across five runs)

lyceum-quest/study · cold

27.6 ms · 348 lines

(median across five runs)

showell/roc-apps · root changed

26 ms · 2,869 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · root changed

22.6 ms · 57,088 lines

(median across five runs)

lukewilliamboswell/roc-graph-layout · warm

19.3 ms · 57,088 lines

(median across five runs)

lukewilliamboswell/roc-platform-template-zig · cold

14.9 ms · 139 lines

(median across five runs)

ageron/roclet-display · import changed

14.4 ms · 101 lines

(median across five runs)

ageron/roclet-display · cold

14.3 ms · 101 lines

(median across five runs)

lukewilliamboswell/roc-time · root changed

13.7 ms · 19,374 lines

(median across five runs)

lukewilliamboswell/roc-time · warm

13 ms · 19,374 lines

(median across five runs)

lukewilliamboswell/roc-font · root changed

12.9 ms · 19,995 lines

(median across five runs)

lukewilliamboswell/roc-platform-template-zig · root changed

12.2 ms · 139 lines

(median across five runs)

lukewilliamboswell/roc-font · warm

11.1 ms · 19,995 lines

(median across five runs)

lukewilliamboswell/roc-ray · warm

10.9 ms · 18,856 lines

(median across five runs)

ageron/roclet · root changed

10 ms · 29 lines

(median across five runs)

ageron/roclet · cold

9.3 ms · 29 lines

(median across five runs)

lukewilliamboswell/roc-blueprint · root changed

9.1 ms · 14,460 lines

(median across five runs)

showell/roc-markdown · root changed

8 ms · 6,241 lines

(median across five runs)

lukewilliamboswell/roc-blueprint · warm

7.8 ms · 14,460 lines

(median across five runs)

showell/roc-markdown · warm

7 ms · 6,241 lines

(median across five runs)

lukewilliamboswell/weaver · root changed

7 ms · 7,190 lines

(median across five runs)

grayrest/roc-regex · root changed

6.9 ms · 9,076 lines

(median across five runs)

lukewilliamboswell/plume · root changed

6.8 ms · 3,838 lines

(median across five runs)

showell/roc-apps · warm

6.5 ms · 2,869 lines

(median across five runs)

lukewilliamboswell/weaver · warm

6.2 ms · 7,190 lines

(median across five runs)

grayrest/roc-regex · warm

6.2 ms · 9,076 lines

(median across five runs)

grayrest/roc-markdown · warm

6 ms · 8,649 lines

(median across five runs)

lukewilliamboswell/plume · warm

5.7 ms · 3,838 lines

(median across five runs)

ageron/roclet-display · root changed

4.8 ms · 101 lines

(median across five runs)

lyceum-quest/study · root changed

4.8 ms · 348 lines

(median across five runs)

lukewilliamboswell/roc-platform-template-zig · warm

4.4 ms · 139 lines

(median across five runs)

ageron/roclet-display · warm

4.1 ms · 101 lines

(median across five runs)

ageron/roclet · warm

3.9 ms · 29 lines

(median across five runs)

lyceum-quest/study · warm

3.9 ms · 348 lines

(median across five runs)

I left one outlier out of these charts because it made the y-axes hard to read: [Rocco's village example](https://github.com/Pixelsprout/rocco-engine/tree/88ac6c234b2577778dc93d87027da43afdc58255/examples/village). Its cold-run median build times on an M5 MacBook Pro were 1s for `roc check`, 3.5s for `roc build --opt=dev`, and 7.5s for `roc test`. The example wasn't significantly bigger than the other code bases, but it contained a huge literal which revealed a pathological edge case in the compiler. A fix for that edge case should be in the next release after 0.1.0.

Roc is designed to have user-friendly syntax, APIs, and compiler error messages.

### [Syntax Example](https://rtfeldman.com/roc-0.1.0#syntax-example)

Here's what Roc code looks like, adapted from a [sparkline rendering example](https://github.com/grayrest/kite/blob/05bd02ec625708a1323a2c4a32ae8076a16c7bd1/examples/grid-finance/main.roc#L435-L446) in [Kite](https://github.com/grayrest/kite), a Roc GUI platform whose author runs it on an e-ink tablet. (You can read more about Kite [in its community showcase entry](https://rtfeldman.com/roc-0.1.0#kite-showcase) below.)

```
spark_cell = |ctx| {
	prices = ctx.row.timeline
	
	up = match (prices.first(), prices.last()) {
		(Ok(first), Ok(last)) => first < last
		(_, _) => True
	}
	
	color = if up { Colors.good } else { Colors.bad }
	
	Sparkline.bars(prices, 100.0, 28.0, color)
		|> View.style(St.width(Grow).height(Fixed(28)))
}
```

### [Error Messages](https://rtfeldman.com/roc-0.1.0#error-messages)

Here's the error message you get if you change `True` to `1` in this example:

✗ type mismatch main.roc:11:13

```
This number is being used where a non-number type is needed.

(_, _) => 1
          ^

Other code expects this to have the type:

    Bool
```

Roc is directly descended from [Elm](https://elm-lang.org/), whose compiler is legendary for [its friendly error messages](https://elm-lang.org/news/another-step-towards-elm-v1), and Roc's goal is to follow in its footsteps.

### [Purity Inference](https://rtfeldman.com/roc-0.1.0#purity-inference)

A concise example of Roc's user-friendliness is this snippet:

```
if File.exists!(path)
```

Just by looking at this code, I can tell you that `File.exists!` is not a pure function; it performs side effects. That's because Roc's type system gives different types to [pure functions](https://www.roc-lang.org/docs/main/langref/functions/#pure-functions) and [effectful functions](https://www.roc-lang.org/docs/main/langref/functions/#effectful-functions), and the compiler enforces the naming convention that effectful functions' names must end in `!`.

I can also tell that this conditional is inside an effectful function. That's because effectful functions may only be called from other effectful functions (pure functions can be called anywhere), which the compiler infers and enforces. This simple system reliably tells you which parts of your code base are pure (usually most, in real-world Roc code bases), and exactly where the effects are, while keeping function calls as straightforward as they are in mainstream languages.

### [Compile-Time Evaluation](https://rtfeldman.com/roc-0.1.0#compile-time-evaluation)

Pure functions are also evaluated at compile time when possible (that is, when they depend on no runtime inputs), and this happens before exhaustiveness checking. That means this [roc-regex](https://github.com/grayrest/roc-regex) snippet will execute `Regex.compile` when you are compiling your Roc program:

```
Ok(my_regex) = Regex.compile(".*Holmes.*&.*Watson.*")
```

If your regex string contains a syntax error, `Regex.compile` will return an `Err` during compile-time evaluation, making the `Ok` pattern-match fail before your program even runs. Even `roc check` will report an error for this! These functions are safe to evaluate at compile time because the compiler knows they're pure.

### [Friendly People](https://rtfeldman.com/roc-0.1.0#friendly-people)

The Roc community is also full of friendly people who hang out in [Roc Zulip](https://roc.zulipchat.com). Come [say hi in the #introductions channel](https://roc.zulipchat.com/#narrow/stream/387892-1-Introductions/topic/introductions)!

When I asked for community projects to share in the 0.1.0 announcement post, [I got way too many responses to put here](https://roc.zulipchat.com/#narrow/channel/304902-show-and-tell/topic/community.20showcase.20in.200.2E1.2E0.20blog.20post/with/642730743), so I left some out and limited these to one project per author. Below each featured project, you can find links to other projects that community member has made.

Roc is designed to be useful in a variety of use cases, and these projects demonstrate a wide range of them: [a full-stack Web framework](https://rtfeldman.com/roc-0.1.0#joy-web-framework), [native macOS and Windows app frameworks based on reactive signals](https://rtfeldman.com/roc-0.1.0#roc-native-macos-roc-native-windows), [a 3D game engine](https://rtfeldman.com/roc-0.1.0#rocco), [a reactive notebook](https://rtfeldman.com/roc-0.1.0#roclet), [a neural-network library](https://rtfeldman.com/roc-0.1.0#rocrograd), [a native GUI platform running apps on an e-ink tablet](https://rtfeldman.com/roc-0.1.0#kite), [a chat client](https://rtfeldman.com/roc-0.1.0#roc-chat), [a Game Boy Advance emulator](https://rtfeldman.com/roc-0.1.0#birbgba), [commercial screenwriting software](https://rtfeldman.com/roc-0.1.0#bliss-writer), [an immediate-mode UI library](https://rtfeldman.com/roc-0.1.0#terrocotta), [a Web framework for hypermedia apps](https://rtfeldman.com/roc-0.1.0#roux), [a bindings generator for Godot and related game engines](https://rtfeldman.com/roc-0.1.0#gdextension-roc), [a CLI for reproducible development environments and machines](https://rtfeldman.com/roc-0.1.0#kai), [a Redis client](https://rtfeldman.com/roc-0.1.0#roc-redis), [an HTTP API and backend server platform](https://rtfeldman.com/roc-0.1.0#roxum), and [a serialization format](https://rtfeldman.com/roc-0.1.0#rvn).

An open-source framework for building full-stack web applications in Roc, with an Elm-style architecture and a WebAssembly frontend. Niclas has been [using Joy in paid production work for 2 years](https://youtu.be/FN2VwXFcM1s?si=F3gTKECxu94Zybzg&t=162).

[![Niclas Åhdén talking about the Joy Web Framework](https://rtfeldman.com/assets/showcase/joy-youtube.jpg)](https://www.youtube.com/watch?v=0XlhqdcMnaw)

Niclas has also published [numerous other open-source Roc packages](https://rtfeldman.com/roc-0.1.0#niclas-ahden), most of which he uses in production.

Platforms for building native macOS and Windows applications in Roc, using pure functions for rendering and reactive signals for state updates without side effects.

[![Build native macOS apps using Roc — Luke Boswell](https://rtfeldman.com/assets/showcase/macos-youtube.jpg)](https://www.youtube.com/watch?v=vGdAUxwQwMo)

Luke uses Roc for internal tooling at work, and has open-sourced [many different packages and platforms](https://rtfeldman.com/roc-0.1.0#luke-boswell).

An experimental 3D game engine for native desktop or WebAssembly games, with game logic written in Roc and engine internals written in [Odin](https://odin-lang.org/). It has [a stylish interactive tour](https://pixelsprout.dev/projects/rocco/tour/01-window/) that you can try in your browser.

[Download the Rocco demo video.](https://rtfeldman.com/assets/showcase/rocco-demo.mp4)

Reactive Roc notebooks that run in a browser (including offline!) with support for exporting notebooks and running the server locally.

[Download the Roclet introduction.](https://rtfeldman.com/assets/showcase/roclet-introduction.mp4) \
Aurélien's introduction to Roclet. [Shared on Zulip](https://roc.zulipchat.com/#narrow/channel/304902-show-and-tell/near/636792191).

Aurélien has also written lots of [Roc's official documentation](https://www.roc-lang.org/docs/main/) and [tutorial](https://www.roc-lang.org/tutorial/), and also created the [Roc Exercism Track](https://exercism.org/tracks/roc). He's also [published a variety of other Roc packages](https://rtfeldman.com/roc-0.1.0#aurelien-geron).

A small neural network package for exploring machine learning, inspired by [micrograd](https://github.com/karpathy/micrograd) and [tinygrad](https://github.com/tinygrad/tinygrad). You can [try it in your browser](https://asteroidb612.github.io/rocrograd/) via [Roclet](https://rtfeldman.com/roc-0.1.0#roclet).

A native GUI platform using [The Elm Architecture](https://guide.elm-lang.org/architecture/), [Tailwind](https://tailwindcss.com/)-inspired styles, animation, and rich text. Karl runs it on an e-ink tablet:

Karl has open-sourced [other Roc packages](https://rtfeldman.com/roc-0.1.0#karl) as well.

A privately-deployed chat application featuring topics, direct messages, and Markdown for styling. roc-chat uses Roc for its application logic and a custom [platform](https://www.roc-lang.org/docs/main/langref/platforms/) under the hood written in [Zig](https://ziglang.org).

Steve has also built [games, learning materials, and packages](https://rtfeldman.com/roc-0.1.0#steve-howell) in Roc.

A work-in-progress Game Boy Advance emulator written in Roc. It uses Luke Boswell's [roc-ray](https://github.com/lukewilliamboswell/roc-ray) for graphics, and has not implemented sound yet.

Commercial screenwriting software that uses Roc for screenplay layout, pagination, and other application logic, with a custom Rust [platform](https://www.roc-lang.org/docs/main/langref/platforms/) under the hood for managing I/O and collaborative document state.

An immediate-mode GUI library for Roc native applications and games, with a [Clay](https://github.com/nicbarker/clay)-inspired layout system, a Model-View-Update architecture, and [roc-ray](https://github.com/lukewilliamboswell/roc-ray) rendering. You can see its [interactive tutorial](https://github.com/obust/terrocotta/blob/main/examples/tutorial/README.md) in action here:

[Download the Terrocotta demo.](https://rtfeldman.com/assets/showcase/terrocotta-tutorial.mp4)

A web platform with typed HTML templates, [SQLite](https://www.sqlite.org) queries that are verified at compile time, [server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), and live reload. [Its tutorial](https://github.com/Eldhus/roux-tutor) is a Roux app, and there are [nightly benchmarks](https://fourneau.y2kbugger.com/?class=premium-4&protocol=tls) vs. Go, axum, and others.

Generates Roc bindings for [Godot](https://godotengine.org/), [Redot](https://www.redotengine.org/), and other game engines using [GDExtension](https://docs.godotengine.org/en/4.4/tutorials/scripting/gdextension/index.html), so you can write game logic in Roc for any of these engines.

Scott has also built [other platforms and developer tools](https://rtfeldman.com/roc-0.1.0#scott-campbell) in Roc.

As [the README](https://github.com/thebrandonlucas/kai) explains: "Kai wraps Nix in a friendly frontend"—with an optional [guix plugin](https://github.com/thebrandonlucas/kai#guix) as well.

Brandon has also built [Ancient Greek learning tools](https://rtfeldman.com/roc-0.1.0#blu) in Roc.

A binary-safe Redis client that can be used from different Roc platforms. Jared isn't aware of anyone using it in the wild yet.

#### [Redis client throughput (higher is better)](https://rtfeldman.com/roc-0.1.0#redis-client-throughput-higher-is-better)

- `roc-redis`
- `go-redis`
- `redis-py`
- `redis-rs`

Throughput vs. redis-rs

0%

10%

20%

30%

40%

50%

60%

70%

80%

90%

100%

`ping_sequential`

`set_get_sequential`

`incr_sequential`

`ping_pipeline`

`mset_mget_sequential`

`hash_roundtrip_sequential`

`set_get_pipeline`

Throughput as a percentage of redis-rs
| Experiment | roc-redis | redis-rs | go-redis | redis-py |
| ---------- | --------- | -------- | -------- | -------- |
| 91.8%      | 100.0%    | 76.0%    | 29.7%    |          |
| 93.5%      | 100.0%    | 79.2%    | 29.8%    |          |
| 92.6%      | 100.0%    | 78.7%    | 32.1%    |          |
| 96.3%      | 100.0%    | 91.8%    | 10.0%    |          |
| 92.7%      | 100.0%    | 81.4%    | 29.8%    |          |
| 94.4%      | 100.0%    | 80.5%    | 29.7%    |          |
| 91.2%      | 100.0%    | 95.8%    | 11.3%    |          |

roc-redis on ping\_sequential

91.8% of redis-rs throughput

go-redis on ping\_sequential

76.0% of redis-rs throughput

redis-py on ping\_sequential

29.7% of redis-rs throughput

roc-redis on set\_get\_sequential

93.5% of redis-rs throughput

go-redis on set\_get\_sequential

79.2% of redis-rs throughput

redis-py on set\_get\_sequential

29.8% of redis-rs throughput

roc-redis on incr\_sequential

92.6% of redis-rs throughput

go-redis on incr\_sequential

78.7% of redis-rs throughput

redis-py on incr\_sequential

32.1% of redis-rs throughput

roc-redis on ping\_pipeline

96.3% of redis-rs throughput

go-redis on ping\_pipeline

91.8% of redis-rs throughput

redis-py on ping\_pipeline

10.0% of redis-rs throughput

roc-redis on mset\_mget\_sequential

92.7% of redis-rs throughput

go-redis on mset\_mget\_sequential

81.4% of redis-rs throughput

redis-py on mset\_mget\_sequential

29.8% of redis-rs throughput

roc-redis on hash\_roundtrip\_sequential

94.4% of redis-rs throughput

go-redis on hash\_roundtrip\_sequential

80.5% of redis-rs throughput

redis-py on hash\_roundtrip\_sequential

29.7% of redis-rs throughput

roc-redis on set\_get\_pipeline

91.2% of redis-rs throughput

go-redis on set\_get\_pipeline

95.8% of redis-rs throughput

redis-py on set\_get\_pipeline

11.3% of redis-rs throughput

A webserver platform with typed handlers, tags, and staged middleware. Here's how [Roxum benchmarks](https://github.com/KouYuume/roxum/blob/bc4b5059d68b0e72798be0a7d7838543425fca82/docs/performance.md) against Rust's `axum` crate:

#### [HTTP throughput with Roxum](https://rtfeldman.com/roc-0.1.0#http-throughput-with-roxum)

- `roxum`
- `axum`

Throughput vs. axum

0%

20%

40%

60%

80%

100%

120%

Plaintext

Pre-encoded JSON

Routing (100 routes)

Keep-alive-heavy

1,000 connections

Roxum on plaintext

216,198 req/s (82% of axum)

(median across four runs)

Roxum on pre-encoded json

218,086 req/s (83% of axum)

(median across four runs)

Roxum on routing (100 routes)

187,479 req/s (73% of axum)

(median across four runs)

Roxum on keep-alive-heavy

172,320 req/s (96% of axum)

(median across four runs)

Roxum on 1,000 connections

200,752 req/s (76% of axum)

(median across four runs)

Pronounced "raven," short for Roc Value Notation. As [the README](https://git.sr.ht/~jwoudenberg/roc/tree/main/item/rvn/README.md) says:

> Raven is to Roc as JSON is to JavaScript. Any Roc value that does not contain functions is valid Raven.

```
{
	language: "Roc",
	tags: [Fast, Friendly, Functional],
	color: 0x7c38f5, # Hex numbers and comments, too!
}
```

Jasper also created [Gregorian](https://git.sr.ht/~jwoudenberg/roc/tree/main/item/gregorian/README.md), "a small and safe date/time package."

### [Other Packages](https://rtfeldman.com/roc-0.1.0#other-packages)

You can find many more Roc projects at [roc-awesome](https://github.com/lukewilliamboswell/roc-awesome), or right here in this list:

More packages from community members

#### [Niclas Åhdén](https://rtfeldman.com/roc-0.1.0#niclas-ahden)

- [**joy-html**](https://github.com/niclas-ahden/joy-html) provides HTML building blocks for Joy applications.
- [**roc-pg**](https://github.com/niclas-ahden/roc-pg) is a PostgreSQL client with compile-time checking of SQL queries.
- [**roc-deflate**](https://github.com/niclas-ahden/roc-deflate) implements DEFLATE compression in pure Roc.
- [**roc-xlsx**](https://github.com/niclas-ahden/roc-xlsx) generates Excel spreadsheets.
- [**roc-zip**](https://github.com/niclas-ahden/roc-zip) creates and extracts ZIP archives.
- [**roc-playwright**](https://github.com/niclas-ahden/roc-playwright) lets Roc programs automate browsers using Playwright.
- [**roc-spec**](https://github.com/niclas-ahden/roc-spec) runs tests in parallel with isolated test environments.
- [**roc-vcr**](https://github.com/niclas-ahden/roc-vcr) records and replays HTTP interactions for tests.
- [**roc-openapi**](https://github.com/niclas-ahden/roc-openapi) validates HTTP request bodies against OpenAPI specifications.
- [**roc-sendgrid**](https://github.com/niclas-ahden/roc-sendgrid) sends email through SendGrid.
- [**roc-url**](https://github.com/niclas-ahden/roc-url) parses and constructs URLs.
- [**roc-database-url**](https://github.com/niclas-ahden/roc-database-url) parses database connection URLs.
- [**roc-base64**](https://github.com/niclas-ahden/roc-base64) encodes and decodes Base64.
- [**roc-crc32**](https://github.com/niclas-ahden/roc-crc32) calculates CRC32 checksums.
- [**roc-hmac**](https://github.com/niclas-ahden/roc-hmac) implements HMAC authentication codes in pure Roc.
- [**roc-md5**](https://github.com/niclas-ahden/roc-md5) implements MD5 hashing in pure Roc.
- [**roc-scram**](https://github.com/niclas-ahden/roc-scram) implements SCRAM authentication in pure Roc.
- [**roc-prng**](https://github.com/niclas-ahden/roc-prng) provides pseudorandom number generation.
- [**roc-xml**](https://github.com/niclas-ahden/roc-xml) generates XML.
- [**roc-human-readable-file-size**](https://github.com/niclas-ahden/roc-human-readable-file-size) formats file sizes for people to read.
- [**roc-maybe**](https://github.com/niclas-ahden/roc-maybe) provides a type for optional values.
- [**roc-non-zero**](https://github.com/niclas-ahden/roc-non-zero) provides a number type that excludes zero.

#### [Luke Boswell](https://rtfeldman.com/roc-0.1.0#luke-boswell)

- [**roc-ray**](https://lukewilliamboswell.github.io/roc-ray/) is a platform for games and graphics built on raylib, with support for tasks, networking, files, and databases.
- [**roc-gui**](https://github.com/lukewilliamboswell/roc-gui) is an experimental platform for native GUI applications using GPUI.
- [**roc-signals**](https://github.com/lukewilliamboswell/roc-signals) is a signals-based framework for web user interfaces.
- [**plume**](https://github.com/lukewilliamboswell/plume) provides a typed Roc API for interactive Plotly.js charts.
- [**roc-docx**](https://github.com/lukewilliamboswell/roc-docx) reads and writes Word documents compatible with Word, LibreOffice, and Google Docs.
- [**roc-font**](https://github.com/lukewilliamboswell/roc-font) reads OpenType and TrueType fonts and shapes text into positioned glyphs.
- [**roc-graph-layout**](https://github.com/lukewilliamboswell/roc-graph-layout) provides graph layout algorithms and parses and renders Mermaid diagrams.
- [**roc-parser**](https://github.com/lukewilliamboswell/roc-parser) combines parser combinators with ready-made parsers for formats including JSON, YAML, XML, Markdown, AsciiDoc, HTTP, and Roc source.
- [**roc-pdf**](https://github.com/lukewilliamboswell/roc-pdf) generates PDF 2.0 and PDF/A-4 documents in Roc.
- [**roc-time**](https://github.com/lukewilliamboswell/roc-time) handles dates, times, and durations.
- [**weaver**](https://github.com/lukewilliamboswell/weaver) parses command-line arguments with an API inspired by Rust's clap.
- [**basic-ssg**](https://lukewilliamboswell.github.io/basic-ssg/) generates static sites from Markdown and AsciiDoc.
- [**roc-fuzz**](https://github.com/lukewilliamboswell/roc-fuzz) provides fuzzing and property-based testing using libFuzzer, along with tools for observing performance.
- [**Zig platform template**](https://github.com/lukewilliamboswell/roc-platform-template-zig) is a starting point for hosting Roc applications in Zig.
- [**Rust platform template**](https://github.com/lukewilliamboswell/roc-platform-template-rust) is a starting point for hosting Roc applications in Rust.
- [**Go platform template**](https://github.com/lukewilliamboswell/roc-platform-template-go) is a starting point for hosting Roc applications in Go.
- [**embed-roc-in-dotnet**](https://github.com/lukewilliamboswell/embed-roc-in-dotnet) demonstrates embedding Roc in a .NET application.
- [**roc-blueprint**](https://github.com/lukewilliamboswell/roc-blueprint) describes development environments, builds, tasks, and workflows in Roc, with Nix integration.
- [**roc-automation**](https://lukewilliamboswell.github.io/roc-automation/) supplies shared automation and a manual for maintaining Roc packages and platforms.
- [**roc-awesome**](https://github.com/lukewilliamboswell/roc-awesome) collects maintained Roc packages, platforms, tools, and applications from across the community.

#### [Karl](https://rtfeldman.com/roc-0.1.0#karl)

- [**Trantor**](https://github.com/grayrest/trantor) assembles Roc platforms from reusable Rust components.
- [**roc-regex**](https://github.com/grayrest/roc-regex) is a regular expression engine written in Roc.
- [**roc-markdown**](https://github.com/grayrest/roc-markdown) is Karl's CommonMark and GitHub Flavored Markdown parser, a separate project from Steve's library of the same name.

#### [Steve Howell](https://rtfeldman.com/roc-0.1.0#steve-howell)

- [**Safari Walk**](https://roc.lynrummy.com/safari-walk/) is a 3D journey through a savanna at sunset, built with Roc and Rocco and running in browsers with WebGPU support.
- [**A little Roc book**](https://roc.lynrummy.com/tutorial/introduction.html) teaches Roc by walking through the code behind the original 2D Safari Ride.
- [**roc-markdown**](https://github.com/showell/roc-markdown) is Steve's Markdown library, used in his book-building tools and chat application.
- [**BASIC interpreter**](https://roc.lynrummy.com/basic/basic.html) is a browser playground for running BASIC programs with an interpreter written in Roc.
- [**Fast Track**](https://roc.lynrummy.com/fasttrack/) is a browser implementation of the marble-racing board game, with card-driven moves and computer opponents.
- [**Welcome to Roc**](https://roc.lynrummy.com/welcome-to-roc/) is an animated welcome made for the Roc release.

#### [blu](https://rtfeldman.com/roc-0.1.0#blu)

- [**Lyceum Study**](https://study.lyceum.quest/) is a spaced-repetition tool for learning Ancient Greek, being ported to Roc.
- [**Apo**](https://github.com/lyceum-quest/apo) uses language models to generate glosses and prose translations as part of the Lyceum Ancient Greek toolkit.

#### [Aurélien Geron](https://rtfeldman.com/roc-0.1.0#aurelien-geron)

- [**roclet-display**](https://github.com/ageron/roclet-display) adds rich notebook output such as tables, images, charts, and interactive controls.
- [**Exercism's Roc track**](https://exercism.org/tracks/roc) provides coding exercises, tests, and example solutions for learning and practicing Roc.

#### [Jasper Woudenberg](https://rtfeldman.com/roc-0.1.0#jasper-woudenberg)

- [**Gregorian**](https://git.sr.ht/~jwoudenberg/roc/tree/main/item/gregorian/README.md) provides tools for working with dates and times.

#### [Scott Campbell](https://rtfeldman.com/roc-0.1.0#scott-campbell)

- [**goose-roc**](https://github.com/scottc/goose-roc) experiments with hosting Roc applications in Goose, including a console example and a work-in-progress mini-Doom port.
- [**roc-build**](https://github.com/scottc/roc-build) runs build tasks in parallel according to their dependency graph, using a Zig host.
- [**roc-platform-patcher**](https://github.com/scottc/roc-platform-patcher) injects middleware into already-distributed platforms, enabling instrumentation, effect interception, and testing even when a platform's source is unavailable.

## [More about the language](https://rtfeldman.com/roc-0.1.0#more-about-the-language)

Beyond the basics [discussed earlier](https://rtfeldman.com/roc-0.1.0#what-is-roc), here are some more details about Roc as a language. This won't be as comprehensive as [the language reference](https://www.roc-lang.org/docs/main/langref/) or as helpful an introduction to the language as [the tutorial](https://www.roc-lang.org/tutorial/) or [Exercism learning track](https://exercism.org/tracks/roc), but it will give you an overview of what you can find in it.

### [Common Features](https://rtfeldman.com/roc-0.1.0#common-features)

These are some features Roc has that can be found in several other languages.

- Cross-compiling to static binaries out-the-box just like Go, including to Linux with no libc dependency (e.g. for Alpine Linux).
- [Sum types](https://www.roc-lang.org/docs/main/langref/tag-unions/) with [pattern matching](https://www.roc-lang.org/docs/main/langref/pattern-matching/) and [exhaustiveness checks](https://www.roc-lang.org/docs/main/langref/pattern-matching/#exhaustiveness).
  - You don't have to declare them up front; they can be [anonymous and structural](https://www.roc-lang.org/docs/main/langref/tag-unions/#structural-tag-unions). Same with [records](https://www.roc-lang.org/docs/main/langref/records/#structural-records).
- Simple, [sound](https://en.wikipedia.org/wiki/Type_safety#Definitions) type system.
  - No `null` or `any` (or equivalent of either).
  - Type annotations are optional. Roc's type inference is principal and decidable, meaning it always correctly infers the most flexible correct type.
- All expressions that can be evaluated at compile time are evaluated then.
  - This is true even if heap allocations are involved.
- Testing, building, package management, and formatting, are all out-the-box.
- Tests are automatically cached to avoid re-running tests whose outcomes couldn't possibly have changed given that the relevant source code didn't.

### [Uncommon Features](https://rtfeldman.com/roc-0.1.0#uncommon-features)

These are features that are much less common.

- All values are semantically immutable, but Roc's optimizer does [opportunistic mutation](https://www.roc-lang.org/docs/main/langref/expressions/#opportunistic-mutation) behind the scenes to speed up common situations where mutating would not be observable.
- Zero-allocation lambdas (heap allocation, that is)
- Binary algebraic effects ([pure functions](https://www.roc-lang.org/docs/main/langref/functions/#pure-functions) vs. [effectful functions](https://www.roc-lang.org/docs/main/langref/functions/#effectful-functions))
  - Related: [Supply-chain attack resilience for packages](https://www.roc-lang.org/docs/main/langref/packages/#url-packages)
- [Platforms and applications](https://www.roc-lang.org/docs/main/langref/platforms/)
- Shared build and test cache out-the-box
- Inferred [parsers and encoders](https://www.roc-lang.org/docs/main/langref/parsers/)

## [Getting Started](https://rtfeldman.com/roc-0.1.0#getting-started)

If Roc sounds interesting to you, the [official tutorial](https://www.roc-lang.org/tutorial/) is an easy place to start, and the [language reference](https://www.roc-lang.org/docs/main/langref/) can answer questions you encounter in more detail.

In addition to writing much of the official documentation, Aurélien Geron created [Exercism's Roc track](https://exercism.org/tracks/roc) and has built out 139 different exercises in conjunction with other maintainers.

Finally, [Roc Zulip](https://roc.zulipchat.com/) has always been a welcoming place for beginners, and there are plenty of friendly people there who are happy to help you get into the language. Come [say hi in the #introductions channel](https://roc.zulipchat.com/#narrow/stream/387892-1-Introductions/topic/introductions)!

## [Shout-Outs](https://rtfeldman.com/roc-0.1.0#shout-outs)

Before wrapping up, I want to give some final shout-outs to all the people and projects who got Roc to this milestone, including:

- The amazing Roc community! This post would have practically no content without the people who created the wonderful projects above.
- All the contributors, past and present, who helped bring the language to this milestone. Thank you, thank you, thank you!
- The [Elm Programming Language](https://elm-lang.org/), which directly inspired Roc (fun fact: the logo is origami [as an homage to Elm's tangram logo](https://www.roc-lang.org/faq#name-origin)).
- The [Koka](https://koka-lang.github.io/koka/doc/index.html) and [Morphic](https://morphic-lang.org) research languages, without which Roc would not be competitive with fast imperative languages on performance.
- The [Rust Programming Language](https://rust-lang.org/), which is the language Roc's original compiler was written in. It served us well for years, and I'm still happy to use it daily [at work](https://delta.dev/).
- The [Zig Programming Language](https://ziglang.org/), which is the language [Roc's compiler is now written in](https://rtfeldman.com/rust-to-zig). It has continued to be great for us since the rewrite, and I'm still a happy recurring donor to the nonprofit [Zig Software Foundation](https://ziglang.org/zsf).
- [Zed](https://zed.dev/), the editor I used for the entirety of the current code base, at least until I switched to...
- [Delta](https://delta.dev/), which has become my main tool for building software. It's what I use daily to collaborate with [my coworkers](https://zed.dev/team), as well as some Roc contributors.
- And finally, all the people and companies who have [donated](https://roc-lang.org/donate) to the [nonprofit Roc Programming Language Foundation](https://roc-lang.org/foundation). Your donations, whether through [every.org](https://www.every.org/roc-programming-language-foundation?donateTo=roc-programming-language-foundation), [Liberapay](https://liberapay.com/roc_lang), [GitHub Sponsors](https://github.com/sponsors/roc-lang), or [Benevity](https://benevity.com/), have let us pay contributors to improve the language, and we'd love to do more of that! Corporate sponsors are also welcome; [DM me on Zulip](https://roc.zulipchat.com/#narrow/pm-with/281383-user281383) if you'd like to chat about corporate sponsorship.

## [What's Next?](https://rtfeldman.com/roc-0.1.0#what-s-next)

The next release after 0.1.0 will most likely be 0.1.1, with bugfixes and performance improvements based on issues people have already reported on 0.1.0. (It will not take eight years to ship. Most likely sometime in December 2026.) In the meantime, there are automatically-published [nightly releases](https://github.com/roc-lang/nightlies/releases) if you want to try the latest compiler built from the previous day's `main`.

After that, here are some things we're exploring for 2027 and beyond:

- Concurrency primitives in the standard library
- Improved test output, as well as support for simulating effects (and testing real effects) and property-based testing out-the-box
- A built-in debugger (in addition to the DWARF debug info we already emit for third-party debuggers to use)
- Features inspired by theorem provers for additional ways to verify Roc programs
- Improving build times for cold builds and optimized builds. (Minimizing development rebuild times was the priority for 0.1.0, since that's the most common feedback loop.)

It's taken a long time to get this foundation in place, but 0.1.0 is just the beginning for Roc!

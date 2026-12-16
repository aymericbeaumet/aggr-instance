---
title: building a query system
link: https://bal-e.org/speed/krabby/2026/building-a-query-system/
source: lobste-rs
published: 2026-12-15T17:05:19Z
updated: 2026-12-15T17:05:19Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- bal-e.org via mrnossiom
labels:
- compilers
- rust
summary: Comments
content: extracted
html: 2026-12-15-building-a-query-system.html
remote_preview:
  url: https://bal-e.org/speed/krabby/2026/building-a-query-system/make.svg
  alt: A graph representing the makefile, where nodes are files and edges point to their dependencies. The graph is arranged horizontally. To the left is the top-level node foo. It points to two nodes, foo.o and bar.o, which lay in a column in the middle. foo.o points to foo.c and bar.o points to bar.c; bo
---

Krabby’s query system, [Capillary](https://codeberg.org/krabby/capillary/), is coming together! I’m going to explain what Capillary is, why it’s a vital part of Krabby, and how I’ve designed it. [The previous post](https://bal-e.org/speed/krabby/2026/query-system-design/) covered the same topic, but was very low-level and primarily a reference for myself. I hope this post is a more accessible entry to the topic.

## what’s krabby?

In case you’re new here: [Krabby](https://codeberg.org/krabby/krabby/) is an experiment to build a Rust compiler from scratch.

Its premise is that the reference Rust compiler, `rustc`, has been locked into various high-level architectural decisions that hinder its performance. Changing `rustc`’s architecture would involve a prohibitive amount of refactoring, interfere with other work, and create incompatibilities. It’s hard to motivate making these changes (as an investment of contributor time and resources), especially because their benefits can’t be measured upfront.

Krabby aims to be a sandbox for experimenting with high-level architecture. Krabby prioritizes the interface between the high-level components of Rust compilation (e.g. name resolution and type-checking); by learning from `rustc`, it tries to design these interfaces to allow new kinds of mid-level and low-level optimizations.

I’ve been working on Krabby since April 2025, mostly on my own. Over the last few months several people have joined me and it’s been really lovely! Our goal is to move slowly and get things right. The query system has been a large part of that – I’ve spent six months designing and implementing it. Much of that time was spent understanding the mechanics of query systems in depth and finding ways to leverage them for faster Rust compilation. This research has significantly affected the overall architecture I envision for Krabby.

If you’re interested in Krabby, check out [the Codeberg repository](https://codeberg.org/krabby/krabby/) and [our Zulip chat](https://krabby.zulipchat.com/)! New contributors are very welcome, and you don’t need any experience in optimization or compiler architecture to help.

## crash course: query systems

Let me quickly explain what a query system is. You’ve almost certainly used something *like* a query system before – perhaps something that looks like this?

```make
foo: foo.o bar.o
  ld -o $@ $<

foo.o: foo.c
  cc -c -o $@ $<

bar.o: bar.c
  cc -c -o $@ $<
```

![A graph representing the makefile, where nodes are files and edges point to their dependencies. The graph is arranged horizontally. To the left is the top-level node foo. It points to two nodes, foo.o and bar.o, which lay in a column in the middle. foo.o points to foo.c and bar.o points to bar.c; both the .c files lay in a column on the right.](https://bal-e.org/speed/krabby/2026/building-a-query-system/make.svg)

A `Makefile` and the dependency graph it represents. `make` is, in some sense, a query system!

We’d usually call `make` a build system. A query system is also a mechanism for building / compiling things, but it has some subtle differences. In either case, the defining feature is *memoization*, i.e. *incrementality* – the reuse of intermediate results from previous computations. These systems save intermediate results, and during a later execution, try to reuse them. In the `Makefile` above, a change to `foo.c` requires recomputing `foo.o`, but not the intermediate `bar.o`: it can be reused!

Incrementality is important because it can massively speed up processes. In the context of build systems, it speeds up development – you can get feedback on your code faster. In Rust, Cargo is often described as a build system, but `rustc` itself has the same characteristics, and they work together to compile your code faster. Likewise, the Rust LSP, `rust-analyzer`, uses a query system, and that’s why it can offer you feedback *while you’re typing*.

Incrementality only works if intermediate results can be reused, and for that to be true, all the inputs and outputs of the underlying computations must be known. Computations must not cause or depend on side effects: they must be *pure functions*. In the example above, the rule for `foo.o` should not examine or modify an unrelated file like `bar.o`.

A lovely implication of this design is parallelism. An incremental system can identify independent computations (which don’t rely on / affect each other) and automatically run them in parallel! In the `Makefile` above, `foo.o` and `bar.o` don’t depend on each other, so even if one changes, the other doesn’t (necessarily) need to be recomputed. One can be computed before, after, or even concurrently to the other, and that’s exactly why `make` will automatically compute them in parallel for you!

So what’s the difference between a build system and a query system? A build system is usually a standalone tool, which you feed a build description (e.g. a `Makefile`) specifying artifacts and how to compute them. A query system is usually a library embedded into your application; the artifacts can be data types and the computations can be functions. Query systems offer fine-grained control and let you define computations inline (rather than invoking externally defined programs, as you’d find in a `Makefile`). So Cargo and `make` are build systems (where `Cargo.toml` is a build description), but [`rustc_query_impl`](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_query_impl/) (a part of `rustc`) and [`salsa`](https://lib.rs/crates/salsa) (used by `rust-analyzer`) are query systems.

Let’s translate that prior `Makefile` example into a pseudo-code for a query system. Along the way, you might notice something interesting.

```make
foo: foo.o bar.o
  ld -o $@ $<

foo.o: foo.c
  cc -c -o $@ $<

bar.o: bar.c
  cc -c -o $@ $<
```

```rust
#[query]
fn foo() -> File {
  ld([foo_o(), bar_o()])
}

#[query]
fn foo_o() -> File {
  cc(foo_c())
}

#[query]
fn bar_o() -> File {
  cc(bar_c())
}
```

```rust
#[query]
fn foo_c() -> File {
  ...
}

#[query]
fn bar_c() -> File {
  ...
}
```

The `Makefile` from earlier alongside some Rust pseudo-code expressing the same build logic using a query system.

Our `Makefile`’s three rules have become Rust functions. They’re annotated with a `# [query]` attribute, which allows the query system to inspect and manipulate them, making for a pretty convenient interface. Each function returns the file it represents – we don’t need to communicate data through the file system at all. I’ve also created secondary queries which load the original input files; `Makefile`s don’t need those because `make` is so strongly tied to the file system. There are a few basic differences, such as the ease of parameterization (queries are functions and have arguments!) and the difference in overhead (queries are cheap to evaluate, so you can break down work into smaller queries).

The most important distinction between the `Makefile` and the Rust code, and perhaps the most subtle, is that *the dependencies of our queries are not declared upfront*. The query system is not given a list of queries `foo()` depends on; `foo()` will query for data *dynamically*, within its function body. It can call whatever queries it likes, and it can even condition whether or not to call a query based on the other data it has observed. Build systems get a lot more information upfront.

Thus, build systems and query systems need to use very different algorithms for performing computations. A build system analyzes its build description, figures out a dependency graph from it, and can plan out which build steps to execute and the order to execute them in. It executes bulid steps *from the leaves to the roots* – leaves are build steps with no (out-of-date) dependencies, and roots produce the final artifacts requested by the user. A query system *starts from the roots*, begins executing queries, and *discovers the dependency graph dynamically*. If a query asks for something that hasn’t been computed yet, the query must be paused while the dependency is evaluated.

So, Krabby has a query system now! It’s called [Capillary](https://codeberg.org/krabby/capillary/), because data flows through queries in a compiler in much the same way blood flows through capillaries in our bodies. I spent 4-5 months designing it – building a wish list of ways Krabby could use a query system, and figuring out how those features could become a cohesive whole – and another month or two implementing and integrating it. As of November 09, 2026, Capillary [has been integrated](https://codeberg.org/krabby/krabby/pulls/74) into Krabby! There’s still a *lot* of work to do (most of Capillary’s interesting features haven’t been implemented yet), but I’m so proud to have gotten this far and so excited to see where things go :D

## but why?

Why write a query system at all? *Why write a Rust compiler?* Why reinvent the wheel again and again?

When I was introduced to programming as a child, I understood it as a tool through which I could make things better. While coding, I built a habit of asking myself: *can this be better? how?* As I fell in love with programming, I paid more attention to the things programmers interact with and care about: codebase quality, development infrastructure, and tools like compilers. Whether I’m reading about a library, writing a ten-line shell script, or investigating Rust compilation, I am constantly looking for ways to improve things.

I began developing Krabby because I had a million ideas for speeding up Rust compilation, collected over years of interacting with the language and using `rustc`. Every time I thought of something new, I would explore it deeper and judge its plausibility. While some ideas just couldn’t work, I learned a lot from them, often about obscure corners of the language. The remaining ideas were just too much effort to implement in `rustc` directly. So they sat in my head and accumulated until I felt obliged to do something about them.

I fundamentally believe *we can have nice things*. I have endless optimism for programming. Krabby is, in some sense, my way of sharing my enthusiasm with the world – I want to concretely, irrefutably demonstrate that “nice things” can exist. That it is worthwhile to spend years slowly, carefully building software. I want to motivate others to think about optimization, and give them hope that the ideas they have are worth exploring.

Perhaps you’ve had an idea for improving something like `rustc`, and you’ve said to yourself, “Surely someone else has thought of this already. This must have been obvious to smarter people than me, and if they haven’t been able to do it, it must not be possible.” Perhaps you don’t view the tools you use, like languages and compilers, as things you can control and affect. Perhaps these assumptions are so deeply ingrained that you don’t consciously look for ways to improve things anymore.

Well, I’m here to say that **you matter**. Your ideas and your energy matter. It is worthwhile exploring things even if they seem obvious, even if someone else has thought of them already. A belief that you can’t improve things is self-fulfilling: you can only know what’s possible by trying. If your idea is implausible, you’ll realize that as you analyze it and implement it—and along the way you’ll learn something! Perhaps your idea is plausible, but it’s not been implemented because of a lack of energy from others—the energy you bring helps! And maybe, just maybe, nobody’s seriously considered the idea before, not even the experts—you can point the project in new directions.

## what shaped capillary

A query system is a very general thing, and in designing and building Capillary, I had to understand how Krabby’s goals could be affected and progressed by it. It took a very long time to find the right ideas and insights and work out how they all fit together. I don’t yet know how to explain where those ideas come from, really. But at the very least, I can walk you through the experiences I had that had the biggest impact on Capillary and Krabby. I hope it gives you some perspective on my style of development.

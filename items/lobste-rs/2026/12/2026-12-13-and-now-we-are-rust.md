---
title: And now we are Rust
link: https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089
source: lobste-rs
published: 2026-12-13T08:37:00Z
updated: 2026-12-13T08:37:00Z
first_seen: 2026-12-14T05:33:32.626430465Z
authors:
- patreon.com via diktomat
labels:
- release
- rust
summary: Comments
content: extracted
html: 2026-12-13-and-now-we-are-rust.html
---

100% Rust. No C left except in vendored shims, with the post conversion cleanup substantially done (although there's always more!)

[https://evilpiepirate.org/git/bcachefs-tools.git/tree/Changelog.mdwn?h=v1.40.0](https://evilpiepirate.org/git/bcachefs-tools.git/tree/Changelog.mdwn?h=v1.40.0)

This has been a long time coming :) For all the work that went into this and how long it's been building, I feel like back in Victorian times when they were isolating elements, and finally got fluorine - "Gentlemen, we are now in the presence - of fluorine!"

(Quite the saga to that one if you haven't come across it)

For many decades, systems software development has been dominated by C, and more recently sometimes C++, and we finally have something that really unequivocally advances the state of the art, and not by a little. The Rust community deserves a major shout out and round of applause for the work they've done and the thought they've put into it; it's rare to find something where the breadth of effort shows up across the entire spectrum in the way it does with Rust, from the day to day low level ergonomics to the programming language theory they drew on to build something with a very solid foundation.

And now we have an entire, modern, feature complete filesystem, 100% in Rust. Oh my. I finally get to work in a language with a real type system :)

So what does all this mean?

For end users, nothing should really noticeably change right away, except perhaps for less bugs. A decent number of bugs shook out in the conversion, and post conversion torture testing and CI grinding - the CI is looking very clean, even after adding a whole bunch of tests during the conversion for all sorts of weird fsck repair paths. Interestingly, I don't think a single bug was found that was a live memory safety bug - people gravitate the most towards Rust's borrow checker, but less talked about is how logic bugs can disappear, become unrepresentable, when you have a proper type system.

But under the hood, a lot is going on.

### Architectural cleanups and improvements

Portability in C is a nightmare; with no namespacing whatsoever you end up with a giant mess of header files. Rust's module and crate system is a massive improvement, and traits and generics mean we can write little portable libraries that we couldn't dream about in C - and all that together has a massive impact on something the scope of a filesystem. Even better, Rust has a real ecosystem of nostd crates. What this means is that when the last of the direct C dependencies are gone (in perhaps another week or so), porting to UEFI environments (bootloaders!), or RedoxOS, or Asterinas, are going to be downright trivial.

And internally, thanks to generics, a lot of code is being collapsed and shared between the in-kernel filesystem layer and the FUSE layer.

### Library ecosystem

It's wonderful working in a language with an ecosystem of libraries that do one thing and do it well. Bcachefs added several Rust dependencies as part of the conversion - one notable one is g2p, a GF(2^n) library, which is the algebra Reed-Solomon is based on. I'll be sending that project a pull request soon for the code we wrote for SIMD vector operations; that crate replaced the kernel RAID code, allowing us to compute P/Q blocks incrementally, which drastically reduces the amount of memory erasure coding pins on stripes being built, and also lets us support more than 2 drive redundancy. The new RAID code is faster than the kernel's, too.

Over the coming weeks/months I'll be splitting out a bunch of crates into separate repositories, some of which the kernel community might want to take. One library I thought came out quite nicely was sum\_refinements: given a sum type with variants that implement various traits, it gives you types that represent "all the variants that implement trait X". Bcachefs was open coding this all over the place in C, and being able to write a library that does this generically for any sum type gives me warm fuzzies.

Some other fun stuff that'll be getting split out:

- Safe RCU

- Possibly - a DST library; bcachefs makes very heavy use of dynamically sized types what we needed goes well beyond what Zerocopy offers, but I've chatted with the Zerocopy author a bit and it does sound like we're thinking in similar directions, so we might just consolidate onto Zerocopy and send them a ton of patches.

- A non intrusive lockless hash table, using Cuckoo hashing and RCU. The C version of bcachefs used rhashtable, from the kernel - but rhashtable is intrusive, and intrusive data structures are very awkward to make safe - and Cuckoo hashing should beat it on performance, although I haven't benchmarked it yet.

- A highly optimized async runtime: in kernel, or anywhere you really care about performance, you have to be careful with your memory layout and where you're allocating (i.e. a task can't be automatically boxed), and you want to keep atomic operations to an absolute minimum, so this async runtime can deliver a completion and run a task with a single atomic op.

  The design is also probably different than what most people are used to; the core primitive is a completion, and completions are generic over async and sync - which means you can freely mix sync and async code (no coloured tokio locks!).

  Being able to freely mix sync and async is actually quite important - partly for performance, but even moreso because synchronously blocking is often how backpressure is signalled.

- Placed<> - safe container\_of()

- A locking trait system with Locked\<lock, protected, published>

  It comes up quite often that we have data that can only be mutated with a given lock, but volatile read access is allowed without the lock. It's a key ingredient of almost all RCU usage, for example.

- Other fun data structures.

I'll be saying more about this stuff as it's cleaned up and published properly. As the post-conversion cleanups for bcachefs itself settle down, expect a bunch of new crates and pull requests for other projects we're using.

### Memory safety, formal verification

Naturally, for a 150kloc (counting just the core) project that was just converted from C, we are not 100% safe Rust yet - that will take a bit. But we're pretty far along: the unsafe count when I first started looking in core fs code was over 2k, and now we're at 430, grepping - and that will continue to steadily drop. The rest of the work for safe DSTs didn't make the release, and there's still substantial work to do on making the TransAttempt lifecycle safe, safe BackRef<> via Placed<>, and lots of other little things.

Further out, the real prize is formal verification. Less time debugging, more time to work on the interesting stuff.

Rust lays the groundwork for practical formal verification in a systems programming language, and people have already been building the rest; formal verification has recently become quite the active field, with Verus, Aeneas, and now Anneal. Memory safety, a real type system, and language level extensibility mean we can finally do things that we couldn't not too long ago.

Right now formal verification in Rust is still early, and exploring different approaches; I've been prototyping and digging into the various projects to see how they'd work.

But what we really need, and what I think the field will eventually converge on, is Idris style full dependent typing. "Bolting formal verification onto Rust" results in extremely verbose and unwieldy proofs, but Idris demonstrates that if you build your type system correctly, most of that just vanishes. We need to be at the far corner of the lambda cube :)

### What else has been happening, and what else in store:

I've been rather quiet on what bcachefs has been doing the past six months or so, so - short summary:

- Erasure coding is looking very spiffy; we're still ironing out minor issues, with 1.40.0 closing out all the known ones.

- Failure domains landed. Failure domains are one half of supporting 60+ arrays well, the other half will be some more intelligent placement algorithms that will hopefully land in the not too distant future.

- Lots of little usability and QOL fixes. There have been bug reports coming in, but a marked lack of critical bugs turning up - now, with the Rust conversion done and work towards formal verification starting soon, I expect us to be passing ext4/xfs on "general bulletproofness and just works" - if not now, then very soon :)

And further out, I'm quite looking forward what's in store:

- Send/recv: expect this to land next year - and I have something special planned for this one. Now that the Rust conversion is done, we shouldn't have anything blocking, and doing the networking code in Rust, with async, is going to be a dream compared to what it would have been in C.

- Full online fsck, and fsck architectural improvements. As I've talked about in the past, bcachefs is a filesystem on top of a database, and I think there's more to be stolen from relational database theory that we can use to make the codebase cleaner, more regular, and smaller. We're just starting to see what the potential is of what we can build in Rust, and I think the answer is going to be "a lot" - I expect that functionality that used to be high overhead in a traditional relational database will be possible to do with zero overhead in Rust.

  Snapshots could use the fsck work too; right now, snapshot deletion is relatively high overhead because the complexity of fsck having to operate on a filesystem with an interrupted snapshot deletion was infeasible in C, but that's another problem that just needs the right abstractions, and now I think we'll be able to build them.

- Safer userspace APIs: a frequent topic of conversation and a frequent ask is that userspace programs very frequently are not crash safe, and filesystems really could offer APIs that make crash safety easier for the applications using the filesystem. I think this needs doing.

- As for the rest - that will depend on what I get asked for, and what people want from their filesystem. With the biggest modernization in over 15 years out of the way, things ought to be moving a bit quicker.

In a future post I'll have benchmarks of the Rust version vs. the C version.

Merry christmas!

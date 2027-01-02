---
title: 'Blood language: More sweat and tears than proper benchmarking'
link: https://gist.github.com/fschutt/f5004ca49686f72116dcb2ee999c2fb1
source: hnrss-org
published: 2027-01-02T05:49:21Z
updated: 2027-01-02T05:49:21Z
first_seen: 2027-01-02T15:44:46.258963748Z
authors:
- ai_critic
content: extracted
html: 2027-01-02-blood-language-more-sweat-and-tears-than-proper-benchmarking.html
remote_preview:
  url: https://github.githubassets.com/assets/gist-og-image-54fd7dc0713e.png
  alt: 'Exposing the "Blood" language as marketing trash. GitHub Gist: instantly share code, notes, and snippets.'
---

## Introduction

A couple of days ago, I noticed that various AI-centric companies are now getting into the habit of inventing what I would call "neolangs", i.e. agentic-engineered languages that supposedly are faster, better, and more agent-friendly and verifiable without code review. Supposedly, this ties in with AGI: agents building better languages that are more and more verifiable, more and more capable, and so on.

Now, I'm personally not invested into language design. I don't have much social media, so I don't really know that much whats going on in VC land. But I am a bit invested into the GUI space, as I developed the [azul.rs](https://azul.rs/) GUI framework for the past 8 years, on-and-off. I then heavily heavily started to use agents since about mid-2025 and even then, the toolkit only got into a "usable" state by about the start of October 2026 and the README still says "not ready" (I'm still testing the apps and I developed my own tools to review large LLM codebases, but that would derail this post).

Point is: if I need over one year of tokenmaxxing to just get basic GUI toolkit to work properly and *reliably* on various operating systems, then suddenly a repo pops up claiming that a new AI-engineered language has come out that does everything 40% faster, produces "ludicrously small" binaries and has 100x faster iteration speed (Azul ships as a dll to combat the last 2 points), has a GUI system and flashy marketing, let's just say that I'm a *bit* sceptical, if not straight up pissed off.

I'm personally also a heavy vibe-coder, yes, but what pisses me off is when the marketing material of languages, tools or whatever is so obviously wrong that the human author didn't even bother to check before the launch. On the other hand, I am not opposed to objectively better technology. If tools (Rust, AI, TLA+, Blood, whatever) produce objectively better, faster, safer, cleaner code, then okay, so be it. Lets rewrite Azul in Blood, then and get a turbo-fast, turbo-minimal GUI toolkit because AI agents are so smart? If RSI is there, then okay, I just accept it and roll with the punches.

Well yeah - if any of the claims of Bloods marketing claims where *anywhere near remotely true*.

## The video

In the [anomalyco/blood README](https://github.com/anomalyco/blood), right at the top, you'll get a flashy marketing video. Maybe it's removed now (I hope), but here's the transcript:

> "Hi, my name is Kid, and I made a programming language called Blood.
>
> First, some numbers.
>
> Blood has a terminal engine, and it's about 60% faster than libghostty.
>
> Blood compresses about 40% faster than lib deflate, and the files come out smaller.
>
> It decompresses about 20% faster too.
>
> Blood streaming JSON parser is almost 20% faster than SIMD JSON.
>
> Blood's grep is, on average, 50% faster than Ripgrep.
>
> And on the 1 billion row challenge, blood beats FastOneBRC, which is written in Rust, and blood does it with no unsafe code.
>
> I also rewrote the OpenCode TUI in Blood. Without the server, the bun version is over 100 megabytes, and the blood version is five. And it opens a conversation about 25 times faster and uses about 20 times less memory.
>
> And for Blood's Game Boy Advance emulator, because why not, the executable is smaller than its own icon. So those are some numbers. Take them with a grain of salt as you would any benchmark.
>
> The point is blood is quite fast and light on memory, and apps written in blood are ludicrously small, confusingly small. So small that you think something must be broken, but then you check and apparently it's not.
>
> But that's not all. It's also fast to iterate on. Blood's own compiler and standard library are a million and a half lines of code, and rechecking a one-line change takes 150 milliseconds, and we're still making that faster.
>
> In fact, everything will keep getting faster. Now onto language features.
>
> Like Rust, it's memory safe with no garbage collector. Yet, unlike Rust, there are no lifetime brands. The compiler sorts all that out for you. It also has a built-in effect system. So a function's type tells you what it's like. Touch, files, network, even the clock.
>
> For example, here's a function that appends the current time to a string. To get that time, it needs a clock, and that's right there in the type. You can test it by giving it a clock that's always noon. And because this test is pure, it will never run again unless its inputs change.
>
> Blood also has built-in verification. You describe how a system should behave, and blood checks every state it can reach. If a rule can break, it'll show you exactly how. We modeled a task scheduler, almost 40,000 states, then we put in seven bugs on purpose, and all of them were caught. The blood compiler is, naturally, written in blood, and so is most of the engine that made this.
>
> You can edit video, make motion graphics, do general 3D rendering, liquid simulation, and physics. Sort of a combination between After Effects, Houdini, Final Cut Pro, Blender, and Microsoft Excel. And it can all be run headlessly by robots.
>
> So that's Blood. It's open source. It runs on Mac, Linux, and Windows. Download it, point your agent at it, tell it to build something. No mistakes. Now it is a freshly patched compiler, so it is rough around the edges, but have fun with it, open a bunch of issues, yell at us on Twitter, make fun of us on Hacker News.
>
> This is the hardest I've ever worked on a project, the proudest I've ever been of a project, and the most excited I've ever been about programming.
>
> So I do hope you like it. May 2027 be the year of the Blood rewrite. Merry Christmas."

Right, then, let's go step by step, and see what makes Blood so ultra fast, small and secure?

> Spoiler alert: completely broken benchmarks

## Step by step

## 60% faster then libghostty?

> Blood has a terminal engine, and it's about 60% faster than libghostty.

Okay. Not sure what a "terminal engine" is or why a programming language has a "terminal engine", probably "terminal emulator", but okay. There's no verification, regression testing or "we didn't test apples against oranges" or "why" a new programming language suddenly makes a terminal emulator faster (usually an I/O problem).

> DeepSeek: I searched the Blood repo, issues, PRs, commits, `anomalyco/blood-benchmarks`, the web, and third-party benchmarks. There is no public Blood benchmark of libghostty-vt anywhere. Blood's own `bench/manifest.json` lists `terminal` as *`planned`*, with a rival of *vtebench* — not libghostty. PR #2251 even says its temporary benchmark package was removed after measurement.
>
> The only public head-to-head I found is Kova's independent `kvt` benchmark, pinned to *libghostty-vt 1.1.0* — the same version Blood's `pkg/vt/INTERFACE.md` and `THIRD-PARTY-NOTICES.md` reference for conformance/tables:
>
> - kvt 0.2.0 (27 Dec, Ryzen 5 8600G, 12 vtebench inputs, geometric mean): *blood-vt 0.106 s vs libghostty-vt 0.133 s = 1.25× faster* (25%).
> - kvt 0.2.2 later build: *0.119 s vs 0.133 s = 1.12× faster*.
> - Per workload, Blood's best case is `light_cells`: *126 ms vs 184 ms = 1.46× (46%)*
> - It loses `unicode` **111 ms vs 42 ms (2.64× slower)**; most other rows are 1.0–1.85×.
> - Ichor (another Blood terminal project, 100k synthetic agent updates) reports *31.6 ms vs libghostty-vt 46.1 ms = 1.46×*, again not 60%.
>
> The public benchmark against the same libghostty version gives around *12–25% geomean, with a 2.6× loss on Unicode*.

Right. So the first "number" in the marketing copy is completely hallucinated, not a language feature and devoid of real-world scenarios. Bold start. Lets move on.

## 40% faster than libdeflate + smaller files?

> Blood compresses about 40% faster than libdeflate, and the files come out smaller.
>
> It decompresses about 20% faster too.

Wow, now we're talking, a number we can actually reproduce! Well, only problem is... is that speedup because of the *language* or because of something else? 40% is nothing to scoff at, after all and Blood is backed by LLVM, same as Rust. Are the language features and extra strong typing really paying off 40% in performance?

I originally wanted to use my VPS for this, but [`cocoa-xu/blood-test`](https://github.com/cocoa-xu/blood-test) already did the work for me:

| Workload     | Blood    | libdeflate 1.27 | Speedup | Output                            |
| ------------ | -------- | --------------- | ------- | --------------------------------- |
| L1           | 0.8905 s | 1.4529 s        | *1.63×* | 73,420,052 vs 73,503,064 (−0.11%) |
| L6 (default) | 2.5754 s | 3.1703 s        | *1.23×* | 66,789,619 vs 67,510,056 (−1.07%) |
| L9           | 5.4953 s | 6.3855 s        | *1.16×* | 65,153,365 vs 66,715,157 (−2.34%) |
| Decompress   | 1.1959 s | 1.4097 s        | *1.18×* | —                                 |

I mean, okay, well at least not insanely untrue. 60% faster on L1, 20% faster on L9. "Files are smaller" - yeah by 1-2%, okay. Still, an achievement. But how did rewriting it in a new language help here, is the type system / LLVM auto-optimizing the same stuff?

As it turns out, no. Blood simply just uses different algorithms in its compression library (`dispatch.blood` - "re-implemented in Blood from Meta's Zstandard optimal parser"), which has pretty much nothing to do with the language. Basically, some parts are taken from libdeflate, some parts taken from Zstandard, plus some `@overflow(wrap)` in hot code and a couple of optimizations: it looks like the `/goal` was to make a good "median" library that performs better in the "average" case. Which is fair, but not a "use this language" feature. In addition, it blocks streaming compression, which may be more important in real-world use than a 60% faster implementation that OOM-crashes.

See, speeding up libdeflate would have been a nice research effort on its own, but why market it as needing a full-blown new language? Rust was necessary because it was clear C++ didn't cut it for Firefox. Blood / Rattle are necessary because ... ? This language could've been an e-mail pull request.

## 20% faster JSON parser?

Well lets check this, too. But first, let's fix the apples to oranges, because:

- The v0.0.17 receipt compiled simdjson with `-march=x86-64-v3` / AVX-512 disabled, while having AVX-512 enabled for Blood
- The benchmark uses the slower convenience APIs which allocate, in difference to Bloods implementation, which doesn't allocate

Right. Once these were fixed, the "20%" shrank to "8%", and only for one case:

| Corpus                 | Blood `pull-v3` | simdjson               | Verdict                               |
| ---------------------- | --------------- | ---------------------- | ------------------------------------- |
| twitter.json ×80       | 37.86 ms        | *36.45 ms*             | simdjson wins 1.04×                   |
| citm\_catalog.json ×30 | 21.86 ms        | *21.60 ms*             | simdjson wins 1.01×                   |
| gsoc-2018.json ×20     | *71.55 ms*      | 77.29 ms               | Blood wins 1.08×                      |
| canada.json ×20        | *35.09 ms*      | 49.20 ms               | Blood wins 1.40× (inline float parse) |
| typed twitter ×80      | 30.34 ms        | yyjson-pool *22.73 ms* | yyjson wins 1.33×                     |

Right, "20% faster". Again, no reason for a Blood-rewrite in sight, it's not a language thing, yada yada. This post is getting long, let's just move on.

## 50% faster than ripgrep?

> Blood's grep is, on average, 50% faster than Ripgrep.

Yeah, okay, so you can probably already guess what my criticism would be. Apples, oranges? Yep. Turns out the benchmark suite uses `ripgrep --sort path`, which, according to ripgreps docs, runs single-threaded (to keep output stable in streaming mode), versus `bgrep` being multi-threaded. Once, that is fixed the "50% slower" turns into "30% faster" (1,458 ms -> 185ms, bgrep 264ms).

But there are still cases where `bgrep` is faster (if you ignore that it uses 4-5x more memory):

| Workload                                      | bgrep                         | ripgrep 16      | bgrep speedup | Peak RSS bgrep / rg |
| --------------------------------------------- | ----------------------------- | --------------- | ------------- | ------------------- |
| 50 MB log regex                               | 36.3 ms claimed; Hornik rerun | 86.2 ms claimed | 133% faster   | —                   |
| Directory tree search, `-j1`, 86k files       | 984 ms                        | 1,492 ms        | 52% faster    | 26.2 / 7.2 MiB      |
| Directory tree search, `-j12` matched threads | 142.9 ms                      | 191.2 ms        | 34% faster    | 60.1 / 12.8 MiB     |
| Directory tree search, Unicode, `-j12`        | 360.6 ms                      | 399.6 ms        | 11% faster    | 54.3 / 23.8 MiB     |
| Single file 132 MB, `-j1`                     | 20.0 ms                       | 21.8 ms         | 9% faster     | \~136 / 137 MiB     |

As far as I could see, the remaining differences are due to better syscall optimizations in the walkdir code, but nothing to do with the language itself leading to inherently "faster code".

## One billion rows?

> Video frame: 0.79s vs 1.15s
>
> And on the 1 billion row challenge, blood beats FAST\_1BRC, which is written in Rust, and blood does it with no unsafe code.

Right, so for context, "FAST\_1BRC" refers to `beowolx/fast_1brc`, a 30-star repo from 2024 containing a hobbyist Rust solution to the "One Billion Row Challenge". There's absolutely no clue on where the "0.79" number displayed in the video came from, the closest match is `zviryatko/1brc-blood`, but that was published on Dec 26, after the launch on Dec 22? On the other hand, the "1.15" number source is pretty obvious: it was **directly copied off of the 2024 README of the Rust solution**. The current repo says it got optimized to 0.26 seconds.

I just... I don't know what to say. To me personally, AGI starts feeling more like model collapse where nothing makes sense anymore. It's not even about "apples and oranges" anymore, now we're comparing non-existent Porsche engines to the speed of my childhood tricycle. Are you feeling the AGI yet? Then again, in this case the tricycle would be faster than the Porsche engine, because it at least even *exists*.

## OpenCode TUI rewritten?

> I also rewrote the open code TUI in Blood. Without the server, the bun version is over 100 megabytes, and the blood version is five. And it opens a conversation about 25 times faster and uses about 20 times less memory.

That's probably the only claim I can somewhat believe (aside from "Hi my name is Kid", which, given the AI voice, is debatable). Although I don't think it's AGI level to rewrite something in an LLVM-based language and have it be 20+ times faster than JavaScript. I would be more ashamed to admit having written CLIs in JavaScript in the first place, but whatever.

## GameBoy emulator?

> And for Blood's Game Boy Advance emulator (because why not), the executable is smaller than its own icon.

Well at least this claim is technically true, since the app icon is simply comically huge at 500kb. If you compare it to any other existing GBA emulators, it's just... average.

| Emulator                 | Version / source | Raw wasm      | gzip -9      | Relative to Blood Boy   |
| ------------------------ | ---------------- | ------------- | ------------ | ----------------------- |
| Blood Boy                | site build       | 251,624 B     | 77,680 B     | 1.00×                   |
| x0cero/gba (Rust)        | wasm build       | **164,301 B** | **52,170 B** | **0.65×** (35% smaller) |
| bokuweb/rgba (Rust)      | wasm build       | 298,615 B     | 114,378 B    | 1.19×                   |
| RustBoyAdvance-NG (Rust) | wasm build       | 974,882 B     | 361,736 B    | 3.87×                   |
| mGBA core, minimal shim  | 0.3.1            | 810,352 B     | 246,820 B    | 3.22×                   |

I don't really know what this is supposed to even compare, because of differing feature sets, etc. But I guess if your standard is writing CLIs in JavaScript or desktop apps in Electron, then yeah.

> So those are some numbers. Take them with a grain of salt as you would any benchmark.

Thanks Blood, but my sweat and tears of writing this blog post have distilled enough mountains of salt into my model already.

> The point is blood is quite fast and light on memory, and apps written in blood are ludicrously small, confusingly small. So small that you think something must be broken, but then you check and apparently it's not.

Yeah, I... I'm just gonna pass on this one. Side note to fellow vibe-coders: It may be better to under-sell rather than to over-sell (which literally every AI does). Azul has had "warning: in beta" on its repo for years, despite its HTML layout library reaching [800k+ downloads](https://crates.io/crates/azul-layout) already and being used in the html2pdf workflows from real companies. I only noticed that because I then suddenly get bug reports if a release breaks something. But it just "exists", so that, once the GUI toolkit is ready, I already have some battle-testing behind me, at least that was the plan.

But, lets return to the online world where such childishness doesn't matter and its just HYPE.

## Fast compilation?

> But that's not all. It's also fast to iterate on. Blood's own compiler and standard library are a million and a half lines of code, and rechecking a one-line change takes 150 milliseconds, and we're still making that faster.

I'll spare you the trouble: the trick is that they only measure `blood check` (syntax checking), not an edit-build loop. On the same self-build, `body_edit_build_dev` took *24.9 seconds*. It also massively matters whether a leaf node or a body node is being edited.

On the 1M-line synthetic 50-package workspace, where Cargo is compared directly, a leaf body edit to `check` took 78 ms vs 541 ms for Cargo (7× faster), while `build --dev` took 9.5 s vs 743 ms (13× slower). Cold `--release` was 62.5 s vs 41.8 s (1.5× slower).

And the thing is, these numbers are from Bloods own benchmarks, so this an extremely cherry-picked "benchmark". Oh, I thought you still thought this project had any credibility left? Lets move onto...

### Language features

> Like Rust, it's memory safe with no garbage collector. Yet, unlike Rust, there are no lifetime brands. The compiler sorts all that out for you.

Mmmhm, interesting. Mozilla famously failed at that in early versions of Rust. Meanwhile, `SECURITY.md` also says "the checker still accepts some unsafe programs" - see exactly this was why Rust did get lifetime annotations in the first place, because it was hard to prove?

Lets check the repo: oh yeah, it just renamed lifetimes to "view". Awesome.

> Blood has `view T`, `view str`, `slices [T]`, `view fields`, `Vec<view T>`, and `from { a, b }` clauses when origins aren't obvious

This is literally just Rusts `&'a T`, `&'a str`, `&'a [T]`, `Vec<&'a T>` and `-> 'a T` return clauses.

> It also has a built-in effect system. So a function's type tells you what it's like.

What it's... "like"? Anyway, what I understand what Blood is *trying* to do is to pass "dependencies as requirements" into functions, in a "dependency injection is always required" pattern. As a side-effect (heh), this blocks any sort of higher order functions. Right now, `needs` (EDIT: capabilites, not `needs`) are a concrete hard-coded list such as `Fs`, `Clock`, etc. Yes, you heard that right: the one thing that makes such type and effect systems hard to design (i.e. how to make these things generic and work for any cases) is... not designed. Sigh.

See, if this was somehow serious, it would start with a whitepaper, an explanation, but here it starts with marketing, a cool AI-generated video and HN hype on their "hard work". Maybe also a "documentation" or a "trailer" next, or just keep it small with a podcast, a "BloodCon" and a merchandise store.

> Touch, files, network, even the clock.

So basically, WebAssembly sandboxing, but now at the type system level for some reason. And with lots of builtin escape hatches, as some effects are more equal than others ("`std.perf.now_ns()` needs no `.Clock`, and `dbg()` needs no `.Stdio`").

In other words, it doesn't even work for the most basic case, because it's painfully obvious for any brain-user that it will become insanely cumbersome constantly having to wire these "needs / requires" dependencies everywhere - even with LLMs to take away the "coding", you risk having to inject so many dependencies and not having that much advantage in terms of actual verification.

I mean, I work on a GUI system, right. I can tell you from experience that "simulating touch" is not that simple to model, side-effect wise. "Touch" is not a simple "function input", in Azul it's modeled with various "managers" (i.e. `TouchManager`, `DragDropManager`, etc.) that can be headlessly tested in their various interactions in the frame lifecycle, roughly like this [`00684.json`](https://github.com/fschutt/azul/blob/master/e2e/00684-input-bounded-grey-hover-rule-touch-start-touch-move-touch-end-sequence.json):

```json
{
  "name": "touch_sequence_bounded_work_hover_button_aaf33cd9",
  "description": "Mount a single grey button with a :hover rule, deliver touch_start/touch_move/touch_end to it, and assert exactly one event pass, zero DOM regens, at least one layout pass and the recursion cap never tripped.",
  "setup": {
    "window_width": 400,
    "window_height": 300,
    "dpi": 96
  },
  "steps": [
    {
      "op": "mount",
      "html": [
        "<button id=\"btn\">Tap</button>"
      ],
      "css": [
        "html, body { margin: 0; }",
        "#btn { display: block; width: 200px; height: 100px; background: grey; border: none; }",
        "#btn:hover { background: red; }"
      ]
    },
    { "op": "wait_frame" },
    { "op": "wait", "ms": 100 },
    { "op": "reset_frame_counters" },
    { "op": "touch_start", "id": 0, "x": 50, "y": 50 },
    { "op": "touch_move", "id": 0, "x": 60, "y": 55 },
    { "op": "touch_end", "id": 0 },
    { "op": "wait_frame" },
    {
      "op": "assert_work_bounded",
      "exact_relayouts": 1,
      "exact_dom_regens": 0,
      "min_relayouts": 1
    }
  ]
}
```

So, Azul has about 7000+ of these tests, with more scenarios to come, and then, I can only consider the "core" to be somewhat tested. The "system layer" (connecting the window <-> the lifecycle managers) is usually where things go wrong (system APIs are notoriously tricky), e.g. touch sometimes even "predicts" into the future where your finger "will be". It's really not that you can manage this complexity as a "function input". The best you can really do is: lots of tests ("LLM-guided e2e fuzzing") and separating complexity, and also just.. real device testing.

For the networking and I/O (to simulate my storage cluster), I do the same things: I build multiple VMs, put them in qemu and do lots and lots and lots of fault injections and observe what happens to my cluster if suddenly a datacenter burns down or a VM gets taken over. And I can let agents loose on a cluster of qemu VMs to hack it. But, back to Blood.

> For example, here's a function that appends the current time to a string. To get that time, it needs a clock, and that's right there in the type.

Except it doesn't, because the "needs a clock in the type" was already scrapped from the design.

EDIT: "for std.perf.now\_ns()", that's a special case for whatever reason.

> You can test it by giving it a clock that's always noon. And because this test is pure, it will never run again unless its inputs change.

*Running* tests is not the biggest problems with agentic loops, *compiling* them is. Rust tests run ludicrously fast, they just compile relatively slow. My solution to this was to put rustc and cargo into a WASM container and then aggressively monitor their output and restore already-compiled crates and tests from the last run, giving me a roughly 30% speedup in CI compile times despite a 3-4x slowdown because of WASM. But this is a topic for another post. Also, then you have end to end tests from other languages... it's just like nothing about this project makes sense when you look at it a bit more closely.

## Verification?

> Blood also has built-in verification. You describe how a system should behave, and blood checks every state it can reach.

Assuming that the system description is correct, yes?

> If a rule can break, it'll show you exactly how. We modeled a task scheduler, almost 40,000 states, then we put in seven bugs on purpose, and all of them were caught.

Okay, so to translate this from Delirium into English: There is a hand-written model of a task scheduler, modeled with a 48-byte abstract model of its state, which is then, by LLM nature, never called against the real implementation. So it verifies absolutely nothing.

It's not [mutation testing](https://en.wikipedia.org/wiki/Mutation_testing), it's not [Microsoft P](https://en.wikipedia.org/wiki/P_\(programming_language\)). It doesn't do type-theory level verification (you have to check every case by hand). It verifies nothing, really.

### It gets worse

> The blood compiler is, naturally, written in blood, and so is most of the engine that made this. You can edit video, make motion graphics, do general 3D rendering, liquid simulation, and physics. Sort of a combination between After Effects, Houdini, Final Cut Pro, Blender, and Microsoft Excel. And it can all be run headlessly by robots.

Now we get into the full delirium part, because at this point, nothing of this has to do with language design anymore, performance, features or whatever. It's just a bunch of Metal shaders written by and then put into a reusable workflow engine to render a marketing video. It's dime a dozen by now, yeah we've seen the "Claude one-shots a video game" demos by now.

> So that's Blood. It's open source.

At least that part is true. Still no idea what problem it actually solves.

> It runs on Mac, Linux, and Windows.

Yes, glory to LLVM. Also, Windows is marked as "experimental", so not even that is true.

> This is the hardest I've ever worked on a project, the proudest I've ever been of a project, and the most excited I've ever been about programming.

Yes, yes, yes. "It was a wonderful journey", "I've been dreaming in code since my childhood", and so on. Man, what is it with these "Twitter founder" types. In reality:

- Half-broken LLVM-based language, the only reason it's anywhere is because of LLVM
- Effect system that doesn't even remotely work
- Absolutely zero innovation, both on theoretical and type theory level
- Hallucinated, made-up benchmarks
- Solves no actual problem anyone had
- It's not actually faster because of the language anywhere
- Flashy marketing video, 600+ HN upvotes

| Period              | Commits | What landed                                                                                                                     |
| ------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Dec 11–13           | 2       | Public placeholder + README tweak.                                                                                              |
| Dec 22 (launch day) | 605     | Release 0.0.19; immediate influx of fixes; site/docs; Windows/Linux/UI/compiler fixes                                           |
| Dec 23              | 894     | v0.0.21; site/website, UI Linux/Wayland, Android UI, compiler/runtime continuations, io\_uring, LSP, diff-fuzzing, package work |
| Dec 24              | 999     | UI/terminal/Android, compiler/check/codegen, bsqlite/http/package hardening, lots of refactors/tests                            |
| Dec 25              | 962     | v0.0.23; Bloodshot repo goes public same day; package manager/CLI/editors/UI; hardening                                         |
| Dec 26              | 685     | Package manager, offline pkg search, UI, Android, parser/regex, compiler/check                                                  |
| Dec 27              | 896     | MCP/gRPC/Parquet/bsqlite features, TLS, text/font, package fixes, perf/refactor                                                 |
| Dec 28              | 504     | v0.0.24/25 era; OTel/MCP/HTTP/TLS, compiler fixes, verification/eval fixes                                                      |
| Dec 29              | 725     | MCP, TLS P-384, gRPC compression/Web, Parquet writers, bsqlite, compiler refactors                                              |
| Dec 30 (partial)    | 98      | v0.0.27/0.0.28 notes, aws-lc TLS replacement, OTel, lint/tooling, refactors/tests                                               |

Verdict: Blood is certified web-scale.

## But, who hurt you?

See, I do like vibe coding. And, at least they're spending their own tokens instead of begging the community for it. But, I fear that if I release *my* project before its time, then it gets dragged in with these other "I'm just having fun" vibe projects, despite the fact that I did a lot more testing and I'm *not* proud of it yet. And, apparently the "founder" of this project is still going on and on on Twitter with shitting out more and more fake benchmarks where supposedly his language made the tools 10x faster (features optional).

There is this weird time (lets call it "delta t") between "first Claude demo running" and "I can tell other people to use it and not ruin my online reputation". For people that are already "at the top" (i.e. VC funded or exit founders or whatever), this is easy, because they don't have any reputation to ruin. They can "play" and they get the frontpage. For people that are not and are genuinely trying to build a livelihood or anything "solid", i.e. connected to reality, it's not so fun. Because, while I share the ambition, I don't share the spirit of shoving it out the door with broken benchmarks, false claims.

I think people shouldn't be grilled for *developing* slop, but they should be grilled for *releasing* slop, and especially for making false claims and telling other people to use it. Especially *knowingly* making false claims, beautifying benchmarks and so on. Thou shalt not lie.

The reason why they should be grilled is because right now you have people in governments seriously deluding themselves into making policies around the coming "AGI", meanwhile Claude Mythos TurboMax BlackHole 6.3 Uranium GigaThink can't even design a proper benchmark.

What has changed, and what is alarming, is that even months ago, such a post would've just been voted off of the HN frontpage, such as ArtCraft was, when the project released half-broken apps for the community to clean up and do all the QA. Sure the rest of the media lapped it up, but HN was the one place where bullshit got called out. But now, more and more, it just doesn't and people get lost in this "AGI / RSI fears" (which were all [staged events](https://news.ycombinator.com/item?id=51098769)) and waste peoples time.

I'm not critiquing a few slop PRs here and there, or people spending tokens in a dumb way. I've submitted some by accident myself. I also get that everything is now developed at breakneck speed and marketing has to be flashy. What I am questioning is whether people have lost their grip on reality so far that they can't see through this very obvious marketing bluff and just upvote stuff because it has a nice motion graphics video. Like, basic things like "50% faster than ripgrep" should just make any sane person suspicious. Because, let's call it "Felix' law": Every single time an AI-assisted project claims it's suddenly massively outperforming the best-in-class incumbent, it's completely broken garbage.

## My personal backstop

In between all the doomers, layoffs and hypebros (man, our grandparents didn't have to navigate a world where every second person is mentally ill in some way), I would say that my pledge is to please do your marketing material "at the end", after you are really sure that the thing actually, you know, works.

For Azul, this includes:

- Auto-generated tests to try to break APIs (done, ~10k tests)
- End-to-end JSON API + thousands of tests, again "fuzz" testing (~7k tests / ~25k planned tests pass)
- Coverage testing, to spot weaker parts (eternal work in progress)
- Comment cleanup, ideally use Gemini to summarize book-length novels (semi-done, slop here and there but overall relatively coherent)
- Developing some actual real-world apps with it to expose weak areas (done, haven't experienced any crashes for a couple months, just bad UI design)
- Documentation cleanup (started, not done entirely)
- Downloadable examples, so people can verify whether it works within 10 seconds or less (done)
- Full source code review at least once

The last point is probably the hardest, because AI has raised the bar on how much volume a product needs to be not as easy to one-shot, i.e. be easy copyable. But while some influencers are hallucinating about "dark software factories" (not reading code anymore) - usually, they sell you AI tools, i.e. more shovels.

For those who still build things that actually solve real or hard problems, it seems more and more that the biggest moat will be in the methodology and rigorousness of testing, reviewing and QA, which may ironically require more humans than programmers before.

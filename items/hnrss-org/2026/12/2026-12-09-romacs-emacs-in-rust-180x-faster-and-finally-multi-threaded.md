---
title: 'Romacs: Emacs in Rust, 180x Faster and Finally Multi-threaded'
link: https://thanosapollo.org/posts/romacs-intro/
source: hnrss-org
published: 2026-12-09T14:48:54Z
updated: 2026-12-09T14:48:54Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- gjvc
labels:
- emacs
- romacs
content: extracted
html: 2026-12-09-romacs-emacs-in-rust-180x-faster-and-finally-multi-threaded.html
remote_preview:
  url: https://thanosapollo.org/images/romacs-intro-01.png
  alt: 'Figure 1: One Romacs frame: an embedded CEF browser (YouTube with built-in adblock) beside the GPU-rendered *Romacs* landing screen.'
---

I have lived in Emacs for years. Lately GNU Emacs could not keep up, and I was spending more time in T3 Code (a multi-agent coding UI) than in Emacs. I almost ported my workflow into T3. Instead I built **Romacs**: a Rust Emacs Lisp machine meant to do *everything* from one programmable environment: code, web browsing, PDFs, mail, terminals, notes, and agent orchestration.

![Figure 1: One Romacs frame: an embedded CEF browser (YouTube with built-in adblock) beside the GPU-rendered *Romacs* landing screen.](https://thanosapollo.org/images/romacs-intro-01.png)

Figure 1: One Romacs frame: an embedded CEF browser (YouTube with built-in adblock) beside the GPU-rendered `*Romacs*` landing screen.

## Why GNU Emacs could not carry it

James Gosling’s 1981 [A Redisplay Algorithm](https://donhopkins.com/home/archive/emacs/p123-gosling.pdf) used dynamic programming to save bytes over serial terminals. GNU Emacs kept that lineage in 1985 with glyph-matrix redisplay and stacked modern UI on top, while keeping redisplay, GC, syntax scanning, and Lisp eval locked to one thread.

As Monnier and Sperber show in [Evolution of Emacs Lisp](https://dl.acm.org/doi/10.1145/3386324), forty years of Elisp semantics leave little room to move. Native compilation gave only ~1.2x over byte-compiled `.elc` on real workloads in my testing (like Python, Elisp spends most of its time in runtime primitives, not the dispatch loop).

Nobody who lives in Emacs edits one file at a time. A real session runs half an OS in parallel: giant fontified Org buffers, code, media, chat, terminals, and agents hammering MCP over Elisp WebSockets. Jamming all of that onto one thread in 2026 is architectural malpractice. One sync or heavy font-lock pass freezes the whole machine, and GNU’s answer is `C-g` and `so-long-mode`.

## Architecture: xi-editor without the RPC trap

Raph Levien’s [xi-editor retrospective](https://raphlinus.github.io/xi/2020/06/27/xi-retrospective.html) nailed persistent ropes and monoidal text summaries; pushing plugins and UI state across async JSON-RPC is what sank it. Romacs keeps the data structures and drops the RPC split.

Buffer state lives in Rust ([`romacs-store`](https://github.com/romacs-org/romacs/tree/master/crates/romacs-store)) with O(1) snapshots. A B-tree of per-chunk syntax summaries ([`syntax_index.rs`](https://github.com/romacs-org/romacs/blob/master/crates/romacs-vm/src/syntax_index.rs)), following Mytkowicz et al.’s [Data-Parallel Finite-State Machines](https://dl.acm.org/doi/10.1145/2541940.2541988), caches lazy summaries per entry state so parses fold O(log n) instead of rescanning: `syntax-ppss` on 40K-line `xdisp.c` drops from 108 ms in GNU to 594 µs (181x). Elisp keeps sequential semantics on the main VM and hands immutable frame snapshots to a `wgpu` render thread.

The broader rule is less Elisp, more Rust. Commands, modes, hooks, and live customization stay in Elisp, while everything that runs per key, edit, frame, or item moves to Rust and keeps its data there until Lisp asks for a value. Tree-sitter queries compile and match natively, fuzzy file-find across 5,000 files drops from 88.2 ms to 2.51 ms (35x), opening a 15 MB C header drops from a 1.84 s UI freeze to 12.8 ms (144x), and typing in 40K-line `xdisp.c` drops from 15.4 ms to 1.04 ms (15x).

Heavy Lisp (network, syncs, parsing, search) moves to child worker VMs ([`isolate.rs`](https://github.com/romacs-org/romacs/blob/master/crates/romacs-vm/src/isolate.rs)) and long-lived session owners ([`owner/`](https://github.com/romacs-org/romacs/tree/master/crates/romacs-vm/src/owner)), modeled on Erlang and Racket’s [Places](https://dl.acm.org/doi/10.1145/2047849.2047860), over frozen snapshots and sealed `memfd` values, committing back at batch boundaries. Per-buffer turns ([`owner_turn.rs`](https://github.com/romacs-org/romacs/blob/master/crates/romacs-vm/src/owner_turn.rs)) park a busy buffer while every other buffer stays live.

## Everything in one Lisp machine

The point of Romacs is never having to leave it. `romacs-browser` runs `libcef` out of process with built-in adblocking and passes frames straight to `wgpu` via DMA-BUF, so real web apps and video live in ordinary Emacs windows. A native PDF reader, an embedded terminal (`romacs-term`), built-in mail (`romacs-mail`, 8.1x faster cold indexing than `notmuch`), tree-sitter, and fuzzy completion ship out of the box, all programmable from Lisp.

GNU Emacs omits FFI by policy, gating native extensions behind GPL-declared C dynamic modules to make calling external libraries harder. Romacs trusts users with **actual freedom** on their own machine and ships direct `libffi` from Lisp with no C glue. Anything with its own runtime or crash surface plugs in as an out-of-process service over a Unix socket, so Romacs can absorb whatever tool or ecosystem I need next without bloating or stalling the VM.

Agents are not bolted on; they sit at the heart of the machine and help shape it. Romacs acts as a multi-agent workspace with the same orchestration as T3 Code: rather than replacing your agent harness, it wraps Claude Code, Codex, agy, and others, letting Claude delegate to Codex/agy as subagents across worktrees while exposing Romacs-specific MCP tools (buffers, windows, open PDFs, live Lisp). `romacs-agent-host` supervises every harness out of process over NDJSON on a Unix socket so sessions outlive restarts. That is why I stopped trying to turn T3 Code into Emacs.

All of it runs on a Smalltalk-style live image. At idle, Romacs snapshots its loaded heap into `/dev/shm` in sub-ms steps for a live zygote that worker VMs fork warm from. `romacs-live-update` hot-loads changed Lisp in place, and `romacs-keeper` carries child processes, buffers, windows, and running agents across supervised restarts into new Rust builds (rolling back if startup checks fail). An agent can patch Romacs, live-load it, or restart into a new build without dropping its own conversation.

> Romacs is not chasing 100% parity with GNU Emacs—if you want GNU Emacs, use GNU Emacs. I’ve cut 600K+ lines of legacy Elisp, dropped TTY (`-nw`), and target Linux (Wayland/X11 + Vulkan) only. Core Elisp stays held to GNU’s pinned ERT suite so packages like Org and Dired work, without carrying forty years of museum architecture that cannot keep up with modern workflows.

## Future plans

Next is pushing the ownership model to multi-core parallel Elisp jobs (keeping sequential Elisp semantics once fork pauses drop below a single frame) and rewriting my older packages around the Unix-socket service boundary, starting with `jabber.el` backed by an Elixir/BEAM service.

I am not chasing a faster Elisp interpreter. On tight pure-Elisp loops, GNU’s native-comp is still ~3x faster than Romacs, and it will probably stay that way since I have no plans to add a JIT. Real speedups come from rethinking the architecture, not compiling Elisp faster: that is how you get 10-180x gains on everyday workloads, keep every interactive operation under a single 60 Hz frame, and drop an 11.6-second UI freeze while typing during `keep-lines` on a 6.5 MB file down to 10.3 ms on a 2011 ThinkPad X220 (1,120x; full results in [doc/benchmarks.md](https://github.com/romacs-org/romacs/blob/master/doc/benchmarks.md)).

The goal is an environment that **never** freezes. 180x is where 0.1.0 starts, not where it ends: parallel Elisp across every core is next.

## Try it

[Romacs 0.1.0](https://github.com/romacs-org/romacs/releases/tag/v0.1.0) is out for x86\_64 Linux (Wayland or X11 with Vulkan; `libcef` is optional for the browser):

```sh
curl -fsSL https://thanosapollo.org/romacs/install.sh | bash
```

Source is on [GitHub](https://github.com/romacs-org/romacs) and a [self-hosted mirror](https://git.thanosapollo.org/romacs); build it with `cargo` if you prefer. Give it a try: send me your thoughts by public@thanosapollo.org, or open bug reports and feature requests on [GitHub](https://github.com/romacs-org/romacs/issues).

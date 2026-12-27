---
title: 'C/C++: Faster Than Light Compiler'
link: https://rysana.com/ftlc
source: hnrss-org
published: 2026-12-26T20:23:20Z
updated: 2026-12-26T20:23:20Z
first_seen: 2026-12-27T02:47:58.969301497Z
authors:
- magoghm
content: extracted
html: 2026-12-26-c-c-faster-than-light-compiler.html
remote_preview:
  url: https://rysana.com/og?title=FTLC&description=FTLC+is+a+fast+C+and+C%2B%2B+compiler.&token=6JGAVIPSlrN3sQOrduPwW4o2mdMUz2A8VUTnOuENaUs
  alt: FTLC is a fast C and C++ compiler.
extra:
  content:interactive: true
---

Highly reliable, much faster production builds of C and C++, with better optimization and smaller binaries. For x86-64, arm64 and WebAssembly, on Linux, macOS and Windows.

A clean -O3 build of RocksDB, replayed in real time from when this page opened. GCC and Clang on one thread.

One bar per project, against GCC 16 at -O3. Headline figures are geometric means.

## Faster to build, faster to run, smaller to ship.

Speed does not cost quality. The same programs run 1.21× faster and ship 1.74× smaller than GCC's.

A clean -O3 build of RocksDB.

## A warp drive does not go faster. It removes the distance.

FTLC does the same to a build: it removes the pipeline. No headers read again and again, no object files, no assembler, no linker. One process turns source into a finished program.

Cold compile plus run of the same small program in each language, best flags for each compiler. GCC 14.2, Clang 18.1. PyTorch's bar is cut short. Replayed at one-fifth speed.

## The fastest way from code to results is now C++.

From source file to answer, FTLC is about 4× sooner than any other compiler or runtime, and 5× sooner than GCC or Clang on the same C++.

One edit, build and test loop for each. Not to scale.

## An agent should never wait for a build.

Every build an agent waits on is time blocked. With FTLC the loop closes in milliseconds and CI finishes in seconds.

[FTLC for coding agents](https://rysana.com/ftlc/agents)

## Go faster than light.

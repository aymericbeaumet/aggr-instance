---
title: 'Zig, C, Rust and Go: Which One for Which Job'
link: https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/
source: lobste-rs
published: 2026-12-08T18:09:06Z
updated: 2026-12-08T18:09:06Z
first_seen: 2026-12-09T18:48:32.304170480Z
authors:
- mtsoukalos.eu via abnercoimbre
labels:
- c
- go
- rust
- zig
summary: Comments
content: extracted
html: 2026-12-08-zig-c-rust-and-go-which-one-for-which-job.html
---

This year I wrote [Why Zig Over Rust for Systems Programming](https://www.mtsoukalos.eu/2026/04/why-zig-over-rust-for-systems-programming/), [Zig or Go: How I Choose](https://www.mtsoukalos.eu/2026/10/zig-or-go-how-i-choose/) and [Why Zig Over C for Systems Programming](https://www.mtsoukalos.eu/2026/11/why-zig-over-c-for-systems-programming/). Each post compared Zig with one other language and most of the time Zig came out ahead, which may look as if I think that Zig is the answer to everything. I do not. In this post I put the four languages next to each other and say when I would pick each one.

***Note (added on December 9, 2026):** This post and others like it get a lot of traffic, so I want to make one thing clear. Everything in them is my personal opinion. These are the guidelines that I follow for my own work and they are not rules or laws for anybody else. If your work or your team is different from mine, your answers can be different and that is fine.*

## C [Link to heading](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/#c)

I pick C when the code has to live inside something that is already written in C. A patch for a UNIX tool, a kernel module or a function for an existing C library should be in C, as nobody wants a second language and a second compiler in a project for the sake of one file. I also pick C when the hardware picks it for me, which happens with microcontrollers that only have a C compiler from the vendor. The last reason is time. A C program from the 1990s still compiles C changes slowly and a C program from the 1990s needs only a few small changes or compiler options to build today, so if I knew that nobody was going to touch a program for twenty years I might write it in C.

## Rust [Link to heading](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/#rust)

I pick Rust when a memory bug would be a security problem. Rust is the only one of the four that has no Garbage Collector and still stops me at compile time from using memory after I free it. Neither C nor Zig does that, as I showed in [Which Memory Bugs Does Zig Catch?](https://www.mtsoukalos.eu/2026/11/which-memory-bugs-does-zig-catch/). For a program that reads data from people I do not trust, such as a parser for a file format, a network protocol or a cryptographic library, that guarantee is worth the extra work that the borrow checker asks for. The same is true for a big team where I cannot check how careful everyone is. Rust is my least favorite language and I do not use it day to day. My post about it gives the reasons but for this kind of program I would not argue against it.

## Go [Link to heading](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/#go)

I pick Go for network services and for programs that talk to databases, message queues and HTTP APIs. The Go Standard Library has almost everything that such a program needs and goroutines make the concurrent parts easy to write. I measured such a program in [Shard Your Locks in Go: Benchmarking Four Cache Designs](https://www.mtsoukalos.eu/2026/11/shard-your-locks-in-go-benchmarking-four-cache-designs/). I also pick Go for complex command line utilities with commands and subcommands, such as `docker` and `hugo`. The `cobra` package, which both of them use, takes care of the commands, the subcommands and their flags, while the `viper` package reads the configuration from files and environment variables. I pick it when other people will maintain the program for years because Go has kept its promise that code written for Go 1 keeps compiling. The Garbage Collector is not a problem for this kind of work. When I need a working version quickly, Go is still the fastest way I know to get one.

A command line utility has to run on the machines of other people. The following command builds a statically linked executable for Linux on ARM from my Mac without installing anything else. I shortened the output of `file`:

```bash
$ GOOS=linux GOARCH=arm64 go build -o hello-linux-arm64 hello.go
$ file hello-linux-arm64
hello-linux-arm64: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked, ...
```

## Zig [Link to heading](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/#zig)

I pick Zig for small UNIX tools, for code where I want to decide where every byte of memory comes from and for programs that read and write binary formats for programs that read and write binary data that I trust. I wrote about the memory part in [Allocators in Zig: Which One and When](https://www.mtsoukalos.eu/2026/10/allocators-in-zig-which-one-and-when/). I pick it when I have to call a C library because Zig uses the C ABI directly and builds the C code with the same command, which is what I did in [C Strings in Zig](https://www.mtsoukalos.eu/2026/12/c-strings-in-zig/). I also pick it when I want to understand what the Operating System does, as Zig does not hide system calls from me. Zig is not at version 1.0 yet and every release so far has broken some of my code, as [@cImport() Is gone in Zig 0.17](https://www.mtsoukalos.eu/2026/10/cimport-removed-in-zig-0.17/) shows, so I do not pick it for a program that has to stay untouched for years.

## More than one [Link to heading](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/#more-than-one)

The four languages do not exclude each other. Zig compiles C files and calls C functions, so a C project can get Zig code one file at a time. Rust and Go can both call C as well, although cgo makes building and cross compiling a Go program harder. The `zig cc` command is useful even to people who never write Zig, since it cross compiles C code without any extra setup. The following command builds a C program for Linux on my Mac:

```bash
$ zig cc -target x86_64-linux-musl -o hello-linux-x86_64 hello.c
$ file hello-linux-x86_64
hello-linux-x86_64: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, ...
```

## How I choose [Link to heading](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/#how-i-choose)

These are the questions I ask myself, in this order:

- Does the code go into an existing project? *I use the language of the project.*
- Is there only a C compiler for the target? I use C.
- Does it read data from people I do not trust and would a memory bug be a security problem? I use Rust.
- Is it a network service that other people will maintain for years? I use Go.
- Is it a command line utility with commands and subcommands? I use Go.
- Is it a small tool, a program with a hard limit on memory or code that calls a C library? I use Zig.
- Do I want to learn how something works underneath? I use Zig.

## Conclusion [Link to heading](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/#conclusion)

Most of the new code that I write these days is in Zig or Go because most of what I write is tools, services, compilers, interpreters and examples for my books. That says more about my work than about the languages. If my work was firmware I would write more C and if it was a browser I would write Rust.

My books on the subject are [Practical Systems Programming in Go](https://www.mtsoukalos.eu/2026/03/practical-systems-programming-in-go-book/) and [Systems Programming with Zig](https://www.mtsoukalos.eu/2026/06/systems-programming-with-zig-book/).

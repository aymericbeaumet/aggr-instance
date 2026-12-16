---
title: 'Go vs Rust: What happens under the hood'
link: https://planetscale.com/blog/go-vs-rust
source: planetscale-com
published: 2026-12-16T00:00:00Z
updated: 2026-12-16T00:00:00Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- Ahmed Darwich
labels:
- engineering
summary: Why are so many teams rewriting core infrastructure in Go or Rust, and what actually happens under the hood in each?
content: extracted
html: 2026-12-16-go-vs-rust-what-happens-under-the-hood.html
remote_preview:
  url: https://planetscale.com/assets/go-vs-rust-social-BKx3mEV0.png
---

Not so long ago, abstraction in the software world was revered. Developers everywhere would look for ways to simplify their codebases. Our time as engineers was the bottleneck and simplifying allowed us to iterate quickly.

We sacrificed machine efficiency for developer speed, accepting higher memory usage and slower execution.

Today, time isn't the bottleneck it used to be. Teams are rewriting projects in lower-level languages that used to feel too painful to even look at.

Trust me, the popularity of rewriting production systems from Python, PHP, or even Ruby into compiled languages like Rust and Go is not just for the meme.

When [Anthropic moved its Messages API from Python to Rust](https://www.anthropic.com/research/migrating-api-to-rust), CPU per request dropped by ~70% and memory per request by over 80%. In [Laravel's Cloud benchmarks](https://laravel.com/blog/laravel-rust-benchmark), Laravel PHP handled 97 requests per second, while Laravel Go hit 1,294 and Laravel Rust hit 1,774.

Performance improvements like that don't just happen. They come down to how each language compiles your code, manages memory, and handles concurrency. Let's explore these together.

A big part of the speedup in both Anthropic's rewrite and Laravel's benchmarks comes from two things Go and Rust share. They compile to native code, and they're statically typed.

### [Compiled native code vs. interpreted languages](https://planetscale.com/blog/go-vs-rust#compiled-native-code-vs-interpreted-languages)

With interpreted languages like Python, the CPU doesn't execute your code directly. You ship your source code with an interpreter that translates and executes it when the program runs.

Go and Rust are compiled languages and work differently. The compiler turns your code into a binary of native machine instructions ahead of time, and the CPU then runs it directly.

Let's look at our favorite one-liner program:

```python
print("hello world")
```

When you run `python main.py`, Python actually first translates that line into bytecode, which is a set of intermediate instructions that only Python's virtual machine understands. It then uses an interpreter loop written in C to execute it.

With Go or Rust though, the translation to the CPU's instruction set happens at compile time, before the program is executed.

```go
package main

import "fmt"

func main() {
    fmt.Println("hello world")
}
```

Running it just loads the instructions straight into memory for the CPU.

There is a cost to translating code from the human-readable form to the instructions the CPU understands. For a compiled language, this happens once, at build time, and the result can be executed 1,000 times without the translation overhead. Interpreted languages, on the other hand, pay the overhead every time the code is executed.

### [Static vs. dynamic types](https://planetscale.com/blog/go-vs-rust#static-vs-dynamic-types)

Compiled native code is not the only performance boost. Python, PHP, and Ruby are also dynamically typed.

If we take a simple line of code such as `user.age + 1`, we can see where the extra work comes from.

In dynamically typed languages, variables don't have fixed types. That means `user.age` could be anything. In the world of software, that's very scary. Why? Because every time that line runs, the runtime has to look up `user.age` and check the types on both sides to see what `+` means. Then it unwraps the raw values and adds them together, before rewrapping the result in a new object. That's a lot of work.

Go and Rust work differently because they're statically typed. You declare `age` as an integer on a `User` struct. The compiler knows its type and exact byte offset inside `user` at build time. And so when the program runs, the CPU just loads the integer in and executes one `ADD` instruction. This is much less scary.

There are other performance wins here too, including how structs sit in memory and how CPU caches and cores get used. But that is a novel to be written another day.

## [What each compiler puts in the binary](https://planetscale.com/blog/go-vs-rust#what-each-compiler-puts-in-the-binary)

With both Go and Rust being compiled languages, you might expect their binaries to behave similarly. They don't though, and that is actually the interesting part.

Let's go back to the Laravel Cloud benchmarks for a second. Laravel Rust took 3x longer for a cold build (1m 4s for Laravel Go vs. 3m 1s for Laravel Rust). Why do two compiled languages have such different build times?

Rust's compiler does a lot more work up front. It runs safety checks and heavy optimizations before it outputs a binary. Go's compiler skips most of that work so builds stay fast.

The two compilers also put very different things into the binary itself. Rust ships a bare binary with no runtime attached. Go bundles the Go runtime into the binary to handle housekeeping like memory cleanup and task scheduling while your app runs. Let's take a look at how each one works.

Rust first uses `rustc` to verify your types and memory rules at compile time via what's called a borrow checker. Because it checks all heap memory use up front, the compiler injects memory cleanup code directly into the resulting executable. That's how Rust frees memory without a garbage collector (we'll dig into how it works in the next section).

Next, it hands everything off to LLVM which is a heavy-duty compiler optimizer also used by C++ and Swift. LLVM runs multiple optimization passes on your code including inlining functions, removing dead code, and tuning loops. Once complete, it turns it into machine code.

Note

To see how much time LLVM adds, run `cargo check` on a Rust project. It does all the type and borrow checking but skips handing anything to LLVM, and it finishes way faster than `cargo build`.

Since Rust also doesn't bundle a runtime, you can compile Rust as a shared library and drop it straight into C programs like Postgres. [pgrx](https://github.com/pgcentralfoundation/pgrx) is a great framework showcasing this.

Go, much like its name suggests, is built for build speed. It doesn't use LLVM at all but rather has its own compiler, `cmd/compile`. Its grammar is also small in comparison allowing for parsing to be quick. And while it still inlines small functions and removes dead code, it skips LLVM's slower, heavier optimization passes.

Note

Dave Cheney has a great [write-up](https://dave.cheney.net/2020/05/02/mid-stack-inlining-in-go) on how Go decides what to inline.

Go also doesn't have a borrow checker. Instead, it frees memory at runtime using a garbage collector linked into every Go binary.

The runtime also schedules goroutines onto OS threads, which we will explore in the concurrency section, and handles signals for the process. This works great when Go alone owns the process. It breaks down when another program owns the process. If you tried to build something like `pgrx` in Go, the runtime would break inside Postgres. Postgres forks a new process for every connection, and `fork()` only copies the thread that called it. The runtime's background threads don't come with it, so the copy is left with a broken runtime. You *could* instead build Go as a C library with `-buildmode=c-shared`. However, it boots the full Go runtime inside the host process, and every call from C into Go has to cross that boundary, which is expensive to say the least.

## [How each manages memory](https://planetscale.com/blog/go-vs-rust#how-each-manages-memory)

Before we look at how Rust's borrow checker and Go's garbage collector actually differ, let's review the basics of memory.

Most of a program's working data lives in one of two places. We first have the stack, where most commonly a function will keep its local variables. You can think of this as a fixed-size area for a function where data is pushed on by moving a pointer. When that function returns, the stack frame is popped off and the memory is freed.

We then have the heap, which is for everything else. This is for data that grows at runtime or needs to outlive the function that created it. This requires the use of an allocator, and something then has to free it.

Go and Rust use both, but they differ in how they decide when heap memory gets freed.

Let's first take a look at Rust through a `String` example.

```rust
fn leaves<'a>() -> &'a String {
    let s = String::from("hi");
    &s
}
```

While the syntax isn't pretty, all this function does is create a local string `s` and then try to return a reference to it back to the caller.

If you remember though, Rust has no garbage collector. The compiler has to determine where each piece of heap memory can be freed and insert the cleanup code itself. This is where the concept of ownership begins. Every value in Rust has exactly one owner: the variable assigned to it. In `leaves`, `s` is the owner of "hi". When `leaves` ends at its closing bracket, Rust will drop `s` by running its cleanup code. Since `String` variables are a small header on the stack (a pointer, length, and capacity) pointing to the text on the heap, the cleanup code will automatically free "hi" on the heap.

You might be thinking, "Ok, wait, I just want to let another function read this data. I don't want it to be freed." For this, Rust introduces the concept of references, which look a lot like "the address of a variable" in C. You can think of this as a borrow. Rust allows you to just borrow the value without taking ownership of it and having to deal with freeing it. In other languages like C, this would be dangerous because you can end up with a reference pointing to memory that has already been freed. This is called a dangling pointer. The Rust borrow checker actually makes this safe by stopping it before your code builds, preventing you from using memory that has already been freed.

If you try to compile `leaves`, `rustc` would reject it:

```text
error[E0515]: cannot return reference to local variable `s`
```

This is because `s` gets freed when `leaves` returns. `&s` would be handing the caller a dangling pointer.

Go, on the other hand, doesn't care.

```go
func leaves() *string {
    s := "hi"
    return &s
}
```

The equivalent function compiles and runs. Why? Because Go moves `s` directly to the heap.

This is called escape analysis in Go. At compile time, Go will check whether a variable's address ever leaves the function that created it. If it stays inside, Go keeps it on the stack. If it escapes though, like `&s`, Go moves it to the heap.

Note

You can see these decisions with `go build -gcflags=-m`. For `leaves`, the compiler prints `moved to heap: s`.

Go's garbage collector will automatically clean it up when it lives on the heap. It does this through what's called a concurrent mark-and-sweep process. This works by first freezing your application code to start tracking pointer changes while your code runs. This freeze is usually under a millisecond. It then unfreezes and scans your stacks and globals in the background to follow each pointer. This allows it to determine what reachable heap objects are live. Once that is done, it will briefly freeze again to wrap up marking and then unfreeze your app to sweep away everything that wasn't marked in the background.

That's a pretty ingenious way to manage your memory, but running it constantly would burn your CPU. So Go instead allows your garbage to accumulate on purpose. It lets your heap grow to about 2x your live memory size by default. You can configure that limit at runtime with `GOGC`, but this is where we see Go trade RAM for less CPU usage.

That extra RAM usage isn't the only cost. In 2020, Discord wrote about [migrating from Go (1.9.2) to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust). They ran into an issue with their Read States service, which kept a large in-memory cache of millions of entries that tracked which channels and messages each user had read. Every two minutes though, latency and CPU spiked like clockwork. This is actually an internal safety net in Go's garbage collector. Even if the heap space hasn't doubled, Go forces a garbage collection cycle every two minutes. That means scanning all those live cached pointers over and over again. This makes the latency and CPU spikes much easier to understand. Even without a giant cache though, this can happen. If an app allocates fast enough, Go will pause your own code to help the garbage collector mark memory before allocating more.

That's the core difference in how Rust and Go manage your memory. Rust, unlike actual rust, makes you pay upfront at compile time, ensuring that every reference is provably safe. Go doesn't care, but you pay the consequences with extra RAM and occasional tail-latency spikes.

## [How each handles concurrency](https://planetscale.com/blog/go-vs-rust#how-each-handles-concurrency)

We see this pattern of Rust paying the consequence at compile time and Go paying it at runtime in another core feature of software development: concurrency. Before we explore this, let's remind ourselves of a few basics that will help us better understand their differences. All concurrency means is a program's ability to work on many things at once. A perfect example is a web server handling thousands of connections. If each connection operated sequentially, the server would be very slow as each connection would wait on the previous one to complete. Concurrency lets a program make progress on many tasks without waiting for each one to finish, and across multiple CPU cores, run aspects of the program in parallel. The hard part, and the reason why we say *aspects*, is when those tasks share memory. Two or more tasks accessing the same memory at the same time when at least one is writing, without coordination, is called a data race, and it can cause corrupted state or crashes.

So any language, high or low-level, has two problems it has to handle when dealing with concurrency. The first is how can it run thousands, or even millions, of tasks at once. And the second is how can it do this without allowing data races.

Let's extend our `User` struct example to showcase these problems in both languages. Normally, a program runs concurrent work on the operating system's threads, which are created and managed by the OS's kernel. These aren't lightweight. They typically reserve 1 MB to 8 MB and require the kernel to step in to switch them. This is fine for a few threads, but you can see how at scale this can reserve gigabytes of memory and drown your OS in overhead.

Remember, Rust has no runtime. Anything out of the box will use OS threads.

```rust
for i in 0..10_000 {
    std::thread::spawn(move || {
        handle(User { age: i });
    });
}
```

We spawn 10,000 threads that handle some sort of work on our `User` struct from earlier. Rust's `std::thread::spawn` defaults to a 2 MB stack per thread. For 10,000 threads, we are asking the OS to reserve 20 GB of virtual stack space. You actually won't even be able to do that since you will hit the OS thread limit, which for a single process is usually a few thousand to a few tens of thousands.

Instead, to do concurrent work in Rust you likely will pull in an external async runtime crate (library) like Tokio. We won't explore Tokio too much, but at a high level it allows you to schedule `async/await` tasks onto a small pool of OS threads using only a few hundred bytes per task. With it, your stack space isn't overloaded and your switching is way less costly. You still have to manage `async/await` yourself though.

No matter if you are using OS threads or Tokio, you have to be aware of potential data races.

Here, we have two threads that will try to increment `user.age` at once:

```rust
let mut user = User { age: 20 };
std::thread::scope(|s| {
    s.spawn(|| user.age += 1);
    s.spawn(|| user.age += 1);
});
```

`rustc` will actually refuse to build this outright:

```text
error[E0499]: cannot borrow `user.age` as mutable more than once at a time
```

Rust's borrow checker only allows either multiple readers or one writer at a time. You can see that we have two writers in the example. Rust will force you to wrap this in a `Mutex` which is just a lock that only lets one thread access `user` at a time.

Note

`std::thread::scope` just guarantees that both threads finish before the block ends.

Rust is one of the rare programming languages that turns data races into compile errors rather than runtime bugs.

Go, if you remember, has a scheduler. You don't need `async/await` and you don't need an external library.

```go
for i := 0; i < 10_000; i++ {
    go handle(User{Age: i})
}
```

This is the same example written in Go. But you can see we have `go` in front of the function call. This is actually a keyword which will spawn a goroutine. A goroutine is effectively a much lighter task managed by Go's runtime rather than an OS thread. It starts with a 2 KB stack and can grow/shrink as needed. This is considerably less stack space than what was needed in Rust using the OS threads. Go's scheduler also then maps all of those goroutines onto a small pool of OS threads so they don't cause the massive switching overhead we saw with OS threads.

This makes running thousands of concurrent tasks trivial in Go. But now let's see how it handles the potential data race.

```go
user := User{Age: 20}
go func() { user.Age++ }()
go func() { user.Age++ }()
```

Both goroutines are racing to write `user.Age` at the same time. Go will compile and run this, it doesn't stop you from having a data race in your code. It's kind of crazy but the only way to catch something like this is by identifying it when it runs (good luck, data races are notoriously difficult to identify) or using tests with Go's runtime race detector (`go run -race` or `go test -race`). To fix this, you would add a `sync.Mutex` and lock it.

Note

You'd use a `sync.WaitGroup` in a real program to wait for both goroutines to finish before moving on. This matches the functionality of `std::thread::scope` in Rust but isn't needed for the purposes of this example.

This is the same philosophy we saw with the differences in memory. Rust catches these issues and makes you deal with them before the code compiles. Go lets you move fast and leaves data races to you to catch in testing. Word of advice: don't wait to find them in prod.

## [When to pick which](https://planetscale.com/blog/go-vs-rust#when-to-pick-which)

Neither of these languages wins over the other. Each serves a unique purpose and should be used when best suited for the problem at hand.

Use Rust when you need strict p99 latency or have tight RAM limits. It's perfect for heavy CPU workloads or when you need to embed it inside a C program like Postgres. The slower builds and ripping your hair out at compile time are justified.

Use Go for network services, APIs, CLIs, proxies, and distributed systems. The effortless concurrency and fast builds are worth living with the extra RAM headroom.

Here at PlanetScale, we use both. To name a few, [Neki](https://planetscale.com/blog/announcing-neki) and [Vitess](https://vitess.io/) are both written in Go while [TIN](https://planetscale.com/blog/introducing-tin), our Postgres full-text search extension, and its open-source counterpart [Lead](https://planetscale.com/blog/introducing-lead) are written in Rust. We even have services written in Zig, though Zig is a story for another day.

What's more important is understanding that the reverence for simplicity and abstraction in code is no longer a requirement. Chase performance, chase optimization, and use the best tool for the job.

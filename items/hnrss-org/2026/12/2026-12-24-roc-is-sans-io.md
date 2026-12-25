---
title: Roc is sans-io
link: https://arjunbajaj.com/roc-is-sans-io/
source: hnrss-org
published: 2026-12-24T20:40:16Z
updated: 2026-12-24T20:40:16Z
first_seen: 2026-12-25T02:59:20.569368609Z
authors:
- arjunbajaj
content: extracted
html: 2026-12-24-roc-is-sans-io.html
remote_preview:
  url: https://arjunbajaj.com/og/roc-is-sans-io.png
  alt: Roc is sans-io
---

[Roc](https://www.roc-lang.org) is a new programming language that just hit [v0.1](https://rtfeldman.com/roc-0.1.0). As its landing page would tell you, it is a fast, friendly, functional language. Roc was created by Richard Feldman. He is also the host of the fantastic podcast [Software Unscripted](https://shows.acast.com/software-unscripted), likely where I first heard about Roc many years ago.

I have been following Roc from afar for a few years, but never quite tried it out. It was going through a lot of design and syntax changes, and the compiler and standard library were being rewritten. Listening to Richard talk about Roc in his podcast, I was interested in its design, focus, and choices. Once I saw Roc v0.1 released, I decided to try it out for real by going through the [tutorial](https://www.roc-lang.org/tutorial/).

Roc has a lot of interesting aspects that make it powerful:

- automatic [tag unions](https://www.roc-lang.org/tutorial/#tag-union-types)
- elegant [error handling](https://www.roc-lang.org/tutorial/#error-handling)
- [nominal types and type modules](https://www.roc-lang.org/tutorial/#nominal-types)
- [really good performance](https://rtfeldman.com/roc-0.1.0#fast-programs)
- very few ways a Roc program can actually [crash](https://www.roc-lang.org/tutorial/#crashing)[\[1\]](https://arjunbajaj.com/roc-is-sans-io/#fn-1)
- compiles to binaries, static/shared libraries, and Wasm

The most interesting one to me, however, is that Roc itself is a pure language, and to do any side effects, you need to provide it a [`platform`](https://www.roc-lang.org/tutorial/#platforms)[\[2\]](https://arjunbajaj.com/roc-is-sans-io/#fn-2). The purity is enforced by the compiler: an ***effectful*** function (one that leads to a side effect) in Roc needs to end with an `!`, like `echo!` (which would print to `stdout`, an IO interface)[\[3\]](https://arjunbajaj.com/roc-is-sans-io/#fn-3). And a pure function cannot call an effectful function at all.

But there are no side effects inside Roc’s standard library or language [\[4\]](https://arjunbajaj.com/roc-is-sans-io/#fn-4), so you cannot do `Time. sleep_ms! (1000)` or `Tcp. connect! ()`. To do this, your `platform` needs to provide those functions.

A Roc platform’s main job is to essentially expose function calls from the host to your program. The host, however, can be anything. It could be a program exposing modules and functions from a standard library, packages/crates, or your own code, written in a systems language like Rust, Zig, Go, or C/C++. All Roc needs from the host are a few functions for memory management, and `crash/expect/dbg` handlers. The rest is IO functions that you need for your app.

This allows for a design where:

1. all pure logic stays in Roc, a statically typed and ergonomic language
2. the interface between your Roc program and the host is as narrow as possible
3. the side-effect code in the host language:
   - can have a much smaller surface area
   - is easier to reason about
   - is easier to test for bugs
   - can be swapped for a simulated/mock interface

We could write our own platforms or use one of the many being developed by others. Check out [`roc-awesome`](https://lukewilliamboswell.github.io/roc-awesome) for platforms, packages, and other resources.

What this adds up to is that Roc has no *ambient IO*. There is no clock, socket, or file that a function or a deeply nested library can reach for on its own. Every effect comes from the host, every function that uses an effect has to be marked as effectful in its name and its type, and you need to pass or call those effects in the topmost layers of your code.

This makes Roc a natural fit for the `sans-io` programming model. The idea is to write pure functions and state machines that encapsulate deterministic behavior, and then expose IO only at the topmost layers to drive it.

In most large applications, DST (deterministic simulation testing) and verifying correctness are extremely hard to achieve after the fact unless every part of the application is designed with it in mind from the start. The usual causes are calling IO functions such as clocks, random number generators, and networking, in deeply nested supposedly pure functions. Due to the enforced separation of the platform and your code in Roc, you could swap a real host for a simulated host or pure Roc code and ensure end-to-end determinism.

We can see this trend in other languages as well. Zig 0.16 introduced the [`std.Io` interface](https://ziglang.org/download/0.16.0/release-notes.html#IO-as-an-Interface). Just like its memory allocator interface, you pass an IO interface to functions that need it. You can swap that `Io` implementation with another one in tests, for example.

Keeping IO out of libraries is not just a default in Roc, it is the only way to write libraries that can work across different platforms. The [`http` library](https://github.com/roc-lang/http) only implements data structures. A platform would bring the functions required to actually open connections and send the packets over the wire. Another example is [`roc-pg`](https://github.com/niclas-ahden/roc-pg), a Postgres client. The library itself is implemented in Roc, but it takes effectful functions (that need to come from the host) for establishing TCP connections and generating random numbers. They demonstrate different styles: the `http` library is `sans-io` in the strict sense, where it doesn’t have anything to do with IO at all, and the `roc-pg` library drives IO by itself, but only through the IO functions you hand it, much like passing an `Io` in Zig.

Here is an example of a pure Roc module implementing a traffic light and pedestrian crossing state machine.

```roc
Crossing := [].{
	Pedestrians : [Walk, DontWalk]
	Event : [Pressed, Elapsed]
	Timer : [NoTimer, After(U64)]

	Phase := [Green, Yellow, Red(Pedestrians)].{
		is_eq : _

		to_inspect : Phase -> Str
		to_inspect = |phase| {
			(cars, people) = Crossing.lights(phase)
			"Cars: ${Str.inspect(cars)}\tPedestrians: ${Str.inspect(people)}"
		}
	}

	step : Phase, Event -> Phase
	step = |phase, event| match (phase, event) {
		(Green, Pressed) => Yellow
		(Yellow, Elapsed) => Red(Walk)
		(Red(Walk), Elapsed) => Red(DontWalk)
		(Red(DontWalk), Elapsed) => Green
		_ => phase
	}

	lights : Phase -> ([Green, Yellow, Red], Pedestrians)
	lights = |phase| match phase {
		Green => (Green, DontWalk)
		Yellow => (Yellow, DontWalk)
		Red(pedestrians) => (Red, pedestrians)
	}

	timer : Phase -> Timer
	timer = |phase| match phase {
		Green => NoTimer
		Yellow => After(1000)
		Red(Walk) => After(2000)
		Red(DontWalk) => After(500)
	}
}

Cx : Crossing

expect Cx.step(Green, Elapsed) == Green
expect Cx.step(Yellow, Pressed) == Yellow
expect Cx.step(Red(Walk), Pressed) == Red(Walk)

expect Cx.lights(Red(DontWalk)) == (Red, DontWalk)
expect Cx.lights(Cx.step(Red(DontWalk), Elapsed)) == (Green, DontWalk)
expect Cx.lights(Cx.step(Yellow, Elapsed)) == (Red, Walk)

expect Cx.timer(Green) == NoTimer
expect Cx.timer(Cx.step(Green, Pressed)) == After(1000)
expect Cx.timer(Cx.step(Red(Walk), Elapsed)) == After(500)
```

Notice what this module does not do. It never sleeps or reads any clocks. The `timer` function only returns its desired effect (waiting for a time period, or not waiting at all). The execution of the effect is up to the caller. Because of this, the tests above can walk through the state machine step by step and assert correctness.

Here is a `main.roc` file which prints the signal status, accepts input on the CLI, and does the actual sleeping.

```roc
app [main!] {
	pf: platform "https://github.com/roc-lang/basic-cli/releases/download/0.28.1/7brgwR8YUqfeGrkdfF1V4GPPN7DnP7ftqub9KcrTEZtr.tar.zst"
}

import Crossing

import pf.OsStr
import pf.Sleep
import pf.Stdout
import pf.Stdin

main! : List(OsStr) => Try({}, _)
main! = |_| run!(Crossing.Phase.Green)

run! : Crossing.Phase => Try({}, _)
run! = |phase| {
	Stdout.line!(Str.inspect(phase))?

	match Crossing.timer(phase) {
		NoTimer => {
			Stdout.line!("\nPress Enter to cross.")?
			_ = Stdin.line!() ? |_| Exit(1)
			run!(Crossing.step(phase, Pressed))
		}
		After(milliseconds) => {
			Sleep.millis!(milliseconds)?
			run!(Crossing.step(phase, Elapsed))
		}
	}
}
```

There are only three effectful functions required for this program: a function to sleep, an input trigger, and an output function to reflect the new state. In the physical world, we could use the same `Crossing.roc` module above with a different platform targeting GPIO input from microcontrollers.

## Roc on Microcontrollers

Roc has many of the properties I always wanted in a programming language: easier to read and write than systems languages, yet compiling to native binaries, making `sans-io` programming the norm, and having a strong type system. These properties are especially helpful in embedded development where the loop of writing code to flashing and testing is much slower than otherwise.

Once I started playing around with Roc, I decided to see whether I could get it running on microcontrollers, and the answer is yes! While Roc does not compile to those targets today, I [forked](https://github.com/cosmoroc/roc/tree/add-rp-mcu-targets) and added support for the architectures the Raspberry Pi RP2040/RP2350 microcontrollers use (I’ll upstream it soon).

I’m building a project called [`picoroc`](https://github.com/cosmoroc/picoroc) to expose the capabilities of the Pico SDK and then build abstractions in Roc on top of it. Currently the repo is empty. I’m preparing for a small release soon. My plan is to extend this into a `microroc` project to add support for more microcontrollers, and build a suite of `sans-io` modules for embedded development.

Here’s to safer, simpler, and more secure embedded development!

I’ll talk more about the design of `picoroc` and using it to build embedded firmware in the next post.

* * *

*Thanks to [Luke Boswell](https://github.com/lukewilliamboswell) and [Niclas Åhdén](https://github.com/niclas-ahden) for reading a draft of this post and sharing their feedback, and to [Richard Feldman](https://github.com/rtfeldman) for the encouragement.*

1. Roc programs can crash in a few ways:

   - running out of memory (`OOM`)
   - running out of address space for variable-length collections such as `Str` or `List` (which is unlikely before running out of memory first)
   - the `crash` keyword which can manually crash the program
   - through integer operations that overflow such as `x + y` or integer division by zero, but Roc has checked arithmetic functions to avoid this.

   Most importantly, since the crash handler is implemented in the host, you can handle a crash gracefully instead of terminating the whole process, for example by restarting the Roc program with a new initial state or the last known good state, like the BEAM allows you to do for processes. [↩](https://arjunbajaj.com/roc-is-sans-io/#fr-1-1)

2. Roc does include a default platform called `echo`, but it has only one function, `echo!` which prints to `stdout`. [↩](https://arjunbajaj.com/roc-is-sans-io/#fr-2-1)

3. If an effectful function ends without an `!`, the compiler raises a warning, but continues to compile. [↩](https://arjunbajaj.com/roc-is-sans-io/#fr-3-1)

4. Except `crash` (which crashes the program with an error), `expect` (usually used for testing), and [`dbg`](https://www.roc-lang.org/docs/stable/langref/statements/#dbg) (prints to `stderr`), which are statements, and you can call them from both pure and effectful functions. `dbg` is only intended for development and debugging, so when you build for release, you get a warning if you still have calls to `dbg` anywhere in your code. [↩](https://arjunbajaj.com/roc-is-sans-io/#fr-4-1)

Written by a human.\
AI was only used to proofread and polish. The ideas and prose are mine.

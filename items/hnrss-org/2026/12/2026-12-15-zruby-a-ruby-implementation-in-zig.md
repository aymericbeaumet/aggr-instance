---
title: 'ZRuby: A Ruby Implementation in Zig'
link: https://github.com/tenderlove/zruby
source: hnrss-org
published: 2026-12-15T15:31:05Z
updated: 2026-12-15T15:31:05Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- ksec
content: extracted
html: 2026-12-15-zruby-a-ruby-implementation-in-zig.html
remote_preview:
  url: https://opengraph.githubassets.com/acdc63f6e5af7e5adac54c31aaef48c77d3f43cd71528349be583e0dde43b8cc/tenderlove/zruby
  alt: A Ruby implementation in Zig. Contribute to tenderlove/zruby development by creating an account on GitHub.
---

A Ruby implementation written in [Zig](https://ziglang.org), built on the [Prism parser](https://github.com/ruby/prism), and [MMTk garbage collector](https://www.mmtk.io).

## Description

ZRuby is a Ruby implementation written in Zig. ZRuby targets Ruby master (currently 4.1). It uses [MMTk](https://www.mmtk.io) for the GC implementation and [Prism](https://github.com/ruby/prism) as the parser. The object relationships and internals are very similar to CRuby. The virtual machine uses registers and a register transfer language.

The compiler is an optimizing compiler, so it takes more liberties with Ruby than CRuby's YARV compiler.

I initially wrote ZRuby as a way to play with compiler techniques before implementing them in ZJIT. But working with Ruby and Zig together made me wonder how far I could take the project. My goal now is to write a Ruby implementation in Zig that makes language level trade-offs: trading language features for speed or ease of implementation. Don't expect ZRuby to be 100% compatible with CRuby. Expect it to be VERY compatible with commonly used code and idioms, and incompatible with rarely used features.

ZRuby is slower than CRuby today, but the goal is high speed on large Ruby applications — combining ahead-of-time (AOT) compilation over large compilation units with a speculative JIT for dynamic code.

## Roadmap

### Where ZRuby is today

ZRuby already runs a substantial subset of Ruby 4.1:

- **Compiler & VM**: Prism AST to SSA HIR with type lattice, constant folding, linear-scan register allocation, LIR, a register bytecode interpreter, and an LIR-to-HIR lifter.
- **Memory & Concurrency**: Two moving garbage collectors (a Zig semi-space collector for testing and [MMTk](https://www.mmtk.io)), green threads with non-blocking IO (kqueue/epoll), and Ractors for true CPU parallelism.
- **Static Guarantees**: Enforced RBS type annotations (methods, instance variables, and generic `Array`/`Hash`), sealed builtins, and `# @frozen` / `# @final` directives on methods and classes.
- **Extensions & Tooling**: Experimental C extension support (`ruby.h` + `mkmf`), built-in `zruby fmt` formatter, and a sampling profiler (`zruby profile`) with Firefox Profiler export.
- **Test Coverage**: CRuby's bootstrap suite (`btest`) passes with 7 known failures, and ~2,970 of ~3,790 `ruby/spec` files run in CI.

### Phase 1: Compatibility for large Ruby applications

Get real-world Ruby applications, gems, and test suites running reliably:

- Burn down remaining `ruby/spec` failures and exclusions ([#2](https://github.com/tenderlove/zruby/issues/2)) and stand up CRuby's `test-all` harness ([#12](https://github.com/tenderlove/zruby/issues/12)).
- Implement pattern matching ([#3](https://github.com/tenderlove/zruby/issues/3)) and clear the remaining compiler `NotImplemented` tail ([#6](https://github.com/tenderlove/zruby/issues/6)).
- Finish remaining CRuby default gems — `json` over `ZRuby::JSON`, `psych`, pure-Ruby `strscan` via `Regexp#match_at` ([#4](https://github.com/tenderlove/zruby/issues/4)), `etc`, `io-console`, `io-wait` ([#5](https://github.com/tenderlove/zruby/issues/5)).
- Close core runtime gaps: wide re-entrant native calls ([#7](https://github.com/tenderlove/zruby/issues/7)), `$~` across escaped nested blocks ([#8](https://github.com/tenderlove/zruby/issues/8)), `ObjectSpace` ([#10](https://github.com/tenderlove/zruby/issues/10)), and `TracePoint` ([#11](https://github.com/tenderlove/zruby/issues/11)).

### Phase 2: Optimizing compiler

Build out the middle-end optimizations that both AOT and JIT code generation depend on:

- Method and block inlining over lifted HIR ([#16](https://github.com/tenderlove/zruby/issues/16)) and Global Value Numbering ([#17](https://github.com/tenderlove/zruby/issues/17)).
- Richer type information: exact class facts and lazy-bound `@final` calls ([#13](https://github.com/tenderlove/zruby/issues/13)) plus implicit shape-based instance variable type tracking ([#14](https://github.com/tenderlove/zruby/issues/14)).
- Keep captured locals out of heap environments inside loops ([#15](https://github.com/tenderlove/zruby/issues/15)).
- IR/LIR infrastructure improvements: operand pool ([#18](https://github.com/tenderlove/zruby/issues/18)) and real basic blocks in LIR ([#19](https://github.com/tenderlove/zruby/issues/19)).

### Phase 3: Large compilation units, AOT, and speculative JIT

Move from single-method bytecode interpretation to native code generation optimized for large Ruby apps:

- **Large compilation units / closed-world compilation** ([#22](https://github.com/tenderlove/zruby/issues/22)): Compile an entire gem or a whole application as a single compilation unit, enabling cross-file inlining, devirtualization, and whole-hierarchy optimization across closed boundaries.
- **Ahead-of-Time (AOT) compilation** ([#25](https://github.com/tenderlove/zruby/issues/25)): Compile closed, statically-known, and typed code directly to native machine code (or precompiled ISeqs) ahead of execution, paired with an ISeq compile cache ([#20](https://github.com/tenderlove/zruby/issues/20)) and stand-alone binary distribution ([#21](https://github.com/tenderlove/zruby/issues/21)).
- **Speculative JIT** ([#26](https://github.com/tenderlove/zruby/issues/26)): Compile dynamic and unannotated code that remains interpreted at runtime using profiling feedback and speculation, targeting maximum steady-state throughput rather than minimal memory footprint.

### Phase 4: Ecosystem & runtime polish

- Native, compiler-aware FFI (`ZRuby::FFI`) so Ruby can call C libraries directly without C-extension wrapper overhead ([#23](https://github.com/tenderlove/zruby/issues/23)).
- Public `ZRuby::Types.of` runtime type introspection returning real classes ([#24](https://github.com/tenderlove/zruby/issues/24)).
- Non-blocking long regular expression matches so slow regexps don't starve other green threads in the same Ractor ([#9](https://github.com/tenderlove/zruby/issues/9)).

## Getting Started

### Requirements

- [Zig](https://ziglang.org/download/) master. ZRuby tracks Zig's development branch, so a tagged release probably won't work.
- Ruby, to generate the Prism templates at build time.
- Rust and cargo, but only if you want the MMTk collector.

ZRuby is developed on macOS (arm64), and CI also runs on x86\_64 Linux. Other platforms probably don't work yet.

### Building

```
$ git clone --recursive https://github.com/tenderlove/zruby.git
$ cd zruby
$ zig build -Doptimize=ReleaseFast
```

If you already cloned without `--recursive`, run `git submodule update --recursive --init`.

The binary ends up in `zig-out/bin/zruby`.

#### Build options

| Flag                                     | Description                                                                                                                                           |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-Doptimize=ReleaseFast` / `ReleaseSafe` | Optimization mode (`ReleaseSafe` is recommended for development and tests; `Debug` is much slower at boot).                                           |
| `-Dgc=mmtk`                              | Build with the [MMTk](https://www.mmtk.io) collector instead of the default Zig semi-space collector (runs `cargo build --release` in `mmtk-zruby`). |
| `-Dgc-stress`                            | Trigger a moving collection on every allocation (Zig collector); used to catch GC rooting bugs.                                                       |
| `-Dgc-verify-barriers`                   | Assert that no reference slot is overwritten without a write barrier (Zig collector).                                                                 |
| `-Dlift-round-trip`                      | Lift every compiled ISeq from LIR back to HIR and re-lower it, verifying the lifter.                                                                  |
| `-Ddebug-types`                          | Enable `ZRuby::Types` introspection (on by default in `Debug` builds only).                                                                           |

### Running Tests

I recommend running unit tests like this:

```
$ zig build test -Doptimize=ReleaseSafe
```

Boot allocates a lot of Ruby objects, so Debug builds make the tests several times slower. To run a subset of unit tests, pass `-Dtest-filter`:

```
$ zig build test -Doptimize=ReleaseSafe -Dtest-filter='substring of test name'
```

ZRuby's own Ruby-level tests live in `test/ruby`, one `test_*.rb` file per area, written against the small runner in `test/ruby/helper.rb`:

```
$ zig build rtest -Doptimize=ReleaseSafe
```

Each file is its own build step, so files run in parallel, and a passing file isn't rerun until it or ZRuby changes. A passing run prints nothing. `-Drtest-filter='substring of path'` picks files, and `-Drtest-name=test_name` (or `-Drtest-name=/pattern/`) picks tests. To run one file directly, use `zig-out/bin/zruby run test/ruby/core/numeric/test_to_s.rb -n test_name`.

CRuby's bootstrap tests run against ZRuby too, from the `test/cruby` submodule:

```
$ zig build btest -Doptimize=ReleaseSafe
```

Assertions listed in `test/btest/known_failures.txt` are skipped, so the step fails only on a new failure. `zig build btest -- --all` also runs the known failures and lists the ones that pass now, and `-- --record` rewrites the list.

Ruby specs (`spec/ruby`, run via `spec/mspec`) can be run individually or as the full CI suite:

```
$ zig build spec -Doptimize=ReleaseSafe -- spec/ruby/language/and_spec.rb
$ zig build spec-ci -Doptimize=ReleaseSafe
```

## Running Code

`zruby` runs code like `ruby` does:

```
$ zruby file.rb
$ zruby -e 'puts :hi'
```

Common execution flags (accepted by both `zruby` and `zruby run`):

- `-e`, `--eval <str>`: Execute Ruby code (may be repeated).
- `-r <lib>`: Require a library before running (may be repeated).
- `-I <dir>`: Add colon-delimited directories to `$LOAD_PATH` (may be repeated).
- `-c`, `--check`: Compile and check syntax only (`Syntax OK`).
- `-v`, `--verbose`: Print the version banner and set `$VERBOSE = true`.
- `-W0` / `-W1` / `-W2`: Set warning level (`$VERBOSE`).
- `--enable-frozen-string-literal` / `--disable-frozen-string-literal`: Control default string literal mutability when no magic comment is present.

ZRuby also has subcommands:

- `zruby run`: Run a file or `-e` script (same flags as above).
- `zruby compile`: Inspect the parser, IR, register allocation, and bytecode:
  - `--parse`: Print the Prism AST and exit.
  - `--hir`: Print the high-level IR (HIR).
  - `--lir`: Print the low-level IR (LIR) disassembled from the encoded ISeq.
  - `--cfg ascii` / `--cfg iongraph`: Print the HIR CFG as ASCII or [IONGraph](https://mozilla-spidermonkey.github.io/iongraph/) JSON.
  - `--types`, `--memory-ssa`, `--origins`: Annotate `--hir` / `--cfg ascii` with inferred types, MemorySSA, or source positions.
  - `--live-ranges`: Show HIR CFG with live-range columns.
  - `--regalloc <NUM>`: Allocate `<NUM>` registers and show the assignments.
- `zruby profile`: Run a script under the built-in sampling profiler:
  - `--open`: Serve the captured profile to the Firefox Profiler and open it in your browser.
  - `-o`, `--out <file>`: Write a Firefox Profiler JSON profile to disk instead of printing a text table.
  - `-i`, `--interval <us>`: Microseconds between samples (default `1000`).
  - `-n`, `--top <count>`: Rows in the printed table (default `20`).
  - You can also control profiling from Ruby via `ZRuby::Profiler.start`, `ZRuby::Profiler.stop`, and `ZRuby::Profiler.run(out: "profile.json") { ... }`.
- `zruby fmt`: Format Ruby code (see below).

## Formatting Code

ZRuby ships with a code formatter. By default the formatter uses [Standard](https://github.com/standardrb/standard) rules.

You can format your code like this:

```
$ zruby fmt .
```

Useful formatter flags include `-n`/`--dry-run` (print formatted output without modifying files), `--check` (exit 1 if any file would change), and `--verify` (re-parse output to verify AST preservation).

If you're working in a Rails codebase, and you want to use the [Rails Omakase rules](https://github.com/rails/rubocop-rails-omakase), add the `--rails` flag:

```
$ zruby fmt --rails .
```

If you're working in Rails itself:

```
$ zruby fmt --rails-core .
```

If you're me (@tenderlove), or you like Seattle style:

```
$ zruby fmt --tlo .
```

## Incompatibilities with CRuby

ZRuby is meant to be "mostly compatible" with CRuby. The idea is to maximize "bang for your buck" changes. Any incompatibilities will be justified by improvements to performance or security, and will hopefully be small enough as to not impact "normal" code. Below is a non-exhaustive list of incompatibilities.

### No calling aliases of eval / binding

ZRuby doesn't allow you to call aliases of `eval` or `binding`. For example the following code gives you an error:

```ruby
class Foo
  alias my_eval eval

  def hi
    my_eval("puts :hi") # boom
  end
end

Foo.new.hi
```

Since users aren't allowed to call aliases of `eval`, ZRuby can make optimizations on local variables that CRuby cannot.

### Only Binary / UTF-8 strings

ZRuby only allows user code to have references to binary or UTF-8 encoded strings. If you have a binary string that contains Shift\_JIS encoded data, you must transcode it to UTF-8 before using it.

For example:

```ruby
data = socket.read(123) # read binary data from the socket

# We somehow know the data is encoded as Shift_JIS, so we'll decode it to UTF-8
string = data.encode("UTF-8", "Shift_JIS")
```

You can't tag a string with any other encoding, so `force_encoding` only accepts UTF-8 and binary:

```ruby
data.force_encoding("Shift_JIS") # boom, use data.encode("UTF-8", "Shift_JIS")
```

If you open a file with an external encoding, reads are transcoded to UTF-8 and writes are transcoded from it:

```ruby
File.open("sjis.txt", "r:Shift_JIS") do |f|
  f.read.encoding # => #<Encoding:UTF-8>
end

File.open("sjis.txt", "w:Shift_JIS") do |f|
  f.write "こんにちは" # written to the file as Shift_JIS
end
```

### Frozen strings by default

String literals default to frozen. If you want them to not be frozen, you need to opt in by adding `# frozen_string_literal: false` to the top of your scripts.

### Immutable `Time` objects

`Time` objects are frozen by default (and Ractor-shareable unless attached to a non-shareable custom timezone object). Zone conversion methods such as `Time#utc`, `Time#gmtime`, and `Time#localtime` return a new `Time` instance instead of mutating the receiver in place. `Time#utc` and `Time#gmtime` return `self` when already UTC; `Time#localtime` returns `self` when called without an argument on a local-zone time.

### Removing deprecations

ZRuby doesn't support `ruby2_keywords`. You can call `ruby2_keywords`, but it doesn't do anything.

ZRuby also doesn't support `set_trace_func`, `trace_var`, or `untrace_var`.

### RBS comments are enforced

RBS comments (`#: (Integer) -> String`) in your code are enforced. When possible, RBS types are enforced at compile time, otherwise they will be checked at runtime, and a failed check is a fatal error that can't be rescued. In CRuby these comments do nothing, so a gem with a wrong annotation works fine there and crashes in ZRuby. See [Types](https://github.com/tenderlove/zruby#types) for details.

### Builtin methods can't be redefined

Most core methods can't be monkey patched. I'm starting conservatively and annotating most methods as "not redefinable", but I think this restriction can be loosened. The reason for disallowing monkey patching is so that the compiler can make optimizations based on assumptions about what will happen at runtime. For example, ZRuby can do constant folding because it doesn't allow `Integer#+` to be redefined. See [Monkey Patch Restrictions](https://github.com/tenderlove/zruby#monkey-patch-restrictions).

### C extensions

C extension support is experimental, but working for real extensions compiled with `mkmf`. Extensions have to be compiled against ZRuby's own `ruby.h`, and extensions built for CRuby won't load. See [docs/c-extensions.md](https://github.com/tenderlove/zruby/blob/main/docs/c-extensions.md) for the handle design and details.

### Zlib output differs slightly

ZRuby's `zlib` is built on Zig's deflate implementation instead of C zlib. It's fully interoperable: data compressed by ZRuby decompresses with any zlib, and ZRuby decompresses anything zlib produces. The compressed bytes just aren't identical to C zlib's, so output sizes and the chunks yielded by `Zlib::Deflate#deflate` can be a little different.

## Architecture

### Interpreter

ZRuby has a bytecode interpreter that uses a stack and registers with an RTL representation for instructions. When possible, the interpreter tries to emulate a real CPU, so registers are reused between frames (unlike Lua).

The interpreter uses 19 registers (16 allocatable, 3 scratch), all of them are caller saved (at the moment). I may add callee saved registers at some point, I just haven't bothered for now.

Instructions are fixed width, 64 bit integers.

### Compiler

ZRuby uses Prism to build an AST. The compiler converts the AST to a high level IR (HIR) in a CFG. The compiler uses techniques from [the Braun SSA paper](https://c9x.me/compile/bib/braun13cc.pdf) to convert the AST to simplified SSA CFG with a high-level IR. Optimizations are applied to the high level IR.

Register allocation is an implementation of Wimmer linear scan with lifetime holes and is performed over the HIR. After registers are allocated, the HIR is converted to LIR and finally encoded for the interpreter.

### Types

The compiler uses a type lattice along with type information from RBS comments in the built-in classes. The built-in code is considered "trusted" and monkey patches are ignored, so it uses RBS types to optimize builtin functions.

```ruby
class Integer
  #: () -> Integer
  def succ
    self + 1
  end
end
```

`tool/gentypes/main.zig` parses them at build time, with the C RBS parser from the `rbs` submodule, and emits the table the lattice uses.

All methods in the builtin classes should have RBS comments.

If you add types to your code, they will be enforced at compile time if possible, otherwise they will be enforced at runtime. A failed check is a fatal error, not an exception, so it can't be rescued. For example, the following code is a fatal error:

```ruby
class Person
  #: () -> String
  def name
    123
  end
end

Person.new.name
```

If you declare parameter types and return types, they will be enforced. If you don't declare types, then it behaves like normal Ruby and nothing is enforced.

Core class names like `Integer` and `String` always mean the core class in a type, even inside a namespace that defines its own constant with that name. If you mean your own class, qualify it. Shadowing a core class name you used in a type is a fatal error:

```ruby
module Types
  class Integer
  end

  class Cast
    #: (Types::Integer) -> ::Integer
    def cast(value) = 1 # fine

    #: (Integer) -> nil
    def bad(value) = nil # boom: Types::Integer shadows Integer
  end
end
```

Instance variable types use [Sorbet's RBS comment syntax](https://sorbet.org/docs/rbs-support). Put a `#:` comment above an `attr_reader`, `attr_writer`, or `attr_accessor`, or after an assignment in `initialize`. The type applies to every method in the class, so the following code is an error:

```ruby
class Person
  #: String
  attr_accessor :name

  def initialize(name, age)
    @name = name
    @age = age #: Integer
  end

  def birthday
    @age = "old" # boom
  end
end
```

An instance variable assigned straight from a typed parameter in `initialize` takes that parameter's type:

```ruby
class Person
  #: (String) -> void
  def initialize(name)
    @name = name
  end

  def rename
    @name = 123 # boom
  end
end
```

This only applies when the assignment is the first write to the instance variable, at the top level of `initialize`, and nothing else declares its type.

Each instance variable gets one type, and declaring it twice with different types is an error:

```ruby
class Person
  #: String
  attr_reader :name

  def initialize(name)
    @name = name #: Symbol # boom
  end
end
```

Arrays take a type argument, which is checked on every store. A failed check is a fatal error, like the others:

```ruby
x = [] #: Array[Integer]
x << 123
x << "string" # boom
```

A Hash takes two, for its keys and its values:

```ruby
counts = Hash.new(0) #: Hash[String, Integer]
counts["a"] += 1
counts[:b] = 1 # boom
```

An Array or Hash bound with type arguments can't have instance variables.

### Frozen and Final methods

You can specify that certain methods can't be monkeypatched by using `@frozen`. For example the following code will raise an exception when you try to redefine the `name` method:

```ruby
class Person
  # @frozen
  #: () -> String
  def name
    "Aaron"
  end
end

class Person
  def name # boom!
  end
end
```

You can also specify that subclasses are not allowed to implement certain methods by using the `@final` directive. For example the following code will raise an exception:

```ruby
class Person
  # @final
  #: () -> String
  def name
    "Aaron"
  end
end

class Neat < Person
  def name # boom
  end
end
```

`# @final` also works on a class definition to prevent subclassing it.

### Monkey Patch Restrictions

I want to do some optimization that CRuby can't do, so I don't allow certain methods to be monkey patched by default. For example, `Integer#+` can't be monkey patched:

```ruby
class Integer
  def + _ # boom
    15
  end
end
```

If you really want to relax these restrictions (builtin redefinition, `@frozen`/`@final` locks, and RBS type checks), pass `ZRUBY_RELAXED=1`.

### GC

ZRuby has two collectors, and both of them move objects. The default is a simple semi-space copying collector written in Zig, meant for testing. The real collector is [MMTk](https://www.mmtk.io). To build with MMTk, do `zig build -Dgc=mmtk`.

### Threads

ZRuby doesn't have a GVL. Instead, Ruby threads are green threads, and each Ractor runs its threads on a single OS thread. IO is non-blocking under the hood (kqueue on macOS, epoll on Linux) and calls in to the thread scheduler. User code looks blocking (so calling `file.read` looks like a blocking operation), but it yields to other threads while it waits.

Ractors are the only way to get true CPU parallelism.

### Regular Expressions

I didn't want to build my own regular expression engine, so ZRuby embeds Onigmo from CRuby. ZRuby's garbage collector allows objects (including strings) to move, but Onigmo depends on the string buffer being stable. Because of this, doing a regular expression match in ZRuby will block all green threads on that Ractor. Eventually I would like to rewrite Onigmo in Zig so that we can make it "movable object aware" and unblock green threads.

## Contributing

Pull requests are only accepted from vouched contributors. See [CONTRIBUTING.md](https://github.com/tenderlove/zruby/blob/main/CONTRIBUTING.md) for how to get vouched, how changes are reviewed, and the policy on AI-assisted contributions, and please follow the [Code of Conduct](https://github.com/tenderlove/zruby/blob/main/CODE_OF_CONDUCT.md).

## License

ZRuby is licensed under the [Apache License 2.0](https://github.com/tenderlove/zruby/blob/main/LICENSE). Bundled third-party code (Prism, Onigmo, MMTk, and parts of CRuby) keeps its own license.

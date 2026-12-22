---
title: Blood – Programming Language
link: https://github.com/anomalyco/blood
source: hnrss-org
published: 2026-12-22T20:37:35Z
updated: 2026-12-22T20:37:35Z
first_seen: 2026-12-22T23:29:50.029261843Z
authors:
- closetheloopdev
content: extracted
html: 2026-12-22-blood-programming-language.html
remote_preview:
  url: https://opengraph.githubassets.com/f73172ad0250bd8f0b07fcf8c0e7f81da1216e764c770394ddde7d0e287c14b7/anomalyco/blood
  alt: A stupidly fast language for building anything. Contribute to anomalyco/blood development by creating an account on GitHub.
---

Warning

**Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0.** The ownership checker has [known gaps](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md#what-blood-does-and-doesnt-protect). The cryptography and TLS are unaudited. **Do not use them in production.**

Blood is a systems programming language. It compiles to native code and WebAssembly.

- **Incremental checks.** `blood check` reuses earlier results, and `blood test` skips tests whose results can't have changed. In Blood's own 3.6 million lines, checking a one-line change to a compiler function took about 0.2 seconds.
- **Easy to test.** Functions list the services they use, such as the file system or the clock, so tests can replace them. The compiler resolves service calls at compile time.
  - **Property-based testing** runs a test with generated input and shrinks failures to small examples.
  - **Model checking** tests a condition in every reachable state of a finite model, using the [`verify`](https://github.com/anomalyco/blood/blob/dev/pkg/verify) library.
- **Memory safety.** Blood checks ownership at compile time, with no garbage collector and no lifetime parameters.
- **Structured concurrency.** Tasks can race, run in parallel or have a time limit. A scope waits for all of its tasks before it returns.
- **Compile-time code generation.** `@derive` generates JSON, command-line and HTTP code.
- **Batteries included.** The repository includes libraries for [native UI, SQL, HTTP and more](https://github.com/anomalyco/blood#batteries-included).
- **Small WebAssembly.** Our benchmark module is [25% to 27% smaller than the Rust version](https://github.com/anomalyco/blood/blob/dev/bench/wasm/README.md#size) after gzip compression.

## Get started

Run these commands in a terminal:

```shell
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh &&
  sh install.sh
export PATH="$HOME/.blood/bin:$PATH"

blood new hello && cd hello
blood test
blood run
```

Or paste this prompt into your coding agent:

```
Set up Blood from https://github.com/anomalyco/blood and read its skill.
```

| Platform                   | Needs                                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| macOS 15+ on Apple Silicon | Xcode Command Line Tools                                                                                      |
| Linux x86-64               | glibc 2.27+, Clang 16+, an Intel Haswell or AMD Zen CPU or newer                                              |
| Linux arm64                | glibc 2.27+, Clang 16+, an AWS Graviton2 or Raspberry Pi 5 CPU or newer                                       |
| Windows 10/11 x86-64       | Experimental, see the [Windows guide](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md) |

To build for older CPUs, set `BLOOD_CPU=generic`. WebAssembly builds need `wasm-ld`.

`blood update` installs the latest release. If a project pins a compiler version you don't have, Blood downloads it. Blood sends no usage data and never checks for updates by itself.

## Examples

Paste an example at the end of `main.blood` in the `hello` project and run `blood test`.

### Replace a service in a test

`provide` gives `page_size` an in-memory file system for this test.

```rust
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}

test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```

### Find a pagination error

This property test fails because `page_count` rounds down when the last page is partly full.

```rust
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

With seed 0, `blood test` shrinks the input from 535 rows to 1 row. Running the printed `--replay` command shows `assertion_failed: 0 < 1`.

### Race two requests

`race` takes the first result, cancels the other simulated request and waits for it to stop.

```rust
test "the faster replica responds first" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}
```

## Batteries included

Blood has its own libraries for native UI, databases, networking, data formats, compression and more. They live in the same repository as the compiler.

### Native apps

The `ui` library draws native windows on the GPU and includes controls, layout, text and animation.

[![A release checklist app with four switches, a progress bar and a Publish button](https://github.com/anomalyco/blood/raw/dev/docs/assets/ui.png)](https://github.com/anomalyco/blood/blob/dev/docs/assets/ui.png)

This code draws the switches and the button, and handles their clicks. The [whole app](https://github.com/anomalyco/blood/blob/dev/pkg/ui/examples/checklist.blood) is 64 lines.

```rust
v.col("card", ui.Box { style: card }) { mut v =>
    for i in 0..4u64 {
        if i > 0 { ui.kit.divider_h(mut v, "d${i}", .Dark) }
        ui.kit.switch(mut v, ITEMS[i], ITEMS[i], s.done[i], .Toggle(i), .Dark)
    }
}
ui.kit.button(mut v, "publish", label, btn, .Dark, .Publish)
```

```rust
fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match msg {
        .Toggle(i) => { s.done[i] = !s.done[i]; s.published = false }
        .Publish => s.published = true
    }
    move cmds
}
```

To run the app:

```shell
git clone https://github.com/anomalyco/blood && cd blood
blood run ui.checklist.main
```

On macOS, `ui` needs Xcode Command Line Tools 16.3 or newer. On Linux, it needs Clang 19 or newer, a Vulkan driver, `wgpu-native` v29 in `/usr/local`, and the development packages for Wayland, XCB, xkbcommon, FreeType, HarfBuzz and Fontconfig. Browser apps use the separate [`ui.web`](https://github.com/anomalyco/blood/blob/dev/pkg/ui/web) package.

### SQL

`sql` maps query results to structs. This example uses `bsqlite`, a SQLite implementation written in Blood. There is also a PostgreSQL client. To use it in a project, [add the packages](https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md) `sql` and `sql.sqlite`.

```rust
@derive(sql.Row)
struct Order { customer: str, total: i64 }

test "find orders over 100" {
    provide { std.sys.Clock.Live, sql.sqlite.Memory } {
        sql.exec_script("CREATE TABLE orders(customer TEXT, total INTEGER)")?
        let _ = sql.exec(
            "INSERT INTO orders(customer, total) VALUES(?, ?), (?, ?)",
            [sql.text("Acme"), sql.int(45), sql.text("Beacon"), sql.int(180)],
        )?
        let query = "SELECT customer, total FROM orders WHERE total > ?"
        let rows = sql.query_as<Order>(query, [sql.int(100)])?
        assert rows.len() == 1 && rows[0].customer == "Beacon"
    }
}
```

### HTTP and JSON

`@derive(http.Api)` generates a router and a client from one definition. The test calls the API without opening a socket. This example needs the `http` package.

```rust
@derive(std.Json, Eq, Show)
struct User { id: i64, name: str }

@derive(http.Api)
service Users {
    @http.get(path: "/users/{id}")
    fn get(id: i64) -> User
}

layer UsersLive: Users {
    fn get(id: i64) -> User { User { id, name: "Ada" } }
}

test "get a user" {
    provide { UsersLive, Users.App, http.Call.Loopback } {
        assert Users.Client { base: "http://local" }.get(42)?.name == "Ada"
    }
}
```

### More libraries

| Area                      | Packages                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Apps and terminals        | [`ui`](https://github.com/anomalyco/blood/blob/dev/pkg/ui), [`tui`](https://github.com/anomalyco/blood/blob/dev/pkg/tui), [`terminal`](https://github.com/anomalyco/blood/blob/dev/pkg/terminal), [`vt`](https://github.com/anomalyco/blood/blob/dev/pkg/vt), [`motion`](https://github.com/anomalyco/blood/blob/dev/pkg/motion)                                                                                                                                   |
| Databases                 | [`sql`](https://github.com/anomalyco/blood/blob/dev/pkg/sql), [`bsqlite`](https://github.com/anomalyco/blood/blob/dev/pkg/bsqlite), [`pg`](https://github.com/anomalyco/blood/blob/dev/pkg/pg), [`redis`](https://github.com/anomalyco/blood/blob/dev/pkg/redis), [`kv`](https://github.com/anomalyco/blood/blob/dev/pkg/kv)                                                                                                                                       |
| Networking and monitoring | [`http`](https://github.com/anomalyco/blood/blob/dev/pkg/http), [`grpc`](https://github.com/anomalyco/blood/blob/dev/pkg/grpc), [`jsonrpc`](https://github.com/anomalyco/blood/blob/dev/pkg/jsonrpc), [`otel`](https://github.com/anomalyco/blood/blob/dev/pkg/otel), [`metrics`](https://github.com/anomalyco/blood/blob/dev/pkg/metrics)                                                                                                                         |
| Data formats              | [`toml`](https://github.com/anomalyco/blood/blob/dev/pkg/toml), [`yaml`](https://github.com/anomalyco/blood/blob/dev/pkg/yaml), [`csv`](https://github.com/anomalyco/blood/blob/dev/pkg/csv), [`cbor`](https://github.com/anomalyco/blood/blob/dev/pkg/cbor), [`msgpack`](https://github.com/anomalyco/blood/blob/dev/pkg/msgpack), [`proto`](https://github.com/anomalyco/blood/blob/dev/pkg/proto), [`md`](https://github.com/anomalyco/blood/blob/dev/pkg/md) |
| Compression and archives  | [`std.compress`](https://github.com/anomalyco/blood/blob/dev/std/compress) (deflate, gzip, zstd), [`lz4`](https://github.com/anomalyco/blood/blob/dev/pkg/lz4), [`xz`](https://github.com/anomalyco/blood/blob/dev/pkg/xz), [`snappy`](https://github.com/anomalyco/blood/blob/dev/pkg/snappy), [`zip`](https://github.com/anomalyco/blood/blob/dev/pkg/zip), [`tar`](https://github.com/anomalyco/blood/blob/dev/pkg/tar)                                        |
| Text                      | [`regex`](https://github.com/anomalyco/blood/blob/dev/pkg/regex), [`diff`](https://github.com/anomalyco/blood/blob/dev/pkg/diff), [`fuzzy`](https://github.com/anomalyco/blood/blob/dev/pkg/fuzzy), [`syntax`](https://github.com/anomalyco/blood/blob/dev/pkg/syntax)                                                                                                                                                                                              |
| Images, audio and math    | [`image`](https://github.com/anomalyco/blood/blob/dev/pkg/image), [`audio`](https://github.com/anomalyco/blood/blob/dev/pkg/audio), [`color`](https://github.com/anomalyco/blood/blob/dev/pkg/color), [`math`](https://github.com/anomalyco/blood/blob/dev/pkg/math)                                                                                                                                                                                                |

### Tools

The `blood` command builds, checks, lints, tests, benchmarks and profiles code. It also manages packages and includes a language server.

## Repository

| Directory                                                                             | Contents                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`examples/`](https://github.com/anomalyco/blood/blob/dev/examples/README.md)        | Small programs                                                                                                                                                                                                               |
| [`apps/`](https://github.com/anomalyco/blood/blob/dev/apps)                          | Applications including [`bgrep`](https://github.com/anomalyco/blood/blob/dev/apps/bgrep), [`bfd`](https://github.com/anomalyco/blood/blob/dev/apps/bfd) and [`bjq`](https://github.com/anomalyco/blood/blob/dev/apps/bjq) |
| [`std/`](https://github.com/anomalyco/blood/blob/dev/std)                            | Standard library                                                                                                                                                                                                             |
| [`pkg/`](https://github.com/anomalyco/blood/blob/dev/pkg)                            | First-party packages                                                                                                                                                                                                         |
| [`compiler/`](https://github.com/anomalyco/blood/blob/dev/compiler)                  | Self-hosting compiler                                                                                                                                                                                                        |
| [`bench/wasm/`](https://github.com/anomalyco/blood/blob/dev/bench/wasm/README.md)    | WebAssembly benchmarks                                                                                                                                                                                                       |
| [`skills/blood/`](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) | Instructions for coding agents                                                                                                                                                                                               |

## Issues and license

Bug reports and ideas are welcome in [issues](https://github.com/anomalyco/blood/issues). We're not taking outside pull requests. Report security problems [privately](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md).

Blood is [MIT licensed](https://github.com/anomalyco/blood/blob/dev/LICENSE).

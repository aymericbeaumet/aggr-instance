---
title: 'Wax: A User-Friendly Syntax for WebAssembly'
link: https://tarides.com/blog/2026-11-26-wax/
source: hnrss-org
published: 2026-12-04T15:12:21Z
updated: 2026-12-04T15:12:21Z
first_seen: 2026-12-04T18:55:51.321637215Z
authors:
- theanonymousone
content: extracted
html: 2026-12-04-wax-a-user-friendly-syntax-for-webassembly.html
remote_preview:
  url: https://tarides.com/blog/images/rosetta_stone-1360w.webp
---

The runtime of [wasm\_of\_ocaml](https://github.com/ocsigen/js_of_ocaml), the OCaml-to-WebAssembly compiler developed alongside js\_of\_ocaml, is nearly 27,000 lines of WebAssembly written by hand. It is the library of **primitives** that compiled OCaml code calls into for strings, polymorphic comparison, hashing, marshalling and effect handlers. Our 2025 work on making wasm\_of\_ocaml faster is described in [an earlier post](https://tarides.com/blog/2026-02-11-announcing-new-wasm-of-ocaml-optimisations/).

I wrote [Wax](https://github.com/ocsigen/wax) to offer another way to write that code: a Rust-like syntax for WebAssembly that compiles to exactly the same instructions. It comes with a toolchain, written in OCaml, that converts between Wax and WebAssembly's text and binary formats in every direction. Although it grew out of wasm\_of\_ocaml, Wax is meant for anyone who writes WebAssembly by hand.

## One function, three forms

**WebAssembly** (Wasm) is a compact binary instruction format for a **stack machine**: instructions take their operands from a stack and push their results back onto it. Every major browser ships a Wasm **engine**, and standalone engines such as Wasmtime run it outside the browser. A compiled program is called a **module**. The binary is not meant for human eyes, so the standard also defines a **text format**, WAT.

Here is a function that adds two numbers. As it ships in the binary, its body is seven bytes:

![The seven bytes 00 20 00 20 01 6a 0b, grouped by meaning: 00 says the function declares no extra locals, 20 00 is local.get 0, 20 01 is local.get 1, 6a is i32.add and 0b is end.](https://tarides.com/blog/images/wax-add-bytes~n7V2504YaZn1Yx19jxSKeg.svg)

Parameters count as local variables (**locals**): `local.get 0` and `local.get 1` read the two arguments, and the leading `00` says the function declares no locals beyond them.

In the text format, as a disassembler prints it, the same function reads:

```
(func $add (export "add") (param $x i32) (param $y i32) (result i32)
  (i32.add (local.get $x) (local.get $y)))
```

This is the *folded* form of the text format: each instruction wraps its operands, so the stack mostly stays out of sight. But each parenthesised form is still one instruction. Reading a local takes a `local.get`, and every operator carries its type: `i32.add` adds two 32-bit integers. The `(export "add")` makes the function callable from outside the module, from JavaScript for instance, under the name `add`.

And here it is in Wax:

```
#[export = "add"]
fn add(x: i32, y: i32) -> i32 {
    x + y;
}
```

The `#[export = "add"]` attribute is how Wax writes that export. Compiling the Wax version gives the seven bytes above, byte for byte.

## The trouble with 27,000 lines of WAT

The text format was designed so that a tool could print a binary and a human could check what the tool did. It was never meant for someone to sit down and write twenty-seven thousand lines of it.

Yet that is how the wasm\_of\_ocaml runtime is written: about fifty `.wat` files, all by hand, for reasons we explain at the end. Its maintainers, me included, work in S-expressions where every variable read is a `local.get` and every loop is a `loop` with a branch (`br`) back to its start.

The [WebAssembly GC proposal](https://github.com/WebAssembly/gc/blob/main/proposals/gc/Overview.md), now part of the standard, added structs, arrays, nullable references, subtyping and downcasts, all managed by the engine's garbage collector. They let wasm\_of\_ocaml represent OCaml values directly, rather than as bytes in a **linear memory**, the single flat array of bytes that Wasm programs otherwise manage themselves. They also make the text format wordier. Reading a field looks like this:

```
(struct.get $list $value (local.get $l))
```

And in Wax:

```
l.value
```

Both are the same two instructions, a `local.get` and a `struct.get`, and Wax can convert between the two syntaxes in either direction.

## What you write is what runs

Here is a complete function that walks a linked list and sums its values:

```
type list = { value: i32, next: &?list };

#[export = "sum"]
fn sum(l: &?list) -> i32 {
    let total: i32 = 0;
    while l is &list {
        total += l.value;
        l = l.next;
    }
    total;
}
```

Three bits of notation cover most of what you will meet in Wax code:

- `&t` is a reference to `t` that cannot be null, and `&?t` one that may be.
- `e is &t` is a type test, and `e as &t` a cast.
- Types are those of Wasm: `i32`, `i64`, `f32`, `f64`, and references.

`wax sum.wax -f wat` compiles it to the text format:

```
(type $list (struct (field $value i32) (field $next (ref null $list))))

(func $sum (export "sum") (param $l (ref null $list)) (result i32)
  (local $total i32)
  (local.set $total (i32.const 0))
  (loop $loop
    (if (ref.test (ref $list) (local.get $l))
      (then
        (local.set $total
          (i32.add (local.get $total)
            (struct.get $list $value (local.get $l))))
        (local.set $l (struct.get $list $next (local.get $l)))
        (br $loop))))
  (local.get $total)
)
```

Each Wax construct maps directly onto Wasm instructions and types. The `while` is a `loop` with a `br` back to its start, the `+=` is an `i32.add` followed by a `local.set`, and the type declaration is the struct definition.

The loop condition is a null test. `l is &list` becomes a `ref.test` against `&list`, a type that excludes null. Since `l` is declared as a `&?list`, the test fails only when `l` is null. Wasm also has an instruction that is true when a reference is null, `ref.is_null`, written `!l` in Wax, but the loop needs the opposite test.

## Three formats, every direction

![Three formats at the corners of a triangle: .wax, .wat and .wasm. Wax compiles to both WAT and Wasm, and both decompile back to Wax; WAT assembles to Wasm and Wasm disassembles to WAT. The two text formats, .wax and .wat, also have a format arrow back to themselves.](https://tarides.com/blog/images/wax-conversions~VTzKk9WQzUE2c8202Wc3Qg.svg)

Wax converts between any two formats, in both directions, and its formatter rewrites `.wax` and `.wat` files in place. Converting between the two text formats keeps comments and lays the code out the way the formatter does. It is all one binary:

```
wax input.wax -o output.wasm    # compile to binary
wax input.wax -f wat            # compile to text
wax program.wasm                # decompile a binary to Wax
wax input.wat                   # convert WAT to Wax
wax format -i input.wax         # reformat in place
wax check input.wax             # type-check only
```

## Running the compiler backwards

Compilers usually run one way. The most interesting engineering in Wax is in the reverse arrow. To show it at work, this is `caml_string_equal` from the wasm\_of\_ocaml runtime, as I wrote it. It implements OCaml's `String.equal`:

```
(func $caml_string_equal (export "caml_string_equal")
   (param $p1 (ref eq)) (param $p2 (ref eq)) (result (ref eq))
   (local $s1 (ref $bytes)) (local $s2 (ref $bytes))
   (local $len i32) (local $i i32)
   (if (ref.eq (local.get $p1) (local.get $p2))
      (then (return (ref.i31 (i32.const 1)))))
   (local.set $s1 (ref.cast (ref $bytes) (local.get $p1)))
   (local.set $s2 (ref.cast (ref $bytes) (local.get $p2)))
   (local.set $len (array.len (local.get $s1)))
   (if (i32.ne (local.get $len) (array.len (local.get $s2)))
      (then (return (ref.i31 (i32.const 0)))))
   (local.set $i (i32.const 0))
   (loop $loop
      (if (i32.lt_s (local.get $i) (local.get $len))
         (then
            (if (i32.ne (array.get_u $bytes (local.get $s1) (local.get $i))
                        (array.get_u $bytes (local.get $s2) (local.get $i)))
               (then (return (ref.i31 (i32.const 0)))))
            (local.set $i (i32.add (local.get $i) (i32.const 1)))
            (br $loop))))
   (ref.i31 (i32.const 1)))
```

Running it through `wax` gives:

```
#[export]
fn caml_string_equal(p1: &eq, p2: &eq) -> &eq {
    if p1 == p2 {
        return 1 as &i31;
    }
    let s1 = p1 as &bytes;
    let s2 = p2 as &bytes;
    let len = s1.length();
    if len != s2.length() {
        return 0 as &i31;
    }
    let i = 0;
    while i <s len : (i += 1) {
        if s1[i] as i32_u != s2[i] as i32_u {
            return 0 as &i31;
        }
    }
    1 as &i31;
}
```

A bare `#[export]` exports the function under its own name. In wasm\_of\_ocaml, `&eq` is the type of any OCaml value. Values that are not allocated, such as integers and booleans, are `&i31`: 31-bit integers packed into a reference, so `1 as &i31` is OCaml's `true`. A string is a `&bytes`, an array of 8-bit integers.

Some of the notation comes from Wasm itself. A Wasm `i32` is just 32 bits, which can be read either as an unsigned integer or as a signed one in two's complement. Operations whose result depends on the reading come in two versions: `<s` is signed less-than (`i32.lt_s`), and `<u` its unsigned counterpart (`i32.lt_u`).

Wasm has no 8-bit values either: an array can store bytes, but reading one widens it to an `i32`, and the read must say how to interpret the byte. `s1[i] as i32_u` reads it as unsigned, between 0 and 255, which fills the upper 24 bits with zeros (**zero extension**, `array.get_u`). `s1[i] as i32_s` would read it as signed, between −128 and 127, which copies its top bit into them (**sign extension**, `array.get_s`).

Now look at what the decompiler had to do to get there:

- **Locals moved to where they are used.** The text format declares every local at the top of the function. In Wax, each one became a `let` at its first assignment.
- **The loop became a `while`.** The decompiler recognised the `loop` ending in `br $loop` as a `while`. The increment, which must sit just before the jump back, moved into the loop header as a continue-expression, the `: (i += 1)` part, so the body holds only the body.
- **Redundant types disappeared.** `s1` and `s2` carry no annotation, because the casts already say what they are.

WAT puts a `local.get` on every variable read and a type on every operator, and declares locals far from where they are used. Wax avoids all three, so across the whole file, about 480 lines of WAT shrink to about 320 lines of Wax that are easier to read as well as shorter. The result type-checks and compiles back.

### Decompile, recompile, same instructions

The reverse arrow is how a project with an existing `.wat` codebase gets to try Wax at all, so it has to be trustworthy, and "the module still does the same thing" is not good enough.

A round trip, decompiling and then recompiling, gives back the same *instruction stream*: for `string.wat`, all instructions, in the same order. Only names and numbering may change, and a running module cannot tell the difference. A local gets a new index when its declaration moves, and a function that was anonymous in the binary gets a name.

By default, the decompiler also tidies up a few idioms, reshaping a sequence into an equivalent one: an `i32.eq` followed by `i32.eqz` (a test for zero) becomes a single `!=`, and a cast that cannot fail is dropped. `--faithful` turns this off, so the result recompiles instruction for instruction, and a nightly fuzzing run holds it to that on machine-generated modules, unreachable code included. The default mode is checked on behaviour instead: modules from the official WebAssembly test suite go to Wax and back, and the suite's assertions are re-run against the result.

## Errors, tools and editors

Wax has its own type checker, so a mistake is reported in your source, at the exact spot, rather than as a validation failure when an engine loads the module:

```
Error: This operator cannot be applied to operands of types i32 and f64.
 ──➤  hello.wax:3:7
1 │ #[export = "add"]
2 │ fn add(x: i32, y: f64) -> i32 {
3 │     x + y;
  ·       ^
4 │ }
```

I put a lot of effort into making messages like this one clear. Each of the hundreds of places where the parser can fail has its own message, saying what was expected there and, when an unclosed bracket is the likely cause, pointing back at it. These messages are generated from the grammar, with just a few written by hand, so they keep up as the language evolves. Automated checks make sure each one talks about what you wrote, statements and brackets rather than the parser's internals, and that what it says was expected is correct. Type errors get the same care.

Beyond type checking, Wax has:

- a formatter, and configurable lints that warn about suspicious code;
- conditional compilation, to include or leave out code depending on build flags;
- source maps, to step through the generated Wasm in browser DevTools.

You also get editor support. The [VS Code extension](https://marketplace.visualstudio.com/items?itemName=wax-wasm.wax) runs the whole toolchain inside the editor, compiled to WebAssembly, so there is nothing else to install, and it works the same in desktop VS Code and on [vscode.dev](https://vscode.dev). Neovim and Emacs get syntax highlighting from a tree-sitter grammar, and the rest from `wax lsp`, a server for the Language Server Protocol (LSP) that most editors support: diagnostics as you type, types on hover, go to definition, find references, rename and completion. Any other editor with LSP support can use the same server.

None of this is reserved for `.wax` files. `.wat` files get the same type checking, with the same care in the messages. A type error underlines both the value of the wrong type and the instruction that expected another one:

```
Error:
  Type mismatch: this produces a value of type f64, but type i32 is expected.
 ──➤  bad.wat:3:30
1 │ (module
2 │   (func (export "f") (param $x i32) (result i32)
3 │     (i32.add (local.get $x) (f64.const 1))))
  ·                              ^^^^^^^^^^^
  ·      ^^^^^^^ expected here
```

They also get the formatter, the lints, conditional compilation, source maps, and the same editor support, so a project can use all of this on its existing `.wat` files.

## Why not OCaml? Why not Rust?

OCaml programmers often ask why the runtime is not written in OCaml. Much of it exists to do what OCaml code cannot. Polymorphic comparison, hashing and marshalling walk any value whatever its type, so they must distinguish between the Wasm structs, arrays, `&i31` references and JavaScript values that represent it. Other primitives talk to the JavaScript environment the program runs in. OCaml compiled by wasm\_of\_ocaml only ever sees OCaml values, never the Wasm types behind them.

An OCaml **DSL**, a library of OCaml functions that build Wasm instructions, would let the runtime be written in OCaml after all. But the code would be harder to read: built from function calls, one per instruction, it would look much like WAT, where Wax can write `l.value`. And only OCaml programmers could use it. Wax is meant for anyone who writes Wasm by hand, which is also why its syntax follows Rust rather than OCaml.

C and Rust both compile to Wasm, and they are the right tool for many applications, but not for a runtime like wasm\_of\_ocaml's, for two reasons.

First, they target the wrong half of Wasm. C and Rust compile to linear memory, which they manage with their own allocator. They have no way to express the GC proposal's structs, arrays and references, which the engine manages, and those are the values the OCaml runtime works on. A string is a GC array, a record is a GC struct, and a runtime primitive receives them as references and returns references.

The second reason is control. The runtime must decide exactly which types, casts and instructions the engine sees, because they are the contract with the code the OCaml compiler generates. `caml_string_equal`, for instance, must take two `&eq` and return an `&eq`, and must read a string as the `&bytes` array the compiled code allocated. A compiler from a higher-level language makes those choices itself, the way a C compiler picks the machine instructions of a native program. Control over them means writing at the level of assembly, which for Wasm is WAT, or Wax.

Wax makes no choices of its own. Every construct stands for a Wasm instruction or type, and you can check by reading the WAT it produces.

## Next: the wasm\_of\_ocaml runtime

Wax is still young, at release 0.3, but wasm\_of\_ocaml already uses it: its CI runs every runtime `.wat` file through Wax, so the runtime is type-checked and linted on each change. The next step is to switch to Wax for parsing those files when building wasm\_of\_ocaml. Moving the runtime itself to Wax syntax comes later, and it will come down to running the decompiler: the whole runtime already converts to Wax that type-checks and compiles back, conditional compilation included, and shrinks from nearly 27,000 lines to about 21,000.

## Try it

The quickest way in is the [playground](https://ocsigen.org/wax/playground.html). It runs the compiler in your browser, with nothing to install and nothing running on a server. Type Wax on the left and watch the WAT and the diagnostics update live on the right, or paste in a `.wat` file and read it the other way.

When you are ready to install it:

```
opam install wax    # or: npm install -g @wax-wasm/wax
```

or grab a prebuilt binary from the [releases](https://github.com/ocsigen/wax/releases/latest). In VS Code, install the Wax extension from the Marketplace; for Neovim, Emacs and other editors, the [editor guide](https://ocsigen.org/wax/editor.html) has ready-made configurations. The [documentation](https://ocsigen.org/wax/) has the language guide, the full Wax-to-WebAssembly correspondence and the CLI reference, and the code is on [GitHub](https://github.com/ocsigen/wax) under Apache-2.0.

## Until Next Time

If you write WebAssembly by hand, or read what your compiler emits, give Wax a try, and tell us on the [issue tracker](https://github.com/ocsigen/wax/issues) where it falls short.

You can connect with us on [Bluesky](https://bsky.app/profile/tarides.com), [Mastodon](https://mastodon.social/@tarides), [Threads](https://www.threads.net/@taridesltd), and [LinkedIn](https://www.linkedin.com/company/tarides) or sign up for our mailing list to stay updated on our latest projects. We look forward to hearing from you!

---
title: 'apfmt: A Pretty Expressive Rust formatter'
link: https://spirali.github.io/blog/apfmt/
source: lobste-rs
published: 2026-12-15T02:49:59Z
updated: 2026-12-15T02:49:59Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- spirali.github.io via epidemian
labels:
- rust
summary: Comments
content: extracted
html: 2026-12-15-apfmt-a-pretty-expressive-rust-formatter.html
remote_preview:
  url: https://spirali.github.io/blog/apfmt/doc.png
---

December 11, 2026

*Edit (2026-12-14): Small updates*

A few months ago, I realized that I did not really know how code formatters work. So I started reading papers. I expected to find one classic paper from the 80s, with a standard approach that everybody uses with small tweaks. To my surprise, the best ideas turned out to be much younger.

One of them was *A Pretty But Not Greedy Printer* (2017) [\[paper\]](https://doi.org/10.1145/3110250). Classic pretty printers, like Wadler's *prettier printer* and its many descendants, decide greedily from left to right: a group stays on one line if it fits there, and the choice is never revisited, even when it makes the rest of the code worse. This paper instead looks at all possible layouts at once and keeps only the useful ones (a Pareto frontier). I loved the idea and fell straight into the rabbit hole. Just for fun, I wrote a prototype of a Rust formatter based on it. Along the way, I noticed that translating the Rust syntax tree into its operators was a bit clumsy. Then I discovered *A Pretty Expressive Printer* (2023) [\[paper\]](https://arxiv.org/abs/2310.01530), which fit the job much better.

The result is [**apfmt**](https://github.com/spirali/apfmt), a Rust formatter written from scratch and built on these ideas. I wrote it for fun and to learn, but it works much better than I expected:

- It compares whole layouts instead of deciding by local rules, so it can find better layouts.
- It keeps comments that `rustfmt` silently drops.
- It gives up less often than `rustfmt`, and when it does, it tells you.
- On my laptop (16 cores) `cargo apfmt` is 2-4× faster than `cargo fmt`, because it uses all threads. On one thread, the formatting itself is 1.3-3× slower.

`apfmt` is still experimental. If you want to try it:

```shellscript
cargo install apfmt        # installs `apfmt` and `cargo-apfmt`
cargo apfmt                # format the package in place
```

The first part of this post shows how `apfmt` compares to `rustfmt`. The rest explains how it works.

## Comparison with `rustfmt`

`apfmt` is built on these principles:

- `apfmt` follows the [Rust Style Guide](https://doc.rust-lang.org/style-guide/), with a few exceptions.
- `apfmt` is quite compatible with `rustfmt`, but 100% compatibility is not a goal. When the two differ:
  - If the `apfmt` output is better, the difference is intended.
  - If both are equally good and matching `rustfmt` is cheap, it is a bug.
  - If both are equally good and matching `rustfmt` is expensive, it stays as it is.
  - If the `apfmt` output is worse, it is a bug.

The differences between `apfmt` and `rustfmt` are listed on [a separate page](https://spirali.github.io/apfmt/), which also covers the unstable 2027 style edition of `rustfmt`. For all the examples in this post, `rustfmt` gives the same output in the 2024 and 2027 style editions.

`apfmt` also reads `rustfmt.toml` and follows its options where it can.

### Notable output differences

#### Comparing whole layouts

`rustfmt` decides many things by local rules, without seeing how the rest of the statement turns out. A good example is the right side of `=`: `rustfmt` moves it to the next line when, on the line of `=`, its first line would end with `(`, `{` or `[`, and on the next line it would not. Here, that decision means that the chain no longer fits on one line, so it is broken before every element (the statement is inside a method, indented by 8 columns; at other indentations, `rustfmt` may choose a different layout):

apfmt

```rust
req.data = self.handle_data.request_callbacks.borrow_mut().insert(
    RequestCallbackState::Write(WriteRequestCallbackState {
        isolate: unsafe { scope.as_raw_isolate_ptr() },
        req_wrap_obj: v8::Global::new(scope, req_wrap_obj),
        stream_handle,
    }),
);
```

rustfmt

```rust
req.data =
    self.handle_data
        .request_callbacks
        .borrow_mut()
        .insert(RequestCallbackState::Write(WriteRequestCallbackState {
            isolate: unsafe { scope.as_raw_isolate_ptr() },
            req_wrap_obj: v8::Global::new(scope, req_wrap_obj),
            stream_handle,
        }));
```

`apfmt` has no such rule. Both layouts are among the candidates, and `apfmt` compares them by what they really cost, not by a local guess. It simply picks the one with fewer lines (7 instead of 9). How it gets there is shown in [From Rust to Doc](https://spirali.github.io/blog/apfmt/#from-rust-to-doc).

Comments are a much bigger pain than I ever imagined (more about that in [Comments in the Doc](https://spirali.github.io/blog/apfmt/#comments-in-the-doc)). Two comments can follow each other, and the right formatting often depends on the text inside: what the comment is about and how it connects to the code around it.

So I would understand if comments were sometimes formatted in a weird way. But in many places, `rustfmt` silently drops them, e.g. around `->`, inside parenthesized types, or inside `use` declarations. In the case of `use a::{/* empty */};`, it drops the whole declaration. As far as I know, `apfmt` keeps every comment, even though it costs a lot of complexity in the code that turns the syntax tree into a Doc.

Input

```rust
fn around_arrow() /* a */ -> /* b */ u32 {}
type T = &(
    // c
    dyn A
);
use a::d as /* r */ e;
use a::{/* empty */};
```

apfmt

```rust
fn around_arrow() /* a */ -> /* b */ u32 {}
type T = &(
    // c
    dyn A
);
use a::d as /* r */ e;
use a::{/* empty */};
```

rustfmt

```rust
fn around_arrow() -> u32 {}
type T = &(dyn A);
use a::d as e;
```

When a multi-line block comment moves, `apfmt` keeps the columns of its lines relative to its start, so aligned text keeps its shape. `rustfmt` reindents every line to the indentation of the code:

Input

```rust
fn f() {
    let x = 10;   /* a
                      a
                       a */
}
```

apfmt

```rust
fn f() {
    let x = 10; /* a
                    a
                     a */
}
```

rustfmt

```rust
fn f() {
    let x = 10; /* a
    a
    a */
}
```

One more improvement: both formatters align trailing comments, but `rustfmt` aligns them to the widest item, however far right that pushes the comments. `apfmt` leaves out a few items that are much wider than the rest (more than 40 columns by default, configurable with `trailing_comment_align_threshold`):

apfmt

```rust
enum E {
    A = 1,  // a
    Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb = 2, // b
    Cc = 3, // c
    D = 4,  // d
}
```

rustfmt

```rust
enum E {
    A = 1,                                                                 // a
    Bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb = 2, // b
    Cc = 3,                                                                // c
    D = 4,                                                                 // d
}
```

#### Do not give up

When `rustfmt` cannot find a layout that it likes, it often gives up and copies the code as written, including its indentation and spacing, without saying a word. A typical trigger is a comment in an unusual place (look at the line with `compute`):

apfmt

```rust
fn f() {
    let x =
        // c
        compute(a, b);
}
```

rustfmt

```rust
fn f() {
    let x =
      // c
      compute(    a,b    );
}
```

A line that cannot fit (e.g. a long string literal) is just one overflowing line for `apfmt`, and the code around it is formatted as usual. In `rustfmt`, one such line often leaves the whole expression unformatted:

apfmt

```rust
let w = xs
    .iter()
    .map(|c| {
        let s =
            "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
        s
    })
    .collect::<Vec<_>>();
```

rustfmt

```rust
let w = xs.iter().map(|c| {
    let s = "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
    s
}).collect::<Vec<_>>();
```

`apfmt` gives up in fewer places than `rustfmt`: only on syntax it does not support yet (mostly nightly features, `try` blocks, an attribute on an expression, a comment after a leading `|` in a pattern). It copies such code with only the indentation adjusted, and it says so: each such place is reported as a warning, and `--unsupported error` turns it into an error. Like `rustfmt`, it leaves macro calls whose arguments are not ordinary expressions (except `cfg_select!`), `macro_rules!` matchers, and code under `#[rustfmt::skip]` as written, without a warning.

Many more differences, some of them just matters of taste, are listed on [the separate page](https://spirali.github.io/apfmt/).

## How it works: splitting formatting from choosing the layout

We start with a simplified version, close to the one described in *A Pretty Expressive Printer*. The extensions used in the real implementation of `apfmt` come later, in [Beyond the paper](https://spirali.github.io/blog/apfmt/#beyond-the-paper).

As described in both papers, the work of `apfmt` is split into two independent parts:

1. **Formatting** knows Rust. It says *which layouts are possible*, but it does not choose between them (except where a layout can be quickly rejected by a local decision).
2. **Resolver** knows nothing about Rust. It only chooses the best layout.

The catch is that we cannot do this split naively. Let us see why on a simple function call, `my_f(1, 2, 3)`. It has two possible layouts:

Single line

```rust
my_f(1, 2, 3)
```

Separate lines

```rust
my_f(
    1,
    2,
    3,
)
```

When function calls are nested, the number of combinations grows exponentially. And it is even messier than that: nesting itself brings new ways to format the code. For example, the inner call can go on its own line, or it can *hug* the outer one:

on its own line

```rust
my_function(
    g(1, 2, 3),
)
```

hugged

```rust
my_function(g(
    1, 2, 3,
))
```

Everything gets much more complicated with the rules for closures, for placing comments, for breaking macro calls like `vec![...]`, and many others. And we are still talking only about function calls!

### The intermediate language: Doc

So the formatting part cannot hand the resolver a list of all layouts: there are far too many of them. It needs a compact way to describe them, and for this, it uses a small language called *Doc*. For example, both layouts of `my_f(1, 2, 3)` can be written as:

```plain
(concat "my_f("
        (alt "1, 2, 3"
             (concat (nest (concat \n "1," \n "2," \n "3,")) \n))
        ")")
```

A program in Doc describes a set of strings: the possible layouts of the code. It is basically a context-free grammar without recursion, so it describes only a finite set of layouts. The basic operations are:

- **Text** and **new line**: `"abc"`, `\n`
- **Concat**: joins things one after another. `(concat "ab" "cd")` gives `"abcd"`.
- **Alt**: a choice. `(alt "ab" "cd")` gives two layouts: `"ab"` and `"cd"`.
- **Nest**: indents the new lines inside it by 4 spaces. `(nest (concat "ab" \n "cd"))` gives `"ab\n....cd"` (`.` stands for a space here).

A slightly more complex example has five layouts:

```plain
(alt (concat (alt "x" "y") (alt "1" "2")) "z")  =>  x1, x2, y1, y2, z
```

Let us show the power of this on paragraph wrapping. It is directly related to Rust formatting: for example, the names inside `use a::{...}` are wrapped this way, with a few extra rules.

Between every two words, there is a choice: a space or a new line. We write it as `X = (alt " " \n)`.

```plain
(concat "aaa" X "bbb" X "ccc" X "ddd" X ...)
```

With *n* words, there are 2^(n-1) layouts, but the Doc stays small: it grows only linearly with the number of words. This also gives us a chance to build a resolver that finds the best layout without checking the layouts one by one.

The Doc is not a tree but a DAG (a directed graph without cycles): the same sub-document can be used by many alternatives, and it is stored only once. This is how a small structure describes exponentially many layouts. Here is the Doc of a shorter call, `f(1, 2)`, again with two layouts: on a single line, or every argument on its own line. Both alternatives share the arguments:

![](https://spirali.github.io/blog/apfmt/doc.png)

### The resolver

The resolver computes the layouts of each node from the layouts of its children. It does not compute all of them, only the *useful* ones. To compare layouts, it reduces each one to three numbers:

- **Badness**: the overflow, i.e. how much the layout goes over the page width.
- **Height**: the number of lines.
- **Last line length**: the number of characters on the last line.

![](https://spirali.github.io/blog/apfmt/layout.png)

Now we can compare layouts in two dimensions:

- **Cost**: the pair (badness, height), compared lexicographically, so any overflow is worse than any number of lines.
- **Last line length**: shorter is better, because more code can follow on the same line.

If layout A is not worse than layout B in either dimension, B can be thrown away: whatever follows, A is at least as good. The layouts that are left form a *Pareto frontier*: in it, a better cost always comes with a longer last line.

The size of the frontier is roughly bounded by the page width: the last line can end only at so many columns, and for each of them at most one layout can stay, the cheapest one. In practice, the frontier is much smaller and stays below 10. The only exception is [`weird-exprs.rs`](https://github.com/rust-lang/rust/blob/master/tests/ui/expr/weird-exprs.rs), a test file of deliberately strange expressions from the Rust compiler, where it reaches 20.

Here are the frontier sizes on a corpus of 41 crates, most of them well known:

![](https://spirali.github.io/blog/apfmt/frontier-sizes.png)

(Some frontiers are empty. This is because `apfmt` adds operators that can rule out every layout of a node.)

### The resolver in action

Let us return to the paragraph wrapping example and set the page width to 8. In the tables, `_` stands for a space and ⏎ for a new line.

```plain
(concat "aaa" X "bbb" X "ccc") where X = (alt " " \n)
```

At column 0, `"aaa"` has just one layout:

| Layout | Badness | Lines | Last line |
| ------ | ------- | ----- | --------- |
| `aaa`  | 0       | 1     | 3         |

Then `X` at column 3 gives two layouts:

| Layout | Badness | Lines | Last line |
| ------ | ------- | ----- | --------- |
| `_`    | 0       | 1     | 4         |
| ⏎      | 0       | 2     | 0         |

Neither of them is better in both dimensions: the first one has cost (0, 1) and last line 4, the second one has cost (0, 2) and last line 0. So both stay on the Pareto frontier.

If we concatenate these two layout sets, we get:

| Layout | Badness | Lines | Last line |
| ------ | ------- | ----- | --------- |
| `aaa_` | 0       | 1     | 4         |
| `aaa`⏎ | 0       | 2     | 0         |

Then we add `"bbb"` and another `X`. This time, `X` is evaluated at two different columns, 7 and 3, one for each layout so far:

| Layout       | Badness | Lines | Last line | Kept |
| ------------ | ------- | ----- | --------- | ---- |
| `aaa_bbb_`   | 0       | 1     | 8         | ✅    |
| `aaa_bbb`⏎   | 0       | 2     | 0         | ✅    |
| `aaa`⏎`bbb_` | 0       | 2     | 4         | ❌    |
| `aaa`⏎`bbb`⏎ | 0       | 3     | 0         | ❌    |

We can safely remove the 3rd and 4th rows, because the second row dominates them: its cost (0, 2) and last line 0 are at least as good as anything they can offer.

Finally, we add `"ccc"` to the two remaining layouts:

| Layout          | Badness | Lines | Last line |
| --------------- | ------- | ----- | --------- |
| `aaa_bbb_ccc`   | 3       | 1     | 11        |
| `aaa_bbb`⏎`ccc` | 0       | 2     | 3         |

The first layout now overflows the page. The second one is better in both dimensions: it has no overflow and a shorter last line. So the first one is thrown away, and the second one is the result.

### Caching: why the column matters

Evaluating the same node again and again can easily cause an exponential explosion, so the resolver caches the result of each node. But the result of a node depends on where it starts. Let us look at the example again, this time at its last part, `T = (concat X "ccc")`. The part before it, `"aaa" X "bbb"`, has two layouts on the frontier: `aaa_bbb`, ending at column 7, and `aaa`⏎`bbb`, ending at column 3. So `T` is evaluated twice, at two different columns:

| `T` at column 7 | Badness | Lines | Last line | Kept |
| --------------- | ------- | ----- | --------- | ---- |
| `_ccc`          | 3       | 1     | 11        | ❌    |
| ⏎`ccc`          | 0       | 2     | 3         | ✅    |

| `T` at column 3 | Badness | Lines | Last line | Kept |
| --------------- | ------- | ----- | --------- | ---- |
| `_ccc`          | 0       | 1     | 7         | ✅    |
| ⏎`ccc`          | 0       | 2     | 3         | ✅    |

The same node gives different sets of layouts: at column 7, the space pushes `ccc` over the page width, so only the line break survives, while at column 3 both layouts survive. So the cache key cannot be just the node. It must be the node together with the column (and the indentation, which decides where the text after a new line starts).

This is also the main difference from *A Pretty But Not Greedy Printer*. There, a node is evaluated only once, without knowing its column, so the cache key is just the node. The price is that each layout must also remember the width of its widest line. This adds a third dimension to the frontier, and a 3D frontier can grow much larger. *A Pretty Expressive Printer* pays with more cache entries (one for each column where a node is reached), and in exchange it keeps the frontier two-dimensional and small.

## Beyond the paper

The idea of *A Pretty Expressive Printer* is small and clean, but a full-featured Rust formatter needs a few more ingredients.

### Pipeline overview

The paper covers the core: building the Doc and resolving it (the yellow boxes). The whole pipeline of `apfmt` has a few more steps around it:

![](https://spirali.github.io/blog/apfmt/pipeline.png)

1. **Parse**: the source code is parsed into a syntax tree.
2. **Normalize**: changes that are more than layout, like sorting `use` and `mod` declarations. The result is again source code.
3. **Reparse**: if the normalization changed anything, the new source code is parsed again. Otherwise this step is skipped.
4. **Build the Doc**: the syntax tree is translated into a Doc with all the possible layouts. This is the only step that knows the Rust formatting rules.
5. **Resolve**: the resolver picks the best layout from the Doc.
6. **Align comments**: trailing comments of consecutive lines are aligned into one column. This never changes a line break, so it can run after the layout is chosen.
7. **Output**: the chosen layout is written as text.

Steps 4-7 run separately for each top-level item (a function, an `impl` block, ...), so only the Doc of one item is in memory at a time.

First, we need a syntax tree. I chose the parser of rust-analyzer: unlike the rustc parser, it keeps all comments in the tree. (Even so, comments were a big pain in the implementation, as we will see below.)

Next comes normalization. Simple normalizations, like adding or removing trailing commas, fit nicely into the "pretty expressive" machinery, so they are done there. More complex ones, like sorting `use` and `mod` declarations, need a separate step. Fortunately, they do not depend on any layout decision, so they can run before the Doc is built. Their output is again full source code, which is parsed again.

I have also added more Doc nodes (see below) and a richer cost. In the end, the cost has three parts:

1. **Badness**: for each line that goes over the page width, its overflow in columns plus a constant 20 (the `overflow_line_penalty` option).
2. **Line cost**: a cost whose currency is lines. Each line adds 1, and some operators add more, to express a preference that is worth some lines. An example is a penalty for splitting something the Style Guide wants on one line, like a generics clause. (The [Rust Style Guide](https://doc.rust-lang.org/style-guide/) is the official description of the default Rust style; `rustfmt` follows it, and so does `apfmt`.)
3. **Weak preference**: decides between layouts that are equal in everything else. It is used for fine-tuning.

In the original paper, the authors add the square of the overflow to the badness. This did not work well for me: squaring makes a large overflow very expensive, so the formatter is willing to accept new small overflows just to slightly reduce a big one, which is usually unavoidable anyway.

Here is a real case from [polars](https://github.com/pola-rs/polars) (`decimal.rs`, inside `fn add`, so the statement starts at column 8). Two of the `polars_err!(...)` calls have a long message. They are copied unchanged and are too long at any indentation. We compare two layouts:

- **A**: the right side stays on the line of `=`, and the closure is hugged. The closure body is indented 4 columns less, so the two long lines overflow a bit less. But the first line now ends at column 101, so it overflows too.
- **B**: the right side moves to the next line. Every line that can fit within 100 columns does, and only the two unavoidable lines are 4 columns deeper.

A: hugged closure

```rust
        let phys = broadcast_try_binary_elementwise(self.physical(), rhs.physical(), |opt_l, opt_r| {
            let (Some(l), Some(r)) = (opt_l, opt_r) else {
                return PolarsResult::Ok(None);
            };
            let ls = dec128_rescale(l, left_s, prec, scale).ok_or_else(|| {
                polars_err!(ComputeError: "overflow in Decimal cast for {l} from scale {left_s} to {scale}")
            })?;
            let rs = dec128_rescale(r, right_s, prec, scale).ok_or_else(|| {
                polars_err!(ComputeError: "overflow in Decimal cast for {r} from scale {right_s} to {scale}")
            })?;
            let ret = dec128_add(ls, rs, prec).ok_or_else(|| {
                polars_err!(ComputeError: "overflow in decimal addition for {ls} + {rs}")
            })?;
            Ok(Some(ret))
        });
```

B: right side on the next line (apfmt)

```rust
        let phys =
            broadcast_try_binary_elementwise(self.physical(), rhs.physical(), |opt_l, opt_r| {
                let (Some(l), Some(r)) = (opt_l, opt_r) else {
                    return PolarsResult::Ok(None);
                };
                let ls = dec128_rescale(l, left_s, prec, scale).ok_or_else(|| {
                    polars_err!(ComputeError: "overflow in Decimal cast for {l} from scale {left_s} to {scale}")
                })?;
                let rs = dec128_rescale(r, right_s, prec, scale).ok_or_else(|| {
                    polars_err!(ComputeError: "overflow in Decimal cast for {r} from scale {right_s} to {scale}")
                })?;
                let ret = dec128_add(ls, rs, prec).ok_or_else(|| {
                    polars_err!(ComputeError: "overflow in decimal addition for {ls} + {rs}")
                })?;
                Ok(Some(ret))
            });
```

| Layout                         | Overflowing lines end at | Squared overflow       | Overflow + 20 per line |
| ------------------------------ | ------------------------ | ---------------------- | ---------------------- |
| A: hugged closure              | 101, 108, 109            | 1² + 8² + 9² = **146** | 3·20 + 18 = 78         |
| B: right side on the next line | 112, 113                 | 12² + 13² = 313        | 2·20 + 25 = **65**     |

With squares, A wins: pushing a line that is already 8 columns over by 4 more columns costs 12² − 8² = 80, far more than the 1 column of a line that would otherwise fit. The deeper the unavoidable line, the stronger this effect. With a linear overflow and a constant for each overflowing line, moving a line by 4 columns costs 4, whatever its length, and one more overflowing line costs 20. So B wins.

The original paper also adds custom penalties to the badness. I keep the badness for the overflow only, and the custom penalties go into two separate parts next to it: the line cost and the weak preference. The line cost also counts the lines (each line adds 1), so there is no separate height. This has a few advantages:

- Overflow is always bad: no custom preference can outweigh it.
- A strong custom preference has an explicit currency: lines. It trades lines for a preferred layout, e.g. "avoid this layout unless it saves more than two lines".
- A weak preference allows small fine-tuning without the risk of interfering with the main preferences, and it spares me some tuning of magic constants.

We still keep a 2D frontier: the three numbers together form one dimension, the cost, which is just a longer tuple, ordered lexicographically.

### From Rust to Doc

So far, the Doc has come from nowhere. Let us look at how the formatting part builds it for a real statement:

```rust
req.data = self.handle_data.request_callbacks.borrow_mut().insert(
    RequestCallbackState::Write(WriteRequestCallbackState {
        isolate: unsafe { scope.as_raw_isolate_ptr() },
        req_wrap_obj: v8::Global::new(scope, req_wrap_obj),
        stream_handle,
    }),
);
```

The formatter uses two rules here. First, the right side of `=` either stays on the line of `=`, or it moves to the next line, block-indented. The next line is used only when it saves lines, so it gets a penalty measured in lines: it must save at least two lines, or one line when the chain hugs its last call (as in `rustfmt`). Second, the method chain has two layouts of its own:

- **HUG**: the chain stays on one line and only the arguments of the last call are broken:

  ```rust
  self.handle_data.request_callbacks.borrow_mut().insert(
      RequestCallbackState::Write(WriteRequestCallbackState {
          isolate: unsafe { scope.as_raw_isolate_ptr() },
          req_wrap_obj: v8::Global::new(scope, req_wrap_obj),
          stream_handle,
      }),
  )
  ```

- **VERT**: one element per line:

  ```rust
  self.handle_data
      .request_callbacks
      .borrow_mut()
      .insert(RequestCallbackState::Write(WriteRequestCallbackState {
          isolate: unsafe { scope.as_raw_isolate_ptr() },
          req_wrap_obj: v8::Global::new(scope, req_wrap_obj),
          stream_handle,
      }))
  ```

The Doc of the right side then looks like this (simplified):

![](https://spirali.github.io/blog/apfmt/doc-rhs.png)

`C` is a large constant, a cost higher than any realistic number of lines (in `apfmt`, it is worth 1000 lines). `KeepTogether` adds it only to those layouts of its node that span more lines. In the next-line branch, the new line is outside of `KeepTogether`, so FLAT on the next line does not pay it. `KeepTogether` is placed on selected nodes (patterns, chain elements, generics, both sides of `=`, ...), so `C` in effect counts the broken nodes: the resolver minimizes this number first and the lines second. A layout that breaks one node fewer wins, even if it takes more lines elsewhere. For example, a short match arm pattern is not broken just to give the body more room.

The halves in the penalties prevent ties. With ½, saving exactly one line is enough for the next line to win; with 1½, it must save two.

FLAT, HUG and VERT are each used in two places, but they are the same DAG nodes, built only once. HUG and VERT also share the node for the arguments of `insert`. The formatter does not decide anything: it only says that six layouts exist and what each one costs.

Here, neither FLAT fits: on one line, the right side is far longer than 100 columns (the default page width), whether it starts on the line of `=` or on the next one. And the resolver compares the overflow before the lines. The other four layouts span more lines, so all of them pay the same `C`. In this statement, `C` decides nothing; only the lines and the penalties do:

| Layout                    | Lines | Penalty | Total     |
| ------------------------- | ----- | ------- | --------- |
| same line, FLAT           | 1     | 0       | overflows |
| next line, FLAT           | 2     | 0       | overflows |
| same line, HUG            | 7     | C       | **C + 7** |
| same line, VERT           | 8     | C       | C + 8     |
| next line, HUG            | 8     | C + ½   | C + 8½    |
| next line, VERT (rustfmt) | 9     | C + 1½  | C + 10½   |

The last row is what `rustfmt` produces, as shown in [the comparison](https://spirali.github.io/blog/apfmt/#comparing-whole-layouts).

A layout can be thrown away only when another layout is at least as good in both dimensions of the frontier: the cost and the column where the last line ends. Same line HUG has the lowest cost (C + 7) and the shortest last line (`);`). So it beats every other layout in both, and the others are thrown away as soon as they meet it in an `Alt`. The result has 7 lines instead of 9.

If the cheapest layout ended further right, the others could not be thrown away yet, because text that follows on the same line might not fit after it. They would all stay until the statement is complete, and then the cheapest one would win.

### New operators

The Rust rules also need more Doc operators than the paper has. Here are three of them, each with the problem it solves:

#### Flat

Some things must stay on a single line. For example, the `if` guard of a match arm must not be broken while it stays on the line of the pattern: if it does not fit there, it moves to a line of its own. The obvious implementation is a filter that drops all layouts that span more lines. But take `(flat (alt A B))`, evaluated near the right edge of a 100-column page:

|   | Layout                   | Badness | Lines | Last line |
| - | ------------------------ | ------- | ----- | --------- |
| A | `f(aaaa, bbbb)`          | 4       | 1     | 104       |
| B | `f(`⏎`aaaa,`⏎`bbbb,`⏎`)` | 0       | 4     | 1         |

B has no overflow and ends further left, so it dominates A, and the frontier throws A away. Then the filter drops B, and nothing is left, although A was a valid single-line layout. That is why `Flat` is not a filter: it sets a flag in the evaluation context, and under this flag, a new line has no layout at all. B is never built, so it cannot push A out.

#### ShortLastLine

This operator answers one question: where do the elements of a chain go when the root of the chain is broken into more lines? In `foo(a, b).bar().baz()`, the root is `foo(a, b)`, and the elements are `.bar()` and `.baz()`.

**A root that ends with a closing delimiter.** Here, the last line of the root is just `)`, and the elements go at its indentation, as in `rustfmt`: `)` closes the call, and `.bar()` continues right below it:

```rust
let x = foo(
    aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa,
    bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb,
)
.bar()
.baz();
```

**A root that ends with code.** Here, the root `(a + b)` is broken inside the expression, and its last line is `+ bbb...)`, real code indented by 4 columns. The same layout would put the elements to the left of the code they belong to, and `.min(c)` would look like a new statement. So they have to be indented:

apfmt

```rust
let y = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    + bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)
    .min(c)
    .max(d);
```

without ShortLastLine

```rust
let y = (aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    + bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb)
.min(c)
.max(d);
```

The only difference is the last line of the root: `)` ends at column 1, while `+ bbb...)` ends far to the right. Unindented elements make sense only after a short last line.

The formatter builds both layouts as an `Alt`: the elements indented, and the elements unindented with a weak preference, so that the unindented one wins when the two are otherwise equal. In the unindented layout, the root is wrapped in **ShortLastLine**, which keeps only the layouts whose last line ends at most at the next indentation level (the current indentation + 4 columns):

- The root ends with `)`: its last line ends at column 1, so the unindented layout exists, and it wins thanks to the preference.
- The root ends with `+ bbb...)`: its last line ends far beyond column 4, so the unindented layout does not exist, and only the indented one is left.

The same operator lets a root no wider than one indentation level (`x`, `self`) keep its first element on its line:

```rust
x.baz()?
    .qux()
```

instead of:

```rust
x
    .baz()?
    .qux()
```

Unlike `Flat`, `ShortLastLine` is a filter on finished layouts, and that is safe. The frontier throws away a layout B only because of a layout A whose last line ends at the same column or further left. So if B would pass the filter, A passes it too, and nothing is lost. This works because the end of the last line is one of the two dimensions of the frontier.

#### Fallback

The resolver minimizes overflow first and lines second, but the Style Guide sometimes wants a layout even when another one is better by these numbers. "Avoid splitting the left-hand side" of a match arm is such a rule. With a plain `Alt`, the resolver happily breaks a short pattern, just to move an unbreakable string 4 columns to the left and so reduce its overflow:

apfmt

```rust
AllocationSyncReason::AllocationExternalChange(status) => {
    match (&mut allocation.status, status) {
        (AllocationState::Queued { .. }, AllocationExternalStatus::Running) => {
            log::debug!(
                "Allocation {allocation_id} marked externally as running, even though a worker has not connected yet"
            );
            None
        }
        _ => None,
    }
}
```

with Alt instead of Fallback

```rust
AllocationSyncReason::AllocationExternalChange(
    status,
) => match (&mut allocation.status, status) {
    (AllocationState::Queued { .. }, AllocationExternalStatus::Running) => {
        log::debug!(
            "Allocation {allocation_id} marked externally as running, even though a worker has not connected yet"
        );
        None
    }
    _ => None,
},
```

**Fallback(A, B)** uses the layouts of A if at least one of them fits without overflow; only otherwise does it use the layouts of B. Here, A is the pattern on one line, and B is the broken pattern. `apfmt` uses it for the patterns of match arms and `let`, for the type in `let x: Type =`, and for the first operand of a broken `&&` chain:

apfmt

```rust
if pane_geom_is_big_enough(&geom_with_current_offset)
    && pane_geom_is_unoccupied_and_inside_viewport(
        viewport,
        &geom_with_current_offset,
        other_geoms,
    )
{
    x();
}
```

with Alt instead of Fallback

```rust
if pane_geom_is_big_enough(
    &geom_with_current_offset,
) && pane_geom_is_unoccupied_and_inside_viewport(
    viewport,
    &geom_with_current_offset,
    other_geoms,
) {
    x();
}
```

#### The other operators

- **MultiLine**: keeps only layouts that span more lines.
- **RoomAfter(n)**: keeps only layouts whose last line ends at least `n` columns before the page width, e.g. room for `{` after a match arm pattern.
- **FirstLineWithin(n)**: keeps only layouts whose first line spans at most `n` columns. This is how width heuristics like `fn_call_width` are expressed. Like `Flat`, it is a constraint in the context, not a filter.
- **LineCost(c)** and **WeakPreference(p)**: add a cost or a weak preference to every layout.
- **KeepTogether(c)**: adds the cost `c` to the layouts that span more lines (once, not per line), as in [From Rust to Doc](https://spirali.github.io/blog/apfmt/#from-rust-to-doc).
- **IgnoreOverflow**: ignores the overflow of its content, so code is not penalized for a long trailing comment after it.
- **AlignMark**: an empty mark in front of a trailing comment, used to align comments after the layout is chosen (see [Comments in the Doc](https://spirali.github.io/blog/apfmt/#comments-in-the-doc)).

Because of `Flat` and `FirstLineWithin`, the cache key is not just the node and its column. It is the node and the whole context: the column, the indentation, the `flat` flag, and the column where the first line must end. Unlike the paper, `apfmt` caches only `Alt` nodes, because they are the ones that cause the exponential blowup. A linear chain of other nodes is sometimes evaluated more than once, but most nodes need no cache entry. `Fallback` also branches, but it is rare and usually close to an `Alt` that caches the result, so it is not cached either.

Comments are a total headache, and handling them properly greatly increases the complexity of the formatter. They can be practically anywhere: between `fn` and the name, before a comma, after `(`, and so on. And in some places, it is not even clear what sane formatting should look like.

Every fragment of the Doc built from the syntax tree remembers its *cursor*, the last source token it covers. The comments after the cursor are not placed yet. When the next fragment is joined, the comments between the two are placed according to where they are in the source:

- A comment after code on the same line stays at the end of that line (`a, // c`).
- A comment on its own line gets its own line, indented like the code that follows.
- A block comment followed by code on its line stays in front of that code (`/* c */ f()`).
- A comment in front of a separator goes after it when the separator ends the line (`a /* c */,` → `a, /* c */`); on a single line, it stays in place (`f(a /* c */, b)`).
- Blank lines around comments are kept (at most `blank_lines_upper_bound` of them).

For example, when the call does not fit on one line, the comment in front of the comma moves after it:

```rust
// before
f(
    aaa /* c */,
    bbb,
);

// after
f(
    aaa, /* c */
    bbb,
);
```

In the Doc, a comment is just a text node. What makes it special is the *edges* of fragments. Each fragment knows what it starts and ends with (a word, an opening delimiter, a comma, a comment, ...), and the space between two fragments is computed from these edges. A line comment ends with a mandatory line break, so whatever follows it goes on the next line.

This general mechanism is the easy part. The hard part is all the formatting rules that must know about comments before they choose a layout. For example, a short chain root normally keeps its first element on its line (`x.foo()` / `.bar()`), but not when a comment follows it. There are dozens of such checks, and each one is easy to forget.

After the resolver, there is one extra step: aligning the trailing comments. For example:

```rust
const COLORS: [(&str, u32); 4] = [
    ("red", 0xff0000),             // primary
    ("green", 0x00ff00),           // primary
    ("cornflower_blue", 0x6495ed), // named
    ("x", 0),                      // placeholder
];
```

The column of the comments depends on the widest line of the run, which is known only after the layout of every line is chosen. Doing this in the resolver would be complicated, and it is not needed: the padding never changes a line break. So the resolver sees only an `AlignMark` (an empty node that marks the position) in front of each trailing comment, and an `IgnoreOverflow` around the comment, so that a long comment does not change the layout of the code in front of it. Each mark also carries a group, one per list, so that the comments of two different lists on consecutive lines are not aligned together.

After the layout is chosen, a separate pass measures it and pads the marks. It aligns each run of consecutive lines with marks of the same group, and leaves out:

- Lines that already exceed `max_width`.
- A few widest lines (at most a quarter of the run) that are more than 40 (default; it is configurable) wider than the rest.
- Lines that the common column would push over `max_width`.

## Performance

### Real code

All results were measured on a 16-core machine (`apfmt 0.1.0`, `rustfmt 1.11.0`, best of three runs). With all threads, `cargo apfmt` is 2-4× faster than `cargo fmt`, because the work splits naturally by files.

When each file is formatted by a separate process (`rustfmt` or `apfmt` reading stdin), one file after another, as an editor does when it formats on save, `apfmt` is faster too (1.0 = `rustfmt`, lower is better):

![](https://spirali.github.io/blog/apfmt/benchmark-files.png)

To be fair, this advantage comes largely from the cheaper startup of `apfmt`. On one thread, `apfmt` is 1.3-3× slower than `rustfmt` at the actual formatting. For completeness: `apfmt` spends about 30-40% of the time building the Doc and 20-30% in the resolver. A single `apfmt` process stays at 13-30 MB of peak memory, compared with about 40 MB for `rustfmt`.

Here are the absolute times, per file and with `cargo`:

![](https://spirali.github.io/blog/apfmt/benchmark-times-files.png)

![](https://spirali.github.io/blog/apfmt/benchmark-times-cargo.png)

### Adversarial code

I also tried to write some adversarial cases, not to beat `rustfmt`, but to test whether the Pareto frontier really stays small. To my surprise, many of them turned out to be a much harder stress test for `rustfmt` than for `apfmt`.

For example, take `x.all(|a| x.all(|a| x.all(|a| x)))`, nested to depth *n*. Each level offers several layouts that contain the inner closure:

| Depth   | 10      | 13      | 14      | 15      | 20     | 30     | 60     | 100    |
| ------- | ------- | ------- | ------- | ------- | ------ | ------ | ------ | ------ |
| rustfmt | 0.59 s  | 12.0 s  | 33.9 s  | 101 s   | x      | x      | x      | x      |
| apfmt   | 0.008 s | 0.014 s | 0.017 s | 0.019 s | 0.08 s | 0.18 s | 1.45 s | 8.26 s |

(x = did not finish within 5 minutes)

![](https://spirali.github.io/blog/apfmt/benchmark-adversary.png)

## Status

`apfmt` is experimental. I test it on a corpus of well-known open-source crates, and it works well there. But it is a young project, so some things may still be broken.

Some nightly syntax is not supported yet. Code of every edition is parsed by the rules of its edition, but it is always formatted in the same style, based on the 2024 style edition (the `style_edition` option of `rustfmt` is ignored). So for a crate of an older edition, the output may differ from `rustfmt`, which by default uses the style edition of the crate. For example, the order of imports differs: `use x::{foo, Foo10, Foo2};` in the 2021 style, `use x::{Foo2, Foo10, foo};` in the 2024 style. Some less common `rustfmt` options are also ignored.

## Conclusion

With a few small tweaks, the "pretty expressive" ideas work quite well for Rust, too.

To be honest, I had hoped for cleaner rules for expressing the "taste" of formatting, together with simple machinery. In the end, the machinery is simple, but the rules that turn Rust into a Doc are much more complex than I expected. Still, I believe the approach is useful and makes the formatter simpler than it would be otherwise.

My original ambition went a bit further: I tried to solve macro formatting with a simple DSL, in which a macro could come with instructions on how its calls should be formatted. My experiments left me with mixed feelings, so I decided to finish `apfmt` without this feature, as a "normal" formatter. Today, `apfmt` formats macro calls only when their arguments look like ordinary Rust expressions, as `rustfmt` does. The only exception is `cfg_select!`, a macro of the standard library with its own syntax.

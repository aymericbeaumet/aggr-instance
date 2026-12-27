---
title: 'JSON Huang: an algorithm for parsing JSON on GPUs'
link: http://chunkofcoal.com/posts/gpu-json/
source: hnrss-org
published: 2026-12-27T16:51:00Z
updated: 2026-12-27T16:51:00Z
first_seen: 2026-12-27T21:21:55.215128038Z
authors:
- matthewmatthew
content: extracted
html: 2026-12-27-json-huang-an-algorithm-for-parsing-json-on-gpus.html
remote_preview:
  url: http://chunkofcoal.com/images/computational-throughput.gif
  alt: A conductor vigorously keeping time with both arms.
---

**Editor's note.** [I've received quite a few requests](https://news.ycombinator.com/item?id=51075712) for benchmarks against simdjson. The motivation behind this series is to share the underlying algorithm for parsing JSON on the GPU and, admittedly, show off [`pleasant`](https://github.com/friendlymatthew/pleasant) a little.

I've been working locally on getting this parser to outperform simdjson in both raw throughput and energy efficiency. **And it's very promising (I swear).** To guide the optimizations, I'm using [`graph.profile()`](https://github.com/friendlymatthew/pleasant/blob/0db1078a6d1e849093a8fa9de0e5500029fe5ddc/src/graph.rs#L40-L64) to see how much GPU time each stage of the computation graph takes.

My plan is to dedicate a post to each stage of the algorithm, followed by a series of posts documenting the optimizations, profiling results, and benchmarks against simdjson.

In the meantime, I'd love for you to [give `pleasant` a spin](https://github.com/friendlymatthew/pleasant) and let me know what you think!

GPUs can achieve enormous computational throughput on problems that can be *parallelized*, meaning the work can be divided into smaller tasks that run simultaneously. Originally designed for computer graphics, GPUs now accelerate everything from matrix multiplication to neural network training.

But what about problems like parsing? Consider the following JSON document:

```
["hello, world", 28]
```

There are 2 commas in this document, but only the second separates values. Imagine assigning a GPU thread to each comma. Both threads see exactly the same byte, and yet each needs to know what came before it to determine whether it’s inside a string.

The name of the game is figuring out how to express seemingly sequential problems like this in terms of parallel operations. The GOAT himself, Raph Levien , calls these problems [Raph Levien: I want a good parallel computer - UCSC Colloquium](https://www.youtube.com/watch?v=c52ziyKOArc). Me personally, I’d call them *blushingly parallel* on account of how excited I get when I discover parallelism where I least expect it.

In this series, I’ll show how we can [parse JSON entirely on the GPU by reducing the problem to a handful of parallel primitives](https://github.com/friendlymatthew/pleasant/blob/main/examples/json/main.rs). Along the way, we’ll implement each step using [`pleasant`](https://github.com/friendlymatthew/pleasant/tree/main#pleasant), a Rust library I’ve been building that brings the ergonomics of Rust iterators to GPU programming.

In this first post, we’ll outline the algorithm, cover some background on GPU programming, and parallelize a finite state machine to identify strings in JSON.

## The algorithm

Our goal is to transform a sequence of bytes into a *tape*, a flat array of JSON tokens that captures the structure of the original document.

A *token* is the smallest meaningful unit of JSON. Things like strings, numbers, literals `true`, `false`, `null`, and punctuation `{`, `}`, `[`, `]`, `:`, `,` are all tokens.

We build the tape in 6 steps. Initially, each thread works on 1 byte. Once we’ve identified the tokens, each thread works on 1 token.

1. determine whether the byte falls within a string
2. identify the beginning and end of each token by inspecting neighboring bytes
3. compute the nesting depth of each token
4. use each token’s nesting depth to locate the opening bracket or brace of its enclosing array or object
5. assemble the tape
6. verify that the token is well formed and its relationship with neighboring tokens and its parent conforms to the [JSON grammar defined in RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html#section-2)

Before diving into the first step, it’s worth taking a moment to understand how GPUs execute parallel programs and the primitives we’ll be using throughout this series.

## Background: GPU programming is SIMT

GPUs follow a parallelism model called SIMT (single instruction, *multiple threads*). You write a shader (code that runs on the GPU) from the perspective of 1 thread, and thousands of threads execute that same shader on different pieces of data.

To a chunk of coal like me, SIMT is intuitive for problems like converting an image to grayscale . Each thread takes a pixel and computes a weighted sum of its red, green, and blue components. We call problems like this *embarrassingly parallel* because each thread can work entirely independently.

Computing the average brightness of the entire image, however, requires some coordination. Each thread can still compute the brightness of its pixel independently, but those results eventually need to be combined.

GPUs organize threads into *workgroups*, allowing threads within a workgroup to communicate through shared memory and synchronize using *barriers*. Since synchronization can leave threads waiting on one another, it’s generally wise to keep as much work local to each thread as possible.

## Some parallel primitives: map and prefix scan

Our grayscale conversion is an example of a *map*, a parallel primitive that applies a function to each element of a sequence independently.

Another particularly useful primitive is the *prefix scan*, which computes a running result for each element of a sequence. A familiar example is the *prefix sum*, a prefix scan using addition.

```text
Input:       [1, 2, 3,  4,  5]
Prefix sum:  [1, 3, 6, 10, 15]
```

## Parallelizing a prefix sum

At first glance, a prefix sum seems inherently sequential since each result depends on the previous one. But with a little rearranging, we can sniff out some parallelism.

Consider computing the prefix sum of the integers from 1 through 8. The trick is to build a reduction tree and hold on to the intermediate sums. By the time we’ve computed the sum of the entire input, we’ll have computed a handful of prefix sums along the way.

During the *up-sweep*, we compute partial sums over increasingly large contiguous ranges. During the *down-sweep*, we propagate known prefixes through the tree to compute the remaining prefix sums. The exciting part of this arrangement is that all additions at a given level of either sweep can happen *in parallel*.

Exclusive prefix sum: 0, 1, 3, 6, 10, 15, 21, 28

In this example, we performed 11 additions across 5 parallel rounds. More generally, this algorithm (Brent–Kung) requires $O(n)$ total work and $O(\\log n)$ parallel depth. We call this algorithm *work-efficient* because it performs asymptotically the same amount of work as a sequential scan.

Brent–Kung is one of many parallel prefix scan algorithms. If you’re curious about how these algorithms are implemented on the GPU, [this is a good place to start](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda).

## Generalizing the prefix sum

What’s particularly interesting about our parallel prefix sum is how little it relies on addition itself.

A sequential prefix sum accumulates values from left to right, whereas Brent–Kung groups them according to a reduction tree. Both produce the same results because integer addition is *associative*.

$$(a + b) + c = a + (b + c)$$

Again, I’m just a chunk of coal, so I like to remember associativity as *the parentheses don’t matter*. The order of the operands, on the other hand, can still matter.

An *exclusive* prefix sum includes only the values preceding the current element. At index 0, that prefix is empty, so we use the *identity element* for addition.

$$0 + a = a + 0 = a$$

These 2 properties are sufficient to generalize our parallel prefix scan to an entire class of algebraic structures known as *monoids*.

Formally, a *monoid* is a set $M$ with an associative binary operation $\\star : M \\times M \\to M$ and an identity element $e \\in M$. That is, for all $a, b, c \\in M$,

$$(a \\star b) \\star c = a \\star (b \\star c)$$

$$e \\star a = a \\star e = a$$

For a more thorough introduction to monoids, I’d recommend [Monoids Without Tears](https://fsharpforfunandprofit.com/posts/monoids-without-tears/).

Here are 4 familiar examples of monoids.

| Set      | Operation                  | Identity                    |
| -------- | -------------------------- | --------------------------- |
| Integers | Addition $(+)$             | $0$                         |
| Integers | Multiplication $(\\times)$ | $1$                         |
| Booleans | Logical OR $(\\lor)$       | $\\mathrm{false}$           |
| Strings  | Concatenation              | Empty string $\\varepsilon$ |

From a programming perspective, we can implement a work-efficient parallel prefix scan once and reuse it **for any monoid**. And as we’ll see shortly, we can get pretty creative with the monoids we construct and the problems we solve with them.

## `pleasant`

*“Good god, another section that doesn't dive into the algorithm? ”*

Last section before we dive into the algorithm, I swear!

So far, we’ve been describing parallel algorithms at a fairly high level. Implementing them on the GPU introduces a number of additional concerns, from partitioning work across workgroups to managing intermediate buffers and synchronizing threads.

My JSON parser is built on top of [`pleasant`](https://github.com/friendlymatthew/pleasant), a Rust library I’ve been building to abstract these concerns behind a small set of composable parallel primitives.

The API borrows heavily from Rust’s iterators. In fact, here’s the entire compute pipeline we’ll be deriving in this post. Given a GPU buffer of JSON bytes, it determines which bytes fall inside a string.

```rust
let string_state = input
    .iter()
    .map(transition)
    .exclusive_prefix_scan(ComposeTransitions)
    .map(|prefix| prefix.from_outside);
```

`pleasant` compiles chains of iterator operations into compute shaders, fusing operations where possible to avoid materializing intermediate results in GPU memory.

Perhaps my favorite feature of `pleasant` is that its reductions and prefix scans are generic over user-defined monoids. `ComposeTransitions` happens to be one such monoid.

## Step 1: does my byte fall inside a string?

Let’s revisit the 2 commas from earlier. Before we can identify tokens, we need to mask out punctuation inside strings, including the comma in `"hello, world"`.

```
["hello, world", 28]
```

One approach might be to map every quote to a `1` and everything else to a `0`, then compute an exclusive prefix sum. This way, if an odd number of quotes precede a byte, it must be inside a string.

```
Byte        [ " h e l l o ,   w o r l d " ,   2 8 ]
Quote?      0 1 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0 0
Prefix Sum  0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2
Inside?     0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 0 0 0 0 0
```

This works until we encounter escaped quotes. We now need to distinguish between quotes that delimit strings and quotes that are themselves part of a string. And to complicate things further, backslashes can themselves be escaped. For example, consider this JSON document.

```
["6\"", 28]
```

Our prefix sum counts 3 quotes before the comma, so we end up masking out the very comma that separates the 2 values. By the time we reach the middle quote, everything after becomes incorrect.

```
Byte        [ " 6 \ " " ,   2 8 ]
Quote?      0 1 0 0 1 1 0 0 0 0 0
Prefix Sum  0 0 1 1 1 2 3 3 3 3 3
Inside?     0 0 1 1 1 0 1 1 1 1 1
```

## A finite state machine for identifying strings

If we were parsing JSON sequentially, we could walk through the document using a finite state machine to track which of 3 possible string states we’re in:

- **Outside** — we’re outside a string
- **Inside** — we’re inside a string
- **Escaped** — we’re inside a string and the next byte is escaped

We start in the `Outside` state. And upon encountering a quote, we transition to `Inside`. If we encounter a backslash inside a string, we transition to `Escaped`. From there, regardless of what byte we encounter next, we transition back to `Inside`.

Let’s revisit the example that broke our first approach and trace the state immediately before consuming each byte.

We start outside the string (O). Hover over or tap a byte to follow the transition from the state on its left to the one on its right.

\[

"

6

"

"

,

␣

2

8

\]

Sequentially, this makes sense. But parallelizing this seems tricky because each thread depends on the state produced by the thread before it. We could have each thread wait for its left neighbor to resolve its string state, but this is neither parallel nor fun.

The key observation is that there are only 3 possible incoming states, so each thread can afford to speculate and compute the outgoing state for its byte under all 3 possibilities. In doing so, we’ve traded a little redundant computation for the ability to process every byte independently.

We can formally represent this by associating each byte $b$ with a transition function $f\_b : S \\to S$, where $S = \\lbrace \\text{outside}, \\text{inside}, \\text{escaped} \\rbrace$.

Conveniently, our state machine only distinguishes between 3 kinds of bytes, so we only need to define 3 transition functions.

```
quote(outside) => inside
quote(inside)  => outside
quote(escaped) => inside

backslash(outside) => outside
backslash(inside)  => escaped
backslash(escaped) => inside

anything_else(outside) => outside
anything_else(inside)  => inside
anything_else(escaped) => inside
```

We can now map every byte in our input to its corresponding transition function in parallel. Of course, we still don’t know which of the 3 possible incoming states each byte will actually encounter. For that, we need a way to stitch these functions together in parallel.

## Composing transitions

The transition function for a sequence of bytes is simply the composition of their individual transition functions. For example, the transition function for `\"` is $h = \\mathrm{quote} \\circ \\mathrm{backslash}$.

```text
h(outside) = quote(backslash(outside)) = inside
h(inside)  = quote(backslash(inside))  = inside
h(escaped) = quote(backslash(escaped)) = outside
```

Notice that transition functions are closed under composition. Whether we’re consuming 1 byte or 1 billion bytes, their combined effect is still a function $S \\to S$ that we can represent with just 3 values, 1 for each incoming state.

And I must be the luckiest boy in the world, because function composition is associative.

$$(h \\circ g) \\circ f = h \\circ (g \\circ f)$$

Function composition isn’t *commutative*, but as long as we apply our transitions in input order, it's all good, man.

Recall that the identity element gives us the result for an empty prefix. In our case, consuming 0 bytes leaves the string state unchanged, so our identity is simply $\\mathrm{id}(s) = s$. Composing it with any transition function $f$ gives us

$$\\mathrm{id} \\circ f = f \\circ \\mathrm{id} = f.$$

We've found ourselves a monoid! Our set consists of the transition functions for all possible byte sequences, our operation is composition, and our identity is the transition function for the empty sequence.

We can now perform an *exclusive prefix scan* over our transition functions to compute the combined effect of all the bytes preceding each byte.

Let $f\_i$ be the transition function for the byte at index $i$. The first byte has an empty prefix, so $p\_0 = \\mathrm{id}$. For $i > 0$, the scan produces

$$p\_i = f\_{i-1} \\circ \\cdots \\circ f\_0.$$

Since we always start the document outside a string, recovering the incoming state of each byte requires just 1 final map.

$$s\_i = p\_i(\\text{outside})$$

Here’s what the entire computation looks like for our running example. It’s the same Brent–Kung algorithm from earlier, except we’re composing functions instead of adding integers.

Each node in the tree represents a transition function. Each row maps an incoming state to an outgoing state. For example, `I → E` means that starting in `Inside` and consuming the bytes covered by that node leaves us in `Escaped`.

Hover over or tap a parent node to see how the 2 functions compose.

Incoming states: O O I I E I O O O O O

Notice that the backslash at index 3 and the quote it escapes at index 4 belong to *different subtrees*. We can compute the combined effect of the 2 adjacent quotes before we even know whether the first is escaped.

## Implementing it in `pleasant`

Here’s the pipeline from earlier. Each of these 3 operations corresponds directly to a step in the diagram above.

```rust
let string_state = input
    .iter()
    .map(transition)
    .exclusive_prefix_scan(ComposeTransitions)
    .map(|prefix| prefix.from_outside);
```

Pretty pleasant.

## Mapping bytes to transition functions

Each node in the diagram is a lookup table for a function $S \\to S$. Since there are only 3 possible inputs, we can store the entire function in a struct with 3 fields.

```rust
use pleasant::{Expr, GpuStruct, Monoid};

const OUTSIDE: u32 = 0;
const INSIDE: u32 = 1;
const ESCAPED: u32 = 2;

// each field gives the final state for one possible starting state
#[derive(Clone, Copy, GpuStruct)]
#[repr(C)]
struct Transition {
    from_outside: u32,
    from_inside: u32,
    from_escaped: u32,
}
```

The first map, `.map(transition)`, builds a `Transition` for each byte. For example, a backslash maps to the triple `(OUTSIDE, ESCAPED, INSIDE)`.

An `Expr<T>` represents a computation that produces a value of type `T` on the GPU. In `pleasant`, `condition.select(a, b)` is equivalent to the ternary expression `condition ? a : b`.

```rust
fn transition(byte: Expr<'_, u8>) -> Expr<'_, Transition> {
    let is_quote = byte.eq(b'"');
    let is_backslash = byte.eq(b'\\');

    let from_outside = is_quote.select(INSIDE, OUTSIDE);
    let from_inside = is_quote.select(OUTSIDE, is_backslash.select(ESCAPED, INSIDE));
    let from_escaped = INSIDE;

    Transition::expr(from_outside, from_inside, from_escaped)
}
```

## Scanning over transition functions

The next operation, `.exclusive_prefix_scan(ComposeTransitions)`, composes the transitions preceding each byte. To tell `pleasant` how to combine them, we implement the `Monoid` trait for [`ComposeTransitions`](https://github.com/friendlymatthew/pleasant/blob/0db1078a6d1e849093a8fa9de0e5500029fe5ddc/examples/json/strings.rs#L27-L60). The identity maps each state to itself, and `combine` composes 2 transitions in input order.

```rust
struct ComposeTransitions;

impl Monoid for ComposeTransitions {
    type Element = Transition;

    fn identity(&self) -> Transition {
        Transition {
            from_outside: OUTSIDE,
            from_inside: INSIDE,
            from_escaped: ESCAPED,
        }
    }

    fn combine<'a>(
        &self,
        earlier: Expr<'a, Transition>,
        later: Expr<'a, Transition>,
    ) -> Expr<'a, Transition> {
        let apply = |state: Expr<'a, u32>| {
            let is_outside = state.eq(OUTSIDE);
            let is_inside = state.eq(INSIDE);

            is_outside.select(
                later.from_outside,
                is_inside.select(later.from_inside, later.from_escaped),
            )
        };

        Transition::expr(
            apply(earlier.from_outside),
            apply(earlier.from_inside),
            apply(earlier.from_escaped),
        )
    }
}
```

The `apply` closure evaluates `later` at a given state. Calling it on each of the 3 outputs of `earlier` gives us the lookup table for $\\mathrm{later} \\circ \\mathrm{earlier}$.

## Recovering the string state

Each prefix now tells us where we’d end up from any of the 3 starting states. Since the document starts outside a string, the final map simply reads `prefix.from_outside`.

We can now compile and run the pipeline.

```rust
let states = string_state.compile()?.run()?;
```

Each entry in the output buffer encodes the incoming state of the byte directly above it.

```
Byte        [ " 6 \ " " ,   2 8 ]
State       O O I I E I O O O O O
Buffer      0 0 1 1 2 1 0 0 0 0 0
```

The sequence `E I O` tells us that the first quote is escaped, the second closes the string, and the comma separates the 2 array elements, exactly as we’d expect.

## Just some thoughts

There’s nothing particularly JSON-specific about this technique. The transition functions of any deterministic finite state machine form a monoid under composition.

I guess the practical consideration is that the cost of representing and composing these functions grows with the size of the state space. For our purposes, 3 states seems like a good deal.

In the next post, we’ll use our newly acquired string state to identify the boundaries of JSON tokens and introduce another parallel primitive called *stream compaction.*

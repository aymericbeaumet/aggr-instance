---
title: Ugly (But Fast) Dot Product
link: https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html
source: hnrss-org
published: 2026-12-22T21:57:43Z
updated: 2026-12-22T21:57:43Z
first_seen: 2026-12-24T17:38:59.493566517Z
authors:
- goshtasb
content: extracted
html: 2026-12-22-ugly-but-fast-dot-product.html
remote_preview:
  url: https://fedemagnani.github.io/assets/images/ugly-but-fast-dot-product-roofline.png
---

2026-12-07

## TL;DR

- The dot product is a memory-bound operation.
- The roofline model shows the headroom left to optimize the naive dot product.
- Floating-point addition is not associative (IEEE 754), so `((a + b) + c) + d != (a + b) + (c + d)`:
- In the naive dot product, we have `((a + b) + c) + d`, which is one long dependency chain:
  - LLVM cannot autovectorize the intermediate sums of the naive dot product.
  - The naive dot product cannot be split into independent chains, so the CPU cannot pipeline its intermediate sums.
- In the ugly dot product, we have `(a + b) + (c + d)`, which is multiple independent chains:
  - LLVM can autovectorize the dot product.
  - Each accumulator is an independent chain, which the CPU can pipeline.
- The benefits of splitting the dot product into more accumulators stop when:
  - memory bandwidth hits its ceiling
  - registers spill to the stack
  - the final horizontal sum over the accumulators dominates the cost.

* * *

Matrix multiplication is behind most of machine learning, and the dot product is a reasonable place to start when dealing with it. Take two vectors \\(a, b \\in \\mathbb{R}^{N}\\): their dot product multiplies the entries pairwise and adds up the results.

\\\[\\langle a, b \\rangle = \\sum\_{i=0}^{N-1} a\_i b\_i\\\]

The simplest dot product in Rust looks like this:

```rust
fn dot(a: &[f32], b: &[f32]) -> f32 {
    a.iter().zip(b).map(|(x, y)| x * y).sum()
}
```

I benchmarked it on two `f32` slices of 5,120 elements on an Apple M4 Pro. It runs at about **4.2 GFLOP/s**. I will explain GFLOP/s in a moment (for now, read it as a measure of speed).

Here is a much uglier version of the same math:

```rust
fn dot<const TOT_LANES: usize>(a: &[f32], b: &[f32]) -> f32 {
    let (a_chunks, a_tail) = a.as_chunks::<TOT_LANES>();
    let (b_chunks, b_tail) = b.as_chunks::<TOT_LANES>();

    let mut acc = [0.0f32; TOT_LANES];
    for (a_chunk, b_chunk) in a_chunks.iter().zip(b_chunks) {
        for lane in 0..TOT_LANES {
            acc[lane] += a_chunk[lane] * b_chunk[lane];
        }
    }

    let mut sum = 0.0f32;
    for (x, y) in a_tail.iter().zip(b_tail) {
        sum += x * y;
    }
    for lane in acc {
        sum += lane;
    }
    sum
}
```

With `TOT_LANES = 16`, throughput goes from **4.2 GFLOP/s** to **49.7 GFLOP/s**: 11.7 times faster for the same computation. WTF???

## Roofline model and arithmetic intensity

Reading memory is expensive, so a good algorithm tries to get as much work as it can out of every byte it loads. Two things decide how much work that is: the size of the numeric type (since higher precision takes more bytes) and what the operation does with the numbers.

Some operations do a lot of math per byte. Others move a lot of bytes for very little math. We count the math in **FLOPs**: a FLOP is a **fl**oating-point **op**eration, such as one addition or one multiplication between two floats. The ratio between FLOPs and bytes moved is called **arithmetic intensity**, and it is measured in FLOP/byte. It splits workloads into two groups:

- **Memory-bound**: FLOP/byte is low, so the CPU spends most of its time waiting for data.
- **Compute-bound**: FLOP/byte is high, so the CPU spends most of its time doing arithmetic.

Knowing which group you are in tells you where to spend effort: for a memory-bound operation, memory layout and access patterns matter much more than saving a few instructions, while for a compute-bound operation it pays to do fewer operations or run them faster, even if that costs extra memory to cache intermediate results.

### Arithmetic intensity of the naive dot product

Take the [naive dot product](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#naive-kernel) of two `f32` vectors of length \\(N\\), and count the bytes it touches:

- An `f32` is 4 bytes.
- Each vector has \\(N\\) values, so each vector takes \\(4N\\) bytes.
- The operation reads two vectors, so the input is \\(4N + 4N = 8N\\) bytes.
- The sum of the products is accumulated in a single `f32` variable, which is another 4 bytes.

So the total for the naive dot product of `f32` vectors is \\(8N + 4 = 4(2N + 1)\\) bytes. If the type were `f64` instead, every value would be 8 bytes and the total would be \\(8(2N + 1)\\) bytes.

The math is \\(N\\) multiplications and \\(N - 1\\) additions, so \\(2N - 1\\) FLOPs. The arithmetic intensity is:

\\\[\\frac{2N - 1}{4(2N + 1)} \\xrightarrow{N \\to \\infty} \\frac{1}{4} = 0.25\\text{ FLOP/byte}\\\]

However large \\(N\\) gets, the ratio never goes above `0.25 FLOP/byte`. That is low, so the naive dot product is memory-bound. More precision makes it worse: with 8-byte `f64` the ratio halves to `0.125 FLOP/byte`.

### The naive dot product on the roofline

Multiply arithmetic intensity by memory bandwidth and you get the highest floating-point rate the memory can feed. FLOP/byte times GB/s gives **GFLOP/s**: billions of floating-point operations per second. Add the CPU’s peak compute speed and you have the **roofline model**:

\\\[\\text{Throughput (GFLOP/s)} \\le \\min\\!\\big(\\text{Peak Compute},\\; \\text{Bandwidth (GB/s)} \\times \\text{Arithmetic Intensity (FLOP/byte)}\\big)\\\]

The formula also works backwards: it tells us how much of the hardware we are using. At 4.2 GFLOP/s and 0.25 FLOP/byte, the [naive dot product](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#naive-kernel) streams data at only **\~16.8 GB/s**. The two slices take 40 KB and fit in the M4 Pro’s 128 KB L1 cache, which can deliver about **200 GB/s**: at 0.25 FLOP/byte, that puts the roof near 50 GFLOP/s. The naive version is far below it, so something else is slowing it down.

The roofline is easier to read as a chart: the vertical gap between a kernel and the roof is the speed it has left to gain. For the naive kernel that gap is about 12x.

## SIMD, LLVM, and autovectorization

A CPU does not do arithmetic directly on main memory: it first loads numbers into **registers**, which are small, fast storage slots inside the core. In plain scalar code, one instruction handles one number: it loads a single `f32` into a register like `s0`, does one multiply or add, and writes one result back.

Most modern processors, Apple Silicon included, also ship with special registers called **vector registers**, which pack multiple values into the same register. Apple Silicon has 32 of them, `v0` through `v31`, each 128 bits long. The number of values a register can pack is called its number of **lanes**, and it depends on the size of the type:

- 16 lanes of `u8`
- 8 lanes of `u16`
- 4 lanes of `u32` or `f32`
- 2 lanes of `u64` or `f64`

Vector registers are used by special instructions called **SIMD**, which stands for “Single Instruction, Multiple Data”: a SIMD instruction takes vector registers as operands and processes all the packed values at once, so one instruction performs several operations. The SIMD instruction set on Apple Silicon is called **NEON**, and it was designed by ARM. For example, `fadd.4s v1, v6, v1` performs four additions at once: it adds the four `f32` values packed in `v6` to the four packed in `v1`, and writes the four results to `v1`. The `.4s` suffix says how the register is split: four single-precision lanes.

SIMD works best on **vertical** operations, where each lane only talks to the same lane in another register. Adding the lanes of one register together is a **horizontal** operation, and it is a separate, slower step. A good SIMD loop stays vertical as long as it can and collapses the lanes once, at the end.

Usually you do not write SIMD instructions by hand. `rustc` translates your code into an intermediate form and hands it to **LLVM**. LLVM is the compiler backend that optimizes the code and emits assembly. One of its jobs is **autovectorization**: it takes ordinary scalar loops and tries to rewrite them with SIMD instructions. There is a catch: LLVM may only do this if it can prove the vectorized loop gives exactly the same result as the scalar one.

You cannot tell from the Rust code whether LLVM vectorized a loop. To read the assembly instead of guessing, I used [`cargo-codegen`](https://github.com/fedemagnani/codegen), a small Cargo tool I built. It compiles probe functions the way a downstream crate would, then prints their instruction counts and `aarch64` assembly.

## Why LLVM cannot vectorize the naive kernel

Here is the hot loop that `cargo-codegen` prints for the [naive `f32` dot product](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#naive-kernel):

```nasm
L5:
    ldp     q1, q2, [x11, #-32]
    ldp     q3, q4, [x11], #64
    ldp     q5, q6, [x12, #-32]
    ldp     q7, q16, [x12], #64
    fmul.4s v1, v1, v5
    mov     s5, v1[3]
    mov     s17, v1[2]
    mov     s18, v1[1]
    ; ... same fmul.4s and unpack for v2, v3, v4 ...
    fadd    s0, s0, s1
    fadd    s0, s0, s18
    fadd    s0, s0, s17
    fadd    s0, s0, s5
    ; ... 12 more serial fadd instructions into s0 ...
    subs    x13, x13, #16
    b.ne    L5
```

LLVM did vectorize the loads and the products: it could use `fmul.4s` because each `a[i] * b[i]` is independent of the others. But then it unpacks every lane back into scalar registers and runs 16 `fadd` instructions into `s0`, one after another.

So the products are vectorized and the sums are not. The reason is the IEEE 754 floating-point standard. Floats round after every operation, so floating-point addition is not associative:

\\\[((a + b) + c) + d \\neq (a + b) + (c + d)\\\]

You can check this in Rust: `((1e20_f32 + 1.0) + -1e20_f32) + 1.0` gives `1.0`, while `(1e20_f32 + 1.0) + (-1e20_f32 + 1.0)` gives `0.0`, because each `1.0` is rounded away when it is added to something as big as `1e20`.

The two sides of the inequality are two different ways of doing the work. The left side, `((a + b) + c) + d`, is one strict left-to-right chain, the order `Iterator::sum` asks for on `f32`: you have to finish `a + b` before adding `c`, and finish that before adding `d`. The right side, `(a + b) + (c + d)`, splits the work into two independent sums that only meet at the end. Parallel sums need exactly this regrouping. But regrouping can produce a different float, so LLVM is not allowed to do it.

Now compare with the [`TOT_LANES` kernel](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#lanes-kernel): there is no single running total anymore. The partial sums sit in separate lanes of `acc = [0.0f32; TOT_LANES]`, and the loop walks fixed-size chunks from `as_chunks::<TOT_LANES>()`. Each lane is already its own sum, so LLVM has nothing to regroup. It can put the lanes in NEON registers, four `f32` partial sums per register.

So `TOT_LANES` sets the number of parallel accumulators, and implicitly the number of vector registers that hold them, the **accumulator registers**: `TOT_LANES = lanes per register * accumulator registers`, which means `accumulator registers = TOT_LANES / lanes per register`. With `f32` there are 4 lanes per register, and Apple Silicon has 32 registers, so the implicit upper bound for `TOT_LANES` is `4 * 32 = 128`. In practice the limit is lower, because the loop also needs registers for the values it loads and multiplies.

With `TOT_LANES = 16` that makes `16 / 4 = 4` accumulator registers. In the hot loop, both the multiplies and the additions now stay vertical across them, `v0` through `v3`:

```nasm
L1:
    ldp     q5, q4, [x10]
    ldp     q6, q7, [x10, #32]
    ldp     q17, q16, [x11]
    ldp     q18, q19, [x11, #32]
    fmul.4s v7, v7, v19
    fmul.4s v5, v5, v17
    fmul.4s v4, v4, v16
    fmul.4s v6, v6, v18
    fadd.4s v1, v6, v1
    fadd.4s v3, v4, v3
    fadd.4s v2, v5, v2
    fadd.4s v0, v7, v0
    add     x11, x11, #64
    add     x10, x10, #64
    subs    x9, x9, #1
    b.ne    L1
```

Scalar left-to-right additions only remain outside the hot loop: one pass handles the small tail that did not fill a chunk, another folds the lanes of `v0` through `v3` into a single `f32` at the very end.

This explains why the ugly kernel vectorizes, but not all of the speedup: a NEON register holds four `f32` values, so SIMD alone should give at most 4x, and the `TOT_LANES = 16` kernel is 11.7x faster. The rest comes from pipelining.

## Dependency chains and CPU pipelining

A modern CPU core does not wait for one instruction to finish before starting the next: it splits each instruction into stages, like an assembly line, so it can start a new one every cycle while earlier ones are still in progress. This is **CPU pipelining**. A core also has several execution units, so it can start several independent instructions in the same cycle.

This stops working when an instruction needs the result of the one before it. Such a sequence is called a **dependency chain**, and `((a + b) + c) + d` is exactly that. Look back at the [naive assembly](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#naive-asm): all 16 scalar `fadd` instructions write into the same register, `s0`. Each addition waits for the previous one, and the other execution units sit idle. An M4 Pro runs at about 4.5 GHz and an `fadd` takes 2 cycles. So the chain finishes one element, which is two FLOPs, every two cycles. That caps throughput near 4.5 GFLOP/s, about where the naive kernel landed.

Now look back at the [`TOT_LANES = 16` assembly](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#lanes-asm). Here we get two layers of parallelism:

- Each `fadd.4s` updates four partial sums in one instruction.
- The four `fadd.4s` write to separate registers, `v0` through `v3`, so they do not depend on each other.

The CPU can start several of them in the same cycle and keep its execution units busy.

In general, the number of **accumulator registers** is also the number of **independent dependency chains** that the CPU can pipeline: each register carries its own partial sums and never waits for the others, so more accumulator registers means more batches in flight at once. The speedup does not grow forever, though: at some point memory bandwidth becomes the bottleneck, and extra SIMD instructions then just wait for data, as the [roofline formula](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#roofline-formula) predicts. With even more of them, the accumulators no longer fit in the registers and spill to the stack. And on short vectors, the final horizontal sum over all the lanes costs more than the loop saves.

Here is how the kernel scales with `TOT_LANES` on an Apple M4 Pro, in GFLOP/s. With `TOT_LANES = 1` there is a single accumulator and the kernel compiles to the same hot loop as the naive one, so that row is the baseline:

| Kernel                  | Accumulator registers (`TOT_LANES / 4`) | `N = 64` | `N = 1280` | `N = 5120` | Speedup at `5120` |
| ----------------------- | --------------------------------------- | -------- | ---------- | ---------- | ----------------- |
| `TOT_LANES = 1` (naive) | scalar (`s0`)                           | 5.7      | 3.7        | 4.2        | 1.0x              |
| `TOT_LANES = 4`         | 1                                       | 10.9     | 10.5       | 10.3       | 2.4x              |
| `TOT_LANES = 8`         | 2                                       | 38.4     | 31.4       | 27.6       | 6.5x              |
| `TOT_LANES = 16`        | 4                                       | 32.1     | 46.3       | 49.7       | 11.7x             |
| `TOT_LANES = 32`        | 8                                       | 21.5     | 40.2       | 48.0       | 11.3x             |
| `TOT_LANES = 64`        | 16                                      | 10.9     | 24.7       | 27.7       | 6.5x              |

## Back to the roofline

### Arithmetic intensity of the ugly dot product

Now that we know what the [ugly kernel](https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html#lanes-kernel) does, we can compute its arithmetic intensity as we did for the naive one. Write \\(L\\) for `TOT_LANES`, and count the bytes again:

- The input is the same two vectors, so it is still \\(4N + 4N = 8N\\) bytes.
- The sum of the products is no longer accumulated in a single `f32` variable, but in \\(L\\) of them, which is \\(4L\\) bytes.

So the total for the ugly dot product is \\(8N + 4L = 4(2N + L)\\) bytes.

The math does not change. There are still \\(N\\) multiplications, and adding up \\(N\\) products takes \\(N - 1\\) additions however we group them: \\(N - L\\) inside the accumulators, and \\(L - 1\\) to fold the accumulators into one number at the end. That is \\(2N - 1\\) FLOPs again, and the arithmetic intensity is:

\\\[\\frac{2N - 1}{4(2N + L)} \\xrightarrow{N \\to \\infty} \\frac{1}{4} = 0.25\\text{ FLOP/byte}\\\]

\\(L\\) is a constant that does not grow with \\(N\\), so the two kernels have the same asymptotic behavior: both tend to `0.25 FLOP/byte`. With \\(N = 5120\\) the difference is already invisible: `0.2500 FLOP/byte` for the naive kernel against `0.2496 FLOP/byte` for the ugly one with \\(L = 16\\).

### The ugly dot product on the roofline

So the ugly kernel does not get more math out of every byte: on the chart it sits at the same arithmetic intensity as the naive one. It just does more operations per second, thanks to SIMD and pipelining. At 49.7 GFLOP/s and 0.25 FLOP/byte it streams data at **\~199 GB/s**, which moves its dot straight up until it touches the roof: the best we can do at this intensity.

---
title: Beating optimized CUDA with ordinary Rust
link: https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/
source: hnrss-org
published: 2026-12-23T16:29:20Z
updated: 2026-12-23T16:29:20Z
first_seen: 2026-12-23T22:48:37.762340747Z
authors:
- solaarphunk
content: extracted
html: 2026-12-23-beating-optimized-cuda-with-ordinary-rust.html
remote_preview:
  url: https://www.vectorware.com/_next/image/?url=%2F_next%2Fstatic%2Fmedia%2Fvectorware_logo.6d5f5210.png&w=640&q=75&dpl=dpl_2qDGqZhjET6gR2aWcsETXtwGZpW8
  alt: VectorWare logo
---

[![VectorWare logo](https://www.vectorware.com/_next/image/?url=%2F_next%2Fstatic%2Fmedia%2Fvectorware_logo.6d5f5210.png&w=640&q=75&dpl=dpl_2qDGqZhjET6gR2aWcsETXtwGZpW8)VectorWare](https://www.vectorware.com/)

[Dispatches](https://www.vectorware.com/blog/)

December 23, 2026 16 min read

Pedantic mode: Off

Rust written for the CPU can be fast on the GPU. We share our first performance results, including safe Rust that beats a state-of-the-art CUDA library.

At [VectorWare](https://www.vectorware.com/), we are building the first [GPU-native software company](https://www.vectorware.com/blog/announcing-vectorware/). For the past year we have been building the infrastructure that makes this possible. We are excited to start sharing more of that work and the results we are seeing.

## Fast code on the CPU

The advice for making a program fast on a modern CPU is well known:

1. **Use as many threads as possible.** A modern CPU has dozens of cores. A program with fewer threads than cores leaves the rest idle. Fast programs split their work into enough independent pieces to keep every core busy.
2. **Use as much SIMD as possible.** Each core also has vector units that can add, multiply, or compare several values with a single instruction. Code that works on one value at a time uses only a fraction of each vector unit.
3. **Minimize contention between threads.** Threads that share a lock or a piece of data have to take turns with it. The more time they spend waiting on each other, the less the extra cores help.
4. **Keep data close.** A thread waiting on main memory is not doing any work. Fast code gives each thread its own data to work on and keeps that data in cache while the thread needs it.

Rust's ecosystem in particular makes this advice easier to follow. With [Rayon](https://github.com/rayon-rs/rayon), spreading a loop across every core is often a one-word change from `iter()` to `par_iter()`. [Portable SIMD](https://doc.rust-lang.org/core/simd/index.html) and crates such as [`wide`](https://crates.io/crates/wide) and [`pulp`](https://crates.io/crates/pulp) provide vector types that behave like ordinary numbers and compile to each CPU's SIMD instructions. APIs like [`std::thread::scope`](https://doc.rust-lang.org/std/thread/fn.scope.html) let threads borrow data without copying it and crates like [Crossbeam](https://github.com/crossbeam-rs/crossbeam) provide lock-free data structures that keep threads from waiting on each other.

Most importantly, Rust catches data races at compile time. Rust programmers can [add threads without fear](https://doc.rust-lang.org/book/ch16-00-concurrency.html) of the subtle bugs that make concurrency so hard to get right in other languages. As a result, a large amount of Rust code already follows best performance practices.

## Fast code on the GPU

Fast GPU code has traditionally looked very different. A GPU program consists of one or more [kernels](https://modal.com/gpu-glossary/device-software/kernel) that the CPU launches across thousands of GPU threads. To make a kernel fast, the programmer manages on-chip [shared memory](https://modal.com/gpu-glossary/device-software/shared-memory) by hand, arranges for neighboring threads to read neighboring memory, and tunes the kernel for each GPU generation. Kernels are usually written in [CUDA](https://developer.nvidia.com/cuda-toolkit), [Triton](https://triton-lang.org/), or a similar language and kept separate from the CPU code that launches them.

As a result, making code fast on the CPU does little to make it fast on the GPU. A library tuned for the CPU is usually rewritten from scratch for the GPU.

Our work changes that. We have brought [Rust's standard library](https://www.vectorware.com/blog/rust-std-on-gpu/), [`async`/`await`](https://www.vectorware.com/blog/async-await-on-gpu/), [threads](https://www.vectorware.com/blog/threads-on-gpu/), and [SIMD](https://www.vectorware.com/blog/simd-on-gpu/) to the GPU. Each `std::thread` runs on a [warp](https://modal.com/gpu-glossary/device-software/warp) and each SIMD lane maps to one of the warp's lanes. This mapping gives each piece of advice for the CPU a GPU equivalent:

1. **Use as many threads as possible.** Because VectorWare maps each Rust thread to a warp, more threads keep more of the GPU's warps busy. Additionally, a GPU can run far more warps (and thus Rust threads) at once than a CPU.
2. **Use as much SIMD as possible.** Because VectorWare maps each SIMD lane to one of a warp's 32 lanes, SIMD code keeps every lane of each warp busy. A Rust thread that does not use SIMD leaves most of its warp unused.
3. **Minimize contention between threads.** Contention makes Rust threads wait on the GPU just as it does on the CPU. A waiting thread ties up a GPU warp without doing any work.
4. **Keep data close.** Data kept in registers and cache is as valuable on a GPU as it is on a CPU, if not more so.

**With VectorWare, making code fast on the CPU also helps make it fast on the GPU.**

## Unmodified code

We have [previously shown](https://www.vectorware.com/blog/threads-on-gpu/) that Rust code for the CPU runs on the GPU without changes. Because so much Rust code already follows best performance practices, much of it also runs *fast* on the GPU without changes.

For example, the following [Mandelbrot](https://en.wikipedia.org/wiki/Mandelbrot_set) program splits the image's rows between as many threads as [`std::thread::available_parallelism`](https://doc.rust-lang.org/std/thread/fn.available_parallelism.html) reports and computes 32 pixels at once with portable SIMD:

```rust
#![feature(portable_simd)]
 
use std::simd::cmp::SimdPartialOrd;
use std::simd::{Select, Simd};
use std::thread;
use std::time::Instant;
 
const SIZE: usize = 16_384;
const MAX_ITERATIONS: u32 = 1_000;
 
type Floats = Simd<f32, 32>;
type Counts = Simd<u32, 32>;
 
// Counts the iterations before each of 32 points escapes, all at once.
fn escape_counts(cx: Floats, cy: Floats) -> Counts {
    let (mut x, mut y) = (Floats::splat(0.0), Floats::splat(0.0));
    let mut counts = Counts::splat(0);
    for _ in 0..MAX_ITERATIONS {
        let (x2, y2) = (x * x, y * y);
        // One boolean per lane: the points that have not escaped yet.
        let inside = (x2 + y2).simd_le(Floats::splat(4.0));
        if !inside.any() {
            break;
        }
        counts += inside.select(Counts::splat(1), Counts::splat(0));
        let xy = x * y;
        x = x2 - y2 + cx;
        y = xy + xy + cy;
    }
    counts
}
 
// Draws one row of the region [-2, 0.5] by [-1.25, 1.25], 32 pixels at a time.
fn draw_row(row: usize, pixels: &mut [u32]) {
    let scale = 2.5 / SIZE as f32;
    let cy = Floats::splat(-1.25 + row as f32 * scale);
    let lanes = Floats::from_array(std::array::from_fn(|lane| lane as f32));
    for (chunk, out) in pixels.chunks_exact_mut(32).enumerate() {
        let column = Floats::splat((chunk * 32) as f32) + lanes;
        let cx = Floats::splat(-2.0) + column * Floats::splat(scale);
        escape_counts(cx, cy).copy_to_slice(out);
    }
}
 
fn main() {
    let threads = thread::available_parallelism().map_or(1, |n| n.get());
    let mut image = vec![0u32; SIZE * SIZE];
    let start = Instant::now();
 
    // Deal the rows out like cards so that every thread gets a similar share of
    // the expensive rows near the set.
    let mut shares: Vec<Vec<_>> = (0..threads).map(|_| Vec::new()).collect();
    for (row, pixels) in image.chunks_mut(SIZE).enumerate() {
        shares[row % threads].push((row, pixels));
    }
    thread::scope(|scope| {
        for share in shares {
            scope.spawn(move || {
                for (row, pixels) in share {
                    draw_row(row, pixels);
                }
            });
        }
    });
 
    let seconds = start.elapsed().as_secs_f64();
    let checksum: u64 = image.iter().map(|&count| u64::from(count)).sum();
    println!("{threads} threads: {seconds:.3} s, checksum {checksum}");
}
```

On an [NVIDIA DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), **this program runs about 10 times faster on the GPU than on the CPU.**

## Small code changes

Some unmodified Rust programs run slower on the GPU than on the CPU. Sometimes the reason is the nature of their work, such as a program without enough independent work to keep a GPU busy. Other times the reason is a simple artifact of the Rust ecosystem.

As an example, [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) is a popular cryptographic hash function. Its authors wrote the [`blake3`](https://crates.io/crates/blake3) crate for CPUs with a strong focus on performance. With VectorWare, the unmodified crate builds for the GPU, runs, and produces the same hashes as on the CPU. Unfortunately, it runs slower on the GPU than on the CPU.

One reason the `blake3` crate is slow on the GPU is that it does not use Rust's [portable SIMD](https://doc.rust-lang.org/core/simd/index.html). Its SIMD code is written for specific CPUs, so on other CPUs (and thus GPUs) it does not use SIMD at all. Most Rust libraries do the same because portable SIMD is [still unstable and only available in nightly Rust](https://github.com/rust-lang/rust/issues/86656). We changed `blake3` to use portable SIMD, which works on both the CPU and the GPU due to our [previous work](https://www.vectorware.com/blog/simd-on-gpu/). The change was small and mechanical.

With this one change, `blake3` hashes 76.8 GB/s on the DGX Spark's GPU and 31.3 GB/s on its CPU. **The GPU is 2.5 times faster.**

To hash an input on many threads, `blake3` splits the input into pieces of a few kilobytes and its threads coordinate with each other every time they take a new piece. While that coordination costs little on a CPU with tens of threads, the hundreds of threads on the GPU spend more of their time coordinating and less of it hashing.

When threads coordinate too often on a CPU, the usual fix is to give each thread larger pieces of work. We used `blake3`'s API to give each thread 2 MiB at a time.

With both changes, `blake3` hashes 95 GB/s on the DGX Spark's GPU and 31.3 GB/s on its CPU. **The GPU is 3 times faster.**

## Larger code changes

Larger changes can make `blake3` faster still. For example, CPUs and GPUs both read memory fastest in runs of neighboring addresses. Our naive portable SIMD code read small pieces from many different chunks of the input at once.

`blake3`'s hand-written CPU code instead reads a longer run of each chunk at once and rearranges the data in registers. We changed our portable SIMD code to read memory the same way.

With all three changes together, `blake3` hashes 103.3 GB/s on the DGX Spark's GPU. **The GPU is 3.3 times faster than the CPU.**

We could continue to tune `blake3` and make it faster still on the GPU. AI coding agents are especially well suited to this kind of work because they are very good at writing CPU code. With VectorWare, their CPU skills are all they need to program the GPU well.

## GPU changes are CPU changes

Because our portable SIMD code is just ordinary Rust, we can also run it on the CPU and compare it with `blake3`'s hand-written SIMD code. **Although we wrote it for the GPU, our code makes `blake3` faster on the CPU too.** On the DGX Spark's CPU, the portable SIMD code from our small changes hashes about 20% faster than `blake3`'s [NEON](https://developer.arm.com/Architectures/Neon) code on one core and on 10 cores. On all 20 cores, it is 2% faster on a 1 GiB input and 5% faster on an 8 GiB input.

In other GPU ecosystems, tuning code for the GPU benefits only the GPU. With VectorWare, the same tuning can benefit the CPU as well.

## Smith–Waterman

While tweaking `blake3` shows that Rust written for the CPU can run faster on the GPU than on the CPU, it does not show how Rust compares with code that GPU experts wrote and tuned *specifically* for the GPU. To find out, we chose a workload where such code already exists.

The [Smith–Waterman algorithm](https://en.wikipedia.org/wiki/Smith%E2%80%93Waterman_algorithm) is a classic way to compare biological sequences like proteins and DNA. Researchers use it to search large databases for sequences similar to one they are studying and a single search can take billions of steps.

**Smith–Waterman is important enough that NVIDIA added hardware for it.** NVIDIA's Hopper GPUs introduced [DPX instructions](https://blogs.nvidia.com/blog/2022/03/22/nvidia-hopper-accelerates-dynamic-programming-using-dpx-instructions/) to accelerate dynamic programming. NVIDIA named Smith–Waterman as a target and reported up to seven times the speed of the previous GPU generation.

The fastest GPU implementation we know of is [CUDASW++ 4.0](https://github.com/asbschmidt/CUDASW4). Researchers at Johannes Gutenberg University Mainz built it with NVIDIA engineers and described it in a [2024 paper](https://doi.org/10.1186/s12859-024-05965-6). It is hand-written CUDA with separate code for recent NVIDIA GPU generations.

Fortunately, the Rust ecosystem already has a fast Smith–Waterman implementation for the CPU in the open source [`hyalite`](https://github.com/Psy-Fer/hyalite) library. With VectorWare, we can start from `hyalite` instead of writing a new implementation for the GPU. This ability to reuse existing open source libraries is much better than what exists in other GPU ecosystems.

## Safe Rust, faster than highly-tuned CUDA

`hyalite` on the CPU is far slower than CUDASW++ on the GPU. With VectorWare, `hyalite` on the GPU is slower still. It runs correctly without changes but has the same SIMD problem as `blake3`.

To improve performance, we first changed `hyalite` to use portable SIMD. Next, we implemented the search method CUDASW++ uses to compare many sequences at once and keep every thread busy. Our changes used only [`std::thread`](https://doc.rust-lang.org/std/thread/) and [`std::simd`](https://doc.rust-lang.org/std/simd/index.html) and contained no `unsafe`, GPU intrinsics, or other GPU-specific code. We would write the same code for a CPU.

We then benchmarked `hyalite` against CUDASW++ using the setup from the CUDASW++ paper. We used the same datasets and queries and timed only the core search the same way the paper does.

While the paper ran on one GPU of each model, we used dozens of each to further validate our results and discount the influence of run-to-run variance and device-specific effects.

With VectorWare, `hyalite` is faster than CUDASW++ on all five NVIDIA GPU models we tested:

- **GB10 (DGX Spark):** 1,629 → 1,925 GCUPS, **18% faster**.
- **H100:** 4,073 → 4,727 GCUPS, **16% faster**.
- **B200:** 4,325 → 5,009 GCUPS, **16% faster**.
- **L40S:** 3,850 → 4,076 GCUPS, **6% faster**.
- **A100:** 1,694 → 1,758 GCUPS, **4% faster**.

GPU researchers built CUDASW++ with NVIDIA engineers, tuned separate code for each recent GPU generation, and used the hardware NVIDIA added for this kind of work. In contrast, `hyalite` contains no GPU-specific code and is written the way we would write Rust for a CPU. Yet it beats CUDASW++ on every GPU we tested.

We are excited by what this means for GPU programming. Fast GPU code has traditionally required a specialized language, GPU-specific tuning, and separate code for each GPU generation. **With VectorWare, ordinary code written for the CPU can beat hand-tuned CUDA on the GPU.**

## Additional benefits

On the B200, H100, and A100 `hyalite` **draws 6 to 14% less power** than CUDASW++ while running at the same clock speed. Because many datacenters are now limited by power rather than by GPU supply, performance per watt is becoming as important as raw performance.

Furthermore, CUDASW++ has separate code for different GPU generations while `hyalite` uses the same Rust source on all five GPUs *and multiple CPUs*. A single codebase is easier to maintain, validate, and improve for both humans and agents.

With our changes `hyalite` still builds for the CPU and all of its tests pass. Although we made the changes for the GPU, they also make `hyalite` more than three times faster on the CPU.

## Future work

Our portable SIMD changes are small and mechanical but it would be better not to need them at all. Until portable SIMD stabilizes and the Rust ecosystem adopts it, we want to translate CPU-specific SIMD intrinsics to portable SIMD automatically so that existing code needs no changes to be fast.

Training and inference are the most important GPU workloads today and the same principles apply. We will share results for them in future posts.

## Is VectorWare only focused on Rust?

As a company, we understand that not everyone uses Rust. Our future products will support multiple programming languages and runtimes. However, we believe Rust is uniquely well suited to building high-performance, reliable GPU-native applications.

While Rust is our focus today, we are watching languages like [Lean 4](https://lean-lang.org/) and [Rattle](https://github.com/anthropics/rattle) with intense interest.

## Follow along

Follow us on [X](https://x.com/vectorware), [Bluesky](https://bsky.app/profile/vectorware.com), [LinkedIn](https://www.linkedin.com/company/vectorware/), or subscribe to our [blog](https://www.vectorware.com/blog) to stay updated on our progress. You can also reach us at [hello@vectorware.com](mailto:hello@vectorware.com).

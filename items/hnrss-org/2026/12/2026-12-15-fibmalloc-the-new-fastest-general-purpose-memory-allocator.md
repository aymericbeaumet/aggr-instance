---
title: Fibmalloc, the new fastest general-purpose memory allocator
link: https://github.com/rfgplk/fibmalloc
source: hnrss-org
published: 2026-12-15T17:26:23Z
updated: 2026-12-15T17:26:23Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- rfgplk
content: extracted
html: 2026-12-15-fibmalloc-the-new-fastest-general-purpose-memory-allocator.html
remote_preview:
  url: https://opengraph.githubassets.com/e9ca17de49a6a7aea9cf8d870584f6c47d7ffd9a3f3debc1fae8d1b4ca043f12/rfgplk/fibmalloc
  alt: an ultra low-latency, Fibonacci Forest memory allocator - rfgplk/fibmalloc
---

[![fib_logo](https://private-user-images.githubusercontent.com/35891982/743319770-3f659422-32b8-4491-b5de-d8fdd2a930c8.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc0MDgyMDUsIm5iZiI6MTc5NzQwNzkwNSwicGF0aCI6Ii8zNTg5MTk4Mi83NDMzMTk3NzAtM2Y2NTk0MjItMzJiOC00NDkxLWI1ZGUtZDhmZGQyYTkzMGM4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjEyMTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYxMjE2VDA3NTgyNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWRmMDU1NTVkZjdjOWNjZmY4N2FmMzU1ZDRiZDA4NjNmYWIyNTEyYzEwMjM4NzVlNTQxNGFjNTY5YjZiMWM4NmUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.O3mnrnDXl46_d3gLg-Bzp_8rCCTC7cBhWTe9ndCFxJ8)](https://private-user-images.githubusercontent.com/35891982/743319770-3f659422-32b8-4491-b5de-d8fdd2a930c8.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc0MDgyMDUsIm5iZiI6MTc5NzQwNzkwNSwicGF0aCI6Ii8zNTg5MTk4Mi83NDMzMTk3NzAtM2Y2NTk0MjItMzJiOC00NDkxLWI1ZGUtZDhmZGQyYTkzMGM4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjEyMTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYxMjE2VDA3NTgyNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWRmMDU1NTVkZjdjOWNjZmY4N2FmMzU1ZDRiZDA4NjNmYWIyNTEyYzEwMjM4NzVlNTQxNGFjNTY5YjZiMWM4NmUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.O3mnrnDXl46_d3gLg-Bzp_8rCCTC7cBhWTe9ndCFxJ8)

### *fibmalloc*

#### a low-latency, Fibonacci-based memory allocator

**fibmalloc** is a standalone, header-only C++23 implementation of `malloc` for game engines, servers and compute workers with predictable memory demand. It builds on the *micron* core library and preserves the `abc` C++ API, weak C symbols and worker boot hook of **abcmalloc**, *micron*’s previous default allocator. Abcmalloc uses Two-Level Segregated Fit (TLSF) for small objects and a binary buddy allocator for larger blocks. Fibmalloc uses per-worker size-class runs for small objects and a Fibonacci buddy allocator for page-sized grants.

[![Linux](https://camo.githubusercontent.com/f78baa00978b17a70c798d13d70f7b8e8427f81881fbe0400d61f3d8a27439fe/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c696e75782d4643433632343f6c6f676f3d6c696e7578266c6f676f436f6c6f723d626c61636b)](https://github.com/rfgplk/fibmalloc#) [![Version](https://camo.githubusercontent.com/56ed46054c42c4213a77c2a6ea87220a9d8fa959fbd48c961109137dbbde6fe2/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f76657273696f6e2d312e302e302d626c7565)](https://camo.githubusercontent.com/56ed46054c42c4213a77c2a6ea87220a9d8fa959fbd48c961109137dbbde6fe2/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f76657273696f6e2d312e302e302d626c7565) [![License: MIT](https://camo.githubusercontent.com/e2ec9f9b84cbfa4a84d3c943ea5dcaf295c8cee0c665120898bd30ca552b1e39/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c6963656e73652d4d49542d79656c6c6f772e737667)](https://opensource.org/licenses/MIT) [![C++23](https://camo.githubusercontent.com/6d76327ff8156af2b773f4781243b89abb1cf40a78bbf8a8a10203f9bec445c6/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f432b2b2d32332d626c75652e737667)](https://en.cppreference.com/w/cpp/23)

* * *

#### Features

- **fixed-stride runs** and per-class free caches for fast reuse of small objects
- **Fibonacci buddy blocks** for page-sized grants and **dedicated mappings** for huge requests
- **per-worker arenas** with an owner inbox and bitmap overflow for cross-thread frees
- **write-prefaulted windows** with startup provisioning by byte budget or size-class demand
- **guard pages and out-of-band metadata**, with temporal allocation (`launder`), retirement (`retire`) and read-only windows (`freeze_sheet`)
- **heap inspection** through a read-only ELF descriptor
- **libc drop-in symbols** alongside the `abc` C++ API and the `__boot_abcmalloc` hook
- **freestanding support** on amd64, i386, ARMv7 and AArch64

* * *

##### Using the allocator

For a C++ project, include `<fibmalloc.hpp>` and call `abc::alloc` and `abc::dealloc`. For an existing C or C++ program that calls `malloc` and `free`, link `libfibmalloc`. Both come from the same headers.

##### Installation

###### 1\. Get the source

On Linux, install a C++23 compiler, GNU binutils, Python 3.12 or newer and Git. The examples use GCC. Install Ninja if you want to run the test targets.

Clone via HTTPS

```shell
git clone --depth=1 --branch release https://github.com/rfgplk/fibmalloc.git
cd fibmalloc
```

or SSH

```shell
git clone --depth=1 --branch release git@github.com:rfgplk/fibmalloc.git
cd fibmalloc
```

###### 2\. Build the standalone allocator

```shell
python3 scripts/standalone.py
prefix="$PWD/.build/standalone"
```

`ninja standalone` runs the same command. The installer uses [micron 1.10.2](https://github.com/rfgplk/micron.cpp/tree/e9d603dae6c27f52ae223e9c85fdaf2657fd4b0f) from a sibling `../micron` repository when it contains that commit. Otherwise it fetches the commit over HTTPS. The headers check for **`MICRON_ABI == 9`** at compile time. No system installation of micron is needed.

| File under `$prefix`            | Use                                                       |
| ------------------------------- | --------------------------------------------------------- |
| `include/fibmalloc.hpp`         | Header-only C++23 interface                               |
| `lib/libfibmalloc.so`           | Shared library for the C allocation functions             |
| `lib/libfibmalloc.a`            | Archive for linking the same functions into an executable |
| `LICENSE` and `LICENSE_1_0.txt` | Allocator and micron licenses                             |

You can move the entire directory into your project. Keep `include/micron` and `include/external` together. The installer puts fibmalloc in micron's allocator directory so relative includes and the public header select the same implementation.

To **install elsewhere**, use a dedicated directory. You can skip this step if the default location suits you.

```shell
prefix="$HOME/.local/opt/fibmalloc"
python3 scripts/standalone.py --prefix "$prefix"
```

For an **offline build**, pass the root of an existing micron source tree. This uses the files in that checkout, including local edits.

```shell
python3 scripts/standalone.py --micron ../micron --prefix "$prefix"
```

Note

Add `--headers-only` to any of these commands to skip the library build. In that case you only need step 3.

###### 3\. Try the C++ interface

Save this as `example.cpp`.

```c++
#include <fibmalloc.hpp>

int
main()
{
  auto *p = abc::alloc(128);
  if ( !p ) return 1;
  p[127] = 42;
  abc::dealloc(p);
  return 0;
}
```

To leave the host's `malloc` and `free` in place, define `ABCMALLOC_DISABLE`. The explicit `abc::` functions remain available.

```shell
g++ -std=c++23 -O2 -pthread -DABCMALLOC_DISABLE -I"$prefix/include" example.cpp -o example
./example
```

Omit `-DABCMALLOC_DISABLE` to supply the weak C allocation symbols from the header as well. The header-only build needs no `-lfibmalloc` flag. Use the same include tree and configuration for every translation unit that compiles allocator code.

Warning

Keep each allocation with its allocator. In explicit mode pair `abc::alloc` with `abc::dealloc` and the host's `malloc` with the host's `free`. Choose one provider for the process when replacing the C functions. fibmalloc and abcmalloc export the same names.

###### 4\. Link an existing program

The [included example](https://github.com/rfgplk/fibmalloc/blob/release/tests/abi/standalone.c) calls the boot hook and exercises zeroed, resized and aligned allocations. Existing applications can keep using `<stdlib.h>` without including a C++ header. Workers initialize on first use. Call `__boot_abcmalloc()` on each worker to do that work during startup.

```shell
gcc -std=c11 -O2 -fno-builtin -c tests/abi/standalone.c -o caller.o
gcc caller.o -L"$prefix/lib" -lfibmalloc -Wl,-rpath,"$prefix/lib" -o shared
./shared
```

Put the library after the objects that reference it. This example records the absolute library directory in the executable. If you move the installation, update the run path or set `LD_LIBRARY_PATH`.

To link the archive, use the C++ driver for the final link.

```shell
g++ caller.o "$prefix/lib/libfibmalloc.a" -pthread -o linked
./linked
```

You can also try the shared library with a dynamically linked Linux program that uses the standard allocation functions.

```shell
LD_PRELOAD="$prefix/lib/libfibmalloc.so" ./your_program
```

Check any additional allocator entry points your program uses before preloading. In particular, fibmalloc does not provide glibc's `malloc_usable_size`. Leave interposition to the sanitizer when running a heap sanitizer.

###### 5\. Check the installation

Both examples exit with status `0` on success. To rebuild the default installation and test both C++ modes and both links with one C object, run

```shell
ninja test_standalone
```

Set `CXX`, `CXXFLAGS` and `AR` to select the compiler, target flags and archiver for the libraries. For a cross build, you can also install only the headers and compile the C++ example with your target compiler.

###### Using fibmalloc with micron

If your project already includes `<micron/cmalloc.hpp>`, put `$prefix/include` first on its include path. To work directly from a fibmalloc checkout, change the include in `example.cpp` to `#include <micron/cmalloc.hpp>` and run the following from the fibmalloc root.

```shell
python3 scripts/prepare.py fib
g++ -std=c++23 -O2 -pthread -I.build/fib -DMICRON_ABCMALLOC_STD=1 example.cpp -o hosted
./hosted
```

The generated `.build/fib` tree refers back to this checkout. Only micron is needed for this step. Edit `src/` and rebuild every translation unit that uses the allocator. For the standalone installation, rerun the installer after editing the headers.

###### Freestanding Linux

Prepare the integration tree above first. On amd64, use micron's startup files and its include tree together.

```shell
g++ -std=c++23 -O2 -static -no-pie -ffreestanding -nostdlib -fno-stack-protector \
  -fno-exceptions -fno-rtti -DMICRON_ABCMALLOC_STD=1 -I.build/fib \
  tests/abi/freestanding.cpp .build/fib/start/start.s .build/fib/start/start.cpp \
  -lgcc -o freestanding
./freestanding
```

For i386, ARMv7 and AArch64, [the freestanding runner](https://github.com/rfgplk/fibmalloc/blob/release/scripts/freestanding.py) lists the target flags, startup assembly and QEMU commands. Adjust the toolchain paths for your installation. Freestanding builds default to single-threaded operation. Define `MICRON_ABC_MT` when supplying the threading runtime.

* * *

##### Design

Each worker serves ordinary allocations from its own windows. A compile-time Fibonacci forest describes the usable part of each window. A block splits into two smaller Fibonacci blocks, and when both siblings are free they coalesce into their parent.

| Request size                                | Allocation strategy                    |
| ------------------------------------------- | -------------------------------------- |
| Below 4 KiB                                 | Fixed-stride slots in a size-class run |
| 4 KiB through the ordinary allocation limit | Smallest sufficient Fibonacci rank     |
| Above the ordinary allocation limit         | Dedicated, demand-paged mapping        |

The ordinary allocation limit depends on the target and configuration.

###### Allocation and lifetime

Each of the 25 small-object classes can cache up to 48 released slots per worker by default. A worker can immediately regrant its last slot if it holds the requested class, or if its capacity is between the request and 1.5 times the request plus 31 bytes. Guards, liveness flags, mapping metadata and remote-free state live outside the returned grant.

The shard tracks free nodes at each rank. A compile-time table tells it how many more requests of the current rank those nodes can satisfy. As that count falls, it prefaults a share of the next window on each new run. It publishes the window once all usable pages have been write-prefaulted. On Linux, batches can use `MADV_POPULATE_WRITE`. Older kernels use explicit first writes. An unexpected request that exhausts its rank can still pay for synchronous growth. [Linux madvise(2)](https://man7.org/linux/man-pages/man2/madvise.2.html)

On the ordinary cache-enabled path, an exhausted rank above eight pages can reclaim a retained window with no live slots. The search visits up to eight window links and examines up to two candidate windows. It preserves frozen windows, temporal and quarantined runs, and runs for explicitly provisioned slot classes. Returning cached runs to the Fibonacci tree lets their siblings coalesce on already prefaulted pages.

A remote free normally posts to a 64-entry owner inbox. Overflow uses bitmaps embedded in the run or dedicated mapping. The owner processes at most 64 items per drain. Once a worker reaches its retention limit, empty high-water windows are unpublished when their live objects leave them. An active owner can also keep one full prefaulted backing for its next window. Explicit relinquish returns the specified window’s backing immediately. Each build publishes a read-only version 2 `FIBI` descriptor in the `.micron.fibmalloc` ELF section. It describes the offsets needed to inspect byte-per-slot liveness, runs, windows and dedicated mappings. The companion `.micron.fibmalloc.roots` section holds the process addresses relocated by the loader.

On a guarded x86-64 window, the live flags occupy 65,408 bytes of side metadata. Each grant changes one byte and leaves the neighboring slots independently readable. The public `abc::musage()` counter covers the mapped capacity of published windows and dedicated mappings. Process RSS also includes side metadata, pages touched while preparing the next window, and up to 2,093,056 bytes of unpublished spare backing per active owner on guarded x86-64.

###### Provisioning a worker

Call `abc::__boot_abcmalloc()` on each worker during engine startup. With `FIBMALLOC_BYTES_PER_WORKER` set, the owner maps and write-prefaults enough ordinary windows to cover the configured byte count. The byte count measures mapped capacity. Fibonacci rounding and partially occupied runs affect the live payload that fits in it. On 64-bit targets a full window spans 2 MiB, including its configured guard. The 32-bit window spans 64 KiB. Known class demand can be supplied as counts indexed by granted bytes divided by 32. For example, the following configuration provisions a 16 MiB working set and prepares slots for 1,536 simultaneous 32-byte objects and 512 simultaneous 64-byte objects per worker.

```c++
#define FIBMALLOC_WORKERS 8
#define FIBMALLOC_BYTES_PER_WORKER (16u << 20)
#define FIBMALLOC_CLASS_DEMAND {0, 1536, 512}
#include <fibmalloc.hpp>
```

`FIBMALLOC_WORKERS` sizes the inline worker pool. Additional concurrent workers use overflow shards. An x86-64 worker with neither a byte budget nor class counts starts by write-prefaulting every usable page of a 64 KiB window. Later windows grow through 256 KiB and 1 MiB to 2 MiB. A byte budget or any positive class count selects 2 MiB windows immediately on x86-64. On AArch64 the first window accommodates micron’s 64 KiB system-page setting. Allocations beyond the working set can synchronously complete an extension. Dedicated huge allocations use demand-paged mappings. A caller that needs predictable first-write latency for one of those allocations should touch its working set during initialization.

###### Tuning worker reuse

| Compile-time setting                | Default                         | Effect                                                                                                                                                                                             |
| ----------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `FIBMALLOC_RETAIN_BYTES_PER_WORKER` | 24 MiB on amd64, zero elsewhere | Lets an ordinary cache-enabled worker keep additional full windows that it actually needed. Set to `0` for the previous trim policy.                                                               |
| `FIBMALLOC_RUN_BATCH`               | `0`                             | Set to `1` to replace each small-class slot cache with a bitmap covering up to 64 slots in one run.                                                                                                |
| `FIBMALLOC_SUBTREE_RECLAIM`         | `0`                             | Set to `1` to let a large rank request reclaim an empty Fibonacci subtree when a live or protected run prevents reclaiming the whole window.                                                       |
| `FIBMALLOC_RUN_HINT_COUNT`          | `256`                           | Sets the number of direct-mapped page-to-run hints per worker. Use a positive power of two. The tested value `1024` costs 12 KiB extra per amd64 shard and reduces collisions on randomized frees. |

The retention budget rounds down to full windows and applies only to extra published capacity above the ordinary high-water threshold. The amd64 default permits twelve extra 2 MiB windows. Each guarded window has 511 usable 4 KiB pages. Provisioning, the single spare, metadata and the application's live working set have separate costs. An unconfigured amd64 worker still starts at 64 KiB. A sleeping worker keeps its cache. At normal worker exit the shard releases the spare and eligible extra backing. Queued or live grants, frozen windows, temporal or quarantined runs and explicitly provisioned classes retain their protections.

The switches, hint count and byte limit are independent. To enable both algorithms and the wider hint table, compile with `-DFIBMALLOC_RUN_BATCH=1 -DFIBMALLOC_SUBTREE_RECLAIM=1 -DFIBMALLOC_RUN_HINT_COUNT=1024`. This uses the architecture's default retention budget. To select the tested 32 MiB configuration, also pass `-DFIBMALLOC_RETAIN_BYTES_PER_WORKER=33554432u`. Apply the same definitions to all translation units containing inline allocator code.

* * *

##### API

The `abc` C++ interface uses *micron*’s `byte` and `usize` types. A `micron::__chunk<byte>` holds an allocation pointer in `ptr` and its usable capacity in bytes in `len`. [C++ header](https://github.com/rfgplk/fibmalloc/blob/release/src/malloc.hpp) · [C exports](https://github.com/rfgplk/fibmalloc/blob/release/src/malloc-c.hpp)

```c++
namespace abc {

// allocation and resizing
byte *alloc(usize size);
byte *salloc(usize size);  // zeroes the grant
void dealloc(byte *ptr);
void dealloc(byte *ptr, usize len);
void *realloc(void *ptr, usize size);

micron::__chunk<byte> balloc(usize size);
micron::__chunk<byte> fetch(usize size);
template <typename T>
  requires(micron::is_trivial_v<T>)
T *fetch();
micron::__chunk<byte> resize_chunk(micron::__chunk<byte> old, usize size, usize preserve_bytes);

// aligned allocation and resizing
void *aligned_alloc(usize alignment, usize size);
void aligned_free(void *ptr);
micron::__chunk<byte> aligned_balloc(usize alignment, usize size);
void aligned_dealloc(micron::__chunk<byte> memory, usize alignment);
micron::__chunk<byte> aligned_resize(micron::__chunk<byte> old, usize size, usize preserve_bytes, usize alignment);

// temporal allocation and window protection
byte *launder(usize size);
micron::__chunk<byte> launder_chunk(usize size);
void retire(byte *ptr);
void freeze(byte *ptr);
void freeze_sheet(byte *ptr);
void relinquish(byte *ptr);

// inspection and external memory registration
template <typename T> usize query_size(T *ptr);
bool is_present(byte *ptr);
bool within(byte *ptr);
usize musage();
template <u64 Sz> usize musage();
void which();
byte *mark_at(byte *ptr, usize size);
byte *unmark_at(byte *ptr, usize size);

// worker startup
extern "C" void __boot_abcmalloc() noexcept;

} // namespace abc
```

Pass a power-of-two alignment to the aligned allocation functions. `abc::aligned_alloc` also requires the size to be a multiple of the alignment. Release its result with `abc::aligned_free`. Pass the original alignment to `abc::aligned_dealloc` when releasing a chunk from `abc::aligned_balloc`.

`freeze` and `freeze_sheet` protect the entire backing window, including neighboring allocations. `relinquish` invalidates every grant in the window. If `realloc` fails for a nonzero size, the original allocation remains live.

The weak C exports are `malloc`, `calloc`, `realloc`, `free`, `aligned_alloc`, `posix_memalign`, `memalign`, `valloc` and `pvalloc`. C callers release the returned pointers with `free`, including those from the aligned variants.

##### Benchmarks

The hosted sweep compares **eight configurations at 18 request sizes and alignments**. It covers the pinned abcmalloc sweep and fibmalloc's fixed sizes from 16 B through 16 MiB, including 4 KiB and 64 KiB with matching alignment. The external allocators are glibc (system malloc), mimalloc, jemalloc, gperftools TCMalloc and oneTBB. Default fibmalloc, fibmalloc with a 16 MiB worker budget and 32 slots per supported small class, and abcmalloc `08b137fa36f7` use micron `e9d603dae6c2`. [Raw process results, build commands and library identities](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/raw.json.gz)

###### Latency and cycles

![Paired warm elapsed time for each fibmalloc configuration divided by each of six reference allocators over all 18 cases](https://github.com/rfgplk/fibmalloc/raw/release/benches/charts/allocation-comparison.light.png)

Each cell is the median of eight ratios, one per block, dividing fibmalloc's elapsed time by the reference allocator's time. Values below 1 favor fibmalloc. Blue and amber mark comparisons whose one-sided 95% bootstrap bounds both fall on the same side of parity. The bounds use 5,000 resamples of the matched blocks. [Per-size paired comparisons](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/paired.csv)

Default fibmalloc's paired upper bound on elapsed time was below parity in **18 of 18** cases against both abcmalloc and oneTBB, **17** against jemalloc, **16** against mimalloc and **10** against glibc. TCMalloc led default fibmalloc in **13 cases**. Fibmalloc led TCMalloc for 64 KiB-aligned requests and ordinary 1, 4 and 16 MiB requests. The 32 B bounds included parity. [Elapsed-time ratios and bounds for every request](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/paired.csv)

![User-mode core cycles and elapsed nanoseconds per warm round trip across all 18 request cases](https://github.com/rfgplk/fibmalloc/raw/release/benches/charts/allocation-cycles.light.png) ![Warm allocation, free and round-trip p50 and p99.9 latency for each allocator and request size](https://github.com/rfgplk/fibmalloc/raw/release/benches/charts/allocation-latency.light.png)

Each warm round trip allocates one object, writes its first byte and frees it. The throughput loop records elapsed ns and hardware user-mode core cycles without per-call timers. Elapsed time includes kernel work and time spent descheduled. Separate fenced timestamp passes measure allocation, free and the complete round trip. Their tables report p1, p10, p50, p90, p95, p99, p99.5, p99.9, p99.99, and both median and observed maxima in reference ticks and calibrated ns. The empty timestamp bracket records the timer overhead. [Round-trip cycles and elapsed time](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/roundtrip.csv) · [Per-call and cold percentiles](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/latency.csv)

The 32 B and 4 KiB columns time one warm allocation/free pair. The p99.9 column times allocation alone. The memory columns show the cold process holding 32 MiB of ordinary 4 KiB requests.

| Allocator                  | 32 B pair (ns) | 4 KiB pair (ns) | 4 KiB pair (core cycles) | 4 KiB alloc p99.9 (ns) | Full RSS (MiB) | Payload / RSS |
| -------------------------- | -------------- | --------------- | ------------------------ | ---------------------- | -------------- | ------------- |
| fibmalloc                  | 9.87           | 18.77           | 49.7                     | 40.5                   | 42.2           | 75.9%         |
| fibmalloc, 16 MiB budget   | 12.34          | 13.54           | 50.2                     | 32.5                   | 42.7           | 74.9%         |
| abcmalloc                  | 22.10          | 21.78           | 72.0                     | 33.0                   | 68.5           | 46.7%         |
| glibc 2.43                 | 9.43           | 26.66           | 79.4                     | 40.5                   | 36.3           | 88.2%         |
| mimalloc 2.2.3             | 18.04          | 28.97           | 87.2                     | 65.5                   | 38.3           | 83.5%         |
| jemalloc 5.3.0             | 21.56          | 22.62           | 64.2                     | 94.7                   | 38.0           | 84.3%         |
| gperftools TCMalloc 2.18.1 | 9.67           | 10.90           | 29.4                     | 36.7                   | 40.3           | 79.4%         |
| oneTBB 2022.3.0            | 24.66          | 26.12           | 72.8                     | 47.3                   | 47.4           | 67.5%         |

###### Memory use, occupation and fragmentation

![Full, peak and post-release RSS and requested bytes as a share of RSS for all eight configurations, plus published backing and occupation for the micron builds](https://github.com/rfgplk/fibmalloc/raw/release/benches/charts/allocation-memory.light.png) ![Unused grant capacity and extra published backing and RSS growth after fragmented refill](https://github.com/rfgplk/fibmalloc/raw/release/benches/charts/allocation-fragmentation.light.png)

**Resident occupation** is live requested bytes divided by whole-process RSS. It includes the cost of the allocator, runtime and measurement buffers in the denominator. The three micron builds also report requested and granted bytes as percentages of the user backing returned by `abc::musage()`. **Internal fragmentation** is the unused fraction of live grant bytes that the provider reports as usable by its caller. The harness reads usable sizes outside the timed phases. Peak observed RSS is the largest kernel high-water mark or sampled `smaps_rollup` RSS through release. The snapshot table includes anonymous RSS, private dirty memory and virtual size. [Memory snapshots and occupation](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/memory.csv)

The burst targets 32 MiB of requested payload, with a cap of 32,768 live allocations. The 16 MiB case uses four allocations for a 64 MiB burst. One run frees alternating blocks and refills with half as many requests of twice the size. A fresh process builds the same live size mix without the intervening frees. The table subtracts the fresh process's RSS growth from the refill process's RSS growth, using each process's own starting RSS. A negative delta means the fragmented history ended with less resident growth. [Fragmented and fresh-fill results](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/fragmentation.csv)

At 32 MiB live in ordinary 4 KiB requests, the payload occupied **96.3%** of fibmalloc's published backing and **19.1%** of abcmalloc's. Alignment changed the resident cost. With 4 KiB-aligned requests, peak observed RSS reached **151.6 MiB** for default fibmalloc, **108.5 MiB** for abcmalloc and **54.3 MiB** for both mimalloc and jemalloc. At 32 KiB, default fibmalloc's RSS grew **23.9 MiB** more after fragmented refill than after fresh fill. The corresponding deltas were **18.0 MiB** for abcmalloc and **16.0 MiB** for glibc, mimalloc and TCMalloc. [Phase measurements](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/memory.csv) · [Matched refill deltas](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/fragmentation.csv)

###### Worker boot and first writes

![Explicit worker boot time, median cold allocation with page writes, and cold-fill minor faults by request size](https://github.com/rfgplk/fibmalloc/raw/release/benches/charts/allocation-cold.light.png)

The cold fill writes one byte on every system page intersecting each request. At 4 KiB, default fibmalloc recorded **67** minor faults during explicit boot and **9,635** during fill. Provisioning moved those counts to **4,947** and **4,909**. The glibc fill recorded **8,224** faults and mimalloc recorded **17**. The explicit boot panel covers the three micron builds. Pinned abcmalloc initializes on its first allocation. Each peer starts its cold workload after the loader and benchmark harness have initialized. [Boot and first-write measurements](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/memory.csv)

###### Reproduce the figures

The figures show medians from **3,456 measured processes** across eight matched blocks on 10 December 2026. All ran on CPU 10 of a shared Core i7-5960X with Linux `7.3.6-200.fc44.x86_64` and GCC 16.2.1. Every provider ran once in each order position for each case. The host guard briefly suspended the 4 MiB group in block seven. All eight configurations and three modes were rerun for that group.

Warm timing, fragmented refill and fresh fill each start a new process. Each warm phase takes 1,000,000 samples through 64 KiB and 100,000 from 256 KiB through 16 MiB. The cold tables give the sample count and report tail percentiles when the burst contains observations beyond the requested rank.

The micron builds call `abc::balloc` and `abc::aligned_balloc` directly. Each external allocator has its own executable linked to its native API. The runner checks the dynamic loader's bindings for the ordinary, aligned, free and usable-size calls and records the resolved library and its SHA-256. Rebuilding requires the glibc, mimalloc, jemalloc and oneTBB headers and their shared libraries, plus gperftools' `libtcmalloc.so.4`. Linux supplies RSS and hardware counters, with per-call timing from the x86-64 timestamp counter. [Benchmark source](https://github.com/rfgplk/fibmalloc/blob/release/benches/allocation_profile.cpp) · [Provider entry points](https://github.com/rfgplk/fibmalloc/blob/release/benches/allocation_provider.hpp)

```shell
ninja bench_allocations
python3 scripts/allocation_analysis.py .build/allocation-profile/raw.json
```

The analysis script uses NumPy and Matplotlib and accepts either archived capture. The capture runner accepts `--cpu`, `--case` and `--resume` through `scripts/guarded python3 scripts/allocation_bench.py`. Use `--peers glibc tcmalloc` to select external libraries, or `--peers` alone for the original three micron builds. [Capture runner](https://github.com/rfgplk/fibmalloc/blob/release/scripts/allocation_bench.py) · [Analysis and chart generator](https://github.com/rfgplk/fibmalloc/blob/release/scripts/allocation_analysis.py) · [Earlier seven-block micron-only capture](https://github.com/rfgplk/fibmalloc/blob/release/benches/results/allocation-profile/micron-only-7-blocks.json.gz)

##### Testing & validation

Run the following targets from the repository root. The standalone build and its smoke tests need no systemd session. The larger test and benchmark targets use `scripts/guarded` and require a systemd user session with cgroup v2, `flock`, GCC and binutils. The scripts export pinned inputs under `.build`, fetching missing revisions from GitHub. Comparisons and tests using the original compiler flags also use [abcmalloc](https://github.com/rfgplk/abcmalloc/tree/08b137fa36f75c73cf1ff38b4bf1e899bd855aad). A shared lock serializes compilation, tests and benchmarks. The scope limits resident memory, disables swap for the tests and caps CPU use at two cores. If the guard reports insufficient memory, wait for the host to recover and retry the target.

| Command                                                                               | Coverage                                                                                                                       |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `ninja abi`                                                                           | Separate C caller, two C++ translation units, weak exports, tree oracles, worker policy fixtures, provisioning and remote free |
| `ninja check`                                                                         | Original standalone tests and micron's native configuration matrix with shared-host endurance parameters                       |
| `ninja soak`                                                                          | Four long soaks at 65,536,000 operations each, including all ten random seeds and both 16-worker tests                         |
| `ninja abcmalloc_tests`                                                               | Original standalone core, rigor and Doctor target groups. The single-thread soak uses the operation cap                        |
| `ninja cross`                                                                         | Original ARMv7 and AArch64 matrix, Fibonacci oracles, slot batches and inspection offsets under QEMU                           |
| `ninja freestanding`                                                                  | Default and all-options static executables using micron startup on amd64, i386, ARMv7 and AArch64                              |
| `ninja bench`                                                                         | Alternating pinned allocator pairs, one million measured samples per workload and process                                      |
| `ninja bench_allocations`                                                             | Per-size cycles, latency, occupation, first writes and fragmented refill across eight allocator configurations                 |
| `ninja legacy`                                                                        | All six original benchmark programs against each allocator                                                                     |
| `ninja growth`                                                                        | First writes during growth to 32 MiB for abcmalloc and both fibmalloc worker configurations                                    |
| `scripts/guarded --bulk python3 scripts/check.py fib soak_serial_bulk --profile full` | The original 8 GiB, four-million-operation test, with live host-headroom monitoring                                            |

The upstream `core/abcmalloc_leak` intentionally loops forever. The runner records CPU progress and resident pages during a timed observation. The other endurance tests accept their original default settings through `--profile full`. The benchmark sources live in `tests/general` and `benches`.

The test runners define `FIBMALLOC_LEGACY_SHEETS` for the upstream sheet, buddy and TLSF fixtures that instantiate those allocators directly.

##### License

Fibmalloc is distributed under the [MIT License](https://github.com/rfgplk/fibmalloc/blob/release/LICENSE). The installed micron headers retain their [Boost Software License](https://github.com/rfgplk/micron.cpp/blob/e9d603dae6c27f52ae223e9c85fdaf2657fd4b0f/LICENSE_1_0.txt).

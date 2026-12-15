---
title: Is xsync.Map Still Worth It After Go's sync.Map Rewrite?
link: https://puzpuzpuz.dev/is-xsync-map-still-worth-it-after-go-s-sync-map-rewrite
source: lobste-rs
published: 2026-12-13T20:19:31Z
updated: 2026-12-13T20:19:31Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- puzpuzpuz.dev via carlana
labels:
- go
summary: Comments
content: extracted
html: 2026-12-13-is-xsync-map-still-worth-it-after-go-s-sync-map-rewrite.html
remote_preview:
  url: https://cdn.hashnode.com/uploads/covers/61c72cae1de80a7fb227e235/866bbadd-22d5-46a4-8091-a52ec8ac776e.jpg
  alt: Is xsync.Map Still Worth It After Go's sync.Map Rewrite?
---

Ever since Go 1.24 quietly replaced the internals of `sync.Map` with `internal/sync.HashTrieMap`, a fair question has come up: is [`xsync.Map`](https://github.com/puzpuzpuz/xsync) still faster, or has the standard library caught up?

The short answer is that the new `sync.Map` is a massive improvement over the old one, and it is genuinely good now. At the same time, `xsync.Map` is still noticeably faster across integer keys, string keys, and map sizes from 16 to 100,000 entries, uses 2.2x–3.2x less memory once populated, and offers an API that `sync.Map` still cannot match.

I expanded `xsync`'s comparison benchmarks on Go 1.27.5 - covering `xsync.Map`, `sync.Map`, and a `sync.RWMutex`-guarded built-in `map` - and documented the full results [`here`](https://github.com/puzpuzpuz/xsync/blob/main/SYNC_MAP_COMPARISON.md). Here is the short version.

## What Changed in `sync.Map`

Before Go 1.24, `sync.Map` used a two-map layout: an atomic read-only snapshot paired with a mutex-guarded dirty map. That worked well for read-mostly caches once warmed up, but fell apart under concurrent writes. In our old Go 1.19 benchmarks, `sync.Map` actually got *slower* as you added CPU cores on a 75% read / 25% write workload.

Starting in Go 1.24, `sync.Map` wraps `internal/sync.HashTrieMap[any, any]` - a 16-way concurrent hash-trie originally built for Go 1.23's `unique` package. Reads walk the trie lock-free, writes lock individual trie nodes instead of a global dirty map, there is no warm-up promotion step anymore, and empty trie nodes are pruned right away on delete.

In the new benchmarks, `sync.Map` scales nicely across cores even with concurrent writes, and starting from an empty map (`NoWarmUp`) performs almost identically to a pre-populated map (`WarmUp`). That alone is a huge win for Go's standard library.

## How They Compare on Go 1.27.5

All benchmarks below were run on an AMD Ryzen 9 7900 (12 physical cores / 24 threads) with Go 1.27.5, 6 runs per case analyzed with `benchstat` (every speedup noted below has `p = 0.002`). Writes are split 50/50 between `Store` and `Delete` over uniform random keys.

### String Keys (1,000 Entries, `maphash.Comparable`)

To avoid relying on `xsync.Map`'s inline integer hasher (`hashUint64`), let's start with 46–49 byte `string` keys where `xsync.Map` hashes every lookup through `maphash.Comparable` (and stored keys use distinct backing arrays from lookup keys so equality checks cannot short-circuit on pointer identity).

Across all 42 `[string, int]` cases (`WarmUp` and `NoWarmUp`, 1 to 24 CPUs), `xsync.Map` had a geomean of **5.72 ns/op (175M ops/s)** versus **8.95 ns/op (112M ops/s)** for `sync.Map` - **1.57x faster** overall.

Here is the warmed-up throughput at 1, 12, and 24 CPUs, alongside a plain `sync.RWMutex` + `map[string]int` baseline (higher is better):

![](https://cdn.hashnode.com/uploads/covers/61c72cae1de80a7fb227e235/5439482f-f855-4dc8-b28d-8fcf2eee50c4.png)

| Workload   | CPUs | `xsync.Map`  | `sync.Map`   | `RWMutex+map` | `xsync` vs. `sync.Map` | `xsync` vs. `RWMutex` |
| ---------- | ---- | ------------ | ------------ | ------------- | ---------------------- | --------------------- |
| 100% Reads | 1    | 61.8M ops/s  | 37.8M ops/s  | 58.3M ops/s   | **1.63x**              | 1.06x                 |
| 100% Reads | 12   | 657.3M ops/s | 415.3M ops/s | 34.1M ops/s   | **1.58x**              | 19.26x                |
| 100% Reads | 24   | 655.2M ops/s | 481.4M ops/s | 33.8M ops/s   | **1.36x**              | 19.41x                |
| 99% Reads  | 1    | 56.7M ops/s  | 40.8M ops/s  | 50.7M ops/s   | **1.39x**              | 1.12x                 |
| 99% Reads  | 12   | 542.6M ops/s | 367.9M ops/s | 31.8M ops/s   | **1.48x**              | 17.05x                |
| 99% Reads  | 24   | 683.9M ops/s | 421.3M ops/s | 30.5M ops/s   | **1.62x**              | 22.45x                |
| 90% Reads  | 1    | 52.7M ops/s  | 34.6M ops/s  | 48.1M ops/s   | **1.52x**              | 1.10x                 |
| 90% Reads  | 12   | 298.4M ops/s | 176.5M ops/s | 35.5M ops/s   | **1.69x**              | 8.41x                 |
| 90% Reads  | 24   | 359.7M ops/s | 176.9M ops/s | 34.3M ops/s   | **2.03x**              | 10.50x                |
| 75% Reads  | 1    | 44.7M ops/s  | 29.1M ops/s  | 43.4M ops/s   | **1.54x**              | 1.03x                 |
| 75% Reads  | 12   | 187.2M ops/s | 98.2M ops/s  | 33.6M ops/s   | **1.91x**              | 5.56x                 |
| 75% Reads  | 24   | 218.5M ops/s | 92.6M ops/s  | 32.7M ops/s   | **2.36x**              | 6.69x                 |

Notice how `RWMutex+map` actually beats `sync.Map` at 1 CPU (and allocates 0 `B/op` on steady-state overwrites), then immediately degrades at 2+ CPUs even on 100% reads as `RLock`/`RUnlock` bounce the shared reader counter across cores.

On `[int, int]` keys (1,000 entries, 42 cases), where `xsync.Map` also uses its inline `hashUint64` hasher and avoids interface boxing of integers `>= 256`, the gap widens further: geomean **3.95 ns/op (253M ops/s)** vs. **7.45 ns/op (134M ops/s)** (**1.89x faster**, ranging from **1.6x to 2.6x**).

On steady-state allocations at 75% reads, `xsync.Map` allocates **2–3 B/op** on strings (**1–2 B/op** on ints) compared to **10 B/op** on strings (**8 B/op** on ints) for `sync.Map` - roughly **3x–4x lower allocation pressure**.

### Small vs. Large Maps (16 to 100,000 String Entries, No `WithPresize`)

Another fair question is whether `WithPresize` or a small L2-resident working set (1,000 keys) skews the numbers. Running both maps with **natural growth from empty** (no `WithPresize`) across `16`, `1,000`, and `100,000` string entries yields a **1.76x** geomean speedup for `xsync.Map` across all 36 cases:

![](https://cdn.hashnode.com/uploads/covers/61c72cae1de80a7fb227e235/e432e39c-5c4c-44f6-9c86-14c20b745afc.png)

| Entries | Workload   | CPUs | `xsync.Map`  | `sync.Map`   | Speedup   |
| ------- | ---------- | ---- | ------------ | ------------ | --------- |
| 16      | 100% Reads | 12   | 778.3M ops/s | 501.9M ops/s | **1.55x** |
| 16      | 90% Reads  | 24   | 148.9M ops/s | 44.5M ops/s  | **3.35x** |
| 16      | 75% Reads  | 24   | 64.7M ops/s  | 24.0M ops/s  | **2.70x** |
| 1,000   | 100% Reads | 12   | 663.0M ops/s | 418.1M ops/s | **1.59x** |
| 1,000   | 75% Reads  | 24   | 202.8M ops/s | 136.2M ops/s | **1.49x** |
| 100,000 | 100% Reads | 1    | 23.5M ops/s  | 10.6M ops/s  | **2.23x** |
| 100,000 | 100% Reads | 12   | 272.9M ops/s | 134.5M ops/s | **2.03x** |
| 100,000 | 75% Reads  | 24   | 224.9M ops/s | 128.3M ops/s | **1.75x** |

Two interesting effects show up at the extremes:

- **At 16 entries under writes:** Most concurrent updates in `HashTrieMap` collide on the root `indirect` node's mutex, whereas `xsync.Map` spreads those 16 keys across 32 independent bucket mutexes (**2.0x–3.35x** faster).
- **At 100,000 entries on reads:** `xsync.Map`'s read speedup widens to **2.0x–2.2x** as `HashTrieMap` chases ~5 pointer-linked trie levels across L3 cache.

### Why `xsync.Map` Still Pulls Ahead

Three things explain most of the gap:

```text
xsync.Map[K, V] (1 flat lookup -> 1 cache-line bucket):
  table.buckets[hash & mask] ──▶ [ 64B bucket: lock | SWAR meta | 5x *entry[K,V] ]

sync.Map (HashTrieMap[any, any], multi-hop pointer chase):
  root ──▶ indirect(16) ──▶ indirect(16) ──▶ indirect(16) ──▶ entry[any,any] ──▶ boxed K/V
```

1. **Flat cache-line buckets vs. trie pointer chasing.** `xsync.Map` indexes straight into a contiguous slice of 64-byte buckets and scans up to 5 entries in a single cache line using SWAR metadata tags. A 16-way hash-trie chases 3–4 heap-allocated node pointers for 1,000 keys and ~5 levels for 100,000 keys.
2. **Generics vs.** `any`**.** `xsync.Map[K, V]` stores typed keys and values directly in a compact entry struct (16 bytes for `[int, int]`, 24 bytes for `[string, int]`). `sync.Map` still uses `any` for backwards compatibility, paying interface boxing allocations on writes and type assertions on reads.
3. **Write scaling under churn.** At 75% reads on 1,000 keys, `sync.Map` plateaus around 8 CPUs (~103M ops/s on strings, ~113M ops/s on ints) as concurrent deletes and inserts contend on parent trie nodes while pruning and expanding them. `xsync.Map` keeps scaling to 24 CPUs.

## Memory Footprint: A Surprising Crossover

It is well known that `sync.Map` has a tiny empty footprint while `xsync.Map` allocates a minimum table upfront. What surprised me when measuring **live retained heap bytes after GC** (`BenchmarkMapMemoryFootprint`, natural growth, excluding caller-owned key slices) is how decisively that flips once a map actually holds data:

![](https://cdn.hashnode.com/uploads/covers/61c72cae1de80a7fb227e235/162eff88-adda-4f84-8640-26691a1b1250.png)

| Key Type | Entries   | `xsync.Map`                | `sync.Map`               | Smaller By              |
| -------- | --------- | -------------------------- | ------------------------ | ----------------------- |
| `string` | 0 (empty) | 3.0 KB                     | **48 B**                 | `sync.Map` (~62x)       |
| `string` | 16        | 3.3 KB                     | **1.9 KB**               | `sync.Map` (1.71x)      |
| `string` | 1,000     | **56.6 KB**                | 124.6 KB                 | `xsync.Map` (**2.20x**) |
| `string` | 100,000   | **4.47 MiB** (~47 B/entry) | 12.78 MiB (~134 B/entry) | `xsync.Map` (**2.86x**) |
| `int`    | 0 (empty) | 3.0 KB                     | **48 B**                 | `sync.Map` (~62x)       |
| `int`    | 16        | 3.2 KB                     | **1.7 KB**               | `sync.Map` (1.89x)      |
| `int`    | 1,000     | **48.8 KB**                | 114.8 KB                 | `xsync.Map` (**2.35x**) |
| `int`    | 100,000   | **3.71 MiB** (~39 B/entry) | 12.01 MiB (~126 B/entry) | `xsync.Map` (**3.24x**) |

For empty or tiny maps (0–16 entries), `sync.Map` wins hands down. Once you store 1,000+ entries, `HashTrieMap`'s 152-byte `indirect` nodes, 48-byte `entry[any, any]` structs, and boxed interface values add up to **2.2x–3.2x more live heap** than `xsync.Map`'s flat buckets - along with more pointers for Go's GC to scan.

## Concurrent `Range`: Where `sync.Map` Wins (Unless You Use `RangeRelaxed`)

One workload where `sync.Map` beats standard `xsync.Map` is parallel full-map iteration (`Range`, 1,000 string entries):

![](https://cdn.hashnode.com/uploads/covers/61c72cae1de80a7fb227e235/a780dc6a-4dc8-4568-aec2-99aaeba743b4.png)

| CPUs | `xsync.Map.RangeRelaxed` | `sync.Map.Range` | `xsync.Map.Range` |
| ---- | ------------------------ | ---------------- | ----------------- |
| 1    | **1.63 µs**              | 4.16 µs          | 3.78 µs           |
| 4    | **0.42 µs**              | 1.04 µs          | 1.38 µs           |
| 12   | **0.16 µs**              | 0.39 µs          | 2.18 µs           |
| 24   | **0.15 µs**              | 0.33 µs          | 1.75 µs           |

Because `xsync.Map.Range` acquires per-bucket locks to guarantee at-most-once snapshots across concurrent mutations, parallel `Range` callers contend on those locks at 4–24 CPUs - making `sync.Map.Range` up to **5.6x faster** at 12 CPUs. If your workload can tolerate revisiting a key that is concurrently deleted and re-inserted during a scan, lock-free `xsync.Map.RangeRelaxed` (or `AllRelaxed`) is **2.2x–2.6x faster than** `sync.Map.Range` at every core count.

## It Is Not Just About Benchmarks

Even if the two maps ran at the exact same speed, their APIs and trade-offs are quite different.

Where `xsync.Map` shines:

- **Compile-time generics:** No `v.(MyType)` boilerplate or runtime type-assertion panics.

- **Atomic** `Compute`**:** Update, delete, or cancel an entry atomically under the bucket lock - even for non-comparable value types like slices or structs containing slices, where `sync.Map.CompareAndSwap` panics. Compare incrementing a counter in `xsync.Map`:

  ```go
  m.Compute("hits", func(old int, loaded bool) (int, xsync.ComputeOp) {
      return old + 1, xsync.UpdateOp
  })
  ```

  against the equivalent CAS retry loop in `sync.Map`:

  ```go
  for {
      raw, loaded := m.Load("hits")
      if !loaded {
          if _, existed := m.LoadOrStore("hits", 1); !existed {
              break
          }
          continue
      }
      old := raw.(int)
      if m.CompareAndSwap("hits", old, old+1) {
          break
      }
  }
  ```

- **Handy primitives** `sync.Map` **does not have:** `LoadOrCompute` (compute a missing value once under contention), `DeleteMatching` (atomic bulk eviction for caches), `Size()` (fast striped estimate without scanning the map), Go 1.23+ `All()`/`AllRelaxed()` iterators, `ToPlainMap`, `Stats()`, `WithPresize`, and `WithGrowOnly`.

Where `sync.Map` shines (and why Go chose `HashTrieMap` over a resizing hash table like CLHT):

Go's `HashTrieMap` was designed first for the `unique` package, which needed prompt shrinking as weak-pointer entries get GC'd, a usable zero value, and lock-free at-most-once iteration - all constraints where a hash-trie fits better than a resizing bucket array:

- **Zero dependencies:** It is right there in the standard library.
- **Usable zero value and tiny empty/small footprint:** `var m sync.Map` works without a constructor and takes just **48 bytes** until the first write. By contrast, `xsync.NewMap` allocates **\~3.0 KB** upfront (32 cache-line buckets + 8 striped counters) and panics if you use a zero value. If you embed thousands of mostly-empty maps inside structs, `sync.Map` is much leaner.
- **No global rehashing and prompt shrinking:** Trie nodes expand and shrink incrementally. `xsync.Map` grows via cooperative table rehashing and only shrinks automatically when occupancy drops below 1/128 (or on `Clear`).
- **No callback deadlock footgun and lock-free strict** `Range`**:** `xsync.Map`'s `Compute`, `LoadOrCompute`, and `DeleteMatching` callbacks run with a bucket lock held, so they must stay short and never call back into the same map. `sync.Map` has no locking callbacks, and its `Range` is lock-free while still visiting each key at most once.

## Bottom Line

- **Use** `sync.RWMutex` **\+ built-in** `map` when access is mostly single-goroutine, or you need multi-key transactions and zero steady-state overwrite allocations.
- **Use Go 1.24+'s** `sync.Map` when you want zero external dependencies, need a usable zero value, hold thousands of tiny/mostly-empty maps, or rely heavily on concurrent strict `Range` scans.
- **Use** [`xsync.Map`](https://github.com/puzpuzpuz/xsync) (`go get github.com/puzpuzpuz/xsync/v4`) when concurrent map throughput, latency, or heap footprint on populated maps is on a hot path, when you want generic type safety without wrapper boilerplate, or when you need atomic operations like `Compute`, `LoadOrCompute`, `DeleteMatching`, or `Size()`.

You can find the full benchmark tables, reproduction commands, and feature-by-feature breakdown [here](https://github.com/puzpuzpuz/xsync/blob/main/SYNC_MAP_COMPARISON.md).

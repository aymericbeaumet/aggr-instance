---
title: Ruby 4.1 Is the Most Memory Efficient Version of Ruby
link: https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/
source: hnrss-org
published: 2026-12-20T10:44:30Z
updated: 2026-12-20T10:44:30Z
first_seen: 2026-12-22T18:12:58.131718624Z
authors:
- ksec
content: extracted
html: 2026-12-20-ruby-4-1-is-the-most-memory-efficient-version-of-ruby.html
remote_preview:
  url: https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/31c8bff3058f0615265eb509a2375fda8bffb210.png
---

One of Ruby’s strengths has always been the ability to adapt to the demands of the era. Ruby was designed to enable developers to have outsized productivity. In the 2000s and 2010s, this allowed many companies to accelerate and build for the web era. In the 2020s, these companies proved that Ruby can scale by improving interpreter and GC performance, and introducing just-in-time compilers to further accelerate performance. In 2026, we have another unique problem: [RAMpocalypse](https://en.wikipedia.org/wiki/2025%E2%80%93present_global_memory_supply_shortage). Driven by the AI boom, beginning around the end of 2025, computer memory has been facing a shortage and has been skyrocketing in price. We are proud to say that Ruby will once again adapt to this new era and 4.1 will be the most memory efficient version of Ruby ever.

On railsbench, at 96MB, Ruby 4.1.0-preview2 is the most memory efficient version of Ruby since Ruby 3.2 (which is the earliest version of Ruby that railsbench supports).

![Memory usage of Ruby 3.2 to 4.1.0-preview2 on railsbench](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/railsbench.png)\
Memory usage of Ruby 3.2 to 4.1.0-preview2 on railsbench

In fact, using an [LLM generated Rails-like app](https://github.com/peterzhu2118/ruby-mem-benchmark) that runs on Ruby versions back to 1.8, we can see that 4.1.0-preview2 is once again the memory champion.

![Memory usage of Ruby 1.8 to 4.1.0-preview2 on a Rails-like app](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/rails-like.png)\
Memory usage of Ruby 1.8 to 4.1.0-preview2 on a Rails-like app

### Analysis

We can analyze the memory utilization of Ruby 4.0 and 4.1.0-preview2 to determine where the 18.4MB of memory savings in railsbench comes from. While we have made many memory improvements to Ruby, the most significant ones are the following:

- Finer GC slot sizes reduced memory utilization by 1.5MB.
- Improvements to hashes reduced memory utilization by 0.25MB.
- Reduction in instruction sequence size reduced memory utilization by 13MB.
- Avoiding allocating call caches for cold methods reduced memory utilization by 0.2MB.

Each of these improvements will be discussed in more detail in this blog post.

## Finer GC slot sizes

Ruby’s garbage collector is responsible for managing the lifecycle of objects, including allocating them. Objects are allocated in several different fixed slot sizes. Previously, there were five different slot sizes: 40, 80, 160, 320, and 640 bytes. As of [PR 16282](https://github.com/ruby/ruby/pull/16282) by [Matt Valentine-House](https://github.com/eightbitraptor), there are now 12 different slot sizes, ranging from 32 bytes all the way to 1024 bytes. Finer sizes allow objects to waste less memory because they can be allocated in a size closer to what they need.

For example, consider this string and its memory size:

```ruby
require "objspace"

str = "Hello, world!!!!"

puts ObjectSpace.memsize_of(str)
```

The string, with its metadata, takes 41 bytes in size. However, on Ruby 4.0, the code outputs `80`, which means that it wastes 39 bytes of memory! On Ruby 4.1, it outputs `64`, which is much closer to the desired size.

## Dynamic AR hash size

Ruby’s hashes use two different ways to store the data:

- **AR table**: AR (short for array) tables are used when there are 8 or fewer elements in the hash. AR tables store the key-value pairs in an array and perform a linear search for a lookup.
- **ST table**: ST tables use a traditional hash table that uses the hash values of the keys to assign entries to buckets. This allows for O(1) lookup time.

In prior versions of Ruby (4.0 and earlier), AR tables were always allocated to fit 8 elements. This was very wasteful for hashes that contained very few elements. In fact, in Shopify’s monolith, we’ve found that over 50% of all hashes have 2 elements or fewer. This means that we were wasting at least 96 bytes of the 160 bytes in those AR hashes, which is 60% of their size!

In [PR 18345](https://github.com/ruby/ruby/pull/18345), [Jean Boussier](https://github.com/byroot) implements dynamically sized hashes. We can see that prior to this PR, hashes with 8 or fewer elements were always 160 bytes (as AR tables) and only increased in size when they had more than 8 elements (as ST tables):

```plaintext
size: 0	memsize: 160
size: 1	memsize: 160
size: 2	memsize: 160
size: 3	memsize: 160
size: 4	memsize: 160
size: 5	memsize: 160
size: 6	memsize: 160
size: 7	memsize: 160
size: 8	memsize: 160
size: 9	memsize: 464
```

After this change, AR hashes can be as small as 64 bytes when they contain 2 or fewer elements, and their size grows incrementally depending on how many elements they were created with:

```plaintext
size: 0	memsize: 64
size: 1	memsize: 64
size: 2	memsize: 64
size: 3	memsize: 80
size: 4	memsize: 96
size: 5	memsize: 128
size: 6	memsize: 128
size: 7	memsize: 160
size: 8	memsize: 160
size: 9	memsize: 448
```

However, this change assumes that most hashes do not increase significantly in size after being allocated. While this assumption is generally true, it does mean that this change performs worse in very specific circumstances. For example, consider the following code, which creates an empty hash and inserts 8 elements into it afterward:

```ruby
require "objspace"

h = {}
(1..8).each { |i| h[i] = i }

puts ObjectSpace.memsize_of(h)
```

Before this change, this hash occupied 160 bytes because all the elements fit inside the AR table, but in Ruby 4.1, it occupies 256 bytes because it is converted to an ST table.

Jean has made many improvements to the memory efficiency of hashes, which you can [read about in more detail on his blog](https://byroot.github.io/ruby/performance/2026/08/05/shrinking-ruby-hashes.html).

## Instruction sequence

Instruction sequences in Ruby are internal objects that represent code. These can be a method, block, proc, or code from `eval`. In most Rails applications, instruction sequences are by far the object type that uses the most memory, so any memory savings for them will have a high impact. Because of that, there have been many memory improvements to instruction sequences. Not all are discussed in this blog post, but some of the most interesting ones are shown below.

### Local variable states

For every local variable in the instruction sequence, it can be in one of three states:

- `lvar_uninitialized`: The local variable is never assigned any value.
- `lvar_initialized`: The local variable is assigned exactly once.
- `lvar_reassigned`: The local variable is assigned more than once.

It stores these states in an array indexed by a counter assigned to each local variable during compilation of the instruction sequence. There were two significant improvements to local variable states, described below.

#### Shrink local variable states

In C, an enum by default is the same size as an integer, which is 4 bytes, which allows over 4 billion different enum values. Local variable states use an enum, but it only has three states, which can be represented using only 2 *bits*. This meant that every local variable state was wasting 3.75 bytes, which is 93.75% wasted! [PR 18397](https://github.com/ruby/ruby/pull/18397) fixes this by tightly packing the local variable state array to only use 2 bits for each element.

#### Embedded local variable states

While the previous change shrank the size of each local variable state, it was still inefficient because local variable states were stored in a separate array. Most instruction sequences only have a handful of local variables, so the local variable state array might only be a byte or two (remember that each byte can now hold states for 4 local variables). However, it takes 8 bytes to hold a pointer to that array! This means that, in most cases, it takes more memory for bookkeeping than for actually storing useful data.

So, in [PR 18576](https://github.com/ruby/ruby/pull/18576), the local variable states are embedded into the 8-byte pointer if there are 32 or fewer local variables, which is the case for most instruction sequences. This avoids a memory allocation in most cases, which decreases memory utilization and (slightly) improves performance, a win-win!

### Instruction info

Metadata for each instruction in the instruction sequence is stored in a separate array, which includes the line number, the ID of the node in the abstract syntax tree (AST), and TracePoint events associated with the instruction. This information is stored separately from the instruction for performance reasons since this data is rarely accessed.

#### Move node ID to a separate buffer

Since instruction info is rarely accessed, it uses a clever memory optimization technique that combines adjacent instruction info entries if their data are identical. However, in practice, this doesn’t perform well because of a major problem. Consider the following single line of code:

```ruby
a = "hello" + 1.to_s
```

This single line of code contains six instructions and five different node IDs. This is because there is one instruction to create the string, one to create the integer `1`, one for the `to_s` call, one for the `+` call, and two to assign the resulting value to the local variable `a`. This results in five different node IDs because each one of these is a different node in the AST, which results in five instruction info entries, meaning we’re only able to save one instruction info entry. Since each instruction info entry is 24 bytes in size (8 bytes each for line number, node ID, and TracePoint events), the instruction info array would use 120 bytes of memory.

Since it’s most likely that only node IDs differ between instructions, [PR 19514](https://github.com/ruby/ruby/pull/19514) moves node IDs to a separate array so that instruction info only contains line number and TracePoint events. By doing this, we reduce the instruction info array from five entries to just one. This means that the memory usage for the line of code shown above is 48 bytes for the node IDs (six node ID entries at 8 bytes each) plus 16 bytes for instruction info, which totals 64 bytes. So this change decreased the memory utilization of that line of code by 56 bytes.

In Shopify’s monolith, this change decreased the memory footprint of instruction sequences by slightly over 1%.

#### Encode node ID with LEB128

The previous change was two steps forward and one step back. It generally decreases memory utilization, but it certainly increases memory used by node IDs since they are no longer deduplicated. We could apply deduplication to them, but it’s not likely to decrease memory utilization by much since most AST nodes only result in one instruction. However, AST node IDs are assigned sequentially, so they’re likely to be small numbers, but we use 64-bit (8-byte) integers because we need to support large Ruby source files.

So how can we store likely-small numbers while keeping support for large ones? We can use [Little Endian Base 128 encoding](https://en.wikipedia.org/wiki/LEB128) (or LEB128 for short). LEB128 is a variable-length encoding for integers. For each byte (8 bits), it uses the bottom 7 bits to store the number, and if the top bit (8th bit) is a 1, then it means that the next byte continues to be part of this integer. This means that node IDs 0-127 can fit into one byte, 128-16,383 into two bytes, 16,384-2,097,151 into three bytes, and so on.

[PR 19524](https://github.com/ruby/ruby/pull/19524) implemented node IDs to be encoded using LEB128.

In fact, in Shopify’s monolith, the non-test source file with the highest number of AST nodes has only 70k nodes. This means that every node ID uses at most three bytes. The average file only has 264 AST nodes, which fits easily in two bytes. Overall, in Shopify’s monolith, we saw that this change decreased the memory footprint of instruction sequences by slightly over 1%.

```ruby
a = "hello" + 1.to_s
```

If we look at this line of code again, since every node ID fits into a single byte, this decreases node IDs’ memory usage from 48 bytes to just 6 bytes (one byte for each node ID), which is a decrease of 42 bytes.

#### Delta zigzag encoding for node IDs

In the analysis above, the average file still has over 127 AST nodes, which meant that many node IDs were still being encoded using two or more bytes. Could we do better and encode most, if not all, of them using just a single byte? We could, using delta zigzag encoding. Let’s take a look at how delta zigzag encoding works.

Storing the delta simply means that we store how much the value has changed compared to the last one.

![Diagram showing deltas](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/delta.svg)\
Diagram showing deltas

Zigzag encoding is a way to store signed integers using unsigned ones. Non-negative numbers are stored as their value multiplied by two. Negative numbers are stored as their absolute values multiplied by two minus one.

![Diagram showing how positive and negative integers map in zigzag encoding](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/zigzag.svg)\
Diagram showing how positive and negative integers map in zigzag encoding

If we store the deltas, then most of the node IDs can be stored using small integers. If we add zigzag encoding, the deltas become non-negative integers, which makes it easier to use LEB128 encoding. So by combining deltas, zigzag encoding, and LEB128 encoding, we can store node IDs even more efficiently, resulting in the node ID being just a single byte in almost all cases. This was implemented in [PR 19528](https://github.com/ruby/ruby/pull/19528).

In Shopify’s monolith, we can see in the following graph that using plain LEB128 meant that less than 30% of node IDs were one byte in size, but with delta zigzag encoding, over 94% became just a single byte. This reduced the average size of node IDs from 1.71 bytes for LEB128 to 1.06 bytes for delta zigzag encoding. This resulted in a decrease in the memory footprint of instruction sequences by around 0.5% in Shopify’s monolith.

![Graph of percentage of node ID sizes by encoding in the Shopify monolith](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/delta-zigzag-node-id-size.svg)\
Graph of percentage of node ID sizes by encoding in the Shopify monolith

## Call caches

Ruby uses call caches to speed up method calls by caching the class and the method entry in that class at every method call site. This means that subsequent calls of the method at the call site can avoid a method lookup if the class stored in the call cache matches the class of the receiver object, which can significantly improve performance. However, there are certain methods that we know are likely to be called only once in the lifetime of the program, such as `private`, `include`, and `attr_accessor`. Creating call caches for these methods is a waste because the call caches are created but never used (since there are no subsequent calls to these call sites).

In [PR 18632](https://github.com/ruby/ruby/pull/18632), [Luke Gruber](https://github.com/luke-gruber) removes the creation of call caches for these “cold methods”, which removes 22k call cache objects from Shopify’s monolith.

## Limit JIT call counter

Ruby has two just-in-time compilers: YJIT and ZJIT. These JIT compilers improve performance by converting the Ruby VM instructions in instruction sequences into optimized machine code. While the two JITs differ in design, they share some similarities, especially in the data they store in instruction sequences. In particular, they store a counter in the instruction sequence that increments whenever the instruction sequence is executed. The instruction sequence is not JIT compiled until after that counter reaches a threshold. We don’t want to JIT compile code that is infrequently used or used only once because JIT compiling code has performance and memory costs.

Now let’s talk about something a bit different: web servers. At Shopify, we use the [Pitchfork](https://github.com/Shopify/pitchfork) web server. Pitchfork is a forking web server, meaning that it forks child processes that process web requests. Forking web servers have many benefits, such as allowing for true concurrency, memory isolation guarantees, and resiliency against crashes. There are also many other forking web servers, such as [Unicorn](https://rubygems.org/gems/unicorn) and [Puma](https://github.com/puma/puma) (when used in cluster mode). One particular feature of a forked process to note is that it uses [copy-on-write](https://en.wikipedia.org/wiki/Copy-on-write) (CoW). CoW helps save memory by sharing untouched memory between child processes and only copying memory into the child process when it is modified. For this reason, reducing the amount of memory modified in the child process can help save memory.

We discovered that the JIT call counter would increment forever on instruction sequences that are not JIT compiled, even when the JIT has stopped compiling. In [PR 18548](https://github.com/ruby/ruby/pull/18548), the JIT call counter stops incrementing when either the instruction sequence is JIT compiled or the JIT compiler stops compiling.

In Shopify’s monolith, only around 4% of instruction sequences are JIT compiled, and 96% are not. Previously, this meant that 96% of instruction sequences could not take advantage of CoW, so their memory was copied into child processes. Since instruction sequences are the single highest memory utilization data type in Shopify’s monolith, this change helps save hundreds of megabytes of memory per worker.

## Conclusion

This post introduced a few of the most interesting memory improvements in Ruby 4.1, but there are many more improvements that weren’t discussed here. Altogether, these make Ruby 4.1 the most memory efficient version of Ruby. Hope you enjoy Ruby 4.1, and happy holidays!

---
title: Multiple Return Values, Without Boxing
link: https://jnkr.tech/blog/unboxed-multiple-returns
source: lobste-rs
published: 2026-12-13T13:51:44Z
updated: 2026-12-13T13:51:44Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- jnkr.tech by josephjnk
labels:
- javascript
- performance
summary: Comments
content: extracted
html: 2026-12-13-multiple-return-values-without-boxing.html
---

### An unusual performance optimization

13 Dec 2026

It is sometimes necessary to return multiple values from a function. Some languages do not support this directly and require that developers “box” the multiple values by wrapping them in a single heap-allocated data structure. This post shows an alternative which avoids boxing under specific circumstances without needing first-class language support. While highly situational, it can result in nontrivial performance optimizations where it applies. This post uses TypeScript but I believe the technique will be applicable across multiple languages.

### Motivation

Let’s dig into an example of an interface which traditionally requires boxing. Consider an “unfold” function, which enables a functional approach to generating collections. This function is the conceptual opposite of `reduce`: whereas `reduce` will iteratively consume an array using a function which combines values with an accumulator, `unfold` will iteratively produce an array using a function which pulls values out of a seed. The function passed to `reduce` takes two values (the current item and the last accumulator), while the function passed to `unfold` returns two values (the current item and the next seed.)

Here’s an implementation for `unfold`:

```typescript
type UnfoldResult<Seed, Result> = {
    seed: Seed;
    result: Result;
}

function unfold<Seed, Result>(
    seed: Seed,
    fn: (seed: Seed) => UnfoldResult<Seed, Result> | undefined,
): Array<Result> {
    let results: Array<Result> = [];
    let currentSeed = seed;
    let isDone = false;

    while (!isDone) {
        const stepResult = fn(currentSeed);
        if (stepResult) {
            // When we have a value, we update our state
            results.push(stepResult.result);
            currentSeed = stepResult.seed;
        } else {
            // When we have no value, we terminate
            isDone = true;
        }
    }

    return results;
}
```

Here’s an example of its usage. We can generate the even numbers 2 through 10 by specifying a starting value, immutable “update” behavior, and a termination condition:

```typescript
const twoThroughTen = unfold(1, (seed) => seed < 6 ? {
    seed: seed + 1,
    result: seed * 2
} : undefined);

// result is [2, 4, 6, 8, 10]
```

We can see here that, at every step of `unfold`, we create an object inside of `unfold`’s argument, just to deliver two values that are immediately pulled back out inside of `unfold`. These objects are immediately discarded and must be collected by the garbage collector. As we’ll see in the benchmarks below, this garbage collection has a negative performance impact when operating on large arrays.

The function that we pass to `unfold` needs to do two things: produce a new seed, and produce a result entry. There is no way around communicating these two separate values to `unfold` at each step. This shows the situation in which our technique will be applicable:

1. We pass a function argument to a higher-order function.
2. The function we provide will be invoked repeatedly.
3. The behavior of the higher-order function depends on the return value of the function it accepts.
4. The implementation of the higher-order function uses mutable state.

### The technique

`unfold`’s behavior depends on local mutable state. We update that state based on the return value of the passed function. What if we cut out the middleman, and allowed the function being passed to update `unfold`’s state directly?

Doing this using some sort of global state stored outside of `unfold` would be both easy and terrible. We need to provide a reference to the **local** variables. We can do so by moving our mutation logic into functions which reference the local variables using closure scope, and then providing these mutation functions to `unfold`’s argument:

```typescript
function unfoldUnboxed<Seed, Result>(
    seed: Seed,
    // The generic argument T will be discussed later
    fn: <T>(
        seed: Seed,
        step: (seed: Seed, result: Result) => T,
        end: () => T,
    ) => T,
): Array<Result> {
    let results: Array<Result> = [];
    let currentSeed = seed;
    let isDone = false;

    function step(seed: Seed, result: Result) {
        // Exactly the same as before.
        // When we have a value, we update our state
        results.push(result);
        currentSeed = seed;
    }

    function end() {
        // Exactly the same as before.
        // When we have no value, we terminate
        isDone = true;
    }

    // We don't update our own state inside this loop;
    // we let `fn` do it for us.
    while (!isDone) {
        fn(currentSeed, step, end);
    }

    return results;
}
```

Here’s an example of its use, again computing the even numbers 2 through 10:

```typescript
const twoThroughTenAgain = unfoldUnboxed<number, number>(1, 
    (seed, step, end) => seed < 6 ? step(seed + 1, seed * 2) : end());

// result is [2, 4, 6, 8, 10]
```

Note that the function accepted by `unfoldUnboxed` is now a higher-order function, which accepts two functions as arguments. This is a transformation into [continuation-passing style](https://jnkr.tech/blog/cps-in-ts). Rather than returning a value directly, a cps-transformed function passes its result to its provided function and returns that function’s result. This wins us two things[^1]:

- We move from returning a value, which we can only do with a single value, to invoking a function, which we can do with multiple values.
- We can reuse the data structure used for transmitting data between the two communicating functions. Previously this data structure was an object; now it is two functions.

Now we can see why it’s important to this technique that the function in question be invoked multiple times. We haven’t done away with boxing entirely, because we now have functions wrapping `unfoldUnboxed`’s local state. However, because these functions can be reused, we’re no longer boxing on every function invocation. We pay a constant cost for a linear speedup.[^2]

Note the type parameter `T` on the signature of `fn` inside the signature of `unfoldUnboxed`. This is essential to the safety of this interface. Consider what would happen if we allowed `fn` to return another value, like `undefined`:

```typescript
type BadFn<Seed, Result> =
    (
        seed: Seed,
        step: (seed: Seed, result: Result) => undefined,
        end: () => undefined,
    ) => undefined;
```

In this case the argument we passed to `unfoldUnboxed` could forget to call either of its continuations, leading to invalid behavior. We can force it to call a continuation by making it return a value which can only be obtained by invoking a continuation. A generic type `T` is perfect for this, because any (well-behaved) implementation of this function will not be able to know what `T` is, meaning that the type system will not allow users to “fake” any return value. In our implementation of `unfoldUnsafe` the actual `step` and `end` functions being passed do indeed return `undefined` but the type system hides this behind an abstraction barrier.

The safety is not perfect here. Nothing prevents a caller from invoking `step` multiple times, for example. A language with proper linear types may be able to solve this by ensuring that `T` must be “disposed of”, and ensuring that the only allowed way to dispose of it is to return it. (If you find a way to do this in your language of choice, please [let me know!](https://jnkr.tech/contact)).

It’s worth mentioning that this use of generics is not possible in every language. Let’s look at the signature of `unfoldUnboxed` again:

```typescript
type UnfoldUnboxedSignature<Seed, Result> = (
    seed: Seed,
    fn: <T>(
        seed: Seed,
        step: (seed: Seed, result: Result) => T,
        end: () => T,
    ) => T,
) => Result;
```

Note that the type parameter `T` is introduced on the right-hand side of the equals sign. The ability to do so is called “higher-rank polymorphism”, and it is relatively uncommon amongst mainstream languages. This further limits the applicability of the technique shown here.

### Benchmarks

So we’ve reduced boxing, but can this actually save runtime? A quick test says yes. For these tests I’m generating ranges of numbers, counting up or down from some starting point, by some step count, until an ending point is reached. First I generated a thousand values which specify the start and end points:

```typescript
type Data = {
    start: number;
    stop: number;
    step: number;
};

function randomBigNat(): number {
    return Math.floor(Math.random() * 100_000) + 1;
}

function randomSmallNat(): number {
    return Math.floor(Math.random() * 100) + 1;
}

function randomBoolean(): boolean {
    return Math.random() < 0.5;
}

function randomData(): Data {
    let result;

    if (randomBoolean()) {
        result = {
            start: -randomBigNat(),
            stop: randomBigNat(),
            step: randomSmallNat(),
        };
    } else {
        result = {
            start: randomBigNat(),
            stop: -randomBigNat(),
            step: -randomSmallNat(),
        };
    }

    const steps = (result.stop - result.start) / result.step;

    if (steps > 10_000) return randomData();

    return result;
}

export function generateData(): Array<Data> {
    let results: Array<Data> = [];

    for (let i = 0; i < 1000; i++) {
        results.push(randomData());
    }

    return results;
}
```

Here’s some summary stats on the data that was produced, done by checking how many steps each piece of data will cause the functions to execute:

```plaintext
Summary stats on step counts
----------------------------
Mean:    2428.8026429893903
Median:  1761.2608695652175
Minimum: 27.87142857142857
Maximum: 9719.29411764706

Step counts, bucketed by size:
0-1001:    191
1001-2002: 386
2002-3003: 166
3003-4004: 86
4004-5005: 60
5005-6006: 36
6006-7007: 31
7007-8008: 16
8008-9009: 15
9009-10010: 13
```

We can see that there is a decent range of input sizes.

Next I defined the functions which consume this data:

```typescript
function runBoxed(): Array<number> {
    let result = new Array(data.length);

    for (let i = 0; i < data.length; i++) {
        const input = data[i]!;

        result[i] = unfoldBoxed(input.start, (seed) =>
            seed < input.stop
                ? {
                      seed: seed + input.step,
                      result: seed,
                  }
                : undefined,
        );
    }

    return result;
}

function runUnboxed(): Array<number> {
    let result = new Array(data.length);

    for (let i = 0; i < data.length; i++) {
        const input = data[i]!;
        result[i] = unfoldUnboxed<number, number>(
            input.start,
            (seed, step, end) =>
                seed < input.stop ? step(seed + input.step, seed) : end(),
        );
    }

    return result;
}
```

And finally, I recorded how long it took to run each of these functions ten times. Here’s the stats for thirty runs. Times are measured in milliseconds:

```plaintext
Boxed results:
----------------------
minimum:         136.7
maximum:         168.5
mean:            147.9
median:          144.8
std. deviation:  7.58

Unboxed results:
----------------------
minimum:         101.3
maximum:         117.9
mean:            111.4
median:          111.5
std. deviation:  3.89

Boxed is 1.29x slower than unboxed
```

Not a bad speedup! Nothing earth shattering, but definitely nontrivial. It’s worth noting that the unboxed runtime was not only faster, but also more predictable. I assume this was due to the complexity of the garbage collector not needing to come into play while the unboxed implementation was running.

Benchmarks were run on Node.js version 26.15.0. The full benchmark code may be viewed [here](https://github.com/josephjunker/examples/tree/master/multiple-returns/benchmarks/run-benchmarks.mts).

### Discussion

Any conversation about synchronous runtime performance in JavaScript needs to come with the asterisk that JavaScript is not a great language to do CPU-bound work in. That said, sometimes we have to use languages outside of their optimal use-case, and it never hurts to have extra techniques to help us when we do so. I have not benchmarked this technique in other languages but I suspect that JavaScript is not the only language in which this could cause a speedup. Again, if you run similar benchmarks in your language of choice please [tell me about it](https://jnkr.tech/contact).

This is not the only way to avoid boxing. A previous version of this post claimed that “most” mainstream languages require boxing for multiple return values, but many of them now support the return of stack-allocated tuples and structs. Packing multiple values into a stack-allocated data structure avoids the heap, which means avoiding the overhead of allocations and garbage collection. Thank you to the commenters who pointed out this inaccuracy.

More than anything I find it really cool that continuation-passing style can be used for performance optimizations like this. CPS comes from deep within the functional programming world and I love seeing cases where functional programming techniques can be used to improve runtime performance. I also like that this shows an argument for higher-rank types beyond their standard application for [Church encodings](https://jnkr.tech/blog/church-encodings-of-simple-adts). I believe that higher-rank polymorphism is an underappreciated language feature so I’m happy that I was able to find a new (to me) way to apply it.

This technique came to me while on a walk recently and I haven’t seen anything similar written down anywhere. Very little is new under the sun, though, and I expect that I am not the first person to come up with this. If anyone knows of other resources or writing about this or similar techniques I would really appreciate being provided with references.

* * *

*Thank you to [PolyWolf](https://wolfgirl.dev/) for providing feedback on an earlier draft of this post.*

*All code samples in this post are released into the public domain under a Creative Commons 0 license. Code samples and full license text may be found [here](https://github.com/josephjunker/examples/tree/master/multiple-returns).*

[^1]: There is a third benefit here, in this specific case. We’ve removed duplication between the conditional logic inside `unfold` and inside the argument to `unfold`. There is no `if` statement inside of `unfoldUnboxed`, because its behavior is already driven by the decision made inside its argument.

[^2]: The constant number of functions which we must create will most easily correspond to the number of alternatives in the boxing type that’s being replaced. `UnfoldResult` can be either an object with two fields, or `undefined` (which can be thought of as an object with zero fields). The result of our CPS transformation is a function with two arguments and a function with zero arguments. The implication should be clear to anyone who is familiar with [Scott encodings](https://jnkr.tech/blog/church-scott-encodings-of-adts): we can apply this optimization to functions which returns more complex algebraic data types by providing continuations which are equivalent to those data types’ Scott encodings.

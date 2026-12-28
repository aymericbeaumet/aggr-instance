---
title: Everything I know about arithmetic tensor geometry
link: http://blog.sigfpe.com/2026/12/everything-i-know-about-arithmetic.html
source: hnrss-org
published: 2026-12-25T02:05:02Z
updated: 2026-12-25T02:05:02Z
first_seen: 2026-12-28T01:35:11.985641852Z
authors:
- u1hcw9nx
content: extracted
html: 2026-12-25-everything-i-know-about-arithmetic-tensor-geometry.html
remote_preview:
  url: https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEisyzF81srTyDVZfW8bTBKRwQQuCwt-UBClZQENOpJ51CGvrzGI8RrTpaTG1PkHSmK4L2QfCDkjtBZhzpM2-qaWfwNi9_kabA-Fbs5CVxbEHy4JEPLEOmdoCdlQoEMLITniK1sq/w72-h72-p-k-no-nu/hole1.png
---

Arithmetic Tensor geometry is a major part of the machinery behind recent OpenAI proofs. I know very little about the subject but I thought I’d say something about the tiny bit I do know and how it connects to one of my own projects. It seems implausible that arithmetic tensor geometry is about liveness of variables in a compiler...

[`dice-nine`](https://github.com/dpiponi/dice-nine) is my library to compute probabilities for stochastic computer programs. It has a compilation stage and liveness analysis is crucial. If you want to simulate a game there may be 10100 states achievable but you don’t want to explicitly build all of those states. `dice-nine` discards state as quickly as it can and keeps only what it needs. This is also known as “frontier dynamic programming”.

In `dice-nine` you can write

```
total = 0
for i in range(100):
  roll = d(6) + d(4) # what it looks like, rolling d6 and d4
  total += roll
```

and it can give you the probability of each outcome without running over all 24100 execution paths. It does the *equivalent* of running over all possible execution histories - the `d(n)` operation literally forks `n` threads in a virtual machine - but it merges threads that share the same value of `total` and it doesn’t keep `roll` alive at the end of each loop. So those 24100 states don’t all get materialised. (My liveness analysis was poorly implemented and the AIs can do literally 1000x better but the version online is close to my own code unmodified.) The liveness analysis means `dice-nine` should perform well even if you unroll the loop and give the variables fresh names.

```
roll0 = d(6) + d(4)
total0 = roll0
roll1 = d(6) + d(4)
total1 = total0 + roll1
...
```

`dice-nine` has fun features like assertions so you can compute conditional probabilities. So the code

```
assert(d(6) + d(6) == 7)
```

will count the ways to roll a 7 on 2d6.

Even with liveness analysis, different rearrangements of the code can perform differently. Here is an example:

```
a = d(2) - 1
b = d(2) - 1
c = d(2) - 1
assert a ^ b ^ c
```

This actually materialises eight states before the assertion prunes down half of them, and `dice-nine` will report 4 ways to get to the end.

We can do better with

```
a = d(2) - 1
b = d(2) - 1
p = a ^ b
c = d(2) - 1
assert p ^ c
```

At the `p = ...` line we create an extra bit of state but immediately forget two bits. This is functionally the same. Now we only ever peak at four states and that can be immediately reduced to two before making another random draw.

Let’s suppose that die rolls come on a fixed schedule with `a` determined at time 0, `b` at time 1 and `c` at time 2. And suppose we do other computations as fast as we can. Then using an imaginary Activity Monitor on that last execution gives a trace like this:

We briefly jump to three bits when we assign `p` but we eliminate `a` and `b` and drop back to one. We briefly jump to two bits when we assign `c` and then we free everything.

If we were paying rent for memory usage, that run would cost just over 2 bit-seconds.

Now we’ll do something that’s a bit unmotivated but not too weird. We’ll allocate the assignment of `a`, `b` and `c` to points in the plane, for example the points on an equilateral triangle. We’ll decide the schedule for rolling the dice by sweeping a line at speed 1 across the plane. When the plane meets one of `a`, `b` or `c` we’ll do the rolls then. We may have to execute our code in a different order depending on the line we pick. Like:

```
a = d(2) - 1
c = d(2) - 1
p = a ^ c
b = d(2) - 1
assert p ^ b
```

Let me pick one line at random and sweep. Our memory trace might look like this, assuming now that our computations between rolls are very fast:

I’ve picked a very simple code example here where even though the assignments may change order, we only ever use one bit except for infinitesimal moments. More complex problems with different rolls will have traces that do more up and down and will vary as we change the sweep.

What’s the average over all random sweeps we could pick? We can use Monte Carlo to estimate:

```
import numpy as np
import math

p = np.array([
    (0, 0),
    (1, 0),
    (1 / 2, math.sqrt(3)/2)
])

num_trials = 100000
differences = []

for _ in range(num_trials):
    theta = np.random.uniform(0, 2 * np.pi)
    n = np.array([np.cos(theta), np.sin(theta)])

    t = n @ p.T

    diff = np.max(t) - np.min(t) # extent of computation
    differences.append(diff)

print(np.mean(differences))
```

We get around `0.9549`. What is that? Well, for any convex body the average length when projected down to one dimension is perimeter / pi. Our example perimeter is 3. (This holds for a circle too - remember Buffon’s needle!) So it’s 3 / pi.

As we sweep our line through our configuration, there is state held in memory that we need to keep alive. The line divides future and past and our memory pressure comes from what information we need to convey over the cut. The rent we pay for memory is the total area under our Activity Monitor curve.

Now have a peek at [Arithmetic Tensor Geometry](https://raw.githubusercontent.com/openai/math/d8a83e95f2784780115951f4e26343f0de305676/preprints/Arithmetic-tensor-geometry-December-11-2026/paper.pdf), page 92, Theorem A.1. “The rank in the integrand is the size of the state space at the cut.” This is it! Their formula computes the expected rent we pay!

You see `dice-nine` is actually a tensor network evaluator and at least part of Arithmetic Tensor Geometry is about how much state you need to carry to evaluate a tensor network. That theorem I mentioned is about a specific situation involving Abelian codes (which is what we have here) but this idea of pricing rents when evaluating tensor networks plays a key role in the subject even in the more general case. See “Integrating the cut bounds” on page 7 where it talks about the semi-perimeter. I’m yet to learn why this is a quantity worth studying but it’s suddenly a lot easier now I can relate it to something I’ve thought about. We can sort of motivate it by thinking not about time but the length of wires connecting die rolls.

I like to be able to get to the point where I can fool myself into thinking I could have invented something. I was thinking about how `dice-nine` merges states and as a consequence must create entropy (in the sense of Landauer). I wondered if this led to some kind of invariant I could attach to a `dice-nine` program. I asked GPT Astra and the truth came tumbling out... Fundamentally I was asking about the wrong entropy - it's the entropy you keep that matters in ATG.

But why *arithmetic*? `dice-nine` is actually smarter than I said. It was designed from day one to keep independent die rolls apart so it may use less memory than in my plots. And combinatorics requires big numbers, but arbitrary precision integers can be slow. So it works modulo `p` for various primes and uses the Chinese remainder theorem at the end to extract the large numbers. And here’s the other interesting coincidence: when you work modulo `p` you will sometimes find that combinations that would ordinarily not be considered independent become independent because their correlations are zero modulo `p`. And now I’ve exhausted everything I know about the subject. As far as I know the key interest value to number theorists comes from the fact that modulo `p` there are ways to find low rank factorizations of the kinds of expressions `dice-nine` computes.

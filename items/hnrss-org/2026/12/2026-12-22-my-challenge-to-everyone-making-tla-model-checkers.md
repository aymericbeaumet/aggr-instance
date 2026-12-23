---
title: My challenge to everyone making TLA+ model checkers
link: https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers/
source: hnrss-org
published: 2026-12-22T20:30:35Z
updated: 2026-12-22T20:30:35Z
first_seen: 2026-12-23T03:35:14.770578276Z
authors:
- angry_octet
content: extracted
html: 2026-12-22-my-challenge-to-everyone-making-tla-model-checkers.html
remote_preview:
  url: https://image-generator.buttondown.email/api/emphasize-subject?subject=My%20challenge%20to%20everyone%20making%20TLA%2B%20model%20checkers&author=Computer%20Things&date=2026-12-22&img=
---

> *Sir, another vibe-coded TLA+ model checker has appeared* —[Andrew Helwer](https://ahelwer.ca/), every three days now

At the beginning of 2026, there were two TLA+ model checkers: TLC (the official one bundled with the tools) and Apalache.

As of one week before the end of 2026, [there are 22 TLA+ model checkers](https://gist.github.com/hwayne/5a5112d244b9912b98ba3e17347be9de).

Many of them are claiming to check specs 100x faster than TLC, with [one claiming 4,500x](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/).[^1] I'm not surprised by these numbers. TLC is a Java program from 1997, and while an enormous amount of work has been put into optimizing it, agents are *very* good at hill-climbing on performance.

Hill-climbing is only possible if you know the new checker is *correct*. To vet correctness, the agents are [differential testing](https://en.wikipedia.org/wiki/Differential_testing) their results against TLC on the same spec. And this makes all of the new checkers less interesting to me, because they can only do what TLC does *faster*.[^2] They can't handle TLA+ features that *can't* be checked by TLC, which is a lot more than you'd think!

If you're writing a new TLA+ model checker, my challenge to you is to expand the frontier of what we can check and try implementing one of these unsupported features below.

### `\EE`

This is the feature I'm most interested in, and possibly the hardest.

[Refinement](https://www.hillelwayne.com/post/refinement/) is proving that every trace of one specification is also a valid trace of another specification. Here's how you write it in TLA+:

```
VARIABLES xhist, bar

\* ...

Abstract == INSTANCE Abstract 
            WITH   x <- Last(xhist), 
                 foo <- bar

THEOREM Spec => Abstract!Spec
```

This says that if you take `Last(xhist)` and `bar` from the current spec and use those to replace `x` and `foo` in the abstract spec, then every trace of the current spec is a trace of the abstract spec. Notice this requires you to fully express the **refinement mapping** between the two specifications. With `\EE`, we could instead write this:

```
Abstract(foo) == INSTANCE Abstract 
                 WITH x <- Last(xhist)

THEOREM Spec => \EE foo : Abstract(foo)!Spec
```

This says that you can find some sequence of values for `foo` such that the implementation refines the abstraction. In other words, the implementation refines the abstraction *if we ignore `foo`*.[^3] This opens up a lot of really cool use cases! We could refine only part of a larger system, to have an abstract "interaction spec" and several detailed "component" specs. It lets us add verification machinery, like auxiliary variables and monitors, to abstract specs without needing to reimplement them in the refinements. It lets us model and work with encapsulation and private variables.

I assume it must be a computational nightmare to check, which is why TLC doesn't have it, but if you're advertising 100x speedups then you can afford a 50x slowdown on one really cool feature.

### `-+->`

`F -+-> G` says that G is true at least one state longer than F is true. It's a pretty obscure operator and doesn't show up much outside of Lamport's book [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html). Lamport notes that it would be useful for expressing open temporal specifications and differentiating [machines from environments](https://www.hillelwayne.com/post/world-vs-machine/).

If you try to support this, keep in mind that:

1. `-+->` is defined between *temporal formulas*, so `F -+-> []<>G` is valid too.
2. It doesn't "reactivate" if F toggles between false and true, which is why it can't be replaced with `[][F => G']_v`.

### Reals and Real Time

[Real numbers](https://github.com/tlaplus/tlaplus/blob/master/tlatools/org.lamport.tlatools/src/tla2sany/StandardModules/Reals.tla) are part of TLA+'s semantics, and `1.2 / 3.5` will pass the syntax checker, but TLC can't work with it. This is kind of a problem for automatically translating code to TLA+, since the only numbers you can use are integers.All sorts of great stuff like that.

Even if you do support reals, you're going to have a problem with people who want *floating points*, and then you have to go through the headache of reimplementing IEEE 754 in TLA+. This, at least, can be done at the library level.

TLA+ also has a [real-time module](https://github.com/tlaplus/tlaplus/blob/master/tlatools/org.lamport.tlatools/src/tla2sany/StandardModules/RealTime.tla) in the standard modules that lets you express constraints like X should happen within five seconds of Y. This would open up better real-time properties and bounded liveness.

Expect both real numbers and real-time specs to explode your state space.

### Expanded range of "normal equations"

There are some forms of equations that are similar to ones that TLC can check, but that TLC can't check.

For example, `[]<><<A>>_v` is the property "every trace will have an infinite number of A actions that change the value of v". TLC can handle that just fine! It *can't* handle `<><<A>>_v`, the property "every trace has *at least one* A action that changes v". There's no reason, aside from developer opportunity cost, that it couldn't be checked!

Another example:

```
Fine == [][counter' >= counter]_vars
Nope == OnlyIncConf => [][counter' >= counter]_vars
```

`Fine` says that `counter` can only increase, not decrease. `Nope` says that, *if `OnlyIncConf` is true in the initial state*, `counter` can only increase. TLC can check `Fine` but not `Nope`.

Some actions are also inexpressible:

```
Fine ==
    /\ x' = x + 1
    /\ x' > x

Nope ==
    /\ x' > x
    /\ x' = x + 1
```

Despite these [having the exact same formal meaning](https://buttondown.com/hillelwayne/archive/people-get-confused-when-language-implementations), TLC will crash if it tries to explore `Nope`. This puts an unfortunate ordering on the conjuncts.

### Andrew's wishlist

Andrew does a lot of very different things with TLA+ than I tend to do, so for completeness, I asked him what he'd like to see in one of the new checkers, and here are the three things he came up with:

1. Checking the equation `ENABLED Next^+ /\ P`, which would enable checking [reachability properties](https://ahelwer.ca/post/2026-09-26-reachability/). Here `Next^+` is recursively defined as `Next \/ Next \cdot Next^+`. So I guess you'd also have to support action composition and recursive actions.
2. Linting that a fairness formula is machine-closed.
3. [Monotonic data types](https://github.com/tlaplus/tlaplus/issues/854). This would be an extension of the model checker as opposed to something already in TLA+.

While we're adding in model checker extensions, I might as well throw in "liveness checking on symmetry sets" and [ordinal symmetry](https://fizzbee.io/reference/language/symmetry-reduction/#symmetry-module-api-advanced).

### Features I don't expect anybody to ever successfully implement

Unbounded `CHOOSE` and quantifying over infinite sets. These are technically part of the TLA+ specification, but... they're infinite.

* * *

I don't think any of these are impossible, and most are quite doable, but I expect they will probably be harder challenges for people making new model checkers. That's because you can't just use "matches TLC" as your correctness criteria.

Also, there's not a lot of incentive to implement these features because no existing specs use them and people (except me) aren't going to change their model checker just to get `-+->`.

## Bonus: why even bother with model checking?

I've heard a few people tell me model checking is a dead end because the future is all full proofs, baybee! You don't need to grind state spaces when your agent can churn out 5000 lines of TLAPS!

We did [some experiments at Antithesis](https://antithesis.com/blog/2026/verifying-formal-models/) and were able to prove a Raft model with $1200 in API tokens and several hours wall time. The model had 1.6 million states. If we could model-check that in a tenth of a second then we could do 500 rounds of "check-debug-fix" at the cost of delaying our formal proof by *one minute*. You can only prove correct things that *are* correct, so it's a good idea to check that the spec isn't horribly broken before starting.

[^1]: That's because WarpSpec is, impressively enough, GPU-based. That said, most of the models these checkers benchmark on are a lot simpler than the gnarly ones I've been contracted to work on, and the complexity of the spec plays a huge role in how fast model checking runs. So I don't know if these benchmarks will hold up on "hard" specs.

[^2]: But still a little interesting. Faster model checking reduces the need for the difficult skill of optimizing model runtimes. If we don't need to optimize our specs, we can model things more faithfully. And fast model checking means we can integrate checking into tighter feedback loops, which is a transformative change.

[^3]: More precisely, that we can find a value of `foo` for each step of the abstract spec such that the trace of that abstract spec is equivalent to a trace of the implemented spec (modulo stuttering).

---
title: Memory safe C and C++, checked at compile time
link: https://safe-c-project.github.io/
source: hnrss-org
published: 2026-12-13T05:21:47Z
updated: 2026-12-13T05:21:47Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- rurban
content: extracted
html: 2026-12-13-memory-safe-c-and-c-checked-at-compile-time.html
remote_preview:
  url: https://safe-c-project.github.io/docs/assets/logo-c.svg
  alt: Safe C
---

> “Within C++, there is a much smaller and cleaner language struggling to get out.”

Bjarne Stroustrup, The Design and Evolution of C++

Safe C++ is our take on that smaller language, the part of C++ a compiler can check.

Keep your language.\
Lose the memory bugs.
---

Safe C and Safe C++ accept a subset of ISO C and C++ that can be checked. The footguns are gone: raw `new` and `delete`, pointer math, unchecked casts, references that outlive what they point to. The best practices you'd normally push in code review (RAII, `std::span` over a pointer and a length, no use after move) are enforced by the compiler. Anything it can't prove safe is an error, and each error comes with a suggested fix.

### Adopt it with no risk

Run it as a static check in CI. Your build and your compiler stay the same, and nothing it finds can break them. You get a list of errors to work through at your own pace.

[Install](https://safe-c-project.github.io/docs/install/)

### A subset, not a new language

Most fixes are small rewrites into plain ISO C++: an index instead of a reference, a `std::span` instead of a pointer and a length.

```
- int sum(const int *a, int n)
+ int sum(std::span<const int> a)
```

[See the rules](https://safe-c-project.github.io/docs/safe-cxx-rules/)

### Errors with a fix

Every error points to the safe alternative, so a person or a coding agent can fix it in one step.

```
error: indexing a C array or raw pointer is not
allowed in Safe C++; use std::array, std::vector
or std::span, whose operator[] is checked
```

[Adopting Safe C++](https://safe-c-project.github.io/docs/adoption-cxx/)

### Proved, then attacked

The rules are proved in Lean, then attacked with fuzzing, NIST's Juliet suite and real CVEs.

**21/21** real CVEs blocked

**8,330** NIST Juliet cases, none missed

**46/46** rules proved in Lean

**23** libraries ported

[See the evidence](https://safe-c-project.github.io/docs/evidence/)

### One file at a time

Checked and unchecked files link together. Code that can't be checked yet goes in `__unsafe`.

```
__unsafe {
  // legacy code, still yours to review
}
```

[Adopting](https://safe-c-project.github.io/docs/adopting/)

### Costs what Rust costs

Lifetimes, moves and threads are checked at compile time. At run time there are only the bounds checks the compiler can't prove away, and traps for a few kinds of undefined behavior.

[Performance](https://safe-c-project.github.io/docs/performance/)

### C too

`safecc` checks C with ownership annotations like `_Owned` and `__counted_by`. They are macros, so the file still builds with any C compiler.

```
char *_Owned buf = malloc(n);
```

[Adopting Safe C](https://safe-c-project.github.io/docs/adoption/)

## From early users

"safecc uncovered 3 bugs after few hours annotating my code."

"I think this is very very promising and I found some problems in our code!"

"Super cool"

## Try it on your code

Install it and run `safec++ -fsyntax-only` next to your build. Nothing in your build changes.

## What's next

[**How it works** The borrow checker, lifetimes, bounds and the rules behind them.](https://safe-c-project.github.io/docs/how-it-works/) [**Adopting Safe C**++Move a C++ codebase over one file at a time.](https://safe-c-project.github.io/docs/adoption-cxx/) [**Adopting Safe C** Annotations and the order to add them in a C codebase.](https://safe-c-project.github.io/docs/adoption/) [**Compared to other approaches** Rust, Fil-C, Circle, profiles and more.](https://safe-c-project.github.io/docs/comparison/) [**Evidence** Real CVEs blocked, NIST Juliet, Lean proofs, ported libraries.](https://safe-c-project.github.io/docs/evidence/) [**FAQ** Annotations, aliasing, performance, and how it compares to Carbon.](https://safe-c-project.github.io/docs/faq/)

---
title: Who compiled the compiler? Verifying the OCaml bootstrap
link: https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/
source: lobste-rs
published: 2026-12-08T20:27:03Z
updated: 2026-12-08T20:27:03Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- lexifi.com via tjammer
labels:
- ml
- plt
summary: Comments
content: extracted
html: 2026-12-08-who-compiled-the-compiler-verifying-the-ocaml-bootstrap.html
remote_preview:
  url: https://www.lexifi.com/img/lexifi-logo-white.png
  alt: LexiFi
---

The OCaml compiler is written in OCaml. To build it, you need an OCaml compiler, which presents a chicken-and-egg problem. To sidestep this difficulty, the repository contains a binary version of the OCaml compiler, `boot/ocamlc`, the “bootstrap compiler”. This binary compiler is used to build the current compiler from its source code. The bootstrap compiler typically lags behind the current compiler. The only requirement is that it should understand the subset of the language used by the current compiler source code. It does not need to understand the full language accepted by the current compiler.

Once in a while, the bootstrap compiler is replaced by the current compiler. In this way, each OCaml compiler in use today descends from a long chain of binaries that goes back decades. For OCaml, this process started more than 30 years ago, on [May 4, 1995](https://github.com/ocaml/ocaml/commit/61bd8ace6bdb2652f4d51d64e3239a7105f56c26).

This is an elegant solution that allows writing a compiler in the same language that it accepts, and is used for many well-known languages: Go, Haskell, Java, Pascal, Rust, C, Scheme, Scala, etc. We say that these languages are *bootstrapped*.

There is only one hitch in the story: this approach requires storing and preserving a binary artifact in addition to the source code in order to build the current compiler. And the binary artifact by its very nature is an opaque object that cannot be readily inspected. As we will see in the next section, this means that all bootstrapped languages are potentially vulnerable to a certain type of attack.

In the rest of this note, we will recall how this vulnerability happens, and what countermeasures are available to guard against it. After that, we will explain how we implemented these countermeasures in the context of the OCaml compiler, increasing confidence in the safety of its bootstrap process. The result is a continuous check of the bootstrap compilers of the development and release branches since 5.1, with its results published at:

[https://lexifi.github.io/ocaml-bootstrap-check/](https://lexifi.github.io/ocaml-bootstrap-check/)

## The Trusting Trust attack and diverse double-compiling

In his 1984 Turing Award lecture, [*Reflections on Trusting Trust*](https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf), Ken Thompson described a compiler binary that inserts a backdoor into the programs it compiles. It also inserts the same backdoor-inserting trick into any compiler it compiles, even though the source code itself is unmodified. Since the source code remains unmodified, reading it reveals nothing, but using the compromised binary to rebuild the compiler from that same untampered source code carries the attack on to the next compiler version.

To be clear, the question here is whether the compiler binary corresponds to the source code or not: if it corresponds to the source code, then any backdoor can be spotted (in principle) by reading the code. But if it does not, then there is no way to spot the hack as inspecting the compiler binary directly is not feasible in practice.

In 2005, David A. Wheeler [proposed](https://dwheeler.com/trusting-trust/) a countermeasure to the Trusting Trust attack, called *diverse double-compiling*. The basic idea is that if you have source code $S$ and a binary compiler $B$ and you want to prove that $B$ corresponds to $S$, then it is enough to write another compiler for the language in which $S$ is written, say $C$, that does not use $B$, and:

1. compile $S$ with $C$, producing a compiler $B'$, and then
2. compile $S$ again, this time with $B'$, producing $B''$.

If $B''$ is bit-for-bit identical to $B$ then you can be reasonably sure that $B$ has not been tampered with. Note that typically $B'$ will not coincide with $B$, as they have been produced by different compilers. However, $B''$ and $B$ are produced by compilers built from the *same* source $S$, so if $B$ is faithful to $S$ they can be expected to coincide exactly.

These two steps give the methodology its “double-compiling” moniker.

## Double-compiling the OCaml bootstrap

As we have explained, in order to implement the diverse double-compiling countermeasure for OCaml, we need to have an *independent* compiler for OCaml, the language in which the compiler is written.

However, writing a compiler for OCaml from scratch is a non-trivial endeavour, so here we use a slightly different approach that allows us to reach the same conclusion, and to reuse the actual source code of the compiler, reducing the amount of work considerably.

The idea is to write a *source-level interpreter* for OCaml, call it $T$. The role of the independent compiler $C$ will be played by the interpreter $T$ running the source code $S$. The source code $S$ interpreted by $T$ will then be used to compile the same $S$ (following the list of files in OCaml’s own `Makefile`) to a $B'$, as in the general approach. The compiler $B'$ will then be fed back, *in lieu of the bootstrap compiler*, into the usual build process in a fresh copy of the tree to produce $B''$, which will be compared with the committed binary blobs.

We call the two compilations *stage 1* ($T$ running $S$ compiling $S$ to $B'$) and *stage 2* ($B'$ compiling $S$ to $B''$). Owing to a number of shortcuts and simplifications in the implementation of the interpreter, the stage 1 compiler behaves quite differently from $B$ (see [below](https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/#how-the-stage-1-compiler-differs-from-upstream)), and so $B'$ is very much *not* identical to $B$. This does not pose problems for diverse double-compiling, which only compares $B''$, the result of stage 2, with $B$.

One extra difficulty is presented by the OCaml *lexer*. Indeed, the lexer (contained in the file `parsing/lexer.mll`) needs the `ocamllex` tool to be translated into OCaml code. This tool is written in OCaml and so it can also be executed by our interpreter. However, the lexer of the lexer (`lex/lexer.mll`) is written in `ocamllex` syntax, which presents a (smaller) chicken-and-egg issue. To work around this difficulty, we implemented a [hand-written](https://github.com/LexiFi/ocaml-bootstrap-check/blob/master/bootstrap/ocamllex/lexer.ml) lexer to replace the output of `ocamllex` on `lex/lexer.mll`. It is this hand-written lexer that is executed by our interpreter in stage 1, breaking the cycle.

The “trusted base” of this approach (i.e., the perimeter of components that one must trust to be untampered to deduce the same for the OCaml bootstrap) is then:

- the Rust compiler, which builds the interpreter;
- the C compiler, which builds `ocamlrun` for stage 2;
- the Menhir-generated parser, which is committed and not regenerated;
- to a lesser extent, the C library (used to format and parse floats, etc.), Python (which drives the build), and the operating system and machine running the check.

## Design choices

In this section we list some of the salient design decisions that we made in our implementation.

- **No type checker.** The compiler’s sources have already been type-checked upstream, and OCaml’s semantics are, for the most part, independent of types, so we can obviate the need for a type checker in the interpreter. This allows a big simplification in the interpreter codebase. Usually, type information is necessary to compile OCaml, owing to type-directed disambiguation of constructors and record labels. We sidestep this difficulty by representing these by name (see below).
- **Own runtime primitives.** While the interpreter is able to reuse the source code of the standard library, it needs to reimplement the runtime primitives, as it cannot reuse those of the OCaml runtime, which are written in C. The `js_of_ocaml` compiler, which reimplements them in JavaScript, showed that this is not too hard to do while preserving semantics. Only the primitives actually used by the bytecode compiler need to be reimplemented: a bit more than a third of all primitives.
- **OCaml’s memory layout.** Values have the same layout as in OCaml: tagged integers, and blocks with a header (size and tag) followed by fields, with strings and floats represented as usual. This lets runtime primitives follow their C originals closely, and the standard library run unchanged, including `Marshal`, polymorphic comparison and hashing. The one exception is the layout of constructors and records, described below.
- **No garbage collector.** Each compilation is a short-lived process, and nothing is ever freed. Compiling the most demanding file takes between 3 and 4.3 GiB, depending on the version of OCaml (see table below).
- **Simple pretreatment.** For efficiency, a simple form of pretreatment of the AST is performed to resolve local variables and do some other simple static optimization of information known at compile time. Flat closures are used, as in OCaml.
- **Labels at run time.** Without types, labelled and optional arguments are matched with the parameters of the closure being applied when the call happens.
- **Constructors and records by name.** The interpreter does not use OCaml’s runtime representation of variants and records, whose use depends on type information. This is explained in the next section.

## Constructors and records by name

OCaml lets you use a constructor or a record field that is not the one in scope, or not in scope at all, if the expected type can be deduced via type checking:

```ocaml
type t = A | B
type u = C | A
let f (x : t) = match x with A -> 0 | B -> 1   (* t's A, not u's *)
```

With OCaml’s representation, `t`’s `A` is the integer 0 but `u`’s `A` is the integer 1, so an interpreter that took the `A` in scope, `u`’s, would silently take the wrong branch: it needs to know which type each constructor belongs to. The compiler sources rely on this so-called “type-directed disambiguation” heavily (about 1,500 uses in OCaml 5.5: some 870 constructors and 620 record labels).

Our interpreter sidesteps the question by representing values so that the name alone is enough:

- A constructor is a block holding its name, and its argument if it has one (a tuple if it has several, a record if it has an inline record): `A` is `["A"]` and `Pair (x, y)` is `["Pair"; (x, y)]`, whatever their type. The names are interned, so that matching a constructor is a pointer comparison. The constructors of the predefined types (`false`, `true`, `()`, `[]`, `::`, `None` and `Some`) keep their usual representation, as the runtime primitives depend on it.
- Exceptions (and other extension constructors) are represented in the same way.
- Only the short name counts: `M.A` and `N.A` are the same constructor, and likewise for exceptions. This is not correct in general, but does not cause problems in the compiler (see [below](https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/#how-the-stage-1-compiler-differs-from-upstream)).
- A record is a block holding its fields, sorted by label, followed by a shared descriptor listing the labels: `{b = 1; a = "x"}` is `["x"; 1; <a, b>]`. Reading the field `a` of a record means finding `a` in its descriptor.

### Declaration-directed disambiguation?

The first versions of the interpreter used OCaml’s own value representation, so that stage 1 could produce `.cmi` and `.cmo` files identical to upstream’s, which was useful for debugging. To resolve constructors and labels without a type checker, we built a resolver that linked each use to a type declaration in scope, reasoning purely syntactically, without unification: from the number of arguments of a constructor, the other constructors of the same `match`, type annotations, the declared types of the enclosing constructor or record field, and so on. Where these heuristics did not suffice, a small file of hints (2 to 7 per version) named the type, and an oracle built on the upstream type checker’s `.cmt` files checked every choice.

That resolver implemented, in effect, a kind of *declaration-directed* disambiguation: everything it could resolve on its own used an expected type that comes from *declarations*: type definitions, `val` specifications, annotations, and declarations in the syntactic scope around the use site. Hints were needed where OCaml gets the expected type by *inference*/*unification*, for example from the body of an unannotated local function:

```ocaml
(* typing/includecore.ml *)
let mark usage cstrs =
  List.iter (fun cstr ->
    Env.mark_constructor_used usage cstr.Types.cd_uid
  ) cstrs
in
...
mark Env.Exported cstrs2
```

Module `Env` declares two types with a constructor `Exported`, `constructor_usage` and `label_usage`, with different representations. Nothing at the use site says which one is meant: the type of `usage` is only known from the body of `mark`, by inference. This was one of the two hints needed for 5.5.

Once we switched to representing constructors and record labels by name, we could get rid of this machinery. But the experiment suggests that a notion of declaration-directed disambiguation may be worth exploring in the future. It would be a bit weaker than type-directed disambiguation, but strong enough to cover nearly all of the cases found in practice. Above all, it could be *specified* independently of the type checker, giving a well-specified feature: today, which constructor or label a name refers to is defined only by the implementation of the type checker. It would also allow tools without a type checker, such as our interpreter, to implement the same semantics.

[GHC Proposal 366](https://github.com/ghc-proposals/ghc-proposals/blob/master/proposals/0366-no-ambiguous-field-access.rst) addresses a related question in the Haskell compiler.

## How the stage 1 compiler differs from upstream

Since only stage 2 must reproduce the committed binaries, the stage 1 compiler (the interpreter running the compiler’s sources) may behave differently from the upstream compiler, as long as the compiler it builds is correct. Here are some differences between the stage 1 compiler and the upstream one:

- **Representation of values.** Constructors, exceptions and records are represented by name, as described above. Programs that look at the representation of values can observe the difference: `Obj` functions, and polymorphic comparison and hashing. For example, `compare` orders the constructors of a type by name rather than by their position in its declaration, and `Hashtbl.hash` gives different values, so that hash tables whose keys contain constructors or records are iterated in a different order. This can change identifiers in the output of stage 1, without compromising its validity.
- **Constructors and exceptions identified by their short name.** Two constructors with the same short name are merged into one, whatever the module or type they come from. This is incorrect in general, but it does not cause problems in the compiler:
  - For ordinary variants, typing already guarantees that a value of type `t` is only ever matched against the constructors of `t`, so merging `t`’s `A` with `u`’s `A` cannot change which branch is taken. Only programs that inspect runtime representations (`Obj`, polymorphic comparison and hashing) could observe the difference.
  - For exceptions it does change the meaning of programs: two different exceptions with the same name are the same exception (`Typecore.Error` and `Env.Error`, for example), so a handler for one also catches the other; and an alias `exception E = F` is a distinct exception, so a handler for `F` does not catch `E`. Telling them apart would require types (is `Error x` an exception or `result`’s `Error`?). In the compiler this only matters on error paths, which a successful compilation does not take: when the interpreted compiler reports an error, the message may be wrong. This cannot make a check succeed wrongly.
- **Incompatible artifacts.** Since `Marshal` writes values in the interpreter’s representation, the `.cmi` and `.cmo` files written in stage 1 are not compatible with the upstream compiler. Stage 2 therefore starts from scratch, rebuilding even the standard library (`make coldstart`) with the compiler built by stage 1. The bytecode executables built by stage 1 are ordinary bytecode executables, run by the ordinary `ocamlrun`.
- **Evaluation order.** The interpreter makes its own choices: for example, the fields of a record expression are evaluated from right to left in source order, whereas `ocamlc`’s order depends on the type declaration, which the interpreter does not know. Since the compiler draws fresh identifiers from global counters, this changes the identifiers in stage 1’s output, but not its meaning.
- **No sharing of constants.** `ocamlc` allocates constant expressions once, and `Marshal` preserves that sharing; the interpreter allocates them each time.
- **The whole standard library.** When `ocamlc` links a program, it includes only the modules of the standard library that the program uses. The interpreter loads all of them, in link order, each time it starts, so the initialization code of modules the compiler does not use runs too.
- **Fewer outputs.** The stage 1 compiler is invoked without `-bin-annot` and `-g`: the `.cmt` files and debugging information it would write are useless for stage 2.
- **Unsupported features.** The interpreter does not implement what the compiler sources do not use: effects, classes and objects with methods, `Dynlink`, marshalling closures, among others.

## Live verification of OCaml bootstrap

As part of this project, we created a static website and a periodic CI job running on GitHub verifying the bootstrap compiler on the development and release branches, starting with 5.1. Each time the bootstrap compiler on any of these branches is updated, the new bootstrap compiler is automatically verified, and the results are posted on the website:

[https://lexifi.github.io/ocaml-bootstrap-check/](https://lexifi.github.io/ocaml-bootstrap-check/)

A full check, both compilations and the comparison, takes under 2.5 minutes on a 16-core laptop. Here are the measurements for each branch (configuring the sources takes the rest of the time; the peak memory is that of the most demanding single process):

| Branch | Commit       | Stage 1 | Stage 2 | Total | Peak memory |
| ------ | ------------ | ------- | ------- | ----- | ----------- |
| 5.1    | `bdda743eb6` | 84 s    | 23 s    | 126 s | 3.01 GiB    |
| 5.2    | `85d9a7ed35` | 71 s    | 25 s    | 115 s | 3.47 GiB    |
| 5.3    | `1ccb919e35` | 80 s    | 26 s    | 125 s | 3.40 GiB    |
| 5.4    | `152d7ca5dd` | 88 s    | 30 s    | 138 s | 3.96 GiB    |
| 5.5    | `c7b6787eb4` | 93 s    | 32 s    | 142 s | 4.14 GiB    |
| 5.6    | `41051b62f0` | 96 s    | 33 s    | 145 s | 4.22 GiB    |
| trunk  | `757bfa341d` | 100 s   | 33 s    | 149 s | 4.25 GiB    |

Each commit is the last one that updated `boot/ocamlc` on its branch at the time of writing; all seven were verified. The machine used for these measurements had an Intel Core Ultra X7 358H (16 cores) and 32 GB of memory.

Incidentally, the check turned up one curiosity. In several releases (5.2.1, 5.3.0, 5.4.0 and 5.4.1), the rebuilt `boot/ocamlc` differed from the committed one in a single string: the version. For example, the `boot/ocamlc` of 5.4.1 says it is `5.4.1+dev0-2025-10-09`, while `VERSION` contains `5.4.1`: the release was bootstrapped in a tree whose generated `stdlib/sys.ml` was stale. With that version string put back, the rebuilt compiler is byte-identical. To handle this case, the checker now takes the version from the binary when it differs from `VERSION`.

We plan to maintain the interpreter and this website going forward to provide an easy a posteriori check that the committed bootstrap compilers correspond to their sources, which rules out a Trusting Trust attack hidden in them (up to the trusted base described above).

## Prior work

The most relevant prior work for us is the [Camlboot](https://github.com/Ekdohibs/camlboot) project of Nathanaëlle Courant, Julien Lepiller and Gabriel Scherer (their paper, [*Debootstrapping without Archeology*](https://arxiv.org/pdf/2202.09231), is highly recommended for more details on the subject). Like us, the Camlboot project, which targeted OCaml 4.07, used an interpreter running on the compiler source code. Their interpreter was written in a MiniML subset of OCaml, and then compiled to bytecode using an independently written MiniML-to-bytecode compiler written in Guile (a Scheme dialect). The bytecode was then executed using the standard OCaml `ocamlrun` runtime (which is written in C). This allowed them to benefit from a GC and to share the runtime primitives with the official implementation.

In contrast, our interpreter is a classical source-level interpreter completely independent of the OCaml runtime. This means that we had to reimplement the runtime primitives used by the compiler (a bit more than a third of all primitives), and we simply worked around the need for a GC by never deallocating anything. The implementation technique that we used has one visible upside: while Camlboot took about 4 hours to verify a bootstrap on 2022 hardware, our approach takes under 2.5 minutes to do the same on present-day (2026) hardware.

Another source of inspiration was Vitor Sessak’s [interpreter of OCaml in C++](https://github.com/vitor1001/ocaml/tree/bootstrap) ([announcement](https://discuss.ocaml.org/t/bootstrapping-the-ocaml-compiler/18835)), which is close to our approach. In particular, it also represents constructors and records by name, so that no type resolution is needed, at the price of producing incompatible binary artifacts (`.cmi` and `.cmo` files).

## Conclusion

This post presents an implementation of the diverse double-compiling countermeasure against Trusting Trust attacks for the OCaml compiler. The verification of the bootstrap binaries is performed continuously and the results are made available on the website:

[https://lexifi.github.io/ocaml-bootstrap-check/](https://lexifi.github.io/ocaml-bootstrap-check/)

The approach is based on a source-level interpreter for (a subset of) OCaml, written in Rust. This development increases our confidence that the bootstrap binaries of the compiler distribution have not been compromised.

The source-level interpreter also suggested a possible refinement of the type-directed disambiguation of the official compiler, a declaration-directed disambiguation (see [above](https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/#declaration-directed-disambiguation)), which may be interesting to explore in the future.

The code for this development is available at [https://github.com/LexiFi/ocaml-bootstrap-check](https://github.com/LexiFi/ocaml-bootstrap-check), under the same license as the OCaml distribution (LGPL with a linking exception).

Questions? You can reach me at [nicolas.ojeda.bar@lexifi.com](mailto:nicolas.ojeda.bar@lexifi.com). Thank you for reading!

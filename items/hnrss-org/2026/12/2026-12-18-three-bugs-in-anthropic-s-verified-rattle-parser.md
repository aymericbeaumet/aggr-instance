---
title: Three bugs in Anthropic's verified Rattle parser
link: https://modulovalue.com/blog/bugs-in-a-verified-parser/
source: hnrss-org
published: 2026-12-18T23:17:24Z
updated: 2026-12-18T23:17:24Z
first_seen: 2026-12-19T02:34:11.762012673Z
authors:
- modulovalue
content: extracted
html: 2026-12-18-three-bugs-in-anthropic-s-verified-rattle-parser.html
remote_preview:
  url: https://modulovalue.com/assets/posts/bugs-in-a-verified-parser/social_preview.png
---

I found three bugs in the syntax of [Rattle](https://github.com/anthropics/rattle), a new Rust-like language from Anthropic whose parser is formally verified. Anthropic released it yesterday as a research preview, together with AnTT, the proof assistant its contracts and proofs are written in. Here is one of the bugs.

```rust
fn f(c: char) -> u8 {
    match c {
        #[allow(unreachable_patterns)]
        'a' => 1,
        _ => 0,
    }
}
```

Rattle rejects this file. Replace `'a'` with `1` and it accepts it.

How can a verified parser have bugs? There is an old joke about mathematicians hunting lions. How do you catch a lion? One of the methods in [A Contribution to the Mathematical Theory of Big Game Hunting](https://mathshistory.st-andrews.ac.uk/Extras/lion_hunting/) goes roughly like this: build a small cage, step inside it, and define the rest of the world to be the inside of the cage. Now the lion is in the cage, and you're outside.

Rattle's correctness proof works a bit like that. Its parser is proved to agree with its specification, a grammar written as an executable program. The proof checks, and the parser appears to do exactly what the specification says. The specification just says something slightly different from what its authors probably meant.

So are these bugs? You can argue either way. By definition the parser is correct, and the programs it rejects are, formally, not Rattle. But I don't think anyone meant for a hint before a char literal to break a match, or for a supertrait named `spec` to break a trait declaration. The programs are rejected by accident of how the specification is written, not by design. That's what I'd call a bug.

## The three bugs

All three come with a control, a program that differs in a few tokens and is accepted.

### A hint before a literal

```rust
match c {
    #[allow(unreachable_patterns)]
    'a' => 1,   // falsely rejected
    _ => 0,
}

match n {
    #[allow(unreachable_patterns)]
    1 => 1,     // rightly accepted
    _ => 0,
}
```

The same hint before a char literal and before a number.

A hint is an attribute like `#[allow(...)]` that says nothing about what the program means. Rattle allows hints before match arms, parameters and statements, and drops them. It checks every token of a hint for strays, and that check also looks at the token right after the closing `]`. When that token is a string, char or byte literal, the hint is refused and the file fails.

### A trait named like a contract keyword

```rust
trait Shown: spec {}           // falsely rejected
trait Shown: spec + Sized {}   // rightly accepted
```

A trait named `spec` as the last bound, and with another bound after it.

The words `always`, `canceled`, `panics_only_if`, `spec` and `total_if` start contract clauses but are ordinary names elsewhere. After a list of bounds, the parser stops at such a word followed by `{`, so that `-> impl Tr always {..}` works. It does that even after a trait's bounds, where no clause can stand.

### A target clause after bounds

```rust
fn f() -> impl Copy for "x86-64-v3" { .. } { 1 }  // falsely rejected
fn f() -> impl Copy ensures { .. } { 1 }          // rightly accepted
fn f() -> u8 for "x86-64-v3" { .. } { 1 }         // rightly accepted
```

A target clause after an `impl Copy` return type, compared with `ensures` in the same place and with no bounds before it.

Two different things start with `for` in Rattle. One is a higher-ranked bound, `for<'a> Fn(&'a u8)`, and the other is a clause that states a contract for one target, `for "x86-64-v3" { .. }`. After a list of bounds, the parser takes any `for` as the start of another bound, so the target clause is read as one and the file fails. Checking for the `<` that follows a bound's `for` would have been enough.

## Conclusion

Formal verification proves that a parser does what its specification says. It can't prove that the specification says what its authors meant. Rattle's proofs hold, and still a hint before a char literal breaks a match, and a supertrait named `spec` breaks a trait declaration.

I'm working on specification derived compiler development. I've found similar bugs in other projects before, like in [Dart's parser](https://github.com/dart-lang/sdk/issues/64835) and in the SQLite parser of [drift](https://github.com/simolus3/drift/issues/3911).

If you're working on a language and want a second pair of eyes on its syntax, its grammar, parser or specification, I'm available for consulting, with tooling I've spent years building for exactly this kind of work. And if you just want to talk about grammars, or your project can't pay for consulting, feel free to [reach out](mailto:valauskasmodestas@gmail.com) anyway.

Subscribe to get new posts.

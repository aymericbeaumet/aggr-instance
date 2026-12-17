---
title: Introducing HTC, The Haskell Typechecker
link: https://artingh.com/posts/introducing-htc/index.html
source: lobste-rs
published: 2026-12-17T12:36:56Z
updated: 2026-12-17T12:36:56Z
first_seen: 2026-12-17T23:00:36.153777288Z
authors:
- artingh.com via abhin4v
labels:
- haskell
- htc
summary: Comments
content: extracted
html: 2026-12-17-introducing-htc-the-haskell-typechecker.html
remote_preview:
  url: https://artingh.com/images/expr-app.svg
  alt: Expr-App
---

The [Glasgow Haskell compiler](https://www.haskell.org/ghc/) (GHC) has become the de faco platform for experimenting with type-system features in a large, production-ready programming language. From higher-rank types and impredicativity, to linear types, there have been many changes in the way the typechecker works. GHC’s typechecker is incredibly flexible, supported by high-quality notes, with readability as a priority. Still, some parts are more complicated than they need to be, and often there’s no easy way around complexity. Some of this complexity has to do with Template Haskell, and some comes from the need to make the compiler as fast as possible. Although the optimization techniques are incredibly well-known and used by the majority of the industry-strength compilers in the wild, they can sometimes make the code harder to read. As convenient as Continuation-Passing Style is, it’s not the best when you are trying to find out what function actually deals with typechecking patterns.

There’s also another important factor: GHC’s current typechecker is the result of stacking many academic papers, and it’s not so easy to see how the added type-system features interact with each other. There is no unified formalization for these rules. It’s important to know that we are only talking about the surface language of Haskell and not Core (System-FC), the intermediate language that everything is desugared into.

Enter The Haskell Compiler ([HTC](https://gitlab.haskell.org/Ei30metry/haskell/-/tree/wip/pat-con-check-givens?ref_type=heads)). HTC is a new Haskell typechecker, based on a formalism (developed by me, Simon Peyton Jones, and Richard Eisenberg) that supports the following extensions:

- ImpredicativeTypes
- RequiredTypeArguments
- ShallowSubsumption
- DeepSubsumption
- OrPatterns
- PatternSignatures
- ViewPatterns
- PatternSynonyms
- PatternSignatureBinds
- GADTs
- Existentials
- RankNTypes
- PolyKinds
- LambdaCase
- LambdaCases
- TypeApplication
- ScopedTypeVariables
- Modern Scoped Type variables ([proposal 448](https://github.com/ghc-proposals/ghc-proposals/blob/master/proposals/0448-type-variable-scoping.rst))

It’s written for readability and a one-to-one correspondence with the formalism paper. Every judgement has a corresponding function and every equation of that function has a one-to-one correspondance with the rule. Aside from a few implementation-specific details, every line corresponds to a premise.

As an example, let’s have a look at the rule responsible for the typing of applications: Expr-App. Here is the inference rule:

![Expr-App](https://artingh.com/images/expr-app.svg)

And here is its implementation:

```
tcExpr :: Gamma -> Expr -> ExpType -> Tc ()

-- | Rule: Expr-App
tcExpr gamma e@(TApp head' args) expType
  = withDeriv "Expr-App" (\_ -> [("G",  pretty gamma)
                                ,("e",  pretty e)
                                ,(":b", pretty expType)]) $ do
  sigma <- tcHeadExpr gamma head'
  (exprs, phis) <- tcInstExpr gamma sigma args expType
  mapM_ (uncurry (tcArg gamma)) $ zip exprs phis
```

## You should use HTC for your Haskell adventures!

HTC, just like GHC is built for researchers and programmers to play around with their ideas. Here are a few ideas at the top of my mind. I’d definitely like to try some of them out when the formalism is fully fleshed-out.

- Kindchecking of datatypes
- Type classes
- Haskell modules
- ML-style modules
- Implicit modules
- Module support
- runtime (either Strict or Lazy!)
- LLVM backend
- Linear types
- Ownership
- Row types
- Macros
- Actual repl
- New language server
- Dependent types

## HTC’s coolest trick

Perhaps the coolest thing about HTC is its ability to generate the derivation tree of the programs it typechecks. That’s what the `withDeriv` function is doing in the `Expr-App` examples. I’ll defintely write a follow-up post on the derivation trees, but here is the gist of it: Each typechecking equation in HTC is wrapped in `withDeriv`, which build the program’s derivation tree recursively – even when typechecking fails or an assertion failure happens. There’s also a web app written in [Miso](Https://haskell-miso.org/), which lets you walk through the nodes, and inspect what each instantiation variable was instantiated at that node. Here is a screenshot of what it looks like:

![Hviz demo](https://artingh.com/images/hviz-demo.jpg)

That’s it for now. Cheers!

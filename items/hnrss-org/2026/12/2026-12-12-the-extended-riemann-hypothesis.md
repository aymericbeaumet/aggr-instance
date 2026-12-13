---
title: The extended Riemann hypothesis
link: https://math.mit.edu/~drew/erh/
source: hnrss-org
published: 2026-12-12T22:48:46Z
updated: 2026-12-12T22:48:46Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- pelican0
content: extracted
html: 2026-12-12-the-extended-riemann-hypothesis.html
---

openai/math family 384: ERH for Dedekind zeta functions, RH, GRH for primitive Dirichlet characters, Hecke and Artin L-functions

Andrew Sutherland (MIT), checks run with Claude Code. Page last updated 2026-12-12 21:00 UTC. All checks have finished.

Source: [openai/math](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1/lean) at commit `0a7d702ba75d`, Lean v4.34.1, Mathlib `d13f23b7`. The solution modules for these challenges and everything they import from the repository come to **1,081 modules and 199,784 lines of Lean**, on top of Mathlib and nothing else. Scope document [docs/384.md](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/docs/384.md). The checks ran on a 192-core AWS machine (AMD EPYC 9R45). Every step that runs code from the proof runs in a sandbox without network access. The statements checked are those in OpenAI’s challenge files; whether they say what the papers claim is a separate question, not settled by these checks.

Current state: **all pass**. [Timeline of the run](https://math.mit.edu/~drew/erh/logs/timeline.txt); [machine and versions](https://math.mit.edu/~drew/erh/logs/env.txt); [hashes of our scripts and tools](https://math.mit.edu/~drew/erh/logs/inputs.sha256).

| Challenge                                                                               | Result             | Checks that fail |
| --------------------------------------------------------------------------------------- | ------------------ | ---------------- |
| [ExtendedRiemannHypothesis](https://math.mit.edu/~drew/erh/#ExtendedRiemannHypothesis) | every check passes |                  |
| [HeckeArtin](https://math.mit.edu/~drew/erh/#HeckeArtin)                               | every check passes |                  |

The per-module replays below cover 2,008 modules: the 1,081 modules of this proof and 927 further modules of the abc proof, which was built in the same directory on the same machine.

## The whole build

| Check                                                                            | Result      | Details                                                                                                                                                                                                         |
| -------------------------------------------------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sandboxed build of the solution modules (no network; Lean v4.34.1)               | pass        | 210 s; 0 errors, 0 panics; source tree unchanged afterwards. [build.log](https://math.mit.edu/~drew/erh/logs/build.log)                                                                                        |
| OpenAI’s challenge files compiled by us against a separate, pristine Mathlib     | pass        | 5 sorry warnings, 0 errors. [challenge-files.sha256](https://math.mit.edu/~drew/erh/logs/challenge-files.sha256)                                                                                               |
| The proof’s Mathlib and its dependencies are byte-identical to the pristine copy | pass        | 8 SAME package directories. [mathlib-identity.txt](https://math.mit.edu/~drew/erh/logs/mathlib-identity.txt)                                                                                                   |
| Source scan of the modules built                                                 | information | 2008 modules; counts of `axiom`, `sorry`, `native_decide`, `run_cmd` and the like in [scan.txt](https://math.mit.edu/~drew/erh/logs/scan.txt); [modules.txt](https://math.mit.edu/~drew/erh/logs/modules.txt) |
| `#print axioms` for every theorem                                                | pass        | 5 of 5 theorems depend on exactly `propext`, `Classical.choice`, `Quot.sound`. [axioms.log](https://math.mit.edu/~drew/erh/logs/axioms.log)                                                                    |
| Lean kernel replay of every module (`leanchecker`, Lean v4.34.1)                 | pass        | 2008 of 2008 modules accepted, 0 failed; 192 s. [replay-results.txt](https://math.mit.edu/~drew/erh/logs/replay-results.txt)                                                                                   |
| lean4lean replay of every module (built with Lean v4.34.1)                       | pass        | 2008 of 2008 modules accepted, 0 failed; 410 s. [l4l-results.txt](https://math.mit.edu/~drew/erh/logs/l4l-results.txt)                                                                                         |

## ExtendedRiemannHypothesis

Challenge file [`ComparatorChallenges/ExtendedRiemannHypothesis.lean`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean) (statements, by OpenAI); solution module `OAI.NumberTheory.ExtendedRiemannHypothesis.FormalConjectures`, which with its imports from the repository is 1,081 modules and 199,784 lines. The statements, as written in the challenge file (they use the definitions made earlier in that file; [full file as checked](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean)):

`OAI.NumberTheory.ExtendedRiemannHypothesis.riemannHypothesis`

```
/-- The **Riemann Hypothesis**: all non-trivial zeros of the Riemann zeta function have real
part $\frac{1}{2}$. That is, if $\zeta(s) = 0$, $s \neq 1$, and $s$ is not a trivial zero
$-2(n+1)$ for some $n \in \mathbb{N}$, then $\operatorname{Re}(s) = \frac{1}{2}$.

This is the official Millennium Prize Problem as posed by the
[Clay Mathematics Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf).

This uses the `RiemannHypothesis` type from Mathlib, which is defined as
`∀ (s : ℂ), riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2`. -/
theorem riemannHypothesis : RiemannHypothesis
```

`OAI.NumberTheory.GRH.generalized_riemann_hypothesis`

```
/-- The **Generalized Riemann Hypothesis** asserts that all the non-trivial zeros of the
Dirichlet $L$-function $L(\chi, s)$ of a primitive Dirichlet character $\chi$ have real part
$\frac{1}{2}$. -/
theorem generalized_riemann_hypothesis (q : ℕ) [NeZero q] (χ : DirichletCharacter ℂ q)
    (hχ : χ.IsPrimitive) (s : ℂ) (hs : χ.LFunction s = 0)
    (hs_nontrivial : s ∉ Int.cast '' trivialZeros χ) :
    s.re = 1 / 2
```

`OAI.NumberTheory.ERH.extended_riemann_hypothesis`

```
/-- The **Extended Riemann Hypothesis**: for every number field $K$, all zeros of the Dedekind
zeta function $\zeta_K$ in the critical strip $0 < \operatorname{Re} s < 1$ have real part
$\frac{1}{2}$. -/
theorem extended_riemann_hypothesis (K : Type*) [Field K] [NumberField K] :
    ExtendedRiemannHypothesis K
```

The whole challenge file, with the definitions the statements use (116 lines)

```
module

public import Mathlib

/-!
# Riemann Hypothesis and its generalizations

The Riemann Hypothesis asserts that all non-trivial zeros of the Riemann zeta function
$\zeta(s)$ have real part $\frac{1}{2}$. The trivial zeros are the negative even integers
$-2, -4, -6, \ldots$. The hypothesis is one of the seven Millennium Prize Problems
posed by the Clay Mathematics Institute.

The Generalized Riemann Hypothesis extends this to Dirichlet $L$-functions of primitive
Dirichlet characters. The Extended Riemann Hypothesis extends it to Dedekind zeta functions of
number fields.

*References:*
- [The Clay Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf)
- [Wikipedia: Riemann hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis)
- [Wikipedia: Generalized Riemann hypothesis](https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis)
- [Wikipedia: Dedekind zeta function](https://en.wikipedia.org/wiki/Dedekind_zeta_function)
- J. Neukirch, *Algebraic Number Theory*, Springer (Grundlehren 322), 1999, Chapter VII, §5.
- D. A. Marcus, *Number Fields*, Springer (GTM 81), 1977, Chapter VII.
-/

@[expose] public section

namespace OAI.NumberTheory

namespace ExtendedRiemannHypothesis

/-- The **Riemann Hypothesis**: all non-trivial zeros of the Riemann zeta function have real
part $\frac{1}{2}$. That is, if $\zeta(s) = 0$, $s \neq 1$, and $s$ is not a trivial zero
$-2(n+1)$ for some $n \in \mathbb{N}$, then $\operatorname{Re}(s) = \frac{1}{2}$.

This is the official Millennium Prize Problem as posed by the
[Clay Mathematics Institute](https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf).

This uses the `RiemannHypothesis` type from Mathlib, which is defined as
`∀ (s : ℂ), riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2`. -/
theorem riemannHypothesis : RiemannHypothesis := by
  sorry

end ExtendedRiemannHypothesis

namespace GRH

open scoped Classical

/-- Let $\chi$ be a Dirichlet character, `trivialZeros` is the set of trivial zeros of the
Dirichlet $L$-function of $\chi$ which is always a set of non-positive integers.
- $\chi = 1$ then the Dirichlet $L$-function is the Riemann zeta function, having trivial
  zeroes at all negative even integers (exclude $0$).
- $\chi$ is odd, then the trivial zeroes are the negative odd integers.
- $\chi \neq 1$ is even, then the trivial zeroes are the non-positive even integers. -/
def trivialZeros {q : ℕ} (χ : DirichletCharacter ℂ q) : Set ℤ :=
  if q = 1 then {-2 * (n + 1) | (n : ℕ) } else
    if χ.Odd then { -2 * n - 1 | (n : ℕ) } else
      { - 2 * n | (n : ℕ) }

/-- The **Generalized Riemann Hypothesis** asserts that all the non-trivial zeros of the
Dirichlet $L$-function $L(\chi, s)$ of a primitive Dirichlet character $\chi$ have real part
$\frac{1}{2}$. -/
theorem generalized_riemann_hypothesis (q : ℕ) [NeZero q] (χ : DirichletCharacter ℂ q)
    (hχ : χ.IsPrimitive) (s : ℂ) (hs : χ.LFunction s = 0)
    (hs_nontrivial : s ∉ Int.cast '' trivialZeros χ) :
    s.re = 1 / 2 := by
  sorry

end GRH

namespace ERH

/-- `Z` is a Dedekind zeta function of the number field `K`: it is holomorphic away from $s = 1$
and agrees with the Dedekind zeta series of `K` on $\operatorname{Re} s > 1$, where that series
converges. Such a `Z` is uniquely determined on $\mathbb{C} \setminus \{1\}$.

Mathlib's `NumberField.dedekindZeta` is only the Dirichlet series. Outside
$\operatorname{Re} s > 1$ it takes the junk value $0$, so we quantify over continuations
instead. -/
def IsDedekindZeta (K : Type*) [Field K] [NumberField K] (Z : ℂ → ℂ) : Prop :=
  DifferentiableOn ℂ Z {1}ᶜ ∧ ∀ s : ℂ, 1 < s.re → Z s = NumberField.dedekindZeta K s

/-- The **Extended Riemann Hypothesis** for a number field $K$: every zero of (the analytic
continuation of) the Dedekind zeta function $\zeta_K$ in the critical strip
$0 < \operatorname{Re} s < 1$ has real part $\frac{1}{2}$. -/
def ExtendedRiemannHypothesis (K : Type*) [Field K] [NumberField K] : Prop :=
  ∀ Z : ℂ → ℂ, IsDedekindZeta K Z → ∀ s : ℂ, 0 < s.re → s.re < 1 → Z s = 0 → s.re = 1 / 2

/-- The **Extended Riemann Hypothesis**: for every number field $K$, all zeros of the Dedekind
zeta function $\zeta_K$ in the critical strip $0 < \operatorname{Re} s < 1$ have real part
$\frac{1}{2}$. -/
theorem extended_riemann_hypothesis (K : Type*) [Field K] [NumberField K] :
    ExtendedRiemannHypothesis K := by
  sorry

end ERH

end OAI.NumberTheory
```

| Check                                                                                                                                              | Result     | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| con-leche `--olean --compare`: challenge read through the pristine Mathlib only                                                                    | pass       | 762,016 challenge declarations, 3 theorems justified by the solution (820,536 solution declarations). [ExtendedRiemannHypothesis.olean-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.olean-compare.log)                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Exports (lean4export v4.34.0) of the challenge and the solution                                                                                    | available  | [ExtendedRiemannHypothesis.challenge.ndjson.zst](https://math.mit.edu/~drew/erh/exports/ExtendedRiemannHypothesis.challenge.ndjson.zst) (418 MB uncompressed, sha256 of the uncompressed file 7e141a1019e1cc4b7795ef6fbacc72fc7f8e048656f8b524d2d2bab7c3bf37a1); [ExtendedRiemannHypothesis.solution.ndjson.zst](https://math.mit.edu/~drew/erh/exports/ExtendedRiemannHypothesis.solution.ndjson.zst) (1,409 MB uncompressed, sha256 of the uncompressed file 496f3f5c8d6c1e6eabbbbdccc66b1eeece90d519477a00db25fe74515adb46ea). Targets: [ExtendedRiemannHypothesis.targets.txt](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.targets.txt) |
| con-leche `--compare` on the two exports                                                                                                           | pass       | exit 0, 11 s. [ExtendedRiemannHypothesis.con-leche-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-leche-compare.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| con-ron `--compare` on the two exports                                                                                                             | pass       | exit 0, 14 s. [ExtendedRiemannHypothesis.con-ron-compare.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-ron-compare.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| con-leche (bundled with Lean v4.36.0) on the solution export                                                                                       | pass       | exit 0, 35 s. [ExtendedRiemannHypothesis.con-leche.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-leche.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| con-ron (bundled) on the solution export                                                                                                           | pass       | exit 0, 1 min 45 s. [ExtendedRiemannHypothesis.con-ron.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.con-ron.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| nanoda (bundled) on the solution export. OpenAI’s configuration for this challenge sets `"enable_nanoda": false`; we run it regardless             | pass       | exit 0, 26 s. [ExtendedRiemannHypothesis.nanoda.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.nanoda.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Lean default kernel (v4.36.0 `leanchecker --from-export`)                                                                                          | pass       | exit 0, 4 min 31 s. [ExtendedRiemannHypothesis.lean-default.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean-default.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Lean paranoid kernel (`leanchecker-paranoid`)                                                                                                      | pass       | exit 0, 5 min 22 s. [ExtendedRiemannHypothesis.lean-paranoid.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean-paranoid.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| lean4lean bundled with v4.36.0 on the export                                                                                                       | cannot run | this lean4lean cannot read exports of Lean v4.34 (“unknown constant”); the per-module lean4lean replay above is the lean4lean check. [ExtendedRiemannHypothesis.lean4lean.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.lean4lean.log)                                                                                                                                                                                                                                                                                                                                                                                                     |
| `lake comparator` (Lean v4.36.0) on the exports, with Lean paranoid, nanoda, con-leche and con-ron as external kernels, then Lean’s default kernel | pass       | “Your solution is okay!” exit 0, 13 min 11 s. [ExtendedRiemannHypothesis.judge.log](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.judge.log) [ExtendedRiemannHypothesis.comparator.json](https://math.mit.edu/~drew/erh/logs/ExtendedRiemannHypothesis.comparator.json)                                                                                                                                                                                                                                                                                                                                                                        |

## HeckeArtin

Challenge file [`ComparatorChallenges/HeckeArtin.lean`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/HeckeArtin.lean) (statements, by OpenAI); solution module `OAI.NumberTheory.ExtendedRiemannHypothesis.Main`, which with its imports from the repository is 1,080 modules and 199,518 lines. The statements, as written in the challenge file (they use the definitions made earlier in that file; [full file as checked](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean)):

`OAI.NumberTheory.ExtendedRiemannHypothesis.exists_heckeLFunction`

```
/-- After omitting any finite set of Euler factors, a finite-order Hecke L-function
is holomorphic in the open critical strip and its zeros there lie on the critical line. -/
theorem exists_heckeLFunction :
  ∀ (K : Type) [Field K] [NumberField K] (χ : HeckeCharacter K),
    ∃ D, HasHeckeEulerFactors χ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      (∀ s : ℂ, 0 < s.re → s.re < 1 → AnalyticAt ℂ L s) ∧ RegularOffCriticalLine L
```

`OAI.NumberTheory.ExtendedRiemannHypothesis.exists_artinLFunction`

```
/-- After omitting any finite set of Euler factors, the zeros and poles of an Artin
L-function in the open critical strip lie on the critical line. -/
theorem exists_artinLFunction :
  ∀ (K F : Type) [Field K] [Field F] [NumberField K] [NumberField F]
    [Algebra K F] [IsGalois K F]
    (V : Type) [AddCommGroup V] [Module ℂ V] [FiniteDimensional ℂ V]
    (ρ : Representation ℂ Gal(F/K) V),
    ∃ D, HasArtinEulerFactors ρ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      RegularOffCriticalLine L
```

The whole challenge file, with the definitions the statements use (111 lines)

```
module

public import Mathlib

@[expose] public noncomputable section

namespace OAI.NumberTheory.ExtendedRiemannHypothesis

open NumberField IsDedekindDomain
open scoped Classical

/-- Nonzero prime ideal of a number field. -/
abbrev FinitePrime (K : Type) [Field K] [NumberField K] :=
  HeightOneSpectrum (𝓞 K)

variable {K : Type} [Field K] [NumberField K]

/-- A meromorphic continuation of the Euler product with denominators `D` and
the factors in `S` omitted. -/
structure IsLFunction (D : FinitePrime K → ℂ → ℂ) (S : Finset (FinitePrime K))
    (L : ℂ → ℂ) : Prop where
  nf : MeromorphicNFOn L Set.univ
  euler (s : ℂ) (hs : 1 < s.re) :
    HasProd (fun v => if v ∈ S then 1 else (D v s)⁻¹) (L s)
  ne (s : ℂ) (hs : 1 < s.re) : L s ≠ 0

/-- No zero or pole in the open strip off the critical line. -/
def RegularOffCriticalLine (L : ℂ → ℂ) : Prop :=
  ∀ s : ℂ, 0 < s.re → s.re < 1 → s.re ≠ 1 / 2 → AnalyticAt ℂ L s ∧ L s ≠ 0

/-! ## Hecke -/

/-- The idèle group, units in the adèle ring. -/
abbrev Ideles (K : Type) [Field K] [NumberField K] := (AdeleRing (𝓞 K) K)ˣ

/-- A continuous finite-order character of the idèles, trivial on principal idèles. -/
structure HeckeCharacter (K : Type) [Field K] [NumberField K] where
  character : Ideles K →ₜ* ℂ
  principal (x : Kˣ) : character (Units.map
    (algebraMap K (AdeleRing (𝓞 K) K)).toMonoidHom x) = 1
  finite_order : ∃ n : ℕ, 0 < n ∧ ∀ x, character x ^ n = 1

/-- Include the multiplicative group of the local field into the idèles. -/
def ideleSingle (v : FinitePrime K) : (v.adicCompletion K)ˣ →* Ideles K :=
  Units.map {
    toFun := fun x =>
      (1, RestrictedProduct.mulSingle (HeightOneSpectrum.adicCompletionIntegers K) v x)
    map_one' := Prod.ext rfl (RestrictedProduct.mulSingle_one _ v)
    map_mul' := fun _ _ => Prod.ext (one_mul _).symm (RestrictedProduct.mulSingle_mul _ v _ _) }

/-- Trivial on the local units. -/
def IsUnramifiedAt (χ : HeckeCharacter K) (v : FinitePrime K) : Prop :=
  ∀ x : (v.adicCompletion K)ˣ, Valued.v x.val = 1 → χ.character (ideleSingle v x) = 1

/-- The Euler denominator at each prime, for every choice of uniformizer. -/
structure HasHeckeEulerFactors (χ : HeckeCharacter K) (D : FinitePrime K → ℂ → ℂ) : Prop where
  exists_uniformizer (v : FinitePrime K) :
    ∃ x : (v.adicCompletion K)ˣ, Valued.v x.val = WithZero.exp (-1 : ℤ)
  formula (v : FinitePrime K) (x : (v.adicCompletion K)ˣ)
    (h : Valued.v x.val = WithZero.exp (-1 : ℤ)) (s : ℂ) :
    D v s = if IsUnramifiedAt χ v then
      1 - χ.character (ideleSingle v x) * (v.asIdeal.absNorm : ℂ) ^ (-s) else 1

/-- After omitting any finite set of Euler factors, a finite-order Hecke L-function
is holomorphic in the open critical strip and its zeros there lie on the critical line. -/
theorem exists_heckeLFunction :
  ∀ (K : Type) [Field K] [NumberField K] (χ : HeckeCharacter K),
    ∃ D, HasHeckeEulerFactors χ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      (∀ s : ℂ, 0 < s.re → s.re < 1 → AnalyticAt ℂ L s) ∧ RegularOffCriticalLine L := by
  sorry

/-! ## Artin -/

section

variable {F : Type} [Field F] [NumberField F] [Algebra K F]
variable {V : Type} [AddCommGroup V] [Module ℂ V]

/-- Invariants of the inertia subgroup. -/
def inertiaInvariants (ρ : Representation ℂ Gal(F/K) V)
    (w : FinitePrime F) : Submodule ℂ V :=
  Representation.invariants (ρ.comp (w.asIdeal.inertia Gal(F/K)).subtype)

variable [IsGalois K F]

/-- Euler denominators on inertia invariants, for every choice of prime and
arithmetic Frobenius. -/
structure HasArtinEulerFactors (ρ : Representation ℂ Gal(F/K) V) (D : FinitePrime K → ℂ → ℂ) :
    Prop where
  exists_prime (v : FinitePrime K) : ∃ w : FinitePrime F, w.asIdeal.LiesOver v.asIdeal
  exists_frobenius (w : FinitePrime F) : ∃ g : Gal(F/K), IsArithFrobAt (𝓞 K) g w.asIdeal
  formula (v : FinitePrime K) (w : FinitePrime F) (hw : w.asIdeal.LiesOver v.asIdeal)
    (g : Gal(F/K)) (hg : IsArithFrobAt (𝓞 K) g w.asIdeal) :
    ∃ h : ∀ x ∈ inertiaInvariants ρ w, ρ g x ∈ inertiaInvariants ρ w, ∀ s : ℂ,
      D v s = LinearMap.det
        (1 - ((v.asIdeal.absNorm : ℂ) ^ (-s)) • (ρ g).restrict h)

end

/-- After omitting any finite set of Euler factors, the zeros and poles of an Artin
L-function in the open critical strip lie on the critical line. -/
theorem exists_artinLFunction :
  ∀ (K F : Type) [Field K] [Field F] [NumberField K] [NumberField F]
    [Algebra K F] [IsGalois K F]
    (V : Type) [AddCommGroup V] [Module ℂ V] [FiniteDimensional ℂ V]
    (ρ : Representation ℂ Gal(F/K) V),
    ∃ D, HasArtinEulerFactors ρ D ∧ ∀ S, ∃ L, IsLFunction D S L ∧
      RegularOffCriticalLine L := by
  sorry

end OAI.NumberTheory.ExtendedRiemannHypothesis
```

| Check                                                                                                                                              | Result     | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| con-leche `--olean --compare`: challenge read through the pristine Mathlib only                                                                    | pass       | 762,057 challenge declarations, 2 theorems justified by the solution (820,519 solution declarations). [HeckeArtin.olean-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.olean-compare.log)                                                                                                                                                                                                                                                                                                                                                                |
| Exports (lean4export v4.34.0) of the challenge and the solution                                                                                    | available  | [HeckeArtin.challenge.ndjson.zst](https://math.mit.edu/~drew/erh/exports/HeckeArtin.challenge.ndjson.zst) (249 MB uncompressed, sha256 of the uncompressed file 52924ab6c066176a213945f69f3f2f090e736ac4e3004b888b004ea34a29242a); [HeckeArtin.solution.ndjson.zst](https://math.mit.edu/~drew/erh/exports/HeckeArtin.solution.ndjson.zst) (1,367 MB uncompressed, sha256 of the uncompressed file 65330f4a561f611b2ae694fea647bb7bf1b84dab7fa06468d1b3395bf4acb100). Targets: [HeckeArtin.targets.txt](https://math.mit.edu/~drew/erh/logs/HeckeArtin.targets.txt) |
| con-leche `--compare` on the two exports                                                                                                           | pass       | exit 0, 9 s. [HeckeArtin.con-leche-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-leche-compare.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| con-ron `--compare` on the two exports                                                                                                             | pass       | exit 0, 12 s. [HeckeArtin.con-ron-compare.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-ron-compare.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| con-leche (bundled with Lean v4.36.0) on the solution export                                                                                       | pass       | exit 0, 34 s. [HeckeArtin.con-leche.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-leche.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| con-ron (bundled) on the solution export                                                                                                           | pass       | exit 0, 1 min 49 s. [HeckeArtin.con-ron.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.con-ron.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| nanoda (bundled) on the solution export. OpenAI’s configuration for this challenge sets `"enable_nanoda": false`; we run it regardless             | pass       | exit 0, 24 s. [HeckeArtin.nanoda.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.nanoda.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Lean default kernel (v4.36.0 `leanchecker --from-export`)                                                                                          | pass       | exit 0, 4 min 23 s. [HeckeArtin.lean-default.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean-default.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Lean paranoid kernel (`leanchecker-paranoid`)                                                                                                      | pass       | exit 0, 5 min 8 s. [HeckeArtin.lean-paranoid.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean-paranoid.log)                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| lean4lean bundled with v4.36.0 on the export                                                                                                       | cannot run | this lean4lean cannot read exports of Lean v4.34 (“unknown constant”); the per-module lean4lean replay above is the lean4lean check. [HeckeArtin.lean4lean.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.lean4lean.log)                                                                                                                                                                                                                                                                                                                                         |
| `lake comparator` (Lean v4.36.0) on the exports, with Lean paranoid, nanoda, con-leche and con-ron as external kernels, then Lean’s default kernel | pass       | “Your solution is okay!” exit 0, 12 min 39 s. [HeckeArtin.judge.log](https://math.mit.edu/~drew/erh/logs/HeckeArtin.judge.log) [HeckeArtin.comparator.json](https://math.mit.edu/~drew/erh/logs/HeckeArtin.comparator.json)                                                                                                                                                                                                                                                                                                                                          |

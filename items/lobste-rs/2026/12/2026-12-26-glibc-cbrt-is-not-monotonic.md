---
title: Glibc cbrt is not monotonic
link: https://nick-black.com/dankwiki/index.php/Glibc_cbrt_is_not_monotonic
source: lobste-rs
published: 2026-12-26T15:02:29Z
updated: 2026-12-26T15:02:29Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- nick-black.com via fanf
labels:
- linux
- math
summary: Comments
content: extracted
html: 2026-12-26-glibc-cbrt-is-not-monotonic.html
remote_preview:
  url: https://nick-black.com/dankwiki/resources/assets/orca.jpg
---

**[dankblog!](https://nick-black.com/dankwiki/index.php/Dankblog "Dankblog") 2026-12-26, 0237 EST, at [the danktower](https://nick-black.com/dankwiki/index.php/Viewpoint "Viewpoint")**

i was recently hacking up some code and ran into behavior i found surprising. in its natural habitat of real analysis, the cube root function is strictly monotonic across its range. basically, ∀x∀y (x, y) ∈ ℝ, x < y ⇒ ∛x < ∛y. i was sorting a list numerically (since you asked, this was for my PGO site and timesuck [pgodankly.xyz](https://pgodankly.xyz)). when i output the list, i was writing the cube root of the column on which my sorting was keyed, and sometimes the output appeared improperly sorted. this only happened when the values were fairly (very, a few parts in a quadrillion) close. it took a few minutes to lock down that sorting according to numeric values {x₀, x₁, ...} and dependent values {∛x₀, ∛x₁, ...} led to different results. [Glibc](https://nick-black.com/dankwiki/index.php/Glibc "Glibc")'s cube root was *not* preserving monotonicity; x < y no longer implied even ∛x ≤ ∛y (weak monotonicity). i factored it out into the following minimal example:

```
#include <cmath>
#include <iomanip>
#include <iostream>

int main(void){
  std::cout << std::setprecision(20);
  double d1 = 3812728.8723485488;
  double d2 = 3812728.8723485493;
  std::cout << "d1: " << d1 << " d2: " << d2 << " d1 < d2: "
            << (d1 <= d2) << std::endl;
  std::cout << "cbrt(d1): " << cbrt(d1) << " cbrt(d2): " << cbrt(d2)
            << " cbrt(d1) < cbrt(d2): " << (cbrt(d1) <= cbrt(d2)) << std::endl;
  return EXIT_SUCCESS;
}
```

is GNU libc busted? let's find out!

first, let's see what the bearded lords of GNU are themselves claiming. the [Glibc manual](https://sourceware.org/glibc/manual/) is full of useful content, even if it is expressed in the GNU Info format no one likes. the current Glibc is 2.44, and relevant to our purposes is §19.7 "[Errors in Math Functions](https://sourceware.org/glibc/manual/2.44/html_node/Errors-in-Math-Functions.html)". and indeed things are stated clearly:

> The GNU C Library does not aim for functions to satisfy other properties of the underlying mathematical function, such as monotonicity, where not implied by the above goals.

so monotonicity is not an explicit goal, though it might emerge from the accuracy requirements. the gold standard for floating point mathematics is error bounded by less than 0.5 [ULP](https://en.wikipedia.org/wiki/Unit_in_the_last_place), at least in rounding-to-nearest mode. what kind of accuracy are we guaranteed by glibc?

> Except for certain functions such as `sqrt`, `fma` and `rint` whose results are fully specified by reference to corresponding IEEE 754 floating-point operations, and conversions between strings and floating point, the GNU C Library does not aim for correctly rounded results for functions in the math library, and does not aim for correctness in whether "inexact" exceptions are raised. Instead, the goals for accuracy of functions without fully specified results are as follows; some functions have bugs meaning they do not meet these goals in all cases.

so basically "The goals for accuracy are whatever we bothered to implement" aside for "certain functions" (more on these momentarily). not very reassuring IMHO, especially when you look at say glibc 2.40's architecture-independent implementation of (single-precision) `cbrtf`:

```
#define CBRT2 1.2599210498948731648		/* 2^(1/3) */
#define SQR_CBRT2 1.5874010519681994748		/* 2^(2/3) */

static const double factor[5] =
{
  1.0 / SQR_CBRT2,
  1.0 / CBRT2,
  1.0,
  CBRT2,
  SQR_CBRT2
};

float
__cbrtf (float x)
{
  float xm, ym, u, t2;
  int xe;

  /* Reduce X.  XM now is an range 1.0 to 0.5.  */
  xm = __frexpf (fabsf (x), &xe);

  /* If X is not finite or is null return it (with raising exceptions
     if necessary.
     Note: *Our* version of `frexp' sets XE to zero if the argument is
     Inf or NaN.  This is not portable but faster.  */
  if (xe == 0 && fpclassify (x) <= FP_ZERO)
    return x + x;

  u = (0.492659620528969547 + (0.697570460207922770
			       - 0.191502161678719066 * xm) * xm);

  t2 = u * u * u;

  ym = u * (t2 + 2.0 * xm) / (2.0 * t2 + xm) * factor[2 + xe % 3];

  return __ldexpf (x > 0.0 ? ym : -ym, xe / 3);
}
```

looking at it, this is pretty representative of my experience with GNU libc code, in that you come away regretting having looked at it. note the missing closing paren in the ungrammatical comment about X's finiteness. note that the authors seem to hold stock in some eastern european underscore factory (this is due to C reserving the underscore-prefixed namespace, but still). note the rawdog floating point constants. i guess they couldn't afford a comment explaining the origin of say 0.492659620528969547, but they helpfully enclosed the expression in unnecessary parens which are almost as good. hey, it's still better than [OpenSSL](https://nick-black.com/dankwiki/index.php/OpenSSL "OpenSSL").

sooooo...are these somewhat underwhelming assurances sufficient for a conforming C implementation? regulators, mount up!

the original Bell Labs C lacked any cube root function, though it did birth `sqrt` screaming into the world. everyone pretty much used `exp(ln(y)/3)` or an artisan non-union [Newton-Raphson](https://en.wikipedia.org/wiki/Newton%27s_method) approximation for the first decade or so. even FORTRAN 77 lacked a definite CUBEROOT, though it was present in several vendors' extensions. somewhat surpisingly to me, there is no mention of the cube root in 1972's [HAKMEM](https://en.wikipedia.org/wiki/HAKMEM). things started moving when kahan and ng advanced `cbrt` (which kahan wanted to call `qbrt`) no later than 2.10BSD (already promising no more than 0.7ULP of error), which by 4.3BSD conformed to the new IEEE754 standard kahan had done so much to introduce. anyone seriously interested in the topic ought pause now to read his 1991 memo [Computing a Real Cube Root](https://csclub.uwaterloo.ca/~pbarfuss/qbrt.pdf), followed by his unfinalized paper [How to Compute Real Cube Roots Well](https://people.eecs.berkeley.edu/~wkahan/CS279/QBRTs.pdf). this implementation was already using bit tricks on semi-opaque integer constants. ng iterated on it in Sun's widely-adopted FDLIBM. the first ANSI/ISO C in 1989 would define only 22 mathematical functions; `cbrt` was not one of them, and is not mentioned in the original C Language Rationale. it was enshrined in 1994's XPG4v2 (open group issue 4 version 2) and thus 1995's SUSv1 (single unix specification version 1). why an operating system API needed cube root is a question for the X/Open Consortium, but either way it was pulled into ANSI/ISO C in the 1999 specification: `cbrt(3)`, defined on `double`s. thus ends our history lesson for the day.

C23 (ISO/IEC 9899:2024) defines `cbrt` in §7.12.7.1, very briefly: "The `cbrt` functions compute the real cube root." The real legwork of standardization is being done by the IEEE-754 2019 (ISO/IEC 60559:2020) floating point standard, but this standard is not a part of C. Conformance is the subject of ISO 9899's Annex F (IEC 60559 floating-point arithmetic). looking to 754, `sqrt` has the standard 0.5ULP requirement, but no such tolerances are mandated for `cbrt`. C23 also introduces the `cr_`-prefixed "correctly rounded" functions as optional extensions, but a `cr_cbrt(3)` is not explicitly mentioned. relevant text from Annex F:

> ISO/IEC 60559 specifies correct rounding for the operations in the F.3 table of operations recommended by ISO/IEC 60559, and thereby preserves useful mathematical properties such as symmetry, monotonicity, and periodicity. The corresponding functions with (potentially) reserved cr\_-prefixed names (7.33.8) do the same.

so yeah, there's really no requirement anywhere that `cbrt` preserve monotonicity. the good folks at GNU are well within their rights to inflict this steaming pile of horseshit upon us like so many rare african beetles joyously subsisting on hot dung, but hey, the price can't be beat. what about other libcs? rich felker sensibly refrained from implementing his own libm in [musl](https://musl.libc.org/) (which is apparently pronounced "muscle", not like "mueslix", as i've been pronouncing it for a decade, argh), instead lifting most of it from INRIA's [CORE-MATH](https://core-math.gitlabpages.inria.fr/) project. GNU jumped on the CORE-MATH train in a [2024 commit](https://sourceware.org/pipermail/libc-alpha/2024-November/161375.html) that blew away the old `cbrtf` implementation entirely as of 2.41...but not the double-precision `cbrt`. that stayed as it was, a lively example of the "flying-v" idiom, now with even more constants (grammatical errors are copied wholesale from `cbrtf`):

```
double
__cbrt (double x)
{
  double xm, ym, u, t2;
  int xe;

  /* Reduce X.  XM now is an range 1.0 to 0.5.  */
  xm = __frexp (fabs (x), &xe);

  /* If X is not finite or is null return it (with raising exceptions
     if necessary.
     Note: *Our* version of `frexp' sets XE to zero if the argument is
     Inf or NaN.  This is not portable but faster.  */
  if (xe == 0 && fpclassify (x) <= FP_ZERO)
    return x + x;

  u = (0.354895765043919860
       + ((1.50819193781584896
	   + ((-2.11499494167371287
	       + ((2.44693122563534430
		   + ((-1.83469277483613086
		       + (0.784932344976639262 - 0.145263899385486377 * xm)
	                  * xm)
		      * xm))
		  * xm))
	      * xm))
	  * xm));

  t2 = u * u * u;

  ym = u * (t2 + 2.0 * xm) / (2.0 * t2 + xm) * factor[2 + xe % 3];

  return __ldexp (x > 0.0 ? ym : -ym, xe / 3);
}
```

...until very recently.

the release notes for the (as of yet uncut) glibc 2.45 are headed by the claim:

> Additional optimized and correctly rounded mathematical functions have been imported from the CORE-MATH project, in particular cbrt and rsqrt for both float and double format.

so it seems likely that with 2.45, this issue might get resolved. i will test as much should i feel like losing several hours tonight exploring how glibc is built this week, then breaking my system linker attempting to reproduce whatever chaldean haruspicy they've gotten up to. i think last time i had to install emacs because the build process used its LISP interpreter (possibly doing so to work around lack of monotonicity in `cbrt`).

what have we learned? as is so often the case, the lessons to take away are:

- everything is broken
- you program atop swirling sands of lies
- all those math classes served only to mislead and confound; you ought have gone to a school that had girls
- collecting the information necessary to file useful bug reports often involves archaeological excavation only to discover the problem has already been addressed in an unreleased version

fuck the world, save yourself.

**previously: "[rescuing your Chrome history](https://nick-black.com/dankwiki/index.php/Rescuing_your_Chrome_history "Rescuing your Chrome history")" 2026-05-25**

---
title: Post-Millennium Problem 1
link: https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/
source: hnrss-org
published: 2026-12-25T14:11:51Z
updated: 2026-12-25T14:11:51Z
first_seen: 2026-12-26T02:35:40.767901197Z
authors:
- lokicik
content: extracted
html: 2026-12-25-post-millennium-problem-1.html
remote_preview:
  url: https://i0.wp.com/johncarlosbaez.wordpress.com/wp-content/uploads/2026/12/post-millennium_problems.jpg?fit=1200%2C315&ssl=1
---

I’ll now start listing candidate [post-millennium problems](https://johncarlosbaez.wordpress.com/2026/12/21/post-millennium-problems/), one a day. Each is an updated version of one of the seven existing [Millennium Prize Problems](https://www.claymath.org/millennium-problems/) in mathematics.

For each one, I’ll start with a sketchy hand-wavy explanation that I hope even nonmathematicians will find interesting. Then I’ll more formally state the old Millennium Prize Problem and describe some recent progress on it. Then I’ll state the new post-millennium problem. By that point I expect only a few people will follow what I’m talking about… perhaps not even me.

There’s no way for anyone to be an expert on all seven Millennium Prize Problems, much less the new harder versions. In many cases my understanding will be very superficial. So I may get some things wrong, and I welcome corrections—and suggestions for improved problems.

The first three post-millennium problems aim to clarify how three of the old problems—the Riemann Hypothesis, the Birch and Swinnerton-Dyer conjecture, and the Hodge conjecture—are tightly interconnected.

Let’s start with the famous [Riemann Hypothesis](https://www.claymath.org/millennium/riemann-hypothesis/). The new improved version is a double whammy: the ‘Grand Riemann Hypothesis’ and ‘Langlands reciprocity’.

The original Riemann Hypothesis says something about where the Riemann zeta function equals zero. But in fact there are many other ‘zeta functions’, one for each shape that we can define using polynomial equations with integer coefficients! So for example the circle

![x^2 + y^2 = 1](https://s0.wp.com/latex.php?latex=x%5E2+%2B+y%5E2+%3D+1&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

has a zeta function, and so do many more complicated shapes. The Riemann zeta function is the simplest of all, because it’s the zeta function of a *point!*

For each of these shapes, people have a version of the Riemann Hypothesis. It’s a conjecture about where the zeta function of that shape equals zero—and also where it equals infinity, if that happens.

Proving the original Riemann Hypothesis settles this question when the shape is a point. In some ways it’s a big deal, but in other ways it’s like taking a geometry class and saying “I understand what a *point* looks like—am I done yet?”

The original Riemann Hypothesis is exciting because it tells us a lot about prime numbers. Prime numbers are certain integers, and you can think of an integer as a function on a point: imagine an integer sitting at that point. But other shapes have more interesting functions on them… and they also have their own version of *primes*. Yes, we can talk about primes for a circle! I won’t say what they are. I just want to say that the Riemann Hypothesis for the circle tells us a lot about the primes for a circle. And so on for any other shape.

We want to prove the Riemann Hypothesis for the zeta functions of *all* shapes described by polynomial equations. In fact we’d like to settle them all at once by proving one big super-duper Riemann Hypothesis.

It’s called the ‘Grand Riemann Hypothesis’, and it goes even further than I’ve let on.

You see, there’s a way to chop up shapes described by polynomial equations into pieces called ‘motives’. These pieces are very abstract: most of them don’t look like any sort of shape you can visualize! They were dreamt up by the great mathematician Alexander Grothendieck—and they will be the focus of the third post-millennium problem.

One great thing about motives is that we can compute the zeta function of a shape by chopping it into motives and multiplying the zeta functions of these motives. But just to confuse us, people usually call the zeta function of a motive its ‘L-function’.

Our super-duper version of the Riemann Hypothesis tells us, among other things, the lines along which the L-function of a motive can be zero or infinity.

For example, we can take a shape ![X](https://s0.wp.com/latex.php?latex=X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) and chop it into a bunch of motives that consist of the 0-dimensional part of ![X,](https://s0.wp.com/latex.php?latex=X%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) the 1-dimensional part, and so on. The motive for the ![k](https://s0.wp.com/latex.php?latex=k&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)-dimensional part has an L-function, which is a function of a complex number ![s.](https://s0.wp.com/latex.php?latex=s.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) And part of the super-duper Riemann Hypothesis claims that this function has zeros along the line

![\mathrm{Re}(s) = (k + 1)/2](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+%28k+%2B+1%29%2F2&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

Let’s do an example. As I mentioned, the original Riemann zeta function is the zeta function of a point. A point has only a 0-dimensional part, so ![k = 0.](https://s0.wp.com/latex.php?latex=k+%3D+0.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) Thus, the nontrivial zeros of the Riemann zeta function should lie on the line ![\mathrm{Re}(s) = 1/2.](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+1%2F2.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) And that’s the original Riemann Hypothesis!

But before we can clearly state the super-duper Riemann Hypothesis, we need to show that our L-functions are well-behaved functions on the whole complex plane. To show that, people want to use a trick called ‘Langlands reciprocity’.

Unfortunately this ‘trick’ is one of the biggest conjectures in mathematics!

Thus, my post-millennium problem is really a two-part package: Langlands reciprocity and the Grand Riemann Hypothesis. Taken together, these two conjectures would tell us where the zeta functions of any shape described by polynomial equations with integer coefficients can be zero… and where it can be infinite.

Both parts of this package seem very hard. So you might think it’s unfair to pack them into a single post-millennium problem. But you may have noticed that many problems which seemed very hard last year are getting solved this year. So I’m not going to hold back. I want problems whose solutions have the potential to truly unify the fabric of mathematics. I don’t mind if they’re hard or consist of several interconnected parts.

Even just learning about them and beginning to understand them is wonderful.

[![](https://johncarlosbaez.wordpress.com/wp-content/uploads/2026/12/post-millennium_problems.jpg?w=900)](https://johncarlosbaez.wordpress.com/wp-content/uploads/2026/12/post-millennium_problems.jpg)

#### 1\. Langlands Reciprocity and the Grand Riemann Hypothesis

**The old problem.** The [Riemann Hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis) says that all the nontrivial zeros of the Riemann zeta function have real part ![1/2.](https://s0.wp.com/latex.php?latex=1%2F2.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

**Recent progress.** In November, Levent Alpöge, working with Claude, released a [Lean-checked proof](https://alpo.ge/remark.pdf) of the Riemann Hypothesis and the Generalized Riemann Hypothesis for Dirichlet L-functions (here is [an exposition](https://arxiv.org/abs/2612.09198)). In December, OpenAI released a [Lean-checked proof](https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf) of the Extended Riemann Hypothesis for the zeta functions of all number fields (here is [a guide](https://www.math.uwaterloo.ca/~mrubinst/openai_erh/)). Neither has been refereed.

**The new problem.** The Riemann zeta function is built from the prime numbers. But it’s just the first of a vast family of similar functions called ‘[L-functions](https://en.wikipedia.org/wiki/L-function)’. There’s one for each number field, one for each way the symmetries of a number field can act on a vector space, one for each modular form, one for each motive, and many more. The broadest class is called ‘[automorphic L-functions](https://en.wikipedia.org/wiki/Automorphic_L-function)’, and conjecturally it includes all the others.

To state the new problem, we need the basic building blocks: the ‘[cuspidal automorphic representations](https://en.wikipedia.org/wiki/Cuspidal_representation)’ ![\pi](https://s0.wp.com/latex.php?latex=%5Cpi&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) of the groups ![\mathrm{GL}_n](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BGL%7D_n&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) over the rationals, normalized to be unitary. Each one has an L-function ![L(s,\pi)](https://s0.wp.com/latex.php?latex=L%28s%2C%5Cpi%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) which is a product over primes, just as the Riemann zeta function can be written as a product over primes. Multiplying ![L(s,\pi)](https://s0.wp.com/latex.php?latex=L%28s%2C%5Cpi%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) by suitable factors built from the gamma function gives the [completed L-function](https://people.math.osu.edu/cogdell.1/lff-www.pdf) ![\Lambda(s,\pi).](https://s0.wp.com/latex.php?latex=%5CLambda%28s%2C%5Cpi%29.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) This satisfies a so-called ‘functional equation’ relating ![\Lambda(s,\pi)](https://s0.wp.com/latex.php?latex=%5CLambda%28s%2C%5Cpi%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) to ![\Lambda(1-s,\tilde{\pi}),](https://s0.wp.com/latex.php?latex=%5CLambda%281-s%2C%5Ctilde%7B%5Cpi%7D%29%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) where ![\tilde{\pi}](https://s0.wp.com/latex.php?latex=%5Ctilde%7B%5Cpi%7D&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is the dual representation. This generalizes how we multiply the Riemann zeta function by a factor involving the gamma function to get a function that’s symmetrical under the map ![s \mapsto 1-s,](https://s0.wp.com/latex.php?latex=s+%5Cmapsto+1-s%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) with the original Riemann Hypothesis saying all its zeros lie on the vertical line preserved by this symmetry, namely the line

![\mathrm{Re}(s) = 1/2](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+1%2F2&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

The new problem has two parts:

**1.** [**Langlands reciprocity**](https://en.wikipedia.org/wiki/Langlands_program): Suppose ![X](https://s0.wp.com/latex.php?latex=X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is a smooth projective variety over the rationals, and ![M](https://s0.wp.com/latex.php?latex=M&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is an irreducible motive appearing in its ![k](https://s0.wp.com/latex.php?latex=k&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)th cohomology ![H^k(X),](https://s0.wp.com/latex.php?latex=H%5Ek%28X%29%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) where we use algebraic numbers as coefficients. Then the L-function ![L(M,s)](https://s0.wp.com/latex.php?latex=L%28M%2Cs%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) equals ![L(s - k/2, \pi)](https://s0.wp.com/latex.php?latex=L%28s+-+k%2F2%2C+%5Cpi%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) for some cuspidal automorphic representation ![\pi](https://s0.wp.com/latex.php?latex=%5Cpi&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) of some group ![\mathrm{GL}_n,](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BGL%7D_n%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) and similarly for the completed L-functions.

**2.** [**Grand Riemann Hypothesis**](https://ems.press/content/book-chapter-files/27116?nt=1): For every cuspidal automorphic representation ![\pi](https://s0.wp.com/latex.php?latex=%5Cpi&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) of ![\mathrm{GL}_n,](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BGL%7D_n%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) all the zeros of the completed L-function ![\Lambda(s,\pi)](https://s0.wp.com/latex.php?latex=%5CLambda%28s%2C%5Cpi%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) lie on the line ![\mathrm{Re}(s) = 1/2.](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+1%2F2.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

The first part, reciprocity, is a large chunk of the [Langlands program](https://en.wikipedia.org/wiki/Langlands_program). The second part generalizes the Riemann Hypothesis to cuspidal automorphic representations.

Since ![H^k(X)](https://s0.wp.com/latex.php?latex=H%5Ek%28X%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is a direct sum of irreducible motives, its L-function ![L(H^k(X),s)](https://s0.wp.com/latex.php?latex=L%28H%5Ek%28X%29%2Cs%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is the product of theirs. So together, reciprocity and the Grand Riemann Hypothesis imply:

• every ![L(H^k(X),s)](https://s0.wp.com/latex.php?latex=L%28H%5Ek%28X%29%2Cs%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) extends to the whole complex plane, satisfies a functional equation, and all the zeros of its completed version lie on the line ![\mathrm{Re}(s) = (k + 1)/2.](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+%28k+%2B+1%29%2F2.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) This last statement is the analogue of the Riemann Hypothesis for varieties over finite fields, which is the hardest part of the [Weil conjectures](https://www.numdam.org/item/PMIHES_1974__43__273_0/)—the conjectures that made Grothendieck invent motives;

• the completed zeta function of ![X](https://s0.wp.com/latex.php?latex=X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) extends to the whole complex plane, with all its zeros on the lines

![\mathrm{Re}(s) = \frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \dots](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+%5Cfrac%7B1%7D%7B2%7D%2C+%5Cfrac%7B3%7D%7B2%7D%2C+%5Cfrac%7B5%7D%7B2%7D%2C+%5Cdots&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

and all its poles on the lines

![\mathrm{Re}(s) = 0, 1, 2, \dots](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+0%2C+1%2C+2%2C+%5Cdots&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

The zeros of ![L(H^k(X),s)](https://s0.wp.com/latex.php?latex=L%28H%5Ek%28X%29%2Cs%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) along the line ![\mathrm{Re}(s) = (k+1)/2](https://s0.wp.com/latex.php?latex=%5Cmathrm%7BRe%7D%28s%29+%3D+%28k%2B1%29%2F2&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) give zeros of the zeta function of ![X](https://s0.wp.com/latex.php?latex=X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) when ![k](https://s0.wp.com/latex.php?latex=k&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is even, but poles when ![k](https://s0.wp.com/latex.php?latex=k&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is odd, since shifting a motive by one in degree replaces its L-function by its reciprocal;

• every abelian variety and curve of any genus over ![\mathbb{Q}](https://s0.wp.com/latex.php?latex=%5Cmathbb%7BQ%7D&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is ‘[modular](https://en.wikipedia.org/wiki/Modularity_theorem)’, as elliptic curves are already known to be (which implies Fermat’s Last Theorem);

• the ‘[Artin conjecture](https://en.wikipedia.org/wiki/Artin_conjecture_\(L-functions\))’ holds;

• and ‘[Langlands functoriality](https://en.wikipedia.org/wiki/Langlands_program)’ holds for automorphic representations that come from motives.

On December 19th, OpenAI [claimed a proof](https://github.com/openai/math/blob/main/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/paper.pdf) of the Grand Riemann Hypothesis for the L-functions of elliptic curves over the rationals and their symmetric powers. In this case reciprocity was already known, thanks to work on [symmetric powers of modular forms](https://pmihes.centre-mersenne.org/item/10.1007/s10240-021-00126-4.pdf). But for most varieties, both reciprocity and the Grand Riemann Hypothesis remain open.

[![](https://johncarlosbaez.wordpress.com/wp-content/uploads/2026/12/post-millennium_problems.jpg?w=900)](https://johncarlosbaez.wordpress.com/wp-content/uploads/2026/12/post-millennium_problems.jpg)

Above I have tried to make it easy for beginners to learn more by providing lots of links to explanations. The theory of cuspidal automorphic representations and their L-functions is a bit scary, but I recommend this for an easy intro:

• J. W. Cogdell, [L-functions and functoriality](https://people.math.osu.edu/cogdell.1/lff-www.pdf).

When I said

> there are many other ‘zeta functions’, one for each shape that we can define using polynomial equations with integer coefficients!

I was referring to this paper:

• Jean-Pierre Serre, Zeta and L functions, in *Arithmetical Algebraic Geometry (Proc. Conf. Purdue Univ., 1963)*, ed. O. F. G. Schilling, Harper and Row, New York, 1965, pp. 82–92.

Alas, this is not legally available for free, so let me just state the formula for these zeta functions. The formula is actually here:

• Wikipedia, [Hasse–Weil zeta function](https://en.wikipedia.org/wiki/Hasse%E2%80%93Weil_zeta_function).

but the context is scarier than it needs to be, since they’re talking about shapes defined using polynomial equations with *rational* coefficients, or more precisely algebraic varieties over ![\mathbb{Q}](https://s0.wp.com/latex.php?latex=%5Cmathbb%7BQ%7D&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) (or other number fields). This introduces ambiguities in the definition of the zeta function which dominate the discussion. Serre more pleasantly works over the integers.

He considers a scheme ![X](https://s0.wp.com/latex.php?latex=X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) of finite type over the integers. We only need to know a couple of things about this concept now. First, for any commutative ring ![R](https://s0.wp.com/latex.php?latex=R&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) this gives a set ![X(R).](https://s0.wp.com/latex.php?latex=X%28R%29.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) Second, if ![R](https://s0.wp.com/latex.php?latex=R&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is finite, ![X(R)](https://s0.wp.com/latex.php?latex=X%28R%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is a finite set.

The easiest example to keep in mind is a collection of polynomial equations with integer coefficients in some finite set of variables. Then for any commutative ring ![R](https://s0.wp.com/latex.php?latex=R&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) we take ![X(R)](https://s0.wp.com/latex.php?latex=X%28R%29&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) to be the set of all solutions of these equations where the variables take values in ![R.](https://s0.wp.com/latex.php?latex=R.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) This kind of example is called an ‘affine’ scheme of finite type, and it’s not the most general.

How do we get a zeta function from a scheme ![X](https://s0.wp.com/latex.php?latex=X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) of finite type over the integers? Any finite field has cardinality ![p^n](https://s0.wp.com/latex.php?latex=p%5En&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) for some prime ![p,](https://s0.wp.com/latex.php?latex=p%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) and up to isomorphism there is a unique field of cardinality ![p^n,](https://s0.wp.com/latex.php?latex=p%5En%2C&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) called ![\mathbb{F}_{p^n}.](https://s0.wp.com/latex.php?latex=%5Cmathbb%7BF%7D_%7Bp%5En%7D.&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) The **zeta function** of ![X](https://s0.wp.com/latex.php?latex=X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is defined to be

![\displaystyle{ \zeta_X(s) = \prod_{p \in \mathcal{P}}  \exp \left( \sum_{n \ge 1} \frac{|X(\mathbb{F}_{p^n})|}{n} p^{-n s} \right) }](https://s0.wp.com/latex.php?latex=%5Cdisplaystyle%7B+%5Czeta_X%28s%29+%3D+%5Cprod_%7Bp+%5Cin+%5Cmathcal%7BP%7D%7D++%5Cexp+%5Cleft%28+%5Csum_%7Bn+%5Cge+1%7D+%5Cfrac%7B%7CX%28%5Cmathbb%7BF%7D_%7Bp%5En%7D%29%7C%7D%7Bn%7D+p%5E%7B-n+s%7D+%5Cright%29+%7D&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5)

where ![\mathcal{P}](https://s0.wp.com/latex.php?latex=%5Cmathcal%7BP%7D&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) is the set of prime numbers. Thus, ![\zeta_X](https://s0.wp.com/latex.php?latex=%5Czeta_X&bg=ffffff&fg=333333&s=0&c=20201002&zoom=4.5) encodes how many solutions the equations have in each finite field.

The formula here looks weird at first sight, but it has lots of nice properties, and there are ways to understand why it is natural, e.g. [here](https://arxiv.org/abs/2502.01833). But beware: this is not yet the ‘completed’ zeta function, which is the one that obeys a functional equation.

 This entry was posted on Friday, December 25th, 2026 at 12:00 pm and is filed under [mathematics](https://johncarlosbaez.wordpress.com/category/mathematics/). You can follow any responses to this entry through the [RSS 2.0](https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/feed/) feed. You can [leave a response](https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/#respond), or [trackback](https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/trackback/) from your own site.

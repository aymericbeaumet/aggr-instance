---
title: The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q
link: https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture
source: hnrss-org
published: 2026-12-20T00:59:15Z
updated: 2026-12-20T00:59:15Z
first_seen: 2026-12-20T06:05:12.582775483Z
authors:
- aghuang
summary: 'https://github.com/openai/math/tree/82134501e62799757b9ca899... Comments URL: https://news.ycombinator.com/item?id=50972208 Points: 180 # Comments: 146'
content: extracted
html: 2026-12-20-the-rank-conjecture-of-birch-and-swinnerton-dyer-for.html
remote_preview:
  url: https://api.alphaxiv.org/open-graph/v1/paper/2612.birch-and-swinnerton-dyer-rank-conjecture.png?v=2
  alt: On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over Q
---

OpenAI presents a proof of the Birch and Swinnerton-Dyer conjecture, one of the seven [$1 million Millennium Prize Problems](https://www.claymath.org/millennium/) announced in 2000.

The conjecture dates back to 1958, when Bryan Birch and Peter Swinnerton-Dyer began [running experiments on an early computer at Cambridge](https://www.trin.cam.ac.uk/news/sir-peter-swinnerton-dyer-1927-2018/). They discovered a remarkable pattern. By counting solutions to an elliptic curve’s equation modulo different primes, they could predict how many independent rational solutions the curve had.

Elliptic curves are equations of the form $y^2 = x^3 + ax + b$. They have a curious geometric property. Draw a straight line through two rational points on the curve, and it will generally intersect the curve at a third rational point. Reflect that point across the horizontal axis and you get what mathematicians call the *sum* of the original two points.

![](https://blog-media.assets.alphaxiv.org/images/01a2910a-beb5-7a3e-b163-4f9ea75ce528/8403c2ca-5e84-4bbc-a1a4-f98744cfcd82.png)

By repeating this process, you can sometimes generate infinitely many rational solutions. In 1922, Louis Mordell proved that every rational solution on a given elliptic curve could be generated from a finite collection of starting points. The number of independent generators of infinite order is called the **rank**. Even knowing whether the rank is zero or positive tells you whether a curve has finitely or infinitely many rational solutions.

Birch and Swinnerton-Dyer conjectured that this rank could be read off from a mathematical object called the L-function, constructed from the prime-by-prime counts in their experiments. Specifically, the order to which this function vanishes at $s=1$ should equal the rank of the curve.

For decades, mathematicians couldn't even prove that the L-function was well-defined at $s=1$ for every elliptic curve over the rationals. That breakthrough came through Andrew Wiles’s work on Fermat’s Last Theorem in 1994 and its subsequent generalization in 2001. Wiles himself wrote the [official Millennium Prize statement](https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/) for the conjecture.

Work by Benedict Gross, Don Zagier and Victor Kolyvagin in the 1980s established the key results for analytic ranks zero and one. The general case remained open for nearly four decades.

OpenAI’s paper claims a proof for **all ranks**.

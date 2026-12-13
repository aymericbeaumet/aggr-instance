---
title: Hundreds of papers report randomly generated numbers as data
link: https://blacklight.science/posts/papers-report-rng-data
source: lobste-rs
published: 2026-12-11T23:37:49Z
updated: 2026-12-11T23:37:49Z
first_seen: 2026-12-13T01:28:32.543058621Z
authors:
- blacklight.science via evmar
labels:
- science
summary: Comments
content: extracted
html: 2026-12-11-hundreds-of-papers-report-randomly-generated-numbers-as-data.html
remote_preview:
  url: https://blacklight.science/posts/papers-report-rng-data/img/og.png
  alt: Hundreds of papers report randomly generated numbers as data, beside the first 15 draws of NumPy's random normal generator with seed 42.
---

In 500 published scientific papers, numbers presented as measured data match the outputs of random number generators.

We scanned the source data of over a million papers for sequences that common generators produce from common seeds. In each of the 500 presented here, the values are plotted or tabulated as data, and we found no statement in the paper or supplementary information that they were simulated. None have editorial notices or retractions listed on Crossref.

Some of these papers have been cited hundreds of times, and many were published in high impact journals like Nature.

Papers with randomly generated numbers presented as data, by journal

## How we found this

Computers can’t produce true randomness on their own. Instead, random number generators use formulas that turn an initial value, known as the seed, into a stream of unpredictable-looking numbers. The same seed always gives the same stream.

This is the pattern of NumPy’s random normal generator with seed 42:

The first 15 draws of `np.random.randn()` with seed 42

After a call to `np.random.seed(42)`, NumPy will always produce the same values in the same order.

![Published figure: oxygen uptake (VO2, litres per minute) in a 3000 m time trial for athletes 1 to 15, plotted as dots joined by a gray line, with a dotted line labelled Mean+SD 3.83113. The zigzag matches the seed-42 pattern above.](https://blacklight.science/posts/papers-report-rng-data/img/pone_0344573_fig1_vo2.png)\
Oxygen uptake in a 3000 m time trial for 15 athletes, from Figure 1 of [PLOS One (2026), doi:10.1371/journal.pone.0344573](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0344573#pone-0344573-g001). The deposited values ([Zenodo 17702665](https://doi.org/10.5281/zenodo.17702665)) are `3.58 + 0.25 * np.random.randn(15)` with seed 42.

For instance, the values in this figure purporting to show oxygen consumption by athletes are given by `VO2 = 3.58 + 0.25 * np.random.randn(15)`, to 14 decimal places. The chances of a match this strong occurring by chance are around 1 in 10200.

It’s rare for the pattern to be visible in a figure. Instead, most of our findings came from examining source data deposits.

Consider this panel from a 2021 Nature paper on how early embryos clear dying cells:

![Fig. 2h as published: a polar plot with rings at counts 5, 10 and 15, a blue actin-density band around the left edge, and orange wedges pointing right, between about minus 45 and plus 45 degrees.](https://blacklight.science/posts/papers-report-rng-data/img/s41586-021-03200-3_fig2h.svg)\
Fig. 2h of [Hoijman et al., Nature 590, 618–623 (2021)](https://doi.org/10.1038/s41586-021-03200-3). The orange wedges are a histogram of 78 “direction angles”: the directions in which dying cells moved, relative to the actin around them (blue). The paper cites them as evidence that actin-based “epithelial arms” push dying cells away. [Figure](https://www.nature.com/articles/s41586-021-03200-3/figures/2) · [Source Data](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-021-03200-3/MediaObjects/41586_2021_3200_MOESM19_ESM.xlsx) · [Recipe](https://blacklight.science/posts/papers-report-rng-data/recipes/Ns41586-021-03200-3/)

Looking at the data deposit, we find that the default MATLAB random normal generator gives the exact same values for all 78 angles, rounded to four decimal places:

z = randn(1236, 1); angles = round(30 \* z(1159:end), 4);

|    | F        | G        |
| -- | -------- | -------- |
| 3  | 11.8595  | 11.8595  |
| 4  | −26.1169 | −26.1169 |
| 5  | −14.9307 | −14.9307 |
| 6  | −3.2002  | −3.2002  |
| 7  | −20.6349 | −20.6349 |
| 8  | 9.9564   | 9.9564   |
| 9  | 70.9567  | 70.9567  |
| 10 | −14.4669 | −14.4669 |
| 11 | 19.4234  | 19.4234  |
| 12 | −31.0327 | −31.0327 |
| 13 | 40.1866  | 40.1866  |
| 14 | −29.0742 | −29.0742 |
| 15 | 6.2615   | 6.2615   |
| 16 | −18.5578 | −18.5578 |
| 17 | 15.3605  | 15.3605  |
| 18 | 0.3406   | 0.3406   |
| 19 | −1.3197  | −1.3197  |
| 20 | 88.4728  | 88.4728  |
| 21 | −18.9014 | −18.9014 |
| 22 | −1.4064  | −1.4064  |
| 23 | 80.4908  | 80.4908  |
| 24 | −34.4007 | −34.4007 |
| 25 | 16.5900  | 16.5900  |
| 26 | −32.2938 | −32.2938 |
| 27 | 30.9192  | 30.9192  |
| 28 | 9.8259   | 9.8259   |
| 29 | 19.5637  | 19.5637  |
| 30 | −8.3658  | −8.3658  |
| 31 | 7.3557   | 7.3557   |
| 32 | 44.1754  | 44.1754  |
| 33 | −68.2530 | −68.2530 |
| 34 | −48.9987 | −48.9987 |
| 35 | 12.4641  | 12.4641  |
| 36 | −19.6431 | −19.6431 |
| 37 | −8.8904  | −8.8904  |
| 38 | −44.9076 | −44.9076 |
| 39 | −27.1450 | −27.1450 |
| 40 | −12.1254 | −12.1254 |
| 41 | −21.7739 | −21.7739 |
| 42 | −25.9946 | −25.9946 |
| 43 | −12.6554 | −12.6554 |
| 44 | −28.2800 | −28.2800 |
| 45 | 40.2565  | 40.2565  |
| 46 | −29.6530 | −29.6530 |
| 47 | 54.5383  | 54.5383  |
| 48 | −11.2331 | −11.2331 |
| 49 | −43.5522 | −43.5522 |
| 50 | −18.5605 | −18.5605 |
| 51 | 28.0350  | 28.0350  |
| 52 | 31.6779  | 31.6779  |
| 53 | 4.8068   | 4.8068   |
| 54 | 8.6220   | 8.6220   |
| 55 | 18.9872  | 18.9872  |
| 56 | −43.7713 | −43.7713 |
| 57 | −17.4513 | −17.4513 |
| 58 | −54.9045 | −54.9045 |
| 59 | −13.4731 | −13.4731 |
| 60 | 28.4782  | 28.4782  |
| 61 | 21.5232  | 21.5232  |
| 62 | 68.6349  | 68.6349  |
| 63 | 5.0018   | 5.0018   |
| 64 | −64.6947 | −64.6947 |
| 65 | 50.6820  | 50.6820  |
| 66 | 38.4684  | 38.4684  |
| 67 | −17.4789 | −17.4789 |
| 68 | 6.6784   | 6.6784   |
| 69 | 23.3835  | 23.3835  |
| 70 | 11.5412  | 11.5412  |
| 71 | 20.8910  | 20.8910  |
| 72 | −3.3815  | −3.3815  |
| 73 | −1.1647  | −1.1647  |
| 74 | 2.6427   | 2.6427   |
| 75 | −23.6897 | −23.6897 |
| 76 | 42.6888  | 42.6888  |
| 77 | 0.1900   | 0.1900   |
| 78 | 20.5944  | 20.5944  |
| 79 | −25.6480 | −25.6480 |
| 80 | −32.2571 | −32.2571 |

We scanned over a million papers for numbers produced using the most common RNG algorithms and seeds. Most matches were legitimate: simulations described in the paper, jitter added by plotting software, imputation in proteomics. After setting those aside, we found thousands of examples of randomly generated numbers presented as real data.

|  |  |  |  |
|  |  |  |  |

[Download as CSV](https://blacklight.science/posts/papers-report-rng-data/data/seeded_in_paper.csv)

## This is the tip of the iceberg

The journals that appear most often in our list, such as Nature Communications, are the ones that require authors to publish the source data behind figures in a format that’s amenable to bulk access. We are confident that there are thousands of more papers with similar issues in other journals that we were unable to reach with our scans.

The scan also only catches a selection of common RNGs and fixed seeds. We estimate that the true percentage of empirical papers with random numbers presented as data is over 1%, and we’re working to close that detection gap.

## Where do we go from here?

With so many papers in question, it’s natural to wonder what the implications are for the reliability of science writ large. Notably, the proportion of papers we found with RNG data has doubled in the last year, likely the result of AI tools making data fabrication easier.

We believe that transparency is key to trustworthy science. The more details that are provided about a paper’s data and methodology, the more confident scientists can be in its correctness. Without public Source Data, many of these findings would be missed. Data that’s “available upon request” or locked behind paywalls isn’t enough.

Blacklight’s mission is to screen the scientific record for errors and inconsistencies. Our AI-powered tooling enables work previously done by science sleuths in their free time to be automated and massively scaled up. We’re constantly improving our analytical methods, and we plan to share more of our findings in the coming weeks.

We look forward to partnering with journals to ensure that issues get caught before publication, to make science more trustworthy for everyone. If you’re interested in working with us, please [get in touch](mailto:hello@blacklight.science).

* * *

We don’t know how these numbers came to be in each paper, and we make no claims about intent. Some may be placeholders that were never replaced, or simulations whose description was left out. But when a paper’s analysis was performed on data that was never measured, its conclusions need re-examination.

If we’ve got something wrong, please reach out at [hello@blacklight.science](mailto:hello@blacklight.science).

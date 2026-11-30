---
title: Sudoku's Hidden Rule
link: https://cyrusjavan.com/posts/solving-with-uniqueness/
source: hnrss-org
published: 2026-11-30T03:49:48Z
updated: 2026-11-30T03:49:48Z
first_seen: 2026-11-30T12:11:57.610287998Z
authors:
- multifasciatus
content: extracted
html: 2026-11-30-sudoku-s-hidden-rule.html
---

The sudoku folk are not one without controversy. There is an unstated rule that can push us to the solution of a puzzle without necessarily only using the stated basic sudoku rules. Some find the use of an unstated rule a bit distasteful or at least against the spirit of the solve.

Given I am just someone who likes to have something to do on my phone instead of consuming content. I like to use every advantage I can within reason while not robbing myself of the experience.

I’m talking about **uniqueness**. Deadly Patterns. Unique Rectangles. Universal Graves. The unstated rule that makes a sudoku “valid” \[0\]. **“This puzzle has exactly one solution.”**

There are solving techniques that arise from the assumption of validity, that to me do not muddle the solving experience and are very logically interesting to my brain.

## Unique Rectangles

The most common technique is a “unique rectangle” which is a form of “deadly pattern”. A “deadly pattern” is a pattern in the puzzle that would mean this puzzle has more than one solution. If we assume the puzzle is valid, then we can also assume that no deadly pattern can ever exist in the puzzle since it has one and only one solution.

Look at this snippet of a sudoku grid, in the four notated cells we will assume there are only two possible options for values in the cells, either a 2 or 3.

This arrangement is considered “deadly” because it allows for two different possible solutions.\
 Solution 1

Solution 2

Thus we know that this would never actually appear in a valid sudoku, if it does then our notation is probably wrong. However, what might appear is something like this.

In this case we have an almost deadly pattern, the only thing saving us is the possibility of a 1 in the top left. So, since we know we cannot have a deadly pattern we must use the 1.

## Bivalue Universal Graves

Let’s look at one more deadly pattern.

For example’s sake, let’s assume the rest of the grid is filled in correctly and these cells are the only ones left not filled in. We can see that every single open cell has exactly 2 possible options. This means that there are now exactly two solutions to the puzzle, for any given cell, pick an option and the rest of the puzzle will fill in. Pick the other option and you will get a different solution.

Since each cell has two possible values this is known as a Bivalue Universal Grave or BUG.

Thus, again like in the unique rectangle, since the puzzle we are solving is valid, we will never see this pattern. Instead we will see another almost deadly pattern.

The only difference here is that a single cell has three options instead of two, breaking us out of the bivalue grave. To avoid the BUG, we the value of the cell must equal the value that was we added to avoid the bug in this case a 3. There is a more logical deduction path to determine which of the three values is correct as well \[1\].

## Wrap It Up

I think the above techniques are very logically interesting and using them does not feel like it is taking anything away from my solving experience, so I use them whenever I can. I hope these may have been interesting to you as well. If you’d like to try applying these techniques and others try the iOS app “:) Sudoku +” by Enjoy Sudoku \[2\]. Choose the “Annoying” or “Devious” difficulty setting to see some of these techniques in action.

If you’d just like to have a good time watching someone solve clever sudoku puzzle, check out [Cracking the Cryptic](https://www.youtube.com/@CrackingTheCryptic) on YouTube.

## References

\[0\] That may seem obvious to you at first blush, a jigsaw puzzle usually has one solution, elementary school algebra problems have one solution, and using a box with the digits 1-9 seems like it would fit right into 5th grade. However, those of you with a little bit of combinatorics under your belt may also notice that the set of digits 1-9 repeated nine times and arranged into 81 cells could be many, many options. If we were just trying to fill the 81 cells with digits 1-9, ignoring the rules of sudoku ,there would be 9^81 options, ~10^77. If we get more precise and say we actually only have nine 1s, nine 2s etc at our disposal we have then 81!/(9!)^9 options, ~10^70. The setter of a sudoku puzzle, if they want a “valid” puzzle, must add enough starting digits so that that huge space of possible fills whittles down to exactly one valid solution.

\[1\] [sudokuwiki BUG Explainer](https://www.sudokuwiki.org/BUG)

\[2\] [EnjoySudoku.com](http://www.enjoysudoku.com/)

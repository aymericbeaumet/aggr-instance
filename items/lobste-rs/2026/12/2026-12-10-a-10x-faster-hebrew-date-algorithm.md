---
title: A 10x faster Hebrew Date algorithm
link: https://www.benjoffe.com/fast-hebrew-date
source: lobste-rs
published: 2026-12-10T21:14:46Z
updated: 2026-12-10T21:14:46Z
first_seen: 2026-12-11T17:58:19.438938184Z
authors:
- benjoffe.com by benjoffe
labels:
- c++
- performance
summary: Comments
content: extracted
html: 2026-12-10-a-10x-faster-hebrew-date-algorithm.html
remote_preview:
  url: https://www.benjoffe.com/manual-assets/fast-hebrew-socialthumb.png
---

## *Processing Hebrew Dates as fast as most Gregorian Date Algorithms*

11 December 2026

*See also: [Fast Easter](https://www.benjoffe.com/fast-easter). Coming soon: Fast Tabular Islamic & Persian Calendars.*

**Note: You do not need prior knowledge of the Hebrew Calendar to follow this article.**

The Hebrew calendar is the *hard mode* of calendar algorithms.\
It is much more complex than any algorithmic / non-observational calendar in general use today. As such, few have tried to optimise it, leaving a lot on the table.

To summarise its complexity:

- It has 6 possible year lengths.
- Years can have 12 or 13 months.
- Its pattern repeats after 689,472 years *(the western calendar repeats after only 400 years)*.
- It models the solar-year, the lunar-phase, and the mean-solar day with embedded constants.
- It specifies new-years-day based on the above *(which bounces around a lot)*, but sometimes delays the new year by 1-2 days to avoid religious dates falling on the wrong day of the week!

Most Hebrew date conversion algorithms are around *10-15 times* slower than equivalent Gregorian (Western) date algorithms (on throughput).

In this article, I will outline how I achieved the following seemingly impossible feat:

A rata-die *(day-count)* can be converted to a Hebrew *Year, Month and Day* **as fast as the *majority* of equivalent Gregorian *(Western)* date algorithms**, including faster than [Howard Hinnant's ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://howardhinnant.github.io/date_algorithms.html#civil_from_days) 2014 `civil_from_days` function;

- while staying 32-bit native throughout,
- providing accurate results over the **full** signed 32-bit range,
- branchlessly, and memory-free / no lookup tables.

Faster as measured in a scalar throughput loop on Apple M4 Pro Processor and AMD Ryzen 9 9950X3D Processor.

A reference C++ implementation is [available as open source software ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://github.com/benjoffe/fast-world-calendars/blob/main/hebrew/algorithms/benjoffe.hpp).\
Here's how it stacks up against existing Hebrew date libraries:

**Relative Speeds of Fastest Algorithms**As measured in a scalar throughput benchmark, **Apple M4 Pro, Clang 22.1.8**\
(smaller numbers = faster)\
These benchmark results show the results on the best-case platform. See the [benchmark section](https://www.benjoffe.com/fast-hebrew-date#benchmarks) for latency results and results on other platforms.

**HebCal/\
Hdate (Go)**

**48.1ns**

**ICU**

**39.1ns**

**Libhdate**

**29.6ns**

**Shapir**

**23.8ns**

**New Algo**

**2.36ns**

The new benchmark bar is so tiny I had to shrink the font-size in it. The new benchmark bar is so tiny it's easy to miss.\
Some of these existing Hebrew date libraries store partial results in RAM, to speed up subsequent computations.\
The benchmark shows the non-cached versions (the raw algorithmic speed).\
The new algorithm (uncached) has higher throughput than those cached versions.

Given the scale, it starts to make sense to compare it to the simpler fast-Gregorian date functions:

Apple M4 Pro AMD Ryzen 9 9950X3D

**Relative Speeds of Fastest 32-Bit Gregorian and Hebrew Algorithms**As measured in a scalar loop benchmark, Apple M4 Pro, Clang 22.1.8\
(smaller numbers = faster) See [benchmark section](https://www.benjoffe.com/fast-hebrew-date#benchmarks).

**Hatcher\
(Gregorian)***(1985)*

**3.12ns** Range: 25%

**Fliegel &\
Van Flandern\
(Gregorian)***(1968)*

**3.09ns** Range: 25%

**Hinnant\
(Gregorian)***(2014)*

**2.77ns** Range: 99.9%

**Open JDK\
(Gregorian)***(2014)*

**2.61ns** Range: 100%

**New Algo\
(Hebrew)***(2026)*

**2.36ns** Range: 100%

**Baum\
(Gregorian)***(1998)*

**1.90ns** Range: 0.5%

**Boost\
(Gregorian)***(2002)*

**1.68ns** Range: 25%

**Neri-\
Schneider\
(Gregorian)***(2021)*

**1.18ns** Range: 25%

Apple M4 Pro AMD Ryzen 9 9950X3D

**Relative Speeds of Fastest 32-Bit Gregorian and Hebrew Algorithms**As measured in a scalar loop benchmark, AMD Ryzen 9 9950X3D, Clang 20.1.2\
(smaller numbers = faster) See [benchmark section](https://www.benjoffe.com/fast-hebrew-date#benchmarks).

**Fliegel &\
Van Flandern\
(Gregorian)***(1968)*

**4.68ns** Range: 25%

**Open JDK\
(Gregorian)***(2014)*

**4.15ns** Range: 100%

**Hatcher\
(Gregorian)***(1985)*

**4.07ns** Range: 25%

**Hinnant\
(Gregorian)***(2014)*

**3.80ns** Range: 99.9%

**New Algo\
(Hebrew)***(2026)*

**3.61ns** Range: 100%

**Baum\
(Gregorian)***(1998)*

**3.17ns** Range: 0.5%

**Boost\
(Gregorian)***(2002)*

**2.20ns** Range: 25%

**Neri-\
Schneider\
(Gregorian)***(2021)*

**1.47ns** Range: 25%

Hinnant's `civil_from_days` function is singled out as it was something of a standard for Gregorian date calculation as recently as only a few years ago, used by most C++ standard libraries. Beating it for Hebrew dates was something I never expected would be possible. We will end up using a special magic trick that utilises more hardware features than usual in order to achieve this goal, so you'll need to decide for yourself if the comparison is fair!

The calendar is so complex that it's easy to get wrong; and the majority of consumer devices around the world are right now running a buggy version of it! This is due to two bugs in the ICU library, which implements calendar localisation and is used by all major browsers (Google Chrome, Firefox, Safari, Microsoft Edge), as well as MacOS, Android, iPhone etc. The bugs manifest only for dates over 80,000 years in the future, and for negative years *(see the two tabs below)*, but nonetheless the library was documented as being accurate over ±5 million years.

These bugs are [now fixed in ICU ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://github.com/unicode-org/icu/commit/5267bb57783a55dea0e4d35551c76740cb62c9ee), and included in version 79.1, released 22 Oct 2026, but it takes time for these fixes to propagate.

Bug #1: 27-day month Bug #2: Broken negative years

Bug #1: 27-day month Bug #2: Broken negative years

A year ago I knew next to nothing about this calendar, and I suspect it's new to most of my readers.\
As such, I will make this easy to follow for a newcomer, by explaining what is being solved at each step.

I will demonstrate how the new algorithm works by showing how I actually developed it in the first place: applying tricks one-by-one to a reference algorithm (ICU). At each step, I will show the range, and the speed gain that was achieved by the new technique.\
By the end, every line of code will be replaced.

- [Brief overview of the Hebrew Year](https://www.benjoffe.com/fast-hebrew-date#overview)
- [Step 1: Day of Year & Year-Length ➜ Month / Day](https://www.benjoffe.com/fast-hebrew-date#doy)
- [Step 2: Year Determination](https://www.benjoffe.com/fast-hebrew-date#year)
- [Step 3: `year_start()`: Year ➜ *Rata-Die* (Unix day count)](https://www.benjoffe.com/fast-hebrew-date#year-start)
- [Step 4: Making `year_start()` 32-bit](https://www.benjoffe.com/fast-hebrew-date#narrow-32)
- [Step 5: Wide-range 32-bit `year_start()`](https://www.benjoffe.com/fast-hebrew-date#wide-32)
- [Step 6: Further Micro Optimisations](https://www.benjoffe.com/fast-hebrew-date#micro)
- [Step 7: The Magic Step](https://www.benjoffe.com/fast-hebrew-date#magic)
- [Step 8: Making it 100% range](https://www.benjoffe.com/fast-hebrew-date#full-range)
- Outro:
  - [Binary Size](https://www.benjoffe.com/fast-hebrew-date#binary-size)
  - [Next Time](https://www.benjoffe.com/fast-hebrew-date#next-time)
  - [Benchmarks](https://www.benjoffe.com/fast-hebrew-date#benchmarks)

The vast majority of this was solved manually. I will point out the one place where LLM tools were used.

## Brief overview of the Hebrew Year [Deep link](https://www.benjoffe.com/fast-hebrew-date#overview)

The Hebrew year upon first glance might appear quite ugly. Each month is either 29 or 30 days, and it can take on six different possible variants.

*Three variants in "standard" years:*

Tishrei Chesh Kislev... Shevat Adar Nisan............ Elul

- 353:
- *M1***30**
- *M2***29**
- *M3***29**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**
- "Deficient" Year

- 354:
- *M1***30**
- *M2***29**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**
- "Standard" Year

- 355:
- *M1***30**
- *M2***30**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**
- "Complete" Year

*...and three variants in "leap" years:*

Tishrei Chesh Kislev... Shevat Adar 0 Adar Nisan............ Elul

- 383:
- *M1***30**
- *M2***29**
- *M3***29**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**
- "Deficient" Year

- 384:
- *M1***30**
- *M2***29**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**
- "Standard" Year

- 385:
- *M1***30**
- *M2***30**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**
- "Complete" Year

Note that throughout this article, I am calling the leap-month "Adar 0". In reality, this is called "Adar I" and the subsequent (real) "Adar" is aliased as "Adar II". This is needlessly complex, so I am instead adopting leap-month "Adar 0", and the convention that "Adar" never changes its name.

Given the patterns above, it's not too surprising that most Hebrew calendar implementations I've come across use arrays or loops with functions and if-statements to determine the month/day from day-of-year. There's a little bit of regularity in the 2nd half, but the first half looks like a complete mess.

Later on I will show what *triggers* these different year types, but to begin with we'll look at how to work *within* a year.

Before diving into that, it's helpful to see the general approach that most Hebrew date libraries use to convert a rata-die to a date.\
It is the same approach outlined in *Calendrical Calculations*, the algorithms are often used as the reference.

(pinch to zoom)

The thing that should stand out is that this is a completely generic approach to date determination. Nearly all calendars can be handled this way. The new algorithm will be more bespoke, tuned to the coincidences of the calendar design itself.

## Step 1: Day of Year & Year-Length ➜ Month / Day [Deep link](https://www.benjoffe.com/fast-hebrew-date#doy)

Starting with what appears to me as the most surprising result, we can compress all six types of years into a simple five-line formula:

Given:   `***len*** = *year-length*, and ***doy*** = *day-of-year* [0‥len−1]`   —   Then:

1. ```
       k = doy < 88 ? 239 : 187          // Dual segments
   ```

2. ```
       p = (len * k) % 256               // Phase-offset
   ```

3. ```
       n = doy * 2218 + 62048 + p * 32   // Dynamic "EAF"
   ```

4. ```
   month = n / 65536                     // High 16-bits
   ```

5. ```
     day = (n % 65536) / 2218 + 1        // Low 16-bits, scaled 1..30
   ```

*Note: operations that are "free" on x86 processors are shown in green, while expensive operations (non power-of-2 multiplications and divisions) are shown in red.*

I will explain what is going on here, by first demonstrating how the simplest of the Hebrew years could be modelled (the 354-day year):

Tishrei Chesh Kislev... Shevat Adar Nisan............ Elul

- 354:
- *M1***30**
- *M2***29**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**
- "Standard" Year

Since this year just alternates 30-29-30-29..., it can be calculated via the following:

**Simple algorithm for 354-day years:**

1. ```
       n = doy * 2 + 59
   ```

2. ```
   month = n / 59
   ```

3. ```
     day = (n % 59) / 2 + 1
   ```

i.e. we are using an integer ratio of `59/2` to produce the 29.5-day average month length.

The addition of 59 to calculate `n` is referred to as a *phase-offset* of 29.5 days. It allows:

- the month-count to begin at 1 instead of 0; and-
- importantly, it is tuned to start the series with a first month of 30-days instead of 29-days.

This formula works, and is much faster than a while-loop; but it can be even faster by using the ["EAF" technique ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://onlinelibrary.wiley.com/doi/full/10.1002/spe.3172) introduced by Neri-Schneider. This technique uses the high and low bits of `*n*` in a similar fashion to Lemire's [fast remainder ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://arxiv.org/pdf/1902.01961) technique. We raise the scale of our divisor (`59`) to be a power-of-2, and in particular: `216 = 65536`. This divisor is a good choice as x86 processors can usually extract the low 16-bits of a register for free, or faster than usual *(due largely to historical backwards-compatibility support for 16-bit software)*.

**Faster algorithm for 354-day years:**

1. ```
       n = doy * 2218 + (65536 + 1109)    // Add 1 month and 1/2 a day for rounding purposes
   ```

2. ```
   month = n / 65536
   ```

3. ```
     day = (n % 65536) / 2218 + 1
   ```

The step-size of `2218` is selected from the possible choices of `2217-2220`. We will see later why I chose this specific number.\
The phase offset of `65536 + 1109` adds one month and half-a-day, for the same reason as before *(start in Month 1 with 30-days)*.

Our ratio is slightly higher than needed for this particular year-length: `65536 / 2218 = 29.547...`\
The reason to slightly exceed 29.5 is that this will eventually produce a 30-day month *pair*. This occurs after the 12 months of our year, so it doesn't interfere for this standard year, but we will exploit that for the 2nd easiest year to model, the standard "leap year":

Tishrei Chesh Kislev... Shevat Adar 0 Adar Nisan............ Elul

- 384:
- *M1***30**
- *M2***29**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**
- "Standard" Year

Notice that **months 5 and 6** are a **double-30** month-pair.

By decreasing our phase-offset slightly, we can bring the double-30 month pair early:

**Algorithm for 384-day years:**

1. ```
       n = doy * 2218 + (65536 + 600)
   ```

2. ```
   month = n / 65536
   ```

3. ```
     day = (n % 65536) / 2218 + 1
   ```

Notice the constant `600` has been used in the phase-offset.\
From trial-and-error, any constant in the range `[420‥629]` will result in the double-30 appearing in the right place.

So, there we go, two of the six possible year lengths have now been modelled independently.\
Now begins the tricky part. The remaining four year-types each have **triple** month sets:

Years of length 353 and 383 (referred to as "deficient" years), have a **triple-29** month-set (months 2,3,4):

- 353:
- *M1***30**
- *M2***29**
- *M3***29**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**
- "Deficient" Year

- 383:
- *M1***30**
- *M2***29**
- *M3***29**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**
- "Deficient" Year

Years of length 355 and 385 (referred to as "complete" years), have a **triple-30** month-set (months 1,2,3):

- 355:
- *M1***30**
- *M2***30**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**
- "Complete" Year

- 385:
- *M1***30**
- *M2***30**
- *M3***30**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**
- "Complete" Year

There is no way to model such triple-months using a step-function which otherwise mostly produces alternating 29-30 months. Worse yet, there's not even any way to model a *double*-29 month pair using a step function if we also need to support double-30 pairs elsewhere.

The Shapir algorithm solved this by using a variable divisor in the first part of the year. This works, but a variable divisor has the drawback of triggering an expensive `idiv` assembly operation (or requires fiddly and slow workarounds). For max speed, we are going to try find a way to maintain the same divisor throughout.

We will now circle back to the first line of the overall algorithm:

1. ```
   k = doy < 88 ? 239 : 187    // Dual segments
   ```

As you might infer from the above, it turns out that if we split *all* years into two segments, we return to a world where everything can be modelled with step functions. There is only one splice point that provides this opportunity, being the following two segments:

- Segment 1:  Days `[0‥87]`
- Segment 2:  Days `[88‥len−1]`

Note that despite the "branching logic" here, this is a fast *branchless computation*, as it can compile to a single-cycle `CMOV` assembly instruction, and does not suffer from the slowdown of branch misprediction that comes with `if` statements.

We will first inspect ***Segment 1***, days `[0‥87]` (the first 88 days):

Tishrei Chesh Kislev

- 353 or 383
- *M1***30**
- *M2***29**
- *M3*\***29**
- \*we model Month–3 as 30–days long, but it is truncated correctly to 29 by the segment.

- 354 or 384
- *M1***30**
- *M2***29**
- *M3*\***30**
- \*only 29 of 30 days of Month–3 fit in the segment. The last day appears in Segment 2.

- 355 or 385
- *M1***30**
- *M2***30**
- *M3*\***30**
- \*we model Month–3 as 29–days long, but only 28 fit. The remaining two days appear in Segment 2.

*Note: leap years (length: 383, 384, 385), are identical to non-leap-years over the first 88 days, so we combine them in the visualisation above.*

Months are shaded with a striped background in cases where our EAF will model the month as a different length than it really is. The false modelling of the month lengths works due to how they interact with the spliced year.

Interestingly, the nature of the truncation to 88 days has a different effect on each of these year-types, but they all work correctly in their own way. The comments beside each row provide a brief summary of the effect.

Since these all have alternating 30-29 pairs, with the exception of a sole double-30, our EAF ratio of `2218 / 65536` can be used for each of these, just with different phase-offsets.

We will now move on to ***Segment 2***, days `[88‥len−1]`:

- 353
- M3\
  fully skipped
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**

- 354
- *M3***Day 30 Only**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**

- 355
- *M3***Days 29 & 30**
- *M4***29**
- *M5***30**
- *M6***29**
- *M7***30**
- *M8***29**
- *M9***30**
- *M10***29**
- *M11***30**
- *M12***29**

- 383
- M3\
  fully skipped
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**

- 384
- *M3***Day 30 Only**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**

- 385
- *M3***Days 29 & 30**
- *M4***29**
- *M5***30**
- *M6***30**
- *M7***29**
- *M8***30**
- *M9***29**
- *M10***30**
- *M11***29**
- *M12***30**
- *M13***29**

As can be seen above, these segments of days are devoid of any triple-30 or double-29 month sets, and only ever have a single double-30 pair. This fits perfectly into our EAF model.

Splicing the year at 88 days was critical to achieving this, as it means Month-3 is fully skipped in Segment 2 in years where it is 29-days long. If we were to splice at any other point instead, either Segment 1 or Segment 2 would have a double-29 pair, which cannot be modelled in conjunction with double-30 pairs with a single EAF.

### The Phase Offsets

Given our segments, using trial and error, we can identify the range of phase-offsets that work for all 12 cases, shown in the table below:

| Year length | Segment 1 `(p)` | Segment 2 `(p)` |
| ----------- | --------------- | --------------- |
| 210 ‥ 1213  | 3268 ‥ 3641     |                 |
| 210 ‥ 1213  | 1050 ‥ 1423     |                 |
|  0 ‥ 209    | -1168 ‥ -795    |                 |
| 210 ‥ 1213  | 2638 ‥ 2847     |                 |
| 210 ‥ 1213  | 420 ‥ 629       |                 |
|  0 ‥ 209    | -1798 ‥ -1589   |                 |

We could use an array lookup to map the year-length to an acceptable phase offset, however that requires hardcoding 12 magic numbers, usage of L1 cache (which has flow-on performance effects), larger code, inconsistent execution time depending on cache state, and is barely faster than the alternative.

Notice in both columns that there is a general downwards trend, with a discontinuity at the mid-point, precisely where the year-length also jumps by 28.

For example, suitable values could be:

- Segment 1: `1000,  500,     0`  ~  `1000, 500,     0`.
- Segment 2: `3400, 1200, -1000`  ~  `2800, 600, -1600`.

This suggests that a linear equation with wraparound logic could produce suitable values.\
This is where we can finally get to line-2. The overall phase offset is calculated in the steps highlighted in yellow below:

1. ```
       k = doy < 88 ? 239 : 187          // Dual segments
   ```

2. ```
       p = (len * k) % 256               // Phase-offset
   ```

3. ```
       n = doy * 2218 + 62048 + p * 32   // Dynamic "EAF"
   ```

Note that line-3 includes an addition of `62048`. This is less than our previous examples of `65536` in order to allow the `p` to be a positive value in all cases. Any value here from `62048` to `62059` will work.

The table below shows the resulting calculation for each year-length and segment, which you can verify falls within the acceptable range from the previous table.

| Year length `len` | Segment 1 `k = 239` | Segment 2 `k = 187` |
| ----------------- | ------------------- | ------------------- |
| 1088              | 3520                |                     |
| 544               | 1312                |                     |
| 0                 | -896                |                     |
| 1152              | 2816                |                     |
| 608               | 608                 |                     |
| 64                | -1600               |                     |

So, how are positive-value multipliers producing a downward-trending progression?\
The answer lies in the modular arithmetic:

- `(len * 239) MOD 256` is the same as `(len * **-17**) FLOOR_MOD 256`
- `(len * 187) MOD 256` is the same as `(len * **-69**) FLOOR_MOD 256`

This could have probably been derived by hand, but I'm lazy. The solution was found by writing a script to iterate over a series of candidates, and was selected for its terseness. I noted earlier that the *"step-size of `2218` is selected from a number of workable candidates."* The reason can now be explained. I have found that`2217` to `2220` all work in principle, however only `2217` and `2218` work with a solution of this simplicity, and the *even* number was chosen for aesthetic reasons.

It is worth noting that we could eliminate the `* 32` operation by scaling up the values of `k`and the `% 256` by a multiple of `32`. While this is technically fewer written steps, it results in larger constants, and is not any faster on mainstream computers because:

1. on x86: the `% 256` operation is "free" (low byte accessor), whereas the alternative of `% 8192` is not free.
2. on ARM: the `% 256` operation is merged by the compiler with `* 32` in single`UBFIZ` assembly instruction (combined bit-mask with shift).

You might be wondering why line-3 has a `+` operation highlighted in green, implying it is "free" on x86 processors. This is because of the x86 `LEA` assembly instruction, which is capable of summing two register values and a 3rd immediate constant in one instruction. Whether the compiler chooses to use this is another matter.

The last two lines have been explained previously, simply mapping the value of `n` to `month` / `day` using the Neri-Schneider technique of accessing the low and high bits of the EAF:

1. ```
   month = n / 65536                     // High 16-bits
   ```

2. ```
     day = (n % 65536) / 2218 + 1        // Low 16-bits, scaled 1..30
   ```

So, that's it. That's how this simple innocent looking function can handle so much complexity.

30ns

(↓ 9.1ns)

32-bit native? **No**

Optimisation Progress

**9.1ns** saved via\
Month/day step functions ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

Note: the progress box states that the algorithm is not yet 32-bit native, and not full-range, due to our base implementation building on the ICU library, which uses 64‑bit math, and overflows near the boundary.

This chops nearly a quarter off the overall processing time, but we have a long way to go...

## Step 2: Year Determination [Deep link](https://www.benjoffe.com/fast-hebrew-date#year)

Hebrew years are **highly irregular in *day count***.\
This makes it very difficult to know which year an arbitrary date falls in.

The design of the Hebrew calendar defines a complex process for converting a given `year` to a specific `year-start-rata-die`. This function will be covered in the next section, but for now we'll treat it a bit like a black box called `*year_start*`.

It includes all sorts of adjustments based on what weekday that natural year would begin, the time-of-day of a modelled full-moon, etc. It occupies a large portion of the overall algorithm runtime.

We can see the actual yearly starting-positions in practice, beginning in the year `"1"` of the Hebrew calendar in the scrollable box below.

The horizontal positions of the dates are aligned to the true solar offset. If this were the Gregorian calendar, it would form a nice neat rectangle, as that is a solar calendar. Since the Hebrew calendar is lunisolar, it jumps around a lot:

Year 1\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 2\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 3\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 4\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 5\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 6\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 7\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 8\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 9\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 10\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 11\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 12\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 13\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 14\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 15\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 16\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 17\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 18\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 19\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 20\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 21\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 22\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 23\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 24\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 25\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 26\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 27\
(384)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 28\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 29\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 30\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 31\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 32\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 33\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 34\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 35\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 36\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 37\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 38\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 39\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 40\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 41\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 42\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 43\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 44\
(384)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 45\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 46\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 47\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 48\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 49\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 50\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 51\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 52\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 53\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 54\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 55\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 56\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 57\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 58\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 59\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 60\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 61\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 62\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 63\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 64\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 65\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 66\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 67\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 68\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 69\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 70\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 71\
(384)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 72\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 73\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 74\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 75\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 76\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 77\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 78\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 79\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 80\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 81\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 82\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 83\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 84\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 85\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 86\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 87\
(385)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 88\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 89\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 90\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 91\
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 92\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 93\
(383)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 94\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 95\
(384)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 96\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 97\
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 98\
(384)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 99\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Year 100\
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

Note: the orange and purple up/down arrows indicate months that are shorter or longer than their standard version.

Due to the unpredictability of the year boundaries, most algorithms estimate the year using a linear approximation, followed by checking the neighbouring years for a match using a while-loop, starting with `estimated_year − 1`, and ending in `estimated_year + 1` (or vice-versa).\
Since `estimated_year ± 1` is only the correct choice less than 10% of the time, in most cases the loop ends on the 2nd iteration.

**Traditional algorithm (slow)**

1.  ```
    year  = rata_die * 98496 FLOOR_DIV 35975351 + 2  // First guess (0-2 years over-estimated)
    ```

2.  ```
    start = year_start(year)                         // Year Start
    ```

3.  ```
    end   = year_start(year + 1)                     // Year End
    ```

4.  ```
    doy   = rata_die - start                         // Day of Year
    ```

5.
6.  ```
    while (doy < 0) {
    ```

7.  ```
        year--                        // Costly loop, testing up to 3 years
    ```

8.  ```
        end = start                   // causing year_start() to be called
    ```

9.  ```
        start = year_start(year)      // up to 4 times in total.
    ```

10. ```
        doy = rata_die - start
    ```

11. ```
    }
    ```

12.
13. ```
    len = end - start
    ```

14.
15. ```
    // Continues on to calculate month and day...
    ```

The new approach is much simpler; we call `year_start` only twice each time: once to get the start of an estimated year, and another time to obtain that year-length. Cases where we estimate the year wrong are handled automatically without any branching or extra function calls.

**Calculate Year / Month / DayGiven:  `***rd*** = *Unix day count*` \
Return:  Hebrew `***year, month, day***`:**

1.  ```
    i32 days = rd - HEBREW_EPOCH
    ```

2.
3.  ```
    // Estimated year: correct, or undershot by 1 (never overshoots).
    ```

4.  ```
    // Only up to the first 59 days of any year are allowed to undershoot.
    ```

5.  ```
    i32 est_year = (i64) (days + 347) * D_TO_YEAR >> 40
    ```

6.
7.  ```
    // The below two function calls are independent and can overlap:
    ```

8.  ```
    i32 start0 = year_start(est_year)      // Start of year: est_year
    ```

9.  ```
    i32 start1 = year_start(est_year + 1)  // Start of year: est_year + 1
    ```

10.
11. ```
    // Check if we underestimated the year.
    ```

12. ```
    bool under = days >= start1                // If we underestimated, then len won't be correct;
    ```

13. ```
    u32 len = start1 - start0                  // but that's okay: the first 59-days of the next year
    ```

14. ```
    u32 doy = days - (under ? start1 : start0)  // are always the same, so we can guess the length there.
    ```

15.
16. ```
    u32 [month, day] = getMonthDay(doy, len)  // Logic described earlier.
    ```

17.
18. ```
    i32 year = est_year + under
    ```

*Although we call `year_start()` twice, we will later show why this can be as fast as calling it once.*

It would be exceptionally complicated to perfectly guess the year from a single function call for a given date, and I believe any attempt to do so will be slower. Instead, we use a carefully designed approximation which guarantees that we *never overestimate* the year, instead we get it correct around 90% of the time, with some small number of dates overflowing to the next year *(year underestimated)*.

All years are identical for the first 59 days: the first month is always 30 days, and the next month has *at least* 29 days. That means if we underestimated the year, we can call `getMonthDay()` with an invalid value of `len` (year length), so long as `doy < 59`.

The scrollable list below shows the months that land within that estimated year using our approach.\
Date ranges highlighted in red indicate those dates in which the estimated year is not correct.\
You can use the tabs at the top to see how this compares to the traditional approach, which can either underestimate *or* overestimate.

New Algorithm *(Intentional Undershoot)* Traditional *(Overshoot & Undershoot)*

Yr 1 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 2 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 3 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 4 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 5 \
(355)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 6 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 7 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 8 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 9 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 10 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 11 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 12 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 13 \
(354)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 14 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 15 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 16 \
(354)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 17 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 18 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 19 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 20 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 21 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 22 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 23 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 24 \
(354)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 25 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 26 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 27 \
(384)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 28 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 29 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 30 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 31 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 32 \
(355)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 33 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 34 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 35 \
(353)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 36 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 37 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 38 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 39 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 40 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 41 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 42 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 43 \
(355)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 44 \
(384)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 45 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 46 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 47 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 48 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 49 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 50 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 51 \
(354)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 52 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 53 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 54 \
(354)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 55 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 56 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 57 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 58 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 59 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 60 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 61 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 62 \
(353)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 63 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 64 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 65 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 66 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 67 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 68 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 69 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 70 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 71 \
(384)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 72 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 73 \
(355)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 74 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 75 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 76 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 77 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 78 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 79 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 80 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 81 \
(354)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 82 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 83 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 84 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 85 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 86 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 87 \
(385)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 88 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 89 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 90 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 91 \
(354)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 92 \
(355)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 93 \
(383)

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 94 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 95 \
(384)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 96 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 97 \
(353)

*Tishri* **30**

*Heshvan* **29**

*Kislev* **29** ↓

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

Yr 98 \
(384)

*Heshvan* **29**

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar 0* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

Yr 99 \
(355)

*Tishri* **30**

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **30** ↑

Yr 100 \
(355)

*Heshvan* **30** ↑

*Kislev* **30**

*Tevet* **29**

*Shevat* **30**

*Adar* **29**

*Nisan* **30**

*Iyar* **29**

*Sivan* **30**

*Tamuz* **29**

*Av* **30**

*Elul* **29**

*Tishri* **30**

*Heshvan* **29**

The year estimate uses a fixed-point multiplier derived from the calendar's constants:

**Year estimate**

1. ```
   // Constants below are from the Hebrew Calendar specification.
   ```

2. ```
   // 235 moons per 19 years. Average moon is 29 + (12 * 1080 + 793) / 25920 days.
   ```

3. ```
   constexpr u32 YEAR_NUM = 235 * (29 * 25920 + 12 * 1080 + 793)
   ```

4. ```
   constexpr u32 YEAR_DEN = 19 * 25920
   ```

5. ```
   constexpr u32 D_TO_YEAR = ((u64) YEAR_DEN << 40) / YEAR_NUM + 1 // 3010324967
   ```

6.
7. ```
   // Add roughly one year, due to Hebrew day 0 being in year 1.
   ```

8. ```
   // Workable offsets: 333..361; mid-point chosen.
   ```

9. ```
   i32 est_year = (i64) (days + 347) * D_TO_YEAR >> 40
   ```

16ns

(↓ 14ns)

32-bit native? **No**

Optimisation Progress

**14ns** saved via\
Year estimation ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

## Step 3: `**year_start()**`:   Year ➜ *Rata-Die* (Unix day count) [Deep link](https://www.benjoffe.com/fast-hebrew-date#year-start)

The backbone of the Hebrew calendar is the function which determines when the new year begins. It is also the ugliest, and includes all the solar, lunar, and religious rules.

Once this function locks in the start of the year, it is then used for calculating the length of the year:\
`len = year_start(*est_year* + 1) - year_start(*est_year*)`\
...which in turn feeds into our previous algorithm, so it's pretty important.

I will describe the rules at a high level.\
I won't bore you with the specifics, like where was the modelled moon in the epoch Year 1, etc. The code will technically document that.

**1\. The Metonic Cycle**\
Years have 12 or 13 months depending on the 19-year cycle containing 235 moons, as outlined earlier.

**2\. The Chalakim cycle**\
The number of Solar years and Lunar months that have elapsed tells us nothing of how many days have elapsed.\
The calendar has built-in constants to approximate this, producing a mean month-length of `765433 / 25920 = 29.53059...` days.\
The denominator comes from the ancient Babylonian astronomical system of dividing the sky into `360 * 72 = 25920` units.\
In modern times, this number has been retro-fitted to the 24-hour system as: `24 * 1080 = 25920`.

**3\. The weekday cycle**\
Finally, the year is often delayed for religious reasons:

- If a year would begin on Wednesday, Friday, or Sunday, delay by `1 day`.
- If a year would begin on Monday, last year was *leap* and the modelled new moon is in a late position, delay by `1 day`.
- If a year would begin on Tuesday, this year is *not leap* and the modelled new moon is in a late position, delay by `2 days`.

Traditionally, there's a 4th rule, that says if the first day of the year's modelled new moon occurs after noon, delay by `1 day`, however this one is often absorbed by just modelling the moon offset by 6 hours, so can be given for free.

The last two points above are specifically designed to make 356-day and 382-day years impossible.\
I am defining these things very loosely, as others have written at length about them. My goal is to just make the math run fast.

* * *

With all that out of the way, the easiest way to demonstrate the new algorithm (on the left) and what it's doing is by comparing it directly to the old algorithm (right).

Given:   `***year*** = *Hebrew calendar year*`   —   Then:

**New Fast Algorithm (Simple 64-bit version)**

1.  ```
    const u32 CYCLES = 9
    ```

2.  ```
    const u32 CYCLE_Y = 689472
    ```

3.  ```
    const u32 CYCLE_D = 251827457
    ```

4.  ```
    const u32 SHIFT_M = 1887378 + CYCLE_Y * CYCLES * 235
    ```

5.  ```
    const u32 SHIFT_D = 2933804 + CYCLE_D * CYCLES
    ```

6.
7.  ```
    // Metonic cycle:
    ```

8.  ```
    u32 m   = year * 235 + SHIFT_M
    ```

9.  ```
    u32 mon = m / 19
    ```

10. ```
    u32 m_r = m % 19
    ```

11.
12. ```
    // Chalakim cycle:
    ```

13. ```
    u64 d   = u64(mon) * 765433
    ```

14. ```
    u32 day = d / 25920
    ```

15. ```
    u32 d_r = d % 25920
    ```

16.
17. ```
    // Weekday cycle (Mon..Sun -> 0..6):
    ```

18. ```
    u32 weekday = day % 7
    ```

19.
20. ```
    // Lunar logic (always check, branchless):
    ```

21. ```
    u32 mon_bump = (m_r < 7  && d_r >= 23269)
    ```

22. ```
    u32 tue_bump = (m_r < 12 && d_r >= 16404) * 2
    ```

23.
24. ```
    // Shift by weekday or lunar logic:
    ```

25. ```
    u32 wkd_bump = 1 - (weekday % 2)
    ```

26. ```
    u32 mol_bump = weekday ? tue_bump : mon_bump
    ```

27. ```
    u32 bump = weekday > 1 ? wkd_bump : mol_bump
    ```

28.
29. ```
    return day - SHIFT_D + bump;
    ```

**Traditional (slow) year-start algorithm**

1.  ```
    // Helper function:
    ```

2.  ```
    function is_leap(year) {
    ```

3.  ```
        i64 x = ((i64) year * 12 + 17) % 19
    ```

4.  ```
        return (x + 19) % 19 >= 12
    ```

5.  ```
    }
    ```

6.
7.  ```
    // Metonic cycle:
    ```

8.  ```
    i64 months  = (235 * year - 234) FLOOR_DIV 19
    ```

9.  ```
    i64 frac    = months * 13753 + 12084
    ```

10.
11. ```
    // Chalakim cycle:
    ```

12. ```
    i64 day     = months * 29 + (frac FLOOR_DIV 25920)
    ```

13. ```
    i32 fracX   = frac FLOOR_MOD 25920
    ```

14.
15. ```
    // Weekday cycle (Mon..Sun -> 0..6):
    ```

16. ```
    i32 w = day FLOOR_MOD 7
    ```

17.
18. ```
    // Weekday logic:
    ```

19. ```
    if (w == 2 || w == 4 || w == 6)
    ```

20. ```
       day++
    ```

21. ```
    // Lunar logic:
    ```

22. ```
    else if (w == 0 && fracX >= 23269 && is_leap(year - 1))
    ```

23. ```
       day++
    ```

24. ```
    else if (w == 1 && fracX >= 16404 && !is_leap(year))
    ```

25. ```
       day += 2
    ```

26.
27. ```
    year_start = day
    ```

**Optimisation 1 - Unsigned integers**\
Note that `FLOOR_DIV` and `FLOOR_MOD` are variants of `/` and `%` which divide towards `-∞` instead of the usual default of divide towards `0`.\
Your favourite language may or may not include such functions built-in, but whether you have to implement it yourself, or leave it to the compiler, these are always *much slower* than operating on positive integers only.

For more on this, you can read my previous blog post about the [fastest floor division algorithms](https://www.benjoffe.com/fast-floordiv).

The way we will avoid these slow operations is by adding an additive constant at the beginning to shift the input range into positive values, and subtracting a balanced value from the return value. Since the calendar repeats every `689,472` years, we will be adding a multiple of this amount.

**Optimisation 2 - Constant Folding**\
You'll notice that the constants which push the input to the positive domain do more than just add a multiple of `689,472` years.\
It first rolls back to the Hebrew Year `-8031` before adding such multiples. That is because that year contains a month that begins on a Monday with `d_r = 0`, which simplifies the algebraic steps in the *"Chalakim cycle"* calculation.

**Optimisation 3 - Removing the** `**isLeap()**` **function**\
Most Hebrew date libraries call a function `isLeap()` up to two times in this function.\
This is a Metonic cycle calculation, and I have developed a fast fixed-point approach for this which I'll cover in a followup article. What's better than that though?\
Never calling `isLeap()` at all!

One variant of the classic formula is:\
`is_leap ➜ (year * 12 + 17) % 19 >= 12`

It turns out the following computes the exact same answer:\
`is_leap ➜ (year * 235 + 13) % 19 >= 12`.

The table further below shows each of the 19 rows giving identical results, and row 19 repeating the cycle by outputting the same intermediate value as row 0.

Why does this matter? Well, because we can use an intermediary value from the computation of `mon` to get the remainder, as per these lines:

1. ```
   u32 m   = year * 235 + SHIFT_M
   ```

2. ```
   u32 mon = m / 19
   ```

3. ```
   u8  m_r = m % 19  // Compiles to: m - mon * 19
   ```

Note that: `(SHIFT_M = 1887378) % 19 == 13`.

| Year `(y)` | y \* 12 + 17 | % 19 | \>=12 | y \* 235 + 13 | % 19 | \>=12 |
| ---------- | ------------ | ---- | ----- | ------------- | ---- | ----- |
| 17         | 17           | ✓    | 13    | 13            | ✓    |       |
| 29         | 10           |      | 248   | 1             |      |       |
| 41         | 3            |      | 483   | 8             |      |       |
| 53         | 15           | ✓    | 718   | 15            | ✓    |       |
| 65         | 8            |      | 953   | 3             |      |       |
| 77         | 1            |      | 1188  | 10            |      |       |
| 89         | 13           | ✓    | 1423  | 17            | ✓    |       |
| 101        | 6            |      | 1658  | 5             |      |       |
| 113        | 18           | ✓    | 1893  | 12            | ✓    |       |
| 125        | 11           |      | 2128  | 0             |      |       |
| 137        | 4            |      | 2363  | 7             |      |       |
| 149        | 16           | ✓    | 2598  | 14            | ✓    |       |
| 161        | 9            |      | 2833  | 2             |      |       |
| 173        | 2            |      | 3068  | 9             |      |       |
| 185        | 14           | ✓    | 3303  | 16            | ✓    |       |
| 197        | 7            |      | 3538  | 4             |      |       |
| 209        | 0            |      | 3773  | 11            |      |       |
| 221        | 12           | ✓    | 4008  | 18            | ✓    |       |
| 233        | 5            |      | 4243  | 6             |      |       |
| 245        | 17           | ✓    | 4478  | 13            | ✓    |       |

So instead of a faster `is_leap` function, we are computing `*m* - *mon* * 19`, which can be compared to a cutoff threshold.

The reason we compute this, is that the return value holds a lot of information for us.\
See these two equivalent statements:

- `**!is_leap(year)**` ➜ `!(m_r >= 12)` ➜ `(m_r < 12)`
- `**is_leap(year-1)**` ➜ `((m_r-235) MOD 19 >= 12)` ➜ `((m_r+12) MOD 19 >= 12)` ➜ `(m_r < 7)`

This avoids computing `is_leap` altogether.

**Optimisation 4 - Branchless logic**\
You've probably noticed the old algorithm has three `if` statements. These are a lot more costly than they seem, particularly for non-sequential dates. If the branch-predictor guesses wrong, the entire function comes to a halt, potentially wasting dozens of cycles.

This is achieved by performing the standard-weekday *and* lunar-weekday logic always, and selecting the result that applies:

First, analysing the lunar logic (which uses the `m_r` comparison per the above):

**New Fast Algorithm**

1. ```
   // Lunar logic (always check, branchless):
   ```

2. ```
   u32 mon_bump = (m_r <  7 && d_r >= 23269)
   ```

3. ```
   u32 tue_bump = (m_r < 12 && d_r >= 16404) * 2
   ···
   ```

4. ```
   u32 mol_bump = weekday ? tue_bump : mon_bump
   ```

**Traditional (slow) year-start algorithm**

1. ```
   // Lunar logic:
   ```

2. ```
   else if (w == 0 && fracX >= 23269 && is_leap(year - 1))
   ```

3. ```
      day++
   ```

4. ```
   else if (w == 1 && fracX >= 16404 && !is_leap(year))
   ```

5. ```
      day += 2
   ```

These apply to Monday and Tuesday only. Conveniently these are `0` and `1` in our internal weekday epoch, so we can just check if the value is *non-zero* and if so select constants that apply for Tuesday (otherwise Monday). This will erroneously select Tuesday's constants for weekdays Wednesday–Sunday, but those results will be discarded later. The final `mol_bump` variable holds the number of days that we need to increment `day` by, should `weekday` actually be `0` or `1`.

Now, the standard weekday logic:

**New Fast Algorithm**

1. ```
   u32 wkd_bump = 1 - (weekday % 2)
   ```

**Traditional (slow) year-start algorithm**

1. ```
   if (w == 2 || w == 4 || w == 6)
   ```

2. ```
      day++
   ```

Luckily the standard weekdays that need to be bumped are a repeating pattern... except for weekday `0` *(Monday)*.\
**We ignore that exception**, and correct it in the final step.

**New Fast Algorithm**

1. ```
   u32 bump = weekday > 1 ? wkd_bump : mol_bump
   ```

Up until now, both halves of this ternary (`wkd_bump` and `mol_bump`) erroneously included dates they shouldn't have. This final step corrects for that, and ends up with a value of `bump` that can be added to the date.

5.1ns

(↓ 11ns)

32-bit native? **No**

Optimisation Progress

**11ns** saved via\
New year\_start algorithm ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

## Step 4: Making `**year_start()**` 32-bit [Deep link](https://www.benjoffe.com/fast-hebrew-date#narrow-32)

One of our goals is for the entire function to be 32-bit friendly.\
It might seem a little bit of a detour from our previous speed optimisation targets, but you'll see this eventually pay off.

There is only *one step* which uses 64-bit math in our previous implementation, and that is `u64(mon) * 765433`.\
If we used 32-bit here, it would overflow after `2^32/765433 = 5,611` months (~453 years), which isn't very useful.\
By factoring this into the following, we get a more reasonable range: `765433 = 13753 + 25920 * 29`.

****New Algorithm (Simple 64):****

1. ```
   // Chalakim cycle:
   ```

2. ```
   u64 d   = u64(mon) * 765433
   ```

3. ```
   u32 day = d / 25920
   ```

4. ```
   u32 d_r = d % 25920
   ```

****New Algorithm (Narrow 32-Bit):****

1. ```
   // Chalakim cycle (32-bit):
   ```

2. ```
   u32_t d   = mon * 13753
   ```

3. ```
   u32_t d_d = d / 25920
   ```

4. ```
   u32_t d_r = d % 25920
   ```

5. ```
   u32_t day = mon * 29 + d_d
   ```

The range we'll get is somewhat useful, but it's far from full 32-bit.\
In order to balance this range, we have to set `CYCLES = 0`, and we get a valid range of the following:

- Hebrew Date Range: ` -8,031-01-01` to `17,217-02-09`.
- Gregorian Date Range: `-11,792-07-11` to `13,456-12-07`.

6ns

(↑ 0.9ns)

32-bit native? **Yes**

Optimisation Progress

**0.9ns** added by\
Narrow 32-bit year\_start ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

## Step 5: Wide-range 32-bit `**year_start()**` [Deep link](https://www.benjoffe.com/fast-hebrew-date#wide-32)

As the algorithm so far covers all 4-digit years expressible by a Unix rata-die, it might find some use, however I'm much more interested in wide-range algorithms, and that's where we have to be a little more tricky if we want to remain fast in 32-bit:

****New WIP Algorithm (Narrow 32):****

1.
2.
3.  ```
    // Chalakim cycle (narrow 32-bit):
    ```

4.  ```
    u32_t d   = mon * 13753
    ```

5.  ```
    u32_t d_d = d / 25920
    ```

6.  ```
    u32_t d_r = d % 25920
    ```

7.  ```
    u32_t day = mon * 29 + d_d
     
    ```

8.
9.  ```
    // Weekday cycle (Mon..Sun -> 0..6):
    ```

10. ```
    u32 weekday = (day) % 7
    ```

****New Algorithm (Wide 32-Bit):****

1.  ```
    constexpr u32 CHREM = (13753 << 16) / (25920 * 7) * 7
    ···
    ```

2.  ```
    // Chalakim cycle (wide 32-bit):
    ```

3.  ```
    u32 mhi = mon / 65536  // Upper 16-bits
    ```

4.  ```
    u32 d   = mon * 13753 - mhi * (CHREM * 25920)
    ```

5.  ```
    u32 d_d = d / 25920
    ```

6.  ```
    u32 d_r = d % 25920
    ```

7.
8.  ```
    // Weekday cycle (Mon..Sun -> 0..6):
    ```

9.  ```
    u32 weekday = (mon + d_d) % 7

    ··· Calculate bump here (weekday / lunar logic)
     
    ```

10. ```
    // Day constructed off the critical path:
    ```

11. ```
    u32 day = mon * 29 + mhi * CHREM + d_d
    ```

12.
13. ```
    // Combine results:
    ```

14. ```
    return day - SHIFT_D + bump
    ```

This is the one step where I used LLM assistance (Claude).\
I like to think that I would have found it without help, but I'll never know.\
*LLM assistance is likely to play a bigger role in future blog posts, as that's just the new world we now live in.*

Piecing together what Claude found... recall that our previous simplification from 64-bit to 32-bit made `*d*` be representative of the time elapsed in-excess of 29-per-month.\
It gives a wider range, but `*d*` still overflows after `2^32/13753 = 312,293` months (~25,249 years).

To avoid this overflow in the calculation of `d`, every `2^16` months we *subtract* `*CHREM*` days (`*CHREM* * 25920` Chalakim).\
`*CHREM*` is an unusual constant that represents what `*d*` would previously grow by over `2^16` months, rounded down to a multiple of `7`.\
It is designed as such so that after subtracting this value, `*d*` remains small, and `d_d` is still representative of the correct day of the week.

The value `*mon* * 13753` still overflows, but the subtraction (`*mhi* * (*CHREM* * 25920)`) *underflows* it back perfectly to a small valid value.

We then use `(*mon* + d_d) % 7` instead of `(*mon* * 29 + *d_d*) % 7`, since we can subtract any multiple of `7` inside the parenthesis, in this case removing `*mon* * 28`. These choices allow the weekday to be computed earlier than it would otherwise.

Now since `*day*` is not used directly for computing the weekday, it can be constructed at the end of the function off the critical path, in parallel to the Weekday / Lunar logic.

6.1ns

(↑ 0.2ns)

32-bit native? **Yes**

Optimisation Progress

**0.2ns** added by\
Full-range 32-bit year\_start ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

## Step 6: Further Micro Optimisations [Deep link](https://www.benjoffe.com/fast-hebrew-date#micro)

You may have spotted a `(...) % 7` operation in this function.\
If you've been following this blog series, you'll know I dedicated an entire blog post to [fast day-of-week functions](https://www.benjoffe.com/fast-day-of-week), which we'll clearly use. Since our input to this is `(mon + d_d)`, which scales at around `1/29`th (~3.45% scale) of the day-count, we can use the absolute fastest 32-bit option which is accurate over `4.16%` of the 32-bit range:

**Unreasonably fast 32-bit MOD 7 function (restricted range)**

1. ```
   // Compute: x MOD 7
   ```

2. ```
   // Input range: 0 to 178,956,972
   ```

3. ```
   // Output: [0..6]
   ```

4. ```
   // See: https://www.benjoffe.com/fast-day-of-week#fn=u32_narrow
   ```

5. ```
   u32 fast_mod_7 = (x) => {
   ```

6. ```
     constexpr u32 M = (1 << 32) / 7 + 1  // 613,566,757
   ```

7. ```
     return ((u32) x * M) >> 29  // top 3 bits
   ```

8. ```
   }
   ```

Although that blog post came out some time ago, I actually discovered the mod-7 trick while preparing *this* blog post. The trick seemed too fascinating to be buried as a minor optimisation within this article, so I went down that rabbit hole, which led to the [fast time-of-day](https://www.benjoffe.com/fast-time-of-day) and [fast floor-division](https://www.benjoffe.com/fast-floordiv) rabbit holes...

Visualisation of how the function to the left produces the desired output. In this case: `*Z* = 0`.

The last low-level speed bump I added is to optimise the division by `19`, which is an *uncooperative divisor* in unsigned 32-bit.\
You can see at this [Godbolt link ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://godbolt.org/z/v5snvEv76) that 32-bit division by `19` has a lot more steps in it than division by `25920` (which we don't need to optimise).

**Basic div/mod by 19**

1. ```
   u32 mon = m / 19
   ```

2. ```
   u32 m_r = m % 19
   ```

Since the input value `(m)` scales at less than ~65% of the day-count *(235 / mean-year-length)*, we won't run into the range limitation of this single mul-shift implementation of `m / 19`.

**Fixed-point restricted-range div/mod 19**

1. ```
   u32 mon = fast_div_19(m)
   ```

2. ```
   u32 m_r = m - 19 * mon
   ···
   ```

3. ```
   // Faster: x / 19
   ```

4. ```
   // Accurate over ~88% of unsigned 32-bit range.
   ```

5. ```
   u32 fast_div_19(u32 x) {
   ```

6. ```
       const u32 M = (1 << 35) / 19 + 1;  // 1,808,407,283
   ```

7. ```
       return (u64) x * M >> 35;
   ```

8. ```
   }
   ```

With these two optimisations, we win back most of the speed loss from switching to 32-bit math:

5.2ns

(↓ 0.9ns)

32-bit native? **Yes**

Optimisation Progress

**0.9ns** saved via\
Fast mod 7 & div 19 ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

## Step 7: The Magic Step [Deep link](https://www.benjoffe.com/fast-hebrew-date#magic)

We've hit the end of the road in terms of algorithmic changes that I can identify, yet we are still around 2.5 nanoseconds slower than Hinnant.

*What could we do to possibly go faster?*\
**This time, surprisingly, it won't involve any code change at all...**

The `year_start` function we covered in the last section is by far the most complex and slow computation required, and it's called twice:

****Extract from RD -> YMD function:****

1. ```
   i32 start0 = year_start(est_year)
   ```

2. ```
   i32 start1 = year_start(est_year + 1)
   ···
   ```

3. ```
   u32 len = start1 - start0  // Year length
   ```

These two calls are *independent*.\
While a super-scalar processor can overlap the operations in these two function calls to some extent, they still need to be computed twice, and have a heavy impact on throughput.

Instead of calling it twice, we'll call it once by vectorising them!\
That is, we can use SIMD *within* the date algorithm.\
And best of all, by updating from Apple Clang 17.0.0 to the Homebrew version 22.1.8, that is done for us for free by the compiler!

We could have written SIMD code ourselves, but having the compiler do it for us is much better.

2.6ns

(↓ 2.6ns)

32-bit native? **Yes**

Optimisation Progress

**2.6ns** saved via\
Auto-vectorisation ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

We finally got there.

This now explains why I worked to get the previous code 32-bit friendly.\
When this function is 64-bit, Clang decides to not autovectorise it for us.\
Hand-rolled 64-bit SIMD *might* be even faster, but there's something nice about staying in 32-bit, and keeping the code simple and portable.

This optimisation is actually one where LLMs *hindered* me. While developing this algorithm I had in mind very early on that SIMD might be an interesting optimisation here, yet LLM advice was adamant that it would be slower. I suspect that there's a reasonable amount of training data for these models that reinforces the idea that SIMD only makes sense over long deep loops; perhaps that was true in the past. Given the maintainers of LLVM have added this compiler optimisation, I guess they've recognised that modern processors can benefit from small applications of SIMD.

It's a little surprising that vectorising these two calls halved the overall run time, despite less than half of the computations being removed. This is because the vectorised portion is using different parts of the CPU, freeing up scalar ports. This allows modern processors to parallelise the vector and scalar parts of the algorithm. The sum is less than the parts.

Using SIMD within the date function might seem a little unfair when comparing to Gregorian date algorithms that can't use this trick.\
My benchmark is still a scalar loop over a set of random dates, and this SIMD usage is fully self-contained *within* this new algorithm.\
Nonetheless, it does make it less of an apples-to-apples comparison, and a vectorised outer-loop over a set of dates will cause Hinnant to outperform this new algorithm, however I believe that most date libraries are not prone to auto-vectorisation once library overhead is thrown in, including timezone conversions and so on.

In any case, as I said in the intro: *"you'll need to decide for yourself if the comparison is fair!"*.

Now onto that last tiny bit of range...

## Step 8: Making it 100% range [Deep link](https://www.benjoffe.com/fast-hebrew-date#full-range)

After step 7 the algorithm is 32-bit native, but it still gives wrong results for the last ~1.37m days (~3,760 years) at the top of the 32-bit range.

There are two general places where a value can go past `INT32_MAX`:

- **(1) The Rata-die offsets:**
  - **(1A) The epoch shift:** `days = rd - HEBREW_EPOCH`.\
    `HEBREW_EPOCH` is `-1,373,428`, so this *adds* 1,373,428 days, and overflows for any `rd` above `2,146,110,219`.
  - **(1B) The year estimate:** `days + 347`.\
    This adds another 347 days on top, so it overflows 347 days sooner. It is the first thing to break, at `rd = 2,146,109,873`.
- **(2) The return value of `year_start()`:**\
  It also counts days from the epoch, so for those same last ~3,760 years its value is above `INT32_MAX` too, which breaks the comparison: `days >= start1`.

We'll solve for case **(2)** first.\
We never actually need `start0` or `start1` on their own, only the *difference* between them, which is always small (a day-of-year, `0..384`). In unsigned 32-bit arithmetic a difference is exact even when the values it is computed from have wrapped around, so we do the epoch shift and the subtraction together, in one unsigned expression.

That changes how we detect an undershoot.\
If `rd` falls before the start of `est_year + 1`, the unsigned `doy1` wraps around to a huge value, so `doy1 < 385` tells us the same thing as `days >= start1`.

****Before (year\_start overflows return value):****

1.  ```
    i32 days = rd - HEBREW_EPOCH  // (1A)
    ```

2.  ```
    i32 est_year = (i64)(days + 347) * D_TO_YEAR >> 40  // (1B)
    ```

3.
4.  ```
    i32 start0 = year_start(est_year)      // (2)
    ```

5.  ```
    i32 start1 = year_start(est_year + 1)  // (2)
    ```

6.
7.  ```
    bool under = days >= start1
    ```

8.  ```
    u32 len = start1 - start0
    ```

9.  ```
    u32 doy = days - (under ? start1 : start0)
    ```

10.
11. ```
    u32 [month, day] = getMonthDay(doy, len)
    ```

12. ```
    i32 year = est_year + under
    ```

****After (year\_start overflow safe):****

1.  ```
    i32 days = rd - HEBREW_EPOCH  // (1A)
    ```

2.  ```
    i32 est_year = (i64)(days + 347) * D_TO_YEAR >> 40  // (1B)
    ```

3.
4.  ```
    u32 doy0 = rd_year_to_doy(rd, est_year)
    ```

5.  ```
    u32 doy1 = rd_year_to_doy(rd, est_year + 1)
    ```

6.
7.  ```
    bool under = doy1 < 385
    ```

8.  ```
    u32 len = doy0 - doy1
    ```

9.  ```
    u32 doy = under ? doy1 : doy0
    ```

10.
11. ```
    u32 [month, day] = getMonthDay(doy, len)
    ```

12. ```
    i32 year = est_year + under
    ```

The epoch shift moves into `rd_year_to_doy`:

**rd\_year\_to\_doy**

1. ```
   // Day-of-year of rd within year
   ```

2. ```
   // (wraps to a huge value if it falls in the year before).
   ```

3. ```
   // Note: the compiler will do some constant folding for us.
   ```

4. ```
   // Also note, in C++ signed subtraction can lead to Undefined Behaviour, so
   ```

5. ```
   // the reference implementation uses unsigned casting more aggressively here.
   ```

6. ```
   u32 rd_year_to_doy(i32 rd, i32 year) {
   ```

7. ```
       return rd - HEBREW_EPOCH - year_start(year)
   ```

8. ```
   }
   ```

Overflow (1) is different. The year estimate needs the actual shifted rata-die, not just a difference, so wrapping around won't cancel out. Widening to 64-bit would be a simple solution, but we are targeting 32-bit native throughout.

If we needed an *exact* value out of this function, we would be a bit limited in the algebraic manipulation that's available to us, but our estimated year has many days of tolerance on either side.

****Before (overflows):****

1. ```
   i32 days = rd - HEBREW_EPOCH
   ```

2. ```
   i32 est_year = (i64) (days + 347) * D_TO_YEAR >> 40
   ```

To reduce this to 32-bit, we can look at what our fixed-point approximation is doing mathematically:

est\_year≈(rd+A)⋅K240 \=rd⋅K+A⋅K240 \=(rd⋅K232+A⋅K232)⋅128

Where:

K=D\_TO\_YEAR A=347−HEBREW\_EPOCH

The 2nd term in the parenthesis can be a compile-time constant.\
In this new arrangement, the sum is made on smaller 32-bit values that are not prone to overflow, so this new format is 32-bit friendly:

****After (full 32-bit range):****

1. ```
   constexpr i32 EST_ADD = ((i64) (347 - HEBREW_EPOCH) * D_TO_YEAR) >> 32 // 962873
   ```

2. ```
   i32 est_year = (((i64) rd * D_TO_YEAR >> 32) + EST_ADD) >> 8
   ```

The workable offsets in this new arrangement are actually slightly larger in range \[`333..362`\], and the choice of `347` remains near the mid-point.

Surprisingly, the effort to make this full range actually results in a speed-*improvement*:

2.4ns

(↓ 0.3ns)

32-bit native? **Yes**

Optimisation Progress

**0.3ns** saved via\
32-bit year estimate & doy ▼

▲ Target **2.7ns** (Hinnant)

▲ Starting Point Start **39ns** (ICU)

There we go. All of the goals are now finally met.

## Binary Size [Deep link](https://www.benjoffe.com/fast-hebrew-date#binary-size)

There's one other benefit to having a faster date algorithm, and that is the effect on the binary size.

The table below shows the compiled size of each library's two conversions: rata-die → date (`from_rd`), and the inverse, date → rata-die (`to_rd`). Each has all of its helper functions inlined, and any lookup data they rely on are counted separately. Sizes are in bytes, compiled with Homebrew Clang 22.1.8 at `-O3` for Apple Silicon (arm64):

| Algorithm | `from_rd` | `to_rd` | Lookup data | Total bytes |
| --------- | --------- | ------- | ----------- | ----------- |
| 1,924     | 1,308     | 2,574   | 5,806       |             |
| 2,060     | 1,372     | 0       | 3,432       |             |
| 1,880     | 1,212     | 168     | 3,260       |             |
| 1,448     | 708       | 0       | 2,156       |             |
| 928       | 840       | 0       | 1,768       |             |
| 420       | 412       | 0       | 832         |             |

This post has only covered how `from_rd` works. The inverse, `to_rd`, will be covered in the next blog post.

## Next Time [Deep link](https://www.benjoffe.com/fast-hebrew-date#next-time)

Tune in next time, where I will round out the rest of a Hebrew Calendar library's functions with very fast methods for the following:

- Inverse date calculation (year, month, day → rata-die)
- Standalone days\_in\_month function
- Standalone is\_leap function (metonic cycle)
- And date manipulation (add/subtract years, months or days)

Most of these are much simpler than the blog post here, or re-use some of the work we've already done.\
The most interesting technique it will introduce is a closed-form solution to adding/subtracting months, where every Hebrew date library I've come across does this in a slow O(N) loop, or contains bugs!

If you are interested in adopting any of the techniques from this article in a Hebrew date library, the functions noted above are already in my [reference implementation ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://github.com/benjoffe/fast-world-calendars/blob/main/hebrew/algorithms/benjoffe.hpp), so there's no need to wait for that blog post to be released.

If you enjoyed this post, you should [follow me on X ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://x.com/benjoffe) to get notified when I publish more date and algorithm related articles.

## Benchmark Results [Deep link](https://www.benjoffe.com/fast-hebrew-date#benchmarks)

Exhaustive tests of the ranges asserted in this article can be verified via the testcase code: [https://github.com/benjoffe/fast-world-calendars ![](https://www.benjoffe.com/static/media/link-external.f2d3f5e2e0517a859106527b07648224.svg)](https://github.com/benjoffe/fast-world-calendars).

The same repository is used for benchmarking, where 224 random dates are loaded into memory and tested.

The comparison algorithms have been ported from their sources attempting to be as faithful as possible to the originals. Where the implementation differs, I have tried to *improve* their performance. Examples include:

- The original Shapir algorithm used a `double` type where it required integers wider than 32 bits. Shapir did so because the environment it was programmed for did not have 64-bit native integers. On modern hardware, using floating point types is much slower than 64-bit integers, so I have used the faster 64-bit integer.
- ICU has various guards to ensure that input and output values are within the expected range. These guards have been commented out so that the core algorithm is benchmarked, not the validation overhead.

Some of the source algorithms store each year's start in a shared cache. That cache is removed, so the core calculation is what's benchmarked.

Additionally, since the fast algorithms are much shorter in length than the slow ones, by default Clang inlines the fast algorithms, and calls the slow ones as separate functions, which penalises them even more. To avoid this unfair comparison, the CMAKE file passes a flag to ensure all algorithms are inlined.

All results were obtained by running the benchmark with `-repeat=5` and recording the *median* results.

```
git clone https://github.com/benjoffe/fast-world-calendars.git
cd fast-world-calendars
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/bin/hebrew_test
./build/bin/hebrew_bench
```

The number in each cell represents the average number of nanoseconds taken per calculation.

### LLVM Hebrew Benchmarks [Deep link](https://www.benjoffe.com/fast-hebrew-date#bench-llvm-hebrew)

The 10x faster claim applies to the Apple M4 Pro result. On the AMD Ryzen processor the ratio is about 7.6x.\
Latency improvement is more modest, but non-trivial.

The "scan" column represents the benchmark result of calling a no-op function. I am ***not*** subtracting the "scan" time from any of these results, they are the raw number of nanoseconds taken for all columns, including the function call overhead.

Throughput Latency

| Algorithm:                                                                  | Scan (loop only) | HebCal/ HDate (Go) | ICU    | Libhdate | Shapir | New    |
| --------------------------------------------------------------------------- | ---------------- | ------------------ | ------ | -------- | ------ | ------ |
| MacBook Pro 2024 (MacOS 15.6.1) Apple M4 Pro Compiler: **Clang** 22.1.8     | 0.22ns           | 48.1ns             | 39.1ns | 29.6ns   | 23.8ns | 2.36ns |
| AMD Ryzen 9 9950X3D Ubuntu 24.04.3 LTS Compiler: **Clang** 20.1.2 (x86\_64) | 0.18ns           | 49.8ns             | 38.0ns | 28.5ns   | 27.6ns | 3.61ns |

Throughput Latency

| Algorithm:                                                                  | Scan (loop only) | HebCal/ HDate (Go) | ICU    | Libhdate | Shapir | New    |
| --------------------------------------------------------------------------- | ---------------- | ------------------ | ------ | -------- | ------ | ------ |
| MacBook Pro 2024 (MacOS 15.6.1) Apple M4 Pro Compiler: **Clang** 22.1.8     | 1.25ns           | 62.2ns             | 40.8ns | 33.9ns   | 27.9ns | 18.4ns |
| AMD Ryzen 9 9950X3D Ubuntu 24.04.3 LTS Compiler: **Clang** 20.1.2 (x86\_64) | 0.35ns           | 56.8ns             | 39.7ns | 31.0ns   | 30.6ns | 15.4ns |

GCC does not seem to compile the new algorithm as well. It inserts branches where Clang uses `CMOV`, and fails to vectorise the `year_start` calls. It still outperforms the other Hebrew algorithms, but by a smaller factor. I suspect that similar speed gain could probably be achieved on GCC by fighting the compiler and using custom vector code.

Optimising a regional calendar for *all* compilers is a little bit too deep down the rabbit hole, even for me.

### LLVM Benchmarks against Gregorian Calendar Algorithms [Deep link](https://www.benjoffe.com/fast-hebrew-date#bench-llvm-gregorian)

Throughput Latency

| Algorithm:                                                                  | Scan (loop only) | Hatcher | Fliegel & Van Flandern | Hinnant | OpenJDK | New (Hebrew) | Baum   | Boost  | Neri-‑ Schneider |
| --------------------------------------------------------------------------- | ---------------- | ------- | ---------------------- | ------- | ------- | ------------ | ------ | ------ | ---------------- |
| MacBook Pro 2024 (MacOS 15.6.1) Apple M4 Pro Compiler: **Clang** 22.1.8     | 0.22ns           | 3.12ns  | 3.09ns                 | 2.77ns  | 2.61ns  | 2.36ns       | 1.90ns | 1.68ns | 1.18ns           |
| AMD Ryzen 9 9950X3D Ubuntu 24.04.3 LTS Compiler: **Clang** 20.1.2 (x86\_64) | 0.18ns           | 4.07ns  | 4.68ns                 | 3.80ns  | 4.15ns  | 3.61ns       | 3.17ns | 2.20ns | 1.47ns           |

Throughput Latency

| Algorithm:                                                                  | Scan (loop only) | Hatcher | Fliegel & Van Flandern | Hinnant | OpenJDK | New (Hebrew) | Baum   | Boost  | Neri-‑ Schneider |
| --------------------------------------------------------------------------- | ---------------- | ------- | ---------------------- | ------- | ------- | ------------ | ------ | ------ | ---------------- |
| MacBook Pro 2024 (MacOS 15.6.1) Apple M4 Pro Compiler: **Clang** 22.1.8     | 1.25ns           | 12.8ns  | 13.4ns                 | 12.7ns  | 10.6ns  | 18.4ns       | 10.1ns | 10.4ns | 7.85ns           |
| AMD Ryzen 9 9950X3D Ubuntu 24.04.3 LTS Compiler: **Clang** 20.1.2 (x86\_64) | 0.35ns           | 9.69ns  | 10.4ns                 | 9.39ns  | 7.95ns  | 15.4ns       | 8.22ns | 6.85ns | 5.27ns           |

### LLVM Benchmarks against Cached Library Algorithms [Deep link](https://www.benjoffe.com/fast-hebrew-date#bench-llvm-cached)

This table shows the performance of the new algorithm compared to other Hebrew algorithms using the caching strategy employed by those algorithms. ICU's caching strategy doesn't seem to improve the result on *these* platforms, as it uses a slow thread-safe locking technique, and queries the cache many times per date conversion.

The new algorithm does not use any caching strategy. It can be faster if one is added, but it's probably not worth it.

Throughput Latency

| Algorithm:                                                                  | Scan (loop only) | HebCal/ HDate (Go) (cached) | ICU (cached) | New (no cache) |
| --------------------------------------------------------------------------- | ---------------- | --------------------------- | ------------ | -------------- |
| MacBook Pro 2024 (MacOS 15.6.1) Apple M4 Pro Compiler: **Clang** 22.1.8     | 0.22ns           | 5.36ns                      | 45.5ns       | 2.36ns         |
| AMD Ryzen 9 9950X3D Ubuntu 24.04.3 LTS Compiler: **Clang** 20.1.2 (x86\_64) | 0.18ns           | 11.1ns                      | 34.7ns       | 3.61ns         |

Throughput Latency

| Algorithm:                                                                  | Scan (loop only) | HebCal/ HDate (Go) (cached) | ICU (cached) | New (no cache) |
| --------------------------------------------------------------------------- | ---------------- | --------------------------- | ------------ | -------------- |
| MacBook Pro 2024 (MacOS 15.6.1) Apple M4 Pro Compiler: **Clang** 22.1.8     | 1.25ns           | 18.5ns                      | 45.5ns       | 18.4ns         |
| AMD Ryzen 9 9950X3D Ubuntu 24.04.3 LTS Compiler: **Clang** 20.1.2 (x86\_64) | 0.35ns           | 17.9ns                      | 37.5ns       | 15.4ns         |

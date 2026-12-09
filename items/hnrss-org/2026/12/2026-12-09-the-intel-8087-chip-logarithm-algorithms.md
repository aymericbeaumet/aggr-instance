---
title: 'The Intel 8087 chip: logarithm algorithms'
link: http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html
source: hnrss-org
published: 2026-12-09T06:28:47Z
updated: 2026-12-09T06:28:47Z
first_seen: 2026-12-09T18:48:32.304170480Z
authors:
- signa11
content: extracted
html: 2026-12-09-the-intel-8087-chip-logarithm-algorithms.html
remote_preview:
  url: https://lh3.googleusercontent.com/blogger_img_proxy/AEn0k_sL0t-yXBGHJ1x7VOanAQJfRUopINigrgW_cIxhlDO6zT8ACIHwCZp2V8qHZfIUkiP5-LB8eatwnvRSDu-o0sH3ZbcU9C6l6oQfNtLEaxSQI4yjH592xE2TeofuIf4WrXi_9sSRGor9IYDDWA=w1200-h630-p-k-no-nu
---

In 1980, Intel introduced the 8087 floating-point coprocessor chip, a partner to the 8086 microprocessor that powered the IBM PC and other systems. The 8087 was highly desirable for numerical applications such as CAD and spreadsheets because it sped up floating-point operations by a factor of 100.[^1]

The 8087 provides two logarithm instructions, the slowest and most complicated of all its instructions.[^2] The difficulty is that the logarithm is a transcendental function, so it can't be computed with elementary functions, but must be approximated. The challenge for the 8087's designers was to develop a highly accurate algorithm that was as fast as possible given the hardware at the time. They developed a complicated hybrid algorithm based on an efficient technique called CORDIC, combined with a rational polynomial approximation that dramatically improves the accuracy.

In this article, I examine the microcode that implements the logarithm, which turned out to be much more complicated than I expected. I'll also discuss the history of the 8087's logarithm algorithm, which dates back to 1617, as well as an implausible claim that Richard Feynman invented this logarithm algorithm during the Manhattan Project.

To explore the 8087's circuitry, I popped the metal lid off a chip with a chisel and used a metallurgical microscope to create the high-resolution image below. The microcode ROM is the large rectangular region in the center of the die, holding the 1648 micro-instructions that control the chip. The bottom half of the chip (red box) is the datapath, the circuitry that performs floating-point calculations on 80-bit values.[^3]

[![A close-up of the 8087's datapath, showing functional blocks that are used by the logarithm instructions. Click this image (or any other) for a larger version.](https://static.righto.com/images/8087-log/8087-datapath-zoom-diagram2-w600.jpg "A close-up of the 8087's datapath, showing functional blocks that are used by the logarithm instructions. Click this image (or any other) for a larger version.")](https://static.righto.com/images/8087-log/8087-datapath-zoom-diagram2.jpg)

A close-up of the 8087's datapath, showing functional blocks that are used by the logarithm instructions. Click this image (or any other) for a larger version.

Zooming in on the datapath shows the relevant functional units. The exponent ROM holds fixed exponent values. The constant ROM holds constants, including the logarithm constants used by the CORDIC algorithm. The shifter is a large component; it shifts a 64-bit value left or right by arbitrary amounts. The adder is the heart of the 8087's calculations; as well as providing addition and subtraction, it is used in a loop for multiplication, division, and square roots. The B register holds one input to the adder. The sum register holds the adder's output. The eight stack registers and the temporary registers hold floating-point numbers. Finally, the shift register holds 16 quotient bits during the CORDIC calculations.

## The history behind the 8087's logarithm algorithm

The 8087's logarithm algorithm has a surprisingly long history, based on the log tables computed by English mathematician Henry Briggs in the early 1600s. Briggs was a professor who spent 15 years tediously creating tables of base-10 logarithms by hand, calculating the values to a remarkable 15 digits. Briggs' tables were used for centuries, until over 400 "human computers" calculated [new tables](https://en.wikipedia.org/wiki/Mathematical_Tables_Project) during the Great Depression, part of a public works project to alleviate unemployment under Roosevelt's New Deal. The excerpt below from Briggs' 1617 log table shows the 15-digit logs of whole numbers, ending with log10(1000) = 3.[^4]

[![A short section from Briggs' 1617 log table Logarithmorum chilias prima.
This shows the logs of 964 through 967 and 997 through 1000. The numbers on the left
(4xxx) are the differences between successive logs, scaled by 107,
useful for interpolation.
From archive.org.](https://static.righto.com/images/8087-log/briggs-w600.jpg "A short section from Briggs' 1617 log table Logarithmorum chilias prima.
This shows the logs of 964 through 967 and 997 through 1000. The numbers on the left
(4xxx) are the differences between successive logs, scaled by 107,
useful for interpolation.
From archive.org.")](https://static.righto.com/images/8087-log/briggs.jpg)

A short section from Briggs' 1617 log table *Logarithmorum chilias prima*. This shows the logs of 964 through 967 and 997 through 1000. The numbers on the left (4xxx) are the differences between successive logs, scaled by 107, useful for interpolation. From [archive.org](https://archive.org/details/bim_early-english-books-1475-1640_logarithmorum-chilias-pr_briggs-henry_1617/mode/2up).

Briggs was working decades before the invention of calculus, so he didn't have the benefit of derivatives, Taylor series, and so forth, but needed to invent various techniques to compute logarithms. The technique that led to the 8087 is called the radix method and is described in Latin in his [Arithmetica Logarithimica](https://archive.org/details/arithmeticalogar00brig/page/33/mode/1up), 1624. First, a number N is decomposed into factors of the form `1+qi/10i`. Then, the logarithm is computed by adding the logs of each term, which were precomputed by other means. (Recall that `log(A⋅B⋅C⋯) = log(A)+log(B)+log(C)+⋯`.) For instance, to find the log of `2966.82051456`, the number is factored as `2966⋅(1.00002)⋅(1.000007)⋅(1.0000006)⋅(1.00000006)⋯`. This decomposition isn't obvious, but because each factor has a single digit, the decomposition can be computed by a straightforward algorithm similar to long division, with the `qi` digits analogous to digits of the quotient.[^5]

Briggs' radix technique has three important characteristics: it operates digit-by-digit, uses factors that make multiplication easy, and uses a table of precomputed values. Later algorithms, such as CORDIC, share these three characteristics because they simplify calculation, not only by hand but also by computer.

In 1956, the CORDIC algorithm was developed by engineer Jack Volder to compute trigonometric functions for a supersonic aircraft, the B-58 Hustler.[^6] CORDIC gets its name from the computer that implemented this algorithm: "COordinate Rotation DIgital Computer". The algorithm operates in binary (rather than decimal), using bit shifts and adds to compute trig functions by rotating a two-dimensional coordinate. This algorithm has many important similarities with Briggs' algorithm: it operates bit by bit, it uses factors to make multiplication easy, and it uses a table of precomputed values. The 8087's transcendental functions are said[^7] to be computed using the CORDIC algorithm. However, the 8087's logarithm function is very different from the original CORDIC logarithm, which was based on the hyperbolic arctangent.

In 1962, John Meggitt at IBM in England developed a technique to compute log, tan, square roots, and their inverses, inspired by Briggs (and apparently independent from CORDIC). His paper, [Pseudo Division and Pseudo Multiplication Processes](https://doi.org/10.1147/rd.62.0210), described how a logarithm could be computed by breaking numbers into factors of the form `1+10-n` and then adding up the associated constants `log(1+10-n)`. A key insight was that the factors could be calculated using integer arithmetic, taking advantage of the ease of multiplying by 10 on a decimal machine. (Although the paper described decimal arithmetic, Meggitt recognized that the same approach could be used in binary.)

Meggitt's terms pseudo-division and pseudo-multiplication became widely used; the 8087's transcendental functions are often described with these terms.[^7] Determining how many times each factor 1+10-n is used is called pseudo-division, and generates a sequence of pseudo-quotient digits. (The algorithm in the paper turns out to be very similar to division.) For instance, to compute the log of 5.6, pseudo-division yields `5.6 ≈ (1+1)2⋅(1+0.1)3⋅(1+0.01)5`, the pseudo-quotient digits are 2, 3, and 5. Multiplying the log constants by the pseudo-quotient digits is called pseudo-multiplication. For example, using the previous pseudo-quotient digits, `2⋅ln(1+1)+3⋅ln(1+0.1)+5⋅ln(1+0.01) ≈ 1.72`, the natural log of 5.6. Meggitt used fewer factors than Briggs, but used factors multiple times; for example, Meggitt could use 1.0015, where Briggs would use 1.005. This reduced the size of the lookup table, important for computers with limited storage capacity.

The prolific inventor An Wang is best known for obtaining an early patent on magnetic core memory and then cofounding the computer company Wang Laboratories. In 1964, Wang received a [patent](https://patents.google.com/patent/US3402285A) on a base-10 algorithm to compute logarithms through shifts and adds and table lookups.[^8] As far as I can tell, this was developed independently of the CORDIC or pseudo-division approaches. Amusingly, Wang accused Hewlett-Packard of infringing this patent with their HP 9100 Scientific Calculator; HP's lawyer sent back a note with a reference to the log tables in Latin that Briggs created centuries earlier, saying, "It looks like prior art to me," and didn't hear anything more from Wang ([details](https://www.hpmemoryproject.org/timeline/dave_cochran/a_quarter_century_at_hp_00.htm#chapter_07)).

Hewlett-Packard developed fast and accurate transcendental algorithms for their computers and scientific calculators, which directly influenced the 8087.[^9] Volder (the inventor of CORDIC) partnered with Malcom MacMillan, a physicist, to develop a fixed-point calculator called Athena that used the CORDIC algorithms. They demonstrated the calculator in 1965 and impressed the head of HP Labs with the potential of CORDIC. These algorithms were combined with the hardware ideas of another prototype computer—called the "Green Machine" due to its Cadillac green paint—to create HP's first calculator, the popular 9100A, introduced in 1968 for $4900 (a jaw-dropping $35,000 in current dollars).

[![The HP 9100A Scientific Calculator, advertised as a personal computer. Image by Rama & Musée Bolo, CC BY-SA 2.0 FR, via Wikimedia Commons.](https://static.righto.com/images/8087-log/hp9100a-w370.jpg "The HP 9100A Scientific Calculator, advertised as a personal computer. Image by Rama & Musée Bolo, CC BY-SA 2.0 FR, via Wikimedia Commons.")](https://static.righto.com/images/8087-log/hp9100a.jpg)

The HP 9100A Scientific Calculator, advertised as a personal computer. Image by Rama & Musée Bolo, [CC BY-SA 2.0 FR](https://creativecommons.org/licenses/by-sa/2.0/fr/deed.en), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:HP9100A-IMG_0310.JPG).

John Walther, an HP engineer, was inspired by the 9100A's CORDIC algorithms to build a floating point coprocessor for the HP 2116 minicomputer in 1971. (In this era, a coprocessor was a large box of circuitry, not a chip like the 8087.) Although the HP 2152A coprocessor project was canceled, Walther wrote an influential paper on CORDIC, [A Unified Algorithm for Elementary Functions](https://www.ece.ucdavis.edu/~vojin/CLASSES/EPFL/Papers/21-Welther-El_funct.pdf), considered one of the top computer papers of 1971. The designers of the 8087 stated that its transcendental functions are based on this paper. (Curiously, the 8087's logarithm algorithm is completely different from the hyperbolic arctangent approach that Walther used.)

One thing that I find interesting about this history is that CORDIC and pseudo-division are fundamentally the same, using fast shifts-and-adds to accumulate values from a table of constants. However, the two techniques were developed independently and were treated as separate techniques until the 1970s, when the terminology started being used interchangeably.[^10]

### A Feynman connection?

From 1943 to 1945, physicist Richard Feynman worked on the Manhattan Project at Los Alamos. He ended up running the "IBM group", which used IBM accounting machines to perform numerical calculations for the atomic bomb project. These electromechanical machines performed decimal-based additions and subtractions, aided by devices to multiply and divide. By repeatedly performing simple operations on data stored on thousands of punch cards, these machines could simulate atomic explosions, although it took weeks to solve a problem.

[![IBM punch card equipment at Los Alamos, c. Nov. 1944.
The machines are 031 Duplicating Keypunch (left), 601 Multiplier (back), 601 Multiplier with divide (back right), 513 Reproducing Punch (front right) (details).
Photo from Computing and the Manhattan Project.](https://static.righto.com/images/8087-log/ibm-calculating-machines-w450.jpg "IBM punch card equipment at Los Alamos, c. Nov. 1944.
The machines are 031 Duplicating Keypunch (left), 601 Multiplier (back), 601 Multiplier with divide (back right), 513 Reproducing Punch (front right) (details).
Photo from Computing and the Manhattan Project.")](https://static.righto.com/images/8087-log/ibm-calculating-machines.jpg)

IBM punch card equipment at Los Alamos, c. Nov. 1944. The machines are 031 Duplicating Keypunch (left), 601 Multiplier (back), 601 Multiplier with divide (back right), 513 Reproducing Punch (front right) ([details](https://doi.org/10.1080/00295450.2021.1940060)). Photo from [Computing and the Manhattan Project](https://ahf.nuclearmuseum.org/ahf/history/computing-and-manhattan-project/).

Decades later, Feynman consulted for Thinking Machines, a supercomputer manufacturer. Among other things, he implemented a logarithm algorithm for the Connection Machine, a massively parallel computer known for its tens of thousands of LEDs that dramatically showed the status of each processor. In 1989, Danny Hillis, the cofounder of Thinking Machines, [claimed](https://physicstoday.aip.org/features/richard-feynman-and-the-connection-machine) that Feynman invented the bitwise logarithm algorithm at Los Alamos:[^11]

> The part that he was proudest of was the subroutine for computing a logarithm. I mention it here not only because it is a clever algorithm, but also because it is a specific contribution Richard made to the mainstream of computer science. He had invented it at Los Alamos. Consider the problem of finding the logarithm of a fractional number between 1 and 2. (The algorithm can be generalized without too much difficulty.) Feynman observed that any such number can be uniquely represented as a product of numbers of the form 1 + 2-k, where k is an integer. Testing for the presence of each of these factors in a binary representation is simply a matter of a shift and a subtraction. Once the factors are determined, the logarithm can be computed by adding together the precomputed logarithms of the factors. The algorithm fit the Connection Machine especially well because the small table of the logarithms of 1 + 2-k could be shared by all the processors. The entire computation took less time than doing a division.

I consider this claim to be highly unlikely. First, Feynman worked with IBM accounting machines that used *decimal* arithmetic. The machines did not use binary, so the algorithm above wouldn't work on these machines. For transcendental functions, these machines used table lookup and interpolation, so there was no reason to implement a logarithm function. On the contrary, Feynman criticized a coworker for implementing an arc-tangent function, saying that it was absolutely useless since they had tables of arc-tangents. Moreover, Feynman wrote in detail about his work on these machines during the Manhattan Project, but he didn't mention anything about logarithms.[^12] Feynman's [Lectures on Physics](https://www.feynmanlectures.caltech.edu/I_22.html) (1963) have a detailed discussion of logarithms, but he didn't mention this algorithm or that he had invented an algorithm. Instead, he describes Briggs' algorithm from the 1600s as the way that logarithm tables are computed. If Feynman had invented a new logarithm algorithm, he surely would have mentioned it.

When Feynman worked on the Connection Machine in 1983, the CORDIC-style logarithm algorithm was well known and described in multiple publications, so his use of it in the Connection Machine wasn't any sort of breakthrough. Ironically, in 1983 his [HP calculator](https://en.wikipedia.org/wiki/History_of_computing#:~:text=by%201976%20Feynman%20had%20purchased%20an%20HP%2D25%20calculator) was already using this algorithm, along with [his IBM PC](https://www.youtube.com/watch?v=FCLd5a2GZiY&t=3s) (assuming it had an 8087 chip).

The claim that Feynman invented the algorithm at Los Alamos is highly dubious since it is second-hand, published after Feynman's death and over 40 years after the supposed invention of the algorithm. It's more likely that Hillis misinterpreted something that Feynman said about the algorithm. Without more evidence, I categorize this as Feynman mythology and consider the name on Wikipedia—[Feynman's Algorithm](https://en.wikipedia.org/wiki/Logarithm#Feynman's_algorithm)—to be unwarranted; "Briggs' algorithm" would be more appropriate.

## Relevant hardware details of the 8087

Before describing how the 8087's microcode implements the logarithm algorithm, I'll explain some features of the 8087's internal architecture. The logarithm algorithm was designed around the strengths and weaknesses of the 8087. Specifically, the 8087 could add or subtract quickly with its wide parallel adder. Division, however, was much slower, requiring a loop of 64 subtracts and shifts. Multiplication was faster than division—the Booth multiplication hardware operated on two bits at a time—but still slow. However, multiplying or dividing by a power of two was fast due to the hardware shifter. The 8087's small constant ROM only held 42 constants, limiting how many CORDIC loops could be performed.

The 8087 supports a variety of data types, but internally, the 8087 stores numbers in an 80-bit format called "temporary real". Results are computed as temporary reals and then truncated to smaller sizes if needed. A temporary real number has a sign bit, a 15-bit exponent, and a 64-bit significand. The exponent is stored with a "bias" of 16383 added to it, so the stored exponent is always positive, even if the real exponent is negative. For instance, an exponent of 1 is stored as `0x4000`, and an exponent of -16 is stored as `0x3fef`.

[![The 80-bit temporary real format and the register formats. The dot indicates the binary point, analogous to the decimal point.](https://static.righto.com/images/8087-log/registers-w600.jpg "The 80-bit temporary real format and the register formats. The dot indicates the binary point, analogous to the decimal point.")](https://static.righto.com/images/8087-log/registers.jpg)

The 80-bit temporary real format and the register formats. The dot indicates the binary point, analogous to the decimal point.

For the programmer, the 8087 has eight internal registers, organized as a stack. Each register holds an 80-bit floating-point number. To optimize performance, each value in the register stack also has an associated "tag" value: zero, valid, special, or empty. The 8087 also has temporary registers that it uses internally. `tmpA` and `tmpB` are 80-bit registers, along with two tag bits. However, `tmpC` is different: it doesn't have a sign, exponent, or tag. Moreover, the significand is 68 bits; `tmpC` has an additional bit to prevent overflow and three additional low-order bits for rounding, known as *guard*, *round*, and *sticky*.

The 8087's microcode is closer to machine language than most types of microcode. Each 16-bit micro-instruction performs one low-level operation. Many of the operations move data from one register to another. Other operations provide conditional jumps, subroutine calls, and returns.

The heart of the 8087's processing is the 69-bit integer adder, which I discussed [here](https://www.righto.com/2026/06/intel-8087-adder-reverse-engineered.html). (The adder has more than 64 bits because it has three rounding bits and a couple of additional high-order bits for overflow and multiplication.) Integer addition takes two micro-instructions as well as one extra clock cycle. The first micro-instruction specifies the first argument to add and selects various options such as carry and rounding. (For subtraction, an option complements the second argument.) The second argument to the adder always comes from the `B` register, which confusingly is unrelated to the `tmpB` register. The result of the addition operation is placed in a special register called the sum register. A second micro-instruction (which may be many instructions after the first) moves the result from the sum register to a destination.

Floating-point also makes extensive use of the bit shifter, which shifts a 68-bit value by an arbitrary number of positions, left or right; I wrote about it [here](https://www.righto.com/2020/05/die-analysis-of-8087-math-coprocessors.html). Like the adder, a bit shift operation takes two micro-instructions: the first moves a value to the shifter and configures the direction and amount of shift. The second micro-instruction moves the result from the shifter to a destination.

## The 8087's logarithm algorithm

The 8087's logarithm algorithm has its origin in Meggitt's pseudo-division and pseudo-multiplication algorithm described earlier, except that the 8087 uses base 2 instead of base 10. Thus, the 8087's factors are of the form 1+2-k, so the pre-computed constants are log2(1+2-k). Multiplying by a factor is accomplished by a binary shift and an add, which is fast in hardware. The constants are stored in a constant ROM (below) inside the 8087 chip.

[![Part of the 8087's constant ROM. Two constants are interleaved in each column; the silicon doping pattern creates a transistor for a 1 bit and the absence of a transistor for a 0 bit. The section on the right holds the 14 log constants.](https://static.righto.com/images/8087-log/constants-w500.jpg "Part of the 8087's constant ROM. Two constants are interleaved in each column; the silicon doping pattern creates a transistor for a 1 bit and the absence of a transistor for a 0 bit. The section on the right holds the 14 log constants.")](https://static.righto.com/images/8087-log/constants.jpg)

Part of the 8087's constant ROM. Two constants are interleaved in each column; the silicon doping pattern creates a transistor for a 1 bit and the absence of a transistor for a 0 bit. The section on the right holds the 14 log constants.

The table below shows (conceptually) how this process calculates the log of .73. At each step, the current product is multiplied by 1+2-i. If the value exceeds 1, the factor is skipped (crossed out), and the previous value is used. The quotient bit q is set to 1 if the factor is used, and 0 otherwise. The last column shows the logarithm of each factor, which comes from a constant table stored in ROM. At the end, adding up the selected log constants (the ones with q=1) produces the desired log (negated). The important thing is that the multiplication step is simply a binary shift and add, not a slow, real multiplication, so this process is fast.

| i        | 1+2-i    | x prod   | q | log2 1+2-i |
| -------- | -------- | -------- | - | ---------- |
|          |          | 0.730000 |   |            |
| 2        | 1.250000 | 0.912500 | 1 | 0.321928   |
| 3        | 1.125000 | 1.026563 | 0 |            |
| 4        | 1.062500 | 0.969531 | 1 | 0.087463   |
| 5        | 1.031250 | 0.999829 | 1 | 0.044394   |
| 6        | 1.015625 | 1.015451 | 0 |            |
| 7        | 1.007812 | 1.007640 | 0 |            |
| 8        | 1.003906 | 1.003735 | 0 |            |
| 9        | 1.001953 | 1.001782 | 0 |            |
| 10       | 1.000977 | 1.000805 | 0 |            |
| 11       | 1.000488 | 1.000317 | 0 |            |
| 12       | 1.000244 | 1.000073 | 0 |            |
| 13       | 1.000122 | 0.999951 | 1 | 0.000176   |
| 14       | 1.000061 | 1.000012 | 0 |            |
| 15       | 1.000031 | 0.999982 | 1 | 0.000044   |
| log sum: | 0.454005 |          |   |            |

With 15 iterations, this algorithm provides roughly 15 bits of accuracy. The result above is not exact—it should be -0.454032—because the final product (the remainder) is .999982, not 1. Unfortunately, we don't know the log of the remainder, but it can be approximated. While Biggs used a simple linear approximation in the 1600s, the 8087 uses a ratio of polynomials to provide more accuracy. This approximation, called a Padé approximation, will be described in detail below.

The 8087's algorithm uses a variety of additional techniques to provide more accuracy. First, to minimize rounding error, the log terms are summed starting with the smallest. Inconveniently, the algorithm above generates the largest terms first, as can be seen from the table. The 8087's solution is to first generate all the quotient bits and store them in a special CORDIC shift register. (This is the pseudo-division step.) Next, the quotient bits are shifted out in reverse order, so the log constants are added starting with the smallest. (This is the pseudo-multiplication step.) The 8087 has a special 16-bit shift register to support the bitwise transcendental operations.

While the table above shows floating-point values, the logarithm algorithm uses integer math internally since it is much faster. The fractional numbers are represented by fixed-point values. However, note that the constants get smaller at each step, roughly by a factor of two. To counteract this, each constant is scaled by 2i, so the constants take advantage of the full 67 bits. The base-10 analogy is that instead of using 0.000044 as the last log constant in the table, 0.440269 is used, scaled by 104 to get four more digits of precision.

Similarly, since the product rapidly converges to 1, storing the product as-is would waste much of the precision. (In the table, .999982 only has two useful digits; it's similar in the binary representation.) The solution is to store `1-product` instead of `product`, so the values converge to 0. As with the constants, the values are scaled by 2i, so the full precision is available. The base-10 analogy is that instead of having 0.999982 as the last product, the remainder `1-product` is used (0.000018), but scaled by 104 so it becomes 0.175305, stored with four more digits of precision. The drawback of this scaling is that the algorithm becomes much harder to explain. One needs to mentally keep track of the scaling factors, because they are not physically stored anywhere. For example, if the algorithm adds two values, the mathematical meaning depends on the scaling factors of the two values at that point.

The last optimization that I'll describe is that the starting loop value `i` is selected based on the size of the argument. If the initial argument is already close to 1, many of the initial factors can be skipped, speeding up the process accordingly. (This is one reason why the time to compute a logarithm on the 8087 is highly variable.)

## The 8087's logarithm microcode

Like most of the 8087's instructions, the logarithm instructions are implemented in microcode. In this section, I'll show the microcode and explain how it works. A flowchart[^13] provides a high-level view. I've annotated the microcode listing if you want lower-level details.

The 8087 has two logarithm instructions. The first instruction, `FYL2X`, computes the base-2 logarithm of the value `X` and multiplies the result by `Y`. Why is the result multiplied by the constant `Y`? The direct motivation is that the result of a log operation is usually multiplied by something. (For instance, if you want the log in a base other than 2, you'd multiply by a constant to change base.) The book [The 8087 Primer](https://link.amazon/B0i2C431s) mentions a less obvious reason: performing the multiplication inside the instruction provides more precision, since it happens before the result gets rounded. Looking at the microcode, I noticed a third reason: the internal multiplication skips the special-case code, so it is a few cycles faster.

The second logarithm instruction, `FYL2XP1`, returns the base-2 logarithm of `X+1` (also multiplying by `Y`). This instruction may seem redundant, but there is a good reason for it. Many calculations involve logarithms of values near 1, but the floating-point precision of a value near 1 is much smaller than the precision near 0.[^14] Thus, it is better to pass a value near 0 to `FYL2XP1` than passing a value near 1 to `FYL2X`.

Most of the microcode is shared between the two logarithm instructions. First, I'll explain the standard `FYL2X` logarithm, and then I'll explain the specialized `FYL2XP1` code. The two instructions have almost the same opcodes, distinguished by bit 3. At micro-instruction `#1259`, the microcode tests this bit to determine which code path to use. Why bit 3? The subtraction and division instructions have a "reverse" bit that reverses the arguments, selecting either A-B or B-A. This is useful since the 8087 is a stack-based machine, so the top-of-stack value is one of the arguments. If subtraction and division only operated in one order, programmers would often find that the wrong value was on the top of the stack and would need additional instructions to swap the values on the stack. To support this, the 8087 has circuitry to test the reverse bit of the instruction—bit 3—so the microcode can take different paths based on this bit. The `FYL2X` and `FYL2XP1` instructions take advantage of this circuitry at `#1259`.

```
FYL2X, FYL2XP1:
#1257 st(0) -> tmpA        get argument
#1258 1 -> expConv         initialize exponent converter
#1259 jmp #1285 if reverse bit jump if FYL2XP1
#1260 constant -> Breg/rnd sqrt(2)
#1261 adder: tmpA:frac - Breg cin=1 compare arg to sqrt(2)
#1262 jmp #1271 if not adder pos jump for significand < sqrt(2) case
#1263 jmp #1284 if not Sum register is zero jump to 1310 significand > sqrt(2) via 1284
#1264 call EXP_TO_FLOAT    significand == sqrt(2) case
#1265 expconst 0x3ffe      assemble the constant 0.5
#1266 high bit -> tmpA:frac
#1267 expConst -> tmpA:sign,exp
#1268 call ADD/SUB         add .5 to the result for the sqrt
#1269 tmpA:frac -> tmpC
#1270 jmp END_FYL2X        finish up
#1271 shift tmpA:frac L 0 bytes, 1 bits significand < sqrt(2) case
#1272 shift L -> sumreg:frac,rnd sumreg = significand * 2
#1273 jmp #1277 if not Sum register is zero jump if not exact power of 2
#1274 call EXP_TO_FLOAT    convert exponent to float
#1275 xchg tmp
#1276 jmp #1269
#1277 call NORMALIZE_INT   significand < sqrt(2) case
#1278 tmpA:frac -> Breg/rnd Breg = argument
#1279 adder: shiftcount + 0 cin=1
#1280 sumreg:frac -> tmpA:frac tmpA:frac = norm shift + 1
#1281 shift L -> sumreg:frac,sign,rnd sumreg = significand - .5
#1282 call DIV_INT         compute (arg - .5) / arg
#1283 jmp #1310
#1284 jmp #1313            jump to significand > sqrt(2) path
#1285 expconst 0x3fff      FYL2XP1 path
#1286 tmpA:exp -> Breg
#1287 jmp END_FYL2X if tmpA:tag ZERO handle 0 as a special case
#1288 expConst -> tmpB:exp
#1289 adder: tmpB:exp - Breg cin=1
#1290 call CREATE_DENORM   shift before adding 1
#1291 zero -> st(0)        Use 0 as argument's exponent
#1292 tmpA:frac -> tmpC    Store argument in tmpC
#1293 jmp #1311 if tmpA sign if argument is positive...
#1294 adder: zero + Breg cin=0, roundmode, 1 -> bit63 add 1 by setting high bit
#1295 sumreg:frac,rnd -> Breg/rnd
#1296 tmpA:frac -> sumreg:frac,rnd
#1297 call DIV_INT         compute x / (x+1)
#1298 sumreg:frac,rnd -> tmpC result in tmpC for CORDIC loop
#1299 zero -> Breg
#1300 jmp #1308 if reg bit 63
#1301 shift sumreg:frac,rnd L 0 bytes, 1 bits normalize by shifting left
#1302 shift L -> tmpC
#1303 1 -> Breg
#1304 adder: shiftcount + Breg cin=0 increment shiftcount
#1305 sumreg:frac -> shiftcount
#1306 jmp #1308 if not exponent[6:14] != 0 jump if value very small
#1307 sumreg:frac -> expConv will adjust exponent later
#1308 tmpA:exp -> sumreg:frac
#1309 jmp #1336            go to regular CORDIC loop
#1310 jmp #1321
#1311 zero -> Breg/rnd     negative argument: 0 adjustment
#1312 jmp #1308
#1313 adder: tmpA:exp + 0 cin=1 significand > sqrt(2) case
#1314 sumreg:frac -> tmpA:exp inc tmpA exp
#1315 shift tmpA:frac R 0 bytes, 1 bits
#1316 shift R -> Breg/rnd  Breg = tmpA shifted right one bit
#1317 high bit -> tmpB:frac tmpB = 1
#1318 adder: tmpB:frac - Breg cin=1, roundmode 1 - (aligned) significand
#1319 1 -> tmpA sign
#1320 zero -> tmpA:frac    tmpA frac = 0 (no shift on this path)
#1321 sumreg:frac,rnd -> tmpC tmpC = 1 - arg significand
#1322 call EXP_TO_FLOAT    tmpB = tmpA:exp as a float
#1323 tmpB -> st(0)        put on top of stack
#1324 tmpC -> sumreg:frac,rnd see if 1-arg rounded to zero
#1325 jmp #1330 if not Sum register is zero
#1326 NaN -> shiftcount    all 1's (63) to shiftcount
#1327 shift tmpC L 7 bytes, 7 bits shift left by 63: use rounding bits
#1328 shiftcount -> Breg/rnd Breg holds shiftcount
#1329 jmp #1333
#1330 call NORMALIZE_INT   Align 1 - significand
#1331 adder: tmpA:frac + Breg cin=0 div shift (if any) + norm shift
#1332 sumreg:frac -> shiftcount and put in shiftcount
#1333 shift L -> tmpC      tmpC = normalized 1 - significand
#1334 adder: tmpA:exp - Breg cin=1
#1335 tmpA:frac -> Breg    div shift (if any)
#1336 expconst 0x3ff0
#1337 adder: sumreg:frac - Breg cin=1 subtract shift value
#1338 sumreg:frac -> tmpA:exp and update exponent
#1339 expConst -> Breg     compare (biased) exponent with 3ff0
#1340 adder: tmpA:exp - Breg cin=1 exponent - 3ff0
#1341 jmp #1345 if adder pos if exponent is very small...
#1342 adder: tmpA:exp + 0 cin=1 increment exponent
#1343 sumreg:frac -> tmpA:exp
#1344 jmp #1370            and skip the CORDIC loop
#1345 sumreg:frac -> loopcounter initialize CORDIC loop counter
#1346 expconst 0x3ffe      constant to unbias exponent
#1347 tmpA:exp -> Breg     get exponent
#1348 expConst -> tmpB:frac
#1349 adder: tmpB:frac - Breg cin=1 calculate unbiased exponent
#1350 sumreg:frac -> shiftcount and use as shift count
#1351 expconst 0x0010
#1352 shift tmpC R count byte bit shift value based on exponent
#1353 tmpC -> Breg/rnd
#1354 adder: shift R + Breg cin=0, roundmode
#1355 sumreg sign -> cordic, shl store first quotient bit in shift reg
#1356 jmp #1359 if not sumreg[64] skip if quotient bit 0
#1357 sumreg:frac,rnd -> tmpC otherwise update current value
#1358 expAdj--             update expAdj to adjust exponent at end
#1359 jmp #1360            pointless jump?
#1360 shift tmpC R loopcount CORDIC pseudo-divide
#1361 shift R -> Breg/rnd, 1 -> bit63
#1362 adder: tmpC + Breg cin=0, roundmode add to calculate term product
#1363 sumreg sign -> cordic, shl store quotient bit in shift register
#1364 jmp #1366 if not sumreg[64] skip if quotient bit 0
#1365 sumreg:frac,rnd -> tmpC otherwise update current value
#1366 shift tmpC L 0 bytes, 1 bits multiply value by 2 to scale
#1367 shift L -> tmpC
#1368 jmp #1359 if not const latch zero loop if counter not zero
#1369 expConst -> shiftcount
#1370 0 -> constSel
#1371 except:precision     set precision exception
#1372 jmp #1376 if exponent[6:14] != 0
#1373 tmpC -> sumreg:frac,sign,rnd very small residual so skip most of Padé
#1374 NaN -> Breg/rnd      divide by constant 1.5
#1375 jmp #1395
#1376 tmpC -> tmpB:frac    compute Padé approximation
#1377 tmpC -> Breg/rnd
#1378 call MUL_INT         square residual (x)
#1379 shift sumreg:frac,rnd R count byte bit
#1380 shift R -> Breg/rnd  Breg = .5*x^2 (scaled)
#1381 adder: tmpC - Breg cin=1, roundmode
#1382 shift tmpC R count byte bit
#1383 sumreg:frac,rnd -> tmpC tmpC = x - .5x^2
#1384 NaN -> tmpA:frac     tmpA = 1.5 (NaN = top two bits set)
#1385 shift R -> Breg/rnd  Breg = x (unscaled)
#1386 adder: tmpA:frac - Breg cin=1, roundmode 1.5 - x
#1387 shift sumreg:frac,rnd L 0 bytes, 1 bits times 2
#1388 shift L -> sumreg:frac,sign,rnd sumreg = 3 - 2x
#1389 shift tmpC R count byte bit
#1390 shift R -> Breg/rnd  Breg = x - .5x^2 (unscaled)
#1391 adder: sumreg:sign,frac,rnd - Breg cin=1, roundmode (3-2x) - (x-.5x^2)
#1392 shift sumreg:sign,frac,rnd R 0 bytes, 1 bits scale
#1393 shift R -> Breg/rnd  Breg = (3-2x) - (x-.5x^2)
#1394 tmpC -> sumreg:frac,sign,rnd sumreg = x - .5x^2
#1395 call DIV_INT         divide sumreg by Breg
#1396 sumreg:frac,rnd -> Breg/rnd
#1397 constant -> tmpB:frac constant 3/ln(2)
#1398 call MUL_INT         multiply by constant
#1399 shift sumreg:frac,rnd L 0 bytes, 1 bits multiply by 2 to rescale
#1400 shift L -> sumreg:frac,rnd and store log(x) approx in sumreg
#1401 #15 -> loopcounter   set up loop counter for pseudo-multiplication
#1402 jmp #1405 if not cordic[0] loop: if CORDIC bit set in shift register...
#1403 log const -> Breg/rnd get CORDIC log constant
#1404 adder: sumreg:frac,rnd + Breg cin=0, roundmode add to result
#1405 cordic shr           shift CORDIC shift register
#1406 shift sumreg:sign,frac,rnd R 0 bytes, 1 bits shift right to scale
#1407 jmp #1410 if cordic==0 exit if CORDIC shift register is all zeros
#1408 shift R -> sumreg:frac,sign,rnd
#1409 jmp #1402 if not const latch zero loop if loop counter not zero
#1410 jmp #1414 if not sumreg[64] if overflow bit of result set...
#1411 shift sumreg:sign,frac,rnd R 0 bytes, 1 bits shift right to make result fit
#1412 shift R -> sumreg:frac,rnd
#1413 expAdj--             and adjust exponent by 1
#1414 call NORMALIZE_INT   normalize the result
#1415 shift L -> tmpC      tmpC = normalized significand
#1416 adder: tmpA:exp - Breg cin=1 adjust exponent of result for scale factors
#1417 expAdj -> Breg
#1418 adder: sumreg:frac - Breg cin=1
#1419 adder: sumreg:frac + 0 cin=1
#1420 sumreg:frac -> tmpA:exp tmpA:exp = tmpA:exp - Breg - expAdj + 1
#1421 st(0) -> tmpB        get exponent of original argument
#1422 jmp #1446 if tmpB:tag ZERO if nonzero, add to the logarithm...
#1423 tmpA:exp -> Breg
#1424 adder: tmpB:exp - Breg cin=1
#1425 sumreg:frac -> expConv
#1426 sumreg:frac -> shiftcount to add, must shift tmpC to line up
#1427 jmp #1431 if exponent[6:14] != 0
#1428 zero -> Breg
#1429 shift tmpC L 0 bytes, 0 bits
#1430 jmp #1435
#1431 shift tmpC R count byte bit shift tmpC to compute the sticky bit
#1432 shift R -> Breg
#1433 shift tmpC L ~count byte bit
#1434 NOP
#1435 rounding(h) -> Breg[grs] get the rounding bits
#1436 jmp #1439 if unsigned sub check signs
#1437 adder: tmpB:frac + Breg cin=0, roundmode add if signs are equal
#1438 jmp #1444
#1439 adder: tmpB:frac - Breg cin=1, roundmode subtract if signs are unequal
#1440 call NORMALIZE_INT   normalize the result
#1441 adder: tmpB:exp - Breg cin=1
#1442 sumreg:frac -> tmpB:exp
#1443 shift L -> sumreg:frac,rnd shift left to normalize
#1444 sumreg:frac,rnd -> tmpC and store in tmpC
#1445 tmpB:sign,exp -> tmpA:sign,exp
#1446 empty -> SP(0) tag   pop stack
#1447 stackPtr++
#1448 st(0) -> tmpB        get multiplier argument
#1449 tmpABsign -> tmpA sign get sign of tmpA⋅tmpB
#1450 jmp #1454 if not tmpB:tag ZERO if multiplying by 0:
#1451 tmpA sign -> tmpB sign return signed zero
#1452 tmpB -> st(0)        store result in top of stack
#1453 RNI                  done: Run Next Instruction
#1454 jmp #1459 if tmpA:tag ZERO if log is 0, skip the multiply
#1455 tmpC -> Breg/rnd
#1456 call MUL_INT         multiply result by argument
#1457 call MUL_END         calculate exponent, etc.
#1458 call NONNORMAL_RESULT if not exp normal handle non-normal result
#1459 tmpA -> st(0)        store the result
#1460 RNI                  done: Run Next Instruction
```

Next, the `FYL2X` path splits into four cases based on the input value:[^15] `significand = 1`, `1 < significand < sqrt(2)`, `significand = sqrt(2)`, and `sqrt(2) < significand < 2`. The comparison gets the constant `sqrt(2)` from the constant ROM at `#1260`. (The exponent of the floating-point value is ignored for this comparison; since the logarithm is base-2, the exponent can simply be added at the end.)

I'll start with the case where `sqrt(2) < significand < 2`, at address `#1313`. First, the microcode does some shifts and adds to compute the first scaled remainder, `1-significand/2`, and stores this in the `tmpC` register. Next, at `#1322`, a microcode subroutine that I call `EXP_TO_FLOAT` converts the argument's exponent into a floating-point number.[^16] This is more complicated than you might expect, since the exponent is a biased integer. It must be unbiased, normalized, and converted to a floating-point number with a different exponent. The microcode then stores the exponent on the stack for use at the end of the logarithm process.[^17]

### Pseudo-division

Next is the CORDIC pseudo-division code, which multiplies by the factors (using shift-and-add) and determines the quotient bits. The first step is determining how many CORDIC cycles to perform: the closer the starting value is to 1, the fewer cycles are needed. At `#1330`, the micro-subroutine `NORMALIZE_INT` is called on `1-significand`; this subroutine determines how many leading zeros the value has, which indicates how small it is, and how many CORDIC cycles can be skipped. The normalized remainder is stored in temporary register `tmpC` and the exponent is updated accordingly. If the remainder is less than 2-16, it is too small for the CORDIC loop to matter, so the loop is skipped at `#1342`.

The heart of the CORDIC algorithm is the pseudo-division loop from address `#1359` to `#1368`. This loop does the shift-and-add, stores the resulting quotient bit in the CORDIC shift register, and updates the `tmpC` register if 1 has not been reached yet. The loop continues until the loop counter reaches 0. (The first CORDIC cycle is handled separately from `#1345` to `#1358`.[^18]) This loop takes advantage of hardware features: the CORDIC shift register stores the quotient bits and the special loop counter automatically decrements each cycle.

### The Padé approximation

After performing the CORDIC pseudo-division loop, the algorithm is left with a small remainder. Handling this remainder is the key to the accuracy of the logarithm; the CORDIC algorithm provides accuracy of about 2-16, but handling the remainder improves the accuracy to about 2-64.[^19]

As described earlier, the logarithm of the remainder needs to be added to the result. The 8087 uses a complicated logarithm approximation, a ratio of polynomials called a [Padé approximation](https://en.wikipedia.org/wiki/Pad%C3%A9_approximant). (These approximations form a family; the 8087 uses the \[2,2\] approximation, which uses x2 in the numerator and denominator.)

[![The Padé [2,2] approximation for ln(1-x) is (-6x+3x2)/(6-6x+x2).](https://static.righto.com/images/8087-log/equation-w200.jpg "The Padé [2,2] approximation for ln(1-x) is (-6x+3x2)/(6-6x+x2).")](https://static.righto.com/images/8087-log/equation.jpg)

The Padé \[2,2\] approximation for ln(1-x) is (-6x+3x2)/(6-6x+x2).

The approximation above is expensive to calculate, requiring squaring, division, and multiplication, all slow operations. For a typical[^20] logarithm, this approximation takes about 38% of the instruction's total time, but it is worthwhile due to the massive increase in accuracy of the result.

The microcode to compute the Padé approximation is from `#1376` to `#1398`. This microcode is rather confusing, since it uses the formula below, which looks like a mess, but it is algebraically equivalent to the Padé formula above and is slightly faster to calculate. It avoids multiplying by 6, instead using quick shifts to multiply by 2 or 0.5. The value on the right, `3/ln(2)`, is a constant stored in the ROM; multiplying by this constant both provides the factor of 3 for the multiplication by 6, and converts from the Padé approximation's natural logarithm (base e) to the desired base-2 logarithm.

[![How the 8087 computes the Padé approximation. This equation is a rearrangement of the previous equation.](https://static.righto.com/images/8087-log/equation2-w360.jpg "How the 8087 computes the Padé approximation. This equation is a rearrangement of the previous equation.")](https://static.righto.com/images/8087-log/equation2.jpg)

How the 8087 computes the Padé approximation. This equation is a rearrangement of the previous equation.

In more detail, at `#1378`, the integer multiplication routine `MUL_INT` multiplies x by itself to compute x2. The shifter and adder compute `x-.5x2`, a value used in the numerator and the denominator. There's an interesting trick to obtain the constant 1.5; since this is 1 + 1/2, it is represented by setting the top two bits. Coincidentally, an NaN (Not-a-Number) value also has the top two bits set, so the circuit that generates an NaN significand is reused to obtain 1.5.[^21] The fixed-point division subroutine `DIV_INT` [^22] divides the numerator by the denominator. The result is multiplied by `3/ln(2)` [^23] using the subroutine `MUL_INT`. As an optimization, most of the calculation is skipped at `#1372` if `x` is very small.[^24]

### Pseudo-multiplication

After the approximate logarithm of the remainder is computed, the microcode performs the "pseudo-multiplication" loop, adding the appropriate log constants from the ROM to form the logarithm. For a typical logarithm, this loop takes about 16% of the total time. This code, from `#1401` to `#1409`, is simpler than pseudo-division: it checks the quotient bit and adds the associated constant `log2(1+2k)` if the quotient bit is set.

Like the pseudo-division process, this process takes advantage of some specialized hardware: the CORDIC shift register that holds the quotient bits, and the loop counter that controls the looping. One important feature of the CORDIC shift register is that quotient bits are extracted in the reverse order from when they were inserted (i.e., last-in-first-out). Thus, the smallest logarithm values are summed first, minimizing rounding error. The code doesn't need to index into the constant ROM: the hardware automatically extracts the right constant based on the value of the loop counter and type of instruction that is executing. As an optimization, the loop ends early if the shift register is empty, since there are no more values to add.

### Finishing up

At this point, the logarithm of the significand has been computed, but much work remains to be done (17% of the cycles for a typical operation). The CORDIC algorithm produces a fixed-point result, which must be converted to floating point. Next, the exponent of the original argument must be added in. Because this is a floating-point addition, it requires a lot of manipulation—shifting the values to align them, determining if the unsigned values are added or subtracted, handing rounding, and normalizing the results—24 micro-instructions in total (`#1421` to `#1444`). As an optimization, the microcode skips this addition if the original exponent was zero.

Recall that the `FYL2X` instruction multiplies the result by the `Y` argument; this takes place next, using micro-subroutines `MUL_INT`, `MUL_END`, and `NONNORMAL_RESULT` (if the result is an extremely small denormalized value). Yet another optimization skips the multiplication if either the logarithm or `Y` is zero, but ensures that zero has the proper sign, since the 8087 implements both positive and negative zero. The result is put on the stack, and the logarithm instruction is finally finished.

### Special cases for accuracy

I've described the main logarithm path above, but there are three more paths. The case where `1 < significand < sqrt(2)` needs special handling to avoid losing precision for complicated reasons.[^25] (The short explanation is that computing `1-x` loses precision if `x` is close to 1, so this must be avoided. As a decimal example, if you have 3 digits of accuracy, 1-.999 yields 0.001, which has just one digit of accuracy.) The solution is to apply the CORDIC algorithm to the reciprocal of the significand and then negate the result.[^26] There's one more complication, though. Since the CORDIC algorithm uses `1-X` instead of `X`, the microcode computes `(X-1)/X` (which equals `1-1/X`) instead of computing `1-1/X` directly, which again risks cancellation when `X` is near 1. The point is that risks to accuracy lurk everywhere, but the microcode carefully avoids them. (This microcode starts at micro-address `#1277`.)

The final two special cases are logarithms that are easy and exact: powers of two and powers with the square root of two. If the argument's significand is 1, then the argument is a power of 2, so the logarithm is simply the argument's exponent, avoiding all the calculations. The 8087 handles this specially as an optimization, with the microcode at `#1274`.

If the significand is sqrt(2), then the base-2 logarithm will be exactly .5 plus the argument's exponent. This case is handled similarly to the previous case, with code starting at `#1264`. The difference is that the subroutine `ADD/SUB` adds .5 to this value to yield the desired logarithm. (This is the same subroutine that is used for the 8087's floating-point addition and subtraction instructions, so it has a fair bit of overhead.)

One important thing about these two cases is that the result is exact. The 8087 has a curious feature, the precision exception, which is triggered whenever the result of an operation isn't mathematically exact, but must be rounded. (This is extremely common, so programmers usually ignore the precision exception.) The special cases above don't trigger the precision exception (at `#1370`), while other logarithms do.

### FYL2XP1: log of x+1

As mentioned earlier, the 8087 has a second logarithm instruction, `FYL2XP1`, that computes the log of `X+1`, providing more accuracy for logarithms near 1. This instruction uses most of the same microcode as the regular log instruction, but has separate code (starting at `#1285`) to generate the input value for the CORDIC cycle. If `X` is negative, the starting value for the CORDIC cycle is simply `-X`. If `X` is positive, the starting value is `X/(X+1)`, for algebraic reasons.[^27] The microcode then rejoins the regular logarithm code at `#1336` to perform the CORDIC loop and the rest of the computation.

Moreover, as described earlier, to improve precision, the END FYL2X algorithm uses the distance from 1, scaled. Putting this together, the starting value turns out to be `x/(x+1)` (scaled), which the microcode computes by calling the `DIV_INT` subroutine at `#1297`. The result is normalized, and then the microcode jumps to the `FYL2X` microcode to run the CORDIC pseudo-division loop. From that point, the logarithm is computed as before.

The `FYL2XP1` microcode handles one special case at `#1287`. If the input `x` is 0, a zero result is returned directly; since this value is exact, a precision exception is not triggered on this path.

## Conclusions

The 8087 uses a surprisingly complicated algorithm to determine logarithms. While the underlying CORDIC-like algorithm is straightforward, the 8087's microcode is carefully designed to achieve as much accuracy as possible. This is largely due to the influence of William Kahan, who provided "strong guidance" to Intel's 8087 team, driving them to make the 8087 as mathematically correct as possible. In the [words](https://www.google.com/books/edition/The_8087_Primer/P7EmAAAAMAAJ) of the 8087's architect: "We did not do as well as he wanted, but we did better than he expected." Kahan ended up receiving the [1989 Turing Award](https://amturing.acm.org/award_winners/kahan_1023746.cfm) for his work on floating point. The 8087 itself was declared an [IEEE Milestone](https://ethw.org/Milestones:Intel_8087_Math_Coprocessor,_1980) in 2023: "Its data types and arithmetic were the basis of the IEEE 754 Floating-Point Standard, and revolutionized computing."

I plan to continue reverse-engineering the 8087 microcode; for updates, follow me on Bluesky ([@righto.com](https://bsky.app/profile/righto.com)), Mastodon ([@kenshirriff@oldbytes.space](https://oldbytes.space/@kenshirriff)), or [RSS](http://www.righto.com/feeds/posts/default). I've been working on this with the members of the "Opcode Collective", especially Smartest Blob and Gloriouscow, who converted the ROM images to microcode data and extensively analyzed the contents. See the [8087 repository](https://github.com/a-mcego/granite/tree/main/tools/8087mc) on GitHub for more. AI statement: Despite the presence of the em dash, no AI was used in the writing of this article ([details](https://www.righto.com/p/index.html#ai)). The Opcode Collective used old-school ML to classify each ROM cell and extract the microcode from die images.

## Notes and references

[^1]: Intel's [documentation](https://archive.org/details/8086familyusersm00inte/page/n16/mode/1up]) provides a performance comparison of the 8087 versus floating-point operations emulated on the 8086. The performance of the emulated logarithm isn't given, but tangent was over 140 times faster on the 8087 and exponentiation was over 170 times faster, so logarithm should be similar.

[^2]: The 8087's logarithm instructions are the slowest instructions by far of all the 8087 instructions. The `FYL2X` instruction takes 900 to 1100 clock cycles, while the `FYL2XP1` instruction is slightly faster, taking 700 to 1000 cycles. The next slowest instruction is the partial arctangent `FPATAN`, which takes 250 to 900 clock cycles. As far as code complexity, the logarithm algorithm is the largest microcode subroutine in the 8087, occupying 190 micro-instructions of the chip's 1648 micro-instructions. This algorithm also calls many microcode subroutines.

[^3]: Internally, the 8087 uses 80 bits to hold floating-point values: one bit for the sign, 15 bits for the exponent, and 64 bits for the significand. However, the 8087 uses three extra low-order bits for rounding, called Guard, Round, and Sticky. These bits ensure that a value is always rounded in the right direction. Some parts of the datapath have additional bits for sign or overflow: the shifter is 68 bits wide, and the [adder](https://www.righto.com/2026/06/intel-8087-adder-reverse-engineered.html) is 69 bits wide. For the most part, I'll ignore these extra bits and refer to the datapath as 64 bits wide.

[^4]: Briggs' 1617 log table is available online: [Logarithmorum chilias prima](https://archive.org/details/bim_early-english-books-1475-1640_logarithmorum-chilias-pr_briggs-henry_1617/mode/2up). Briggs used a variety of techniques to generate the log tables, described in detail in [A reconstruction of the tables of Briggs’ *Arithmetica logarithmica* (1624)](https://locomat.loria.fr/briggs1624/briggs1624doc.pdf).

[^5]: How to efficiently perform the radix decomposition is a bit tricky, but Briggs has an example [here](https://archive.org/details/arithmeticalogar00brig/page/36/mode/1up). If, like me, you don't read Latin, Briggs' radix method is described in English in [A reconstruction of the tables of Briggs’ Arithmetica logarithmica](https://locomat.loria.fr/briggs1624/briggs1624doc.pdf#page=21). The process is very similar to long division: each step involves selecting the quotient digit qi, multiplying the divisor by it, subtracting, and shifting. What makes this different from division is that the divisor is also updated at each step: the divisor is set to the current product of factors by adding in the value that was subtracted above. Thus, each step requires a multiplication of a multi-digit number by the single digit qi, a subtraction, and an addition. It's a bit tedious, but reasonable to do by hand.

[^6]: Volder wrote two papers on CORDIC in 1959: [The CORDIC Trigonometric Computing Technique](https://ieeexplore.ieee.org/document/5222693) and [The CORDIC Computing Technique](https://dl.acm.org/doi/10.1145/1457838.1457886). In 2000, he wrote a retrospective, [The Birth of CORDIC](https://web.archive.org/web/20160304064804if_/http://late-dpedago.urv.cat/site_media/papers/fulltext_2.pdf). The three papers describe the trigonometric algorithm in detail, but hyperbolic coordinates, logarithms, and exponentiation are mentioned without explanation. It is unclear what algorithm was used for logarithms, but it was probably the formula `ln(x) = 2 arctanh((x-1)/(x+1))`, using CORDIC to compute the inverse hyperbolic tangent. This algorithm is completely different from the 8087's algorithm, although both share the underlying approach of shift-and-add with constants.

[^7]: Intel sources describe the 8087's transcendental functions both as CORDIC and as pseudo-division/multiplication. In the paper [Implementation of Transcendental Functions on a Numerics Processor](https://linkinghub.elsevier.com/retrieve/pii/0165607483901515), Rafi Nave, who led the 8087 design team in Israel, states that the 8087's CORDIC algorithms consist of the pseudo divide, the rational approximation, and the pseudo multiply. The 8087 [patent](https://patents.google.com/patent/USRE33629E) says that the 8087 uses "Cordic \[sic\] approximations of transcendental functions," explaining that "Cordic approximations are well known to the art and the general approach is to reduce the argument to create a very small remainder using pseudo-divides, to create a series of pseudo-quotients." W. Kahan, the floating-point expert behind the 8087, described the 8087's algorithms in [Pseudo-Division Algorithms for Floating-Point Logarithms and Exponentials](https://www.arithmazium.org/library/lib/wk_pseudo_division_log_exp_may01.pdf): "Among the CORDIC-like algorithms for computing elementary transcendental functions like log and exp, certain pseudo-division algorithms are peculiarly well suited to implementation in microcode or in conjunction with software-implemented floating-point arithmetic."

[^8]: One interesting feature of Wang's algorithm is that alternating digits use factors *1+10-n* or *1-10-n*, with alternating steps above or below 1. In other words, a factor is used until the value exceeds 1, then the next factor pulls the value below 1, and so forth. This is similar to the original CORDIC algorithm, which converges to an angle by bouncing back and forth rather than approaching it from one direction. The two approaches are analogous to non-restoring versus restoring division. Restoring division is similar to regular long division, where the remainder at each step is positive. In non-restoring division, the remainder alternates between positive and negative, so alternating steps subtract or add the divisor.

[^9]: HP's most important CORDIC paper is [A Unified Algorithm for Elementary Functions](https://www.ece.ucdavis.edu/~vojin/CLASSES/EPFL/Papers/21-Welther-El_funct.pdf) (1971), which described how CORDIC could be extended to numerous functions through a "unified" algorithm that rotated coordinates in a circular, hyperbolic, or linear coordinate system. The book [The 8087 Primer](https://link.amazon/B0i2C431s) (p. 109) states that "The 8087 transcendental instructions are implemented using an argument reduction related to the CORDIC (COordinate Rotation DIgital Computer) algorithm" described by Walther's paper "A Unified Algorithm for Elementary Functions", but modified to stop CORDIC early and use rational approximations at the end. Also see [The Story of Unified Cordic](https://dl.acm.org/doi/abs/10.5555/352135.2812970).

    In 1972, HP wrote about the algorithms in the HP-35 scientific calculator in [Algorithms and Accuracy in the HP-35](https://www.hp.com/hpinfo/abouthp/histnfacts/museum/personalsystems/0023/other/0023hpjournal03.pdf). In 1977, HP described the algorithms in [more detail](https://documents.epfl.ch/users/f/fr/froulet/www/HP/Algorithms.pdf#page=10). This logarithm algorithm is similar to the 8087's, but uses base 10 instead of base 2.

    The Athena calculator's influence is discussed [here](https://www.hpmemoryproject.org/timeline/dave_cochran/a_quarter_century_at_hp_00.htm#chapter_07). The story of Tom Osborne's Green Machine calculator is [here](http://www.hp9825.com/html/osborne_s_story.html). Development of the HP 9100 is described in [How the Model 9100A Was Developed](https://www.hpmuseum.org/journals/9100how.htm) and [The HP 9100 Project: An Exothermic Reaction](http://www.hp9825.com/html/the_9100_part_2.html). For the HP 2152A floating-point coprocessor, see Walther's absurdly detailed patent: [Elementary floating point CORDIC function processor and shifter](https://patents.google.com/patent/US3766370A).

[^10]: Two examples show how CORDIC terminology changed over time. The 1966 review [Number Systems and Arithmetic](https://www.sciencedirect.com/science/chapter/bookseries/abs/pii/S0065245808604209) discusses both CORDIC and pseudo-division, but treats them as entirely different. But by 1972, HP considered Volder's CORDIC algorithm to be pseudo-division and multiplication. [Algorithms and Accuracy in the HP-35](https://www.hp.com/hpinfo/abouthp/histnfacts/museum/personalsystems/0023/other/0023hpjournal03.pdf) states that the best algorithm for the "HP-35 was an iterative pseudo-division and pseudo-multiplication method first described in 1624 by Henry Briggs in 'Arithmetica Logarithmica' and later by Volder and Meggitt."

[^11]: As an aside, Hillis claimed that the representation of a value as an (infinite) product of terms 1+2-k was unique. However, this is wrong. Non-unique representations are very common; about 15% of numbers in the relevant range can be represented in multiple ways, and there are numbers with as many different representations as you want.

    To simplify the discussion, I'll use a quotient representation for these products: (q1, q2, q3, ...) represents the product of the (1+2-n) terms where qn is 1, and omitting the terms where qn is 0. For instance, (1, 0, 0, 0, 1, 0, 1, 0, ...) corresponds to (1+2-1)(1+2-5)(1+2-7)... This equals 1.56, as does (0, 1, 1, 1, 1, 0, 1, 1, ...), assuming that each sequence is extended appropriately. This provides an example of non-unique representation; another example is [here](https://www.arithmazium.org/library/lib/wk_pseudo_division_log_exp_may01.pdf#page=2). (Unlike 0.999... = 1.000, the two representations are not trivially related.)

    More generally, by varying the unspecified bits, the sequences (0, ...) can take on any value from 1 to 1.59, while (1, ...) can take on any value from 1.5 to 2.38. Due to the overlap, any value from 1.5 to 1.59 has two representations, either including or excluding 1+2-1.

    Likewise, the intervals that include or exclude 1+2-2 overlap, providing more non-unique representations. For instance, (0, 0, ...) covers 1 to 1.27, while (0, 1, ...) covers 1.25 to 1.59, overlapping from 1.25 to 1.27. Similarly, (1, 0, ...) and (1, 1, ...) overlap from 1.91 to 2.38. Thus, fixing the first quotient bit provides two smaller intervals with non-unique representations. The process can be repeated. Fixing the first N quotient bits provides 2N more intervals with non-unique representation. The resulting structure of the non-unique numbers is interesting and fractal-like.

    [![The overlapping intervals (i.e., non-unique representations) when the first 11 bits of the representation are fixed.
    I use a logarithmic X scale because it makes the diagram symmetrical
    and it simplifies the calculations (addition instead of
    multiplication).](https://static.righto.com/images/8087-log/overlap-diagram-w600.jpg "The overlapping intervals (i.e., non-unique representations) when the first 11 bits of the representation are fixed.
    I use a logarithmic X scale because it makes the diagram symmetrical
    and it simplifies the calculations (addition instead of
    multiplication).")](https://static.righto.com/images/8087-log/overlap-diagram.jpg)

    The overlapping intervals (i.e., non-unique representations) when the first 11 bits of the representation are fixed. I use a logarithmic X scale because it makes the diagram symmetrical and it simplifies the calculations (addition instead of multiplication).

    Although the number of non-unique intervals doubles at each step, the *size* of each interval shrinks by roughly a factor of 4. Because the number of non-unique intervals increases exponentially, they get arbitrarily dense. Thus, if you start with any interval and keep stepping through the process, one of the following intervals will overlap the first interval. This yields a (very narrow) interval with two representations. Continuing the steps, the new intervals will eventually become dense enough that they must hit the interval with three representations, yielding an interval with three representations, and so on. The result is that you can obtain intervals with arbitrarily many representations. Moreover, these intervals are arbitrarily dense. However, it turns out that only about 11% of values have non-unique representations; numbers with unique and non-unique representations are both dense, but also both finite. The reason for this is that at each step, there are twice as many overlapping intervals, but each interval is roughly 1/4 the size of the intervals in the previous step, so each step covers about half the "area" as the previous step.

    The diagram below collapses the layers of the previous diagram to indicate how many representations are possible for each value. The intervals are generated by fixing the first 18 bits. As more bits are fixed, the number of intervals increases and becomes denser, so the image becomes a solid mass. The number of representations also increases arbitrarily.

    [![Intervals that have two, three, or four representations.](https://static.righto.com/images/8087-log/stacked-w500.jpg "Intervals that have two, three, or four representations.")](https://static.righto.com/images/8087-log/stacked.jpg)

    Intervals that have two, three, or four representations.

    The point of this analysis is that many numbers have non-unique representations, and not just two representations but arbitrarily many. The structure is fractal-like, a bit like a [Cantor set](https://en.wikipedia.org/wiki/Cantor_set). But while the Cantor set has zero total length, the uniquely and non-uniquely representable numbers both have nonzero length. (I won't get into [measure theory](https://en.wikipedia.org/wiki/Measure_\(mathematics\)).) However, multiple representations are irrelevant to the logarithm algorithm, since the representations all yield the same result. The logarithm algorithm uses a "greedy" algorithm to select the representation, which can be proven to work. (In case you were worried that finding a representation is an NP-complete [knapsack problem](https://en.wikipedia.org/wiki/Knapsack_problem).)

[^12]: Feynman describes how he used IBM accounting machines for computing at Los Alamos in [Los Alamos from Below](https://calteches.library.caltech.edu/34/3/FeynmanLosAlamos.htm). This discussion is extensive, but he never mentions logarithms. Feynman's attitude at the time was the exact opposite of implementing new functions; he criticizes a coworker for wasting time implementing an arctangent function, calling it "Absolutely useless. We had tables of arc-tangents."

    For background on computing at Los Alamos, see [The Role of Computer Science during the Manhattan Project](https://web.archive.org/web/20171209052537/http://cl-informatik.uibk.ac.at/teaching/ss15/ewa/reports/ss15-CKo.pdf). This article discusses how mechanical desktop calculators were used at first. Later, IBM punch card equipment was obtained; the key machines were an IBM 402 tabulator (accounting machine) and three IBM 601 electromechanical multipliers, and a machine with dividing capability. The IBM equipment solved problems such as numerically integrating a two-dimensional hyperbolic partial differential equation. Also see [Early Computing at Los Alamos](https://ieeexplore.ieee.org/document/4640758). The IBM hardware is described in detail in [The Los Alamos Computing Facility During the Manhattan Project](https://doi.org/10.1080/00295450.2021.1940060).

    One equation that was solved on the IBM machines was a hydrodynamical equation, simulating fluid flow in an explosion with a shock wave. The process and machines to solve this equation are described in detail in [Numerical Methods part II](https://library.sciencemadness.org/lanl1_a/lib-www/la-pubs/00191310.pdf#page=33), report LA-1058, ed. E. Nelson, June 15, 1949. In brief, the hydrodynamic equation is a partial differential equation in two variables: r and t; because of spherical symmetry, a single coordinate, r, is sufficient. Each data point at each time step is recorded on two 80-column punch cards, holding 36 data fields. The cards are cycled through various machines to determine each data point at the next time step using numerical integration, and the results are punched on new cards. In parallel, calculations that are too complicated for the machines are performed by hand using calculating machines, and the results are punched onto the cards for each cycle. Pressure requires a complicated function which is implemented as a lookup table stored on 1000 punch cards; a desired value is obtained by finding the right card (with a machine called a collator) and interpolating. The machines were "programmed" by wires plugged into plugboards.

[^13]: It's difficult to follow the control flow in microcode, so I produced a flowchart. The flowchart is very large, so I'm just showing a bit of it below. Click [here](https://righto.com/images/8087-log/fyl2x-flowchart.pdf) for the full PDF.

    [![Part of a flowchart of the 8087's logarithm microcode.](https://static.righto.com/images/8087-log/flowchart-top-w450.jpg "Part of a flowchart of the 8087's logarithm microcode.")](https://static.righto.com/images/8087-log/fyl2x-flowchart.pdf)

    Part of a flowchart of the 8087's logarithm microcode.

[^14]: To see why `FYL2XP1` provides more accuracy near 1, suppose that you take the (natural) log of 1+2-70. The answer should be approximately 2-70. However, with 64 bits of precision for the input argument, 1+2-70 gets truncated to 1, so the log result is 0, providing zero bits of accuracy. With the `FYL2XP1` instruction, you can pass in 2-70 untruncated, and get the result with 64 bits of accuracy.

    If log(1+x) requires a special case, you might wonder about other functions. Exponentiation also has a special function `F2XM1`, which computes 2X-1; this avoids accuracy for the inverse case: exponentiation of a value near 0 creates a result near 1 with a similar loss of accuracy. Functions like sqrt, tan, and arctan don't have this problem; an argument near 0 creates a result near 0, so precision doesn't get lost.

[^15]: In the 8087, the significand has the binary point after the first bit, which is 1, so 1 ≤ significand < 2. The logarithm code has an implicit scale factor, so it makes the most sense to treat the significand as `.5 ≤ significand < 1`. The factor of 2 doesn't affect the logarithm algorithm; it is accounted for at the end.

[^16]: The following microcode subroutine implements `EXP_TO_FLOAT`, converting the exponent in `tmpA` to a floating-point value in `tmpB`. Since the exponent is biased, the code first subtracts `0x3fff` to obtain the unbiased exponent. If the result is negative, the result is complemented, and the sign is set to negative. (This is necessary since a float value uses the sign bit and a positive significand.) The `NORMALIZE_INT` subroutine shifts the value left to remove leading zeros, creating a normalized significand. The exponent of the floating-point value is determined by the number of leading zeros. An exponent of 0 is handled as a special case.

    ```
    EXP_TO_FLOAT:
    #0868 expconst 0x3fff      exponent bias value
    #0869 expConst -> Breg/rnd to b register
    #0870 adder: tmpA:exp - Breg cin=1, roundmode subtract bias from tmpA exp
    #0871 0 -> tmpB sign       clear tmpB sign
    #0872 jmp #0876 if adder pos test sign of unbiased exponent
    #0873 sumreg:frac -> Breg  if negative, complement result
    #0874 adder: zero - Breg cin=1 sumreg holds abs(unbiased tmpA exp)
    #0875 1 -> tmpB sign       set negative sign
    #0876 jmp #0885 if Sum register is zero fallthrough for negative case
    #0877 call NORMALIZE_INT   nonzero case: remove leading zeros from sumreg
    #0878 shift L -> tmpB:frac tmpB holds shifted value
    #0879 expConst -> tmpA:exp tmpA:exp = 3fff (i.e. unbiased exp is 0)
    #0880 expconst 0x403e      compute exponent of result
    #0881 expConst -> tmpB:exp
    #0882 adder: tmpB:exp - Breg cin=1 403e - leading zero count
    #0883 sumreg:frac -> tmpB:exp into tmpB exp
    #0884 return
    #0885 zero -> tmpB         exp 0 case: return 0 in tmpB
    #0886 return               end of J19
    ```

    As for the `NORMALIZE_INT` subroutine, it is shown below. It helps normalize a value that may have leading zeros. The leading zero counting circuitry determines the number of leading zeros in the sum register. To reduce complexity, the circuitry only counts leading zeros from 0 to 7. After that point, it counts leading zero *bytes*, handing groups of 8 bits at a time. Thus, leading zeros must be handled in two passes, one to remove zero bytes and one to remove the remaining zero bits. (I described the circuitry in detail [earlier](https://www.righto.com/2026/10/8087-addition-subtraction-microcode.html#:~:text=The%20leading%20zeros%20circuitry).) The total count of leading zeros is returned in the B register.

    ```
    NORMALIZE_INT:
    #0801 lzcount -> shiftcountH
    #0802 shift sumreg:frac,rnd L count byte sumreg passes value in
    #0803 shift L -> sumreg:frac,rnd
    #0804 lzcount -> shiftcountL
    #0805 shift sumreg:frac,rnd L count bit shifter has value with leading zeros removed
    #0806 shiftcount -> Breg   Breg holds number of leading zeros
    #0807 return               end of J21
    ```

[^17]: One mildly interesting feature of the logarithm microcode is that the exponent value is stored on the stack in the location of the original argument. Since the stack value is popped off and is marked as empty, this value is normally invisible to the programmer. However, it can be accessed by saving the stack to memory. Apparently, the logarithm code needed more temporary storage than the 8087's three tmp registers provided. Thus, this internal value leaks out, in a sense.

[^18]: Why is the first CORDIC pseudo-division loop handled separately? It's a tricky edge case, so only read this footnote if you dare :-) The problem is that the number of pseudo-division cycles depends on the size of the argument, while the number of pseudo-multiplication cycles depends on the first quotient bit that is set. In the best case, the first pseudo-division cycle sets the quotient bit so the counts match up. However, if the first pseudo-division cycle doesn't set the quotient bit (a wasted cycle), then there will be one fewer pseudo-multiplication cycle than expected, which would put the final exponent off by one. The exponent adjustment register, decremented at `#1358`, ensures that the final exponent is correct.

[^19]: How does the Padé approximation provide 64 bits of accuracy? The error of the Padé approximation is O(x4), so if x is around 2-16, the error is around 2-64. Note that the Padé approximation is only accurate if x is small; it needs the CORDIC loop to make the x value small, so it is not useful on its own.

[^20]: For my timing measurements, I used the arbitrary input value 0.8. The instruction time varies wildly depending on the specific value, but I wanted to get a rough idea of where the time is spent.

[^21]: The logarithm microcode uses the NaN circuit to obtain the value 1.5. The logarithm microcode also uses the circuit to obtain the value 63, when loading the loop counter at address `#1326`. That is, an NaN can also be used as the values 1.5 or 63. The trick is that NaN is defined by setting the sign bit, all the exponent bits, and the top two bits of the significand—a semi-arbitrary value that is not used by a regular floating-point number. Thus, if you put an NaN on the bus and load just a register's significand, you get 1.5, the top two bits set. However, the shift counter loads its value from the exponent bus, so it gets all 1's, i.e. 63, if loaded with NaN. Ironically, if you take the logarithm of a negative number, you *don't* get NaN; negative values are outside the allowed range for `FYL2X` so you end up with a value that is numeric but wrong.

[^22]: The microcode below performs fixed-point division. This is implemented as integer division, performing repeated shift and subtract cycles. The 8087 has hardware to assist with the division loop, so the single microcode instruction at `#0861` causes the adder to perform 63 division cycles, controlled by the hardware loop counter.

    To summarize, division is a slow operation because it takes numerous cycles. However, the 8087 can divide much faster than the 8086; the 8087 doesn't need multiple instructions to shift, subtract, test the value, update the loop counter, and loop; this all happens in hardware. Finally, this fixed-point `DIV_INT` operation is much faster than floating-point division, because it doesn't deal with exponents or special cases.

    ```
    DIV_INT:
    #0859 1L divY -> sum shift ctrl configure sum shifter for division
    #0860 #63 -> loopcounter   63 division cycles
    #0861 adder: sumreg:sign,frac,rnd, loop run adder in a loop
    #0862 adder: sumreg:sign,frac, sign -> sumReg2 save guard bit
    #0863 adder: sumreg:sign,frac, sign -> sumReg1 save round bit
    #0864 set sumShift
    #0865 adder: sumreg:sign,frac, sign -> sumReg0 save sticky bit
    #0866 quotient -> sumreg:frac,sign save quotient in sum register
    #0867 return
    ```

    The `DIV_INT` subroutine is also used by the `F2XM1` and `FPATAN` instructions. Floating-point division uses a similar division loop, but is more complicated because it processes the exponent and handles precision changes.

[^23]: The constant `3/ln(2)` is not explicitly selected by the microcode. Instead, the instruction decoding logic selects the constant for the `F2XM1`, `FYL2X`, and `FYL2XP1` instructions.

[^24]: For very small x, most of the terms of the Padé approximation are too small to matter and the trivial approximation `ln(1-x) ≈ x` can be used. Inconveniently, the result needs to be converted from natural log to base-2 log by multiplying by `1/ln(2)`. This could be done with one multiplication, except for the problem that the ROM constant is `3/ln(2)` since the main path requires the factor of 3. There wasn't room to store another constant, so instead the microcode divides by 3 and then multiplies by `3/ln(2)`. Thus, this code path uses an expensive division step just because the ROM didn't have the "right" constant (starting at address `#1373`). In other words, this code path is optimized, but it misses out on a large optimization. Note that the constant 3 is obtained from `NaN`; both have the top two significand bits set.

[^25]: The accuracy problem with values just above 1 is complicated, but I'll try to explain it. The cancellation problem is due to the CORDIC algorithm approaching 1 from below, yielding a negative value for the logarithm. This works best when taking the log of a value slightly below 1, yielding a small negative value. When applying the CORDIC algorithm to a value slightly above 1, the value must be prescaled by dividing it by 2. The CORDIC result is a negative value just less than 1. The final logarithm is computed by adding 1 to cancel out the division by 2. When you add 1 to a negative value just less than 1, you end up with a small positive value, but you lose a lot of accuracy due to cancellation. The solution is to take the log of the reciprocal of the value and then negate the result. The reciprocal of a value slightly above 1 will be slightly below 1, so it can be computed without cancellation. (This problem can also be solved by using the `FYL2XP1` instruction, which is designed for arguments near 1.) For details, see Kahan's note [Pseudo-Division Algorithms for Floating-Point Logarithms and Exponentials](https://www.arithmazium.org/library/lib/wk_pseudo_division_log_exp_may01.pdf), page 3.

[^26]: One consequence of handling `1 < significand < sqrt(2)` separately is that the factor `1+2-1` and the constant `log(1+2-1)` are not needed. This reduces the ROM size by one constant and eliminates one potential iteration from the CORDIC loop. The downside is that a division is required, which is much slower than a CORDIC iteration.

    This solves a mystery that had been puzzling me since I examined the [8087's constant ROM](https://www.righto.com/2020/05/extracting-rom-constants-from-8087-math.html#fn:log) back in 2020 and puzzled over the lack of `log2(1+2-1)`.

[^27]: I'll summarize the algebra for `FYL2XP1` here. Recall that `FYL2XP1` adds 1 to its argument. But the regular CORDIC code starts with the remainder `1-significand`. So if you call `FYL2XP1` with a negative value `-X`, it computes the logarithm of `(1+(-X))`. So the CORDIC code will start with `1-(1+(-X))`, which simplifies to `X`.

    On the other hand, if you call `FYL2XP1` with a positive value `X`, it computes the logarithm of `1+X`. This will be less than `sqrt(2)` because `X` is required to be small. Recall that in this case, the regular logarithm algorithm computes the logarithm of the reciprocal to improve accuracy. Using the reciprocal `1/(1+X)` is undesirable, though, since the entire point of `FYL2XP1` is to avoid the cancellation in `1+X` that causes inaccuracy. Instead, since the desired starting remainder is `1 - 1/(1+X)`, the expression `X/(1+X)` is used, which preserves the accuracy.

    Since it may not be obvious why `X/(1+X)` is better, I'll give an example using base 10 and 3 digits of accuracy. Suppose `X` is 0.00123. Then `1+X` rounds to 1.00 (losing all the digits of `X`) so the starting remainder, `1-1/(1+X)` ends up being 0.00, completely wrong. But if you use the formula `X/(1+X)`, you get `0.00123/1.00` = `0.00123`, which retains three digits of accuracy, even though the denominator gets truncated.

    Note that `FYL2XP1` requires `X` to be fairly small, specifically the range `0 < |X| < (2-sqrt(2))/2`. This avoids inaccuracies and corner cases that could arise with larger `X` values.

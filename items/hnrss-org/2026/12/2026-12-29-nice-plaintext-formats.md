---
title: Nice Plaintext Formats
link: https://aartaka.me/plaintext-formats.html
source: hnrss-org
published: 2026-12-29T15:18:35Z
updated: 2026-12-29T15:18:35Z
first_seen: 2027-01-01T12:34:52.232919486Z
authors:
- zdw
content: extracted
html: 2026-12-29-nice-plaintext-formats.html
remote_preview:
  url: https://aartaka.me/assets/plaintext-formats.png
  alt: Solid colors thumbnail. On it, names of numerous file formats (.PSD, .BIN etc.) are listed. Over them, there’s a schematic explosion, and, out of it “PLAIN .TXT” emerges. Around the image, camouflaged attributions to .artyom .bologov and .aartaka are scattered.
---

By Artyom Bologov

Oh, I see you disabled JavaScript. Keep up the good work, my fellow cleanweb person!

Notice that there might be trace amounts of JS, used for:

- Runnable JS code blocks
- Prettier email feedback form
- Random shuffling of “thought” cards in some posts.

JS is not required for use of the website though, it’s only enhancing the existing functionality.

![Solid colors thumbnail. On it, names of numerous file formats (.PSD, .BIN etc.) are listed. Over them, there’s a schematic explosion, and, out of it “PLAIN .TXT” emerges. Around the image, camouflaged attributions to .artyom .bologov and .aartaka are scattered.](https://aartaka.me/assets/plaintext-formats.png)

[I have already posted a plaintext-denouncing rant before](https://aartaka.me/hypertext.html). It didn’t age well as a statement, but I still prefer hypertext over plaintext. However, I also see some beauty in plaintext formats and the efforts to structure things with nothing but ASCII chars. This post is a tribute to the formats I find elegant and insightful. In their own stubbornly plaintext way.

## Nebu TSV Spreadsheets

[So Nebu is this spreadsheet editor built on UXN](https://wiki.xxiivv.com/site/nebu.html). With a really small set of operations and really simple structure. Every cell is either data or an operation. An operation is always a rectangle bounded by two cells and a single char operator. `A3:B8+`, `A1:A1=`, `X8:X33#` etc. Of operations, there are only 12:

Nebu operators (? and @ are a secret)
| Operator        | Effect                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------- |
| + (or empty op) | Sum of all cells in the rectangle                                                                   |
| -               | Difference of cells in the rectangle, top-left to bottom-right                                      |
| \*              | Product of all cells                                                                                |
| /               | Quotient of the first cell divided by the rest                                                      |
| =               | 1 if all cells in the rectangle are equal                                                           |
| !               | 1 if not all cells in the rectangle are equal                                                       |
| <               | If the cells are monotonically increasing                                                           |
| >               | If the cells are monotonically decreasing                                                           |
| #               | The number of non-empty cells in the rectangle                                                      |
| "               | Concatenate all cells, first in rows and then concatenating rows top-to-bottom                      |
| ?               | 1 if the last cell in the rect is NaN                                                               |
| @               | “Index” operator, [explained by Devine here](https://merveilles.town/@neauoire/117745205510037096) |

This set of operations is kinda enough for comfortable computing. Especially so—if you’re radically minimalist and value elegance over diminishing-returns feature sets. And this post is me enjoying exactly that.

The best part—all the spreadsheets are mere CSV/TSV files. (Did I tell you I love TSV?) So you can program in Nebu without having Nebu. And store the lightweight artifacts anywhere.

```
,,+,-,*,/
2,3,A1:B1+,A1:B1-,A1:B1*,A1:B1/
3,2,A2:B2,A2:B2-,A2:B2*,A2:B2/
2,2,A3:B3,A3:B3-,A3:B3*,A3:B3/
0,3,A4:B4,A4:B4-,A4:B4*,A4:B4/
3,0,A5:B5,A5:B5-,A5:B5*,A5:B5/
0,0,A6:B6,A6:B6-,A6:B6*,A6:B6/
7,-11,A7:B7,A7:B7-,A7:B7*,A7:B7/
-11,7,A8:B8,A8:B8-,A8:B8*,A8:B8/
-11,-13,A9:B9,A9:B9-,A9:B9*,A9:B9/
2,foo,A10:B10,A10:B10-,A10:B10*,A10:B10/
bar,2,A11:B11,A11:B11-,A11:B11*,A11:B11/
,,=,!,>,<
2,3,A13:B13=,A13:B13!,A13:B13>,A13:B13<
3,2,A14:B14=,A14:B14!,A14:B14>,A14:B14<
2,2,A15:B15==,A15:B15!,A15:B15>,A15:B15<
0,3,A16:B16=,A16:B16!,A16:B16>,A16:B16<
3,0,A17:B17=,A17:B17!,A17:B17>,A17:B17<
0,0,A18:B18=,A18:B18!,A18:B18>,A18:B18<
7,-11,A19:B19=,A19:B19!,A19:B19>,A19:B19<
-11,7,A20:B20=,A20:B20!,A20:B20>,A20:B20<
-11,-13,A21:B21=,A21:B21!,A21:B21>,A21:B21<
2,foo,A22:B22=,A22:B22!,A22:B22>,A22:B22<
bar,2,A23:B23=,A23:B23!,A23:B23>,A23:B23<
,,,,,
,,A25:C25,,,
,,,,,
0,foo,bar,A27:C27@,,
1,foo,bar,A28:C28@,,
A27:A27,foo,bar,A29:C29@,,
A28:A28,foo,bar,A30:C30@,,
```

Example spreadsheet coming with Nebu

## .INI—the Only Configuration You Need

Okay, okay, I’m biased here. But I personally think that .INI files are the best configuration format out there. Sure, they don’t have maps and types. But they can be shaped to!

There are sections, there are keys, and there are values. How to interpret values, whether to nest sections, what char to separate key-value pairs with, how to represent array values… Everything it left to the actual program using the config. Which sounds too dangerous, true. But liberating too!

I don’t like JSON—it’s syntactically noisy, structurally inflexible, and promotes unreadable configs. YAML is even worse, being almost Turing-complete. If you want Turing-completeness in your configs, just write them in Lisp or something. While I’ll hoard my .INI files.

```
[user]
	name = Artyom Bologov
	email = git@aartaka.me
[core]
	editor = ed
```

My .gitconfig

Okay, I actually need to make a review of config formats here. I must:

JSON

Too noisy

YAML

Why do you need Turing-complete configs? Also, indentation-based syntaxes are inconvenient to edit [Check out Safe YAML Monster to see the language in all its horrid glory](https://gist.github.com/taramtrampam/fca4e599992909b48a3ba1ce69e215a2)!

[HCL (HashiCorp Configuration Language)](https://github.com/hashicorp/hcl)

Quite close to Nginx configuration language (readable!) but burdened by JSON compatibility

Jsonnet, HOCON, ucl

JSON-with-shortcuts, overall quite chaotic. A good direction, but why stay with JSON even?

[KDL](https://kdl.dev)

Really nice and readable, though [the spec is pretty intimidating and expansive](https://kdl.dev/spec).

[STON (Smalltalk Object Notation)](https://github.com/svenvc/ston)

Inherits Smalltalk syntax, which is not always obvious. I wouldn’t use it outside Smalltalk world.

.env

Basically .INI, but with uglier screaming syntax

.INI

Simple, readable, and beautiful

TOML

It’s .INI, but with more data structures and features. So, if you’re dead-set on using a bloated config format and can’t afford .INI, use TOML at least?

S-expressions

Well, okay, I can tolerate one config format that’s not .INI: [S-expressions](https://en.wikipedia.org/wiki/S-expression).

## Brainfuck

Now, if we get to actual programming, what’s the simplest usable programming language? The one you can still read, but the one without all the unnecessary fancy buzzwords, that is. Brainfuck, of course. Here’s a small beauty, a string hashing algorithm in 18 characters:

```
[>]<[>[<+++>-]<<]>
```

Yes, a hashing algo in 18 chars

[I already explained why you have to adopt Brainfuck](https://aartaka.me/why-brainfuck.html). I won’t repeat myself. But, believe me, you must.

## Worth the Mention

Now, these formats are not my thing really, but people do like them too.

[calendar.txt is a way to plan things in plaintext](https://terokarvinen.com/2021/calendar-txt/) that’s super friendly to text processing but quite complex to my taste. And putting everything on one line is not really readable. [I like Devine’s brutally minimal calendar format much better](https://wiki.xxiivv.com/site/calendar.html).

[In the same bin goes todo.txt](https://github.com/todotxt/todo.txt). It’s over-engineered and hard to read and maintain by hand. Just write your own todo.txt or use some TODO management system you like. [Or just get a good notebook you’ll enjoy writing in](https://aartaka.me/uses-paper.html#notebooks).

[Don’t even get me started on Markdown](https://aartaka.me/markdown.html). It’s terrible. I wouldn’t dare touch a Markdown file. And neither should you.

[No, Gemtext is no better](https://aartaka.me/gmi-a11y.html). Although I did suggest it for project documentation once. (What naïveté…)

[Org Mode](https://orgmode.org) would be fine, if only it wasn’t that expansive and Emacs-specific. [Orgdown](https://gitlab.com/publicvoit/orgdown) fixes that, though I find it too opinionated. Still, if you have to use any non-HTML format for all your writing, it should probably be Orgdown!

There are numerous other formats and DSLs, like [cron timing format](https://aartaka.me/nncron.ru/help/EN/working/cron-format.html), and [extremely involved calendar format of remind(1)](https://linux.die.net/man/1/remind). [recutils databases are plain yet powerful](https://en.wikipedia.org/wiki/Recutils). [And PNM images are plain text too](https://en.wikipedia.org/wiki/Netpbm)! People are inventive in how minimal yet powerful formats can be! I don’t agree with some formats, but I don’t have to, right?

## Still…

I do realize that file formats exist for their own reasons, organizational and technical. And, while I don’t like YAML, I’d probably use it if the situation asked for it. [Hire me to force me into such situations](https://aartaka.me/cv.html)!

## Leave feedback! (via email)

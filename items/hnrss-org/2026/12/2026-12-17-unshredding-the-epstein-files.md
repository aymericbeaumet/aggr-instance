---
title: Unshredding the Epstein Files
link: https://thijs.net/posts/epstein-files-unshredded
source: hnrss-org
published: 2026-12-17T04:44:07Z
updated: 2026-12-17T04:44:07Z
first_seen: 2026-12-17T23:00:36.153777288Z
authors:
- dvrp
summary: 'https://jmail.world/jshred Comments URL: https://news.ycombinator.com/item?id=50930817 Points: 296 # Comments: 88'
content: extracted
html: 2026-12-17-unshredding-the-epstein-files.html
remote_preview:
  url: https://thijs.net/_next/static/media/unshredding-card.b1c8d487.png
  alt: Unshredding the Epstein Files. Handwritten paper strips stick out of a manila folder labeled EFTA00259587.pdf.
---

On August 12, 2019, FBI agents searched Little St. James, Jeffrey Epstein’s private island in the U.S. Virgin Islands. Next to a desk in Building A4, Room Q, they found shredded paper. The [evidence record](https://epstein-data.com/pdf/EFTA00276784.pdf#page=95) gives it the number 1B104. No one knows who shredded the documents, when, or why.

## What the FBI put back together

In February 2021, with Ghislaine Maxwell’s trial then scheduled for July, the FBI’s New York office [asked the lab to piece the paper back together](https://epstein-data.com/pdf/EFTA00276784.pdf#page=94). The lab received a bag labeled Item 25. Examiners selected strips with text, mounted them on 60 plastic boards, and scanned them.

[![Rows of cream, white and blue paper shreds mounted on a black board, PDF page 57, EFTA00259643](https://thijs.net/_next/static/media/doj-page-57.a3aa1a98.png)](https://thijs.net/_next/static/media/doj-page-57.a3aa1a98.png)\
[One page from the DOJ-released scans of the shredded pieces in the Epstein Files.](https://epstein-data.com/pdf/EFTA00259587.pdf#page=57)

The [lab’s May 4 report](https://epstein-data.com/pdf/EFTA00276772.pdf) describes how examiners used a program called Matchmaker to fit the scans together digitally. The program’s [project summary](https://epstein-data.com/pdf/EFTA00276784.pdf#page=77) lists 2,735 fragments in 286 groups, but most of these groups were just a few strips combined from one corner of a page.

## Using Astra to Recover the Documents

Similar to my [earlier demo](https://x.com/thijs/status/2132926162313920640) with my own shredded pages, I gave GPT-6.3 Astra the [109-page PDF (EFTA00259587)](https://epstein-data.com/pdf/EFTA00259587.pdf) and asked it to isolate out every single shred, and associate the back and front of each shred if they were two-sided. Astra created 17,637 cutouts.

I had Astra split the work across multiple agents. They could check their matches against [the FBI’s attempted reconstructions](https://epstein-data.com/pdf/EFTA00276784.pdf#page=5) and other known data online. On one staff list, two identical job titles looked right until the lines on the back showed they were in the wrong rows.

Front · two different rows

Both strips say “Carpenter.” We originally put the gold strip 22 rows too low.

Back · the same two neighbors

On the back, the gold strip fits directly below the blue one. After we swapped the two “Carpenter” strips, the front and back lined up to within about 3 pixels, down from 436. The lower placement is still tentative.

## What we put back together

We placed 8,768 of the estimated 9,772 individual pieces in the scans. You can explore 182 panels below.

Share of fragments placed

FBI 24.7%

Our reconstruction 89.7%

In the FBI’s partial reconstruction, their Matchmaker software reported an [estimated reconstruction score of 22.11%](https://epstein-data.com/pdf/EFTA00276784.pdf#page=77).

## What we censored

It’s important for us to maintain confidentiality of the victims. While most of the shreds were completely uncensored by the DOJ, if the FBI’s attempted reconstruction was censored, we also censored our recreation. We followed the DOJ’s protocol for other censorship, including emails and phone numbers.

You can [view the archive in JMail ↗](https://jmail.world/jshred) or explore below:

Loading gallery…

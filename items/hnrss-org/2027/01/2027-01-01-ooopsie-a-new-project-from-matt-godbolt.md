---
title: 'OoOpsie: A new project from Matt Godbolt'
link: https://ooopsie.dev/#program=sum-array
source: hnrss-org
published: 2027-01-01T18:32:25Z
updated: 2027-01-01T18:32:25Z
first_seen: 2027-01-01T20:25:11.738412999Z
authors:
- gidellav
content: extracted
html: 2027-01-01-ooopsie-a-new-project-from-matt-godbolt.html
remote_preview:
  url: https://ooopsie.dev/preview.png
  alt: A processor drawn in 3D, with instructions in flight between its queues, ports and caches
extra:
  content:interactive: true
---

## This program **Loading…**

Or press **Play**, below, or step with ← and →.

 Watch a modern processor juggle several instructions at once, running them out of order and guessing which way each branch will go.

About this core

Click an instruction to go to the next time it runs.

Click an instruction to go to the next time it’s fetched.

Every instruction the processor is working on right now, oldest first.

Nothing is in flight.

The processor has more registers than a program can name. Almost every new result gets a fresh one (p0, p1…), and a name in the program (`rax` on x86, say) just means the latest. Which is which is kept in the register alias table, or RAT. Click one of the processor’s own, such as p1, to follow what writes it.

|  | Newest | Retired |
|  | ------ | ------- |

## So far

How much each part of the core can hold. Make one smaller, run the program again, and see what has to wait. Or make them all huge, and see what’s still in the way! The Stats tab keeps score.

## What the L1 data cache holds

A column for each set, a square for each way. With many sets, there are two rows of columns.

About these caches

Swap the processor’s caches for different ones, and run the program again. The core stays the same. Puddle Lake’s and the 65OoO2’s caches are made up. The others follow published measurements, with our own estimates where there aren’t any, so you can see how one core gets on with another’s.

Start from

## See what’s on the chip

Ken Shirriff photographs old chips through a microscope, and works out what the transistors do.

## How to read the scene

## Micro-ops and marks

## Registers, caches and predictors

## When something happens

## In the pipeline diagram

## Watch Matt explain it

Matt Godbolt, OoOpsie’s executive producer, has made quite a few videos. The numbered days are from the [Advent of Microarchitecture](https://www.youtube.com/playlist?list=PLN7owJBX-Fcc), a short one for each part of an x86 processor. Those on Computerphile are a gentler start.

## Read the people who worked it out

Most of what’s known about these chips was found by timing them. These are good places to start, and have many more.

## Read more on Wikipedia

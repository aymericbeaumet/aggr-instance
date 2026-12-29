---
title: The recovery of the Morris Worm's original source code, after 38 years
link: https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm
source: hnrss-org
published: 2026-12-28T22:13:22Z
updated: 2026-12-28T22:13:22Z
first_seen: 2026-12-29T02:53:34.169360670Z
authors:
- WaluigiBSOD
labels:
- cybercrime
- malware analysis
content: extracted
html: 2026-12-28-the-recovery-of-the-morris-worm-s-original-source-code.html
remote_preview:
  url: http://static1.squarespace.com/static/5a01100f692ebe0459a1859f/5a01202be2c48324aeddc117/6b2ffabc29f7a7102129a8d5/1798488052596/simulation-1in7-vs-0in7.gif?format=1500w
---

*This blog post was authored by Sebastian Garcia (eldraco), on December 28th, 2026*

It was over two years ago that I started reading again about the Worm that took down the Internet in 1988. The more I read about it, the more it fascinated me. I spent countless of hours reading and researching about it, until I came down to an almost incredible discovery: In 38 years, no researcher had ever seen the original source code of the most famous worm in history. Not the people who analyzed it in 1988. Not the people who wrote the books. Not the people who teach it.

The code was obtained for Robert Morris's trial, declared too dangerous, and then lost. Everything we know about the Morris Worm comes from decompilations.

This is the story of how I found it, and the truth it revealed: the real reason the worm took down the Internet is not the one everybody repeats.

*\[This research was presented in the* [*40th Chaos Communication Congress (40C3)*](https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/)*\]*

## The Modern Security World Starts Here

The Internet Worm, in many aspects, was the first. It was the first worm on the Internet. It brought the first buffer overflow exploited in the wild. It is the first recorded NOP sled. It is the first peer-to-peer malware. It is the first multi-architecture malware. It is the first DoS on the Internet. It led to the creation of the first CERT. The modern security world starts here.

There are things we know about the worm, that “everyone” knows. And you probably know this one too: the Morris Worm took down the Internet because of a mistake in its reinfection ratio. One in seven copies didn't check whether the computer was already infected, so computers filled up with worms and died.

**I knew it too. It is in every history of cybersecurity. The only problem is that it is wrong.**

## One decompilation, and it doesn't work

There is exactly one decompilation of the worm on the Internet: the one on the [CERIAS FTP site at Purdue](http://ftp.cerias.purdue.edu/pub/doc/morris_worm/). Every other copy you find is a copy of that one.

To understand what the worm was doing I started there. However, when you read it, it falls apart:

- **It is censored.** `crypt()` and two host functions were emptied on purpose: *"These might not be copyrighted, but I'm not taking the chance."*

- **Pieces are missing.** Reading network interfaces and routes, resolving host addresses, reading sendmail replies: they were empty or cut short. *"Fill in exact code later. It's pretty boring."*

- **It is broken on purpose.** It throws away every password hash, 11 of the 432 built-in passwords are missing, and the sendmail attack cannot work.

It is a useful guide to some of the worm behavior, but it isn't the worm. To understand it in full, I needed the original. How hard could that be?

## The Hunt Begins

I started by imagining that someone, somewhere, still had it. The question was who. Who in the world could still have the source code of the worm?

Having read all the original reports and papers back from ‘88, I made a list of more than 30 people who were involved in any way with the analysis of the worm. I wrote to all of them with the same opening:

> *"Hi. You don't know me, and this is going to sound weird, but I'm searching for the original source code of the Morris worm of 38 years ago."*

Some answered.

- **Gene Spafford** wrote back during his sabbatical. He had archived the code to tape in the late 1990s. About 15 years ago, when they were about to retire the tape reader, they found that *"the tape had become unreadable."*

- **Mark Eichin** told me that the defenders of 1988 had done *"a surprisingly good job of keeping the raw materials offline."* He also didn't have it.

- **Keith Bostic** said, *"I have it; it's just not easily available to me,"* and told me to write again if nobody else came through. I did. He searched, but there was no luck: *"Bad news \[...\] I did not squirrel that stuff away."*

- **Phil Lapsley** offered to ask the people he was still in touch with, and then went digging himself. *"I have three outputs of gcore on a vax."* Three memory dumps of the worm, captured while it was running! For a moment I thought that was it. Then he said that the *"gcores don't include the text segment."* The program code was not in the files.

Then I remembered reading the report that Cornell University wrote about the incident. The report included six more authors that I had not yet approached. Unfortunately, three had passed away in recent years. One was unreachable. The last, David Gries, answered:

> *"Sebas, I'm 87 years old, extremely retired, I have no idea if that exists, and even if I know, I don't have the energy to search for it."*

That one stayed with me. I could feel what it would mean not to have the energy. It was up to us to recover this piece of our history.

## Two Thousand Cubic Inches

I didn't want to give up. I remember there had been a trial, and trials leave records. Many organisations and agencies were involved, and I realised that one of them, which I cannot name now because I don’t have the authorisation, might have had access. So I sent the weird email again.

> *"Hi. You don't know me, and this is going to sound weird, but …”*

It was some time before I heard back from them. Then the answer came:

> *"I believe we may have something. Check the description."*

The description mentioned they had a list of papers and items from the trial. Curiously though, it said that “It all fit in **about 2,000 cubic inches**.”

“What does it mean?” I thought.

Then it clicked. **Boxes. They had boxes.**

I told my wife we were going to the US to scan boxes of paper. Then I read the inventory more carefully: they have **two magnetic tapes**, a 9-track ½" reel and an 8mm data cartridge.

New plan. Ship an old computer, a SCSI board, an old tape reader, a cleaning tape and spare tapes to practice on, so we wouldn't destroy the originals.

When I told them about my plan, they answered me: *"Sebas, no one touches these things, nor gets into the place where they are. Only we can touch them."*

*"So... how can we do it?"*

*"I think someone made a copy of the tapes."*

That got me very anxious, and some time later, an email arrived with a link! I rushed to download and I opened it:

And there it was. After 38 years, I had the original source code of the Morris Worm.

I was on holidays when it arrived. I could not believe it, and I enjoyed every single day of those holidays.

Some of those files, like the `Makefile`, the binaries `don.oo`, `mkwds` and `zs`, and the sources of `mkwds.c` and `zs.c`, had never been seen outside the investigation. The rest had only been known through the decompilation, never with their real comments and debug code.

## Three Hundred Files, and a Password

The package had around 300 files: original binaries of the worm, the Berkeley decompilation, encrypted files, programs, articles and letters. And the best part: **six versions of the worm**, because Robert made tar backups of his work.

Those backups were encrypted with the Unix `crypt` command. They were readable only because, in November 1988, Dean Krafft at Cornell broke the encryption.

He didn't need the password. He guessed what was inside: these were C files, and a C file starts with `#include`. So the first eight encrypted bytes, `2a ba ac af aa e1 b5 cc`, had to be `#include`. Each guessed letter reveals a little of how the machine inside `crypt` is wired. Guess enough letters and you have rebuilt the machine and can decrypt everything. He used a tool made for exactly this, the Crypt Breakers' Workbench.

Later, at the trial in January 1990, Dean asked Robert what the password had been.

*"It's in the dictionary*." Robert said.

The password was `simple`.

## What the Source Code Told Us

With the original files, I could finally see things nobody had seen before. Understand what maybe no one understood before about the worm. Here are the five that surprised me most.

## We Can Watch the Worm Being Built

The six backups run from October 15th to November 2nd, 1988, and each one shows a step:

## The First Buffer Overflow, in its Original Form

Among the files is `fhack.c`, dated October 7th, 1988: a working remote exploit for `fingerd`. It sends a 536-byte request into a 512-byte buffer. Inside there is a 400-byte NOP sled, 28 bytes of VAX code that run `execve("/bin/sh")`, zeros to fill the buffer, and 24 bytes that rebuild a valid VAX call frame, with the return address pointing into the sled.

**This is the first buffer overflow exploited in the wild.**

## The Worm Hid Itself Inside its Own Code

Regarding the three gcore files Phil sent, we learned a lot from them. On the night of the attack, at 20:51 on November 2nd, someone at Berkeley captured three running worms on a VAX. Inside we found the network the worm had mapped, the hosts it had learned to trust, and the password file it was cracking. Each worm was frozen in the middle of something different. One was computing DES for a password guess. One had just broken into a machine and was waiting for a shell. One was attacking a host called `ernie`, even though it had already been told to quit.

But there were also two big blocks of unexplained binary data. They turned out to be **the worm itself**: `sun3.o` and `vax.o binaries`, ready to infect the next Sun-3 and the next VAX, obfuscated with XOR. They stayed hidden for 38 years.

The key is the first 10 bytes of the compiled code of the very function that does the XOR. With it, we recovered **six new binaries**.

## Was There a Second Coder?

For some time there were rumours that part of the code seemed to be programmed by someone else. Since we had the code that Robert typed, we measured the programming style of every source file: spacing, `return()` forms, tabs, comments, identifiers, error handling, and how each file changed from one backup to the next. The worm is remarkably consistent. All 1,318 control statements seem to be written by one author only.

Except in one place: the inner loop of the file ‘`don.o'`, a super-optimized `crypt()` function, more than 10% faster than the standard one.

Curiously, the `don` file has a strange history. On October 14th, an encrypted file appeared in the home folder of Robert, and minutes later a Sun 4 `don.o` appears. This is strange since the worm only works in Sun 3 and VAX. On November 2nd, a Sun 3 binary, `don.o`, appears in the final worm with no source next to it. Only the final version links it.

On November 17th, the investigators found an encrypted `don.cr` file that decrypts to C source. While the worm never used a space between the function names and the parentheses, like in `if(x)`, the code in `don.c` only uses spaces, like in `if (x)`.

So was there a second coder? Maybe. We don't know. Was the code copied? It is inconclusive.

## The Bug That Really Took the Internet Down

When the worm went out of control, Robert told a friend: *"I made a mistake."* In court he said *"Yes, I certainly made an error in judgement."* Since then, everyone has repeated that the 1/7 ratio killed the Internet.

In 1988, some professors asked: *why didn't he simulate it?*

Well, we did.

We built a simulation of the Internet as if it were 1988: 60,000 hosts in the main organizations and subnetworks, with the real connections between them. We implemented every feature of the worm and calibrated the simulation to reproduce what we know of the real event: number of hosts infected, where, in which moment. Then we set the ratio to 0/7, so that every single worm checks every time if there’s a previous infection.

**The Internet still dies.**

Here is why. When two worms meet on a computer, one of them is marked to “die”. But it doesn't die right away. Before it quits, a worm “marked to die” keeps attacking, with exploits and with every password it has cracked. Meanwhile, the copies that skipped the check keep arriving. And a marked worm needs **about 23 minutes** to actually die.¹

What matters is the race between new infections arriving and old worms dying, and the worm was losing that race by design.

> **The real bug was not the 1/7 ratio. The real bug was that the worm was doing too many things that took too long; meanwhile other worms got in, saturating the compromised hosts.**

It seems Robert imagined a bigger Internet and faster computers. He built a worm for an Internet of the future. He got it wrong, on a problem most of us would also have gotten wrong, because nothing like it had ever been done before.

I like to think that it is not that Robert broke the Internet, but the Internet failed him.

## The Code is Public

I wanted us to recover a past of our history. To start righting the pieces of our history that we got wrong all these years because we did not know. I wanted to do it right, and I wanted to give us the best shot to really preserve our past. Which is why the only place I could think of was the [Internet Archive](https://archive.org/). For over two decades, the Internet Archive has been collecting, preserving, and sharing our cultural artifacts: books, news, websites, videos, software, malware, games, and more.

I contacted and worked closely with them to release the original source code, binaries and files of the Morris Worm, for the first time, at archive.org.

## Conclusion? Write the Weird e-Mail

I went looking for code. I found people, a past that is fragile, and a story we had been telling wrong for 38 years. All of it started with one email: *"Hi, you don't know me, and this is going to sound weird, but…"*

There is more lost code and lost history out there. Tapes become unreadable. Copies are not kept. Boxes sit in rooms nobody enters. The people who lived it are still here, for now.

So write the weird email.

## Thanks

This research would not have been possible without the support of Veronica Valeros, the Stratosphere Lab team, Phil Lapsley, Gene Spafford, Mark Eichin, Keith Bostic, David Gries, Cornell University for making the backups in 1988, MIT and Berkeley, the anonymous organization for keeping them alive for 38 years, and the Internet Archive.

*This research was conducted by Sebastian Garcia, aka eldraco ·* [*eldraco@gmail.com*](mailto:eldraco@gmail.com) *· eldraco.bsky.social*

¹ A rough estimate. About 15.5 minutes are just the waiting in its main loop, as Donn Seeley calculated in 1989. On top of that comes the password cracking, about 18 guesses per account. On a machine with 271 accounts, that is roughly 4,900 `crypt()` calls: about 2 minutes on a fast VAX 8600, and about 7 minutes on a typical 1988 machine like a VAX-11/780 or a Sun-3. It grows with the number of accounts.

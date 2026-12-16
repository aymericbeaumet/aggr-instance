---
title: Advent of NT 4
link: https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html
source: lobste-rs
published: 2026-12-12T19:49:52Z
updated: 2026-12-12T19:49:52Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- movq.de via indigo
labels:
- programming
- retrocomputing
summary: Comments
content: extracted
html: 2026-12-12-advent-of-nt-4.html
remote_preview:
  url: https://movq.de/blog/postings/2026-12-12/0/t/desk.webp.jpg
  alt: 'desk.webp: Photo of my desktop: Strong orange colors, IBM Model M keyboard, 19 inch monitor showing Winamp and a command line on NT 4. There is some Christmas decoration. And a little snowman. :-)'
---

[blog](https://movq.de/blog/) - [git](https://movq.de/git/) - [desktop](https://movq.de/desktop/) - [contact](https://movq.de/contact.html)

* * *

2026-12-12

*Needless to say: This blog post contains spoilers.*

* * *

[![desk.webp: Photo of my desktop: Strong orange colors, IBM Model M keyboard, 19 inch monitor showing Winamp and a command line on NT 4. There is some Christmas decoration. And a little snowman. :-)](https://movq.de/blog/postings/2026-12-12/0/t/desk.webp.jpg "Photo of my desktop: Strong orange colors, IBM Model M keyboard, 19 inch monitor showing Winamp and a command line on NT 4. There is some Christmas decoration. And a little snowman. :-)")](https://movq.de/blog/postings/2026-12-12/0/desk.webp)

In previous years of [Advent of Code](https://adventofcode.com/):

- 2021: First year I participated. Rust, Python, C.
- 2022: Rust only.
- 2023: [C on 16-bit real-mode DOS](https://movq.de/blog/postings/2023-12-25/0/POSTING-en.html).
- 2024: [Java 1 on OS/2 Warp 4](https://movq.de/blog/postings/2024-12-25/0/POSTING-en.html).
- 2025: [Python 1.5.2 on SuSE Linux 6.4](https://movq.de/blog/postings/2025-12-12/0/POSTING-en.html).

Continuing my "tradition" of giving the event a retro theme, I'm going for *Java 1.3.1 on Windows NT 4* this year. Once more, I'm doing it on my Pentium 133 from 1997 which currently has 64 MB of RAM.

(For some of the early days, I also wrote a puzzle solution in Rust. This began to feel like a chore, though, so I stopped eventually.)

As usual, there's a stripped-down version of my code available in the [advent-of-code](https://movq.de/git/advent-of-code) repo. The code is often dirty, as is customary for Advent of Code solutions. On the other hand, that repo (should) contain(s) explanations for the actual puzzles -- while this blog post is a bit "meta" and talks more about NT 4 and the event itself.

* * *

Table of contents:

- [1  Why Windows NT 4? Why Java again?](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#why-windows-nt-4-why-java-again)
- [2  Setup and software](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#setup-and-software)
  - [2.1  Basic NT 4 setup and data exchange](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#basic-nt-4-setup-and-data-exchange)
  - [2.2  Development environment](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#development-environment)
  - [2.3  Accessing the AoC website from NT 4](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#accessing-the-aoc-website-from-nt-4)
  - [2.4  Goodies](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#goodies)
- [3  The puzzles](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#the-puzzles)
  - [3.1  Day 1: Choo choo](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-1-choo-choo)
  - [3.2  Day 2: Mouse wheel and taskbar woes](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-2-mouse-wheel-and-taskbar-woes)
  - [3.3  Day 3: gVim 5.0](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-3-gvim-50)
  - [3.4  Day 4: Stupid construction site -- Advent of Bathroom](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-4-stupid-construction-site-advent-of-bathroom)
  - [3.5  Day 5: Oh, you can resize that console ...](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-5-oh-you-can-resize-that-console)
  - [3.6  Day 6: Aaaaaaaaahhhhhhhhhh](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-6-aaaaaaaaahhhhhhhhhh)
  - [3.7  Day 7: There has got to be one of those](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-7-there-has-got-to-be-one-of-those)
  - [3.8  Day 8: Relax](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-8-relax)
  - [3.9  Day 9: Almost DNF'd](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-9-almost-dnfd)
  - [3.10  Day 10: Rising star](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-10-rising-star)
  - [3.11  Day 11: To infinity and beyond](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-11-to-infinity-and-beyond)
  - [3.12  Day 12: ... almost DNF'd again](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#day-12-almost-dnfd-again)
  - [3.13  Results](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#results)
- [4  Conclusion](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#conclusion)
  - [4.1  Java 1.3 and NT 4](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#java-13-and-nt-4)
  - [4.2  The Advent of Code event](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#the-advent-of-code-event)
  - [4.3  Goodbye](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#goodbye)
- [5  Appendix](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#appendix)
  - [5.1  Assorted photos](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#assorted-photos)
  - [5.2  Other people doing cool stuff in 2026](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html#other-people-doing-cool-stuff-in-2026)

* * *

## 1  Why Windows NT 4? Why Java again?

[![windowsnt4-disks-1.webp](https://movq.de/blog/postings/2026-12-12/0/t/windowsnt4-disks-1.webp.jpg "windowsnt4-disks-1.webp")](https://movq.de/blog/postings/2026-07-10/0/windowsnt4-disks-1.webp) [![windowsnt4-disks-2.webp](https://movq.de/blog/postings/2026-12-12/0/t/windowsnt4-disks-2.webp.jpg "windowsnt4-disks-2.webp")](https://movq.de/blog/postings/2026-07-10/0/windowsnt4-disks-2.webp)

Well, I first wanted to use Windows 2000: That was the best version of Windows ever, if you ask me, and I used it quite a bit in the early 2000s.

*But* that P133 is a little bit too slow for Win2k. This box originally came with Windows 95b, and it shows. A P133 with 64 MB RAM is literally [the minimum requirements](https://web.archive.org/web/20040419035451/http://www.microsoft.com/WINDOWS2000/professional/evaluation/sysreqs/default.asp) for Win2k. What I actually used Win2k on was a Pentium 3 with 500 MHz -- a whole different beast. It *works* on the P133, but it isn't great.

I got NT 4 [in 2026 for a few bucks](https://movq.de/blog/postings/2026-07-10/0/POSTING-en.html#1996-windows-nt-4-workstation), and it felt like a suitable replacement. It's more stable than 95 and faster than 2000. (And I certainly didn't want to go with 98, which, [as we know](https://movq.de/blog/postings/2026-06-25/0/POSTING-en.html), is quite wonky on this machine.)

Also, I never used NT 4 before, so it was an interesting "new" thing to explore. You know, Internet Explorer 2.0 and all those things. :-)

That said, I'm obviously not happy with this being *proprietary software*. I'll most likely switch to [Free Software](https://en.wikipedia.org/wiki/Free_software) again in upcoming years. The SuSE Linux thing in 2025 was pretty damn cool.

As for Java, well, I already used it in 2024 on OS/2 and, yes, that was a bit tiring sometimes. But I somehow still like this language. And 1.3 is quite a bit newer than 1.0, so let's see how that goes. And it was easy to get a JDK running on NT 4. And I was a bit lazy -- being able to reuse my little framework from 2024 was a nice bonus. And ... ah, why the heck not. :-)

Oh, *and*: I can always just take the Java code that I wrote on NT and run it on my Linux box without any modification. So when a puzzle solution seems to take too long on the old machine, I can just run it on my laptop to see if it actually works. That's a *big* plus.

Java 1.3.1 might not be the most "period-correct" thing to use. NT 4 is from 1996 and Java 1.3.1 is from 2000, so it's a little off. Four years was an eternity back then. I couldn't find a better alternative, though, at least none that I can afford (I like to use only original software that I own for these events -- or Free Software, of course).

*-- edit: Or maybe it was? Java 1.3 was released May 8, 2000, and NT 4's successor, Windows 2000, was released February 17, 2000. It took a while for people to upgrade. So maybe there were indeed quite a few NT 4 boxes running Java 1.3? Dunno, I was on Windows 98 at that time. :'-)*

## 2  Setup and software

### 2.1  Basic NT 4 setup and data exchange

Installing NT 4 was easy. I didn't take any notes, it just worked.

If you look closely at [the photo of the CDs above](https://movq.de/blog/postings/2026-07-10/0/windowsnt4-disks-2.webp), you'll notice that it says "Service Pack 2". And that's what I used. NT 4 got a lot more SPs than that (up to "SP 6a"), but I wanted to get the experience of *those* CDs.

More interesting was how to exchange data between the NT box and my Linux laptop. I ended up using a Samba client on Linux to mount the directory directly from the NT box:

```
sudo mount \
    -t cifs \
    -o vers=1.0,username=Administrator,domain=ARBEITSGRUPPE,password=,uid=1000,gid=100,noserverino,cache=none \
    //pluto/aoc2026 "$MP"
```

And then `rsync` to copy the data into the Git repo. `rsync` really needed these options:

```
--no-owner --no-group --no-perms --inplace
```

Otherwise, ghost files would appear on NT. :-) NT doesn't like temporary files with 0000 permissions and things like that. You end up with files that you can't delete anymore or only after a reboot.

I didn't have much luck getting [CVS](https://movq.de/blog/postings/2025-05-21/0/POSTING-en.html) to run on NT 4, so it was just Samba instead.

At least this was my initial setup. See below.

### 2.2  Development environment

There's not much to it. Simple "editor + compiler in a terminal" setup. Although I do regret a bit that I only made console programs: With Java, it would have been very easy to make GUI ones. Maybe next time.

[![proton-and-prompt.png: Screenshot of NT 4, showing the Proton text editor and a compiler run. I intentionally made a mistake in the code to demonstrate how compiler errors will show up.](https://movq.de/blog/postings/2026-12-12/0/t/proton-and-prompt.png.jpg "Screenshot of NT 4, showing the Proton text editor and a compiler run. I intentionally made a mistake in the code to demonstrate how compiler errors will show up.")](https://movq.de/blog/postings/2026-12-12/0/proton-and-prompt.png)

I first went with [Proton 3.2](https://movq.de/blog/postings/2026-12-12/0/proton32de.tgz) as a text editor. Again, this is an anachronism because it's from 2002 (I think -- the `mtime` of my archive dates it at 2003). But it's relatively fast, it has syntax highlighting, and you can configure it quite a bit.

Starting with day 3, I switched to [gVim 5.0](https://movq.de/blog/postings/2026-12-12/0/gvim50.zip) (from 1998) -- more on that below where I talk about day 3:

[![vim-and-prompt.png: Screenshot of NT 4, similar setup as before but with Vim.](https://movq.de/blog/postings/2026-12-12/0/t/vim-and-prompt.png.jpg "Screenshot of NT 4, similar setup as before but with Vim.")](https://movq.de/blog/postings/2026-12-12/0/vim-and-prompt.png)

Compiling and running the code is done with a little batch file. That's one of the cool things about Java: You can just do `javac Bla.java` and it'll figure out almost everything on its own. It'll even skip recompiling classes if that's not needed.

Getting the Java docs was pain, though. They're not freely available for version 1.3.1. I had to make an Oracle account ... Seriously? Ugh. At least you then get a ZIP file with locally browsable HTML files. Internet Explorer 2 doesn't support HTML frames yet -- luckily, that's not strictly required to view the docs.

[![docs1.png: Screenshot: Global index of Java 1.3.1 docs.](https://movq.de/blog/postings/2026-12-12/0/t/docs1.png.jpg "Screenshot: Global index of Java 1.3.1 docs.")](https://movq.de/blog/postings/2026-12-12/0/docs1.png) [![docs2.png: Screenshot: Index of API reference.](https://movq.de/blog/postings/2026-12-12/0/t/docs2.png.jpg "Screenshot: Index of API reference.")](https://movq.de/blog/postings/2026-12-12/0/docs2.png) [![docs3.png: Screenshot: API docs of java.util.Vector class as an example.](https://movq.de/blog/postings/2026-12-12/0/t/docs3.png.jpg "Screenshot: API docs of java.util.Vector class as an example.")](https://movq.de/blog/postings/2026-12-12/0/docs3.png)

I'm not redistributing either the JDK or the docs. You have to get that from Oracle yourself.

### 2.3  Accessing the AoC website from NT 4

I used my Flask proxy from previous years (`http-proxy.py` in the repo). And also just like previous years, this was only meant to access puzzle *data* (my puzzle inputs and the example test cases). I viewed the actual website on my Linux laptop as usual and read the instructions there -- because I like that website very much and I don't want to view just a mangled version of it. It's part of the event for me.

I only opened the puzzle instructions pages on NT to copy the test cases to a local file.

[![proxy-on-nt1.png: Screenshot of the NT box: Day overview of my proxy.](https://movq.de/blog/postings/2026-12-12/0/t/proxy-on-nt1.png.jpg "Screenshot of the NT box: Day overview of my proxy.")](https://movq.de/blog/postings/2026-12-12/0/proxy-on-nt1.png) [![proxy-on-nt2.png: Screenshot of the NT box: Instructions of day 03 as seen through the proxy.](https://movq.de/blog/postings/2026-12-12/0/t/proxy-on-nt2.png.jpg "Screenshot of the NT box: Instructions of day 03 as seen through the proxy.")](https://movq.de/blog/postings/2026-12-12/0/proxy-on-nt2.png) [![laptop-and-nt.webp: Photo of my Linux laptop (showing the AoC website) and the NT box (showing the proxy in IE 2).](https://movq.de/blog/postings/2026-12-12/0/t/laptop-and-nt.webp.jpg "Photo of my Linux laptop (showing the AoC website) and the NT box (showing the proxy in IE 2).")](https://movq.de/blog/postings/2026-12-12/0/laptop-and-nt.webp)

Oh, do you see those window decorations of IE 2? The icon indicates that the window is maximized, but the usual frame is still visible. That's a quite annoying bug and it only happens for the *first* IE 2 window. If you click on "File", "New window", that new window behaves like a normal maximized window should.

### 2.4  Goodies

Winamp! Music! Yay!

[![winamp.mp4](https://movq.de/blog/postings/2026-12-12/0/t/winamp.mp4.jpg "winamp.mp4")](https://movq.de/blog/postings/2026-12-12/0/winamp.mp4)

The cool thing: It's still able to play MP3 streams from the network. And since I use [mpd](https://www.musicpd.org/) on my Linux boxes, I can stream music from there, so I don't need to clutter the small HDD of my old box with MP3 files. mpd has a builtin HTTP output:

```
audio_output {
    type         "httpd"
    name         "mpd-stream"
    encoder      "lame"
    port         "2026"
    bitrate      "128"
    format       "44100:16:1"
    max_clients  "0"
}
```

Soundtracks of the month were [Underworld's](https://en.wikipedia.org/wiki/Underworld_\(band\)) [Dubnobasswithmyheadman](https://en.wikipedia.org/wiki/Dubnobasswithmyheadman), [Second Toughest in the Infants](https://en.wikipedia.org/wiki/Second_Toughest_in_the_Infants), and [Beaucoup Fish](https://en.wikipedia.org/wiki/Beaucoup_Fish).

[![musiccds.webp: Photo of those three CDs stacked on top of each other, keyboard and mouse in the background.](https://movq.de/blog/postings/2026-12-12/0/t/musiccds.webp.jpg "Photo of those three CDs stacked on top of each other, keyboard and mouse in the background.")](https://movq.de/blog/postings/2026-12-12/0/musiccds.webp)

Well, except for day 1 where I was following [Veloxx](https://www.reddit.com/r/adventofcode/comments/1y8v039/psa_live_housetechnotrance_dj_veloxx_will_be/)'s stream:

[![veloxx-first-day.mp4: Camera pans across three subjects: My Linux laptop playing the Veloxx stream, the Windows NT 4 login screen, the PC case of the P133 where NT 4 is running on.](https://movq.de/blog/postings/2026-12-12/0/t/veloxx-first-day.mp4.jpg "Camera pans across three subjects: My Linux laptop playing the Veloxx stream, the Windows NT 4 login screen, the PC case of the P133 where NT 4 is running on.")](https://movq.de/blog/postings/2026-12-12/0/veloxx-first-day.mp4)

## 3  The puzzles

### 3.1  Day 1: Choo choo

Haha, yeah. This would have been super easy to do in a language like Python. In old Java, though, you can't even sort a `Vector` directly (but at least there's `java.util.Arrays.sort()` now, unlike [in 2024 on Java 1](https://movq.de/blog/postings/2024-12-25/0/POSTING-en.html#day-1-oops)).

And I already had to fight NT's Samba. Had to reboot the NT box because there were deadlocked files that couldn't be deleted anymore ... *Fetching* data from NT works, but *pushing* data from Linux to NT with rsync over Samba is meh. I thus tried to avoid that. When I needed to push data, I'd make a ZIP file and extract it on the NT box.

The puzzle itself was an easy starter puzzle -- unlike [day 1 in 2025](https://adventofcode.com/2025/day/1), which had a lot of people a bit confused, especially considering that this was *the first puzzle* of that year. :-)

[![day01.webp: Day 01: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day01.webp.jpg "Day 01: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day01.webp)

And weeeee, there's a little train.

[![day01-train.png: Screenshot the AoC calendar so far: A little ASCII train has left the village.](https://movq.de/blog/postings/2026-12-12/0/t/day01-train.png.jpg "Screenshot the AoC calendar so far: A little ASCII train has left the village.")](https://movq.de/blog/postings/2026-12-12/0/day01-train.png)

### 3.2  Day 2: Mouse wheel and taskbar woes

It's starting to annoy me that IE 2 does not support mouse wheel events. You literally have to click and drag the scrollbar. :'-) And the "grace areas" were different back then: If -- during a drag operation -- you moved the mouse too far away from the scrollbar, it would snap to its original position. Or maybe that's a Windows thing in general? No idea. This means that your drag-and-drop operation would have to be pretty "precise" -- or rather, more precise that I'd like it to be.

And, as with Windows 95, you can't click on the taskbar to minimize or maximize a running program. That is a feature that came with Windows 98. So I always have to reach for the tiny little "minimize" button in the title bar. Yikes. See this comparison:

[![95-98-taskbar.mp4: Video: First Windows 95, then Windows 98.](https://movq.de/blog/postings/2026-12-12/0/t/95-98-taskbar.mp4.jpg "Video: First Windows 95, then Windows 98.")](https://movq.de/blog/postings/2026-12-12/0/95-98-taskbar.mp4)

I ended up using `Alt+Tab` a lot.

The puzzle was an interestingly smooth ramp-up in difficulty compared to yesterday. And I also reused some code from yesterday (for counting the chars in a string). Are we going to see more of that? Will the 2026 puzzles build on each other again, maybe a little bit like Intcode in 2019?

Anyway, after having finished my Java program, I read up on other people's code and realized that there was a *much* easier solution. :-)

[![day02.webp: Day 02: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day02.webp.jpg "Day 02: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day02.webp)

### 3.3  Day 3: gVim 5.0

I couldn't resist. I'm a [Vim](https://vim-classic.org/) fangirl and I've built up so much muscle memory over the years, it really is my comfort zone. Proton isn't *bad*, but Vim is *better*.

So, with a bit of help from [DoomQuakeKeen](https://toot.gnous.eu/@doomquakekeen), I dug up [gVim 5.0](https://movq.de/blog/postings/2026-12-12/0/gvim50.zip) from the Internet Archive. That was the first version of Vim to have syntax highlighting and, by the way, it's from *1998*. This fits the Windows NT 4 time frame much better than Proton (which is from ~2002). It's about two years older than Vim 5.6, which I used [last year on SuSE 6.4](https://movq.de/blog/postings/2025-12-12/0/susepy.png).

I admit that this kills "the Windows experience" a bit. I didn't use Vim during my *early* Windows days, only much later at a job. Must have been Vim 6 or 7 on Windows Server 2003 or something like that. So, "Vim on Windows" isn't exactly a source of nostalgia for me. But it's *way* more comfortable to use.

As for the puzzle itself: A grid! I love grids. :-)

The initial program for part 2 wasn't particularly fast on the old Pentium (2.5 seconds), but I couldn't be bothered to speed it up at first (did it later on anyway). Besides, on my i7-3770 from 2013, it only takes 60 ms. My (initial) Rust version, which used the same algorithm, took 20 ms on the i7. So, by modern standards, it's still pretty fast.

[![day03.webp: Day 03: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day03.webp.jpg "Day 03: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day03.webp)

### 3.4  Day 4: Stupid construction site -- Advent of Bathroom

Oh my god.

This puzzle required a fair bit of thinking. It really didn't help that there's this super annoying construction site directly in front of the building I'm living in. The only place in my appartment where it's "kind of quiet", is my bathroom. Hence ... that's my favorite place now ...

Part 2 takes about a minute on my 30-year-old Pentium 133. Still okay-ish, I guess. It's 200 ms on my i7-3770 from 2013, which is also already over 13 years old, so I guess this still counts as a "fast enough" solution.

Interestingly, my initial Rust version -- which was basically a 1:1 port of the Java code -- was *slower* than Java: About 300 ms for Rust vs. 200 ms for Java. I got the Rust code down to about 180 ms by pre-allocating a `Vec`, which then gets reused many times in a loop. Hmm.

[![day04.webp: Day 04: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results. It took me so long this time that the room is in broad daylight.](https://movq.de/blog/postings/2026-12-12/0/t/day04.webp.jpg "Day 04: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results. It took me so long this time that the room is in broad daylight.")](https://movq.de/blog/postings/2026-12-12/0/day04.webp)

Of course, people smarter than me (and presumably in a quieter environment, \*coughcough\*), like [HexTree in his video on this puzzle](https://www.youtube.com/watch?v=zWv-hwSWL10), found better ways. Porting his approach to Rust runs in about 30 ms. (I kept my original version, though.)

### 3.5  Day 5: Oh, you can resize that console ...

The puzzle itself was mostly straightforward. :-) (Get the pun? Get it?)

Couldn't resist to make an `Operator` interface and have a few classes implement that. Java style, whoop whoop.

I went with `HashSet`s to eliminate duplicates, but in hindsight: A simple array with 10k slots would have sufficed and it probably would have been much faster. You can't store a primitive type like `int` in such a set, so you have to construct a whole `Integer` object even just for checking if an entry already exists in the set. That's costly.

[![day05.webp: Day 05: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day05.webp.jpg "Day 05: Photo of NT 4, a text editor in the background and a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day05.webp)

Also, this was the day that I realized that, uhm, you can resize the command line window. It's right there in the settings. Huh. You can even configure a *scrollback buffer*, which is extremely helpful. Almost feels like a UNIX terminal now.

[![nt4resize.png: Screenshot of NT 4, settings window of the command line prompt: You can enter width and height of the console. Yeah.](https://movq.de/blog/postings/2026-12-12/0/t/nt4resize.png.jpg "Screenshot of NT 4, settings window of the command line prompt: You can enter width and height of the console. Yeah.")](https://movq.de/blog/postings/2026-12-12/0/nt4resize.png)

Looks like this wasn't a thing in Windows 95/98 yet and by the time I used Win2k, I hardly needed a DOS window anymore? Maybe that's why I didn't remember?

(Unrelated: Later that day, I booted [another operating system](https://movq.de/blog/postings/2026-12-12/0/warp3toys.webp) on the P133 from a Compact Flash card and that's when I noticed how *loud* the NT 4 harddisk is. Crazy.)

### 3.6  Day 6: Aaaaaaaaahhhhhhhhhh

Oof, this didn't go very well. The puzzle wasn't actually that hard, I just kept making lots of mistakes.

At some point, I tried to be "smart" and have Graphviz find the correct layout for me. But after about 30 minutes of crunching time, it just came back with this unhelpful mess:

[![day06-graphviz.webp: Screenshot of a Graphviz plot, just messy lines.](https://movq.de/blog/postings/2026-12-12/0/t/day06-graphviz.webp.jpg "Screenshot of a Graphviz plot, just messy lines.")](https://movq.de/blog/postings/2026-12-12/0/day06-graphviz.webp)

I eventually managed to write a program for doing the layout of the grid. But for part 2, I was too lazy and/or exhausted, so I did that "on paper": If you know what the correct layout is supposed to look like, you can figure out how to rotate/mirror your grid. And then just add the offset vector.

[![day06-sketch.webp: Photo of a piece of paper and a little coordinate system. Nothing fancy.](https://movq.de/blog/postings/2026-12-12/0/t/day06-sketch.webp.jpg "Photo of a piece of paper and a little coordinate system. Nothing fancy.")](https://movq.de/blog/postings/2026-12-12/0/day06-sketch.webp)

[![day06.webp: Day 06: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results. The background show gVim 5.0 with a lot of numbers in a grid.](https://movq.de/blog/postings/2026-12-12/0/t/day06.webp.jpg "Day 06: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results. The background show gVim 5.0 with a lot of numbers in a grid.")](https://movq.de/blog/postings/2026-12-12/0/day06.webp)

Today was also the day where I finally configured Explorer to open all text files in Vim. Gotta appreciate the simple UI for doing that:

[![nt4filetypes.png: Screenshot of NT 4: A list of existing file types to choose from, then you can configure which programs to use for which actions (like 'open' or 'print') in a second dialog.](https://movq.de/blog/postings/2026-12-12/0/t/nt4filetypes.png.jpg "Screenshot of NT 4: A list of existing file types to choose from, then you can configure which programs to use for which actions (like 'open' or 'print') in a second dialog.")](https://movq.de/blog/postings/2026-12-12/0/nt4filetypes.png)

### 3.7  Day 7: There has got to be one of those

It was fairly obvious from the start that you could probably use something like Z3 to solve this. I kept thinking, "should I just try it?" But that wouldn't have been very satisfying, would it? So I tried an awfully long time to do it myself. Then I accidentally read someone posting on the Fediverse that people were using Z3, so, yeah, motivation was gone. :-) Didn't even clean up my duplicated code.

Yes, just like in previous years, this pretty much feels like cheating. Then again, this isn't exactly my favorite type of puzzle, so I just went with it ... "At least" my Java program generates the Python snippet, but well ...

[p88h's visualization](https://old.reddit.com/r/adventofcode/comments/1yex0t8/2026_day_7_solve_for_x/) doesn't look like Z3, but oof.

[Even Boojum gave up](https://old.reddit.com/r/adventofcode/comments/1yf05rd/2026_day_7_how_evil_are_the_inputs_exactly/19treasoa7n0j/).

Yep. I'll pass. Z3 it is.

[![day07.webp: Day 07: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day07.webp.jpg "Day 07: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day07.webp)

### 3.8  Day 8: Relax

Okay, that was a bit of a breather. It was finnicky (0-based indexing vs. 1-based indexing), but not super hard: You could solve it just by thinking about it, no need for arcane knowledge. Well, unless you classify some math from school as such.

What really threw me off during debugging for a while: When you cast from a `double` to a `long` in Java, a `NaN` ends up being `0`. So what I *thought* were off-by-one errors actually weren't ...

... and yes, that means I used floating point operations, which is very unusual for Advent of Code puzzles: They're imprecise by nature and rounding errors can pile up, but a puzzle is supposed to have exactly one solution. I wasn't [the only one](https://github.com/nharrer/AdventOfCode/blob/main/dotnet/2026/Day08/Day08.cs) [to do that](https://www.youtube.com/watch?v=bTdsd7cjK6E), though. Guess we were lucky today.

[![day08.webp: Day 08: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day08.webp.jpg "Day 08: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day08.webp)

I wondered if IE2 even had a browser history. It has buttons for "backwards" and "forwards", but does it have a list that shows when you visited which page?

Well. You can open the history from the file menu:

[![nt4ie2history1.png: Screenshot of IE2 in NT 4: The File menu is open and 'Weiterer Verlauf' is selected, which is probably called something like 'Further history' in English?](https://movq.de/blog/postings/2026-12-12/0/t/nt4ie2history1.png.jpg "Screenshot of IE2 in NT 4: The File menu is open and 'Weiterer Verlauf' is selected, which is probably called something like 'Further history' in English?")](https://movq.de/blog/postings/2026-12-12/0/nt4ie2history1.png)

And then it shows you an *Explorer window* with link files. :'-)

[![nt4ie2history2.png: Screenshot of IE2 in NT 4: After clicking on 'Weiterer Verlauf', a new Explorer window pops up. To make things worse, each page you visited is shown as an *icon*.](https://movq.de/blog/postings/2026-12-12/0/t/nt4ie2history2.png.jpg "Screenshot of IE2 in NT 4: After clicking on 'Weiterer Verlauf', a new Explorer window pops up. To make things worse, each page you visited is shown as an *icon*.")](https://movq.de/blog/postings/2026-12-12/0/nt4ie2history2.png)

Cute.

### 3.9  Day 9: Almost DNF'd

In hindsight, this puzzle wasn't actually hard (easy to say, huh?), "just" a lot to type and a lot of things could go wrong.

Thanks to the noise of the construction site, this took me all day. I read through several solutions of other people, some of them did absolutely crazy stuff, others were pretty much exactly like my code. So it should have worked. I went back and forth but couldn't figure it out. And then I still wasn't finished in the evening. I hardly slept during the night :'-), then I *finally* found a bug at 3:00 am in the morning -- and that solved the puzzle.

My code has about five million `if` statements. Very bad idea. Almost ashamed to put this on the internet -- there are much better ways, especially in Python. For a long time, I thought that this was the cause of my performance issues because CPUs don't like branching. But no, it was just a bug. The program even runs in acceptable time on the 30-year-old Pentium:

[![day09.webp: Day 09: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day09.webp.jpg "Day 09: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day09.webp)

Since it already took so long to get it running *at all*, I didn't clean it up nor refactor it.

### 3.10  Day 10: Rising star

This is my sixth year of Advent of Code and I have, somehow, never needed A\* -- until today's part 2. I had to look for clues, because since I never used that thing before, I had no intuition that this would be the way to go.

This algorithm is not even part of "The Cormen", apparently, which we used in University. :-)

[![cormen1.webp: Photo of 'The Cormen': A big book about algorithms. It's the German edition.](https://movq.de/blog/postings/2026-12-12/0/t/cormen1.webp.jpg "Photo of 'The Cormen': A big book about algorithms. It's the German edition.")](https://movq.de/blog/postings/2026-12-12/0/cormen1.webp) [![cormen2.webp: Photo of the Cormen's table of contents. No sign of A star.](https://movq.de/blog/postings/2026-12-12/0/t/cormen2.webp.jpg "Photo of the Cormen's table of contents. No sign of A star.")](https://movq.de/blog/postings/2026-12-12/0/cormen2.webp)

I was *way* too tired to do part 2 in Java, though, so I went for Python instead, which now runs in a little over 4 seconds -- and that is too much anyway, I'd probably have to do quite some performance tuning to get this to work on the P133. Maybe some other day.

[![day10.webp: Day 10: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day10.webp.jpg "Day 10: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day10.webp)

### 3.11  Day 11: To infinity and beyond

This was one of those funny puzzles where you had to find out what an infinite number of things will do. :-) There's a trick, of course, and then another trick.

When I saw part 1, I was *hoping* that we'd get something like [day 24 in 2021](https://adventofcode.com/2021/day/24) again, but not quite. Still, it was fun. It took me an awfully long time -- I started out with the right idea and then I thought I could be clever, so I wasted a lot of hours not seeing my mistake. Then I went back to the original idea and that worked. Oh well.

[![day11.webp: Day 11: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.](https://movq.de/blog/postings/2026-12-12/0/t/day11.webp.jpg "Day 11: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results.")](https://movq.de/blog/postings/2026-12-12/0/day11.webp)

### 3.12  Day 12: ... almost DNF'd again

It's a Saturday. I'm pretty sure I know how to solve the puzzle (it's a DP/memoization thing, isn't it?), but -- even though *it is a Saturday* -- the construction site is going strong. I can't focus and I'm absolutely exhausted.

[Sound sample](https://movq.de/blog/postings/2026-12-12/0/construction-site2.ogg), to give you an idea.

So, just to complete the little calendar animation below, I used somebody else's code. I don't consider this cheating, because I didn't participate in any leaderboards this year, so who cares anyway? The missing star is clearly listed in the score table below and in the repo. (The code I read/used didn't tell me anything, either, because it was super short and cryptic.)

If I solve this some day, I'll update the repo and maybe this blog post.

*-- edit 2026-12-12 18:20 UTC: Okay. The dude with his jackhammer has stopped a few hours ago. I sat down and finally managed to get this done. :-) PHEW! Wow. Oof. I need a vacation now.*

[![day12.webp: Day 12: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results. Very skewed perspective, because that's how I feel now.](https://movq.de/blog/postings/2026-12-12/0/t/day12.webp.jpg "Day 12: Photo of NT 4, a terminal in the foreground, ASCII art and the puzzle results. Very skewed perspective, because that's how I feel now.")](https://movq.de/blog/postings/2026-12-12/0/day12.webp)

### 3.13  Results

Weeeee, calendar animation:

![Calendar animation, one day reveals after the other.](https://movq.de/blog/postings/2026-12-12/0/calendar.gif)

And the train animation:

![A little train drives in a circle.](https://movq.de/blog/postings/2026-12-12/0/train.gif)

My NT 4 score:

```
         111
123456789012
NNNNNNNNNNNn  Part 1
NNNNN**Nn*n   Part 2
```

- `N` = Written on and works on NT 4.
- `n` = Written on Linux, works on NT 4.
- `*` = Got a star, doesn't work on NT 4.
- `.` = No star.

Speed comparison (these numbers might include optimizations made *after* the day-by-day photos above):

```
         |   Java 1.3.1 |   OpenJDK 27 |    Rust
         |    on P133   |   on i7-3770 | on i7-3770
---------+--------------+--------------+-------------
         | hh:mm:ss.sss | hh:mm:ss.sss | ss.sssssssss
Day 01/1 |       00.641 |       00.006 | 00.000292299
Day 01/2 |       00.321 |       00.003 | 00.000210691
Day 02/1 |       00.060 |       00.000 | 00.000068570
Day 02/2 |       00.090 |       00.003 | 00.000080739
Day 03/1 |       00.240 |       00.004 | 00.000315529
Day 03/2 |       01.452 |       00.038 | 00.012480574
Day 04/1 |       00.961 |       00.009 | 00.000970673
Day 04/2 |       52.586 |       00.217 | 00.182753942
Day 05/1 |       00.180 |       00.004 | 00.000108891
Day 05/2 |       01.883 |       00.031 | 00.005414057
Day 06/1 |       00.921 |       00.012
Day 06/2 | --:--:--.--- | --:--:--.---   (on paper)
Day 07/1 |       00.500 |       00.010
Day 07/2 | --:--:--.--- | --:--:--.---   (z3)
Day 08/1 |       00.050 |       00.001
Day 08/2 |       00.010 |       00.001
Day 09/1 |       00.681 |       00.016
Day 09/2 |    01:16.290 |       00.329
Day 10/1 |       00.350 |       00.007
Day 10/2 | --:--:--.--- | --:--:--.---   (python)
Day 11/1 |       00.251 |       00.005
Day 11/2 |       23.624 |       00.212
Day 12/1 |       23.103 |       00.532
Day 12/2 | --:--:--.--- | --:--:--.---   (no part 2)
```

## 4  Conclusion

### 4.1  Java 1.3 and NT 4

First of all, here's a video of a cold NT 4 boot:

[![nt4boot2.mp4: BIOS, boot menu, blue screen, login, desktop.](https://movq.de/blog/postings/2026-12-12/0/t/nt4boot2.mp4.jpg "BIOS, boot menu, blue screen, login, desktop.")](https://movq.de/blog/postings/2026-12-12/0/nt4boot2.mp4)

That blue screen? It is mighty scary. :-) But it's not a Bluescreen™. It's just part of the normal boot operation, though, the OS merely announces its version number here.

I've encountered *zero* (serious) bugs and *zero* crashes. (I'm not sure if the "rsync over Samba" thing is a bug or just clashing filesystem semantics?) Maybe I didn't use it for long enough, sure, but in 2024 with Java 1.0, I did encounter [one](https://movq.de/blog/postings/2024-12-25/0/POSTING-en.html#day-6-a-jvm-bug) or [two](https://movq.de/blog/postings/2024-12-25/0/POSTING-en.html#day-14-a-great-puzzle-and-jvm-bug-2) JVM bugs. This year, the whole stack felt very solid. I also didn't code myself into a corner where I had to do crazy things to avoid "Java slowness" -- no, if I expected a solution to be fast enough, then it was.

It all went very well. Pretty impressive.

The "dev cycle" was ... slow. Here's a demo -- save, compile, spot mistake, fix, compile again:

[![devcycle.mp4](https://movq.de/blog/postings/2026-12-12/0/t/devcycle.mp4.jpg "devcycle.mp4")](https://movq.de/blog/postings/2026-12-12/0/devcycle.mp4)

It takes quite a lot of time.

And better not have Winamp running in the background. Compilation times can easily double -- here's two compiler runs, one without Winamp and one with Winamp playing music in the background:

[![dev-compilation-time.png: Console screenshot, two 'javac' runs: About 8 seconds (no Winamp) and about 16 seconds (Winamp running).](https://movq.de/blog/postings/2026-12-12/0/t/dev-compilation-time.png.jpg "Console screenshot, two 'javac' runs: About 8 seconds (no Winamp) and about 16 seconds (Winamp running).")](https://movq.de/blog/postings/2026-12-12/0/dev-compilation-time.png)

(`rtime` is [a little tool of mine](https://movq.de/git/rtime/) to display the approximate wallclock runtime of a process.)

Winamp takes up about a third of the available CPU time when it's playing:

[![cpu-load-winamp.png: Task manager graph.](https://movq.de/blog/postings/2026-12-12/0/t/cpu-load-winamp.png.jpg "Task manager graph.")](https://movq.de/blog/postings/2026-12-12/0/cpu-load-winamp.png)

Oh, and that spike there on the right? That's from when I took a screenshot. :-)

We're not used to that anymore. We expect stuff to be instant these days and playing music? Pffft, how expensive could *that* be?

In the introduction, I said that I liked Windows 2000 best. Now that I've spent some time with NT 4, I'm not so sure anymore.

The NT 4 *user interface* is much simpler and more straight to the point. It's things like this: When you open IE in Win2k for the first time, you have to endure a wizard:

[![2kwizard.png: Screenshot: Windows 2000, initial Internet Setup wizard. Do you have a modem, do you want to transfer settings from another PC, do you have LAN, do you want to run a Learning Program, ...](https://movq.de/blog/postings/2026-12-12/0/t/2kwizard.png.jpg "Screenshot: Windows 2000, initial Internet Setup wizard. Do you have a modem, do you want to transfer settings from another PC, do you have LAN, do you want to run a Learning Program, ...")](https://movq.de/blog/postings/2026-12-12/0/2kwizard.png)

Internet Explorer 2 in NT 4 just starts. Boom, browser. Done. It still greets you with a help page, but that's just the browser's start page that you can change:

[![nt4ie2greet.png: Screenshot: Windows NT 4, initial page in IE 2. The text explains: What can you do with this program, where do you find settings, which hardware/services do you need, ...](https://movq.de/blog/postings/2026-12-12/0/t/nt4ie2greet.png.jpg "Screenshot: Windows NT 4, initial page in IE 2. The text explains: What can you do with this program, where do you find settings, which hardware/services do you need, ...")](https://movq.de/blog/postings/2026-12-12/0/nt4ie2greet.png)

It's a grey area. Win2k tries to be more helpful. NT 4 still carries the old mindset of "users *kind of* know what they have to do". So if you *do* know what to do, then NT 4 doesn't get in your way as much.

NT 4 also has a more *consistent* UI: It's just the Windows 95 UI (which was *the new thing* at the time), not a mixture of 95, 98, and something else. The toolbars are a prime example of this, they all have the same style in NT 4. In Win2k, some use the old 95 style, some use a newer style. (Luckily, none use the huge icon sizes from 98.) And then Win2k already uses some "Web-like elements" in its Explorer ... The Win2k UI is arguably a bit more messy.

[![nt4toolbars.png: Screenshot: Windows NT 4, IE 2, WordPad, Explorer: All use the same toolbar style.](https://movq.de/blog/postings/2026-12-12/0/t/nt4toolbars.png.jpg "Screenshot: Windows NT 4, IE 2, WordPad, Explorer: All use the same toolbar style.")](https://movq.de/blog/postings/2026-12-12/0/nt4toolbars.png) [![2ktoolbars.png: Screenshot: Windows 2000, IE 5, WordPad, Explorer: Different toolbar styles.](https://movq.de/blog/postings/2026-12-12/0/t/2ktoolbars.png.jpg "Screenshot: Windows 2000, IE 5, WordPad, Explorer: Different toolbar styles.")](https://movq.de/blog/postings/2026-12-12/0/2ktoolbars.png)

Managing services is a much more barebones thing in NT 4 (I'll let you decide whether that's good or bad):

[![nt4services.png: Screenshot: Windows NT 4, service manager.](https://movq.de/blog/postings/2026-12-12/0/t/nt4services.png.jpg "Screenshot: Windows NT 4, service manager.")](https://movq.de/blog/postings/2026-12-12/0/nt4services.png) [![2kservices.png: Screenshot: Windows 2000, service manager.](https://movq.de/blog/postings/2026-12-12/0/t/2kservices.png.jpg "Screenshot: Windows 2000, service manager.")](https://movq.de/blog/postings/2026-12-12/0/2kservices.png)

What I really *do* miss in NT 4 is the device manager. Configuring your hardware is scattered across several dialogs. And they don't really follow a common pattern. I like having a *central* place for this.

[![nt4devices.png: Screenshot: Windows NT 4, four dialog windows for configuring hardware: GPU (requires two windows), NIC, Sound.](https://movq.de/blog/postings/2026-12-12/0/t/nt4devices.png.jpg "Screenshot: Windows NT 4, four dialog windows for configuring hardware: GPU (requires two windows), NIC, Sound.")](https://movq.de/blog/postings/2026-12-12/0/nt4devices.png)

Overall, I like the *simplicity* of NT 4's UI. It's much less noisy than later versions.

UI isn't everything, of course. Win2k is just a bit younger and that does have it's advantages. It just feels more solid. (Win2k also runs super well in my QEMU VMs, NT 4 not so much, but that probably says more about QEMU than the guests.)

What's worth noting: A basic installation of NT 4 needs about *230 MB* of disk space. This is my QEMU VM:

[![nt4diskbasicvm.png: Screenshot of NT 4 QEMU VM, Explorer showing the properties of drive C:.](https://movq.de/blog/postings/2026-12-12/0/t/nt4diskbasicvm.png.jpg "Screenshot of NT 4 QEMU VM, Explorer showing the properties of drive C:.")](https://movq.de/blog/postings/2026-12-12/0/nt4diskbasicvm.png)

On the Pentium box with more stuff installed and MP3s and all that, it still needs under 700 MB:

[![nt4diskp133.png: Screenshot of NT 4 on the P133, Explorer showing the properties of drive C:.](https://movq.de/blog/postings/2026-12-12/0/t/nt4diskp133.png.jpg "Screenshot of NT 4 on the P133, Explorer showing the properties of drive C:.")](https://movq.de/blog/postings/2026-12-12/0/nt4diskp133.png)

(Software sure was smaller back then. OS/2 Warp 3 with a Java JDK and IBM Works and the WinOS2 subsystem and dial-up networking and a browser and what not needs only about 100 MB.)

Anyway.

*All* things considered, Windows 2000 probably remains my favorite, with NT 4 being a very close contender. (Nota bene: Only talking about *Windows* here. :-))

### 4.2  The Advent of Code event

So, this was the second year where we "only" had 12 days instead of a full month. I was a bit bummed out about that last year, but I have to say that I like it now. It's a good amount of puzzles and it doesn't wear you out that much.

On the one hand, this year was much *less* stressful than previous years, because -- for obvious reasons -- checking (private) leaderboards has become absolutely pointless. I occasionally peaked at them to see who participated *at all*, but that was it. I didn't try to "beat" anyone, not even subconsciously, and I didn't check my personal times.

Advent of Code is no longer a "competitive" event by *any* means, and that is a very good thing. I like it much better this way.

(On the other hand, the noise from that bloody construction site made it almost impossible to focus on anything. That made the event super hard and exhausting, for me personally -- obviously not AoC's fault.)

Looks like there were fewer participants this year. This is a comparison of the number of participants as per December 13 around noon (the 2025 image uses the numbers from [the Wayback Machine](https://web.archive.org/web/20251213084710/adventofcode.com/2025/stats)):

[![stars-2025.png](https://movq.de/blog/postings/2026-12-12/0/t/stars-2025.png.jpg "stars-2025.png")](https://movq.de/blog/postings/2026-12-12/0/stars-2025.png) [![stars-2026.png](https://movq.de/blog/postings/2026-12-12/0/t/stars-2026.png.jpg "stars-2026.png")](https://movq.de/blog/postings/2026-12-12/0/stars-2026.png)

*-- edit 2026-12-13: The screenshots now use the numbers from December 12, instead of December 10.*

Careful, the ASCII graphs above don't use the same scale (one star means something else in each screenshot), so here's another quick-and-dirty plot:

[![stars-comparison.png](https://movq.de/blog/postings/2026-12-12/0/t/stars-comparison.png.jpg "stars-comparison.png")](https://movq.de/blog/postings/2026-12-12/0/stars-comparison.png)

2026 started with fewer people on day 1, but then I think the "falloff rate" is more or less the same.

It's hard to measure. A better way might be to compare per-day numbers 24 hours after the puzzle has been unlocked: On December 2, 0:00 EST (when the puzzle for day 2 unlocks), how many people have already completed the puzzle of day 1? That's a fair bit of work, though, and I don't know if I even have access to those numbers.

Anyway, I *think* that was the last Advent of Code where I used a proprietary system. At least for now. There are a lot of other interesting environments to explore which are [Free Software](https://en.wikipedia.org/wiki/Free_software). [FreeDOS](https://freedos.org/) and [SvarDOS](http://svardos.org/) come to mind, or some tiny modern embedded device, or something that focuses on [NetBSD](https://movq.de/blog/postings/2026-09-18/0/POSTING-en.html), or maybe even go back to [my own Learning-OS/8086](https://movq.de/blog/postings/2025-01-03/1/POSTING-en.html) and make that usable as an AoC platform (yes, keep it 16-bit -- that's a great challenge for AoC puzzles).

Or maybe not. I do admit that "Java 1 + REXX + Vim on OS/2 Warp 3" would be very tempting, even if it would be somewhat similar to [2024](https://movq.de/blog/postings/2024-12-25/0/POSTING-en.html):

[![warp3java.png: Screenshot of OS/2 Warp 3: Two console windows, one with Vim 5.0 and another one running 'javac' and 'java'.](https://movq.de/blog/postings/2026-12-12/0/t/warp3java.png.jpg "Screenshot of OS/2 Warp 3: Two console windows, one with Vim 5.0 and another one running 'javac' and 'java'.")](https://movq.de/blog/postings/2026-12-12/0/warp3java.png)

We'll see. It's too early to tell.

As I realized throughout the years: The important point for me isn't really that it's an *old* system -- it's about working in a *restricted*, *low-powered* environment. Being able to just use 8 GB of RAM like it's nothing can be cool, but for me it gets much more interesting when you only have around 40 *MB*. Or roundabout *600 kB*, like [in 2023](https://movq.de/blog/postings/2023-12-25/0/POSTING-en.html).

You can do so much with so little, and that's what I find fascinating.

### 4.3  Goodbye

Alright, that's it.

[![nt4shutdown.webp: NT 4 shutdown screen.](https://movq.de/blog/postings/2026-12-12/0/t/nt4shutdown.webp.jpg "NT 4 shutdown screen.")](https://movq.de/blog/postings/2026-12-12/0/nt4shutdown.webp)

## 5  Appendix

### 5.1  Assorted photos

[![misc-keyb1.webp: Closeup shot of the IBM Model M keyboard.](https://movq.de/blog/postings/2026-12-12/0/t/misc-keyb1.webp.jpg "Closeup shot of the IBM Model M keyboard.")](https://movq.de/blog/postings/2026-12-12/0/misc-keyb1.webp) [![misc-cup.webp: My cup of coffee in front of the laptop. It has a swear word on it.](https://movq.de/blog/postings/2026-12-12/0/t/misc-cup.webp.jpg "My cup of coffee in front of the laptop. It has a swear word on it.")](https://movq.de/blog/postings/2026-12-12/0/misc-cup.webp) [![misc-trans-fractal.webp: NT 4 desktop, Mandelbrot wallpaper with trans colors.](https://movq.de/blog/postings/2026-12-12/0/t/misc-trans-fractal.webp.jpg "NT 4 desktop, Mandelbrot wallpaper with trans colors.")](https://movq.de/blog/postings/2026-12-12/0/misc-trans-fractal.webp) [![misc-tree.webp: Just a close-up of that little plastic Christmas tree.](https://movq.de/blog/postings/2026-12-12/0/t/misc-tree.webp.jpg "Just a close-up of that little plastic Christmas tree.")](https://movq.de/blog/postings/2026-12-12/0/misc-tree.webp) [![misc-vim.webp: Close-up of Vim.](https://movq.de/blog/postings/2026-12-12/0/t/misc-vim.webp.jpg "Close-up of Vim.")](https://movq.de/blog/postings/2026-12-12/0/misc-vim.webp) [![misc-maze.webp: The maze of day 09.](https://movq.de/blog/postings/2026-12-12/0/t/misc-maze.webp.jpg "The maze of day 09.")](https://movq.de/blog/postings/2026-12-12/0/misc-maze.webp) [![misc-winamp.webp: Close-up of Winamp.](https://movq.de/blog/postings/2026-12-12/0/t/misc-winamp.webp.jpg "Close-up of Winamp.")](https://movq.de/blog/postings/2026-12-12/0/misc-winamp.webp) [![misc-keyb2.webp: Another closeup shot of the IBM Model M keyboard.](https://movq.de/blog/postings/2026-12-12/0/t/misc-keyb2.webp.jpg "Another closeup shot of the IBM Model M keyboard.")](https://movq.de/blog/postings/2026-12-12/0/misc-keyb2.webp)

### 5.2  Other people doing cool stuff in 2026

These are just the ones that I came across. If you have something cool or crazy to share, tell me. :-)

(Not all of them cover all 12 days (yet?), might update this list later.)

- [Russell Saerang's "Basilisk": One line for each day](https://github.com/RussellDash332/advent-of-code/blob/main/aoc-2026/basilisk.py)
- Martin Janiczek's streams (Elm): [1](https://www.youtube.com/watch?v=5UtWYA6TmNA) [2](https://www.youtube.com/watch?v=JFaZF0zVJXw) [3](https://www.youtube.com/watch?v=ZKGHbW3o4KE) [4](https://www.youtube.com/watch?v=vymOmIiBiIs) [5](https://www.youtube.com/watch?v=aDXnR0DC1ZU) [6](https://www.youtube.com/watch?v=TDkTBrNos6E) [7](https://www.youtube.com/watch?v=5tFC0vjPFkc) [8](https://www.youtube.com/watch?v=4SDtNSoK4QM) [9](https://www.youtube.com/watch?v=Tw93wZfJnw4) [10](https://www.youtube.com/watch?v=zXvgRVVqCg4) [11](https://www.youtube.com/watch?v=dvLRcX-zF_M) [12](https://www.youtube.com/watch?v=HHMTyWXNV74)
- HexTree's streams (Python): [1](https://www.youtube.com/watch?v=VVU5KznqsnY) [2](https://www.youtube.com/watch?v=4d8GkOoSexw) [3](https://www.youtube.com/watch?v=45POFY7-_iY) [4](https://www.youtube.com/watch?v=zWv-hwSWL10) [5](https://www.youtube.com/watch?v=32_3iXfU0U8) [6](https://www.youtube.com/watch?v=wX5eJA1Asrk) [7](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html) [8](https://www.youtube.com/watch?v=4z4G3um-lWQ) [9](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html) [10](https://www.youtube.com/watch?v=7i6FMXD7_Wc) [11](https://www.youtube.com/watch?v=u-HwwJn6psc) [12](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html)
- Boojum's visualizations: [1](https://old.reddit.com/r/adventofcode/comments/1y9wniv/2026_day_1_raining_boxes_visualization/) [2](https://old.reddit.com/r/adventofcode/comments/1yatfq1/2026_day_2_rainbow_road_race_visualization/) [3](https://old.reddit.com/r/adventofcode/comments/1ybogr3/2026_day_3_square_search_visualization/) [4](https://old.reddit.com/r/adventofcode/comments/1ycippl/2026_day_4_barcode_scanning_visualization/) [5](https://old.reddit.com/r/adventofcode/comments/1ydc9xb/2026_day_5_part_2_pushing_buttons_visualization/) [6](https://old.reddit.com/r/adventofcode/comments/1ye7rmb/2026_day_6_untangling_visualization/) [7](https://old.reddit.com/r/adventofcode/comments/1yf03y6/2026_day_7_location_instructions_visualization/) [8](https://old.reddit.com/r/adventofcode/comments/1yfs41w/2026_day_8_notquiteachristmastree_visualization/) [9](https://old.reddit.com/r/adventofcode/comments/1yglhn5/2026_day_9_part_2_labyrinth_construction/) [10](https://old.reddit.com/r/adventofcode/comments/1yhempl/2026_day_10_part_2_yoked_robots_visualization/) [11](https://old.reddit.com/r/adventofcode/comments/1yi74o6/2026_day_11_part_2_scaling_explosion/) [12](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html)
- p88h's visualizations: [1](https://old.reddit.com/r/adventofcode/comments/1ya14vb/2026_day_1_nosort/) [2](https://old.reddit.com/r/adventofcode/comments/1yasej4/2026_day_2_color_weave/) [3](https://old.reddit.com/r/adventofcode/comments/1ybn11i/2026_day_3_square_fencing/) [4](https://old.reddit.com/r/adventofcode/comments/1ychy7l/2026_day_4part_2_matching_bars/) [5](https://old.reddit.com/r/adventofcode/comments/1ydaon7/2026_day_5_fun_cooker_10k/) [6](https://old.reddit.com/r/adventofcode/comments/1ye3ouk/2026_day_6_grid_lights/) [7](https://old.reddit.com/r/adventofcode/comments/1yex0t8/2026_day_7_solve_for_x/) [8](https://old.reddit.com/r/adventofcode/comments/1yfqgyu/2026_day_8_password_mixer/) [9](https://old.reddit.com/r/adventofcode/comments/1ygn2x4/2026_day_9_pcb_ways/) [10](https://old.reddit.com/r/adventofcode/comments/1yhcqoi/2026_day_10part_2_robot_superposition/) [11](https://old.reddit.com/r/adventofcode/comments/1yi54j3/2026_day_11_logistics_folding_analyzer/) [12](https://old.reddit.com/r/adventofcode/comments/1yixzzp/2026_day_12_supergrid/)
- [Jari Komppa's visualizations](https://solhsa.com/aoc/index.html)
- [Pun Boleh going for ArcaOS again](https://techhub.social/@everythingalsocan/117711244711911909)

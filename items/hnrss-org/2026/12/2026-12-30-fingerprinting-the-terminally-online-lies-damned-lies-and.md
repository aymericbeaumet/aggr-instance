---
title: 'Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color [video]'
link: https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color
source: hnrss-org
published: 2026-12-30T13:37:33Z
updated: 2026-12-30T13:37:33Z
first_seen: 2026-12-30T21:14:23.952310925Z
authors:
- ryan-c
content: extracted
html: 2026-12-30-fingerprinting-the-terminally-online-lies-damned-lies-and.html
remote_preview:
  url: https://static.media.ccc.de/media/congress/2026/3767-ff1a9559-8855-5db4-a1ea-d4742e2df11a_preview.jpg
  alt: 'Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color'
---

In the early days of computing, we used terminals to let other people’s computers draw on our screens. They never really went away, they just changed. Modern terminal emulators are layers upon layers of compatibility with systems dating back half a century, combined with modern creature comforts like hyperlinks, notifications, and image rendering. We have terminfo files to look up feature support, but they do us little good when almost everything claims to be xterm. However, there’s a mostly forgotten and surprisingly rich alternative: answerbacks.

There are a lot of parallels with web browsers, but the trust model is… immature. How much information does your trusty terminal emulator divulge if it receives several kilobytes of carefully crafted escape sequences? Exact version? Screen size? Font? Username? Kernel modules? Installed software? Let’s see the data.

Terminal escape sequences have a long history of security issues. PK Safe ANSI blocked keyboard remapping attacks in the 90s. HD Moore's "Terminal Emulator Security Issues" paper in 2003 covered, most prominently, command injection via window title answerbacks. In this talk we shift from code execution to information leaks.

For browsers, 2010 brought us Panopticlick, Evercookie and weaponized history sniffing. The only reason the same hasn’t happened to terminal emulators is the lack of monetization. But "SSH Apps" are starting to appear.

All I wanted to do was detect support for 24 bit color. I ended up with a custom SSH server, a janky collection of heuristics, more knowledge about SSH and escape sequences than I thought existed, and the distinct impression that Tor would do almost nothing for privacy against what I built.

I tested many terminal emulators with many escape sequences. Bugs were filed. Fixes were shipped. Mostly, though, things designed for a simpler time worked "as intended". Features implemented for compatibility with little thought about the implications. Rapid development of new bells and whistles without a coherent threat model. Where does this leave us?

We will conclude with an interactive opportunity for our model citizens to examine and submit their own data.

Licensed to the public under [http://creativecommons.org/licenses/by/4.0](http://creativecommons.org/licenses/by/4.0)

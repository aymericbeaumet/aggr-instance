---
title: Using Kindle Paperwhite first gen (5th gen) in 2026
link: https://issei.space/blog/kindle-paperwhite-5th-gen-2026/
source: hnrss-org
published: 2026-12-06T16:38:31Z
updated: 2026-12-06T16:38:31Z
first_seen: 2026-12-07T07:53:39.181921699Z
authors:
- issei
content: extracted
html: 2026-12-06-using-kindle-paperwhite-first-gen-5th-gen-in-2026.html
remote_preview:
  url: https://issei.space/images/2026-12-06-kindle/cover_hu_a4d146f7f2d5d159.jpg
---

I have never had an e-paper ebook reader before. The idea had been going around in my mind for quite some time, as I love to read and learn new stuff, but reading on my phone causes me a lot of eye strain for some reason, even with night shift or color filters.

As I just wanted to give it a try, and I didn’t need that much, I decided to take a look at the used market instead of spending over $100 on a brand new one. At first I was thinking about getting the Xteink reader, as I liked its size and how hackable it was, but it is quite expensive.

So I took a look at used, older Kindle models, as I knew that they are pretty hackable and run Linux under the hood, but otherwise I didn’t do much more research. I was thinking about getting the 4th gen Kindle, as I could find it for less than $30, but after some research on the internet, people recommended spending a bit more and getting the Paperwhite, so I just kept looking occasionally at the marketplaces.

And one day I found a pretty nice listing for a first gen Paperwhite - no damage, working battery and a case included, for $20. I just got it; it seemed like a good price for a toy.

## What exactly is this device

The first Paperwhite (often shortened to *PW1*) came out in 2012 and is officially the *5th generation* Kindle (that’s why the title has both numbers). Rough specs:

- 6" E Ink Pearl display, 1024×768 (212 ppi)
- built-in front light (this was the big new thing back then)
- 1 GHz CPU, 256 MB of RAM
- 2 GB of storage (around 1.25 GB usable for books)
- Wi-Fi, Micro-USB for charging and file transfer

So it was never a powerhouse, but it is more than enough for books.

## Figuring out how to jailbreak it

### Do you even need to?

Probably not. If all you want is to read books, an old Kindle works perfectly fine without any jailbreak. The stock firmware doesn’t open epub files, but that is easy to work around: convert the book on your computer (for example with [Calibre](https://calibre-ebook.com)) to a format Kindle understands, such as azw3, and copy it over USB.

I did it anyway, for two reasons. First, I simply like tinkering with hardware, and a jailbreak lets me run my own scripts on a device that runs Linux under the hood. Second, I had other uses in mind for the Kindle than just reading books (more about that in the summary), and those need custom software. Reading books alone is something it does out of the box.

So treat everything below as the “I want to play with it” path and not a requirement, even for a device without Amazon support.

### The jailbreak itself

After receiving it, I pretty much immediately went to [kindlemodding](https://kindlemodding.org) to check which jailbreak method I should use for my device. On the OS version that the device arrived with (5.1.1), there were no available jailbreaks, but I noticed that for the latest OS version (5.6.1.1) there are jailbreak methods called WinterBreak and its newer version, WinterBreak 2 (the second one doesn’t need the Kindle to be registered to an Amazon account). However, I encountered two problems:

1. The original WinterBreak exploit seems to require an activated Kindle registered to an Amazon account. However, it is not possible to log in to Amazon on such an old device - they blocked logging in on the oldest devices. So if you bought any books on Amazon, sorry, but you cannot use your otherwise perfectly working reader, buy a new one :)
2. I was also not able to trigger the WinterBreak 2 exploit - on the website I only got a popup to save the mobi file, but nothing happened. After googling a bit further, it turns out other people have the same issue on the PW1 - there is a [GitHub issue](https://github.com/KindleModding/Winterbreak2/issues/1) about it. According to it, this is a general HTTPS problem of the PW1’s old browser, so the hosted page simply doesn’t work there.

I went the other way, though: **downgrade** the PW1 to version 5.4.4, where a different, older jailbreak works. Huge thanks to the writeup that explains it all:

[https://oakreef.ie/bog/kindle-jailbreaking](https://oakreef.ie/bog/kindle-jailbreaking)

Here is the short version of what I did (check the writeup for the exact file names and links):

1. Turn on airplane mode, so the Kindle doesn’t try to update itself in the meantime.
2. Downgrade the firmware: connect the Kindle by USB, copy `update_kindle_5.4.4.bin` to its root folder, then **without ejecting** hold the power button for around 12 seconds, until the charging light goes off and the Kindle unmounts. After you release it, the Kindle restarts and installs the firmware. You can check the version in *Settings → Menu → Device Info* (should be 5.4.4.2).
3. Install the jailbreak: copy the contents of `kindle-5.4-jailbreak.zip` (from the K5 Jailbreak package on MobileRead) to the Kindle root, eject, and run *Settings → Menu → Update Your Kindle*. If that option is greyed out, make sure airplane mode is on. When it works, you will see `**** JAILBREAK ****` at the bottom of the screen.
4. Copy the KUAL and KOReader files to the Kindle, as described below.
5. Upgrade back to the latest firmware (5.6.1.1): copy `update_kindle_5.6.1.1.bin` to the root folder, eject, and run *Settings → Menu → Update Your Kindle* again.
6. Install the hotfix: copy `Update_hotfix_universal.bin` to the root folder and run *Update Your Kindle* once more. This is what makes the jailbreak work on the newest firmware.

So the whole chain is: downgrade, jailbreak, upgrade, hotfix. The jailbreak cannot be installed directly on 5.6, which is why the detour through 5.4.4 is needed.

Two things to watch out for:

- Do not factory reset the Kindle. Because of Amazon ending support for the old devices, after a reset you will not be able to register it again - this might be a big deal if you have any books purchased via Amazon.
- If the Kindle only charges and doesn’t show up as a drive on your computer, try a different Micro-USB cable - many of them are charge-only.

## What are KUAL, KOReader and kterm

As I can’t log in to an Amazon account on that device, and I didn’t want to bother with converting books from epub to azw3, I decided to go straight to homebrew:

- **KUAL** (Kindle Unified Application Launcher) - a launcher for homebrew apps. It shows up as a book on the Kindle home screen, and after opening it you get a menu from which you start everything else.
- **KOReader** - an open-source document reader that replaces the stock Kindle reading app. It opens epub, azw3, PDF, mobi, cbz and a lot more, has a lot of settings for fonts and margins, dictionaries, and so on. It is the reason I don’t have to convert any books.
- **kterm** - a terminal emulator that runs on the Kindle. It gives you a (root!) shell on the device, a sweet Linux shell on an e-ink screen.

| ![photo showing a kindle running kterm, executing uname -a and cat /proc/cpuinfo command showcasing that it is in fact linux](https://issei.space/images/2026-12-06-kindle/kterm_hu_5ed3e8e5cc9c76cf.webp) |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cat /proc/cpuinfo` and `uname -a` in kterm to prove that it is running linux                                                                                                                              |

## How to actually install the homebrew

My main issue was that it was pretty confusing at first how to actually install any of this. Most sources just give you a `.zip` and expect you to know the *common knowledge* of what to do with it, and I didn’t. On newer Kindles there is also the `kpm` package manager, but it is not available on mine, so everything is manual.

There is no installer - you just copy files over USB, and the Kindle picks them up.

There are two kinds of files to copy:

- **KUAL itself** is a single `.azw2` file (`KUAL-KDK-2.0.azw2`, inside the KUAL `.tar.xz` downloaded from MobileRead). The archive contains a few more files, but this is the only one I needed. Copy it into the `documents/` folder. After you eject the Kindle, it shows up in the library as a book called *Kindle Launcher*. Opening it starts KUAL.

- **Everything else** (KOReader, kterm, other apps) is distributed as a `.zip`, and this is where it gets confusing, because the zips are **not consistent**. KUAL shows everything that sits in `extensions/<app name>/` on the Kindle, so the goal is always to end up with such a folder. Depending on the package:

  - the zip already contains an `extensions/` folder (like KOReader, which also has its own `koreader/` folder next to it) - unzip it and copy the contents to the **root** of the Kindle, so the folders merge,
  - the zip contains only the app folder, with `config.xml` and `menu.json` inside (like kterm) - copy that folder **into `extensions/`**.

  Either way, nothing goes into `documents/`, and you should avoid any extra wrapper folder.

So in practice:

1. Connect the Kindle over USB (use a cable that transfers data, not only charges).
2. Copy `KUAL-KDK-2.0.azw2` to `documents/`.
3. Unzip the KOReader package for Kindle (`koreader-kindle-v<version>.zip` from the KOReader GitHub releases - mine was `koreader-kindle-v2026.07.1.zip`) and copy its contents to the Kindle root. The zip contains just two top-level folders, `koreader/` (the app itself) and `extensions/` (with `koreader/` inside it, holding the KUAL menu entry), so after copying you should have `koreader/` and `extensions/koreader/` in the root. Optionally, for dictionaries, unzip a StarDict dictionary into `koreader/data/dict/`.
4. Unzip kterm (`kterm-kindle-2.6.zip`). Unlike KOReader, it contains just a single `kterm/` folder (with `config.xml`, `menu.json`, `bin/` and so on), so copy this folder into `extensions/` on the Kindle, so you end up with `extensions/kterm/`.
5. Copy your books (epub, PDF, etc.) to the `documents/` folder - or any other folder, as KOReader has its own file browser and doesn’t care where they are.
6. Eject the Kindle properly, open *Kindle Launcher* from the library, and KOReader and kterm should be in the KUAL menu. KOReader comes with a few entries there, such as *Start KOReader* and *Start KOReader (no framework)* - more about the difference below.

If an app doesn’t show up in KUAL, check the folder layout: the app’s entry must be directly at `extensions/<name>/` (with its `menu.json` and `config.xml` inside). It won’t work one directory deeper, such as `extensions/koreader-v2025/extensions/koreader`, nor in the root of the Kindle. Reopening KUAL after copying the files helps too.

This is also how you update things later: copy the new zip over the old files.

## General usability

You can tell that the device has a couple of years on its back and was never a powerhouse. However, for the intended use case - reading epubs/azw3 books, as you would expect from a Kindle - it works great!

When loading a bigger PDF book it is not that responsive, but page flips are still fast enough.

For me, it feels really refreshing to use tech that doesn’t bombard you with notifications - heck, my Kindle is in airplane mode most of the time, so it is not even connected to the internet.

## Improving the UI

At first, when using KOReader, I had an issue where on wake-up of the reader some of the original UI would flash on the screen. The solution was to launch KOReader from KUAL with the *Start KOReader (no framework)* entry. In this mode the stock Kindle system UI (the “framework”) is stopped for as long as KOReader is running, so there is nothing left that could flash on the screen. Now when I wake the reader from sleep, it goes straight to the place I was at!

I also stumbled across the *SimpleUI* plugin for KOReader - it simplifies the interface and gives more options to customize it the way you like.

[https://github.com/doctorhetfield-cmd/simpleui.koplugin](https://github.com/doctorhetfield-cmd/simpleui.koplugin)

| ![screenshot of simpleui home screen](https://issei.space/images/2026-12-06-kindle/simpleui_hu_f0b95e41c53ffb18.webp) |
| --------------------------------------------------------------------------------------------------------------------- |
| SimpleUI Homescreen                                                                                                   |

Installing it is the same copy-over-USB routine: unzip the plugin and copy the whole `simpleui.koplugin` folder into `koreader/plugins/` on the Kindle (so you end up with `koreader/plugins/simpleui.koplugin/main.lua`). Then restart KOReader and the plugin will be there.

## Caveats

One thing to look out for - I noticed that on my unit the back cover is starting to get sticky. It is rubberized, so that was to be expected. I’m using a flip-out case, so it doesn’t bother me. I also highly recommend the flip-out case: it is a super nice feeling to be able to just open the Kindle at random, read for a while and put it back without any interaction with the UI. Another downside of the “(no framework)” mode: when you exit KOReader, the whole Kindle UI has to start again, which takes a while. And you need to exit KOReader every time you want to connect the Kindle over USB, to add new books or homebrew. KOReader lives on the same partition that is exported to the computer in USB mass storage mode, so it cannot run at the same time, and the USB mode itself is handled by the stock system.

There are ways around it, if you are willing to turn Wi-Fi on for a while (I haven’t tried all of them):

- **SSH/SFTP** - KOReader ships with an SSH server (*Network → SSH server* inside KOReader, or *Start SSH server* in the KUAL menu), and you can copy files with `scp` or any SFTP client.
- **Calibre wireless connection** or **cloud storage** - both are available in KOReader’s network menu.
- **OPDS catalogs** - download books straight from an online library.

Or just accept the wait and batch your USB sessions - I add books rarely, so for me it is not a big deal.

The physical dimensions of the 5th/6th/7th gen are the same, so it should still be possible to find new cases.

Also, as these devices are nearly 15 years old, the battery might not hold as much charge as originally. I have had the reader for only a week and read up to 30 minutes a day, but the battery is still at nearly 90%, so in my case I would say it is a good result, but your experience may vary.

The funny thing is that sometimes a replacement battery or a case might cost nearly as much as the whole device, so it doesn’t really seem economically viable.

## Summary

I would say it was worth it. For $20 I got a device that does exactly what I wanted, and so far I’m happy with it - the jailbreak was a bit of a puzzle, but now everything just works and I enjoy reading on it.

As for my original problem, the eye strain: it is hard to say after such a short time, but my impression is that my eyes don’t get tired as quickly as they do when reading on the phone.

I also plan to use the Kindle as an RSS reader, with my [Miniflux](https://miniflux.app) instance as the aggregator, but I haven’t tested it properly yet. For that price it also seems like a bargain as a DIY e-ink display, for example for showing metrics from Grafana or controlling my smart home through Home Assistant. KOReader plugins are written in Lua, so building my own should be quite doable. Maybe that will be a topic for a follow-up post.

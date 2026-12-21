---
title: The idea was so cool, I just had to try it
link: https://unsung.aresluna.org/the-idea-was-so-cool-i-just-had-to-try-it/
source: lobste-rs
published: 2026-12-20T14:13:15Z
updated: 2026-12-20T14:13:15Z
first_seen: 2026-12-21T06:10:17.767310068Z
authors:
- unsung.aresluna.org via anex9d
labels:
- design
- historical
summary: Comments
content: extracted
html: 2026-12-20-the-idea-was-so-cool-i-just-had-to-try-it.html
remote_preview:
  url: https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/ogimage.jpg
---

When Panic started working on their mp3 player in the late 1990s, they wanted it to look “stylish.” The early inspiration was Apple’s own Audio Player for CDs…

![](https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/1.1088w.avif)

…which looked handsome in an early version of dark mode, inspired by professional hi-fi equipment of the era. But it was still a rectangle, and [not everything has to be a rectangle](https://unsung.aresluna.org/not-everything-needs-to-be-a-round-rect/).

Mac OS at the time supported arbitrary shapes, but with one limitation – just like fonts once, the shapes had to be aliased:

![](https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/2-thumbnail.avif)

The alpha channel was a solitary bit – a pixel could only be fully visible or fully invisible. Panic’s Cabel Sasser [wrote about it in 2007](https://www.panic.com/extras/audionstory/):

> \[…\] Long before Mac OS X and Quartz were released, it was generally thought to be completely impossible (or at least really hard) in any computer operating system to have a window with a functioning alpha channel. In other words, while you could easily create a non-square window with transparent parts (such as a hole cut out from the middle of it), it was impossible to have, say, a soft drop-shadow cast off a window — a shadow that gradually blended with the desktop underneath it via different levels of transparency.
>
> It was the not-so-secret dream of interface designers such as myself — particular skin/face designers — to have alpha channeled windows. Suffice it to say, I pestered Steve about this idea constantly. “There’s got to be some way!” I’d say. “Doubtful!” he’d counter.

(“Steve” was Steve Frank, Panic’s cofounder.)

> I kept this up until one day a breakthrough hit us: We could fake it!

Frank [continues](https://www.panic.com/extras/audionstory/popup-stevefaces.html):

> Cabel told me he wanted Audion’s faces to be alpha-channeled onto the Mac OS 8 desktop and I snickered. I may have guffawed. “Yeah, that’s impossible,” I told him. And then a few days later I had a semi-working prototype. The idea was so cool, I just had to try it.
>
> Although there were some tricky bits, it actually wasn’t too bad overall. Before putting Audion’s control window up, we’d grab a capture of the desktop area underneath where the control window was going. Then we’d composite the face onto the desktop chunk somewhere offscreen and finally copy the whole thing back to an onscreen window. So, you actually had an opaque window that appeared to be translucent.
>
> As you dragged the window around the screen, we’d anticipate where it was going to be moved to, use that to update our saved copy of the underlying desktop, re-composite offscreen, and then finally move the actual on screen window.

It was, in effect, a similar idea to that scene from Mission Impossible: Ghost Protocol where the protagonists disappear by projecting an image of the background in front of them:

![](https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/3.1088w.avif)

By grabbing the background, overlaying the window quietly, and then outputting the end result, Audion effectively took on the role of the compositor itself. And it worked well, although you can sometimes see the weight of all the calculations slowing the interface down:

![](https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/4-thumbnail.avif)

Bonus: In later editions, for more capable machines, Audion even introduced live dragging:

![](https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/5-thumbnail.avif)

Sasser:

> Suddenly, with this one addition Audion had catapulted in our minds from “average music player” to “something pretty special”.

But every hack comes with a price. If you’re lucky, that price is only ongoing maintenance. In this case, as you can imagine, there was more. Frank:

> It’s not foolproof though. We had no way of knowing, for example, if an application underneath Audion updated its appearance, so you would get a chunk of the old appearance in Audion. Disconcerting, but I think we did about the best possible job we could have, given the limitations of the Classic Mac OS.

Here’s an example of an occasional compositing failure:

![](https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/6-thumbnail.avif)

Audion’s full-alpha skins were open for others to make, which resulted in some fascinating creations:

![](https://unsung.aresluna.org/_media/the-idea-was-so-cool-i-just-had-to-try-it/7.1088w.avif)

Panic archived a lot of them in 2016 and the [archive](https://download.panic.com/audion/faces/) is still online. I went through it today. It’s a fascinating gallery combining the 1990s aesthetics, the excitement of early Photoshop, and – for many – a certain “graphic design is my passion” vibe:

At least one of the skins recreated the Apple CD Player, while the other pushed even further in the same skeuomorphic direction:

But the particularly enthralling category for me was skins pretending to be “regular UI” – Excel windows, Finder folders, preferences settings – perhaps in part siblings to [boss keys](https://en.wikipedia.org/wiki/Boss_key), or perhaps just because it’s fun:

Particularly interesting was a trash skin, with an extremely minimalistic UI that you could drag off the screen, your only cue being the track name scrolling underneath.

I also liked this particularly inventive interface you were supposed to park in the top left corner – a notch or a dynamic island of its day:

I am including information below on how you can test all these in an emulator.

But Panic went further: in 2021, they created [a version of Audion](https://panic.com/blog/facing-forward/) for modern macOS, and [converted many of the faces](https://download.panic.com/audion-viewer/) so you could use them on your contemporary computer without much fuss.

Already in the 2000s, we got both full alpha compositing and live window dragging in Mac OS X. But the whole package – [the recollection of Audion’s beginnings from 2007](https://www.panic.com/extras/audionstory/) (which you should read because it has surprising twists and turns, including an appearance of a certain Mr. S. P. Jobs), the original skin archive from 2016, and the [2021 resurrection](https://panic.com/blog/facing-forward/) I mentioned – are also a wonderful and warm example of a company celebrating one of its early products.

How to run the original Audion: Go to [Infinite Mac’s Mac OS 8.5](https://infinitemac.org/1998/Mac%20OS%208.5). Wait for it to boot. Click on Multimedia. Double click into Audion 1.0, 2.6.1, or 3.0.2. Double click on the app icon – you might have to scroll the window to see it.

How to play an mp3 file: Drag an mp3 onto the Infinite Mac window. Find it in The Outside World on desktop, then double click on Downloads. (Note that already open windows won’t autorefresh with new contents.) Drag the file onto the Audion app. Thanks to Mihai Parparita for making it so easy.

How to install a skin: Download a face from [Panic’s archive](https://download.panic.com/audion/faces/) (you don’t need the JPEG file). Drag a .sit.bin file to Infinite Mac. Find it in The Outside World on desktop, then click on Downloads. (Note that open windows won’t autorefresh.) Drag the file to Faces. Double click on it to uncompress it. Double click on the face to switch to it in Audion – or go back to Audion, and choose Edit > Preferences from the menu.

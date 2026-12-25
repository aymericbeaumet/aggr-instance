---
title: I Got an E-Ink Keychain Thing
link: https://abhi.now/blog/an-eink-keychain-thing/
source: lobste-rs
published: 2026-12-24T22:47:48Z
updated: 2026-12-24T22:47:48Z
first_seen: 2026-12-25T22:08:52.996267505Z
authors:
- abhi.now by abhigyantrips
labels:
- hardware
summary: Comments
content: extracted
html: 2026-12-24-i-got-an-e-ink-keychain-thing.html
remote_preview:
  url: https://abhi.now/_astro/blog.cafcf32c2ccda0ff3cd6.jpg
---

About a month ago, I saw the [Kodak SlideTag](https://www.kodak.com/en/consumer/product/accessories/slidetag-keychain-photo-display-and-tracker/) for the first time on [WVFRM](https://www.youtube.com/@Waveform). It’s a keychain with a colored e-ink screen on it, that you can change to any picture you like *and* doubles as a [key finder](https://en.wikipedia.org/wiki/Key_finder), sort of like an AirTag.

![The SlideTag, as shown by Kodak. It comes in a bunch of colors that you get through random blind-boxes.](https://abhi.now/cdn-cgi/image/onerror=redirect,width=1680,height=1120,format=webp/_astro/an-eink-keychain-thing-01.CcfuMRMI.jpg)\
The SlideTag, as shown by Kodak. It comes in a bunch of colors that you get through random blind-boxes.

I liked how they looked, and immediately wanted one. Consumerism 1, Abhigyan 0. So I got to ordering.

Shipping to India was hella expensive, so I ordered it to a friend’s dorm in the US. I’m now at the age where I have “*US wale dost*”, friends who’re either studying or settled abroad and can bring things for me when they’re flying to India. I placed the pre-order on [B&H](https://www.bhphotovideo.com/) and received an enthusiastic order confirmation. And so the wait began.

As December went by, I started second-guessing my purchase.

> It was pretty expensive for just a colored e-ink screen. Was I even going to use it that much? It’s taking a long time to deliver, I can see it’s still on backorder. Will it reach by the time my friend flies over? Also, will I even use the key finding thing? The battery seems so easily removable, won’t someone stealing it just remove it and run?

I took some time away from the contemplation by seeing if there are other, cheaper alternatives to the e-ink tag thing. Which is when I found *this*.

![A “Retro Windows Theme” E-Ink Tag.](https://abhi.now/cdn-cgi/image/onerror=redirect,width=1000,height=1000,format=webp/_astro/an-eink-keychain-thing-02.DDrf0-Qf.jpg)\
A “Retro Windows Theme” E-Ink Tag.

It’s from a website called “Shellrus”, which I’m not linking to right now because it looks pretty sketchy; the only items it sells are these e-ink tags and sapphire screen protectors. But hey, it had the tag in stock, and could *apparently* deliver it from China within 20 days.

So I, a cybersecurity engineer by profession, gave my payment details to the site and pulled the trigger. And I, a cybersecurity engineer, am protecting you from a risk I’ve already taken.

I received a tracking link, thankfully, but it was all in Chinese. After refreshing the translated page for a week, I received an SMS from the Foreign Post Customs Office (or something like that) and finally got a call from India Post yesterday about a package being delivered.

And with that I present to you, the tag I’m now proud of.

![The keychain thing.](https://abhi.now/cdn-cgi/image/onerror=redirect,width=3000,height=4000,format=webp/_astro/an-eink-keychain-thing-03.Bmw8T2UR.jpg)\
The keychain thing.

It is, quite honestly, just an e-ink screen and a board encased in 3D-printed resin. I know friends with 3D printers who will scream at me for spending money on this when they could’ve just done it for me. But hey, you can’t stop me from making bad decisions.

This tiny keychain, which is about 4-5mm thick, has no battery or wireless connection at all. It doesn’t connect to any networks or have GPS. Instead, it uses NFC signals from your phone to flash an image on the screen really really fast and — since it’s an e-ink screen — the image will stay there without needing a battery to retain it. Pretty cool, isn’t it?

![A demo from the Shellrus website of the screen flashing the image.](https://abhi.now/cdn-cgi/image/onerror=redirect,width=400,height=400,format=webp/_astro/an-eink-keychain-thing-05.Xr_MhajB.webp)\
A demo from the Shellrus website of the screen flashing the image.

The seller has a proprietary app they linked me to for the NFC flashing, but the first install from the Play Store opened a Privacy Policy about consenting access to my,

- Location (in the foreground)
- Bluetooth Devices
- NFC (ofcourse)
- Device Serial Number & Identity
- …and a list of other things.

Every permission had a justification, but not something I was comfortable with. So I just reverse-engineered the protocols used and vibed[^1] my own version of it, currently called Pinku (Paint + Ink + U? I’m creative that way.)

![A screenshot of the application. I had a little fun with this package called ‘flutter95’.](https://abhi.now/cdn-cgi/image/onerror=redirect,width=1080,height=2240,format=webp/_astro/an-eink-keychain-thing-04.Dyxt8oFK.jpg)\
A screenshot of the application. I had a little fun with this package called ‘flutter95’.

My keychain is now very very cool, and I’m changing images from time-to-time just for fun. Not much else to say; I imported a fancy e-ink tag from abroad and built my own flashing app for it. Just know that I’ll be demo-ing this to people for a while. :)

#### Footnotes

[^1]: I use LLM’s for generating code, but basically nothing else. To learn more, you can read [my AI policy](https://abhi.now/ai).

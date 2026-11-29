---
title: The M-Vave FM-1 FM Synthesizer and the Success of Open Source
link: https://www.hashbangcode.com/article/m-vave-fm-1-fm-synthesizer-and-success-open-source
source: hnrss-org
published: 2026-11-24T15:43:52Z
updated: 2026-11-24T15:43:52Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- speckx
labels:
- open source
- review
- tech
content: extracted
html: 2026-11-24-the-m-vave-fm-1-fm-synthesizer-and-the-success-of-open.html
remote_preview:
  url: https://www.hashbangcode.com/sites/default/files/styles/header_image/public/header-image/the_m-vave_fm-1_fm_synthesizer_and_the_success_of_open_source.png.webp?h=b72fba26&itok=PErGYIhY
---

The M-Vave FM-1 Synthesizer is a small synthesizer with silicone keys and a small 2.7cm colour display. It is designed around reproducing the sound of the Yamaha DX7, which is a synthesizer that was used in a lot of popular music throughout the 80s.

With 27 keys in a standard layout the device can be played like any (very small) piano. The device has built in MIDI and Bluetooth MIDI so it can be easily connected to any keyboard to extend it's capabilities. The default operating system that comes with the FM-1 has an arpeggiator and sequencer that give users the ability to create their own compositions and play back their creations.

At only 16.1cm wide and 9.6cm deep the FM-1 is just slightly bigger than a phone and has a built in battery, meaning that you can pop it in a pocket and create compositions on the go. At just £50-60 the FM-1 is also amazing value, which means that it is much more affordable than most synthesizers on the market. It also comes in a variety of different colours.

I bought an FM-1 with my own money a few weeks ago, and I've been having great fun with it.

![The outside of the M-Vave FM-1, showing the controls and interface.](https://www.hashbangcode.com/sites/default/files/images/fm-1-6.png)

So why am I talking about the FM-1? My interest isn't fully about the device (which is great in itself) but more with the community and open source software surrounding it. The FM-1 has been on the market since mid June this year (2026) and users soon started looking at reverse engineering both the device and the web-based firmware installer.

Some of the initial tear down posts started on Reddit, with people opening the device to pinpoint the hardware used in the FM-1 and how it could be used to run firmware from similar devices.

![A screenshot of a Reddit post looking at the internals of the FM1.](https://www.hashbangcode.com/sites/default/files/images/fm1-teardown-reddit.png)

This work resulted in a [FM-1 resource hub](https://github.com/aroum/fm1-custom-fw/), quickly followed by the first git repositories looking at reverse engineering the [firmware](https://github.com/AL-255/FM-1-RE) and creating custom web-based installers.

One of the first custom firmwares to appear from this work was [FM-1+VA by Baud Girl](https://baudgirl.com/work/FM-1+VA), which was a imagining of the default firmware to create a custom firmware based on live performance and added lots of quality of life features. This firmware was free to use but closed source.

The first open source firmware created for the FM-1 was [Felucca](https://github.com/hugelton/Felucca), which allowed people to generate their own custom firmwares and install them onto the device. Felucca comes with a [web based FM-1 emulator](https://hugelton.github.io/Felucca/webapp/try/) and even an [installer that runs through a browser](https://hugelton.github.io/Felucca/webapp/installer/).

![The FM-1 firmware Felucca, running in the browser. The image shows the emulated screen of the FM-1 with a waveform.](https://www.hashbangcode.com/sites/default/files/images/fm1-felucca-browser.png)

Whilst Felucca was the first, the firmware that really showed what the FM-1 could do was [SLOOP](https://github.com/isod89/sloop-fm1). This firmware turns the FM-1 into a four-track groovebox that can be played live. This includes three synthesizer tracks with 153 sounds and a drum machine that features 37 drum kits. It even includes the ability to add your own samples.

SLOOP improves on the original firmware that M-Vave created for FM-1, but keeps the original functionality like the ability to use the MIDI interfaces. It also has an improved user interface that is quite easy to use. Quite impressive considering the FM-1 only has a few KB of memory.

SLOOP also comes with an editor that you can run in your browser, giving you more control over your music than you'd get with the small screen.

The fact that SLOOP is also open source meant that it opened the floodgates to contributions. Many different firmwares either based on SLOOP or Felucca started being created. Sites like [The Firmware Hub](https://thefirmwarehub.com/) started being created that created lists of firmwares, with new ones being added every day. In fact The Firmware Hub now has 277 firmwares, which has increased by 100 in the few weeks that I've had the device.

And yes, [it can even run Doom!](https://doom.deadlockinteractive.com)

I should point out that many of these custom firmwares have been created through AI systems. There's quite a lot of them that are clearly just lazy re-branding or asset flips of other (better) firmwares. There are also a couple of models of the FM-1 available and vibe coded AI slop firmwares will hardcode certain model codes into the codebase, which will cause problems when installed onto the wrong model. The issue is that the original author doesn't realise that this is a problem so I suggest you tread carefully with installing custom firmwares.

## The Response

M-Vave's response to this could not have been better. It really shows how open source can add to a product when the manufacturer backs the work being done. They saw what the community were doing and have encouraged it by providing tools and documentation to assist in developing software. These are available on the [M-Vave website](https://www.m-vave.com/product?id=fm-1).

I can imagine other manufacturers immediately going into a legal frenzy over this situation, trying to shut down any communities that might exist that are attempting to make the device into a custom system. Can you imagine Nintendo encouraging users in developing custom operating systems for the Switch? Or Sonos helping a community to create custom interfaces for their speakers?

I encourage you to look at buying your own FM-1 to support a company like M-Vave.

## Installing Custom Firmware

Before you look at installing custom firmware you need to run a program called [M-Flasher](https://jvitkauskas.github.io/m-apps/flasher/). This little program will inspect you FM-1 and install a custom bootloader called m-bootloader. Just download and install the program and it will guide you through the process of updating the bootloader, which will be installed in the first 4 sectors of the memory.

This is what your M-Flasher interface should look like after flashing the bootloader.

![M-Flasher, showing the flashed bootloader of the FM-1.](https://www.hashbangcode.com/sites/default/files/images/fm-1-m-flasher.png)

With the m-bootloader installed you can enter a recovery mode by holding down the Play/Stop button whilst turning on the system. This will allow you to recover the device if you have attempted to install a firmware that isn't compatible with the model of FM-1 that you have.

If you have used M-Flasher then please support the author as generating the application for Apple devices does cost money every year.

This application is a good safety net to have if you plan on trying out a few different firmwares. If you happen to install corrupted firmware or the firmware doesn't install correctly on the stock firmware then you'll need to buy extra hardware to force recover the device.

Once you've done that you can then try out some different firmwares, which can all be done through a web browser like Chome, Chromium, Firefox, or Vivaldi. Plug your FM-1 into the USB port of your computer, head to The Firmware Hub, and click install on firmware you like the look of. It will take a few minutes to update so **don't** unplug the device until you are sure it's completed.

If you are wondering what firmware to try then here's a quick list of the ones I have tried.

### SLOOP

[https://thefirmwarehub.com/firmware/sloop/](https://thefirmwarehub.com/firmware/sloop/))

I've talked about SLOOP above, but it's worth trying out. Especially as quite a lot of custom firmware are based on this. SLOOP turns the FM-1 into a very capable little groovebox and is quite fun to use. Once you start installing other firmware you'll see the footprints of SLOOP quite a bit.

### AMB-1

[https://thefirmwarehub.com/firmware/amb/](https://thefirmwarehub.com/firmware/amb/)

AMB-1 is inspired by Brian Eno's album Music for Airports and generates ambient music with minimal controls. I really like this firmware and even spent an afternoon listening to this rather than any other music.

### Frasil

[https://thefirmwarehub.com/firmware/frasil/](https://thefirmwarehub.com/firmware/frasil/)

More ambient music but with more of an emphasis on drone. You play a chord that just goes on forever and then add layers on top.

### LOAF BREAKER

[https://thefirmwarehub.com/firmware/loafbreaker/](https://thefirmwarehub.com/firmware/loafbreaker/)

This takes the old Amen break and a number of other well known drum beats and lets you go to town with multiple loops and effects. LOAF BREAKER even has a built in tutorial to get you used to the firmware. Great fun!

### Doom

[https://doom.deadlockinteractive.com](https://doom.deadlockinteractive.com)

This takes a bit of time to get setup, but it does work. It's a little difficult to control as well.

### Fart Machine One

[https://thefirmwarehub.com/firmware/fart/](https://thefirmwarehub.com/firmware/fart/)

Ok, this is a silly one, but it shows that you can do pretty much anything you want, even this.

## Specs

Here are some specifications of the FM-1.

- Display: TFT color screen (2.7cm x 2.7cm)
- Rotary controls: 8
- Keyboard: 27-key silicone, standard piano layout
- MIDI: USB MIDI · Bluetooth BLE MIDI · 3.5mm MIDI IN (all three usable simultaneously)
- Audio Output: 3.5mm stereo headphone jack
- Built-in Speaker: Yes (auto mute when headphones plugged in)
- Battery: 2000mAh, approx. 12 hours. With USB charging interface.
- Dimensions: 161.5 × 96.5 × 28.6 mm
- Weight: Approx. 251g

## Conclusion

I've been using the FM-1 for a few weeks and I'm really enjoying the experience. The built in speaker is pretty poor, but it's fine for messing around with things. Once you plug in headphones you release the real depth of the audio.

I'm a big proponent of open source solutions and low spec hardware so the FM-1 really fits into my other systems quite nicely. Flashing custom firmwares is really easy and the systems I've tried have all been really good. Amazing what a cheap CPU is capable of.

I've installed some custom knobs on my FM-1; these are just some guitar effect pedal replacement knobs. Make sure you get 6.35mm internal diameter to fit the rotary encoders and no larger than 12.8mm or it will cover the labels.

![This is my own FM-1, sat on my desk. Currently playing some fat beats using the LOAF BREAKER firmware.](https://www.hashbangcode.com/sites/default/files/images/fm-1-phils.png)

You can't buy the FM-1 directly through M-Vave, but they are readily available on AliExpress and Ebay. Just be careful when buying on AliExpress as many listing state that they will have inventory sometime next year. I got my FM-1 from a seller on Ebay, who I'm pretty sure was based in China as it took a couple of weeks to ship.

In fact, I like the FM-1 so much that I've ordered a second unit.

I heard about the FM-1 through some of my favourite content creators, like [Ms Mad Lemon](https://www.youtube.com/watch?v=nQfaOAHCa9o); who used the FM-1 to create music on an Amiga. I don't think it would have appealed if it was a closed system that wasn't capable of modification. I've been stung by that too many times in the past.

The open source firmware and the community behind it have turned this cheap little device into a global phenomenon. This could have been a throw away device that was easily forgotten, but the custom and open nature of the platform along with the support of the manufacturer have made the FM-1 stand out.

More than that, the sites and tools I've linked to above not only support the FM-1 but also support other products like the SMK-37 Pro (also from M-Vave) and the [Model:Cycles](https://www.elektron.se/explore/modelcycles) from Elektron.

M-Vave have recently announced the FM-2, which will be a larger version of the FM-1, featuring an improved CPU and a proper keyboard. I hope that they learn from this experience and also provide the tools needed to create custom firmware straight away. That would certainly get my interest!

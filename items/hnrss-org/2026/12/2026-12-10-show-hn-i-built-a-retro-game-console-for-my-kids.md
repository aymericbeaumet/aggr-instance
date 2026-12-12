---
title: 'Show HN: I built a retro game console for my kids'
link: https://simedw.com/2026/12/10/skiva-retro-console/
source: hnrss-org
published: 2026-12-10T14:04:33Z
updated: 2026-12-10T14:04:33Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- simedw
summary: 'Hi, built a retro game console where my kids can place NFC tokens onto the console to "login" and pick games. My first time 3D printing, a very cool experience. Comments URL: https://news.ycombinator.com/item?id=50838363 Points: 245 # Comments: 59'
content: extracted
html: 2026-12-10-show-hn-i-built-a-retro-game-console-for-my-kids.html
remote_preview:
  url: https://simedw.com/2026/12/10/skiva-retro-console/images/hero-console-zelda.jpg
  alt: I built a retro game console for my kids
---

TL;DR: Skiva is a home-built retro console where each game is represented by a 3D-printed mini-vinyl with an embedded NFC tag. Each kid has their own character token, daily time allowance and save states. It's powered by a Raspberry Pi 5 running a custom Rust app built on top of libretro.

Your browser does not support the video tag.

As my kids are getting older, they want to play more video games. Unfortunately, a lot of games on the iPad are full of ads, parental controls are wonky, and getting the kids to stop playing requires a master's degree in hostage negotiation.

I also missed some of the games from my own childhood.

## The first prototype

Over the summer I started building a simple game console. I wanted each game to be represented by something physical, each kid to have their own time limits, and saving to be effortless.

I wanted to get rid of the infamous "I just need to find a save point" defence!

The first prototype was a Raspberry Pi 5 (4GB, since 8GB was too expensive), an NFC reader and a stack of blank white NFC cards. The kids would tap their personal card to load their profile, and then tap a shared game card to start playing.

Each profile gets a fixed number of minutes per day. When the time runs out, the console takes a save-state snapshot and stops the game automatically.

The runtime is written in Rust, using SDL3 for graphics and audio and libretro for the emulators. It currently supports **SNES, N64, GBA, and PlayStation**. Most of it was straightforward to implement, apart from some N64 performance issues that took a while to iron out. I also built a small companion web dashboard in Elixir with LiveView so I can grant bonus time from my phone.

It all worked well, but it felt a bit sterile with plain white cards and exposed Raspberry Pi cables sitting under the TV.

![Early bench prototype with a Raspberry Pi 5 and a PN532 NFC reader](https://simedw.com/2026/12/10/skiva-retro-console/images/ttp-prototype-bench.jpg)

Then on Black Friday I bought my first 3D printer, and we were off to the races.

## The physical interface

I wanted it to look and feel like a proper game console, with physical objects taking the place of menus.

When one of the kids places their character in the little slot, the console wakes up the TV and switches to the correct HDMI input using HDMI-CEC. They then pick a mini-vinyl from their collection and put it on the turntable to start the game.

Lift the vinyl off and the game is automatically saved. Put it back on tomorrow and it picks up where they left off. Each kid has their own save states, so they can both play *Ocarina of Time* without messing up each other's progress.

The LED ring around the turntable doubles as a countdown timer. As their time runs out, fewer and fewer LEDs are lit. I've also added a physical pause button, which pauses both the game and the timer.

Under the hood, there are two PN532 NFC readers connected to separate I2C buses on the Raspberry Pi. The NFC tags themselves don't contain anything interesting; I just use their unique IDs to look up the corresponding game or player.

High-level architecture of Skiva.

## Designing the enclosure

This was the first time I'd designed physical hardware like this, so I got a bit carried away at first. I wanted the turntable platter to actually spin, and even thought about letting the kids DJ-scratch the discs.

Once I figured out the parts I needed, I ordered them and measured everything with my trusty calipers. Quite a few dimensions differed from the datasheets, probably because I mostly bought cheap components.

For the 3D model I used [build123d](https://github.com/gumyr/build123d), a Python CAD library for parametric modelling. Rather than drawing things in a traditional CAD application, you describe the geometry in code. Being able to use variables, functions, and loops to design physical objects felt surprisingly natural coming from software.

```
1# 68 × 4 mm grooved vinyl with a sealed pocket for a 25 mm NTAG215 coin2with BuildPart() as disc:3    Cylinder(radius=34.0, height=4.0, align=(Align.CENTER, Align.CENTER, Align.MIN))4    for gr in (19.0, 20.8, 22.6, 24.4, 26.2, 28.0, 29.8):5        with BuildSketch(Plane.XY.offset(4.0)):6            Circle(gr + 0.38)7            Circle(gr - 0.38, mode=Mode.SUBTRACT)8        extrude(amount=-0.50, mode=Mode.SUBTRACT)9    with Locations((0, 0, 1.6)):10        Cylinder(radius=13.1, height=1.6, mode=Mode.SUBTRACT)
```

Tip Hover or tap any line to see what it does.

I had Gemini generate an interactive 3D view of the CAD model, where I could pull the console apart, inspect individual components and see how everything fit together. I spent quite a bit of time iterating on the design in this view.

Interactive 3D exploded CAD view: drag to orbit, use the Explode slider, or click any component to isolate it.

Before printing, I used GPT-6.2 Astra to review the CAD geometry. It caught a bunch of small mechanical issues: clearances around the micro-HDMI port, lid-closing tolerances, and rear latch alignment. It wasn't perfect and occasionally suggested things that weren't physically possible, but it still saved a lot of reprints.

![Black PETG lower base fresh off the build plate](https://simedw.com/2026/12/10/skiva-retro-console/images/ttp-base-print.jpg)

## Assembly and what broke

Putting it all together was fun. It was my first time using brass heat-set inserts, which turned out to be surprisingly easy once you've watched enough youtube videos.

![Brass heat-set inserts melted into the black PETG base](https://simedw.com/2026/12/10/skiva-retro-console/images/ttp-heat-inserts.jpg)

![Raspberry Pi 5, cooling fan, and front USB-A panel mounts installed in the base](https://simedw.com/2026/12/10/skiva-retro-console/images/ttp-internals.jpg)

![White top shell showing the 12-LED token ring and three turntable bearings](https://simedw.com/2026/12/10/skiva-retro-console/images/ttp-top-leds.jpg)

 1 / 3 · Brass heat-set inserts melted into the black PETG base.

A few things still didn't survive contact with reality:

**Scrapping the motor.** In the end I removed the turntable motor for v1. The O-ring idler had uneven drag, and despite countless reprints, I couldn't get it to spin smoothly. The motor mount also collided with the stiff front USB-A cable loops when closing the lid, and it was louder than I liked.

**RF interference on the LEDs.** Once the lid was closed, the 12-LED ring around the player token slot started cycling through random colours. Opening the lid would fix the problem. The culprit seemed to be the 13.56 MHz NFC reader sitting right next to it, interfering with the LED data signal.

Since WS2812B LEDs remember their last colour, there's no reason to keep sending them the same data. Changing the Rust driver to only write to SPI when the pixel buffer actually changes fixed it completely.

## Printing the vinyls and tokens

With the console closed up, I printed the multicoloured mini-vinyls and sculpted animal tokens (a cat and a dragon for the kids).

Each disc has an internal circular pocket for a 25 mm NTAG215 coin tag. I pause the print at layer 13 (right before the first bridging layer closes the pocket), drop the tag in, and resume. Pro tip: put a tiny swipe of glue stick on the bottom of the tag first, or the part-cooling fan will blow it right out of the pocket when the print resumes.[^1]

![Finished multicoloured mini-vinyls and sculpted cat and dragon player tokens](https://simedw.com/2026/12/10/skiva-retro-console/images/ttp-vinyls-tokens.jpg)

## Bill of materials

Some of the components came in packs, so this is closer to what I spent than the actual cost of building a single console. I've got plenty of spare parts for v2.

| Part                                                     | Qty | Cost                 |
| -------------------------------------------------------- | --- | -------------------- |
| Raspberry Pi 5 (4 GB) + heatsink + 30 mm fan             | 1   | \~£100 ($130)        |
| USB-C power supply + micro-HDMI cable + microSD card     | 1   | \~£19 ($25)          |
| PN532 NFC reader modules (I2C)                           | 2   | £9.99 ($13)          |
| WS2812B 24-LED ring                                      | 1   | £3.99 ($5)           |
| WS2812B 12-LED rings                                     | 4   | £12.49 ($16)         |
| 12 mm momentary push buttons                             | 6   | £6.49 ($8)           |
| Panel-mount USB-A extension cables                       | 2   | £8.99 ($12)          |
| 25 mm NTAG215 NFC coin tags                              | 50  | £7.57 ($10)          |
| 625ZZ bearings, 5×16×5 mm                                | 20  | £8.19 ($11)          |
| Brass heat-set inserts, screws, jumper wire, rubber feet | -   | £28.57 ($37)         |
| PETG & PLA filament (~350 g)                             | -   | \~£3 ($4)            |
| **Total**                                                |     | **\~£208 ($271)**[^2] |

## Conclusion

I'm really happy with v1 of this build, and the kids are loving it.

For a long time I've felt empowered to build whatever software I could imagine, while the physical world always felt much harder to shape.

With a 3D printer, a couple of LLMs to guide my hand, and cheap off-the-shelf electronics, that barrier feels mostly gone.

I ordered most of the parts on Thursday, started building on Friday evening and had a working console by Sunday evening.

I suspect I'll be spending quite a bit of time in front of this 3D printer.

[^1]: Learned this the hard way on the first Zelda disc.

[^2]: Dollar figures are at £1 = $1.30. The Pi, power supply, HDMI cable, and microSD are estimates; every other line is what I paid in December 2026. The spinning-platter experiment (N20 motor, DRV8833 drivers, O-rings, and IR sensors) added another £32.47 ($42).

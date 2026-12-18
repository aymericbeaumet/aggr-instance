---
title: My first hardware project in Shenzhen
link: https://livingmechanisms.com/blog/piaf-in-shenzhen/
source: hnrss-org
published: 2026-12-18T03:26:32Z
updated: 2026-12-18T03:26:32Z
first_seen: 2026-12-18T14:54:43.681516705Z
authors:
- meixg
content: extracted
html: 2026-12-18-my-first-hardware-project-in-shenzhen.html
remote_preview:
  url: https://livingmechanisms.com/share.png
---

I went to Shenzhen to see what else I could do besides software, before it’s too late. I didn’t have anything specific in mind. I was looking into consumer hardware, logistics, manufacturing, furniture…

I was there for [Mushenzhen](https://mushenzhen.xyz/), a month-long hardware event. After a few conversations, I figured the best way to get to know the city was to give myself a real project.

I wanted to go through the whole process of making a consumer product. I also had 15 days before my flight back to France, so I had to pick something simple enough to actually finish.

I settled on an air quality monitor with an e-ink display. I still wanted to design my own PCB and have the case CNC machined out of aluminum. I wanted it to look and feel like a finished product.

Probably worth mentioning at this point that I’d never designed a PCB or used CAD. **My plan was to “vibe code” the whole thing with AI.**

I didn’t want to risk losing my Claude account by using it in China, so I used Gemini 4 Neon and Antigravity for the engineering work.

Day 1 I [posted the challenge on Twitter](https://x.com/thibault_mthh/status/2127715438733750577). It got enough attention that I started thinking about what it would take to make more than one.

I started by iterating on images with Nano Banana. Eventually I got one that I liked enough to use as the starting point for both the design and the features.

[![The concept image I started with](https://livingmechanisms.com/_astro/concept.DY3qNXUe_1fEd8K.webp)](https://livingmechanisms.com/_astro/concept.DY3qNXUe.jpg) \
The concept image I started with

I figured the project was simple enough that I could skip the breadboard and go straight to the PCB. First I asked Gemini to draw just the schematics for each part of the device.

- ESP32 microcontroller
- Speaker amplifier
- E-ink display driver
- LED array
- Buttons
- USB power input

Once a few subagents had reviewed the schematics, I moved on to the board layout. I’m still not sure exactly how the AI routed the traces. My best guess is that it used an existing autorouter and made some adjustments by hand.

I’ve since learned about another approach I’d like to try. You can have the AI write an autorouter specifically for your board, instead of spending its time tweaking the settings on an existing one.

I didn’t know enough to review the board myself. I ran more subagents than I could count, gave them different review strategies and skills I’d found online, and asked them to run simulations.

Day 5 It took three and a half days from starting the design to submitting the board for manufacturing and assembly. I ordered through [JLCPCB’s domestic site](https://www.jlc.com/). I paid €385 for five assembled boards, including €125 to rush the order.

I placed the order at noon.

While I waited, I checked whether the case could actually be machined. It needed some work. Even after making the changes, I wasn’t confident the PCB would fit, so I held off on ordering the aluminum case until I had a board in my hands.

I’d also started noticing that different AI conversations were drifting apart. The schematic and the board layout could disagree. A part in the design might be different from the one I’d picked out to buy.

That got me thinking about hardware as code. What if the design lived in a set of linked files that I could track in Git, and every agent worked from those same files?

So I built my own. It’s not perfect, but it worked for me. It also kept track of the parts I bought and the volume quotes I got from suppliers. I even had Gemini negotiate directly with merchants on Taobao.

[github source of the project](https://github.com/thibaultmthh/piaf-plm)

The e-ink display cost me about $20 and the air quality sensor was $55.

Day 10 The boards arrived in the morning. I carefully tested one subsystem at a time. Everything worked except the e-ink display. I’d made a pretty dumb mistake. The connector on my board expected the gold contacts on the bottom of the ribbon cable. They were on top.

Day 11 Someone had given me the contact details of a woman with a stall in Huaqiangbei, Shenzhen’s electronics market. I’d been told she could “find you anything there.” I messaged her the part I needed and got straight on the metro to pick it up.

I found someone with the soldering equipment to replace the connectors on all five boards. All in, it took three hours and cost me $23 for all five boards.

I still had time to get back to the coworking space, assemble everything in a 3D-printed case and confirm the order for two aluminum cases that Friday afternoon.

[![Piaf running in the 3D-printed case](https://livingmechanisms.com/_astro/prototype.DeOmLGV9_20ECkQ.webp)](https://livingmechanisms.com/_astro/prototype.DeOmLGV9.jpg) \
Piaf running in the 3D-printed case

Day 14 By Monday the cases were ready, so I went to pick them up at the factory.

[![The two aluminum cases at dinner with the factory owner](https://livingmechanisms.com/_astro/dinner.DJQL2_bT_1YStCD.webp)](https://livingmechanisms.com/_astro/dinner.DJQL2_bT.jpg) \
The two aluminum cases at dinner with the factory owner

The owner invited me to dinner. He didn’t speak English, and for a while we sat there with very little to say to each other. It was a bit awkward.

By the end of the meal, he’d brought up pricing for mass production. I thought we’d be negotiating the price. We ended up spending most of the time talking about how to simplify the machining so it would cost less.

Day 15 Here’s how Piaf turned out after final assembly.

I’m pretty proud of what I managed to build in about two weeks. I also got lucky that the AI didn’t make a bigger mistake. I really didn’t have much time to fix anything.

I’m back in France now. After seeing the response on Twitter, I’m getting ready to launch Piaf on Kickstarter to fund the first production batch.

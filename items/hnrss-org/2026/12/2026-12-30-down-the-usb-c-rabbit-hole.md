---
title: Down the USB-C rabbit hole
link: https://chuck.is/usb-c/
source: hnrss-org
published: 2026-12-30T17:21:28Z
updated: 2026-12-30T17:21:28Z
first_seen: 2026-12-30T21:14:23.952310925Z
authors:
- speckx
content: extracted
html: 2026-12-30-down-the-usb-c-rabbit-hole.html
remote_preview:
  url: https://chuck.is/usb-c/shit%20switch.jpg
---

* * *

## Down the USB-C Rabbit Hole

Published: 2026-12-27

I've recently fallen into a bit of a USB-C obsession (one cable/connector to rule them all!). I replaced some of my older USB-A type accessories that were showing their age (or straight-up broken) with USB-C equivalents. One thing I've learned is that some companies, especially cheap no-name brands on Amazon, make products that do not follow the official USB-C specification, and as a result, we have a bunch of products and adapters that don't work the way you'd expect them to.

A few months back I picked up a cheap no-name USB-C powered Ethernet switch from Amazon. They called it an "Ethernet switch splitter hub," which is super triggering as a networking guy, but I digress. I figured it might be handy to have a small portable switch that I can power with any USB-C cable. Unfortunately, this was not the case. It only works with a USB-C to USB-A cable, not with a USB-C to USB-C cable. It took a bit of research to determine why: the manufacturer did not include the two 5.1 kΩ “CC” resistors that usually sit near the USB-C receptacle, therefore it's not compliant with USB-C standards.

![](<https://chuck.is/usb-c/shit switch.jpg>)\
A non-compliant USB-C-powered switch

A compliant USB-C port that *supplies* power keeps its power *off* until it detects that those resistors are present on the other end. Because those resistors are absent on the other end (the switch), it never receives power. On the other hand, a USB-A port supplying power has no such check and will therefore always supply 5 V, which is why the A-to-C cable works. I could have soldered on a couple resistors myself, but 1) I'm not super confident with my soldering skills and 2) this type of behavior from a company (cheap or otherwise) should not be rewarded with a sale.

![](https://chuck.is/usb-c/cablematters_switch.jpg)\
A compliant USB-C-powered switch

I personally do not appreciate manufacturers cutting corners or simply ignoring official specification, so I returned it and picked up two other small form factor USB-C powered switches to see if they worked with a standard USB-C to USB-C cable: a Cudy USB-C powered switch and a Cable Matters USB-C powered switch. Both of these companies are reputable and both actually follow USB-C spec in this regard. I initially bought them to test which was better, but since they both worked and were relatively cheap, I decided to keep both.

Now, let's talk USB-C adapters. I figured that I could just buy a handful of solid USB 3.2 USB-C cables along with some adapters for my everyday needs, like USB-A, micro-USB, etc. I've since learned that this is not as simple as I thought. Adapters with a USB-C female end and a different male end aren't allowed by the USB-C spec.

![](https://chuck.is/usb-c/usb-c-to-a.jpg)\
A non-compliant USB-C female to USB-A male adapter

USB-C has two sets of high-speed USB 3 pins, one for each way you can insert the plug. USB-A and micro-B have only one set of USB 3 lanes, so passive adapters with a USB-C socket wire that single set to just one side of the socket. Making it work in both orientations would require a switching chip inside the adapter which adds to cost. That means that there is a "correct" orientation where you'll get USB 3 speeds, and then the "wrong" orientation where the USB 3 lanes don't connect. It then falls back to the USB 2.0 pins which are wired on both sides and you'll get 480 Mbps as opposed to 5 Gbps.

I specifically had this issue for months without even realizing it, and resolving it opened up another can of worms. I have a USB-C hub plugged into the back of my monitor with a webcam, light, Ethernet dongle, and bolt connector for my MX Master 4 plugged in. The hub was plugged into a USB-C to A adapter which went into my monitor's USB-A USB 3.0 port, and it turned out the adapter had been in the wrong orientation the whole time. This wasn't a big deal for the mouse, webcam, and light, but the gigabit Ethernet dongle was capped to around 300 Mbps due to the USB 2.0 limits. I initially thought it was a happy ending, but then I noticed that my wireless keyboard was intermittently dropping out. The keyboard's wireless dongle was plugged into the other USB-A port in the back of the monitor only a few inches from the USB-C hub, and once the hub actually began to operate at USB 3 speeds, it created RF interference. Apparently, USB 3.0 interferes with 2.4 GHz devices and [has been well documented by Intel](https://www.intel.com/content/www/us/en/content-details/841692/usb-3-0-radio-frequency-interference-impact-on-2-4-ghz-wireless-devices-white-paper.html).

A few other things I've learned:

- Another reason USB-C female to USB-A male adapters are prohibited: attach one to a USB-C to USB-A cable and you've made an A-to-A cable, which connects two 5 V power sources directly. Current can then flow back from one into the other, and since many USB ports aren't built to handle that, it can damage a port, a charger, or even a motherboard.
- USB-C splitters are non-compliant - if you have two devices plugged into a port, there's a potential conflict in terms of power negotiation.
- It's recommended that USB-C 3.2 Gen 2 cables do not exceed 1 meter because data speeds cannot be guaranteed beyond that. This isn't to say it doesn't work (I am using a 5 ft cable to connect my laptop to my USB-C hub monitor).
- USB-C extension cables and couplers are prohibited/out of spec.
- Multi-port power adapters that claim 100 W may only be 65 W for each port. Then plugging in a second device can briefly cut power to the first while the charger renegotiates.

In summary, this has been a big learning experience. I am by no means a USB-C expert, but I do believe that USB-A's time has come to an end and that the tech world should fully embrace USB-C for everything - while also understanding when a device or adapter doesn't follow spec, or what the limits are in terms of capabilities.

*Thanks for reading. Feel free to send comments, questions, or recommendations to hey@chuck.is.*

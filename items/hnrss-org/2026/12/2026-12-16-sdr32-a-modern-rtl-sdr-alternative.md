---
title: SDR32 – A Modern RTL-SDR Alternative
link: https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative
source: hnrss-org
published: 2026-12-16T17:54:12Z
updated: 2026-12-16T17:54:12Z
first_seen: 2026-12-17T00:52:37.931924375Z
authors:
- zdw
content: extracted
html: 2026-12-16-sdr32-a-modern-rtl-sdr-alternative.html
remote_preview:
  url: https://cdn.hackaday.io/images/resize/600x600/5932171794220833174.jpg
---

Not a member? You should Sign up.

For over a decade, the RTL-SDR has been the undisputed king of entry-level software-defined radio—but its hardware is showing its age. Limited by an 8-bit ADC, a 1.7 GHz frequency ceiling (missing the 2.4 GHz ISM band), and a narrow 2.8 MHz bandwidth, it's due for an upgrade. With former alternatives like the MSi001 now discontinued, there's a clear gap for a modern, low-cost successor. Our Solution: SDR32 SDR32 is an independent hardware project built to be a true modern alternative to the RTL-SDR. Hardware Specs: Frequency Range: 1 MHz - 4 GHz (covers the 2.4 GHz ISM band) ADC: 10-bit dual-channel, 20 MSPS Bandwidth: Up to 20 MHz in buffer mode (with overclocking potential) Interface: USB 2.0 High-Speed (480 Mbps) powered by a WCH CH32V467 RISC-V MCU Tuning: DVB-S2 IQ tuner paired with a secondary mixer Buffer: Utilizes the MCU's internal 8 MB PSRAM for sample buffering v0.2 Tested: Successfully received test signals from a TinySA Ultra—see the project logs.

**Technical Highlights**

Here are the core technical tricks that make SDR32 dongle possible:

- Hijacking the DVP port as a High-Speed Parallel Port: Instead of using standard SPI or an external FPGA, we are feeding the 10-bit parallel output of the AD9201 ADC directly into the MCU's DVP (Digital Video Port). By tricking the hardware into thinking it's receiving a JPEG image, we can continuously stream raw ADC data into memory.
- USB HS Speed & Bandwidth: Pushing the USB 2.0 High-Speed interface to **40 MB/s**, our streaming pipeline comfortably delivers up to **16 MHz** real-time bandwidth in 8-bit mode, or 10 MHz in 10-bit mode.
- Buffering with PSRAM: Using the **8 MB** PSRAM on the CH32V467 MCU, we bypass the USB bottleneck for burst captures. This unlocks the full native performance of the ADC at **20 MSPS** (10-bit), or even up to 22 MSPS when overclocked, without dropping a single sample.
- Solid Clocking: A ±0.5ppm TCXO feeds an Si5351 clock generator, which provides all the necessary clock signals for both the RF analog frontend and the ADC sampling.
- Open-Source Software & Ecosystem Compatibility: We are actively developing **Synapse**, a custom GUI/CLI for Windows written in C++ with ImGui. We are also working on compatibility/drivers to make SDR32 seamlessly work with popular existing software like SDR++, GQRX, and SDR#.

**Block Diagram**

*The architecture diagram below was generated with a little help from Gemini. It might have some minor errors or missing nets, but it gives you a good idea of the overall flow. At its core, it's a classic, discrete SDR receiver architecture.*

![](https://cdn.hackaday.io/images/1459411794307130275.jpg)

- ### [SDR32 v0.2 Test Report](https://hackaday.io/project/207324/log/254153-sdr32-v02-test-report)

   [Synapse](https://hackaday.io/hacker/1883186-synapse) • a day ago • [0 comments](https://hackaday.io/project/207324/log/254153-sdr32-v02-test-report#discussion-list)

  SDR32, a CH32V407-based wideband receiver with a TV tuner front-end, an ADF4360 LO, an external mixer and a 10-bit ADC, receives **0.5–4500 MHz at 20 MSPS** and **0.5–4500 MHz at 25 MSPS**, with gaps documented below. **25 MSPS gave the best measured results**—strongest signals, all **18/18** measured complex points pass 15 dB image rejection, and 2450 MHz averages **29.9 dB**—but it is an overclock of the ADC/tuner, and LPF/LO settings were not equal across rates. Why the overclock wins is an open question; see §6. **20 MSPS** is useful at 3.0/3.6 GHz where 25 MSPS is weak, but LPF8 and LO placement leave gaps at 1.8–2.15 GHz. The requested **10 MSPS / LPF 4 MHz** run detected **27/38** points (highest confirmed 4500 MHz); it is the narrow-channel mode, with more gaps than 25 MSPS.

  **At a glance**

  - **Coverage:** 20 MSPS 26/38; 25 MSPS 31/38; 10 MSPS/LPF4 27/38. Highest confirmed RF: 4500 MHz (20 MSPS), 4500 MHz (25 MSPS), 4500 MHz (10 MSPS).
  - **Image rejection:** 25 MSPS 18/18 complex points ≥15 dB; 20 MSPS 12/14 (failed: 1200 MHz (13.9 dB), 2600 MHz (14.7 dB)); 10 MSPS 14/14.
  - **2450 MHz:** 25 MSPS 29.9 dB average, −39.2 dBFS; 20 MSPS 21.4 dB average with LO 1360 (LO 1320 is weak at 20 MSPS); 10 MSPS: -58.0 dBFS at +3.44 MHz, IRR 23.5 dB.
  - **LO choice is part of the result.** 20 MSPS/2450 needs LO 1240/1340/1360, while 25 MSPS/2450 works with LO 1320; 3600 MHz works with LO 2600/2640. LO≈IF produces leakage, and 1400/2800/2850 are out-of-spec.
  - **Overclock caveat:** 25 MSPS is above the ADC's nominal rate yet wins in these measurements. The comparison is not clean: LPF corners are 10 vs 8 vs 4 MHz, and LO/IF/tune choices differ by rate. Do not conclude 25 MSPS is inherently better until a same-LPF/same-LO test is done.
  - **Not there yet:** 2800 and 4800–5000 MHz fail at all tested rates; 4875 MHz was not reproduced with LPF10; 5 GHz is not reached; 16 MSPS fails, 22 MSPS is marginal.

  **What this is.** SDR32 is a CH32V407-controlled wideband receiver: a TV tuner front-end, an ADF4360 LO, an external mixer, a 10-bit ADC and USB HS capture. This report measures the receive path only — which RF frequencies can be downconverted, how strong the tone is, and how much image rejection is available. It is not a calibrated sensitivity or noise-figure measurement.

  ## 1\. Coverage

  All 38 RF points were tested at each rate: 0.5, 0.8, 1, 2, 5, 10, 20, 50, 100, 200, 250, 300, 400, 500, 700, 900, 1000, 1200, 1500, 1800, 2000, 2150, 2200, 2400, 2450, 2500, 2600, 2725, 2800, 3000, 3300, 3600, 3900, 4200, 4500, 4800, 4875 and 5000 MHz. A point counts as detected when the tone is above −65 dBFS and ≥20 dB above the noise floor.

  ![](https://cdn.hackaday.io/images/8635591797351713958.png)

  Figure 1. Detected tone level. Gaps are undetected points; diamonds are sub-MHz/low-IF coverage-only points (no IRR claim).

  | RF band       | 10 MSPS / LPF4 | 20 MSPS / LPF8 | 25 MSPS / LPF10 |
  | ------------- | -------------- | -------------- | --------------- |
  | 0.5–1 MHz     | 3/3†           | 3/3†           | 3/3†            |
  | 2–400 MHz     | 10/10†         | 9/10†          | 10/10†          |
  | 500–1000 MHz  | 4/4            | 4/4            | 4/4             |
  | 1200–1500 MHz | 2/2            | 1/2            | 0/2             |
  | 1800–2150 MHz | 2/3            | 0/3            | 3/3             |
  | 2200–2725 MHz | 3/6            | 4/6            | 6/6             |
  | 2800–3600 MHz | 1/4            | 3/4            | 2/4             |
  | 3900–4500 MHz | 2/3            | 2/3            | 3/3             |
  | 4800–5000 MHz | 0/3            | 0/3            | 0/3             |

  † Sub-MHz and low-IF points are coverage-only: the source is real and/or LO products dominate, so no image-rejection number is claimed.

  **What the coverage means**

  - **25 MSPS gave the widest measured coverage.** It passes 1800, 2000, 2150, 2200, 2400, 2450, 2500, 2600, 2725, 3900, 4200 and 4500 MHz; its failures are 1200, 1500, 2800, 3000, 4800, 4875 and 5000 MHz.
  - **20 MSPS** passes 500/700/900/1000 MHz, 2400/2500/2600/2725, 3000, 3300, 3600, 4200 and 4500 MHz. It fails 400, 1500, 1800, 2000, 2150, 2200, 2450 (LO 1320), 2800, 3900, 4800, 4875 and 5000 MHz; 1200 and 2600 are detected but their IRR is below 15 dB. Its 3.0/3.6 GHz performance is better than 25 MSPS.
  - **10 MSPS / LPF 4 MHz** is the narrow-channel mode: 27/38 detected (highest confirmed 4500 MHz). Failures: 2150, 2200, 2400, 2500, 2800, 3000, 3600, 3900, 4800, 4875, 5000. Three points (100, 1500, 2450 MHz) were retuned to keep the baseband inside the 4 MHz filter; full details and raw data are in the repository.
  - **Sub-MHz and low-IF:** 0.5/0.8/1 MHz work...

  [Read more »](https://hackaday.io/project/207324/log/254153-sdr32-v02-test-report)

- ### [Log on v0.2 Board (CH32V407)](https://hackaday.io/project/207324/log/253719-log-on-v02-board-ch32v407)

   [Synapse](https://hackaday.io/hacker/1883186-synapse) • 12/05/2026 at 12:43 • [0 comments](https://hackaday.io/project/207324/log/253719-log-on-v02-board-ch32v407#discussion-list)

  **Oct. 12**\
  Finished laying out the new PCB (v0.2) to meet SMT assembly requirements—and it's smaller now! Managed to shrink the board length from 80 mm down to 68 mm, largely thanks to swapping the wire-wound baluns for MLCC baluns.

  Since driving the ADC clock from MCU PWM (the low-cost oscilloscope trick) still had too much phase noise, I switched to an Si5351A to generate synchronized DVP PCLK and ADC sampling clocks. Going with the QFN 4-output variant to minimize phase noise paid off: it gives me enough channels to clock the ADC, LO, and tuner all from the Si5351A, referenced to a ±0.5 ppm TCXO for solid clock quality. I also optimized part selection and footprints for production and switched to JLCPCB's 7628 stackup to use their economic SMT assembly—though I still left a few parts unpopulated to hand-solder and save some money.

  **Oct. 16**\
  Call it a "cool-down review" if you want—mostly just procrastinated—and finally sent the board out for fabrication today. The CH32V467 was out of stock, so I had to place a backorder and wait.

  **Oct. 22**\
  Still zero movement on the CH32V467 backorder. Asked today and found out the lead time is 35 days—a whole week wasted waiting—and Taobao only had the pin-to-pin compatible CH32V407, also in low stock. Had to scramble, pay a markup online, and ship a replacement MCU directly to JLCPCB to keep things moving.

  **Nov. 1**\
  The v0.2 PCBA arrived. Even though JLCPCB already assembled the big QFN MCU, the remaining small QFN chips I left out to save money are brutal to hand-solder. I'm not great with solder paste and a hot-air gun—really regretting not paying a bit extra to have them all assembled. Never doing that again. With CH32V4x7 supply this tight, I'm not even sure when I'll be able to run another SMT batch. Worse yet, between dealing with the CH32V467 shortage and first-time SMT jitters, I forgot to double-check the BOM and never ordered the 25 MHz crystal for the MCU.

  **Nov. 2**\
  Mustered up the courage to finish soldering the board. Instead of hitting the solder paste straight with hot air, I applied paste and melted it with a soldering iron first—basically pre-tinning the pads—then finished with the hot-air gun. Only ordered the crystal today, but to my surprise, USB still enumerated without a crystal at all. Makes me wonder if the v0.1 CH32V307 failed to enumerate simply because it had a crystal with the wrong frequency—turns out no crystal works fine (though I still lean toward it being a soldering issue on the common-mode choke).

  **Nov. 5**\
  Running an AI agent with a DeepSeek harness is way better than a browser chat box. It's been super handy for developing both the firmware and the host software—to the point where I barely even have to read the code.

  **Nov. 7**\
  Hit a minor snag where the AI kept mixing up the package variant and writing the wrong firmware. Finally got Si5351 frequency control working, though DVP capture still has some issues. Also, the mixer branch seems to be running pretty hot—hot enough that I could smell that "hot-air gun baking a PCB" scent.

  **Nov. 9**\
  DVP capture from the ADC works now, but I can't get any RF signal through at all, and the ADC is clipping heavily. Could it be a DC-coupling issue? Checked the datasheet and realized that at 3.3 V supply, the ADC's common-mode voltage shouldn't be 3.3 V / 2. Looks like the next revision will need AC coupling with external biasing. Feeling pretty stuck—this rev feels like a write-off, and there are enough serious hardware issues that I'm tempted to just scrap it and move on to v0.3.

  **Nov. 16**\
  Having to press the BOOT button every time to enter flashing mode got old fast, and it hit me today that I should build automatic IAP firmware updates into the host tool—end users obviously shouldn't have to hold a button just to update firmware. Plus, adding a CLI to the host software makes AI-assisted debugging way smoother than a GUI. With that in place, the AI can now run the entire code-flash-debug loop completely hands-off.

  **Dec. 2**\
  Since the MCU...

  [Read more »](https://hackaday.io/project/207324/log/253719-log-on-v02-board-ch32v407)

- ### [Log on v0.1 Board (CH32V307)](https://hackaday.io/project/207324/log/253718-log-on-v01-board-ch32v307)

   [Synapse](https://hackaday.io/hacker/1883186-synapse) • 12/05/2026 at 12:22 • [0 comments](https://hackaday.io/project/207324/log/253718-log-on-v01-board-ch32v307#discussion-list)

  **Sept. 3, 2026**\
  Finished routing the first full-receiver PCB (v0.1) and sent it off to JLCPCB for fabrication.

  **Sept. 11**\
  Gosh, hand-soldering 0402 components is rough—I'm definitely switching to SMT assembly for the next revision. Managed to get the ADC, MCU, bias-T, and a few other parts soldered before calling it quits. It looks terrible in the photo below (taken later, after I'd already desoldered the reusable parts for the v0.2 board to save a bit of money).

  ![](https://cdn.hackaday.io/images/6008551796472851169.jpg)

  USB enumeration failed, though. I suspect the crystal frequency doesn't match what the default bootloader expects.

  **Sept. 14**\
  Parts from my online order arrived. Swapped in an 8 MHz crystal, still nothing. Reworked the USB common-mode choke, and the MCU finally showed up (which makes sense—those pins and packages are tiny compared to my soldering skills). Ran a speed test with wchdebug and hit 43 MB/s.

  **Sept. 15**\
  Started building the host software in Avalonia, since I'd heard C# has a lot of perks for Windows desktop apps. Put together a quick throughput test first—running over the libusb driver, it reached 41 MB/s.

  **Sept. 16**\
  Got basic GPIO control working from the GUI over USB EP0. At least I can toggle pins like a switch now.

  **Sept. 19**\
  Stuck on EP6 bulk transfers, and even AI couldn't track down the issue. On top of that, I'm a bit let down by Avalonia, and having to rely on an unmaintained libusb wrapper (LibUsbDotNet) feels like a dead end. Plenty of SDR host tools are written in C++ anyway, which made me rethink an assumption I've held for years—that C# is the standard way to go for desktop apps. I'm ready to drop it.

  **Sept. 20**\
  The parallel pinout between the ADC and the MCU needs to be fixed on the next board. To make PCB routing easier, I wired the ADC's parallel output bits to the MCU's Port C (PC) I/O bank out of order instead of matching IOx to Dx one-to-one, thinking I could just unscramble the bits in firmware or on the host. Looking back, that was a pretty naive idea—software bit-remapping is nowhere near fast enough to keep up.

  **Sept. 21**\
  Decided to pivot the host software stack. For performance, C++ with libusb and Dear ImGui (docking) makes a lot more sense, and C++ just fits this kind of project better. Big thanks to AI for helping get things moving.

  **Sept. 30**\
  I'd been uneasy about using an MCU PWM output to clock the ADC because of phase noise—while low-cost, FPGA-less MCU oscilloscopes drive the AD9288 that way, an SDR is much less forgiving. I noticed the MCU has an MCO clock-output pin and thought about switching to that, only to realize you can't use PWM to capture MCO and trigger DMA under the MCU's timing constraints. That pushed me to look at the DVP interface, but the CH32V307 doesn't come in a small package with DVP. So I looked at the CH32V407 (cheap and in stock on LCSC), and then landed on the CH32V467, which adds internal PSRAM for buffering at barely any extra cost.

  That was my daytime train of thought. By evening, I realized something didn't add up—those MCU + AD9288 oscilloscope designs never mentioned running into that problem. After checking this forum thread, it turns out they really do use PWM to clock the ADC, which actually makes timing easier to control. So my original scheme was fine after all. Still, the detour wasn't a total loss: moving to the CH32V467 gives me a higher-frequency external crystal (which should help phase noise slightly), a faster MCU, and built-in PSRAM for buffering, opening the door to higher sample rates later on—even if overclocking tops out around 22 MSPS, it's better than nothing.

  With the main MCU changing, there's no point continuing work on the v0.1 board. End of log.

- ### [Introducing Team Synapse and the Origin of SDR32](https://hackaday.io/project/207324/log/252905-introducing-team-synapse-and-the-origin-of-sdr32)

   [Synapse](https://hackaday.io/hacker/1883186-synapse) • 11/14/2026 at 11:30 • [0 comments](https://hackaday.io/project/207324/log/252905-introducing-team-synapse-and-the-origin-of-sdr32#discussion-list)

  *This post is just about the project's background. No hardcore technical details or dev logs here—just the story.*

  If we trace back far enough, it all starts with "Synapse". It all began with an anime called Heaven's Lost Property (Sora no Otoshimono). Back in the summer of 2022, during a university field trip to some companies, my mind was wandering—I really wanted to build a drone. I decided to name my projects after the "Angeloids" from the anime, so my imaginary faction became "Synapse".

  *Anyway, since I didn't actually form a team, the "Team" is just me right now. You can call me Xiang Shan, or Syren 001—yeah, like "Lab Member 001" from Steins;Gate. "Syren" is a mix of Synapse and ren (the pinyin for human/person). So, Syren just means the members of Synapse.*

  The idea for SDR32 started around early 2023. The original spark was thinking about drone video transmission, which led me down the rabbit hole of SDRs. I realized I could use an MCU's built-in ADC to sample a tuner's baseband output. That's how "SDR32" came about—SDR by a 32-bit microcontroller.

  I looked at the AT32F435, which had a fast ADC, but it was single-ended (a pain for I/Q), and it only had USB Full-Speed. So, SDR32 got shelved. The main blocker was the lack of a cheap MCU with differential inputs, dual channels for I/Q, a high enough sampling rate, and USB High-Speed. On the other hand, I got distracted wanting to build an entire virtual instrument ecosystem using FPGAs, starting from a logic analyzer (I was going all-in on that). Plus, my plans involved mid-to-high-end FPGAs like XC7Z020, XC7K325T, and XCKU5P. This led to endless architecture diagrams but zero actual PCBs. Like many of my crazy ideas from the past few years, the architecture kept getting updated, but nothing physically existed.

  Fast forward to 2026. I discovered the N32H482—it looked like the ultimate choice with differential inputs, dual-channel 10 MSPS sampling, and USB HS. But right after I started drawing the PCB, I realized it was a huge pain. The ADCIN multiplexing was a mess, and fast analog inputs were crippled by IO multiplexing. The dealbreaker was that the USB HS port wasn't the same port used for factory bootloading. I would have had to stick a second USB port on the dongle just to program it. Waiting three years for this? Total mood killer. If I hadn't spent those three years messing with weird side projects and actually focused on SDR32, I would have looked like a fool.

  Eventually, I realized the AD9201 is reasonably priced, and combined with the MCU's DVP interface, it wouldn't blow up the BOM cost. This meant my plans for the past few years were completely misguided—I could have started this ages ago. (Though, to be fair, the CH32V467 is brand new. If I wanted WCH's excellent USB HS, DVP, and a small footprint all in one chip, I really did have to wait for it.)

  *So, looking back at the past three years, I had planned a lot of crazy stuff: long-endurance quadcopter drone swarms equipped with tons of sensors; converting that drone system into the avionics for a 3D-printed boat model; a multi-modal acoustic imaging instrument called Ambience Synesthesia; a virtual instrument family with huge cache using cheap second-hand DDR3 REG ECC server memories (could build an FPGA array running SNN/LLMs); high-torque 3K-II robot joint motors; an SDR-equipped LED matrix desk clock; an IoT edge router; an isolated USB extender hub...*

  *None of them got past the drawing board. So, I figured I should just start with the SDR32 dongle. (Some of these weird ideas might resurrect in the future—feel free to follow me. But for now, my focus is on SDR receivers, RDF, and DAQ. After that, maybe the acoustic imager.)*

  Another reason I finally pulled the trigger is AI. That's the beauty of the AI era—I can trust future intelligence to save me a lot of hassle. I built an air quality map website entirely with AI programming, which convinced me that AI can meet my coding demands. That gave me the courage...

  [Read more »](https://hackaday.io/project/207324/log/252905-introducing-team-synapse-and-the-origin-of-sdr32)

[View all 4 project logs](https://hackaday.io/project/207324/logs)

## Enjoy this project?

Share

## Discussions

[Log In/Sign up to comment](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative#)

## Become a Hackaday.io Member

Create an account to leave a comment. Already have an account? [Log In](https://hackaday.io/signin).

[![](https://cdn.hackaday.io/images/resize/100x100/9039771796460094871.png)](https://hackaday.io/hacker/1928310)

 [MasterLegoYoda](https://hackaday.io/hacker/1928310-masterlegoyoda) wrote [12/08/2026 at 07:24](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative/discussion-210434)

Great project!

Just, have you considered using the ch32h417? it has usb ss, and has a high speed parallel interface, that may be easier to use rather than using the dvp to get data out of the adc.\
also, using a "clone" of AD9201, such as HT9201 could reduce the BOM cost.\
(just one more idea, the h417 has a 20msps "HSADC", so, if it were to be used to cover the lower end of reception range via direct sampling, then, it could both cover sub mhz, and also, strong AM would be filtered out of the tuner's input

Are you sure? [yes](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative#) | [no](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative#)

[![](https://cdn.hackaday.io/images/resize/100x100/8670451789900353259.jpeg)](https://hackaday.io/hacker/1883186)

 [Synapse](https://hackaday.io/hacker/1883186-synapse) wrote [12/08/2026 at 11:40](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative/discussion-210438)

Thanks!

Yeah, I've definitely thought about all of those. I know about the HT9201 on LCSC—hunting down cheap pin-to-pin alternatives is actually my go-to trick for keeping the BOM down, not just for the ADC, but for the LNA and RF switches too.

The CH32V467's USB 2.0 HS is already plenty for pushing the AD9201 past 10 MSPS, plus that built-in PSRAM is super handy. The CH32H417 is cool, but it's pricier, uses more power, takes up more board space, and USB 3.0 brings 2.4 GHz noise—not great for a tiny USB dongle. As you can see on the PCB, there's barely any room left for a bigger MCU, let alone routing another ADC channel and its analog front-end.

The WEU6 package is small enough, but no USB bootloader. And DVP is easy to use, so I skip UHSIF for now. Also, going by the AD8342 mixer datasheet, SDR32 might actually reach sub-MHz as-is, though I'm still testing that so no promises yet.

Anyway, I'm using the CH32H417QEU6 on another project—stay tuned, a dedicated direct-sampling dongle is coming! Really wish the H417 had dual 20 MSPS ADCs so I could make an I/Q receiver out of it, though. The CH32X315 gets close, just no differential inputs, sadly.

Are you sure? [yes](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative#) | [no](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative#)

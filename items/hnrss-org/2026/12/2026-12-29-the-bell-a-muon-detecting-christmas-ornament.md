---
title: 'The Bell: A Muon Detecting Christmas Ornament'
link: https://github.com/idlehandsdev/the-bell
source: hnrss-org
published: 2026-12-29T23:25:45Z
updated: 2026-12-29T23:25:45Z
first_seen: 2027-01-02T01:31:48.382480022Z
authors:
- mottiden
content: extracted
html: 2026-12-29-the-bell-a-muon-detecting-christmas-ornament.html
remote_preview:
  url: https://opengraph.githubassets.com/2ce13cbc9e2696941a318969596e01cb0f1087010f8c885eb746bcc143c14641/idlehandsdev/the-bell
  alt: A Muon Detecting Christmas Ornament that rings a bell every time it sees one. - idlehandsdev/the-bell
---

### A star died to ring this bell.

[![Watch the video](https://camo.githubusercontent.com/60478cd8768b37a8c2e564b17222378b94608e52258fa4bda1690d6140d62e59/68747470733a2f2f696d672e796f75747562652e636f6d2f76692f4768476d6849524b74666b2f6d617872657364656661756c742e6a7067)](https://youtu.be/GhGmhIRKtfk)

**▶ Watch the video: [https://youtu.be/GhGmhIRKtfk](https://youtu.be/GhGmhIRKtfk)**

* * *

A Christmas ornament that rings a little brass bell every time a cosmic-ray muon passes through it.

Muons are made when cosmic rays (mostly protons from exploding stars) hit the top of the atmosphere about 15 km up. They only live about 2.2 µs, which should not be long enough to reach the ground, but they make it anyway because time runs slow for them. About one passes through every square centimetre of you, every minute.

The ornament has two small plastic scintillator bars stacked one above the other, each read by a silicon photomultiplier (SiPM). A muon coming down from the sky goes through **both** bars at the same instant: the LED flashes teal and the servo swings the bell. Background radiation (radon, potassium in concrete, an old radium watch dial) usually only hits **one** bar and just gets a small red tick.

On a bench it rings about 1-2 times a minute, which is roughly what physics predicts for bars this size.

[![Exploded view](https://github.com/idlehandsdev/the-bell/raw/main/docs/images/exploded-view.jpg)](https://github.com/idlehandsdev/the-bell/blob/main/docs/images/exploded-view.jpg)

*Exploded view ([video clip](https://github.com/idlehandsdev/the-bell/blob/main/docs/images/exploded-view.mp4)). This is the v2.0 board and enclosure.*

## What's in this repo

| Folder                                                                           | What                                                                                                         |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [`kicad/v1.0`](https://github.com/idlehandsdev/the-bell/blob/main/kicad/v1.0)   | **v1.0 board, the one in the video.** KiCad 10 project, schematic PDF, gerbers, pick-and-place, Digi-Key BOM |
| [`kicad/v2.0`](https://github.com/idlehandsdev/the-bell/blob/main/kicad/v2.0)   | **v2.0 board: ⚠️ UNTESTED, about to be ordered.** See below                                                  |
| [`kicad/lib`](https://github.com/idlehandsdev/the-bell/blob/main/kicad/lib)     | Custom symbols and footprints (SiPM etc.) used by both                                                       |
| [`firmware`](https://github.com/idlehandsdev/the-bell/blob/main/firmware)       | ESP32-S3 Arduino sketch: detection, web dashboard, bell, settings                                            |
| [`CAD`](https://github.com/idlehandsdev/the-bell/blob/main/CAD)                 | 3D-printed parts: `CAD/v2.0` (STEP + STLs), `CAD/v1.0` coming                                                |
| [`docs/images`](https://github.com/idlehandsdev/the-bell/blob/main/docs/images) | Renders and pictures                                                                                         |

## How it works

```
 scintillator bar A ── SiPM A ── op-amp (x11) ── comparator ── peak-hold ──┐
                                                    ▲ threshold (PWM)      ├── ESP32-S3 ── bell (servo), LEDs, click, Wi-Fi
 scintillator bar B ── SiPM B ── op-amp (x11) ── comparator ── peak-hold ──┘
                       ▲ ~29 V bias (MIC2288 boost)
```

- **Scintillator:** BC-408 plastic, two 10 × 10 × 25 mm bars cut from a 50 × 50 × 10 mm tile so each keeps a factory-polished end against the sensor. Wrapped in reflective foil/PTFE and black tape.
- **Sensor:** onsemi MicroFC-60035 SiPM (6 × 6 mm), biased at about 29 V (a few volts above breakdown) with optical gel between bar and sensor.
- **Front end:** OPA2356 dual op-amp (gain about 11) into a TLV3502 dual comparator against a PWM-generated threshold. A BAT54 + 220 pF/100k peak-hold stretches each ~100 ns pulse to about 20 µs so the ESP32 can't miss it.
- **Coincidence:** in firmware. A hit only counts if its line is still high when the interrupt runs (rejects nanosecond glitches), and a muon needs both lines high at the same moment, within 15 µs.
- **Brain:** ESP32-S3-WROOM-1-N8 with native USB-C. Wi-Fi web dashboard at `http://muonbell.local` with live rates, a hit raster, lifetime stats, diagnostics, threshold sweep, self-test and bell settings.
- **Power:** 18650 Li-ion cell on the back, MCP73831 USB charger with power-path, slide power switch.
- **Outputs:** micro servo that swings a brass cup bell, RGB side LEDs, piezo clicker.

This is very much built on the **[CosmicWatch Desktop Muon Detector](https://github.com/spenceraxani/CosmicWatch-Desktop-Muon-Detector-v3X)** by Spencer Axani and team (same scintillator, same SiPM, same bias point and the same coincidence idea). Their paper is a great read: [https://arxiv.org/abs/1801.03029](https://arxiv.org/abs/1801.03029). The circuit and firmware here are a separate design: two channels on one board, a comparator and peak-hold front end, and an ESP32 with Wi-Fi and a bell instead of a screen.

## Boards

### v1.0 (the one in the video)

[![v1.0 board](https://github.com/idlehandsdev/the-bell/raw/main/docs/images/board-v1.0.jpg)](https://github.com/idlehandsdev/the-bell/blob/main/docs/images/board-v1.0.jpg)

30 × 95.2 mm, 2-layer, all parts on top except the 18650 holder on the back.

**v1.0 works.** It's the board in the video, it detects muons, and it rings the bell. But building it taught me a few things I'd do differently:

- **Channel crosstalk:** HIT\_A and HIT\_B are on neighbouring ESP32 pins (IO4/IO5). A real hit on one channel can put a short glitch on the other and fake a coincidence. **Use firmware v23 or newer:** an edge only counts if the pin is still high when the interrupt runs, which rejects these glitches.
- **Bias filtering:** both SiPMs share one bias node, with the filter caps about 10 mm away (they have to sit outside the light cover). It works, but each SiPM would be better with its own filtered bias right next to it.
- **One shared threshold:** both channels use the same comparator threshold, so you can't tune them separately.
- **Power switch:** the slide switch carries the full battery current.

### v2.0: ⚠️ untested, about to be ordered

[![v2.0 board](https://github.com/idlehandsdev/the-bell/raw/main/docs/images/board-v2.0.jpg)](https://github.com/idlehandsdev/the-bell/blob/main/docs/images/board-v2.0.jpg)

> **Build it at your own risk, or wait until I've built and tested it.** It passes DRC and the schematic has been carefully checked, but no v2 board has been built yet. I'll update this once it has. v1.0 works fine in the meantime; v2.0 should be the more solid design once it's proven.

v2.0 fixes the v1.0 issues above. It's 35 × 95.2 mm (2.5 mm wider each side), and the mounting holes and SiPMs are in exactly the same places, so the printed parts fit.

Changes:

- **Crosstalk:** HIT\_B moved to IO16, away from HIT\_A, with 470 Ω series resistors on both HIT lines.
- **Thresholds:** separate per channel (TH\_A on IO6, TH\_B on IO21).
- **Bias:** separately filtered per SiPM (10k + 100 nF), placed just outside the light cover.
- **Bias monitoring:** ADC dividers on the boost output and on each SiPM's bias (IO8/IO9/IO10).
- **Charging:** charge-status and USB-present sensing (IO47/IO48).
- **Soft power switch:** the slide switch drives a P-FET instead of carrying the full battery current.
- **Small additions:** reset button, ferrite and bulk cap on the servo supply, more test points.

**The current firmware targets the v1.0 pinout.** A v2.0 firmware update will follow once the boards arrive. The 3D-printed parts for v2.0 are in `CAD/v2.0` (v2.0 is wider, so the body is different from v1.0).

### Revision history

| Version  | Status                                | Notes                                                                                                      |
| -------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **v1.0** | Built, works (the board in the video) | Was internal rev v0.14. The back silkscreen on this board still reads "v0.12" (a label I forgot to update) |
| **v2.0** | Untested, about to be ordered         | Was internal rev v0.17. Silkscreen reads "v2.0"                                                            |

Fixes after testing v2.0 will be v2.1, v2.2, and so on.

## Building one

- **Step-by-step guide:** Instructables (link coming).
- **3D prints:** MakerWorld (link coming), plus the files in [`CAD`](https://github.com/idlehandsdev/the-bell/blob/main/CAD). Use the folder that matches your board version.
- **PCBs:** I had mine made and assembled by **PCBWay** (thanks for sponsoring the video!). Upload the gerber zip and pick-and-place file from `kicad/v1.0/fab` (or `kicad/v2.0/fab`), and use the BOM CSV.
- **Scintillator:** I cut my bars from the BC-408 tile in a CosmicWatch kit. Any PVT plastic scintillator (BC-408/EJ-200 type) works.

### Light leaks

The SiPMs are so sensitive that a single LED or a gap in a seam swamps them. The printed light cover clamps over both bars and the sensors (keep everything else outside ±7.5 mm of the SiPM centre line), and the web page shows a red "stuck HIGH" warning if a channel is flooded with light.

## Firmware

See [`firmware/README.md`](https://github.com/idlehandsdev/the-bell/blob/main/firmware/README.md). Later updates can be uploaded straight from the bell's web page (FIRMWARE → UPLOAD .bin), with no cable or server needed. In short: Arduino-ESP32 core (tested on 4.0.0), board "ESP32S3 Dev Module", 8 MB flash, USB CDC on boot. On first boot it makes a hotspot **MUON-BELL** (password `muonbell`); join it, enter your home Wi-Fi, then open `http://muonbell.local`.

## Support

If you want to support more weird open source projects like this:

- YouTube: [SeanHodgins](https://www.youtube.com/@SeanHodgins) and [SeanHodginsToo](https://www.youtube.com/@seanhodginstoo5071)
- Patreon: [https://patreon.com/SeanHodgins](https://patreon.com/SeanHodgins)

## License

GNU GPL-3.0, see [LICENSE](https://github.com/idlehandsdev/the-bell/blob/main/LICENSE). Credit to the CosmicWatch project for the detector approach.

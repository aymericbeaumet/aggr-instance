---
title: BetterSPICE is a free, open-source SPICE circuit simulator
link: https://bspicesim.com/
source: hnrss-org
published: 2026-12-05T04:52:49Z
updated: 2026-12-05T04:52:49Z
first_seen: 2026-12-05T10:30:52.845004274Z
authors:
- zdw
content: extracted
html: 2026-12-05-betterspice-is-a-free-open-source-spice-circuit-simulator.html
remote_preview:
  url: https://bspicesim.com/assets/img/og-home.png
  alt: 'BetterSPICE (Better SPICE): Free SPICE Circuit Simulator'
---

## A circuit simulator that runs while you draw, *and answers to ngspice when you need the number.* Free.

![BetterSPICE, a free SPICE circuit simulator, running a Cockcroft-Walton voltage multiplier live: wire colours follow the voltage, current dots move and the scope runs](https://bspicesim.com/assets/video/hp-cw.jpg?v=a046dcf02a)

**One colour scale, 1 mV to 1 kV** ±60 V drive, 6 stages, charging past 240 V

BetterSPICE (Better SPICE) is a free, open-source SPICE circuit simulator for engineers who want to see a circuit work before they build it. Wires take the colour of their voltage as you edit, current moves through the parts, and a microcontroller runs your program against its real pin voltages. Press F5 and the same schematic gets a full transient, AC or DC analysis.

[Open the app in your browser](https://app.bspicesim.com) [Download BetterSPICE 1.0.0](https://bspicesim.com/#download)

Free and open source, also at work. Windows, macOS, Linux and your browser. Version 1.0.0, [source on GitHub](https://github.com/arwidcool/BetterSPICE).

Signals pass

5,767 of 5,767

455 test circuits, 4,647 signals against ngspice

Vendor models

160,807

from more than 70 manufacturers, in the desktop app

Examples

1,000

circuits that open and run

**The app**The whole window

## The whole app in one window, in your browser

Parts on the left, the circuit running in the middle, the part you click on the right, the scope underneath. Click the picture to see it full size.

![BetterSPICE running an offline flyback power supply from 230 V AC to 12 V and 24 V with a microcontroller in the loop, the transformer selected in the inspector](https://bspicesim.com/assets/img/app/acdc.jpg?v=9541110e48)

- *1*Parts and 160,807 models
- *2*The circuit, running live
- *3*Inspector: the selected part
- *4*Scope
- *5*Every part measured

A 230 V AC to 12 V and 24 V supply, all discrete, with a microcontroller closing the loop through an optocoupler. The transformer is selected: primary, bias winding and a tapped secondary.

**Free, nothing to install.** Open it in your browser, or install the desktop app for the full vendor library.

[Open the app](https://app.bspicesim.com)

**01**Live view

## Live simulation: it runs while you draw

The circuit runs as soon as it has a source and a ground. Every part's volts, amps and watts update while you edit.

Change a value while it runs and the waveforms follow. A capacitor keeps its voltage and an inductor its current through the edit, so nothing restarts. Keys 1 to 4 set the speed, and a 50 Hz rectifier and a 1 MHz converter both run at a pace you can follow.

The wires use one colour scale from 1 mV to 1 kV, so the same voltage always has the same colour. Current dots grow into dashes as the current rises.

−1 kV −1 V 0 V 1 V 48 V 1 kV

Point at the bar for the voltage of a colour. A wire you point at in the circuit is marked on it.

![A Wien-bridge oscillator running live, with the output and the op-amp input on the scope](https://bspicesim.com/assets/img/exe-wien-live.jpg?v=9a16f8a549)

The same look in the app: the Wien-bridge oscillator example, output in yellow, the op-amp's + input in green.

Live view, RC low-pass

+6 V −6 V, 4 ms across

V(IN) **0 V** V(OUT) **0 V** t = 0.00 ms

R1 1 kΩ

Point at a wire or a part, or tap it, for its live voltage and current. The values are worked out exactly in your browser and match `bspice tran` on the same circuit. One cycle of the 1 kHz source takes 2 seconds here.

### Big boards

A circuit of 100 parts or more runs its live view on the native engine. On a 578-part board that is about 1.4 times as fast as WebAssembly, with the same frames bit for bit.

### The spread of your parts

View > Tolerance band shades the range each scope trace takes with the parts at the ends of their tolerance, while the circuit runs.

### When it can't keep up

When a circuit is too heavy for the timebase you set, the toolbar shows how fast it really runs. Balanced and Fast keep the timebase at reduced accuracy, and a banner says what changed.

**03**Analyses

## Transient, AC, DC and noise analysis with F5

Simulate runs the accurate analysis on the schematic in front of you. Leave the maximum step on Auto and it picks one from the circuit's sources, edges and time constants, and tells you why.

![The Analysis view with a 20 ms transient of the Sallen-Key high-pass example: V in and V out on one chart](https://bspicesim.com/assets/img/an-tran.jpg?v=9ddf574f23)

Transient of the Sallen-Key high-pass example over 20 ms, V in and V out on one chart, the parts' volts, amps and watts beside it.

Tolerance runs vary each part inside its tolerance (by default resistors 1 %, capacitors 10 %, inductors 20 %) and report the yield against the limits you type, with each part's share of the spread. Named measurements such as rise time, overshoot, settling, ripple and phase margin take limits and report PASS or FAIL after every run.

**09**Import and share

## Import KiCad, EasyEDA, LTspice, Altium, Multisim and SPICE netlists

KiCad 6 to 10, EasyEDA Pro, LTspice `.asc`, Altium (`.SchDoc`, multi-sheet `.PrjPcb`), Multisim (`.ms11` to `.ms14`) and SPICE netlists come in through File > Import, or by dropping the file on the window, as a drawn schematic with wires and an Import report that lists every part as matched, approximated or not imported.

An LTspice schematic brings its parts, wiring, symbols and the SPICE models it names. On LTspice's 61 example schematics the imported connections match LTspice's own netlists, on 13 open-hardware Altium projects 2,528 pins match the boards' own nets, and on 237 real Multisim files 95.9 % of the parts are matched.

File > Share link puts the circuit into a web address. Whoever opens it sees the circuit running in a browser viewer with the scope and sliders, and nothing is uploaded. Export interactive HTML writes the viewer, the engine and the circuit into one file of about 6 MB. Or open the whole app in your browser at [app.bspicesim.com](https://app.bspicesim.com).

File > Generate report writes one HTML page with the schematic, the parts against their ratings, every analysis you ran and the diagnostics.

![LTspice's astable multivibrator imported: its symbols and wiring, two 2N3904 transistors, and a transient where the oscillation starts](https://bspicesim.com/assets/img/ltspice-import.jpg?v=83acbe32b2)

LTspice's astable multivibrator, imported and simulated with its two 2N3904s.

### 1,000

example circuits. Press E.

### 40

categories, from a voltage divider to PLLs, motor drives and gate-level logic.

### 50

circuits that are usually built wrong, with the right way and the common mistake side by side.

### 8

regulators built on real vendor chips.

**02**Accuracy

## Accuracy: checked against ngspice, signal by signal

`bspice verify` runs each test circuit through the BetterSPICE engine and through ngspice and compares them point by point. When the two disagree, the job is to find out which one is right.

Result of the 1.0.0 run, 28 November 2026
| Check                                                | Passed                 |      |
| ---------------------------------------------------- | ---------------------- | ---- |
| Test circuits                                        | 455 of 455             | PASS |
| Analyses                                             | 858 of 858             | PASS |
| Signals, against ngspice                             | 4,647 of 4,647         | PASS |
| Signals, against a closed form or a datasheet window | 1,120 of 1,120         | PASS |
| Examples compared point by point                     | 238 of 238             | PASS |
| Live view against Simulate, same step                | 992 of 1,000 identical |      |

Simulate against ngspice, measured on 1.0.0
| Analysis                         | Signals | Median      | 95 % within | Largest  |
| -------------------------------- | ------- | ----------- | ----------- | -------- |
| Operating point, relative        | 1,098   | 0           | 1.3 × 10−12 | 2.1 ppm  |
| DC sweep, relative               | 852     | 1.4 × 10−16 | 0.92 ppm    | 25 ppm   |
| AC magnitude                     | 717     | 0 dB        | 6.3 µdB     | 8.22 mdB |
| AC phase                         | 717     | 0°          | 0.0000084°  | 0.044°   |
| Transient, of the signal's range | 839     | 2.0 × 10−11 | 327 ppm     | 867 ppm  |

Both simulators at the suite's reltol of 1e-6, 455 test circuits, measured on 29 November 2026 (1.0.0). The transient row covers the 839 signals that are not flat. 85 signals with fast edges are compared by their charge between source corners (median 0, largest 270 ppm), and 19 cases where ngspice is wrong are bounded in the report. The suite's pass limits: 1e-6 or 1 µV for operating points, 10 mdB and 0.1° for AC, 0.1 % of the range for transients.

Live quality against a run at a 4x finer step
| Live quality             | Live step                                  | Median  | 95 % within |
| ------------------------ | ------------------------------------------ | ------- | ----------- |
| Exact, the default       | The circuit's own step, at most Simulate's | 0.6 ppm | 0.22 %      |
| Balanced                 | Up to a 200th of the timebase              | 40 ppm  | 0.53 %      |
| Simulate, for comparison | Its default maximum step                   | 2.4 ppm | 0.30 %      |

Smooth node voltages on 118 example circuits, as a fraction of each signal's range, measured on 29 November 2026 (1.0.0). Halving the step cuts the error about four times. Balanced keeps the timebase at reduced accuracy and says so in a banner.

### The live view matches Simulate, and Simulate matches ngspice

BetterSPICE has two engines on one core: the live view, which runs while you draw, and Simulate, the full transient, AC, DC and operating-point analysis. Both solve the circuit with modified nodal analysis and Newton iteration, using ngspice's device equations. At the same time step they give the same numbers: 992 of the 1,000 example circuits are identical to the last digit at Simulate's step. The other 8 are named in the test: 7 use the Gear method, which the live view runs as trapezoidal, and one result is too big to compare.

Every release is checked against ngspice on 455 test circuits. Operating points agree to better than 1 part in 100 billion on 95 % of values, AC responses within 6.3 µdB on 95 % of signals, and transients have a median difference of 20 parts per trillion of the signal's range. 4,647 of 4,647 signals pass.

A pass that needed more than the plain comparison is marked in the report. That includes the signals where ngspice was the one that was wrong, proved against an independent reference.

Parts that ngspice has no model for, such as the microcontroller, are checked against a closed form or a datasheet window and counted apart. They never count as an ngspice pass.

Vendor models get the same check across systems. A TI TLV9062 follower with 1 V in reads 1.00011272134857 V on Windows, Ubuntu and Arch.

Run the suite yourself

```
$ bspice verify verification/circuits
$ bspice verify examples --all
```

### Set the step, read the error

The live engine at 1 to 20 times Simulate's maximum step, on six example circuits, against a run at a quarter of the step. Where the cap sets the step, the error grows with the step squared. Where the circuit's own step control keeps the step smaller, the curve flattens.

Live step 10×

Inverting amplifier, V(VOUT), at 10 times Simulate's step (10 µs): 244 ppm of the signal's range.

Live engine, measured on 29 November 2026 (1.0.0). Largest pointwise difference over the run as a fraction of the signal's range. For the Wien bridge, the error of the period. Point at the chart, drag the slider or use the arrow keys.

**04**Vendor models

## Vendor models and part types

![The Assign model dialog listing N-channel MOSFET models with their key figures](https://bspicesim.com/assets/img/model-library.jpg?v=1144e9db75)

Assign model, with the key figures of the selected MOSFET beside the list.

Search the catalog from the library panel and assign a model with its parameters in view.

The catalog covers Texas Instruments, Analog Devices, Infineon, Vishay, Murata, Würth Elektronik, Rohm, NXP and more than 60 other makers. The models run in ngspice 47, and LTspice, PSpice and HSPICE dialects are converted on the way in.

Gain-bandwidth, slew rate, dropout and Rds(on) show in the inspector. Each figure says where it came from: measured on the model, fitted, read from the model card or taken from the datasheet.

For a part that isn't in the catalog, the Part Wizard covers 132 part types with 1,310 fields. Its Curves step takes a datasheet graph as a pasted table or a digitized image and fits the model to the points.

- Full package: 207,849 files, about 3 GB
- Library can be added later

**05**Part types

## 446 part types, drawn as they are in the app

Every symbol here is the one BetterSPICE puts on the schematic, grouped the way the parts library groups them. Orange marks the pins. Where a part type has vendor models in the catalog, the tile gives the count.

### Passives36 part types

- ![](https://bspicesim.com/assets/parts/res.svg)Resistor
- ![](https://bspicesim.com/assets/parts/rnet-iso4.svg)Resistor array, 4 isolated
- ![](https://bspicesim.com/assets/parts/rnet-iso2.svg)Resistor array, 2 isolated
- ![](https://bspicesim.com/assets/parts/rnet-iso8.svg)Resistor array, 8 isolated
- ![](https://bspicesim.com/assets/parts/rnet-bus4.svg)Resistor network, 4 bussed
- ![](https://bspicesim.com/assets/parts/rnet-bus8.svg)Resistor network, 8 bussed
- ![](https://bspicesim.com/assets/parts/pot.svg)Potentiometer Log (audio, A), Slide
- ![](https://bspicesim.com/assets/parts/pot-trimmer.svg)Trimmer potentiometer
- ![](https://bspicesim.com/assets/parts/pot-rheostat.svg)Rheostat
- ![](https://bspicesim.com/assets/parts/pot-dual.svg)Dual potentiometer
- ![](https://bspicesim.com/assets/parts/cap.svg)Capacitor Ceramic (MLCC), Film, Safety X, Safety Y
- ![](https://bspicesim.com/assets/parts/cap-polarized.svg)Electrolytic capacitor Tantalum, Polymer
- ![](https://bspicesim.com/assets/parts/cap-supercap.svg)Supercapacitor
- ![](https://bspicesim.com/assets/parts/cap-trimmer.svg)Trimmer capacitor
- ![](https://bspicesim.com/assets/parts/cap3.svg)Feed-through capacitor
- ![](https://bspicesim.com/assets/parts/ind.svg)Inductor RF
- ![](https://bspicesim.com/assets/parts/ind-power.svg)Power inductor
- ![](https://bspicesim.com/assets/parts/ind-adjustable.svg)Adjustable inductor
- ![](https://bspicesim.com/assets/parts/ferrite.svg)Ferrite bead
- ![](https://bspicesim.com/assets/parts/cmc.svg)Common-mode choke
- ![](https://bspicesim.com/assets/parts/wireseg.svg)Wire (length, gauge)
- ![](https://bspicesim.com/assets/parts/xfmr.svg)Transformer
- ![](https://bspicesim.com/assets/parts/xfmr-multi-ct.svg)Transformer, centre-tapped secondary
- ![](https://bspicesim.com/assets/parts/xfmr-multi-ct-pri.svg)Transformer, centre-tapped primary
- ![](https://bspicesim.com/assets/parts/xfmr-multi-dual.svg)Transformer, two secondaries
- ![](https://bspicesim.com/assets/parts/xfmr-multi-flyback.svg)Flyback transformer, 3 winding
- ![](https://bspicesim.com/assets/parts/xfmr-multi-current.svg)Current transformer
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-two.svg)Transformer, windings and taps
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-flyback.svg)Flyback transformer
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-forward.svg)Forward transformer, reset winding
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-pushpull.svg)Push-pull transformer, centre-tapped
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-halfbridge.svg)Half-bridge transformer
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-fullbridge.svg)Full-bridge transformer
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-ctout.svg)Centre-tapped output
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-multi.svg)Multi-output transformer
- ![](https://bspicesim.com/assets/parts/xfmr-wdg-tapped.svg)Tapped inductor

### Sources29 part types

- ![](https://bspicesim.com/assets/parts/vdc.svg)DC voltage
- ![](https://bspicesim.com/assets/parts/vsin.svg)Sine voltage
- ![](https://bspicesim.com/assets/parts/vpulse.svg)Pulse / PWM voltage
- ![](https://bspicesim.com/assets/parts/vpwl.svg)Piecewise linear voltage
- ![](https://bspicesim.com/assets/parts/vsquare.svg)Square wave voltage
- ![](https://bspicesim.com/assets/parts/vfunc-square.svg)Function generator, square
- ![](https://bspicesim.com/assets/parts/vfunc-sine.svg)Function generator, sine
- ![](https://bspicesim.com/assets/parts/vfunc-triangle.svg)Function generator, triangle
- ![](https://bspicesim.com/assets/parts/vfunc-sawtooth.svg)Function generator, sawtooth
- ![](https://bspicesim.com/assets/parts/ifunc-square.svg)Current generator, square
- ![](https://bspicesim.com/assets/parts/ifunc-sine.svg)Current generator, sine
- ![](https://bspicesim.com/assets/parts/ifunc-triangle.svg)Current generator, triangle
- ![](https://bspicesim.com/assets/parts/ifunc-sawtooth.svg)Current generator, sawtooth
- ![](https://bspicesim.com/assets/parts/idc.svg)DC current
- ![](https://bspicesim.com/assets/parts/isin.svg)Sine current
- ![](https://bspicesim.com/assets/parts/vcvs.svg)VCVS (E)
- ![](https://bspicesim.com/assets/parts/vccs.svg)VCCS (G)
- ![](https://bspicesim.com/assets/parts/ccvs.svg)CCVS (H)
- ![](https://bspicesim.com/assets/parts/cccs.svg)CCCS (F)
- ![](https://bspicesim.com/assets/parts/battery.svg)Battery Li-ion 3.7 V, LiFePO4 3.2 V, NiMH 1.2 V, Alkaline 1.5 V, Coin CR2032 3 V, Lead-acid 2 V/cell
- ![](https://bspicesim.com/assets/parts/solar.svg)Solar cell
- ![](https://bspicesim.com/assets/parts/power-name.svg)Power flag
- ![](https://bspicesim.com/assets/parts/power-v5.svg)Rail +5 V
- ![](https://bspicesim.com/assets/parts/power-v3v3.svg)Rail +3.3 V
- ![](https://bspicesim.com/assets/parts/power-v12.svg)Rail +12 V
- ![](https://bspicesim.com/assets/parts/power-vm12.svg)Rail -12 V
- ![](https://bspicesim.com/assets/parts/power-vm5.svg)Rail -5 V
- ![](https://bspicesim.com/assets/parts/gnd.svg)Ground
- ![](https://bspicesim.com/assets/parts/gnd-iso.svg)Isolated ground

### Diodes and thyristors15 part types · 22,394 vendor models

### Transistors17 part types · 38,019 vendor models

### Analog ICs17 part types · 7,097 vendor models

### Power management47 part types · 1,992 vendor models

- ![](https://bspicesim.com/assets/parts/reg-ldo.svg)LDO, fast block
- ![](https://bspicesim.com/assets/parts/reg-buck.svg)Buck, fast block
- ![](https://bspicesim.com/assets/parts/reg-boost.svg)Boost, fast block
- ![](https://bspicesim.com/assets/parts/reg-buckboost.svg)Buck-boost, fast block
- ![](https://bspicesim.com/assets/parts/reg-chargepump.svg)Charge pump, fast block
- ![](https://bspicesim.com/assets/parts/reg-iso.svg)Isolated DC/DC, fast block
- ![](https://bspicesim.com/assets/parts/reg-ref.svg)Reference, fast block
- ![](https://bspicesim.com/assets/parts/ldo-fixed3.svg)LDO, fixed 3 pin 1,992 vendor models (LDO and DC/DC)
- ![](https://bspicesim.com/assets/parts/ldo-adj3.svg)LDO, adjustable 3 pin
- ![](https://bspicesim.com/assets/parts/ldo-en5.svg)LDO with enable
- ![](https://bspicesim.com/assets/parts/ldo-en-pg.svg)LDO with enable and power-good
- ![](https://bspicesim.com/assets/parts/ldo-neg3.svg)Negative regulator (79xx)
- ![](https://bspicesim.com/assets/parts/ldo-ams1117.svg)AMS1117 (SOT-223)
- ![](https://bspicesim.com/assets/parts/ldo-adj5.svg)LDO, adjustable 5 pin
- ![](https://bspicesim.com/assets/parts/buckic-async.svg)Buck converter, async Averaged (fast) model
- ![](https://bspicesim.com/assets/parts/buckic-sync.svg)Buck converter, synchronous
- ![](https://bspicesim.com/assets/parts/boostic-async.svg)Boost converter (MT3608)
- ![](https://bspicesim.com/assets/parts/boostic-sync.svg)Boost converter, synchronous
- ![](https://bspicesim.com/assets/parts/pwmctl-vmode.svg)PWM controller, voltage mode
- ![](https://bspicesim.com/assets/parts/pwmctl-cmode.svg)PWM controller, current mode
- ![](https://bspicesim.com/assets/parts/pwmctl-hyst.svg)Hysteretic controller
- ![](https://bspicesim.com/assets/parts/pwmctl-cot.svg)Constant on-time controller
- ![](https://bspicesim.com/assets/parts/offline-buck.svg)Off-line buck
- ![](https://bspicesim.com/assets/parts/offline-flyback.svg)Off-line flyback
- ![](https://bspicesim.com/assets/parts/pwmctl-qr.svg)Quasi-resonant controller
- ![](https://bspicesim.com/assets/parts/pwmctl-llc.svg)LLC controller
- ![](https://bspicesim.com/assets/parts/pwmctl-pfc-tm.svg)PFC controller
- ![](https://bspicesim.com/assets/parts/gatedrv-low.svg)Gate driver, low side
- ![](https://bspicesim.com/assets/parts/gatedrv-high-boot.svg)Gate driver, bootstrap
- ![](https://bspicesim.com/assets/parts/gatedrv-half-bridge.svg)Half-bridge driver
- ![](https://bspicesim.com/assets/parts/gatedrv-isolated.svg)Gate driver, isolated
- ![](https://bspicesim.com/assets/parts/ledctl-buck-cc.svg)LED driver Buck, boost
- ![](https://bspicesim.com/assets/parts/charger-tp4056.svg)TP4056 charger
- ![](https://bspicesim.com/assets/parts/charger-mcp73831.svg)MCP73831 charger
- ![](https://bspicesim.com/assets/parts/chgctl-cccv.svg)Charge controller CC/CV, float
- ![](https://bspicesim.com/assets/parts/batprot.svg)Battery protection IC
- ![](https://bspicesim.com/assets/parts/loadsw-loadsw.svg)Load switch
- ![](https://bspicesim.com/assets/parts/loadsw-efuse.svg)eFuse
- ![](https://bspicesim.com/assets/parts/loadsw-ideal-diode.svg)Ideal diode
- ![](https://bspicesim.com/assets/parts/loadsw-hiside.svg)High-side switch
- ![](https://bspicesim.com/assets/parts/supervisor-reset.svg)Supervisor Reset, undervoltage, window
- ![](https://bspicesim.com/assets/parts/uvlo.svg)UVLO block
- ![](https://bspicesim.com/assets/parts/softstart.svg)Soft-start
- ![](https://bspicesim.com/assets/parts/ocp.svg)Current limit
- ![](https://bspicesim.com/assets/parts/psu-module-dcdc.svg)DC/DC module
- ![](https://bspicesim.com/assets/parts/psu-module-dcdc-iso.svg)Isolated DC/DC module
- ![](https://bspicesim.com/assets/parts/psu-module-acdc.svg)AC/DC module

### Electromechanical36 part types

- ![](https://bspicesim.com/assets/parts/relay-spdt.svg)Relay, SPDT
- ![](https://bspicesim.com/assets/parts/relay-spst-no.svg)Relay, SPST-NO
- ![](https://bspicesim.com/assets/parts/relay-latch-single-coil.svg)Latching relay, single coil
- ![](https://bspicesim.com/assets/parts/relay-spst-nc.svg)Relay, SPST-NC
- ![](https://bspicesim.com/assets/parts/relay-dpst-no.svg)Relay, DPST-NO
- ![](https://bspicesim.com/assets/parts/relay-dpdt.svg)Relay, DPDT
- ![](https://bspicesim.com/assets/parts/relay-4pdt.svg)Relay, 4PDT
- ![](https://bspicesim.com/assets/parts/relay-latch-single-coil-2p.svg)Latching relay, single coil DPDT
- ![](https://bspicesim.com/assets/parts/relay-latch-dual-coil.svg)Latching relay, dual coil
- ![](https://bspicesim.com/assets/parts/relay-latch-dual-coil-2p.svg)Latching relay, dual coil DPDT
- ![](https://bspicesim.com/assets/parts/relay-reed.svg)Reed relay
- ![](https://bspicesim.com/assets/parts/ssr-dc.svg)Solid-state relay, DC
- ![](https://bspicesim.com/assets/parts/ssr-ac.svg)Solid-state relay, AC
- ![](https://bspicesim.com/assets/parts/ssr-photomos.svg)PhotoMOS relay
- ![](https://bspicesim.com/assets/parts/switch.svg)Switch
- ![](https://bspicesim.com/assets/parts/sw-toggle.svg)Switch, SPDT Toggle, slide
- ![](https://bspicesim.com/assets/parts/sw-push-no.svg)Push button, NO
- ![](https://bspicesim.com/assets/parts/sw-spst.svg)Switch, SPST
- ![](https://bspicesim.com/assets/parts/sw-dpst.svg)Switch, DPST
- ![](https://bspicesim.com/assets/parts/sw-dpdt.svg)Switch, DPDT
- ![](https://bspicesim.com/assets/parts/sw-push-nc.svg)Push button, NC
- ![](https://bspicesim.com/assets/parts/sw-tact4.svg)Tactile switch, 4 pin
- ![](https://bspicesim.com/assets/parts/sw-dip1.svg)DIP switch, 1 way
- ![](https://bspicesim.com/assets/parts/sw-dip2.svg)DIP switch, 2 ways
- ![](https://bspicesim.com/assets/parts/sw-dip3.svg)DIP switch, 3 ways
- ![](https://bspicesim.com/assets/parts/sw-dip4.svg)DIP switch, 4 ways
- ![](https://bspicesim.com/assets/parts/sw-dip5.svg)DIP switch, 5 ways
- ![](https://bspicesim.com/assets/parts/sw-dip6.svg)DIP switch, 6 ways
- ![](https://bspicesim.com/assets/parts/sw-dip8.svg)DIP switch, 8 ways
- ![](https://bspicesim.com/assets/parts/sw-dip10.svg)DIP switch, 10 ways
- ![](https://bspicesim.com/assets/parts/sw-rotary.svg)Rotary switch
- ![](https://bspicesim.com/assets/parts/sw-micro.svg)Micro / limit switch
- ![](https://bspicesim.com/assets/parts/sw-reed.svg)Reed switch
- ![](https://bspicesim.com/assets/parts/encoder-3pin.svg)Rotary encoder
- ![](https://bspicesim.com/assets/parts/encoder-5pin.svg)Rotary encoder with push switch
- ![](https://bspicesim.com/assets/parts/vswitch.svg)Voltage-controlled switch

### Protection16 part types

### Optoelectronics22 part types · 1,383 vendor models

- ![](https://bspicesim.com/assets/parts/led.svg)LED 1,383 vendor models
- ![](https://bspicesim.com/assets/parts/led-laser.svg)Laser diode
- ![](https://bspicesim.com/assets/parts/led-rgb-cc.svg)RGB LED, common cathode
- ![](https://bspicesim.com/assets/parts/led-rgb-ca.svg)RGB LED, common anode
- ![](https://bspicesim.com/assets/parts/ws2812-ws2812b.svg)WS2812B addressable LED SK6812 RGBW
- ![](https://bspicesim.com/assets/parts/led-bar-10.svg)LED bar graph, 10
- ![](https://bspicesim.com/assets/parts/led-bar-8.svg)LED bar graph, 8
- ![](https://bspicesim.com/assets/parts/led-bar-4.svg)LED bar graph, 4
- ![](https://bspicesim.com/assets/parts/lamp-lamp.svg)Incandescent lamp
- ![](https://bspicesim.com/assets/parts/lamp-neon.svg)Neon lamp
- ![](https://bspicesim.com/assets/parts/opto-transistor.svg)Optocoupler, transistor out
- ![](https://bspicesim.com/assets/parts/opto-transistor-b.svg)Optocoupler, transistor with base
- ![](https://bspicesim.com/assets/parts/opto-darlington.svg)Optocoupler, Darlington out
- ![](https://bspicesim.com/assets/parts/opto-triac.svg)Optocoupler, triac out
- ![](https://bspicesim.com/assets/parts/opto-triac-zc.svg)Optocoupler, zero-cross triac
- ![](https://bspicesim.com/assets/parts/opto-logic.svg)Optocoupler, logic out (6N137)
- ![](https://bspicesim.com/assets/parts/photodiode-pin.svg)Photodiode PIN, IR, UV
- ![](https://bspicesim.com/assets/parts/phototr-2pin.svg)Phototransistor, 2 pin
- ![](https://bspicesim.com/assets/parts/phototr-3pin.svg)Phototransistor with base
- ![](https://bspicesim.com/assets/parts/opto-slot.svg)Photo-interrupter
- ![](https://bspicesim.com/assets/parts/opto-reflective.svg)Reflective sensor
- ![](https://bspicesim.com/assets/parts/irrx.svg)IR receiver module

### Sensors23 part types

### Logic and digital58 part types · 3,173 vendor models

### Interface20 part types

### Timing14 part types · 53 vendor models

### Mixed-signal10 part types

### Microcontrollers and programmable8 part types

### Connectors and mechanical24 part types

- ![](https://bspicesim.com/assets/parts/conn-1xn.svg)Header, 1 row
- ![](https://bspicesim.com/assets/parts/conn-2xn.svg)Header, 2 rows
- ![](https://bspicesim.com/assets/parts/conn-usb-c.svg)USB-C
- ![](https://bspicesim.com/assets/parts/conn-usb-micro.svg)Micro-USB
- ![](https://bspicesim.com/assets/parts/conn-usb-a.svg)USB-A
- ![](https://bspicesim.com/assets/parts/conn-barrel.svg)DC barrel jack
- ![](https://bspicesim.com/assets/parts/conn-trs.svg)Audio jack, TRS
- ![](https://bspicesim.com/assets/parts/conn-trs-sw.svg)Audio jack with switches
- ![](https://bspicesim.com/assets/parts/conn-sma.svg)SMA / U.FL connector
- ![](https://bspicesim.com/assets/parts/conn-rj45.svg)RJ45 jack
- ![](https://bspicesim.com/assets/parts/conn-microsd.svg)microSD socket
- ![](https://bspicesim.com/assets/parts/conn-bat-holder.svg)Battery holder
- ![](https://bspicesim.com/assets/parts/conn-banana.svg)Banana / test jack
- ![](https://bspicesim.com/assets/parts/jumper-open.svg)Solder jumper, open
- ![](https://bspicesim.com/assets/parts/jumper-closed.svg)Solder jumper, closed
- ![](https://bspicesim.com/assets/parts/jumper-3way.svg)Solder jumper, 3 pad
- ![](https://bspicesim.com/assets/parts/jumper-link0.svg)0 Ω link
- ![](https://bspicesim.com/assets/parts/net-tie-2.svg)Net tie, 2 pads
- ![](https://bspicesim.com/assets/parts/net-tie-3.svg)Net tie, 3 pads
- ![](https://bspicesim.com/assets/parts/tp-pad.svg)Test point, pad
- ![](https://bspicesim.com/assets/parts/tp-loop.svg)Test point, loop
- ![](https://bspicesim.com/assets/parts/mhole-pad.svg)Mounting hole, plated
- ![](https://bspicesim.com/assets/parts/mhole-np.svg)Mounting hole, non-plated
- ![](https://bspicesim.com/assets/parts/fiducial-global.svg)Fiducial Global, local

### RF7 part types

### Transmission lines12 part types

### Audio9 part types

### Motors and actuators14 part types

- ![](https://bspicesim.com/assets/parts/dcmotor-brushed.svg)DC motor Brushed, fan, vibration, gear
- ![](https://bspicesim.com/assets/parts/stepper-bipolar.svg)Stepper, bipolar (4 wire)
- ![](https://bspicesim.com/assets/parts/stepper-unipolar6.svg)Stepper, unipolar (6 wire)
- ![](https://bspicesim.com/assets/parts/stepper-unipolar5.svg)Stepper, unipolar (5 wire)
- ![](https://bspicesim.com/assets/parts/servo-analog.svg)RC servo Analog, digital, continuous rotation
- ![](https://bspicesim.com/assets/parts/bldc-sensorless.svg)BLDC motor, sensorless
- ![](https://bspicesim.com/assets/parts/bldc-hall.svg)BLDC motor with Hall sensors
- ![](https://bspicesim.com/assets/parts/solenoid-pull.svg)Solenoid Pull, push, valve, lock
- ![](https://bspicesim.com/assets/parts/hbridge-pwm-dir.svg)H-bridge PWM + DIR, IN1 / IN2
- ![](https://bspicesim.com/assets/parts/hbridge2-in-in.svg)Dual H-bridge, IN / IN
- ![](https://bspicesim.com/assets/parts/hbridge2-pwm-dir.svg)Dual H-bridge (TB6612)
- ![](https://bspicesim.com/assets/parts/stepdrv-a4988.svg)A4988 stepper driver
- ![](https://bspicesim.com/assets/parts/stepdrv-drv8825.svg)DRV8825 stepper driver
- ![](https://bspicesim.com/assets/parts/peltier.svg)Peltier (TEC)

### Displays8 part types

### Measurement4 part types

Counts are vendor models per catalog kind. A kind that feeds several groups is counted once, on its main part: diode models cover rectifier and signal diodes, zener models include TVS and ESD diodes, regulator models cover LDOs and DC/DC converters. Another 95,440 vendor subcircuits (capacitors, inductors, ferrite beads, transformers, thermistors, crystals and ICs the indexer could not place) are filed by part number in the library and are not counted on a tile.

**More**Also in the app

## Microcontrollers, calculators and AI agents

![](https://bspicesim.com/assets/img/mcu-buck.jpg?v=b6711b1316)

### Your program runs inside the circuit

A microcontroller runs your code against its real pin voltages: GPIO, ADC, PWM, timers, UART, I2C, SPI and CAN, with a debugger that steps through it.

[See the microcontroller](https://bspicesim.com/features#f-mcu-h)

![](https://bspicesim.com/assets/img/calc-divider-adv.jpg?v=6d64ba770b)

### 17 design calculators

Work out a divider, filter, buck or trace width, then place the circuit and run the analysis that checks it. The same calculators run on the website.

[Open the calculators](https://bspicesim.com/calculators)

![](https://bspicesim.com/assets/img/ai-presence.jpg?v=5f8f488eff)

### An AI agent on the same schematic

Claude Code and other agents build and simulate circuits through the command line and MCP, and you watch every change as it happens.

[How agents use it](https://bspicesim.com/ai-agent-circuit-simulation)

**11**Download

## Download BetterSPICE 1.0.0

Every file below comes from the [1.0.0 release on GitHub](https://github.com/arwidcool/BetterSPICE/releases/tag/betterspice-v1.0.0), beside the source code.

Full includes the vendor model library. App only is the program, and the library can be added later. The Windows, Debian and Arch installers and the Full AppImage are 0.5.0: Help > Check for updates brings a new install to 1.0.0 in one step. macOS and the AppImage are 1.0.0, NixOS 0.9.0 until its 1.0.0 follows.

**Install once, then it updates itself.** When a new version is out, an **Update** pill appears in the app's menu bar, and Help > Check for updates asks at once. An update downloads only the files that changed and takes effect when BetterSPICE restarts. Your circuits, settings and model library stay as they are. On NixOS, update from the new flake.

### Runs in the browser

- The editor, live view, scope, logic analyzer and inspector
- Simulate on the built-in engine: transient, AC, DC, noise, pole-zero, loop gain, FFT
- Tolerance and Monte Carlo
- Microcontrollers and the MCU debugger
- Nearly all of the 1,000 examples, the 17 calculators and the Part Wizard
- Import KiCad, EasyEDA Pro, LTspice, Altium and Multisim schematics and SPICE netlists
- Autosave, open a file, save as a download, share a circuit as a link

### Desktop app only

- The full vendor library (160,807 models) and ngspice: the browser app has about 600 open-licensed models
- Save in place to your own folders
- The full HTML report
- AI agents and the MCP server
- Full speed on large boards: up to about 1.4x faster than the browser

### In your browser No install

Chrome, Edge, Firefox or Safari, any system

**The full app, nothing to install** About 600 open-licensed models. The full vendor library needs the desktop app

[Open](https://app.bspicesim.com)

### Windows Your system

Windows 10 and 11, x64

**Full** Setup 0.5.0 with the library, 1,054 MB

[Download](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.5.0/BetterSPICE-0.5.0-Windows-Full-Setup.exe)

### macOS Your system

macOS 11 or later, Apple Silicon. Version 1.0.0

**Full** Installer 1.0.0 with the library, 861 MB

[Download](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v1.0.0/BetterSPICE-1.0.0-macOS-arm64-Full.pkg)

### Ubuntu and Debian Your system

Ubuntu 24.04 and other Debian-based systems

**Full**.deb 0.5.0 with the library, 839 MB

[Download](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.5.0/BetterSPICE-0.5.0-Linux-Full-amd64.deb)

### Arch Linux

Arch and derivatives, `pacman -U`

**App only** betterspice 0.5.0, 69 MB

[Download](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.5.0/betterspice-0.5.0-1-x86_64.pkg.tar.zst)

**Library** betterspice-models 0.5.0, 609 MB

[Download](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.5.0/betterspice-models-0.5.0-1-x86_64.pkg.tar.zst)

### NixOS and Nix

Version 0.9.0, no in-app update. [NixOS notes](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.9.0/BetterSPICE-0.9.0-NixOS-README.md)

**Flake** Builds on your machine, 69 MB

[Download](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.9.0/betterspice-flake-0.9.0.tar.gz)

### Any Linux

AppImage, x86-64

**Full** AppImage 0.5.0 with the library, 467 MB

[Download](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.5.0/BetterSPICE-0.5.0-Linux-Full-x86_64.AppImage)

**Already installed?** Help > Check for updates brings any copy from 0.2.0 on to 1.0.0. The same update files are on the release page: [Windows patch](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v1.0.0/BetterSPICE-1.0.0-Windows-Patch.exe) (92 MB), [Mac app](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v1.0.0/BetterSPICE-1.0.0-macOS-arm64.app.tar.gz) (91 MB), [Debian patch](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v1.0.0/BetterSPICE-1.0.0-Linux-deb-Patch) (97 MB) and [Arch patch](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v1.0.0/BetterSPICE-1.0.0-Arch-Patch) (94 MB). Checksums: [1.0.0 SHA256SUMS.txt](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v1.0.0/SHA256SUMS.txt) for the 1.0.0 files, [0.5.0 SHA256SUMS.txt](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.5.0/SHA256SUMS.txt) for the 0.5.0 installers and [SHA256SUMS-NixOS.txt](https://github.com/arwidcool/BetterSPICE/releases/download/betterspice-v0.9.0/SHA256SUMS-NixOS.txt) for NixOS.

#### Updates

On Windows, Debian and Arch an update is a signed patch of only the files that changed, about 90 MB. If anything fails the old files go back, and your circuits, settings and model library are left alone.

#### Not code-signed yet

Windows SmartScreen asks once. On a Mac, allow the first start in System Settings > Privacy & Security > Open Anyway. Every file has a SHA-256 checksum beside it.

#### License

Use it for any purpose, also at work, and sell the products you design with it. Selling BetterSPICE itself is not allowed. Your circuits and results are yours.

### Known limits

These are the gaps we know about in 1.0.0.

- The Mac Full installer puts the whole library in place. No one has used it on their own Mac yet, and the in-app update hasn't been tried on a Mac.
- PSpice-encrypted TI models need PSpice for TI, on Windows or under Wine on Linux. Without it they use fitted models, and BetterSPICE says so.
- Linux packages are built and tested on Ubuntu 24.04 and current Arch on a virtual display. Other distributions, a real GPU and Wayland are not tested.
- The live view and Simulate don't run compiled microcontroller firmware.

### Who built it

![Arwid Vasilev](https://bspicesim.com/assets/img/team/arwid.jpg)

Arwid Vasilev

Main designer

Full stack hardware engineer. Hardware development, testing, microcontroller firmware, software, board bring-up and assembly.

[Connect on LinkedIn](https://www.linkedin.com/in/arwid-vasilev-33064268/)

**12**Questions

## Questions people ask

#### Is BetterSPICE free?

Yes, and it is open source. You can use it for any purpose, also at work, and sell the products you design with it. Selling BetterSPICE itself is not allowed. The source code is [on GitHub](https://github.com/arwidcool/BetterSPICE), and the 1.0.0 downloads are in [Download](https://bspicesim.com/#download).

#### Which systems does it run on?

Windows 10 and 11 on x64, macOS 11 or later on Apple Silicon, Ubuntu and Debian, Arch Linux, NixOS, and an AppImage for other Linux systems. The Linux packages are tested on Ubuntu 24.04 and current Arch.

#### Does it open LTspice files and vendor SPICE models?

KiCad 6 to 10, EasyEDA Pro, LTspice .asc, Altium and Multisim schematics and SPICE netlists come in through File > Import. An LTspice schematic brings its parts, wiring and the SPICE models it names, and on LTspice's 61 example schematics the imported connections match LTspice's own netlists. The catalog holds 160,807 vendor models from more than 70 manufacturers. They run in ngspice 47, and LTspice, PSpice and HSPICE dialects are converted on the way in. Compared with other simulators: [Best SPICE simulators in 2026](https://bspicesim.com/best-spice-simulator).

#### How accurate is it compared with ngspice?

In the 1.0.0 run of 28 November 2026, all 4,647 signals from 455 test circuits passed against ngspice, with both simulators at the suite's reltol of 1e-6. The median transient difference was 2 × 10⁻¹¹ of the signal's range. You can run the same check yourself with bspice verify.

#### Can an AI agent use it?

Yes. Claude Code connects through bspice mcp, and any other tool can use the WebSocket API. The agent edits the circuit you have open, and you see every change as it happens.

#### Is there a browser version?

Yes. The full app runs in your browser at [app.bspicesim.com](https://app.bspicesim.com), free and with nothing to install: the editor, live view, Simulate on the built-in engine, microcontrollers, nearly all of the 1,000 examples and the 17 calculators. It has about 600 open-licensed models. The full vendor library (160,807 models) and ngspice need the desktop app.

#### What is the best SPICE simulator?

There is no single best one. LTspice is the mature free default, ngspice and KiCad suit netlist and PCB work, and BetterSPICE suits seeing the circuit answer while you edit. [Best SPICE simulators in 2026](https://bspicesim.com/best-spice-simulator) compares nine tools with sources, and says where BetterSPICE is weaker.

#### Is BetterSPICE an LTspice or PSpice alternative?

It can be. It imports LTspice schematics, converts PSpice-dialect models, and runs on Windows, macOS and Linux. [BetterSPICE vs LTspice](https://bspicesim.com/vs-ltspice) and the [PSpice alternative page](https://bspicesim.com/pspice-alternative) say where the other tool is the better choice.

#### Does it work as an ngspice GUI?

It is a schematic editor with its own live engine, and ngspice 47 runs the vendor models and is the reference the engine is checked against. [The ngspice GUI page](https://bspicesim.com/ngspice-gui) compares the front ends.

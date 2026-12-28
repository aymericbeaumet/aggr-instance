---
title: 'M4 Max on Linux: up to 2.8× the battery life'
link: https://axxzywastaken.github.io/aurora-feed/
source: hnrss-org
published: 2026-12-28T00:56:44Z
updated: 2026-12-28T00:56:44Z
first_seen: 2026-12-28T08:48:57.908062018Z
authors:
- cwaffles
content: extracted
html: 2026-12-28-m4-max-on-linux-up-to-2-8x-the-battery-life.html
---

This is one 16-inch MacBook Pro, measured before and after 18 battery fixes to Linux, plus work on the graphics driver and the desktop. It now uses **32% to 64% less power**, depending on what you are doing.

Was it just the GPU driver? **No.** [See where the gains come from](https://axxzywastaken.github.io/aurora-feed/#architecture).

## Battery life, before and after

Battery hours Watts

Hours show how long a full battery would last if you did only that one thing, calculated from the measured power draw. The screen was very dim (30 out of 1000), so expect less at higher brightness.

**Hours on a full battery.** Longer is better. **Power draw in watts.** Shorter is better.

Before After macOS, idle only

**Screen on, doing nothing** The desktop is just sitting there

Before 28.5 h 3.49 W

After 41.9 h 2.38 W

macOS 20.8 h 4.78 W

**1.5× longer** 32% less power

**32% less** 1.11 W saved

**Light desktop use** Windows and menus updating

Before 18.1 h 5.50 W

After 32.7 h 3.04 W

**1.8× longer** 45% less power

**45% less** 2.46 W saved

**Video in a window** 1080p at 60 fps in a video player

Before 11.3 h 8.83 W

After 31.6 h 3.16 W

**2.8× longer** 64% less power

**64% less** 5.67 W saved

**Video in the browser** 1080p at 60 fps on a web page

Before 11.7 h 8.50 W

After 28.0 h 3.56 W

**2.4× longer** 58% less power

**58% less** 4.94 W saved

**Nonstop scrolling** A page moving constantly at 120 fps

Before 6.4 h 15.50 W

After 17.5 h 5.71 W

**2.7× longer** 63% less power

**63% less** 9.79 W saved

Exact measurements for each test

| Test    | Before | Aftermedian | Afterlowest | Change        | Full battery                                                       | Technical notes |
| ------- | ------ | ----------- | ----------- | ------------- | ------------------------------------------------------------------ | --------------- |
| 3.49 W  | 2.38 W | 2.34 W      | -32%-1.11 W | 28.5 → 41.9 h | Linux 7.4 k304, `bl=30`                                            |                 |
| 5.50 W  | 3.04 W | 2.91 W      | -45%-2.46 W | 18.1 → 32.7 h | 60 Hz UI compositing, `DCS 0 / SOC 0`                              |                 |
| 8.83 W  | 3.16 W | 3.07 W      | -64%-5.67 W | 11.3 → 31.6 h | `plane[45]` NV12 hardware underlay, 0.6 GPU IRQ/s                  |                 |
| 8.50 W  | 3.56 W | 3.31 W      | -58%-4.94 W | 11.7 → 28.0 h | Helium, VP9, VA-API hardware decode, 120.7 GPU IRQ/s               |                 |
| 15.50 W | 5.71 W | 5.64 W      | -63%-9.79 W | 6.4 → 17.5 h  | `fps=120 long=0`, `host_gpu 31‰`, `DCS 0 / SOC 0`, 483.1 GPU IRQ/s |                 |

Half the idle power of macOS

2.38 W here, 4.78 W on macOS at matching screen brightness. The lowest reading, 2.34 W, is 51% below macOS.

No speed given up

Peak 3D performance is unchanged: 4962 in glmark2, 0% frame rate loss and 0 GPU faults.

Deep sleep works

The laptop can sleep fully, and the GPU restarts in 0.68 ms when it wakes up.

## Where do the gains actually come from?

**Not just the GPU driver.** The savings come from four places: the display, idle hardware, the GPU and window manager, and the CPU with its background apps. For video in a window, a big part of the win was **barely using the GPU at all**.

There is no exact percentage per layer, because the fixes work together. Where one was measured by itself, you will see its number.

### Display and screen

The part of the chip that sends the picture to the screen, and the mini-LED lights behind it.

The display hardware now handles still pictures and video by itself, so the GPU can stay asleep.

- **Still pictures cost less.** When nothing moves, the display repeats the last picture on its own, at a slower 24 times a second.
- **Video in a window skips the GPU.** The GPU used to redraw every video frame. Now the display hardware resizes the video and shows it directly.
- **Small changes stay small.** A tiny update on screen no longer sets off a full round of backlight adjustments.
- **An empty HDMI port can be switched off.** It still notices when you plug something in.

Technical details: drm/apple

- **FW27 idle cache (`state=4`):** locks static frames into 24 Hz hardware standing-frame replay with zero GPU wakes.
- **`plane[45]` hardware underlay (`#7426`):** linear `NV12`/`P010` scaled in hardware beneath an `AR24`/`AB4H` primary plane (`48/48` KUnit PASS).
- **300 ms BLM settle and `FB_DAMAGE_CLIPS` (`#7637`):** decoupled mini-LED settle skips 9-swap synthetic re-settles on compact sub-zone edits (`<= 128×64`, `<= 3072 px`).
- **Opt-in `t6041_ext_idle_hdmi_rail` (`#7628`):** gates the unplugged DP2HDMI converter rail for **-150.5 mW** while keeping the hotplug IRQ live.

- GPU wake-ups per second, video in a window *from 242 →* 0.6-*99.8%*
- Extra GPU and big-core power, same video *from 1.93 →* 0.07 W-*1.86 W*
- Empty HDMI port *from 150.5 →* 0 mW-*150.5 mW*

### Idle hardware

The SSD, Wi-Fi and SD card connections, and the parts of the chip you are not using.

Parts that nobody is using now switch off, where before they sat waiting with the power on.

- **Connections save power from startup.** The links to the SSD and other devices used to need one sleep and wake before their power saving began.
- **Eight unused blocks of the chip are fully off.** They were only paused before, which still uses some power.
- **The SD card reader sleeps** when it is not in use.
- **The speaker amplifier shuts down cleanly** when it is done.

Technical details: pcie, pmgr, nvme, sdhci

- **Cold-boot T6041 `axi2af` gating (`#7632`, `#7634`):** enables PCIe and NVMe fabric auto-gating from boot rather than waiting for a suspend cycle.
- **8 unused boot-`CLKGATE→PWRGATE` domains (`#7633`):** safely lowers audited idle PMGR domains on T6041 (`52/52` KUnit PASS).
- **GL9755 SDXC `D0 → D3hot`:** runtime-suspends the card reader (**-0.19 W**).
- **`SN012776` amplifier (`#7631`):** completes the amp `shutdown-dance` cleanly.

- SD card reader asleep 0.19 W saved
- Unused chip blocks powered off 8

### GPU driver and window manager

The driver runs the graphics processor. The window manager draws your desktop with it.

This is the GPU driver part, plus the desktop itself. The GPU has less to draw and stays in a low gear when the work is light.

- **Speed matches the work.** Light jobs like scrolling run at low voltage. Games and heavy 3D still get full speed.
- **Each frame is drawn once, not nine times.** A blur bug made the window manager go over every scrolling frame in nine passes. Fixing that one bug saved 1.0 W.
- **Less is redrawn.** The desktop skips blending work in places where a window is solid.

Technical details: drm/aurora, Mesa, Hyprland

- **Continuous and graded CLPC effort:** smooth `schedutil` GPU effort plus stepped T6041 `DCS 0 / SOC 0` decay cut light-load voltage while keeping the `q=3` peak hold intact. `host_gpu` on scroll: `103‰ → 31‰`.
- **Hyprland layer `xray` blur fix (`omarchy-pkgs#6340`):** fixed a missing `hasValue()` on layer `xray` rules, cutting compositor passes **9 → 1 per frame** (22× less GPU time, `host_gpu 103‰ → 30‰`, **-1.0 W** on scroll).
- **ABI-safe Hyprland `23.10` (0 header changes):** 32 px TBDR damage snap, opaque rounded interior blend skip, 0 Hz idle timers, and paused underlay demotion.
- **Tried and dropped, `LINEAR` RGB underlay:** uncompressed full-window scroll surfaces added **+0.65 W** of DRAM bandwidth and broke `dp3`/sRGB color parity.

- Drawing passes per frame *from 9 →* 1
- How busy the GPU is while scrolling *from 10.3 →* 3.1%*-70%*
- Peak 3D score (glmark2) 4962*0% loss*

### CPU and background apps

What the processor does while you are not asking it to do anything.

Small background chores now stay on the small, efficient cores, so the big cores can sleep.

- **Chores go to the efficient cores.** Routine system work no longer wakes a big core for a tiny job.
- **Big cores stay asleep.** Leftover timers used to disturb them. Those are now cancelled first.
- **Background apps stop checking in.** Search and settings helpers now wait until something actually happens.
- **The memory link rests at its lowest speed** when the laptop is idle.

Technical details: cpufreq, EAS, CLPC, userspace

- **Cluster-park `verify_timer` and deferred unpark (`#7641`):** cancels stale DVFS timers before idle-park gates so P-clusters sleep cleanly across WFI/retention windows.
- **E-core steering (`#7638`–`#7640`):** routes `apple-aic` IRQs, `psimon` RT workers (`kthread_affine_preferred`), and zero-util EAS wakes away from idle big cores.
- **T6041 CLPC `min_freq → DCS 0` (`#7645`):** lowers the idle memory-fabric floor from `DCS 2` to `DCS 0` while preserving peak boost and BORE `7.0.2` interactive latency.
- **0 Hz idle daemons and unbound workqueues:** restored `workqueue/cpumask=3fff` on `drm_aurora` and silenced idle polling in `ane-spotlightd` (`ane-apps#1`) and `aurora-settingsd`.

- Background app wake-ups at idle, per second *from 8.7 →* 0.0
- Idle speed step of the memory link *from 2 →* 0*lowest*

## What still uses power

Total Extra vs idle

The laptop has built-in power sensors with names like `PSVR`. Here is what they measure after the fixes, in plain words. Choose a part to follow it through each test.

Numbers in the bars are watts. The parts add up to a little more than the battery figure because each one is measured by its own sensor. Light desktop use is not shown because it has no full set of sensor readings.

**Screen on, doing nothing**

**0.63 0.00**

**0.37 0.00**

**0.51 0.00**

**0.72 0.00**

**0.34 0.00**

**0.09 0.00**

Starting point for the rows below

2.38 W 0.00 W from battery

**Video in a window**

**0.70 0.07**

**0.53 0.16**

**0.70 0.19**

**1.35 0.63**

**0.63 0.29**

**0.10 0.01**

3.16 W +0.78 W from battery

**Video in the browser**

**1.09 0.46**

**0.50 0.13**

**0.66 0.15**

**0.99 0.27**

**0.48 0.14**

**0.10 0.01**

3.56 W +1.18 W from battery

**Nonstop scrolling**

**1.75 1.12**

**0.70 0.33**

**1.03 0.52**

**1.98 1.26**

**0.64 0.30**

**0.14 0.05**

5.71 W +3.33 W from battery

All sensor readings, with their technical names

| What is measured | Doing nothingstatic idle | Video, windowmpv 1080p60 | Video, browser1080p60 | Scrolling120 fps |
| ---------------- | ------------------------ | ------------------------ | --------------------- | ---------------- |
| 3.49 W 0.00 W    | 8.83 W +5.34 W           | 8.50 W +5.01 W           | 15.50 W +12.01 W      |                  |
| 2.38 W 0.00 W    | 3.16 W +0.78 W           | 3.56 W +1.18 W           | 5.71 W +3.33 W        |                  |
| -32%             | -64%                     | -58%                     | -63%                  |                  |
| 2.62 W 0.00 W    | 3.16 W +0.54 W           | 3.50 W +0.88 W           | 5.90 W +3.28 W        |                  |
| 1.00 W 0.00 W    | 1.23 W +0.23 W           | 1.59 W +0.59 W           | 2.45 W +1.45 W        |                  |
| 0.63 W 0.00 W    | 0.70 W +0.07 W           | 1.09 W +0.46 W           | 1.75 W +1.12 W        |                  |
| 1.23 W 0.00 W    | 2.05 W +0.82 W           | 1.65 W +0.42 W           | 3.01 W +1.78 W        |                  |
| 0.51 W 0.00 W    | 0.70 W +0.19 W           | 0.66 W +0.15 W           | 1.03 W +0.52 W        |                  |
| 0.34 W 0.00 W    | 0.63 W +0.29 W           | 0.48 W +0.14 W           | 0.64 W +0.30 W        |                  |
| 0.09 W 0.00 W    | 0.10 W +0.01 W           | 0.10 W +0.01 W           | 0.14 W +0.05 W        |                  |
| 0.0 /s           | 0.6 /s                   | 120.7 /s                 | 483.1 /s              |                  |

### At idle, the screen is now the biggest cost

With the screen off but the laptop awake and on Wi-Fi, everything together uses **1.05 W**. Turning the screen on adds about **1.35 W**. That is more than half of the 2.38 W total, so there is little left to save without a dimmer or slower screen.

Technical details

DPMS off, awake, Wi-Fi connected: 1.05 W. Lighting the 3456×2234 mini-LED panel adds ~1.35 W across `PMVC` panel timing electronics, `PDBR` backlight zones and the 24 Hz DCP pipeline. Measured idle (2.38 W median, 2.34 W lowest) sits right at that lit-panel floor.

### Video in a window barely wakes the GPU

The GPU used to wake up **242 times a second** to copy each video frame into its window. Now the window has a see-through hole and the display hardware shows the video behind it. The GPU wakes **0.6 times a second**.

Technical details

Composited 1080p60 playback cost +1.93 W on `PSVR` (8.83 W total). Punching a transparent `AR24` hole in `plane[35]` and flipping decoded `NV12` onto `plane[45]` lets DCP scale in hardware, cutting the `PSVR` delta to +0.07 W at 0.6 GPU IRQ/s.

## How this was measured

Same laptop, running on battery, with Wi-Fi on, a very dim screen and the keyboard light off. Power was read from the laptop's own battery sensor once each test had settled.

Test laptop, settings and sampling

All numbers were recorded on a 16-inch MacBook Pro with **Apple M4 Max (J616C · T6041, 32-core GPU / 14-core CPU)** running **Linux 7.4 (k304)** and **Mesa w77** with `drm/apple`, `drm/aurora`, Hyprland, ClearStem and WKDM zswap. Power profile `Balanced` (`schedutil`), internal 3456×2234 mini-LED display at `bl=30/1000` (`apple-panel-bl`), keyboard backlight `0`, Wi-Fi connected, **99.6 Wh** battery.

Each workload settled before sampling `macsmc-battery/power_now` and Apple SMC `macsmc-hwmon` rails at 2 Hz over 12-second windows, alongside `28a600000.mailbox-recv` GPU IRQ counters.

Hours are `99.6 Wh` divided by steady-state mean battery draw, so the last digit can differ by 0.1 h from dividing the rounded watts shown here. The macOS idle reference (`4.78 W`, 20.8 h) was taken at matched display brightness.

Why the sensor numbers overlap

Some sensors sit inside others. The GPU and big-core sensor is part of the whole-chip sensor (**`PSVR` ⊂ `PHPC`**), and memory is part of the 3.8 V supply that also feeds the screen electronics (**`PPMC + PPSC` ⊂ `PMVC`**).

In the chart, the inner reading is subtracted from the outer one (`PHPC − PSVR` and `PMVC − PPMC − PPSC`), so no watts are counted twice. The sum still lands 2–27% above the board total (`PSTR`) because of regulator conversion and sensor placement. The table lists both `PSTR` and the battery's own `power_now`.

How we know it is not slower

Peak 3D speed was tested in the same `Balanced` profile. `glmark2-wayland` scored **4962** (`build 6185`, `shading 6861`, `terrain 1843`) with **0 GPU faults** and **0 kernel errors**.

Heavy work is left alone: CLPC `q=3` (`>= 75%`) workloads keep full `DCS 5 / SOC 3` and the full 32 ms hold. A 1.6 ms `opp01` (338 MHz) duration guard keeps CPU-bound 100+ fps games from slowing the GPU down too early.

What the names mean

Kernel

The core of Linux. It controls the hardware.

drm/apple

The kernel driver for the screen.

drm/aurora, Mesa

The two halves of the GPU driver: one in the kernel, one used by apps.

Hyprland

The window manager. It draws and arranges the desktop.

CLPC

The controller that decides how fast the chip should run.

DCS / SOC steps

Speed steps for memory and the chip's internal links. 0 is the lowest.

SMC

The small controller that runs the laptop's power sensors.

J616C, T6041

Apple's internal names for this MacBook Pro and its M4 Max chip.

## Changelog

Public code changes by AxxzyWasTaken, updated from GitHub every 30 minutes. Milestones are written for everyone; the other titles are written for developers. So far: 4 milestones, 13 merged changes and 57 open ones. Follow along by [RSS](https://axxzywastaken.github.io/aurora-feed/feed.xml) or [Atom](https://axxzywastaken.github.io/aurora-feed/atom.xml).

Open

Rebased onto upstream/main after 8691 and 8712 landed (trimming the already-merged UAT drop-order / same-DMA L2 adoption and Tier 3 VM drop-quarantine fixes), keeping the remaining page-table teardown, L1\[2\] p…

2026-12-28

Open

Add DRM\_AURORA\_SUB\_END\_TIMESTAMP\_COPIES (= 9) and advertise DRM\_AURORA\_FEAT\_END\_TIMESTAMP\_COPIES (= 1ULL TsDropNode - StampSlot completion across all scheduling tiers before signaling output fences (failing KI…

2026-12-28

Open

Fixes two memory-safety and denial-of-service bugs reachable from untrusted external Thunderbolt/USB4 XDomain and ThunderboltIP peers (rebased onto main after 8709 landed the switch.c and ctl.c fixes): - Prope…

2026-12-28

Open

\- Fix FenceContexts::new\_fence\_in()'s off-by-one bounds check (context = self.count) and add FenceContexts::context\_id(). - Defer FenceContexts::new\_fence\_in() from StampSlot::prepare\_in() into StampSlot::push…

2026-12-28

Open

Lower top\_cpu\_util\_min() on asymmetric topologies (0 384 on T6040/T6041 where live E-core capacity is 383). Both CFS util\_fits\_cpu() and RT rt\_task\_fits\_capacity() compare uclamp\_min directly against CPU capac…

2026-12-28

Open

Allows Broadcom hci\_bcm4377 Bluetooth controllers to quiesce and enter PCI D3hot during s2idle when Bluetooth is powered off or has no wake-allowed peers configured: - bcm4377\_probe() enables wakeup by default…

2026-12-28

Open

Skip allocating and chaining an unused mirror dma\_fence\_chain (inner\_chain\_node) on anchored cumulative timeline submissions for non-HAL300 GPUs (!is\_m5\_family()). - drivers/gpu/drm/aurora/shim\_internal.h, shi…

2026-12-27

Open

Route template.rs's put32() and put64() helpers through abi::put\_u32() and abi::put\_u64() instead of copy\_from\_slice(&value.to\_le\_bytes()) so SKSM render, Classic compute, and Classic render template patchers…

2026-12-27

Open

\- Gate shmem::Object::ALLOC\_OPS.dumb\_create behind an explicit opt-in DriverObject::HAS\_DUMB\_BUFFERS (default false) so render-only drivers implementing core\_object\_args() (drm/aurora, drm/asahi) no longer exp…

2026-12-27

Open

1\. Preserve tphy- sleep\_ret when apple\_t6040\_atcphy\_sleep\_enter() refuses a sleep because port state changed after apple\_t6040\_atcphy\_sleep\_prepare(). Previously it overwrote tphy- sleep\_ret with -EBUSY, causi…

2026-12-27

Open

\- Track per-BO live mapping counts, aliased BO count, and single\_page mapping count inside Mappings (using pre-reserved RBTreeNodeReservation nodes alongside MapNode, keeping VmMapping at 32 bytes), and mirror…

2026-12-27

Open

Handle SKSM render ChannelError (EVENT\_TAG\_FAULT, firmware event 7) events in sksm\_event7\_hardirq() on SKSM 27.2 / CHIP\_F\_SKSM\_V26B123 GPUs (T6040, T6041, and M5): - Previously, sksm\_event7\_hardirq() only matc…

2026-12-27

Open

Depends on 6797 (which carries 6781 and 6796): this branch is 6797 plus seven commits. Review only the top seven. Problem. On the 32-core M4 Max (T6041, 26B123 firmware), drm/asahi gives each render queue two…

2026-12-27

Merged

Add apple,fan-guard-keys, apple,fan-guard-millicelsius (100 C), and apple,fan-guard-hysteresis-millicelsius (10 C) to &smc\_hwmon in arch/arm64/boot/dts/apple/t6041-j614c-j616c.dtsi, matching the other MacBook…

2026-12-27

Open

Add a 300 ms per-sensor temperature TTL cache (MACSMC\_HWMON\_CACHE\_TTL) in macsmc-hwmon to avoid redundant synchronous RTKit SMC mailbox round-trips across OF thermal zones, die\_hottest, die-group channels, and…

2026-12-27

Open

Refine T6041 (M4 Max) CPU memory/fabric floor mapping, stepped hold decay, and idle min\_freq quartile mapping while keeping all other SoCs (T8132, T8140, T6040, T8142, T8152, T6050) untouched: - DCS/SOC ladder…

2026-12-27

Open

Stack on 7427 (cpufreq: apple-soc: verify settled DVFS transitions inline before parking) to eliminate wasted cluster unparks and redundant 1.0–1.5 ms verify\_timer wakeups across idle cycles on Apple Silicon S…

2026-12-27

Open

Enable FB\_DAMAGE\_CLIPS on primary planes in apple\_plane\_init() and skip synthetic 9-swap mini-LED BLM/PCC2D standing-frame re-settling on firmware-27 internal panels when a primary-plane update only touches a…

2026-12-27

Open

Add a census-gated late\_initcall\_sync() cleanup writer in drivers/pmdomain/apple/pmgr-pwrstate.c that lowers at most 8 audited unused leaf boot-CLKGATE (TARGET=4, ACTUAL=4) domains (fpwm1, fpwm2, i2c5, i2c7, d…

2026-12-27

Open

Enable apple,shutdown-dance on all six SN012776 speaker amplifiers (speaker {left,right} {woof1,woof2,tweet}) in arch/arm64/boot/dts/apple/t6041-j614c-j616c.dtsi, matching t8132-j604.dts while keeping SDZ-supp…

2026-12-27

Open

Split the fixed DP2HDMI converter rail power-down out of t6041\_ext\_idle onto a separate opt-in module parameter (t6041\_ext\_idle\_hdmi\_rail, default 0), allow system suspend to proceed cleanly when a T6041 exter…

2026-12-27

Open

Decouple mini-LED BLM 9-swap standing-frame settling onto its own 300 ms v27\_blm\_deadline while keeping v27\_idle\_cache (applyProperty(138, 2) and replay registration) on the full 1000 ms v27\_idle\_deadline. Pre…

2026-12-27

Open

Require two consecutive busy samples (nominally 8 ms) before apple\_clpc\_cluster\_step() lifts DCS/fabric floors for a cluster not covered by @e\_cluster\_max\_capacity in the third frequency quartile (q == 2, 50–7…

2026-12-27

Open

Move the pre-power-on dcp\_v27\_upload\_prc\_cal\_locked(dcp, true) call into iomfb\_s2r\_power() for firmware 27 so DPMS off- on and S2R/s2idle warm restarts reliably re-upload parsed ADCL/PRC calibration LUTs befor…

2026-12-27

Open

Replace T6041's Balanced 2-tier effort state machine (opp01/opp02/FULL) with a frequency-invariant schedutil-style continuous GPU effort controller snapped to T6041's 10 active OPPs (opp01 338 MHz through opp1…

2026-12-27

Open

Stack on top of 7362, 7435, and the T6041 light effort series to: 1. Preserve conservative QID-order out-of-order measured execution accounting in FeedDetector and raise CLPC\_BUSY\_EXEC\_WALL\_GUARD\_PERMILLE from…

2026-12-27

Open

Stack on top of 7362 and 7435 (included as base commits for clean review/testing) to add T6041 Balanced graded light effort (0x6443, 618 MHz), keep idle CLPC busy share at zero without cold effort drops (IdleR…

2026-12-27

Open

\- Gate FeedDetector::turnaround\_exposed in drivers/gpu/drm/aurora/fw.rs on overall GPU busy share over a 200 ms two-bucket sliding window with enter/hold hysteresis (TURNAROUND\_ENTER\_BUSY\_PERMILLE = 600 to ent…

2026-12-27

Open

\- Decouple CLPC GPU effort hold (0x10000) from the 50 ms ctx- active window in drivers/gpu/drm/aurora/shim.c, chip.rs, fw.rs, queue.rs, shim.rs, and sleep.h. - Previously, AURORA\_CLPC\_IDLE\_MS = 50 pinned GPU e…

2026-12-27

Open

Fixes hardware resource leaks on partial atc\_dp\_start() failures and crossbar reset timeouts in drivers/gpu/drm/apple/t8152\_atc.c: 1. Rollback partial atc\_dp\_start() failures : after powering on PMA0/PMA1 and…

2026-12-27

Open

Fix two bugs in drivers/gpu/drm/tiny/appletbdrm.c: 1. USB DMA-API violation: appletbdrm\_plane\_begin\_fb\_access() accumulated frames\_size without overflow checks and allocated appletbdrm\_state- request via kvzal…

2026-12-27

Open

Depends on 1 (aurora/port-steam-native-patches). What: Follow-up ARM64 Linux ntdll synchronization optimizations stacked on 1: 1. Cap concurrent NtWaitForAlertByThreadId() spinners per process to min(max(ncpus…

2026-12-27

Open

Summary Improves timeline scrolling and streaming latency on long threads, and fixes two UTF-8 char-boundary panics in t3-markdown inline-code path parsing: 1. Skip O(N) row fingerprint scan on text-only strea…

2026-12-27

Merged

\- Coalesce steady-state Queue::inner lock acquisitions in prepare\_kick\_unlocked() (one consolidated prepare\_sksm\_fast\_check() pass instead of 20+ sequential acquisitions when backlogs are empty and graphs/bulk…

2026-12-27

Open

Rebased onto master (0.16.0-2.4 - 0.16.0-2.5, required by 6340) with four clean patches (all applying with patch -Np1 --fuzz=0, zero offsets): - aq-yuv-scaled-scanout.patch: Hardware-scaled YUV (NV12/P010) pri…

2026-12-27

Open

Rebased onto master (0.57.2-31 - 0.57.2-32, depends on 6339 for aquamarine =0.16.0-2.5 — merge and publish 6339 first). Preserves plugin ABI for omarchy-hyprland-titlebars / libglass\_hypr.so (zero changes to C…

2026-12-27

Merged

Fix the timestamp slot accounting of the frame anatomy profiler (HK\_FRAME\_ANATOMY), which could lose all timestamps for the rest of a log. The profiler kept its slots in a ring and freed one per retired record…

2026-12-27

Open

Packages the KMS plane YCbCr COLOR\_RANGE property index fix for both Fedora 44 (mutter 50.7, Release 1.aurora - 2.aurora, 0013-kms-plane-fix-ycbcr-color-range-prop-index.patch) and Fedora 45 (mutter 51.2, Rele…

2026-12-27

Open

Packages two Apple DCP DRM patches for kwin 6.8.4 (Release: 3%{?dist}.aurora9 - 3%{?dist}.aurora10): - Patch12 (0012-drm-legacy-yuv-color-properties-direct-scanout.patch): Adds DrmPlane::supportsLegacyYuvOfflo…

2026-12-27

Open

Packages two Apple DCP DRM patches for kwin-aurora 6.8.4 (pkgrel 12 - 13): - 0016-drm-legacy-yuv-color-properties-direct-scanout.patch: Adds DrmPlane::supportsLegacyYuvOffload() scoped to the "apple" DRM drive…

2026-12-27

Merged

\- thunderbolt: clx: inspect the partner lane adapter's LANE\_ADP\_CS\_1 state in tb\_port\_clx\_supported\_mask() when !port- bonded && port- dual\_link\_port, allowing CL0s/CL1/CL2 on single-lane links on dual-lane US…

2026-12-27

Open

Adds chromium-159-wayland-video-overlay.patch (bumping pkgrel=1 - 2) so web quads using VA-API NV12/P010 scanout buffers can actually be promoted to Wayland overlay/underlay subsurfaces when WaylandOverlayDele…

2026-12-27

Merged

1\. Include DWC3\_APPLE\_PROBE\_PENDING alongside DWC3\_APPLE\_NO\_CABLE in dwc3\_apple\_sleep\_prepare\_work() (via a new dwc3\_apple\_s2idle\_should\_stop() helper in dwc3-apple-state.h) so never-used Type-C ports run dwc3…

2026-12-27

Open

Summary Switches the Apple Silicon mpv default from vo=gpu-next (hwdec=vaapi-copy) to vo=dmabuf-wayland,gpu (hwdec=vaapi, hwdec-codecs=h264,hevc,vp9,av1) paired with /usr/share/omarchy-mac/mpv/auto-dso.lua for…

2026-12-27

Open

Add 0013-kms-plane-fix-YCbCr-color-range-property-index-lookup.patch to packages/mutter/patches/ and bump packages/mutter/recipe.json to 50.1-0ubuntu2.5+aurora4. In meta\_kms\_plane\_update\_set\_color\_range(), pro…

2026-12-26

Open

Add 0007-wayland-enable-native-video-layers-on-Apple-AGX-Mesa-and-fix-SDR-scanout.patch to packages/firefox/patches/, bump packages/firefox/recipe.json to 162.0.2-1+aurora2, and update tests/test\_firefox\_recip…

2026-12-26

Open

Add 0012-kms-plane-fix-YCbCr-color-range-property-index-lookup.patch to packages/mutter/patches/ and bump packages/mutter/recipe.json to 51.0-3+aurora8. In meta\_kms\_plane\_update\_set\_color\_range(), prop\_table.p…

2026-12-26

Open

Add 0005-wayland-enable-native-video-layers-on-Apple-AGX-Mesa-and-fix-SDR-scanout.patch to packages/firefox/patches/, bump packages/firefox/recipe.json to 162.0.2-1+aurora2, and update tests/test\_firefox\_recip…

2026-12-26

Open

Packages wayland-native-video-layers-sdr-scanout.patch as Patch905 for firefox 162.0.2 (Release: 1%{?dist}.aurora6 - 1%{?dist}.aurora7, shared across F44 and F45) and updates scripts/import-fedora-firefox.py a…

2026-12-26

Open

Adds a gestures:trackpad\_smoothing boolean config option (default true, preserving existing behavior) in patches/0003-hyprland-macos-gesture-physics.patch and documents it in README.md: - Registers gestures:tr…

2026-12-26

Open

Fixes two atomic DRM edge cases in patches/0001-aquamarine-drm-hardware-plane-scaling.patch (src/backend/drm/impl/Atomic.cpp): - Fall back to MODE- pixelSize (STATE.mode ? STATE.mode : STATE.customMode) when d…

2026-12-26

Open

Packages 0014-kms-plane-fix-ycbcr-color-range-prop-index.patch for mutter-aurora 51.2 (pkgrel 3 - 4): - Fixes meta\_kms\_plane\_update\_set\_color\_range() in src/backends/native/meta-kms-plane.c to index prop\_table…

2026-12-26

Open

Packages wayland-native-video-layers-sdr-scanout.patch for firefox 162.0.2 (pkgrel 1.4 - 1.5) and updates scripts/import-alarm-firefox.py (SUBREL = 5, OURS) and tests/test\_firefox.py: - Enables FEATURE\_WAYLAND…

2026-12-26

Closed

Adds hypr-xwayland-initial-fullscreen.patch to hyprland (0.57.2-23 - 0.57.2-24) so XWayland applications (such as Wine/Proton/Unity games) that request fullscreen before mapping actually map fullscreen. Root C…

2026-12-26

Closed

Follow-up to alpha-scanout-format-fallback.patch (0.57.2-24): on HiDPI displays whose primary scanout plane only exposes alpha formats (ARGB8888/ARGB2101010, such as Apple Silicon M4/M5 firmware 27), fullscree…

2026-12-26

Closed

Add two patches to hyprland (0.57.2-17 → 0.57.2-18, requiring aquamarine =0.16.0-1.6 from https://github.com/omacom/omarchy-pkgs/pull/4472): 1. hypr-yuv-direct-scanout.patch — enables direct KMS scanout of har…

2026-12-26

Closed

Add aq-yuv-scaled-scanout.patch to aquamarine (0.16.0-1.5 → 0.16.0-1.6) so compositors can commit scaled and/or YUV (NV12, P010) primary-plane buffers directly to KMS without falling back to GPU composition. W…

2026-12-26

Closed

When connecting to an environment over T3 Connect, the relay's endpoint.wsBaseUrl can already include a trailing /ws path (for example wss:// /ws). Client::open() in crates/cloud/src/access.rs unconditionally…

2026-12-26

Milestone

18 Linux battery fixes and the newest graphics driver now run together, with deep sleep working. Doing nothing, light desktop use, video and scrolling all reached their lowest power draw so far.

Technical details

- Linux 7.4 (k304-bat-max) + Mesa w77 + EL2 Deep Sleep Power Record
- Stacked all 18 J616C battery fixes (including #7637 mini-LED sub-zone BLM skip, #7641 deferred cluster unpark, #7645 CLPC DCS/SOC ladder, #7426 plane\[45\] NV12 underlay, T6041 continuous CLPC effort controller, and WKDM zswap) with working EL2 deep sleep (0.68 ms GPU warm restart) and Mesa w77, breaking all 5 hardware-measured power records.
- Static idle: 3.49 W -> 2.38 W median (min 2.34 W, ~41.9-42.6h runtime, -51% vs macOS)
- Active desktop (60 Hz UI compositing): 5.50 W -> 3.04 W median (min 2.91 W, -45%, ~32.7h, dcs=0 soc=0)
- Windowed mpv HW underlay (plane\[45\] NV12): 8.83 W -> 3.16 W median (min 3.07 W, -64%, 0.6 GPU IRQ/s, ~31.6h)
- Browser VP9 playback (Helium VA-API): 8.50 W -> 3.56 W median (min 3.31 W, -58%, ~28.0h)
- 120fps nonstop scroll: 15.50 W -> 5.71 W median (min 5.64 W, -63%, fps=120 long=0, host\_gpu 31 permille, DCS 0 / SOC 0, ~17.5h)

2026-12-26

Open

Generalizes omarchy-mac-focus-boost from M4-Max-only into an always-on, topology-auto-discovered four-tier application QoS and focus-boost service across Apple Silicon Macs (M1–M5), gated behind ExecCondition=…

2026-12-26

Open

What changes The built-in trackpad on Apple Silicon Macs (apple-mtp-multi-touch, M2 and later) uses libinput's adaptive touchpad profile. It doesn't feel like macOS: about 2.5x faster for slow, precise movemen…

2026-12-26

Open

Stacked on 97 — only commit 91e31d6 (omarchy-mac: add safe RT scheduling for Hyprland main thread) is new on top of 97 (325b649). Summary Schedules only the active session's verified Hyprland compositor main t…

2026-12-26

Open

Replace QStringLiteral("@desktop@") with QString::fromUtf8("@desktop@") (plus include ) in trackpad-kde/forceclick.h, and add an ASCII string-presence assertion in trackpad-kde/tests/controller.sh. QStringLite…

2026-12-26

Merged

Improves interleaved vertex buffer coalescing in src/aurora/lib/agx\_nir\_lower\_vbo.c for packed vertex formats across raw-fetch targets: - Raw-word carrying & deferred unpack: Carries compact 32-bit raw words a…

2026-12-26

Open

Arm the T6041 GP PCIe AXI2AF idle-gating enable bits (+0x104 and +0x108 bit 0) inside apple\_pcie\_probe() right after mapping the host's axi2af window and before apple\_pcie\_host\_init() enumerates any endpoint.…

2026-12-26

Open

Implement .recv\_message\_early (dcp\_recv\_msg\_early()) on apple-dcp's RTKit ops for IOMFB\_ENDPOINT (0x37) so routine 120 Hz IOMFB mailbox bursts stop triggering per-message GFP\_ATOMIC work allocations and WQ\_HIG…

2026-12-26

Merged

Add PCI runtime PM (D3hot) for BCM4388 Bluetooth when closed and trim hot-path IRQ BAR2 MMIO across all hci\_bcm4377 variants: - Gate PCI runtime PM on hw- pci\_d3\_sleep (BCM4388) and !dma\_window\_base (keeping h…

2026-12-26

Closed

Avoid pinning zero-utilization (!task\_util\_est(p) && p\_util\_min == 0) idle wakes onto idle big CPUs in find\_energy\_efficient\_cpu(): - Previously, find\_energy\_efficient\_cpu() returned prev\_cpu immediately when…

2026-12-26

Merged

Extend G17P+ storage-RT compression tracking and buffer/image VA-alias narrowing to avoid unnecessary layout-transition decompress/reset barriers and false memory-wide buffer aliasing on sub-allocated heaps…

2026-12-26

Merged

Optimize futex\_queue bucket synchronization in dlls/ntdll/sync.c (RtlWaitOnAddress / RtlWakeAddressSingle / RtlWakeAddressAll), targeting live ARM64EC contention where spin\_lock(&queue- lock) was the hottest c…

2026-12-26

Merged

Extends agx\_nir\_unswitch\_uniform\_mode() to split one-sided uniform feature/camera toggles guarding expensive SFU/FP16 math and direct 1-bit load\_preamble modes (used on M5/M6 where agx\_nir\_export\_select\_flags\_…

2026-12-26

Open

Enable cold-boot axi2af-ans idle fabric gating on T6041 in nvme-apple: 1. dt-bindings: nvme: apple: document optional axi2af reg on T6041: allow an optional fourth register window ("axi2af") on apple,t6041-nvm…

2026-12-26

Merged

Use the upper 32 bits of 64-bit RTL\_SRWLOCK (struct srw\_lock.shared\_waiters) in dlls/ntdll/sync.c to track threads waiting in RtlAcquireSRWLockShared(), and wait on the low 32 bits (exclusive\_waiters + owners)…

2026-12-26

Open

Keep firmware-27 cursor assignment fixed on APPLE\_CURSOR\_SURF (surface 1) while permitting a three-surface layout ( ) on J616c (t6041-j616c.dts) that advertises surface 2 as a linear-only DRM\_PLANE\_TYPE\_OVERLA…

2026-12-26

Open

Enable .v27\_idle\_cache = true on apple\_dcp\_hw\_t6041, matching the T6050 mini-LED panel and T8122/T8132 firmware-27 profiles. On firmware 27.2 T6040/T6041 internal panels (after the property-114 PRC clearing fi…

2026-12-26

Merged

Streamline CMPXCHG8B/CMPXCHG16B result register updates and CmpPairZ flag-preservation codegen: - In OpDispatchBuilder::CMPXCHGPairOp, only emit the two NZCVSelect (csel) guards for 64-bit guest CMPXCHG8B (whe…

2026-12-26

Merged

What - When firmware permanently rejects pm2\_bcn\_sleep\_ret ((err == -EBADE && fwerr == -BRCMF\_FW\_UNSUPPORTED) || err == -EOPNOTSUPP), latch bcn\_ret\_unsupported on ps\_nap (matching the existing bcn\_li\_dtim hand…

2026-12-25

Milestone

The fixes were carried over to a newer version of Linux without losing any battery life, and three tests set new records. Text also looks sharper, and the chip can now compress memory when it runs low.

Technical details

- Linux 7.4 (k298-bat-full) + ClearStem + WKDM Power Verification
- Ported all 21 J616C battery fixes onto Linux 7.4 alongside Mesa w71, Hyprland 23.11 (HDR AB4H), ClearStem subpixel rendering, and hardware WKDM zswap with zero battery regressions and 3 new records.
- Static idle: 3.49 W -> 2.53 W median (min 2.46 W, ~39.4-40.5h runtime, -47% vs macOS)
- Windowed mpv HW underlay (plane\[45\] NV12): 8.83 W -> 3.30 W (min 3.24 W, 0.3 GPU IRQ/s, ~30.2h)
- Browser VP9 playback (Helium VA-API): 8.50 W -> 3.81 W (min 3.69 W, ~26.1h)
- 120fps nonstop scroll: 15.50 W -> 6.05 W (min 6.00 W, -61%, host\_gpu 34 permille, DCS 0 / SOC 0, ~16.5h)

2026-12-25

Milestone

The first complete set of before and after measurements: 27% to 64% less power, with no loss of speed.

Technical details

- M4 Max (J616C) Power Efficiency Milestone
- Real-silicon M4 Max (J616C) battery measurements at bl=30/1000, Balanced profile, 99.6 Wh battery, with 0% FPS loss (glmark2 4962).
- Static idle: 3.49 W -> 2.54-2.57 W (~39h runtime, -47% vs macOS)
- Windowed mpv 1080p60 HW underlay: 8.83 W -> 3.21 W (~31h, 0.9 GPU IRQ/s)
- Browser 1080p60 playback: 8.50 W -> 3.81-3.97 W (~25.5h)
- 120fps continuous scroll: 15.50 W -> 6.20 W (min 6.07 W, -60%, 9 -> 1 Hyprland passes/frame, host\_gpu 30 permille)

2026-12-22

Milestone

17 separate changes were proposed to the public projects, so other people with Apple laptops can use them too. They cover the screen, idle hardware, the CPU, Bluetooth, Wi-Fi and the desktop.

Technical details

- Global Battery PR Sweep (17 PRs)
- Opened 15 clean single-topic aurora-silicon/linux PRs plus Hyprland omarchy-pkgs#6340 (0.57.2-28, 0 ABI changes) and ane-apps#1.
- Display: FB\_DAMAGE\_CLIPS sub-zone BLM skip, recv\_message\_early, split t6041\_ext\_idle\_hdmi\_rail (#7628, #7631-#7634)
- Idle floor: pcie-apple/nvme-apple AXI2AF, pmgr boot-CLKGATE->PWRGATE, SN012776 shutdown-dance (#7636-#7641)
- CPU/Sched/CLPC: apple-aic, psimon, EAS zero-util, apple-soc-cpufreq, T6041 CLPC (#7645, #7648)
- BT/Wi-Fi/Sensors: hci\_bcm4377, macsmc-hwmon, brcmfmac (#7651, #7652)
- Userspace: Hyprland omarchy-pkgs#6340 (0.57.2-28, 0 ABI changes) and ane-apps#1

2026-12-22

Nothing matches. Try another word or pick All.

Showing 80 of 80

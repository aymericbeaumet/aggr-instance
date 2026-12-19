---
title: Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook
link: https://weirdware.io/aurora/cyberpunk-performance.html
source: hnrss-org
published: 2026-12-19T01:31:44Z
updated: 2026-12-19T01:31:44Z
first_seen: 2026-12-19T08:29:15.049705392Z
authors:
- cwaffles
content: extracted
html: 2026-12-19-cyberpunk-2077-playable-at-70fps-on-linux-on-m5-max-macbook.html
html_truncated: true
---

## Linux vs. macOS

Average FPS Frame time

Best warm runs on the same 16-inch MacBook Pro, all on game version 2.51.

Linux · Borealis macOS · Metal Frames per second · higher is better Mean milliseconds per frame · lower is better

T1

**Low** 1920 × 1200 · Native

**Linux 138.49**

**macOS 162.56**

Linux as a share of macOS 85.2%−24.07 FPS

T2

**High** 2560 × 1600 · Native

**Linux 70.65**

**macOS 73.13**

Linux as a share of macOS 96.6%−2.48 FPS

T3

**High + RT Ultra** 1920 × 1200 · Native

**Linux 39.24**

**macOS 42.11**

Linux as a share of macOS 93.2%−2.87 FPS

T4

**High · Upscaled** 2560 × 1600 · Quality

**Linux 94.32**

**macOS 105.28**

Linux as a share of macOS 89.6%−10.96 FPS

T1

**Low** 1920 × 1200 · Native

**Linux 7.22**

**macOS 6.15**

Linux as a share of macOS 117.4%+1.07 ms

T2

**High** 2560 × 1600 · Native

**Linux 14.15**

**macOS 13.67**

Linux as a share of macOS 103.5%+0.48 ms

T3

**High + RT Ultra** 1920 × 1200 · Native

**Linux 25.48**

**macOS 23.75**

Linux as a share of macOS 107.3%+1.74 ms

T4

**High · Upscaled** 2560 × 1600 · Quality

**Linux 10.60**

**macOS 9.50**

Linux as a share of macOS 111.6%+1.10 ms

**Ray tracing.** T3 averaged 39.24 FPS on Linux and 42.11 FPS on macOS. Both used native resolution with Ultra lighting, ray-traced reflections and shadows from the sun and local lights.

**Upscaling.** T4 compares FSR 2.1 Quality on Linux with MetalFX Quality on macOS. Both target the same output size, but use different reconstruction methods.

Run details and settings

Each row uses the fastest qualifying warm run for that tier on each platform. T2 uses the experimental build described below. The percentage is the Linux value divided by the macOS value. Mean frame time is 1,000 divided by average FPS. The built-in benchmark ran fullscreen on AC with VSync, dynamic resolution, frame generation, HDR and path tracing disabled.

| Tier | Linux build                                                                                   | Linux p99 | Metal p99 | Metal frames |
| ---- | --------------------------------------------------------------------------------------------- | --------- | --------- | ------------ |
| T1   | Dec 14 · Low                                                                                  | 9.23 ms   | 8.44 ms   | 10,445       |
| T2   | Dec 17 · [experimental build](https://weirdware.io/aurora/cyberpunk-performance.html#pacing) | 17.89 ms  | 19.44 ms  | 4,699        |
| T3   | Dec 14 · `03b5307b`                                                                           | —         | 33.27 ms  | 2,705        |
| T4   | Dec 14 · Quality                                                                              | 13.60 ms  | 16.15 ms  | 6,764        |

The Dec 14 Linux runs used 8-bit direct scanout. The Linux T3 record lacks a p99 measurement. The Dec 17 macOS 27.2 scores came from unprofiled launches. T2 measured 73.03 and 73.13 FPS on two warm launches. Dec 17 percentiles use all frames at sorted index floor(0.99 × N), starting at zero. Dec 14 percentiles used interpolation after dropping frame zero.

In T3, Linux started with all 52 ray tracing pipelines cached and rendered 2,520 frames at 33.00–47.07 FPS. The Mac rendered 2,705 frames in 64.23 seconds at 35.75–48.65 FPS with MetalFX off. Performance measurements alone cannot establish visual parity.

T2   /   Compiler test

## Frame pacing at 70.60 FPS

[Mesa #2945](https://github.com/aurora-silicon/mesa/pull/2945) lets two branches of a shader share one lighting loop. That cut linked fragment code by **2.29%** in replay. In the game, both builds averaged 70.60 FPS. The patched run had fewer large frame-time changes and a slightly higher 1% low, but a slightly worse p99. One warm run per build is too little to establish a pacing improvement.

### Warm benchmark

2560 × 1600 · High · native TAA

| Metric         | Control  | Patched  |
| -------------- | -------- | -------- |
| Average FPS    | 70.6028  | 70.6012  |
| 1% low FPS     | 52.19    | 52.68    |
| p99 frame time | 17.82 ms | 17.91 ms |
| Worst frame    | 59.37 ms | 58.45 ms |
| Frames         | 4,536    | 4,535    |

### Changes between consecutive frames

Count above each threshold · fewer is better

Control Patched

\>0.5 ms 194 → **165**

\>1 ms 91 → **70**

\>2 ms 48 → **30**

The 95th percentile of the absolute change in frame time fell from 0.46 ms to **0.42 ms**. Each row uses a 0–200 scale.

**The 70.65 FPS result in T2.** An earlier experimental build on daily29 scored 70.52, 70.55, 70.33, 70.65 and 70.47 FPS across five warm runs. The mean was 70.50 FPS. The comparison here uses the final patch and its own control.

Shader size, test builds and frame-time method

Only one branch executes per pixel. Sharing the loop reduces the amount of code stored without changing how often a pixel runs the loop. Offline replay reduced linked fragment code by **2.29%** across 941 records, from 3,553,474 to 3,472,242 bytes. In a separate M5 Max replay, 77 fragment variants changed. Their loop count fell from 154 to 77 and their native instruction count fell from 232,409 to 186,007, with zero spills.

The control (`0f398f3a3653`) and patch (`a49f168e3905`) used the same daily29 kernel boot, FEX and vkd3d-proton, with separate prewarmed caches and 120 Hz direct scanout with VRR. An earlier development build ran between them. Both matched on all 1,601 Vulkan CTS cases, with 1,468 passes and 133 unsupported.

The 1% low is 1,000 divided by the mean duration in milliseconds of the slowest 46 frames. Each threshold counts absolute differences between consecutive game frame durations. A change above 2 ms counts in all three rows. These are game timings, independent of when the panel displays each frame.

## Benchmark archive

01Benchmark timeline

Each track follows one preset. The first T2 entry measures the original software in retrospect. Arrows within a milestone compare builds tested in the same experiment.

### 4K High · FSR2 Balanced

November 18–19

1. Nov 18 · 01:24

   **First verified 4K Balanced pass**

   Stock ARM64EC on ewb233 with the arm-baseline Mesa driver. Three later passes on this stack averaged 14.67 FPS.

   15.95 FPS
2. 01:31–01:50

   **GPU completion dependencies**

   Two runs per kernel. The driver moved dependency waits off the host.

   18.00 → 22.57 FPS
3. 15:31–15:41

   **Early stack retested against the integrated build**

   Three completed runs per stack. The patched build ran first, then the earlier ARM64EC build. This retest establishes the 4K baseline.

   14.67 → 25.61 FPS
4. 18:16–18:21

   **Reviewed Mesa bounds and descriptor changes**

   Two full runs per build. The combined driver saved 1.11 and 1.55 ms per frame in the two pairs.

   25.84 → 26.76 FPS
5. Nov 19 · 19:29

   **4K Balanced on the fastest measured native T2 stack**

   One full pass on ewb252 with the 64-byte uniform-buffer change, using the original 4K preset and private 4K display. The game reported 28.83 FPS minimum and 35.88 ms p99. Average FPS rose by 6.42 from the earlier 26.76 result across sessions. [4K run and frame times](https://weirdware.io/aurora/cp2077-4k-balanced-ubo64-2026-11-19/results.md).

   33.18 FPS

### T2 · 2560×1600 High, native TAA

November 18 – December 14

1.  Retest · Nov 19, 19:24

    **Original 4K stack at native T2**

    Kernel ewb233, arm-baseline Mesa and stock ARM64EC Proton. One completed pass gave 15.40 FPS minimum and 66.75 ms p99. [Baseline report](https://weirdware.io/aurora/cp2077-t2-historical-ewb233-2026-11-19/result/summary.json).

    17.22 FPS
2.  Nov 18 · 20:52

    **First published native T2 pass**

    First native T2 pass published during development. The original stack was measured later at the same preset.

    25.63 FPS
3.  21:15 → 22:29

    **Kernel and Mesa changes take T2 past 30**

    Cool first passes. The ewb234 control scored 26.02, the ewb250 compression build scored 30.67, and the depth-copy build scored 31.33. Its repeat scored 31.35.

    26.02 → 31.33 FPS
4.  Nov 19 · 10:36–10:48

    **Four Mesa changes tested together**

    Removing and restoring #460, #461, #466 and #468 isolated their combined contribution. All four game pairs favored the reviewed daily build.

    29.99 → 31.33 FPS
5.  12:10–12:15

    **Reviewed texture-result allocation on shared record addresses**

    Two runs per build with fixed fans. The final #525 + #526 combination scored 32.35 and 32.21 FPS.

    32.13 → 32.28 FPS
6.  Nov 19 · 14:39–14:41

    **Native macOS reference**

    Two Metal runs on macOS 27.2 scored 70.05 and 70.63 FPS at the same native High preset. Upscaling, dynamic resolution, frame generation, ray tracing and VSync were off.

    70.34 FPS
7.  Nov 19 · 18:22–18:28

    **Share uniform-buffer bounds checks**

    On the integrated stack, the changed driver scored 34.73 and 35.00 FPS. Mean run-level p99 fell from 37.12 to 35.15 ms. [Integrated T2 runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/native-metal/uniform-loads/t2.csv).

    32.54 → 34.87 FPS
8.  19:11–19:16

    **Repeat on the public Mesa base**

    Both builds included #450 to launch the game. Adding #556 gained 3.78 FPS over that control across four runs. [Public-base T2 runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/native-metal/uniform-loads/public-pr-t2.csv).

    28.85 → 32.63 FPS
9.  Nov 20 · 00:03–01:22

    **System-level cache after display takeover**

    Enabling the T6050 system cache controller once native display takeover completes ([Linux #2538](https://github.com/aurora-silicon/linux/pull/2538)–[#2540](https://github.com/aurora-silicon/linux/pull/2540)) lifted the same Mesa build from 35.67 to 37.21 FPS in the reverse ewb252/ewb256 pair (37.31 FPS first pass; 37.22–37.80 FPS on the public handoff stack ewb258).

    35.67 → 37.21 FPS
10. 02:33–02:56

    **Cross-engine timestamp overlap and two render pairs**

    Overlapping cross-engine work after timestamped producers ([Linux #2552](https://github.com/aurora-silicon/linux/pull/2552), ewb259: 38.38 FPS) and enabling two render pairs per queue on G17C ([Linux #2553](https://github.com/aurora-silicon/linux/pull/2553), ewb260: 38.94 and 38.79 FPS; later paired control 39.39 FPS, p99 31.43 ms) kept the GPU busier on the same Mesa build.

    37.80 → 38.94 FPS
11. 04:56–05:14

    **Hardware bounds, disjoint queries and G17C soft faults**

    On ewb260, combining hardware texelFetch bounds ([Mesa #576](https://github.com/aurora-silicon/mesa/pull/576)), disjoint query-access elision ([Mesa #578](https://github.com/aurora-silicon/mesa/pull/578)), hardware indirect index bounds ([Mesa #579](https://github.com/aurora-silicon/mesa/pull/579)) and G17C soft-fault advertisement ([Linux #2551](https://github.com/aurora-silicon/linux/pull/2551)) scored 44.39 FPS (37.82 min, 53.71 max, 27.94 ms p99) against the paired ewb260 control at 39.39 FPS (+5.00 FPS).

    39.39 → 44.39 FPS
12. 05:34–07:13

    **192-register compute scheduling reaches 44.78 FPS**

    Adding experimental 192-register compute scheduling on top of the four-PR stack reached 44.78 FPS (37.60 min, 54.09 max, 27.83 ms p99; repeated at 44.78 FPS / 38.12 min / 27.89 ms p99 in the flatten-24 sweep). A non-robustness ceiling probe scored 44.93 FPS (+0.15 FPS), confirming most software bounds-check overhead is gone. GPU busy reached 95.7% at 1,620 MHz, with compute taking 19.65 ms/frame.

    44.78 FPS
13. 18:30–19:00

    **M5 compute root trimming and FEX ARM64EC tuning pass 47 FPS**

    On kernel ewb266 (schedutil, fixed fans, zero GPU faults), trimming M5 compute root descriptor uploads alongside cached Ioto arenas reached 47.31 FPS (−0.46 ms GPU idle). On the CPU side, FEX ARM64EC per-block spill-slot coloring (46.34 → 46.52 FPS, +0.18 FPS isolated), PR #17/#20, Apple APFLG + 8-GPR RA, and a fixed 128K L1 lookup cache (46.52 → 47.48 FPS, +0.95 FPS) removed per-hit clock and madvise overhead.

    46.34 → 47.48 FPS
14. 19:05–19:24

    **vkd3d stagger depth 10 and render submit thread reach 48.68 FPS**

    Widening the Borealis G17C staggered-submission ring from 2 to 10 chunks in flight lifted the same Mesa and FEX build from 46.67 to 48.59 FPS (+1.92 FPS; d6 47.87, d8 47.78, d10 48.59, d14 48.56; GPU busy 64.1% → 82.3%, idle 7.70 → 3.64 ms). Adding Borealis render submit threading (`HK_SUBMIT_THREAD=render`, depth 2) reached 48.68 FPS (41.42 min, 59.42 max, 25.6 ms p99) — 69.2% of native macOS.

    46.67 → 48.68 FPS
15. 19:28–20:11

    **M5 non-serializing CDM timestamps and 80 FPS GPU ceiling probe**

    Adding M5 non-serializing CDM timestamp waits (plus Mesa #564 and #573) won the Wave 27 Mesa sweep at 48.01 FPS (41.02 min, 58.38 max, GPU busy 73.8% / 15.38 ms). In the same sweep, omitting vkd3d's per-submit host-read barrier dropped GPU busy by 4.12 ms/frame (16.57 → 12.45 ms, an ~80 FPS GPU ceiling) while average FPS stayed flat at 47.89 FPS (8.43 ms GPU idle), showing the remaining gap to macOS is now primarily CPU-bound.

    48.01 FPS
16. Nov 29–30 · overnight

    **Public branches retested; back-to-back timestamps get their own carrier**

    The November 20 results used lab builds with kernel and FEX changes that were not merged. On the public branches (kernel ewb342, Mesa aurora-wip `5e89c89ce5d`, shipped Proton) the same benchmark measured 45.70 FPS. Mesa #1368 stops back-to-back timestamp queries from holding the compute queue behind a pending stamp and scored 48.10 FPS. Merged November 30 with #1367.

    45.70 → 48.10 FPS
17. Nov 30 · 01:15

    **System-level cache found off for the GPU**

    The memory cache controller node was disabled in the running device tree, so the GPU had no system-level cache. One trial boot of the same kernel with only that node enabled cut random texture reads over 16–64 MB by 46% and lifted the benchmark by 3.3 FPS. The loader change that enables it, aura #549, merged the same day.

    48.10 → 51.38 FPS
18. 10:44–13:04

    **R16 storage images left uncompressed · Mesa #1425**

    Borealis compressed images that shaders also write. For one class, single-channel 16-bit images, that costs more than it saves: the reflection march point-samples a 640×400 image of that class up to 96 times per pixel. With the class left plain, three sessions gained 1.90 to 2.65 FPS; the driver built with the new default scored 51.37 against 49.27 FPS, with 110,791 conformance case runs unchanged. Turning all compression off lost 0.97 FPS. Filed as [Mesa #1425](https://github.com/aurora-silicon/mesa/pull/1425).

    49.87 → 51.72 FPS
19. 12:16–12:38

    **Cache on, R16 uncompressed, marker writes dropped: 55.05 FPS**

    One trial boot of the installed kernel with the cache-enabling loader, the public Mesa tip with the R16 switch, a vkd3d test build that keeps consecutive render-pass lists in one submission and drops the game's crash-marker writes, and a 200 ms GPU idle hold. Three passes: 55.08, 55.08 and 55.00 FPS against 51.83 for the same boot without the three switches. 78.3% of native macOS.

    51.83 → 55.05 FPS
20. Dec 1 · overnight

    **Default stack reaches 54.56 FPS; bounds-check merge & kernel switches hit 56.16 FPS**

    With aura #549 (32-plane SLC) and [Mesa #1425](https://github.com/aurora-silicon/mesa/pull/1425) (uncompressed R16 storage images) landed in the default stack, the desktop default measured 54.56 FPS (kb tip control 54.24 FPS across 3 passes), closing GPU idle to 0.63 ms/frame. Overnight trials added Borealis UBO/SSBO bounds-check merging (54.98 on ewb417, 55.20 on ewb424; −3.1% fog compute, 122,308 CTS cases unchanged), VB-rebind fast draws, marker drop and a 200 ms idle hold to reach 56.16 FPS (55.59 at default 2 ms idle). Diagnostic kernel ewb424 also isolated GPU fabric level 3 (+0.34 FPS) and ordered partial renders (+0.73 FPS).

    54.24 → 56.16 FPS
21. Dec 2 · 08:52–09:00

    **4+2-element UBO bounds sharing & dead texture-fence elimination on daily2**

    After fixing benchmark harness sysfs lookup bugs (`idle_off_delay_ms` glob and dynamic `agx_stats` card discovery), unified daily kernel `7.3.0-daily2+` with public Mesa tip `7ee5e7cd54f` and 200 ms idle hold measured 55.42 FPS. Stacking vkd3d [#32](https://github.com/aurora-silicon/aurora-steam-native/pull/32)/[#33](https://github.com/aurora-silicon/aurora-steam-native/pull/33)/[#36](https://github.com/aurora-silicon/aurora-steam-native/pull/36)/[#37](https://github.com/aurora-silicon/aurora-steam-native/pull/37) lifted that to 55.96 FPS (+0.54), and adding two new Borealis compiler passes — 4- and 2-element UBO record bounds sharing plus backward dead texture-fence elimination (removing 157 fence pairs across the capture) — reached 56.89 FPS (+0.92 FPS, min 47.80, p99 22.6 ms).

    55.42 → 56.89 FPS
22. Dec 2 · 09:09–09:32

    **Async compute, fabric 3 and ordered partial renders reach 59.04 FPS (58.80 mean)**

    A one-shot trial boot of `7.3.0-t2trial1+` (`daily2` + [Linux #3443](https://github.com/aurora-silicon/linux/pull/3443) direct lazy publication + runtime fabric/partial-render switches) unlocked separate graphics/compute/copy queues in vkd3d-proton, lifting compute engine busyness from 94% to 99% and moving FPS from 57.11 to 57.69 (+0.58). Enabling GPU fabric level 3 reached 58.23 FPS (+0.54), and adding ordered partial renders reached 58.54 FPS (1-pair sound mode) and 59.04 FPS (2-pair mode; max 73.48, p99 24.5 ms). A warm head-to-head A/B confirmed 54.95 → 58.57 FPS (+3.62 FPS / +6.60%, zero GPU faults, zero power clamps), for a two-pass mean of 58.80 FPS — 83.6% of native macOS. The full configuration is in the table above.

    54.95 → 58.80 FPS
23. Dec 2 · 20:46

    **Unified daily3 stack breaks 60 FPS (60.14 FPS · 85.5% of macOS)**

    Replacing the morning diagnostic switches with the reviewable PR stack — [Linux #3992](https://github.com/aurora-silicon/linux/pull/3992) (GPU fabric-3 CLPC), [#3991](https://github.com/aurora-silicon/linux/pull/3991) (two-pair ordered partial renders), [#3681](https://github.com/aurora-silicon/linux/pull/3681) (producer failure log & transitive publication pruning), and [#4020](https://github.com/aurora-silicon/linux/pull/4020) (lazy publication attachment) — plus portable Borealis carrying [Mesa #1556](https://github.com/aurora-silicon/mesa/pull/1556), [#1557](https://github.com/aurora-silicon/mesa/pull/1557), [#1561](https://github.com/aurora-silicon/mesa/pull/1561) (timestamp copy carriers), and [#1564](https://github.com/aurora-silicon/mesa/pull/1564) (loop-weighted M5 select/FMA constant promotion) alongside [Steam #39](https://github.com/aurora-silicon/aurora-steam-native/pull/39) reached **60.14 FPS** (min 47.78, max 77.74, p99 23.1 ms; V 2.18 / F 6.33 / C 17.00 ms, zero GPU faults, zero power clamps) on default kernel parameters. Promoted to the unified daily stack (`7.3.0-daily3+` + portable full Mesa) across M1, M4 and M5 Max.

    58.80 → 60.14 FPS
24. Dec 8 · 14:46

    **Unified daily9 stack reaches 62.82 FPS (89.3% of macOS)**

    Current Linux `main` (`3f14f8d067bd`) plus portable Borealis combining `aurora-wip` (`cfe9e407875a`, including merged [Mesa #2130](https://github.com/aurora-silicon/mesa/pull/2130)) with [Mesa #2144](https://github.com/aurora-silicon/mesa/pull/2144) and [Mesa #2154](https://github.com/aurora-silicon/mesa/pull/2154) reached **62.82 FPS** (min 53.91, max 75.17, p99 20.1 ms, 4,042 frames; V 2.08 / F 6.12 / C 16.40 ms, zero GPU faults, zero power clamps) on default kernel parameters — +0.51 FPS (+0.82%) over `aurora-wip` alone (62.30 FPS) and +2.68 FPS over `daily3`. Promoted to the unified daily stack (`7.3.0-daily9+` + portable full Mesa) across M1, M4 and M5 Max.

    60.14 → 62.82 FPS
25. Dec 8 · 22:45

    **Combined Borealis PRs #2204 + #2205 + #2215 break 64 FPS (64.15 mean, 64.23 peak · 91.2% of macOS)**

    On unified `7.3.0-daily11+` (default kernel parameters), combining three new Borealis PRs on `aurora-wip` (`07dabcf364e6`) — [Mesa #2204](https://github.com/aurora-silicon/mesa/pull/2204) (narrow color-attachment-only memory barriers to overlapping attachments + render-start USC invalidate elision on clean ordered M5 renders; +0.92 FPS isolated), [Mesa #2205](https://github.com/aurora-silicon/mesa/pull/2205) (depth load-as-clear from tracked uniform fills on M5; +0.55 FPS isolated; #2204+#2205 combined 63.63 FPS with 0 recorded pops), and [Mesa #2215](https://github.com/aurora-silicon/mesa/pull/2215) (dense-texture AGX3C compute remat occupancy tier lift and enclosing outer-loop sink, lifting SSR raymarch shaders 768→832 threads / 2:2→0:0 spills; +0.44 FPS warm / 63.73 cold / min +1.67 FPS isolated) — scored **64.23 FPS** cold (min 53.31, max 78.37, p99 21.5 ms; V 2.04 / F 5.99 / C 16.13 ms) and **64.07 FPS** warm (min 53.75, max 77.26, p99 22.8 ms; V 2.11 / F 6.04 / C 16.25 ms), a two-pass mean of **64.15 FPS** (+1.55 FPS / +2.48% over the 62.60 FPS `daily11` control, zero GPU faults, zero power clamps).

    62.82 → 64.15 FPS
26. Dec 8 · 23:31

    **5-PR Borealis stack (#2144 + #2154 + #2204 + #2205 + #2215) hits 64.96 FPS peak (64.51 mean · 91.7% of macOS)**

    Layering [Mesa #2144](https://github.com/aurora-silicon/mesa/pull/2144) and [Mesa #2154](https://github.com/aurora-silicon/mesa/pull/2154) onto the #2204/#2205/#2215 stack on `aurora-wip` (`469f330a3e5e`) cut replay fragment time by −1.06% (t=−7.4) with flat compute and lifted live T2 on `7.3.0-daily11+` to **64.96 FPS** cold (min 53.32, max 79.30, p99 21.4 ms; V 2.10 / F 5.95 / C 16.00 ms) and **64.06 FPS** warm (min 52.60, max 78.11, p99 20.1 ms; V 2.14 / F 6.01 / C 16.23 ms) — a two-pass mean of **64.51 FPS** (+0.36 FPS over the 3-PR stack, +1.91 FPS / +3.05% over the 62.60 FPS `daily11` control; 92.3% peak / 91.7% mean of native macOS, 100% locked P13, zero GPU faults).

    64.15 → 64.51 FPS
27. Dec 9 · 01:35–01:40

    **Borealis 5-PR + 8 local compiler/runtime commits break 65 FPS (65.09 peak, 64.68 mean · 92.0% of macOS)**

    Adding eight verified local Borealis commits onto the 5-PR stack on `7.3.0-daily11+` — compact masked texture/image dests, banked 2D gradients, and mixed uniform handles (−51% FS spills, +197 FS occupancy lifts), trivial identical-arm `cmpsel` fold, high-contiguous bitmask→`ubfe`/`ushr`, non-same-base device load order, 4× in-loop spill cap weight (0 loop CF drains), cross-branch repeated-expression hoisting, linear descriptor-pool bump allocator + freelist, and `AGX_CAP_CDM_PURE_SSBO_WEAK` on G17C (0 recorded pops) — broke 65 FPS on native T2 at **65.09 FPS** cold (min 55.61, max 80.51, p99 22.6 ms; V 2.05 / F 5.84 / C 15.70 ms) and **64.27 FPS** warm (min 50.81, max 83.34, p99 24.4 ms; V 2.09 / F 5.93 / C 16.05 ms), a two-pass mean of **64.68 FPS** (+2.08 FPS / +3.32% over the 62.60 FPS `daily11` control; **92.5%** peak / **92.0%** mean of native macOS, zero GPU faults, zero power clamps).

    64.51 → 64.68 FPS
28. Dec 9 · 02:15–02:19

    **Non-ordering G17 kernel trial + Borealis stack hits 65.00 FPS mean (65.21 peak, p99 19.2 ms · 92.4% of macOS)**

    Pairing the same Borealis driver with one-shot trial kernel `7.3.0-t2trial91+` (`aurora-silicon/linux` `main` plus SLC-gated cached M5 work nodes, inline-drained dependency barrier, inline doorbell coalescing, and M5 `idle_off_delay_ms` via Region C `idle_standby_us`; built with the `daily11` config and zero diagnostic knobs) passed recorded screen-capture verification with zero frame pops (`max_blocks=29`, 0 GPU faults) and lifted unrecorded native T2 to **65.21 FPS** (min 54.62, max 79.10, p99 **19.2 ms**, 4,190 frames; V 2.07 / F 5.95 / C 15.91 ms) and **64.78 FPS** (min 53.46, max 77.73, p99 **19.6 ms**, 4,162 frames; V 2.08 / F 6.04 / C 16.03 ms) — a two-pass mean of **65.00 FPS** (+0.32 FPS mean / +0.51 FPS warm / −3.0 to −4.8 ms p99 vs `daily11`; +2.40 FPS / +3.83% over the 62.60 FPS `daily11` control; **92.4%** mean / **92.7%** peak of native macOS, zero GPU faults, zero power clamps). A separate trial adding 3-channel compute fan-out and render-heavy decay hysteresis (`t2trial92`) was rejected after screen-recording verification caught single-frame rendering artifacts despite zero GPU faults.

    64.68 → 65.00 FPS
29. Dec 9 · 22:43–22:46

    **Latest Linux, Mesa, FEX, and vkd3d main + all 12 open Borealis PRs break 66 FPS (65.61 mean, 66.11 peak · 93.3% / 94.0% of macOS)**

    Updating all four layers to latest `main` / `aurora-wip` — trial kernel `7.3.0-t2trial95+` (Linux `main` `6cc50cce207a` + the 4 clean non-ordering G17 commits, zero diagnostic knobs), Borealis `aurora-wip` `c5519c9e0690` (including merged [#2144](https://github.com/aurora-silicon/mesa/pull/2144) and [#1581](https://github.com/aurora-silicon/mesa/pull/1581) GPU-ordered same-queue timeline waits) plus all twelve open spec-strict PRs ([#2154](https://github.com/aurora-silicon/mesa/pull/2154), [#2200](https://github.com/aurora-silicon/mesa/pull/2200), [#2205](https://github.com/aurora-silicon/mesa/pull/2205), [#2215](https://github.com/aurora-silicon/mesa/pull/2215), [#2240](https://github.com/aurora-silicon/mesa/pull/2240)–[#2245](https://github.com/aurora-silicon/mesa/pull/2245), and the split replacements [#2269](https://github.com/aurora-silicon/mesa/pull/2269) + [#2270](https://github.com/aurora-silicon/mesa/pull/2270)), FEX `main` `f6abfc287` (#81/#84/#86/#87/#88), and vkd3d-proton `bfdb811` with `aurora-steam-native` `main` `519f80d` ([#35](https://github.com/aurora-silicon/aurora-steam-native/pull/35), [#38](https://github.com/aurora-silicon/aurora-steam-native/pull/38), [#42](https://github.com/aurora-silicon/aurora-steam-native/pull/42), [#43](https://github.com/aurora-silicon/aurora-steam-native/pull/43)) + [#39](https://github.com/aurora-silicon/aurora-steam-native/pull/39) — broke 66 FPS on native T2 at **66.11 FPS** (min **57.90**, max 78.99, p99 **17.9 ms**, 4,269 frames; V 2.03 / F 5.92 / C 15.71 ms at 104% compute overlap) and **65.10 FPS** (min 54.79, max 77.84, p99 19.4 ms, 4,183 frames; V 2.03 / F 6.05 / C 16.01 ms at 104%), a two-pass mean of **65.61 FPS** (+0.61 FPS mean / +0.90 FPS peak / +3.28 FPS min / −1.3 ms best p99 over the 65.00 FPS WR; **93.3%** mean / **94.0%** peak of native macOS, 100% locked P13, zero GPU faults, zero power clamps). A recorded screen-capture pass verified zero frame pops across 3,634 distinct frames (highest isolated frames `blocks=12, rmax=69` and `blocks=13, rmax=104`, well below the `blocks>=30, rmax>=90` pop threshold).

    65.00 → 65.61 FPS
30. Dec 10 · 03:20

    **Wave-1 Borealis stack reaches 66.21 FPS strictly warm-to-warm (+1.29 FPS vs warm daily12 · 94.1% of macOS)**

    Frame-anatomy and host `perf` profiling on unified `daily12` identified four independent wins stacked cleanly onto `daily12`: (1) routing pure empty cross-queue waits onto a dedicated `queue->drm.empty_wait_syncobj` so `q=2` stops gluing its own timestamp-writing submits onto external waits (eliminating three 129 µs host-wait bubbles per frame and restoring `asahi_g17_scope` cumulative chaining), (2) guarding M5 non-spilling fragment load hoisting when it drops occupancy below 832 threads (rescuing `G05`/`G06` shaders 704→896T and 640→832T), (3) bounds-check-free fog-main loop versioning + modular CSE offsets (zero bounds checks across all three hot fog loops at 704T/0 spills, 622/622 compute robustness CTS pass), and (4) [Mesa #2216](https://github.com/aurora-silicon/mesa/pull/2216) bit-exact `fmulz`/min/max folds. On a strictly warm-to-warm paired A/B on `7.3.0-daily12+` (both shader caches pre-warmed, 99 s run duration), Wave-1 lifted native T2 from **64.92 FPS** warm control to **66.21 FPS** (**+1.29 FPS / +1.99%**, min **54.45**, max **79.91**, V 2.15 / F 5.95 / C 16.17 ms at 107% compute overlap, **94.1%** of native macOS, zero GPU faults, zero power clamps). Verified with 289/289 host Asahi tests, 1,700+ multi-queue/timeline/robustness CTS cases (0 regressions), and recorded `detect3.py` screen capture confirming **0 frame pops** during benchmark gameplay. (Note: cold-cache runs at ~143 s show a ~1.5 FPS quintile-1 cache-warm skew—hitting 67.76 FPS cold—so all Dec 10+ measurements compare strictly warm-to-warm.)

    64.92 → 66.21 FPS
31. Dec 10 · 07:55–08:00

    **Wave-3 Borealis stack reaches 66.82 FPS (10-bit EDID) and 67.60 FPS (8-bit sRGB) strictly warm-to-warm · 95.0% / 96.1% of macOS**

    Layering Wave-2 and Wave-3 compiler/runtime wins onto Wave-1 on `7.3.0-daily12+` — (1) `agx_ilp_schedule()` compute sample-hoist fallback ladder `{6,4,3,2}` + M5 late loop `FCMPSEL` const promo (lifting `G12_MAIN_AO` `56921c0d` 1→3 in-flight gathers; isolated replay `C −0.229 ms / −1.35%`, warm CP2077 `+0.47 FPS`), (2) M5 FS chained bindless `device_load → texture_sample` batching (isolated replay `F −0.051 ms / −0.60%`, 444/444 CTS pass), (3) four-commit vertex-stage overhaul (dynamic-base 3×4 bone-matrix `vec4` cluster versioning across 91 VS shaders, VBO `normflt` zero-select + dynamic stride sharing, pressure-neutral per-chain LICM, and M5 VS occupancy-aware hoist ladder; corpus avg VS GPRs `127.3→98.1`, avg threads `+15.2%`, `75→0` spilling VS, 70,632/70,632 robustness CTS pass; isolated replay `V −5.62% / −0.140 ms`, `C −1.14% / −0.195 ms`, `sum −1.34% / −0.374 ms`), and (4) opt-in `HK_WSI_PREFER_LINEAR` — lifted strictly warm-to-warm native T2 on the default 10-bit EDID desktop from **65.07 FPS** warm `daily12` control to **66.82 FPS** (**+1.75 FPS / +2.69%**, min **56.63**, max **82.15**, p99 **18.8 ms**, 4,300 frames; V 2.02 / F 6.06 / C 15.97 ms at 107% overlap — **95.0%** of native macOS). Switching Hyprland `eDP-1` to 8-bit sRGB with `HK_WSI_PREFER_LINEAR=1` (bypassing the compositor's 10-bit EDID color-management LUT pass while still compositing 2560×1600 onto the 3456×2234 panel) scored **67.65** and **67.55 FPS** back-to-back warm (**67.60 FPS** mean, **+2.53 FPS / +3.89%** vs warm `daily12`, min 55.87–56.32, max 82.11–82.25, p99 **18.4–19.0 ms**, 4,346 / 4,340 frames; V 2.03 / F 5.97–6.00 / C 15.79–15.84 ms, zero GPU faults — **96.1%** of native macOS).

    65.07 → 67.60 FPS
32. Dec 10 · 09:22–09:26

    **Wave-4 Borealis stack reaches 67.35 FPS (67.49 FPS linear) on default 10-bit EDID desktop (+2.42 FPS vs warm daily12 · 95.7% / 96.0% of macOS)**

    Layering three reviewed M5 texture-MLP and `device_load`-MLP compiler extensions onto Wave-3 — (1) per-block step-cap M5 FS hoisting up to 16 samples + non-aliasing load loops, (2) M5 compute 2–3-sample hoisting + mixed load+sample fallback ladder, and (3) sub-peak compute and spilling-FS loop `device_load` batching (632 corpus shaders improved, +444 blocks `tex_maxIF` UP, +1,142 blocks `devL_maxIF` UP, +67 occupancy lifts, 0 CS drops; isolated replay `F −0.67%`, `C −0.76%`, `sum −0.67% / −0.187 ms`; 5,657 cache-off CTS cases 0 diffs; 289/289 host Asahi tests) — lifted strictly warm-to-warm native T2 on the default 10-bit EDID desktop from **64.93 FPS** paired warm `daily12` control to **67.35 FPS** (**+2.42 FPS / +3.72%**, min **56.10**, max **81.54**, p99 **18.6 ms**, 4,327 frames; V 2.03 / F 6.00 / C 15.81 ms at 106% overlap — **95.7%** of native macOS; cold warmup reached 69.58 FPS / 17.3 ms p99). Adding `HK_WSI_PREFER_LINEAR=1` on the same default 10-bit EDID desktop scored **67.49 FPS** (**+0.39 FPS** over adjacent compressed pass, min **57.18**, max 81.24, p99 **18.4 ms**, zero GPU faults — **96.0%** of native macOS).

    64.93 → 67.49 FPS
33. Dec 10 · 10:58–11:00

    **Wave-5 Borealis stack reaches 67.49 FPS on untouched default 10-bit EDID desktop (+2.50 FPS vs warm daily12 · 96.0% of macOS)**

    Adding two reviewed compute improvements onto Wave-4 — (1) extending dynamic-base robust buffer cluster versioning to `MESA_SHADER_COMPUTE` (23,304/23,304 cache-off robustness CTS pass, `-348 device_load`, `-509 icmpsel`) and (2) batching chained bindless `device_load → texture_load` fetches in low-pressure non-loop blocks of `sampled_cap`-limited M5 compute shaders (`+192 tex_maxIF`, `a7731acb`/`6ec299a1` `2→7`, `0e914d16` `2→12`, `239f823c` `2→9`, 0 occupancy drops, 472/472 host Asahi tests; isolated replay `C −0.51%`, palindromic warm ABBA `+0.24 FPS`) — lifted strictly warm-to-warm native T2 on the untouched default 10-bit EDID desktop (zero env overrides) from **64.99 FPS** paired warm `daily12` control to **67.49 FPS** (**+2.50 FPS / +3.85%**, min **57.29 (+3.74 FPS)**, max 81.03, p99 **18.5 ms (−0.9 ms)**, 4,336 frames; V **2.01** / F **5.99** / C **15.79 ms** at 107% overlap — **96.0%** of native macOS, zero GPU faults; 67.50 FPS with `HK_WSI_PREFER_LINEAR=1`).

    64.99 → 67.49 FPS
34. Dec 10 · 13:32–13:37

    **Wave-6 Borealis stack breaks 68 FPS warm-to-warm: 67.68 FPS (10-bit EDID) & 68.05 FPS (8-bit sRGB) · 96.2% / 96.7% of macOS**

    Adding three reviewed, spec-strict improvements onto Wave-5 on `7.3.0-daily12+` — (1) host-zero elision of idle leading-prefix `VK_QUERY_TYPE_TIMESTAMP` `LIBAGX_RESET_QUERY_1` command buffers via per-range in-flight GPU query access tracking and device-internal GPU signal provenance (cutting live CP2077 `pre=119` resets **80.2% → 0.0%**; isolated warm ABBA **+0.57 FPS** over Wave-5; **19,204/19,204** timestamp + query-pool CTS pass, `detect3.py` **0 pops**), (2) raising the M5 compute sample-fallback ladder cap to `load_budget − 4` on TIGHT/LOOSE sampled tiers (lifting `G12` SSAO `56921c0d` 1→2 in-flight gathers with 0 spills), and (3) rejecting in-loop RA spills on DENSE/TIGHT sampled caps (eliminating `-252 spills / -295 fills / -790 B scratch` across `tile-0..8`) plus sub-peak non-loop 2–3 `device_load` batching (472/472 host Asahi tests, 2,169/2,169 CTS pass) — lifted strictly warm-to-warm native T2 on the untouched default 10-bit EDID desktop from **65.36 FPS** same-session warm `daily12` control (24-run warm mean 64.94 FPS) to **67.68 FPS** (**+2.32 FPS / +3.54%** vs same-session control, min **56.36**, max **82.68**, p99 **18.4 ms**, 4,349 frames; V 2.06 / F 6.16 / C 15.53 ms at 105% overlap — **96.2%** of native macOS; **67.71 FPS** / min **57.22** / C **15.37 ms** with `VKD3D_CONFIG=...,readback_no_bda`). Switching Hyprland `eDP-1` to 8-bit sRGB with `HK_WSI_PREFER_LINEAR=1` broke 68 FPS strictly warm at **68.05 FPS** (**+2.69 FPS** vs same-session `daily12`, min **57.05**, max **82.22**, p99 **18.4 ms**, 4,371 frames; V 2.05 / F 6.13 / C 15.42 ms at 105% overlap — **96.7%** of native macOS, zero GPU faults, zero power clamps).

    65.36 → 68.05 FPS
35. Dec 10 · 15:12

    **AGX3C bindless array/cube slot-6 scoreboard fix eliminates 1-frame pop ([Mesa #2377](https://github.com/aurora-silicon/mesa/pull/2377))**

    Root-caused intermittent 1-frame black-rectangle/shadow pops to `agx3_emit_texture_sample()` staging coordinates/face operands on fixed scoreboard slot 6 for M5 register-descriptor `2D_ARRAY`, `CUBE`, and `CUBE_ARRAY` samples without declaring slot 6 in `e->transient_slots`. Marking `1u << 5` transient (zero extra wait when slot 6 is idle) cut offline 5,951-shader corpus live-slot-6 hazards from `36` (baseline) / `182` (with deeper texture batching) to **0** and verified clean on `J716c` (Wave-6 + #2377: **0 pops** visually and via `detect3.py`, **67.39 FPS** strictly warm on untouched 10-bit EDID, min 55.05, max 83.06, V 2.06 / F 6.11 / C 15.84 ms, 0 GPU faults).

    65.36 → 67.39 FPS
36. Dec 10 · 16:26–16:47

    **Unified `daily13` promoted across M1, M4, and M5 Max with 9 filed PRs ([#2377](https://github.com/aurora-silicon/mesa/pull/2377)–[#2385](https://github.com/aurora-silicon/mesa/pull/2385))**

    Rebased nine reviewed Borealis/AGX PRs ([#2377](https://github.com/aurora-silicon/mesa/pull/2377) slot-6 transient fix, [#2378](https://github.com/aurora-silicon/mesa/pull/2378) `empty_wait_syncobj`, [#2379](https://github.com/aurora-silicon/mesa/pull/2379) host-zero timestamp query resets, [#2380](https://github.com/aurora-silicon/mesa/pull/2380) bounded aligned-UBO loop versioning, [#2381](https://github.com/aurora-silicon/mesa/pull/2381) VS/CS dynamic-base buffer cluster versioning, [#2382](https://github.com/aurora-silicon/mesa/pull/2382) packed VBO zero-selects, [#2383](https://github.com/aurora-silicon/mesa/pull/2383) pressure-neutral LICM, [#2384](https://github.com/aurora-silicon/mesa/pull/2384) M5 FS hoist guard + VS retry ladder, [#2385](https://github.com/aurora-silicon/mesa/pull/2385) opt-in `HK_WSI_PREFER_LINEAR`; holding the 8-commit ILP batching stack) onto latest `aurora-wip` (`27.0.0-devel`, 6 prior daily12 PRs now merged) + 6 still-open daily12 PRs and latest Linux `main` + 4 G17 commits (`7.3.0-daily13+`; 476/476 host Asahi tests pass, `dEQP-VK.api.smoke` 6/6 across M1/M4/M5). On untouched 10-bit EDID, promoted `daily13` scored **66.38 FPS** strictly warm (`t=97 s`, min 55.30, max 79.88, p99 19.0 ms, V 2.20 / F 6.22 / C 16.10 ms — **94.4%** of macOS, **+1.44 FPS** over the 24-run `daily12` warm mean of 64.94 FPS) and **68.77 FPS** on its cold first-launch pass (`t=149 s`, min 60.35, max 80.94, p99 17.4 ms, V 2.04 / F 5.93 / C 15.31 ms, 0 GPU faults).

    64.94 → 66.38 FPS
37. Dec 11 · 15:58

    **Native macOS Metal re-measured with maxed fans (73.78 FPS warm)**

    Re-measured native macOS 27.2 (`26B123`) Metal T2 in AC High Power mode with both fans held near maximum RPM to match Linux benchmark cooling: **73.78 FPS** warm (min **61.32**, p99 **16.86 ms**, 4,740 frames; Q1–Q4 15.48 / 13.06 / 12.76 / 13.24 ms; 74.53 FPS cold), establishing the fan-matched native target alongside the Nov 19 auto-fan mean (70.34 FPS). The paired Dec 11 `daily14` Linux warm reference measured **67.33 FPS** (p99 19.0 ms).

    73.78 FPS
38. Dec 11–12

    **`drm_aurora` Rust GPU rewrite promoted across M4 and M5 Max (`daily15`–`daily17` · 67.45 FPS)**

    Switched unified dailies on M4 and M5 Max from legacy `aurora` to the `drm_aurora` Rust GPU driver rewrite (keeping `aurora` on M1 in the same unified kernel) alongside portable full Mesa and `BRL_PRELINK=fragment,unusedr8`. Promoted `daily17` verified 1,917/1,917 supported CTS cases (0 failures) and established a **67.45 FPS** untouched 10-bit EDID reference.

    66.38 → 67.45 FPS
39. Dec 13 · 10:45–11:23

    **Unified `daily18` & `daily19` reach 67.96 FPS strictly warm (`new=0`)**

    Landed [Linux #5740](https://github.com/aurora-silicon/linux/pull/5740) (24 MiB M5 render tiler heap) and [Linux #6053](https://github.com/aurora-silicon/linux/pull/6053) (host-TS decoupling, sibling burst spreading, exact compute prefixes, proactive M5 TVB promotion) plus Borealis [#2174](https://github.com/aurora-silicon/mesa/pull/2174), [#2475](https://github.com/aurora-silicon/mesa/pull/2475), [#2476](https://github.com/aurora-silicon/mesa/pull/2476), [#2604](https://github.com/aurora-silicon/mesa/pull/2604)–[#2609](https://github.com/aurora-silicon/mesa/pull/2609) in `daily18` (**67.80 FPS**, min 56.66, p99 18.5 ms, 4,355 frames), then added [#2380](https://github.com/aurora-silicon/mesa/pull/2380) (bounded aligned-UBO loop versioning), [#2154](https://github.com/aurora-silicon/mesa/pull/2154) (M5 falu narrow), and [#2631](https://github.com/aurora-silicon/mesa/pull/2631) (soft-fault clone cap) in `daily19`, scoring **67.96 FPS** strictly warm (`new=0`, min **57.37**, max **82.26**, p99 **18.7 ms**, 4,365 frames, 0 GPU faults).

    67.45 → 67.96 FPS
40. Dec 13 · 19:54–19:58

    **Unified `daily20` breaks 68.7 FPS on untouched 10-bit EDID (68.73 FPS back-to-back)**

    Combined M5 same-pair TA overlap ([Linux #6094](https://github.com/aurora-silicon/linux/pull/6094), class-1 3D self-parent) with Borealis narrow VDM vertex barriers ([Mesa #2646](https://github.com/aurora-silicon/mesa/pull/2646), merged) and `HK_SYNC_XFER_MEM` transfer-memory provenance ([Mesa #2651](https://github.com/aurora-silicon/mesa/pull/2651)) — overlapping G06 `i4` tiling under `i3` fragment work on 69.2% of frames (`p50 −40.8 µs`) — alongside Apple Silicon laptop trackpad palm rejection ([Linux #6060](https://github.com/aurora-silicon/linux/pull/6060) + daily `libinput 1.32.0-2.4` from [alarm-aurora #692](https://github.com/aurora-silicon/alarm-aurora/pull/692)). Promoted as unified `7.3.0-daily20+` across M1 (1,838 CTS pass), M4 (1,902 pass), and M5 Max (1,917 pass, 0 fail, plus 5,500 sync/copy CTS pass, 0 GPU faults), scoring **68.73 FPS** on both passes (pass 1: min **57.54**, max **82.65**, p99 **18.4 ms**, 4,415 frames; pass 2: min **57.83**, max **83.68**, p99 **18.3 ms**, 4,416 frames; **+0.77 FPS** over `daily19`; **93.2%** of Dec 11 maxed-fan macOS / **97.7%** of Nov 19 auto-fan macOS).

    67.96 → 68.73 FPS
41. Dec 13 · 20:26–20:30

    **Super-core dispatcher topology reaches 68.89 FPS (4.00× original Linux · 93.4% maxed-fan / 97.9% auto-fan macOS)**

    Updating `WINE_CPU_TOPOLOGY=8:12,13,0,1,2,3,4,5` so `redDispatcher` workers can run on two 4.61 GHz super-cores (CPUs 12–13) rather than locking all 8 workers exclusively to 4.38 GHz cores 0–7 lifted `daily20` from **68.66 FPS** same-session `0–7` control (min 56.66, max 83.22, p99 18.7 ms, 4,410 frames) to **68.89 FPS** (**+0.24 FPS avg**, min **57.98 (+1.32 FPS)**, max **83.18**, p99 **18.2 ms (−0.5 ms)**, 4,425 frames, 0 GPU faults, 0 power clamps) — **+51.67 FPS (+300.1%, 4.00×)** over the original 17.22 FPS Linux baseline on the untouched 10-bit EDID desktop.

    68.66 → 68.89 FPS
42. Dec 14 · 00:00–07:25

    **Dec 14 PR stack breaks 70 FPS on native T2: 70.04 FPS (10-bit EDID) & 70.37 FPS (DCP 8-bit DS · 95.4% maxed-fan macOS)**

    Recovering the +49–54 µs `Present→Query` idle gap in `drm_aurora` ([Linux #6184](https://github.com/aurora-silicon/linux/pull/6184): FW-cached M5 compute queue configs, CPU-capacity wait-hint/uclamp, and 1-shot backlog signal-during-arm retry; `T2 med 113.4 µs` vs 169.6 µs, 277/277 `aurora_gpu` KUnit pass) and combining Borealis live-width compute load scheduling ([#2722](https://github.com/aurora-silicon/mesa/pull/2722), lifting `VolFog` and sister `61ce03f6` 704→832 threads), per-layer/per-mip attachment footprints ([#2717](https://github.com/aurora-silicon/mesa/pull/2717)), G17C mipmapped `B10G11R11` 2D-array storage compression ([#2718](https://github.com/aurora-silicon/mesa/pull/2718)), non-spilling M5 FS/VS RA-capped hoist tiers ([#2723](https://github.com/aurora-silicon/mesa/pull/2723), 56 FS + 209 VS occupancy lifts), dense compute texture scheduling ([#2724](https://github.com/aurora-silicon/mesa/pull/2724)), AGX3C inner-loop opts ([#2725](https://github.com/aurora-silicon/mesa/pull/2725), [#2726](https://github.com/aurora-silicon/mesa/pull/2726)), and Wayland `linear_scanout_fallback` ([#2719](https://github.com/aurora-silicon/mesa/pull/2719)) broke 70 FPS on untouched 10-bit EDID at **70.04 FPS** (4,500 frames, p99 17.9 ms) and reached **70.37 FPS** with Apple DCP 8-bit direct scanout (`directScanoutTo != 0`, Q1–Q4 **16.21 / 13.30 / 13.31 / 14.04 ms**, Q2/Q3 ≈ 75.2 FPS; single-SHA `03b5307b` confirmed **70.01–70.03 FPS**, max 86.08, 0 GPU faults) — **4.09×** original Linux and **95.4%** of Dec 11 maxed-fan macOS (surpassing Nov 19 auto-fan macOS 70.34 FPS). Verified across **16,000 Vulkan CTS cases** on M1, M4, and M5 Max (10,206 PASS, 0 FAIL, 0 diffs, 0 GPU errors).

    68.73 → 70.37 FPS
43. 2026-12-17

    **Mainline `daily28+` hits 70.53 FPS (95.6% macOS) · M5 Gen10 `INTERCHANGE` scanout (#2943) & AGX3C compiler PRs (#2938–#2941)**

    With all four Dec 14 kernel PRs ([#6063](https://github.com/aurora-silicon/linux/pull/6063)/[#6077](https://github.com/aurora-silicon/linux/pull/6077)/[#6135](https://github.com/aurora-silicon/linux/pull/6135)/[#6184](https://github.com/aurora-silicon/linux/pull/6184)) and 8 of 11 Mesa PRs merged, promoted `7.3.0-daily28+` with mainline `aurora-wip` (ICD sha `a74bf3d3`, `new=8`) reached **70.53 FPS** (min 59.83, max 85.42, p99 17.99 ms, 4,531 frames, Q1–Q4 **15.95 / 13.46 / 13.37 / 13.93 ms**) in DCP `2560×1600@120` 8-bit direct scanout — **95.6%** of Dec 11 maxed-fan macOS (73.78 FPS) and **4.10×** original Linux. Untouched 10-bit composited `aurora-wip` measured **69.36 FPS** (down from Dec 14's 70.04 FPS because [#2673](https://github.com/aurora-silicon/mesa/pull/2673), [#2723](https://github.com/aurora-silicon/mesa/pull/2723), and [#2725](https://github.com/aurora-silicon/mesa/pull/2725) were closed unmerged and [#2827](https://github.com/aurora-silicon/mesa/pull/2827) added a −0.6 to −1.0 FPS 2D-as-array correctness guard, partially offset by later staging-bank reuse). Five new green PRs opened against `aurora-wip`: [Mesa #2943](https://github.com/aurora-silicon/mesa/pull/2943) enables display-native lossless compressed `DRM_FORMAT_MOD_APPLE_INTERCHANGE` (`0xc00000000000003`) on Gen10 non-AGX3D (M5), verified in Weston 15 DRM (8-bit `XR24`/`AR24` and 10-bit `XR30`/`AR24`), `dEQP-VK.drm_format_modifiers.*` CTS A/B (872 pass / 700 NS / 0 fail, 0 diff), and Hyprland direct scanout (debugfs `plane-2` confirmed `modifier=0xc00000000000003` on 27/27 mid-game samples vs `0x0` on 26/26 control samples; **70.15** vs 70.02 FPS at 3456×2234@120, **70.00** vs 70.13 FPS at 2560×1600@120, p99 17.86 vs 18.1 ms, 0 GPU faults). Note: Hyprland's own composited swapchain still uses `LINEAR` under `MESA_LOADER_DRIVER_OVERRIDE=zink` because Zink keeps `VK_IMAGE_USAGE_ATTACHMENT_FEEDBACK_LOOP_BIT_EXT` on scanout/modifier allocations (separate follow-up). Four AGX3C compiler PRs ([#2938](https://github.com/aurora-silicon/mesa/pull/2938) frag spill RA hoist 18 → 0 spills, [#2939](https://github.com/aurora-silicon/mesa/pull/2939) post-remat FS occupancy ladder +247 lifts / −3,693 instrs, [#2940](https://github.com/aurora-silicon/mesa/pull/2940) full-file dense CS sample scheduling +9 CS, [#2941](https://github.com/aurora-silicon/mesa/pull/2941) loose CS remat +16 CS) gave 289 strict 0-regression shaderdb wins and **69.46 FPS** combined composited (+0.10 FPS, min 58.83 vs 58.05, 0 GPU faults).

    70.37 → 70.53 FPS

### Tier sweeps

December 11–17

1. Dec 11

   **macOS 27.2 · game 2.5**

   Warm Metal runs averaged 168.29 FPS in T1, 73.78 FPS in T2 and 105.39 FPS in T4. The corresponding p99 frame times were 8.33, 16.86 and 16.16 ms.

2. Dec 13

   **Linux · daily20**

   T1 averaged 131.65 FPS, T2 averaged 68.73 FPS with the default CPU layout and T4 reached 91.71 FPS with FSR 2.1 Quality.

3. Dec 14

   **Linux · direct scanout**

   With [Linux #6184](https://github.com/aurora-silicon/linux/pull/6184) and the Borealis changes in [Mesa #2716](https://github.com/aurora-silicon/mesa/pull/2716)–[#2726](https://github.com/aurora-silicon/mesa/pull/2726), the best runs reached 138.49, 70.37, 39.24 and 94.32 FPS in tier order. The final Mesa revision `03b5307b` measured 138.11, 70.01–70.03, 39.24 and 93.80 FPS. All 52 ray tracing pipelines were cached at the start of T3.

4. Dec 17

   **macOS 27.2 · game 2.51**

   The four [Metal results](https://weirdware.io/aurora/cyberpunk-performance.html#results) come from unprofiled runs. The two warm T2 runs averaged 73.03 and 73.13 FPS. T3 ran at native 1920×1200 with RT Ultra.

5. Dec 17

   **Linux · daily29**

   Warm T3 measured 35.78 FPS on daily29 and 38.45 FPS with an experimental acceleration structure build. The earlier 39.24 FPS result remains the fastest full benchmark with RT active from the start. T2 reached 70.65 FPS in the [lighting loop experiment](https://weirdware.io/aurora/cyberpunk-performance.html#pacing).

### 2560×1600 High · AMD FSR 4.1.1 (FP8) Quality

December 1–2

1. Dec 1 · bring-up

   **Borealis `VK_EXT_shader_float8` brings up AMD FSR 4.1.1 FP8 at 70 FPS · [Mesa #1504](https://github.com/aurora-silicon/mesa/pull/1504)**

   Implemented and exposed `VK_EXT_shader_float8` (`shaderFloat8` and `shaderFloat8CooperativeMatrix`) in Borealis across all AGX generations, lowering exact RTNE FP8 conversions in NIR and losslessly widening FP8 cooperative-matrix operands to native FP16 matrix hardware. Combined with a one-line local `vkd3d-proton` change to load Wine's `amdxc64.dll` shim on FP8 cooperative-matrix devices and AMD's `amdxcffx64.dll`, Cyberpunk 2077 2.5 ran FSR 4.1.1 FP8 Quality at **69.79 FPS** cold (57.71 min, 86.00 max) and **70.07 FPS** warm (58.71 min, 86.08 max, 18.0 ms p99; V 1.99 / F 4.92 / C 13.57 ms, 0 GPU faults, visually verified clean). Merged as [Mesa #1504](https://github.com/aurora-silicon/mesa/pull/1504) with head-SHA CTS passing across M1, M4 and M5 Max.

   70.07 FPS
2. Dec 2 · 00:10–02:25

   **Direct FP8 → FP16 compiler lowering · [Mesa #1513](https://github.com/aurora-silicon/mesa/pull/1513)**

   Replaced the `FP8 → FP32 → FP16` widening detour in cooperative-matrix and explicit FP8→FP16 conversions with direct 16-bit integer/FMA ops, cutting AGX3C `matrixmuladd` instructions by 28.3%–32.1% on E4M3 and 68.1%–71.4% on E5M2 while saving 32 GPRs and lifting thread occupancy (512 → 576 / 896 → 1,024). In an interleaved A/B/A/B on `7.3.0-daily2+`, FSR 4.1.1 Quality scored 69.86 FPS baseline (70.03, 69.68) vs 70.02 FPS (69.88, 70.16; C 13.60 → 13.56 ms) — flat within noise, confirming FSR 4's FP8 unpack ALU is already hidden behind memory loads and `f16gemm` on the 40-core M5 Max GPU. Filed as [Mesa #1513](https://github.com/aurora-silicon/mesa/pull/1513) for general FP8 compute/ML codegen.

   69.86 → 70.02 FPS

02Milestones and paired tests

## Before vs. after across milestones & key changes

Every barbell compares **before / baseline** (hollow cyan dot) against **after / improved** (solid acid dot), separated into throughput climb, paired A/B gains, and frame-time / shader-overhead reductions.

Native T2 & preset progression (higher is better) Shared 0–73.78 FPS scale · dashed cyan line = Dec 11 macOS Metal warm, maxed fans (73.78 FPS; Nov 19 auto-fan 70.34)

Overall preset leaps (Original Linux → Best measured)

Native T2 (1600p High, TAA) 17.22 → **70.65 FPS** (+310.3%)

4K High · FSR2 Balanced 14.67 → **33.18 FPS** (+126.2%)

Native T2 milestone waves (2560×1600 High, native TAA)

Nov 18–19 · Bring-up & UBO (#556) 17.22 → **34.87 FPS** (+17.65)

Nov 20 · SLC, soft faults & bounds 34.87 → **44.39 FPS** (+9.52)

Nov 20 · FEX L1 + stagger d10 44.39 → **48.68 FPS** (+4.29)

Nov 30 · Public SLC (#549) & R16 45.70 → **55.05 FPS** (+9.35)

Dec 2 · Async compute & daily3 54.95 → **60.14 FPS** (+5.19)

Dec 8 · Unified daily9 (#2130–2154) 60.14 → **62.82 FPS** (+2.68)

Dec 9 · 12 Borealis PRs + daily12 62.60 → **65.61 FPS** (+3.01)

Dec 10 · Wave-1 Borealis (warm A/B) 64.92 → **66.21 FPS** (+1.29)

Dec 10 · Wave-3 Borealis (10b EDID) 65.07 → **66.82 FPS** (+1.75)

Dec 10 · Wave-4 Borealis (10b EDID) 64.93 → **67.35 FPS** (+2.42)

Dec 10 · Wave-5 Borealis (10b EDID) 64.99 → **67.49 FPS** (+2.50)

Dec 10 · Wave-3 + 8-bit sRGB (warm) 65.07 → **67.60 FPS** (+2.53)

Dec 10 · Wave-6 Borealis (10b EDID) 65.36 → **67.68 FPS** (+2.32)

Dec 10 · Wave-6 + 8-bit sRGB (warm) 65.36 → **68.05 FPS** (+2.69)

Dec 10 · Wave-6 + #2377 slot-6 (10b) 65.36 → **67.39 FPS** (+2.03)

Dec 10 · Unified daily13 (9 PRs, warm) 64.94 → **66.38 FPS** (+1.44)

Dec 12 · drm\_aurora daily17 (10b EDID) 66.38 → **67.45 FPS** (+1.07)

Dec 13 · Unified daily18 (#5740/#6053) 67.45 → **67.80 FPS** (+0.35)

Dec 13 · Unified daily19 (#2380/#2154) 67.80 → **67.96 FPS** (+0.16)

Dec 13 · Unified daily20 (#6094/#2651) 67.96 → **68.73 FPS** (+0.77)

Dec 13 · daily20 + super-core topo 68.66 → **68.89 FPS** (+0.24)

Dec 14 · PR stack (#6184, #2716–26) 68.73 → **70.04 FPS** (+1.31)

Dec 14 · PR stack + DCP 8-bit DS 68.73 → **70.37 FPS** (+1.64)

Dec 17 · daily28+ (2560×1600 8b DS) 68.73 → **70.53 FPS** (+1.80)

Dec 17 · #2943 IX (3456×2234 DS) 70.02 → **70.15 FPS** (+0.13)

Dec 17 · daily29 + experimental Mesa 68.73 → **70.65 FPS** (+1.92)

Before / baseline After / improved Native macOS Metal warm, maxed fans (73.78 FPS)

Largest paired A/B optimization gains (higher is better) Shared 0–73.78 FPS scale · each row uses its own same-session control

Native T2 · 2560×1600 High, native TAA

Soft faults + HW bounds (#2551) 39.39 → **44.39 FPS** (+5.00)

UBO 64B bounds · public (#556) 28.85 → **32.63 FPS** (+3.78)

Dec 2 async + fabric-3 + OPR 54.95 → **58.57 FPS** (+3.62)

GPU system-level cache (#549) 48.10 → **51.38 FPS** (+3.28)

Dec 9 stack vs daily11 control 62.60 → **65.61 FPS** (+3.01)

Wave-6 + 8-bit sRGB (warm vs daily12) 65.36 → **68.05 FPS** (+2.69)

Wave-3 + 8-bit sRGB (warm vs daily12) 65.07 → **67.60 FPS** (+2.53)

Wave-5 Borealis (10b EDID vs daily12) 64.99 → **67.49 FPS** (+2.50)

Timestamp carriers (Mesa #1368) 45.70 → **48.10 FPS** (+2.40)

R16 uncompressed (#1425 + SLC) 51.83 → **54.08 FPS** (+2.25)

vkd3d stagger d2 → d10 (#23) 46.67 → **48.59 FPS** (+1.92)

4K High · FSR2 Balanced (3840×2160)

Playable → integrated trial 14.67 → **25.61 FPS** (+10.94)

GPU completion deps (#2207) 18.00 → **22.57 FPS** (+4.57)

D3D12 queues & layouts (#15) 19.54 → **23.78 FPS** (+4.24)

Sustained cooling (#2208–2210) 24.42 → **26.53 FPS** (+2.11)

Wine poll backoff (Steam #14) 22.74 → **24.12 FPS** (+1.38)

Paired control Candidate build Native macOS Metal warm, maxed fans (73.78 FPS)

Frame pacing, GPU engines & shader overhead (lower is better) Normalized per row · 100% = Before · leftward cyan stem = reduction

Frame time & GPU engines (Native T2)

GPU idle / frame (Nov 20 → Dec 1) 7.70 → 0.63 ms (−91.8%)

p99 frame time (Orig → Dec 9) 66.75 → 17.9 ms (−73.2%)

In-game fog pass (Mesa #556) 2.33 → 1.72 ms (−26.2%)

Compute / frame (Nov 20 → Dec 9) 19.65 → 15.71 ms (−20.1%)

Fragment / frame (Dec 2 → Dec 9) 6.89 → 5.92 ms (−14.1%)

Shader ISA & device-load reductions (Borealis compiler)

FP8→FP16 E5M2 mid-tile (#1513) 861 → 246 instrs (−71.4%)

FP8→FP16 E5M2 large-tile (#1513) 1,844 → 589 instrs (−68.1%)

Lighting device loads (#556) 548 → 213 loads (−61.1%)

Fog device loads (#556) 460 → 184 loads (−60.0%)

FP8→FP16 E4M3 mid-tile (#1513) 837 → 568 instrs (−32.1%)

FP8→FP16 E4M3 large-tile (#1513) 1,771 → 1,269 instrs (−28.3%)

Before After Overhead reduced (lower is better)

03Subsystem scorecards

## Track & subsystem scorecards

Each panel summarizes before → after across throughput gains (acid rightward) and frame-time, idle, or shader-code reductions (cyan leftward = lower is better).

Native T2 · 2560×1600 High (TAA) +310.3% FPS · −73.2% p99

Original Linux → Dec 17 experimental best · Dec 11 Metal reference

Best FPS 17.22 → **70.65 FPS**

Max FPS 17.22 → **86.21 FPS**

Min FPS 15.40 → **59.12 FPS**

p99 ms ↓ 66.75 → **17.89 ms**

Pass four of five on the experimental lighting build reached 70.65 FPS, or 4.10× the original Linux rate. The Dec 11 Metal reference was 73.78 FPS on game 2.5. The [final change](https://weirdware.io/aurora/cyberpunk-performance.html#pacing) was tested separately.

GPU Engine & Shader Efficiency −91.8% idle · −61.1% loads

Hardware engine timing & Borealis constant-buffer codegen on M5 Max

GPU idle ↓ 7.70 → 0.63 ms

Compute ↓ 19.65 → 15.71 ms

Fragment ↓ 6.89 → 5.75 ms

Light loads ↓ 548 → 213 loads

Async compute keeps the compute engine at **104% overlap** (V 2.03 / F 5.92 / C 15.71 ms), while shared bounds checks (#556) and compiler passes cut shader device loads by over 60%.

4K High · FSR2 Balanced +126.2% FPS · 2.26×

3840×2160 High · Nov 18 bring-up baseline → Nov 19 `ubo64` peak

Overall 4K 14.67 → **33.18 FPS**

GPU deps 18.00 → **22.57 FPS**

vkd3d #15 19.54 → **23.78 FPS**

Cooling 24.42 → **26.53 FPS**

Moving completion dependencies to the GPU (#2207), fixing D3D12 queues (Steam #15), enabling sustained cooling (#2208–2210), and adding 64-byte UBO bounds lifted 4K Balanced to **33.18 FPS** (min 28.83, p99 35.88 ms).

AMD FSR 4.1.1 (FP8) Quality 90.06 FPS · −71.4% ISA

2560×1600 High · `VK_EXT_shader_float8` ([#1504](https://github.com/aurora-silicon/mesa/pull/1504)) + direct lowering ([#1513](https://github.com/aurora-silicon/mesa/pull/1513))

E4M3 large ↓ 1,771 → 1,269

E4M3 mid ↓ 837 → 568

E5M2 large ↓ 1,844 → 589

E5M2 mid ↓ 861 → 246

Climbed from **70.07 FPS** (Dec 1 bring-up) to **90.06 FPS** strictly warm `new=0` on `daily20` (min 74.82, max 110.50, p99 **13.93 ms**, 0 GPU faults — **85.5%** of macOS MetalFX Quality 105.39 FPS); #1513 cut AGX3C `matrixmuladd` instructions **28%–71%** while saving 32 GPRs and lifting occupancy to max.

04December 14 hardware and software

## The 70.04 / 70.37 FPS stack (Dec 14 PR stack on top of daily20)

Every part of the configuration that produced the December 14 headline numbers across T1–T4, and its PR status. All runs: AC power with maxed fans; zero GPU faults and zero power clamps across 65+ benchmark runs and 16,000 3-family Vulkan CTS cases.

| Part               | What ran                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Status                                                                                                                                                                                                                                                                       |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kernel             | `drm_aurora` on `daily20` + [Linux #6063](https://github.com/aurora-silicon/linux/pull/6063)/[#6077](https://github.com/aurora-silicon/linux/pull/6077)/[#6135](https://github.com/aurora-silicon/linux/pull/6135) + [Linux #6184](https://github.com/aurora-silicon/linux/pull/6184) (FW-cached M5 compute queue configs with `CachedFamily::Descriptor` retention, CPU-capacity `syncobj_wait_hint` and backlog `uclamp_min`, and 1-shot backlog signal-during-arm retry; recovers 100% of the +49–54 µs `Present→Query` gap)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Filed as [Linux #6184](https://github.com/aurora-silicon/linux/pull/6184) (277/277 `aurora_gpu` KUnit pass); `daily20` remains promoted default                                                                                                                             |
| Loader             | Installed unified Stage 2 loader (`1.0.0b19-gd5d0bc70`) carrying [aura #549](https://github.com/aurora-silicon/aura/pull/549) (system-level cache enabled on 32 planes for the GPU) + updated J313/J713/J716c DTBs                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Shipped default                                                                                                                                                                                                                                                              |
| Mesa (Borealis)    | `daily20` + merged [#2660](https://github.com/aurora-silicon/mesa/pull/2660)/[#2672](https://github.com/aurora-silicon/mesa/pull/2672)/[#2674](https://github.com/aurora-silicon/mesa/pull/2674) + open [#2673](https://github.com/aurora-silicon/mesa/pull/2673) + 11 new December 14 PRs: [#2716](https://github.com/aurora-silicon/mesa/pull/2716) (M5 RT pipeline caching), [#2720](https://github.com/aurora-silicon/mesa/pull/2720) (M5 RT fast traversal/callbacks/scratch), [#2721](https://github.com/aurora-silicon/mesa/pull/2721) (4:1 `bcsel` RT scratch elimination → 46/46 `extent=0`, default-on `TraceRay` CDM overlap, 64 SCS cliques), [#2717](https://github.com/aurora-silicon/mesa/pull/2717) (per-layer/per-mip attachment footprints), [#2718](https://github.com/aurora-silicon/mesa/pull/2718) (G17C mipmapped `B10G11R11` 2D-array storage compression), [#2719](https://github.com/aurora-silicon/mesa/pull/2719) (Wayland `linear_scanout_fallback`), [#2722](https://github.com/aurora-silicon/mesa/pull/2722) (16/24/32-half M5 compute live-width load scheduling), [#2723](https://github.com/aurora-silicon/mesa/pull/2723) (non-spilling M5 FS/VS RA-capped hoist tiers), [#2724](https://github.com/aurora-silicon/mesa/pull/2724) (dense spill-free M5 compute texture scheduling), [#2725](https://github.com/aurora-silicon/mesa/pull/2725) (AGX3C inner-loop opts), and [#2726](https://github.com/aurora-silicon/mesa/pull/2726) (bare-SFU LICM cut-sets on #2605) | Filed as [Mesa #2716](https://github.com/aurora-silicon/mesa/pull/2716)–[#2726](https://github.com/aurora-silicon/mesa/pull/2726) (all host unit tests pass at rebased heads; integrated stack passed 16,000 3-family CTS cases across M1/M4/M5 with 0 failures / 0 diffs) |
| CPU topology       | Default `WINE_CPU_TOPOLOGY=8:0..7` (strictly faster across T1–T4; 12-core super-core topology trips the 140 W GPU power brake on T2 Q4 and hurts T1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Default                                                                                                                                                                                                                                                                      |
| vkd3d-proton & FEX | ARM64X vkd3d-proton + `aurora-steam-native` [Steam #39](https://github.com/aurora-silicon/aurora-steam-native/pull/39) (separate D3D12 compute & copy queues), FEX ARM64EC `main`, GE-Proton11-9 (`tip261209-fex-vkasync-pr39`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Latest `main` + open PR #39                                                                                                                                                                                                                                                  |
| Desktop & scanout  | Untouched 10-bit EDID Hyprland desktop (**70.04 FPS** T2 composited) or Apple DCP 8-bit `XRGB8888` custom virtual modes (`2560×1600@120` / `1920×1200@120`) with `direct_scanout=1` (verified `directScanoutTo != 0`: **70.37 FPS** T2, **138.49 FPS** T1, **39.24 FPS** T3, **94.32 FPS** T4)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Composited default / Wayland fallback filed as [Mesa #2719](https://github.com/aurora-silicon/mesa/pull/2719)                                                                                                                                                               |

The steps, measured on December 2 on the same M5 Max with zero GPU faults and zero power clamps.

| Configuration                                                                                                                                                                                                                                                                                                       | Kernel         | Passes · FPS                          | Mean              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ------------------------------------- | ----------------- |
| Stock defaults (public Mesa tip, shipped Proton, 2 ms idle hold, diag off)                                                                                                                                                                                                                                          | `t2trial1`     | 54.95                                 | 54.95             |
| Default daily kernel + 200 ms GPU idle hold                                                                                                                                                                                                                                                                         | `daily2`       | 55.42                                 | 55.42             |
| \+ shared-queue vkd3d bundle (#32, #33, #36, #37)                                                                                                                                                                                                                                                                   | `daily2`       | 55.96                                 | 55.96             |
| \+ Borealis 4+2-element UBO bounds sharing & dead texture-fence elimination                                                                                                                                                                                                                                         | `daily2`       | 56.89                                 | 56.89             |
| Same shared-queue stack on trial kernel (Linux #3443, diag off)                                                                                                                                                                                                                                                     | `t2trial1`     | 57.11                                 | 57.11             |
| \+ vkd3d separate async compute queue (compute busy 94% → 99%)                                                                                                                                                                                                                                                      | `t2trial1`     | 57.69                                 | 57.69             |
| \+ GPU fabric level 3 (`clpc.diag_gpu_fabric=3`)                                                                                                                                                                                                                                                                    | `t2trial1`     | 58.23                                 | 58.23             |
| \+ ordered partial renders, 1-pair sound mode (`=2`)                                                                                                                                                                                                                                                                | `t2trial1`     | 58.54                                 | 58.54             |
| \+ ordered partial renders, 2-pair mode (`=1`): Dec 2 morning trial                                                                                                                                                                                                                                                 | `t2trial1`     | 59.04, 58.57                          | 58.80             |
| Unified daily3 (Linux #3992/#3991/#3681/#4020 + portable Mesa #1556/#1557/#1561/#1564 + Steam #39, no diag knobs)                                                                                                                                                                                                   | `daily3`       | 60.14                                 | 60.14             |
| Current Linux `main` (`3f14f8d067bd`) + Mesa `aurora-wip` (`cfe9e407875a`, includes #2130) + Steam #39                                                                                                                                                                                                              | `daily9`       | 62.30                                 | 62.30             |
| Unified daily9 (Linux `main` + portable Mesa `aurora-wip` + #2144 + #2154 + Steam #39, no diag knobs)                                                                                                                                                                                                               | `daily9`       | 62.82                                 | 62.82             |
| Unified daily11 + Borealis `aurora-wip` (`07dabcf364e6`) + #2204 + #2205 + #2215 + Steam #39 (no diag knobs)                                                                                                                                                                                                        | `daily11`      | 64.23, 64.07                          | 64.15             |
| Unified daily11 + Borealis `aurora-wip` (`469f330a3e5e`) + #2144 + #2154 + #2204 + #2205 + #2215 + Steam #39 (no diag knobs)                                                                                                                                                                                        | `daily11`      | 64.96, 64.06                          | 64.51             |
| Unified daily11 + Borealis 5-PR stack + 8 local compiler/runtime commits + Steam #39 (no diag knobs)                                                                                                                                                                                                                | `daily11`      | 65.09, 64.27                          | 64.68             |
| Trial kernel (4 non-ordering G17 commits) + Borealis 5-PR stack + 8 local compiler/runtime commits + Steam #39 (no diag knobs)                                                                                                                                                                                      | `t2trial91`    | 65.21, 64.78                          | 65.00             |
| Unified daily12: Linux `main` + 4 non-ordering G17 commits + Borealis `aurora-wip` (#1581/#2144) + 12 open PRs (#2154/#2200/#2205/#2215/#2240–#2245/#2269/#2270) + latest FEX & vkd3d `main` (#42/#43) + Steam #39                                                                                                  | `daily12`      | 66.11, 65.10                          | 65.61             |
| Unified daily12 + Wave-1 Borealis (`empty_wait_syncobj` + M5 FS hoist guard + fog-main loop versioning + #2216, warm-to-warm)                                                                                                                                                                                       | `daily12`      | 66.21                                 | 66.21             |
| **Unified daily12 + Wave-3 Borealis (Wave-1 + sample-hoist ladder + FS bindless load→tex batching + 4-commit VS overhaul, default 10-bit EDID desktop, warm-to-warm)**                                                                                                                                              | `daily12`      | 66.82                                 | **66.82**         |
| Unified daily12 + Wave-4 Borealis (Wave-3 + M5 16-sample FS/CS/sub-peak load-MLP batching, default 10-bit EDID desktop, warm-to-warm)                                                                                                                                                                               | `daily12`      | 67.35 (67.49 linear)                  | 67.35 / 67.49     |
| **Unified daily12 + Wave-5 Borealis (Wave-4 + CS dynamic-base robust clusters + sub-peak CS chained textures, default 10-bit EDID desktop, warm-to-warm)**                                                                                                                                                          | `daily12`      | 67.49 (67.50 linear)                  | **67.49 / 67.50** |
| **Unified daily12 + Wave-3 Borealis + Hyprland 8-bit sRGB + `HK_WSI_PREFER_LINEAR=1` (warm-to-warm)**                                                                                                                                                                                                               | `daily12`      | 67.65, 67.55                          | **67.60**         |
| **Unified daily12 + Wave-6 Borealis (Wave-5 + host-zero idle `pre=119` query resets + M5 compute sample-fallback/in-loop spill/2–3 load batching, untouched 10-bit EDID desktop, warm-to-warm)**                                                                                                                    | `daily12`      | 67.68 (67.71 `readback_no_bda`)       | **67.68 / 67.71** |
| **Unified daily12 + Wave-6 Borealis + Hyprland 8-bit sRGB + `HK_WSI_PREFER_LINEAR=1` (warm-to-warm)**                                                                                                                                                                                                               | `daily12`      | 68.05                                 | **68.05**         |
| **Unified daily12 + Wave-6 Borealis + [#2377](https://github.com/aurora-silicon/mesa/pull/2377) slot-6 transient fix (untouched 10-bit EDID, 0 pops, warm-to-warm)**                                                                                                                                               | `daily12`      | 67.39                                 | **67.39**         |
| **Unified daily13: Linux `main` + 4 G17 commits + Borealis `aurora-wip` (`27.0.0-devel`) + 6 open daily12 PRs + 9 new PRs ([#2377](https://github.com/aurora-silicon/mesa/pull/2377)–[#2385](https://github.com/aurora-silicon/mesa/pull/2385); ILP batching held), untouched 10-bit EDID**                       | `daily13`      | 68.77 cold, 66.38 warm                | **66.38 warm**    |
| Unified daily14 warm reference (`drm_asahi` baseline vs Dec 11 Metal trace)                                                                                                                                                                                                                                         | `daily14`      | 67.33                                 | 67.33             |
| Unified daily17 (`drm_aurora` Rust GPU rewrite promoted on M4/M5 + Borealis `BRL_PRELINK`, untouched 10-bit EDID)                                                                                                                                                                                                   | `daily17`      | 67.45                                 | 67.45             |
| Unified daily18 (`drm_aurora` + Linux [#5740](https://github.com/aurora-silicon/linux/pull/5740)/[#6053](https://github.com/aurora-silicon/linux/pull/6053) + Borealis #2174/#2475/#2476/#2604–#2609, untouched 10-bit EDID)                                                                                      | `daily18`      | 67.80                                 | 67.80             |
| Unified daily19 (+ Borealis [#2380](https://github.com/aurora-silicon/mesa/pull/2380)/[#2154](https://github.com/aurora-silicon/mesa/pull/2154)/[#2631](https://github.com/aurora-silicon/mesa/pull/2631), untouched 10-bit EDID, strictly warm `new=0`)                                                         | `daily19`      | 67.96                                 | 67.96             |
| **Unified daily20 (+ [Linux #6094](https://github.com/aurora-silicon/linux/pull/6094) same-pair TA overlap + Borealis [#2646](https://github.com/aurora-silicon/mesa/pull/2646)/[#2651](https://github.com/aurora-silicon/mesa/pull/2651) `HK_SYNC_XFER_MEM` + trackpad palm rejection, untouched 10-bit EDID)** | `daily20`      | 68.73, 68.73                          | **68.73**         |
| **Unified daily20 + super-core dispatcher topology (`WINE_CPU_TOPOLOGY=8:12,13,0..5`, untouched 10-bit EDID, vs 68.66 same-session control)**                                                                                                                                                                       | `daily20`      | **68.89**                             | **68.89**         |
| **Dec 14 PR stack ([Linux #6184](https://github.com/aurora-silicon/linux/pull/6184) + [Mesa #2716](https://github.com/aurora-silicon/mesa/pull/2716)–[#2726](https://github.com/aurora-silicon/mesa/pull/2726), untouched 10-bit EDID composited)**                                                              | `#6184`        | **70.04**                             | **70.04**         |
| **Dec 14 PR stack + Apple DCP 8-bit direct scanout (`2560×1600@120`, `directScanoutTo != 0`, Q2/Q3 13.30 / 13.31 ms)**                                                                                                                                                                                              | `#6184`        | **70.37** (70.01–70.03 final SHA)     | **70.37**         |
| Dec 17 mainline `aurora-wip` (`358a8311`, 10-bit EDID composited; after [#2827](https://github.com/aurora-silicon/mesa/pull/2827), without closed #2673/#2723/#2725)                                                                                                                                               | `daily28+`     | 69.36                                 | 69.36             |
| \+ 4 AGX3C compiler PRs ([#2938](https://github.com/aurora-silicon/mesa/pull/2938)–[#2941](https://github.com/aurora-silicon/mesa/pull/2941), 10-bit EDID composited; min 58.83 vs 58.05)                                                                                                                         | `daily28+`     | 69.46                                 | 69.46             |
| **Dec 17 mainline `aurora-wip` (ICD sha `a74bf3d3`) + DCP 8-bit DS (`2560×1600@120`, `new=8`, min 59.83, p99 17.99 ms)**                                                                                                                                                                                            | `daily28+`     | **70.53**                             | **70.53**         |
| Dec 17 `INTERCHANGE` ([#2943](https://github.com/aurora-silicon/mesa/pull/2943)) vs `LINEAR` paired 8-bit DS A/B (`3456×2234` / `2560×1600@120`)                                                                                                                                                                   | `daily28+`     | 70.15 vs 70.02 · 70.00 vs 70.13       | 70.15             |
| Dec 17 experimental lighting loop build · five warm passes                                                                                                                                                                                                                                                          | daily29        | 70.52 / 70.55 / 70.33 / 70.65 / 70.47 | 70.65             |
| Dec 17 [Mesa #2945](https://weirdware.io/aurora/cyberpunk-performance.html#pacing) · control / patched                                                                                                                                                                                                             | daily29 kernel | 70.60 / 70.60                         | 70.60             |

Later on December 2, combining the clean PR replacements for all four kernel features ([#3992](https://github.com/aurora-silicon/linux/pull/3992), [#3991](https://github.com/aurora-silicon/linux/pull/3991), [#3681](https://github.com/aurora-silicon/linux/pull/3681), [#4020](https://github.com/aurora-silicon/linux/pull/4020)) with all four Borealis PRs ([#1556](https://github.com/aurora-silicon/mesa/pull/1556), [#1557](https://github.com/aurora-silicon/mesa/pull/1557), [#1561](https://github.com/aurora-silicon/mesa/pull/1561), [#1564](https://github.com/aurora-silicon/mesa/pull/1564)) in a portable ARMv8-A daily build and [Steam #39](https://github.com/aurora-silicon/aurora-steam-native/pull/39) (separate D3D12 compute/copy queues) broke 60 FPS on default kernel parameters: **60.14 FPS** (min 47.78, max 77.74, p99 23.1 ms, 3,864 frames; V 2.18 / F 6.33 / C 17.00 ms at 102% compute overlap, zero GPU faults, zero power clamps) — **85.5%** of native macOS. Earlier that day, in a warm head-to-head A/B on `7.3.0-t2trial1+`, the morning trial stack scored **58.57 FPS** (min 47.45, max 72.61, p99 24.7 ms) against **54.95 FPS** (min 45.35, max 67.86, p99 23.4 ms) for stock defaults (+3.62 FPS / +6.60%), giving a two-pass mean of **58.80 FPS** alongside its first pass of **59.04 FPS** (min 47.24, max 73.48, p99 24.5 ms). With async compute active, the compute engine stays 99% busy (16.74–16.94 ms/frame) while overlapping vertex (2.25–2.33 ms) and fragment (6.40–6.43 ms) work. Isolating the new Borealis compiler build on that async stack confirmed **+0.42 FPS** over public Mesa tip (59.04 vs 58.62 FPS, on top of +0.92 FPS on the shared queue), trimming all three engines; early vertex start tied (58.66 vs 58.62), the open compiler PR stack (#1485 + #1494–#1497) added +0.14 (58.76), adding 16×16 multi-target tiles cost ~0.4 FPS (58.61), and vkd3d direct fence waits (#35) added no gain (58.52). Offloading T2 passes to the Apple Neural Engine was also evaluated and ruled out: fixed blocking submit overhead (125–150 µs with no GPU fences), planar FP16 layout conversion cost, and lower throughput (0.72–1.64 TFLOPS vs ~20 TFLOPS on the GPU) exceed the runtime of candidate passes.

05Early Linux performance work

## Getting the GPU fed

At 4K High with FSR2 Balanced, time spent waiting showed up directly in the game. Each row has its own control. Adding the gains would count overlapping work twice.

| Change                                    | Before → after · FPS | What the runs show                                                                                             |
| ----------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------- |
| GPU completion dependencies · Linux #2207 | 18.00 → 22.57        | GPU-side dependencies reduced host waits. Two runs on each kernel.                                             |
| D3D12 queues and layouts · Steam #15      | 19.54 → 23.78        | The ARM64X vkd3d-proton DLL changed how the game submitted GPU work.                                           |
| Cooling · Linux #2208–2210                | 24.42 → 26.53        | Automatic versus rated fans. Board sensors, reliable handoff and hotspot assistance enabled sustained cooling. |
| Empty Wine message polls · Steam #14      | 22.74 → 24.12        | Draft backoff reduced polling at the cost of higher message pickup latency.                                    |
| Playable stack → integrated trial         | 14.67 → 25.61        | Three completed runs per stack, stock Wine on both. One additional patched launch lost the device.             |
| Shared bounds checks · Mesa #455          | 24.99 → 25.37        | Nearby loads reused the bounds calculation. Four full-game pairs.                                              |
| Descriptor buffers · Mesa #456            | 24.94 → 25.34        | Reviewed descriptor-only comparison. The corrected driver also handled wide multiplanar records.               |
| Bounds + descriptor buffers               | 25.84 → 26.76        | Both reviewed changes together. The two pairs saved 1.11 and 1.55 ms per frame.                                |

### Making a completed run possible

Mesa #450 fixed single-texel offsets during adapter initialization. #451 fixed sampler register bounds and #452 corrected single-sample multiple-render-target coverage during pipeline compilation. Steam #16 supplied the correct null descriptor types. These fixes have initialization, compilation or readback evidence in place of isolated FPS scores.

## What improved native T2

The internal panel ran the game at 2560×1600 High with native TAA. Ray tracing, VSync, dynamic resolution and frame generation were off.

| Change                                                                                                                                                                                                                                                                                                                 | Before → after · FPS | What the runs show                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Idle handling, cooling and compression                                                                                                                                                                                                                                                                                 | 26.02 → 30.67        | First passes on ewb234 and ewb250. This comparison changes both kernel and Mesa.                                                                                                                                                                                                                                                    |
| Depth-copy build on ewb250                                                                                                                                                                                                                                                                                             | 30.67 → 31.33        | Back-to-back repeats scored 30.66 and 31.35 respectively.                                                                                                                                                                                                                                                                           |
| Twelve local Mesa changes on the PR stack                                                                                                                                                                                                                                                                              | 30.16 → 31.26        | Cool first passes on ewb252. The combined driver repeated at 31.84 and 31.67.                                                                                                                                                                                                                                                       |
| Restore Mesa #460, #461, #466, #468                                                                                                                                                                                                                                                                                    | 29.99 → 31.33        | Four paired full runs per driver. Mean p99 frame time fell from 39.83 to 38.54 ms.                                                                                                                                                                                                                                                  |
| Shared record addresses · Mesa #525                                                                                                                                                                                                                                                                                    | 28.20 → 29.35        | Public game base with #450. Nearby robust field loads reuse one address.                                                                                                                                                                                                                                                            |
| Texture-result allocation · Mesa #526                                                                                                                                                                                                                                                                                  | 28.20 → 28.79        | Same public base. The allocator changed which values it evicts across adjacent texture samples.                                                                                                                                                                                                                                     |
| Add reviewed #526 on daily + #525                                                                                                                                                                                                                                                                                      | 32.13 → 32.28        | Two runs per build at fixed fan speeds. The second pair differed by only 0.007 FPS.                                                                                                                                                                                                                                                 |
| Share aligned uniform-buffer reads · [Mesa #556](https://github.com/aurora-silicon/mesa/pull/556)                                                                                                                                                                                                                     | 32.54 → 34.87        | On the integrated stack, nearby fields reuse a checked 64-byte record. The two candidate passes averaged 2.33 FPS higher. [Integrated T2 runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/native-metal/uniform-loads/t2.csv).                                                                                         |
| T6050 SLC after display takeover · [Linux #2538](https://github.com/aurora-silicon/linux/pull/2538)–[#2540](https://github.com/aurora-silicon/linux/pull/2540)                                                                                                                                                       | 35.67 → 37.21        | Reverse ewb252/ewb256 pair on the same Mesa build (+1.54 FPS; p99 33.96 → 33.30 ms).                                                                                                                                                                                                                                                |
| Timestamp overlap + two render pairs · [Linux #2552](https://github.com/aurora-silicon/linux/pull/2552), [#2553](https://github.com/aurora-silicon/linux/pull/2553)                                                                                                                                                  | 37.80 → 38.94        | ewb258 → ewb259 (38.38) → ewb260 (38.94 / 38.79; later control 39.39) on unchanged Mesa.                                                                                                                                                                                                                                            |
| Hardware texelFetch bounds · [Mesa #576](https://github.com/aurora-silicon/mesa/pull/576)                                                                                                                                                                                                                             | 38.56 → 40.20        | Single pass on ewb260 against adjacent control (+1.64 FPS; p99 31.90 → 30.76 ms).                                                                                                                                                                                                                                                   |
| Disjoint query-access elision · [Mesa #578](https://github.com/aurora-silicon/mesa/pull/578)                                                                                                                                                                                                                          | 38.56 → 40.78        | Sets NO\_QUERY\_ACCESS when query ranges are disjoint from pending stamps (+2.22 FPS).                                                                                                                                                                                                                                              |
| Hardware bounds + disjoint queries (#576, #578, [#579](https://github.com/aurora-silicon/mesa/pull/579))                                                                                                                                                                                                              | 39.39 → 42.15        | Combined Mesa trio on ewb260 without soft faults (p99 31.43 → 30.17 ms).                                                                                                                                                                                                                                                            |
| Add G17C soft faults · [Linux #2551](https://github.com/aurora-silicon/linux/pull/2551) + #576/#578/#579                                                                                                                                                                                                              | 39.39 → 44.39        | Paired ewb260 control vs full four-PR stack (+5.00 FPS; min 37.82, max 53.71, p99 27.94 ms).                                                                                                                                                                                                                                        |
| Add 192-register compute scheduling (experimental)                                                                                                                                                                                                                                                                     | 44.39 → 44.78        | On top of the four-PR stack; min 37.60, max 54.09, p99 27.83 ms (63.7% of native macOS).                                                                                                                                                                                                                                            |
| Skip #559 checked offsets under soft faults (aurora-wip)                                                                                                                                                                                                                                                               | 39.83 → 40.79        | Upstream aurora-wip rebase test (+0.96 FPS); submit packing (#488/#506) isolated at +0.45 FPS.                                                                                                                                                                                                                                      |
| M5 compute root descriptor trim + cached Ioto · [Mesa #593](https://github.com/aurora-silicon/mesa/pull/593)                                                                                                                                                                                                          | 47.28 → 47.31        | Shader-sized compute root descriptor uploads and cached Ioto arenas on ewb266; cut GPU idle by 0.46 ms.                                                                                                                                                                                                                             |
| FEX RA spill-slot coloring · [FEX #21](https://github.com/aurora-silicon/fex/pull/21)                                                                                                                                                                                                                                 | 46.34 → 46.52        | Reuses dead spill slots per block in ConstrainedRAPass (+0.18 FPS isolated).                                                                                                                                                                                                                                                        |
| FEX fixed 128K L1 lookup cache (no DynamicL1Cache)                                                                                                                                                                                                                                                                     | 46.52 → 47.48        | Avoids per-L2/L3-hit clock calls and resize madvise wipes (+0.95 FPS isolated on top of APFLG + 8-GPR RA · [FEX #22](https://github.com/aurora-silicon/fex/pull/22)).                                                                                                                                                              |
| vkd3d Borealis G17C stagger depth 2 → 10 · [Steam #23](https://github.com/aurora-silicon/aurora-steam-native/pull/23)                                                                                                                                                                                                 | 46.67 → 48.59        | 9-entry ring buffer keeps up to 10 chunks in flight (+1.92 FPS; GPU busy 64.1% → 82.3%, idle 7.70 → 3.64 ms).                                                                                                                                                                                                                       |
| Borealis render submit thread (depth 2) + d10                                                                                                                                                                                                                                                                          | 48.59 → 48.68        | Peak native T2 run: 41.42 min, 59.42 max, 25.6 ms p99 (69.2% of native macOS 70.34 FPS).                                                                                                                                                                                                                                            |
| M5 non-serializing CDM timestamp waits · [Mesa #592](https://github.com/aurora-silicon/mesa/pull/592) (+ #564/#573)                                                                                                                                                                                                   | 47.86 → 48.01        | Winner of Wave 27 Mesa sweep on ewb266 (min 41.02, max 58.38, GPU busy 15.38 ms).                                                                                                                                                                                                                                                   |
| Host-read barrier omission probe (diagnostic)                                                                                                                                                                                                                                                                          | 47.78 → 47.89        | Cut GPU busy 16.57 → 12.45 ms (−4.12 ms, ~80 FPS GPU ceiling) while GPU idle rose to 8.43 ms, proving CPU bound.                                                                                                                                                                                                                    |
| Back-to-back timestamp carriers · [Mesa #1368](https://github.com/aurora-silicon/mesa/pull/1368)                                                                                                                                                                                                                      | 45.70 → 48.10        | Stops back-to-back timestamp queries from holding the compute queue behind a pending stamp (public branches, Nov 29–30).                                                                                                                                                                                                            |
| System-level cache enabled for GPU · [aura #549](https://github.com/aurora-silicon/aura/pull/549)                                                                                                                                                                                                                     | 48.10 → 51.38        | Enables the T6050 memory cache controller (32 planes); cuts random 16–64 MB texture reads by 46% (+3.28 FPS). Now shipped default.                                                                                                                                                                                                  |
| Leave M5 R16 storage images uncompressed · [Mesa #1425](https://github.com/aurora-silicon/mesa/pull/1425)                                                                                                                                                                                                             | 49.87 → 51.72        | 51.83 → 54.08 FPS with SLC on; closes lighting compute near parity with macOS. Now merged in aurora-wip.                                                                                                                                                                                                                            |
| Nov 30 combined trial stack (SLC + #1425 + markers/idle)                                                                                                                                                                                                                                                               | 51.83 → 55.05        | Three passes (55.08, 55.08, 55.00; 78.3% of native macOS) on Nov 30.                                                                                                                                                                                                                                                                |
| Dec 1 bounds-check merge + marker drop + 200 ms idle                                                                                                                                                                                                                                                                   | 54.24 → 56.16        | Bounds-check merge (54.98 on ewb417 / 55.20 on ewb424; −3.1% fog compute) plus marker drop and 200 ms idle hold (55.59 at 2 ms idle).                                                                                                                                                                                               |
| vkd3d shared-queue bundle ([#32](https://github.com/aurora-silicon/aurora-steam-native/pull/32), [#33](https://github.com/aurora-silicon/aurora-steam-native/pull/33), [#36](https://github.com/aurora-silicon/aurora-steam-native/pull/36), [#37](https://github.com/aurora-silicon/aurora-steam-native/pull/37)) | 55.42 → 55.96        | Descriptor gather, smart host barrier, default Cyberpunk WBI marker skip, and G-buffer pass continuation on `daily2` (+0.54 FPS).                                                                                                                                                                                                   |
| 4+2-element UBO bounds sharing & dead texture fences (local)                                                                                                                                                                                                                                                           | 55.96 → 56.89        | +0.92 FPS on `daily2` shared queue and +0.42 FPS on the async stack (58.62 → 59.04); drops 157 unreachable fence pairs across the capture.                                                                                                                                                                                          |
| Async compute ([Linux #3443](https://github.com/aurora-silicon/linux/pull/3443) + vkd3d separate queues)                                                                                                                                                                                                              | 57.11 → 57.69        | Direct lazy publication unlocks separate graphics/compute/copy queues (+0.58 FPS; compute busy 94% → 99% while overlapping render).                                                                                                                                                                                                 |
| GPU fabric level 3 (`clpc.diag_gpu_fabric=3`)                                                                                                                                                                                                                                                                          | 57.69 → 58.23        | +0.54 FPS on the async stack (+0.34 FPS isolated on Dec 1 ewb424).                                                                                                                                                                                                                                                                  |
| Ordered partial renders (`aurora.diag_m5_ordered_partial`)                                                                                                                                                                                                                                                             | 58.23 → 59.04        | 1-pair sound mode (`=2`) scored 58.54 (+0.31); 2-pair mode (`=1`) reached 59.04 peak (+0.81; min 47.24, max 73.48, p99 24.5 ms).                                                                                                                                                                                                    |
| Warm head-to-head: stock default → Dec 2 morning trial stack                                                                                                                                                                                                                                                           | 54.95 → 58.57        | +3.62 FPS (+6.60%) paired on `7.3.0-t2trial1+`; two-pass mean 58.80 FPS (59.04, 58.57) — 83.6% of native macOS 70.34 FPS.                                                                                                                                                                                                           |
| Unified daily3 stack (Linux #3992/#3991/#3681/#4020 + Mesa #1556/#1557/#1561/#1564 + Steam #39)                                                                                                                                                                                                                        | 58.80 → 60.14        | Breaks 60 FPS on default cmdline (min 47.78, max 77.74, p99 23.1 ms; V 2.18 / F 6.33 / C 17.00 ms, 0 GPU faults) — 85.5% of native macOS 70.34 FPS.                                                                                                                                                                                 |
| Unified daily9 stack (Linux `main` + Mesa #2130 / #2144 / #2154 + Steam #39)                                                                                                                                                                                                                                           | 60.14 → 62.82        | Min 53.91, max 75.17, p99 20.1 ms; V 2.08 / F 6.12 / C 16.40 ms, 0 GPU faults (+0.51 FPS over `aurora-wip` 62.30) — 89.3% of native macOS 70.34 FPS; promoted to unified daily across M1/M4/M5.                                                                                                                                     |
| Narrow color-attachment barriers + clean USC inval elision · [Mesa #2204](https://github.com/aurora-silicon/mesa/pull/2204)                                                                                                                                                                                           | 62.60 → 63.52        | Attachment-overlap barrier narrowing (+0.92 FPS warm on `daily11`; 63.45 FPS with USC inval elision, 0 recorded pops, 0 GPU faults).                                                                                                                                                                                                |
| Depth load-as-clear from tracked fills on M5 · [Mesa #2205](https://github.com/aurora-silicon/mesa/pull/2205)                                                                                                                                                                                                         | 62.60 → 63.15        | Converts shadow depth loads after uniform clears to load-op-clear (+0.55 FPS warm, F −0.17 ms; 63.63 FPS combined with #2204, 0 recorded pops).                                                                                                                                                                                     |
| Dense-texture AGX3C compute remat tier lift · [Mesa #2215](https://github.com/aurora-silicon/mesa/pull/2215)                                                                                                                                                                                                          | 62.60 → 63.04        | Enclosing outer-loop sink + dense-texture tier lift (SSR marchers 768→832T, 0 spills; +0.44 FPS warm / 63.73 cold, min +1.67 FPS).                                                                                                                                                                                                  |
| Combined #2204 + #2205 + #2215 on `daily11` (Steam #39)                                                                                                                                                                                                                                                                | 62.60 → 64.15        | Passes: 64.23 cold, 64.07 warm (min 53.31–53.75, max 77.26–78.37, p99 21.5–22.8 ms; V 2.04–2.11 / F 5.99–6.04 / C 16.13–16.25 ms, 0 GPU faults) — 91.2% of native macOS 70.34 FPS (+1.55 FPS / +2.48% vs paired `daily11` control).                                                                                                 |
| 5-PR Borealis stack (#2144 + #2154 + #2204 + #2205 + #2215 on `daily11`, Steam #39)                                                                                                                                                                                                                                    | 62.60 → 64.51        | Passes: 64.96 cold, 64.06 warm (min 52.60–53.32, max 78.11–79.30, p99 20.1–21.4 ms; V 2.10–2.14 / F 5.95–6.01 / C 16.00–16.23 ms, 0 GPU faults) — 91.7% mean / 92.3% peak of native macOS 70.34 FPS (+1.91 FPS / +3.05% vs paired `daily11` control).                                                                               |
| Borealis 5-PR + 8 local compiler/runtime commits on `daily11` (Steam #39)                                                                                                                                                                                                                                              | 62.60 → 64.68        | Passes: 65.09 cold, 64.27 warm (min 50.81–55.61, max 80.51–83.34, p99 22.6–24.4 ms; V 2.05–2.09 / F 5.84–5.93 / C 15.70–16.05 ms, 0 GPU faults) — 92.0% mean / 92.5% peak of native macOS 70.34 FPS (+2.08 FPS / +3.32% vs paired `daily11` control).                                                                               |
| **4 non-ordering G17 kernel commits (`t2trial91`) + Borealis 5-PR + 8 local commits (Steam #39)**                                                                                                                                                                                                                      | 62.60 → 65.00        | Passes: **65.21**, **64.78** (min 53.46–54.62, max 77.73–79.10, p99 **19.2–19.6 ms**; V 2.07–2.08 / F 5.95–6.04 / C 15.91–16.03 ms, 0 recorded pops, 0 GPU faults) — **92.4%** mean / **92.7%** peak of native macOS 70.34 FPS (+2.40 FPS / +3.83% vs paired `daily11` control; +0.32 FPS mean & −3.0 to −4.8 ms p99 vs `daily11`). |

### Which Mesa changes carried the bundle?

Restoring conditional preamble weighting (#460) gained 0.36 and 0.50 FPS in two blocks. The compute register cap (#461) gained 0.14 and 0.76. Private attachment compression (#466) gained 0.67 and 1.19, the largest individual effect. Cached command-pool memory (#468) gained 0.07 and 0.03. Fragment expansion limits (#459), batched clears (#462) and fragment load scheduling (#467) had no repeatable individual game gain.

### What the Metal capture revealed

The same M5 Max averaged 70.34 FPS in two native macOS T2 runs. The matched Metal lighting shader had 26 device-load instructions. A Linux replay had 552. That led to the change in Mesa’s handling of constant-buffer reads. In a paired replay, the new driver reduced lighting loads from 548 to 213 and fog loads from 460 to 184. In three in-game sampling windows, fog fell from 2.33 to 1.72 GPU ms per frame. [Metal benchmark runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/native-metal/scores.csv) · [Paired shader counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/native-metal/uniform-loads/ubo-isa.csv) · [In-game timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/native-metal/uniform-loads/live-windows.csv).

On November 19 the integrated Linux driver averaged 34.87 FPS at native T2 (35.01 FPS fastest single pass; 28.85 → 32.63 FPS isolated on the public base). [Mesa #556](https://github.com/aurora-silicon/mesa/pull/556) · [Driver, checks and results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/native-metal/uniform-loads/results.md). On November 20, T6050 system-cache activation, kernel overlap/render-pair scheduling, G17C soft faults, hardware bounds checks and disjoint query tracking lifted native T2 to **44.39 FPS** (44.78 FPS with experimental 192-register compute scheduling). Later on November 20, M5 Mesa compute root descriptor trimming and non-serializing CDM timestamp waits, FEX ARM64EC Apple APFLG + 8-GPR RA + per-block spill-slot coloring + fixed 128K L1 lookup cache, widening Borealis G17C vkd3d stagger depth from 2 to 10 (**48.59 FPS**), and render submit threading lifted native T2 to **48.68 FPS** (41.42 min, 59.42 max, 25.6 ms p99 — **69.2%** of the 70.34 FPS native macOS average). On November 30, on the public branches, a timestamp fix (Mesa #1368), the system-level cache (aura #549), leaving R16 storage images uncompressed ([Mesa #1425](https://github.com/aurora-silicon/mesa/pull/1425)), dropping the game's crash-marker writes in a vkd3d test build and a longer GPU idle hold took native T2 to **55.05 FPS**, 78.3% of the macOS average; the shipped stack that day measured 49.87 FPS. By December 2, with the system-level cache and R16 fixes landed in the default stack, stock defaults measured **54.95 FPS** (78.1% of macOS), and a trial stack adding 4+2-element UBO record bounds sharing, dead texture-fence elimination, vkd3d-proton async compute ([Linux #3443](https://github.com/aurora-silicon/linux/pull/3443) + [Steam #32](https://github.com/aurora-silicon/aurora-steam-native/pull/32)/[#33](https://github.com/aurora-silicon/aurora-steam-native/pull/33)/[#36](https://github.com/aurora-silicon/aurora-steam-native/pull/36)/[#37](https://github.com/aurora-silicon/aurora-steam-native/pull/37)), GPU fabric level 3, ordered partial renders and a 200 ms idle hold reached a two-pass mean of 58.80 FPS (passes: 59.04 and 58.57 FPS; +3.62 FPS / +6.60% warm head-to-head over stock defaults). Later on December 2, combining the clean PR stack ([Linux #3992](https://github.com/aurora-silicon/linux/pull/3992), [#3991](https://github.com/aurora-silicon/linux/pull/3991), [#3681](https://github.com/aurora-silicon/linux/pull/3681), [#4020](https://github.com/aurora-silicon/linux/pull/4020); [Mesa #1556](https://github.com/aurora-silicon/mesa/pull/1556), [#1557](https://github.com/aurora-silicon/mesa/pull/1557), [#1561](https://github.com/aurora-silicon/mesa/pull/1561), [#1564](https://github.com/aurora-silicon/mesa/pull/1564); [Steam #39](https://github.com/aurora-silicon/aurora-steam-native/pull/39)) on default kernel parameters broke 60 FPS at **60.14 FPS** (min 47.78, max 77.74, p99 23.1 ms, zero GPU faults) — **85.5%** of native macOS — and was promoted to the unified daily stack (`7.3.0-daily3+` + portable full Mesa) across M1, M4 and M5 Max. Separately, implementing `VK_EXT_shader_float8` in Borealis ([Mesa #1504](https://github.com/aurora-silicon/mesa/pull/1504)) enabled AMD FSR 4.1.1 FP8 upscaling on Linux at **70.07 FPS** warm (2560×1600 High, Quality preset, 18.0 ms p99, 0 GPU faults), with follow-up direct FP8→FP16 lowering ([Mesa #1513](https://github.com/aurora-silicon/mesa/pull/1513)) cutting cooperative-matrix shader instructions by 28%–71% while measuring flat in Cyberpunk (69.86 → 70.02 FPS). On December 8, the unified `7.3.0-daily9+` stack with [Mesa #2130](https://github.com/aurora-silicon/mesa/pull/2130), [#2144](https://github.com/aurora-silicon/mesa/pull/2144), and [#2154](https://github.com/aurora-silicon/mesa/pull/2154) reached **62.82 FPS** (89.3% of native macOS), and combining three follow-up Borealis PRs on `7.3.0-daily11+` — [Mesa #2204](https://github.com/aurora-silicon/mesa/pull/2204), [#2205](https://github.com/aurora-silicon/mesa/pull/2205), and [#2215](https://github.com/aurora-silicon/mesa/pull/2215) — lifted native T2 to **64.23 FPS** cold and **64.07 FPS** warm (**64.15 FPS** two-pass mean), and adding [#2144](https://github.com/aurora-silicon/mesa/pull/2144) + [#2154](https://github.com/aurora-silicon/mesa/pull/2154) reached **64.96 FPS** cold and **64.06 FPS** warm (**64.51 FPS** two-pass mean). On December 9, layering eight verified local Borealis compiler and runtime commits onto that 5-PR stack broke 65 FPS on native T2 at **65.09 FPS** cold and **64.27 FPS** warm (**64.68 FPS** two-pass mean), and pairing that driver with four non-ordering G17 kernel commits (`7.3.0-t2trial91+`: SLC-gated cached M5 work nodes, inline-drained dependency barrier, inline doorbell coalescing, and M5 `idle_off_delay_ms` via Region C `idle_standby_us`) reached a visually verified two-pass mean of **65.00 FPS** (passes: **65.21** and **64.78**; **92.4%** mean / **92.7%** peak of native macOS, p99 **19.2–19.6 ms**, zero recorded pops, zero GPU faults).

06Experiment notes and searchable runs

4K bring-up and reviewed changes

## J716c gaming PR preparation · 18 November 2026

The largest repeatable bottleneck fixes in this batch reduce host waits for GPU dependencies and change how vkd3d-proton feeds the GPU. The kernel comparison rendered 18.00 → 22.57 FPS (+25.3%). The independent vkd3d comparison rendered 19.54 → 23.78 FPS (+21.7%). The two experiments used different baselines. All Cyberpunk runs below used 3840×2160 output, High settings, FSR2 Balanced, VSync off and frame generation off. Other titles have no performance measurements for these new candidates.

The nine filed changes together averaged 25.61 FPS with fan assistance enabled, versus 14.67 FPS on the earlier playable ARM64EC stack (+74.5%). Three completed runs per stack used the same target settings, harness and stock Wine. The two configurations ran in separate boot sessions. One additional patched launch lost the Vulkan device, and the baseline logged a compute pipeline creation failure on each launch. The trial kernel includes a diagnostic power readout and selects thermal mode 2. The associated PR leaves that mode opt-in. The earlier 27.09 FPS thermal result used additional experimental userspace changes. [All seven launches](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/prset-results.csv) · [Patched launch recovery](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/render-recovery/prset-245.log)

## Branches and published PRs

All targets belong to `aurora-silicon`. Nine new PRs are open at the reviewed commits. The Wine draft and CS2 PR were already open. Feature links point to the published PR descriptions. The branch column records the local preparation branches. Reviews were performed by GPT-6.2 Sol. The kernel base was `0abc2f385e54`, the Mesa base `57df4db849a`, and the Steam packaging base `c06f610`.

| Feature                                                                                         | Repository          | Local branch and commit                                 | Base                            | Review rounds | Integration                                               |
| ----------------------------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------- | ------------------------------- | ------------- | --------------------------------------------------------- |
| [GPU completion dependencies](https://github.com/aurora-silicon/linux/pull/2207)               | linux               | `pr-prep/j716c-completion-inputs` · `313543d092c3`      | `integration/aurora`            | 1             | J716c board enablement for the tested system              |
| [J716c SMC fans and hotspot](https://github.com/aurora-silicon/linux/pull/2208)                | linux               | `pr-prep/j716c-smc-game-cooling` · `6bac3f11f5b3`       | `integration/aurora`            | 1             | Independent board description                             |
| [Retry automatic fan handoff](https://github.com/aurora-silicon/linux/pull/2209)               | linux               | `pr-prep/macsmc-fan-auto-retry` · `21f625a4baa2`        | `integration/aurora`            | 3             | Independent hwmon change                                  |
| [Hotspot fan assistance](https://github.com/aurora-silicon/linux/pull/2210)                    | linux               | `pr-prep/j716c-hotspot-fan-assist` · `66455a49ed36`     | `pr-prep/macsmc-fan-auto-retry` | 3             | Stack on hwmon retry, enable the board sensors at runtime |
| [Single-texel buffer offsets](https://github.com/aurora-silicon/mesa/pull/450)                 | mesa                | `pr-prep/j716c-single-texel` · `a28eac449b7d`           | `aurora-wip`                    | 1             | Adapter initialization                                    |
| [Sampler register bounds](https://github.com/aurora-silicon/mesa/pull/451)                     | mesa                | `pr-prep/j716c-sampler-register-bank` · `4b9f8c8b1a92`  | `aurora-wip`                    | 1             | Compute pipeline compilation                              |
| [Single-sample MRT coverage](https://github.com/aurora-silicon/mesa/pull/452)                  | mesa                | `pr-prep/j716c-single-sample-coverage` · `d7c94bea86a6` | `aurora-wip`                    | 2             | Fragment pipeline compilation                             |
| [D3D12 queue and layout policy](https://github.com/aurora-silicon/aurora-steam-native/pull/15) | aurora-steam-native | `pr-prep/borealis-g17c-queues` · `72baa665aa9b`         | `main`                          | 2             | Rebuild the ARM64X vkd3d-proton DLL                       |
| [Wine empty message polls](https://github.com/aurora-silicon/aurora-steam-native/pull/14)      | aurora-steam-native | `j716c/wine-empty-peek-backoff` · `a689e96cf449`        | `main`                          | 1             | Published as draft #14                                    |

On the tested J716c build, the Linux enablement stack is [#1173](https://github.com/aurora-silicon/linux/pull/1173) → [#1650](https://github.com/aurora-silicon/linux/pull/1650) → [#2185](https://github.com/aurora-silicon/linux/pull/2185). The three Mesa readiness fixes apply independently to the public base. The tested game stack needs all three to get through adapter initialization and shader compilation.

## Hardware evidence

| Change                           | Control runs, FPS | Changed runs, FPS | Interpretation                                                                                                                                                              |
| -------------------------------- | ----------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kernel GPU completion inputs     | 18.26, 17.75      | 22.52, 22.61      | +25.3%. Runs grouped by kernel with a reboot. Both kernels passed 64 of 65 sync cases with one unsupported.                                                                 |
| vkd3d adapter policy             | 19.49, 19.60      | 23.36, 24.19      | +21.7%, control / change / change / control. The game loaded the exact DLLs built from pristine source and from the packaged patch alone.                                   |
| Automatic versus rated fan speed | 23.59, 25.25      | 26.44, 26.61      | +8.6%, control / change / change / control. GPU clock median 1.62 GHz throughout. Automatic fan assistance later rendered 26.79, 27.16 and 27.09.                           |
| Wine poll backoff                | 22.78, 22.70      | 24.22, 24.02      | +6.1%, change / control / control / change. Exact rebuilt candidate preserved 160-message ordering in both changed runs. Median pickup latency rose from 21–27 to 68–71 µs. |

The SMC fan targets were 5,349 and 5,777 RPM under sustained load on ewb245. After the game exited, the driver handed them back and both targets dropped to 3,177 and 3,431 RPM. The tested mode leaves the CPU power policy and GPU budget alone. The kernel candidate requires explicit opt-in with `aurora.m5_thermal_governor=2`. The Mac returned to ewb234 after the trial.

[Full-run results with mapped driver, DLL hashes and frame-time percentiles](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/reviewed-runs.csv) · [Kernel benchmark series](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/benchmark-results.csv) · [Cooling and polling comparisons](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/fan-and-poll-results.csv) · [CPU cycles over the measured cooling windows](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/cooling-thread-cycles.txt)

## Scope and review findings

- Aurora's authenticated repository list contains `aurora-steam-native` and `fex`. The Proton packaging directory in the former carries the Wine and vkd3d patches. The application-independent Wine backoff is open for discussion about placement and its latency tradeoff. [Draft #14](https://github.com/aurora-silicon/aurora-steam-native/pull/14) · [Placement comment](https://github.com/aurora-silicon/aurora-steam-native/pull/14#issuecomment-6988678239)
- Existing Mesa #438 reached 100.8 → 178.1 FPS on the short native CS2 timedemo at 720p. Its render-clear heuristic applies across G17C. Its two-command batch limit is a CS2 profile. Sol approved it and noted that the clear heuristic tests plane 0. A nonzero-plane readback remains open. [Mesa #438](https://github.com/aurora-silicon/mesa/pull/438)
- FEX's shared guest-entry compilation and multiblock padding changes are merged, as is its signal restore fix. New field-offset and repeated-store trials did not demonstrate a repeatable gameplay gain. [FEX #3](https://github.com/aurora-silicon/fex/pull/3) · [FEX #4](https://github.com/aurora-silicon/fex/pull/4) · [FEX #13](https://github.com/aurora-silicon/fex/pull/13)
- The stage-prefix V2 lead from the screenshot did not reproduce here. CS2 baseline readings were 110.64 and 112.04 FPS versus 109.95 and 107.54 with V2. Cyberpunk was 22.52 FPS with V2 versus 22.52 and 22.61 on the control. The cluster-cache kernel trial also lacked a repeatable independent gain. The captured Wi-Fi failure does not establish a causal link to the cache change.
- Sol's fan review found partial fan handoffs and a dependency on budget telemetry. Both were fixed, reviewed again and trial-booted on the J716c. The vkd3d review requested a build from the proposed patch alone. The matched DLL run closed that issue. The Mesa coverage review caught a change in pass classification. The fix restored translucent passes and passed native mixed-coverage tests on both attachments.
- Hardware coverage is J716c/G17C. The single-sample epilog fix also affects G17G/G17S. The sampler review noted the regression test name says `HighHalf` although its operand comes from a high register. For the correctness fixes, measured outcomes are successful initialization, shader compilation and correct GPU readbacks.

## Follow-up on Vulkan device loss

Two normal launches lost their Vulkan device with a fragment queue still owing completion stamps. A one-shot kernel held the J716c render port awake during submission and added per-work-item completion counts for recovery. It finished four stock 4K runs, two with the reviewed vkd3d policy, and a 65-case Vulkan suite with 64 passes and one unsupported. The Mac returned to ewb234. The intermittent kernel fault remains open. [Evidence and trial patch](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/render-recovery/README.md)

A separate, reproducible vkd3d correctness fix is open as Aurora steam-native #16 from the reviewed branch `pr-prep/vkd3d-null-descriptor-types` at `582b76b` in the local Aurora steam-native checkout. The raw and typed descriptor sets require different null types on a split layout. The correction applies across applications and works independently of the device policy. [PR #16](https://github.com/aurora-silicon/aurora-steam-native/pull/16) · [D3D12 tests](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/render-recovery/descriptor-tests.txt)

## Placed-attachment compression

Sol approved the two-line G17C candidate on `pr-prep/j716c-placed-attachments` at `1c67c5100c6`. Native GPU readback was exact through a second live alias for color and for both depth/stencil planes. On the reviewed public Mesa build, two runs with compression rendered 22.36 and 24.64 FPS and two control runs rendered 24.11 and 23.73. In candidate / control / control / candidate order the means were 23.50 versus 23.92 FPS (−1.8%), with the pairwise direction reversing. This branch stays out of the performance PR batch.

The first control launch used an earlier coverage build. Its driver mapping is recorded in the CSV. The comparison uses the subsequent uninterrupted four-run sequence with the final coverage fix on both sides. The SHA-256 hashes of the mapped Mesa builds were `182984b172c525e9456743aea99314dea2a29368aef90b318380d834806a5172` (control) and `46986044740cc9faed99ff694f59e248c6152328867b56ec4c2fc57db46a8181` (compression).

## EFI cleanup

Trial slots ewb235–ewb242 were archived on the device under `~/ai/kernel-stage/efi-archive/cp2077-20261118` with a 24-file SHA-256 manifest. EFI free space was 10,665,984 bytes before cleanup. After installing ewb245 it had 149,594,112 bytes free. Recovery slots were retained.

4K frame times, synchronization and descriptors

## Cyberpunk 2077 frame time on J716c

The reviewed stack averaged 25.61 rendered FPS at 3840×2160 with the High settings and FSR2 Balanced. Reaching 40 FPS requires lowering average frame time from 39.05 to 25.00 ms. Trials below used kernel ewb245. VSync, frame generation and dynamic resolution were off. The resolution experiments use the same game benchmark and driver. [Reviewed stack results](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/prset-results.csv) · [Full game runs](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/game.csv)

## GPU timing

In a four-second sample spanning 108 presentation intervals, the average interval lasted 36.52 ms. Compute ran alone for 17.56 ms, rendering alone for 4.21 ms, and the two overlapped for 8.48 ms. The GPU had work in flight for 30.25 ms. During the remaining 6.27 ms, the next job spent 2.54 ms waiting on recorded fences and 1.62 ms between publication and GPU start. These are elapsed intervals. They include memory and execution stalls within jobs. GPU activity exceeded the 25 ms frame budget in all 108 intervals, ranging from 26.68 to 35.07 ms. The trace covers a faster section than the full benchmark. [Individual intervals](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/trace-per-frame.csv) · [Trace breakdown](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/stock-trace-stages.txt) · [Raw trace](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/stock-trace.zst)

## Internal resolution and output resolution

Two separately profiled runs on the control Mesa produced 1920×1080 scene targets. Both ran the same scene-sized compute shader with exactly 2,073,600 invocations per frame. Changing from 2880×1620 Quality to 3840×2160 Performance increased the sum of timestamped compute pipelines from 13.99 to 15.72 ms per rendered frame. One pass, shader hash `50abc64ab32cc447`, ran once per output pixel and increased from 1.47 to 2.51 ms. Other leading compute passes had nearly identical costs at the two resolutions. Pipeline timings can overlap. [Render target dimensions](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/matched-render-targets.csv) · [Per-shader timings and invocation counts](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/matched-shaders.csv)

| Output and FSR2 mode  | Unprofiled average FPS, both runs | Mean frame time |
| --------------------- | --------------------------------- | --------------- |
| 2880×1620 Quality     | 30.97, 30.68                      | 32.44 ms        |
| 3840×2160 Performance | 28.96, 28.98                      | 34.52 ms        |

The 2.08 ms difference held in both pairs. In a separate sweep keeping FSR2 **Balanced** and allowing both internal and output sizes to change, 720p, 1440p and 4K measured 51.77, 36.93 and 24.87 FPS respectively. Fragment and compute time increased with resolution while vertex time stayed near 3 ms across the sweep. All three had median GPU frequency 1.620 GHz. [Per-engine measurements](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/resolution-engines.csv)

Cyberpunk silently returned FSR2 quality code 0 for both spellings of Ultra Performance in this setup. At 4K it produced 1920×1080 scene targets. We excluded those runs from matched-input comparisons and changed the normal benchmark runner to verify the reported FSR2 preset. [Verification against saved game reports](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/preset-check.txt) · [Runner patch](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/verify-benchmark-preset.patch)

## Synchronization and shader selection

Sharing the last observed private timeline completion within vkd3d reduced Vulkan waits from 95.52 to 51.55 calls per presentation. Full-run frame rates averaged 25.03 FPS on control and 25.11 FPS on the candidate. The direction reversed between pairs. Both DLLs passed the queue-wait and fence-value tests. [Wait counts](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/observed-waits.csv) · [Correctness tests](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/correctness.txt)

Enabling G17C FP32 denormal preservation raised the reported D3D shader model from 6.0 to 6.5. Both drivers reported native 16-bit operations. The same three hot compute shaders executed on each variant, totaling 7.114 and 7.117 ms per frame respectively. The unprofiled control averaged 25.10 FPS versus 24.44 with the capability enabled. [Shader capability and CTS checks](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/shader-model-check.txt) · [Filtered GPU timestamps](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/sparse-shaders.csv)

## Compute compiler experiments

Restricting register use in texture-heavy compute shaders to 160 half-registers reduced compute from 26.49 and 26.46 ms to 25.74 and 25.73 ms per frame. Both pairs also reduced compute time in the native scene replay. In the full 4K Balanced game the controls averaged 25.24 FPS and the candidates 24.72 FPS. The candidate's elapsed frame time was higher in every ten-second section when averaged across repeats. [Game engine times](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/reg160-engines.csv) · [Time by benchmark section](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/register-sections.csv) · [Candidate patch](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/compute-registers160.patch)

A separate Mesa change moves the unsigned bounds calculation from each load offset to the descriptor limit, allowing same-width loads to share it. A captured 4×4×4 compute program included 434 global loads. Native replay compute times went from 24.99 and 25.19 ms to 24.43 and 24.48 ms. The change passed all 192 targeted Vulkan buffer robustness tests. [Replay measurements](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/replays.csv) · [Robustness results](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/compute-correctness.txt) · [Candidate patch](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/bounded-limit.patch)

The collection script for the first shader-model control exited before copying the results. The game's timestamped 16:55:09 report and frame CSV were recovered from the benchmark prefix. Both were written after that run started and before the next run started. The files retain their original timestamps.

## Descriptor buffers

The initial G17C trial enabled application-managed Vulkan descriptor buffers, with power-of-two record sizes for vkd3d. In 4K Balanced runs it measured 26.13 and 25.79 FPS against controls of 25.58 and 25.37 FPS. Its D3D12 descriptor tests passed 313 checks and confirmed vkd3d selected this backend. The larger Vulkan suite then found four YCbCr sampler array failures. The stride field could hold at most 255 bytes, while a multiplanar array element could occupy 256 or 384. The corrected build widens that field and preserves the original maximum record size for ordinary descriptor sets. [Initial test results](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/descriptor-correctness.txt) · [Array failures](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/descriptor-array-regression.txt) · [Corrected trial patch](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/descriptor-buffer-wide.patch)

One control attempt ended with a heap-corruption message before producing a game report. The driver mapping identified the control build, the engine counters had stopped advancing, and the kernel recorded no GPU recovery. Only completed runs enter the FPS comparison. [Aborted control log](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/aborted-control.txt)

After the stride fix, each of the two corrected builds passed 283 targeted Vulkan checks, with 24 reported unsupported and zero failures. Both passed the 313 D3D12 checks again. [Corrected builds’ validation](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/repaired-descriptor-checks.txt)

Across four full-game pairs, the bounds change averaged 24.99 → 25.37 FPS at 4K Balanced. The paired savings were 0.21, 0.17, 1.93 and 0.09 ms. The mean was 0.60 ms and the median 0.19 ms. Compute engine time fell from 26.45 to 26.02 ms per frame and fragment time from 10.95 to 10.75 ms. All eight runs had a 1.620 GHz median GPU clock. [Engine measurements](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/bound-engines.csv)

## Combined full-game result and review

At 3840×2160 High with FSR2 Balanced, the corrected descriptor-buffer candidate plus shared bounds checks averaged 25.21 → 26.59 FPS across three matched pairs. Mean frame time fell from 39.67 to 37.61 ms. The three savings were 2.55, 2.06 and 1.56 ms. The mean of each run's 95th-percentile frame time fell from 44.39 to 42.33 ms. The corrected descriptor-buffer change on its own measured 24.99 → 25.10 FPS across two pairs, with one faster and one slower. The combined driver passed 1,626 supported descriptor-buffer CTS cases and skipped 3,806 unsupported cases. [Paired measurements](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/paired-results.csv) · [CTS results](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/combined-descriptor-cts.txt)

A subsequent control trace completed. The combined trace attempt stopped rendering and the process logged the same heap-corruption message seen earlier on a control. It produced no game report or GPU events in the four-second capture. We excluded both trace attempts from the paired FPS comparison. Attribution of the startup failure remains open. [Control trace](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/final-control-stages.txt) · [Combined attempt](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/aborted-combined.txt)

The public bounds branch built independently, passed 192/192 targeted buffer robustness cases on J716c and received Sol approval. The initial descriptor-buffer review identified edge cases for sparse buffers, null converted images and large immutable sampler layouts. The revised standalone branch passed the descriptor-buffer CTS group and a native test covering each of those cases. [Bounds PR](https://github.com/aurora-silicon/mesa/pull/455) · [Bounds CTS](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/public-bounds-cts.txt) · [Revised descriptor-buffer CTS](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/round2-cts.txt) · [Native test output](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/round2-test.log)

After Sol approved the descriptor-buffer fixes, the published code was rebuilt on the same game integration. Four combined runs in control/candidate/candidate/control order averaged **25.84 → 26.76 FPS**, saving 1.11 and 1.55 ms in their pairs. Four descriptor-only runs in candidate/control/control/candidate order averaged **24.94 → 25.34 FPS**, saving 0.53 and 0.71 ms. All eight reports confirmed 3840×2160 and FSR2 Balanced, with frame generation, VSync and dynamic resolution off. The test confirmed the loaded driver path in every run. [Reviewed timings](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/reviewed-results.csv) · [Engine times](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/reviewed-engine-times.csv) · [Standalone descriptor-buffer PR](https://github.com/aurora-silicon/mesa/pull/456)

The revised driver also passed all 313 D3D12 descriptor checks. The native test additionally verified that all 384 bytes of a three-plane descriptor were deterministic. Both PRs target Aurora Mesa's aurora-wip and apply independently. After benchmarking, the machine booted ewb234 and returned to the graphical desktop with Steam and Wi-Fi connected. [D3D12 results](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/reviewed-d3d12.txt) · [Native test](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/reviewed-native-tests.txt) · [Review ledger](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/review-ledger.txt) · [Desktop check](https://weirdware.io/aurora/cp2077-j716c-2026-11-18/frametime/returned-desktop.txt)

Native T2 · first-pass stack comparison

```
{
  "combined": {
    "driver": "t2-prs-plus-twelve",
    "sha256": "59918ded6f4079fd19a145bcd83218179e3987c51d933fe58bbce85a0bbe9da7",
    "passes": [
      {
        "run": "20261118-224433-tier-final-252-prs-plus-twelve-T2-p1",
        "average_fps": 31.256484985351562,
        "min_fps": 26.927757263183594,
        "p99_ms": 39.05,
        "frames": 2006
      },
      {
        "run": "20261118-224614-tier-final-252-prs-plus-twelve-T2-p2",
        "average_fps": 31.840024948120117,
        "min_fps": 27.80805778503418,
        "p99_ms": 37.66,
        "frames": 2044
      },
      {
        "run": "20261118-224745-tier-final-252-prs-plus-twelve-T2-p3",
        "average_fps": 31.67363166809082,
        "min_fps": 27.44011116027832,
        "p99_ms": 38.36,
        "frames": 2034
      }
    ]
  },
  "pr_control": {
    "driver": "t2-open-pr-control",
    "sha256": "effcd9b26abf4334563244a4822a3120552ece2f542a4575593ec7647a9caa6c",
    "passes": [
      {
        "run": "20261118-224951-tier-final-252-pr-control-T2-p1",
        "average_fps": 30.163734436035156,
        "min_fps": 26.127260208129883,
        "p99_ms": 39.71,
        "frames": 1937
      },
      {
        "run": "20261118-225132-tier-final-252-pr-control-T2-p2",
        "average_fps": 30.043609619140625,
        "min_fps": 26.474496841430664,
        "p99_ms": 39.26,
        "frames": 1930
      }
    ]
  },
  "method": "https://github.com/aurora-silicon/mesa/issues/457",
  "linux_prs": [
    2190,
    2207,
    2208,
    2209,
    2210
  ],
  "mesa_baseline_prs": [
    450,
    451,
    452,
    455,
    456
  ],
  "mesa_additional_open_prs": [
    370,
    372,
    375,
    386,
    388,
    393
  ],
  "combined_local_patch_count": 12,
  "test": {
    "hardware": "J716c Apple M5 Max, 40 GPU cores, 128 GB, AC power",
    "tier": "Cyberpunk 2077 Steam 2.5, T2 2560x1600 native TAA, High",
    "comparison_pass": "Pass 1 from a cool machine. Report all passes and add a third when the first two differ by more than 1%.",
    "order": [
      "combined",
      "pr_control"
    ],
    "kernel": "7.3.0-ewb252+",
    "kernel_source": "b3445d72ba377dc651986e7c01e476fb899d530a plus ../linux-cooling.patch (including trial hotspot fan mode 2 and telemetry)",
    "mesa_control_git": "23d6a246f152342acd0f52c18a6e1be3469a616c",
    "mesa_combined_source": "same as control plus novel.patch",
    "fex": "9ea0fbee8, ARM64EC",
    "proton": "GE-Proton11-9 aarch64",
    "vkd3d": "223075587 plus aurora-steam-native #15 and #16"
  },
  "first_pass_deltas": {
    "historical_baseline_fps": 26.023738861083984,
    "historical_baseline_kernel": "7.3.0-ewb234+",
    "historical_baseline_run": "20261118-211547-tier-opt-control-T2-p1",
    "total_fps": 5.232746124267578,
    "twelve_mesa_fps": 1.0927505493164062,
    "twelve_mesa_percent": 3.6227296445461077
  },
  "thermal": {
    "note": "Combined pass 2 has partial fan telemetry after the monitoring session resumed. All benchmark frame CSVs are complete.",
    "combined": {
      "first_sample_die_C": 52.696,
      "first_sample_rpm": [
        0,
        0
      ],
      "pass1_window": "Approximate scored interval from frames.csv modification time minus reported benchmark duration",
      "scored_samples": 32,
      "min_rpm": [
        0,
        0
      ],
      "max_rpm": [
        5362,
        5797
      ]
    },
    "pr_control": {
      "first_sample_die_C": 51.978,
      "first_sample_rpm": [
        1349,
        1461
      ],
      "pass1_window": "Approximate scored interval from frames.csv modification time minus reported benchmark duration",
      "scored_samples": 32,
      "min_rpm": [
        1077,
        1414
      ],
      "max_rpm": [
        5373,
        5794
      ]
    }
  }
}
```

Seven Mesa PRs · individual and combined tests

## Cyberpunk T2 on Mesa with reviewed PRs removed

Removing #460, #461, #466 and #468 together from Mesa daily lowered native T2 from **31.33 to 29.99 FPS** on the J716c. All four adjacent game pairs favored daily. The mean paired loss was **1.35 FPS (4.30%)**, with a paired 95% interval of **1.19 to 1.50 FPS** across the four pairs. [Game output](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/game-runs.csv) · [Comparison](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/summary.json)

| Mesa on Linux ewb252                    | Full runs | Average FPS | Mean of run p99 frame times |
| --------------------------------------- | --------- | ----------- | --------------------------- |
| Reviewed daily, e59727e7a4fc            | 4         | 31.33       | 38.54 ms                    |
| Daily without #460, #461, #466 and #468 | 4         | 29.99       | 39.83 ms                    |

Each run used native 2560×1600 High with FSR, dynamic resolution, frame generation, VSync and ray tracing off. Both fans stayed above 99% of target throughout the sampled scoring windows. The median sampled GPU clock was 1,620 MHz in every run. Drops in the 22-frame 4K FSR2 Balanced PR replay came from a different workload and base. [Fans and clocks](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/thermal-summary.csv) · [Method and source verification](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/method.md)

DRM counters over the middle of each run put fragment work at roughly 11.29 ms/frame on daily versus 12.12 ms/frame with the four removed. Compute moved from 22.02 to 23.05 ms/frame. These engine times overlap. [Engine counters](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/four-engine-times.txt)

## Image clears in #462

Each driver ran four rounds. A GPU timestamp brackets 32 single-layer clears per size after warmup. All four components of every pixel and both untouched layers matched the CPU reference. [Test source](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/image-clear.c) · [All rounds](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/clear-times.csv)

| Bytes cleared per operation | Without #462 | With #462 | Time change |
| --------------------------- | ------------ | --------- | ----------- |
| 4 KiB                       | 2.39 µs      | 2.55 µs   | +6.9%       |
| 256 KiB                     | 2.32 µs      | 2.14 µs   | −7.6%       |
| 4 MiB                       | 14.72 µs     | 11.23 µs  | −23.7%      |
| 16 MiB                      | 44.38 µs     | 37.09 µs  | −16.4%      |

The 4 and 16 MiB operations were faster in every round with #462. The two smaller sizes had overlapping timing ranges. A separate native T2 trace recorded 4,593 uncompressed clear calls on a four-layer 2560×1600 R32\_UINT image and 1,531 on a 1280×800 R32\_SFLOAT image. The profiler reached its note limit, so these are counts from part of the run. [Game clear calls](https://weirdware.io/aurora/cp2077-t2-pr-review-2026-11-19/game-clear-paths.txt)

Register pressure · synthetic versus game results

## J716c native T2 shader experiment, November 19

The workgroup-aware register budget cut median GPU time per dispatch by 44.6% in a sustained register-pressure microbenchmark with exact readback. The full Cyberpunk benchmark averaged 31.076 FPS on the reviewed Mesa daily and 31.131 FPS on the candidate. The 0.055 FPS difference is smaller than the observed control-to-control variation. The candidate remains experimental.

## Benchmark

The M5 Max ran kernel `7.3.0-ewb252+`. Both AArch64 drivers were built from the same public Mesa daily commit `e59727e7a4fcae8b94c6bd1bacac4f5fcbf9ebf4` with the same cross configuration. The candidate differs only in the Asahi register allocator. The control was a fresh build of the reviewed daily source. Each run verified the driver mapped by the game process. Cyberpunk 2.5 ran the project’s native 2560×1600 T2 preset on the internal panel using `nov17-pr-null-profile`, with VSync, ray tracing, frame generation, dynamic resolution and upscaling off.

| Run order | Driver    | Average FPS | Minimum FPS | 99th percentile frame time | Compute engine ms/frame |
| --------- | --------- | ----------- | ----------- | -------------------------- | ----------------------- |
| 1         | Daily     | 31.018      | 26.49       | 39.59 ms                   | 21.99                   |
| 2         | Candidate | 31.102      | 27.01       | 38.90 ms                   | 22.07                   |
| 3         | Candidate | 31.161      | 27.11       | 38.84 ms                   | 22.20                   |
| 4         | Daily     | 31.134      | 26.75       | 38.93 ms                   | 21.98                   |

The two candidate-minus-control pairs measured +0.084 and +0.027 FPS. Both fans reached zero in the first control's scoring window. They slowed in the remaining runs, and all four had median GPU frequency 1,620 MHz. GPU engine intervals can overlap. [Per-run results](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/results.csv) · [Thermal samples](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/thermal.csv) · [Game output and mapped drivers](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/t2-abba.txt)

## Compiler change and focused check

Mesa #461 caps registers for texture-heavy compute on G17C. The candidate rounds the corresponding thread budget down to a whole number of fixed-size workgroups for shaders that use shared memory. It uses the extra registers only where Mesa's occupancy table predicts the same number of whole workgroups. In the original 251 captured compute inputs, five produced different binary hashes. All five had fewer instructions and fewer static spills and fills. In the 512-lane example, fills fell from 548 to 296 and scratch storage from 708 to 516 bytes. The host Asahi compiler tests reported 1,188 passes and one skip, with one additional test disabled. [Candidate patch](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/workgroup-register-budget.patch) · [Compiler results](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/corpus.csv) · [Test log](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/host-compiler-tests.txt)

The standalone Vulkan test uses 64 workgroups of 512 lanes. Each lane fetches 32 four-component integer texels, communicates with a neighboring lane through shared memory, and writes a result checked against a CPU oracle. Each of eight short trials and eight sustained trials verified all 32,768 outputs. The short version timed eight dispatches after one warm-up. Its per-driver medians were 21.20 and 15.03 µs. The sustained version used 128 warm-ups and 256 timed dispatches per trial, with medians of 20.76 and 11.50 µs. The measured interval includes the execution barriers between dispatches. GPU clocks were under normal driver control. [Short trials](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/hardware-ab.txt) · [Sustained trials](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/hardware-ab-long.txt) · [Sustained harness changes](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/long-microbench.patch) · [Cross-built drivers, harness and source](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/j716c-workgroup-ab.tar.zst)

## Native T2 profile

A separate run used a diagnostic VKD3D build in its own Wine prefix. The profiler lowered average FPS to 25.95. The shader times below rank optimization candidates on the daily Mesa control. Instrumentation and cross-engine overlap prevent adding the times directly to predict a change in game FPS. Measurements use complete profiler intervals inside the scoring window.

| Compute shader     | Workgroup | GPU ms/frame | Dispatches/frame |
| ------------------ | --------- | ------------ | ---------------- |
| `239f823cec42ad4f` | 4×4×4     | 2.575        | 2.00             |
| `ba3c66b73ef6e54d` | 8×8×1     | 2.300        | 1.00             |
| `bf1419cda6f5d9a8` | 6×1×1     | 1.024        | 35.06            |
| `483a2234a288d613` | 8×8×1     | 1.011        | 1.00             |
| `56921c0ddd701202` | 16×16×1   | 0.751        | 1.00             |

The two 8×8 shaders at 2.300 and 1.011 ms have closely related SPIR-V. Each contains two loops, six image fetches, nine explicit-LOD samples and four image writes. A shared improvement in their texture loops could reach both passes. The 4×4×4 shader executes twice per frame and contains shared-memory synchronization, subgroup operations and texture sampling. At the measured daily rate, gaining 5 FPS requires saving 4.46 ms of elapsed time per frame. Gaining 10 requires 7.83 ms. [Timed shader list](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/profile-cs.csv) · [Raw interval snapshots and profile configuration](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/native-profile.tar.zst)

## Reproducing the active shaders on framework

The native T2 capture recorded 657 compute compiler inputs, including programs compiled during loading. Both compilers successfully recompiled every input. Five inputs changed binary hash. All 116 shader IDs in the scored compute profile matched a captured compiler input and its full SPIR-V BLAKE3 digest. Every one of those 116 produced the same compiled hash on both drivers. This accounts for the flat game result despite the sustained microbenchmark gain. [Native compiler comparison](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/native-compiler.csv) · [GPU time joined to compiler statistics](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/native-targets.csv)

Start with the two related 8×8 shaders. Both use 159 half-registers and produce 29 static spills, 33 fills and 72 scratch bytes in daily Mesa. Test whether shortening the live ranges around the loop's texture reads removes reloads while preserving occupancy. The 4×4×4 shader is an independent lead. It uses 159 half-registers with only two fills, which makes register spilling a lower priority for that shader. These are proposed experiments. Timing each on T2 will determine its value.

On `framework`, the disposable source, native compiler replay executables, NIR captures and SPIR-V modules are under `/home/ewb/aurora-m5/gpu-max/cp2077-offline-shaders`. The capture hook ran in a separate device driver and is available as a [diagnostic patch](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/capture-only.patch). To reproduce the three daily compiler results on the build host, run the following from that directory.

```sh
./replay-hot-base t2-captures/cs-d5f93c49.nirbin
./replay-hot-base t2-captures/cs-aba7ba89.nirbin
./replay-hot-base t2-captures/cs-ffd986ff.nirbin
```

On `ewb-m5`, the per-process test drivers and harness live under `~/ai/cp2077-bench/jg/mesa/t2-wg-{control,candidate,bench}`. Run `bash ~/ai/cp2077-bench/jg/mesa/t2-wg-bench/run-ab-long` for the sustained check. The Mac returned to its desktop on ewb252 with the benchmark lock available. [Handoff check](https://weirdware.io/aurora/cp2077-offline-shaders-2026-11-19/handoff.txt)

Native T2 · full optimization notebook

## J716c native T2 optimization experiments

The control is a fresh AArch64 build of Mesa e59727e7a4fc on kernel 7.3.0-ewb252+. T2 is the game's native 2560×1600 benchmark on the internal display with upscaling, frame generation, ray tracing, dynamic resolution and VSync disabled. The uninstrumented screen used the same Proton and FEX configuration and verified each loaded Mesa path.

## Retained result

The original retained Mesa candidate combined shared record addresses with a register-allocation change for consecutive texture samples. In the six-run comparison before Sol review with fixed fans on ewb252, the reviewed daily build scored **31.237 FPS**, shared record addresses alone **32.043**, and both changes together **32.455**. The directly measured combined gain is **1.218 FPS**. The original +10 target is **41.26 FPS**. The combined test ICD on the Mac is `/home/ewb/ai/cp2077-bench/jg/mesa/next10-satsampleevictwide/icd.json`. To reproduce, run `cd ~/ai/cp2077-bench/jg && bash t2-opt/screen-one next10-satsampleevictwide verify-combined`. [Both changes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-with-satfield.patch) · [Three-way comparison](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/three-mesa-exact.csv) · [Fan measurements](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-three-mesa.csv)

After Sol review, both compiler changes have independent public PRs. On the daily stack the revised pair averaged **32.283 FPS** against **32.129 FPS** for shared addresses alone. On the public game base, the isolated gains were **1.15 FPS** for shared addresses and **0.59 FPS** for revised allocation. [PRs, run orders and corrected ICD](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/public-prs/results.md)

The earlier shared-address comparison gave 31.26 FPS on reviewed daily and 32.455 with shared addresses alone. All three four-run crossover averages favored the change. These two experiments used different time windows. [Shared-address patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satfield.patch) · [Fixed-fan game results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satfield-steady-fans.txt) · [Fan measurements](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-steady-fans.csv)

## Where the next frame time is going

At identical High settings, the retained build scored **32.46 FPS at 2560×1600** and **42.54 at 1920×1200**. In the measured middle of the scene, the extra pixels added about **6.21 ms of compute**, **3.33 ms of fragment** and **0.07 ms of vertex** time per frame. Render and compute overlap. Two indirect 8×8 compute shaders and one 4×4×4 volume shader together took **5.37 ms per native frame** in a separate instrumented run. The capture identifies the volume shader’s actual output as a 320×200×96 uncompressed RGBA16F image on all 24 sampled dispatches. All 13 non-null input textures of the major full-resolution fragment lighting pass were already compressed. [Resolution crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resolution-diagnostic.txt) · [Engine counters](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resolution-engines.txt) · [Per-shader timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resolution-profile-delta.csv) · [Volume output](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-output-descriptor.txt) · [Fragment lighting inputs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-descriptor-heaps.txt)

## First candidates

| Build                                                               | T2 average FPS | Hardware or compiler finding                                                                                                  |
| ------------------------------------------------------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Daily before candidates                                             | 31.73          | 11.234 and 11.279 µs per 128-workgroup dispatch in the texture-loop microbenchmark                                            |
| Loop-invariant motion aware of sampled-shader register limit        | 31.31          | The captured 8×8 shaders used 24 static reload sites each, down from 33                                                       |
| Larger register budget in sampled loops                             | 31.42          | Removed all 33 reloads from each shader. The synthetic workload took 8.822 and 8.813 µs per dispatch and passed full readback |
| Daily after candidates                                              | 31.25          | Mean of the two control runs was 31.49 FPS                                                                                    |
| Single conditional select on the effective address for robust loads | 30.76          | Standalone exploratory run                                                                                                    |

The directly instrumented 8×8 compute shader ba3c66b73ef6e54d took 2.136 ms per rendered frame on daily and 2.451 ms with the larger register budget. Its sibling 483a2234a288d613 took 0.899 and 1.101 ms. These measurements used a separate profiling prefix. The texture-loop speedup does not establish a T2 win. The enclosed microbenchmark compares every result with a CPU oracle.

The af9f6fe4 fragment program in the native T2 capture corresponds to game shader 89bfe6a4a3a0c886. The daily compiler replay reports 8,297 instructions, 114 spills and 114 fills. Render timings in render-daily.csv include only records with four independently owned profiler timestamps. The large shader's end slot was reused by the application, so it has no direct duration in that table. Percentages refer only to included samples.

The old scene replay lost the device on the control and on an experimental driver. Performance comparisons above use live game runs. The shared daily stack has not been modified by these experiments.

## Shared record addresses

For a bounded field at saturating byte offset x+k, the patched compiler checks x against the descriptor size minus the complete field tail, using saturating subtraction. It computes one record address that nearby fields can share. A failed check still selects a properly aligned address in the driver's zero page.

The candidate/control/control/candidate crossover scored **32.06 / 31.73 / 31.22 / 32.28 FPS**. Both pairs improved, by **0.33 and 1.06 FPS**. The mean was **32.17 against 31.475 FPS**, a gain of **0.695 FPS**. This is the first retained game gain in this series. The separate screening score was 32.37 FPS. No instrumented game run contributes to those averages.

Both drivers returned all 8,192 expected words on the record-field readback. The candidate took 2.731 and 2.733 µs per dispatch against 2.776 and 2.740 µs on daily. Eight focused buffer robustness CTS cases passed on the candidate. See satfield.patch, satfield-crossover.txt, thermal-satfield-crossover.csv and fields-and-remaining.txt for the source and records.

## Render geometry and tile traffic

The submitted primitive hint selected one tiler group on 15,872 sampled renders and four on 14,696. All 191 samples of the large full-screen lighting draw selected one. These counts cover sampled submissions across the entire run. The group setting governs tiling. Linux also uses the same hint to set a fragment auxiliary flag. This experiment changes both settings.

On the retained compiler, disabling the hint throughout the game scored 31.55 FPS in the standalone T2 screen. Using matching shaders and kernel completion timestamps, the large lighting draw took a mean of 2.168 ms with the existing hint (18 samples), and 2.254 ms with four groups (17 samples). The timestamp joins independently agreed exactly in 2,777 and 2,820 other draws respectively. The game uses a depth comparison on this draw. Some pixels can therefore keep the prior colors in both RGBA16F targets, even though the vertex shader emits a triangle that covers the screen.

The small triangle test alternates the height by one row to keep separate render passes. It measures 80 draws per batch and checks every output pixel. Across the four-run crossover, the warmed median at 128×64 was 46.51 µs on the retained compiler and 54.60 µs with the hint disabled. At 2560×1600 the medians were 51.98 and 49.68 µs. The unchanged eight-instance case varied from 48.47 to 52.59 µs across drivers. See geometry-micro.txt, linked-geometry-control.csv and linked-four-groups.csv.

The new 24-frame gfxreconstruct capture on kernel ewb252 and the retained Mesa build could not replay even on its capture driver. Its first validation replay returned VK\_ERROR\_DEVICE\_LOST. Live T2 and focused readbacks supply the measurements above.

## Other candidates

Initializing the compressed-storage metadata without filling undefined image pixels passed 28 format cases each for plain, mutable and aliasable storage images, including compute-first reuse. Its T2 result was 32.18 FPS. Batching adjacent four-byte update commands reduced their isolated cost from 1.07 µs to 0.42 µs in batches of four, but scored 31.95 FPS in T2. Extending the buffer fold to additional address forms scored 31.87, and specializing mutable uniform-buffer descriptor offsets scored 31.96. None earned a place in the retained build.

## Image traffic and compute groups

The two captured 8×8 lighting kernels together took about 3 ms per frame. A sustained 16 MiB texture-loop test with 524,288 invocations also favored extra registers, but the 144- and 184-register game screens both scored below 32 FPS. Root-table uniform DMA shortened some captured fragment programs and passed the fragment readback. It scored 31.85 FPS against a fresh 32.14 FPS control. [Register experiments](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/wave-screen.txt) · [Uniform readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fragment-uniform-readback.txt) · [Uniform timing](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fragment-uniform-screen.txt)

Extending storage compression to the tested half-float mip chains passed sampling, compute and transfer checks. The two candidate runs averaged 32.28 FPS and the two retained-driver controls averaged 32.26. Combining two independent 8×8 workgroups into one 128-lane launch preserved all 524,288 output words and improved the large texture-loop test. Its game screen was 32.12 FPS, against 32.02 FPS for the retained driver in the same sequence. Neither experiment justifies adding a measured gain to the total. [Mip-chain crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/mip-crossover.txt) · [Group readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/group-shape-micro.txt) · [Group timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/group-shape-screen.txt)

Filling compressed clear tiles in physical memory order passed format checks. Across four game runs the candidate averaged 31.92 FPS and the control averaged 32.41 FPS. In a separate use-tracing run 7,076 full-width color attachment discards led to an explicit render-pass clear of the same image. Folding that initialization into the render-pass clear passed readback and reduced the cost of the discard-and-render microbenchmark, but the standalone game screens scored 32.11 and 31.95 FPS. [Physical ordering](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/physical-clear-crossover.txt) · [Trace counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/discard-render-counts.txt) · [Render and format readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/render-init-checks-screen.txt)

## SIMD atomics

Aggregating shared and global integer atomics from active SIMD lanes cut the synthetic dispatch from 4.56 to 2.10 µs. Each trial verified all 32,768 output words, including unique global and workgroup tickets under divergent lane masks. The uninstrumented T2 crossover averaged 30.93 FPS for the candidate and 32.38 for the retained driver. The optimization changed 30 of 657 captured compute programs and caused five to fall back to a compilation without a constant program. In the most expensive case static spills and fills rose from 2/2 to 93/132. Keeping a floating comparison separate when the ballot's left operand is an immediate restored the constant program and the original spill counts. Its first game screen scored 32.13. [Counter test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/subgroup-atomics.txt) · [Crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/atomic-crossover.txt) · [Corrected compiler screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/group-order-screen.txt)

## Texture dimensions, load scheduling and depth rejection

Using the descriptor's cached dimensions for level-zero and dynamic-mip size queries passed null and mip-based view readbacks. The dynamic-mip candidate averaged 32.28 FPS over two runs. The interleaved retained-driver runs averaged 32.235 FPS. Reordering complete groups over 8×8 tiles and grouping independent memory reads with similar consumption distances both had promising individual screens. Together they averaged 32.17 FPS against 32.145 FPS, with the candidate losing the first pair. Neither crossover supports adding to the retained gain. Early depth rejection for side-effect-free, read-only-depth discard shaders passed the visible, occluded and discarded pixel checks. Its game screen scored 31.70 FPS. [Texture query crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/extent-crossover.txt) · [Combined scheduling crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/combined-load-crossover.txt) · [Depth checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/earlyz-readback.txt)

## Current T2 engine timing

Two four-second trace slices on ewb252 and the retained driver covered frame intervals averaging 33.51 and 28.37 ms. GPU timestamps covered 28.95 and 24.08 ms of each interval after accounting for overlap between render and compute. Of the idle time, 2.01 and 1.96 ms overlapped an unresolved recorded fence, while 1.35 and 1.24 ms fell between publication and GPU start. A CPU recording of the game's main thread showed repeated Wine message polling, time queries and yields. [First trace](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/timeline-stages-1.txt) · [Second trace](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/timeline-stages-2.txt) · [Last signaling fences](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/timeline-blocking-fences.txt) · [CPU sample](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/timeline-main-cpu.txt)

Limiting the driver to eight native commands per ioctl scored 32.32 FPS against a single 31.67 FPS control. The two-command arm exited in userspace with heap corruption before producing a score. The cause is unresolved. The batch-limit experiment is excluded from the retained build. [Submission experiment](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/submit-geometry-screen.txt)

## Threadgroup memory

In the measured 4×4×4 shader, 24 scalar coefficients in threadgroup memory are accessed in a different order from their declared layout. A trial Mesa compiler pass assigns a physical layout in order of first use when every access resolves to a fixed word, and asks NIR to vectorize adjacent accesses. The microbenchmark checks cross-lane reads, writes, barriers and a shared atomic. The four runs verified every output word and averaged 4.82 µs for the retained build and 3.69 µs for the trial. T2 scored 31.82 FPS. [Readback and GPU times](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/shared-words-readback.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/shared-words-screen.txt)

## Dispatch dependencies and constant data

Two refinements to tracking tile attachments scored 31.87 and 32.05 FPS against a 31.97 FPS control. Each passed 64 targeted Vulkan cases with one unsupported case. Allowing independent indirect compute dispatches to overlap reduced the focused test from 3.11 to 0.56 µs per dispatch. All 16,384 words matched and all 36 supported indirect-dispatch CTS cases passed. T2 scored 32.08 FPS. [Tile tracking](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/tilehistory-screen.txt) · [Exact producer](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/tileord-screen.txt) · [Indirect dispatch readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/indirect-dispatch-readback.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/indirect-dispatch-screen.txt)

A positive compiler proof that a compute shader cannot read the group count let the driver skip its direct-dispatch count upload. The candidate passed 248 cases, with 78 unsupported. T2 scored 31.96 FPS. Smaller constant programs sped up a shader with fixed coefficients in the focused test. T2 scored 31.96 and 31.74 FPS for the two register limits against 31.92 FPS for the retained driver. [Count tests](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/count-upload-cts.txt) · [Count upload T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/count-upload-screen.txt) · [Constant program T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/cprog-screen.txt)

## GPU progress markers

A private instrumented build of the benchmark's D3D12 translator counted at least 410,624 marker-in writes and 410,624 marker-out writes over one launch and T2 run. At least 41,984 marker-in and 1,024 marker-out writes were requested during active rendering. The counter reported the first occurrence and each multiple of 1,024 per bucket. The total can undercount by up to 1,023 per bucket. [Marker census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/wbi-census.txt)

The driver with native Vulkan marker support passed all 156 marker CTS cases and scored 31.83 FPS. A second build recorded adjacent markers into a table in the command buffer and issued the ordered stores from one GPU work item. On the 256-marker test this reduced GPU time from 1.14 to 0.32 µs per write. With an explicit transfer dependency every four writes the cost fell from 1.15 to 0.60 µs. The test checks repeated addresses and untouched words. All 156 CTS cases passed again. T2 scored 32.14 FPS. Both screens used the ordinary game DLL. [Reference CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/marker-ref-cts.txt) · [Reference T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/marker-ref-screen.txt) · [Batched correctness and timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/marker-ordered-check.txt) · [Batched T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/marker-ordered-screen.txt)

## Scheduling texture samples across branches

Extending the compiler's geometry-stage loop scheduling to compute allowed it to issue independent texture samples together across side-effect-free branches. The focused test checked 8,192 output words per run and saw GPU time fall from 7.14 to 5.78 µs. The candidate scored 32.35 FPS in its first T2 screen. The interleaved control/candidate/candidate/control sequence scored 32.34, 31.93, 32.26 and 31.94 FPS. Restricting a second experiment to small groups around one branch, including non-loop branches, scored 31.84 FPS. [Focused test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/loop-sampling-readback.txt) · [Full crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/loop-sampling-crossover.txt) · [Second experiment](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/branch-sampling-screen.txt)

A twelve-second T2 sample separately counted work billed to game and desktop DRM clients. The game used 4,054 ms of fragment time and 8,864 ms of compute time. Hyprland used 87 and 83 ms respectively. Xwayland and Weston registered zero engine time during this interval. [Per-client counters](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/display-client-engines.txt)

Combining bounds checks for several aligned fields preserved readbacks, including partial records. On the four-field probe the candidate grew the shader from 441 to 525 instructions and slowed it from 2.71 to 3.36 µs. Its T2 screen scored 31.64 FPS. [Field checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fieldaffine-check.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fieldaffine-screen.txt)

## Subgroups and CPU command recording

Folding the first-active-lane operation for provably full 32-lane subgroups reduced a focused compute shader from 75 to 68 instructions. The test also exercised divergent and returning lanes and checked 131,072 words per run. Dispatch time fell from 3.02 to 2.81 µs. Fourteen supported CTS cases passed, and the T2 screen scored 31.56 FPS. [Subgroup readback and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fullsimd-check.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fullsimd-screen.txt)

An eight-second trace on the retained driver logged 41,636 compute command submissions from the game context. Only 67 carried an explicit input sync object. The kernel converted none of those inputs to firmware waits. The count excludes ordering dependencies internal to the queue. During the same interval, the main game thread spent CPU cycles in Wine syscall dispatch, time queries and yields. Several worker threads sampled inside Mesa's shader compiler and graphics command encoder. [Compute inputs by context](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-input-phases.txt) · [CPU symbols](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/all-workers.txt) · [CPU libraries](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/worker-dso.txt)

## Tile programs, register cache and 3D lighting

Reusing identical tile programs for the ordinary and partial render paths lowered recording cost to 1.85 µs per pass from 2.18 µs in the 80-pass draw test. T2 scored 31.92 FPS. Reusing matching tile programs across passes in the same command buffer reduced recording cost to 1.68 µs from 2.12 µs. It passed all 64 supported targeted CTS cases and scored 32.17 FPS. The pass trace counted 70,683 successful continuations and 88,375 breaks for changes in geometry, many in the game's mip chains. [First recording test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/tiletwins-record.txt) · [Second recording test and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/tilelocal-record.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/tilelocal-screen.txt) · [Pass trace](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pass-merge-reasons.txt)

Changing the traversal order of independent 4×4×4 lighting groups preserved all 73,920 checked words in each dispatch test, including a nonzero dispatch base. Median time went from 5.19 to 5.21 µs and T2 scored 31.91 FPS. Restricting register-cache allocation hints to nearby compute ALU consumers scored 31.81 FPS. [Lighting readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-readback.txt) · [Lighting T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-screen.txt) · [Register-cache readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/near-cache-check.txt) · [Register-cache T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/near-cache-screen.txt)

An earlier floating-point control simplification and a hardware minimum/maximum lowering scored 31.78 and 31.86 FPS respectively. The specialized lowering reduced the test shader from 89 to 81 instructions. Both candidates passed 102 supported min/max/clamp CTS cases. [Exact floating-point results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fpmin-readback.txt) · [CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fpmin-cts.txt) · [First T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fpuses-screen.txt) · [Second T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fpmin-screen.txt)

## Packed-float array targets

The game allocates a 512×256, 32-layer, six-level B10G11R11 image and a 1024×1024 three-layer image with storage, sampled, color and transfer usage. Both were uncompressed. Enabling compression alone returned zeros after the first compute store. The corrected driver rebases scalar views on their selected layer, describes the array stride only in layered PBEs, and emits the native array extent alongside the compressed mip fields. The focused checks exercised whole-array and rebased views at three mip levels, alternate layers, exact storage and sampled reads, raw transfer reads, partial fills, blending, and preservation of an adjacent subresource after allocation reuse. [Initial failure](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packedarray-check.txt) · [Scalar views](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-layer2-check.txt) · [Array views and blending](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-layered-view-check.txt)

The corrected ordinary-array candidate initially scored 32.51 FPS. The first four-run sequence averaged 32.265 on the candidate and 32.165 on the control. A variant that also compressed alias-capable packed arrays passed a test that rendered through one aliased image and checked data through the other, including two 2048×2048 layers. It scored 31.94 FPS. [Ordinary array screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-full-screen.txt) · [First crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-full-crossover.txt) · [Aliased readbacks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-alias-check.txt) · [Aliased T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-placed-screen.txt)

## Other texture experiments

Packing a 2D view's width, height and mip count into its existing software descriptor word allowed robust integer texel fetches to check both dimensions and the level from one load. The candidate passed all 32,768 words per run with nonzero view bases, divergent valid and invalid coordinates, and null descriptors. T2 scored 32.20 FPS. A separate compiler trial that branched around invalid fetches returned zeros for an in-bounds texel and was rejected before game testing. [Texel readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fetch-and-view-check.txt) · [Explicit level queries](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/query-limits-check.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/viewlimits-screen.txt)

Mapping consecutive compute lanes to 2×2 texel quads instead of rows passed all 31,680 outputs in each focused test with nonzero dispatch base and workgroup-shared reads. On alternating builds the dispatch took 2.43–2.46 µs. T2 scored 31.82 FPS. [Readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/local-quads-check.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/local-quads-screen.txt)

The reverse crossover averaged 32.255 FPS on the ordinary-array candidate and 32.055 on the control. Across eight runs the apparent gain was 0.15 FPS. **The compressed-array change is rejected for data corruption and contributes zero retained FPS.** An arbitrary-bit transfer test exposed 2,768 mismatches out of 31,459 packed texels. The daily driver already has the same issue for a single-layer packed image; its uncompressed array passed. Replacing the readback conversion with integer arithmetic preserved NaNs as NaNs but still returned canonical payloads, with 2,709 mismatches. A separate conservative Mesa patch keeps transfer-capable G17C B10G11R11 images uncompressed. In the focused test it preserved all words at three mips on both single-layer and array images and passed the blended rendering test. [Second crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-full-crossover2.txt) · [Arbitrary packed words](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-raw-check.txt) · [Daily single-layer reproduction](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/daily-packed-raw-check.txt) · [Integer readback experiment](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-raw-integer-check.txt) · [Correctness patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-transfer-correctness.patch) · [Fixed readbacks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-copy-fix-check.txt)

## Memory and fabric clocks

With T2 running, the CLPC reported a GPU activity request and an honoured memory state of 6 with fabric state 2. With the retained driver and ewb252 the same streaming shader used in the earlier low-bandwidth investigation sustained approximately 575 GB/s for four seconds. The earlier 90 GB/s limit was absent. [Bandwidth and controller readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fabric-bandwidth.txt)

## Compute queues and compiler controls

The independent-queue prototype verified 167,772,160 words per run on independent submissions followed by a joined copy. Its T2 process exited in userspace with a heap error before writing a score. The driver is excluded and the cause is undetermined. [Queue check](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-siblings-check.txt) · [Game log](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-siblings-screen.txt)

A compiler trial recomputing arithmetic with only immutable uniform or immediate inputs scored 32.30 and 32.36 FPS against 31.56 and 32.14 on the retained driver. It produced identical binaries for all 1,380 captured native shader inputs. A second replay of 1,885 compute pipelines also found identical output for every compiled program key. The apparent 0.48 FPS gain therefore cannot be attributed to a change in the tested shaders. Extending physical register copy elimination to compute changed 60 program keys and passed both readback probes. It scored 31.89 FPS. [Uniform arithmetic crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/uniform-arithmetic-crossover.txt) · [Binary comparison](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/shader-binary-comparison.txt) · [Copy elimination checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-copies-check.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-copies-screen.txt)

Clamping each fetched coordinate independently at level zero let the texture unit start before the result's combined bounds check. It passed the focused view tests and scored 32.27 FPS in one T2 screen. The packed-float transfer correctness fix scored 31.99 FPS. Its exact-readback test sources and shader headers are archived together. [Texture checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texel-axis-clamp-check.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texel-axis-clamp-screen.txt) · [Packed-float T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-copy-fix-screen.txt) · [Packed transfer test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/packed-transfer-test/single.c)

## Block-compressed texture streaming

The capture logged at least 182,912 buffer-to-image regions and 2.84 GB of compressed texture data over the whole launch. The first 20 seconds accounted for 150,016 regions. All sampled Vulkan calls contained one region. [Ten-second counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-upload-census.csv)

The streaming benchmark uploads BC1, BC4 and BC7 blocks to two layers at three mip levels, including padded rows, an unaligned-in-tile partial rectangle, and sentinel checks. Timing covers queue submission and drain for 32 uploads plus one readback, divided by 32. Across four alternating runs, a tile-ordered upload shader reduced the BC7 warmed median from 35.36 to 17.73 µs. T2 scored 31.67 FPS. A specialized aligned vector-copy shader reduced BC7 from 28.27 to 16.45 µs in a separate experiment and scored 32.04 FPS. [Source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-stream-upload.c) · [Tile-order readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-upload-check.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-upload-screen.txt) · [Vector readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-vector-compiled-check.txt) · [Vector T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-vector-screen.txt)

Combining small uploads to distinct mip levels into a single GPU dispatch reduced the warmed medians for BC1/BC4/BC7 from 33.24/33.10/38.84 to 18.93/18.32/20.22 µs per fourteen-region upload set. The test compared seven mips, two layers, partial overwrites and CPU padding against the expected bytes. T2 scored 31.96 FPS. These three independent improvements to texture streaming have no verified game gain. [Mip-tail source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-mip-tail.c) · [Readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-tail-check.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/bc-tail-screen.txt)

## Consecutive render passes and descriptor writes

CPU decoding of the 24 captured frames identified 4,772 submitted dynamic render instances. Within individual command buffers, 1,674 adjacent pairs shared their render area, layer count and view mask and had only state commands or ordinary barriers between them. Of the stored attachments reused by the exact same view in such pairs, 1,150 were loaded, and none used CLEAR or DONT\_CARE. This census measures opportunities visible through an immediate same-view overwrite; shader accesses, aliasing and subresource equivalents represented by different views require separate analysis. [Pair summary](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/adjacent-attachments.txt) · [Counts by view format](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/adjacent-attachments.csv) · [Analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/count-adjacent-attachments.py)

After the first presentation in the capture there were 96,203 non-null uniform buffer address descriptors and 96,203 null uniform texel-buffer descriptors. The former usually covered 256 or 512 bytes. The latter repeatedly encoded the same 128 output bytes. [Descriptor census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/descriptor-census.txt)

## Independent repeat of the retained shader change

With the order reversed, the daily / shared-address / shared-address / daily runs scored **30.99 / 31.89 / 32.65 / 31.20 FPS**. Both adjacent pairs favoured the change (+0.90 and +1.45 FPS). Combining both four-run crossovers, the four daily runs average **31.285 FPS**, the four candidate runs average **32.22 FPS**, and the measured gain is **0.935 FPS**. Each run in the reverse sequence began below 55 °C. [Reverse sequence](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satfield-reverse-crossover.txt) · [Fan and die readings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-fields-reverse.csv) · [Original sequence](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satfield-crossover.txt) · [Mesa patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satfield.patch)

## Fixed fan speeds

The four-run sequence used the rated speed of both fans. After spin-up the readings stayed at 5,333–5,367 and 5,759–5,801 RPM. Every run began below 55 °C. The shader candidate / daily / daily / shader candidate scores were **32.44 / 31.05 / 31.47 / 32.47 FPS**. Each pair favoured the shader change (+1.39 and +1.00 FPS), with means of 32.455 and 31.26 FPS. Its p99 frame times were 37.3 and 37.7 ms against daily’s 39.0 and 38.7 ms. Both fan targets were restored to automatic after the experiment. Across all three four-run comparisons, all six adjacent pairs favoured the shader change. The fixed-fan series leaves 8.805 FPS of the requested ten still to gain. [T2 scores](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satfield-steady-fans.txt) · [Fan telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-steady-fans.csv)

## Geometry follow-up

The daily kernel source already computes the four-group segment values 0x280540 and 4 and the minimum of 96 parameter-buffer pages. Its J716c configuration specifies the corresponding 3 MiB minimum. Those values match the J716c render-submission study. The next kernel experiment selects one tiler group independently of the fragment few-primitives bit on small, whole passes with five to eight primitives. The trial kernel and Mesa driver built. The kernel artifacts are verified in the device’s Linux home directory. The trial stayed on disk. The same-command census below found no remaining eligible passes in the sample. [Kernel patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/single-vertex-group-kernel.patch) · [Mesa trial including the shader improvement](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/single-vertex-group-mesa-with-satfield.patch) · [Kernel checksums](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel253-manifest.txt)

In the 24-frame capture, 862 adjacent same-geometry pairs loaded the identical attachment view tuple. Comparing complete view creation information uncovered zero additional duplicate-view tuples. In 72 pairs the image objects matched but the views differed. Samples used distinct array slices of an R32\_UINT texture. For the 862 exact matches, 620 pairs had only unrelated ordinary images transitioning from color attachment to shader read, two had an unrelated ordinary image transition from general to shader read, 216 had no layout or ownership transition, and 24 transitioned a depth/stencil attachment. The current driver already recognizes the unrelated-image case. These counts measure API sequences and do not by themselves establish how many physical stores the GPU executes. [View counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/render-view-equivalence.txt) · [Transition counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/render-merge-transitions.txt)

The descriptor writer trial reused the native null texel descriptor and directly wrote the native uniform address descriptor. It passed byte comparisons including output padding. Across 983,040 pairs per round its warmed CPU time fell from approximately 29 ns per pair to 4–6 ns. At the observed frequency of about 4,100 pairs per frame the isolated saving projects to about 0.10 ms of CPU work per frame. T2 scored 31.81 FPS. [Microbenchmark source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/descriptor-write.c) · [Byte checks and times](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/descriptor-write-check.txt) · [Game screen](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/descriptor-write-screen.txt) · [Trial patch including the shader improvement](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/direct-descriptors-with-satfield.patch)

The tiler microbenchmark is ready for ewb253. At the two frequently captured pass sizes, each round records eighty eight-triangle render passes and verifies every pixel. Both Mesa variants passed five rounds at 256×128 and 512×256 on each of two runs on ewb252. This tests the feature fallback and establishes the control workload. The existing kernel selects the same tiler mode for both builds. [Pixel checks and warmed times](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-tiler-ewb252-readback.txt) · [Source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/geometry.c)

## Rectangle primitive counts, tile bounds and clear geometry

The nominal eight-primitive upper bound from the first trace included an overcount in Mesa's internal rectangle topology. Mesa implements each clear rectangle as six triangle-list vertices. The bound treated it as six primitives. In a separate 24-frame capture there were 720 single-rectangle partial clears and 720 six-vertex scissored draws at 256×128 and 512×256. Each covered a 38×74 area. A microbenchmark recorded this clear/draw sequence and read back the cleared, drawn and untouched pixels. The kernel hint changed on all 320 sampled commands when the driver counted the emitted triangles. Both drivers passed every comparison. [Capture census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-draw-ops.txt) · [Analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-draw-ops.py) · [Count fix](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/meta-rectangle-count.patch) · [Microbenchmark](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-pair.c) · [Flag changes and readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-count-readback.txt)

With steady fans the count fix / retained shader / retained shader / count fix crossover scored 32.15 / 32.28 / 31.98 / 32.23 FPS, a mean difference of +0.06 FPS with one pair in each direction. A separate screen compared two ways of reducing the work per pass. Scissor-bounded tiling reduced the microbenchmark's submitted extent from 256×128 to 64×128. Drawing a single triangle for the rectangle clear reduced its vertex count and reused its vertex data within the command buffer. Both passed full-frame readback for fixed and changing rectangles on power-of-two and odd-sized attachments. All three drivers passed all 953 selected render-pass CTS cases. In the fixed-fan screen, retained shader / scissor-bounded tiling / clear triangle / retained shader scored 32.07 / 32.06 / 31.88 / 32.09 FPS. None of these results increases the retained T2 gain. [Count crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-count-t2.txt) · [Other two screens](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-alternatives-t2.txt) · [Tile-bound patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scissor-tile-bounds.patch) · [Triangle patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scissored-clear-triangle.patch) · [Changing rectangles](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-var.c) · [Pixel checks and submission sizes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-span-triangle-readback.txt) · [CTS results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-cts.txt)

Cyberpunk enabled sparse buffer residency on its Vulkan device. However, none of the 2,206 captured game SPIR-V modules contained a direct load from a PhysicalStorageBuffer pointer, including the two profiled 8×8 compute shaders and the large lighting fragment shader. The separate physical-pointer sparse-load lowering is therefore a poor target for these shaders. [SPIR-V census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/physical-load-census.txt)

## In-game geometry and upload counts

A live T2 diagnostic recorded the old and corrected primitive bounds on each sampled command. Across 5,776 whole, single-layer small passes previously bounded at five to eight primitives, all 5,776 had at most four and all received the few-primitives hint on ewb252 with corrected Mesa. The sample contained zero remaining passes in the proposed ewb253 range. The diagnostic FPS is excluded from performance comparisons. [Submission counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-in-game-counts.txt) · [Counter analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/count-rect-hints.py) · [Driver and run](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-in-game-census-run.txt)

In that instrumented game run the driver recorded 7,929,867 graphics root uploads and 933,888 compute root uploads by its last counter report, with zero identical-root reuses. Of 1,417,216 vertex and 1,417,216 fragment constant-data checks, zero and five respectively found nonempty data. Compute found 767 nonempty blocks in 933,888 checks. These counts include launch. [Raw counters](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/rect-in-game-census-run.txt) · [Root-reuse test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/root-reuse-checks.txt)

Combining native descriptor writes, tile-program reuse and removal of provably unused group-count uploads passed exact readbacks and 989 selected CTS cases, with nine unsupported. The fixed-fan candidate / retained / retained / candidate T2 sequence scored 31.94 / 32.40 / 32.42 / 32.14 FPS, a loss of 0.37 FPS. [Readbacks and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resource-prep-tests.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resource-prep-t2.txt) · [Fan telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-resource-prep.csv)

## M5 tile memory and shader precision

All 34,419 sampled render commands used 32×32 single-sample tiles. Color storage was 8 bytes per sample on 28,349 of them, 16 bytes on 3,631, and zero on 2,439. The submission records declared zero spilled color attachments. This describes allocation within a pass. It does not measure the bytes stored to or loaded from DRAM between passes. There were 4,529 whole streams with a single reported color target whose existing first-draw proof covered the target and whose submitted background operation was a clear. Most were full-screen passes or successive mip levels. [Submission census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/active-tile-geometry.txt) · [Analysis script](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/count-tile-geometry.py)

Of 2,199 SPIR-V modules in the native capture, only two explicitly declared half precision. None directly decorated a value with RelaxedPrecision. The three timed lighting shaders had neither an explicit half type nor a RelaxedPrecision decoration on a value. This narrows the scope for using M5’s higher FP16 throughput while preserving the game’s requested precision. [Shader census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/shader-precision.txt) · [Analysis script](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/count-shader-precision.py) · [Apple’s M5 shader-core analysis](https://developer.apple.com/videos/play/tech-talks/111431/)

When the existing driver proved that the first opaque draw covered the entire single-sample, single-color imageblock on G17C, a trial background program performed no color operation. The actual imageblock allocation, main store and partial-render reload remained intact. The microbenchmark alternated full and one-row-short render areas with loads and contrasting clear colors. All pixels and all 953 selected render-pass cases passed. The trial took 50.06 versus 57.365 µs per pass at 2560×1600 and 53.225 versus 48.86 µs at 256×128 (eight warmed rounds per build and size). The first steady-fan candidate / retained / retained / candidate crossover scored 32.39 / 31.97 / 32.01 / 32.19 FPS. [Trial patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/covered-tile.patch) · [Test source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/covered-tile.c) · [Readback and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/covered-tile-check.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/covered-tile-t2.txt) · [Fan telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-covered-tile.csv)

A separate compute trial uploads only the root-descriptor prefix statically reachable by eligible direct shaders. Its standalone direct and indirect tests verified 8,192 and 16,384 words and used the same byte counts as the control. Of 379 selected CTS cases, 292 passed and 87 were unsupported. The first fixed-fan crossover scored 32.21 / 32.15 / 31.98 / 32.54 FPS, a candidate difference of +0.31. The microbenchmark did not establish whether Cyberpunk exercised the shorter upload. [Patch including the retained shader change](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-root-prefix-with-satfield.patch) · [Readbacks and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-root-prefix-check.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-root-prefix-t2.txt)

The following diagnostic counted a shorter compute root on at least 14,336 dispatches. At least 896,000 took the full upload with native uniform DMA, and 68,608 took it through another guard. Counts are per bucket, logged on first use and every 1,024 events. Its FPS is excluded. A second driver calculates the union of the shader prefix and every root-relative DMA byte range. [Live dispatch counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/root-footprint-census.txt) · [DMA trial including the retained shader change](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-root-dma-with-satfield.patch)

The M5 compute register trial releases a physical ALU operand in a divergent block only if neither its own later instructions nor any later block read any of its halves. The added proof is limited to the forward-only suffix after all backwards edges. Recompiling 1,885 captured compute pipelines on the host changed 853 of 1,234 shared program keys, including both profiled 8×8 lighting kernels. Instruction, register and spill/fill counts for both kernels stayed the same. On hardware, the focused subgroup, branch-sampling and atomic programs each passed readback on both builds. The selected CTS cases had 57 passes and 91 unsupported. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/last-register-read.patch) · [Compiled program comparisons](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/last-register-read-corpus.txt) · [Hardware checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/last-register-read-check.txt)

The native macOS device-tree capture records four 10-core masks and the same maximum supported GPU frequency in each of the four tables, 1.62 GHz. In the first four covered-tile T2 runs the 164 positive firmware frequency readings on Linux all reported 1.62 GHz. One utilization reading above 20% coincided with a zero frequency reading. The sampled clocks offer no evidence that Linux held the GPU at a lower active frequency. [Firmware samples and table maxima](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pstate-ceiling.txt) · [J716c GPU identity and tables](https://weirdware.io/home/ewb/aurora-m5/gpu-max/captures/M5MAXGPU-20261030T132258Z/max-gpu-summary.json)

Accounting for root-relative native DMA shortened a directly measured compute upload from 1,192 to 176 bytes per dispatch. The direct and indirect readbacks passed. All 292 supported cases out of 379 passed. [Upload sizes and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-root-dma-check.txt)

Reversing the covered-tile crossover gave 32.33 / 32.17 / 32.29 / 32.47 FPS (retained / trial / trial / retained). Both reversed pairs favored the retained driver. Across eight runs, skipping the tile background averaged 32.26 FPS versus 32.195, or +0.065 FPS. The tested tile work did improve the full-resolution microbenchmark, but the game difference changed sign with run order. It contributes zero confirmed additional FPS. [Reverse T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/covered-tile-reverse.txt) · [Fan telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-covered-reverse.csv)

## Buffer copies during the benchmark

Between the first and last sampled full-resolution lighting draw, 34,341 of 51,982 reported compute dispatches used binary f4b77f6c. Recompiling the saved NIR reproduces that exact binary, a nine-instruction, sixteen-byte vector copy from the Vulkan meta driver. Counts measure frequency, not time spent. In a separate 24-frame API capture, 2,589 submitted single-region copies requested 416 bytes and 700 requested 864 bytes. Of 2,220 adjacent copy pairs, 2,173 had contiguous source offsets in the same buffer, but only 12 pairs also had contiguous destination offsets in the same destination buffer. [Dispatch counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/game-compiler-binary-join.txt) · [Compiled shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/copy-shader-binary.txt) · [Saved shader IR](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/copy-shader-nir.txt) · [Transfer sizes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/buffer-copy-shapes.txt) · [Adjacent ranges](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/contiguous-buffer-copies.txt)

A small aligned-copy trial launches a precompiled vector-copy program with an exact grid for up to two SIMD groups. The readback checks every copied and untouched word for aligned, misaligned and over-limit operations, with different source contents each submission. All 24 supported buffer-to-buffer CTS cases passed, with five unsupported. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-buffer-copy.patch) · [Source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-buffer-copy.c) · [Readbacks and timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-buffer-copy-check.txt) · [CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-buffer-copy-cts.txt)

The compute register release trial scored 32.05 / 32.04 / 32.35 / 32.13 FPS in candidate / retained / retained / candidate order, a mean difference of −0.105 FPS. [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/last-register-read-t2.txt) · [Fan telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-register-last-read.csv)

The broader compute-root upload trial scored 31.81 / 32.19 / 32.13 / 32.13 FPS in candidate / retained / retained / candidate order. The 1,016-byte reduction in the direct test translated to a −0.19 FPS mean difference in T2. [Game crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-root-dma-t2.txt) · [Telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-root-dma.csv)

Batching aligned copies into a workgroup-local job table shortened a 416-byte copy from 1.651 to 1.143 µs with a dependency every four copies. For 864 bytes the times were 1.665 and 1.577 µs. All checks covered the entire destination allocation, including untouched guard words. An isolated aligned 1,024-byte copy took 2.882 µs with batching versus 1.758 µs on the retained driver. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/batched-buffer-copies-with-satfield.patch) · [Checks and timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/copy-table2-check.txt) · [CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/copy-table-cts.txt)

## Lighting inputs and on-chip reuse

An audit of every image-read site and the intervening upload found a single current-pixel fetch from operand 106. The 864-byte copy feeds three offsets read by the lighting shader. Two of those vec4s changed in every one of the 24 submissions. [Actual shader and copy dependencies](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-pair-audit.md)

An exact binary comparison identified the 123,572-byte lighting shader in both captured Vulkan module handles, 1769 and 1935. All 14 of its static integer texel fetch instructions use integer fragment XY at mip zero without a texel offset. The shader also contains other texture operations. Over 24 submitted frames the immediately preceding full-resolution pass rendered to a separate RGBA16F image and used the same depth view. This makes the previous color and the shared depth candidates for a closer examination of dependencies. [SHA-256 matches](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-module-match.txt) · [SPIR-V fetch analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-pixel-fetches.txt) · [Actual attachment sequence](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-pass-views.txt)

CD Projekt Red’s M5 Max example used 2336×1460 output and dynamic MetalFX rendering at 50–80% in Dogtown. Its reported 60 FPS uses a different scene and internal pixel count from the fixed 2560×1600 T2 run. [CD Projekt Red’s Cyberpunk session](https://developer.apple.com/videos/play/wwdc2026/356/)

The buffer-copy and texture-issue screen scored 32.44 and 32.30 FPS for its surrounding retained controls. Direct small copies scored 32.13, table-batched copies 32.33 and the texture-issue trial 31.99. The register and copy microbenchmarks have not added to the retained game gain. [Five game runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/buffer-copy-texture-t2.txt) · [Fan telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-copy-texture.csv) · [Texture tests](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-issue-check.txt)

Decoding each submitted lighting draw's actual 144-byte push constant block and descriptor heap (including 9,432 captured mapped-memory updates) gives 13 distinct 2560×1600 textures plus one 1×1 descriptor addressing the driver's zero page. The same 14 addresses recur on all 24 draws. Buffer device addresses for aliased Vulkan memory are a separate mapping on this stack and do not by themselves identify the image views. Between the preceding full-size color write and the lighting draw, the first frame also issues an 864-byte buffer copy and transitions eight images, including the preceding color. [Descriptor records](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-descriptor-heaps.txt) · [Submitted state](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-state.py) · [Heap decoding](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-textures.py)

A live recording-time diagnostic matched the same fragment program by its native binary hash. Across 72 lighting draws, texture operand 106 matched the immediately preceding draw's sole color backing address, operand 59 matched the current depth attachment backing address and operand 65 matched the GPU zero page. The previous color address changed across draws. Separately, all 13 non-null descriptors at all 24 captured submissions had the G17C hardware compression bit set. The live diagnostic samples driver-visible memory while recording. A production render-pass transformation would have to handle descriptor updates and preserve the intervening copy and image dependencies. [72 address comparisons](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-live-addresses.txt) · [Submitted descriptor formats and compression bits](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-descriptor-heaps.txt)

The reverse compute-root-prefix series scored 32.45 / 31.91 / 32.19 / 32.16 FPS in retained / candidate / candidate / retained order. Across eight runs the candidate averaged 32.2125 versus 32.185 FPS, a difference of +0.0275. The direction reversed with run order. [Reverse game runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/root-prefix-reverse-t2.txt) · [Fan telemetry](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-root-prefix-reverse.csv)

The isolated two-draw color test writes a spatially varying RGBA16F intermediate and adds a vector to each pixel. The split path renders the intermediate to a texture, fetches it in the second draw and writes the final image. The fused path blends the same values in a single rendering instance. At 2560×1600, median warmed GPU times were **199.38 and 111.86 µs** per pair, respectively, across 12 rounds per path. All four channels of every output pixel matched the CPU oracle. This measures one additive color link on the retained driver. Cyberpunk's full lighting shader, depth, second color and intervening work are additional costs. [Microbenchmark](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pixel-link.c) · [GPU measurements](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pixel-link-gpu.txt)

Giving independent short copies their own SIMD groups reduced 416-byte transfers from 1.65 to 0.625 µs each at four copies between barriers. The 864-byte case fell from 1.67 to 0.727 µs. Exact readback and all 24 supported copy cases passed. The fixed-fan full game crossover scored 32.25 / 32.31 / 32.29 / 32.41 FPS in candidate / retained / retained / candidate order, or +0.03 FPS. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/wave-buffer-copies-with-satfield.patch) · [Readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/wave-buffer-copy-check.txt) · [CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/wave-buffer-copy-cts.txt) · [Game](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/wave-buffer-copy-t2.txt)

Packing the two mip-zero bounds comparisons into the halves of one subtraction preserves null descriptors, invalid coordinates and nonzero view bases. The CPU compile replay changed 818 of 1,236 shared compute program keys. The fixed-fan game crossover gave 32.09 / 32.32 / 32.41 / 32.61 FPS, a difference of −0.015 FPS. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pixel-bounds-with-satfield.patch) · [Hardware checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pixel-bounds-check.txt) · [Game](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pixel-bounds-t2.txt)

Across the 2,199 shader files, 416 modules unpack half-floats and 54 pack them. None of the three specifically timed lighting shaders used these operations. Several full-screen passes do use neighborhoods of texels from the same image. A half-resolution shader has ten static fetches from one texture in one basic block and nine from a second. Two full-resolution shaders each contain four fetches from one texture and five from another in one basic block. [Half-storage counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/half-storage.txt) · [Pass census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pixel-fetch-passes.txt)

A nine-tap stencil used a different source value at every pixel and weighted each tap separately. Sharing row and column bounds checks across taps passed the 32,768-word readback and six supported CTS cases (eight unsupported). The fixed-fan candidate / retained / retained / candidate T2 sequence gave 32.07 / 31.87 / 32.13 / 32.25 FPS. Both pairs favored the change, averaging +0.16 FPS. A reversed run is needed to resolve this small difference. [Compiler patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/stencil-axis-with-satfield.patch) · [Microbenchmark](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/stencil-check.c) · [Hardware results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/stencil-check.txt) · [Full game](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/stencil-t2.txt)

Giving scratch-backed compiler values a lower eviction cost eliminated 167 spill instructions and 106 reloads across 1,380 captured shaders. The primary lighting fragment still contained 114 of each. All 57 supported register CTS cases passed (91 unsupported). Fixed-fan T2 scored 31.89 / 32.09 / 32.33 / 32.06 FPS in candidate / retained / retained / candidate order, a loss of 0.235 FPS. [Compiler and corpus](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/spill-corpus.txt) · [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/clean-spill-with-satfield.patch) · [Hardware checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/clean-spill-check.txt) · [Game](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/clean-spill-t2.txt)

Joining Linux fences with their producers' GPU end stamps and host retirement events accounts for 0.45 and 0.41 ms per frame of otherwise idle time between the producer finishing and the host observing completion in two trace slices. Another 0.05 ms in each slice elapsed between the completion event and the last required fence signal. These figures cover only jobs for which the latest fence matched a GPU producer. In the 23 complete intervals of the API capture, 1,131 submissions combined command buffers with a single signal semaphore and no Vulkan fence. [Timing method](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/completion-latency.py) · [Matched timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/completion-latency.txt) · [API submission counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/queue-signal-counts.txt)

## Resolution scaling and the volume lighting pass

With the same retained driver, fixed fan speeds and T2 quality settings, 1920×1200 / 2560×1600 / 2560×1600 / 1920×1200 scored **42.36 / 32.63 / 32.28 / 42.72 FPS**. The game result confirmed each render size and all four runs had upscaling and frame generation off. The difference of 43.75% in pixel count saved approximately 7.3 ms per frame. Across the middle 47 seconds of each run, estimated game-client compute time went from 21.41 to 15.20 ms/frame, fragment from 10.91 to 7.59, and vertex from 2.79 to 2.72. These engine times overlap. The lower-resolution diagnostic contributes zero toward the native FPS target. [Runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resolution-diagnostic.txt) · [Game process engine times](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resolution-engines.txt) · [Analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resolution-engines.py) · [Fan log](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-resolution.csv)

The reverse texture-check series measured 32.34 FPS on the retained build before the candidate's render queue underwent GPU recovery on its next run. Both MMU banks reported no fault and the firmware attributed the failure to render queue 18. There is no score or complete reversed series. The retained build verified 131,072 words after recovery and ran the full game again at 32.27 FPS. The trial is excluded. [Attempt](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/stencil-reverse-t2.txt) · [Kernel log](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/stencil-reverse-kernel.txt) · [Readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/after-recovery-check.txt) · [Subsequent T2 control](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/post-recovery-game.txt)

The single-signal Mesa trial exported one application completion inside an eligible kernel submission. A two-queue Vulkan test checked all 96 writes after each of seven successive timeline completions, on each build. All 28 selected semaphore/fence CTS cases passed. The game process logged heap corruption and stopped producing GPU work before it produced a score. The subsequent unmodified retained build completed T2. The source of the failure is unresolved. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/single-signal-with-satfield.patch) · [Two-queue test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/queue-timeline.c) · [Hardware results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/one-fence-check.txt) · [Game log](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/one-fence-launch-failure.txt)

An unnormalized point sampler using a hardware border and a normalized variant using reciprocal texture dimensions both produced the expected 32,768 output words in the nine-tap RGBA32\_UINT stencil. The ordinary, non-null level-zero runs took 2.51–2.54 µs for robust integer fetches, 2.48–2.49 µs for pixel-coordinate sampling and 2.51–2.52 µs for normalized sampling. At a rebased level three, integer fetch was faster than either alternative. This experiment gives little reason to change the production sampler path. [Three-way comparison](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/border-stencil-gpu.txt) · [Sample shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/normalized-border-stencil.comp)

The native capture created five 320×200×96 two-mip RGBA16F 3D images with storage, sampled and transfer usage. Exact shader-byte matching identifies one direct 80×50×24 dispatch of shader 239f823cec42ad4f in every captured frame. Its 4×4×4 local size covers exactly 6,144,000 invocations per dispatch. Those matching dimensions suggest a volume target, although the API creation records alone do not identify its bound write view. Both 8×8 shaders dispatch indirectly in the same capture. [Capture census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-volume-grids.txt) · [Byte matching and command analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compute-volume-grids.py)

Resolving the volume shader's actual 56-byte push-constant block and the storage descriptor at push word 5 plus one confirms that both static writes target a **320×200×96 uncompressed 3D image**. All 24 submissions had those dimensions and the compression bit clear. The two resolution-specific, instrumented game profiles identify three shaders with the largest time differences. The two indirect 8×8 shaders took 2.112 and 0.934 ms/frame at native resolution, versus 1.103 and 0.402 ms/frame at 1920×1200. The 4×4×4 volume shader took 2.324 versus 1.397 ms/frame. Instrumentation changes frame rate, so only uninstrumented game runs count toward the target. [Actual storage descriptor](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-output-descriptor.txt) · [Descriptor decoding](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-output-descriptor.py) · [Shader timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/resolution-profile-delta.csv)

A two-dispatch hardware test used the volume pass's exact 80×50×24 grid. It wrote every RGBA16F voxel, then combined the current and adjacent depth slice. A 2D atlas allowed the same coordinates and values to be tested with hardware compression on and off. For spatially correlated data the warmed medians were 0.493 ms for the plain atlas and 0.418 ms for the compressed atlas. For pseudorandom data the medians were 0.492 and 0.519 ms. The ordinary uncompressed 3D image took 0.491 and 0.495 ms, respectively. All four channels of all 6,144,000 voxels matched the CPU oracle in each of 48 rounds. The compression bit was read from each descriptor. The atlas is a measurement proxy. Cyberpunk's actual 3D image layout, contents and remaining shader work determine any in-game gain. [Source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-layout.c) · [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-layout.comp) · [GPU results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-layout-gpu.txt) · [Warmed medians](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-layout-medians.txt)

The nearest barriers around every volume dispatch switched image 6863, base mip 0, from sampled to writable and back. The trimmed capture preserved its 49,152,000-byte base mip before the first recorded frame. This allocation is also bound to image 6825. A separate GPU copy test uploaded the preserved RGBA16F pixels, exchanged whole depth slices, and checked 24,576,000 half-float channels per round. The warmed medians were 0.303 ms for the ordinary 3D image, 0.305 ms for an uncompressed 2D atlas and 0.200 ms for the compressed atlas. Each compressed run beat its adjacent uncompressed run. These figures measure a coherent slice copy of the captured initial data. They do not establish the compression policy on macOS, or the savings in the game’s 2.324 ms lighting shader. [Layout transitions](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-barrier-window.txt) · [Capture extraction](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/extract-volume-snapshots.py) · [Image hashes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-snapshot-inventory.txt) · [Vulkan test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-copy.c) · [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-copy.comp) · [GPU results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-copy-gpu.txt) · [Medians](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-copy-medians.txt)

Balancing four floating-point minima or maxima feeding a single ordered comparison changed the binary of 31 of 657 captured compute shaders and kept total instruction count fixed. The two native 8×8 lighting variants were among them. The focused program tested all 65,536 combinations of 16 inputs against two thresholds, including NaNs, infinities and both signed zeros. All 131,072 words matched on both builds. The first native T2 order was 32.43 / 31.98 / 32.32 / 32.06 FPS (candidate at either end). The reverse order was 32.03 / 32.05 / 31.89 / 32.39 (retained at either end). The candidate averaged 32.1075 against 32.18 FPS. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/balanced-reduction-with-satfield.patch) · [Changed shader binaries](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satbalancedmin-compute-diff.csv) · [Readback](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/balanced-reduction-readback.txt) · [T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/balanced-reduction-t2.txt) · [Reverse order](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/balanced-reduction-reverse.txt)

The native Metal volume probe uses a private, two-mip 320×200×96 RGBA16F texture pair, 4×4×4 local groups, a GPU blit upload, and the same slice permutation and readback as the Vulkan test. It alternates Metal's GPU-optimized-contents request off/on/on/off. The public property expresses a request. A native GPU capture can show the resulting compression traffic. The Rust harness type-checked for arm64 macOS. Its Metal shader and GPU timing require a native run. On macOS, from the manifest directory run `cargo run --release --locked -- /path/to/6863.rgba16f`. [Metal probe](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/metal-volume/src/main.rs) · [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/metal-volume/src/slice-copy.metal) · [Manifest](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/metal-volume/Cargo.toml) · [Apple’s M5 compression and occupancy counters](https://developer.apple.com/videos/play/tech-talks/111431/)

The 4×4×4 volume shader also writes several scalar workgroup-memory slots in a conditional arm and overwrites them on the way to the next barrier. Keeping only stores that could be observed changed five of 657 captured compute binaries and removed nine instructions from this volume shader (4,915 → 4,906). Testing included a read between writes, partial control paths, two cross-lane barriers, and a shared atomic. The two drivers returned all 131,072 words and the candidate passed 19/19 focused CTS cases. The fixed-fan native T2 crossover scored 32.10 / 32.15 / 32.14 / 32.16 FPS, or −0.015 FPS for the compiler change. [Patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/overwritten-shared-with-satfield.patch) · [Compute corpus](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/satsharedoverwrite-compute-diff.csv) · [Test shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/overwritten-shared.comp) · [Readback and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/overwritten-shared-check.txt) · [Game](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/overwritten-shared-t2.txt)

Giving the Linux true 3D volume its actual two-mip allocation and testing the base level matched all 24,576,000 channels in each of eight further rounds. The GPU descriptor reported the texture uncompressed. This is the Linux control for the Metal volume probe. [Two-level control](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-two-mips.txt)

A separate 16-inch, 40-core M5 Max measurement gives a reference beyond the game's dynamic-resolution presets. Notebookcheck reports 62.7 FPS in Automatic power mode and 63.1 FPS in High Power at 2560×1440 Ultra. Its GPU analysis describes the native macOS test and the publication explicitly identifies upscaling as disabled. Our native T2 uses 2560×1600 High. A difference between those results cannot be assigned to any one pass or driver feature. [16-inch power-mode results](https://www.notebookcheck.net/Apple-s-fastest-laptop-starts-to-show-its-age-Apple-MacBook-Pro-16-2026-M5-Max-Review.1250821.0.html) · [Upscaling settings](https://www.notebookcheck.net/Despite-emulation-Apple-M5-Max-brute-forces-its-way-to-smooth-AAA-Windows-gaming.1260498.0.html)

## Volumetric fog and texture gathers

Changing only VolumetricFogResolution from High to Low at 2560×1600 on the retained driver reduced shader 239f823cec42ad4f from 6.139 million to 1.024 million invocations per rendered frame and from 2.3734 to 0.4592 GPU ms/frame. The two indirect 8×8 lighting shaders together took 2.998 ms at High and 3.533 ms at Low. The two complete instrumented runs scored 26.65 and 27.99 FPS. These measurements identify a quality-dependent workload and do not count towards the driver gain. [High profile](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-banks-profile-satfield.csv) · [Low profile](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fog-low.csv) · [Low settings run](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fog-low-diagnostic.txt) · [Fan log](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-fog-low.csv)

On each of 24 native High dispatches, the volume shader had a 320×200×96 uncompressed RGBA16F texture bound for its explicit level-zero sample as well as an uncompressed output of that shape. The sampled descriptor alternated between two addresses. A separate integer-coordinate 3D fetch used a 32³ texture. The 3×3 maximum in this shader used a 256×128 single-layer image. Its short lighting path writes RGBA (0, 0, 0, −1000). The trimmed output snapshot held that exact value in 321,536 of 6,144,000 voxels (5.23%). The snapshot preceded the recorded draws and shared an allocation with another image. It cannot measure live branch frequency. [All bound textures](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-texture-inputs.txt) · [Descriptor decoder](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-output-descriptor.py) · [Captured pixel counts](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-early-values.txt) · [Pixel analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-early-values.py)

The Metal test can also capture one warmed dispatch each with GPU-optimized contents requested off and on. To collect both on macOS, pass an existing empty directory as the second argument with Metal capture enabled. The harness logs the native texture's allocation size, verifies the readbacks, and marks the two traced timings. Run without the directory for performance comparisons. The capture path type-checks against the arm64 macOS API. Native GPU execution and inspection in Xcode remain outstanding. [Harness](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/metal-volume/src/main.rs) · [Apple capture API](https://developer.apple.com/documentation/metal/capturing-metal-commands-programmatically)

On the M5 Max the four adjacent scalar texture samples in the first 8×8 lighting shader reused the same four-register destination window. No disjoint free window existed at any of those allocations. Asking the allocator to prefer other occupants for eviction gave the samples four distinct windows at the same occupancy, taking this shader from 954 to 1,006 static instructions. Across 657 captured compute shaders, 40 binaries changed, with 570 additional instructions in total. The focused 8×8 sampled workload verified 8,192 integral outputs per run and improved from 5.904/5.903 to 5.178/5.176 µs. In separate instrumented game runs, GPU ns per invocation in the two native 8×8 lighting shaders changed from 0.7623 to 0.7655 and 1.3928 to 1.4419. [Allocation census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-free.txt) · [Compiler trial](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-with-satfield.patch) · [Changed programs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-corpus.csv) · [Test shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks.comp) · [Hardware test](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-readback.txt) · [Trial profile](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-banks-profile-satsampleevictwide.csv)

Only one timed compute shader in the 24-frame API capture had a direct grid, at least 256 lanes in a 2D group, texture gathers and no observed workgroup-sharing operations. Shader 56921c0ddd701202 used 16×16 groups and contained six static gathers of a 2×2 neighborhood and six integer-coordinate fetches. It took 0.7482 GPU ms/frame at High. An isolated float gather/fetch benchmark used the same 1280×800 output, API group size and operation counts. Each run checked 1,024,000 output words, including logical workgroup and lane identities. At 256, 128 and 64 physical lanes per workgroup the two trials took 37.955/39.292, 38.115/37.969 and 40.306/40.719 µs respectively. Splitting to 64 lanes was slower in both comparisons. [Capture census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-grid-census.csv) · [Census code](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-grid-census.py) · [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-grid.comp) · [Vulkan harness](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-grid.c) · [Readbacks and timing](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-grid-check.txt) · [128-lane trial](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-grid-128-with-satfield.patch)

SPIRV-Cross (Vulkan SDK 1.4.363.0) translated the volume shader, the two 8×8 lighting shaders and the 16×16 gather shader to MSL 3.1 with device-storage tier-2 argument buffers. The original and translated game shaders stay on the build host. This allows a future Apple compiler run on the same shader logic as the Vulkan capture. The native port may use different algorithms. On macOS, the pipeline inspection command from the harness directory is `cargo run --release --locked --bin pipeline-info -- /path/to/translated/*.metal`. Only the Rust host harness has been type-checked for macOS. [Translation script](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/metal-translate-captured.sh) · [Source and output hashes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-msl-hashes.txt) · [Pipeline inspection](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/metal-volume/src/bin/pipeline-info.rs)

Mesa draft #482 by DjDeveloperr was tested at 1c7e7f2da535 as a local compiler integration on e59727e7a4fc with the retained record-address change. Both byte-to-float paths were preserved in resolving the two overlapping code regions. Four test initializers were reordered for the daily tree's generated NIR C++ headers. All 21 new compiler tests passed. Across 657 captured compute programs, 151 binaries changed. Static totals increased by 2,916 instructions and fell by 81 spill sites and 59 fill sites. The two main 8×8 shaders and the volume shader were byte-identical to the retained driver's binaries. Other timed compute shaders changed. [Upstream draft](https://github.com/aurora-silicon/mesa/pull/482) · [Host tests](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pr482-compiler-tests.txt) · [Changed binaries](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pr482-changed-compute.csv) · [Timed subset](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pr482-timed-compute.csv)

Twelve native T2 runs in three crossover orders compared separate texture-result registers against the retained record-address change. The averages were 32.3678 and 32.1821 FPS respectively (+0.1857). Four of six adjacent pairs favored the allocator change. Each of the eight scene windows averaged higher over the three crossovers. These windows share runs. [First crossover](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-t2.txt) · [Second](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-reverse.txt) · [Third](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-result-banks-third.txt) · [Scene windows](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/texture-banks-scene-windows.csv) · [Window analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scene-window-fps.py)

The initial #482 integration exposed a mismatched cross-build shader helper when T2 requested internal program 28. Using the daily shader helper fixed startup. The corrected build passed 79/79 targeted CTS cases plus the sample and arithmetic readbacks. In a fixed-fan four-run T2 screen the retained control scored 31.96 and 32.52 FPS, the #482 integration scored 31.63, and the 128-lane gather trial scored 31.86. Neither candidate earned a place in the retained stack. [Initial attempt](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-pr482-t2.txt) · [Corrected tests](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pr482-corrected-device-tests.txt) · [Native T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/gather-pr482-corrected-t2.txt) · [Cooling](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-gather-pr482.csv)

After the additional six-run comparison, the register allocator change joins the retained test build. Two runs each with fixed fans scored 31.237 FPS for the daily driver, 32.043 for the shared-record-address change, and 32.455 for the two changes together. The direct gain over daily was 1.218 FPS. This comparison used daily at both endpoints and the allocator build on either side of the record-address pair. Its 0.412 FPS increment is separate from the earlier twelve-run estimate of 0.186. The combined test ICD on the Mac is `/home/ewb/ai/cp2077-bench/jg/mesa/next10-satsampleevictwide/icd.json`. [Three-way T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/three-mesa-t2.txt) · [Unrounded game results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/three-mesa-exact.csv) · [Fan and die temperatures](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-three-mesa.csv)

In a 4×4×4-workgroup proxy on the real 80×50×24 dispatch grid, assigning the four plane projections to four lanes gave 69.111 and 69.115 µs against 75.774 and 75.757 for one lane doing all four. All 2,304,000 coefficients passed the CPU reference and the GPU outputs were byte-identical. The absolute saving in this benchmark is 0.00665 ms per dispatch. An offline comparison of the four planes in each game-shader branch found 21 matching groups of four scalar arithmetic instructions, with eight input groups that still need different values per lane. The game’s actual complete shader has more work than the proxy. [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/group-plane-setup.comp) · [CPU checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/group-plane-setup.c) · [GPU times and hashes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/group-plane-setup-gpu.txt) · [Game arithmetic comparison](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-plane-dags.txt) · [Analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-plane-dags.py)

The kernel trial ran entirely on Linux. The three ewb249 boot files were copied to `/home/ewb/ai/kernel-stage/efi-archive/cp2077-20261119/ewb249` on the Mac, synced, and verified both by SHA-256 and byte comparison before removing their boot-partition copies. Source inspection identified the feature advertisement in ewb253 in the non-M5 path. That unarmed trial was withdrawn and its ESP payload preserved. Corrected ewb254 exposes the bit on the M5 command path. Linux's GET\_PARAMS query returned 0x3e7cfe7c06 on ewb252 and 0xbe7cfe7c06 on ewb254. [Archive verification](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel253-archive.txt) · [Withdrawn trial](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel253-withdrawn.txt) · [Corrected kernel patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/single-vertex-group-kernel-corrected.patch) · [Build hashes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel254-manifest.txt) · [Stage verification](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel254-stage.txt) · [Linux boot](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel254-boot.txt) · [Daily feature query](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel252-tiler-feature.txt) · [Trial query](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel254-tiler-feature.txt)

On ewb254 the eight-triangle microbenchmark passed every pixel check in both configurations. Over eight warmed samples per configuration the 256×128 median rose from 50.32 to 51.81 µs for the single-tiler hint. At 512×256 it rose from 48.435 to 52.44 µs. [GPU readbacks and timings](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-tiler-ewb254-readback.txt)

A six-second passive read of FEX's existing live counters covered 66 emulated threads on ewb254 during the third kernel T2 run. The 1 GHz architectural timer recorded 227.45 ms accumulated JIT time across threads and 15.28 ms on the busiest thread by that counter. There were 79 JIT compilations, 170 disk-cache hits, 39,568 lookup-cache misses and zero counted SIGBUS, self-modifying-code or floating-point fallback events. Aggregate cache read-lock time was 6.40 ms. Thread times overlap and a six-second sample cannot locate each event on the frame’s critical path. [Counter reader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fex-live-sample.py) · [Thread samples](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/fex-kernel-trial-sample.csv)

The full kernel T2 crossover scored 32.19 and 32.34 FPS for the existing policy and 31.94 and 32.10 for small passes on a single tiler group. The new policy averaged 0.245 FPS lower on this kernel. The experiment returned to Linux ewb252 and verified its desktop and original GPU feature mask. [Native T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/small-tiler-ewb254-t2.txt) · [Cooling](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-tiler254.csv) · [Return to daily Linux](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/kernel254-return.txt)

The fog shader's single-invocation initialization had a 303-instruction identical suffix in both arms of a branch with a single differing scalar input. The Mesa trial factors the common operations and shared stores into the merge block. Five of the 657 captured compute binaries changed. The profiled shader went from 4,915 to 4,733 native instructions at the same register count. Symbolic comparison on the captured shader found identical ordered addresses and value expressions for all 29 stores on both paths. The hardware probe verified 2,304,000 integers and byte-identical results on both drivers. Its standalone shader compiled to 177 instructions on both, so that readback alone cannot prove it exercised the transformation. Targeted CTS passed 79/79. [Compiler patch](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/leader-tail-with-satfield.patch) · [Changed binaries](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/leader-tail-corpus.csv) · [Expression verification](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-leader-tail-equivalence.txt) · [Verification script](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/verify-volume-leader-tail.py) · [GPU readback and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/leader-tail-gpu.txt)

Each of the 24 captured fog dispatches used a linear, clamp-to-edge history sampler in all three dimensions at explicit LOD zero. The sampler also specifies linear mip filtering. Push word 7 plus 3 selects sampler %187 in set 0, binding 0. The sampler heap is buffer 388, backed by memory 389. Its captured 128-byte descriptor stride and native sampler key identify the filter without requiring a native Metal capture. [Sampler counts and key](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-history-sampler.txt) · [Trace decoder](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-history-sampler.py)

Factoring the common fog-shader branch tail averaged 31.985 FPS against 32.405 for the shared-address control. Both candidate runs scored lower than both control runs. The 182-instruction static reduction did not produce a T2 win. [Native T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/leader-tail-t2.txt) · [Cooling](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-leader-tail.csv)

The volume history test now samples the captured RGBA16F pixels with linear clamp-to-edge filtering at non-integer coordinates and writes the result for every voxel. All 23,626,434 channels with finite inputs were bounded against a CPU reference and 949,566 channels had a nonfinite input in the neighborhood. Native 3D filtering preserved the reference class for all 949,566. Ordinary interpolation with `mix` across two 2D slices disagreed on 1,502 exceptional channels. Explicitly weighting the two slice contributions reproduced all exceptional classes. For the two-mip images, neither the volume nor the atlas enabled hardware compression. A one-level atlas could use compression. With eight GPU warmups and twelve serialized dispatches per timing, the medians across six warmed round timings per configuration were 0.358 ms for native 3D, 0.432 ms for an uncompressed atlas and 0.422 ms for a compressed atlas. These single-level measurements included timing variation. The filtered workload favors native 3D over emulating it with two atlas samples, reversing the conclusion one might draw from timing only a slice copy. [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-filter.comp) · [CPU reference and Vulkan harness](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-filter.c) · [Two-level comparison](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/captured-volume-filter-checked.txt) · [Exceptional values with explicit weighting](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/filtered-atlas-weighted.txt) · [Steady dispatches](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/filtered-volume-steady.txt)

The actual fog program fetches nine scalar samples for a 3×3 depth maximum from a 256×128 texture. At the game's 80×50×24 workgroup grid, a proxy using four overlapping 2×2 texture gathers averaged 103.34 µs against 109.75 for nine individual fetches. Both checked all 6,144,000 output words against a CPU reference with positive and negative samples and zero for out-of-range reads. The shader implements the boundary rule explicitly on the gather path. This measures a 0.0064 ms saving per full proxy dispatch. It is not included in the native game gain. [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-depth-neighborhood.comp) · [CPU reference and Vulkan harness](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-depth-neighborhood.c) · [Vulkan 1.3 hardware results](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-depth-neighborhood-vk13.txt)

The 2,199 captured shader modules contained **zero** SPIR-V input-attachment types, including all 846 fragment modules. Mesa’s existing fragment path lowers explicit input attachments to texel fetches, but optimizing that path alone would leave this shader corpus unchanged. In all 23 complete intervals after the lighting draw, its previous full-resolution color image went through a shader-read-to-shader-read barrier and a presentation before the next recorded discard transition. Its next use as a color attachment requested LOAD and STORE. The capture gives the explicit transition sequence. Descriptor-indexed reads by intervening shaders are not ruled out. A memoryless conversion needs that read lifetime resolved. [Shader census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/subpass-input-census.txt) · [Scanner](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scan-subpass-inputs.py) · [Submitted color lifetime](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-color-lifetime.txt) · [Lifetime analysis](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/lighting-color-lifetime.py)

The allocator refinement ended the destination-overlap penalty as soon as a real instruction read from the pending result register range. It changed 16 captured compute binaries and removed 78 instructions in total relative to the retained allocator. The four independent-sample microbenchmark checked 8,192 words and remained around 5.19 µs. A second benchmark made alternating sample addresses depend on the preceding texture result and checked all 8,192 words. It took 5.686/5.790 µs on retained and 5.739/5.749 on the refinement. Full native T2 averaged 32.505 FPS on retained and 32.390 on the refinement. The retained build remains the reference. [Changes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/consumed-texture-result-with-satfield.patch) · [Compiler census](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/consumed-texture-result-corpus.csv) · [Independent samples](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/consumed-texture-result-gpu.txt) · [Dependent samples](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/consumed-texture-dependent-gpu.txt) · [Test source](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/consumed-texture-result.comp) · [CPU reference](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/consumed-texture-result.c) · [Native T2](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/consumed-texture-result-t2.txt) · [Cooling](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-issuedread.csv)

The fog shader reads one common condition that controls four branches. In offline diagnostic builds, forcing it to false or true reduced the shader from 4,915 instructions to 4,436 or 4,040. Both diagnostic builds discarded a valid execution path. A general compiler trial kept both paths and selected between them on the GPU. It changed eight of 657 captured compute binaries. The fog program grew from 46,820 to 83,130 bytes, static spill/fill sites increased from 2/2 to 15/16, and scratch doubled from 8 to 16 bytes. This trial was screened out before hardware testing. These are compiler statistics, with no FPS gain attributed. [Forced-path diagnostic](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-uniform-static.txt) · [Runtime selection across the shader corpus](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/volume-uniform-runtime.csv)

## Masked texture results on G17C

A Linux register probe initialized each of four physical 32-bit destination words to a distinct sentinel, changed only the color mask of a 2D explicit-level sample, and stored all four words. The compiler verified that no source register overlapped the seeded range. With each of six masks (RGBA, R, RG, RGB, A and RB), 8,192 invocations returned every requested component packed in order and preserved every remaining sentinel. This directly tests the M5 Max B1 compute sample instruction with the probed operand form. [Register instrumentation](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/masked-result-instrument.c) · [Shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/masked-result.comp) · [Vulkan harness](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/masked-result.c) · [Hardware output](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/masked-result-readback.txt)

The first compiler change reserves one 32-bit register for an ordinary, single-component, explicit-level 2D compute sample. It builds on the retained register allocator and shared-address change. In each major 8×8 lighting shader this cuts 1,006 native instructions to 956, cuts 29/33 static spills/fills to 28/32, and preserves the 640-thread occupancy limit. All 657 captured compute shaders compiled. Across the 184 changed binaries it removed 2,415 static instructions, 30 spill sites and 46 fill sites. A repeated pressure test improved from 5.177/5.250 to 5.053/5.055 µs per dispatch. The dependent test scored 5.768/5.749 and 5.817/5.790 µs respectively. Both drivers matched 32,768 filtered floating-point values, with all four source channels, non-integer coordinates and a dynamic LOD operand. The new driver passed 366/366 compute image-sampling CTS cases. [Compiler patch over retained](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scalar-result.patch) · [Corpus changes](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scalar-result-corpus.csv) · [Physical register assignments](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scalar-result-lighting-registers.txt) · [GPU pressure and CTS](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scalar-result-device.txt) · [Filtered shader](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scalar-result-filter.comp) · [Checked output](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scalar-result-filter.txt)

The native scalar-result crossover scored 32.70 / 32.44 / 32.73 / 32.39 FPS. The two scalar-result runs averaged 32.585 FPS against 32.545 on the retained build. Each side won one adjacent pair. The 0.04 FPS difference is insufficient to add to the retained gain. The follow-on two-channel and fetch builds each compiled all 657 compute inputs. All 723 fragment inputs compiled to identical binaries in the retained and compute-only fetch builds. [Full game runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/scalar-result-t2.txt) · [Cooling](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/thermal-next10-scalar-result.csv) · [Two-channel corpus](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/pair-result-corpus.csv) · [Fetch corpus](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/compact-fetch-corpus.csv)

Final reviewed compiler pair

## Native T2 results for two reviewed Mesa compiler changes

Both PRs target aurora-wip at cc932aa3db10 independently. The native game tests ran at 2560×1600 High on Linux ewb252, with fixed fans. Upscaling, dynamic resolution, frame generation, ray tracing and VSync were disabled. The public-base measurements include #450 in every build to launch the game. Each row averages two full T2 runs.

| Public game build                 | Average FPS | Difference from control |
| --------------------------------- | ----------- | ----------------------- |
| Public base with #450             | 28.203      | —                       |
| Shared record addresses           | 29.353      | +1.149                  |
| Revised texture-result allocation | 28.791      | +0.588                  |

Each patch beat the control in both run orders. On the separate daily comparison, the shared-address build averaged 32.129 FPS and adding the revised allocator averaged 32.283 FPS (+0.154). In run order the four values were 32.353, 32.053, 32.205 and 32.212. The second pair differed by 0.007 FPS. Two runs per configuration leave the magnitude of that marginal effect uncertain. [Ten full game runs](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/public-prs/game-runs.csv) · [Public-base fan log](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/public-prs/public-thermal.csv) · [Daily fan log](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/public-prs/daily-thermal.csv)

The corrected combined ICD is available on ewb-m5 at `/home/ewb/ai/cp2077-bench/jg/mesa/ship-daily-both-3353d208b5/icd.json`. It passed both 8,192-word probes and 62 supported CTS cases. Five cases were unsupported. The compiler test suite passed 1,177 tests and skipped one. [GPU checks](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/public-prs/daily-verified.txt) · [Compiler suite](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/public-prs/host-compiler-tests.txt) · [Sol review](https://weirdware.io/aurora/cp2077-t2-next10-2026-11-19/public-prs/review-ledger.txt) · [Mesa #525](https://github.com/aurora-silicon/mesa/pull/525) · [Mesa #526](https://github.com/aurora-silicon/mesa/pull/526)

Nov 20 · SLC, soft faults, hardware bounds and 44.78 FPS T2

## J716c native T2 progress, November 20

All November 20 native T2 measurements ran at 2560×1600 High with native TAA (upscaling, dynamic resolution, frame generation, ray tracing and VSync off) with fixed fan speeds and the GPU holding 1,620 MHz (pstate 13). Nine new PRs passed multi-round code review and were opened across `aurora-silicon/linux` and `aurora-silicon/mesa`.

## Published November 20 PRs

| Feature                                                                  | Repository & PR                                                                                                                                                                             | Checks                                                                                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| T6050 system-level cache after native display takeover (3-PR stack)      | [Linux #2538](https://github.com/aurora-silicon/linux/pull/2538), [#2539](https://github.com/aurora-silicon/linux/pull/2539), [#2540](https://github.com/aurora-silicon/linux/pull/2540) | 7 review rounds; booted and verified on ewb256/ewb258/ewb260.                                                                       |
| Advertise `SOFT_FAULTS` on T6050 G17C                                    | [Linux #2551](https://github.com/aurora-silicon/linux/pull/2551)                                                                                                                           | 2 review rounds; KUnit on/off builds; gated to T6050 G17C.                                                                          |
| Overlap cross-engine commands with timestamped producers on G17          | [Linux #2552](https://github.com/aurora-silicon/linux/pull/2552)                                                                                                                           | 3 review rounds; ordered timestamp-slot publication and failure propagation tests.                                                  |
| Enable two render pairs per queue on G17C                                | [Linux #2553](https://github.com/aurora-silicon/linux/pull/2553)                                                                                                                           | 3 review rounds; first-pair admission capacity and compute reservation tests.                                                       |
| Hardware `texelFetch` bounds on G17C                                     | [Mesa #576](https://github.com/aurora-silicon/mesa/pull/576)                                                                                                                               | 2 review rounds; Asahi unit suite and texture-bounds CTS.                                                                           |
| Set `NO_QUERY_ACCESS` when query ranges are disjoint from pending stamps | [Mesa #578](https://github.com/aurora-silicon/mesa/pull/578)                                                                                                                               | 6 review rounds; 141/141 Asahi unit tests; 18,230/18,230 `dEQP-VK.query_pool.*`.                                                    |
| Hardware indirect index bounds on G17C                                   | [Mesa #579](https://github.com/aurora-silicon/mesa/pull/579)                                                                                                                               | 6 review rounds; 141/141 Asahi unit tests; ASan/UBSan-clean exhaustion tests; 4/4 `index_access` and 39/39 `vertex_access.*index*`. |

## November 20 native T2 progression

| Run                       | Kernel | Avg FPS | Min FPS | Max FPS | p99 (ms) | Notes                                                                                       |
| ------------------------- | ------ | ------- | ------- | ------- | -------- | ------------------------------------------------------------------------------------------- |
| `t2-slc-reverse-ewb252`   | ewb252 | 35.67   | 30.78   | 42.08   | 33.96    | Pre-SLC reverse control (same `ubo64` Mesa).                                                |
| `t2-slc-reverse-ewb256`   | ewb256 | 37.21   | 31.63   | 44.57   | 33.30    | SLC enabled (+1.54 FPS vs ewb252; first pass 37.31, public handoff ewb258 37.22–37.80).     |
| `t2-sync-ubo64` (ewb259)  | ewb259 | 38.38   | 32.72   | 46.00   | 32.14    | Adds cross-engine timestamp overlap (Linux #2552).                                          |
| `t2-sync-ubo64` (ewb260)  | ewb260 | 38.94   | 33.48   | 46.58   | 31.46    | Adds two render pairs per queue (Linux #2553); repeat 38.79, later paired control 39.39.    |
| `t2-g17c-hw-txf`          | ewb260 | 40.20   | 34.26   | 48.13   | 30.76    | Mesa #576 alone vs adjacent 38.56 control.                                                  |
| `t2-noqa-disjoint`        | ewb260 | 40.78   | 34.61   | 49.32   | 30.85    | Mesa #578 alone vs adjacent 38.56 control.                                                  |
| `t2-combo-clean`          | ewb260 | 42.15   | 35.68   | 51.67   | 30.17    | Mesa #576 + #578 + #579 combined without soft faults.                                       |
| `t2-softfault-probe-v2`   | ewb260 | 40.47   | 34.92   | 48.70   | 30.25    | Linux #2551 soft faults alone.                                                              |
| `t2-combo-with-sf`        | ewb260 | 44.39   | 37.82   | 53.71   | 27.94    | All four reviewed PRs (#2551 + #576 + #578 + #579) vs 39.39 paired control (+5.00 FPS).     |
| `t2-sf-ra192`             | ewb260 | 44.78   | 37.60   | 54.09   | 27.83    | Adds experimental 192-register compute scheduling (current high watermark; 63.7% of macOS). |
| `t2-w4-comp-flat24`       | ewb260 | 44.78   | 38.12   | 54.28   | 27.89    | Flatten-limit 24 sweep on top of `t2-sf-ra192` (flat avg, higher min).                      |
| `t2-w3-sf-ra192-norobust` | ewb260 | 44.93   | 38.53   | 54.35   | 27.71    | Diagnostic non-robustness ceiling check (+0.15 FPS above 44.78).                            |

## Engine breakdown at 44.78 FPS and compiler/rebase sweeps

At 44.77–44.78 FPS (22.33 ms/frame), ftrace shows the GPU **95.7% busy** (0.97 ms/frame idle, down from 9.07% / 2.27 ms/frame earlier) at a steady 1,620 MHz. Hardware engine times overlap at **1.90 ms/frame vertex**, **6.52 ms/frame fragment** and **19.65 ms/frame compute** (88.0% of total frame time, compared with roughly 8.1 ms compute on native macOS Metal). Reducing compute shader execution time is now the primary remaining path toward 70 FPS.

Compiler sweeps on top of `t2-sf-ra192` confirmed the existing jump-cost tuning (`COST_JMP=19`): lowering to 5 or 2 dropped FPS to 44.10 and 43.46, while raising to 48 or 999 dropped FPS to 43.90 and 36.72. Speculative loads and shared CSE (`t2-w4-comp-nojmp`, 44.77 FPS) and flatten-limit 24 (44.78 FPS) were flat on average FPS.

Rebasing the stack onto upstream `aurora-wip` (`82af196c34a`, including submit packing #488/#506 and checked offsets #559) initially scored **39.83 FPS** (p99 31.34 ms). Skipping #559’s `.checked_offsets` path when G17C soft faults are active gained **+0.96 FPS** (`t2-w5-awip-noco`, **40.79 FPS**, p99 30.38 ms), and disabling `HK_PACK_CDM_SUBMIT` dropped that to 40.34 FPS, isolating **+0.45 FPS** from submit packing. Enabling G17P sibling queues on G17C regressed to 32.13 FPS. Paired frame-anatomy runs (44.69 vs 40.78 FPS) were captured to isolate the remaining ~4.0 FPS delta between `aurora-wip` and the `daily-both` branch.

Dec 1–2 · Default stack at 54.95 FPS, async compute at 58.80 FPS mean & FSR 4.1.1 FP8 at 70 FPS

## J716c native T2 progress, December 1–2

All measurements ran at 2560×1600 High with native TAA (upscaling, dynamic resolution, frame generation, ray tracing and VSync off) on AC power, with zero GPU faults and zero power clamps. Before the December 2 runs, three harness bugs were fixed across the benchmark scripts: updating the `idle_off_delay_ms` sysfs glob to `soc*/*.gpu/idle_off_delay_ms` with restore on exit, replacing hardcoded `card2` with dynamic `card*/device/agx_stats` lookup (the unified `daily2` kernel places the GPU on `card1`), and making the power-clamp guard fail closed if `pstate` samples are missing.

## December 1 overnight round (ewb417 / ewb424)

With [aura #549](https://github.com/aurora-silicon/aura/pull/549) (32-plane SLC) and [Mesa #1425](https://github.com/aurora-silicon/mesa/pull/1425) (uncompressed R16 storage images) in the default stack, the desktop default (`7.3.0-ewb417+`, loader `42243c6b`, Mesa `2f9ebad383a`, 2 ms idle hold) scored **54.56 FPS** (kb tip control 3-pass mean **54.24 FPS**: 54.20, 54.48, 54.03). Frame anatomy (53.40 FPS profiled) showed GPU idle had fallen to **0.63 ms/frame** (below native macOS ~0.9 ms), leaving ~4.4 ms of GPU busy time vs native Metal across G-buffer, fog/light tiles, composite-b, shadows, and Linux-only overheads.

Overnight experiments on December 1 established:

- **Borealis UBO/SSBO bounds-check merging (`a19316431bc`):** 54.98 FPS on ewb417 (+0.74) and 55.20 FPS on ewb424 (+0.96), trimming in-game fog compute by 3.1% (2.102 → 2.037 ms) with 122,308 robustness/SSBO/UBO CTS cases unchanged. Combined with VB-rebind fast draws, tiered compute register caps, marker drop and 200 ms idle hold, the stack reached **56.16 FPS** on ewb417 (55.59 FPS at default 2 ms idle).
- **Diagnostic kernel `ewb424` switches:** GPU fabric level 3 scored 54.58 FPS (+0.34), ordered partial renders scored 54.97 FPS (+0.73), and stacking both with marker drop and 200 ms idle hold reached **55.98 FPS**. Render/compute write-range tables were flat (54.28 / 54.27).
- **Candidates that did not improve game FPS:** 16×16 multi-target tiles (−3.4% replay GPU time, 53,314 CTS cases unchanged, but 54.23 vs 54.24 on tip and 55.95 vs 56.16 on the stack); disabling RGBA16F storage compression (54.79 / 54.69 vs 55.95 — lost ~1.2 FPS, confirming RGBA16F compression helps); Hyprland direct scanout (54.01 FPS, still composited); stamp-copy carriers (+0.19 FPS tie); and checking missing Vulkan extensions against vkd3d confirmed no unimplemented extension puts Cyberpunk on a slower GPU path.

## December 2 runs (`7.3.0-daily2+` & `7.3.0-t2trial1+`)

All builds used Mesa `aurora-wip` `7ee5e7cd54f` as base (`d106cc9e8cf2`), shipped FEX `main` ARM64EC + GE-Proton11-9, and `run-ab-lead.py` (at most two runs per invocation, zero GPU faults and zero power clamps).

| Configuration                                                                                   | Kernel     | Avg FPS   | Min   | Max   | p99 (ms) | Engine times (V / F / C) & notes                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------- | ---------- | --------- | ----- | ----- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `t2-base-7ee5e7c@cur-fex-main-vkmain` (idle 200)                                                | `daily2`   | 55.42     | 44.64 | 69.24 | 25.4     | 2.04 / 6.48 / 17.24 ms (96%). Baseline on `daily2` with 200 ms idle hold.                                                                                                          |
| `t2-mega@cur-vk-t2shared` (idle 200)                                                            | `daily2`   | 56.51     | 48.43 | 67.97 | 22.4     | 2.18 / 6.18 / 16.28 ms (92%). +1.09 FPS vs baseline.                                                                                                                               |
| `t2-base-7ee5e7c@cur-vk-t2shared` (idle 200)                                                    | `daily2`   | 55.96     | 46.64 | 68.37 | 22.8     | 2.10 / 6.25 / 16.47 ms (92%). Shared vkd3d bundle (#32+#33+#36+#37): +0.54 FPS.                                                                                                    |
| `t2-ubofence@cur-vk-t2shared` (idle 200)                                                        | `daily2`   | 56.89     | 47.80 | 68.51 | 22.6     | 2.08 / 6.16 / 16.19 ms (92%). +0.92 FPS from 4+2-elem UBO bounds sharing + dead texture fences.                                                                                    |
| `t2-ubofence@cur-vk-t2shared` (idle 200, diag off)                                              | `t2trial1` | 57.11     | 47.64 | 69.40 | 22.3     | 2.15 / 6.34 / 16.38 ms (94%). Control for async compute on `7.3.0-t2trial1+` ([Linux #3443](https://github.com/aurora-silicon/linux/pull/3443)).                                  |
| `t2-ubofence@cur-vk-t2async` (idle 200, diag off)                                               | `t2trial1` | 57.69     | 45.74 | 72.22 | 25.9     | 2.29 / 6.47 / 17.14 ms (99%). +0.58 FPS; separate async compute queue keeps compute 99% busy.                                                                                      |
| `t2-ubofence@cur-vk-t2async` + `fab=3`                                                          | `t2trial1` | 58.23     | 46.03 | 72.99 | 26.2     | 2.29 / 6.45 / 17.08 ms (99%). +0.54 FPS from GPU fabric level 3.                                                                                                                   |
| `t2-ubofence@cur-vk-t2async` + `fab=3, opr=1` (pass 1)                                          | `t2trial1` | 59.04     | 47.24 | 73.48 | 24.5     | 2.25 / 6.40 / 16.74 ms (99%). Peak pass (+0.81 FPS from 2-pair ordered partial renders).                                                                                           |
| `t2-ubofence@cur-vk-t2async` + `fab=3, opr=2`                                                   | `t2trial1` | 58.54     | 46.88 | 72.84 | 25.9     | 2.58 / 7.28 / 16.92 ms (99%). 1-pair hardware-sound ordered partial renders (+0.31 over `opr=0`).                                                                                  |
| `t2-mega@cur-vk-t2async` + `fab=3, opr=1`                                                       | `t2trial1` | 58.61     | 46.62 | 72.60 | 25.6     | 2.38 / 6.41 / 16.86 ms (99%). −0.43 FPS behind `t2-ubofence` alone.                                                                                                                |
| `t2-base-7ee5e7c@cur-vk-t2async` + `fab=3, opr=1`                                               | `t2trial1` | 58.62     | 46.34 | 73.35 | 24.9     | 2.28 / 6.47 / 16.87 ms (99%). Confirms `t2-ubofence` +0.42 FPS on the async stack.                                                                                                 |
| `t2-vtxearly@cur-vk-t2async` + `fab=3, opr=1`                                                   | `t2trial1` | 58.66     | 47.31 | 72.27 | 24.5     | 2.27 / 6.47 / 16.96 ms (100%). +0.04 FPS tie (saturated compute hides vertex latency).                                                                                             |
| `t2-compstack@cur-vk-t2async` + `fab=3, opr=1`                                                  | `t2trial1` | 58.76     | 47.36 | 72.57 | 25.4     | 2.30 / 6.48 / 16.89 ms (99%). Open compiler PR stack (#1485 + #1494–#1497): +0.14 FPS over base.                                                                                   |
| `t2-ubofence@cur-vk-t2async-fence` + `fab=3, opr=1`                                             | `t2trial1` | 58.52     | 46.28 | 73.20 | 25.5     | 2.31 / 6.45 / 16.95 ms (99%). Adding vkd3d #35 (direct fence wait) gave no gain.                                                                                                   |
| **Stock default** (`t2-base-7ee5e7c@cur-fex-main-vkmain`, idle 2, diag off)                     | `t2trial1` | 54.95     | 45.35 | 67.86 | 23.4     | 2.16 / 6.89 / 17.57 ms (97%). Warm head-to-head control.                                                                                                                           |
| Morning trial stack (`t2-ubofence@cur-vk-t2async`, idle 200, `fab=3, opr=1`, pass 2)            | `t2trial1` | 58.57     | 47.45 | 72.61 | 24.7     | 2.33 / 6.43 / 16.94 ms (99%). +3.62 FPS (+6.60%) head-to-head; 58.80 FPS two-pass mean (83.6% of macOS).                                                                           |
| **Unified daily3 stack** (`daily3-allin@tip261202-fex-vkasync-pr39`, idle 200, default cmdline) | `daily3`   | **60.14** | 47.78 | 77.74 | 23.1     | 2.18 / 6.33 / 17.00 ms (102%). 3,864 frames, 0 GPU faults, 0 power clamps; Linux #3992/#3991/#3681/#4020 + portable Mesa #1556/#1557/#1561/#1564 + Steam #39 (**85.5%** of macOS). |

## Apple Neural Engine (ANE) evaluation & FSR 4.1.1 (FP8) experiments

**AMD FSR 4.1.1 (FP8) on Borealis:** Alongside native T2 work, [Mesa #1504](https://github.com/aurora-silicon/mesa/pull/1504) (merged into `aurora-wip`) implemented and exposed `VK_EXT_shader_float8` (`shaderFloat8` and `shaderFloat8CooperativeMatrix`) across all AGX generations by lowering exact RTNE FP8 conversions in NIR and losslessly widening FP8 operands to native FP16 cooperative-matrix hardware. With a one-line local `vkd3d-proton` patch allowing Wine's `amdxc64.dll` shim to load on FP8 cooperative-matrix devices and AMD's `amdxcffx64.dll` staged in the prefix, Cyberpunk 2077 2.5 ran FSR 4.1.1 FP8 Quality at 2560×1600 High cleanly with zero GPU faults: **69.79 FPS** cold (min 57.71, max 86.00) and **70.07 FPS** warm (min 58.71, max 86.08, p99 18.0 ms; V 1.99 / F 4.92 / C 13.57 ms at 95% compute busy; `FSR4Enabled=true`, `upscalingType=4`). Head-SHA CTS passed across M1 (1,458/1,458 supported), M4 (1,458/1,458), and M5 Max (4,392 passed, 0 failed, 198 glslang `InternalError` on `khr_r` `reduce_*`, 0 GPU faults).

Follow-up [Mesa #1513](https://github.com/aurora-silicon/mesa/pull/1513) replaced the `FP8 → FP32 → FP16` widening detour with direct 16-bit integer/FMA lowering, substantially shrinking compiled AGX3C cooperative-matrix shaders while keeping identical M1/M4/M5 CTS results:

| AGX3C `matrixmuladd` → F32   | Base (instrs / GPRs / threads) | Direct FP8→FP16 (#1513) | Delta                                     |
| ---------------------------- | ------------------------------ | ----------------------- | ----------------------------------------- |
| `E4M3 × E4M3` (largest tile) | 1,771 / 207 / 512              | **1,269 / 175 / 576**   | −28.3% instrs, −32 GPRs, +12.5% occupancy |
| `E4M3 × E4M3` (mid tile)     | 837 / 111 / 896                | **568 / 95 / 1,024**    | −32.1% instrs, max occupancy              |
| `E5M2 × E5M2` (largest tile) | 1,844 / 207 / 512              | **589 / 175 / 576**     | −68.1% instrs, −32 GPRs, +12.5% occupancy |
| `E5M2 × E5M2` (mid tile)     | 861 / 111 / 896                | **246 / 95 / 1,024**    | −71.4% instrs, max occupancy              |

An interleaved A/B/A/B on `7.3.0-daily2+` showed FSR 4.1.1 Quality essentially unchanged in Cyberpunk (**69.86 FPS** baseline: 70.03, 69.68 vs **70.02 FPS** with #1513: 69.88, 70.16; compute 13.60 → 13.56 ms, 0 GPU faults), demonstrating that on the 40-core M5 Max GPU FSR 4's E4M3 unpack ALU is already hidden behind tile loads and `f16gemm` execution, and FSR 4 itself is only a small fraction of the 14.3 ms frame.

**Apple Neural Engine (ANE) evaluation:** Offloading native T2 passes (no ML upscaler) to the M5 Max ANE was ruled out: fixed blocking request overhead is 125–150 µs with no GPU sync fences, inputs require planar FP16 layout conversion, and throughput is 0.72–1.64 TFLOPS versus ~20 TFLOPS on the GPU — even the cleanest candidate (G14 blur pyramids, 0.34 ms on GPU) would spend ≥0.35 ms on conversion and blocking submission overhead alone. For ML upscaling (such as an INT8 FSR 4 U-Net), ANE offload could in principle reclaim ~1.5–2.5 ms via 1-frame GPU/ANE pipeline overlap if ANE inference finished in under ~6–10 ms, but would require a FidelityFX API hook, an open-source CNN-to-H17 ANE compiler on Linux, zero-copy dmabuf + `dma_fence` synchronization, and async frame pipelining in `vkd3d-proton`.

## Correctness check for December 2 Borealis compiler changes

The winning December 2 Borealis build (`t2-ubofence`, `2f9d15944d0`: 4+2-element UBO record bounds sharing and dead texture-fence elimination) passed 295/295 host `--suite asahi --suite vulkan` unit tests and a 21,578-case Vulkan CTS A/B against `aurora-wip` `7ee5e7cd54f` on J716c with **0 diffs and 0 GPU errors** (`robustness` uniform buffer: 3,832/3,832 pass; full `ubo` suite: 13,240/13,240 pass; `image` `r32ui` atomics and 2D-array `load_store`: 870/870 pass).

Device archive · 1,047 completed game reports

Snapshot through 20261120-074403. Includes profiling, alternate presets and experimental drivers. The historical T2 retest has its own [run record](https://weirdware.io/aurora/cp2077-t2-historical-ewb233-2026-11-19/results.md).

| Run                                                                                                                                        | Output    | Avg FPS | Min FPS |
| ------------------------------------------------------------------------------------------------------------------------------------------ | --------- | ------- | ------- |
| 20261118-004748-jg-baseline                                                                                                                | 1024×768  | 31.61   | 27.38   |
| 20261118-005147-clear                                                                                                                      | 1024×768  | 28.60   | 24.87   |
| 20261118-005348-thunk                                                                                                                      | 1024×768  | 30.71   | 26.27   |
| 20261118-005630-batch2                                                                                                                     | 1024×768  | 26.99   | 22.28   |
| 20261118-005811-arm-500-super                                                                                                              | 1024×768  | 30.54   | 26.47   |
| 20261118-005954-single-queue                                                                                                               | 1024×768  | 32.98   | 28.78   |
| 20261118-010540-4k-first                                                                                                                   | 3840×2160 | 14.95   | 13.35   |
| 20261118-010725-4k-ec-first                                                                                                                | 3840×2160 | 14.44   | 12.98   |
| 20261118-012210-high-balanced-thunk                                                                                                        | 3840×2160 | 14.03   | 12.67   |
| 20261118-012440-high-balanced-ec                                                                                                           | 3840×2160 | 15.95   | 14.31   |
| 20261118-012702-high-balanced-thunk2                                                                                                       | 3840×2160 | 14.84   | 13.16   |
| 20261118-012934-balanced-v2                                                                                                                | 3840×2160 | 14.45   | 11.99   |
| 20261118-013133-balanced-single-ec                                                                                                         | 3840×2160 | 18.26   | 16.41   |
| 20261118-013712-baseline-single-repeat                                                                                                     | 3840×2160 | 17.75   | 15.81   |
| 20261118-014728-ewb234-balanced-single                                                                                                     | 3840×2160 | 22.52   | 19.76   |
| 20261118-014951-ewb234-repeat                                                                                                              | 3840×2160 | 22.62   | 20.12   |
| 20261118-015126-ewb234-staged                                                                                                              | 3840×2160 | 22.52   | 19.90   |
| 20261118-015309-ewb234-desc                                                                                                                | 3840×2160 | 22.29   | 19.45   |
| 20261118-015544-ewb234-descbuf                                                                                                             | 3840×2160 | 21.05   | 17.77   |
| 20261118-015810-ewb234-unstaggered                                                                                                         | 3840×2160 | 20.49   | 18.15   |
| 20261118-015945-ewb234-anatomy                                                                                                             | 3840×2160 | 21.76   | 18.94   |
| 20261118-020312-ewb234-default-queues                                                                                                      | 3840×2160 | 19.81   | 17.60   |
| 20261118-020445-ewb234-hostcached                                                                                                          | 3840×2160 | 22.80   | 20.17   |
| 20261118-020635-ewb234-noGpuBreadcrumbs                                                                                                    | 3840×2160 | 21.60   | 19.29   |
| 20261118-020814-ewb234-noGpuBreadcrumbs-anatomy                                                                                            | 3840×2160 | 20.67   | 17.95   |
| 20261118-021339-ewb234-720p-diagnostic                                                                                                     | 1280×720  | 43.09   | 36.75   |
| 20261118-021958-ewb234-image-types                                                                                                         | 3840×2160 | 22.70   | 20.04   |
| 20261118-022133-ewb234-placed-attachments                                                                                                  | 3840×2160 | 21.60   | 18.05   |
| 20261118-022403-ewb234-vkd3d-raw-control                                                                                                   | 3840×2160 | 22.20   | 19.82   |
| 20261118-022538-ewb234-vkd3d-push-cbv                                                                                                      | 3840×2160 | 22.57   | 19.95   |
| 20261118-023604-ewb234-fsr31-framegen                                                                                                      | 3840×2160 | 22.09   | 19.63   |
| 20261118-023812-ewb234-fg-explicit                                                                                                         | 3840×2160 | 34.92   | 31.10   |
| 20261118-024049-ewb234-compat-adapter-fsr3                                                                                                 | 3840×2160 | 15.24   | 13.82   |
| 20261118-024632-ewb235-inline                                                                                                              | 3840×2160 | 21.62   | 18.98   |
| 20261118-024808-ewb235-inline-repeat                                                                                                       | 3840×2160 | 21.35   | 18.82   |
| 20261118-025201-ewb235-denorm-sm                                                                                                           | 3840×2160 | 21.42   | 18.46   |
| 20261118-025628-ewb234-sm65-balanced                                                                                                       | 3840×2160 | 20.62   | 17.73   |
| 20261118-025805-ewb234-sm65-fsr31                                                                                                          | 3840×2160 | 13.85   | 12.59   |
| 20261118-025957-ewb234-cbv-confirmed-raw                                                                                                   | 3840×2160 | 20.83   | 18.51   |
| 20261118-030145-ewb234-cbv-confirmed-push                                                                                                  | 3840×2160 | 21.83   | 19.49   |
| 20261118-030331-ewb234-cbv-raw-verified                                                                                                    | 3840×2160 | 21.81   | 19.39   |
| 20261118-030516-ewb234-cbv-push-verified                                                                                                   | 3840×2160 | 20.77   | 18.60   |
| 20261118-030704-ewb234-pso-profile                                                                                                         | 3840×2160 | 20.72   | 18.16   |
| 20261118-030850-ewb234-cpu-fast6                                                                                                           | 3840×2160 | 18.52   | 15.73   |
| 20261118-031035-ewb234-wayland-noseat                                                                                                      | 3840×2160 | 20.92   | 18.61   |
| 20261118-031221-ewb234-pso-instrumented                                                                                                    | 3840×2160 | 19.22   | 17.19   |
| 20261118-031407-ewb234-late-control                                                                                                        | 3840×2160 | 20.76   | 18.55   |
| 20261118-031552-ewb234-shader-capture                                                                                                      | 3840×2160 | 20.74   | 18.50   |
| 20261118-031738-ewb234-queue5                                                                                                              | 3840×2160 | 21.66   | 19.19   |
| 20261118-031926-ewb234-fast-main                                                                                                           | 3840×2160 | 20.69   | 18.41   |
| 20261118-032233-ewb234-cpu-performance                                                                                                     | 3840×2160 | 23.88   | 21.27   |
| 20261118-032406-ewb234-chunk4                                                                                                              | 3840×2160 | 23.74   | 20.70   |
| 20261118-032614-ewb234-chunk-control                                                                                                       | 3840×2160 | 22.40   | 19.88   |
| 20261118-032757-ewb234-chunk16                                                                                                             | 3840×2160 | 22.68   | 20.10   |
| 20261118-032944-ewb234-tiler-verify                                                                                                        | 3840×2160 | 16.72   | 14.76   |
| 20261118-033129-ewb234-tiler-stock                                                                                                         | 3840×2160 | 16.92   | 14.99   |
| 20261118-033314-ewb234-tiler-old-control                                                                                                   | 3840×2160 | 21.79   | 18.88   |
| 20261118-033459-ewb234-chunk4-uclamp                                                                                                       | 3840×2160 | 22.09   | 19.38   |
| 20261118-033645-ewb234-tiler-chunk4-uclamp                                                                                                 | 3840×2160 | 19.62   | 17.00   |
| 20261118-033833-ewb234-chunk4-repeat                                                                                                       | 3840×2160 | 21.21   | 18.80   |
| 20261118-034019-ewb234-fast-fg                                                                                                             | 3840×2160 | 33.29   | 29.44   |
| 20261118-034209-ewb234-fast-diagnostics-off                                                                                                | 3840×2160 | 22.28   | 19.52   |
| 20261118-034357-ewb234-tiler-off                                                                                                           | 3840×2160 | 21.63   | 19.31   |
| 20261118-034542-ewb234-tiler-resume                                                                                                        | 3840×2160 | 19.13   | 16.91   |
| 20261118-034730-ewb234-tiler-barriers                                                                                                      | 3840×2160 | 21.75   | 19.31   |
| 20261118-034919-ewb234-fence-fallback                                                                                                      | 3840×2160 | 20.12   | 16.33   |
| 20261118-035448-ewb236-fence-a                                                                                                             | 3840×2160 | 21.11   | 18.66   |
| 20261118-035623-ewb236-fence-control-a                                                                                                     | 3840×2160 | 21.30   | 19.05   |
| 20261118-035807-ewb236-fence-control-b                                                                                                     | 3840×2160 | 22.11   | 19.64   |
| 20261118-035950-ewb236-fence-b                                                                                                             | 3840×2160 | 21.91   | 19.49   |
| 20261118-040136-ewb236-compiler-loop                                                                                                       | 3840×2160 | 20.57   | 17.43   |
| 20261118-040400-ewb236-proton-profile-auto                                                                                                 | 3840×2160 | 22.31   | 19.33   |
| 20261118-040540-ewb236-proton-stock-auto                                                                                                   | 3840×2160 | 18.14   | 16.09   |
| 20261118-040725-ewb236-proton-profile-repeat                                                                                               | 3840×2160 | 22.41   | 19.82   |
| 20261118-040909-ewb236-fex-no-stats                                                                                                        | 3840×2160 | 20.90   | 18.72   |
| 20261118-041057-ewb236-fence-clean-repeat                                                                                                  | 3840×2160 | 22.29   | 19.66   |
| 20261118-041257-ewb236-host-pool                                                                                                           | 3840×2160 | 20.59   | 17.24   |
| 20261118-041631-ewb236-crt-control                                                                                                         | 3840×2160 | 22.57   | 20.07   |
| 20261118-041806-ewb236-crt-vector                                                                                                          | 3840×2160 | 22.39   | 19.99   |
| 20261118-041950-ewb236-crt-vector                                                                                                          | 3840×2160 | 22.50   | 19.99   |
| 20261118-042133-ewb236-crt-control                                                                                                         | 3840×2160 | 20.98   | 18.74   |
| 20261118-042451-ewb236-proton-wait-prof                                                                                                    | 3840×2160 | 23.28   | 20.91   |
| 20261118-042627-ewb236-proton-maxcpu-a                                                                                                     | 3840×2160 | 21.41   | 19.04   |
| 20261118-042812-ewb236-proton-maxcpu-fg                                                                                                    | 3840×2160 | 33.87   | 30.25   |
| 20261118-043002-ewb236-proton-maxcpu-b                                                                                                     | 3840×2160 | 22.37   | 19.73   |
| 20261118-043152-ewb236-proton-schedutil-return                                                                                             | 3840×2160 | 20.89   | 18.70   |
| 20261118-043337-ewb236-wsi-bypass                                                                                                          | 3840×2160 | 22.37   | 19.86   |
| 20261118-043806-ewb236-footprint-a                                                                                                         | 3840×2160 | 20.95   | 17.91   |
| 20261118-043956-ewb236-footprint-control                                                                                                   | 3840×2160 | 22.54   | 20.06   |
| 20261118-044139-ewb236-footprint-b                                                                                                         | 3840×2160 | 22.28   | 19.79   |
| 20261118-044826-ewb236-scaling-Quality                                                                                                     | 3840×2160 | 20.52   | 18.26   |
| 20261118-045002-ewb236-scaling-UltraPerformance                                                                                            | 3840×2160 | 25.39   | 22.46   |
| 20261118-045145-ewb236-scaling-Performance                                                                                                 | 3840×2160 | 24.97   | 22.23   |
| 20261118-045327-ewb236-scaling-Balanced                                                                                                    | 3840×2160 | 21.06   | 18.73   |
| 20261118-045513-ewb236-peek-stock-a                                                                                                        | 3840×2160 | 21.10   | 18.83   |
| 20261118-045656-ewb236-peek-yield-a                                                                                                        | 3840×2160 | 20.98   | 18.81   |
| 20261118-045842-ewb236-peek-yield-b                                                                                                        | 3840×2160 | 20.92   | 18.68   |
| 20261118-050027-ewb236-peek-stock-b                                                                                                        | 3840×2160 | 21.92   | 19.53   |
| 20261118-050213-ewb236-peek-stock-count                                                                                                    | 3840×2160 | 21.93   | 19.59   |
| 20261118-050359-ewb236-peek-yield-count                                                                                                    | 3840×2160 | 21.80   | 19.36   |
| 20261118-050806-ewb236-adaptive-auto                                                                                                       | 3840×2160 | 22.62   | 20.11   |
| 20261118-050958-ewb236-adaptive-off                                                                                                        | 3840×2160 | 22.29   | 19.59   |
| 20261118-051205-ewb236-adaptive-all                                                                                                        | 3840×2160 | 22.28   | 19.61   |
| 20261118-051413-ewb236-queue-create-performance                                                                                            | 3840×2160 | 21.00   | 18.73   |
| 20261118-051559-ewb236-queue-create-middle                                                                                                 | 3840×2160 | 21.89   | 19.41   |
| 20261118-051744-ewb236-queue-create-control                                                                                                | 3840×2160 | 21.88   | 19.48   |
| 20261118-051930-ewb236-queue-create-performance                                                                                            | 3840×2160 | 20.82   | 18.54   |
| 20261118-052123-ewb236-twoq-balanced                                                                                                       | 3840×2160 | 22.02   | 19.55   |
| 20261118-052307-ewb236-twoq-fg                                                                                                             | 3840×2160 | 36.03   | 32.42   |
| 20261118-052453-ewb236-oneq-fg-repeat                                                                                                      | 3840×2160 | 35.76   | 32.00   |
| 20261118-052841-ewb236-stock-fg-multiqueue                                                                                                 | 3840×2160 | 33.30   | 30.40   |
| 20261118-053019-ewb236-xess-balanced                                                                                                       | 3840×2160 | 13.84   | 12.38   |
| 20261118-053210-ewb236-fsr3-balanced                                                                                                       | 3840×2160 | 13.52   | 12.33   |
| 20261118-053407-ewb236-sm65-fg                                                                                                             | 3840×2160 | 33.35   | 29.73   |
| 20261118-053557-ewb236-d3d-timeline                                                                                                        | 3840×2160 | 20.54   | 18.31   |
| 20261118-054334-ewb234-proton-no-stagger                                                                                                   | 3840×2160 | 18.17   | 15.79   |
| 20261118-054704-ewb234-confirmed-xess                                                                                                      | 3840×2160 | 16.31   | 15.09   |
| 20261118-054848-ewb234-compiler-arm-fence                                                                                                  | 3840×2160 | 22.14   | 19.66   |
| 20261118-055335-ewb234-compiler-arm-fs-unroll                                                                                              | 3840×2160 | 21.55   | 18.35   |
| 20261118-055525-ewb234-compiler-arm-fs-weight                                                                                              | 3840×2160 | 22.85   | 20.11   |
| 20261118-055733-ewb234-capture-failed-compute                                                                                              | 3840×2160 | 20.45   | 17.45   |
| 20261118-055939-ewb234-depth-two                                                                                                           | 3840×2160 | 23.62   | 20.60   |
| 20261118-060137-ewb234-twoq-no-fg                                                                                                          | 3840×2160 | 22.16   | 19.41   |
| 20261118-060324-ewb234-steam-profile-repeat                                                                                                | 3840×2160 | 22.18   | 19.78   |
| 20261118-060514-ewb234-split-bank-real-game                                                                                                | 3840×2160 | 22.00   | 19.30   |
| 20261118-060722-ewb234-chunks-no-wait                                                                                                      | 3840×2160 | 20.54   | 18.25   |
| 20261118-060910-ewb234-anatomy-arm-fence                                                                                                   | 3840×2160 | 20.31   | 17.60   |
| 20261118-061055-ewb234-anatomy-arm-fs-weight                                                                                               | 3840×2160 | 21.55   | 18.69   |
| 20261118-061245-ewb234-depth-two-split-a                                                                                                   | 3840×2160 | 22.94   | 20.27   |
| 20261118-061429-ewb234-depth-two-split-idle32                                                                                              | 3840×2160 | 22.87   | 20.30   |
| 20261118-061615-ewb234-depth-two-split-b                                                                                                   | 3840×2160 | 22.34   | 19.78   |
| 20261118-061801-ewb234-depth-two-split-fg                                                                                                  | 3840×2160 | 35.49   | 31.75   |
| 20261118-062024-ewb234-checked-depth2-arm-compiler-stack-all                                                                               | 3840×2160 | 21.24   | 18.06   |
| 20261118-062224-ewb234-checked-depth2-arm-compiler-stack                                                                                   | 3840×2160 | 23.65   | 20.54   |
| 20261118-062428-ewb234-checked-depth2-arm-fs-weight                                                                                        | 3840×2160 | 23.12   | 20.57   |
| 20261118-062617-ewb234-checked-depth2-arm-split-bank                                                                                       | 3840×2160 | 21.42   | 18.95   |
| 20261118-062801-ewb234-checked-depth2-arm-compiler-stack-all                                                                               | 3840×2160 | 22.94   | 20.22   |
| 20261118-062949-ewb234-hot-offline-capture                                                                                                 | 3840×2160 | 19.95   | 16.21   |
| 20261118-063159-ewb234-release-stockpace                                                                                                   | 3840×2160 | 20.14   | 17.08   |
| 20261118-063405-ewb234-release-depthtwo                                                                                                    | 3840×2160 | 21.39   | 18.81   |
| 20261118-063550-ewb234-release-weight                                                                                                      | 3840×2160 | 22.88   | 19.96   |
| 20261118-063758-ewb234-release-depththree                                                                                                  | 3840×2160 | 22.42   | 19.85   |
| 20261118-063944-ewb234-siblings-counter                                                                                                    | 3840×2160 | 22.76   | 19.70   |
| 20261118-064158-ewb234-release-remat-control                                                                                               | 3840×2160 | 23.40   | 20.35   |
| 20261118-064408-ewb234-compute-stack-repeat                                                                                                | 3840×2160 | 22.93   | 20.14   |
| 20261118-064811-ewb234-shared-field-bounds                                                                                                 | 3840×2160 | 24.56   | 21.82   |
| 20261118-065523-ewb237-fixed-a                                                                                                             | 3840×2160 | 22.68   | 20.20   |
| 20261118-065659-ewb237-bounds-a                                                                                                            | 3840×2160 | 23.65   | 20.82   |
| 20261118-065840-ewb237-weight-a                                                                                                            | 3840×2160 | 23.01   | 20.40   |
| 20261118-070753-ewb234-proton-host-map-proof                                                                                               | 3840×2160 | 23.95   | 20.88   |
| 20261118-070946-ewb234-proton-host-map-control-a                                                                                           | 3840×2160 | 22.20   | 19.37   |
| 20261118-071130-ewb234-proton-host-map-a                                                                                                   | 3840×2160 | 22.14   | 19.70   |
| 20261118-071313-ewb234-proton-host-map-control-b                                                                                           | 3840×2160 | 23.10   | 20.41   |
| 20261118-071459-ewb234-proton-host-map-b                                                                                                   | 3840×2160 | 23.05   | 20.41   |
| 20261118-071853-ewb234-cpu-copy-counter-control                                                                                            | 1280×720  | 42.47   | 33.00   |
| 20261118-072045-ewb234-cpu-copy-counter-direct                                                                                             | 1280×720  | 45.82   | 36.30   |
| 20261118-072222-ewb234-direct-cached-pool                                                                                                  | 3840×2160 | 23.67   | 20.49   |
| 20261118-072421-ewb234-direct-cached-fg                                                                                                    | 3840×2160 | 36.80   | 32.95   |
| 20261118-072607-ewb234-all-field-bounds                                                                                                    | 3840×2160 | 21.15   | 17.78   |
| 20261118-072811-ewb234-field-parent-repeat                                                                                                 | 3840×2160 | 22.35   | 19.73   |
| 20261118-072957-ewb234-vector-field-a                                                                                                      | 3840×2160 | 20.96   | 17.66   |
| 20261118-073203-ewb234-vector-field-control                                                                                                | 3840×2160 | 23.13   | 20.37   |
| 20261118-073353-ewb234-vector-field-b                                                                                                      | 3840×2160 | 22.22   | 19.74   |
| 20261118-073627-ewb234-1440-native                                                                                                         | 2560×1440 | 25.07   | 22.17   |
| 20261118-073804-ewb234-4k-quality                                                                                                          | 3840×2160 | 20.67   | 17.99   |
| 20261118-073952-ewb234-4k-native                                                                                                           | 3840×2160 | 11.56   | 4.72    |
| 20261118-074203-ewb234-1440-native-b                                                                                                       | 2560×1440 | 24.98   | 22.06   |
| 20261118-074347-ewb234-pr413-fields-a                                                                                                      | 3840×2160 | 22.53   | 19.33   |
| 20261118-074559-ewb234-frontier-control                                                                                                    | 3840×2160 | 20.89   | 18.47   |
| 20261118-075430-ewb238-frontier-trace                                                                                                      | 3840×2160 | 23.22   | 20.32   |
| 20261118-075606-ewb238-frontier-plain                                                                                                      | 3840×2160 | 22.07   | 19.43   |
| 20261118-075749-ewb238-frontier-repeat                                                                                                     | 3840×2160 | 22.83   | 20.29   |
| 20261118-075936-ewb238-storage-f16-a                                                                                                       | 3840×2160 | 23.50   | 20.18   |
| 20261118-080142-ewb238-storage-control                                                                                                     | 3840×2160 | 22.95   | 19.78   |
| 20261118-080328-ewb238-reflections-off                                                                                                     | 3840×2160 | 24.32   | 21.56   |
| 20261118-080516-ewb238-fog-low                                                                                                             | 3840×2160 | 24.23   | 21.36   |
| 20261118-080702-ewb238-ao-off                                                                                                              | 3840×2160 | 23.34   | 20.45   |
| 20261118-080907-ewb238-combined-pcore                                                                                                      | 3840×2160 | 21.49   | 18.24   |
| 20261118-081107-ewb238-stage-sibling-pcore                                                                                                 | 3840×2160 | 21.85   | 19.50   |
| 20261118-081254-ewb238-combined-pcore-b                                                                                                    | 3840×2160 | 21.29   | 18.24   |
| 20261118-081456-ewb238-nov17-translation-a                                                                                                 | 3840×2160 | 21.05   | 17.81   |
| 20261118-081658-ewb238-oct02-translation                                                                                                   | 3840×2160 | 21.24   | 18.84   |
| 20261118-081845-ewb238-nov17-translation-b                                                                                                 | 3840×2160 | 21.18   | 18.92   |
| 20261118-082311-ewb238-cpu-combo-a                                                                                                         | 1280×720  | 45.94   | 37.03   |
| 20261118-082448-ewb238-cpu-combo-control-a                                                                                                 | 1280×720  | 45.75   | 37.75   |
| 20261118-082625-ewb238-cpu-direct-b                                                                                                        | 1280×720  | 44.76   | 36.24   |
| 20261118-082802-ewb238-cpu-combo-b                                                                                                         | 1280×720  | 44.83   | 36.36   |
| 20261118-082941-ewb238-cpu-combo-control-b                                                                                                 | 1280×720  | 42.99   | 36.48   |
| 20261118-083254-ewb238-family-a                                                                                                            | 3840×2160 | 24.61   | 21.57   |
| 20261118-083445-ewb238-family-parent-a                                                                                                     | 3840×2160 | 21.67   | 18.53   |
| 20261118-083647-ewb238-family-fg                                                                                                           | 3840×2160 | 34.72   | 30.65   |
| 20261118-083835-ewb238-family-b                                                                                                            | 3840×2160 | 23.33   | 20.63   |
| 20261118-084201-ewb238-marker-probe                                                                                                        | 3840×2160 | 23.86   | 20.87   |
| 20261118-084354-ewb238-explicit-layouts-a                                                                                                  | 3840×2160 | 24.69   | 21.35   |
| 20261118-084540-ewb238-proton-parent                                                                                                       | 3840×2160 | 22.51   | 19.93   |
| 20261118-084726-ewb238-explicit-layouts-b                                                                                                  | 3840×2160 | 24.40   | 21.06   |
| 20261118-085033-ewb238-placed-compression-a                                                                                                | 3840×2160 | 24.53   | 20.59   |
| 20261118-085224-ewb238-placed-control                                                                                                      | 3840×2160 | 22.73   | 19.95   |
| 20261118-085410-ewb238-placed-compression-b                                                                                                | 3840×2160 | 23.65   | 20.76   |
| 20261118-085558-ewb238-stack-layouts-a                                                                                                     | 3840×2160 | 24.51   | 20.58   |
| 20261118-085804-ewb238-stack-fg-a                                                                                                          | 3840×2160 | 35.58   | 31.36   |
| 20261118-085956-ewb238-stack-parent                                                                                                        | 3840×2160 | 23.26   | 20.52   |
| 20261118-090144-ewb238-stack-layouts-b                                                                                                     | 3840×2160 | 24.90   | 21.25   |
| 20261118-090330-ewb238-stack-fg-b                                                                                                          | 3840×2160 | 30.68   | 13.41   |
| 20261118-090531-ewb238-shader-target                                                                                                       | 3840×2160 | 21.02   | 18.45   |
| 20261118-090712-ewb238-shader-native                                                                                                       | 2560×1440 | 23.24   | 20.57   |
| 20261118-090856-ewb238-shader-fg                                                                                                           | 3840×2160 | 26.56   | 23.49   |
| 20261118-091155-ewb238-pso-balanced                                                                                                        | 3840×2160 | 12.73   | 11.18   |
| 20261118-091617-ewb238-pso-1440-native                                                                                                     | 2560×1440 | 13.23   | 11.09   |
| 20261118-091800-ewb238-pso-1440-balanced                                                                                                   | 2560×1440 | 21.92   | 18.55   |
| 20261118-091939-ewb238-pacer-efficient-a                                                                                                   | 3840×2160 | 38.59   | 33.66   |
| 20261118-092123-ewb238-pacer-stock-a                                                                                                       | 3840×2160 | 35.44   | 30.72   |
| 20261118-092313-ewb238-pacer-stock-b                                                                                                       | 3840×2160 | 38.31   | 34.02   |
| 20261118-092459-ewb238-pacer-efficient-b                                                                                                   | 3840×2160 | 31.08   | 13.34   |
| 20261118-092659-ewb238-ffx-event                                                                                                           | 3840×2160 | 36.47   | 32.43   |
| 20261118-092841-ewb238-ffx-control                                                                                                         | 3840×2160 | 29.01   | 12.26   |
| 20261118-093144-ewb238-topology-720-a                                                                                                      | 1280×720  | 50.74   | 41.36   |
| 20261118-093637-ewb238-topology-720-b                                                                                                      | 1280×720  | 48.69   | 40.19   |
| 20261118-093856-ewb238-marker-with-ordering                                                                                                | 3840×2160 | 23.37   | 19.80   |
| 20261118-100748-ewb234-recovery-manual-a                                                                                                   | 3840×2160 | 25.63   | 22.32   |
| 20261118-100923-ewb234-recovery-profile-a                                                                                                  | 3840×2160 | 25.51   | 22.36   |
| 20261118-101823-ewb234-wbi-nov17-wbi-private                                                                                               | 3840×2160 | 24.37   | 21.09   |
| 20261118-101958-ewb234-wbi-nov17-game-layouts                                                                                              | 3840×2160 | 23.37   | 20.58   |
| 20261118-102142-ewb234-wbi-nov17-wbi-private                                                                                               | 3840×2160 | 22.91   | 20.25   |
| 20261118-102329-ewb234-clears-arm-placed-render-clears                                                                                     | 3840×2160 | 21.28   | 17.45   |
| 20261118-102535-ewb234-clears-arm-family-placed-attachments                                                                                | 3840×2160 | 22.39   | 19.29   |
| 20261118-102720-ewb234-clears-arm-placed-render-clears                                                                                     | 3840×2160 | 22.04   | 19.06   |
| 20261118-103101-ewb234-poll-yield                                                                                                          | 3840×2160 | 24.85   | 21.38   |
| 20261118-103245-ewb234-poll-stock                                                                                                          | 3840×2160 | 22.38   | 19.75   |
| 20261118-103431-ewb234-poll-yield                                                                                                          | 3840×2160 | 24.26   | 20.73   |
| 20261118-103619-ewb234-workers-12                                                                                                          | 3840×2160 | 22.23   | 19.33   |
| 20261118-103809-ewb234-workers-18                                                                                                          | 3840×2160 | 22.18   | 19.46   |
| 20261118-103957-ewb234-workers-12                                                                                                          | 3840×2160 | 21.83   | 18.97   |
| 20261118-104149-ewb234-rep-nov17-fex-fill                                                                                                  | 3840×2160 | 23.67   | 20.46   |
| 20261118-104337-ewb234-rep-nov17-game-layouts                                                                                              | 3840×2160 | 24.82   | 21.55   |
| 20261118-104525-ewb234-rep-nov17-fex-fill                                                                                                  | 3840×2160 | 19.27   | 8.24    |
| 20261118-104814-ewb234-descriptor-nov17-single-range                                                                                       | 3840×2160 | 23.96   | 20.65   |
| 20261118-104949-ewb234-descriptor-nov17-game-layouts                                                                                       | 3840×2160 | 24.09   | 21.11   |
| 20261118-105135-ewb234-descriptor-nov17-game-layouts                                                                                       | 3840×2160 | 23.94   | 20.77   |
| 20261118-105321-ewb234-descriptor-nov17-single-range                                                                                       | 3840×2160 | 22.58   | 19.89   |
| 20261118-105527-ewb234-descriptor-call-shapes                                                                                              | 3840×2160 | 24.40   | 20.45   |
| 20261118-110050-ewb234-gather-nov17-game-layouts                                                                                           | 3840×2160 | 25.86   | 22.64   |
| 20261118-110225-ewb234-gather-nov17-gather                                                                                                 | 3840×2160 | 23.91   | 21.14   |
| 20261118-111304-ewb234-hostsrc-arm-placed-host-source                                                                                      | 3840×2160 | 23.33   | 19.61   |
| 20261118-111508-ewb234-hostsrc-arm-placed-copy-control                                                                                     | 3840×2160 | 25.64   | 21.34   |
| 20261118-111716-ewb234-hostsrc-arm-placed-copy-control                                                                                     | 3840×2160 | 22.30   | 19.51   |
| 20261118-111901-ewb234-hostsrc-arm-placed-host-source                                                                                      | 3840×2160 | 24.51   | 21.30   |
| 20261118-112322-ewb234-feed-timeline                                                                                                       | 3840×2160 | 25.87   | 22.74   |
| 20261118-112747-ewb234-fence-ready                                                                                                         | 3840×2160 | 22.44   | 19.61   |
| 20261118-113058-ewb234-feed-middle-local                                                                                                   | 3840×2160 | 25.91   | 22.82   |
| 20261118-113231-ewb234-feed-middle                                                                                                         | 3840×2160 | 24.48   | 21.31   |
| 20261118-113412-ewb234-feed-middle                                                                                                         | 3840×2160 | 24.03   | 20.89   |
| 20261118-113600-ewb234-feed-middle-local                                                                                                   | 3840×2160 | 24.05   | 20.69   |
| 20261118-113750-ewb234-before-priority-1                                                                                                   | 3840×2160 | 22.46   | 19.62   |
| 20261118-113936-ewb234-before-priority-2                                                                                                   | 3840×2160 | 24.51   | 20.86   |
| 20261118-114403-ewb234-after-priority                                                                                                      | 1024×768  | 46.73   | 38.94   |
| 20261118-114617-ewb240-scheduler-warmup                                                                                                    | 1024×768  | 49.81   | 41.11   |
| 20261118-114753-ewb240-scheduler-priority-1                                                                                                | 3840×2160 | 24.71   | 21.47   |
| 20261118-114936-ewb240-scheduler-priority-2                                                                                                | 3840×2160 | 22.84   | 20.19   |
| 20261118-115122-ewb240-scheduler-fences                                                                                                    | 3840×2160 | 23.09   | 20.45   |
| 20261118-115348-ewb234-after-priority-retry                                                                                                | 3840×2160 | 23.84   | 20.96   |
| 20261118-115537-ewb234-after-priority-second                                                                                               | 3840×2160 | 22.78   | 19.95   |
| 20261118-115721-ewb234-return-fences                                                                                                       | 3840×2160 | 23.98   | 20.80   |
| 20261118-120323-ewb234-present-chain                                                                                                       | 3840×2160 | 24.47   | 21.36   |
| 20261118-120525-ewb234-dispatch-nice                                                                                                       | 3840×2160 | 25.64   | 22.73   |
| 20261118-120700-ewb234-dispatch-control                                                                                                    | 3840×2160 | 24.71   | 21.67   |
| 20261118-120846-ewb234-dispatch-control                                                                                                    | 3840×2160 | 24.18   | 21.00   |
| 20261118-121031-ewb234-dispatch-nice                                                                                                       | 3840×2160 | 22.82   | 20.12   |
| 20261118-121219-ewb234-dispatch-trace-nice                                                                                                 | 3840×2160 | 25.03   | 21.46   |
| 20261118-121615-ewb234-array-members                                                                                                       | 3840×2160 | 24.88   | 21.44   |
| 20261118-121926-ewb234-retirement-control                                                                                                  | 3840×2160 | 25.84   | 22.88   |
| 20261118-122059-ewb234-slice-short                                                                                                         | 3840×2160 | 25.59   | 22.46   |
| 20261118-122243-ewb234-slice-control                                                                                                       | 3840×2160 | 24.39   | 21.25   |
| 20261118-122428-ewb234-slice-short-trace                                                                                                   | 3840×2160 | 25.39   | 21.54   |
| 20261118-122612-ewb234-event-slice                                                                                                         | 3840×2160 | 25.02   | 21.39   |
| 20261118-122801-ewb234-event-trace                                                                                                         | 3840×2160 | 25.06   | 21.29   |
| 20261118-122947-ewb234-control                                                                                                             | 3840×2160 | 22.53   | 19.96   |
| 20261118-123133-ewb234-event-repeat                                                                                                        | 3840×2160 | 22.86   | 20.31   |
| 20261118-123319-ewb234-local-event-control-trace                                                                                           | 3840×2160 | 22.55   | 19.86   |
| 20261118-123612-ewb241-local-event-warmup                                                                                                  | 3840×2160 | 24.49   | 21.27   |
| 20261118-123752-ewb241-local-event-1                                                                                                       | 3840×2160 | 22.69   | 20.13   |
| 20261118-123937-ewb241-local-event-2                                                                                                       | 3840×2160 | 22.71   | 20.23   |
| 20261118-124125-ewb241-local-event-trace                                                                                                   | 3840×2160 | 22.60   | 20.07   |
| 20261118-124354-ewb234-after-local-event                                                                                                   | 3840×2160 | 24.46   | 21.52   |
| 20261118-124541-ewb234-game-dispatch-10                                                                                                    | 3840×2160 | 24.02   | 21.03   |
| 20261118-124727-ewb234-fex-cache-0                                                                                                         | 3840×2160 | 22.74   | 20.01   |
| 20261118-124915-ewb234-fex-cache-1                                                                                                         | 3840×2160 | 24.00   | 20.92   |
| 20261118-125102-ewb234-fex-cache-1                                                                                                         | 3840×2160 | 24.06   | 21.10   |
| 20261118-125251-ewb234-fex-cache-0                                                                                                         | 3840×2160 | 24.98   | 21.46   |
| 20261118-125454-ewb234-fex-small-warm-parent                                                                                               | 3840×2160 | 24.51   | 21.32   |
| 20261118-125638-ewb234-fex-small-warm-fields                                                                                               | 3840×2160 | 24.96   | 21.52   |
| 20261118-125826-ewb234-fex-small-fields                                                                                                    | 3840×2160 | 21.83   | 9.42    |
| 20261118-130020-ewb234-fex-small-parent                                                                                                    | 3840×2160 | 25.14   | 21.83   |
| 20261118-130204-ewb234-fex-small-parent                                                                                                    | 3840×2160 | 23.30   | 20.20   |
| 20261118-130355-ewb234-fex-small-fields                                                                                                    | 3840×2160 | 23.02   | 20.22   |
| 20261118-130543-ewb234-source-commands-trace                                                                                               | 3840×2160 | 23.98   | 20.59   |
| 20261118-130914-ewb242-hotspot-balanced-a                                                                                                  | 3840×2160 | 24.98   | 22.19   |
| 20261118-131051-ewb242-hotspot-balanced-b                                                                                                  | 3840×2160 | 24.30   | 21.23   |
| 20261118-131611-ewb234-auto-fan-readback                                                                                                   | 3840×2160 | 23.21   | 20.25   |
| 20261118-131902-ewb243-fans-auto-a                                                                                                         | 3840×2160 | 23.59   | 20.31   |
| 20261118-132042-ewb243-fans-cool-a                                                                                                         | 3840×2160 | 26.44   | 23.24   |
| 20261118-132222-ewb243-fans-cool-b                                                                                                         | 3840×2160 | 26.61   | 23.67   |
| 20261118-132359-ewb243-fans-auto-b                                                                                                         | 3840×2160 | 25.25   | 21.92   |
| 20261118-132628-ewb234-query-reset-trace                                                                                                   | 3840×2160 | 24.52   | 21.63   |
| 20261118-132811-ewb234-peek-burst-a                                                                                                        | 3840×2160 | 24.22   | 21.39   |
| 20261118-132955-ewb234-peek-stock-a                                                                                                        | 3840×2160 | 22.78   | 20.16   |
| 20261118-133141-ewb234-peek-stock-b                                                                                                        | 3840×2160 | 22.70   | 20.16   |
| 20261118-133327-ewb234-peek-burst-b                                                                                                        | 3840×2160 | 24.02   | 21.07   |
| 20261118-133909-ewb244-hotspot-assist-a                                                                                                    | 3840×2160 | 26.79   | 23.89   |
| 20261118-134045-ewb244-hotspot-assist-b                                                                                                    | 3840×2160 | 27.16   | 24.04   |
| 20261118-134220-ewb244-hotspot-assist-peek-stock                                                                                           | 3840×2160 | 26.20   | 23.30   |
| 20261118-134357-ewb244-hotspot-assist-peek-burst                                                                                           | 3840×2160 | 27.02   | 24.06   |
| 20261118-134713-pr-wine-scoped-a                                                                                                           | 3840×2160 | 25.63   | 22.25   |
| 20261118-134851-pr-wine-stock-a                                                                                                            | 3840×2160 | 23.33   | 20.73   |
| 20261118-135035-pr-wine-stock-b                                                                                                            | 3840×2160 | 23.18   | 20.51   |
| 20261118-135220-pr-wine-scoped-b                                                                                                           | 3840×2160 | 23.19   | 20.30   |
| 20261118-135535-ewb245-assist-reviewed                                                                                                     | 3840×2160 | 27.09   | 23.84   |
| 20261118-135911-pr-d3d-control-a                                                                                                           | 3840×2160 | 19.49   | 16.52   |
| 20261118-140049-pr-d3d-profile-a                                                                                                           | 3840×2160 | 23.36   | 20.62   |
| 20261118-140233-pr-d3d-profile-b                                                                                                           | 3840×2160 | 24.19   | 21.10   |
| 20261118-140416-pr-d3d-control-b                                                                                                           | 3840×2160 | 19.60   | 16.90   |
| 20261118-140612-pr-mesa-control-a                                                                                                          | 3840×2160 | 21.45   | 18.40   |
| 20261118-140818-pr-mesa-placed-a                                                                                                           | 3840×2160 | 21.83   | 18.56   |
| 20261118-141026-pr-mesa-placed-b                                                                                                           | 3840×2160 | 22.36   | 19.57   |
| 20261118-141214-pr-mesa-control-b                                                                                                          | 3840×2160 | 24.11   | 19.71   |
| 20261118-141428-pr-mesa-control-c                                                                                                          | 3840×2160 | 23.73   | 20.16   |
| 20261118-141617-pr-mesa-placed-c                                                                                                           | 3840×2160 | 24.64   | 21.34   |
| 20261118-141912-pr-combined-combined-a                                                                                                     | 3840×2160 | 23.39   | 20.76   |
| 20261118-142050-pr-combined-control-retry                                                                                                  | 3840×2160 | 16.26   | 14.17   |
| 20261118-142237-pr-combined-combined-b                                                                                                     | 3840×2160 | 23.89   | 20.74   |
| 20261118-142421-pr-recovery-single-a                                                                                                       | 3840×2160 | 18.65   | 16.40   |
| 20261118-142609-pr-recovery-layouts-a                                                                                                      | 3840×2160 | 16.10   | 14.14   |
| 20261118-142757-pr-recovery-policy-only                                                                                                    | 3840×2160 | 23.83   | 20.37   |
| 20261118-142945-pr-recovery-single-b                                                                                                       | 3840×2160 | 17.35   | 15.17   |
| 20261118-143306-ewb234-stock-repeat-a                                                                                                      | 3840×2160 | 20.34   | 17.91   |
| 20261118-143441-ewb234-stock-repeat-b                                                                                                      | 3840×2160 | 18.17   | 15.92   |
| 20261118-143935-ewb246-render-port-stock-a                                                                                                 | 3840×2160 | 19.35   | 17.33   |
| 20261118-144115-ewb246-render-port-stock-b                                                                                                 | 3840×2160 | 19.05   | 16.85   |
| 20261118-144301-ewb246-render-port-stock-c                                                                                                 | 3840×2160 | 16.20   | 14.47   |
| 20261118-144446-ewb246-render-port-stock-d                                                                                                 | 3840×2160 | 18.86   | 16.17   |
| 20261118-144632-ewb246-render-port-profile-a                                                                                               | 3840×2160 | 21.91   | 19.41   |
| 20261118-144819-ewb246-render-port-profile-b                                                                                               | 3840×2160 | 23.00   | 20.10   |
| 20261118-145256-pr-recovery-stock-validation                                                                                               | 3840×2160 | 5.15    | 3.51    |
| 20261118-145725-pr-validation-profile                                                                                                      | 3840×2160 | 5.33    | 3.67    |
| 20261118-150142-pr-validation-null-profile                                                                                                 | 3840×2160 | 5.24    | 3.54    |
| 20261118-150602-pr-null-timed-profile                                                                                                      | 3840×2160 | 24.55   | 21.17   |
| 20261118-150741-pr-null-timed-null-profile                                                                                                 | 3840×2160 | 23.53   | 20.87   |
| 20261118-151142-pr-null-timed-repeat-null-profile                                                                                          | 3840×2160 | 23.51   | 20.85   |
| 20261118-151321-pr-null-timed-repeat-profile                                                                                               | 3840×2160 | 22.88   | 20.21   |
| 20261118-153114-prset-nine-a                                                                                                               | 3840×2160 | 25.91   | 23.06   |
| 20261118-153319-prset-nine-d                                                                                                               | 3840×2160 | 25.21   | 22.61   |
| 20261118-153452-prset-nine-c                                                                                                               | 3840×2160 | 25.71   | 22.96   |
| 20261118-153708-prset-before-a                                                                                                             | 3840×2160 | 15.96   | 14.33   |
| 20261118-153911-prset-before-b                                                                                                             | 3840×2160 | 13.33   | 11.82   |
| 20261118-154105-prset-before-c                                                                                                             | 3840×2160 | 14.73   | 13.30   |
| 20261118-155346-ft-minlod-a                                                                                                                | 3840×2160 | 25.48   | 22.66   |
| 20261118-155523-ft-control-a                                                                                                               | 3840×2160 | 25.12   | 22.41   |
| 20261118-155658-ft-control-b                                                                                                               | 3840×2160 | 25.62   | 22.86   |
| 20261118-155835-ft-minlod-b                                                                                                                | 3840×2160 | 25.05   | 22.51   |
| 20261118-160050-ft-keytest-control-a                                                                                                       | 3840×2160 | 25.00   | 21.97   |
| 20261118-160236-ft-keytest-minlod-key-a                                                                                                    | 3840×2160 | 25.48   | 22.46   |
| 20261118-160427-ft-keytest-minlod-key-b                                                                                                    | 3840×2160 | 25.36   | 22.73   |
| 20261118-160604-ft-keytest-control-b                                                                                                       | 3840×2160 | 25.73   | 22.85   |
| 20261118-160744-ft-descriptors-single-a                                                                                                    | 3840×2160 | 25.46   | 22.68   |
| 20261118-160935-ft-descriptors-split-a                                                                                                     | 3840×2160 | 25.01   | 22.40   |
| 20261118-161112-ft-descriptors-split-b                                                                                                     | 3840×2160 | 25.82   | 23.15   |
| 20261118-161250-ft-descriptors-single-b                                                                                                    | 3840×2160 | 25.71   | 22.94   |
| 20261118-161429-ft-null-candidate-a                                                                                                        | 3840×2160 | 25.73   | 22.99   |
| 20261118-161606-ft-null-control-a                                                                                                          | 3840×2160 | 25.03   | 22.37   |
| 20261118-161743-ft-null-control-b                                                                                                          | 3840×2160 | 24.90   | 22.29   |
| 20261118-161920-ft-null-candidate-b                                                                                                        | 3840×2160 | 24.94   | 22.03   |
| 20261118-162059-ft-stock-trace                                                                                                             | 3840×2160 | 25.45   | 22.41   |
| 20261118-162423-ft-sync-control-a                                                                                                          | 3840×2160 | 25.54   | 22.67   |
| 20261118-162557-ft-sync-ownwait-a                                                                                                          | 3840×2160 | 25.39   | 22.63   |
| 20261118-162750-ft-sync-cumulative-a                                                                                                       | 3840×2160 | 25.19   | 22.28   |
| 20261118-162941-ft-sync-cumulative-b                                                                                                       | 3840×2160 | 25.45   | 22.53   |
| 20261118-163118-ft-sync-ownwait-b                                                                                                          | 3840×2160 | 25.62   | 22.76   |
| 20261118-163256-ft-sync-control-b                                                                                                          | 3840×2160 | 24.70   | 22.07   |
| 20261118-163437-scale-reviewed-1280x720                                                                                                    | 1280×720  | 51.77   | 42.99   |
| 20261118-163608-scale-reviewed-2560x1440                                                                                                   | 2560×1440 | 36.93   | 32.29   |
| 20261118-163741-scale-reviewed-3840x2160                                                                                                   | 3840×2160 | 24.87   | 22.18   |
| 20261118-164025-ft-observed-control-a                                                                                                      | 3840×2160 | 25.37   | 22.70   |
| 20261118-164200-ft-observed-cached-a                                                                                                       | 3840×2160 | 24.76   | 22.16   |
| 20261118-164337-ft-observed-cached-b                                                                                                       | 3840×2160 | 25.46   | 22.65   |
| 20261118-164514-ft-observed-control-b                                                                                                      | 3840×2160 | 24.68   | 21.83   |
| 20261118-164658-fixed-internal-4k-a                                                                                                        | 3840×2160 | 28.58   | 25.60   |
| 20261118-164833-fixed-internal-1440-a                                                                                                      | 2560×1440 | 39.77   | 34.79   |
| 20261118-165008-fixed-internal-1440-b                                                                                                      | 2560×1440 | 39.92   | 34.96   |
| 20261118-165141-fixed-internal-4k-b                                                                                                        | 3840×2160 | 28.97   | 25.73   |
| 20261118-165503-ft-sm-control-a                                                                                                            | 3840×2160 | 24.51   | 21.99   |
| 20261118-165636-ft-sm-denorm-a                                                                                                             | 3840×2160 | 24.13   | 20.67   |
| 20261118-165831-ft-sm-denorm-b                                                                                                             | 3840×2160 | 24.74   | 22.09   |
| 20261118-170009-ft-sm-control-b                                                                                                            | 3840×2160 | 25.69   | 22.79   |
| 20261118-170147-gpu-study-control                                                                                                          | 3840×2160 | 24.64   | 22.03   |
| 20261118-170324-gpu-study-denorm                                                                                                           | 3840×2160 | 24.62   | 21.97   |
| 20261118-170503-pass-cost-fixed-1440                                                                                                       | 2560×1440 | 31.78   | 28.13   |
| 20261118-170636-pass-cost-fixed-4k                                                                                                         | 3840×2160 | 23.75   | 21.19   |
| 20261118-170814-scale-reviewed-verified-4k-a                                                                                               | 3840×2160 | 28.23   | 24.88   |
| 20261118-170950-pass-cost-matched-1620                                                                                                     | 2880×1620 | 25.52   | 22.60   |
| 20261118-171125-pass-cost-matched-4k                                                                                                       | 3840×2160 | 23.70   | 21.09   |
| 20261118-171300-scale-reviewed-matched-4k-a                                                                                                | 3840×2160 | 28.96   | 25.78   |
| 20261118-171437-scale-reviewed-matched-1620-a                                                                                              | 2880×1620 | 30.97   | 27.36   |
| 20261118-171612-scale-reviewed-matched-1620-b                                                                                              | 2880×1620 | 30.68   | 26.69   |
| 20261118-171747-scale-reviewed-matched-4k-b                                                                                                | 3840×2160 | 28.98   | 25.72   |
| 20261118-171922-ft-render-control-a                                                                                                        | 3840×2160 | 25.63   | 22.85   |
| 20261118-172100-ft-render-reg160-a                                                                                                         | 3840×2160 | 24.49   | 20.97   |
| 20261118-172253-ft-render-reg160-b                                                                                                         | 3840×2160 | 24.95   | 22.26   |
| 20261118-172430-ft-render-control-b                                                                                                        | 3840×2160 | 24.85   | 22.24   |
| 20261118-172751-ft-bounds-limit-a                                                                                                          | 3840×2160 | 25.57   | 22.54   |
| 20261118-172939-ft-bounds-control-a                                                                                                        | 3840×2160 | 25.43   | 22.73   |
| 20261118-173116-ft-bounds-control-b                                                                                                        | 3840×2160 | 24.77   | 21.93   |
| 20261118-173253-ft-bounds-limit-b                                                                                                          | 3840×2160 | 24.87   | 22.13   |
| 20261118-173433-ft-db-desc-a                                                                                                               | 3840×2160 | 26.13   | 23.23   |
| 20261118-173629-ft-db-control-a                                                                                                            | 3840×2160 | 25.58   | 22.72   |
| 20261118-174054-ft-db-control-b                                                                                                            | 3840×2160 | 25.37   | 22.74   |
| 20261118-174227-ft-db-desc-b                                                                                                               | 3840×2160 | 25.79   | 22.85   |
| 20261118-174409-ft-bounds-control-c                                                                                                        | 3840×2160 | 24.80   | 21.97   |
| 20261118-174546-ft-bounds-limit-c                                                                                                          | 3840×2160 | 26.05   | 23.27   |
| 20261118-174721-ft-bounds-limit-d                                                                                                          | 3840×2160 | 24.99   | 22.41   |
| 20261118-174858-ft-bounds-control-d                                                                                                        | 3840×2160 | 24.93   | 22.24   |
| 20261118-175048-ft-wide-control-a                                                                                                          | 3840×2160 | 24.97   | 22.32   |
| 20261118-175223-ft-wide-wide-a                                                                                                             | 3840×2160 | 24.92   | 21.28   |
| 20261118-175419-ft-wide-both-a                                                                                                             | 3840×2160 | 26.67   | 23.68   |
| 20261118-175614-ft-wide-both-b                                                                                                             | 3840×2160 | 26.36   | 23.41   |
| 20261118-175751-ft-wide-wide-b                                                                                                             | 3840×2160 | 25.29   | 22.44   |
| 20261118-175931-ft-wide-control-b                                                                                                          | 3840×2160 | 25.01   | 22.35   |
| 20261118-180125-ft-wide-both-c                                                                                                             | 3840×2160 | 26.74   | 23.78   |
| 20261118-180300-ft-wide-control-c                                                                                                          | 3840×2160 | 25.67   | 22.91   |
| 20261118-180513-ft-trace-final-control                                                                                                     | 3840×2160 | 24.94   | 22.39   |
| 20261118-181649-ft-reviewed-control-a-try1                                                                                                 | 3840×2160 | 25.94   | 23.24   |
| 20261118-181825-ft-reviewed-both-a-try1                                                                                                    | 3840×2160 | 26.70   | 23.70   |
| 20261118-182017-ft-reviewed-both-b-try1                                                                                                    | 3840×2160 | 26.82   | 23.88   |
| 20261118-182155-ft-reviewed-control-b-try1                                                                                                 | 3840×2160 | 25.75   | 23.01   |
| 20261118-182339-ft-reviewed-desc-a-try1                                                                                                    | 3840×2160 | 25.27   | 22.34   |
| 20261118-182533-ft-reviewed-control-c-try1                                                                                                 | 3840×2160 | 24.94   | 22.28   |
| 20261118-182711-ft-reviewed-control-d-try1                                                                                                 | 3840×2160 | 24.95   | 22.34   |
| 20261118-182849-ft-reviewed-desc-b-try1                                                                                                    | 3840×2160 | 25.40   | 22.65   |
| 20261118-184146-sched1-1-control-try1                                                                                                      | 3840×2160 | 26.65   | 23.77   |
| 20261118-184322-sched1-2-noparity-try1                                                                                                     | 3840×2160 | 26.32   | 23.69   |
| 20261118-184500-sched1-3-slice-try1                                                                                                        | 3840×2160 | 26.11   | 23.37   |
| 20261118-184638-sched1-4-slice-try1                                                                                                        | 3840×2160 | 26.62   | 23.52   |
| 20261118-184818-sched1-5-noparity-try1                                                                                                     | 3840×2160 | 27.26   | 24.08   |
| 20261118-184956-sched1-6-control-try1                                                                                                      | 3840×2160 | 26.56   | 23.70   |
| 20261118-185156-rtw1-1-rtw-try1                                                                                                            | 3840×2160 | 26.53   | 23.95   |
| 20261118-185332-rtw1-2-control-try1                                                                                                        | 3840×2160 | 25.54   | 22.66   |
| 20261118-185510-rtw1-3-control-try1                                                                                                        | 3840×2160 | 26.62   | 23.79   |
| 20261118-185650-rtw1-4-rtw-try1                                                                                                            | 3840×2160 | 26.46   | 23.67   |
| 20261118-185830-rtw1-5-rtw-try1                                                                                                            | 3840×2160 | 26.11   | 23.28   |
| 20261118-190210-tr-control-1-control-try1                                                                                                  | 3840×2160 | 26.49   | 23.15   |
| 20261118-190349-tr-rtw-1-rtw-try1                                                                                                          | 3840×2160 | 26.54   | 23.70   |
| 20261118-190718-tf-base-1-control-try1                                                                                                     | 3840×2160 | 26.00   | 23.24   |
| 20261118-191034-anat-1-control-try1                                                                                                        | 3840×2160 | 26.41   | 22.97   |
| 20261118-191326-tr-nots-1-control-try1                                                                                                     | 3840×2160 | 28.40   | 24.83   |
| 20261118-191608-tr-noreset-1-control-try1                                                                                                  | 3840×2160 | 25.84   | 22.48   |
| 20261118-191756-tr-nocopy-1-control-try1                                                                                                   | 3840×2160 | 24.85   | 21.01   |
| 20261118-192006-tr-ctl2-1-control-try1                                                                                                     | 3840×2160 | 25.67   | 22.84   |
| 20261118-192142-tr-nots2-1-control-try1                                                                                                    | 3840×2160 | 27.78   | 24.21   |
| 20261118-201825-tr-k247a-1-control-try1                                                                                                    | 3840×2160 | 26.82   | 23.45   |
| 20261118-202003-tr-k247nots-1-control-try1                                                                                                 | 3840×2160 | 27.76   | 24.67   |
| 20261118-202207-tr-k247nokts-1-control-try1                                                                                                | 3840×2160 | 27.44   | 23.89   |
| 20261118-202726-st-1-st0-try1                                                                                                              | 3840×2160 | 26.24   | 22.94   |
| 20261118-202902-st-2-st2-try1                                                                                                              | 3840×2160 | 26.57   | 23.69   |
| 20261118-203040-st-3-st1-try1                                                                                                              | 3840×2160 | 25.90   | 23.11   |
| 20261118-203218-st-4-st0-try1                                                                                                              | 3840×2160 | 26.38   | 23.02   |
| 20261118-203651-tier-T2-probe                                                                                                              | 2560×1600 | 26.18   | 22.67   |
| 20261118-203832-tier-T1-probe                                                                                                              | 1920×1200 | 41.30   | 35.74   |
| 20261118-204009-tier-T4-probe                                                                                                              | 2560×1600 | 30.69   | 26.33   |
| 20261118-204700-tier-T2-onscreen-probe                                                                                                     | 2560×1600 | 25.88   | 22.25   |
| 20261118-204944-tier-base-T1-p1                                                                                                            | 1920×1200 | 46.63   | 41.11   |
| 20261118-205115-tier-base-T1-p2                                                                                                            | 1920×1200 | 40.83   | 35.57   |
| 20261118-205254-tier-base-T2-p1                                                                                                            | 2560×1600 | 25.63   | 22.51   |
| 20261118-205438-tier-base-T2-p2                                                                                                            | 2560×1600 | 25.22   | 22.21   |
| 20261118-205623-tier-base-T4-p1                                                                                                            | 2560×1600 | 31.76   | 27.52   |
| 20261118-205809-tier-base-T4-p2                                                                                                            | 2560×1600 | 31.69   | 27.26   |
| 20261118-210010-tier-base-T1-p3                                                                                                            | 1920×1200 | 40.22   | 35.15   |
| 20261118-210145-tier-base-T2-p3                                                                                                            | 2560×1600 | 25.19   | 22.04   |
| 20261118-210330-tier-base-T3-p1                                                                                                            | 1920×1200 | 30.67   | 26.42   |
| 20261118-211547-tier-opt-control-T2-p1                                                                                                     | 2560×1600 | 26.02   | 22.38   |
| 20261118-211722-tier-opt-control-T2-p2                                                                                                     | 2560×1600 | 24.32   | 21.26   |
| 20261118-211909-tier-opt-control-T2-p3                                                                                                     | 2560×1600 | 25.96   | 22.72   |
| 20261118-212338-tier-opt-compression-T2-p1                                                                                                 | 2560×1600 | 27.84   | 24.23   |
| 20261118-212525-tier-opt-compression-T2-p2                                                                                                 | 2560×1600 | 25.68   | 22.05   |
| 20261118-212716-tier-opt-compression-T2-p3                                                                                                 | 2560×1600 | 25.69   | 22.51   |
| 20261118-213122-tier-opt-245-compress-T2-p1                                                                                                | 2560×1600 | 29.25   | 25.68   |
| 20261118-213257-tier-opt-245-compress-T2-p2                                                                                                | 2560×1600 | 28.84   | 25.31   |
| 20261118-213434-tier-opt-245-compress-T2-p3                                                                                                | 2560×1600 | 28.11   | 24.67   |
| 20261118-213609-tier-opt-anatomy-wide                                                                                                      | 2560×1600 | 27.08   | 23.00   |
| 20261118-213800-tier-opt-245-vector-T2-p1                                                                                                  | 2560×1600 | 27.08   | 23.22   |
| 20261118-213954-tier-opt-245-vector-T2-p2                                                                                                  | 2560×1600 | 28.35   | 24.73   |
| 20261118-214129-tier-opt-245-vector-T2-p3                                                                                                  | 2560×1600 | 27.37   | 23.96   |
| 20261118-214323-tier-opt-245-reg-weight-T2-p1                                                                                              | 2560×1600 | 28.35   | 24.38   |
| 20261118-214506-tier-opt-245-reg-weight-T2-p2                                                                                              | 2560×1600 | 29.00   | 25.02   |
| 20261118-214644-tier-opt-245-reg-weight-T2-p3                                                                                              | 2560×1600 | 29.19   | 25.71   |
| 20261118-215055-tier-opt-245-scheduled-cached-T2-p1                                                                                        | 2560×1600 | 28.13   | 23.98   |
| 20261118-215237-tier-opt-245-scheduled-cached-T2-p2                                                                                        | 2560×1600 | 29.08   | 25.57   |
| 20261118-215414-tier-opt-245-scheduled-cached-T2-p3                                                                                        | 2560×1600 | 29.06   | 25.55   |
| 20261118-215934-tier-opt-245-remat-T2-p1                                                                                                   | 2560×1600 | 29.34   | 25.53   |
| 20261118-220117-tier-opt-245-remat-T2-p2                                                                                                   | 2560×1600 | 29.09   | 25.37   |
| 20261118-220405-tier-opt-249-remat-T2-p1                                                                                                   | 2560×1600 | 28.71   | 25.00   |
| 20261118-220540-tier-opt-249-remat-T2-p2                                                                                                   | 2560×1600 | 29.30   | 25.55   |
| 20261118-220715-tier-opt-249-remat-T2-p3                                                                                                   | 2560×1600 | 28.79   | 25.09   |
| 20261118-220853-tier-screen-249-blocks-submit-T2                                                                                           | 2560×1600 | 29.31   | 25.59   |
| 20261118-221200-tier-screen-249-shadow-T2                                                                                                  | 2560×1600 | 29.30   | 25.18   |
| 20261118-221658-tier-opt-250-shadow-T2-p1                                                                                                  | 2560×1600 | 30.67   | 26.53   |
| 20261118-221839-tier-opt-250-shadow-T2-p2                                                                                                  | 2560×1600 | 30.66   | 26.92   |
| 20261118-222126-tier-screen-guard250-T2                                                                                                    | 2560×1600 | 29.72   | 25.72   |
| 20261118-222308-tier-screen-narrow250-T2                                                                                                   | 2560×1600 | 30.12   | 25.92   |
| 20261118-222518-tier-screen-depth250-T2                                                                                                    | 2560×1600 | 31.62   | 27.22   |
| 20261118-222718-tier-screen-inline250-T2                                                                                                   | 2560×1600 | 30.64   | 26.50   |
| 20261118-222927-tier-final-250-depth-T2-p1                                                                                                 | 2560×1600 | 31.33   | 27.06   |
| 20261118-223058-tier-final-250-depth-T2-p2                                                                                                 | 2560×1600 | 31.35   | 27.35   |
| 20261118-224433-tier-final-252-prs-plus-twelve-T2-p1                                                                                       | 2560×1600 | 31.26   | 26.93   |
| 20261118-224614-tier-final-252-prs-plus-twelve-T2-p2                                                                                       | 2560×1600 | 31.84   | 27.81   |
| 20261118-224745-tier-final-252-prs-plus-twelve-T2-p3                                                                                       | 2560×1600 | 31.67   | 27.44   |
| 20261118-224951-tier-final-252-pr-control-T2-p1                                                                                            | 2560×1600 | 30.16   | 26.13   |
| 20261118-225132-tier-final-252-pr-control-T2-p2                                                                                            | 2560×1600 | 30.04   | 26.47   |
| 20261118-235409-tier-daily252-T1-p1                                                                                                        | 1920×1200 | 52.18   | 45.25   |
| 20261118-235538-tier-daily252-T1-p2                                                                                                        | 1920×1200 | 51.72   | 44.62   |
| 20261118-235706-tier-daily252-T2-p1                                                                                                        | 2560×1600 | 31.20   | 26.90   |
| 20261118-235837-tier-daily252-T2-p2                                                                                                        | 2560×1600 | 31.17   | 26.91   |
| 20261119-000008-tier-daily252-T4-p1                                                                                                        | 2560×1600 | 39.94   | 34.04   |
| 20261119-000139-tier-daily252-T4-p2                                                                                                        | 2560×1600 | 40.08   | 34.11   |
| 20261119-000917-tier-wgbudget-control-1-T2                                                                                                 | 2560×1600 | 31.02   | 26.49   |
| 20261119-001122-tier-wgbudget-candidate-2-T2                                                                                               | 2560×1600 | 31.10   | 27.01   |
| 20261119-001322-tier-wgbudget-candidate-3-T2                                                                                               | 2560×1600 | 31.16   | 27.11   |
| 20261119-001513-tier-wgbudget-control-4-T2                                                                                                 | 2560×1600 | 31.13   | 26.75   |
| 20261119-001647-tier-wgbudget-native-pso-T2                                                                                                | 2560×1600 | 25.95   | 22.69   |
| 20261119-001824-tier-wgbudget-capture-T2                                                                                                   | 2560×1600 | 30.79   | 26.12   |
| 20261119-002047-tier-wgbudget-native-modules-T2                                                                                            | 2560×1600 | 31.44   | 27.08   |
| 20261119-002852-tier-screen-next10-t2-wg-control-a-T2                                                                                      | 2560×1600 | 31.73   | 27.74   |
| 20261119-003023-tier-screen-next10-next10-licm-b-T2                                                                                        | 2560×1600 | 31.31   | 26.69   |
| 20261119-003206-tier-screen-next10-next10-loops208-c-T2                                                                                    | 2560×1600 | 31.42   | 27.37   |
| 20261119-003349-tier-screen-next10-t2-wg-control-d-T2                                                                                      | 2560×1600 | 31.25   | 26.72   |
| 20261119-003523-tier-screen-next10-address-e-T2                                                                                            | 2560×1600 | 30.76   | 26.52   |
| 20261119-003704-tier-screen-next10-anatomy-f-T2                                                                                            | 2560×1600 | 31.55   | 27.31   |
| 20261119-003837-tier-next10-filtered-t2-wg-control-T2                                                                                      | 2560×1600 | 31.18   | 26.96   |
| 20261119-004009-tier-next10-filtered-next10-loops208-T2                                                                                    | 2560×1600 | 30.67   | 26.51   |
| 20261119-004145-tier-screen-next10-frag-capture-T2                                                                                         | 2560×1600 | 31.00   | 26.65   |
| 20261119-004521-tier-next10-graphics-time-control-T2                                                                                       | 2560×1600 | 18.02   | 14.69   |
| 20261119-004706-tier-screen-next10-satfield-1-T2                                                                                           | 2560×1600 | 32.37   | 27.63   |
| 20261119-004848-tier-screen-next10-looppre-1-T2                                                                                            | 2560×1600 | 31.31   | 27.06   |
| 20261119-005031-tier-screen-next10-control-e-T2                                                                                            | 2560×1600 | 31.13   | 26.98   |
| 20261119-005228-tier-screen-next10-sat-crossover-next10-satfield-1-T2                                                                      | 2560×1600 | 32.06   | 27.49   |
| 20261119-005420-tier-screen-next10-sat-crossover-t2-wg-control-2-T2                                                                        | 2560×1600 | 31.73   | 27.59   |
| 20261119-005613-tier-screen-next10-sat-crossover-t2-wg-control-3-T2                                                                        | 2560×1600 | 31.22   | 27.19   |
| 20261119-005804-tier-screen-next10-sat-crossover-next10-satfield-4-T2                                                                      | 2560×1600 | 32.28   | 27.82   |
| 20261119-005936-tier-screen-next10-satremaining-1-T2                                                                                       | 2560×1600 | 32.11   | 27.83   |
| 20261119-010118-tier-screen-next10-tiled4g-1-T2                                                                                            | 2560×1600 | 31.17   | 26.33   |
| 20261119-010259-tier-screen-next10-linked-daily-T2                                                                                         | 2560×1600 | 29.72   | 25.28   |
| 20261119-010432-tier-screen-next10-satpack-1-T2                                                                                            | 2560×1600 | 31.55   | 27.14   |
| 20261119-010612-tier-screen-next10-sathazard-1-T2                                                                                          | 2560×1600 | 32.03   | 27.60   |
| 20261119-010753-tier-screen-next10-satfield-mid-T2                                                                                         | 2560×1600 | 32.23   | 27.72   |
| 20261119-010927-tier-screen-next10-satmeta-1-T2                                                                                            | 2560×1600 | 32.18   | 27.68   |
| 20261119-011110-tier-screen-next10-satimm-1-T2                                                                                             | 2560×1600 | 31.34   | 25.77   |
| 20261119-011352-tier-screen-next10-satgvn-1-T2                                                                                             | 2560×1600 | 30.15   | 26.15   |
| 20261119-011536-tier-screen-next10-satbatch3-1-T2                                                                                          | 2560×1600 | 31.95   | 27.07   |
| 20261119-011719-tier-screen-next10-stage-trace-T2                                                                                          | 2560×1600 | 32.52   | 28.14   |
| 20261119-011854-tier-screen-next10-satubo-1-T2                                                                                             | 2560×1600 | 31.96   | 27.46   |
| 20261119-012035-tier-screen-next10-affinefields-1-T2                                                                                       | 2560×1600 | 31.87   | 26.88   |
| 20261119-012216-tier-screen-next10-ubo-capture-T2                                                                                          | 2560×1600 | 32.62   | 28.30   |
| 20261119-012711-tier-screen-next10-geom4-1-T2                                                                                              | 2560×1600 | 31.55   | 27.09   |
| 20261119-012947-tier-screen-next10-linked-geometry-T2                                                                                      | 2560×1600 | 30.34   | 25.78   |
| 20261119-013129-tier-screen-next10-linked-geom-control-T2                                                                                  | 2560×1600 | 30.38   | 25.78   |
| 20261119-013522-tier-screen-next10-fragment-uniform-1-T2                                                                                   | 2560×1600 | 31.85   | 27.32   |
| 20261119-013703-tier-screen-next10-satfield-control-3-T2                                                                                   | 2560×1600 | 32.14   | 28.03   |
| 20261119-014033-tier-screen-next10-413-1-T2                                                                                                | 2560×1600 | 31.32   | 26.01   |
| 20261119-014214-tier-screen-next10-renderclear-1-T2                                                                                        | 2560×1600 | 31.78   | 26.46   |
| 20261119-014438-tier-screen-next10-184-wave-1-T2                                                                                           | 2560×1600 | 31.89   | 27.55   |
| 20261119-014619-tier-screen-next10-144-wave-1-T2                                                                                           | 2560×1600 | 31.93   | 27.26   |
| 20261119-014820-tier-screen-next10-widecolor-1-T2                                                                                          | 2560×1600 | 32.05   | 27.56   |
| 20261119-015000-tier-screen-next10-unialu-1-T2                                                                                             | 2560×1600 | 32.37   | 28.05   |
| 20261119-015140-tier-screen-next10-image-shapes-T2                                                                                         | 2560×1600 | 32.06   | 27.30   |
| 20261119-015359-tier-screen-next10-mipcolor-1-T2                                                                                           | 2560×1600 | 32.29   | 27.84   |
| 20261119-015612-tier-screen-next10-byteimage-1-T2                                                                                          | 2560×1600 | 31.61   | 27.34   |
| 20261119-015817-tier-screen-next10-mipcrossover-satmipcolor-1-T2                                                                           | 2560×1600 | 32.44   | 27.98   |
| 20261119-015952-tier-screen-next10-mipcrossover-satfield-1-T2                                                                              | 2560×1600 | 32.05   | 27.56   |
| 20261119-020125-tier-screen-next10-mipcrossover-satfield-2-T2                                                                              | 2560×1600 | 32.47   | 28.17   |
| 20261119-020256-tier-screen-next10-mipcrossover-satmipcolor-2-T2                                                                           | 2560×1600 | 32.12   | 27.73   |
| 20261119-020647-tier-screen-next10-wgshape-satgroup128-T2                                                                                  | 2560×1600 | 32.12   | 27.63   |
| 20261119-020828-tier-screen-next10-wgshape-satgroup32-T2                                                                                   | 2560×1600 | 32.06   | 27.69   |
| 20261119-021010-tier-screen-next10-wgshape-satfield-T2                                                                                     | 2560×1600 | 32.02   | 27.90   |
| 20261119-021244-tier-screen-next10-physical-clear-T2                                                                                       | 2560×1600 | 32.33   | 28.13   |
| 20261119-021423-tier-screen-next10-discard-followers-T2                                                                                    | 2560×1600 | 31.92   | 27.48   |
| 20261119-021604-tier-screen-next10-physical-cross-satlinear2-T2                                                                            | 2560×1600 | 31.99   | 27.82   |
| 20261119-021734-tier-screen-next10-physical-cross-satfield-T2                                                                              | 2560×1600 | 32.40   | 28.06   |
| 20261119-021907-tier-screen-next10-physical-cross-satfield-T2                                                                              | 2560×1600 | 32.41   | 28.12   |
| 20261119-022038-tier-screen-next10-physical-cross-satlinear2-T2                                                                            | 2560×1600 | 31.85   | 27.36   |
| 20261119-022211-tier-screen-next10-render-init-satpassinit-T2                                                                              | 2560×1600 | 32.11   | 27.83   |
| 20261119-022352-tier-screen-next10-render-init-satpasszero-T2                                                                              | 2560×1600 | 31.95   | 27.36   |
| 20261119-022533-tier-screen-next10-discard-uses2-T2                                                                                        | 2560×1600 | 32.02   | 27.45   |
| 20261119-022726-tier-screen-next10-atomic-cross-satatomic-T2                                                                               | 2560×1600 | 30.79   | 26.70   |
| 20261119-022908-tier-screen-next10-atomic-cross-satfield-T2                                                                                | 2560×1600 | 32.47   | 28.31   |
| 20261119-023043-tier-screen-next10-atomic-cross-satfield-T2                                                                                | 2560×1600 | 32.28   | 27.89   |
| 20261119-023216-tier-screen-next10-atomic-cross-satatomic-T2                                                                               | 2560×1600 | 31.06   | 27.06   |
| 20261119-023350-tier-screen-next10-group-traversal-satballot-T2                                                                            | 2560×1600 | 32.13   | 27.67   |
| 20261119-023530-tier-screen-next10-group-traversal-satgrid8-T2                                                                             | 2560×1600 | 32.35   | 28.06   |
| 20261119-023711-tier-screen-next10-group-traversal-satgrid4-T2                                                                             | 2560×1600 | 31.65   | 27.58   |
| 20261119-023852-tier-screen-next10-group-traversal-satfield-T2                                                                             | 2560×1600 | 32.03   | 27.77   |
| 20261119-024032-tier-screen-next10-view-satextent0-T2                                                                                      | 2560×1600 | 31.99   | 27.07   |
| 20261119-024212-tier-screen-next10-view-satextentmip-T2                                                                                    | 2560×1600 | 32.58   | 28.21   |
| 20261119-024353-tier-screen-next10-view-satfield-T2                                                                                        | 2560×1600 | 31.85   | 27.64   |
| 20261119-024551-tier-screen-next10-mip-extent-cross-satextentmip-T2                                                                        | 2560×1600 | 32.28   | 28.13   |
| 20261119-024722-tier-screen-next10-mip-extent-cross-satfield-T2                                                                            | 2560×1600 | 32.21   | 27.77   |
| 20261119-024852-tier-screen-next10-mip-extent-cross-satfield-T2                                                                            | 2560×1600 | 32.26   | 27.85   |
| 20261119-025025-tier-screen-next10-mip-extent-cross-satextentmip-T2                                                                        | 2560×1600 | 32.28   | 27.87   |
| 20261119-025156-tier-screen-next10-memory-batch-satjoin4-T2                                                                                | 2560×1600 | 32.06   | 27.47   |
| 20261119-025337-tier-screen-next10-memory-batch-satjoin16-T2                                                                               | 2560×1600 | 32.34   | 27.82   |
| 20261119-025518-tier-screen-next10-memory-batch-satjoin-T2                                                                                 | 2560×1600 | 31.81   | 27.70   |
| 20261119-025659-tier-screen-next10-memory-batch-satfield-T2                                                                                | 2560×1600 | 31.99   | 27.65   |
| 20261119-025832-tier-screen-next10-current-timeline-T2                                                                                     | 2560×1600 | 31.68   | 27.45   |
| 20261119-030006-tier-screen-next10-grid-join-cross-satgridjoin-T2                                                                          | 2560×1600 | 31.91   | 27.00   |
| 20261119-030147-tier-screen-next10-grid-join-cross-satfield-T2                                                                             | 2560×1600 | 32.03   | 27.91   |
| 20261119-030320-tier-screen-next10-grid-join-cross-satfield-T2                                                                             | 2560×1600 | 32.26   | 27.98   |
| 20261119-030451-tier-screen-next10-grid-join-cross-satgridjoin-T2                                                                          | 2560×1600 | 32.43   | 27.93   |
| 20261119-030622-tier-screen-next10-depth-reject-T2                                                                                         | 2560×1600 | 31.70   | 27.10   |
| 20261119-030843-tier-screen-next10-submit-geometry-satsubmit8-T2                                                                           | 2560×1600 | 32.32   | 27.63   |
| 20261119-031024-tier-screen-next10-submit-geometry-satfield-T2                                                                             | 2560×1600 | 31.67   | 27.35   |
| 20261119-031412-tier-screen-next10-shared-layout-T2                                                                                        | 2560×1600 | 31.82   | 27.56   |
| 20261119-031637-tier-screen-next10-tilehistory-sattilehistory-T2                                                                           | 2560×1600 | 31.87   | 27.03   |
| 20261119-031818-tier-screen-next10-tilehistory-satfield-T2                                                                                 | 2560×1600 | 31.97   | 27.36   |
| 20261119-032010-tier-screen-next10-tile-producer-T2                                                                                        | 2560×1600 | 32.05   | 27.57   |
| 20261119-032202-tier-screen-next10-indirect-overlap-T2                                                                                     | 2560×1600 | 32.08   | 27.84   |
| 20261119-032432-tier-screen-next10-constant-budget-satcprog320-T2                                                                          | 2560×1600 | 31.96   | 27.50   |
| 20261119-032617-tier-screen-next10-constant-budget-satcprog192-T2                                                                          | 2560×1600 | 31.74   | 27.12   |
| 20261119-032757-tier-screen-next10-constant-budget-satfield-T2                                                                             | 2560×1600 | 31.92   | 27.30   |
| 20261119-032932-tier-screen-next10-word-transfer-trace-T2                                                                                  | 2560×1600 | 31.74   | 27.47   |
| 20261119-033553-tier-screen-next10-count-upload-T2                                                                                         | 2560×1600 | 31.96   | 27.59   |
| 20261119-033753-next10-wbi-census                                                                                                          | 2560×1600 | 32.42   | 28.12   |
| 20261119-034001-tier-screen-next10-marker-reference-T2                                                                                     | 2560×1600 | 31.83   | 27.56   |
| 20261119-034342-tier-screen-next10-marker-ordered-T2                                                                                       | 2560×1600 | 32.14   | 27.46   |
| 20261119-035334-tier-screen-next10-loop-sampling-T2                                                                                        | 2560×1600 | 32.35   | 27.90   |
| 20261119-035527-tier-screen-next10-loop-cross-1-satfield-T2                                                                                | 2560×1600 | 32.34   | 27.94   |
| 20261119-035700-tier-screen-next10-loop-cross-2-satlooppipes-T2                                                                            | 2560×1600 | 31.93   | 27.43   |
| 20261119-035830-tier-screen-next10-loop-cross-3-satlooppipes-T2                                                                            | 2560×1600 | 32.26   | 28.07   |
| 20261119-040001-tier-screen-next10-loop-cross-4-satfield-T2                                                                                | 2560×1600 | 31.94   | 27.66   |
| 20261119-040132-tier-screen-next10-branch-sampling-T2                                                                                      | 2560×1600 | 31.84   | 25.96   |
| 20261119-040720-tier-screen-next10-field-affine-T2                                                                                         | 2560×1600 | 31.64   | 26.12   |
| 20261119-041411-tier-screen-next10-full-simd-T2                                                                                            | 2560×1600 | 31.56   | 27.28   |
| 20261119-041552-tier-screen-next10-inputs-cpu-T2                                                                                           | 2560×1600 | 32.40   | 28.09   |
| 20261119-042059-tier-screen-next10-sattiletwins-T2                                                                                         | 2560×1600 | 31.92   | 27.74   |
| 20261119-042331-tier-screen-next10-sattilelocal-T2                                                                                         | 2560×1600 | 32.17   | 27.36   |
| 20261119-042936-tier-screen-next10-satfpmin-T2                                                                                             | 2560×1600 | 31.86   | 27.65   |
| 20261119-043127-next10-merge-census-T2                                                                                                     | 2560×1600 | 32.29   | 28.03   |
| 20261119-043336-tier-screen-next10-satvolume-T2                                                                                            | 2560×1600 | 31.91   | 27.49   |
| 20261119-043534-tier-screen-next10-satfpuses-T2                                                                                            | 2560×1600 | 31.78   | 27.36   |
| 20261119-044422-tier-screen-next10-packedfull-T2                                                                                           | 2560×1600 | 32.51   | 28.18   |
| 20261119-044603-tier-screen-next10-nearcache-T2                                                                                            | 2560×1600 | 31.81   | 27.50   |
| 20261119-044744-tier-screen-next10-packed-satfield-A-1-T2                                                                                  | 2560×1600 | 31.93   | 27.15   |
| 20261119-044919-tier-screen-next10-packed-satpackedfull-B-1-T2                                                                             | 2560×1600 | 32.17   | 27.38   |
| 20261119-045051-tier-screen-next10-packed-satpackedfull-B-2-T2                                                                             | 2560×1600 | 32.36   | 27.89   |
| 20261119-045224-tier-screen-next10-packed-satfield-A-2-T2                                                                                  | 2560×1600 | 32.40   | 28.19   |
| 20261119-045420-tier-screen-next10-packedplaced-T2                                                                                         | 2560×1600 | 31.94   | 27.59   |
| 20261119-045601-tier-screen-next10-viewlimits-T2                                                                                           | 2560×1600 | 32.20   | 27.98   |
| 20261119-045805-tier-screen-next10-localquads-T2                                                                                           | 2560×1600 | 31.82   | 27.34   |
| 20261119-045946-tier-screen-next10-packed-satpackedfull-B-3-T2                                                                             | 2560×1600 | 32.11   | 27.74   |
| 20261119-050119-tier-screen-next10-packed-satfield-A-3-T2                                                                                  | 2560×1600 | 32.06   | 27.60   |
| 20261119-050251-tier-screen-next10-packed-satfield-A-4-T2                                                                                  | 2560×1600 | 32.05   | 27.71   |
| 20261119-050422-tier-screen-next10-packed-satpackedfull-B-4-T2                                                                             | 2560×1600 | 32.40   | 28.04   |
| 20261119-051012-tier-screen-next10-packedcopyfix-T2                                                                                        | 2560×1600 | 31.99   | 27.56   |
| 20261119-051336-tier-screen-next10-rematerialize-satunialu-B-1-T2                                                                          | 2560×1600 | 32.30   | 28.05   |
| 20261119-051519-tier-screen-next10-rematerialize-satfield-A-1-T2                                                                           | 2560×1600 | 31.56   | 26.72   |
| 20261119-051651-tier-screen-next10-rematerialize-satfield-A-2-T2                                                                           | 2560×1600 | 32.14   | 27.70   |
| 20261119-051824-tier-screen-next10-rematerialize-satunialu-B-2-T2                                                                          | 2560×1600 | 32.36   | 28.11   |
| 20261119-052048-tier-screen-next10-computecopies-T2                                                                                        | 2560×1600 | 31.89   | 27.10   |
| 20261119-052246-tier-screen-next10-coord-min-T2                                                                                            | 2560×1600 | 32.27   | 27.85   |
| 20261119-053041-tier-screen-next10-bc-stream-T2                                                                                            | 2560×1600 | 31.67   | 27.09   |
| 20261119-053222-tier-screen-next10-bc-trace-T2                                                                                             | 2560×1600 | 31.60   | 26.99   |
| 20261119-054008-tier-screen-next10-bc-compiled-T2                                                                                          | 2560×1600 | 32.04   | 27.66   |
| 20261119-054305-tier-screen-next10-bc-tails-T2                                                                                             | 2560×1600 | 31.96   | 27.19   |
| 20261119-054504-tier-screen-next10-fields-repeat-t2-wg-control-1-T2                                                                        | 2560×1600 | 30.99   | 25.97   |
| 20261119-054707-tier-screen-next10-fields-repeat-next10-satfield-2-T2                                                                      | 2560×1600 | 31.89   | 27.77   |
| 20261119-054900-tier-screen-next10-fields-repeat-next10-satfield-3-T2                                                                      | 2560×1600 | 32.65   | 28.36   |
| 20261119-055051-tier-screen-next10-fields-repeat-t2-wg-control-4-T2                                                                        | 2560×1600 | 31.20   | 26.94   |
| 20261119-055224-tier-screen-next10-direct-desc-T2                                                                                          | 2560×1600 | 31.81   | 27.47   |
| 20261119-055514-tier-screen-next10-steadyfan-next10-satfield-1-T2                                                                          | 2560×1600 | 32.44   | 28.08   |
| 20261119-055656-tier-screen-next10-steadyfan-t2-wg-control-2-T2                                                                            | 2560×1600 | 31.05   | 27.02   |
| 20261119-055837-tier-screen-next10-steadyfan-t2-wg-control-3-T2                                                                            | 2560×1600 | 31.47   | 27.30   |
| 20261119-060018-tier-screen-next10-steadyfan-next10-satfield-4-T2                                                                          | 2560×1600 | 32.47   | 28.22   |
| 20261119-060930-tier-screen-next10-rect-count-next10-satrectcount-1-T2                                                                     | 2560×1600 | 32.15   | 27.78   |
| 20261119-061119-tier-screen-next10-rect-count-next10-satfield-2-T2                                                                         | 2560×1600 | 32.28   | 27.86   |
| 20261119-061302-tier-screen-next10-rect-count-next10-satfield-3-T2                                                                         | 2560×1600 | 31.98   | 27.77   |
| 20261119-061442-tier-screen-next10-rect-count-next10-satrectcount-4-T2                                                                     | 2560×1600 | 32.23   | 27.81   |
| 20261119-061650-tier-screen-next10-rect-alternatives-next10-satfield-1-T2                                                                  | 2560×1600 | 32.07   | 27.88   |
| 20261119-061831-tier-screen-next10-rect-alternatives-next10-satscissorspan-2-T2                                                            | 2560×1600 | 32.06   | 27.83   |
| 20261119-062023-tier-screen-next10-rect-alternatives-next10-satrecttri-3-T2                                                                | 2560×1600 | 31.88   | 27.55   |
| 20261119-062214-tier-screen-next10-rect-alternatives-next10-satfield-4-T2                                                                  | 2560×1600 | 32.09   | 27.75   |
| 20261119-062442-tier-screen-next10-resourceprep-next10-satresourceprep-1-T2                                                                | 2560×1600 | 31.94   | 27.52   |
| 20261119-062633-tier-screen-next10-resourceprep-next10-satfield-2-T2                                                                       | 2560×1600 | 32.40   | 28.06   |
| 20261119-062815-tier-screen-next10-resourceprep-next10-satfield-3-T2                                                                       | 2560×1600 | 32.42   | 28.02   |
| 20261119-062956-tier-screen-next10-resourceprep-next10-satresourceprep-4-T2                                                                | 2560×1600 | 32.14   | 27.89   |
| 20261119-063129-tier-screen-next10-rect-same-command-census-T2                                                                             | 2560×1600 | 30.12   | 25.45   |
| 20261119-063455-tier-screen-next10-root-prefix-next10-satrootprefix-1-T2                                                                   | 2560×1600 | 32.21   | 27.77   |
| 20261119-063646-tier-screen-next10-root-prefix-next10-satfield-2-T2                                                                        | 2560×1600 | 32.15   | 27.87   |
| 20261119-063830-tier-screen-next10-root-prefix-next10-satfield-3-T2                                                                        | 2560×1600 | 31.98   | 27.86   |
| 20261119-064011-tier-screen-next10-root-prefix-next10-satrootprefix-4-T2                                                                   | 2560×1600 | 32.54   | 28.19   |
| 20261119-064216-tier-screen-next10-covered-tile-next10-satcoveredtile-1-T2                                                                 | 2560×1600 | 32.39   | 27.83   |
| 20261119-064409-tier-screen-next10-covered-tile-next10-satfield-2-T2                                                                       | 2560×1600 | 31.97   | 27.74   |
| 20261119-064552-tier-screen-next10-covered-tile-next10-satfield-3-T2                                                                       | 2560×1600 | 32.01   | 27.67   |
| 20261119-064732-tier-screen-next10-covered-tile-next10-satcoveredtile-4-T2                                                                 | 2560×1600 | 32.19   | 28.01   |
| 20261119-064905-tier-screen-next10-root-shape-census-T2                                                                                    | 2560×1600 | 31.90   | 27.24   |
| 20261119-065102-tier-screen-next10-covered-reverse-next10-satfield-1-T2                                                                    | 2560×1600 | 32.33   | 28.09   |
| 20261119-065245-tier-screen-next10-covered-reverse-next10-satcoveredtile-2-T2                                                              | 2560×1600 | 32.17   | 27.69   |
| 20261119-065428-tier-screen-next10-covered-reverse-next10-satcoveredtile-3-T2                                                              | 2560×1600 | 32.29   | 27.97   |
| 20261119-065608-tier-screen-next10-covered-reverse-next10-satfield-4-T2                                                                    | 2560×1600 | 32.47   | 28.16   |
| 20261119-065759-tier-screen-next10-register-last-read-next10-satdeadoperand-1-T2                                                           | 2560×1600 | 32.05   | 27.76   |
| 20261119-065950-tier-screen-next10-register-last-read-next10-satfield-2-T2                                                                 | 2560×1600 | 32.04   | 27.72   |
| 20261119-070131-tier-screen-next10-register-last-read-next10-satfield-3-T2                                                                 | 2560×1600 | 32.35   | 28.05   |
| 20261119-070311-tier-screen-next10-register-last-read-next10-satdeadoperand-4-T2                                                           | 2560×1600 | 32.13   | 27.84   |
| 20261119-070502-tier-screen-next10-root-dma-next10-satrootdma-1-T2                                                                         | 2560×1600 | 31.81   | 27.30   |
| 20261119-070653-tier-screen-next10-root-dma-next10-satfield-2-T2                                                                           | 2560×1600 | 32.19   | 27.93   |
| 20261119-070836-tier-screen-next10-root-dma-next10-satfield-3-T2                                                                           | 2560×1600 | 32.13   | 27.91   |
| 20261119-071019-tier-screen-next10-root-dma-next10-satrootdma-4-T2                                                                         | 2560×1600 | 32.13   | 27.89   |
| 20261119-071210-tier-screen-next10-copy-texture-next10-satfield-1-T2                                                                       | 2560×1600 | 32.44   | 28.03   |
| 20261119-071350-tier-screen-next10-copy-texture-next10-satsmallcopy-2-T2                                                                   | 2560×1600 | 32.13   | 27.99   |
| 20261119-071543-tier-screen-next10-copy-texture-next10-satcopytable2-3-T2                                                                  | 2560×1600 | 32.33   | 27.46   |
| 20261119-071736-tier-screen-next10-copy-texture-next10-satsamplegap-4-T2                                                                   | 2560×1600 | 31.99   | 27.71   |
| 20261119-071929-tier-screen-next10-copy-texture-next10-satfield-5-T2                                                                       | 2560×1600 | 32.30   | 27.83   |
| 20261119-072125-tier-screen-next10-root-prefix-reverse-next10-satfield-1-T2                                                                | 2560×1600 | 32.45   | 28.21   |
| 20261119-072308-tier-screen-next10-root-prefix-reverse-next10-satrootprefix-2-T2                                                           | 2560×1600 | 31.91   | 27.64   |
| 20261119-072453-tier-screen-next10-root-prefix-reverse-next10-satrootprefix-3-T2                                                           | 2560×1600 | 32.19   | 27.84   |
| 20261119-072636-tier-screen-next10-root-prefix-reverse-next10-satfield-4-T2                                                                | 2560×1600 | 32.16   | 27.96   |
| 20261119-072812-tier-screen-next10-pixel-proof-T2                                                                                          | 2560×1600 | 31.71   | 27.42   |
| 20261119-073213-tier-screen-next10-copy-waves-next10-satcopywaves-1-T2                                                                     | 2560×1600 | 32.25   | 27.67   |
| 20261119-073406-tier-screen-next10-copy-waves-next10-satfield-2-T2                                                                         | 2560×1600 | 32.31   | 27.91   |
| 20261119-073551-tier-screen-next10-copy-waves-next10-satfield-3-T2                                                                         | 2560×1600 | 32.29   | 27.83   |
| 20261119-073733-tier-screen-next10-copy-waves-next10-satcopywaves-4-T2                                                                     | 2560×1600 | 32.41   | 28.22   |
| 20261119-073928-tier-screen-next10-pixel-bounds-next10-satpixelbounds-1-T2                                                                 | 2560×1600 | 32.09   | 27.77   |
| 20261119-074120-tier-screen-next10-pixel-bounds-next10-satfield-2-T2                                                                       | 2560×1600 | 32.32   | 28.03   |
| 20261119-074305-tier-screen-next10-pixel-bounds-next10-satfield-3-T2                                                                       | 2560×1600 | 32.41   | 28.08   |
| 20261119-074448-tier-screen-next10-pixel-bounds-next10-satpixelbounds-4-T2                                                                 | 2560×1600 | 32.61   | 28.19   |
| 20261119-074640-tier-screen-next10-stencil-axis-next10-sataxisfetch-1-T2                                                                   | 2560×1600 | 32.07   | 27.81   |
| 20261119-074833-tier-screen-next10-stencil-axis-next10-satfield-2-T2                                                                       | 2560×1600 | 31.87   | 27.73   |
| 20261119-075016-tier-screen-next10-stencil-axis-next10-satfield-3-T2                                                                       | 2560×1600 | 32.13   | 27.96   |
| 20261119-075159-tier-screen-next10-stencil-axis-next10-sataxisfetch-4-T2                                                                   | 2560×1600 | 32.25   | 27.92   |
| 20261119-075351-tier-screen-next10-spill-cost-next10-satspillclean-1-T2                                                                    | 2560×1600 | 31.89   | 27.37   |
| 20261119-075542-tier-screen-next10-spill-cost-next10-satfield-2-T2                                                                         | 2560×1600 | 32.09   | 27.77   |
| 20261119-075725-tier-screen-next10-spill-cost-next10-satfield-3-T2                                                                         | 2560×1600 | 32.33   | 28.02   |
| 20261119-075908-tier-screen-next10-spill-cost-next10-satspillclean-4-T2                                                                    | 2560×1600 | 32.06   | 27.89   |
| 20261119-080058-diag-next10-resolution-1920x1200-1                                                                                         | 1920×1200 | 42.36   | 36.25   |
| 20261119-080237-diag-next10-resolution-2560x1600-2                                                                                         | 2560×1600 | 32.63   | 28.42   |
| 20261119-080418-diag-next10-resolution-2560x1600-3                                                                                         | 2560×1600 | 32.28   | 27.90   |
| 20261119-080601-diag-next10-resolution-1920x1200-4                                                                                         | 1920×1200 | 42.72   | 36.39   |
| 20261119-080748-tier-screen-next10-stencil-reverse-next10-satfield-1-T2                                                                    | 2560×1600 | 32.34   | 27.77   |
| 20261119-081330-tier-screen-next10-post-recovery-control-T2                                                                                | 2560×1600 | 32.27   | 27.89   |
| 20261119-081523-diag-next10-profile-1920x1200-1                                                                                            | 1920×1200 | 32.84   | 28.46   |
| 20261119-081700-diag-next10-profile-2560x1600-2                                                                                            | 2560×1600 | 26.45   | 23.07   |
| 20261119-082901-tier-screen-next10-balanced-min-next10-satbalancedmin-1-T2                                                                 | 2560×1600 | 32.43   | 28.09   |
| 20261119-083052-tier-screen-next10-balanced-min-next10-satfield-2-T2                                                                       | 2560×1600 | 31.98   | 27.88   |
| 20261119-083235-tier-screen-next10-balanced-min-next10-satfield-3-T2                                                                       | 2560×1600 | 32.32   | 28.10   |
| 20261119-083417-tier-screen-next10-balanced-min-next10-satbalancedmin-4-T2                                                                 | 2560×1600 | 32.06   | 27.84   |
| 20261119-083620-tier-screen-next10-balanced-reverse-next10-satfield-1-T2                                                                   | 2560×1600 | 32.03   | 27.73   |
| 20261119-083803-tier-screen-next10-balanced-reverse-next10-satbalancedmin-2-T2                                                             | 2560×1600 | 32.05   | 27.68   |
| 20261119-083946-tier-screen-next10-balanced-reverse-next10-satbalancedmin-3-T2                                                             | 2560×1600 | 31.89   | 27.62   |
| 20261119-084129-tier-screen-next10-balanced-reverse-next10-satfield-4-T2                                                                   | 2560×1600 | 32.39   | 28.10   |
| 20261119-084321-tier-screen-next10-shared-overwrite-next10-satsharedoverwrite-1-T2                                                         | 2560×1600 | 32.10   | 27.68   |
| 20261119-084514-tier-screen-next10-shared-overwrite-next10-satfield-2-T2                                                                   | 2560×1600 | 32.15   | 27.90   |
| 20261119-084657-tier-screen-next10-shared-overwrite-next10-satfield-3-T2                                                                   | 2560×1600 | 32.14   | 27.84   |
| 20261119-084839-tier-screen-next10-shared-overwrite-next10-satsharedoverwrite-4-T2                                                         | 2560×1600 | 32.16   | 28.03   |
| 20261119-085500-tier-screen-next10-texture-banks-next10-satsampleevictwide-1-T2                                                            | 2560×1600 | 31.97   | 27.83   |
| 20261119-085650-tier-screen-next10-texture-banks-next10-satfield-2-T2                                                                      | 2560×1600 | 31.81   | 27.68   |
| 20261119-085833-tier-screen-next10-texture-banks-next10-satfield-3-T2                                                                      | 2560×1600 | 32.58   | 28.41   |
| 20261119-090014-tier-screen-next10-texture-banks-next10-satsampleevictwide-4-T2                                                            | 2560×1600 | 32.85   | 28.32   |
| 20261119-090205-diag-next10-bank-profile-satfield-1                                                                                        | 2560×1600 | 26.65   | 23.19   |
| 20261119-090344-diag-next10-bank-profile-satsampleevictwide-2                                                                              | 2560×1600 | 26.70   | 23.22   |
| 20261119-090533-diag-next10-fog-low-satfield-1                                                                                             | 2560×1600 | 27.99   | 24.16   |
| 20261119-090719-tier-screen-next10-texture-banks-reverse-next10-satfield-1-T2                                                              | 2560×1600 | 32.44   | 28.05   |
| 20261119-090902-tier-screen-next10-texture-banks-reverse-next10-satsampleevictwide-2-T2                                                    | 2560×1600 | 32.33   | 27.98   |
| 20261119-091045-tier-screen-next10-texture-banks-reverse-next10-satsampleevictwide-3-T2                                                    | 2560×1600 | 32.11   | 28.01   |
| 20261119-091228-tier-screen-next10-texture-banks-reverse-next10-satfield-4-T2                                                              | 2560×1600 | 31.76   | 27.62   |
| 20261119-091442-tier-screen-next10-texture-banks-third-next10-satfield-1-T2                                                                | 2560×1600 | 32.32   | 28.07   |
| 20261119-091623-tier-screen-next10-texture-banks-third-next10-satsampleevictwide-2-T2                                                      | 2560×1600 | 32.18   | 27.51   |
| 20261119-091804-tier-screen-next10-texture-banks-third-next10-satsampleevictwide-3-T2                                                      | 2560×1600 | 32.77   | 28.20   |
| 20261119-091947-tier-screen-next10-texture-banks-third-next10-satfield-4-T2                                                                | 2560×1600 | 32.18   | 27.95   |
| 20261119-092137-tier-screen-next10-gather-pr482-next10-satfield-1-T2                                                                       | 2560×1600 | 32.23   | 27.91   |
| 20261119-092638-tier-screen-next10-gather-pr482-next10-satfield-1-T2                                                                       | 2560×1600 | 31.96   | 27.77   |
| 20261119-092819-tier-screen-next10-gather-pr482-next10-sat482lib-2-T2                                                                      | 2560×1600 | 31.63   | 27.52   |
| 20261119-093012-tier-screen-next10-gather-pr482-next10-satgather128-3-T2                                                                   | 2560×1600 | 31.86   | 27.07   |
| 20261119-093205-tier-screen-next10-gather-pr482-next10-satfield-4-T2                                                                       | 2560×1600 | 32.52   | 28.16   |
| 20261119-093359-tier-screen-next10-three-mesa-t2-wg-control-1-T2                                                                           | 2560×1600 | 31.09   | 26.90   |
| 20261119-093550-tier-screen-next10-three-mesa-next10-satsampleevictwide-2-T2                                                               | 2560×1600 | 32.71   | 28.39   |
| 20261119-093731-tier-screen-next10-three-mesa-next10-satfield-3-T2                                                                         | 2560×1600 | 32.01   | 27.80   |
| 20261119-093914-tier-screen-next10-three-mesa-next10-satfield-4-T2                                                                         | 2560×1600 | 32.07   | 27.72   |
| 20261119-094056-tier-screen-next10-three-mesa-next10-satsampleevictwide-5-T2                                                               | 2560×1600 | 32.20   | 28.11   |
| 20261119-094237-tier-screen-next10-three-mesa-t2-wg-control-6-T2                                                                           | 2560×1600 | 31.38   | 27.45   |
| 20261119-094512-tier-screen-next10-tiler254-next10-satfield-1-T2                                                                           | 2560×1600 | 32.19   | 28.03   |
| 20261119-094654-tier-screen-next10-tiler254-next10-satsmalltiler-2-T2                                                                      | 2560×1600 | 31.94   | 27.58   |
| 20261119-094847-tier-screen-next10-tiler254-next10-satsmalltiler-3-T2                                                                      | 2560×1600 | 32.10   | 27.71   |
| 20261119-095030-tier-screen-next10-tiler254-next10-satfield-4-T2                                                                           | 2560×1600 | 32.34   | 27.85   |
| 20261119-095305-tier-screen-next10-leader-tail-next10-satfield-1-T2                                                                        | 2560×1600 | 32.42   | 28.04   |
| 20261119-095448-tier-screen-next10-leader-tail-next10-satleadermeld-2-T2                                                                   | 2560×1600 | 32.07   | 27.62   |
| 20261119-095643-tier-screen-next10-leader-tail-next10-satleadermeld-3-T2                                                                   | 2560×1600 | 31.90   | 27.51   |
| 20261119-095826-tier-screen-next10-leader-tail-next10-satfield-4-T2                                                                        | 2560×1600 | 32.39   | 27.69   |
| 20261119-100809-tier-screen-next10-issuedread-next10-satsampleevictwide-1-T2                                                               | 2560×1600 | 32.61   | 28.39   |
| 20261119-100949-tier-screen-next10-issuedread-next10-satissuedread-2-T2                                                                    | 2560×1600 | 32.35   | 27.99   |
| 20261119-101140-tier-screen-next10-issuedread-next10-satissuedread-3-T2                                                                    | 2560×1600 | 32.43   | 28.13   |
| 20261119-101323-tier-screen-next10-issuedread-next10-satsampleevictwide-4-T2                                                               | 2560×1600 | 32.40   | 28.15   |
| 20261119-102653-tier-screen-next10-scalar-result-next10-satsampleevictwide-1-T2                                                            | 2560×1600 | 32.70   | 28.30   |
| 20261119-102832-tier-screen-next10-scalar-result-next10-satscalarresult-2-T2                                                               | 2560×1600 | 32.44   | 27.90   |
| 20261119-103022-tier-screen-next10-scalar-result-next10-satscalarresult-3-T2                                                               | 2560×1600 | 32.73   | 28.17   |
| 20261119-103205-tier-screen-next10-scalar-result-next10-satsampleevictwide-4-T2                                                            | 2560×1600 | 32.39   | 28.04   |
| 20261119-103618-tier-screen-review-ablation-nov19-four-1-next10-reviewdaily-T2                                                             | 2560×1600 | 31.38   | 27.33   |
| 20261119-103801-tier-screen-review-ablation-nov19-four-2-next10-reviewdrop4-T2                                                             | 2560×1600 | 30.06   | 26.16   |
| 20261119-103956-tier-screen-review-ablation-nov19-four-3-next10-reviewdrop4-T2                                                             | 2560×1600 | 30.01   | 25.88   |
| 20261119-104141-tier-screen-review-ablation-nov19-four-4-next10-reviewdaily-T2                                                             | 2560×1600 | 31.26   | 27.25   |
| 20261119-104326-tier-screen-review-ablation-nov19-four-5-next10-reviewdrop4-T2                                                             | 2560×1600 | 29.88   | 26.32   |
| 20261119-104511-tier-screen-review-ablation-nov19-four-6-next10-reviewdaily-T2                                                             | 2560×1600 | 31.21   | 27.15   |
| 20261119-104653-tier-screen-review-ablation-nov19-four-7-next10-reviewdaily-T2                                                             | 2560×1600 | 31.48   | 27.34   |
| 20261119-104836-tier-screen-review-ablation-nov19-four-8-next10-reviewdrop4-T2                                                             | 2560×1600 | 30.00   | 26.28   |
| 20261119-105037-tier-screen-review-ablation-nov19-marginal-1-next10-reviewdrop4-T2                                                         | 2560×1600 | 29.89   | 26.19   |
| 20261119-105219-tier-screen-review-ablation-nov19-marginal-2-next10-reviewrestore468-T2                                                    | 2560×1600 | 29.99   | 26.21   |
| 20261119-105414-tier-screen-review-ablation-nov19-marginal-3-next10-reviewdrop4no459-T2                                                    | 2560×1600 | 29.94   | 26.10   |
| 20261119-105609-tier-screen-review-ablation-nov19-marginal-4-next10-satsampleevictwide-T2                                                  | 2560×1600 | 32.06   | 27.64   |
| 20261119-105756-tier-screen-review-ablation-nov19-marginal-5-next10-reviewrestore466-T2                                                    | 2560×1600 | 30.59   | 26.50   |
| 20261119-105951-tier-screen-review-ablation-nov19-marginal-6-next10-reviewdrop4no462-T2                                                    | 2560×1600 | 29.80   | 26.14   |
| 20261119-110146-tier-screen-review-ablation-nov19-marginal-7-next10-reviewdrop4-T2                                                         | 2560×1600 | 29.94   | 26.12   |
| 20261119-110333-tier-screen-review-ablation-nov19-marginal-8-next10-reviewrestore461-T2                                                    | 2560×1600 | 30.06   | 26.15   |
| 20261119-110527-tier-screen-review-ablation-nov19-marginal-9-next10-reviewdrop4no467-T2                                                    | 2560×1600 | 29.91   | 26.17   |
| 20261119-110722-tier-screen-review-ablation-nov19-marginal-10-next10-reviewrestore460-T2                                                   | 2560×1600 | 30.27   | 26.09   |
| 20261119-110917-tier-screen-review-ablation-nov19-marginal-11-next10-reviewfastdrop4-T2                                                    | 2560×1600 | 31.20   | 27.09   |
| 20261119-111112-tier-screen-review-ablation-nov19-marginal-12-next10-reviewdrop7-T2                                                        | 2560×1600 | 29.87   | 26.16   |
| 20261119-111307-tier-screen-review-ablation-nov19-marginal-13-next10-reviewdrop7-T2                                                        | 2560×1600 | 30.15   | 26.32   |
| 20261119-111452-tier-screen-review-ablation-nov19-marginal-14-next10-reviewfastdrop4-T2                                                    | 2560×1600 | 30.79   | 26.92   |
| 20261119-111635-tier-screen-review-ablation-nov19-marginal-15-next10-reviewrestore460-T2                                                   | 2560×1600 | 30.24   | 26.50   |
| 20261119-111817-tier-screen-review-ablation-nov19-marginal-16-next10-reviewdrop4no467-T2                                                   | 2560×1600 | 29.86   | 26.18   |
| 20261119-112223-tier-screen-review-ablation-nov19-marginal-17-next10-reviewrestore461-T2                                                   | 2560×1600 | 30.51   | 26.44   |
| 20261119-112408-tier-screen-review-ablation-nov19-marginal-18-next10-reviewdrop4-T2                                                        | 2560×1600 | 29.81   | 26.19   |
| 20261119-112555-tier-screen-review-ablation-nov19-marginal-19-next10-reviewdrop4no462-T2                                                   | 2560×1600 | 29.96   | 26.28   |
| 20261119-112740-tier-screen-review-ablation-nov19-marginal-20-next10-reviewrestore466-T2                                                   | 2560×1600 | 30.94   | 26.74   |
| 20261119-112924-tier-screen-review-ablation-nov19-marginal-21-next10-satsampleevictwide-T2                                                 | 2560×1600 | 32.38   | 27.98   |
| 20261119-113113-tier-screen-review-ablation-nov19-marginal-22-next10-reviewdrop4no459-T2                                                   | 2560×1600 | 29.79   | 25.94   |
| 20261119-113302-tier-screen-review-ablation-nov19-marginal-23-next10-reviewrestore468-T2                                                   | 2560×1600 | 29.78   | 26.07   |
| 20261119-113453-tier-screen-review-ablation-nov19-marginal-24-next10-reviewdrop4-T2                                                        | 2560×1600 | 29.67   | 25.95   |
| 20261119-115927-tier-screen-nov19-ship-marginal-1-ship-game-record-address-17344b2c08-T2                                                   | 2560×1600 | 29.62   | 26.30   |
| 20261119-120118-tier-screen-nov19-ship-marginal-2-ship-game-control-7774082797-T2                                                          | 2560×1600 | 28.02   | 24.74   |
| 20261119-120311-tier-screen-nov19-ship-marginal-3-ship-game-sample-eviction-893c86438c-T2                                                  | 2560×1600 | 28.74   | 25.58   |
| 20261119-120506-tier-screen-nov19-ship-marginal-4-ship-game-sample-eviction-893c86438c-T2                                                  | 2560×1600 | 28.84   | 25.56   |
| 20261119-120649-tier-screen-nov19-ship-marginal-5-ship-game-control-7774082797-T2                                                          | 2560×1600 | 28.39   | 25.13   |
| 20261119-120831-tier-screen-nov19-ship-marginal-6-ship-game-record-address-17344b2c08-T2                                                   | 2560×1600 | 29.08   | 25.65   |
| 20261119-121024-tier-screen-nov19-ship-warm-1-ship-daily-both-3353d208b5-T2                                                                | 2560×1600 | 32.35   | 27.79   |
| 20261119-121217-tier-screen-nov19-ship-warm-2-next10-satfield-T2                                                                           | 2560×1600 | 32.05   | 27.65   |
| 20261119-121408-tier-screen-nov19-ship-warm-3-next10-satfield-T2                                                                           | 2560×1600 | 32.20   | 28.01   |
| 20261119-121550-tier-screen-nov19-ship-warm-4-ship-daily-both-3353d208b5-T2                                                                | 2560×1600 | 32.21   | 27.85   |
| 20261119-124340-lighting-profile-first-1-ship-daily-both-3353d208b5                                                                        | 2560×1600 | 26.70   | 23.36   |
| 20261119-124539-lighting-profile-middle-1-light-compact-d966951ee8                                                                         | 2560×1600 | 26.49   | 23.02   |
| 20261119-124726-lighting-profile-middle-2-light-compact-d966951ee8                                                                         | 2560×1600 | 26.54   | 23.00   |
| 20261119-124907-lighting-profile-middle-3-ship-daily-both-3353d208b5                                                                       | 2560×1600 | 26.50   | 22.95   |
| 20261119-125245-tier-screen-lighting-compute-1-ship-daily-both-3353d208b5-T2                                                               | 2560×1600 | 32.36   | 27.97   |
| 20261119-125425-tier-screen-lighting-compute-2-light-fetch-803cf77b5a-T2                                                                   | 2560×1600 | 32.67   | 28.21   |
| 20261119-125618-tier-screen-lighting-compute-3-light-compact-d966951ee8-T2                                                                 | 2560×1600 | 32.56   | 28.21   |
| 20261119-125801-tier-screen-lighting-compute-4-light-compact-d966951ee8-T2                                                                 | 2560×1600 | 32.27   | 28.05   |
| 20261119-125944-tier-screen-lighting-compute-5-light-fetch-803cf77b5a-T2                                                                   | 2560×1600 | 32.53   | 28.02   |
| 20261119-130127-tier-screen-lighting-compute-6-ship-daily-both-3353d208b5-T2                                                               | 2560×1600 | 32.52   | 28.15   |
| 20261119-130355-tier-screen-lighting-reverse-1-light-fetch-803cf77b5a-T2                                                                   | 2560×1600 | 32.41   | 28.11   |
| 20261119-130538-tier-screen-lighting-reverse-2-ship-daily-both-3353d208b5-T2                                                               | 2560×1600 | 32.39   | 27.93   |
| 20261119-130720-tier-screen-lighting-reverse-3-ship-daily-both-3353d208b5-T2                                                               | 2560×1600 | 32.74   | 28.22   |
| 20261119-130903-tier-screen-lighting-reverse-4-light-fetch-803cf77b5a-T2                                                                   | 2560×1600 | 32.56   | 28.42   |
| 20261119-132047-volume-profile-flag-1-ship-daily-both-3353d208b5                                                                           | 2560×1600 | 26.55   | 23.06   |
| 20261119-132225-volume-profile-flag-2-vol-shared-flag-61c13a3a17                                                                           | 2560×1600 | 28.20   | 24.39   |
| 20261119-132414-volume-profile-flag-3-vol-shared-flag-61c13a3a17                                                                           | 2560×1600 | 28.15   | 24.29   |
| 20261119-132553-volume-profile-flag-4-ship-daily-both-3353d208b5                                                                           | 2560×1600 | 26.64   | 23.21   |
| 20261119-133154-volume-profile-depth-share-1-original                                                                                      | 2560×1600 | 26.85   | 23.16   |
| 20261119-133347-volume-profile-depth-share-2-peer                                                                                          | 2560×1600 | 28.04   | 24.29   |
| 20261119-133620-volume-profile-checked-1-pair                                                                                              | 2560×1600 | 26.72   | 23.23   |
| 20261119-133813-volume-profile-checked-2-pair                                                                                              | 2560×1600 | 26.31   | 22.86   |
| 20261119-134008-volume-profile-checked-3-original                                                                                          | 2560×1600 | 26.39   | 22.78   |
| 20261119-134210-volume-profile-maxfilter-1-original                                                                                        | 2560×1600 | 26.87   | 23.29   |
| 20261119-134403-volume-profile-maxfilter-2-maximum                                                                                         | 2560×1600 | 26.35   | 22.98   |
| 20261119-134556-volume-profile-maxfilter-3-maximum                                                                                         | 2560×1600 | 26.69   | 23.24   |
| 20261119-134749-volume-profile-maxfilter-4-original                                                                                        | 2560×1600 | 26.38   | 22.73   |
| 20261119-134950-tier-screen-volume-maxnative-1-original-T2                                                                                 | 2560×1600 | 32.42   | 28.07   |
| 20261119-135145-tier-screen-volume-maxnative-2-maximum-T2                                                                                  | 2560×1600 | 32.82   | 28.27   |
| 20261119-135342-tier-screen-volume-maxnative-3-maximum-T2                                                                                  | 2560×1600 | 32.42   | 28.20   |
| 20261119-135539-tier-screen-volume-maxnative-4-original-T2                                                                                 | 2560×1600 | 32.25   | 27.67   |
| 20261119-135850-tier-screen-volume-reversed-1-maximum-T2                                                                                   | 2560×1600 | 32.71   | 28.29   |
| 20261119-140047-tier-screen-volume-reversed-2-original-T2                                                                                  | 2560×1600 | 32.65   | 28.15   |
| 20261119-140244-tier-screen-volume-reversed-3-original-T2                                                                                  | 2560×1600 | 32.03   | 27.76   |
| 20261119-140441-tier-screen-volume-reversed-4-maximum-T2                                                                                   | 2560×1600 | 32.32   | 27.94   |
| 20261119-140646-volume-profile-verifylive-1-shadow                                                                                         | 2560×1600 | 26.36   | 22.94   |
| 20261119-140850-volume-profile-maskloop-1-original                                                                                         | 2560×1600 | 26.87   | 23.17   |
| 20261119-141045-volume-profile-maskloop-2-lightmask                                                                                        | 2560×1600 | 26.64   | 23.12   |
| 20261119-141240-volume-profile-maskloop-3-lightmask                                                                                        | 2560×1600 | 26.39   | 22.71   |
| 20261119-152758-tier-screen-volume-linuxreturn-mask-1-original-T2                                                                          | 2560×1600 | 32.73   | 28.21   |
| 20261119-153451-tier-screen-linux-return-plain-control-T2                                                                                  | 2560×1600 | 32.37   | 28.15   |
| 20261119-153709-tier-screen-nov19-ship-returnaddr1-1-ship-daily-both-3353d208b5-T2                                                         | 2560×1600 | 32.23   | 27.89   |
| 20261119-153852-tier-screen-nov19-ship-returnaddr1-2-return-byte-index-614d89657e-T2                                                       | 2560×1600 | 32.28   | 28.04   |
| 20261119-154047-tier-screen-nov19-ship-returnaddr1-3-return-byte-index-614d89657e-T2                                                       | 2560×1600 | 32.93   | 28.58   |
| 20261119-154231-tier-screen-nov19-ship-returnaddr1-4-ship-daily-both-3353d208b5-T2                                                         | 2560×1600 | 32.84   | 28.57   |
| 20261119-154426-volume-profile-historyfog2-1-original                                                                                      | 2560×1600 | 26.68   | 23.17   |
| 20261119-154619-volume-profile-historyfog2-2-historygather                                                                                 | 2560×1600 | 26.89   | 23.07   |
| 20261119-154812-volume-profile-historyfog2-3-lightmask                                                                                     | 2560×1600 | 26.61   | 22.88   |
| 20261119-155005-volume-profile-historyfog2-4-original                                                                                      | 2560×1600 | 26.14   | 22.77   |
| 20261119-155208-tier-screen-nov19-ship-returnaddr2-1-return-byte-index-614d89657e-T2                                                       | 2560×1600 | 32.65   | 28.16   |
| 20261119-155351-tier-screen-nov19-ship-returnaddr2-2-ship-daily-both-3353d208b5-T2                                                         | 2560×1600 | 32.37   | 27.82   |
| 20261119-155533-tier-screen-nov19-ship-returnaddr2-3-ship-daily-both-3353d208b5-T2                                                         | 2560×1600 | 32.31   | 27.92   |
| 20261119-155716-tier-screen-nov19-ship-returnaddr2-4-return-byte-index-614d89657e-T2                                                       | 2560×1600 | 32.74   | 28.00   |
| 20261119-155909-tier-screen-nov19-ship-returnaddr3-1-return-varying-1f4fda2fb2-T2                                                          | 2560×1600 | 32.08   | 27.62   |
| 20261119-160102-tier-screen-nov19-ship-returnaddr3-2-ship-daily-both-3353d208b5-T2                                                         | 2560×1600 | 32.75   | 28.39   |
| 20261119-160246-tier-screen-nov19-ship-returnaddr3-3-ship-daily-both-3353d208b5-T2                                                         | 2560×1600 | 32.40   | 28.07   |
| 20261119-160429-tier-screen-nov19-ship-returnaddr3-4-return-varying-1f4fda2fb2-T2                                                          | 2560×1600 | 32.54   | 28.20   |
| 20261119-160622-tier-screen-volume-returnstrict1-1-original-T2                                                                             | 2560×1600 | 32.42   | 27.89   |
| 20261119-171822-queue-unstaggered-native-on4pe\_a6                                                                                         | 2560×1600 | 28.28   | 24.61   |
| 20261119-171955-queue-control-native-on4pe\_a6                                                                                             | 2560×1600 | 32.41   | 28.07   |
| 20261119-172846-queue-pack-native-gfr5yowa                                                                                                 | 2560×1600 | 32.48   | 28.23   |
| 20261119-173718-queue-helpers-native-\_li3iwri                                                                                             | 2560×1600 | 32.25   | 27.48   |
| 20261119-174004-queue-cpu-max-native-h8hrkb5q                                                                                              | 2560×1600 | 32.48   | 27.93   |
| 20261119-175533-queue-tile16-native-qi4j4pmq                                                                                               | 2560×1600 | 32.18   | 27.71   |
| 20261119-180115-queue-ubo-compute-native-2wqqy086                                                                                          | 2560×1600 | 32.94   | 28.37   |
| 20261119-180327-queue-ubo-vector-native-o\_w9qwnq                                                                                          | 2560×1600 | 33.62   | 28.67   |
| 20261119-180506-queue-pack-off-native-o\_w9qwnq                                                                                            | 2560×1600 | 32.31   | 28.05   |
| 20261119-180647-queue-ubo-compute-native-o\_w9qwnq                                                                                         | 2560×1600 | 33.08   | 28.42   |
| 20261119-181027-queue-control1-native-mhvm64rg                                                                                             | 2560×1600 | 32.49   | 28.03   |
| 20261119-181202-queue-ship-ubo1-native-mhvm64rg                                                                                            | 2560×1600 | 33.90   | 29.30   |
| 20261119-181341-queue-ship-ubo2-native-mhvm64rg                                                                                            | 2560×1600 | 33.77   | 29.12   |
| 20261119-181512-queue-control2-native-mhvm64rg                                                                                             | 2560×1600 | 32.27   | 28.00   |
| 20261119-181739-queue-ship-bounds1-native-advllp63                                                                                         | 2560×1600 | 33.89   | 29.16   |
| 20261119-181920-queue-ship-window1-native-advllp63                                                                                         | 2560×1600 | 35.01   | 29.68   |
| 20261119-182212-queue-control3-native-inn0ftdl                                                                                             | 2560×1600 | 32.32   | 27.99   |
| 20261119-182346-queue-ship-window2-native-inn0ftdl                                                                                         | 2560×1600 | 34.73   | 29.95   |
| 20261119-182517-queue-ship-index64a-native-inn0ftdl                                                                                        | 2560×1600 | 34.84   | 29.81   |
| 20261119-182656-queue-ship-window3-native-inn0ftdl                                                                                         | 2560×1600 | 35.00   | 29.96   |
| 20261119-182827-queue-control4-native-inn0ftdl                                                                                             | 2560×1600 | 32.76   | 28.43   |
| 20261119-184432-poll-a-wine-window-wkrw2d7h                                                                                                | 2560×1600 | 34.63   | 29.70   |
| 20261119-184605-stock-a-wine-window-wkrw2d7h                                                                                               | 2560×1600 | 34.48   | 29.66   |
| 20261119-191108-prubo-1-public-q8krkz9e                                                                                                    | 2560×1600 | 28.81   | 25.40   |
| 20261119-191251-prubo-2-public-q8krkz9e                                                                                                    | 2560×1600 | 32.57   | 28.65   |
| 20261119-191430-prubo-3-public-q8krkz9e                                                                                                    | 2560×1600 | 32.69   | 28.59   |
| 20261119-191601-prubo-4-public-q8krkz9e                                                                                                    | 2560×1600 | 28.90   | 25.58   |
| [benchmark\_2026-11-19\_19-24-57 · historical T2](https://weirdware.io/aurora/cp2077-t2-historical-ewb233-2026-11-19/result/summary.json) | 2560×1600 | 17.22   | 15.40   |
| 20261119-192914-ubo64-fast-4k-high-balanced                                                                                                | 3840×2160 | 33.18   | 28.83   |
| 20261119-194406-community-control-1795135446                                                                                               | 2560×1600 | 35.22   | 30.34   |
| 20261119-194708-community-userspace-1795135628                                                                                             | 2560×1600 | 34.99   | 29.93   |
| 20261119-195213-community-combined-1795135933                                                                                              | 2560×1600 | 34.83   | 29.98   |
| 20261119-203530-t2-group-mip-1795138530                                                                                                    | 2560×1600 | 34.46   | 29.74   |
| 20261119-212728-t2-byte-tile-packed-1795141648                                                                                             | 2560×1600 | 34.69   | 29.80   |
| 20261119-212908-t2-byte-tile-stock-1795141747                                                                                              | 2560×1600 | 34.72   | 29.69   |
| 20261119-214132-t2-index-list-stock-1795142492                                                                                             | 2560×1600 | 35.06   | 30.23   |
| 20261119-214303-t2-index-list-list-1795142583                                                                                              | 2560×1600 | 34.90   | 29.96   |
| 20261119-222149-t2-shadow-bank-dynamic-1795144909                                                                                          | 2560×1600 | 35.39   | 30.25   |
| 20261119-222328-t2-shadow-bank-stock-1795145008                                                                                            | 2560×1600 | 34.77   | 29.68   |
| 20261119-222535-t2-shadow-reverse-stock-1795145135                                                                                         | 2560×1600 | 35.02   | 30.15   |
| 20261119-222707-t2-shadow-reverse-dynamic-1795145227                                                                                       | 2560×1600 | 34.92   | 30.17   |
| 20261119-223243-t2-ubo-elements-index-1795145563                                                                                           | 2560×1600 | 35.17   | 30.28   |
| 20261119-223422-t2-ubo-elements-stock-1795145662                                                                                           | 2560×1600 | 35.15   | 30.13   |
| 20261119-225150-t2-ubo-limit-stock-1795146710                                                                                              | 2560×1600 | 34.76   | 29.65   |
| 20261119-225323-t2-ubo-limit-limit-1795146803                                                                                              | 2560×1600 | 34.98   | 29.90   |
| 20261119-225553-t2-ubo-reverse-limit-1795146953                                                                                            | 2560×1600 | 35.85   | 30.73   |
| 20261119-225724-t2-ubo-reverse-stock-1795147044                                                                                            | 2560×1600 | 34.72   | 29.77   |
| 20261119-230521-t2-material-combined-1795147521                                                                                            | 2560×1600 | 35.43   | 30.12   |
| 20261119-230700-t2-material-limit-1795147620                                                                                               | 2560×1600 | 35.03   | 30.23   |
| 20261119-230953-t2-material-reverse-limit-1795147793                                                                                       | 2560×1600 | 35.21   | 30.37   |
| 20261119-231124-t2-material-reverse-combined-1795147884                                                                                    | 2560×1600 | 35.34   | 30.57   |
| 20261119-231639-t2-markers-stack-1795148199                                                                                                | 2560×1600 | 35.70   | 30.71   |
| 20261119-231818-t2-markers-combined-1795148298                                                                                             | 2560×1600 | 35.47   | 30.46   |
| 20261119-232033-t2-markers-reverse-combined-1795148433                                                                                     | 2560×1600 | 35.73   | 30.85   |
| 20261119-232204-t2-markers-reverse-stack-1795148524                                                                                        | 2560×1600 | 35.49   | 30.47   |
| 20261119-232411-t2-shaders-direct-combined-1795148651                                                                                      | 2560×1600 | 35.42   | 30.44   |
| 20261119-232543-t2-shaders-direct-stock-1795148742                                                                                         | 2560×1600 | 35.50   | 30.67   |
| 20261119-232719-t2-shaders-direct-reverse-stock-1795148839                                                                                 | 2560×1600 | 34.74   | 29.93   |
| 20261119-232850-t2-shaders-direct-reverse-combined-1795148930                                                                              | 2560×1600 | 35.80   | 30.86   |
| 20261120-000359-slc-ewb256-ubo64-1795151039                                                                                                | 2560×1600 | 37.31   | 31.97   |
| 20261120-001808-t2-quota-first-gpu-1795151888                                                                                              | 2560×1600 | 37.07   | 31.73   |
| 20261120-001940-t2-quota-first-boot-1795151980                                                                                             | 2560×1600 | 37.49   | 32.32   |
| 20261120-002630-t2-slc-reverse-ewb252-1795152390                                                                                           | 2560×1600 | 35.67   | 30.78   |
| 20261120-002854-t2-slc-reverse-ewb256-1795152534                                                                                           | 2560×1600 | 37.21   | 31.63   |
| 20261120-004749-t2-slc-shaders-combined-1795153669                                                                                         | 2560×1600 | 37.54   | 32.17   |
| 20261120-004920-t2-slc-shaders-stock-1795153760                                                                                            | 2560×1600 | 37.40   | 32.10   |
| 20261120-005156-t2-slc-shaders-reverse-stock-1795153916                                                                                    | 2560×1600 | 37.68   | 32.13   |
| 20261120-005327-t2-slc-shaders-reverse-combined-1795154007                                                                                 | 2560×1600 | 37.48   | 31.89   |
| 20261120-012222-t2-slc-handoff-ewb258-1795155742                                                                                           | 2560×1600 | 37.22   | 32.08   |
| 20261120-015105-t2-sync-t2-self-sync-1795157465                                                                                            | 2560×1600 | 37.67   | 32.28   |
| 20261120-015450-t2-sync-t2-ubo64-2636c4762529-1795157690                                                                                   | 2560×1600 | 37.80   | 32.49   |
| 20261120-020804-t2-sync-t2-query-reset-1795158484                                                                                          | 2560×1600 | 36.85   | 31.50   |
| 20261120-023329-t2-sync-t2-ubo64-2636c4762529-1795160009                                                                                   | 2560×1600 | 38.38   | 32.72   |
| 20261120-025222-t2-sync-t2-ubo64-2636c4762529-1795161142                                                                                   | 2560×1600 | 38.94   | 33.48   |
| 20261120-025613-t2-sync-t2-ubo64-2636c4762529-1795161373                                                                                   | 2560×1600 | 38.79   | 33.20   |
| 20261120-031306-t2-sync-t2-combo-1795162386                                                                                                | 2560×1600 | 39.88   | 34.41   |
| 20261120-031535-t2-sync-t2-ubo-fix-1795162535                                                                                              | 2560×1600 | 39.86   | 34.20   |
| 20261120-031715-t2-sync-t2-ubo-ssbo5-1795162635                                                                                            | 2560×1600 | 39.81   | 34.11   |
| 20261120-031856-t2-sync-t2-ra192-1795162736                                                                                                | 2560×1600 | 39.70   | 34.14   |
| 20261120-032120-t2-sync-t2-ubo64-2636c4762529-1795162880                                                                                   | 2560×1600 | 38.66   | 33.40   |
| 20261120-032256-t2-sync-t2-ra256-1795162976                                                                                                | 2560×1600 | 38.73   | 33.03   |
| 20261120-032841-t2-sync-t2-ubo64-2636c4762529-1795163321                                                                                   | 2560×1600 | 39.73   | 34.00   |
| 20261120-033013-t2-sync-t2-ubo-fix-1795163413                                                                                              | 2560×1600 | 39.64   | 33.57   |
| 20261120-033144-t2-sync-t2-imad64-1795163504                                                                                               | 2560×1600 | 38.96   | 33.39   |
| 20261120-033321-t2-sync-t2-imad64-ra192-1795163601                                                                                         | 2560×1600 | 39.78   | 34.07   |
| 20261120-033500-t2-sync-t2-ra192-1795163700                                                                                                | 2560×1600 | 39.10   | 33.60   |
| 20261120-033631-t2-sync-t2-ubo64-2636c4762529-1795163791                                                                                   | 2560×1600 | 38.82   | 33.38   |
| 20261120-034111-t2-sync-t2-mega-1795164071                                                                                                 | 2560×1600 | 39.63   | 33.67   |
| 20261120-034250-t2-sync-t2-early-reject-1795164170                                                                                         | 2560×1600 | 38.77   | 32.64   |
| 20261120-034427-t2-sync-t2-stage-v2-1795164267                                                                                             | 2560×1600 | 38.40   | 32.88   |
| 20261120-034606-t2-sync-t2-cum-sib-1795164366                                                                                              | 2560×1600 | 39.15   | 33.61   |
| 20261120-034745-t2-sync-t2-copy-clear-1795164465                                                                                           | 2560×1600 | 38.65   | 33.19   |
| 20261120-034924-t2-sync-t2-ubo64-2636c4762529-1795164564                                                                                   | 2560×1600 | 39.47   | 33.79   |
| 20261120-035354-t2-t2-fs160-1795164834                                                                                                     | 2560×1600 | 39.50   | 33.69   |
| 20261120-035531-t2-t2-fs176-1795164931                                                                                                     | 2560×1600 | 38.81   | 33.40   |
| 20261120-035708-t1-t2-ubo64-2636c4762529-1795165028                                                                                        | 1920×1200 | 66.70   | 56.56   |
| 20261120-035837-t2-anatomy-t2-ubo64-2636c4762529-1795165117                                                                                | 2560×1600 | 38.39   | 32.84   |
| 20261120-040007-t2-d3dprof-t2-ubo64-2636c4762529-1795165207                                                                                | 2560×1600 | 38.83   | 33.39   |
| 20261120-040634-t2-cfg-skip-wa-1795165594                                                                                                  | 2560×1600 | 30.79   | 26.72   |
| 20261120-040805-t2-cfg-submit-thr-1795165685                                                                                               | 2560×1600 | 38.58   | 32.94   |
| 20261120-040942-t2-cfg-peek-yield-1795165782                                                                                               | 2560×1600 | 39.68   | 33.94   |
| 20261120-041113-t2-cfg-ctrl-1795165873                                                                                                     | 2560×1600 | 39.11   | 33.68   |
| 20261120-041345-t2-ceil-norobust-1795166025                                                                                                | 2560×1600 | 42.40   | 36.17   |
| 20261120-041520-t2-ceil-depth-three-1795166120                                                                                             | 2560×1600 | 38.38   | 32.70   |
| 20261120-041657-t2-ceil-ftrace-ctrl-1795166217                                                                                             | 2560×1600 | 39.05   | 33.60   |
| 20261120-042716-t2-nr-norobust-buf-1795166836                                                                                              | 2560×1600 | 41.64   | 35.77   |
| 20261120-042851-t2-nr-norobust-img-1795166931                                                                                              | 2560×1600 | 40.59   | 34.46   |
| 20261120-043028-t2-nr-norobust-ssbo-1795167028                                                                                             | 2560×1600 | 39.71   | 34.26   |
| 20261120-043205-t2-nr-norobust-ubo-1795167125                                                                                              | 2560×1600 | 39.79   | 34.08   |
| 20261120-043342-t2-nr-norobust-all-1795167222                                                                                              | 2560×1600 | 38.48   | 32.89   |
| 20261120-043515-t2-nr-ftrace-ctrl-1795167315                                                                                               | 2560×1600 | 39.13   | 33.48   |
| 20261120-043700-t2-nr-high-1200p-1795167420                                                                                                | 2560×1600 | 38.86   | 33.43   |
| 20261120-044347-t2-sync-t2-norobust-idx-1795167827                                                                                         | 2560×1600 | 39.93   | 34.04   |
| 20261120-044524-t2-sync-t2-norobust-vtx-1795167924                                                                                         | 2560×1600 | 38.81   | 33.21   |
| 20261120-044701-t2-sync-t2-norobust-all-1795168021                                                                                         | 2560×1600 | 41.85   | 35.89   |
| 20261120-045636-t2-sync-t2-g17c-hw-txf-1795168596                                                                                          | 2560×1600 | 40.20   | 34.26   |
| 20261120-045813-t2-sync-t2-noqa-disjoint-1795168693                                                                                        | 2560×1600 | 40.78   | 34.61   |
| 20261120-045951-t2-sync-t2-ubo64-2636c4762529-1795168791                                                                                   | 2560×1600 | 38.56   | 32.88   |
| 20261120-050555-t2-sync-t2-combo-clean-1795169155                                                                                          | 2560×1600 | 42.15   | 35.68   |
| 20261120-050732-t2-sync-t2-softfault-probe-v2-1795169252                                                                                   | 2560×1600 | 40.47   | 34.92   |
| 20261120-051235-t2-sync-t2-combo-with-sf-1795169555                                                                                        | 2560×1600 | 44.39   | 37.82   |
| 20261120-051412-t2-sync-t2-ubo64-2636c4762529-1795169652                                                                                   | 2560×1600 | 39.39   | 33.70   |
| 20261120-052928-t2-sync-t2-sf-wave2-1795170568                                                                                             | 2560×1600 | 44.36   | 38.15   |
| 20261120-053105-t2-sync-t2-sf-updatebuf-1795170665                                                                                         | 2560×1600 | 43.81   | 37.34   |
| 20261120-053242-t2-sync-t2-sf-hostflush-1795170762                                                                                         | 2560×1600 | 43.54   | 37.30   |
| 20261120-053419-t2-sync-t2-sf-ra192-1795170859                                                                                             | 2560×1600 | 44.78   | 37.60   |
| 20261120-053723-t2-w3-sf-ra256-1795171043                                                                                                  | 2560×1600 | 44.10   | 37.60   |
| 20261120-053858-t2-w3-sf-ra192-norobust-1795171138                                                                                         | 2560×1600 | 44.93   | 38.53   |
| 20261120-054030-t2-w3-sf-ra192-sib3-1795171230                                                                                             | 2560×1600 | 43.88   | 37.33   |
| 20261120-054159-t2-w3-sf-ra192-prof-1795171319                                                                                             | 2560×1600 | 43.72   | 37.12   |
| 20261120-063818-t2-super-combo-1795174698                                                                                                  | 2560×1600 | 39.55   | 33.95   |
| 20261120-063957-t2-super-combo-wb-1795174797                                                                                               | 2560×1600 | 39.58   | 34.32   |
| 20261120-064134-t2-super-ftrace-1795174894                                                                                                 | 2560×1600 | 39.67   | 34.05   |
| 20261120-065721-t2-w3-jmp5-1795175841                                                                                                      | 2560×1600 | 44.10   | 37.49   |
| 20261120-065856-t2-w3-jmp2-1795175936                                                                                                      | 2560×1600 | 43.46   | 36.82   |
| 20261120-070033-t2-w3-comp-1795176033                                                                                                      | 2560×1600 | 44.71   | 38.09   |
| 20261120-070208-t2-w3-comp-hk-1795176128                                                                                                   | 2560×1600 | 44.24   | 37.48   |
| 20261120-070828-t2-w4-comp-nojmp-1795176508                                                                                                | 2560×1600 | 44.77   | 38.00   |
| 20261120-071005-t2-w4-comp-jmp48-1795176605                                                                                                | 2560×1600 | 43.90   | 37.67   |
| 20261120-071142-t2-w4-comp-jmp999-1795176702                                                                                               | 2560×1600 | 36.72   | 31.46   |
| 20261120-071319-t2-w4-comp-flat24-1795176799                                                                                               | 2560×1600 | 44.78   | 38.12   |
| 20261120-072848-t2-w5-awip-full-1795177727                                                                                                 | 2560×1600 | 39.83   | 34.41   |
| 20261120-073025-t2-w5-awip-noco-1795177824                                                                                                 | 2560×1600 | 40.79   | 34.66   |
| 20261120-073204-t2-w5-awip-sib-1795177924                                                                                                  | 2560×1600 | 32.13   | 27.63   |
| 20261120-074053-t2-w5-awip-nopack-1795178453                                                                                               | 2560×1600 | 40.34   | 34.64   |
| 20261120-074230-t2-anat-sf-ra192-1795178550                                                                                                | 2560×1600 | 44.69   | 37.98   |
| 20261120-074403-t2-anat-awip-noco-1795178643                                                                                               | 2560×1600 | 40.78   | 34.81   |

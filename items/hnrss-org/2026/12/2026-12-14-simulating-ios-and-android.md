---
title: Simulating iOS and Android
link: https://peachsim.com/why
source: hnrss-org
published: 2026-12-14T18:45:56Z
updated: 2026-12-14T18:45:56Z
first_seen: 2026-12-14T23:15:42.436311518Z
authors:
- nwienert
content: extracted
html: 2026-12-14-simulating-ios-and-android.html
remote_preview:
  url: https://peachsim.com/og-peach.png
---

Peach is a clean-room iOS and Android simulator. It compiles unmodified apps from source against our own implementations of the platform frameworks, and draws them with a C++ engine that runs natively on macOS, Linux, and iOS, and in the browser through WebAssembly and WebGPU. We started it in March 2026 as a single-threaded TypeScript simulator for React Native, and this paper covers how it grew from there.

130 Third-party apps run unchanged

305 Screens within 1% of iOS 27

139 Apple frameworks rebuilt in Swift

7× Faster UI tests than the iOS Simulator

## How Peach runs unmodified apps

Apple’s iOS Simulator runs real iOS frameworks recompiled for the Mac, and the Android Emulator boots a complete OS image. Peach replaces the platform at the framework layer instead. We compile the app and all of its bundled libraries from source, and every system API they call runs on our own implementations of UIKit, SwiftUI, Core Animation, Foundation, and more than 130 other frameworks.

Swift 23 apps

React Native 45 apps

Figure 1

Published apps, built from their public repositories Each tile is one published screen. Switch views to see the iOS 27 capture or the pixels that differ. Captured on an iPhone profile, as of December 14, 2026.

The wall holds 305 screens from 68 apps, each within 1% of iOS 27’s pixels and 0.20% apart on average. They include Swift apps such as Telegram, Firefox, Signal, Bitwarden, Mastodon, DuckDuckGo, and WordPress, and React Native apps such as Expensify, MetaMask, Uniswap, and Mattermost, whose native modules we compile from source.

How we count apps +

Published screens are the strictest subset of what runs. As of December 14, Peach has run 130 real third-party apps unchanged from their public source, counting every app with a published screen, a stored CI replay, a passing scripted trial, or a measured launch. 65 of them have a stored replay, a recorded walk through the app’s screens that CI runs again, including Telegram’s iOS client and 31 other Swift apps such as VLC, Signal, and Kickstarter. The latest official run replayed 30 of the Swift apps, and 27 finished every step. 28 of the 46 open-source Swift apps we track match iOS 27 on at least one screen.

Sharing one framework layer keeps behavior consistent across app types. A Swift view controller calls UIKit directly, and a React Native screen reaches the same UIKit control through an Expo module, so fixing keyboard avoidance or text selection improves Swift and React Native apps together.

Select a layer to compare its behavior on a phone and in Peach.

Figure 2

The framework boundary on a phone and in Peach

We implement these frameworks clean-room from public documentation, open-source libraries, and the observed behavior of apps running on real simulators. Peach simulates the surface an app interacts with directly, including view lifecycles, layout, text, input, animation, rendering, storage, and networking, without emulating a kernel, drivers, or phone hardware.

iOS support is further along today. SwiftUI and UIKit apps run through navigation, text editing, animations, and teardown, and are graded screen by screen against iOS 27. Android shares the same engine, compositor, and shell and runs Kotlin and Jetpack Compose apps. We are translating the Android View framework from the Android 17 sources rather than rewriting it by hand, so View-based Android apps do not run yet.

## Compiling an iPhone app

Peach compiles Swift with the Swift compiler and compiles C, C++, and Objective-C with Clang against an SDK that declares the same interfaces as Apple’s. The compiler emits WebAssembly for browsers and native machine code for desktop hosts. Nothing is transpiled or interpreted, so apps run their own compiled code directly.

### A 64-bit app in a 32-bit address space

iOS apps assume a 64-bit environment in subtle ways. On a 32-bit target, `1 << 40` overflows, `Int(1.79e12)` traps, and C libraries get a 32-bit `size_t`. We compile to 64-bit WebAssembly so integers, pointers, and C struct layouts match iOS. Because browsers still cap a WebAssembly module at 4 GB, the linker narrows pointers to 32 bits only at the browser boundary, allowing one build to run across browser engines.

`1 << 40`

32-bit target 0

Peach and iOS 1,099,511,627,776

`Int(1.79e12)`

32-bit target traps

Peach and iOS 1,790,000,000,000

`MemoryLayout<Int>.size`

32-bit target 4

Peach and iOS 8

Swift 32-bit target Peach and iOS

`1 << 40` 0 1,099,511,627,776

`Int(1.79e12)` traps 1,790,000,000,000

`MemoryLayout<Int>.size` 4 8

Figure 3

The same shift in a Swift Int on a 32-bit target and in Peach Drag across the bits or use the arrow keys to change the shift.

### Linking apps that use dynamic dispatch

UIKit relies heavily on dynamic dispatch by name. A button triggers an action through a selector, a storyboard instantiates a class from a string, and frameworks invoke callbacks on app-defined objects. None of those edges appear in a static call graph, so the linker has to keep every dynamically reachable symbol while stripping everything else, otherwise every app would ship the entire SDK.

In one Expo template, an eager link pulled in 7,347 object files, including 796 from ImageIO alone. We linked the same project four different ways (Figure 4). Stripping unreachable code saved far more space than per-object size optimization, and combining both brought the compressed binary down to 5.49 MB.

Figure 4

Four links of the same Expo app Compressed size of the app’s native executable before the shared SDK, Brotli at quality 4. Area is proportional to size.

### Our implementation of Apple’s SDK

The Swift API layer for Apple’s frameworks totaled about 605,000 lines across 139 frameworks on December 12 (Figure 5), and has since grown past 660,000 lines of Swift. That treemap measures only the Swift framework modules themselves. Underneath and alongside them sit about 689,000 lines of C++ and Objective-C++ for the shared rendering, layout, text, Liquid Glass, Metal, SceneKit, input, animation, and host layers, about 993,000 lines of TypeScript for the compiler driver, linker, CLI, simulator shell, compatibility scanner, and browser host services, about 114,000 lines of Kotlin and Java for Android, about 28,000 lines of C and Objective-C runtime glue, and about 94,000 lines of toolchain patches, plus another 340,000 lines in One’s framework and native controls layer. Those counts exclude upstream open-source libraries that Peach builds on, including Swift’s standard library, swift-foundation, Skia, Dawn, ICU, SQLite, and libxml2, as well as test fixtures and generated files.

SwiftUI and UIKit are the largest framework modules, though broad coverage across the rest of the SDK matters just as much. Peach implements the app-facing frameworks rather than an operating system kernel, hardware drivers, or rarely called legacy APIs. Games need SceneKit’s scene archives, physics, and particle systems, notes apps need Core Data’s model compiler and SQLite store, and podcast players need AVFoundation. Every new app we test exposes missing APIs, and adding them to the shared SDK means later apps get them out of the box.

Figure 5

Swift API layer across 139 Apple frameworks Area is proportional to lines of Swift in the framework modules on December 12, 2026, excluding the C++ engine, TypeScript host and compiler driver, toolchain patches, upstream libraries, and test fixtures. Hover or tap a framework for its size.

### Compiling React Native packages from source

A React Native app has two halves: JavaScript bundled by Metro, and the native code shipped by its packages. Early on, we wrote replacement native modules by hand. Now Peach compiles the packages’ actual upstream sources, including Expo modules in Swift, TurboModules in Objective-C and C++, and the Swift and C++ generated by Nitro Modules. Each app links into one native binary alongside its JavaScript bundle, and packages compiled from identical sources are shared across apps.

Hand-written replacements tended to fail in hard-to-catch ways. A stub could return an object with the right fields and still crash later when the app passed it back, because the module lost track of the instance or failed to fire a callback held in native code. Compiling the real upstream source avoids that entire class of bugs. We verify object identity, callbacks, and disposal by running Nitro’s generated code against recordings captured on iOS.

How modules are linked also affects startup time. In our own app, instantiating two separate native module binaries took 59 to 62 ms each, compared to 70 to 78 ms total when linked into one executable.

### Android

Kotlin compiles to WebAssembly as well. Jetpack Compose manages its own state and records drawing commands into Skia pictures, which our compositor replays through the same Skia renderer used for system UI. For apps built on Android Views, a translator converts the Android 17 framework’s Java sources into Kotlin. Looper, Canvas, Paint, Path, Bitmap, binary XML, resources, and text layout already run on translated Android code.

Compiler milestones +

1. May

   Hand-written native modules Package JavaScript runs unchanged while Peach supplies each TurboModule or native view, written by hand to match its iOS and Android behavior.

2. Sep 14

   SwiftUI in WebAssembly We compiled a SwiftUI module to WebAssembly with the swift.org toolchain and mounted it in the tenant worker with working state, events, and reload.

3. September

   Apple SDK frameworks We implemented CoreGraphics, MapKit, Charts, and StoreKit, followed by initial versions of UIKit, Combine, SwiftData, WebKit, and AVFoundation alongside upstream swift-foundation.

4. Sep 26

   Kotlin and Compose We compiled Kotlin to WebAssembly, brought up real Compose state, and booted pure Kotlin Android apps with no JavaScript at all.

5. Oct 2

   UIKit beneath SwiftUI We graded core UIKit views against iOS 27, and local Swift Expo modules began compiling automatically against a port of the Expo Modules API.

6. Oct 13

   Complete Swift sample app Apple’s Landmarks sample matched iOS 27 on an iPhone 17 Pro profile across all 20 screens, with 0.15% to 0.90% of pixels differing.

7. Oct 10 to 20

   Nitro Modules We linked the unmodified Swift and C++ generated by Nitro Modules, matched native records for calls, promises, callbacks, identity, and disposal, and compiled a published Nitro package from its original sources.

8. Oct 23

   Objective-C We compiled upstream Objective-C sources to WebAssembly, opening a path to the older half of the React Native package catalog.

## Splitting the SDK and app for fast launch

Compiled mobile apps are large, yet only a small fraction of the code runs before the first screen appears. Browsers pay twice for every byte of WebAssembly, once to download it and again to compile it, so Peach splits both the SDK and the app to keep launch fast.

The shared SDK is split into a small startup module and more than 160 deferred modules that share one linear memory and one function table. When code calls into a deferred module that has not loaded yet, it hits an empty table slot. The runtime fetches that module, instantiates it, fills in the slot, and resumes the call. Static data is split the same way so unused SDK tables stay on the server, and roughly 34 MB of Unicode tables are fetched by byte range on demand.

Large apps are split using the same idea. We boot an instrumented build until the first screen paints, record every function called, and keep only those functions in the startup module. After first paint, the remaining modules compile in the background and instantiate only when no touch, scroll, or transition is active. We also record which SDK modules each app touches before first paint so the browser can fetch them in parallel at boot.

The first frame of app content. Everything to its left is the critical path, and everything after it is optional for this screen.

Figure 6

A cold launch with a split SDK and app Schematic of one launch. Hover or tap a piece to see what it carries.

Download time and compile time have to be measured separately. In a WebKit run of the Pennywise app, keeping deferred modules in the HTTP cache instead of compiling them up front saved about 300 MB of web process memory without slowing login. Skipping the background downloads altogether doubled login time.

The runtime itself loads incrementally. During November, the initial runtime download shrank from a single 98 MB archive to a 9.49 MB base package. Fonts, language tables, the PDF renderer, and rarely used native modules download the first time an app needs them, and each piece has a byte budget enforced in CI.

Splitting the SDK also speeds up development. When a fix inside UIKit preserves its binary interface, we can rebind an already linked app to the updated framework in minutes instead of relinking the entire app.

## The native engine

Below the app layer, everything that runs per frame or per input event is native code, including layout, text, painting, scrolling, gestures, animations, system chrome, the compositor, and the host loop. The only JavaScript on the frame path belongs to the app itself and its imported framework, such as React. Startup plumbing and infrequent services stay in TypeScript, where they have no cost during scrolling or animations.

The codebase divides work across four languages:

C++

Role The engine core: scene, layout, text, painting, Liquid Glass, input, scrolling, animation clocks, the compositor and the controllers behind system chrome

Boundary Compiled to WebAssembly for browsers and to a static library for native hosts

Swift

Role Apple’s frameworks as apps see them, from Foundation and UIKit to SwiftUI, Core Data and SceneKit

Boundary Commits scene nodes to the core directly, with no JavaScript in between

Objective-C++

Role Hosts on Apple platforms, Metal surfaces, the display link, and Objective-C runtime glue for compiled packages

Boundary Runs only where Peach runs natively on a Mac or iPhone

TypeScript

Role Boot, the browser page and workers, and one-shot services such as the clipboard, permissions, storage and networking

Boundary Kept off the frame path, so none of it runs per frame or per input event

Language Role Boundary

C++ The engine core: scene, layout, text, painting, Liquid Glass, input, scrolling, animation clocks, the compositor and the controllers behind system chrome Compiled to WebAssembly for browsers and to a static library for native hosts

Swift Apple’s frameworks as apps see them, from Foundation and UIKit to SwiftUI, Core Data and SceneKit Commits scene nodes to the core directly, with no JavaScript in between

Objective-C++ Hosts on Apple platforms, Metal surfaces, the display link, and Objective-C runtime glue for compiled packages Runs only where Peach runs natively on a Mac or iPhone

TypeScript Boot, the browser page and workers, and one-shot services such as the clipboard, permissions, storage and networking Kept off the frame path, so none of it runs per frame or per input event

### The frame loop

When a user taps a moving view, the hit tester and the compositor have to agree on its exact position. Even with identical spring math, they drift apart if they read the system clock a millisecond apart. Peach passes one shared frame number and display timestamp to every subsystem on each tick. Every frame drains input up to that timestamp, wakes the app and shell, steps animations and scrolling, runs layout, paints, and presents in that exact order.

If a commit misses its frame deadline, it lands on the next frame and increments a missed-frame counter instead of being dropped silently. When nothing is changing, the loop stays idle and submits no frames. The same loop also runs in deterministic mode for captures, replays, and tests, where the compositor waits for every producer before advancing so recordings reproduce frame for frame.

In a browser, the main page only forwards user input. Separate workers run the app, the system shell, and the GPU compositor, communicating through shared memory for layout, animation values, and the frame clock (Figure 7). On macOS, the same C++ core runs in a single process driven directly by the display link.

Figure 7

Workers and shared memory in a browser

### Model and presentation layers

While a sheet animates onto the screen, Core Animation tracks two positions for it: a model layer that already holds the final destination, and a presentation layer that reflects where the sheet is right now. The app lays out the incoming screen using the model position, while touch hit-testing checks the presentation position.

Figure 8

Model and presentation positions of a sheet’s top edge A sheet presented with a critically damped spring. Drag across the plot to move through the animation.

Separating those two layers also keeps animations smooth when an app is busy. A native spring only needs its parameters once, after which the compositor steps it on every display refresh. An animation driven by app JavaScript needs a fresh update from the app every frame. Blocking the app thread stalls the JavaScript-driven animation while the native spring keeps moving smoothly (Figure 9).

The compositor has presented 0 of 0 frames. The app declares the animation once in steps 1 through 3. The compositor then repeats steps 4 through 6 on every refresh, even while app JavaScript is busy.

1. 1 React commits the app’s update.
2. 2 Yoga computes the new layout.
3. 3 The shell commits the system layers.
4. 4 The compositor advances the animation.
5. 5 The compositor redraws only what changed.
6. 6 The GPU presents the submitted frame.

Figure 9

Opening a sheet while app JavaScript is busy Each column is one refresh of a 120 Hz display, slowed down for inspection. Drag across the lanes to scrub.

### Retained layers

Like iOS, Peach renders views into retained textures and lets the compositor transform them. Any view that scrolls, slides, applies glass effects, or casts a shadow is rasterized once into a cached layer. Transitions run as compact motion programs of springs and curves that update only transforms, opacity, clips, and corner radii on each refresh. A static screen submits zero GPU work, and an animating screen redraws only the damaged region.

Before retained layers, opening a glass menu in a large app took 47.9 ms at the 95th percentile and presenting a sheet took 83.8 ms, far past the 8.33 ms budget for a 120 Hz frame. With retained layers, scrolling a long sidebar dropped from 440 ms to 37 ms of layer promotion per busy second, and glass menus started animating roughly 10 ms after a tap instead of 30 ms. Continuous rounded corners are clipped in the shader using a signed distance field instead of mask textures, avoiding allocations like one navigation transition that previously created 150 masks and peaked at 263 MB.

### Text

Tiny differences in text measurement quickly throw off whole screens. An empty React Native text node still reserves one line height because Fabric measures an invisible capital “I”, and we match the installed React Native version down to the 0.001 pt padding it adds before rounding up. For iOS text, we use Core Text metrics and Dynamic Type scales while preserving fractional glyph advances until final pixel placement.

## Moving the frame loop to native

By October, Peach already had a C++ painter, native layout, and compositor-driven animations, yet TypeScript still controlled when to invoke them. That meant every frame crossed the JavaScript-to-WebAssembly boundary repeatedly. Porting another isolated helper would not eliminate that overhead, so we moved the frame loop itself into C++.

We did the migration during the last week of November. We split the engine by entry point, covering the compositor tick, the shell frame, the app worker’s frame and commit path, and the keyboard, and assigned each entry point to a coding agent. Each agent traced calls all the way down, moved control into the native loop, and deleted the old TypeScript as soon as it became unreachable. Whenever two entry points shared code, one agent took ownership of the shared module. Compiling the full C++ engine into a standalone native library acted as an automatic check, since anything still referencing a JavaScript object failed to link.

Figure 10

Engine source by language, November 18 to December 12, 2026 Lines in each language at 00:00 UTC on each day, including comments and blanks. Hover or tap a day for its counts.

On November 26, the compositor took over frame submission, and the software keyboard moved to C++ along with caret tracking, key repeat, and scrolling focused inputs into view. On November 27, we removed the last TypeScript from the shell’s frame loop, deleting 179,031 lines of TypeScript in a single day.

After that, line counts stopped being a useful metric. A clipboard call can stay in TypeScript indefinitely without affecting scrolling, whereas a single JavaScript callback firing on every drag tick costs real frame time. Today we profile real app interactions and port only the boundary crossings that actually run during active frames.

From the first canvas to the native frame loop +

Figure 11

Engine subsystems from March to December 2026 Color marks the implementations in use in December.

1.  March

    Canvas rendering from day one From the first commit, Peach drew through Skia’s CanvasKit and computed layout with Yoga, never rendering through the DOM. Everything above the canvas began as hand-written stand-ins, including a custom React reconciler, replacements for View, Text, ScrollView, and Animated, JavaScript stand-ins for Reanimated and Gesture Handler, and homemade copies of iOS system apps. Bluesky rendered its first screen on March 29.

2.  March

    A parallel Rust engine Alongside the JavaScript renderer, we built a second engine in Rust compiled to WebAssembly with its own layout, hit-testing, scroll physics, and draw opcodes. Although faster in layout benchmarks, it doubled the code that had to stay accurate, so deleting it in May left one layout engine and one renderer.

3.  April

    Running upstream JavaScript unchanged Hand-written copies of package JavaScript drifted from upstream releases, causing apps to load cleanly and then crash several screens deep on an invented return value or missing export. That failure established the rule Peach still follows, running upstream JavaScript unmodified and implementing only the native side beneath it. Through May we replaced every JavaScript stand-in with the real upstream package and a native module.

4.  April

    Moving off the main thread An early worker prototype showed that canvas painting stayed responsive even while the main page was blocked. Within days we split execution into a tenant worker for the app and a shell worker for the system UI so a frozen app could no longer stall the home indicator, moving layout frames and animated values into shared memory two weeks later.

5.  July

    A dedicated compositor worker Adding a third worker dedicated to GPU rendering completed the four-context topology shown in Figure 7. Workers switched from sending full trees to streaming flat change lists, and nested live layers replaced the single flat recorded picture.

6.  August

    Skia Graphite on WebGPU We replaced stock CanvasKit on WebGL with a patched build of Skia’s Graphite backend on WebGPU, bringing it up in Chrome first and in Safari four days later. That same month, exact pixel comparison became the default check against native simulators.

7.  September

    Moving frame execution to C++ Per-frame work began moving out of TypeScript and into C++ compiled into the same WebAssembly module as Skia. In parallel, we began compiling SwiftUI apps to WebAssembly on the shared engine.

8.  October

    Native hosts and compiled packages The compositor moved into native hosts on Mac, Linux, and iOS, drawing on Metal and Vulkan through Dawn, Chrome’s WebGPU implementation. At the same time, we began compiling packages’ upstream Swift, Objective-C, and Nitro sources in place of hand-written native modules.

9.  November

    A natively linked engine The entire C++ engine built as a native library. Moving the frame loop into that library let us remove the TypeScript that had coordinated each display tick.

10. December

    Loading large apps in parts The shared SDK and the app can both load incrementally. We can also change a framework implementation and reuse the app’s previous link when the interface is stable.

Box painting

Date Sep 22

Scope Fills, clips, borders, continuous corners, and shadows, verified across 8,000 random trees with 0 differing bytes before deleting the TypeScript painter.

Layout

Date Sep 23

Scope Upstream Yoga compiled into every renderer build as a native layout store.

Paint walk

Date Sep 23

Scope View-tree traversal and replay of recorded layer pictures.

Animation stepping

Date Sep 24

Scope Timing, spring, decay, loop, sequence, and scroll-linked values from React Native Animated, stepped on every display tick.

Layers and glass

Date Sep 25

Scope Layer-tree management and Liquid Glass invalidation, followed by native damage tracking on Oct 1.

Motion programs

Date Oct 10

Scope Retained programs replayed by the compositor on active motion frames to skip walking the view tree.

Reanimated graphs

Date Oct 16

Scope Native evaluation of Reanimated’s animation graph with upstream Reanimated JavaScript and app worklets unchanged.

Subsystem Date Scope

Box painting Sep 22 Fills, clips, borders, continuous corners, and shadows, verified across 8,000 random trees with 0 differing bytes before deleting the TypeScript painter.

Layout Sep 23 Upstream Yoga compiled into every renderer build as a native layout store.

Paint walk Sep 23 View-tree traversal and replay of recorded layer pictures.

Animation stepping Sep 24 Timing, spring, decay, loop, sequence, and scroll-linked values from React Native Animated, stepped on every display tick.

Layers and glass Sep 25 Layer-tree management and Liquid Glass invalidation, followed by native damage tracking on Oct 1.

Motion programs Oct 10 Retained programs replayed by the compositor on active motion frames to skip walking the view tree.

Reanimated graphs Oct 16 Native evaluation of Reanimated’s animation graph with upstream Reanimated JavaScript and app worklets unchanged.

Approaches we ruled out +

Each approach below was built far enough to measure under real workloads. We document every closed route, now more than a hundred, so nobody spends a week rediscovering a dead end.

Replacing React Native inside a built app We tried swapping react-native out of a compiled app bundle and abandoned the attempt the same day because too much of the runtime depends on it.

Reusing the previous frame while scrolling Shifting the prior frame and painting only the newly exposed strip passed synthetic fixtures, then smeared fixed translucent bars over scrolling feeds and was reverted.

Launch animations inside the canvas Cold launch is when the compositor is busiest, so whole-screen launch springs drawn inside the canvas dropped frames and returned to the browser’s own animation engine.

Threads inside the renderer A multithreaded build ran cleanly, yet text shaping serialized on shared locks and a WebGPU device belongs to a single thread, leaving the thread pool idle.

## Measuring accuracy against iOS and Android

Every conformance test runs the same app and the same input script twice, once on the iOS Simulator or Android Emulator and once in Peach using the same device profile. Scripts pause at named checkpoints. Visual checkpoints compare screenshots pixel by pixel, semantic checkpoints compare structured outputs like the accessibility tree or app event log, and hybrid checkpoints require both to pass. Published results expire after 30 days, or immediately if the underlying source changes.

A screen qualifies for publication when fewer than 1% of its pixels differ from iOS 27, and Swift apps also have to match the native semantic tree. Apps that make network requests replay identical recorded responses on both sides. Across the 413 published captures in light and dark mode, half differ in fewer than 0.11% of pixels and 90% differ in fewer than 0.48%.

![](https://r2.sootsim.com/conformance/apps/movieswiftui/movie-list-edit-light/56c54c64a0e9ec89/native-small.webp)![](https://r2.sootsim.com/conformance/apps/movieswiftui/movie-list-edit-light/56c54c64a0e9ec89/peach-small.webp)![](https://r2.sootsim.com/conformance/apps/movieswiftui/movie-list-edit-light/56c54c64a0e9ec89/diff-small.webp)

**MovieSwiftUI** Movie list edit (light) 0.17% of pixels differ iOS 27, Peach, difference

Figure 12

Pixels that differ from iOS 27, for every published capture Each dot is one capture, light or dark, on a logarithmic scale. Hover or tap a dot to see the screen. As of December 14, 2026.

Because apps share the same framework layer, each fix carries forward. Fixing a text measurement or clipping bug helps every app that hits that path. The first app took about a month to match iOS, the second took two days, and later apps averaged half a day each.

![Rainbow, Add wallet sheet, on iOS](https://r2.sootsim.com/site/paper/2026-10/img/tri-rainbow-01-add-wallet-sheet.webp)

![Rainbow, Add wallet sheet, in Peach](https://r2.sootsim.com/site/paper/2026-10/img/tri-rainbow-01-add-wallet-sheet.webp)

iOS 27

Peach

99.855% of pixels match iOS 27 on Rainbow (add wallet sheet). 4,094 pixels differ.

1.
2.
3.
4.
5.
6.
7.

Figure 13

Side-by-side pixel comparison with iOS 27 Drag the divider to compare with iOS 27, or switch modes to highlight differing pixels.

### Memory and behavior checks

Matching screenshots alone does not guarantee an app behaves correctly. In Telegram’s iOS client, repeatedly opening and closing a contact picker looked identical to iOS on every frame, yet leaked display nodes on each open. Telegram frees those nodes from a queue that drains when Core Foundation notifies run loop observers that the main thread is about to idle. Because our host polled the run loop with a zero timeout, that callback never fired. Emitting the before-waiting observer notification fixed the leak for Telegram and every other app using the same pattern. Our conformance checks also compare accessibility trees, event logs, object lifetimes, and individual animation frames.

### Grading animations frame by frame

Static screenshots do not catch animation timing or curve bugs. To test motion, we record the native animation frame by frame, step Peach to the exact same presentation timestamps, and grade each frame against the same 1% pixel threshold. That caught issues that still captures missed. For example, one stage of a navigation push was 1.9% off because the transition started a frame late, and fixing it brought the error down to 0.14%. Alert presentations, switches, disclosure groups, date picker wheels, pagers, drawers, popovers, and the minimizing tab bar are all tested this way.

Unmodified apps running in Peach

### Packages and system surfaces

Third-party packages and system controls use the same conformance harness. By mid-November, 40 packages had published visual results across 3,372 test cases, covering SwiftUI controls reached through Expo UI, Apple Pay buttons, context menus, sheets, the system keyboard, charts, images, and maps.

Package and system surface checkpoints Captures from published conformance runs.

## Liquid Glass case study

When pressed, the iOS 27 tab bar lifts the active tab into a clear lens that refracts and magnifies the content underneath while following the user’s finger on spring physics. Matching this control meant reproducing both its shader pipeline and its two-spring motion against frame-locked native captures.

The lens shape is defined by a signed distance field that gives each pixel’s distance to the edge of a continuous-corner capsule. Using that distance and outward normal, a shader refracts a multi-scale blurred backdrop, magnifies the center, bends icons near the rim, and splits red and blue into a subtle chromatic fringe. Four highlight bands illuminate the perimeter, and a color matrix blends the output in gamma-encoded sRGB.

During a drag, two independent springs drive the lens’s center position and width, with response times of 0.2 s and 0.3 s and 0.85 damping on both. Computing the left and right edges from center and width prevents a change in tab width from pulling the center off course.

![The Liquid Glass lens on iOS 27 and in Peach, held and between two tabs](https://r2.sootsim.com/site/paper/2026-10/img/glass/lens-zoom.webp)

Figure 14

Tab bar lens on iOS 27 and in Peach at 1:1 device pixels

### Tracking accuracy across four builds

A finger holds Library 520 ms after touching down, lifting the selection into a clear capsule that magnifies and refracts the bar behind it.

iOS 27 simulator

![Held press on iOS 27](https://r2.sootsim.com/site/paper/2026-10/img/glass/glass-held-native.webp)

Peach, Oct 26

![Held press in Peach, Oct 26](https://r2.sootsim.com/site/paper/2026-10/img/glass/glass-held-peach-1026.webp)

Pixels that differ

![Difference between iOS and Peach, Oct 26](https://r2.sootsim.com/site/paper/2026-10/img/glass/glass-held-diff-1026.webp)

Oct 26 has a mean error of 5.3, with 9% of pixels off Refracts the backdrop through the lens, bending nearby icons with a chromatic rim fringe and four key and fill highlight bands.

Figure 15

Native, Peach, and per-pixel difference across four engine builds Mean error is the average per-channel difference across the tab bar on a 0 to 255 scale. A pixel counts as off when any channel differs by more than 12.

We grade each build on both the percentage of pixels that differ and the magnitude of those differences. The October 11 build rendered the lens as an opaque white fill that covered the icon underneath, which lowered the percentage of differing pixels from 26% to 16% while raising the mean channel error from 8.0 to 10.1.

Figure 16

Two measures of error across four engine builds Each path follows one tab bar state from September 15 to October 26. The lower left is closest to iOS 27.

Press and drag at matched instants on iOS and Peach iOS 27 on top, Peach below.

### Remaining differences

In the October 26 build, the lens body is slightly paler than iOS 27 and its chromatic rim is softer. When the lens sits between two tabs, iOS renders the incoming tab’s icon at full tint opacity inside the lens mask where Peach draws it slightly faded, and the drag position lags native by a few points. In dark mode, the tab bar is still brighter than native. A separate checkpoint grades how the bar collapses as the page scrolls.

## Performance

Most of the benchmarks below compare the engine before and after moving to Skia Graphite and a C++ compositor between July and October, with each figure noting when it was measured. We track frame delivery, paint cost, and test duration separately because optimizing one often comes at the expense of another.

To isolate engine changes, we ran the July 26 build (stock CanvasKit on WebGL with a TypeScript tree walk) side by side with the October 26 build under identical touch traces in Chromium 149 on an M3 Ultra. On an idle home screen, the July build burned 520 ms of CPU every 2 seconds because it redrew the entire canvas on every tick. The October compositor tracks damage and reuses cached layers, cutting idle CPU to 39 ms. During a back swipe, the share of display refreshes receiving a new frame rose from 44.9% to 75.3%. Resident memory increased from 694 MB to 1,067 MB to hold precompiled GPU pipelines and retained textures.

Figure 17

The July 26 and October 26 engines under identical traces Median of three interleaved runs per build in Chromium 149 on an M3 Ultra.

Figure 18

Compositor paint time within a 120 Hz frame Measured on a Mac Studio. The full width is the 8.33 ms budget of one refresh.

Over a 12-second Liquid Glass animation run at 120 Hz, the compositor averaged 1.75 ms of work per frame, with a 95th-percentile interval between displayed frames of 9.89 ms. A dropped refresh at 120 Hz shows up as a gap near 16.7 ms, and the harness recorded none.

### Precompiling GPU pipelines

A GPU pipeline combines a compiled shader with the exact blend, clip, and render-attachment state of a draw call, and compiling one on first use stalls the active frame. On WebGL those stalls lasted 100 to 250 ms. On Skia Graphite, a first-use compile during a flush blocked Chrome’s entire GPU process for 40 to 600 ms.

Pre-warming a broad set of synthetic pipelines made startup worse and once froze boot for 13 seconds by compiling pipelines that real screens never touched. Instead, Peach records the exact pipeline descriptions used during real app flows, bundles them with the engine, and compiles them at boot, reducing first-visit pipeline compiles from 91 to 0.

9 frames stalled

600 ms longest frame

The browser compiles a GPU pipeline the first time a frame encounters a new draw state, freezing the screen until compilation finishes.

Figure 19

First-visit frame times with on-demand and boot-compiled pipelines Schematic on a logarithmic scale. Stall durations match measured ranges, positioned for illustration.

WebKit’s share of this cost stayed hidden for a month because our early Safari benchmarks ran with a warm OS shader cache. Once we cleared the cache before each run, a true cold visit took 19.1 seconds to paint the home screen, compared to 0.64 seconds warm. Because WebKit compiles pipelines serially and builds Metal state only on the first draw call, we cut the home screen from 73 pipelines to about 42 and had helper workers compile and draw them off the compositor thread. Cold first paint dropped to 3.5 to 4.4 seconds.

### UI test speed

UI tests normally spend most of their time waiting for a simulator or emulator to boot. Without a full OS image to start, a warm single-tap Maestro test took 1.53 s in Peach versus 11.0 s on the iOS Simulator, and a four-screen Bluesky flow finished in 9.9 s versus 24 s.

Figure 20

Wall time for the same UI tests on three runners Warm runs. The single-tap test was measured on July 9, 2026, against iOS 26.4.

Largest single optimizations +

Every surface allocated a full-size multisample buffer and reallocated it on each drag frame. Reusing shared targets cut GPU allocations per run from 1,949 to 5.

Figure 21

Cost remaining after each optimization Each mark shows the cost after a fix as a share of the cost before it, on a logarithmic scale.

Defects in our measurement harnesses +

Several apparent engine regressions or gains turned out to be bugs in the measuring tool.

1. July

   Measuring the wrong worker The default frame-rate readout watched the tenant worker, which never paints, reporting 2,069 frames a second during a visibly janky scroll.

2. July

   A cache that never engaged A layer raster cache did nothing for months because a single tall virtualized list owned its boundary. The compositor now counts every cache rejection by reason so a cache that stops engaging shows up immediately.

3. July

   Software GPUs Headless Chromium renders on a software GPU that overstates every drawing cost. Benchmarks moved to GPU-backed browsers on real hardware.

4. September

   Throttling that missed workers Chrome’s built-in CPU throttle slowed the main page 3.88 times while slowing a dedicated worker only 1.03 times, leaving Peach’s worker threads nearly untouched. We replaced it with an OS-level CPU limit that constrains every worker and refuses to run on a busy machine.

5. September

   Counting hitches Identical touch traces replay in Chrome and Safari to count missed 60 Hz refreshes against an interleaved control build that must show no gain. Passing requires zero missed ticks.

6. October

   Warm shader caches Until a dedicated harness emptied the operating system shader cache before launch, every WebKit first-visit benchmark had measured a warm cache.

7. October

   Limits of OS CPU throttling An OS-level CPU limit also slows the display clock, stretching an empty page’s frame interval to 167 to 200 ms. We use it to estimate mobile CPU cost and never to judge frame cadence.

Optimizations that did not move the numbers +

Fewer calls into WebAssembly Binding overhead is roughly 80 ns per call. Halving calls per frame did not move compositor time because GPU render passes dominate the cost.

Replaying recorded GPU work Reinserting a recorded batch re-encodes every draw command underneath, saving nothing.

Pacing idle animations Stepping idle animations less often saves CPU at the cost of visible judder. Peach instead presents every frame and cuts per-frame cost.

Processor-specific flags on the ahead-of-time build Tuning C compiler flags for the exact processor yielded 2.92 ms per draw against 2.99 ms without, which sits within measurement noise.

## Browsers and native hosts

Peach runs in desktop and mobile browsers as well as natively on macOS, Linux, and iOS. Every target shares the same C++ rendering engine, and running natively lets the compositor pace frames directly on the system display clock instead of the browser’s timer.

For the first three months, we mostly built and benchmarked Peach in Chrome. By July, Safari on iPhone became our primary target because mobile memory limits and WebKit quirks were the hardest problems to solve. In October, we added native hosts so the compositor could sync directly with the display refresh.

Chrome

Since March

JavaScript V8, JIT

GPU at launch Graphite on WebGPU in the browser

Safari

Since April

JavaScript JavaScriptCore, JIT

GPU at launch Graphite on WebGPU in the browser

Safari on iPhone

Since June

JavaScript JavaScriptCore, JIT

GPU at launch Graphite on WebGPU from iOS 26, WebGL on earlier versions

Mac app

Since October 1

JavaScript JavaScriptCore on a display link, JIT

GPU at launch Dawn on Metal, in process

Linux app

Since October 2

JavaScript Node workers, JIT

GPU at launch Dawn on Vulkan

iOS app

Since October 2

JavaScript JavaScriptCore without JIT, renderer compiled ahead of time to C

GPU at launch Dawn on Metal, in process

Host Since JavaScript GPU at launch

Chrome March V8, JIT Graphite on WebGPU in the browser

Safari April JavaScriptCore, JIT Graphite on WebGPU in the browser

Safari on iPhone June JavaScriptCore, JIT Graphite on WebGPU from iOS 26, WebGL on earlier versions

Mac app October 1 JavaScriptCore on a display link, JIT Dawn on Metal, in process

Linux app October 2 Node workers, JIT Dawn on Vulkan

iOS app October 2 JavaScriptCore without JIT, renderer compiled ahead of time to C Dawn on Metal, in process

On a 120 Hz Mac, a standard WebKit webview caps page rendering near 60 Hz and worker callbacks near 56 Hz, leaving more than half of all display refreshes without a new frame. Our first Mac app ran the compositor in its own JavaScript context on the display link and held all 120 frames per second even during 200 ms stalls on the page. After the native port, the Mac host links the C++ core directly and draws each frame with no JavaScript engine on the frame path. Linux builds the same core headlessly for hosted cloud simulators.

### Memory limits on iPhone

iOS kills any Safari tab that crosses its memory limit, a cap that neither macOS nor the iOS Simulator enforces. Our estimate of that ceiling moved from a few hundred megabytes to around 2 GB before settling near 1.5 GB on most iPhones. Our test harness now kills pages that cross that threshold and tracks GPU memory allocations separately from process RAM.

Largest memory reductions +

Abandoned concurrent renders

Before 600 to 780 MB a minute of growth

Cause and result React can abandon a concurrent render after creating host nodes without firing a disposal callback. Holding nodes in a weak registry cut growth to roughly 4 MB a minute.

Home screen GPU backlog

Before 1.8 GiB peak

Cause and result Counters in our Skia build showed textures queuing up behind a healthy compositor. Fixing the backlog dropped peak memory to 333 MiB and lifted the gesture rate from 47 Hz to 90 Hz.

Multisample targets

Before 1,949 GPU allocations a run

Cause and result Every surface allocated a full-size multisample buffer and reallocated it on each drag frame. Reusing shared targets left 5 allocations per run.

Scroll clip masks

Before 4.0 GB scroll peak

Cause and result Moving rounded clips allocated a new mask texture on every frame. Retiring stale masks and reusing textures cut peak scroll memory to 2.0 GB.

App reloads

Before 3.2 GB after 8 reloads

Cause and result JavaScript realm allocations survived across reloads. Fixing teardown reduced memory after 8 reloads to 0.91 GB.

Problem Before Cause and result

Abandoned concurrent renders 600 to 780 MB a minute of growth React can abandon a concurrent render after creating host nodes without firing a disposal callback. Holding nodes in a weak registry cut growth to roughly 4 MB a minute.

Home screen GPU backlog 1.8 GiB peak Counters in our Skia build showed textures queuing up behind a healthy compositor. Fixing the backlog dropped peak memory to 333 MiB and lifted the gesture rate from 47 Hz to 90 Hz.

Multisample targets 1,949 GPU allocations a run Every surface allocated a full-size multisample buffer and reallocated it on each drag frame. Reusing shared targets left 5 allocations per run.

Scroll clip masks 4.0 GB scroll peak Moving rounded clips allocated a new mask texture on every frame. Retiring stale masks and reusing textures cut peak scroll memory to 2.0 GB.

App reloads 3.2 GB after 8 reloads JavaScript realm allocations survived across reloads. Fixing teardown reduced memory after 8 reloads to 0.91 GB.

### Defects in underlying runtimes

Running a display compositor inside a browser exercises code paths that ordinary websites rarely hit. We worked around more than 30 bugs and undocumented behaviors across V8, WebKit, Skia, Dawn, and GPU drivers. One intermittent V8 crash looked like a race in lazy compilation until running 750 fresh boots per configuration showed every variant crashing once every 100 to 400 boots at the exact same instructions. A minimal reproduction using unmodified CanvasKit from npm confirmed it was an upstream V8 bug.

Selected upstream defects +

V8

Finding JIT-compiled WebAssembly on worker threads hits an illegal instruction on roughly 1 in every 100 to 400 fresh boots, reproducible with unmodified CanvasKit from npm.

WebKit

Finding When a bundle chunk imports a worker’s entry module, the worker evaluates twice, causing one tap to type two characters and later leaving a worker canvas blank.

WebKit

Finding A render pass with a negative viewport origin is invalidated silently without raising an error, leaving the entire app blank in Safari.

WebKit

Finding Worker animation callbacks run on a free-running timer rather than the display refresh, delivering two frames on some refreshes and none on others.

WebKit

Finding GPU pipelines compile one at a time, and Metal state is built only on the first draw call even after asynchronous pipeline creation.

WebKit

Finding Once a worker draws, its posted messages and timers wait until the GPU finishes the frame.

WebKit

Finding Memory-pressure relief runs synchronously on the page’s main thread, stalling it for roughly 220 ms while freeing little memory.

Skia

Finding Graphite’s default multisampling allocates full-size attachments on browser WebGPU, which has no transient attachments, and caches large masks separately per subpixel offset.

Dawn

Finding Uninitialized vertex state in Dawn’s Metal backend drew blank passes on native iOS, and the Node binding aborted whenever a worker exited with work pending.

WebKitGTK and Mesa

Finding Context teardown raced between the graphics driver and the GL context, a bug already fixed in a newer WebKit release than Linux distributions ship.

Layer Finding

V8 JIT-compiled WebAssembly on worker threads hits an illegal instruction on roughly 1 in every 100 to 400 fresh boots, reproducible with unmodified CanvasKit from npm.

WebKit When a bundle chunk imports a worker’s entry module, the worker evaluates twice, causing one tap to type two characters and later leaving a worker canvas blank.

WebKit A render pass with a negative viewport origin is invalidated silently without raising an error, leaving the entire app blank in Safari.

WebKit Worker animation callbacks run on a free-running timer rather than the display refresh, delivering two frames on some refreshes and none on others.

WebKit GPU pipelines compile one at a time, and Metal state is built only on the first draw call even after asynchronous pipeline creation.

WebKit Once a worker draws, its posted messages and timers wait until the GPU finishes the frame.

WebKit Memory-pressure relief runs synchronously on the page’s main thread, stalling it for roughly 220 ms while freeing little memory.

Skia Graphite’s default multisampling allocates full-size attachments on browser WebGPU, which has no transient attachments, and caches large masks separately per subpixel offset.

Dawn Uninitialized vertex state in Dawn’s Metal backend drew blank passes on native iOS, and the Node binding aborted whenever a worker exited with work pending.

WebKitGTK and Mesa Context teardown raced between the graphics driver and the GL context, a bug already fixed in a newer WebKit release than Linux distributions ship.

## Streaming app scenes to a browser

A hosted Peach simulator runs the app on a CPU-only server with no GPU. Instead of encoding video frames, it streams scene updates, including view tree diffs, layout results, font faces, system UI requests, and native animation parameters. The viewer’s local compositor renders every frame, and pointer, scroll, and keyboard events flow back over the same WebSocket. One viewer controls input at a time while any number of other viewers watch.

Figure 22

Scene streaming between a hosted runtime and browser viewers Solid arrows carry scene commits. Dashed arrows carry input from the viewer that holds control.

Because animations travel as parameters rather than video frames, a native spring takes one network message instead of one per frame. The viewer advances the animation on its own display clock, keeping motion smooth even over connections that could never stream 120 fps video (Figure 23).

Figure 23

Network messages during a remote animation Measured across 2.9 s of a 1 s rotation loop against a production host. Packet spacing is schematic.

No GPU on the host Because the hosted runtime executes on the CPU and never draws pixels, sessions run on ordinary cloud instances with no GPU and no video encoder.

Animations step in the viewer The host sends a native-driven animation’s descriptor once, and the viewer samples it on its own display clock between network updates.

Local scroll and gesture physics The viewer runs scroll and edge-swipe recognizers directly on the local pointer stream, so scrolling never waits for a network round trip.

Native display density The viewer rasterizes vectors, text, and shaders at its own display density using the same compositor as a local simulator.

### Playout buffering

Network packets arrive in bursts, so the host attaches a timestamp to each scene commit. During active motion, the viewer holds commits in a playout buffer delayed by the lowest recent transit time plus 95th-percentile jitter (capped at 50 ms) so frames land at the host’s original cadence. When the screen is idle, commits bypass the buffer so tap feedback pays no extra delay. Replaying a 60 Hz stream over measured network jitter, the buffer reduced missed display refreshes from 10 to 22 down to 2 to 8.

### Recording and rendering on CPU-only machines

A Peach recording saves the exact same timestamped scene commits a remote viewer receives, with no video frames or pixels stored. Several seconds of interaction take tens of kilobytes plus the fonts used on screen. Any CPU-only CI runner can capture a recording, and any machine can render video later by stepping a virtual clock at a locked 60 fps. A 562-frame recording at 1206 by 2622 pixels rendered in 15.6 s on a Mac and 188 s on a GPU-less Linux runner with zero dropped frames.

### Resuming a live app from a recording

A running app holds state in closures, timers, and native modules that cannot be serialized to disk. To let a viewer take over a recording at any point in time, Peach reconstructs that state in the background. It boots the app in a hidden worker, restores the initial storage, waits for the recorded starting accessibility tree, replays all recorded inputs and network responses up to the chosen timestamp, and swaps the live app onto the screen.

0 inputs replayed

0 responses served from the recording

The recording plays like a video and scrubs to any point on the timeline.

Figure 24

Turning a scene recording into a live app Drag along the timeline to pick where the session goes live. Event positions are illustrative.

## How coding agents built Peach

Coding agents wrote most of Peach. Building a simulator fits agent-driven development unusually well because almost every question has an objective oracle. The real iOS Simulator or Android Emulator tells you exactly what a control should look like, where a spring should sit at a given millisecond, and which objects should still be allocated, so an agent can verify its changes without waiting on a human.

We built Team Machine to coordinate dozens of agents working on one codebase across a shared pool of Macs and Linux build machines. The hardest problems turned out to be coordination rather than code. At fleet scale, a single chat message could trigger an entire model turn on another machine, making routine status pings expensive. Instructions telling agents to message less did not hold. Moving status into shared task records and coalescing messages in transit fixed the noise while still letting blocked agents interrupt whoever could unblock them.

8 machines in October, including Mac and Linux builders

\~90 concurrent agent sessions on a typical October afternoon

Team Machine month by month +

1. May

   Terminal wrapper and network Team Machine began as a pass-through terminal wrapping each coding agent, recording transcripts, maintaining a rolling summary with a smaller model, accepting input from other processes, and connecting machines from day one.

2. June

   Cross-platform control room A single React tree powered web, native GPUI desktop, and TestFlight iPhone apps, each showing live summaries, a terminal for every session, and a unified cross-machine feed.

3. July

   Encrypted fleet and synced policy Connections between machines gained transport encryption and device enrollment, backed by one synced repository deploying instructions, skills, and policies to every host.

4. August

   Owner notifications and event waits Blocking questions and shared results began routing to the owner’s phone while routine agent mail coalesced in the transport. After one session spent 82 minutes and 205 tool calls polling a single CI run, we added a command that sleeps on one exact condition.

5. September

   Self-managing hosts Team Machine took over worktrees, isolated-index commits in shared checkouts, end-of-task resource teardown, capacity-based placement, and minimum disk floors, while a host gate began pausing the newest heavy job under load.

6. October

   Standing agent teams Standing teams began starting themselves and handing off to fresh successors every 12 hours, alongside a shared Mac and Linux pool for heavy builds, automatic runtime deploys on push, and token accounting by lane and session.

## Known gaps

Depth in the largest apps Bitwarden, Mastodon, NetNewsWire and Pocket Casts each publish one screen in light and dark so far. Their deeper screens build and run, but do not yet match iOS within the publication bar.

Text and editable inputs Paragraph text and editable inputs account for the largest remaining pixel differences across published screens.

Android Views Compose apps run, and Android’s own graphics, resource and text code runs beneath them. No app built on Android Views runs yet, most Expo modules’ Android code does not run, and most published checkpoints target iOS.

Maps Map views draw OpenFreeMap vector tiles in place of Apple Maps, and pass under looser tolerances.

Framework coverage Compiling a new app can expose platform calls we have not implemented. A passing launch covers only the calls that launch made.

Cold boot in Safari In the October measurements, cold boot to the first home screen paint took 3.5 to 4.4 s in Safari, against 2.3 to 2.8 s in Chrome.

## Method and sources

Published screens and their captures come from the conformance results published through December 14, 2026, recorded on an iPhone profile against iOS 27.0. App counts combine published screens, the stored replays CI runs, our scripted app trials, and measured Swift launches, counting each app once. Benchmarks come from dated records that name their host hardware. Engineering histories come from design documents and project records, dated by the change that introduced each step. We recomputed the interactive comparisons in Figure 13 from saved captures with the conformance comparator.

Source line counts include comments and blanks and were taken from the main branch at 00:00 UTC each day. TypeScript counts the engine’s source and host directories, C++ counts the native core and hosts without third-party code, and Swift counts our framework sources without test fixtures.

### References

1.  01
2.  02
3.  03
4.  04
5.  05
6.  06
7.  07
8.  08

    The LLVM Compiler Infrastructure [llvm.org/](https://llvm.org/)

9.  09
10. 10
11. 11
12. 12
13. 13
14. 14
15. 15
16. 16
17. 17
18. 18
19. 19
20. 20
21. 21
22. 22
23. 23
24. 24
25. 25
26. 26
27. 27
28. 28
29. 29
30. 30

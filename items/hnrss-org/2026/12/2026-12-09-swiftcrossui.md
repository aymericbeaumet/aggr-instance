---
title: SwiftCrossUI
link: https://swiftcrossui.dev/
source: hnrss-org
published: 2026-12-09T13:57:57Z
updated: 2026-12-09T13:57:57Z
first_seen: 2026-12-10T08:11:58.140291815Z
authors:
- frizlab
content: extracted
html: 2026-12-09-swiftcrossui.html
remote_preview:
  url: https://swiftcrossui.dev/images/og.jpg
---

Native Swift apps.\
 Everywhere.
---

A SwiftUI-style framework for building native apps in Swift. Write your UI once and run it on macOS, Linux, Windows, iOS, Android and tvOS.

Used in production by [Video Village](https://videovillage.com/)

![MusicPlayerExample running on macOS](https://swiftcrossui.dev/images/music-player/appkitbackend-utah.webp)![MusicPlayerExample running on Linux](https://swiftcrossui.dev/images/music-player/gtkbackend-utah.webp)![MusicPlayerExample running on Windows](https://swiftcrossui.dev/images/music-player/winuibackend-utah.webp)

![MusicPlayerExample running on an iPhone](https://swiftcrossui.dev/images/music-player/iphone.webp)

![MusicPlayerExample running on an iPhone](https://swiftcrossui.dev/images/music-player/iphone.webp)

iOS

![MusicPlayerExample running on an Android phone](https://swiftcrossui.dev/images/music-player/android.webp)

Android

MusicPlayerExample on macOS and iOS. MusicPlayerExample on iOS and Android.

If you know SwiftUI,\
you know SwiftCrossUI.
---

Same `App`, `Scene` and `View` structure. Same state, layout and presentation patterns. SwiftCrossUI isn't a drop-in replacement, but there's very little new to learn.

```
import SwiftCrossUI
import DefaultBackend

@main
struct CounterApp: App {
    @State var count = 0

    var body: some Scene {
        WindowGroup("Counter") {
            VStack(spacing: 16) {
                Text("Count: \(count)")
                    .font(.title)

                HStack(spacing: 12) {
                    Button("-") { count -= 1 }
                    Button("+") { count += 1 }
                }
            }
            .padding(32)
        }
    }
}
```

1. ### Same structure

   `App`, `Scene`, `View` and `ViewBuilder` follow the same structure you already use.

2. ### Same state model

   `@State`, `@Binding`, `@Environment` and `@AppStorage` work the way you expect.

3. ### Same layout and presentation

   `VStack`, `HStack`, modifiers, `NavigationStack` and sheets are all familiar.

Not every SwiftUI API carries over, but the core patterns do.

## Native widgets everywhere.

The same MusicPlayerExample, rendered with each platform's own widgets. No web view, no lookalike controls. On phones, split views collapse to a single column, sheets support detents, and safe areas are handled for you.

[See platform support](https://docs.swiftcrossui.dev/documentation/swiftcrossui/built-in-backends)

## Get started in minutes.

Swift Bundler creates the project, builds it, and runs it. The SwiftCrossUI template gives you a working window without any setup.

[Read the full guide](https://docs.swiftcrossui.dev/tutorials/swiftcrossui/quick-start)

Prefer plain SwiftPM? Add the package and import `SwiftCrossUI` and `DefaultBackend`.

Quick start

```
curl -fsSL https://sbun.dev/install.sh | sh
sbun create HelloWorld --template SwiftCrossUI
cd HelloWorld && sbun run
```

Targeting iOS or Android? Use `sbun run --device <Your device>`

## See what you can build.

SwiftCrossUI has 20+ example apps. See SwiftCrossUI in action for yourself.

## Help keep SwiftCrossUI moving.

SwiftCrossUI is used in production, but it's still young. Some features are still missing. Sponsorships fund development time, CI and the work that turns missing features into shipped ones.

[Sponsor on Open Collective](https://opencollective.com/moreswift)

---
title: Are we over Electron yet?
link: https://areweoverelectronyet.com/
source: lobste-rs
published: 2026-12-19T17:56:52Z
updated: 2026-12-19T17:56:52Z
first_seen: 2026-12-21T22:56:50.768617745Z
authors:
- areweoverelectronyet.com via lr0
labels:
- javascript
- web
summary: Comments
content: extracted
html: 2026-12-19-are-we-over-electron-yet.html
---

**29 of 197** apps left Electron.

14.7%

14.7%

Of our top 25 apps, only Xbox and Unity Hub went native.

App Desktop UI Status

WhatsApp Meta 10× Catalyst / WebView2 Native on Mac, web on Windows Mixed

macOS, Windows · Rank 1 of 197 [Permalink](https://areweoverelectronyet.com/#whatsapp)

1. Nov 2, 2026

   A follow-up test found WhatsApp Web still running inside WebView2 on Windows. The Mac app uses Catalyst.

2. Nov 12, 2025

   Windows Latest found the Windows build running WhatsApp Web in WebView2. That replaced the native UWP app, which had itself replaced Electron.

3. Aug 29, 2023

   WhatsApp released its new native Mac app. The old Electron client had run through Rosetta on Apple silicon.

4. Jun 27, 2023

   WhatsApp retired its Electron client on Windows and directed users to the native UWP app.

ChatGPT / Codex 9.8× Electron Still Electron

macOS, Windows · Rank 2 of 197 [Permalink](https://areweoverelectronyet.com/#chatgpt)

1. Current build

   On Mac and Windows, updating Codex installs the new ChatGPT desktop app. Both builds use Electron. The Mac app still carries the Codex bundle ID.

2. Nov 4, 2026

   Jimmy Lai posted a screenshot of a prompt asking for the Codex UI in Rust. Andrew Ambrosino joked that he’d tried it with every new model. Neither announced a native desktop client.

3. Feb 2, 2026

   OpenAI launched Codex on Mac first. Romain Huet from the Codex team said they picked Electron to support Windows and Linux too.

Microsoft Teams 9.5× WebView2 Webview

macOS, Windows · Rank 3 of 197 [Permalink](https://areweoverelectronyet.com/#teams)

1. Current build

   Teams uses WebView2 on both platforms. Windows updates the runtime automatically. On Mac, Teams handles the updates.

2. Oct 5, 2023

   Microsoft released the new Teams for Mac and Windows. The main interface is still a web app.

3. Apr 25, 2023

   Microsoft explained the switch from Electron to WebView2. Both use Chromium, but the Windows runtime updates independently of Teams.

Xbox Microsoft 9.3× React Native Went native

Windows · Rank 4 of 197 [Permalink](https://areweoverelectronyet.com/#xbox)

1. Dec 14, 2026

   Xbox Insiders can try a new PC app built with Rust and GPUI. The regular app already left Electron in 2020.

2. Jun 10, 2020

   Microsoft switched the Xbox PC beta from Electron to React Native and reported a drop in memory use.

Discord 9.1× Electron → GPUI Native app in early access Migrating

macOS, Windows, Linux · Rank 5 of 197 [Permalink](https://areweoverelectronyet.com/#discord)

1. Dec 15, 2026

   Early access

   Discord says Phoenix, its Rust and GPUI rewrite, will be a free update for everyone. For now, Nitro members can opt in on Mac, Windows and Linux. Discord hasn’t set a rollout date.

2. Dec 10, 2026

   Discord opened Phoenix to Nitro members. The default client still uses Electron.

3. Sep 8, 2026

   The desktop client moved to Electron 42.

Canva 8.8× Electron Still Electron

macOS, Windows · Rank 6 of 197 [Permalink](https://areweoverelectronyet.com/#canva)

1. Current build

   Electron’s maintainers list Canva among the companies that use the framework for their desktop products.

QQ Tencent 8.6× Electron Still Electron

macOS, Windows, Linux · Rank 7 of 197 [Permalink](https://areweoverelectronyet.com/#qq)

1. Sep 8, 2023

   Tencent’s desktop team explained how it cut memory use in QQ. It keeps a spare Electron renderer ready so new windows open quickly.

Douyin ByteDance 8.4× Electron → Lynxtron Startup screen only Migrating

Windows · Rank 8 of 197 [Permalink](https://areweoverelectronyet.com/#douyin)

1. Dec 17, 2026

   Douyin now uses Lynxtron at startup on Windows. At the 90th percentile, the wait for the first feed after a cold start fell from 19 seconds to 10.8. The team hasn’t confirmed a switch for the rest of the app.

Visual Studio Code 8.2× Electron Testing a Rust editor renderer Still Electron

macOS, Windows, Linux · Rank 9 of 197 [Permalink](https://areweoverelectronyet.com/#vscode)

1. Current build

   Microsoft documents how VS Code uses Chromium’s network stack. You can also read the code that opens the editor’s Electron windows.

2. Dec 16, 2026

   Microsoft is testing a Rust and WebAssembly renderer that draws parts of the editor with WebGPU. It runs inside VS Code. Maintainer deepak1556 ruled out a separate Rust rewrite.

3. Dec 21, 2022

   The desktop team was following Flutter, Tauri and WebView2. It hadn’t started evaluating a move off Electron.

Slack 8× Electron Still Electron

macOS, Windows, Linux · Rank 10 of 197 [Permalink](https://areweoverelectronyet.com/#slack)

1. Dec 8, 2026

   Slack 4.53.304 shipped with Electron 45.6.0. Mac and Windows got it on December 7. Linux followed a day later.

2. Aug 9, 2024

   Anaïs Betts, who moved Slack for Mac off the system webview, said bugs in older versions of Safari had helped drive the switch to Electron.

3. Jun 25, 2020

   Slack said it had no plans to leave Electron at the time. A month later it gave the same answer about a native app.

4. Jul 22, 2019

   Slack used to run a whole copy of its web client for each workspace. Its rewrite let workspaces share a process. Slack reported 33% faster launches and up to 50% less memory use.

5. Apr 18, 2014

   Before the Mac app used Electron, Slack said it might build a fully native version someday. The team kept the webview because it let them ship faster.

Notion 7.8× Electron Native recording, Electron UI Still Electron

macOS, Windows · Rank 11 of 197 [Permalink](https://areweoverelectronyet.com/#notion)

1. Dec 15, 2026

   Notion 7.48.0 for Mac shipped with Electron 45.3.1.

2. Nov 4, 2026

   Notion CEO Ivan Zhao said a fully native mobile app was coming soon. He didn’t mention desktop.

3. Oct 28, 2026

   Notion rebuilt Home, then Search, in SwiftUI on iPhone and iPad. Its mobile lead said the app launched at least twice as fast. The Mac and Windows apps still use Electron.

4. Mar 25, 2026

   Notion engineer Jake Teton-Landis said the desktop team wrote native code to record microphone audio for Meeting Notes. It also uses native SQLite bindings. Electron still draws the interface.

5. Jan 20, 2026

   Notion reported that pages opened 27% faster on Windows and 11% faster on Mac. The team measured opening a page inside the app.

6. Oct 13, 2025

   Notion credited local caching and native optimizations for some of the desktop app’s speed.

7. May 1, 2024

   On Android, Home began loading from a saved copy of the account and workspace while the session started. Notion measured about a 30% improvement in the first render.

8. Apr 21, 2021

   On desktop, Notion replaced IndexedDB with SQLite. Notion reported 50% faster initial page loads for most users. It didn’t measure app launch time in that test.

9. Mar 7, 2019

   Asked to drop Electron, Notion replied, “We hope to have a native Mac app in the future.” The team offered to count the request as a vote.

Dropbox 7.6× Electron Still Electron

macOS · Rank 12 of 197 [Permalink](https://areweoverelectronyet.com/#dropbox)

1. Current build

   Electron lists Dropbox as a desktop user. The Mac app also appears in the tracker for Electron’s graphics bug on macOS Tahoe.

2. Dec 19, 2026

   Former Dropbox engineer Alex Kritchevsky recalled an internal debate about separate native clients. His team pushed to move more of the interface to Electron because maintaining the old Qt and Cocoa code was taking too long.

3. Nov 5, 2026

   Dropbox engineers described how the new desktop app reuses React components and embeds entire pages from dropbox.com in Electron.

Claude Desktop 7.5× Electron Native Mac experiment Still Electron

macOS, Windows · Rank 13 of 197 [Permalink](https://areweoverelectronyet.com/#claude)

1. Dec 19, 2026

   Desktop Insights found Electron 45.7.0 in the Mac and Windows packages.

2. Current build

   The Electron maintainers list Anthropic’s Claude among the apps built on their framework. That’s the app you download for Mac or Windows.

3. Aug 17, 2026

   Mac experiment

   Anthropic’s Boris Cherny tried rewriting Claude Desktop for Mac in Swift. He had an agent compare screenshots of both apps. Asked about a native Mac release in August, he said the team couldn’t commit to one.

4. Feb 21, 2026

   Anthropic’s Boris Cherny said Electron lets the team share code with the web app. He left the door open to a change without announcing a native rewrite.

Signal 7.3× Electron Catalyst considered in 2021 Still Electron

macOS, Windows, Linux · Rank 14 of 197 [Permalink](https://areweoverelectronyet.com/#signal)

1. Dec 18, 2026

   Signal Desktop 8.39.3 shipped with Electron 45.8.2.

2. Jan 11, 2021

   Signal developer Evan Hahn said the team was evaluating Mac Catalyst. At the time, Signal had no plans to drop Electron.

3. Oct 31, 2017

   Signal retired its Chrome app in favor of a standalone desktop download. The desktop project includes Electron in its own dependencies.

Figma 7.1× Electron Still Electron

macOS, Windows · Rank 15 of 197 [Permalink](https://areweoverelectronyet.com/#figma)

1. Dec 18, 2026

   The Apple silicon build of Figma 126.13.7 includes Electron 45.8.0.

2. Jun 18, 2025

   Rasmus Andersson recalled that a handful of testers got an early Mac app built with the Chromium Embedded Framework. Figma later replaced it with Electron.

3. Oct 19, 2021

   Rasmus Andersson said the team built Figma’s renderer as a native Mac app to debug it in Xcode. The main app runs the same C++ code as WebAssembly.

4. May 24, 2021

   Figma released a Mac build that ran directly on Apple silicon. The interface still ran in Electron.

5. Feb 2, 2021

   In a reply about M1 Macs, Figma said it was looking into a “native desktop option.” Eight days later the team described its plan to upgrade Electron for M1 support.

6. Jun 29, 2017

   Figma worked with Electron’s maintainers on a way to embed web apps using the operating system’s window hierarchy. Its plugin docs still identify the desktop client as an Electron app.

GitHub Desktop 6.9× Electron Native rewrite off the roadmap Still Electron

macOS, Windows · Rank 16 of 197 [Permalink](https://areweoverelectronyet.com/#github)

1. Dec 9, 2026

   GitHub Desktop maintainer Markus Olsson said the team had revisited Tauri after its beta and had no plans to switch.

2. Aug 31, 2026

   Sergio Padrino said GitHub had already replaced its separate Mac and Windows apps with one Electron codebase. A return to native clients was off the roadmap.

3. Sep 2017

   GitHub shipped version 1.0 of its shared Electron client. Within six months it had more users than the classic Windows and Mac apps put together.

Docker Desktop 6.8× Electron Still Electron

macOS, Windows, Linux · Rank 17 of 197 [Permalink](https://areweoverelectronyet.com/#docker)

1. Current build

   Docker’s release notes document a Windows dashboard crash triggered by an Electron environment variable.

1Password 6.6× Electron + Rust SwiftUI version shelved Still Electron

macOS, Windows, Linux · Rank 18 of 197 [Permalink](https://areweoverelectronyet.com/#1password)

1. Nov 24, 2026

   1Password 8.12.48 for Linux upgraded to Electron 43.8.7.

2. May 3, 2022

   1Password 8 shipped on Mac with a shared Rust core and an Electron interface.

3. Aug 12, 2021

   The team had a SwiftUI version in the works. It shelved that one so the same desktop client could cover older macOS releases.

4. May 19, 2021

   Co-founder Dave Teare said Sciter and Tauri looked interesting for a future review. At the time he was happy with Electron and Rust.

Trello 6.5× Electron Still Electron

macOS, Windows · Rank 19 of 197 [Permalink](https://areweoverelectronyet.com/#trello)

1. Oct 29, 2026

   Atlassian traced a one-hour discrepancy in Trello due dates to how Electron handled British Columbia’s new time zone on Windows.

2. Dec 11, 2025

   Trello for Mac updated Electron in version 2.15.15. An earlier update added a native sign-in screen for Planner calendars.

Unity Hub 6.3× Rust + GPUI Went native

macOS, Windows, Linux · Rank 20 of 197 [Permalink](https://areweoverelectronyet.com/#unityhub)

1. Nov 13, 2026

   Unity Hub 4 replaced the Electron launcher with Rust and GPUI. Unity measured about ten times faster startup. On Windows the download went from 248 MB to 58 MB.

Obsidian 6.2× Electron Still Electron

macOS, Windows, Linux · Rank 21 of 197 [Permalink](https://areweoverelectronyet.com/#obsidian)

1. Dec 2, 2026

   Obsidian’s new native interface arrived on phones. The November desktop installer still shipped Electron. CEO Steph Ango credits local files and offline access for much of the app’s speed.

2. Oct 22, 2026

   Obsidian Desktop 1.14.5 updated Electron to 43.8.3. Obsidian ships the runtime through its installer, separately from the usual in-app updates.

3. Jul 27, 2022

   While working on Obsidian’s new theme, Steph Ango said the team would keep Electron. It had added native menus, fonts and scrollbars in version 0.15.

Postman 6× Electron Tested system webviews in 2022 Still Electron

macOS, Windows, Linux · Rank 22 of 197 [Permalink](https://areweoverelectronyet.com/#postman)

1. Current build

   Postman built its own Linux updater for version 6.1 to give Linux users the same update flow as Mac and Windows users.

2. Sep 16, 2022

   Postman engineer Juan Cruz Viotti said his team was comparing system webviews with Chromium inside Postman. Switching to Tauri would have meant porting a large JavaScript process to Rust.

Grok Build 5.9× Electron Still Electron

macOS, Windows, Linux · Rank 23 of 197 [Permalink](https://areweoverelectronyet.com/#cursor)

1. Nov 30, 2026

   Cursor became the Grok Build desktop app. The editor still ships Electron.

2. Apr 21, 2026

   Cursor traced desktop crashes to several places, including the Electron renderers for the editor and agents window.

Bitwarden 5.8× Electron Still Electron

macOS, Windows, Linux · Rank 24 of 197 [Permalink](https://areweoverelectronyet.com/#bitwarden)

1. Current build

   Bitwarden groups its desktop app with the web vault and browser extension in its architecture guide. The desktop client wraps that shared code in Electron.

Proton Mail 5.6× Electron Still Electron

macOS, Windows, Linux · Rank 25 of 197 [Permalink](https://areweoverelectronyet.com/#proton)

1. Current build

   Proton ships Mail and Calendar in the same Electron Forge project.

Asana 5.5× Electron Still Electron

macOS, Windows · Rank 26 of 197 [Permalink](https://areweoverelectronyet.com/#asana)

1. Jun 2026

   Asana moved its desktop client to Electron 41.1.0 in the same release that dropped 32-bit Windows.

ClickUp 5.4× Electron Still Electron

macOS, Windows, Linux · Rank 27 of 197 [Permalink](https://areweoverelectronyet.com/#clickup)

1. Jun 16, 2026

   ClickUp’s desktop guide explains why the extensions you use on the web don’t carry over to its Electron app.

2. Jul 21, 2023

   ClickUp took a Swift rewrite for Mac off the table. Ivan Kanevski left open the possibility of adding more native components over time.

OpenCode 5.3× Rust + Rune Went native

macOS, Windows, Linux · Rank 28 of 197 [Permalink](https://areweoverelectronyet.com/#opencode)

1. Dec 17, 2026

   Desktop 2.6 replaced the Electron and SolidJS client with Rust and Rune. Chromium stays out of startup. There’s still an optional browser inside the app.

2. May 5, 2026

   The team removed the Tauri client and made Electron the sole desktop implementation.

Antigravity Google 5.1× Electron Still Electron

macOS, Windows, Linux · Rank 29 of 197 [Permalink](https://areweoverelectronyet.com/#antigravity)

1. Current build

   Google ships Antigravity 2 as a separate desktop app alongside the IDE. The Mac and Windows packages include Electron, as does the Linux distribution.

draw.io 5× Electron Tested WebKit, kept Electron Still Electron

macOS, Windows, Linux · Rank 30 of 197 [Permalink](https://areweoverelectronyet.com/#drawio)

1. Current build

   The diagrams.net desktop app opens the editor from src/main/electron.js and ships its own updater.

2. Dec 20, 2026

   The desktop team shipped draw.io 33.0.6 with Electron 45.8.2.

3. Nov 7, 2026

   David Benson tested the same diagram editor in Electron and Apple’s WKWebView. The webview would cut the download size, but a 5,000-shape diagram took 1,006 MB of memory in WebKit versus 634 MB in Electron. He decided against the port.

Arduino IDE 4.9× Electron Still Electron

macOS, Windows, Linux · Rank 31 of 197 [Permalink](https://areweoverelectronyet.com/#arduino)

1. Current build

   Arduino’s editor launches through Theia’s generated Electron entry point.

Linear 4.8× Electron Still Electron

macOS, Windows · Rank 32 of 197 [Permalink](https://areweoverelectronyet.com/#linear)

1. Sep 12, 2026

   Asked why Linear uses Electron on desktop, CEO Karri Saarinen said customers had no clear preference between the browser and the app. He wanted both to feel the same. His original post described Linear’s native mobile app.

2. Mar 17, 2025

   Saarinen said customers like sharing links and opening Linear in a browser. The team would still have to maintain the web app alongside a native client for each operating system.

3. Mar 28, 2024

   Linear designed one navigation bar for its Electron apps on Mac and Windows. On the web, it hides the buttons the browser already provides.

4. Dec 8, 2022

   A user asked about a native Mac app. Linear said it had no news to share.

5. Apr 26, 2019

   Linear launched its Mac client by wrapping the React app in Electron. That gave it a Dock badge and desktop notifications.

WordPress.com 4.7× Electron Still Electron

macOS, Windows, Linux · Rank 33 of 197 [Permalink](https://areweoverelectronyet.com/#wordpress)

1. Current build

   Automattic runs the WordPress.com desktop editor in Electron from its Calypso repository.

Streamlabs Desktop 4.6× Electron Still Electron

macOS, Windows · Rank 34 of 197 [Permalink](https://areweoverelectronyet.com/#streamlabs)

1. Current build

   Streamlabs connects its Electron interface to OBS through the obs-studio-node package.

Pandora 4.5× Electron Still Electron

Windows · Rank 35 of 197 [Permalink](https://areweoverelectronyet.com/#pandora)

1. Jun 23, 2026

   Desktop Insights found Electron 4.2.10 in version 15.0.3 of Pandora for Windows.

Loom 4.4× Native Mac / Electron Native on macOS 15+ Migrating

macOS, Windows · Rank 36 of 197 [Permalink](https://areweoverelectronyet.com/#loom)

1. Oct 7, 2026

   Atlassian rebuilt Loom for macOS 15 and later with Apple’s native frameworks. The team says the app is about 80% smaller. The announcement only covers Mac.

Notion Calendar 4.3× Electron Still Electron

macOS, Windows · Rank 37 of 197 [Permalink](https://areweoverelectronyet.com/#notioncalendar)

1. Current build

   Notion Calendar ships separately from Notion. Both desktop builds use Electron.

2. May 23, 2024

   Cron founder Raphael Schaad started by loading Google Calendar inside an Electron window.

LM Studio 4.2× Electron Still Electron

macOS, Windows, Linux · Rank 38 of 197 [Permalink](https://areweoverelectronyet.com/#lmstudio)

1. Dec 20, 2026

   LM Studio 0.4.32 for Mac includes Electron 38.6.0. This entry covers the desktop interface. You can run the model server on its own.

RStudio 4.1× Electron Still Electron

macOS, Windows, Linux · Rank 39 of 197 [Permalink](https://areweoverelectronyet.com/#rstudioide)

1. Oct 26, 2026

   Asked about Tauri again, RStudio’s Kevin Ushey asked for timings that would show whether Electron or the IDE’s JavaScript was slowing things down.

2. Mar 7, 2023

   Posit wrote about its six-month port of RStudio Desktop to Electron for version 2022.12.0. One reason for the move was better support for screen readers.

3. Feb 2, 2023

   Posit closed a request to move RStudio to Tauri. Kevin Ushey clarified that the team had no plans for the switch.

MongoDB Compass 4.1× Electron Still Electron

macOS, Windows, Linux · Rank 40 of 197 [Permalink](https://areweoverelectronyet.com/#compass)

1. Current build

   MongoDB maintains a dedicated Electron menu package for its database browser.

pgAdmin 4 4× Electron Still Electron

macOS, Windows, Linux · Rank 41 of 197 [Permalink](https://areweoverelectronyet.com/#pgadmin)

1. Current build

   Desktop mode starts pgAdmin’s Python server locally and opens the database editor in an Electron window.

Mullvad VPN 3.9× Electron Explored Electron alternatives Still Electron

macOS, Windows, Linux · Rank 42 of 197 [Permalink](https://areweoverelectronyet.com/#mullvad)

1. Current build

   Mullvad builds its desktop controls with React, Vite and Electron.

2. Oct 16, 2025

   Mullvad’s David Göransson said the team was looking into replacements for Electron. He named Tauri as one candidate and listed accessibility, privacy and long-term support among the tradeoffs. He didn’t name a native toolkit.

Joplin 3.8× Electron Still Electron

macOS, Windows, Linux · Rank 43 of 197 [Permalink](https://areweoverelectronyet.com/#joplin)

1. Current build

   Joplin’s desktop build puts Electron, its updater and SQLite in the same app.

2. Oct 19, 2020

   Joplin’s creator Laurent Cozic said the team couldn’t spare months to replace Electron. He’d used Qt and QML in Joplin’s first prototype.

balenaEtcher 3.7× Electron Still Electron

macOS, Windows, Linux · Rank 44 of 197 [Permalink](https://areweoverelectronyet.com/#etcher)

1. Current build

   Etcher uses React for its interface and Electron Forge to package the disk image writer.

2. Sep 1, 2021

   Etcher maintainer thundron said the team had considered other frameworks. The number of Electron APIs in use put a switch a long way off.

GitKraken Desktop 3.7× Electron Still Electron

macOS, Windows, Linux · Rank 45 of 197 [Permalink](https://areweoverelectronyet.com/#gitkraken)

1. Dec 2026

   GitKraken updated the Git client to Electron 44.11.4 and dropped support for macOS Monterey.

Ledger Wallet 3.6× Electron Still Electron

macOS, Windows, Linux · Rank 46 of 197 [Permalink](https://areweoverelectronyet.com/#ledger)

1. Current build

   Ledger’s desktop build starts Electron with the main bundle it compiles using webpack.

itch.io 3.5× Electron Still Electron

macOS, Windows, Linux · Rank 47 of 197 [Permalink](https://areweoverelectronyet.com/#itch)

1. Current build

   The itch desktop app packages its React interface with Electron and talks to the itch.io download tool through butlerd.

Insomnia 3.4× Electron Still Electron

macOS, Windows, Linux · Rank 48 of 197 [Permalink](https://areweoverelectronyet.com/#insomnia)

1. Current build

   Insomnia compiles its Electron entry points separately from the React interface.

Plexamp Plex 3.4× Tauri Webview

macOS, Windows, Linux · Rank 49 of 197 [Permalink](https://areweoverelectronyet.com/#plexamp)

1. Dec 16, 2026

   Plex released Plexamp 4.75.0 on the stable desktop channel.

2. Sep 1, 2026

   Plex announced the move from Electron to Tauri in Plexamp 4.50.3. The music player now uses the web engine that comes with the operating system.

3. Apr 13, 2026

   Plexamp 4.13.1 upgraded Electron to 41 and fixed a Linux bug that left the player silent until you switched audio outputs.

Longbridge Pro 3.3× Rust + GPUI Went native

macOS, Windows, Linux · Rank 50 of 197 [Permalink](https://areweoverelectronyet.com/#longbridge)

1. Oct 13, 2026

   Longbridge released version 1.0 of its trading app for Mac, Windows and Linux. While replacing Electron, the team built a set of reusable controls for GPUI and published them as open source.

Splice 3.3× Electron Still Electron

macOS, Windows · Rank 51 of 197 [Permalink](https://areweoverelectronyet.com/#splice)

1. Current build

   The Electron app lets you audition sounds and drag samples straight into your recording software.

Screen Studio 3.2× Electron → Swift Native app in public beta Migrating

macOS · Rank 52 of 197 [Permalink](https://areweoverelectronyet.com/#screenstudio)

1. Dec 9, 2026

   Public beta

   Adam Pietrasiak announced a Swift rewrite of Screen Studio. He says the app shrank from 984 MB to 274 MB. The native beta requires Apple silicon and macOS 27 or later. The regular download still offers version 4.

Mattermost 3.1× Electron Still Electron

macOS, Windows, Linux · Rank 53 of 197 [Permalink](https://areweoverelectronyet.com/#mattermost)

1. Current build

   Mattermost installs the Electron binary as part of setting up its desktop chat client.

Logseq 3.1× Electron Still Electron

macOS, Windows, Linux · Rank 54 of 197 [Permalink](https://areweoverelectronyet.com/#logseq)

1. Current build

   Logseq packages the editor with Electron Builder, including its Linux and Mac ARM builds.

Element 3× Electron Separate Tauri prototype Still Electron

macOS, Windows, Linux · Rank 55 of 197 [Permalink](https://areweoverelectronyet.com/#element)

1. Current build

   Element packs its web client into webapp.asar and launches it from an Electron entry point.

2. Feb 12, 2026

   Element maintainer t3chguy clarified that the Tauri prototype was a separate Matrix client built on the Rust SDK. The existing desktop app still uses Electron.

3. Nov 3, 2024

   Element co-founder Matthew Hodgson built an unreleased desktop prototype called Aurora with Tauri and the Matrix Rust SDK. Tauri uses a webview for the interface.

4. Nov 5, 2022

   Hodgson included native desktop apps when he outlined the original scope of Element X.

AFFiNE 3× Electron Still Electron

macOS, Windows, Linux · Rank 56 of 197 [Permalink](https://areweoverelectronyet.com/#affine)

1. Current build

   AFFiNE uses Electron Forge to make Mac disk images and Linux packages for its desktop editor.

AdGuard Mini 2.9× Sciter Other exit

macOS · Rank 57 of 197 [Permalink](https://areweoverelectronyet.com/#adguard)

1. Nov 27, 2025

   The Safari blocker became AdGuard Mini for Mac. Version 2 swapped Electron for Sciter, a separate engine that renders HTML and CSS.

Azure Storage Explorer 2.9× Electron Still Electron

macOS, Windows, Linux · Rank 58 of 197 [Permalink](https://areweoverelectronyet.com/#azurestorage)

1. Dec 15, 2026

   Microsoft updated Storage Explorer 1.48 to Electron 45 and AzCopy 10.34.2.

2. Aug 31, 2026

   Storage Explorer 1.46 updated the interface to Electron 43 and the transfer tool to AzCopy 10.32.7.

Fastmail 2.8× Electron Still Electron

macOS, Windows, Linux · Rank 59 of 197 [Permalink](https://areweoverelectronyet.com/#fastmail)

1. Current build

   Fastmail warns that moving to Electron 44 will raise the minimum Mac version from Monterey to Ventura.

JupyterLab Desktop 2.8× Electron Still Electron

macOS, Windows, Linux · Rank 60 of 197 [Permalink](https://areweoverelectronyet.com/#jupyterlab)

1. Current build

   The desktop edition starts JupyterLab in Electron and handles updates through update-electron-app.

Flipper Meta 2.7× Browser Other exit

macOS, Windows, Linux · Rank 61 of 197 [Permalink](https://areweoverelectronyet.com/#flipper)

1. Oct 26, 2026

   Meta archived Flipper. The last release runs a local server and opens the debugger in your browser.

2. Nov 16, 2023

   Flipper 0.239.0 was the last release with an Electron desktop app.

Jitsi Meet 2.7× Electron Still Electron

macOS, Windows, Linux · Rank 62 of 197 [Permalink](https://areweoverelectronyet.com/#jitsi)

1. Current build

   Jitsi’s desktop app uses the team’s Electron SDK and opens calls in a bundled Chromium window.

AMD Lemonade 2.6× Tauri Webview

macOS, Windows, Linux · Rank 63 of 197 [Permalink](https://areweoverelectronyet.com/#lemonade)

1. Apr 28, 2026

   AMD switched Lemonade from Electron to Tauri in 10.3. Its local AI app kept the React interface.

2. Apr 15, 2026

   In the team’s test builds, the full Windows installer fell from 112.6 MB to 8.1 MB. The Linux AppImage still had to carry WebKitGTK, so it went from 106.1 MB to 77.2 MB.

LobeHub 2.6× Electron Native Mac context menus Still Electron

macOS, Windows, Linux · Rank 64 of 197 [Permalink](https://areweoverelectronyet.com/#lobehub)

1. Current build

   LobeHub opens its desktop app through shell/main.js and packages it with Electron Builder.

2. Jul 28, 2026

   LobeHub merged native macOS context menus for chats, files and tasks. The app opens them through Electron.

CC Switch 2.5× Tauri Webview

macOS, Windows, Linux · Rank 65 of 197 [Permalink](https://areweoverelectronyet.com/#ccswitch)

1. Aug 29, 2025

   CC Switch moved its provider settings tool to Tauri 2. Compare the Mac zip files. Version 2.0.3 was 100.3 MB and 3.0.1 was 7.1 MB.

Jan 2.5× Tauri Webview

macOS, Windows, Linux · Rank 66 of 197 [Permalink](https://areweoverelectronyet.com/#jan)

1. Jun 19, 2025

   Jan’s team added a Tauri build alongside Electron during the 0.6 cycle. The current desktop project uses Tauri to open the interface in a system webview.

Rocket.Chat 2.4× Electron Still Electron

macOS, Windows, Linux · Rank 67 of 197 [Permalink](https://areweoverelectronyet.com/#rocketchat)

1. Current build

   Rocket.Chat uses Electron Builder for the Mac App Store and its direct Mac download.

2. Jul 25, 2024

   Rocket.Chat built a Tauri prototype as a Google Summer of Code project. Maintainer Jean Brito said it lacked features the Electron app relied on and saw little difference in resource use.

Delta Chat 2.4× Electron → Tauri Experimental webview Migrating

macOS, Windows, Linux · Rank 68 of 197 [Permalink](https://areweoverelectronyet.com/#delta)

1. Nov 19, 2026

   Delta Chat Desktop 2.69.1 updated Electron to version 45. The experimental Tauri client now lives in a separate repository.

2. May 22, 2025

   The project showed the desktop interface running in Firefox as part of its Tauri port. The repository still lists Electron as the default desktop app.

Tuta Mail 2.4× Electron Still Electron

macOS, Windows, Linux · Rank 69 of 197 [Permalink](https://areweoverelectronyet.com/#tuta)

1. Current build

   Tuta’s desktop build includes Electron, its updater and a separate library for Windows notifications.

Podman Desktop 2.3× Electron Still Electron

macOS, Windows, Linux · Rank 70 of 197 [Permalink](https://areweoverelectronyet.com/#podman)

1. Current build

   Podman Desktop builds the main process and extensions separately before packaging them with Electron Builder.

2. Jul 24, 2023

   Podman Desktop maintainer benoitf said the JavaScript plugin system made Tauri a poor fit. He left the door open to revisiting it.

Zulip 2.3× Electron Tauri prototype proposed Still Electron

macOS, Windows, Linux · Rank 71 of 197 [Permalink](https://areweoverelectronyet.com/#zulip)

1. Current build

   Zulip’s desktop project installs Electron before building the app with electron-vite.

2. Sep 21, 2022

   Zulip maintainer Anders Kaseorg said a move to Tauri was planned. Zulip’s project brief asks for a prototype to test whether the switch is viable. The desktop app still ships Electron.

WordPress Studio 2.3× Electron Still Electron

macOS, Windows, Linux · Rank 72 of 197 [Permalink](https://areweoverelectronyet.com/#wpstudio)

1. Current build

   Automattic packages its local WordPress development app with Electron Forge for Intel and ARM computers.

Rancher Desktop 2.2× Electron Still Electron

macOS, Windows, Linux · Rank 73 of 197 [Permalink](https://areweoverelectronyet.com/#rancher)

1. Current build

   Rancher Desktop ships an Electron interface alongside its Kubernetes client.

2. Mar 2, 2026

   Rancher Desktop closed its Tauri research task. Jan Dubois said the team never ran the evaluation and had committed to Electron.

Redis Insight 2.2× Electron Still Electron

macOS, Windows, Linux · Rank 74 of 197 [Permalink](https://areweoverelectronyet.com/#redisinsight)

1. Current build

   Redis Insight starts the interface and API separately when developers run the Electron version.

Heroic Games Launcher 2.2× Electron Still Electron

macOS, Windows, Linux · Rank 75 of 197 [Permalink](https://areweoverelectronyet.com/#heroic)

1. Current build

   Heroic puts GOG, Epic and Amazon games behind a React interface running in Electron.

Kiro Crew 2.1× Electron Still Electron

macOS, Windows, Linux · Rank 76 of 197 [Permalink](https://areweoverelectronyet.com/#kirocrew)

1. Current build

   Kiro packages the Crew agent in Electron so you can install the app without setting up Python or npm.

T3 Code 2.1× Electron Still Electron

macOS, Windows, Linux · Rank 77 of 197 [Permalink](https://areweoverelectronyet.com/#t3code)

1. Current build

   The desktop app bundles the T3 Code server and opens the interface in Electron.

Tabby 2.1× Electron Still Electron

macOS, Windows, Linux · Rank 78 of 197 [Permalink](https://areweoverelectronyet.com/#tabby)

1. Current build

   Tabby’s production start command opens the terminal’s app directory in Electron.

MarkText 2× Electron Still Electron

macOS, Windows, Linux · Rank 79 of 197 [Permalink](https://areweoverelectronyet.com/#marktext)

1. Current build

   MarkText’s Mac, Windows and Linux builds share the Electron dependency in the editor’s root package.

Motrix 2× Electron Still Electron

Desktop · Rank 80 of 197 [Permalink](https://areweoverelectronyet.com/#motrix)

1. Current build

   The desktop build specifies Electron 45.8.1.

LX Music 2× Electron Still Electron

Desktop · Rank 81 of 197 [Permalink](https://areweoverelectronyet.com/#lxmusic)

1. Current build

   The desktop build specifies Electron ^43.8.13.

Upscayl 2× Electron Still Electron

macOS, Windows, Linux · Rank 82 of 197 [Permalink](https://areweoverelectronyet.com/#upscayl)

1. Current build

   The desktop build specifies Electron ^33.2.1.

Cherry Studio 1.9× Electron Still Electron

macOS, Windows, Linux · Rank 83 of 197 [Permalink](https://areweoverelectronyet.com/#cherrystudio)

1. Current build

   Cherry Studio builds its agent runtimes before compiling the Electron interface.

2. Sep 11, 2024

   Cherry Studio developer kangfenmao said a Tauri port would mean replacing Node.js features and libraries the app relied on. He chose to keep Electron.

Lolka 1.9× C++ + Qt 6 Went native

macOS, Windows, Linux · Rank 84 of 197 [Permalink](https://areweoverelectronyet.com/#lolka)

1. Nov 18, 2026

   Lolka now directs Mac, Windows and Linux users to Lolka X. The voice chat app shipped its C++ rewrite as an open beta. Version 2 replaced Electron with Qt 6.

Bruno 1.9× Electron Still Electron

macOS, Windows, Linux · Rank 85 of 197 [Permalink](https://areweoverelectronyet.com/#bruno)

1. Current build

   Bruno keeps the desktop launcher in bruno-electron, with separate build commands for macOS, Windows and Linux.

2. Mar 29, 2023

   Bruno founder Anoop M D dropped plans for a Tauri build, citing the work needed to replace Electron’s messaging between processes.

Ray Spatie 1.9× Rust + GPUI Went native

macOS, Windows, Linux · Rank 86 of 197 [Permalink](https://areweoverelectronyet.com/#ray)

1. Nov 24, 2026

   Ray 3 ran on Electron. Spatie rebuilt the debugger in Rust with GPUI. The team puts idle memory at about a quarter of the old figure and the download at about a fifth.

SiYuan 1.8× Electron Still Electron

macOS, Windows, Linux · Rank 87 of 197 [Permalink](https://areweoverelectronyet.com/#siyuan)

1. Current build

   SiYuan compiles its Electron code separately and starts the result from electron-dist.

LosslessCut 1.8× Electron Still Electron

macOS, Windows, Linux · Rank 88 of 197 [Permalink](https://areweoverelectronyet.com/#losslesscut)

1. Current build

   LosslessCut fetches a copy of FFmpeg for each platform and builds the editor with electron-vite.

Chatbox 1.8× Electron Tried Tauri, returned to Electron Still Electron

macOS, Windows, Linux · Rank 89 of 197 [Permalink](https://areweoverelectronyet.com/#chatbox)

1. Current build

   Chatbox builds separate Electron components for the main process, preload scripts and chat window.

2. Jul 17, 2023

   Chatbox’s Bin Huang explained the return to Electron. Users had reported blank windows after updates, crashes on Windows and slow performance on Ubuntu.

3. Mar 19, 2023

   Chatbox merged a switch from Electron to Tauri.

Trilium Notes 1.8× Electron Still Electron

macOS, Windows, Linux · Rank 90 of 197 [Permalink](https://areweoverelectronyet.com/#trilium)

1. Current build

   Trilium builds its desktop client with Electron Forge, including a Flatpak edition for Linux.

Recordly 1.7× Electron Still Electron

macOS, Windows, Linux · Rank 91 of 197 [Permalink](https://areweoverelectronyet.com/#recordly)

1. Current build

   The desktop build specifies Electron ^43.8.13.

VSCodium 1.7× Electron Still Electron

macOS, Windows, Linux · Rank 92 of 197 [Permalink](https://areweoverelectronyet.com/#vscodium)

1. Current build

   VSCodium builds Microsoft’s open source editor without the Microsoft branding. It keeps Electron. Some Linux packages use a system copy.

Pear Desktop 1.7× Electron Still Electron

macOS, Windows, Linux · Rank 93 of 197 [Permalink](https://areweoverelectronyet.com/#peardesktop)

1. Current build

   The desktop build specifies Electron 45.3.2.

YesPlayMusic 1.7× Go + MyGo Went native

macOS, Windows, Linux · Rank 94 of 197 [Permalink](https://areweoverelectronyet.com/#yesplaymusic)

1. Dec 19, 2026

   Less than a month after the Flutter release, YesPlayMusic 3.2 shipped a new desktop interface written in Go with MyGo’s native UI toolkit.

2. Nov 23, 2026

   The music player replaced its Electron interface with Flutter in version 3.

WandEnhancer 1.7× WPF Went native

Windows · Rank 95 of 197 [Permalink](https://areweoverelectronyet.com/#wandenhancer)

1. Mar 24, 2025

   The first release wrapped a script in Electron. Version 1.0.0.0 switched to WPF. The developer says that cut the size of the Windows executable by over 98%.

GDevelop 1.6× Electron Still Electron

macOS, Windows, Linux · Rank 96 of 197 [Permalink](https://areweoverelectronyet.com/#gdevelop)

1. Current build

   GDevelop packages its game editor for the desktop with Electron. Games exported from the editor have their own runtime.

Koodo Reader 1.6× Electron Still Electron

macOS, Windows, Linux · Rank 97 of 197 [Permalink](https://areweoverelectronyet.com/#koodo)

1. Current build

   Koodo Reader runs its React interface in Electron and bundles SQLite for local storage.

Clash Party 1.6× Electron Still Electron

macOS, Windows, Linux · Rank 98 of 197 [Permalink](https://areweoverelectronyet.com/#clashparty)

1. Current build

   The desktop build specifies Electron ^43.10.1.

PicGo 1.6× Electron Still Electron

macOS, Windows, Linux · Rank 99 of 197 [Permalink](https://areweoverelectronyet.com/#picgo)

1. Current build

   The desktop build specifies Electron ^38.

Beekeeper Studio 1.6× Electron Still Electron

macOS, Windows, Linux · Rank 100 of 197 [Permalink](https://areweoverelectronyet.com/#beekeeper)

1. Current build

   Beekeeper packages a Vue interface and database drivers for SQLite, Redis and other engines with Electron.

FreeTube 1.6× Electron Still Electron

macOS, Windows, Linux · Rank 101 of 197 [Permalink](https://areweoverelectronyet.com/#freetube)

1. Current build

   FreeTube packages its Vue player with Electron and uses a separate library for the context menu.

Deskreen 1.5× Electron Still Electron

macOS, Windows, Linux · Rank 102 of 197 [Permalink](https://areweoverelectronyet.com/#deskreen)

1. Current build

   Deskreen builds the Electron app that shares your screen separately from the viewer.

Mailspring 1.5× Electron Still Electron

macOS, Windows, Linux · Rank 103 of 197 [Permalink](https://areweoverelectronyet.com/#mailspring)

1. Current build

   Mailspring launches its app directory in Electron and uses Electron Packager to prepare releases.

Wappler 1.5× Electron → GPUI Native rewrite underway Migrating

macOS, Windows, Linux · Rank 104 of 197 [Permalink](https://areweoverelectronyet.com/#wappler)

1. Nov 13, 2026

   In development

   Wappler 7 uses Electron. The team is rewriting the editor in Rust and GPUI for version 8. In November, George Petrov said they were making internal builds twice a week for Mac, Windows and Linux.

electerm 1.5× Electron Still Electron

Desktop · Rank 105 of 197 [Permalink](https://areweoverelectronyet.com/#electerm)

1. Current build

   The desktop build specifies Electron 44.11.5.

Zettlr 1.5× Electron Still Electron

macOS, Windows, Linux · Rank 106 of 197 [Permalink](https://areweoverelectronyet.com/#zettlr)

1. Current build

   Zettlr uses Electron Forge to package the writing app for both Intel and ARM machines.

KeeWeb 1.5× Electron Still Electron

macOS, Windows, Linux · Rank 107 of 197 [Permalink](https://areweoverelectronyet.com/#keeweb)

1. Current build

   The desktop build specifies Electron ^13.6.9.

VidBee 1.5× Electron Still Electron

macOS, Windows, Linux · Rank 108 of 197 [Permalink](https://areweoverelectronyet.com/#vidbee)

1. Current build

   The desktop build specifies Electron ^43.4.1.

YTDownloader 1.5× Electron Still Electron

macOS, Windows, Linux · Rank 109 of 197 [Permalink](https://areweoverelectronyet.com/#ytdownloader)

1. Current build

   The desktop build specifies Electron ^45.7.0.

Lepton 1.4× Electron Still Electron

Desktop · Rank 110 of 197 [Permalink](https://areweoverelectronyet.com/#lepton)

1. Current build

   The desktop build specifies Electron ^42.11.16.

WebTorrent Desktop 1.4× Electron Still Electron

Desktop · Rank 111 of 197 [Permalink](https://areweoverelectronyet.com/#webtorrentdesktop)

1. Current build

   The desktop build specifies Electron 27.3.11.

Rubick 1.4× Electron Still Electron

Desktop · Rank 112 of 197 [Permalink](https://areweoverelectronyet.com/#rubick)

1. Current build

   The desktop build specifies Electron 26.0.0.

BilldDesk 1.4× Electron Still Electron

macOS, Windows, Linux · Rank 113 of 197 [Permalink](https://areweoverelectronyet.com/#billddesk)

1. Current build

   The desktop build specifies Electron ^33.2.1.

Pencil 1.4× Electron Still Electron

macOS, Windows, Linux · Rank 114 of 197 [Permalink](https://areweoverelectronyet.com/#pencil)

1. Current build

   The desktop build specifies Electron 16.0.0.

Fluent Reader 1.4× Electron Still Electron

macOS, Windows, Linux · Rank 115 of 197 [Permalink](https://areweoverelectronyet.com/#fluentreader)

1. Current build

   The desktop build specifies Electron ^45.1.0.

OpenScreen 1.4× Electron Still Electron

macOS, Windows, Linux · Rank 116 of 197 [Permalink](https://areweoverelectronyet.com/#openscreen)

1. Current build

   The desktop build specifies Electron 41.2.1.

Twinkle Tray 1.4× Electron Still Electron

Windows · Rank 117 of 197 [Permalink](https://areweoverelectronyet.com/#twinkletray)

1. Current build

   The desktop build specifies Electron ^43.4.0.

MusicFree 1.4× Electron Still Electron

Desktop · Rank 118 of 197 [Permalink](https://areweoverelectronyet.com/#musicfree)

1. Current build

   The desktop build specifies Electron 45.5.0.

zyfun 1.3× Electron Still Electron

macOS, Windows, Linux · Rank 119 of 197 [Permalink](https://areweoverelectronyet.com/#zyfun)

1. Current build

   The desktop build specifies Electron 41.8.0.

Cerebro 1.3× Electron Still Electron

Desktop · Rank 120 of 197 [Permalink](https://areweoverelectronyet.com/#cerebro)

1. Current build

   The desktop build specifies Electron 20.2.0.

macintosh.js 1.3× Electron Still Electron

Desktop · Rank 121 of 197 [Permalink](https://areweoverelectronyet.com/#macintoshjs)

1. Current build

   The desktop build specifies Electron 41.2.0.

IPTVnator 1.3× Electron Still Electron

macOS, Windows, Linux · Rank 122 of 197 [Permalink](https://areweoverelectronyet.com/#iptvnator)

1. Current build

   The desktop build specifies Electron ^43.9.2.

Netcatty 1.3× Electron Still Electron

macOS, Windows, Linux · Rank 123 of 197 [Permalink](https://areweoverelectronyet.com/#netcatty)

1. Current build

   The desktop build specifies Electron ^45.5.0.

OpenMTP 1.3× Electron Still Electron

macOS · Rank 124 of 197 [Permalink](https://areweoverelectronyet.com/#openmtp)

1. Current build

   The desktop build specifies Electron ^18.3.15.

OP Studio 1.3× Rust + wgpu Went native

macOS, Windows, Linux · Rank 125 of 197 [Permalink](https://areweoverelectronyet.com/#opstudio)

1. Dec 20, 2026

   OpenPencil changed its name to OP Studio. The design editor uses Jian, a Rust UI toolkit that draws with wgpu.

2. Aug 10, 2026

   The team retired the Electron editor after 0.7.5. By 0.8.3 the Apple silicon download had dropped from 121 MB to 52 MB.

eSearch 1.3× Electron Still Electron

Desktop · Rank 126 of 197 [Permalink](https://areweoverelectronyet.com/#esearch)

1. Current build

   The desktop build specifies Electron 44.9.3.

MoeKoe Music 1.3× Electron Still Electron

macOS, Windows, Linux · Rank 127 of 197 [Permalink](https://areweoverelectronyet.com/#moekoemusic)

1. Current build

   The desktop build specifies Electron ^42.11.18.

Publii 1.3× Electron Still Electron

macOS, Windows, Linux · Rank 128 of 197 [Permalink](https://areweoverelectronyet.com/#publii)

1. Current build

   The desktop build specifies Electron 43.8.7.

Caprine 1.3× Electron Still Electron

macOS, Windows, Linux · Rank 129 of 197 [Permalink](https://areweoverelectronyet.com/#caprine)

1. Current build

   The desktop build specifies Electron ^29.0.1.

Final2x 1.3× Electron Still Electron

macOS, Windows, Linux · Rank 130 of 197 [Permalink](https://areweoverelectronyet.com/#final2x)

1. Current build

   The desktop build specifies Electron ^27.3.11.

YouTube Music Desktop App 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 131 of 197 [Permalink](https://areweoverelectronyet.com/#ytmdesktop)

1. Current build

   The community client uses Vue and Electron Forge to put YouTube Music in a desktop window.

Opensky 1.2× Electron Still Electron

Desktop · Rank 132 of 197 [Permalink](https://areweoverelectronyet.com/#opensky)

1. Current build

   The desktop build specifies Electron ^45.7.0.

Kando 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 133 of 197 [Permalink](https://areweoverelectronyet.com/#kando)

1. Current build

   Kando builds its radial launcher with Electron Forge and webpack.

Yank Note 1.2× Electron Still Electron

Desktop · Rank 134 of 197 [Permalink](https://areweoverelectronyet.com/#yanknote)

1. Current build

   The desktop build specifies Electron 41.10.6.

Standard Notes 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 135 of 197 [Permalink](https://areweoverelectronyet.com/#standardnotes)

1. Current build

   Standard Notes starts its desktop app in Electron and uses a separate package to clear its local browser data.

Stretchly 1.2× Electron Still Electron

Desktop · Rank 136 of 197 [Permalink](https://areweoverelectronyet.com/#stretchly)

1. Current build

   The desktop build specifies Electron ^45.7.0.

OhMyGame 1.2× Tauri Webview

macOS, Windows · Rank 137 of 197 [Permalink](https://areweoverelectronyet.com/#ohmygame)

1. Dec 17, 2026

   OhMyGame moved the desktop editor from Electron to Tauri 2. The last update to the old client installs the replacement and brings existing projects across.

CodePilot 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 138 of 197 [Permalink](https://areweoverelectronyet.com/#codepilot)

1. Current build

   The desktop build specifies Electron ^45.3.2.

DeepChat 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 139 of 197 [Permalink](https://areweoverelectronyet.com/#deepchat)

1. Current build

   The desktop build specifies Electron 43.8.3.

Kun 1.2× Electron Still Electron

Desktop · Rank 140 of 197 [Permalink](https://areweoverelectronyet.com/#kun)

1. Current build

   The desktop build specifies Electron 45.6.1.

Blockbench 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 141 of 197 [Permalink](https://areweoverelectronyet.com/#blockbench)

1. Current build

   The desktop build specifies Electron ^43.4.0.

tts-vue 1.2× Electron Still Electron

Desktop · Rank 142 of 197 [Permalink](https://areweoverelectronyet.com/#ttsvue)

1. Current build

   The desktop build specifies Electron 19.1.9.

Skill Recorder 1.2× Electron Still Electron

Desktop · Rank 143 of 197 [Permalink](https://areweoverelectronyet.com/#skillrecorder)

1. Current build

   The desktop build specifies Electron ^43.0.0.

Postcat 1.2× Electron Still Electron

Desktop · Rank 144 of 197 [Permalink](https://areweoverelectronyet.com/#postcat)

1. Current build

   The desktop build specifies Electron 22.1.0.

Altair GraphQL Client 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 145 of 197 [Permalink](https://areweoverelectronyet.com/#altair)

1. Current build

   Altair maintains an Electron wrapper with its own settings and communication packages.

TagSpaces 1.2× Electron Still Electron

Desktop · Rank 146 of 197 [Permalink](https://areweoverelectronyet.com/#tagspaces)

1. Current build

   The desktop build specifies Electron 45.7.0.

Gitify 1.2× Electron Still Electron

macOS, Windows, Linux · Rank 147 of 197 [Permalink](https://areweoverelectronyet.com/#gitify)

1. Current build

   Gitify uses electron-menubar and ships desktop packages for Mac, Windows and Linux.

Teams for Linux 1.2× Electron Still Electron

Linux · Rank 148 of 197 [Permalink](https://areweoverelectronyet.com/#teamsforlinux)

1. Current build

   The desktop build specifies Electron 45.7.0.

Soundnode 1.1× Electron Still Electron

Desktop · Rank 149 of 197 [Permalink](https://areweoverelectronyet.com/#soundnode)

1. Current build

   The desktop build specifies Electron ^8.0.1.

MQTTX 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 150 of 197 [Permalink](https://areweoverelectronyet.com/#mqttx)

1. Current build

   MQTTX builds its desktop client with the Electron plugin for Vue CLI.

Ferdium 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 151 of 197 [Permalink](https://areweoverelectronyet.com/#ferdium)

1. Current build

   Ferdium runs services such as Slack and WhatsApp inside a shared Electron app.

Sqlectron 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 152 of 197 [Permalink](https://areweoverelectronyet.com/#sqlectron)

1. Current build

   The desktop build specifies Electron ^42.0.0.

Franz 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 153 of 197 [Permalink](https://areweoverelectronyet.com/#franz)

1. Current build

   Franz uses React webviews to put several messaging services in one Electron window.

IMGo 1.1× Tauri Webview

macOS, Windows, Linux · Rank 154 of 197 [Permalink](https://areweoverelectronyet.com/#imgo)

1. Sep 29, 2026

   Imagine became IMGo in version 1.0. The image compressor switched from Electron to Tauri. Its Apple silicon disk image shrank from 88.4 MB to 11.4 MB.

Positron 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 155 of 197 [Permalink](https://areweoverelectronyet.com/#positron)

1. Current build

   Positron specifies Electron as its runtime and runs the editor’s end-to-end tests against it.

NTFSTool 1.1× SwiftUI + AppKit Went native

macOS · Rank 156 of 197 [Permalink](https://areweoverelectronyet.com/#ntfstool)

1. Oct 21, 2026

   The open source edition of NTFSTool 5 arrived on the Mac App Store. SwiftUI and AppKit replaced the Electron interface. The filesystem driver now uses Apple’s FSKit.

Coopanion 1.1× Electron Still Electron

Desktop · Rank 157 of 197 [Permalink](https://areweoverelectronyet.com/#coopanion)

1. Current build

   The desktop build specifies Electron 44.4.4.

Scrcpy GUI 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 158 of 197 [Permalink](https://areweoverelectronyet.com/#scrcpygui)

1. Current build

   The desktop build specifies Electron ^43.8.3.

EchoMusic 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 159 of 197 [Permalink](https://areweoverelectronyet.com/#echomusic)

1. Current build

   The desktop build specifies Electron 43.7.6.

Pulsar 1.1× Electron Still Electron

Desktop · Rank 160 of 197 [Permalink](https://areweoverelectronyet.com/#pulsar)

1. Current build

   The desktop build specifies Electron 37.10.3.

Claude DevTools 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 161 of 197 [Permalink](https://areweoverelectronyet.com/#claudedevtools)

1. Current build

   The desktop build specifies Electron ^40.3.0.

PicList 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 162 of 197 [Permalink](https://areweoverelectronyet.com/#piclist)

1. Current build

   The desktop build specifies Electron ^45.4.1.

OpenNOW 1.1× Qt Quick + Rust Went native

macOS, Windows, Linux · Rank 163 of 197 [Permalink](https://areweoverelectronyet.com/#opennow)

1. Sep 11, 2026

   OpenNOW 1.0 dropped Electron. Qt Quick draws the game library and Rust handles streaming. You can switch between a desktop layout and one you can navigate with a controller.

OpenChatCut 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 164 of 197 [Permalink](https://areweoverelectronyet.com/#openchatcut)

1. Current build

   The desktop build specifies Electron ^43.8.3.

HTTP Toolkit 1.1× Electron Still Electron

Desktop · Rank 165 of 197 [Permalink](https://areweoverelectronyet.com/#httptoolkit)

1. Current build

   The desktop build specifies Electron ^42.11.16.

Legcord 1.1× Electron Still Electron

Desktop · Rank 166 of 197 [Permalink](https://areweoverelectronyet.com/#legcord)

1. Current build

   The desktop build specifies Electron 44.9.0.

Pagekin 1.1× Electron Still Electron

Desktop · Rank 167 of 197 [Permalink](https://areweoverelectronyet.com/#pagekin)

1. Current build

   The desktop build specifies Electron ^44.9.3.

Figma for Linux 1.1× Electron Still Electron

Linux · Rank 168 of 197 [Permalink](https://areweoverelectronyet.com/#figmaforlinux)

1. Current build

   The desktop build specifies Electron ^30.0.8.

StemRoller 1.1× Electron Still Electron

Desktop · Rank 169 of 197 [Permalink](https://areweoverelectronyet.com/#stemroller)

1. Current build

   The desktop build specifies Electron ^35.1.5.

Thorium Reader 1.1× Electron Still Electron

Desktop · Rank 170 of 197 [Permalink](https://areweoverelectronyet.com/#thoriumreader)

1. Current build

   The desktop build specifies Electron ^44.13.2.

ExifCleaner 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 171 of 197 [Permalink](https://areweoverelectronyet.com/#exifcleaner)

1. Current build

   The desktop build specifies Electron 44.9.3.

Biu 1.1× Electron Still Electron

Desktop · Rank 172 of 197 [Permalink](https://areweoverelectronyet.com/#biu)

1. Current build

   The desktop build specifies Electron 38.6.0.

Sabaki 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 174 of 197 [Permalink](https://areweoverelectronyet.com/#sabaki)

1. Current build

   The desktop build specifies Electron ^45.6.1.

Raven Reader 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 175 of 197 [Permalink](https://areweoverelectronyet.com/#ravenreader)

1. Current build

   The desktop build specifies Electron ^44.7.2.

AriaNg Native 1.1× Electron Still Electron

Desktop · Rank 176 of 197 [Permalink](https://areweoverelectronyet.com/#ariangnative)

1. Current build

   The desktop build specifies Electron ^22.3.7.

CodeNomad 1.1× Rust + Rune Went native

macOS, Windows, Linux · Rank 177 of 197 [Permalink](https://areweoverelectronyet.com/#codenomad)

1. Dec 17, 2026

   CodeNomad 2.0 replaced its Electron and Tauri desktop shells with a native Rust and Rune interface for OpenCode V2 on Windows, macOS, and Linux.

Antares SQL 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 178 of 197 [Permalink](https://areweoverelectronyet.com/#antares)

1. Current build

   Antares compiles the main process and its workers separately before packaging the SQL client with Electron.

nodeterm 1.1× Electron Still Electron

Desktop · Rank 179 of 197 [Permalink](https://areweoverelectronyet.com/#nodeterm)

1. Current build

   The desktop build specifies Electron ^42.11.18.

AingDesk 1.1× Electron Still Electron

Desktop · Rank 180 of 197 [Permalink](https://areweoverelectronyet.com/#aingdesk)

1. Current build

   The desktop build specifies Electron ^31.7.6.

Dopamine 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 181 of 197 [Permalink](https://areweoverelectronyet.com/#dopamine)

1. Current build

   The desktop build specifies Electron ^43.0.0.

WebCord 1.1× Electron Still Electron

Desktop · Rank 182 of 197 [Permalink](https://areweoverelectronyet.com/#webcord)

1. Current build

   The desktop build specifies Electron ^45.8.2.

OpenCowork 1.1× Electron Still Electron

macOS, Windows · Rank 183 of 197 [Permalink](https://areweoverelectronyet.com/#opencowork)

1. Current build

   The desktop build specifies Electron ^41.7.1.

muffon 1.1× Electron Still Electron

Desktop · Rank 184 of 197 [Permalink](https://areweoverelectronyet.com/#muffon)

1. Current build

   The desktop build specifies Electron ^45.7.0.

Rats Search 1.1× C++ + Qt Went native

macOS, Windows, Linux · Rank 185 of 197 [Permalink](https://areweoverelectronyet.com/#ratssearch)

1. Nov 29, 2026

   Rats Search 2.3.7 shipped the Qt client for Mac, Windows and Linux.

2. Jan 21, 2026

   The first alpha of version 2 replaced the BitTorrent search tool’s Electron interface with C++ and Qt.

todometer 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 186 of 197 [Permalink](https://areweoverelectronyet.com/#todometer)

1. Current build

   The desktop build specifies Electron ^43.3.0.

OpenComic 1.1× Electron Still Electron

macOS, Windows, Linux · Rank 187 of 197 [Permalink](https://areweoverelectronyet.com/#opencomic)

1. Current build

   The desktop build specifies Electron ^45.6.1.

Witsy 1.1× Electron Still Electron

Desktop · Rank 188 of 197 [Permalink](https://areweoverelectronyet.com/#witsy)

1. Current build

   The desktop build specifies Electron 38.2.0.

TidGi 1× Electron Still Electron

Desktop · Rank 189 of 197 [Permalink](https://areweoverelectronyet.com/#tidgi)

1. Current build

   The desktop build specifies Electron 43.2.0.

Appium Inspector 1× Electron Still Electron

macOS, Windows, Linux · Rank 190 of 197 [Permalink](https://areweoverelectronyet.com/#appium)

1. Current build

   Appium builds three editions of the inspector, one for browsers, one for Electron and one as a plugin.

Phiewer 1× AppKit + SwiftUI Went native

macOS · Rank 191 of 197 [Permalink](https://areweoverelectronyet.com/#phiewer)

1. Jan 2026

   Phiewer spent eight years on Electron. Its developer says the Swift rewrite cut the app from 890 MB to 14 MB. The thumbnail grid needed a second pass. AppKit now handles the grid and SwiftUI draws each tile.

Fluxzy Desktop 1× Tauri Webview

macOS, Windows, Linux · Rank 192 of 197 [Permalink](https://areweoverelectronyet.com/#fluxzy)

1. Dec 2025

   Fluxzy Desktop 2 moved from Electron to Tauri. The team kept Angular and .NET. On Windows the installer went from about 190 MB to 55 MB.

IVPN 1× Electron Still Electron

macOS, Windows, Linux · Rank 193 of 197 [Permalink](https://areweoverelectronyet.com/#ivpn)

1. Current build

   IVPN keeps the Electron build in the UI folder of its desktop project.

Resurf 1× Swift Went native

macOS · Rank 194 of 197 [Permalink](https://areweoverelectronyet.com/#resurf)

1. Aug 8, 2026

   Resurf 1 used Electron. Its developer rebuilt the bookmark manager in Swift for Mac, iPhone and iPad. Mac users had to download version 2 separately because it had its own updater.

TimoDesk 1× SwiftUI / WPF / Electron Native on Mac and Windows Migrating

macOS, Windows, Linux · Rank 195 of 197 [Permalink](https://areweoverelectronyet.com/#timodesk)

1. Jul 16, 2026

   TimoDesk used to ship one Electron time tracker for all three desktops. Version 2 moved the Mac app to SwiftUI and the Windows app to WPF. Linux kept Electron.

Desktop Docs 1× Rust + Tauri Webview

macOS · Rank 196 of 197 [Permalink](https://areweoverelectronyet.com/#desktopdocs)

The 2025 switch is documented. The current build is unverified.

1. May 28, 2025

   The developers rewrote their media search app in Rust and Tauri. They reported that the app took up 172 MB on disk, down from nearly 1 GB. The installer itself went from 232 MB to 69.5 MB.

GG Life 1× Unity + C# Went native

Windows · Rank 197 of 197 [Permalink](https://areweoverelectronyet.com/#gglife)

1. Sep 2, 2026

   GG Life launched on Steam in Early Access on August 28. Five days later the developer shipped a Unity rewrite. Players couldn’t load their saves from the Electron build.

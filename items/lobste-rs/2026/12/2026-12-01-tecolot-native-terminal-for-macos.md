---
title: Tecolot - Native terminal for macOS
link: https://tecolot.com/
source: lobste-rs
published: 2026-12-01T20:14:09Z
updated: 2026-12-01T20:14:09Z
first_seen: 2026-12-04T18:55:51.321637215Z
authors:
- tecolot.com via atmosx
labels:
- mac
summary: Comments
content: extracted
html: 2026-12-01-tecolot-native-terminal-for-macos.html
remote_preview:
  url: https://tecolot.com/assets/owl-256.png
  alt: Tecolot app icon
---

![Tecolot app icon](https://tecolot.com/assets/owl-256.png)

Named after *tecolotl*, Nahuatl for owl

A native macOS terminal emulator built with SwiftUI, AppKit, [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm), CoreText, and Metal. Designed for managing multiple workspaces, split panes, long-running tools, and persistent local or remote SSH sessions.

macOS 15.5+ Signed & notarized MIT license Stable & Preview channels

### Tab groups & pane cards

Switch between Above, Left Side, and Right Side tab bars (⇧⌘S). Organize tabs into named groups that stay in the background when closed, and split tabs into rounded pane cards with per-pane headers, brand icons, zoom, and active-pane highlighting.

### Live program activity

Track running tools across every tab and background group. Tab icon stacks follow pane focus order, progress sequences (OSC 9;4) render inline, and the Activity popover (⌘.) groups panes by Needs attention, Failed, Working, and Finished.

### Persistent & remote SSH sessions

Start local persistent tabs (⌥⌘T) backed by `tecolot-sessiond` that survive closing panes or quitting Tecolot. Open persistent remote SSH sessions (⇧⌥⌘T) with shared host links and reattach from the Session Browser.

### Command Palette & Insert Path

Run actions and jump across groups, tabs, and settings from the Command Palette (⇧⌘P). Open the cursor-anchored Insert Path browser (⌃⌘I) to pick files or folders and insert shell-escaped paths directly at the cursor.

### Visual profiles & 141 themes

Configure shells, working directories, environment variables, key mappings, fonts, and opacity in searchable macOS Settings. Browse 141 bundled themes in Strips, Grid, 2D map, or 3D color space, import `.itermcolors`, or edit any palette.

### Modern terminal compatibility

VT100/Xterm/VT500 emulation, Unicode 18 width tables, Arabic and Hebrew BiDi, 24-bit TrueColor, Kitty keyboard protocol, Sixel / iTerm2 / Kitty inline graphics, OSC 8 hyperlinks, OSC 133 semantic prompts, and automatic shell integration.

![Bar chart comparing vtebench mean sample time in milliseconds for MacTerminal (SwiftTerm) and Ghostty across 12 workloads.](https://tecolot.com/assets/vtebench-2026-11-18.svg)

SwiftTerm suite sum

101.0 ms

12 default vtebench workloads

Ghostty baseline

97.2 ms

1.04× ratio (4% difference)

Tecolot uses SwiftTerm’s terminal engine, CoreText layout, and a Metal renderer (with a Core Graphics fallback) that coalesces screen updates so heavy output does not stall the UI.

Measured on 2026-11-18 with [`vtebench`](https://github.com/alacritty/vtebench) on a Mac Studio (M3 Ultra, 100×37 cells, SF Mono 13 pt, median of three 3-second runs). Lower values are better. SwiftTerm is 39% faster on full-screen scrolling and 14% faster on plain scrolling; Ghostty is 14–16% faster on scrolling-region workloads and 7% faster on Unicode; the other workloads are within 2%.

The SwiftTerm column measures a Release build of MacTerminal (SwiftTerm’s sample app, sharing the same engine and Metal renderer). These benchmarks measure PTY write and terminal processing throughput—not app startup, frame latency, or power use.

Every copy of Tecolot ships with 109 dark and 32 light color schemes. Press ⌃⌘T inside the app to explore them in Strips, Grid, 2D color map, or 3D color space, import iTerm2 `.itermcolors` or JSON themes, apply live per-tab overrides, or duplicate and edit any palette.

\~/src/tecolot main

$ git status -sb

M TerminalSessionView.swift

Night Owl dark

\~/src/tecolot main

$ git status -sb

M TerminalSessionView.swift

Catppuccin Mocha dark

\~/src/tecolot main

$ git status -sb

M TerminalSessionView.swift

Gruvbox Dark dark

\~/src/tecolot main

$ git status -sb

M TerminalSessionView.swift

Apple System Colors Light light

## Why Tecolot exists

Tecolot started as a way to dogfood [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) every day in a real macOS application—combining the native behavior of Apple’s Terminal.app, visual profile management learned from GNOME Terminal, and workspace ideas inspired by Rex such as pane cards, sidebars, and live program activity.

Configuration lives in searchable macOS Settings rather than a custom config file dialect, and profiles export cleanly as JSON. Persistent local sessions and remote SSH sessions are built in via a small helper daemon (`tecolot-sessiond`), while standard local shells run directly in-process for full throughput.

Tecolot is a macOS-only application, released under the MIT license.

Stable · latest

## Tecolot for macOS

macOS 15.5+ · Signed & notarized · Sparkle updates

Download the DMG from GitHub Releases and drag `Tecolot.app` to Applications.

Preview · prerelease

## Tecolot Preview

Side-by-side install · Separate settings & feed

Early builds packaged as `Tecolot Preview.app` with a separate icon, settings store, and session directory so you can test changes without touching your main install.

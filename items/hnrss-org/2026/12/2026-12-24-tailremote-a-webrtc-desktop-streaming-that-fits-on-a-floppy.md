---
title: Tailremote, a WebRTC desktop streaming that fits on a floppy
link: https://github.com/LewisOrton/tailremote
source: hnrss-org
published: 2026-12-24T12:27:54Z
updated: 2026-12-24T12:27:54Z
first_seen: 2026-12-28T01:35:11.985641852Z
authors:
- gigatexal
content: extracted
html: 2026-12-24-tailremote-a-webrtc-desktop-streaming-that-fits-on-a-floppy.html
remote_preview:
  url: https://opengraph.githubassets.com/ed15259325c1bd06a742941e42ca5dff335e42acf660cd4b24c03e26c812da30/LewisOrton/tailremote
  alt: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. - LewisOrton/tailremote
---

> Every modern browser already decodes hardware HEVC over WebRTC. Your devices already share an encrypted WireGuard tunnel. Yet remote desktop software still demands 100 MB Electron clients, cloud accounts, and third-party relays.
>
> **TailRemote is the missing 0.5 MB native host.** Install it on macOS, Windows, or Linux (Wayland), open a link or scan a QR code on any desktop, iPad, or phone, and your screen is right there - at up to 120fps, peer-to-peer.

## Real-World Benchmark

## Quick Start

Ask your agent to install it:

```
Read https://tailremote.com/SKILL.md and install TailRemote on this machine
```

Or, if you prefer the traditional way:

| Platform                                                                                                    | Download                                                                                                                                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **macOS** · 14.0+ (Apple Silicon)                                                                           | [TailRemote-arm64.dmg](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-arm64.dmg) (0.51 MB) · [R2 Mirror](https://dl.tailremote.com/releases/latest/TailRemote-arm64.dmg)                                                                                                                                                      |
| **Windows** · 10 / 11 (x64)                                                                                 | [TailRemote-windows-x64-setup.exe](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-windows-x64-setup.exe) (0.53 MB) · [Portable .zip](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-windows-x64.zip) · [R2 Mirror](https://dl.tailremote.com/releases/latest/TailRemote-windows-x64-setup.exe) |
| **Linux** · Wayland ([Support Matrix](https://github.com/LewisOrton/tailremote/blob/main/linux/README.md)) | [Arch `.pkg.tar.zst` & Ubuntu/Debian `.deb`](https://github.com/LewisOrton/tailremote/releases/latest) (~0.33 MB)                                                                                                                                                                                                                                            |

1. **Install the host** on the machine you want to control - on macOS, drag **TailRemote.app** to `/Applications` and grant **Screen Recording** & **Accessibility**; on Windows, run the single-file installer (see [windows/README.md](https://github.com/LewisOrton/tailremote/blob/main/windows/README.md)); on Linux (Wayland), install the `.pkg.tar.zst` or `.deb` package and enable `tailremote-host.service` (see [linux/README.md](https://github.com/LewisOrton/tailremote/blob/main/linux/README.md) for the full support matrix).
2. **Enable HTTPS Certificates** in your [Tailscale Admin Console](https://login.tailscale.com/admin/dns) - or switch TailRemote to **LAN / VPN** mode for local networks, Headscale, NetBird, ZeroTier, or custom WireGuard.
3. **Connect** by opening `https://<your-machine>.ts.net:7443` in any browser or scanning the QR code in TailRemote - no TailRemote viewer app needed (in Tailscale mode, your viewing device needs tailnet access; in LAN / VPN mode, open directly).

> **Restrictive Tailscale grants / firewalls:** the web UI uses `tcp:7443`, while WebRTC media uses ephemeral peer-to-peer UDP (`udp:*`). Allow both from viewer to host so ICE does not stall at `checking`.

## How It Compares

![TailRemote feature comparison matrix against TeamViewer, RustDesk, Parsec, and Moonlight + Sunshine: 0.5 MB native host, any browser viewer without an app, no vendor account or paywall, 120fps hardware HEVC, built-in virtual display and screen match, remote unlock, agent-friendly CLI and SKILL.md, Linux Wayland host, and 3-OS HDR10](https://github.com/LewisOrton/tailremote/raw/main/docs/assets/compare-dark.svg)

View full text comparison table

|                                    | **TailRemote**                                                                                    | TeamViewer     | RustDesk            | Parsec                                  | Moonlight + Sunshine |
| ---------------------------------- | ------------------------------------------------------------------------------------------------- | -------------- | ------------------- | --------------------------------------- | -------------------- |
| **Browser viewer (no viewer app)** | **Any browser**                                                                                   | Paid / account | Pro / preview       | Chromium (Windows hosts)                | No                   |
| **Host size**                      | **\~0.5 MB** (macOS / Win / Linux)                                                                | 65–200 MB      | 26–89 MB            | 50–120 MB installed (3–5 MB downloader) | 10–43 MB (Sunshine)  |
| **No account / paywall**           | **Yes** (AGPL-3.0, P2P)                                                                           | Paid / popups  | **Yes** (self-host) | Account / Warp paid                     | **Yes**              |
| **120fps hardware HEVC**           | **Yes**                                                                                           | No (60fps max) | **Yes**             | **Yes**                                 | **Yes**              |
| **Virtual display + Match**        | **Yes** (macOS / Win / Linux)                                                                     | Paid / limited | Windows only        | Windows (extras paid)                   | External VDD         |
| **Remote unlock (Lock / UAC)**     | **Yes**                                                                                           | **Yes**        | **Yes**             | **Yes**                                 | **Yes**              |
| **Agent-friendly**                 | **Yes** (CLI + `SKILL.md`)                                                                        | No             | No                  | No                                      | No                   |
| **Linux host**                     | **Yes** (Wayland · [matrix](https://github.com/LewisOrton/tailremote/blob/main/linux/README.md)) | **Yes**        | **Yes**             | Client only                             | **Yes**              |
| **HDR10 streaming**                | **Yes**                                                                                           | No             | No                  | No                                      | **Yes**              |
| **Ad-hoc support (no VPN)**        | No                                                                                                | **Yes**        | **Yes**             | Account                                 | No                   |
| **4:4:4 chroma**                   | Planned                                                                                           | No             | **Yes**             | Paid (Warp)                             | **Yes**              |
| **Gamepad**                        | Planned                                                                                           | No             | No                  | **Yes**                                 | **Yes**              |

## Under the Hood

![TailRemote zero-relay P2P architecture: any browser connects directly to the macOS, Windows, or Linux host via WebRTC DTLS/SRTP over Tailscale WireGuard or LAN with no cloud server](https://github.com/LewisOrton/tailremote/raw/main/docs/assets/arch-dark.svg) ![TailRemote zero-framework native stack: ScreenCaptureKit, DXGI, and Wayland/PipeWire capture; VideoToolbox, NVENC/AMF/QSV, and VA-API HEVC encoding; and custom TailRTC without Electron or Qt](https://github.com/LewisOrton/tailremote/raw/main/docs/assets/stack-dark.svg) ![TailRemote release binary size history chart: signed macOS .dmg, Windows setup.exe, and Linux packages tracked against the 500 KB ceiling across releases](https://camo.githubusercontent.com/4b352099157db4592fb912c093c821618216bbc764170a4f23e4916139800e6c/68747470733a2f2f7461696c72656d6f74652e636f6d2f6170692f73697a652d686973746f72792e7376673f7468656d653d6461726b)

- **Custom pure-C WebRTC engine (`TailRTC`)** - Replaces Google's multi-megabyte `libwebrtc` with a small C11 stack ([`tailrtc/`](https://github.com/LewisOrton/tailremote/blob/main/tailrtc/README.md)) supporting hardware HEVC/H.264 video (`VideoToolbox`, NVENC, AMF, QuickSync, VA-API), Opus audio (Apple `AudioToolbox` on macOS, in-tree `TailOpus` on Windows & Linux), congestion control, and data channels. Brings the signed macOS `.dmg` down to **`0.51 MB`**.
- **Zero-framework native hosts** - Written directly against OS APIs: pure AppKit and `Network.framework` on macOS, pure Win32/Direct2D and Winsock2 on Windows (`0.53 MB` installer), and pure C11 Wayland Hub UI, PipeWire audio, Wayland/portal capture & input, clipboard, automatic display wake & sleep inhibit, and Wake-on-LAN on Linux ([linux/README.md](https://github.com/LewisOrton/tailremote/blob/main/linux/README.md)). No WebView, no FFmpeg, and no bundled runtime DLLs.
- **Built for desktop and touch** - Opens as a frameless desktop app window on macOS and Windows, or a native Wayland Hub UI on Linux; on phones and tablets, adds a smooth local cursor, floating touch controls with one-handed hold-and-slide drag, OS-aware modifier keys (`⌘ ⌃ ⌥ ⇧` / `Ctrl Win Alt`), **`Maxxing`** / **`Data Saver`** stream modes, and drag-and-drop file transfer (**Downloads**, **Desktop**, **Clipboard**).
- **Virtual displays & remote unlock** - Creates native HiDPI virtual displays on headless Macs, offers a 1-click signed virtual display driver on Windows, supports native virtual displays on Linux (Hyprland, Sway, GNOME, and KDE Plasma 6), and includes an optional local background helper so you can unlock the Lock Screen (Ctrl+Alt+Del), answer UAC prompts, and control elevated apps like Task Manager remotely.
- **Built for real-world edge cases** - Bidirectional clipboard and streaming drag-and-drop file transfer directly over P2P with no cloud relay, mixed-DPI multi-monitor coordinate mapping, full CJK IME and cross-OS modifier/keymap support, automatic software H.264 fallback on legacy or GPU-less hosts, and TWCC congestion adaptation with automatic reconnection on lossy Wi-Fi and cellular networks.

### `TailRTC` vs. Google `libwebrtc` Benchmark

Measured on Apple M3 Pro (`macOS 27.2`, `swift test -c release`, commit `55cca6c`) on a high-entropy modern desktop workload (`1440p120 HEVC`, `4K60 HEVC`, and impaired `1440p60`), driving both Google `libwebrtc` and `TailRTC` into the same black-box `libwebrtc` receiver through a seeded UDP network-impairment proxy (full details in [tailrtc/README.md](https://github.com/LewisOrton/tailremote/blob/main/tailrtc/README.md)):

![TailRTC vs. Google libwebrtc Release benchmark on Apple M3 Pro: -87% 1440p120 HEVC steady p99 latency (11.7 vs 87.3 ms, 120.3 fps, 0 drops), -84% 4K60 HEVC full p99 (23.9 vs 151.2 ms, 60.0 fps, 0 drops), -92% congestion step p95 latency (126 vs 1,723 ms), 8.2x FPS under 3% loss + 80 ms RTT, and -96% binary footprint (0.49 MB vs 12.1 MiB)](https://github.com/LewisOrton/tailremote/raw/main/docs/assets/bench-tailrtc-dark.svg)

View exact TailRTC vs. libwebrtc benchmark numbers

| Workload (Apple M3 Pro, Release)                                                     | TailRTC      | Google libwebrtc M158 | Delta    |
| ------------------------------------------------------------------------------------ | ------------ | --------------------- | -------- |
| 1440p120 HEVC · Steady p99 (120.3 fps, 0 vs 20 drops)                                | **11.7 ms**  | 87.3 ms               | **-87%** |
| 1440p120 HEVC · Full p99 (351/351 vs 341/361 decoded)                                | **33.4 ms**  | 159.8 ms              | **-79%** |
| 4K60 HEVC · Full p99 (60.0 fps, 0 vs 11 drops)                                       | **23.9 ms**  | 151.2 ms              | **-84%** |
| 1440p60 Step 20→4→15 Mbps · p95 (139 vs 2,930 drops)                                 | **126 ms**   | 1,723 ms              | **-92%** |
| 1440p60 · 3% Loss + 80 ms RTT (0 queue drops)                                        | **39.6 fps** | 4.8 fps               | **8.2×** |
| 79.8 KiB DataChannel Ordered Delivery (SCTP)                                         | **24.9 ms**  | 27.0 ms               | **-8%**  |
| Binary Footprint (compressed signed `.dmg` vs uncompressed arm64 `WebRTC.framework`) | **0.49 MB**  | 12.1 MiB              | **-96%** |

### `TailHTTP` Benchmark (macOS, Windows & Linux)

All three hosts replace third-party HTTP libraries (`FlyingFox 0.27.1` on macOS, `cpp-httplib 0.20.1` on Windows, and `GNU libmicrohttpd 1.0.11` on Linux) with purpose-built RFC 9112 HTTP/1.1 servers (`TailHTTP`, zero external HTTP dependencies) verified against black-box contract tests:

![TailHTTP 3-OS loopback benchmark: macOS vs FlyingFox 0.27.1 (1,901 MiB/s download, 4.25x faster chunked upload, -97% peak RAM), Windows vs cpp-httplib 0.20.1 (715 MiB/s download, 6.46x faster concurrent API, -89% peak RAM), and Linux vs GNU libmicrohttpd 1.0.11 (3,750 MiB/s download, 325.6k req/s 32-client keep-alive, -57% peak RAM, -90% binary size)](https://github.com/LewisOrton/tailremote/raw/main/docs/assets/bench-tailhttp-dark.svg)

View exact TailHTTP loopback benchmark numbers (macOS · Windows · Linux)

| Platform & Baseline                                 | Metric                                     | TailHTTP         | Baseline     | Delta     |
| --------------------------------------------------- | ------------------------------------------ | ---------------- | ------------ | --------- |
| **macOS** (M3 Pro, vs. FlyingFox 0.27.1)            | 256 MiB Download                           | **1,901 MiB/s**  | 1,163 MiB/s  | **1.63×** |
| **macOS**                                           | 256 MiB Upload                             | **1,025 MiB/s**  | 528 MiB/s    | **1.94×** |
| **macOS**                                           | 64 MiB Chunked Upload                      | **513 MiB/s**    | 121 MiB/s    | **4.25×** |
| **macOS**                                           | 256 MiB Peak RAM                           | **8.3 MiB**      | 267.8 MiB    | **-97%**  |
| **macOS**                                           | Stripped Binary                            | **1.47 MiB**     | 2.28 MiB     | **-35%**  |
| **Windows** (i9-14900K, vs. cpp-httplib 0.20.1)     | 256 MiB Download                           | **715 MiB/s**    | 388 MiB/s    | **1.84×** |
| **Windows**                                         | 256 MiB Upload                             | **697 MiB/s**    | 568 MiB/s    | **1.23×** |
| **Windows**                                         | Concurrent API + 256 MiB                   | **10.2k req/s**  | 1.57k req/s  | **6.46×** |
| **Windows**                                         | 256 MiB Peak RAM                           | **30.8 MiB**     | 283.4 MiB    | **-89%**  |
| **Windows**                                         | 32-Client Keep-Alive                       | **16.8k req/s**  | 14.7k req/s  | **+15%**  |
| **Linux** (Ryzen 5 4600H, vs. libmicrohttpd 1.0.11) | 256 MiB Download                           | **3,750 MiB/s**  | 3,281 MiB/s  | **+14%**  |
| **Linux**                                           | 256 MiB Upload                             | **2,929 MiB/s**  | 2,561 MiB/s  | **+14%**  |
| **Linux**                                           | 64 MiB Chunked Upload                      | **2,189 MiB/s**  | 1,791 MiB/s  | **+22%**  |
| **Linux**                                           | Concurrent API + 256 MiB                   | **216.9k req/s** | 181.7k req/s | **+19%**  |
| **Linux**                                           | 32-Client Keep-Alive (p99 0.35 vs 0.43 ms) | **325.6k req/s** | 277.7k req/s | **+17%**  |
| **Linux**                                           | 256 MiB Peak RAM                           | **2.62 MiB**     | 6.14 MiB     | **-57%**  |
| **Linux**                                           | Stripped Binary                            | **26.4 KiB**     | 260.2 KiB    | **-90%**  |

## CLI & AI Agents

macOS, Windows, and Linux ship a clean `tailremote` CLI with plain-text output for humans and AI agents (see [SKILL.md](https://github.com/LewisOrton/tailremote/blob/main/SKILL.md)):

```shell
tailremote start                                           # Start host silently & print URL (Linux: tailremote up)
tailremote status                                          # URL, displays, permissions, active sessions & peers
tailremote wake <peer|mac>                                 # Wake a sleeping peer over LAN or Tailnet relay (macOS / Windows)
tailremote display add --width 1920 --height 1080 --hidpi  # Create a 2x HiDPI virtual display (macOS)
tailremote stop                                            # Stop host (Linux: systemctl --user stop tailremote-host.service)
```

**Build from source & development**

```shell
# macOS (Swift 5.10+ / Xcode Command Line Tools)
./macos/install.sh
open ~/Applications/TailRemote.app

# Windows (CMake 3.24+ / Visual Studio 2022 Build Tools)
.\windows\build.ps1 -Architecture x64

# Linux (CMake + Ninja + Wayland + PipeWire + OpenSSL)
cmake -S linux -B linux/build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build linux/build
```

See **[docs/DEVELOPMENT.md](https://github.com/LewisOrton/tailremote/blob/main/docs/DEVELOPMENT.md)** for Apple notarization (`macos/release.sh`), benchmark harness, and E2E test instructions.

## Philosophy

TailRemote is an **opinionated, open-source** (not open-contribution) project maintained clean-room, so external pull requests and suggested code patches or implementations are not needed or accepted (PRs are closed automatically). What genuinely helps is opening an [Issue](https://github.com/LewisOrton/tailremote/issues) with clear bug reports and reproduction steps, test cases, real-world diagnostics (including `tailremote status`), or feature and design directions.

## Star History

![TailRemote GitHub Star History chart](https://camo.githubusercontent.com/7fccbef4afc5571a5546432a6e77ff5175e17674ca47a8df628572fdf9c569af/68747470733a2f2f7461696c72656d6f74652e636f6d2f6170692f73746172732e7376673f7468656d653d6461726b)

## Support

If TailRemote replaced a paid remote desktop subscription or saved you a headache, consider supporting ongoing development:

[![Buy Me a Coffee](https://camo.githubusercontent.com/2f93290d44bb8d9b9c3f29bc8e668cff9f7855e6b4f2baff5c355b24b908c0ee/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4275792532304d6525323061253230436f666665652d537570706f72742532305461696c52656d6f74652d4646444430303f7374796c653d666f722d7468652d6261646765266c6f676f3d6275792d6d652d612d636f66666565266c6f676f436f6c6f723d303030303030)](https://buymeacoffee.com/lewisorton)

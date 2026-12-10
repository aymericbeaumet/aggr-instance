---
title: Olo – A whole desktop for Linux, in the spirit of BeOS
link: https://olo-desktop.com/
source: hnrss-org
published: 2026-12-09T21:29:44Z
updated: 2026-12-09T21:29:44Z
first_seen: 2026-12-10T08:11:58.140291815Z
authors:
- akka47
content: extracted
html: 2026-12-09-olo-a-whole-desktop-for-linux-in-the-spirit-of-beos.html
remote_preview:
  url: https://olo-desktop.com/assets/img/desktop-1280.webp
---

## Yellow tabs, a Deskbar, and a menu bar in every window.

Olo builds on BeOS's windowing model with built-in tools for coding agents and remote hosts, seven tiling layouts, five looks, and in-place upgrades that keep every window open.

![Olo's desktop: coding agents and child lanes, Tracker showing a picture, Calendar's month, and Deskbar at the top right](https://olo-desktop.com/assets/img/desktop-2560.webp) ![Olo's desktop in dark mode: coding agents and child lanes, Tracker showing a picture, Calendar's month, and Deskbar at the top right](https://olo-desktop.com/assets/img/desktop-dark-2560.webp) [^1] [^2] [^5] [^4] [^6] [^3]

The whole desktop, at half its size. The whole desktop, small. Every other screenshot on this page renders at 1:1 native pixels.

![The command palette answering “term”: a window, an app, a Preferences panel and settings inside it](https://olo-desktop.com/assets/img/palette-1to1-2x.webp) ![The command palette in dark mode answering “term”](https://olo-desktop.com/assets/img/palette-dark-1to1-2x.webp)

**The command palette (⌘Space).** Search apps, the active window's menu commands, individual settings, open windows, Agent Armada lanes, passwords, calendar events, and calculations, ranked by a small model trained locally on your choices.

**Seven tiling layouts** per workspace, or floating windows like BeOS. Every Olo app adapts down to a half, third, or quarter of the screen.

![Tracker: the Pictures folder as icons, in a window grouped with Home under one tab bar](https://olo-desktop.com/assets/img/tracker-1to1-2x.webp) ![Tracker in dark mode: the Pictures folder as icons](https://olo-desktop.com/assets/img/tracker-dark-1to1-2x.webp)

**Tracker** previews images, PDFs, video, documents, spreadsheets, and archives in-process with Quick Look. Windows group under shared tabs, and each folder remembers its own view.

Two readers

Everything you can see,\
 an agent can read.
---

Every Olo window has a tree of named controls and their screen coordinates. Agents inspect and drive them by name via the CLI on a screen of their own, without touching your pointer or guessing from pixels.

![DeskCalc on an Agent Screen, its field showing 8.33333333333333](https://olo-desktop.com/assets/img/deskcalc-552.webp) ![DeskCalc on an Agent Screen in dark mode, its field showing 8.33333333333333](https://olo-desktop.com/assets/img/deskcalc-dark-552.webp)

**1000 ÷ 120 = 8.3 ms,** Olo's frame budget at 120 Hz. Point at a line of the tree or a calculator key to highlight its match. Tap “What It Reads” to see the boxes the tree names. Turn on **Agent view** in Deskbar to inspect this page the same way.

```
$ olo-screen tree agent
window 1 "DeskCalc" (olo.deskcalc) focused
  Window "DeskCalc" at 53,66 266x238
    Button "7" at 69,134 42x34
    Button "8" at 117,134 42x34
    Button "9" at 165,134 42x34
    Button "(" at 213,134 42x34
    Button ")" at 261,134 42x34
    Button "4" at 69,174 42x34
    Button "5" at 117,174 42x34
    Button "6" at 165,174 42x34
    Button "×" at 213,174 42x34
    Button "÷" at 261,174 42x34
    Button "1" at 69,214 42x34
    Button "2" at 117,214 42x34
    Button "3" at 165,214 42x34
    Button "+" at 213,214 42x34
    Button "−" at 261,214 42x34
    Button "0" at 69,254 42x34
    Button "." at 117,254 42x34
    Button "⌫" at 165,254 42x34
    Button "=" at 213,254 42x34
    Button "C" at 261,254 42x34
    TextInput "Expression" value="1000/120" at 75,82 222x36 focused
$ olo-screen click agent --role Button --name "="
$ olo-screen tree agent --role TextInput
    TextInput "Expression" value="8.33333333333333" at 75,82 222x36
```

### Read as structure

The tree covers Olo's widgets, web page text and fields, and GTK and Qt windows. Every CLI action returns the updated screen state, so agents don't act on stale UI.

### Never in your way

An agent works on a screen of its own, so nothing it does moves your pointer or takes your keyboard. Every action is kept in the screen's history, to scrub back through or export as a video.

### Remote hosts too

Remote agents can run software-rendered screens without a GPU or root access. Idle screens use near-zero CPU and stop when the agent's tab closes.

Agents

## Built for coding agents and the machines they run on.

Run Claude Code, Codex, Antigravity, and Pi locally or on remote Linux hosts, with persistent agent trees, verified resume, shared project vaults, pooled quotas, and headless Agent Screens. Available in Olo Desktop or as a standalone Linux Wayland AppImage.

![Olo Agent Armada: a tree of agents with their status marks, and beside it the Status Board’s Fleet view, seen from above: each agent a ship with what it is doing under its name, and the one that needs you in an amber ring](https://olo-desktop.com/assets/img/agent-armada-1to1-2x.webp) ![Olo Agent Armada in dark mode: a tree of agents beside the Status Board’s Fleet view](https://olo-desktop.com/assets/img/agent-armada-dark-1to1-2x.webp)

### Olo Agent Armada

Run persistent multi-user trees of Claude Code, Codex, Antigravity, and Pi on local or remote Linux hosts over post-quantum CNSA 2.0 QUIC. Every resume verifies the live conversation ID before sending a prompt, and `/fork` opens read-only until you click Adopt Tree.

```
$ oa tree up website --stagger-ms 2000
$ oa watch website --role lead
$ oa pool status
$ oa screen start qa-desktop --assign qa
```

Read [more about Olo Agent Armada](https://olo-desktop.com/armada/), or download the standalone Linux Wayland [AppImage](https://github.com/benmyles/olo/releases/latest/download/Olo-Agent-Armada-x86_64.AppImage).

![Agent Screens: an agent's own desktop shown live, with its history, and Take Control](https://olo-desktop.com/assets/img/screens-1to1-2x.webp) ![Agent Screens in dark mode: an agent's own desktop shown live](https://olo-desktop.com/assets/img/screens-dark-1to1-2x.webp)

### Agent Screens

Give each agent a 120 Hz desktop with its own session bus and Chrome profile. Watch it live, scrub through recorded history, export an MP4, or press ⌘K to take over input and hand it back when you're done.

```
$ olo-screen start
$ olo-screen run agent olo-styled-edit
$ olo-screen click agent --name Save
```

![Token Pool's accounts: Claude and ChatGPT subscriptions, each with its five-hour and weekly quota](https://olo-desktop.com/assets/img/pool-1to1-2x.webp) ![Token Pool in dark mode: subscriptions and their quotas](https://olo-desktop.com/assets/img/pool-dark-1to1-2x.webp)

### Token Pool

Pool your Claude and ChatGPT subscriptions across Claude Code and Codex. Token Pool spends whichever quota expires soonest while respecting per-model limits, and each remote host keeps its own pool running even when your desktop is off.

Pin its quota bars, or a heatmap of every account, in Deskbar.

### Terminal

Shells survive reloads and upgrades. Group tabs by repository and Git worktree, see pull request checks on each tab, and toggle Keep It Going or Auto Approve per agent.

### A Project’s Vault & op://

Add project passwords and SSH keys manually or import them from Olo Passwords or 1Password. Any agent in the project can authenticate SSH and Git with those keys and type passwords directly into headless Agent Screens without exposing them in transcripts.

### Integrations

Manage Google, Fastmail, CalDAV, GitHub, and Telegram accounts in one place. When you add a Google account, Claude Code sets up the Google Cloud app for you on an Agent Screen you can watch.

Measured

## No wasted work at rest.

Olo avoids background polling and skips drawing frames when nothing has changed. Performance work is measured on release builds and recorded in the commit log:

1. 4 to 10 0

   **Idle Calendar frames per 10 s.** Dropped to 0 frames, 0.0% CPU, and 0 wakeups/s across month, week, and agenda views; stepping through months takes 0.71 ms per frame (against an 8.3 ms budget at 120 Hz).

   [a5e17ca28](https://github.com/benmyles/olo/commit/a5e17ca28) 18 Nov

2. 1.9% 0.1%

   **Idle Agent Screen CPU.** Wakeups fell from 90/s to 8/s, with 37–42 ms from click to first new frame.

   [281482885](https://github.com/benmyles/olo/commit/281482885) 20 Nov

3. 200 0

   **Unchanged chart redraws per 10 s.** Identical charts skip redrawing and cut CPU usage from 8.60% to 0.90%.

   [6069d2d5f](https://github.com/benmyles/olo/commit/6069d2d5f) 21 Nov

4. 244 44 MiB

   **GPU memory for a full-screen 5K window.** After 30 s unfocused, buffers shrink to 44 MiB and restore in 1.4–3.1 ms when you switch back.

   [965bdefd3](https://github.com/benmyles/olo/commit/965bdefd3) 17 Nov

5. 3.9% \~0

   **Idle command palette CPU (36,873 watched folders).** Adding or removing a folder updates only the affected entry.

   [7c02d4d12](https://github.com/benmyles/olo/commit/7c02d4d12) 14 Nov

Every number is measured against hardware budgets (8.3 ms per frame at 120 Hz, idle and active CPU, and input-to-pixel latency) rather than compared against other toolkits.

Apps

Twenty-four native apps,\
 all on one kit.
---

Bluetooth phone profiles, SSH, Telegram's protocol, CalDAV, PDFs, OCR, video, and archives all run in-process in Rust, so every app shares the same controls, shortcuts, and themes.

24 items Point at an app to read what it does; open it for more, and a picture. Tap an app to read what it does.

Also includes 29 **Preferences** panels (every setting searchable from the command palette) and **Notifications** with an inbox and snooze. Google Chrome and Slack run natively on Wayland, and GTK, Qt, and Electron apps follow Olo's colour scheme.

Looks

Five classic looks,\
 twenty‑three colour schemes.
---

Each look brings its own window frames, icons and wallpaper; each scheme recolours them, in light, dark and night. Everything renders pixel-exact at 1×, 1.25×, 1.5×, 1.75×, and 2× without bitmap resampling.

**Classic** glossy, bright and friendly **Platinum** black outlines, lilac greys **BeOS** R5's 8-bit colours **AmigaOS** a screen's sixteen pens **Aqua** shinier and bluer **Flat** plain faces, for any look

- Folder
- Home
- Disk
- Trash
- Terminal
- Tracker
- StyledEdit
- Mail
- Music
- Pictures
- Calendar
- DeskCalc
- Preferences
- Network
- Printer
- Olo Agent Armada

**Classic.** After BeOS: glossy, bright and friendly.

Try Olo's three appearance modes in Deskbar: Light, Dark, and Night (which warms the screen like Olo's night light).

Install

## Try it beside GNOME. Going back costs nothing.

On a stock Fedora 44 or 45 Workstation, download the Installer from the latest release and run it. It asks for your password once; you choose Olo or GNOME each time you log in.

[Download the Installer](https://github.com/benmyles/olo/releases/latest/download/olo-installer-x86_64)

The latest release, for x86\_64. Then make it executable and run it, or do both in a terminal:

```
$ curl -LO \
    https://github.com/benmyles/olo/releases/latest/download/olo-installer-x86_64
$ chmod +x olo-installer-x86_64 && ./olo-installer-x86_64
```

1. **Agree, then Begin.** The full-screen Installer (inspired by BeOS) installs Fedora dependencies, downloads and verifies Olo, and puts it in your home folder.
2. **Log out, choose Olo.** If you like, it also installs Olo's own login screen and boot splash. GNOME stays installed and untouched.
3. **Upgrade from the tray.** Deskbar checks for new releases and offers an Upgrade button in the tray that installs the update and reloads the desktop in place.

Or run Olo Agent Armada standalone on any Linux Wayland desktop

No Olo Desktop required. Download the standalone Linux Wayland AppImage, plus the Linux host daemon (`olo-armadad`) and `oa` CLI:

- [Linux Wayland x86\_64 AppImage](https://github.com/benmyles/olo/releases/latest/download/Olo-Agent-Armada-x86_64.AppImage) (`Olo-Agent-Armada-x86_64.AppImage`)
- [Linux Host Daemon (`olo-armadad`)](https://github.com/benmyles/olo/releases/latest/download/olo-armadad-linux-x86_64) & [`oa` CLI](https://github.com/benmyles/olo/releases/latest/download/oa-linux-x86_64) (arm64 hosts: [daemon](https://github.com/benmyles/olo/releases/latest/download/olo-armadad-linux-aarch64), [`oa`](https://github.com/benmyles/olo/releases/latest/download/oa-linux-aarch64))

Build it from source instead

On Fedora 44 or 45, Workstation or an atomic desktop such as Silverblue, on x86\_64 or aarch64. `tools/setup.sh` installs what's missing, builds Olo into `~/.local/bin` and adds it to the login screen; run it again any time.

```
$ git clone https://github.com/benmyles/olo
$ cd olo && tools/setup.sh
```

![Olo's Installer: its licence, where to install from and onto, and Begin](https://olo-desktop.com/assets/img/installer-1to1-2x.webp)

The Installer fills the screen in BeOS's blue, as BeOS's own did.

### Olo is beta software

Olo is developed and tested mainly on a Lenovo ThinkPad P1 Gen 9 running Fedora 44 and 45. On untested hardware, expect rough edges like unmapped function keys, untuned touchpads, or missing display modes.

### Add support for your hardware

The `olo-hardware` skill lets your coding agent inspect your machine, compare it against what Olo supports, agree on a plan with you, and build and test the missing support.

```
$ claude --model claude-opus-5-5 --effort xhigh   # then: /olo-hardware
```

[^1]: **The tab.** Every window puts its title on a top-left tab, highlighted yellow when active. Fan Out (⌃⌘/) lines all tabs up side by side so none stay hidden.

[^2]: **A menu bar in every window.** Like BeOS, each window keeps its own menus right above its content.

[^3]: **The desktop.** Managed by Tracker, showing your disks, Home folder, and desktop files.

[^4]: **Deskbar.** The Olo menu, the clock with your next events, the tray, live meters, and this workspace's windows.

[^5]: **Olo Agent Armada.** Persistent multi-agent fleets (Claude Code, Codex, Antigravity and Pi), verified resume, a shared Vault and remote hosts.

[^6]: **Tracker.** Spatial folders, Quick Look for images, PDFs, video, and archives, and built-in archive browsing.

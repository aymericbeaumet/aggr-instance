---
title: 'RScode: A VSCode Clone in Rust'
link: https://github.com/rokartur/rscode
source: hnrss-org
published: 2026-12-13T04:45:00Z
updated: 2026-12-13T04:45:00Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- AbuAssar
content: extracted
html: 2026-12-13-rscode-a-vscode-clone-in-rust.html
remote_preview:
  url: https://repository-images.githubusercontent.com/1471593203/4164794c-08aa-4f51-a705-8ea384fd4f13
  alt: Visual Studio Code, rebuilt in Rust. Contribute to rokartur/rscode development by creating an account on GitHub.
---

[![](https://github.com/rokartur/rscode/raw/main/port/assets/icon.png)](https://github.com/rokartur/rscode/blob/main/port/assets/icon.png)

Visual Studio Code, rebuilt in Rust

[**Download**](https://github.com/rokartur/rscode/releases/latest)  ·  [Benchmark](https://github.com/rokartur/rscode#benchmark)  ·  [Coverage](https://github.com/rokartur/rscode#coverage)  ·  [Translation](https://github.com/rokartur/rscode#translation)  ·  [Build](https://github.com/rokartur/rscode#build)

[![RSCode with the VS Code source open, dark theme](https://github.com/rokartur/rscode/raw/main/port/assets/screenshot.png)](https://github.com/rokartur/rscode/blob/main/port/assets/screenshot.png)

VS Code 1.150.0 rebuilt as a native app in Rust on [GPUI](https://www.gpui.rs). The workbench, editor and services are Rust; extensions run unchanged in VS Code's own extension host, on Bun. Same look, keyboard, mouse, settings and extension API, checked part by part against the upstream source. Not a fork: this repository holds the port only, and VS Code is a plain checkout of its release tag that the build reads and never edits.

Extensions come from Open VSX, and more VS Code galleries can be added as stores.

Builds for macOS, Linux and Windows.

## Benchmark

Opening the VS Code 1.148.0 source (21,627 files) with warm caches, median of 5 runs:

|                                           | RSCode              | VS Code 1.150.0 | Zed 1.32.0      |
| ----------------------------------------- | ------------------- | --------------- | --------------- |
| Window with the folder                    | **0.83 s**          | 1.10 s          | 1.07 s          |
| Ready (CPU settled)                       | **1.9 s**           | 12.6 s          | 2.7 s           |
| Peak memory (footprint, all processes)    | **199 MiB**         | 1153 MiB        | 326 MiB         |
| Peak memory (RSS, all processes)          | **339 MiB**         | 1956 MiB        | 564 MiB         |
| Memory at 90 s (footprint, all processes) | **176 MiB**         | 747 MiB         | 185 MiB         |
| CPU time until ready                      | **1.3 s**           | 10.0 s          | 3.2 s           |
| Idle CPU, 60 to 90 s after launch         | **0.0 %** of a core | 0.3 % of a core | 0.4 % of a core |
| Quit                                      | **0.14 s**          | 0.98 s          | 0.35 s          |

Release builds of all three with default settings, the same built-in extensions in RSCode and VS Code, AI features off in VS Code and Zed (RSCode leaves them out), on a Mac Studio (M1 Max, 32 GB, macOS 27), RSCode from `main`, VS Code and Zed their newest releases on 2026-12-11. All are measured from outside the same way: [`port/tools/bench`](https://github.com/rokartur/rscode/blob/main/port/tools/bench) runs it, and [port/results/benchmark.md](https://github.com/rokartur/rscode/blob/main/port/results/benchmark.md) has the method, the raw samples and the command. The machine ran other jobs (1-minute load 9 to 24), so the times are slower than on a quiet machine, for all three alike.

## Coverage

**633 of 633 items done (100%).** 442 of the 442 parts of VS Code 1.150.0 the port covers match upstream 1:1. 156 more parts are left out on purpose. A part is one upstream folder: a feature, a service or a built-in extension; a work item is one row of a milestone's work (Linux, Windows, the uplift). Both are counted from the port's ledger, [port/ledger.md](https://github.com/rokartur/rscode/blob/main/port/ledger.md) and [port/ledger/](https://github.com/rokartur/rscode/blob/main/port/ledger).

```
%%{init: {"theme": "base", "themeVariables": {"pie1": "#2da44e", "pie2": "#d4a72c", "pie3": "#cf222e", "pie4": "#8c959f", "pieStrokeColor": "#ffffff", "pieOuterStrokeColor": "#ffffff", "pieSectionTextColor": "#ffffff", "pieLegendTextColor": "#8c959f", "pieTitleTextColor": "#8c959f"}}}%%
pie showData
    "Matches VS Code 1:1" : 442
    "Works, with open gaps" : 0
    "Work items still open" : 0
    "Left out on purpose" : 156
```

 Loading

By area

| What                                                                        | Matches 1:1 | With gaps | Left out | Done                        |
| --------------------------------------------------------------------------- | ----------- | --------- | -------- | --------------------------- |
| Platform services: files, configuration, keybindings, windows, updates      | 69          | 0         | 43       | `████████████████████` 100% |
| Workbench features: debug, Git, terminal, search, settings, extensions view | 73          | 0         | 34       | `████████████████████` 100% |
| Workbench services: editors, views, layout, themes, storage                 | 67          | 0         | 30       | `████████████████████` 100% |
| Built-in extensions: languages, themes, Git, Markdown, npm                  | 90          | 0         | 6        | `████████████████████` 100% |
| Extension API: the calls extensions make into the editor                    | 59          | 0         | 31       | `████████████████████` 100% |
| Editor features: find, folding, suggest, hover, multi-cursor                | 57          | 0         | 3        | `████████████████████` 100% |
| Window parts: title bar, activity bar, side bar, panel, status bar          | 12          | 0         | 2        | `████████████████████` 100% |
| Extension host: runs unmodified VS Code extensions                          | 7           | 0         | 0        | `████████████████████` 100% |
| Base library                                                                | 0           | 0         | 5        | all left out                |
| Whole-app checks: look, memory, no telemetry, Open VSX gallery              | 5           | 0         | 0        | `████████████████████` 100% |
| Text editor core: model, view, cursor                                       | 2           | 0         | 2        | `████████████████████` 100% |
| Port-only features: settings import from VS Code                            | 1           | 0         | 0        | `████████████████████` 100% |
| **All**                                                                     | **442**     | **0**     | **156**  | `████████████████████` 100% |

"Matches 1:1" means upstream's tests or a named check against VS Code pass. No part works with open gaps.

| Milestone work | Done | Open | Progress                    |
| -------------- | ---- | ---- | --------------------------- |
| M23 Linux      | 29   | 0    | `████████████████████` 100% |
| M24 Windows    | 36   | 0    | `████████████████████` 100% |
| M21 uplift     | 54   | 0    | `████████████████████` 100% |
| M29 uplift     | 72   | 0    | `████████████████████` 100% |

Left out on purpose: AI features, Microsoft services, telemetry, remote and tunnels, by decision ([port/notes.md](https://github.com/rokartur/rscode/blob/main/port/notes.md)), and upstream's test infrastructure and the Electron process, IPC and DOM layers the native app replaces.

## Translation

**1534 of 3162 UI strings of the port go through the display language (48%).** The port takes its translations from the language packs of the 13 languages VS Code 1.150.0 ships, the latest on Open VSX. The rest of the UI shows English in every language. A UI string is a string the port shows that equals one of upstream's `localize` messages.

| Language                   | Pack    | Translated                 |
| -------------------------- | ------- | -------------------------- |
| 中文(繁體) (zh-tw)             | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| 中文(简体) (zh-cn)             | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| 日本語 (ja)                   | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| 한국어 (ko)                   | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| Deutsch (de)               | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| français (fr)              | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| español (es)               | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| русский (ru)               | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| italiano (it)              | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| português (Brasil) (pt-br) | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| Türkçe (tr)                | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| čeština (cs)               | 1.148.0 | `█████████░░░░░░░░░░░` 47% |
| polski (pl)                | 1.148.0 | `█████████░░░░░░░░░░░` 47% |

## Cost

The port was written by AI agents in 1,997 sessions, coordinators and their subagents, from 2026-11-23 to 2026-12-11: 145,096 model calls, 18.7 billion tokens.

| Model             | Calls       | Input    | Cache read   | Cache write | Output     | Cost        |
| ----------------- | ----------- | -------- | ------------ | ----------- | ---------- | ----------- |
| Claude Opus 5.5   | 135,350     | 0.27 M   | 17,009 M     | 1,034 M     | 68.6 M     | $10,055     |
| Claude Mythos 5.2 | 2,159       | 0.0046 M | 192.4 M      | 14.4 M      | 2.4 M      | $310        |
| Claude Fable 5.2  | 227         | 0.0005 M | 49.7 M       | 2.4 M       | 0.2 M      | $42         |
| Claude Haiku 5.5  | 5,793       | 89.0 M   | 48.7 M       | 14.9 M      | 10.1 M     | $25         |
| GPT-6 Luna        | 1,567       | 5.4 M    | 126.1 M      | 0           | 0.7 M      | $2          |
| **All**           | **145,096** | **95 M** | **17,426 M** | **1,066 M** | **81.8 M** | **$10,434** |

Counted from the agent session logs, each call once; cost at OpenRouter list prices per token type, long-prompt tiers and 1-hour cache writes included. Prompt caching does most of the saving: the 17.4 billion cache-read tokens cost $3,452, at full input price they would cost $70,000.

## Download

[Releases](https://github.com/rokartur/rscode/releases):

- macOS: `darwin-arm64` for Apple silicon, `darwin-x64` for Intel. Signed, notarized, updates itself.
- Linux: `linux-x64` and `linux-arm64` archives (`.tar.gz`) and AppImages (`.AppImage`), glibc 2.39 or newer: Ubuntu 24.04, Debian 13, with WebKitGTK 4.1, GTK 3 and OpenSSL 3 installed (Ubuntu, Debian: `sudo apt install libwebkit2gtk-4.1-0 libgtk-3-0t64 libssl3t64`; Fedora: `sudo dnf install webkit2gtk4.1 gtk3 'libssl.so.3()(64bit)'`). A preview: webviews in X11 sessions only (WebKitGTK 4.1), no self-update, the rest in the "M23 Linux" rows of [port/ledger.md](https://github.com/rokartur/rscode/blob/main/port/ledger.md).
- Windows: `win32-x64` and `win32-arm64` user setups (`RSCodeUserSetup-<arch>-<version>.exe`) and zips. Unsigned, so SmartScreen warns on the first run. The user setup adds `rscode` to PATH and updates itself; the zip links to the download.
- Nix: [flake.nix](https://github.com/rokartur/rscode/blob/main/flake.nix) packages the Linux archives and moves to each release once that release builds ([update-flake.yml](https://github.com/rokartur/rscode/blob/main/.github/workflows/update-flake.yml)). Run it with `nix run github:rokartur/rscode`, or install `packages.<system>.default` from a NixOS or Home Manager configuration.

## Build

Rust (stable) with [cargo-gc](https://cargo-gc.leostera.dev) 0.2.0, [Bun](https://bun.sh) 1.4.5, Node.js 24 and [Zig](https://ziglang.org) 0.17 (it builds the terminal's libghostty-vt):

```shell
git clone --branch 1.150.0 --depth 1 https://github.com/microsoft/vscode upstream
(cd upstream && npx -y pnpm@12.16.0 install && npx -y pnpm@12.16.0 run compile)
cargo install cargo-gc --version 0.2.0 --locked
bun port/tools/build-exthost
(cd native && cargo gc build --release -p app)
native/target/release/rscode
```

[CI](https://github.com/rokartur/rscode/blob/main/.github/workflows/ci.yml) runs the ledger, README coverage and license checks, and `cargo test --workspace` on macOS arm64 and Linux x64 and arm64, on every push to main and pull request. Windows runs by hand in [windows.yml](https://github.com/rokartur/rscode/blob/main/.github/workflows/windows.yml) while it is paused.

`port/tools/package-app` (macOS) and `port/tools/package-linux` make the release app. How the work is tracked and checked: [CONTRIBUTING.md](https://github.com/rokartur/rscode/blob/main/CONTRIBUTING.md). Security issues: [SECURITY.md](https://github.com/rokartur/rscode/blob/main/SECURITY.md). Community rules: [CODE\_OF\_CONDUCT.md](https://github.com/rokartur/rscode/blob/main/CODE_OF_CONDUCT.md).

## License

[Apache-2.0](https://github.com/rokartur/rscode/blob/main/LICENSE.txt): the port by Artur Rok, derived from VS Code by Microsoft, whose MIT notice [NOTICE.txt](https://github.com/rokartur/rscode/blob/main/NOTICE.txt) keeps. Third-party notices: VS Code's `ThirdPartyNotices.txt` in `upstream/`, which the packaged app ships with the licenses of the packages it adds.

Not affiliated with Microsoft. Visual Studio Code is a trademark of Microsoft.

Unmerged paths: README.md, native/crates/app/src/workbench/scm\_view/tests.rs. Read the resolving-merge-conflicts skill and follow it to the end.

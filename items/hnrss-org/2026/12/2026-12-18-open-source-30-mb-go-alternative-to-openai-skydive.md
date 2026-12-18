---
title: Open-source ~30 MB Go alternative to OpenAI Skydive
link: https://github.com/web-casa/divemakeup
source: hnrss-org
published: 2026-12-18T05:30:04Z
updated: 2026-12-18T05:30:04Z
first_seen: 2026-12-18T14:54:43.681516705Z
authors:
- bigwhite
content: extracted
html: 2026-12-18-open-source-30-mb-go-alternative-to-openai-skydive.html
remote_preview:
  url: https://repository-images.githubusercontent.com/1500150563/21c6120e-1a23-463b-9e92-79cdfab78f07
  alt: Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows &amp; Linux — real-time voice, click-through screen annotation, read-only by default, BYOK (Qwen, Gemini Live, OpenAI, Oll...
---

**English** · [简体中文](https://github.com/web-casa/divemakeup/blob/main/README.zh-CN.md)

[![Dive Makeup — Open-source cross-platform Skydive alternative, real-time visual desktop tutor and controllable AI Computer Use companion in 100% Go and MyGo Native GPU](https://github.com/web-casa/divemakeup/raw/main/docs/assets/readme/en/hero.svg)](https://github.com/web-casa/divemakeup/blob/main/docs/assets/readme/en/hero.svg)

**Open-source, cross-platform Skydive alternative** — a 100% Go + MyGo Native GPU real-time visual desktop tutor & controllable AI Computer Use companion for macOS 14+, Windows 10/11, and Linux (Wayland & X11).

[![Website dive.makeup](https://camo.githubusercontent.com/c0d3634103a7fe10e5b48f425138c01ab33268069578f4e61db2175f3a1ec0e2/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f576562736974652d646976652e6d616b6575702d3235363345423f7374796c653d666c6174266c6162656c436f6c6f723d453846334646)](https://dive.makeup) [![Latest Release](https://camo.githubusercontent.com/b5b031748f1bb63e38591eca511976c29bb8a95ff16e6d6c3339a60576d7f815/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f762f72656c656173652f7765622d636173612f646976656d616b6575703f7374796c653d666c6174266c6162656c3d52656c65617365266c6162656c436f6c6f723d45384633464626636f6c6f723d323536334542)](https://github.com/web-casa/divemakeup/releases) [![CI Status](https://camo.githubusercontent.com/c87375fdedd4f62220b60adc38b0b7d6f8c960e9e7e820a85b16799e5ab88cbf/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f616374696f6e732f776f726b666c6f772f7374617475732f7765622d636173612f646976656d616b6575702f63692e796d6c3f6272616e63683d6d61696e267374796c653d666c6174266c6162656c3d4349266c6162656c436f6c6f723d45384633464626636f6c6f723d303539363639)](https://github.com/web-casa/divemakeup/actions/workflows/ci.yml) [![Go 1.27.5 CGO=0](https://camo.githubusercontent.com/6fc82dd85133cb4dba280b9a54911dfa7d54c7773fe6f7f773b4ec560ae35bc1/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f476f2d312e32372e3525323025433225423725323043474f253344302d3032383443373f7374796c653d666c6174266c6162656c436f6c6f723d453846334646)](https://github.com/web-casa/divemakeup/blob/main/go.mod) [![M1 Read-Only Default](https://camo.githubusercontent.com/bbd99bc74c4a24de81e26a46e65064f6f82bceebe030e6d71c46430c73004888/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f44656661756c742532304d6f64652d4d31253230526561642d2d4f6e6c792d3035393636393f7374796c653d666c6174266c6162656c436f6c6f723d454346444635)](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0002-m1-readonly-boundaries.md) [![Apache-2.0 License](https://camo.githubusercontent.com/a0bf011d0478773243c0b19e6ed49f26de3b79ecefd33a2246873c91e8df626d/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c6963656e73652d4170616368652d2d322e302d3446343645353f7374796c653d666c6174266c6162656c436f6c6f723d454546324646)](https://github.com/web-casa/divemakeup/blob/main/LICENSE)

[Skydive Alternative](https://github.com/web-casa/divemakeup#looking-for-an-open-source-skydive-alternative) · [Screenshots](https://github.com/web-casa/divemakeup#product-screenshots) · [What's New in v0.4.2](https://github.com/web-casa/divemakeup#whats-new-in-v042) · [Downloads](https://github.com/web-casa/divemakeup#downloads--platform-support) · [Quick Start](https://github.com/web-casa/divemakeup#quick-start) · [Architecture](https://github.com/web-casa/divemakeup#architecture--isolation) · [QA & Verification](https://github.com/web-casa/divemakeup#qa-fuzzing--real-os-e2e) · [Compliance](https://github.com/web-casa/divemakeup#design-records--compliance)

* * *

If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need **Windows 10/11 & Linux support**, **macOS 14+ compatibility**, **open-source auditability**, or **bring-your-own models (BYOK) & local `$0` tutoring**, **Dive Makeup** is built cleanly from scratch for that exact role:

| Dimension               | OpenAI Skydive (Proprietary)             | Dive Makeup v0.4.2 (Open-Source Alternative)                                                                                                                                                                                                                                                                                                          |
| ----------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **OS Support**          | macOS 26+ only at launch                 | **macOS 14+ (`arm64`/`amd64`)**, **Windows 10/11 (`amd64`/`arm64`)**, **Linux Wayland & X11 (`amd64`/`arm64`)**                                                                                                                                                                                                                                       |
| **License & Runtime**   | Closed-source companion inside ChatGPT   | **100% Clean-Room Apache-2.0** pure Go + MyGo `v1.0.0-beta.14` Native GPU (~30 MB RSS, zero Electron / WebView)                                                                                                                                                                                                                                       |
| **Models & Pricing**    | Locked to ChatGPT Pro / Business Premium | **4-Tier BYOK Model Studio + Capability Catalog** — Realtime (Qwen Omni, Gemini Live, OpenAI `gpt-realtime-2.1`, Custom), L1 Decision (L0 Local / Gemini Decision 2 / Cloudflare Clef / OpenAI Decisions `gpt-6-luna` / TypeSafe Jev / Flash), L2 Grounding (`ParentTitle > Name` AX/UIA + SoM + VLM), L3 Planner + Independent STT/TTS & CLI Bridges |
| **Default Permissions** | High-privilege desktop automation        | **M1 Read-Only by Default** (zero OS write packages linked; explicit opt-in for M1.5 writes; **S01–S32** security matrix incl. `window_close` hard floor)                                                                                                                                                                                             |
| **Agent Interop**       | Closed runtime                           | **MCP 2.0 (`stdio` + loopback HTTP/SSE)** with Observe-First guard, `<15ms` preemptive stop, LIFO `ActionJournal` undo & SQLite WAL VFS                                                                                                                                                                                                               |

* * *

## Product Screenshots

Every screenshot below is captured directly from Dive Makeup `v0.4.2` running natively on macOS 14 Sonoma (2× Retina CoreText SF Pro) and Windows 11 24H2 (Direct3D 11).

**More 2× Retina Screens (Onboarding Welcome & Privacy Guardrails)**

* * *

## What's New in v0.4.2

`v0.4.2` refines the desktop experience on **MyGo `v1.0.0-beta.14`** with a redesigned **Primary / Role Routing / API Keys Vault** configuration workflow, Glacier Silk 2× Retina UI polish, and hardened safety & signing guarantees (adversarial matrix **S01–S32**):

| Pillar                                        | Capabilities Delivered in v0.4.1 – v0.4.2                                                                                                                                                                                                                                                                                                                                                  |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Glacier Silk UI & Simplified Model Studio** | Rebuilt **Models & Keys** into three focused views (**Primary** with 4 one-click profiles, **Role Routing** for L1/L2/L3 & Voice, and **API Keys Vault** backed by OS Keychain), paired with Fluent-inspired Glacier Silk surfaces and native CoreText/DirectWrite 2× typography.                                                                                                          |
| **MyGo `beta.14` & Interactive Controls**     | Native `ui.ShortcutRecorder` in **Control Center → General** with atomic register-new-then-unregister-old rebinding, OS-reserved conflict blocking & rollback, plus strictly opt-in **Check for Updates** in **About** (zero background network, SSRF-hardened official release API).                                                                                                      |
| **Realtime Capability Catalog & Harness**     | Explicit modality/function-calling capability matrix (flagging GLM video-FC limitations & verifying OpenAI `gpt-realtime-2.1` wire contracts), typed `RunPausedClarification` pauses, 3-turn unsubmitted planner refusal circuit breaker, interior-masked unchanged-screen advisory, and fail-closed `CheckpointState` resume.                                                             |
| **Defense-in-Depth Safety (S01–S32)**         | Non-bypassable **`window_close` hard floor** (`Cmd+Q` / `Ctrl+Q` / `Alt+F4` / `Cmd+W` / `Ctrl+W` / `AXCloseButton` / 8-language close phrases), single trusted-boundary hotkey canonicalization (`primary+x`, `shift+enter`), pre-dispatch bounded `<=150ms` settle `VerifyTargetPatchStable` (never revives a drift mismatch), and bounded opt-in `<=24px` gentle mouse jitter dead-zone. |
| **Whiteboard Pointer & AX Disambiguation**    | New read-only **`AnnotPointer`** cursor-dart whiteboard primitive (with password-box exclusion & epoch clearing) and privacy-redacted **`ParentTitle > Name`** AX/UIA disambiguation across macOS & Windows.                                                                                                                                                                               |
| **Open-Source Signing Transparency**          | Published formal **[Code Signing Policy](https://github.com/web-casa/divemakeup/blob/main/docs/CODE_SIGNING_POLICY.md)** prepared for SignPath Foundation free OSS Windows signing (with macOS Developer ID signing & Apple notarization live on every release).                                                                                                                          |

**v0.4.0 Foundation (5-Phase Architecture Highlights)**

- **4-Tier Model Studio & Profiles**: 4 one-click profiles (`Offline Practice`, `Local Private`, `Balanced Hybrid`, `Flagship Cloud`), L0/L1/L2/L3 + independent STT/TTS routing, opt-in CLI Subscription Bridges ([ADR-0006](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0006-cli-subscription-bridge-trust-boundary.md)), auto key-clear on `BaseURL` change.
- **Precision Perception & Grounding**: Hybrid **AX/UIA → SoM → Numbered Nav → VLM** ([ADR-0005](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0005-m15-optional-accessibility-boundaries.md)), 36-slot anti-overlap Set-of-Mark overlays, **Windows HDR SDR-White-Level LUT** calibration, and 6-clock latency telemetry.
- **Whiteboard DSL v2 & `$0` GuideMode**: 60fps progressive vector ink strokes, `bbox` feedback + incremental `erase(ids)`, `$0` local GuideMode & LocalWatcher, live barge-in steering, safe workflow templates, and LiveBar geometry dodge.
- **MCP 2.0 & Formal Linux M4**: Observe-First Guard, `<15ms` preemptive stop, loopback HTTP/SSE MCP bridge, formal Linux Wayland/wlroots (8 transforms) + X11 support, `--doctor --json`, `--bench --json`, and 6-target `CGO_ENABLED=0` CI gates.

* * *

## How It Works

[![Four-step safe visual tutoring and takeover workflow: Observe Privately, Guide Visually, Approve Writes, Takeover Anytime](https://github.com/web-casa/divemakeup/raw/main/docs/assets/readme/en/workflow.svg)](https://github.com/web-casa/divemakeup/blob/main/docs/assets/readme/en/workflow.svg)

- **Zero Self-Pollution**: Excludes its own floating LiveBar and annotation windows via native OS capture filters (`SCContentFilter` on macOS, `WDA_EXCLUDEFROMCAPTURE` on Windows, Portal/X11 exclusion on Linux) with region-mask fallback and automated self-pollution detection.
- **Privacy Hard Floors**: Automatically pauses or masks capture when password managers, OS authentication prompts, SecureInput fields, lock screens, or protected terminals take focus—plus explicit **Private Mode** locking capture to a single authorized app PID.
- **Built-In Offline Sandboxes & Replay**: Practice visual annotations with zero API key or network access across 3 built-in mock workspaces, and inspect steps on a 100% native GPU Replay timeline.

* * *

## Downloads & Platform Support

Download prebuilt installers from **[GitHub Releases](https://github.com/web-casa/divemakeup/releases)**.

| Platform                  | Architectures    | Release Packages          | Status                                                                                                                                                                                                                                                                     |
| ------------------------- | ---------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **macOS 14+**             | `arm64`, `amd64` | `.dmg`, `.app.tar.gz`     | **Full Native** — ScreenCaptureKit, CoreGraphics, AudioCapture, CGEventTap, optional AX grounding; Developer ID signing & Apple notarization enabled on releases                                                                                                           |
| **Windows 10/11**         | `amd64`, `arm64` | `.msix`, `-portable.zip`  | **Full Native** — DXGI Desktop Duplication, HDR LUT tone-mapping, `WDA` exclusion, `SendInput`, Win32 UIA grounding & low-level input hooks (unsigned until [SignPath Foundation](https://github.com/web-casa/divemakeup/blob/main/docs/CODE_SIGNING_POLICY.md) approval) |
| **Linux (Wayland & X11)** | `amd64`, `arm64` | `.deb`, `.rpm`, `.tar.gz` | **Formal M4 Support** — MyGo GTK4/Vulkan UI, XDG Desktop Portal / PipeWire + X11 capture, 8-transform wlroots geometry, `SO_PEERCRED` IPC, and MCP 2.0                                                                                                                     |

* * *

## Quick Start

### 1\. Build & Launch Locally

Requires **Go 1.27.5** (`GOTOOLCHAIN=local`). Always launch through `dive-launcher`, which orchestrates sibling binaries and defaults to read-only Tutor mode:

```shell
# Build all 7 sibling binaries
go build -o bin/ ./cmd/...

# Launch Dive Makeup (defaults to read-only M1 Tutor UI; follows OS language across 8 locales)
./bin/dive-launcher --lang en
```

### 2\. Diagnostics, Benchmarks, Zero-Network Eval & MCP Setup

```shell
# Strictly read-only health check (zero network, zero secrets printed; supports --json)
./bin/dive-launcher --doctor --json

# Run built-in local micro-benchmarks (DSL parse p95, canvas error, stall rate)
./bin/dive-launcher --bench --json

# Run deterministic offline evaluation suite (3 sandboxes + DSL parser + L0 Decision rules)
./bin/dive-launcher --eval

# Print ready-to-paste Claude Desktop / Cursor / Codex MCP stdio config JSON
./bin/dive-launcher --print-mcp-config
```

**Developer Gates, License Audit & Reproducible Local Packaging Commands**

```shell
# Full CI verification suite (Zero-MyGo gate, ADR-0002/0004/0005/0006 allowlists, AST Gates 2b–2e,
# 7 binaries x 6 targets CGO_ENABLED=0 cross-compile, unit tests, CGO_ENABLED=1 -race, go vet)
./scripts/check_gates.sh

# Audit all third-party Go module licenses (enforces permissive MIT/BSD/ISC/Apache-2.0 only)
./scripts/check_third_party_licenses.sh

# Build reproducible installers locally
VERSION=0.4.2 ARCH=arm64 ./scripts/package_macos.sh
VERSION=0.4.2 ARCH=amd64 ./scripts/package_windows.sh
VERSION=0.4.2 ARCH=amd64 ./scripts/package_linux.sh
```

* * *

## Architecture & Isolation

Dive Makeup strictly separates its MyGo GPU interface from a **Zero-MyGo pure-Go core** (`CGO_ENABLED=0` across all 6 targets: `darwin/arm64`, `darwin/amd64`, `windows/amd64`, `windows/arm64`, `linux/amd64`, `linux/arm64`). Even if the UI were ever swapped or compromised, write privileges remain fenced behind OS-verified, HMAC-authenticated IPC and an isolated approval process.

[![Dive Makeup multi-process defense-in-depth isolation architecture across dive-launcher, read-only dive UI, M1.5 SafetyBroker plane, and M2/M3 harness](https://github.com/web-casa/divemakeup/raw/main/docs/assets/readme/en/architecture.svg)](https://github.com/web-casa/divemakeup/blob/main/docs/assets/readme/en/architecture.svg)

| Binary                | Responsibility                                                                                                                                 | Hard Isolation Gate                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `cmd/dive-launcher`   | Unified `.app` / MSIX / Linux entry point, mode orchestrator, `--mcp-stdio`, `--print-mcp-config`, `--doctor`, `--bench`, `--eval`             | Zero-MyGo (Gate 1), zero Broker/Executor/Store/SQLite (Gate 2e)                                        |
| `cmd/dive`            | Native GPU Read-Only Tutor UI, Onboarding, 4-Tier Control Center, LiveBar Mode Switch, Whiteboard Overlay, Native Replay                       | ADR-0002/0004 allowlist, AST Gates 2b–2d + `uiclient-readonly`, zero write/store/direct-IPC            |
| `cmd/dive-broker`     | Sole login-session `SafetyBroker`, OS-peer + HMAC-SHA256 AF\_UNIX IPC server, OS executor, `ActionJournal` undo, single-writer SQLite WAL      | Zero-MyGo (Gate 1), fail-closed takeover monitor & target verification, inherited stdin pipe bootstrap |
| `cmd/dive-approval`   | Minimal persistent isolated interactive approval window (read-to-bottom + 350ms armed fresh pointer gesture only; keyboard activation blocked) | Zero DSL/UI/`uiclient`/launcher/Broker/Executor/Store (Gate 3)                                         |
| `cmd/dive-supervisor` | Broker watchdog & crash-recovery `InputLedger` key/button releaser (outside Windows Job Object)                                                | Zero-MyGo (Gate 1)                                                                                     |
| `cmd/dive-runtime`    | Dual-engine proposer (Realtime Tutor + Classic OpenAI/Anthropic-compat planner with L0–L3 Decision, AX/SoM grounding & verifier)               | Zero-MyGo (Gate 1), zero Broker/Executor/Store (Gate 2e)                                               |
| `cmd/dive-mcp`        | Official Go MCP SDK (`stdio` + loopback HTTP/SSE) server with Observe-First guard and `<15ms` preemptive stop                                  | Zero-MyGo (Gate 1), zero Broker/Executor/Store (Gate 2e), stdout JSON-RPC only                         |

* * *

## QA, Fuzzing & Real-OS E2E

Dive Makeup combines Go native fuzzing, golden protocol contract fixtures (`tests/fixtures/protocol_fixtures.jsonl`), **S01–S32** adversarial security tests, deterministic visual regression manifests, and real-OS desktop verification:

```shell
# Run Go native fuzzing across 6 core packages (dsl, ipc, domain, privacy, realtime/{qwen,gemini}, store)
make fuzz FUZZ_TIME=10s

# Run micro-benchmarks (DSL parser, HMAC IPC framing, coordinate transforms, 1080p self-pollution scans)
make bench

# Run offline visual test suite with fail-closed anti-omission manifest check (78/78 expected cases)
make visual-offline
```

For real-OS desktop verification (`pywinauto` UIA + click-through + broker force-kill recovery on Windows 11, `CGWindow`/`AXUIElement` + privacy adversarial checks on macOS, Ubuntu X11/Wayland tests, and independent `@midscene/computer` black-box AI UX exploration), see **[`qa/README.md`](https://github.com/web-casa/divemakeup/blob/main/qa/README.md)**.

* * *

## Design Records & Compliance

Dive Makeup is a **100% Clean-Room** Apache-2.0 implementation with zero AGPL, GPL, unlicensed, or proprietary code or assets.

- [Glacier Ceramic & Liquid Glass Design Specification](https://github.com/web-casa/divemakeup/blob/main/docs/DESIGN.md)
- [Product Roadmap (`v0.2.5` – `v0.4.0`)](https://github.com/web-casa/divemakeup/blob/main/docs/ROADMAP.md)
- [ADR-0001: Architecture Baseline](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0001-architecture-baseline.md)
- [ADR-0002: M1 Read-Only Boundaries](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0002-m1-readonly-boundaries.md)
- [ADR-0003: M1.5 Controlled Execution & SafetyBroker](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0003-m15-controlled-execution.md)
- [ADR-0004: Unified Multi-Process Launcher & Read-Only RoleUI IPC](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0004-unified-launcher-roleui-ipc.md)
- [ADR-0005: M1.5 Optional Accessibility Grounding Boundaries](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0005-m15-optional-accessibility-boundaries.md)
- [ADR-0006: Opt-In CLI Subscription Bridge Trust Boundary](https://github.com/web-casa/divemakeup/blob/main/docs/adr/0006-cli-subscription-bridge-trust-boundary.md)
- [Clean-Room Provenance & Compliance](https://github.com/web-casa/divemakeup/blob/main/docs/CLEANROOM.md)
- [Code Signing Policy (Apple Notary & SignPath Foundation)](https://github.com/web-casa/divemakeup/blob/main/docs/CODE_SIGNING_POLICY.md)
- [Microsoft Store 7.20 Disclosure Draft](https://github.com/web-casa/divemakeup/blob/main/docs/compliance/ms-store-7.20-draft.md)
- [Apache-2.0 License](https://github.com/web-casa/divemakeup/blob/main/LICENSE)

> **Trademark & Independence Notice**: *Skydive* and *ChatGPT* are products/trademarks of OpenAI. **Dive Makeup** is an independent, clean-room Apache-2.0 open-source Skydive alternative and is not affiliated with, sponsored by, or endorsed by OpenAI.

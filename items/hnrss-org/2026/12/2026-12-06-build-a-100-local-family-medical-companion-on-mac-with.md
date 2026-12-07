---
title: Build a 100% Local Family Medical Companion on Mac with Google MedGemma 2
link: https://ashutoshai.com/showcase/guides/local-family-medical-companion
source: hnrss-org
published: 2026-12-06T21:26:22Z
updated: 2026-12-06T21:26:22Z
first_seen: 2026-12-07T07:53:39.181921699Z
authors:
- robrain
labels:
- fastapi + sqlite fts5
- google medgemma 2
- local health vault
- loinc & fhir r4
- macos seatbelt
- medical imaging
- ollama mlx bf16
- swift 5 wkwebview
content: extracted
html: 2026-12-06-build-a-100-local-family-medical-companion-on-mac-with.html
remote_preview:
  url: https://ashutoshai.com/showcase/media/guides/local-family-medical-companion/og.jpg
  alt: Local Family Medical Companion Guide | Model Showcase
---

Daily AI briefings (11:00–12:00 IST), Sunday Weekly synthesis, and new WebGPU 3D drops arrive in your inbox automatically. 1-click unsubscribe anytime.

**What this guide covers:** How to build and run KinDesk offline on a Mac, plus the real Ollama and macOS traps I hit along the way. Chapter 1 is free below; Chapters 2–7 cover setup, PDF parsing, sandboxing, the Swift wrapper, and a 12-row bug table.

## 1\. Architecture, Privacy Guarantees & Apple Silicon Hardware Sizing

Family medical records end up everywhere: password-locked blood reports sitting in email, X-rays or ECG photos buried in a camera roll, and prescriptions lost in old chat threads. Right before a 10-minute doctor visit, you end up scrambling to remember what actually changed since last year.

I did not want to upload family health records to a cloud chatbot, so I built **KinDesk**, an offline macOS app powered by **Google MedGemma 2** (`medgemma2:26b-mlx-bf16` through local Ollama). The stack is small and direct: a **FastAPI** backend with **SQLite FTS5** talking to Ollama on `127.0.0.1:11434`, a local **React 19** UI with no external requests, and a single Swift 5 `WKWebView` file compiled with `swiftc` into a Mac app under 2 MB.

Each family member gets a separate local vault (`Ashutosh`, `Sharon`, or anyone else you add). You drop in encrypted lab PDFs or scans, track biomarkers over time, run local clinical calculators, and save a 1-page printable doctor brief with Wi-Fi turned off.

> **Important:** KinDesk is a personal record-organization and appointment-prep tool, **not** an FDA-cleared medical device and **not** for clinical diagnosis. All lab normalization and trend math run in deterministic local Python/SQLite, and the output is meant to help you prepare clear notes and questions for a real doctor.

![KinDesk dark-mode Overview showing separate local family vaults, HbA1c, TSH, and Vitamin D range bars, recent reports, and pre-visit doctor questions](https://ashutoshai.com/showcase/media/guides/local-family-medical-companion/01_overview_ashutosh.webp)\
KinDesk dark-mode Overview showing separate local family vaults, HbA1c, TSH, and Vitamin D range bars, recent reports, and pre-visit doctor questions

### End-to-End 6-Stage Local Family Health Pipeline

KinDesk Architecture · 100% Offline on Mac

LAYER 01

Local React 19 UI + Swift Shell

Native Mac app under 2 MB · automatic light/dark mode · zero external CDNs

LAYER 02

Local FastAPI + SQLite Vault

Bound to 127.0.0.1 only · private file permissions · excluded from Spotlight

INGEST

Lab PDFs, Scans & FHIR R4

Unlocks encrypted PDFs in RAM · normalizes 88 lab markers & units · FHIR export

MODEL

Google MedGemma 2 (Ollama)

Runs offline on Apple Silicon · separates JSON extraction from tool-calling chat

TOOLS

4 Server-Side Local Tools

SQLite history lookup · deterministic clinical formulas · sandboxed Python math

EXPORT

1-Page Doctor Visit Brief

Always prints on clean white paper via native macOS PDF export

Built-In Privacy & Safety Guardrails

GUARD 01

Pre-Model Emergency Check

Local red-flag symptom check runs before the model sees any prompt

GUARD 02

Sandboxed Python Math

AST allowlist + macOS sandbox with no network, no file writes, and vault reads blocked

GUARD 03

Offline & Member Isolation

Zero-packet macOS network check + server-side member locking + non-diagnostic framing

### Why a 3-Layer Local Stack

1. **Frontend (Local React 19 + Vite, Zero External CDNs):**
   - Every font, icon, and stylesheet ships inside the local bundle (no Google Fonts, no analytics beacons, no third-party scripts). The UI sticks to three views (**`Overview`**, **`Reports & Scans`**, **`Ask KinDesk`**), follows macOS light/dark appearance via `light-dark()`, and always forces clean white paper when exporting the 1-Page Doctor Visit Brief.
2. **Backend (Loopback FastAPI + SQLite FTS5, `127.0.0.1` Only):**
   - Binds strictly to `127.0.0.1:<port>` with a per-session `X-KinDesk-Token` header, strict `connect-src 'self'` CSP, `0700`/`0600` vault file permissions, and a `.metadata_never_index` file so Spotlight stays out of private records.
   - Enforces family isolation server-side: none of the LLM tools accept a `member_id` parameter, and a fast local emergency keyword check runs before Ollama sees any prompt.
3. **Desktop Shell (Single-File Swift 5 `WKWebView`, `KinDesk.app`):**
   - Compiled directly with `swiftc` (no Xcode project, no 300 MB Electron bundle). It allocates a free loopback port, checks local Ollama, syncs native window appearance, wires `NSOpenPanel` and `Edit` menu shortcuts, cancels accidental `file://` drop navigations, and renders offscreen PDFs via `WKWebView.createPDF()`.

### Two Real Traps That Broke Early Prototypes

Two specific macOS and Ollama bugs cost the most debugging time while building KinDesk. Both are worth knowing before you write any code:

1. **Ollama breaks if you pass both `tools` and `format`:** Combining constrained JSON schema (`format`) with tool definitions (`tools`) in the same `/api/chat` call collides during decoding and silently drops tool calls or produces broken JSON. Split extraction calls (`format` only) from agentic chat calls (`tools` only) and enforce it in code:

```
def build_ollama_payload(model: str, messages: list[dict], *, stream: bool,
                         tools: list[dict] | None = None,
                         response_format: dict | None = None) -> dict:
    """Hard invariant: never mix Ollama `tools` and JSON `format` in one request."""
    if tools and response_format is not None:
        raise ValueError("Do not combine `tools` and `format` in a single Ollama call.")
    payload = {
        "model": model, "messages": messages, "stream": stream, "keep_alive": "30m",
        "options": {"num_ctx": 32768, "num_predict": 4096},
    }
    if tools: payload["tools"] = tools
    if response_format is not None: payload["format"] = response_format
    return payload
```

2. **Linux `RLIMIT_AS` crashes `python3` immediately on macOS:** Porting a standard Linux `resource.setrlimit(RLIMIT_AS, ...)` sandbox to Darwin causes `dyld` / `malloc` aborts on startup because macOS reserves huge virtual address space for shared libraries even when physical RAM usage is tiny. Chapter 4 replaces `RLIMIT_AS` with an AST allowlist, macOS Seatbelt (`/usr/bin/sandbox-exec` denying `network*`, `file-write*`, and vault reads), and a parent-side 50 ms `ps` RSS watchdog.

### Apple Silicon Hardware Sizing & Local MedGemma 2 Tiers

Pick the MedGemma 2 weight tier that fits inside your Mac's Unified Memory so the model stays resident (`keep_alive: "30m"`) without swap thrashing:

| Hardware Tier                               | Unified Memory                                                 | Recommended Local Model | Active Footprint (`num_ctx: 32768`)                                                                                          | Best Fit & Trade-Off |
| ------------------------------------------- | -------------------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| **`12–16 GB`** (`M1–M4`)                    | **MedGemma 2 `E4B`** (`medgemma2:e4b` 4B edge multimodal tier) | `~5–8 GB`               | Fast local lab parsing, lightweight image walkthroughs, and visit prep on base MacBook Airs without swap pressure            |                      |
| **`24–32 GB`** (`M2–M5 Pro`)                | **Ollama `medgemma2:26b`** (Q4 quantized MoE)                  | `~17–21 GB`             | Strong 26B MoE reasoning, multi-page lab extraction, step-by-step thinking traces, and tool calling on everyday pro laptops  |                      |
| **`64–128 GB`** (`M3/M4/M5 Max` or `Ultra`) | **Ollama `medgemma2:26b-mlx-bf16`** (Default in KinDesk)       | `~52–58 GB`             | Unquantized `bf16` Apple MLX precision for nuanced vision reads, dense Indian/global lab tables, and zero quantization drift |                      |

### Local Model, Clinical Standards & Provenance Stack

Every model weight is pulled directly via official upstream channels (no weights are bundled or redistributed):

| Component                                                                                         | Role in KinDesk                  | Local Engine / Runtime                                             | License / Standard |
| ------------------------------------------------------------------------------------------------- | -------------------------------- | ------------------------------------------------------------------ | ------------------ |
| Multimodal scan review (X-ray, ECG, skin photos), lab JSON extraction, and local tool-calling Q&A | Local Ollama (`127.0.0.1:11434`) | Google **HAI-DEF Terms of Use** *(non-diagnostic developer model)* |                    |
| Unlocks encrypted lab PDFs in RAM, renders pages, fixes photo orientation and `.HEIC` uploads     | Python 3.11 + native macOS       | AGPL / Commercial (`PyMuPDF`), HPND (`Pillow`), macOS System       |                    |
| Maps 88 common biomarkers to standard codes/units and exports portable FHIR bundles               | Pure Python + SQLite WAL         | LOINC / UCUM / HL7 FHIR R4 specifications                          |                    |
| Offline full-text reference lookup (KDIGO 2024, ADA, ACC/AHA, ATA, Endocrine)                     | Built-in Python `sqlite3`        | Public-domain SQLite + educational reference notes                 |                    |
| Isolated local Python math with no network, no file writes, and vault reads blocked               | Native macOS Darwin              | macOS System Facility + Python `ast`                               |                    |
| Standalone `/Applications/KinDesk.app` wrapper and native light-paper PDF Brief export            | Native `swiftc` `arm64`          | macOS System Frameworks                                            |                    |

Chapters 2 through 7 walk through the full implementation step by step: Ollama MLX setup, macOS vault hardening, zero-packet offline checks, encrypted lab PDF parsing, Seatbelt sandboxing, the 6-delegate Swift `WKWebView` wrapper, and the 12-row troubleshooting matrix.

* * *

## Inside Chapters 2–7 (Included Free With Email Unlock)

Click any chapter to unlock

1.
2.
3.
4.
5.
6.

Loading your unlocked Chapters 2–7…

6 Remaining Chapters Locked Free 1-Click Inbox Unlock · 1 Email Unlocks All Guides

## Unlock Chapters 2–7 + All Future Engineering Guides

We’ll email you a 1-click link to unlock all remaining chapters right here in your browser for 90 days, plus activate Ashutosh’s free **AI Compass daily AI news emails** (1-click unsubscribe anytime).

6 Complete Chapters Lab PDF Extraction, LOINC Normalization & FHIR R4 Export Ollama Tool Guardrails, Emergency Triage & Seatbelt Sandbox Single-File Swift WKWebView Shell & 12-Row macOS Bug Matrix

Email address Format: you@domain.com · 1-click unlock link sent instantly

Already subscribed? Enter your subscribed email address to unlock this. [Privacy Policy](https://ashutoshai.com/ai-compass/privacy/)

Continue Reading · Companion Engineering Guide

[22 Chapters \~58 min read Already Unlocked Included Free With 1 Email Unlock](https://ashutoshai.com/showcase/guides/image-to-3d-game-character)

### Image-to-3D Character, Rigging & Real-Time Motion Handbook

One unified 22-chapter engineering handbook taking a single 2D concept to a 60 fps browser-native game character: Blender 5.2+ rigging & facial blink, 234 CC0 1.0 animations, analytical Hinge IK, 13-obstacle parkour, sword combat, Verlet cloth, adaptive Web Audio, and PS5 DualSense haptics.

Read Guide

[8 Chapters \~20 min read Already Unlocked Included Free With 1 Email Unlock](https://ashutoshai.com/showcase/guides/local-ai-video-editor)

### Build Your Own Local AI Video Editor (SAM 3, v7.6 Metal 3D Studio, MLX & V4 4K60)

Architecture, color-science physics, clean code skeletons, and coding-agent prompts to build your own 100% local Apple Silicon AI video studio: v6.2 Fast/Fine matting, Fused Metal GPU 3D Studio (52-88 fps) with v7.6 hairline-safe universal color & Hybrid Alive Gimbal, Apple MLX fp32 eye contact, ScreenCaptureKit 4K60 capture, V4 Visual-First 2-Critic direction, and an MPS GPU dual 4K60 engine.

Read Guide

[6 Chapters \~20 min read Already Unlocked Included Free With 1 Email Unlock](https://ashutoshai.com/showcase/guides/local-mac-video-studio-app)

### Build Your Own Local Mac Video Studio App (SwiftUI + OBS + AVFoundation + Whisper + Gemma 4)

Architecture, short Swift & Python interface skeletons, forensic bug fixes, and copy-paste coding-agent prompts to build your own 100% local Apple Silicon video studio app: top-flush Active Only teleprompter, Single-App OBS Cockpit + Built-in AVFoundation travel camera, Metal Whisper + 20ms MMS\_FA + Gemma 4 retake editor with clickable word trimming, Tighten Pauses, Pace, single-pass 48 kHz audio, and one-click Stage 3 handoff.

Read Guide

[6 Chapters \~17 min read Already Unlocked Included Free With 1 Email Unlock](https://ashutoshai.com/showcase/guides/blender-mcp-3d-youtube-studio)

### Build a Custom 3D YouTube Studio in Blender 5.2 with Blender MCP

Architecture, visual craft principles, compact Blender 5.2 LTS API patterns, and style-agnostic Blender MCP prompts to design your own photoreal 3D YouTube studio on Apple Silicon Cycles Metal GPU: 100% CC0 4K PBR assets, 5-plane architectural depth, non-destructive lighting moods, 5 calibrated cameras (including 9:16 VERTICAL), and 32-bit OpenEXR Z-depth passes.

Read Guide

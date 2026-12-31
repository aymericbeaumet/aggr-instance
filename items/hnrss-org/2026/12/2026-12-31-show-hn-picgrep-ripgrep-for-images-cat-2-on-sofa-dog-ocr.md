---
title: 'Show HN: Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP'
link: https://github.com/sunmodza/picgrep
source: hnrss-org
published: 2026-12-31T07:55:34Z
updated: 2026-12-31T07:55:34Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- sunmodza
content: extracted
html: 2026-12-31-show-hn-picgrep-ripgrep-for-images-cat-2-on-sofa-dog-ocr.html
remote_preview:
  url: https://repository-images.githubusercontent.com/1517050653/547f5aa0-e49e-4e75-9cff-2d7275c06b06
  alt: Grep for local images in Rust — search by objects, layout, OCR & CLIP for terminals and AI agents. - sunmodza/picgrep
---

[![picgrep logo](https://github.com/sunmodza/picgrep/raw/main/docs/assets/logo.png)](https://github.com/sunmodza/picgrep/blob/main/docs/assets/logo.png)

### `ripgrep` for local images — built for terminals, CI, and AI coding agents.

Count objects · Check spatial layout · Match OCR text · Filter exclusions · Find duplicates · Search with CLIP\
 **100% local · Offline-ready · Read-only · Zero telemetry**

[![CI](https://github.com/sunmodza/picgrep/actions/workflows/ci.yml/badge.svg)](https://github.com/sunmodza/picgrep/actions/workflows/ci.yml) [![Release](https://camo.githubusercontent.com/4340cae4cee570c03d278e97a9b5c8f24230e2bc3cb116d6f3b2221ef641399b/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f762f72656c656173652f73756e6d6f647a612f706963677265703f696e636c7564655f70726572656c6561736573266c6162656c3d72656c6561736526636f6c6f723d306561356539)](https://github.com/sunmodza/picgrep/releases) [![MCP Registry](https://camo.githubusercontent.com/dc848378758c75d79586a2b97b9a98f47e7e22e99aeefe21bac949015b387dd9/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d435025323052656769737472792d6163746976652d663539653062)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.sunmodza/picgrep) [![Website](https://camo.githubusercontent.com/70f541374b29cb8f1cad70a4352491caaa989823467ba0a82caee56ae2c3dce6/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f776562736974652d5061636b253230487562253230253236253230506c616e6e65722d386235636636)](https://sunmodza.github.io/picgrep/) [![License: MIT](https://camo.githubusercontent.com/fd6e31bba72503a1fc14606c75c786383f4a04786fa484a1150b64ef33e93ff0/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d4d49542d3334643339392e737667)](https://github.com/sunmodza/picgrep/blob/main/LICENSE)

[![Detections from picgrep for cat{2} on sofa -dog showing 3 matched scenes and 3 filtered-out scenes (layout composed for illustration)](https://github.com/sunmodza/picgrep/raw/main/docs/assets/demo_contact_sheet.jpg)](https://github.com/sunmodza/picgrep/blob/main/docs/assets/demo_contact_sheet.jpg)

Detections from `picgrep -r "cat{2} on sofa -dog"` (layout composed for illustration): **3 matches kept** (top), **3 filtered out** because of `-dog`, only 1 cat, or no sofa (bottom).

* * *

## Install in 10 Seconds

One command installs `picgrep`, bundles ONNX Runtime, and sets up the starter models (blur/color, object detection, and OCR) on macOS, Linux, and Windows:

```shell
# macOS / Linux
curl -fsSL https://sunmodza.github.io/picgrep/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://sunmodza.github.io/picgrep/install.ps1 | iex
```

Other install & update options (Homebrew, Scoop, Cargo, Docker, self-update)

```shell
# Update anytime (verifies SHA-256 and safely swaps binaries even on Windows)
picgrep update              # update to latest release (or `picgrep update --check`)

# Package managers
brew tap sunmodza/picgrep https://github.com/sunmodza/picgrep
brew install sunmodza/picgrep/picgrep
scoop install https://raw.githubusercontent.com/sunmodza/picgrep/main/packaging/scoop/picgrep.json
cargo binstall picgrep-cli   # or: cargo install --git https://github.com/sunmodza/picgrep picgrep-cli
docker run -i --rm -v "$PWD:/data:ro" ghcr.io/sunmodza/picgrep:latest
```

Run your first queries immediately:

```shell
# Object counts, positions, and exclusions
picgrep -r "cat{2} on sofa -dog" ./photos

# QA screenshots: sharp, light-mode pages with "Error 500" near the top
picgrep -r -l '-dark text:/Error 500/ @top' ./screenshots

# Receipts & invoices: sharp photos with a person and an invoice number
picgrep -r '-blur person text:/INV-\d+/' ./invoices

# Open-ended CLIP search combined with object/quality filters
picgrep -r --top 10 '-blur clip:"wild animals in nature" -person' ./photos

# Find visually similar or near-duplicate photos (works offline, zero models needed)
picgrep -r --similar ./ref.jpg --top 10 ./photos

# Render matches into one labeled grid image (great for quick review or Vision LLMs)
picgrep -r --limit 16 --contact-sheet review.jpg '-blur person text:/INV-\d+/' ./invoices
```

* * *

## Built for AI Coding Agents

Vision models hit image limits and burn millions of tokens when asked to inspect folders of screenshots, UI diffs, or photo datasets. `picgrep` lets your agent **filter locally in milliseconds**, return matching file paths or JSON, or hand back **one labeled contact sheet** instead of opening 50 raw images.

### Real Coding Agent Results (`AgenticBench-V1`)

Measured on unmodified **`@mariozechner/pi-coding-agent`** across **3 labs** (Claude Haiku 5.5, GPT-6 Luna, Qwen4 35B — **45 live trials, 1 run per model × arm × task** on blind shuffled folders with identical Python/PIL tools in every arm, using `picgrep v0.2.1` vs `rclip v5.1.6`). Read the full report in **[docs/AGENTIC\_BENCHMARK.md](https://github.com/sunmodza/picgrep/blob/main/docs/AGENTIC_BENCHMARK.md)**.

[![AgenticBench-V1: Unmodified Pi Coding Agent — Baseline vs rclip Skill vs picgrep Skill across 3 Labs](https://github.com/sunmodza/picgrep/raw/main/docs/assets/agentic_benchmark.svg)](https://github.com/sunmodza/picgrep/blob/main/docs/assets/agentic_benchmark.svg)

| Agent Setup (15 Trials / Arm)  | Avg Accuracy (F1)                   | Pass Rate  | Total Tokens                 | Images Opened             | Total API Cost                  | Avg Speed                       |
| ------------------------------ | ----------------------------------- | ---------- | ---------------------------- | ------------------------- | ------------------------------- | ------------------------------- |
| **Agent + `picgrep` Skill**    | **`0.953`** (**#1 on every model**) | **`100%`** | **`1.61M`** (**3.2× fewer**) | **`50`** (**7.8× fewer**) | **`$0.087`** (**1.8× cheaper**) | **`45.2 s`** (**1.85× faster**) |
| **Agent + `rclip` Skill**      | `0.918`                             | `100%`     | `3.93M`                      | `270`                     | `$0.128`                        | `66.5 s`                        |
| **Vanilla Agent (Python/PIL)** | `0.787`                             | `86.7%`    | `5.09M`                      | `390`                     | `$0.154`                        | `83.6 s`                        |

> On exclusion queries (*"people with no cars, buses, or trucks"*), `picgrep` used **26.5× fewer tokens** and opened **0 raw images** while beating both baseline and `rclip` in accuracy.

### Connect to Your Agent in One Command

**Option 1 — Agent Skill (best for agents with a terminal: Claude Code, Codex, Gemini CLI, Pi, Cursor, OpenCode):**

```shell
npx skills add sunmodza/picgrep                               # Works across 20+ coding agents
/plugin install picgrep --marketplace sunmodza/picgrep        # Claude Code (Skill + MCP)
gemini extensions install https://github.com/sunmodza/picgrep # Gemini CLI
pi install git:github.com/sunmodza/picgrep                    # Pi Coding Agent
# Codex CLI: $skill-installer https://github.com/sunmodza/picgrep
```

**Option 2 — MCP Server (best for apps without a terminal: Claude Desktop, Cursor, Windsurf, Cline):**

Published on the **[Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.sunmodza/picgrep)** (`io.github.sunmodza/picgrep`) and listed on **[Glama MCP](https://glama.ai/mcp/servers/sunmodza/picgrep)** (browse tools, check server score, or test with [MCP Inspector](https://glama.ai/mcp/inspector)). Exposes 9 typed tools (`picgrep_search`, `picgrep_contact_sheet`, `picgrep_packs`, `picgrep_install`, `picgrep_add_pack`, `picgrep_plan`, `picgrep_explain`, `picgrep_models`, `picgrep_vocab`) over local stdio:

```json
{
  "mcpServers": {
    "picgrep": { "command": "picgrep", "args": ["mcp"] }
  }
}
```

**Using an offline sandbox?** Run `picgrep setup --with-clip` once outside the sandbox to preload verified models, then pass `--no-auto-install` for offline execution with zero network calls.

* * *

## Why `picgrep`?

| What you need                                     | `picgrep`                       | CLIP search (`rclip`) | Sending images to a VLM | Dataset UIs (`FiftyOne`) |
| ------------------------------------------------- | ------------------------------- | --------------------- | ----------------------- | ------------------------ |
| **Object counting (`cat{2}`)**                    | **Yes**                         | No                    | Often miscounts         | Python script            |
| **Positions & regions (`on`, `left-of`, `@top`)** | **Yes**                         | No                    | Slow & pricey           | Python script            |
| **Exclusions (`-dog`)**                           | **Yes (detector-based)**        | Weak                  | Pricey                  | Python script            |
| **OCR & regex (`text:/INV-\d+/`)**                | **Yes (built-in)**              | No                    | Slow & pricey           | Extra plugin             |
| **Open-ended concepts & duplicates**              | **Yes (`clip:` + `--similar`)** | Yes                   | Yes                     | Plugin                   |
| **Custom `.onnx` models**                         | **Drop-in YAML (no Python)**    | No                    | No                      | Python SDK               |
| **Unix pipes, CI exit codes & Agents**            | **Single binary + Skill + MCP** | Partial               | Custom glue code        | Heavy web server         |

* * *

## Fast by Design: Cheapest Checks First

`picgrep` never wastes time running heavy models on images that already fail cheap checks. Every query runs from cheapest to most expensive — stopping on an image the moment the result is decided — and caches detections locally so repeat queries and threshold tweaks finish in milliseconds.

[![picgrep short-circuit pipeline skipping 50% of object detection and 75% of OCR calls](https://github.com/sunmodza/picgrep/raw/main/docs/assets/funnel_shortcircuit.gif)](https://github.com/sunmodza/picgrep/blob/main/docs/assets/funnel_shortcircuit.gif)

* * *

## Benchmarks

Tested on CPU-only **Intel Core Ultra 7 270K Plus**: head-to-head comparison vs `rclip v5.1.6` & `czkawka 12.0.2` measured with **`picgrep v0.2.1`** ([docs/COMPARISON.md](https://github.com/sunmodza/picgrep/blob/main/docs/COMPARISON.md)); 5,000-image cache scaling and short-circuit speed tables measured with **`picgrep v0.1.0`** ([docs/BENCHMARKS.md](https://github.com/sunmodza/picgrep/blob/main/docs/BENCHMARKS.md) — same-model YOLOX-S short-circuit yields `1.54×`–`2.81×`, while `4.51×` / `11.36×` swap to smaller YOLOX-Nano, and 72 of 120 street frames are blurry/dark). Explore interactively at **[sunmodza.github.io/picgrep/benchmarks.html](https://sunmodza.github.io/picgrep/benchmarks.html)**.

[![Head-to-head accuracy, speed, and memory comparison: picgrep vs rclip vs czkawka](https://github.com/sunmodza/picgrep/raw/main/docs/assets/head_to_head.svg)](https://github.com/sunmodza/picgrep/blob/main/docs/assets/head_to_head.svg)

| Benchmark                                                        | `picgrep`                                                      | `rclip` *(top-K)*                | `czkawka`             | Highlights                                                               |
| ---------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------- | --------------------- | ------------------------------------------------------------------------ |
| **Object Counting** (`person{2}`)                                | **F1 `0.667`** · `34 ms` cached                                | F1 `0.300` · `245 ms`            | —                     | **2.2× higher F1**, **7.2× faster** cached                               |
| **Exclusion Filtering** (`person -car -bus -truck`)              | **F1 `0.946`** · `57 ms` cached                                | F1 `0.630` · `267 ms`            | —                     | **+50% F1**, **4.7× faster** cached                                      |
| **UI Screenshot OCR + Position** (`-dark text:/Error 500/ @top`) | **F1 `1.000`** · `54 ms` cached                                | F1 `0.500` · `244 ms`            | —                     | **F1 `1.000`** (ignores `@bottom` decoys)                                |
| **Invoice Regex + Object QA** (`-blur person text:/INV-\d+/`)    | **F1 `1.000`** · `54 ms` cached                                | F1 `0.417` · `243 ms`            | —                     | **2.4× higher F1** (skips 50% YOLO & 75% OCR)                            |
| **Similar / Near-Duplicate Photos** (`--similar`)                | **F1 `1.000`** · `55 ms` (`29 MB`)                             | F1 `0.833` · `1.16 s` (`414 MB`) | F1 `0.800` · `137 ms` | **21× faster & 14× less RAM** than `rclip`                               |
| **Open-Concept CLIP** (`clip:"wild animals..."`)                 | **F1 `1.000`** · `3.09 s` (`259 MB`)                           | F1 `0.909` · `2.97 s` (`492 MB`) | —                     | **1.9× less RAM**; `rclip` is faster on warm CLIP (`240 ms` vs `508 ms`) |
| **1,000 Images (CLIP vs CLIP)**                                  | `15.54 s` cold (**`263 MB`**)                                  | **`14.41 s`** cold (`490 MB`)    | —                     | `rclip` ~7% faster cold; `picgrep` uses **1.9× less RAM**                |
| **1,000 Images (Fast Pre-Filter / YOLO-Nano)**                   | **`336 ms`** blur/dark · **`14.36 s`** YOLO-Nano (**`76 MB`**) | `14.41 s` (`490 MB`)             | `340 ms` (`50 MB`)    | **6.5× less RAM** than `rclip` at same 1K speed                          |
| **5,000 Images (Cached Re-Query)**                               | **`174 ms`** (`28,700 img/s`, **`18 MB`** RAM)                 | —                                | —                     | Constant low memory + corrupt files skipped safely                       |

* * *

## Query Syntax

| Feature                        | Examples                                                                            |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| **Object counts**              | `cat?` (0–1) · `cat+` (1+) · `cat{2}` (2 detected) · `cat{1,3}` · `cat{2,}`         |
| **Logic & exclusions**         | `cat &#124; dog` (OR) · `cat dog` (AND) · `-dog` (exclude `dog`) · `-(cat &#124; dog)` |
| **Positions**                  | `on` · `in` · `inside` · `near` · `left-of` · `right-of` · `above` · `below`        |
| **Frame regions**              | `@top` · `@bottom` · `@left` · `@right` · `@center` · `@top-left` · `@bottom-right` |
| **Quality & color**            | `-blur` · `-dark` · `overexposed` · `landscape` · `hd` · `red mug`                  |
| **OCR text & regex**           | `text:"Error 500"` · `text:/INV-\d+/` · `text:"Sale" @top-right`                    |
| **Segmentation, Pose & Depth** | `sky~0.3` · `hands_up` · `smiling:person` · `shallow_depth` · `high_quality~0.8`    |
| **Open-vocab CLIP / SigLIP 2** | `clip:"wild animals in nature"` · `clip:"แมวสองตัวนอนบนโซฟา"` (100+ languages)      |
| **Model & confidence**         | `yolo:orange` · `factory:box` · `person~0.75`                                       |

**Everyday CLI flags:** `-r` (recursive) · `-l` (paths only) · `-0` (`xargs -0`) · `-c` (count) · `-v` (invert) · `--json` / `--jsonl` · `--limit N` · `--top N` · `--similar <img.jpg>` · `--contact-sheet out.jpg` · `--explain` (dry-run plan) · `-p` (terminal image preview) · `-i` (interactive TUI) · Exit codes: `0` found, `1` none, `2` error.

**Supported formats:** JPEG, PNG, WebP, BMP, TIFF, GIF, PNM, HEIC/HEIF, plus **16 Camera RAW formats** (`DNG`, `CR2`, `CR3`, `NEF`, `ARW`, `ORF`, `RAF`, `RW2`, etc.).

* * *

## Model Packs & Custom Models

`picgrep` ships with **35 verified packs and 11 curated bundles** across **11 native Rust ONNX runners** — browse them in **[docs/PACKS.md](https://github.com/sunmodza/picgrep/blob/main/docs/PACKS.md)** (full license & commercial-safety matrix), the **[Pack Hub](https://sunmodza.github.io/picgrep/packs.html)**, or via `picgrep pack list` / `picgrep pack info <id>`:

| Category                           | Included Packs                                                                                                                                                                                                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Built-In (0 MB, instant)**       | `core/quality` (blur, dark, aspect, resolution), `core/color` (whole-image & per-object colors)                                                                                                                                                                                 |
| **Object Detection (YOLO & DETR)** | `yolo/coco-nano` (3.5 MB) to `yolo/coco-l`, `detr/rtdetr-v2` (RT-DETR v2), `detr/rfdetr` (RF-DETR)                                                                                                                                                                              |
| **Segmentation & MediaPipe**       | `seg/mediapipe-selfie` (462 KB, Apache-2.0), `seg/segformer` (150 ADE20K classes, `sky~0.3`, NVIDIA-NonCommercial)                                                                                                                                                              |
| **Pose, Face & Attributes**        | `pose/movenet` (8.9 MB, Apache-2.0, `hands_up`/`standing`), `pose/yolo` (AGPL-3.0), `face/yolo` (AGPL-3.0), `face/emotion` (`smiling:person`), `face/arcface` (Research-Only)                                                                                                   |
| **Specialized Detection & OCR**    | `plate/anpr` (MIT), `doc/layout` (Apache-2.0), `safety/fire-smoke` (AGPL-3.0), `ocr/english`, `ocr/rapid`, `ocr/server`                                                                                                                                                         |
| **Quality, Depth & Taggers**       | `depth/anything-v2` (`shallow_depth`, `close_subject`, `deep_scene`), `score/image-quality` (`high_quality~0.8`), `tags/wd14`, `embed/dinov2`                                                                                                                                   |
| **Moderation & Forensics**         | `safety/nsfw`, `forensics/ai-detect`, `forensics/deepfake`                                                                                                                                                                                                                      |
| **Open-Vocab & VLM Bridges**       | `clip/open` (CLIP ViT-B/32, MIT), `clip/siglip2` (Multilingual SigLIP 2: Thai/EN/ZH/JA/KO, Apache-2.0), `grounding/dino`, `ollama/vision`, `vllm/*`                                                                                                                             |
| **11 One-Command Bundles**         | Commercial-safe (MIT/Apache-2.0): `@bundle/starter`, `@bundle/lite`, `@bundle/qa`, `@bundle/ecommerce`, `@bundle/docs`, `@bundle/multilingual` · With AGPL/Non-Commercial packs: `@bundle/cctv`, `@bundle/moderation`, `@bundle/portraits`, `@bundle/pro`, `@bundle/vision-pro` |

> **License & Commercial Safety:** `picgrep pack list` and `picgrep pack info <id>` display explicit `[COMMERCIAL-SAFE]` / `[NON-COMMERCIAL/RESTRICTED]` badges for every pack and bundle. Pass `--commercial-only` to enforce MIT/Apache-2.0 models only. See **[docs/PACKS.md](https://github.com/sunmodza/picgrep/blob/main/docs/PACKS.md)** for full details (including `face/arcface` alignment notes).

**Bring your own model (Hugging Face or local `.onnx` — auto-validated, zero Python):**

```shell
# Add any ONNX model from Hugging Face (auto SHA-256, config.json id2label & live ONNX dry-run validation)
picgrep pack add my/helmet --from hf://owner/repo/helmet.onnx --role detector --classes helmet,vest

# Or add a local .onnx / manifest.yaml and validate anytime
picgrep pack add factory/defect --from ./defect.onnx --role detector --classes scratch,dent
picgrep pack validate --all
```

- Supports private Hugging Face repos via `HF_TOKEN`, custom Python/PyTorch/VLM plugins over JSON-RPC (`picgrep trust <pkg>`), and community submissions via the **[Web Pack Builder](https://sunmodza.github.io/picgrep/submit.html)** ([`registry/CONTRIBUTING.md`](https://github.com/sunmodza/picgrep/blob/main/registry/CONTRIBUTING.md)).

* * *

## Roadmap

- **Accuracy / Performance / Balanced Pack Solver (`--profile fast | balanced | accurate`):** Replace static/ID-length pack tie-breaking with a solver that ranks competing packs by latency, accuracy, or a balanced score.
- **Per-Class Accuracy Metadata in Pack Manifests:** Let every pack declare optional `overall_accuracy` and per-class `class_accuracy` scores in `manifest.yaml` (e.g., `person: 0.94`, `cat: 0.91`) so the solver automatically picks the strongest or fastest pack for the exact classes in each query.
- See full milestones in **[docs/ROADMAP.md](https://github.com/sunmodza/picgrep/blob/main/docs/ROADMAP.md)**.

* * *

## Privacy, Docs & License

- **100% local & read-only:** Never modifies your image directories and sends zero telemetry ([`PRIVACY.md`](https://github.com/sunmodza/picgrep/blob/main/PRIVACY.md) · [`SECURITY.md`](https://github.com/sunmodza/picgrep/blob/main/SECURITY.md)).
- **Deep dives:** [`docs/PACKS.md`](https://github.com/sunmodza/picgrep/blob/main/docs/PACKS.md) · [`docs/AGENTIC_BENCHMARK.md`](https://github.com/sunmodza/picgrep/blob/main/docs/AGENTIC_BENCHMARK.md) · [`docs/COMPARISON.md`](https://github.com/sunmodza/picgrep/blob/main/docs/COMPARISON.md) · [`docs/BENCHMARKS.md`](https://github.com/sunmodza/picgrep/blob/main/docs/BENCHMARKS.md) · [`docs/ARCHITECTURE.md`](https://github.com/sunmodza/picgrep/blob/main/docs/ARCHITECTURE.md)
- **License:** [MIT License](https://github.com/sunmodza/picgrep/blob/main/LICENSE)

* * *

### Listed On

[![Glama MCP](https://camo.githubusercontent.com/d98d115a24c3adf9d959b0f1284cdec5842d38a87e7d9d316092574e840e408a/68747470733a2f2f676c616d612e61692f6d63702f736572766572732f73756e6d6f647a612f706963677265702f6261646765732f73636f72652e737667)](https://glama.ai/mcp/servers/sunmodza/picgrep) [![Indexed on TensorBlock MCP Index](https://camo.githubusercontent.com/ed0516ec05184a58146fc7408435db8d7f12d0952f548f863cd3440ad3863065/68747470733a2f2f6d63702d696e6465782e74656e736f72626c6f636b2e636f2f76312f736572766572732f6769746875622d73756e6d6f647a612d706963677265702d32366462643163362f62616467652e737667)](https://www.tensorblock.co/mcp/servers/github-sunmodza-picgrep-26dbd1c6) [![Listed in Awesome MCP Servers](https://camo.githubusercontent.com/555de366f8c810713de022ddfba809db0f5b7cb42cc1223ea2ee0d68e55852e9/68747470733a2f2f736167617267757074612e6f6e6c696e652f617765736f6d652d6d63702d736572766572732f62616467652e737667)](https://github.com/Sagargupta16/awesome-mcp-servers)

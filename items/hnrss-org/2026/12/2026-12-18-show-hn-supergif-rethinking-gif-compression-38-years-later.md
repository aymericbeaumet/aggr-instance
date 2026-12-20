---
title: 'Show HN: Supergif – Rethinking GIF compression 38 years later'
link: https://github.com/jordanful/supergif
source: hnrss-org
published: 2026-12-18T13:13:40Z
updated: 2026-12-18T13:13:40Z
first_seen: 2026-12-20T17:10:57.109147879Z
authors:
- jordanf
content: extracted
html: 2026-12-18-show-hn-supergif-rethinking-gif-compression-38-years-later.html
remote_preview:
  url: https://opengraph.githubassets.com/e45470183bc91c4e3ff2d29c0edd66d3c16422fec1429141dbe4f6cb940d4ddc/jordanful/supergif
  alt: A GIF encoder written in Rust. 26–32% smaller files at comparable image quality, using the same GIF89a format since 1989. - jordanful/supergif
---

**Supergif is a new GIF encoder built from scratch in Rust.** It uses the cost of compressing each pixel to guide color choices, all within the standard GIF89a format.

Across 11 benchmark clips, Supergif used **26–32% fewer bytes** than gifski, FFmpeg and gifsicle at comparable measured image quality.

[Download Supergif](https://github.com/jordanful/supergif/releases/latest) · [Install with Homebrew](https://github.com/jordanful/supergif#install) · [Explore the interactive benchmark report](https://jordanful.github.io/supergif/)

## Supergif vs. gifski

Both GIFs show the same five-second sunset at 512 × 288 and 20 fps. **Supergif’s file is 24.5% smaller.**

| Supergif · 3.42 MB                                                                                                                                                                                                                       | gifski · 4.54 MB                                                                                                                                                                                                                         |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Sunset time-lapse encoded with Supergif](https://github.com/jordanful/supergif/raw/master/examples/sunset-8f4270b88bc6/review-r2.gif)](https://github.com/jordanful/supergif/blob/master/examples/sunset-8f4270b88bc6/review-r2.gif) | [![Sunset time-lapse encoded with gifski](https://github.com/jordanful/supergif/raw/master/examples/sunset-8f4270b88bc6/gifski-100.gif)](https://github.com/jordanful/supergif/blob/master/examples/sunset-8f4270b88bc6/gifski-100.gif) |
| `--rate 2`                                                                                                                                                                                                                               | `--quality 100`                                                                                                                                                                                                                          |

*Five-second excerpt from [Clouds at sunset](https://commons.wikimedia.org/wiki/File:Clouds_at_sunset_\(time_lapse\).webm) by Editor, converted to GIF under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).*

## How it works

Supergif builds a color palette for each scene and reuses parts of the previous frame that haven’t changed. As it draws the rest, it looks for pixel patterns the compressor already knows how to store efficiently.

## Install

On macOS or Linux, Homebrew installs Supergif with Python and FFmpeg.

```shell
brew install jordanful/tap/supergif
supergif --fps 20 --width 640 input.mp4 output.gif
```

**Manual install** — [Download the latest release](https://github.com/jordanful/supergif/releases/latest) for Apple silicon, Intel Mac, Linux ARM64 or Linux x86-64. Install Python 3.11+ and FFmpeg (including `ffprobe`), extract the archive and run `./supergif` from that directory. Keep both executables together.

**Build from source** — With stable Rust, Python and FFmpeg installed, run `cargo build --release --locked` in the repository root, then use `./supergif`.

## Try the CLI

Use `--rate` to trade detail for file size. The default is `1`. Try `0.5` for finer detail or `2.5` for a smaller file.

```shell
supergif --fps 20 --width 640 --rate 2.5 input.mp4 smaller.gif
```

Start with a short clip. Supergif keeps the whole video in memory while it encodes.

## Benchmarks

We estimated total file size savings at matched image quality using five-second clips of wildlife, fast action, screen recordings and more.

| Compared with                  | File size reduction |
| ------------------------------ | ------------------- |
| gifski                         | 25.8%               |
| FFmpeg                         | 30.7%               |
| FFmpeg + gifsicle `--lossy=80` | 32.2%               |

[Technical guide](https://github.com/jordanful/supergif/blob/master/GUIDE.md) · [Reproduce the benchmarks](https://github.com/jordanful/supergif/blob/master/GUIDE.md#reproduce-the-benchmarks) · [Raw measurements](https://github.com/jordanful/supergif/blob/master/RESULTS.csv) · [Footage and credits](https://github.com/jordanful/supergif/blob/master/CORPUS.md)

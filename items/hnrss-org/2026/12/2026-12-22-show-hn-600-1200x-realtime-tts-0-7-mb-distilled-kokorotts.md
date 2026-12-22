---
title: 'Show HN: 600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS'
link: https://mesmer.tools/free-tools/tts-generator
source: hnrss-org
published: 2026-12-22T00:48:53Z
updated: 2026-12-22T00:48:53Z
first_seen: 2026-12-22T11:21:29.752400763Z
authors:
- mesmertech
content: extracted
html: 2026-12-22-show-hn-600-1200x-realtime-tts-0-7-mb-distilled-kokorotts.html
extra:
  content:interactive: true
---

Free · runs on your device · no sign-up

Type anything and hear it right away, in any of 10 voices. Heart now runs on the new pdn v3 WebAssembly engine — down to 0.58 MB raw (0.74 MB total cold app compressed) and up to 73× faster than Paradee v1.1 in the browser — alongside the v2 releases and nine voices from Phonon-31m-en (5–7 MB each). Everything runs in this tab, so your text never leaves your device.

Meet the voices

## Ten voices, all on your device

Tap a voice and it speaks, made on your device right then. Each one is a single file that downloads the first time you play it, then stays in your browser's cache. Switch to one line for all to compare them side by side.

Every play is synthesised on your device when you press it; nothing is pre-recorded. The time under a voice runs from the text to the last sample, on this device, not counting the one-time download. The bench speeds (\*) are one core of a desktop i7-14700K, single-threaded. The voices are synthetic: please don't use them to pass as a real person.

Four voices, one scene

## A radio play, performed by your device

A short scene for four voices, synthesised line by line as it plays. Recast it with any of the ten voices.

### Cast

Recast any part; the play is made again from the text with the voices you pick.

Narrator Inspector Pike The tourist The baker

First downloads 4 voices, 19 MB

Each line is synthesised when the play reaches it, by the voice cast for it. The first line starts as soon as it's made, and the rest are ready long before they're needed.

### The Case of the Last Croissant

9 lines

1. Narrator · Wren

   It was a quarter past midnight when the bell above the bakery door rang.

2. Inspector Pike · Maeve

   Right. Nobody move. Somebody has eaten the last croissant.

3. The tourist · Trevor

   Whoa, whoa. I just got here! I only came in to ask for directions.

4. The baker · Bryony

   He's telling the truth, Inspector. He's been holding that map upside down for ten minutes.

5. Inspector Pike · Maeve

   Then tell me, who has crumbs on their sleeve?

6. Narrator · Wren

   Everyone looked down. Everyone had crumbs on their sleeve.

7. The tourist · Trevor

   Okay. In my defence, they were really good croissants.

8. The baker · Bryony

   I'll put another batch in the oven.

9. Narrator · Wren

   And that, as they say, was the end of the case.

## How this text to speech works

Step 1

### Text becomes phonemes

Heart v3 uses a single compact lossless US-English phonemizer (~250 kB compressed) with built-in unknown-word handling and no eSpeak dependency; v2 and Phonon voices use misaki-lite.

Step 2

### A tiny model makes the sound

The phonemes go to a 0.58–6.9 MB model running on pdn (56 kB compressed WebAssembly), in a background worker so the page stays smooth.

Step 3

### Audio streams to you

Sound starts after the first slice of a sentence is ready — as fast as 1–3 ms on Heart v3/v4 — and plays while the rest is made. Download the whole thing as a WAV.

Live, on your hardware

## Race them on your device

Same passage, same phonemes, one CPU thread each. These numbers come from your browser, not my benchmark box.

The passage every engine reads

“I started with a voice model that ran about fifteen times faster than real time in a browser. Then I rebuilt its sound engine, slimmed down every layer, and wrote a tiny WebAssembly runtime just for it. Now the same voice starts talking before you can blink.”

Your device

CPU: 1 thread per engine\
SIMD: checking… · WebGPU: no

Heart v4 mine

pdn v3, my engine

–

realtime

Heart v3 mine

pdn v3, my engine

–

realtime

Heart v2g+ mine

pdn v3, my engine

–

realtime

v2g mine

pdn v2, my engine

–

realtime

v2f mine

pdn v2, my engine

–

realtime

v2f mine

onnxruntime-web, WASM

–

realtime

Paradee v1.1

onnxruntime-web, WASM

–

realtime

First run downloads about 26 MB; after that it comes from your browser cache.

Add the GPU lane: my v2f (fp32 file) on onnxruntime-web's WebGPU backend (this browser has no WebGPU). v1.1 can't run there at all: in my tests it stops with a kernel error in its decoder head. Add Kokoro-82M, the model Paradee was distilled from: **93 MB download** from Hugging Face (onnx-community's q8 file, the one kokoro-js uses in browsers). It gets the same phonemes and runtime, and always reads the short passage: below realtime, the long one would take minutes. Skip it on a phone.

Each engine runs in its own fresh Web Worker, one after another, on one CPU thread, with a short warm-up first. Speed is seconds of speech per second of compute. First sound is how long the first sentence takes before it can play: pdn streams, so it's the first chunk; onnxruntime-web can't, so it's the whole sentence. onnxruntime-web is 1.22.0-dev (the build Chickadee ships), loaded from jsDelivr; v1.1 is the published file from Hugging Face. onnxruntime-web needs several hundred MB of memory, so on a phone the tab may reload.

The speed-up, step by step

## How I made it 73× faster

Every step below is a real model file, measured in the same run as v1.1 on one desktop core (i7-14700K) in Node, which runs WebAssembly on the same V8 engine as Chrome. Every step that changed the weights had to keep quality: 400 dev sentences × 3 seeds, 1,600 more held-out sentences, and a second speech recogniser as a guard. The test set got one look per release.

onnxruntime-web 1.22, the runtime I started on pdn, my engine × realtime, one CPU thread, the same 200 test sentences

1.  ### Where I started

    v1.1

    Paradee-8M v1.1: Kokoro-82M's af\_heart voice distilled into 7.6M parameters. It sounds great, but in onnxruntime-web it ran at 15× realtime and took 3.6 s from a cold start to its first sound.

    15×

    the baseline · 8.46 MB

2.  1

    ### Faster DSP, same weights

    A closed-form sine bank instead of a running-sum oscillator, radix-4 block STFTs, and DSP tables rebuilt when the session starts instead of stored in the file.

    28×

    1.88× v1.1 · 8.12 MB

3.  2

    ### Slimmer text side, packed weights

    A smaller text model, and every layer stored at the fewest bits it can take (4, 6 or 8), unpacked at load. The file went from 8.46 MB to 4.60 MB.

    33×

    2.15× v1.1 · 4.60 MB

4.  3

    ### Copy-free decoder head

    I laid out the head's tensors so the STFT stages never copy data between them. Same function, less memory traffic.

    34×

    2.26× v1.1 · 4.61 MB

5.  4

    ### GAN-trained decoder head

    v2d

    A new head with a 300-point noise path, trained adversarially. It sounds better than v1.1's and does less work.

    41×

    2.70× v1.1 · 5.00 MB

6.  5

    ### A distilled, slimmer trunk

    The decoder trunk went from 256 to 192 channels, distilled from the wider one.

    45×

    2.98× v1.1 · 4.26 MB

7.  6

    ### Quantisation-aware training, int8 math

    v2e

    Fine-tuned for its own 4-bit weights and 8-bit compute, so the biggest matrix multiplies run in int8 without costing quality.

    50×

    3.34× v1.1 · 4.01 MB

8.  7

    ### Slimmer again: 128 channels

    A second distillation round. The trunk is now half as wide as v1.1's.

    54×

    3.57× v1.1 · 3.56 MB

9.  8

    ### A new DSP head

    v2f

    Harmonics computed on the noise path's grid so one inverse STFT makes both, noise drawn by rows from a small table, and only ops a GPU backend supports.

    73×

    4.85× v1.1 · 3.42 MB

10. 9

    ### A smaller text model

    lite

    A narrower text encoder: 0.8 MB smaller and about 15% faster, for a small word-error cost. It's the generator's default.

    85×

    5.62× v1.1 · 2.64 MB

11. 10

    ### No LSTM, fully streamable

    v2g

    A convolutional text side with a sentence vector, and a decoder with fixed per-channel norms. Both run in chunks, so audio can start after about 10 ms.

    97×

    5.96× v1.1 · 2.32 MB

12. 11

    ### My own engine: pdn v2

    pdn v2

    A C to WebAssembly engine written for exactly this model: 136 kB instead of onnxruntime-web's 21.6 MB, SIMD128 and relaxed-SIMD builds with int8 dot products, FFT-based DSP, its own noise generator, and streaming. Same v2g weights, 2.1× faster again. (v2f on pdn: 149×, 9.6× v1.1.)

    201×

    12.9× v1.1 · 2.32 MB

### Next generation: pdn v3 (Heart v2g+, v3, v4)

Interleaved TEST-200 run on one thread vs v1.1 (18×) and v2g on pdn v2 (234×) · scale up to 1,400×

1. 12

   ### v2g on pdn v2 (reference)

   v2 ref

   The previous fastest Heart release, re-measured in the same interleaved run as the v3 generation.

   234×

   12.9× v1.1 · 2.32 MB

2. 13

   ### pdn v3 engine + compact phonemizer

   v2g+

   A redesigned WebAssembly engine and a single compact lossless English phonemizer (~250 kB compressed, built-in unknown-word handling, no eSpeak needed). 1.62 MB total cold app, 3.0 ms first sound, 10.7 MB WASM memory.

   547×

   29.9× v1.1 · 1.62 MB cold app

3. 14

   ### Under 1 MB total browser app

   v3

   A smaller Heart model built for pdn v3: the entire browser app — model (646 kB compressed), engine, and phonemizer — fits in 0.98 MB and streams from 1.6 ms on one CPU thread.

   990×

   55.4× v1.1 · 0.98 MB cold app

4. 15

   ### Extreme speed and tiny footprint

   v4

   The smallest and fastest Heart variant: 0.74 MB total cold app (405 kB model compressed), 4.7 MB WASM memory, 1.3 ms first sound, and over 1,300× realtime on one desktop CPU thread.

   1326×

   73.2× v1.1 · 0.74 MB cold app

v2f on pdn is already in production as the read-aloud voice of a web-novel reading site. The browser numbers above are on one thread, because a normal web page can't count on more: the 4-thread onnxruntime-web build needs cross-origin isolation, and pdn doesn't need any of it.

Phone speed, emulated

## Who speaks first on a phone?

The same files on a desktop core slowed down to phone speed with Chrome's CPU throttling. The lanes start talking at their measured time.

### Who speaks first?

A median 7.4 s sentence, played back at real speed

v2g

pdn

45 ms

v2f lite

pdn

90 ms

v2f lite

onnxruntime-web

326 ms

Paradee v1.1

onnxruntime-web

1.8 s

onnxruntime-web can't stream: its first sound waits for the whole sentence.

### Speed on the same throttled CPU

× realtime, one thread, 30 test sentences

v2g

pdn

49×

12.6× v1.1

v2f lite

pdn

46×

11.7× v1.1

v2f lite

onnxruntime-web

22×

5.7× v1.1

Paradee v1.1

onnxruntime-web

3.9×

the baseline

These are pdn's relaxed-SIMD numbers (Chrome on Android has it). With plain SIMD128, as on Safari and Firefox, v2g gets 35× and 55 ms to first sound.

**This is an emulation, not a real phone.** I don't have a phone lab, so I used Chrome's standard CPU throttling (4× is Lighthouse's “mid-tier mobile”, 6× is low end) with Chrome pinned to one desktop core. It doesn't model ARM chips, heat or memory bandwidth, so trust the ratios more than the absolute numbers. The race above runs on your actual device. First visit on slow 4G at mid-tier speed, from page load to the first sound: v2g 11.6 s, v2f lite 13.2 s, v2f 16.5 s. Nearly all of that is the download (2.1, 2.4 and 3.1 MB); after that it's cached.

Download, memory, start-up

## Smaller everything

The squares are drawn to scale by area. Cold start means a fresh process to the first sound of a short sentence: 3.6 s with v1.1 on onnxruntime-web, most of it compiling a 21.6 MB WebAssembly runtime.

Runtime download

onnxruntime-web 21.6 MB

pdn v3 217 kB

Compressed: 3.0 MB vs 56 kB (pdn v2: 38 kB)

Model file

v1.1 8.46 MB

Heart v4 580 kB

7.57M → 0.68M parameters (405 kB brotli; 0.74 MB total cold app). Heart v3 is 0.93 MB (0.98 MB total app).

Memory at start

v1.1 on ORT-web 646 MB

v4 on pdn v3 70.6 MB

Peak process RSS (Node is ~40 MB). Engine WASM heap: 4.7 MB for v4, 6.2 MB for v3, 10.7 MB for v2g+.

Cold start to first sound

v1.1 on ORT-web 3.6 s

v4 on pdn v3 18 ms

Runtime compile, model load and a short sentence, local files (v3: 22 ms; v2g on pdn v2: 60 ms)

WebGPU

## What about the GPU?

I measured it once, on a desktop graphics card in Chrome.

v2f on pdn

one CPU core

184×

v2f on onnxruntime-web

WebGPU, RTX 4070 Ti

113×

v2f on onnxruntime-web

WASM, one CPU core

89×

One core of a desktop CPU running pdn beat a desktop RTX 4070 Ti running onnxruntime-web's WebGPU backend, in the same Chrome session. The GPU also needed 1.75 s to start (session plus shader compilation) and can't stream, and a laptop's integrated GPU or a phone would be slower still. So the CPU is the right default for a model this small. v1.1 can't take the GPU route at all. This is one measured run, so read it as a direction, not a decimal.

Quality

## Did the voice get worse?

No. Faster and smaller didn't cost quality: the naturalness score went up and word errors stayed within noise. Listen for yourself.

“White dwarf stars, if they have a near companion, may then become Type Ia supernovae.”

Held-out test sentences, rendered with the released files. 96 kbps MP3.

### Scores on 200 held-out sentences (3 seeds)

| Model           | UTMOS (↑) | WER (↓) | Turbo WER (↓) |
| --------------- | --------- | ------- | ------------- |
| Kokoro-82M      | 4.520     | 5.67%   | 3.35%         |
| Paradee v1.1    | 4.391     | 5.85%   | 3.07%         |
| v2f lite (v2)   | 4.453     | 5.64%   | –             |
| v2f (v2)        | 4.462     | 5.65%   | 3.37%         |
| v2g (v2)        | 4.453     | 5.48%   | 3.21%         |
| Heart v2g+ (v3) | 4.446     | 5.85%   | 3.13%         |
| Heart v3        | 4.447     | 5.74%   | 2.98%         |
| Heart v4        | 4.417     | 5.39%   | 2.94%         |

Every row is a 3-seed mean on the same 200 held-out TEST sentences (v2g re-measured in the same v3 confirming run: UTMOS 4.451, WER 5.51%, Turbo WER 3.17%). UTMOS predicts naturalness; WER is Whisper-base, and Turbo WER is Whisper large-v3-turbo as a stronger guard. Heart v3 cuts Whisper-turbo WER to 2.98% (−0.19 pp vs v2g) while fitting the entire browser app in 0.98 MB, and Heart v4 reaches 2.94% Turbo WER (−0.23 pp vs v2g) at 0.74 MB total app.

### The new voices against their originals

Each student is compared with Phonon-31m-en speaking in the same voice, on 400 development sentences: the student rendered 3 times, the original twice, paired by sentence, with 95% bootstrap intervals. These voices haven't had a held-out test yet.

| Voice                    | Naturalness (UTMOS, this / original) | Word errors (vs original) | Voice match (original vs itself) | Download | Speed\* |
| ------------------------ | ------------------------------------ | ------------------------- | -------------------------------- | -------- | ------- |
| Wren American · female   | 4.42 / 4.45                          | +0.16 pp same             | 0.86 (0.92)                      | 4.8 MB   | 80×     |
| Everly American · female | 4.35 / 4.43                          | −0.13 pp same             | 0.88 (0.94)                      | 4.8 MB   | 80×     |
| Hadley American · female | 4.47 / 4.50                          | +0.05 pp same             | 0.88 (0.94)                      | 4.8 MB   | 80×     |
| Bryony British · female  | 4.17 / 4.33                          | −0.31 pp same             | 0.86 (0.93)                      | 4.8 MB   | 80×     |
| Maeve British · female   | 4.39 / 4.44                          | +0.11 pp same             | 0.88 (0.94)                      | 4.8 MB   | 80×     |
| Miles American · male    | 4.26 / 4.37                          | −0.07 pp same             | 0.88 (0.93)                      | 4.8 MB   | 80×     |
| Trevor American · male   | 4.32 / 4.42                          | +0.13 pp same             | 0.85 (0.94)                      | 4.8 MB   | 80×     |
| Edwin British · male     | 4.22 / 4.39                          | −0.11 pp same             | 0.87 (0.94)                      | 5.9 MB   | 55×     |
| Hugh British · male      | 4.27 / 4.37                          | +0.16 pp same             | 0.88 (0.95)                      | 4.8 MB   | 80×     |

UTMOS predicts how natural speech sounds (1 to 5); every student sits 0.03 to 0.17 below its original. Word errors are Whisper-base's, capped at 3 per sentence; no student is significantly worse than its original. Voice match is speaker-embedding similarity to the original on the same sentence; in brackets, the original against a second take of itself. \*Realtime factor on one core of a desktop i7-14700K, single-threaded, relaxed SIMD, 200 test sentences. The scores are a machine's; your ears are the real test.

Do it yourself

## Run it on your own site

It's all static files: no server, no API key, no GPU. These are the release files byte for byte, with checksums.

| File                                                                                               | What it is                                                                                                     | Size   | SHA-256 |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------ | ------- |
| [v3-b851978a.pdn](https://mesmer.tools/paradee/v3/models/v3-b851978a.pdn)                         | Heart v3 (default): 0.98 MB total cold app (646 kB brotli), ~1,000× realtime on pdn v3                         | 930 kB |         |
| [v4-c37f4484.pdn](https://mesmer.tools/paradee/v3/models/v4-c37f4484.pdn)                         | Heart v4: 0.74 MB total cold app (405 kB brotli), ~1,326× realtime on pdn v3                                   | 578 kB |         |
| [v2g\_v3-07de65a4.pdn](https://mesmer.tools/paradee/v3/models/v2g_v3-07de65a4.pdn)                | Heart v2g+: highest quality on pdn v3 (1.29 MB brotli, ~547× realtime)                                         | 1.9 MB |         |
| [us.plx2](https://mesmer.tools/paradee/v3/frontend/us.plx2)                                       | Compact lossless US-English lexicon + built-in OOV phonemizer (250 kB brotli, no eSpeak needed)                | 488 kB |         |
| [paradee-web-v2.zip](https://cdn.mesmer.tools/paradee/paradee-web-v2.zip)                         | The v2 browser bundle: pdn v2 engine, v2f, v2f lite and v2g weights, misaki-lite, worker, player, example.html | 10 MB  |         |
| [paradee\_v2f\_lite.onnx](https://mesmer.tools/paradee/onnx/paradee_v2f_lite.onnx)                | v2f lite, the default here: v2f with a smaller text model                                                      | 2.6 MB |         |
| [paradee\_v2f\_lite\_noint8.onnx](https://mesmer.tools/paradee/onnx/paradee_v2f_lite_noint8.onnx) | v2f lite with fp32 compute                                                                                     | 2.6 MB |         |
| [paradee\_v2f.onnx](https://mesmer.tools/paradee/onnx/paradee_v2f.onnx)                           | v2f: best scores; 4-bit weights, int8 compute                                                                  | 3.4 MB |         |
| [paradee\_v2f\_noint8.onnx](https://mesmer.tools/paradee/onnx/paradee_v2f_noint8.onnx)            | v2f with fp32 compute, for WebGPU                                                                              | 3.4 MB |         |
| [paradee\_v2g.onnx](https://mesmer.tools/paradee/onnx/paradee_v2g.onnx)                           | v2g: smallest and fastest, streamable                                                                          | 2.3 MB |         |
| [paradee\_v2g\_noint8.onnx](https://mesmer.tools/paradee/onnx/paradee_v2g_noint8.onnx)            | v2g with fp32 compute, for WebGPU                                                                              | 2.3 MB |         |
| [config.json](https://mesmer.tools/paradee/onnx/config.json)                                      | Phoneme vocabulary and model facts                                                                             | 3 kB   |         |
| [tokenizer.json](https://mesmer.tools/paradee/onnx/tokenizer.json)                                | The same vocabulary for transformers.js / kokoro-js                                                            | 3 kB   |         |
| [hello.html](https://mesmer.tools/paradee/hello.html)                                             | One-file page that loads everything from mesmer.tools                                                          | 2 kB   |         |
| [say.mjs](https://mesmer.tools/paradee/say.mjs)                                                   | Node command line (needs the unzipped bundle)                                                                  | 1 kB   |         |
| [say.py](https://mesmer.tools/paradee/say.py)                                                     | Python with onnxruntime and misaki                                                                             | 1 kB   |         |

Every file inside the v3 bundle has its hash in [/paradee/v3/SHA256SUMS](https://mesmer.tools/paradee/v3/SHA256SUMS); v2 in [/paradee/v2/SHA256SUMS](https://mesmer.tools/paradee/v2/SHA256SUMS); ONNX in [/paradee/onnx/SHA256SUMS](https://mesmer.tools/paradee/onnx/SHA256SUMS). Check with `sha256sum -c SHA256SUMS`.

**Licences.** The models are Apache-2.0. They're derived from [Paradee-8M v1.1](https://huggingface.co/sahilmahendrakar/Paradee-8M-v1.1) by Sahil Mahendrakar (Apache-2.0), which is distilled from [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad (Apache-2.0); please keep both credits. The engine and JavaScript are Apache-2.0, and misaki's lexicons are Apache-2.0. The nine new voices are Apache-2.0 too, trained on the speech of [Phonon-31m-en](https://huggingface.co/gradium/phonon-31m-en) and [gradium/phonon-voices](https://huggingface.co/gradium/phonon-voices) by Gradium (both Apache-2.0); see [their notice](https://mesmer.tools/paradee/voices/LICENSES.md).

**No eSpeak NG needed in v3.** The v3 bundle ships a compact lossless US-English lexicon with built-in unknown-word phonemization (Apache-2.0, ~250 kB brotli). The legacy v2 bundle and Phonon voices still use misaki-lite's sharded lexicon (96.5% coverage) with optional eSpeak NG fallback (GPL-3.0-or-later, loaded via `espeakUrl` or `npm i phonemizer`).

## Credits

The voice is Paradee: [Paradee-8M v1.1](https://huggingface.co/sahilmahendrakar/Paradee-8M-v1.1) by Sahil Mahendrakar (Apache-2.0) is the model I started from, and it was distilled from [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad (Apache-2.0), whose af\_heart voice it speaks. Text goes through a JavaScript port of hexgrad's misaki phonemizer and its lexicons (Apache-2.0). Words outside the lexicon go through eSpeak NG (GPL-3.0-or-later), which your browser loads from jsDelivr only when it's needed. The comparisons use onnxruntime-web (MIT) from jsDelivr and the Kokoro-82M ONNX export by onnx-community. The v2 and v3 models, the pdn engine, the compact phonemizer and this page are mine.

The nine new voices are students of [Phonon-31m-en](https://huggingface.co/gradium/phonon-31m-en) by Gradium (Apache-2.0), which builds on Kyutai's Pocket TTS and Mimi codec. Eight learned from voices in [gradium/phonon-voices](https://huggingface.co/gradium/phonon-voices) (Apache-2.0), and Wren from the model's built-in voice. They are my own smaller models trained to sound like Phonon, not Phonon's weights, and they run on a build of pdn with a text side for them. Wren's sound model started from Paradee's Heart decoder. The voice descriptions paraphrase Gradium's catalogue. All voices on this page are synthetic: please don't use them to pass as a real person or to mislead listeners about who is speaking.

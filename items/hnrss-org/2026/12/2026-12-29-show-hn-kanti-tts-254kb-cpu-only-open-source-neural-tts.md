---
title: 'Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model'
link: https://kantiai.com/
source: hnrss-org
published: 2026-12-29T14:34:56Z
updated: 2026-12-29T14:34:56Z
first_seen: 2026-12-29T18:43:10.558313797Z
authors:
- saretup
summary: 'Kanti TTS is an open-source series of extremely small neural text-to-speech models that are optimized for clean and high quality speech of commonly used words. We are excited to launch preview of two of our models: Kanti Tiny (254 KB: 259,878 bytes) and Kanti Small (5.4 MB: 5,678,184 bytes, still in training and constantly improving. Free to try in the website and we will be launching it with open weights in the coming days.) The size includes the engine, dictionary and rules. Kanti models have no memory allocation, plain C99, 24 kHz output. You can try both models on our website (processes the audio on your own device, no telemetry). This release supports English text-to-speech application in one voice, and can be embedded and run literally anywhere (ESP32-C3, Raspberry Pi, Low-End Smartphones, Wearables, Toys, Browsers, Home Appliances, Alarms, Intercoms, Medical Devices etc). No GPU required. We are working on new tiny models with different voices and different languages too and will be launching them over the coming days! We''d love your feedback. We started working on this as a fun experiment wondering if we can get a tiny neural TTS model working on an ESP-8266, we were impressed ourselves by the quality of output we can get out of such a tiny sized model, and kept going full steam ahead! Github: https://github.com/kantiai/kanti-tts Hugging Face: https://huggingface.co/kantiml/kanti-tiny Comments URL: https://news.ycombinator.com/item?id=51104266 Points: 149 # Comments: 62'
content: extracted
html: 2026-12-29-show-hn-kanti-tts-254kb-cpu-only-open-source-neural-tts.html
remote_preview:
  url: https://kantiai.com/og-image.png
  alt: 'Kanti AI: type a sentence and hear it made in your browser. Neural speech for firmware.'
---

Neural speech\
*for firmware.*
---

Kanti Tiny is an open-source English voice that fits on a microcontroller. It’s 254 KB, engine included.

Design work

1 / 7

“I do the visual design, my partner does the technical design.”

Kanti Tiny · 254 KB 0.0 / 3.8s

[![](https://kantiai.com/board/c3-wide.webp)](https://kantiai.com/board/c3-wide.mp4)

## Kanti Tiny on an ESP32-C3

This is Kanti Tiny running on an ESP32-C3, wired to an LM386 amplifier and a small speaker. The speech you hear is generated on the chip itself.

The C3 needs about 6 seconds of work for each second of speech, so we cut the waiting out of the film.

Board in the film

ESP32-C3, 160 MHz

Time to make “Hello, I am Kanti.”

9.96 seconds

## Our earlier voice on an ESP8266

We also got an older voice running on an ESP8266, the Wi-Fi chip in a lot of cheap smart plugs. It takes 42 seconds to generate 1.6 seconds of speech.

What you hear is our earlier 16 kHz voice (240,790 bytes). It is not Kanti Tiny, and it isn’t in the repo.

Board in the film

NodeMCU V2, 160 MHz

Same sentence on an ESP32-C3

20.6 seconds

[Hear Kanti Tiny say your sentence](https://kantiai.com/#try) or [find your board](https://kantiai.com/#boards).

## Hear your sentence

The model runs in your browser, so the text you type never leaves your device. Once a voice has loaded you can go offline and keep using it.

Kanti Tiny

254 KB (259,878 bytes): voice, engine code, dictionary and rules. Open under Apache-2.0.

Kanti Small

5.4 MB (5,678,184 bytes): voice, dictionary and rules, without engine code. A larger voice. It loads only when you tap it.

Output

24 kHz mono. Both voices are plain C99, compiled to WebAssembly, and designed for ESP32-S3 class chips.

Reading

Labels and units can be read more than one way, so the page shows you the words it is about to say and lets you change them first.

Your sentence, in English 0 / 160

The live box needs JavaScript. The recordings above play without it.

### Memory while speaking

Kanti AI peak memory: 1.6 MB

eSpeak NG peak memory: 3.4 MB

Flite SLT peak memory: 4.8 MB

KittenTTS Nano peak memory: 455 MB

Each square is 1 MB of peak memory for the whole process on an Apple M4 Mac while it speaks the sentence above, the median of five runs. Not a microcontroller figure.

Selected files, Mac memory peaks and listening scores
| System   | Files  | Peak    | Out of 10 |
| -------- | ------ | ------- | --------- |
| 0.23 MB  | 1.6 MB | Unrated |           |
| 0.83 MB  | 3.4 MB | Unrated |           |
| 3.51 MB  | 4.8 MB | Unrated |           |
| 24.69 MB | 455 MB | Unrated |           |

We haven’t run any of these four voices through our blind listening test yet.

The memory figures are for the whole process on an Apple M4 Mac, so don’t read them as what a board would need.

File totals exclude code, embedded word lists, browser text preparation, supporting libraries and working memory.

File sizes, methods and sources

We count [selected speech files and tables](https://kantiai.com/data/byte-manifest.json) in decimal bytes. Nano uses 108 times as much as Kanti AI, Flite 15 times as much and eSpeak NG 3.6 times as much. [How each clip was made](https://kantiai.com/data/compare-clips.txt).

### Kanti AI

Kanti Tiny, neural, pure C99

Speech data

0.23 MB (227,686 bytes): 189,893 B of voice weights, 2,417 B of lookup tables and 35,376 B of English pronunciation data. Program code is not counted. With it the voice takes 259,878 bytes.

Memory while speaking

1.6 MB peak for the whole desktop process (1,589,536 bytes). The engine itself keeps 501,932 bytes of working memory.

Listening score

Unrated. Kanti Tiny has yet to enter our blind listening test.

Source: [engine size report](https://kantiai.com/data/kanti-tiny2-stats.txt), [memory log, 25 Dec 2026](https://kantiai.com/data/peak-memory-tiny2-2026-12-25.txt), [browser check](https://kantiai.com/data/kanti-tiny2-browser.json), [CMU Pronouncing Dictionary license](https://kantiai.com/data/CMUDICT-LICENSE.txt).

### KittenTTS Nano

Neural, ONNX Runtime

Speech data

Nano 0.1: 24.69 MB, made of a 23.85 MB model file, a 0.01 MB voice file and the 0.83 MB English eSpeak NG pronunciation set.

Memory while speaking

455 MB peak for the whole Python process making the clip above (ONNX Runtime and G2P).

Listening score

Unrated.

Source: Hugging Face file sizes, [Nano 7d99aae](https://huggingface.co/KittenML/kitten-tts-nano-0.1/tree/7d99aae46867223af52d5ea16d076d8839ce1a2e); [memory log, 16 Dec 2026](https://kantiai.com/data/peak-memory-nano-clip-voice.txt).

### Flite SLT

Statistical parametric (CLUSTERGEN), no neural network

Speech data

3.51 MB (3,509,139 bytes): the cmu\_us\_slt voice (2,872,422 B), the CMU pronunciation lexicon and letter-to-sound rules (574,090 B) and US English text tables (62,627 B), counted as data compiled into Flite 2.2. Program code is not counted.

Memory while speaking

4.8 MB peak for the whole flite command line process.

Listening score

Unrated.

Source: Flite 2.2 (cmuflite.org, Homebrew build), voice slt; [memory log, 16 Dec 2026](https://kantiai.com/data/peak-memory-flite-2026-12-16.txt).

### eSpeak NG

Rule-based formant synthesizer, no neural network

Speech data

0.83 MB (827,481 bytes): English dictionary, phoneme tables and intonation. The program library file is another 0.52 MB, not counted.

Memory while speaking

3.4 MB peak for the whole espeak-ng command line process.

Listening score

Unrated. Compare the consonants in “technical design”.

Source: espeak-ng 1.52.0 files, voice en-us; [memory log, 16 Dec 2026](https://kantiai.com/data/peak-memory-2026-12-16.txt).

Each peak is the median of five runs on the sentence above, including runtime overhead.

## When does a name change?

If you know every phrase in advance, you can ship recordings. You need text to speech when someone can type a name you’ve never seen.

### Known at the factory

“Probe two, minus three degrees.”

You can record the numbers and the fixed phrases before you ship.

### Known at setup

“Potting shed, minus three degrees.”

The phone app used for setup can record the room name and save it to the device.

### Chosen in the field

“Ari’s fig cuttings, minus three degrees.”

Someone types a new label on the device itself, so there is nothing to play back. Try this one, then type your own.

## Will it run on my board?

Kanti Tiny needs about 0.5 MB of RAM. Its ESP32-C3 build needs 287 KB. The ESP32-C3 is the only real board we have run it on so far, so the speeds for the others are estimates.

[All boards and numbers in one table](https://github.com/kantiai/kanti-tts/blob/main/docs/BOARDS.md). If you try one, [tell us how it went](https://github.com/kantiai/kanti-tts/issues).

Your board

### ESP32-S3 N16R8

Kanti Tiny fits.

It may keep up with speech on two cores. Estimate: 0.56 to 0.97 seconds of work for each second of speech.

Its output matched the desktop build in an emulator of the ESP32-S3 with 8 MB of PSRAM.

### Arduino Nano ESP32

Kanti Tiny fits.

It may keep up with speech on two cores. Estimate: 0.56 to 0.97 seconds of work for each second of speech.

Its output matched the desktop build in an emulator of the ESP32-S3 with 8 MB of PSRAM.

### ESP32-S3 N8R2

Kanti Tiny fits.

It may need a short buffer on two cores. Estimate: 0.60 to 1.09 seconds of work for each second of speech.

Its output matched the desktop build in an emulator of the ESP32-S3 with 2 MB of PSRAM.

### ESP32 with PSRAM (WROVER)

Kanti Tiny fits.

Expect a pause before each line. Estimate: 5.0 to 23 seconds of work for each second of speech.

Its output matched the desktop build in an emulator of the ESP32 with 4 MB of PSRAM.

### ESP32-P4 with PSRAM

Kanti Tiny fits.

It keeps up with speech. On an Olimex ESP32-P4-PC it needs 0.50 seconds of work for each second of speech, on two cores with the vector unit.

Nico Cesar wrote that code and measured it on their board. All 50 test sentences matched the desktop build.

### Raspberry Pi Pico 2, Arm cores

Kanti Tiny fits.

Expect a pause before each line. Estimate: 7.9 to 33 seconds of work for each second of speech.

Its output matched the desktop build, but we only emulated the processor (Cortex-M33), not the whole board.

### Raspberry Pi Pico 2, RISC-V cores

Kanti Tiny fits.

Expect a pause before each line. Estimate: 14 to 85 seconds of work for each second of speech.

Its output matched the desktop build, but we only emulated the processor (32-bit RISC-V), not the whole board.

### Teensy 4.1

Kanti Tiny fits.

Expect a pause before each line. Estimate: 1.4 to 7.2 seconds of work for each second of speech.

Its output matched the desktop build, but we only emulated the processor (Cortex-M7), not the whole board.

### NUCLEO-H743ZI2

Kanti Tiny fits.

Expect a pause before each line. Estimate: 1.8 to 8.9 seconds of work for each second of speech.

Its output matched the desktop build, but we only emulated the processor (Cortex-M7), not the whole board.

### ESP32-C3

Kanti Tiny fits.

We have run it on a real board. It took 9.96 seconds to generate “Hello, I am Kanti.”, and the samples matched the desktop build. Expect a pause before each line.

Use the separate C3 build, which doesn’t need PSRAM.

### ESP32-S3 without PSRAM (N8)

Kanti Tiny fits.

It fits if the tables are read from flash. We don’t know how fast it is yet.

Its output matched the desktop build in an emulator of the ESP32-S3 without PSRAM.

### ESP32 without PSRAM (WROOM)

Kanti Tiny needs more memory.

The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.

The version of this board with PSRAM has enough.

### ESP32-C6

Kanti Tiny needs more memory.

The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.

### ESP8266 NodeMCU

Kanti Tiny needs more memory.

The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.

The ESP8266 film on this page uses our earlier 16 kHz voice, which isn’t in the repo.

### Raspberry Pi Pico, Pico W

Kanti Tiny needs more memory.

The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.

### STM32F407 Discovery

Kanti Tiny needs more memory.

The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.

### nRF52840 DK

Kanti Tiny needs more memory.

The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.

### Arduino Uno R4 Minima

Kanti Tiny needs more memory.

The code in the repo needs about 0.5 MB of RAM, and this board doesn’t have that much.

## Build it yourself

You’ll need macOS or Linux with a C99 compiler and make. The last command writes your sentence to `kanti.wav`.

```
git clone https://github.com/kantiai/kanti-tts
cd kanti-tts
make kanti
./kanti "Your coffee is ready." kanti.wav
```

Code

[kantiai/kanti-tts](https://github.com/kantiai/kanti-tts) on GitHub. The C engine, the weights, the word rules and 50 test sentences.

Packages

`pip install kanti-tts` for Python, `npm install kanti-tts` for web pages and Node. Examples are in [kanti-sdk](https://github.com/kantiai/kanti-sdk).

Weights

[kantiml/kanti-tiny](https://huggingface.co/kantiml/kanti-tiny) on Hugging Face. Packed for the engine, and as 32-bit floats in safetensors.

Licence

Apache-2.0 for the code and the weights. Free in products you sell. Ship the NOTICE and CMUDICT-LICENSE files with it.

Bugs

If it says a word wrong, [open an issue](https://github.com/kantiai/kanti-tts/issues) with the sentence you typed. For a build error, add your compiler and system.

Contribute

Send a pull request. Run `make test` first: it speaks the 50 sentences and compares every sample.

Kanti Small

You can play it on this page. Its open weights are coming in the next days.

## Questions

If yours isn’t here, open an issue on GitHub or write to desk@kantiai.com.

What is inside the 254 KB?

Everything Kanti Tiny needs to turn English text into sound, 259,878 bytes on an ESP32-S3: 189,893 bytes of voice weights, 2,417 of lookup tables, 35,376 of English pronunciation data and 32,192 of program code. Without the code it is 227,686 bytes of speech data, which is what the [comparison](https://kantiai.com/data/byte-manifest.json) counts for every system.

Is it open source?

Kanti Tiny is: engine, weights and word rules under Apache-2.0, on [GitHub](https://github.com/kantiai/kanti-tts) and [Hugging Face](https://huggingface.co/kantiml/kanti-tiny). You can sell products with it. Kanti Small is next: you can play it here now, and its open weights are coming in the next days.

Can I hear my own sentence?

Yes. [Type it in the box above](https://kantiai.com/#try). Keep this tab open after a voice loads to try more lines offline. Up to 160 characters at a time.

Is the browser demo the same model as the firmware?

The browser runs the same C99 engine and the same weights. Kanti Tiny’s 282,590-byte WebAssembly module ships inside a 379,031-byte script. All 50 test sentences matched the desktop build sample for sample, in both voices. Firmware needs its own input handling and audio buffers.

How do I correct a name or a reading?

After a number, C, F, V and W usually mean degrees Celsius, degrees Fahrenheit, volts and watts. “Heat to 60C” gives a temperature. “Room 4C” names a room. “Pump 2A” names a pump. “Output 5V, 2A” gives volts and amps. Tap a highlight marked ⇄ to switch between a label and a quantity. Choose Edit reading to change the words yourself. Use “2 A” or “two amps” for current. “Valve-12” is a name. Use “Valve -12” for a negative reading. Case matters for units. TB means terabytes and Tb means terabits. Spell out unfamiliar units.

What am I hearing in the seven recordings?

Each caption, spoken by Kanti Tiny and by Kanti Small, straight from the engine at 24 kHz, 16-bit. We adjusted each recording to −20 LUFS to match the [comparison clips](https://kantiai.com/data/compare-clips.txt).

What should I measure?

Build the same firmware with and without speech, then compare flash, peak RAM and the time to first sound on your board. When you listen, the mistakes worth looking for are a missing minus sign, a code read out as a number, and a final consonant that gets lost.

How do I try it on my own board?

Choose ten phrases your device must get right and type them in the box above. [See if your board has room](https://kantiai.com/#boards), then follow the [ESP32-S3 build notes](https://github.com/kantiai/kanti-tts/blob/main/docs/ESP32-S3.md). If you get stuck, [open an issue](https://github.com/kantiai/kanti-tts/issues) or write to desk@kantiai.com.

---
title: 'FLAME: Modified LAME MP3 encoder'
link: https://github.com/marcoarment/flame
source: hnrss-org
published: 2026-12-18T01:47:45Z
updated: 2026-12-18T01:47:45Z
first_seen: 2026-12-20T06:05:12.582775483Z
authors:
- josephduffy
summary: 'https://mastodon.social/@marcoarment/117804529493248057 Comments URL: https://news.ycombinator.com/item?id=50945868 Points: 163 # Comments: 65'
content: extracted
html: 2026-12-18-flame-modified-lame-mp3-encoder.html
remote_preview:
  url: https://opengraph.githubassets.com/9bef234a82e83ef1e532c581bd2d999094c0404e36e5e54e8c8b6d7034bbf9ed/marcoarment/flame
  alt: Forecast's modifications to the LAME MP3 encoder. Contribute to marcoarment/flame development by creating an account on GitHub.
---

FLAME is [Forecast](https://overcast.fm/forecast)’s modifications of the [LAME](https://lame.sourceforge.io/) MP3 encoder, optimized for podcasts.

FLAME achieves a significant leap in quality, especially in the 64–128 kbit/s range. The output is standard CBR MP3, playable by everything, everywhere.

This repository contains the source for Forecast’s `libmp3lame.dylib`. FLAME’s modifications and most of this documentation were written by AI.

### FLAME quality compared to LAME

For each of the cross-codec measures (outlined in greater detail below), we estimate the bitrate at which stock LAME reaches the same mean score on the same material. The graph shows the median of those estimates:

![Estimated equivalent stock LAME bitrate by target bitrate on the balanced set](https://github.com/marcoarment/flame/raw/main/benchmarks/equivalent-bitrate-light.svg)

[Download the interactive comparison](https://raw.githubusercontent.com/marcoarment/flame/main/FLAME-COMPARISON.html) and open it in a browser, or open [the file in this repository](https://github.com/marcoarment/flame/blob/main/FLAME-COMPARISON.html) locally.

In short:

- FLAME effectively matches LAME's 128k quality at 96k, and is extremely competitive even at 80k and 64k.
- FLAME closes much of the gap between MP3 and the much more advanced [Opus](https://opus-codec.org/), while still generating standard MP3 files.

The vast majority of major podcasts are encoded at 128k today.

With FLAME, they can perceptually match their current quality at 96k, and most listeners wouldn't notice any difference at 80k. Speech podcasts without complex stereo music even encode well at 64k.

And it's faster, too.

## Using FLAME

FLAME is the built-in encoder in [Forecast](https://overcast.fm/forecast) already.

Or with the command-line encoder built from this repository, encode a 64 kbps podcast with

```shell
lame/frontend/lame --cbr -b 64 input.wav output.mp3
```

FLAME is enabled by default for CBR encoding—no extra flags or library calls are needed. For example, these settings encode stereo PCM at 44.1 kHz.

```c
lame_t enc = lame_init();
lame_set_in_samplerate(enc, 44100);
lame_set_num_channels(enc, 2);
lame_set_mode(enc, JOINT_STEREO);
lame_set_VBR(enc, vbr_off);
lame_set_brate(enc, 64);
lame_init_params(enc);
```

The CLI, library and Forecast share the same CBR defaults, selected from the bitrate, output channel count and sample rate during `lame_init_params()`. Explicit settings take precedence, including zero-valued overrides. Forecast separately handles tags, progress and reservoir resets when joining independently encoded segments.

At 44.1 and 48 kHz, FLAME keeps the input sample rate and runs its quantizer through 160 kbps per output channel. Input above 48 kHz is resampled to 48 kHz, or to 44.1 kHz if it is a multiple of that, and encoded the same way. Input below 44.1 kHz is left to LAME’s standard encoder. At 32 kHz or above that bitrate per channel it uses the fallback CBR loop (the `"enabled"` option allows explicit quantizer activation at 32 kHz, or setting `"enabled"` to `0` disables FLAME and restores LAME’s standard CBR defaults). VBR and ABR modes are unchanged.

## What FLAME changes in LAME

- **Default CBR tuning.** `lame_init_params()` applies FLAME’s CBR defaults automatically for `vbr_off`, covering frequency cutoffs, masking, transient detection, joint stereo, noise shaping and the reservoir.
- **Rate–distortion optimization.** The quantizer estimates the bit cost and audible error of multiple ways to encode each frequency band. It searches global gain, scalefactors, rounding, subblock gains and other coding choices together, sharing a bit budget across channels and both granules of the frame.
- **48 frames of lookahead.** A dynamic program estimates how much each byte in the MP3 bit reservoir will help later frames. This lets the encoder save bits during easy passages for difficult sounds such as the start of a theme song.
- **Exact Huffman costs.** The encoder checks the cost of changing individual coefficients, pairs and groups of four. It can complete sparse `count1` groups, trim trailing zeros, reconsider region boundaries and refine short blocks.
- **Scalefactor representation.** FLAME checks whether shorter scalefactor representations free more bits. It can also search for scalefactors the two granules can share using MP3’s `scfsi` flags, but this is off by default: a decoder that starts mid-stream, as after a seek, can skip the first granule and apply stale scalefactors to the second, which in FFmpeg and Chrome produces bursts well above full scale.
- **Perceptual weighting.** The error model accounts for tonality, masking across frequency bands, and how far noise lies above or below the masking threshold. It penalizes conspicuous gaps in the spectrum and rapid switching between coded and silent bands.
- **Speech and stereo.** The encoder can move bits from a nearly silent stereo difference channel to the center. It also supports frequency-dependent mid/side decisions and energy-preserving folding of high-frequency stereo information where the channel balance permits.
- **Transients.** Attack detection and handling of start and stop windows let the encoder respond to short, sharp sounds while retaining frequency resolution elsewhere. Mixed long and short blocks are available but off by default, because Chrome’s MP3 decoder renders them as full-scale bursts.
- **Treble detail.** For diffuse sounds such as cymbals, FLAME can preserve energy across a band even when it cannot represent every coefficient accurately. It uses sparse groups of four, temporal dithering and separate treatment for short blocks. At 64 and 80 kbps stereo this also applies to the side channel.
- **High tuning for stereo.** At 64 and 80 kbps, at 44.1 and 48 kHz, the preset concentrates diffuse treble energy on stronger coefficients, protects the midrange and gives extra weight to frequencies above 12 kHz, especially in the side channel. Requested low-pass cutoffs are 18.5 and 19 kHz respectively, with a 1 kHz transition. These cutoffs do not guarantee audible detail all the way to those frequencies.
- **Optional neural weighting.** The source includes a multiscale convolutional model trained on podcast material, with separate predictions for stereo and reservoir allocation. The shared preset leaves neural weighting off.
- **Decoder compatibility.** For CBR frames where a tiny final granule could trigger error concealment in mpg123, FLAME retries allocation with four bytes of headroom.
- **ARM acceleration.** NEON routines accelerate psychoacoustic analysis, transforms, quantization and the bit search. The universal macOS build also includes LAME’s Intel SIMD routines, and on Intel FLAME’s quantizer runs the same vector code as on ARM, compiled to SSE, so both make the same decisions up to floating-point rounding.
- **Library controls.** The [public header](https://github.com/marcoarment/flame/blob/main/lame/include/lame.h) exposes tuning for high-frequency masking, near-mono side reduction, short-block thresholds, noise shaping and the CBR bit budget. The [quantizer source](https://github.com/marcoarment/flame/blob/main/lame/libmp3lame/flame_quant.h) describes the search and lookahead in detail.

## Detailed quality comparison

The test covers **271 excerpts and 3,958 encodes**. The charts below use a balanced set of 24 uncompressed stereo excerpts, eight each of speech, music and speech over music. FLAME and stock LAME 4.1 beta 1 use joint stereo CBR at quality 2 and the original 44.1 or 48 kHz sample rate. Apple MP3 uses Compressor 6.0 with CBR and joint stereo enabled at the same sample rate. Opus 1.6.1 uses VBR at complexity 10. We tested these four encoders at all 14 standard MPEG-1 Layer III bitrates from 32 to 320 kbps. Apple HE-AAC v1 covers 32 through 80 kbps.

The page also reports three groups separately at **64 and 80 kbps**.

| Group                | Excerpts | What it measures                                                       |
| -------------------- | -------- | ---------------------------------------------------------------------- |
| WAV and FLAC library | 133      | One passage per source file                                            |
| Stereo width         | 9        | Narrow, intermediate and wide stereo passages from a 48 kHz mix        |
| Top 500 podcasts     | 105      | The additional loss from encoding an already compressed feed MP3 again |

For the Top 500 group, the reference is decoded podcast audio. That test cannot measure any damage from the first compression. The results describe our collection, which includes material used during encoder development. They are objective estimates, and small differences may be inaudible.

### Cross-codec measurements

ViSQOL Audio estimates perceived quality. CDPAM estimates perceptual distance. Log-spectral distance (LSD) measures changes in the spectral envelope. Magnitude Bark noise-to-mask ratio (NMR) estimates how large spectral errors are relative to masking. Each measure has different limits. For example, the CDPAM input sample rate is 22.05 kHz, so it cannot directly evaluate the highest octave.

![ViSQOL, CDPAM, spectral envelope error and magnitude Bark noise-to-mask ratio on the balanced set](https://github.com/marcoarment/flame/raw/main/benchmarks/quality-metrics-light.svg)

| Target  | Encoder    | ViSQOL ↑ | CDPAM ×1,000 ↓ | LSD (dB) ↓ | Mag. NMR (dB) ↓ |
| ------- | ---------- | -------- | -------------- | ---------- | --------------- |
| 64 kbps | FLAME      | 4.238    | 30.89          | 2.57       | -1.54           |
| 64 kbps | Stock LAME | 2.863    | 65.01          | 8.53       | 0.69            |
| 64 kbps | Apple MP3  | 3.701    | 64.94          | 6.87       | 0.93            |
| 64 kbps | Opus       | 4.524    | 18.78          | 1.32       | -3.61           |
| 64 kbps | HE-AAC     | 4.425    | 44.44          | 1.99       | -1.63           |
| 80 kbps | FLAME      | 4.381    | 18.09          | 1.52       | -3.75           |
| 80 kbps | Stock LAME | 3.561    | 30.94          | 4.75       | -1.40           |
| 80 kbps | Apple MP3  | 4.145    | 26.37          | 3.81       | -1.08           |
| 80 kbps | Opus       | 4.561    | 14.75          | 1.04       | -5.25           |
| 80 kbps | HE-AAC     | 4.442    | 40.15          | 1.34       | -2.92           |

On the balanced set, FLAME’s combined estimate is **87 kbps** at 64 kbps and **105 kbps** at 80 kbps on the stock LAME scale.

### How often does FLAME score better than stock LAME?

Each cell counts the clips where FLAME scored strictly better at the same bitrate. Ties are excluded. The interactive page also shows ties and losses and lets you choose a different comparison encoder.

| Group              | Target  | Clips | ViSQOL | CDPAM | LSD | Mag. NMR |
| ------------------ | ------- | ----- | ------ | ----- | --- | -------- |
| Balanced           | 64 kbps | 24    | 24     | 22    | 24  | 24       |
| Balanced           | 80 kbps | 24    | 24     | 21    | 24  | 24       |
| WAV / FLAC library | 64 kbps | 133   | 133    | 92    | 133 | 133      |
| WAV / FLAC library | 80 kbps | 133   | 133    | 115   | 132 | 133      |
| Stereo width       | 64 kbps | 9     | 9      | 4     | 9   | 9        |
| Stereo width       | 80 kbps | 9     | 9      | 9     | 9   | 9        |
| Top 500 transcodes | 64 kbps | 105   | 105    | 86    | 105 | 104      |
| Top 500 transcodes | 80 kbps | 105   | 105    | 92    | 105 | 105      |

### MP3-only diagnostics

HAAQI, wideband PESQ and waveform Bark NMR compare FLAME, stock LAME and Apple MP3. They are excluded from the combined estimate. PESQ is designed for speech, and waveform NMR is sensitive to phase changes that a listener might barely notice.

![HAAQI, PESQ wideband and waveform Bark NMR for FLAME, stock LAME and Apple MP3](https://github.com/marcoarment/flame/raw/main/benchmarks/mp3-metrics-light.svg)

[Methods and reproduction](https://github.com/marcoarment/flame/blob/main/benchmarks/comparison/README.md) · [All group means](https://github.com/marcoarment/flame/blob/main/benchmarks/comparison/means.csv) · [Per-clip measurements](https://github.com/marcoarment/flame/blob/main/benchmarks/comparison/scores.csv) · [Sample manifest](https://github.com/marcoarment/flame/blob/main/benchmarks/comparison/samples.csv)

## Encoding speed

Speed is measured in multiples of real time on the same Apple M6. Higher is faster. Each figure is the median of five runs after a warm-up. The stereo test combines all three 44.1 kHz reels into one 253-second file. The mono test uses the 92-second speech reel.

FLAME, stock LAME and Opus include CLI startup and file I/O. Opus uses VBR at complexity 10. The MP3 encoders use CBR. Apple MP3 uses Compressor 6.0’s per-file processing time, which excludes batch submission, queueing and preflight.

![Encoding speed in multiples of real time for FLAME, stock LAME, Apple MP3 and Opus](https://github.com/marcoarment/flame/raw/main/benchmarks/encoding-speed-light.svg)

| Target          | FLAME  | Stock LAME | Apple MP3 | Opus   |
| --------------- | ------ | ---------- | --------- | ------ |
| 64 kbps stereo  | 213.4× | 187.3×     | 289.8×    | 164.8× |
| 80 kbps stereo  | 200.2× | 186.5×     | 276.5×    | 157.9× |
| 128 kbps stereo | 174.8× | 110.0×     | 284.6×    | 142.3× |
| 48 kbps mono    | 317.5× | 333.5×     | 386.6×    | 138.1× |
| 64 kbps mono    | 309.9× | 295.1×     | 334.5×    | 266.0× |

[Individual timings](https://github.com/marcoarment/flame/blob/main/benchmarks/comparison/timing.csv)

## Source and building

[`lame/`](https://github.com/marcoarment/flame/blob/main/lame) contains the complete modified source, based on [LAME 4.1 beta 1](https://svn.code.sf.net/p/lame/svn/trunk/lame) at SVN revision 7153. [CHANGES.patch](https://github.com/marcoarment/flame/blob/main/CHANGES.patch) contains the changes to that revision. Apply it with `patch -p1` in a clean checkout of r7153.

On macOS with Xcode’s command-line tools, run

```shell
./build-dylib.sh
```

This builds a universal x86\_64 and arm64 `libmp3lame.dylib` with install name `@executable_path/../Frameworks/libmp3lame.dylib`. To use your build in Forecast, replace the copy in `Forecast.app/Contents/Frameworks` and re-sign the app, for example with `codesign --force --sign - Forecast.app`.

To build the command-line encoder from a Git checkout, run

```shell
cd lame
sh configure --disable-shared --enable-static
make
```

## License

The LAME library and FLAME modifications are licensed under the GNU Library General Public License, version 2 or, at your option, any later version. See [COPYING](https://github.com/marcoarment/flame/blob/main/COPYING).

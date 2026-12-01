---
title: 'Show HN: Device, a free open-source DAW for Mac, Windows and Linux'
link: https://devicedaw.github.io/
source: hnrss-org
published: 2026-11-30T19:18:14Z
updated: 2026-11-30T19:18:14Z
first_seen: 2026-12-01T03:02:15.347658538Z
authors:
- devicedaw
content: extracted
html: 2026-11-30-show-hn-device-a-free-open-source-daw-for-mac-windows-and.html
remote_preview:
  url: https://devicedaw.github.io/assets/social-preview.png
  alt: Device, an open-source digital audio workstation. Your studio. No subscription.
---

Your studio.\
No subscription.
---

Record, write, arrange and mix whole songs. Free and open source, for Mac, Windows and Linux.

Version 0.5 · Free for good

![Device with a whole song in the arrangement: drums, bass, keys, lead, vocal and FX tracks across intro, verse, chorus, break and outro sections, with the lead's Synth open below.](https://devicedaw.github.io/assets/shots/song-2880.webp)

## Everything a song needs.

### Write

Draw notes in the piano roll, then quantize, transpose or humanize them and paint in dynamics. Or plug in a MIDI keyboard and record what you play.

![The lead's hook in the piano roll: a melody of short notes across four bars, with quantize, humanize and legato tools above.](https://devicedaw.github.io/assets/shots/close-pianoroll.webp)

### Record

Count in, loop a section and every pass becomes a take. Pick the best one or comp the best parts together, and takes land on the beat you played.

![A vocal take recording into the break of the song: the new clip shows red on the Vocal track as the playhead moves.](https://devicedaw.github.io/assets/shots/close-recording.webp)

### Shape

Start from a synth, sampler or drum rack, then reach for compression, EQ, saturation, reverb, delay and pitch correction.

![The Tuner reading C4 beside a Spectrum analyser showing the vocal's harmonics.](https://devicedaw.github.io/assets/shots/close-analyzers.webp)

### Automate

Right-click any knob and choose Automate, or just move it while you record. An LFO can wobble any setting.

![An LFO in sync mode with a sine shape, sending a quarter-note wobble to an Auto Filter.](https://devicedaw.github.io/assets/shots/close-lfo.webp)

### Mix

Faders, groups and reverb and delay returns. Plugins that add delay are compensated automatically, so everything stays in time.

![Mixer channel strips for drums, bass, keys, lead, vocal and FX, each with sends, a pan knob and a fader.](https://devicedaw.github.io/assets/shots/close-mixer.webp)

### Export

Bounce the mix, every track as a stem or a seamless loop, as WAV or MP3. Undo covers every edit on the way.

![The export dialog set to stems: six 24-bit WAV files at 48 kHz, one per track.](https://devicedaw.github.io/assets/shots/close-export.webp)

44 instruments and effects.\
All included.
---

Every one comes with Device, with presets to start from, and every knob can be automated. Bring your own plugins too: Audio Units on Mac, and VST3 and CLAP everywhere.

### Instruments

- Synth
- Sampler
- Drum Rack
- Pad Sampler

### Dynamics

- Compressor
- Character Compressor
- Multiband Compressor
- Glue Compressor
- Limiter
- Mastering Limiter
- Gate
- Transient Shaper
- Utility
- Stereo Widener

### EQ and filter

- Channel EQ
- Character EQ
- Auto Filter

### Saturation

- Distortion
- Tape Saturation
- Soft Clipper
- Bit Crusher

### Modulation

- Chorus
- Flanger
- Phaser
- Tremolo
- Auto-Panner
- Ring Mod
- Character Mod
- Trance Gate
- Shaper

### Time and space

- Delay
- Echo
- Reverb
- Grains

### Restoration

- De-Noiser
- De-Hummer
- De-Clipper
- De-Esser

### Pitch and analysis

- Pitch Shifter
- Pitch Corrector
- Tuner
- Spectrum

### Modulators

- LFO
- Chain

## Free, and it stays free.

- ### No subscription

  No monthly fee, no paid upgrades and no account to sign in to. Everything on this page is in the one free version.

- ### Open source

  No company can raise the price, lock your songs away or switch it off. Anyone can read the code.

- ### Never locked in

  Export stems and MIDI, or a whole Ableton Live set with its returns and sends. Your music goes wherever you go next.

## Questions

Is Device really free?

Yes. There's no subscription, no paid edition and no account. Device is open source under the AGPL, so it stays free.

Is it finished?

Not yet. Device is pre-alpha: you can make whole songs with it, but a few things are still missing and the project format may change, so keep copies of anything you care about. The [status table](https://github.com/devicedaw/device#status) is always the latest word.

Which computers does it run on?

macOS 13 or later on Apple silicon or Intel, Windows on x64, and Linux on x64 or ARM64 with X11 or Wayland. Every version has the same features.

Can I use my own plugins?

Yes: Audio Units on Mac, and VST3 and CLAP on every system. Device checks new plugins in the background, so one that crashes is set aside instead of taking your session down with it.

Can I take my songs to another studio?

Export the mix or every track as a stem in WAV or MP3, save MIDI, or open the whole project in Ableton Live with its returns and sends.

Can I build it myself?

If you're comfortable with developer tools, run the newest code from the source. The [build guide](https://github.com/devicedaw/device/blob/main/docs/building.md) lists what to install on each system.

```
git clone https://github.com/devicedaw/device.git
cd device
cargo run --release -p dstudio-app -- --demo
```

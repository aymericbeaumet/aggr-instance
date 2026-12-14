---
title: 'MacBooks can feel what you type: read keystrokes from the built-in motion sensor'
link: https://github.com/ds-kimi/keytremor
source: hnrss-org
published: 2026-12-14T20:43:21Z
updated: 2026-12-14T20:43:21Z
first_seen: 2026-12-14T23:15:42.436311518Z
authors:
- daRealDodo
content: extracted
html: 2026-12-14-macbooks-can-feel-what-you-type-read-keystrokes-from-the.html
remote_preview:
  url: https://opengraph.githubassets.com/736dc3df2753e6417e2ff339d062a05b608b7ea28258113eaae6f5bcf510893c/ds-kimi/keytremor
  alt: 'Your MacBook can feel what you type: reads keystrokes from the built-in motion sensor (accelerometer + gyroscope). A browser game, the full evaluation, and defenses. - ds-kimi/keytremor'
---

**Your MacBook can feel what you type.**

Every keystroke shakes the laptop a tiny bit. Apple Silicon MacBooks have a motion sensor inside (an accelerometer and a gyroscope) that any app can read, with no permission prompt. keytremor trains a small neural network on those vibrations and reads your typing back from them. No microphone. No camera. No keylogger.

[![keytremor reading keystrokes from a MacBook's motion sensor in real time](https://github.com/ds-kimi/keytremor/raw/main/docs/media/demo.gif)](https://github.com/ds-kimi/keytremor/blob/main/docs/media/demo.gif)

> The red line is the laptop's motion sensor, live. Each spike is one keystroke, and the tag above it is the letter the model read from that spike alone. This clip replays a real typing session the model never trained on: it read the Declaration of Independence back as *"that they are endowed by their creator with"*.

|           |                                                                                 |
| --------- | ------------------------------------------------------------------------------- |
| **87.9%** | of characters recovered from vibrations, on typing sessions the model never saw |
| **68%**   | of keys guessed right on the first try. Guessing blindly gets **3%** (31 keys)  |
| **0**     | permission prompts. A normal app reads the sensor at **800 times a second**     |
| **3 min** | of your typing unlocks the game. 15 minutes reads you much better               |

## The 30-second version

1. Pressing a key flexes and twists the laptop's body by a few hundredths of a g.
2. The motion sensor inside the MacBook records that at 800 Hz. On macOS 26 any app can read it: no root, no prompt, nothing in Privacy settings.
3. Each key sits at a different spot on the chassis, so each key twists the laptop a little differently. The gyroscope picks up the twist; the accelerometer picks up the tap.
4. A small residual neural network learns what each of your keys feels like from a few minutes of your typing.
5. After that, it guesses each new key from its 130 ms of vibration. A language model then turns the guesses into words.

## Try it

You need an Apple Silicon MacBook (M2 or later), Python 3.11+ and the Xcode command line tools.

```shell
git clone https://github.com/ds-kimi/keytremor && cd keytremor
make venv helpers
.venv/bin/keytremor play
```

Your browser opens the game:

1. **Teach it**: type the sentences on screen, mistakes and all. 3 minutes unlocks the game; **15 minutes is recommended**, because the model improves a lot with more of your typing (the full evaluation above used about 1,200 keystrokes per session, 7 sessions).
2. **It learns** (about 10 seconds on the Mac's GPU).
3. **Play**: type anything. Your keys appear on top, the sensor's guesses below, in white when right and red when wrong. The big number is how much of your typing it is reading.

Expect less than the evaluation numbers after a short teaching round: they come from about 30 minutes of recorded typing (7 sessions). "Teach it more" adds another round, and every round you type is kept and used.

Everything runs on your Mac. Nothing is uploaded, and your recordings stay in `data/` (gitignored). In the default mode the game uses your keyboard only to know *when* a key went down, so the display lines up; *which* key it was comes from the motion sensor alone. `keytremor play --sensor-only` finds the keystrokes from the vibrations too (harder: it misses some).

[![The game: what you typed on top, what the motion sensor read below, the score on the right](https://github.com/ds-kimi/keytremor/raw/main/docs/media/hero.png)](https://github.com/ds-kimi/keytremor/blob/main/docs/media/hero.png)

## How well it works

One typist, one MacBook Air M5, 17,458 labelled keystrokes over 12 short sessions on a desk, a lap and a towel. **Every number is measured on whole sessions the model never trained on** (leave one session out), which is the honest setting: a new day, a new posture.

| sensor channels               | right key, 1st guess | in top 3  | characters after the language model |
| ----------------------------- | -------------------- | --------- | ----------------------------------- |
| accelerometer only            | 38.4%                | 63.9%     | 55.4%                               |
| **accelerometer + gyroscope** | **67.9%**            | **88.3%** | **87.9%**                           |
| guessing blindly              | 3.2%                 | 9.7%      |                                     |

7 sessions recorded both sensors (8,212 keystrokes); same folds, same model, same seeds for both rows.

**Is the gyroscope gain real?** It is large (+29.5 points), so it was audited for leakage ([`results/gyro_audit.json`](https://github.com/ds-kimi/keytremor/blob/main/results/gyro_audit.json), [`scripts/gyro_audit.py`](https://github.com/ds-kimi/keytremor/blob/main/scripts/gyro_audit.py)):

| control                                                   | right key, 1st guess |
| --------------------------------------------------------- | -------------------- |
| gyroscope only, no accelerometer                          | 66.6%                |
| gyroscope moved 7.3 s out of line with the keys           | 35.2% (gain gone)    |
| gyroscope shuffled between keystrokes of the same session | 35.0% (gain gone)    |

The gyroscope's gain disappears the moment it stops lining up with the keystrokes, so it comes from the keystrokes themselves, not from a timing or session artefact. The gyroscope is simply the better sensor here: the chassis *twists* differently for every key position.

Easier setting, for comparison with papers that split keystrokes at random (so the test session is also in training): **94.0%** of characters recovered. Never the headline.

Full report with confusion matrices, learning curves and per-surface numbers: [`reports/attack.md`](https://github.com/ds-kimi/keytremor/blob/main/reports/attack.md).

## What is in here

| command               | what it does                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| `keytremor play`      | the browser game above                                                                           |
| `keytremor record`    | record the sensor and your keystrokes while you type prompts (for research)                      |
| `keytremor eval`      | the full evaluation: kNN, CNNs, gradient boosting, nested model selection by session             |
| `keytremor live`      | the same decoder as a terminal app                                                               |
| `keytremor whoreads`  | **defense:** list every process that has the motion sensor open, no root needed                  |
| `keytremor shield`    | **defense (experimental):** jam the sensor by buzzing the trackpad's haptic motor while you type |
| `keytremor leakcheck` | how much your setup leaks                                                                        |

The sensor and keyboard are read by three small Swift helpers in `swift/` (`make helpers`). They stamp everything with the same clock, `mach_absolute_time`, so vibrations and keys line up to the millisecond. The machine learning is Python (PyTorch, scikit-learn).

The haptic jamming modes (noise, burst, decoy, sync) are implemented and safety-governed (strength capped, at most 50% duty cycle, kill switch: `keytremor stop`), but **not yet measured** against an attacker who retrains with the jamming on. Treat them as a starting point, not as protection.

## Threat model and limits

- The attacker is ordinary code running as you: an app, a script, a package dependency. On macOS 26.6.2 that is enough to read both motion sensors.
- It needs labelled typing from the same person on the same laptop to train on. Whether one person's model reads another person's typing is not measured yet (one typist so far).
- Numbers are from one MacBook Air M5. Other models and newer macOS versions may differ; please open an issue with yours.
- This is research: the attack was published by [BRUTUS](https://arxiv.org/abs/2609.21569) without code. keytremor is an independent, open implementation so the risk and the defenses can be measured in the open. See [`docs/disclosure.md`](https://github.com/ds-kimi/keytremor/blob/main/docs/disclosure.md).

**Only run it on your own typing, on your own Mac.**

## Credits

- BRUTUS, "Et Tu, MacBook?" ([arXiv:2609.21569](https://arxiv.org/abs/2609.21569)), for describing the attack.
- [olvvier/apple-silicon-accelerometer](https://github.com/olvvier/apple-silicon-accelerometer) and [taigrr/apple-silicon-accelerometer](https://github.com/taigrr/apple-silicon-accelerometer) (MIT) for the sensor's device and report layout.
- [os6/nospeaker](https://github.com/os6/nospeaker) (MIT) for driving the trackpad's haptic motor.
- The language model's word list comes from public-domain Project Gutenberg books ([`corpus/README.md`](https://github.com/ds-kimi/keytremor/blob/main/corpus/README.md)).

## Cite

```text-bibtex
@software{keytremor,
  title  = {keytremor: reading keystrokes from a MacBook's motion sensors},
  author = {Kuc, Kimi},
  year   = {2026},
  url    = {https://github.com/ds-kimi/keytremor},
  license = {MIT}
}
```

Made by Kimi Kuc. MIT license, see [LICENSE](https://github.com/ds-kimi/keytremor/blob/main/LICENSE).

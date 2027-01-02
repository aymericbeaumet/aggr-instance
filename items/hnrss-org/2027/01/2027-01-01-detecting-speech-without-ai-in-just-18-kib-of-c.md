---
title: Detecting speech without AI in just 18 KiB of C
link: https://arxiv.org/abs/2612.49265
source: hnrss-org
published: 2027-01-01T20:54:03Z
updated: 2027-01-01T20:54:03Z
first_seen: 2027-01-02T01:31:48.382480022Z
authors:
- freelaptops
content: extracted
html: 2027-01-01-detecting-speech-without-ai-in-just-18-kib-of-c.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2612.49265) [HTML (experimental)](https://arxiv.org/html/2612.49265v1)

> Abstract:Modern streaming voice activity detectors (VADs) rely on opaque neural networks and external runtimes, making decisions hard to audit or explain. We present code-vad, a pure-code, fully inspectable 16 kHz streaming conversational VAD achieving state-of-the-art competitive accuracy at under 1% of Silero v5's ONNX weight size--and using that readability to explain how streaming VAD works. In 1,532 lines of standalone C99 with no neural network, runtime, or per-frame heap allocation, the stripped library is 17.9 KiB (18.3 kB)--0.79% of Silero v5's 2.22 MiB ONNX weights (0.05% deployed), 17.1x smaller than TEN VAD's core library (90.3x deployed), and 2.8x smaller than WebRTC VAD--running causally on 10 ms frames at 0.00125 pure-C RTF (801x real-time on one core). All learned state reduces to 857 closed-form Gaussian parameters (772 INT8 + 85 FP32 entries with 51 scales; 1.29 KiB, 0.06% of Silero v5's weights): a 13-class regularized QDA scorer in an 8D Fisher subspace with whitened pitch-motion, 8-harmonic phase-vocoder, and minimum-statistics noise cues in a two-state HMM. On the frozen dev split (vs. untuned baselines, with disclosed dev selection exposure; sealed holdout pending), code-vad reaches 0.0777 FA@5% miss--far below TEN VAD (0.2508) and WebRTC modes 1/2 (0.5624/0.4991 fixed-point FA)--competitive with Silero v5 on FA@5% (0.0887) and ROC-AUC (0.9764 vs. 0.9684), while cutting FA@1% over 2x (0.2407 vs. 0.5127), singing FA@5% 2.7x (0.0812 vs. 0.2210), and onset/offset lags (70/60 vs. 90/100 ms). With 2,244-clip external ablations, we explain streaming VAD via acoustic invariances, fast/slow timescale decoupling, and multi-modal geometry (13 spherical Gaussians recover 72.5% of the LDA-to-QDA gain), causally debug a clean-voice failure (15.3% to 100.0%), and pinpoint where neural models still lead (real-world AUC 0.850 vs. 0.902; babble 0.724 vs. 0.779).

|           |                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Subjects: | Sound (cs.SD)                                                                                                                                 |
| Cite as:  | [arXiv:2612.49265](https://arxiv.org/abs/2612.49265) \[cs.SD\]                                                                               |
|           | (or [arXiv:2612.49265v1](https://arxiv.org/abs/2612.49265v1) \[cs.SD\] for this version)                                                     |
|           | [https://doi.org/10.48550/arXiv.2612.49265](https://doi.org/10.48550/arXiv.2612.49265)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Jiasheng Zhuang \[[view email](https://arxiv.org/show-email/becded50/2612.49265)\] \
 **\[v1\]** Wed, 30 Dec 2026 19:44:30 UTC (52 KB)

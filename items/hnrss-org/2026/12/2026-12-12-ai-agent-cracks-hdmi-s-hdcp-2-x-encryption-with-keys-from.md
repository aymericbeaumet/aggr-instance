---
title: AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors
link: https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/
source: hnrss-org
published: 2026-12-12T21:18:38Z
updated: 2026-12-12T21:18:38Z
first_seen: 2026-12-14T05:33:32.626430465Z
authors:
- xnx
content: extracted
html: 2026-12-12-ai-agent-cracks-hdmi-s-hdcp-2-x-encryption-with-keys-from.html
extra:
  comments_url: https://news.ycombinator.com/item?id=50869724
  num_comments: 175
  points: 509
---

Key points

- Vector 35 researcher Xusheng Li used an AI agent to analyze 814 monitor firmware files covering 303 models from Samsung, LG, Asus, Gigabyte, and others, recovering 12 HDCP 2.x private keys.
- The AI agent rooted a used OnePlus 7 Pro in about 5.5 hours to recover the shared 16-byte LC128 secret (later also found in 627 firmware files) and spent over 24 hours writing an HDCP 2.x receiver onto an AMD/Xilinx ZCU104 FPGA board.
- All 12 keys passed verification and decrypted protected 4K HDMI streams including Netflix in Safari, leaving licensing body DCP with a dilemma because revoking the keys could break 4K playback on up to 303 retail monitor models.

![AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors](https://mlq.ai/media/news_images/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models.jpg)

A security researcher used an AI agent to crack HDCP 2.x HDMI video copy protection by pulling 12 private keys from public monitor firmware covering up to 303 models from Samsung, LG, Asus, and other major brands, according to research published on the Binary Ninja blog [\[1\]](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html)[\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models).

Xusheng Li of Vector 35 initially used ChatGPT to check whether desktop monitors phone home about on-screen content like smart TVs, before stumbling onto an exposed HDCP receiver key [\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models). His AI agent went on to scan 814 public firmware images across 303 monitor models, uncovering 12 private keys and later spotting the shared 16-byte LC128 global secret inside 627 firmware files [\[1\]](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html)[\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models).

## AI-built FPGA decryptor passes 4K Netflix check

Before finding LC128 in monitor firmware, Li's AI agent rooted a used OnePlus 7 Pro in roughly 5.5 hours using a known bug to brute-force the 16-byte secret one byte at a time [\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models). The agent then spent more than 24 hours writing an HDCP 2.x receiver from scratch onto an AMD/Xilinx ZCU104 FPGA development board [\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models).

All 12 extracted keys passed authentication, allowing the board to decrypt protected HDMI video, including Blender's Sintel in Chrome and 4K Netflix streams in Safari [\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models). Live handshake tests with a MacBook confirmed that retail units of the Samsung U32J590 and Pixio PX278 Wave actively use the exposed firmware keys; Pixio confirmed the issue and pulled its firmware downloads [\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models).

## Revocation dilemma for up to 303 monitor models

Li reported the leak to affected display makers and to Digital Content Protection (DCP), which licenses HDCP and can assess up to $1 million in damages against licensees that leak keys [\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models). While DCP can blocklist compromised receiver IDs, its published HDCP 2.x revocation list currently contains zero entries because revoking shared keys could cut off legitimate owners of up to 303 monitor models from legal 4K playback [\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models). Li withheld the raw keys from publication [\[1\]](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html)[\[2\]](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models).

## Companies mentioned

## Further sources

This article was produced by MLQ.ai's AI newsroom and checked against primary sources such as company filings, official releases and court documents. Reports from a single outlet are attributed. Editor: [Peter Foy](https://mlq.ai/about/peter-foy/). [How we work](https://mlq.ai/about/editorial-standards/) · Spotted an error? [Tell us](https://mlq.ai/contact/).

## More like this

MLQ Newsletter

At the intersection of AI, tech, and markets.

The stories that matter, in one email. Free, unsubscribe anytime.

Share

Audited Models in this story

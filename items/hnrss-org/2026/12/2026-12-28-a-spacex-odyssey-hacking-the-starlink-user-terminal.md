---
title: 'A SpaceX Odyssey: Hacking the Starlink User Terminal'
link: https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/
source: hnrss-org
published: 2026-12-28T13:07:00Z
updated: 2026-12-28T13:07:00Z
first_seen: 2026-12-28T19:57:41.874853745Z
authors:
- ersinesen
summary: 'https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-th... Comments URL: https://news.ycombinator.com/item?id=51086990 Points: 217 # Comments: 34'
content: extracted
html: 2026-12-28-a-spacex-odyssey-hacking-the-starlink-user-terminal.html
remote_preview:
  url: https://usercontent.events.ccc.de/congress/2026/hub/usercontent/e/fd1d61b9a6b3/e/fd1d61b9a6b3/41cbd86aae841975.webp
  alt: e/fd1d61b9a6b3/e/fd1d61b9a6b3/41cbd86aae841975.webp
---

Event

Due to recent conflicts Starlink has become a major target for nation-state actors trying to disrupt, disable, or hijack their network. SpaceX's first line of defense against these threats is to restrict access to their internal services by locking down their entry point: the Starlink User Terminal, commonly referred to as the Dish. We present the protections implemented by SpaceX and how we defeated them through our full-chain exploit. Unlike previous attacks that required invasive physical access to the terminal, our exploit requires only access to its local network. We show how we acquired and analyzed the firmware, discovered and exploited a remote code execution vulnerability, developed new exploitation techniques for musl's mallocng allocator, and finally escaped the application sandbox through kernel exploitation. We conclude with our disclosure process to SpaceX as well as the mitigations deployed by them to address these vulnerabilities and strengthen their platform against similar attacks in the future.

![e/fd1d61b9a6b3/e/fd1d61b9a6b3/41cbd86aae841975.webp](https://usercontent.events.ccc.de/congress/2026/hub/usercontent/e/fd1d61b9a6b3/e/fd1d61b9a6b3/41cbd86aae841975.webp "e/fd1d61b9a6b3/e/fd1d61b9a6b3/41cbd86aae841975.webp")

## Description

Starlink provides low-cost satellite-based Internet connectivity across the globe, including in remote areas. Its increasing use in military conflicts has also made it an attractive target for sophisticated threat actors.

The Starlink User Terminal, commonly referred to as the Dish, acts as the entry point into the satellite constellation. To prevent unauthorized devices from connecting, SpaceX makes widespread use of mTLS with hardware-backed client credentials.

Deeper analysis of the software stack and internal services therefore requires control of a User Terminal, making the terminal itself a key security boundary.

SpaceX therefore implements multiple layers of protection to lock down the User Terminal:

- Secure Boot with signed firmware to prevent unauthorized software from loading
- A restricted attack surface with only a limited number of exposed services
- AppArmor sandboxing of services running on the User Terminal

[Previous research by Lennert Wouters](https://events.ccc.de/congress/2026/hub/en/dereferrer/fee7637c?url=https://i.blackhat.com/USA-22/Wednesday/US-22-Wouters-Glitched-On-Earth.pdf:Q-cINktcFNxYqmEk-k9KYq3wdqRqW98W_Uu8lR6m0Ic) at KU Leuven bypassed Secure Boot through voltage glitching, requiring invasive physical access to the User Terminal.

To our knowledge, we present the first remote full-chain exploit against the Starlink User Terminal, requiring only local network access and no physical access to the target. In this talk, we present our journey:

We start by acquiring and disassembling a User Terminal, dumping its firmware directly from the eMMC storage, and building an environment in which we can analyze and emulate it.

We then give a detailed explanation of the vulnerability and the challenges involved in turning it into reliable code execution. In particular, we present new exploitation techniques we developed for musl's mallocng allocator, before defeating ASLR, achieving remote code execution, and executing arbitrary binaries through an in-memory loader.

Finally, we show how we adapted an existing kernel vulnerability to escape the AppArmor sandbox and obtain unrestricted root access to the device.

We conclude with insights into our disclosure process and the mitigations implemented by SpaceX to protect against similar exploits in the future.

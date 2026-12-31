---
title: 'End-to-End Encryption Is Not the End of the Story: Signal, WhatsApp [video]'
link: https://media.ccc.de/v/40c3-2718-end-to-end-encryption-is-not-the-end-of-the-story-security-and-privacy-issues-in-signal-whatsapp-co
source: hnrss-org
published: 2026-12-28T14:56:43Z
updated: 2026-12-28T14:56:43Z
first_seen: 2026-12-31T22:49:44.999216673Z
authors:
- dverlaeckt80
content: extracted
html: 2026-12-28-end-to-end-encryption-is-not-the-end-of-the-story-signal.html
remote_preview:
  url: https://static.media.ccc.de/media/congress/2026/2718-89f19fa7-0369-5f54-aea3-f9a7e4a8d0e6_preview.jpg
  alt: End-to-End Encryption is not the End of the Story
---

Billions of people trust instant messengers such as Signal and WhatsApp because they're end-to-end encrypted (E2EE), which is a good thing, but not the end of the story. Over the past few years we've shown that the guarantees users assume their messenger provides, for example a shared view of the group conversation, can quietly fail. This talk takes you on a tour of the blind spots that E2EE doesn't cover: silently pinging any user by phone number, enumerating and censusing an entire messaging platform, and breaking transcript consistency in group chats so a single malicious member can show different people different versions of the same conversation, evade moderation, and rig polls. No encrypted message was harmed during this research.

End-to-end encryption has become the headline security feature of modern instant messengers, and they invest quite a bit to ensure that message content genuinely is protected. But "the messages are encrypted" is a much smaller promise than what users might actually expect, especially in security- and privacy-sensitive environments. This talk is about the gap between those two things and about a series of practical attacks that exploit it.\
 We'll walk through the highlights of the last two years of our instant messaging research, before focusing on our latest work regarding transcript consistency.

Silent pings: By sending specially crafted messages that silently trigger delivery receipts, anyone who knows your phone number can ping you without your knowledge — repeatedly. We'll show how this leaks your online status, reveals how many devices you use and which operating systems they run, and can be turned into a battery- or data-draining resource-exhaustion attack, all with zero notification on your side. This affects both Signal and WhatsApp.

Enumeration at scale: For app functionality, WhatsApp must let users determine which contacts also use the service, which inherently enables phone-number enumeration. We'll explain how we probed over a hundred million numbers per hour without hitting effective rate limiting, found that nearly half the numbers from the 2021 Facebook leak are still active, and ran a macroscopic census of the platform's users — plus a surprising discovery of reused cryptographic keys across devices and numbers. We'll also cover the collaborative remediation process that followed.

Transcript consistency: Group chats implicitly promise everyone sees the same conversation, an assumption now reinforced by in-app polls. We'll show that today's major E2EE messengers guarantee no such transcript consistency: a malicious member can selectively omit, reorder, or alter content per recipient, with nothing flagged in the UI. We'll demonstrate concrete exploitation — social engineering, moderation evasion, and rigging polls in the kind of group chats where real decisions get made. Transcript consistency issues affect iMessage, Signal, Threema, and WhatsApp.

More info: \
 [https://github.com/sbaresearch/transcript-consistency](https://github.com/sbaresearch/transcript-consistency)

Papers Links:

- Send and Pretend: [https://www.usenix.org/conference/usenixsecurity26/presentation/gegenhuber](https://www.usenix.org/conference/usenixsecurity26/presentation/gegenhuber)
- Hey there you are using WhatsApp: [https://www.ndss-symposium.org/ndss-paper/hey-there-you-are-using-whatsapp-enumerating-three-billion-accounts-for-security-and-privacy/](https://www.ndss-symposium.org/ndss-paper/hey-there-you-are-using-whatsapp-enumerating-three-billion-accounts-for-security-and-privacy/)
- Careless Whisper Paper: [https://arxiv.org/abs/2411.11194v4](https://arxiv.org/abs/2411.11194v4)

Licensed to the public under [http://creativecommons.org/licenses/by/4.0](http://creativecommons.org/licenses/by/4.0)

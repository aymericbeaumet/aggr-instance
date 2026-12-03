---
title: Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth
link: https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html
source: lobste-rs
published: 2026-12-02T22:25:01Z
updated: 2026-12-02T22:25:01Z
first_seen: 2026-12-03T18:44:29.692894986Z
authors:
- lists.zx2c4.com via giffengrabber
labels:
- cryptography
- security
summary: Comments
content: extracted
html: 2026-12-02-post-quantum-wireguard-wireguard-v2-ongoing-ai-discoveries.html
---

**Jason A. Donenfeld** [jason at zx2c4.com](mailto:wireguard%40lists.zx2c4.com?Subject=Re%3A%20Post%20Quantum%20WireGuard%2C%20WireGuard%20v2%2C%20ongoing%20AI%20discoveries%2C%0A%20and%20so%20forth&In-Reply-To=%3CCAHmME9q2tX3jgwndv3ky1QNqVrgP8FimK%2BoeHUVe6Wm_12iz6Q%40mail.gmail.com%3E "Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth") \
 *Wed Dec 2 21:05:49 UTC 2026*

- Previous message (by thread): [\[PATCH net v4\] wireguard: drain per-peer queues with sentinels](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009818.html)
- **Messages sorted by:** [\[ date \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/date.html#9817) [\[ thread \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/thread.html#9817) [\[ subject \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/subject.html#9817) [\[ author \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/author.html#9817)

* * *

```
Hey folks,

If you've been following the Internet lately, I'm sure you've noticed
the recent chatter [1] about mathematical advances via AI that might
impact cryptographic security. I wanted to email you all to let you
know that the WireGuard Project is aware of this, and is actively
charting a path forward.

Firstly, it seems this is as good of a time as any to mention that
WireGuard has a 256-bit pre-shared key option. If you have the ability
to use this, and you're worried about the implications of the various
advances being made, you might consider using it. If you can actually
pre-share a key over a secure offline means, the security of the
WireGuard protocol comes down to breaking that 256-bit ChaCha20 key,
which isn't going to happen, rather than any asymmetric primitive. If
you can't pre-share a key like that, you can run a variety of PQ key
exchanges (which I suppose now has come to implicitly stand in for,
"primitives that are not yet broken by AI"), or multiple of such key
exchanges combined, through an established WireGuard tunnel, and then
pop the result into the pre-shared key slot. I believe some VPN
providers are already doing this. These are both good solutions as
things stand now.

Moving forward, I've already begun investigating updating the protocol
for a WireGuard v2. This is not an invitation to "let's all design it
in a mailing list thread" or something. Rather, this is to inform you
that things are in the works. As you know, WireGuard is designed
around "versioned crypto." It seems like as things are broken, and we
need to roll out new primitives and new ideas, being able to increment
the version when needed is a good thing. When things are broken (well,
hopefully before things are broken), we'll roll out new software, just
like every other software issue that gets fixed.

I should be frank though - it is certainly challenging (though
hopefully not impossible) to come up with something really elegant
that preserves all the properties we know and love about WireGuard,
using the current crop of PQ crypto primitives. ECC was really in an
ergonomic sweet spot, which we'll have to move on from. But so it
goes. Cryptanalytic progress moves forward, and so will WireGuard.

Jason

[1] https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
```

* * *

- Previous message (by thread): [\[PATCH net v4\] wireguard: drain per-peer queues with sentinels](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009818.html)
- **Messages sorted by:** [\[ date \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/date.html#9817) [\[ thread \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/thread.html#9817) [\[ subject \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/subject.html#9817) [\[ author \]](https://lists.zx2c4.com/pipermail/wireguard/2026-December/author.html#9817)

* * *

[More information about the WireGuard mailing list](https://lists.zx2c4.com/mailman/listinfo/wireguard)

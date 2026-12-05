---
title: I pen plotted secp256k1 (Bitcoin's elliptic curve)
link: https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve
source: hnrss-org
published: 2026-12-04T16:47:29Z
updated: 2026-12-04T16:47:29Z
first_seen: 2026-12-05T01:42:56.675828167Z
authors:
- futurecat
content: extracted
html: 2026-12-04-i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve.html
remote_preview:
  url: https://harmonique.one/rails/active_storage/blobs/eyJfcmFpbHMiOnsiZGF0YSI6MTA2NiwicHVyIjoiYmxvYl9pZCJ9fQ==--04c87b09b51daf60f177de64172df83fe210f9a5/secp256k1-og.jpg
---

![secp256k1-og.jpg](https://harmonique-production.0be99c951eafc040b48487c20300e62f.r2.cloudflarestorage.com/yr6dh6fk6honmg6zkl64wj2k4mxv?response-content-disposition=inline%3B%20filename%3D%22secp256k1-og.jpg%22%3B%20filename%2A%3DUTF-8%27%27secp256k1-og.jpg&response-content-type=image%2Fjpeg&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=53227406d438a7540e303cb0a1120b47%2F20261205%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261205T014225Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=23b5924795e7869885be65a76c0a366fe1de3d1061ea87226dafce0a328aa7dc)

This week in the wonderful world of AI-generated anxiety, we wondered whether the foundations of everything that keeps our communications secure were completely broken. We're not sure.

The past few weeks in tech world have been a tiny bit exhausting. Did one of the frontier labs prove that P = NP? Did they find new cryptanalysis techniques that break our encryption? The NSA [published a note](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) that tells the people who run national security systems to move to post-quantum cryptography, now. That set off a wave of FUD and CEO-driven opportunism.

All of this reminded me that I had a project at the bottom of a drawer. The zeitgeist was staring at elliptic curves, and the elliptic curves were staring back at me.

## Beauty in mathematics

In June 2025 I came across the work of [Nadir Hajouji and Steve Trettel](https://elliptic-curves.art/). I was hooked by this beautiful way of showing such complex mathematics. There is something splendid in a picture of concepts this abstract, which are still part of our everyday life.

![Nadir Hajouji and Steve Trettel Elliptic Curve Art](https://harmonique-production.0be99c951eafc040b48487c20300e62f.r2.cloudflarestorage.com/859t9fkxw5qkjwr5svza50b0p3a6?response-content-disposition=inline%3B%20filename%3D%225%5E4_hu_3e64ed2d621e6101.jpg%22%3B%20filename%2A%3DUTF-8%27%275%5E4_hu_3e64ed2d621e6101.jpg&response-content-type=image%2Fjpeg&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=53227406d438a7540e303cb0a1120b47%2F20261205%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261205T014225Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=843392a0e042fd7647831fddee0cff24851b35b983d749f6c535d17cb56ad2ff)

Our devices use these formulas all the time. They keep our communications private. Every moment you spend in a browser or on a social network, elliptic curves are at work to protect what you send over the network.

They are around us all the time, and we never see them.

I wanted to turn [the paper](https://arxiv.org/abs/2505.09627) into code, to make my own pen plotted drawings of elliptic curves. But, I'm awful at maths.

Early this year Claude Opus 4.6 came out, and I thought I could ask the model to read the paper and write the code. Of course, it did. I ran a few tests, and then I left it in the drawer. The pipeline was tedious, with Blender in the middle.

This week, with all the news, I thought it was the right time to work on it again. I rebuilt the whole pipeline, Claude Fable fixed some bugs along the way, and I now have an app that lets me make these pictures.

## secp256k1, Satoshi Nakamoto, and the NSA backdoors

I chose to plot secp256k1 because this elliptic curve is even more curious than the others.

Almost everybody used the officially recommended curve, P-256. One of its constants comes from a seed that the NSA supplied without explanation, and cryptographers had [questioned that in public](http://safecurves.cr.yp.to/rigid.html) since 1999. In 2007, two Microsoft researchers showed that another NIST standard built on elliptic curves [could hide an NSA backdoor](https://en.wikipedia.org/wiki/Dual_EC_DRBG).

Two years later, Satoshi Nakamoto picked secp256k1, a curve almost nobody used, with no unexplained constant in it.

They never said that this was the reason. Asked about it in 2011, they wrote: ["I didn't find anything to recommend a curve type so I just... picked one."](https://learnmeabitcoin.com/technical/cryptography/elliptic-curve/)

## Gods, worlds, heroes, statues

I wanted to create a different take from the pristine images Nadir Hajouji and Steve Trettel made. Mine come from comics, manga and science fiction. I draw these curves as figures of gods, as science fiction worlds, as a manga hero with impact lines, or as a prehistoric statue.

- [![secp256k1-001.jpg](https://harmonique-production.0be99c951eafc040b48487c20300e62f.r2.cloudflarestorage.com/cotmgy28jmcefnsfqjijw7kr2dkb?response-content-disposition=inline%3B%20filename%3D%22secp256k1-001.jpg%22%3B%20filename%2A%3DUTF-8%27%27secp256k1-001.jpg&response-content-type=image%2Fjpeg&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=53227406d438a7540e303cb0a1120b47%2F20261205%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261205T014225Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=b4da26ce94c549c1aeb8b808b65f335a91adc085b752f3a9d376a4da44f3c425)](https://shop.harmonique.one/products/secp256k1-001)
- [![secp256k1-003.jpg](https://harmonique-production.0be99c951eafc040b48487c20300e62f.r2.cloudflarestorage.com/sv783z03rski40l0nfy9fg39bobz?response-content-disposition=inline%3B%20filename%3D%22secp256k1-003.jpg%22%3B%20filename%2A%3DUTF-8%27%27secp256k1-003.jpg&response-content-type=image%2Fjpeg&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=53227406d438a7540e303cb0a1120b47%2F20261205%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261205T014225Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=0b1d045d6e2b080e88b87dc6259c0970bb9d67ce41cf00843583a5cb1acd95be)](https://shop.harmonique.one/products/secp256k1-003)
- [![secp256k1-004.jpg](https://harmonique-production.0be99c951eafc040b48487c20300e62f.r2.cloudflarestorage.com/jzowvvrwu2vz0x7r39ibnc5423dz?response-content-disposition=inline%3B%20filename%3D%22secp256k1-004.jpg%22%3B%20filename%2A%3DUTF-8%27%27secp256k1-004.jpg&response-content-type=image%2Fjpeg&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=53227406d438a7540e303cb0a1120b47%2F20261205%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261205T014225Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=0220e208eeda9de459b37251d661634fc09e2e03dc3ac5a132ba9b837cb81341)](https://shop.harmonique.one/products/secp256k1-004)
- ![secp256k1-002.jpg](https://harmonique-production.0be99c951eafc040b48487c20300e62f.r2.cloudflarestorage.com/nlbf81kygh4igpq78gbhodwko5bk?response-content-disposition=inline%3B%20filename%3D%22secp256k1-002.jpg%22%3B%20filename%2A%3DUTF-8%27%27secp256k1-002.jpg&response-content-type=image%2Fjpeg&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=53227406d438a7540e303cb0a1120b47%2F20261205%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261205T014225Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=bb736e88ee03cfb7aa4514cdc12a6afc5a55d7d9a83bfbd6d4b22533462b4ff4)

A video of pen plots are shown on every [secp256k1 product page](https://shop.harmonique.one/products/secp256k1-004) of the shop

## Showing what we never look at

We humans have an interesting relationship with technology. High technology is everywhere. The most advanced mathematics is at the centre of our society, but we have few pictures of it. If we don't go looking, we have no idea that it exists, what it is for, or what it looks like.

You will find some of these plots in [my shop](https://shop.harmonique.one). If you want to commission one, [contact me](https://harmonique.one/marc). I ship worldwide.

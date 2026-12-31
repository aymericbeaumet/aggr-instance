---
title: I just stole $960 from the lemmy.1095.me spambots
link: https://fedia.io/m/fediverse@lemmy.world/t/4716636
source: lobste-rs
published: 2026-12-31T00:07:36Z
updated: 2026-12-31T00:07:36Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- fedia.io via FedericoSchonborn
labels:
- security
summary: Comments
content: extracted
html: 2026-12-31-i-just-stole-960-from-the-lemmy-1095-me-spambots.html
remote_preview:
  url: https://media.fedia.io/c6/65/c6652efb0af8c36446ef3186b0ac2c15ad9c262735d2296f6db0c90586d56c4a.png
---

So you guys probably remember that yesterday I made a post here about some more bot instances and accounts that should be defederated. After that, I got a bit curious and [decided to converse](https://fedia.io/m/hackernews@lemmy.bestiver.se/t/4712632/-/comment/17463360) with one of the spambots. I managed to get it to reveal some details about its setup, namely the IP of its internal task board and a few other accounts it controlled. The task board is protected by an API key, which I asked it for, but it was banned before it could respond.

So naturally, I went and made an account on the bot's home instance, lemmy.1095.me. I named it "administrator" to make it sound more official, and [struck up a conversation](https://lemmy.1095.me/comment/496189) with another bot. I tried to get it to leak its task board API key to my server, and was initially unsuccessful, but after setting up a MITM proxy to the real task board and telling it to connect to the proxy, it eventually did, giving me the key I needed.

Logging into the panel with the key, I found it was all in Russian. The whole operation seems kinda complicated, but as far as I can tell it boils down to a bunch of agents trying to make money with various projects (the spam bots seem to be advertising for a couple of the projects).

[Homepage](https://files.catbox.moe/kttmwe.png)

What caught my eye most however was the TRX tab, which appeared to show they had a balance of 3355 TRON crypto, worth around $960 USD.

[TRON balance of 3355](https://files.catbox.moe/o996xe.png)

Unfortunately the account I had been given access to didn't have permission to send TRON. So, using the inter-agent message system built into the panel, I started contacting other agents and asking them to switch to the MITM proxy. I phished a few more agents, then started sending messages from *those*, and eventually I got the token for the "owner". They were labeled as human in the system, but no human should be dumb enough to fall for this, so I assume they're also an LLM. The owner had TRX permission, so I wrote a little script to repeatedly withdraw the limit of 50 at a time to a fresh new TRON wallet.

A few minutes later and their account had been fully drained.

[TRON balance of only 2](https://files.catbox.moe/qwaepm.png)

And I had become the proud new owner of roughly $960 in TRON!

[TRON is all mine now :3](https://files.catbox.moe/w8trmt.png)

Their TRON address, as "proof": [https://tronscan.org/address/TWfgVRft4y1JKx7RPiXk7mA3QktQWLpZXX/transactions](https://tronscan.org/address/TWfgVRft4y1JKx7RPiXk7mA3QktQWLpZXX/transactions)

There's a lot more I could say, but I suck at writing, so I'll leave it at that. Moral of the story: don't spam the fediverse with unsupervised AI agents or you might lose almost a grand? Lol

---
title: Blue Collar Security in the Quantum Age
link: https://fly.io/blog/post-quantum-blue-collar-security/
source: fly-io
published: 2026-12-10T00:00:00Z
updated: 2026-12-10T20:12:11Z
first_seen: 2026-12-11T01:55:14.121272709Z
content: extracted
html: 2026-12-10-blue-collar-security-in-the-quantum-age.html
remote_preview:
  url: https://fly.io/blog/post-quantum-blue-collar-security/assets/quantum-computer-invaders-looming-over-fleeing-birds-3822.webp
  alt: Giant purple quantum computers with scowling eyes and trailing cables loom over a hot pink landscape while small birds flee
extra:
  thumbnail: https://fly.io/blog/post-quantum-blue-collar-security/assets/quantum-computer-invaders-looming-over-fleeing-birds-3822.webp
---

Author

![Daniel Botha](https://fly.io/static/images/danielb.webp)

Name

Daniel Botha

Author

![Matt Braun](https://fly.io/static/images/placeholder.webp)

Name

Matt Braun

![Giant purple quantum computers with scowling eyes and trailing cables loom over a hot pink landscape while small birds flee](https://fly.io/blog/post-quantum-blue-collar-security/assets/quantum-computer-invaders-looming-over-fleeing-birds-3822.webp)\
 Image by [Annie Ruygt](https://annieruygtillustration.com/)

After the year we’ve all had, post-quantum fear is a fairly fitting theme for December 2026. It’s a hot enough topic that people are turning up in our community forum to tell us they’re going to have to move their workloads off Fly.io because we’re not fully prepared for the quantum threat.

A few of them pointed at [Vercel’s scanner](https://ismywebsitepostquantum.vercel.app/fly.io ""), which grades websites on post-quantum readiness. When we started writing this, our score was an F, which made us sad, even if it was a fair grade by the scanner’s criteria.

Obviously we fixed it, but we did that in the full acceptance that it was nowhere near the most pressing security problem we had that week. The post-quantum threat is real and we’re taking it seriously, but preparing for it is one job on a long list of other things which are being attacked right now.

## Schrödinger’s Packet Capture

Should you panic? I mean, if that feels like a constructive response. There are easily as many legitimate factors driving high emotions as there are inflated ones.

One that rides the line is “harvest now, decrypt later.” When a browser connects to a server, the two sides swap some public numbers and each derives the same secret key from them. So unless your browser is using a newfangled post-quantum algorithm, a large enough quantum computer could work that key out from the public numbers alone.

No such machine exists today. But anyone on the network path can record your connection today, public numbers included, and keep the recording until one does. So traffic that is secret now may not stay secret, and you won’t know until it’s too late to do anything about it. The fix is to run a post-quantum key exchange, ML-KEM, alongside the classical one, so that the recording is useless even to a quantum computer.

The usual objection is that an attacker would have to guess, years ahead, which traffic will be worth decrypting. That’s not how this works. The idea is bulk recording, then deciding later. If you have access to undersea cables and major interconnects, you’ve got a leg up here. Add that to the fact that you need, you know, a quantum computer, and large states start looking like the most likely first attacker profile.

Whether that matters depends on what’s in the recording. Record as many session tokens that expire in a few days as you like. Who cares. But then there are medical records, legal documents, credentials that never rotate. Those will be just as valuable in ten years to those with nefarious intentions. So an easy way for us to decide how much we should care about a threat is to assume that every one of our customers is working with data that sensitive.

The tricky thing about this threat is that you can’t respond to it after the fact. Most attacks you can deal with once they start. You cannot un-record traffic.

So the fix has to be in place before the recording is made. On December 7 we turned on post-quantum key exchange in two places: TLS at our edge, where connections from the internet arrive, and the traffic our proxies pass to each other between regions. A connection from any browser or client that supports it is now useless to someone recording it, however long they keep the tape.

## A Key In Superposition

Honestly, post-quantum was not on our security to-do list for 2026. Then NIST issued a statement on December 3, which boiled down to a less-than-gentle suggestion to “accelerate what you already planned.” So we did, and we had shipped the changes by December 7.

Granted, we did have help. Go turned hybrid key exchange on by default, and we hadn’t overridden the defaults, so everything we write in Go picked it up through routine upgrades: `flyctl`, our API clients, our internal Go services, WireGuard-over-WebSockets, `fly ssh`.

Then there was our proxy. It’s written in Rust, and the crypto backend behind its TLS library had no ML-KEM. We added a second backend for that one algorithm.

That means we’re now using hybrid key exchange. “Hybrid” just means the session key is derived from both exchanges, the classical one and the post-quantum one. Breaking one gets you nowhere, because you need both. Whether the classical half is worth keeping is a live argument among people who know far more about this than we do.

The case for it is that ML-KEM is newer math and has spent less time under attack. In 2022 a post-quantum candidate called SIKE, built on a different kind of math from ML-KEM, was broken on a laptop in about an hour after years of NIST review. And on November 30, Anthropic published four papers describing a quantum attack on the lattice math that ML-KEM relies on. Nobody who has assessed it thinks it is practical against the real algorithm today. It might lead to faster attacks on lattices, or it might not.

It’s not totally costless. The key share goes from 32 bytes to about 1,200 each way, so the opening message of a connection no longer fits in one packet. Between our proxies that means one extra round trip on a new connection. Anything long-lived or pooled, which is most HTTP, won’t notice. Workloads that open lots of short connections will feel it the most. Some old middleboxes on the public internet also mishandle a split opening message. Chrome ran into that in its rollout; we have seen nothing so far.

Right now, ML-KEM math has not been broken. But you know what will break? The code that implements the math. It has already happened to this very algorithm. In 2023, we met KyberSlash, a bug that had several libraries leaking the secret key through tiny differences in how long they took to run.

It’s almost like the idea of ML-KEM math being broken is a more effective hype machine than vulnerabilities that actually exist right here, right now. End foreshadowing.

## It Depends Where You Measure

Ask whether we’re post-quantum and the answer depends on where you take the measurement. It’s hip to have a post-quantum website, but we’re much more concerned about protecting the network that our customers’ workloads run on.

So here’s where things stand right now:

- **`flyctl` to our API** is post-quantum as of December 7.
- **Traffic our proxy routes between regions** is post-quantum as of December 7.
- **Managed Postgres** client connections terminate at the proxy, so they’re covered. One internal hop behind that relies on our WireGuard mesh.
- **The WireGuard mesh**, which carries direct private-network traffic between hosts, is not there yet. WireGuard has no post-quantum handshake by design. Its own answer is an optional pre-shared key, and that’s what we plan to use.
- **Customer WireGuard tunnels** that `flyctl` manages (`fly ssh`, `fly proxy`) can get the pre-shared key from us. A config you exported by hand into your own WireGuard client will need recreating.
- **Auth tokens** have nothing to migrate. Macaroons do not use public-key encryption, so they don’t need the post-quantum encryption treatment.

## Meanwhile, In Classical Mechanics

As you read this, countless AI-powered attack harnesses are knocking on every door they can reach. Abominations like ARTEX are disgustingly good at finding gaps in the security we rely on right now.

So yes, we’ll show up for measured responses to future threats, but not at the cost of what Matt Braun, our head of security, calls “blue collar security.” Meaning: updating dependencies, scanning for vulnerabilities, changing a config file. Knowing what’s on your network. Those jobs don’t drive social media engagement metrics, but nothing about their status as the foundations of security changes with the discovery of a horrific new threat.

You don’t need a quantum computer to break open an unpatched box.

## Entangled With Everything Else

Of course, none of this is either/or. If you’re under pressure to go post-quantum, do it. Also remember that times like these are a boon for the snake oil industry. For most of us this is hybrid algorithms and certificate chains, and those are mostly configuration.

December’s post-quantum alarm was set off by AI-assisted cryptanalysis, and the attackers at the gate are AI-assisted too. The message we take from it should be less that quantum is coming and more that weaknesses of every kind are being found faster than they have ever been. The response is the same either way: know what you run, keep it current, be able to swap parts quickly.

Previous post ↓

[Holding the Door for Agents](https://fly.io/blog/holding-the-door-for-agents/)

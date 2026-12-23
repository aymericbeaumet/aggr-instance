---
title: 'Spritely Goblins v0.19.0: End-to-end encrypted relays'
link: https://spritely.institute/news/spritely-goblins-v0-19-0-end-to-end-encrypted-relays.html
source: lobste-rs
published: 2026-12-22T21:30:20Z
updated: 2026-12-22T21:30:20Z
first_seen: 2026-12-23T22:48:37.762340747Z
authors:
- spritely.institute via robinheghan
labels:
- networking
summary: Comments
content: extracted
html: 2026-12-22-spritely-goblins-v0-19-0-end-to-end-encrypted-relays.html
---

Dave Thompson and Jessica Tallon — December 22, 2026

We’re excited to announce the release of [Spritely Goblins](https://spritely.institute/goblins/) 0.19.0! This release features the first usable implementation of the federated, end-to-end encrypted relay network for [OCapN](https://ocapn.org), OCapN protocol updates, a new `goblins` CLI tool, and several bug fixes.

## Federated, end-to-end encrypted relays

In [Goblins 0.12](https://spritely.institute/news/spritely-goblins-v0-12-0-released-two-new-netlayers-join-the-ocapn-family-and-more.html) we introduced a relay system called the "prelay". OCapN traffic is encrypted in transit, but the prelay notably lacked [end-to-end encryption (E2EE)](https://en.wikipedia.org/wiki/End-to-end_encryption). E2EE is what prevents the relay instances in the middle from reading or modifying messages.

Thanks to a [grant from NLnet](https://nlnet.nl/project/OCapN-federatedrelays/), OCapN relays are now end-to-end encrypted using the [Noise Protocol](https://noiseprotocol.org/)! Spritely is the first implementer of this relay protocol, but there are [specification documents](https://github.com/ocapn/ocapn/pull/303) in the works so that multiple compatible implementations may emerge in the future.

In addition to E2EE, OCapN relays are *federated* and *stateless*. This means that users of different relay servers can communicate with each other, much like how ActivityPub or email work today. However, unlike the aforementioned protocols, relays *do not* store data on behalf of their users. In the spirit of P2P, data stays on *your* computer, which makes migrating to a new relay server trivial when compared to migrating to a new email provider or ActivityPub instance.

Our relay implementation doesn't require much RAM or CPU to run, so it can be deployed on the cheapest public VPS instances or on an old computer in your home network (if you are fortunate enough to have a static IP and no carrier-grade NAT in the way, or if you're okay with using Tor.) In the future, we'd like the relay network to be used to rendezvous and establish more direct connections through one of many [NAT hole punching techniques](https://tailscale.com/blog/how-nat-traversal-works), with the relay network remaining a reliable fallback should hole punching fail.

If you're interested in learning more, check out our recent [blog post](https://spritely.institute/news/end-to-end-encrypted-relays-for-ocapn.html) that gets into the nitty gritty technical details.

## OCapN protocol updates

The [OCapN](https://ocapn.org) group has continued to work on the draft specifications. These have changed in the time since the last Goblins release. We've updated our implementation accordingly:

- `op:deliver-only` has returned for messaging without promises (i.e. `<-np`)
- The `wants-partial?` argument for `op:listen` has been removed
- A `crypto-version` argument has been added to `op:start-session` and the representation of public keys and signatures has changed.
- Fixed promise chaining (promises which resolve to other promises) fulfillment over CapTP
- Added support for the `listen-mode` argument to `op:deliver` and `op:listen` which allows listening for only promise shortening or for both shortening and settling.

These changes are breaking changes, meaning applications need to update. We have unfortunately not updated the OCapN implementation in the Racket version of Goblins yet. This means that Guile Goblins and Racket Goblins will not be able to interoperate at the moment. We're hoping to update the Racket implementation soon.

## New `goblins` CLI tool

As Goblins has grown, it has become clear that we need a developer tool that is usable from the command-line. In particular, we wanted to make it easy to run a relay instance. So, we created the `goblins` CLI and thus far it has only one subcommand: `relay`. For example, a relay instance that uses WebSocket for client-to-server communication, Tor Onion services for server-to-server communication, and saves its state to the `my-relay-instance` directory can be launched like so:

```
goblins relay server websocket onion --store-dir=my-relay-instance
```

Upon successful launch, two OCapN sturdyref URIs will be printed to the terminal:

1. The administrator capability for registering and removing accounts.

2. The "public" capability for instances with open registration. (We will put more controls around this in the future.)

Note that this relay server implementation is considered *alpha* quality and is subject to breaking changes in future releases while we get familiar with relay administration in production. Additionally, only the WebSocket and Tor netlayers are supported at the moment. In a future release we will allow the use of other netlayers.

## Notable bug fixes

- Programs that import `(goblins ocapn netlayer onion)` no longer crash if the `HOME` environment variable is unset.

- Fixed dotted list (an improper list that doesn't terminate in `'()`) unmarshalling in CapTP messages. The elements of the final pair were not being unmarshalled previously.

As always, see the [NEWS](https://codeberg.org/spritely/goblins/src/tag/v0.19.0/NEWS) file for more information about all of the changes in this release.

## Getting the release

Guix users can install Goblins by running the following:

```
guix pull
guix install guile-goblins
```

Goblins 0.19.0 and its new dependency, guile-noise, will be available in Guix shortly. Guix package updates lag releases by a bit. To get access to the latest Spritely releases immediately, install our [Guix channel](https://codeberg.org/spritely/guix-channel) by adding the following code to `~/.config/guix/channels.scm` and running `guix pull` afterwards:

```
(channel
 (name 'spritely)
 (url "https://codeberg.org/spritely/guix-channel.git")
 (branch "main")
 (introduction
  (make-channel-introduction
   "fc1a248dcc8d1da6f0460d4b03d8a6a304ccae73"
   (openpgp-fingerprint
    "973D E54C 08E4 ECBB A7AE  2912 8EDC 92AC 17DE 7691"))))
```

In addition to the Goblins package, we also have a Guix system service for the new relay! Check out the [`README`](https://codeberg.org/spritely/guix-channel/src/branch/main/README.md) in the Guix channel for more information.

To build from source on another platform, use the tarball on our [release page](https://spritely.institute/goblins/).

If you’re making something with Goblins or want to contribute to Goblins itself, be sure to join our community at [community.spritely.institute](https://community.spritely.institute/)! We also host regular office hours where you can come and ask questions or discuss our projects. Information about office hours is available on the forum. Thanks for following along and hope to see you there!

## Guix Days & FOSDEM 2027

Spritely will be heading to Brussels to attend Guix Days and FOSDEM. We're excited to be delivering several talks, including a main track talk by Christine. FOSDEM is a great opportunity to meet up with the community face-to-face. If you'll be in Brussels then please come up and say hello!

Guix Days is a FOSDEM fringe event happening on the 28th and 29th. See the [Libreplant wiki](https://libreplanet.org/wiki/Group:Guix/FOSDEM2027) for more information.

[FOSDEM](https://fosdem.org/2027/) is happening on the 30th and 31st of January. See below for information about our talks:

- [We really don't know how to self-host](https://fosdem.org/2027/schedule/event/fosdem-2027-12749-we-really-don-t-know-how-to-self-host/): Saturday 2027-01-30, 14:00–14:30
- [Local-first needs capability security](https://fosdem.org/2027/schedule/event/fosdem-2027-13403-local-first-needs-capability-security/): Sunday 2027-01-31, 10:30–11:00
- [Spritely: joyful, decentralized tech for the resistance](https://fosdem.org/2027/schedule/event/fosdem-2027-13041-spritely-joyful-decentralized-tech-for-the-resistance/): Sunday 2027-01-31, 15:05–15:35
- [What does it mean to be decentralized and social?](https://fosdem.org/2027/schedule/event/fosdem-2027-12711-what-does-it-mean-to-be-decentralized-and-social/): Sunday 2027-01-31, 16:30–17:00

## Thanks to our supporters

Your support makes our work possible! If you like what we do, please consider [becoming a Spritely supporter today](https://spritely.institute/donate)!

### Diamond tier

- Aeva Palecek
- B Scott Lucas
- David Anderson
- Holmes Wilson
- Jonathan Frederickson
- Lassi Kiuru

### Gold tier

- Alex Sassmannshausen
- Juan Lizarraga Cubillos
- Nerine Pekowsky
- Serra Allgood

### Silver tier

- Austin Robinson
- Brit Butler
- Charlie McMackin
- Dan Connolly
- Deb Nicholson
- Diana Thayer
- Eric Bavier
- Eric Schultz
- Evangelo Stavro Prodromou
- Evgeni Ku
- Glenn Thompson
- James Luke
- Jonathan Smith
- Jonathan Wright
- Justin Sheehy
- Matt Panhans
- Michel Lind
- Mike Ledoux
- Nathan TeBlunthuis
- Nia Bickford
- Noah Beasley
- Steve Sprang
- Travis Smith

### Bronze tier

- Alan Zimmerman
- Aria Stewart
- Ben Hamill
- Benjamin Grimm-Lebsanft
- Brooke Vibber
- Brooklyn Zelenka
- Carl A
- Crazypedia No
- Ellie High
- Elliot Martin
- Erika Lastname
- Gabor Udvari
- Grant Gould
- Gregory Buhtz
- Ivan Sagalaev
- James Smith
- Jason Wodicka
- Jeff Forcier
- Marty McGuire
- Mason DeVries
- Michael Orbinpost
- Neil Brudnak
- Nelson Pavlosky
- Nicholas Farley
- Philipp Nassua
- Rodion Goritskov
- Ron Welch
- Shawn Biesan
- Stefan Magdalinski
- Stephen Herrick
- Steven De Herdt
- Tamara Schmitz
- Thomas Talbot
- Tomas Ciccola
- William Murphy
- Yoshua Wakeham
- a b
- alan parsons
- chee rabbits
- r g
- terra tauri

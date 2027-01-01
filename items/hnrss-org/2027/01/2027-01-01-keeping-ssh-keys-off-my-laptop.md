---
title: Keeping SSH keys off my laptop
link: https://gavin.carothers.name/2026/12/31/keeping-ssh-keys-off-my-laptop/
source: hnrss-org
published: 2027-01-01T01:13:03Z
updated: 2027-01-01T01:13:03Z
first_seen: 2027-01-01T12:34:52.232919486Z
authors:
- taubek
content: extracted
html: 2027-01-01-keeping-ssh-keys-off-my-laptop.html
remote_preview:
  url: https://gavin.carothers.name/_astro/img_0265.1QQ6pZMq_ZovJA6.jpeg
  alt: Two G5 CPU cards on a motherboard
---

> ![Pocket Signer app icon: a key formed from a geometric modular lattice with amber nodes](https://gavin.carothers.name/pocket-signer-icon-light.png)
>
> **Just want the app?** [Pocket Signer](https://gavin.carothers.name/2026/12/31/keeping-ssh-keys-off-my-laptop/#try-it) is an open-source SSH agent and iPhone app (live on [GitHub](https://github.com/transpire-dev/pocket-signer), with TestFlight in Apple review) that keeps long-lived SSH keys off your laptop, signs with Face ID, and defaults to 12-hour certificates so everyday SSH stays prompt-free.

Yesterday evening, U.S. security agencies (NSA, CISA, NIST, ODNI, and ONCD) published a [follow-up joint statement on post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) warning organizations to speed up moving off the encryption math most of the internet relies on today, before future quantum computers can break it. Specifically, they flagged prime-field elliptic curves other than **P-384** and **P-521** — including **P-256** and **Ed25519** — for accelerated phase-out in favor of ML-KEM and ML-DSA, so I finally ran the audit I had been dreading all month.

Every single SSH key and local signing primitive on my MacBook was P-256, Ed25519, or RSA.

What these algorithm names actually mean

- **P-256 and Ed25519** — today’s fast, standard elliptic-curve keys. Almost every modern SSH key, passkey, and Apple Secure Enclave key uses one of these ([NIST SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final) for the NIST curves; [ed25519.cr.yp.to](https://ed25519.cr.yp.to/) for Ed25519). Both are on the December 30 accelerated phase-out list.
- **P-384 and P-521** — larger NIST prime-field elliptic curves ([SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final)). They are classical cryptography, and the guidance gives them a longer runway while systems move to post-quantum algorithms.
- **RSA** — the older workhorse still sitting in legacy keys and code-signing certificates.
- **ML-KEM and ML-DSA** — NIST’s standardized post-quantum algorithms, built on module lattices: [ML-KEM (FIPS 203)](https://csrc.nist.gov/pubs/fips/203/final) protects encrypted traffic (key exchange), and [ML-DSA (FIPS 204)](https://csrc.nist.gov/pubs/fips/204/final) proves identity (digital signatures). Hybrids like `ssh-mldsa87-p384` require both a classical and a post-quantum signature, so breaking only one does not break the key.

To be fair, I had a pretty strong hunch that was coming. Since the December 2 advisory, the post-quantum question had kept poking its head up in every piece of infrastructure I touched. Setting up YubiKeys for a bare-metal CI box on December 8, I asked about post-quantum keys and got the standard answer: authentication signatures are the last thing to migrate, stick with P-256 for now. Setting up offsite backups on December 17, I noticed the storage box didn’t support post-quantum key exchange yet and filed it under “annoying, move on.” By December 22 I was reading benchmarks for fast P-384, P-521, and formally verified ML-DSA libraries.

The obvious response — running `ssh-keygen` to drop a fresh long-lived P-384 or ML-DSA private key into `~/.ssh/` — is a bad trade. A key file sitting on a development laptop that executes third-party packages, build scripts, and coding agents all day can be silently copied by any compromised script running as your user, and once copied it is gone forever. A private key generated inside a dedicated hardware security chip like an iPhone’s Secure Enclave physically cannot be copied like a file: the chip signs challenges internally and never hands the private key bytes out to apps, the operating system, or your laptop. Swapping hardware-isolated keys for plain files on disk trades an uncertain future quantum threat for a concrete, actively exploited risk today.

So last night I designed [**Pocket Signer**](https://github.com/transpire-dev/pocket-signer), kicked off the build with coding agents overnight, and installed it on my phone this morning.

## Guest lists vs. visitor badges

Most people — developers and non-developers alike — only ever encounter the older model of copying public key files onto servers, so it helps to picture how **short-lived SSH certificates** work before getting into the rest.

Here is the simplest way to picture the difference:

- **Plain SSH keys are a guest list taped to every door.** Every server keeps a file (`~/.ssh/authorized_keys`) listing every laptop and key allowed in. Buy a new laptop, and you edit the list on every server. Lose a laptop, and you have to scrub its key off every machine before someone uses it.
- **Short-lived SSH certificates are a 12-hour visitor badge on a lanyard.** Every server trusts **the front desk that issued the badge** — a Certificate Authority (CA) public key — and checks that the expiration time on it has not passed.

The detail that surprises even longtime SSH users is that **you do not need root access, a corporate identity server, or special infrastructure to use SSH certificates.** OpenSSH lets you drop a single `cert-authority` line straight into your ordinary `~/.ssh/authorized_keys` file:

```text
cert-authority,principals="gavin" ssh-mldsa87-p384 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 iPhone Primary
```

*(Yes, that is my real post-quantum public key, and yes, ML-DSA-87 public keys really are about 3,600 characters long — feel free to scroll right.)*

You add that line once per server. You never touch `authorized_keys` again when you replace a laptop, rotate keys, or spin up a temporary container.

Each morning, your laptop generates a throwaway keypair in memory and asks your signing device to issue a 12-hour badge for it. You approve that one request with Face ID, and for the rest of the day every `ssh` command runs locally at full speed with zero prompts and zero network round-trips to your phone. When the 12 hours are up, the badge expires on its own. If a malicious dependency or compromised script reads memory on your laptop, the worst it gets is a badge that expires tonight; your real signing authority never lived on the laptop in the first place.

There is one caveat: personal GitHub and GitLab accounts still require plain SSH public keys rather than user CA certificates (GitHub Enterprise supports SSH CAs; personal accounts do not). That is why Pocket Signer handles both over the same standard `SSH_AUTH_SOCK` socket — daily visitor badges for servers and internal tools, and per-request phone approvals for places like GitHub.

## Six weeks of fighting security vs. usability

Part of why I refused to fall back to a key file on disk — and why Pocket Signer defaults to those daily visitor badges — is that I had just spent the last six weeks arguing with myself, and with coding agents, about how to make hardware-backed keys livable without making them miserable.

Most of that happened while building [allmyram](https://github.com/transpire-dev/allmyram), a tool for offloading builds and test runs onto idle machines at home. Because a runner executes arbitrary code sent over SSH, the root key that authorizes machines matters. It started life as a plain CA key file on my laptop, which is easy to build and terrifying if someone walks off with your machine or just copies the file.

Moving that root key into the Mac’s Secure Enclave through [Secretive](https://github.com/maxgoedjen/secretive) stopped anyone from copying it, and immediately created an ergonomics problem. Touch ID on every command is unusable, and Touch ID once per remote machine is still annoying. The bargain that actually felt livable was **once a day, total**: one biometric tap certifies a throwaway 24-hour key that handles everything else, so a stolen laptop ages out on its own within a day.

Then real life pushed back on Touch ID itself. Working at a desk with a MacBook Pro closed means there is no Touch ID sensor to reach. Requiring every new user to go install a third-party app like Secretive before `allmyram` does anything is rough UX too. So in late December I moved the Secure Enclave key straight into `allmyram`’s macOS menu-bar app (Hoard), where macOS can prompt with a password or Apple Watch even with the lid shut and display a plain-English reason describing what is being signed.

That uncovered two harder limits on keeping the key on the laptop at all:

- The Mac’s Secure Enclave makes prompting all-or-nothing per key — it either prompts on every signature or never prompts.
- Any confirmation dialog an app draws itself on the *same* Mac can be bypassed by another process running as your user.

Around the same time, setting up a bare-metal CI server and offsite backups had me dusting off two physical YubiKeys — a YubiKey 5C NFC and an older YubiKey 4 (whose `4.3.1` firmware turned out to sit in the [2017 ROCA range](https://www.yubico.com/support/security-advisories/ysa-2017-01/) for on-device RSA, so elliptic curves only). Keeping two independent hardware tokens solves the bus factor (“one key is no key”) and gets private material completely off the Mac. It also reminded me why almost nobody uses YubiKey PIV for everyday SSH: six-to-eight-character PIN limits, three-try lockouts, PUK unblocking codes, and typing a PIN repeatedly gets old fast.

For day-to-day logins on machines I control, I have mostly pushed SSH off onto Tailscale SSH, which hides a lot of that pain — right up until you still need real SSH keys for bootstrapping a box, break-glass access, GitHub and GitLab, git commit signing, or tools like `allmyram` that talk directly to an SSH agent.

Then December 30 landed, and P-256 and Ed25519 — the curves Secretive, Hoard, and `~/.ssh` stood on — went onto the phase-out list.

## The phone already in your pocket

Last night, staring at a closed laptop and an awful YubiKey PIN prompt, the middle ground was sitting right next to my keyboard: I already carry a strictly sandboxed, code-signed computer with Face ID and a hardware security chip, and it works whether my laptop lid is open or shut.

![Diagram of Pocket Signer showing two physically separated devices connected over tailcat (WireGuard with no account or central relay). On the Development Mac, SSH, git, and allmyram talk over SSH_AUTH_SOCK to pocket-signer agent, which caches public keys and serves a 12-hour certificate in RAM for zero-prompt local logins, forwarding signing requests to the iPhone only when needed with optional payload-free wake-up push. On the iPhone, the Go core independently parses raw bytes to sign before SwiftUI shows the Face ID approval screen and Apple Secure Enclave signs ssh-mldsa87-p384 or NIST P-384 in hardware. Below, servers trust one cert-authority line without needing root, alongside an independent backup key such as a YubiKey 5C or second iPhone.](https://gavin.carothers.name/pocket-signer-architecture.svg)\
Keeping long-lived keys off the development Mac with Pocket Signer

Three design choices kept the system small and trustworthy:

**No accounts, no central relay, and no Bluetooth.** The Mac runs a tiny local SSH agent (`pocket-signer agent`) that caches public keys locally so `ssh-add -l` and SSH key negotiation never wake the phone. Mac and iPhone talk over [`tailcat`](https://github.com/tailscale/tailcat), Tailscale’s open-source, control-plane-free userspace WireGuard library. Pairing is a single-use QR code printed in your terminal; you do not need a Tailscale account, a Pocket Signer backend server, or Bluetooth Low Energy (BLE). Because iOS suspends background apps aggressively, the Mac acts as the `tailcat` listener and the iPhone dials outbound when you open the app. I am very tired of fighting with Bluetooth, and running over WireGuard works whether your phone is sitting on your desk or on cellular. As for skipping networking altogether and typing values back and forth — did you see the size of that post-quantum key above? Did you scroll right? An ML-DSA-87 signature is over 4.6 KB on top of that. No one is typing keys anymore.

**The phone parses the raw bytes itself.** If you are moving keys off your laptop because the laptop might be compromised, you cannot trust the laptop to tell you what you are approving. A compromised Mac could happily attach a friendly caption saying *“Sign git commit”* while slipping in a request to mint a 30-day `root` SSH certificate, revoke a key, or sign arbitrary raw bytes. Pocket Signer’s inspector decodes the raw `toSign` bytes directly on the phone — covering SSH user authentication, git `SSHSIG` signatures, OpenSSH user and host certificates (including principals and exact validity windows), and `allmyram` approvals, revocations, and sink records — and refuses trailing garbage. Any advisory label sent by the Mac is quarantined below in a muted grey **`Mac hint (unverified)`** box, while revocations and unrecognized payloads trigger a red **`HIGH-RISK SIGNING REQUEST`** screen before Face ID can run:

A normal verified git commit signature next to an unrecognized 33-byte payload sent to the same SSH agent (click either screenshot to enlarge)

![Pocket Signer Approve screen on iPhone showing a green PHONE-VERIFIED PAYLOAD card for Sign git commit/tag (SSHSIG) with namespace git, sha512 digest, ssh-mldsa87-p384 key fingerprint for iPhone Primary in Secure Enclave, and Reject and blue Face ID Approve buttons.](https://gavin.carothers.name/pocket-signer-approve-git.png)

![Pocket Signer Approve screen on iPhone showing a red HIGH-RISK SIGNING REQUEST banner reading 'Unrecognized signing payload — verify before approving', above a red-bordered PHONE-VERIFIED PAYLOAD card titled 'Unknown signing payload' (unknown_raw, 33 bytes, Payload SHA-256 hash, ssh-mldsa87-p384 key fingerprint for iPhone Primary in Secure Enclave), with Reject and red Face ID Approve buttons.](https://gavin.carothers.name/pocket-signer-warning.png)

**The push-notification metadata trap.** On iOS, you can only wake a sleeping app remotely through Apple Push Notification service (APNs). If you build an app solely for yourself, your Mac can send directly to APNs using your own Apple Developer `.p8` key, so only Apple sees when you sign. For a distributed app, you can never ship a `.p8` key in the Mac binary — it controls pushes for every user of your app — so someone has to operate a relay server. Even when a push carries zero payload content, that relay still learns *when* every user signs something.

(I briefly wondered if the Mac CLI could just tell Messages.app to iMessage yourself a link so only Apple knew, then pictured asking security-conscious users to grant a terminal binary permission to send texts from their Mac. Hard pass.)

Defaulting to **pull-based daily certificates** sidesteps the whole problem: open the app once in the morning, tap Face ID, and you need zero push relays and leak zero timing metadata. For people who want per-request signing (like git commits or GitHub logins), wake-up push is strictly opt-in — `none` by default, or `ntfy`, your own direct APNs `.p8` key if you self-build, or a generic HTTPS webhook — and every wake-up carries only an opaque `request_id`, never hostnames, keys, or challenges.

## What happens when you test the hardware instead of trusting the docs

Apple’s public `Security.framework` documentation made it look like the iPhone’s security chip could only hold P-256 keys, which would have forced a weaker software fallback for post-quantum keys. Testing the actual hardware showed the chip already supports them, so the private keys stay locked in silicon after all.

When I sketched the design early last evening, Pocket Signer’s v1 plan stored P-384, P-521, and OpenSSH 10.6’s `ssh-mldsa44-ed25519` inside device-only biometric iOS Keychain items (`kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` + `biometryCurrentSet`, excluded from iCloud Keychain and device backups). That is already much harder to attack than a dev Mac, though still weaker than a hardware enclave because key bytes pass briefly through app RAM during signing.

An hour into the build, while checking prior art — projects like [Silo](https://github.com/leros1337/silo), [Ladulås](https://github.com/hugowetterberg/ladulas), and [Secretive](https://github.com/maxgoedjen/secretive) 4.1 — I stopped trusting the docs and probed the actual Xcode SDK and hardware on my Mac. Three things lined up at once:

1. **iOS 26 and macOS 26 `CryptoKit.SecureEnclave` already ship `SecureEnclave.MLDSA65` and `SecureEnclave.MLDSA87`** — including context-string signing (`signature(for:context:)`), which composite post-quantum SSH signatures require.

2. **Apple’s Secure Enclave quietly supports NIST P-384.** Even though CryptoKit still has no `SecureEnclave.P384` and the API reference still says P-256-only, passing `384` bits to `SecKeyCreateRandomKey` returns a real, non-exportable `com.apple.setoken` hardware key (tucked away in Apple’s [Managed Device Attestation](https://support.apple.com/guide/security/managed-device-attestation-sec8a37b4cb2/web) guide since at least January, with no API changelog notice — classic Apple):

   ```swift
   let attrs: [String: Any] = [
       kSecAttrKeyType as String: kSecAttrKeyTypeECSECPrimeRandom,
       kSecAttrKeySizeInBits as String: 384,
       kSecAttrTokenID as String: kSecAttrTokenIDSecureEnclave,
       kSecPrivateKeyAttrs as String: privateKeyAttrs,
   ]
   let privKey = SecKeyCreateRandomKey(attrs as CFDictionary, &cfError)
   ```

3. **Two days earlier, on December 28, OpenSSH 10.7 shipped `ssh-mldsa87-p384`** — a post-quantum hybrid whose two halves are literally ML-DSA-87 and P-384.

That flipped the iOS architecture mid-build. Rather than passing private keys across CGo into Go, Swift now generates and signs **`ssh-mldsa87-p384`** and **`ecdsa-sha2-nistp384`** directly inside Apple’s Secure Enclave. Private key material never touches Mac RAM, Go RAM, or Swift RAM. Go on iOS handles `tailcat`, wire framing, phone-side payload inspection, and compatibility signing for OpenSSH 10.6’s `ssh-mldsa44-ed25519` (since Apple omits ML-DSA-44). Every key in the app carries a badge — **Secure Enclave** vs. **Keychain (Device-Only)** — showing where it actually lives:

Hardware Secure Enclave badges on physical iOS hardware for `ssh-mldsa87-p384` and NIST P-384, alongside a device-only Keychain compatibility key (click to enlarge)

![Pocket Signer Keys tab on iPhone showing iPhone Primary (ssh-mldsa87-p384) and iPhone P-384 (ecdsa-sha2-nistp384) with green Secure Enclave badges, alongside iPhone Compat (ssh-mldsa44-ed25519) with an amber Keychain (Device-Only) badge.](https://gavin.carothers.name/pocket-signer-keys.png)

By morning I installed the build on my iPhone Air (`iOS 27.2.1`). Stock OpenSSH 10.7 signed and verified a live `git` signature over `tailcat` on the first try. Then I generated a Secure Enclave NIST P-384 key for my home server (`smaug`, running Debian 13’s OpenSSH 10.0), dropped one `cert-authority` line into `~/.ssh/authorized_keys`, minted a 12-hour certificate with Face ID, and logged into `smaug` with `-F /dev/null -o IdentitiesOnly=yes` (zero local keys, zero Secretive):

```sh
pocket-signer cert mint \
  --principals "$USER" \
  --type p384 \
  --valid-for 12h \
  --out ~/.ssh/id_pocket_daily \
  --load-agent
```

```text
Minted SSH user certificate
  subject:     ecdsa-sha2-nistp384
  ca:          SHA256:TA2VVhn1EPnueGf/DCqOnDobrPAEseFrqGhryPMGK9E
  principals:  gavin
  valid_to:    2027-01-01T05:30:55Z
  loaded:      true
=== ssh smaug (cert-only, zero local keys, zero Secretive) ===
AUTH OK on smaug as gavin at Thu Dec 31 09:31:46 AM PST 2026
=== 2nd ssh smaug (proving zero phone prompt) ===
SECOND LOGIN INSTANT (ZERO PHONE PROMPT)!
```

Supported algorithms and where each private key lives

| Algorithm                              | Wire Name             | Role                          | iOS Private Key Storage                                                                                             | Signing Engine                             |
| -------------------------------------- | --------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| **ML-DSA-87 + P-384** (OpenSSH 10.7)   | `ssh-mldsa87-p384`    | Primary (Post-Quantum Hybrid) | **Secure Enclave** on iOS 26+ hardware (`SecureEnclave.MLDSA87` + SE P-384); falls back to `Keychain (Device-Only)` | Swift-native (keys never enter Go)         |
| **NIST P-384**                         | `ecdsa-sha2-nistp384` | Primary (Broad OpenSSH)       | **Secure Enclave** when supported; falls back to `Keychain (Device-Only)`                                           | Swift-native (keys never enter Go)         |
| **NIST P-521**                         | `ecdsa-sha2-nistp521` | Compatibility                 | `Keychain (Device-Only)` (biometric)                                                                                | Swift-native (`CryptoKit.P521`)            |
| **ML-DSA-44 + Ed25519** (OpenSSH 10.6) | `ssh-mldsa44-ed25519` | Compatibility                 | `Keychain (Device-Only)` (biometric)                                                                                | Go core (`clear()` immediately after call) |

## Building a security tool with coding agents

As with my [home infrastructure](https://gavin.carothers.name/2026/11/30/home-infrastructure-and-a-beagle-stork/) and [personal finance pipeline](https://gavin.carothers.name/2026/12/09/automating-personal-finance/), coding agents wrote most of the Go agent, C bridge, SwiftUI app, and test suites overnight while I steered the architecture and poked at the hardware. Shipping security code that way only works when you verify everything against real tools, review it adversarially, and test it on physical devices:

- **Real OpenSSH binaries in the test suite.** Every cryptographic and protocol test runs against real `ssh-keygen`, `ssh-add`, and `ssh` (both OpenSSH 10.6p2 and 10.7p2 once Homebrew upgraded mid-session), alongside a headless Go phone simulator (`pocket-signer-sim`) that shares the exact same signing engine as the iOS app. If our composite ML-DSA wire framing disagreed with OpenSSH by a single byte, the tests failed loudly.
- **Adversarial code reviews before hardware.** Reviewing the whole branch caught subtle issues that clean green unit tests missed: Swift `Data` copy-on-write turning private-key buffer zeroization into a silent no-op, a cross-protocol oracle where a lying Mac sending a mismatched `challenge.algorithm` could route a Swift Secure Enclave key into the Go FFI path, and a narrow post-rename `chmod` window in the local expiring approval history store.
- **Actually using it on real devices.** Five minutes of live testing on my iPhone Air and `smaug` immediately surfaced two ergonomics bugs tests didn’t notice: `pocket-signer cert mint` fell back to my ambient Secretive `$SSH_AUTH_SOCK` before `config.json` existed, and swipe-left-only key deletion in SwiftUI was invisible until I tried to remove a test key myself (now fixed with a visible menu, key rename, and a bounded, time-expiring, backup-excluded Recent Activity log).

## What’s still messy

Pocket Signer works on my phone and logs me into `smaug` today (when I’m not going through Tailscale), and there is still real roughness around the edges:

- **One key is still no key.** Because Pocket Signer deliberately refuses to export or iCloud-sync private keys, losing your phone would lock you out if it were your only key. Authorize a second independent key — a YubiKey 5C PIV P-384 key or a second iOS device — alongside your phone so you can always get back in and revoke a lost device.
- **Most servers are not on OpenSSH 10.7 yet.** Debian 13 (`smaug`) ships OpenSSH 10.0, so today my servers trust the phone’s Secure Enclave P-384 key (off P-256 and Ed25519 right away) and will move to `ssh-mldsa87-p384` as backports catch up. Personal GitHub and GitLab accounts still require plain SSH keys rather than certificates.
- **When I said “no server” earlier…** Self-building with pull-based daily certificates genuinely needs no Pocket Signer backend. For people who do not want to self-build in Xcode and self-host infrastructure, an App Store release will almost certainly need a server handling APNs wake-up pushes and likely its own DERP relay, which probably means a modest yearly subscription via the App Store to pay for running it (while the open-source self-build stays free). Other ideas welcome.
- **DERP relay timing metadata.** WireGuard encrypts everything end-to-end, so a DERP relay (Tailscale’s public relays today, or a dedicated one later) can never read challenges or signatures, though it can observe connection timing and endpoint IP addresses whenever direct NAT traversal falls back to a relay. Passing `--derp-map-url` lets you point at your own private DERP map if that matters to you.
- **Getting `ssh-mldsa44-ed25519` out of Go on iOS.** Three of the four algorithms already sign purely in Swift. Adopting a formally verified C/assembly implementation like [`mldsa-native`](https://github.com/pq-code-package/mldsa-native) for `ssh-mldsa44-ed25519` would let Go on iOS own *only* networking and payload inspection, so zero private key bytes ever cross the FFI boundary for any algorithm.
- **Updating `allmyram`’s key-type check.** `pocket-signer cert mint --allmyram` already mints valid day-key certificates, while unmodified `allmyram` still restricts owner keys to P-256 and Ed25519 until I relax that check.

## Try it

Pocket Signer is open-source — you can inspect the code, build the host CLI with Go, and self-build the iOS app with your own Apple Developer Team ID today. The public TestFlight build is submitted and waiting on Apple Beta App Review.

- **Source code & host CLI:** [github.com/transpire-dev/pocket-signer](https://github.com/transpire-dev/pocket-signer)
- **iOS app (TestFlight):** Currently in Apple Beta App Review — [contact me](https://gavin.carothers.name/contact/) if we know each other and you want early access now, or if you want a ping as soon as the public TestFlight link opens (I will add it here once Apple approves it).

Appendix: Why not just Silo?

[Silo](https://github.com/leros1337/silo) is solid prior art in the same space — an iPhone-backed SSH agent with Face ID approvals — and it is worth a look if you want a cross-platform agent today. Pocket Signer makes four different choices that drove building a separate tool:

1. **OpenSSH 10.6 / 10.7 hybrid post-quantum keys and Secure Enclave P-384.** Silo’s Secure Enclave keys are `ecdsa-sha2-nistp256` and pure `ssh-mldsa-87` (which stock OpenSSH, GitHub, and GitLab reject), with P-384, P-521, and Ed25519 kept in software. Pocket Signer implements OpenSSH 10.7’s `ssh-mldsa87-p384` composite with both halves (`SecureEnclave.MLDSA87` and hardware SE P-384) inside the iPhone’s Secure Enclave, hardware SE `ecdsa-sha2-nistp384` (OpenSSH 10.7’s new default), and OpenSSH 10.6’s `ssh-mldsa44-ed25519` for compatibility.
2. **Short-lived daily certificates as the primary workflow.** Silo is built around per-operation Face ID approvals. Pocket Signer treats the iPhone as a personal SSH CA (`pocket-signer cert mint --load-agent` and `--allmyram`): approve one 12-hour ephemeral user certificate in the morning, and every `ssh` connection all day runs locally in RAM with zero phone prompts and zero push infrastructure.
3. **Peer-to-peer `tailcat` transport with zero required relay.** Silo routes end-to-end encrypted traffic through a Cloudflare Workers relay (or self-hosted `relayd`) plus APNs. Pocket Signer connects Mac to iPhone over `tailcat` — WireGuard/Noise mutually authenticated by paired node keys, upgrading to direct LAN UDP on the same network and falling back to DERP for NAT traversal — and keeps wake-up push strictly optional (`none`, `ntfy`, webhook, or your own direct `.p8` APNs key).
4. **Phone-verified parsing of SSH certificates and `allmyram` payloads.** Before unlocking a key, Pocket Signer parses the raw `to_sign` bytes directly on the phone (RFC 4252 userauth, `SSHSIG`, OpenSSH certificates with principals, serial, and validity window, and `allmyram` client-key approvals, revocations, and sink records), rejects trailing bytes, and visually separates the verified payload from untrusted host hints.

Appendix: What about Linux, FreeBSD, and everything else?

Anywhere this post says “Mac” — and anywhere the iPhone UI currently says “Macs” — it really means Linux, FreeBSD, or whatever else is running the Go `pocket-signer` SSH agent. The host CLI is pure Go (`CGO_ENABLED=0`) with nothing macOS-specific in it; I just happen to live on a MacBook Pro, so I am only really talking about Macs at the moment.

* * *

*If your team is working on developer security, infrastructure, or shipping practical software with coding agents — and hiring — [my résumé is here](https://gavin.carothers.name/about-the-dccreator/) and please [get in touch](https://gavin.carothers.name/contact/).*

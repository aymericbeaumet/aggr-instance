---
title: 'MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more'
link: https://www.openwall.com/lists/oss-security/2026/12/12/5
source: hnrss-org
published: 2026-12-12T17:42:47Z
updated: 2026-12-12T17:42:47Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- throwaway887228
content: extracted
html: 2026-12-12-mediatek-ap-driver-wpa2-wpa3-auth-bypass-sae-key-recovery.html
remote_preview:
  url: https://www.openwall.com/logo.png
  alt: Openwall
---

[![Openwall](https://www.openwall.com/logo.png)](https://www.openwall.com/)

- [Products](https://www.openwall.com/)
  - [Openwall GNU/\*/Linux   *server OS*](https://www.openwall.com/Owl/)
  - [Linux Kernel Runtime Guard](https://www.openwall.com/lkrg/)
  - [John the Ripper   *password cracker*](https://www.openwall.com/john/)
    - [Free & Open Source for any platform](https://www.openwall.com/john/)
    - [in the cloud](https://www.openwall.com/john/cloud/)
    - [Pro for Linux](https://www.openwall.com/john/pro/linux/)
    - [Pro for macOS](https://www.openwall.com/john/pro/macosx/)
  - [Wordlists   *for password cracking*](https://www.openwall.com/wordlists/)
  - [passwdqc   *policy enforcement*](https://www.openwall.com/passwdqc/)
    - [Free & Open Source for Unix](https://www.openwall.com/passwdqc/)
    - [Pro for Windows (Active Directory)](https://www.openwall.com/passwdqc/windows/)
  - [yescrypt   *KDF & password hashing*](https://www.openwall.com/yescrypt/)
  - [yespower   *Proof-of-Work (PoW)*](https://www.openwall.com/yespower/)
  - [crypt\_blowfish   *password hashing*](https://www.openwall.com/crypt/)
  - [phpass   *ditto in PHP*](https://www.openwall.com/phpass/)
  - [tcb   *better password shadowing*](https://www.openwall.com/tcb/)
  - [Pluggable Authentication Modules](https://www.openwall.com/pam/)
  - [scanlogd   *port scan detector*](https://www.openwall.com/scanlogd/)
  - [popa3d   *tiny POP3 daemon*](https://www.openwall.com/popa3d/)
  - [blists   *web interface to mailing lists*](https://www.openwall.com/blists/)
  - [msulogin   *single user mode login*](https://www.openwall.com/msulogin/)
  - [php\_mt\_seed   *mt\_rand() cracker*](https://www.openwall.com/php_mt_seed/)
- [Services](https://www.openwall.com/services/)
- Publications
  - [Articles](https://www.openwall.com/articles/)
  - [Presentations](https://www.openwall.com/presentations/)
- Resources
  - [Mailing lists](https://www.openwall.com/lists/)
  - [Community wiki](https://openwall.info/wiki/)
  - [Source code repositories (GitHub)](https://github.com/openwall)
  - [File archive & mirrors](https://www.openwall.com/mirrors/)
  - [How to verify digital signatures](https://www.openwall.com/signatures/)
  - [OVE IDs](https://www.openwall.com/ove/)
- [What's new](https://www.openwall.com/news)

[\[\<prev\]](https://www.openwall.com/lists/oss-security/2026/12/12/4) [\[next>\]](https://www.openwall.com/lists/oss-security/2026/12/12/6) [\[day\]](https://www.openwall.com/lists/oss-security/2026/12/12) [\[month\]](https://www.openwall.com/lists/oss-security/2026/12) [\[year\]](https://www.openwall.com/lists/oss-security/2026) [\[list\]](https://www.openwall.com/lists/oss-security)

```
Message-ID: <CAHhJDrfNLGrP35vxUFWdsVeSR3xn6TG-978mtZq8y6nYMTzO-g@mail.gmail.com>
Date: Sat, 12 Dec 2026 09:22:04 +0300
From: Mohammed al-Ramadany <me@...jective.work>
To: oss-security@...ts.openwall.com
Subject: MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key
 recovery, pre-auth DoS, and more

Hi,

A note on topicality first: mt_wifi is MediaTek's proprietary Wi-Fi
access point driver, not open source software. I'm posting here
because it ships in the stock firmware of many routers that people on
this list run or support (GL.iNet, ASUS, Xiaomi, TP-Link, Cudy and
others), and because the practical fix for many of them is to move to
OpenWrt and the open source mt76 driver. If that is off-topic, please
drop this message.

Unlike mt76, mt_wifi does not use hostapd: it runs authentication, the
4-way handshake, SAE and WPS inside the kernel.

The issues below were run over the air against my own GL.iNet GL-MT6000
on firmware 4.11.4 (mt_wifi 7.6.7.1), from a device that does not know
the Wi-Fi password. This is published without prior coordination.

1. Authentication bypass (WPA3 and WPA2), in two steps.

   a. An association request that carries a WPS vendor element
      (dd 04 00 50 f2 04) is accepted without validating its RSN
      element, on any network with a visible SSID that is not
      WEP/TKIP-only. WPS does not have to be enabled.

   b. A refused association leaves its AKM on the station entry. A
      second association through (a) then starts a 4-way handshake in
      which the PMK is 32 zero bytes and both addresses are
      00:00:00:00:00:00. Message 1 is never sent, but the ANonce comes
      from GenRandom(), which is PRF-SHA1 keyed with 32 zero bytes over
      a MAC address and jiffies. The tick is recovered from any
      ordinary message 1. The handshake completed after 32 to 40
      guesses, followed by a DHCP lease. Works on WPA3-only (PMF
      required) and on WPA2-PSK; on WPA2 no legitimate client is
      needed.

2. Authentication bypass by reusing a stale SAE login. Association
   from the MAC address of a WPA3 client that logged in earlier and
   has left is accepted with no SAE exchange and no PMKID. The
   handshake then runs with a zero PMK and the real addresses, so
   nothing has to be guessed.

3. Unauthenticated frame injection. Plaintext data frames are accepted
   between association and the end of the 4-way handshake on WPA2, and
   from a station associated through 1a. The WPA2 case is
   CVE-2025-20674 (DEVCORE); the fix in MediaTek's 7.6.7.3 source is
   in none of the 7.6.x firmware images I examined.

4. Passive recovery of WPA3 session keys. RandomByte() is a 32-bit
   LFSR seeded once from jiffies. The AP's SAE rand and mask are 64
   consecutive output bytes, and their sum is sent in the clear as the
   commit scalar. Searching all 2^32 states takes about 10 seconds and
   gives the PMK of a captured WPA3 login without the password. The
   generator is known from WPS (CVE-2023-32831, pixiewps); its use for
   SAE is, as far as I can tell, not.

5. Predictable group key. The group master key equals the group nonce
   (both from GenRandom in the same tick). See Vanhoef and Piessens,
   USENIX Security 2016.

6. Client disconnection that bypasses PMF.

   a. One spoofed Authentication frame deletes a connected client's
      station entry: algorithm 1 to the client's own BSS, or algorithm
      0 to another BSS of the same AP. Related: CVE-2024-20137.

   b. One 4-address data frame naming another client as Address 4
      deletes that client's entry. GL.iNet 4.11.x requires a completed
      handshake from the sender; a session from 1b satisfies that.

7. Pre-authentication denial of service (router reboot).

   a. NULL pointer dereference in build_owe_dh_ie(): an association
      request that lists the OWE AKM without a Diffie-Hellman element.
      Two frames on a WPA2 network, three on WPA3-only. OWE does not
      have to be enabled.

   b. NULL pointer dereference in WPABuildPairMsg4(): an unencrypted
      EAPOL-Key frame shaped like message 3, sent to the AP after a
      WPA2 association. Three frames.

8. PMF bypass for action frames. The robustness check uses the
   category byte as received; the dispatcher clears its top bit.
   Category 0x85 is treated as not robust and handled as category 5.

The write-up lists 47 further issues found by fuzzing the driver in
emulation and by reading the binary, 17 of them memory safety bugs.
Some match CVEs that MediaTek has published; the fixes are mostly
absent from shipped firmware.

In the firmware images I examined, none fixes 1, 2, 4, 7 or 8.

Write-up, with links into copies of the driver source that third
parties have published:
  https://subjective.work/blog/saenguine/en.html

Mohammed
```

[Powered by blists](https://www.openwall.com/blists/) - [more mailing lists](https://lists.openwall.net)

Please check out the [Open Source Software Security Wiki](https://oss-security.openwall.org/wiki/), which is counterpart to this [mailing list](https://oss-security.openwall.org/wiki/mailing-lists/oss-security).

Confused about [mailing lists](https://www.openwall.com/lists/) and their use? [Read about mailing lists on Wikipedia](https://en.wikipedia.org/wiki/Electronic_mailing_list) and check out these [guidelines on proper formatting of your messages](https://www.complang.tuwien.ac.at/anton/mail-news-errors.html).

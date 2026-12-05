---
title: Google Play Integrity locks out alternative operating systems
link: https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems
source: hnrss-org
published: 2026-12-05T06:44:19Z
updated: 2026-12-05T06:44:19Z
first_seen: 2026-12-05T10:30:52.845004274Z
authors:
- DeepLogin
content: extracted
html: 2026-12-05-google-play-integrity-locks-out-alternative-operating.html
remote_preview:
  url: https://consumerrights.wiki/images/logo/new_fixed_logo.png
---

From Consumer Rights Wiki

In 2022, [Google](https://consumerrights.wiki/w/Google "Google") announced the deprecation of SafetyNet Attestation API and its replacement with **Play Integrity API**; the former was fully turned down in January 2025.[^1]

As the Play Integrity API relies on Google to certify devices, any applications requiring `MEETS_DEVICE_INTEGRITY` or `MEETS_STRONG_INTEGRITY` are only allowed on operating systems that Google allows. These integrity tiers are also only available for devices using Android version 13 and later.[^2]

In 2026, owners running GrapheneOS reported that [Volkswagen](https://consumerrights.wiki/w/Volkswagen "Volkswagen")'s official app would no longer let them control their cars; Volkswagen's support e-mail stated the app was supported only on "[Android](https://consumerrights.wiki/w/Android "Android") devices with supported operating system versions" and not on "custom ROMs, e.g. GrapheneOS, LineageOS," because it "relies on security-relevant system components and certified Android standards."[^3] A related Volkswagen change, the [Volkswagen Carnet API shutdown](https://consumerrights.wiki/w/Volkswagen_Carnet_API_shutdown "Volkswagen Carnet API shutdown"), routed third-party vehicle-data access through an official Volkswagen Group app.[^4]

Government identity software has adopted the same requirement. The Android app for the European Union's Digital Identity Wallet enforces Play Integrity; in February 2025, users opened a request on its official code repository titled "Please remove the requirement for Google Play Integrity," reporting that the check shut LineageOS, GrapheneOS, unlocked-bootloader, and older devices out of their digital government documents.[^5] The European Union's age-verification app drew the same criticism in July 2025 for requiring a Google-approved Android device or an [iPhone](https://consumerrights.wiki/w/IPhone "IPhone"); its developer, Scytales, responded that the app is a [white-label product](https://en.wikipedia.org/wiki/white-label_product "wikipedia:white-label product") and that Play Integrity is only one of the device checks an implementer can use.[^6][^7]

Google presents the API as an anti-fraud and anti-abuse tool. Its documentation says the service helps a developer "check that user actions and server requests are coming from your genuine app, installed by [Google Play](https://consumerrights.wiki/w/Google_Play "Google Play"), running on a genuine and certified Android device," and positions it against tampered app binaries, automated bots, and access from risky environments.[^8]

GrapheneOS argued the exclusion is a business decision rather than a security one, and that an app wanting a genuine hardware-backed guarantee already has a better tool.[^9] Its attestation compatibility guide says an app can support GrapheneOS "by using the standard Android hardware attestation API and permitting our official release signing keys," an approach it calls stronger than Play Integrity because it can "whitelist the keys of alternate operating systems."[^9] The project states the reason apps decline to do so directly:

> "The only reason they aren't permitting it is because we do not license Google Mobile Services (GMS) and these apps are enforcing Google's business interests rather than security."[^9]

[![](https://consumerrights.wiki/thumb.php?f=GrapheneOS-attestation-guide-business-interests.png&width=1440)](https://consumerrights.wiki/w/File:GrapheneOS-attestation-guide-business-interests.png)\
The GrapheneOS attestation compatibility guide states that apps blocking the system through Play Integrity do so because GrapheneOS does not license Google Mobile Services and "these apps are enforcing Google's business interests rather than security."

In May 2026, *Android Authority* reported the same position, quoting GrapheneOS that "Google's Play Integrity API bans using GrapheneOS despite it being far more secure than anything they permit" and describing the purpose of such checks, in the project's words, as "disallowing people from using hardware and software not approved by [Apple](https://consumerrights.wiki/w/Apple "Apple") or [Google](https://consumerrights.wiki/w/Google "Google")."[^10]

Unified Attestation presents itself as "a free, open-source alternative to Google Play Integrity" that an app can run alongside Google's own check; it is led by Volla Systeme GmbH.[^11] GrapheneOS opposes that scheme as well, arguing it would replace Google's gatekeeping with a new vendor-managed allow-list rather than open access to any hardened operating system.[^12][^13]

On the hardware side, in March 2026 [Motorola](https://consumerrights.wiki/w/Motorola "Motorola") announced a partnership with the GrapheneOS Foundation to build a future smartphone with GrapheneOS and to bring some of its security features to other Motorola devices, though the companies committed to no release date.[^14]

- [Right to repair](https://consumerrights.wiki/w/Right_to_repair "Right to repair")

[^1]: ["About the SafetyNet Attestation API deprecation"](https://web.archive.org/web/20261021230103/https://developer.android.com/privacy-and-security/safetynet/deprecation-timeline). *Android Developers*. 2026-03-06. Archived from the original on 2026-10-21. Retrieved 2026-10-21.

[^2]: ["Integrity verdicts"](https://developer.android.com/google/play/integrity/verdicts). *Android Developers*. 2026-10-23. [Archived](https://web.archive.org/web/20261118132109/https://developer.android.com/google/play/integrity/verdicts) from the original on 2026-11-18. Retrieved 2026-12-04.

[^3]: iswrong (2026-06-17). ["Volkswagen App"](https://discuss.grapheneos.org/d/35949-volkswagen-app/50). *GrapheneOS*. [Archived](https://web.archive.org/web/20260617200421/https://discuss.grapheneos.org/d/35949-volkswagen-app/50) from the original on 2026-06-17. Retrieved 2026-12-04.

[^4]: Born, Günter (2026-05-29). ["VW und Audi sperren API-Schnittstelle; "Smart-Home-Blackout" seit 27.05.2026 – Teil 1"](https://borncity.com/blog/2026/05/29/vw-und-audi-sperren-api-schnittstelle-smart-home-blackout-seit-27-05-2026-teil-1/) \[VW and Audi block API interface; "smart home blackout" since May 27, 2026 – Part 1\]. *Borncity* (in Deutsch). [Archived](https://web.archive.org/web/20260531220019/https://borncity.com/blog/2026/05/29/vw-und-audi-sperren-api-schnittstelle-smart-home-blackout-seit-27-05-2026-teil-1/) from the original on 2026-05-31. Retrieved 2026-12-04.

[^5]: BoGnY (2025-02-21). ["Please remove the requirement for Google Play Integrity"](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/issues/287). *[GitHub](https://consumerrights.wiki/w/GitHub "GitHub")*. [Archived](https://ghostarchive.org/archive/6VlST) from the original on 2026-12-04. Retrieved 2026-12-04.

[^6]: Holwerda, Thom (2025-07-28). ["The EU's age-verification application requires a Google or Apple account and Google-approved Android device or iPhone"](https://www.osnews.com/story/142908/the-eus-age-verification-application-requires-a-google-or-apple-account-and-google-approved-android-device-or-iphone/). *OSNews*. [Archived](https://ghostarchive.org/archive/atqyW) from the original on 2026-12-05. Retrieved 2026-12-04.

[^7]: Burt, Chris (2025-07-30). ["EU Age Verification app integrity checks won't depend on Google, Apple: Scytales"](https://www.biometricupdate.com/202507/eu-age-verification-app-integrity-checks-wont-depend-on-google-apple-scytales). *Biometric Update*. [Archived](https://web.archive.org/web/20250730220548/https://www.biometricupdate.com/202507/eu-age-verification-app-integrity-checks-wont-depend-on-google-apple-scytales) from the original on 2025-07-30. Retrieved 2026-12-04.

[^8]: ["Play Integrity API overview"](https://developer.android.com/google/play/integrity/overview). *Android Developers*. 2026-11-13. [Archived](https://web.archive.org/web/20261201204715/https://developer.android.com/google/play/integrity/overview) from the original on 2026-12-01. Retrieved 2026-12-04.

[^9]: ["Attestation compatibility guide"](https://grapheneos.org/articles/attestation-compatibility-guide). *GrapheneOS*. [Archived](https://web.archive.org/web/20261201105315/https://grapheneos.org/articles/attestation-compatibility-guide) from the original on 2026-12-01. Retrieved 2026-12-04.

[^10]: Sharma, Adamya (2026-05-10). ["GrapheneOS says Google is making life harder for rival operating systems and devices"](https://www.androidauthority.com/grapheneos-google-apple-approved-devices-web-warning-3665319/). *Android Authority*. [Archived](https://web.archive.org/web/20260511163818/https://www.androidauthority.com/grapheneos-google-apple-approved-devices-web-warning-3665319/) from the original on 2026-05-11. Retrieved 2026-12-04.

[^11]: ["Unified Attestation"](https://uattest.net/). *Unified Attestation*. Volla Systeme GmbH. [Archived](https://web.archive.org/web/20260818002233/https://uattest.net/) from the original on 2026-08-18. Retrieved 2026-12-04.

[^12]: GrapheneOS (2026-03-09). ["GrapheneOS on X"](https://x.com/GrapheneOS/status/2031041385554386960). *[X](https://consumerrights.wiki/w/X "X")*. [Archived](https://web.archive.org/web/20261205011414/https://ruf.st/GrapheneOS/status/2031041385554386960) from the original on 2026-12-05. Retrieved 2026-12-04.

[^13]: Cubbins, Dwayne (2026-03-10). ["GrapheneOS calls on privacy-focused app developers to boycott European Unified Attestation"](https://piunikaweb.com/2026/03/10/grapheneos-calls-on-privacy-focused-app-developers-to-boycott-european-unified-attestation/). *PiunikaWeb*. [Archived](https://web.archive.org/web/20260311163555/https://piunikaweb.com/2026/03/10/grapheneos-calls-on-privacy-focused-app-developers-to-boycott-european-unified-attestation/) from the original on 2026-03-11. Retrieved 2026-12-04.

[^14]: Schoon, Ben (2026-03-01). ["Motorola confirms GrapheneOS partnership for a future smartphone"](https://9to5google.com/2026/03/01/motorola-confirms-grapheneos-partnership-for-a-future-smartphone-porting-features/). *9to5Google*. [Archived](https://web.archive.org/web/20260302181802/https://9to5google.com/2026/03/01/motorola-confirms-grapheneos-partnership-for-a-future-smartphone-porting-features/) from the original on 2026-03-02. Retrieved 2026-12-04.

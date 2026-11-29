---
title: Your family should have a shared two-factor authentication code
link: https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/
source: hnrss-org
published: 2026-11-29T13:02:00Z
updated: 2026-11-29T13:02:00Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- robin_reala
labels:
- 2fa
- cybersecurity
- family
- mfa
- nablopomo
- security
- totp
content: extracted
html: 2026-11-29-your-family-should-have-a-shared-two-factor-authentication.html
remote_preview:
  url: https://shkspr.mobi/blog/wp-content/uploads/2026/10/TOTP.webp
  alt: Screenshot of two factor codes for popular sites. This image GPLv3 as per https://commons.wikimedia.org/wiki/File:Aegis_Authenticator_3.2_screenshot.png
---

"Hi mum. I've broken my phone - this is my new number. Can you save it please? xxx"

Despite not being a parent, a surprising number of my imaginary children have suffered phone-related calamities recently. If you're unfamiliar with the scam, that's *not* my child. It's someone [enslaved in a call-centre](https://humantraffickingsearch.org/resource/i-couldnt-escape-the-people-trafficked-into-call-centres-and-forced-to-scam-australians/) who will impersonate a relative and gradually extract your money, banking details, or personal information.

When I was a schoolboy, I had it drilled into me that I was *not* to take a lift home from school with a stranger - even if they did claim to know my parents. No matter how convincing they were, how reputable they looked, or whether they offered sweets, I was to refuse to go with them.

Unless they knew the family password!

Yup, my family had a password. Only to be used in the direst emergencies! A phrase that even now - several decades later - is burned into my brain. But humans are unreliable and prone to forgetting. A stranger could eavesdrop on the password. A trusted friend might turn traitor. If only there was a better way.

Well, now we have that technology. The "Time-based One Time Passcode" is probably familiar to you. It's that app that you have which shows a code which changes every 30 seconds. You know - this one:

![Screenshot of two factor codes for popular sites. This image GPLv3 as per https://commons.wikimedia.org/wiki/File:Aegis_Authenticator_3.2_screenshot.png](https://shkspr.mobi/blog/wp-content/uploads/2026/10/TOTP.webp)

Anyone can create those codes. I'm going to show you how to use them to protect your family, how to generate the codes, and where it might go wrong.

## [The Basics](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#the-basics)

1. Generate a new QR code for a Time-based One Time Password (TOTP).
2. Have every member of your family scan **the same code** into their authenticator app.
3. When you want to verify that you're speaking to a family member, ask them for the first half of the current code.
4. They should then verify you by asking you for the second half of the current code.

You can use any TOTP code generator you like. I've built one which runs in your browser and doesn't send data to anyone. Gather your loved ones around a single laptop and point your browser at:

[https://edent.codeberg.page/Family-TOTP-QR-Generator/](https://edent.codeberg.page/Family-TOTP-QR-Generator/)

Get everyone to scan the code using their normal authenticator app. Make sure all your apps show the exact same number on screen.

## [How To Verify](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#how-to-verify)

You are Alice. You receive a call or text from someone claiming to be Bob.

- A: Hello?
- B: It's me! Bob!
- A: Really? What are the *first* three digits of the family code?
- B: 867.
- A: Thank you, Bob. That's correct.
- B: You're welcome, Alice. Please can you give me the *last* three digits of the family code?
- A: 309.
- B: Correct! What a safe and secure family we are!

### [Why Split The Code?](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#why-split-the-code)

You don't *need* to have one person read half the code and the other person read the rest of it. You could wait for the code to roll-over to the next one. But that takes time. Sure, an attacker has a 1-in-a-thousand chance to guess the correct code, but I think that's an acceptable risk.

### [Why Verify In Both Directions?](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#why-verify-in-both-directions)

It's very easy for a scammer to say "Yes, that's the correct code" without knowing the actual code. This gives both family members confidence that they are speaking to someone they trust.

## [What This *Doesn't* Protect Against](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#what-this-doesnt-protect-against)

This is in no way a foolproof system. There are five main failure modes.

1. Compromised device.
2. Coercion.
3. Interception.
4. Impersonation.
5. Drift

### [Compromised device](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#compromised-device)

If the device holding the code is stolen, unlocked, or hacked then an attacker can read out the correct code. You have verified the code, but not the person.

### [Coercion](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#coercion)

If someone is threatening one of the parties, they are likely to read out the correct code. You have verified the person but not their actions.

### [Interception](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#interception)

Often known as a [Man In The Middle attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) - someone could be sitting between Alice and Bob. Bob tells the middle-man the code, who passes it on to Alice. Then Alice tells the middle-man her code, who passes it on to Bob. Thus verified, the middle-man can now communicate with either without raising suspicion.

### [Impersonation](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#impersonation)

One code shared by many people means any of those people can pretend to be each other. A brother can pretend to be a sister, for example. You *could* set up a separate code for every individual - but that might be a lot of work, especially in a large family.

How seriously you take those as possible threats depends very much on your risk profile.

### [Drift](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#drift)

The codes change every 30 seconds. Most phones keep reasonably good time - and most code apps will show the upcoming code. But there's always a possibility that your two phones will be so out of sync that the code won't validate. It's fine to accept the previous or next code.

There's an option [on my code generator](https://edent.codeberg.page/Family-TOTP-QR-Generator/) to have 5 or 10 minute codes. Sadly, some security apps don't support that - so check that all your family's devices show the same code when registering.

## [Is This Worth It?](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#is-this-worth-it)

It is now [easy to clone people's voices using AI](https://www.bbc.co.uk/news/articles/c1lg3ded6j9o) - how sure are you that you'd recognise a family member's voice over a crackly phone line?

Even video calls aren't totally safe. A few years ago, [several AI generated corporate executives](https://edition.cnn.com/2024/05/16/tech/arup-deepfake-scam-loss-hong-kong-intl-hnk) were placed on a video call and used to convince an employee to transfer a vast sum of money.

Hopefully you have enough in-jokes with your family to spot an impersonator, and I'm sure you've spent hours with your parents teaching them about scams, and - yes - this isn't fool-proof. If someone genuinely has lost their phone, you'll need another way to verify them.

Scams like the "Hi mum" one often target people who are overly trusting. It might feel weird to start off all conversations will a password check - but getting into the habit of regularly checking will help normalise it. Practice makes perfect. If you have elderly parents or easily distracted kids, you need to build this up as a habit. It isn't just for emergencies; it needs to be normal.

But I think it's a relatively simple way to add an extra layer of protection to your family chats.

## [Thanks](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/#thanks)

Many thanks to my beta readers - Julia, Ryan, Phil, doop, Juliet, Dan, Sam, Brunelo, David, and some anonymous friends.

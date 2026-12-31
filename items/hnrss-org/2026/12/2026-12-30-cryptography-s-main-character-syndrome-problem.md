---
title: Cryptography's Main-Character-Syndrome Problem
link: https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html
source: hnrss-org
published: 2026-12-30T21:55:29Z
updated: 2026-12-30T21:55:29Z
first_seen: 2026-12-31T01:54:08.833700093Z
authors:
- upofadown
content: extracted
html: 2026-12-30-cryptography-s-main-character-syndrome-problem.html
---

**Peter Gutmann** [pgut001 at cs.auckland.ac.nz](mailto:cryptography%40metzdowd.com?Subject=Re%3A%20%5BCryptography%5D%20Cryptography%27s%20Main-Character-Syndrome%20Problem&In-Reply-To=%3CSY9P300MB881477AE6C48B1DABD33A4F591EE5A2%40SY9P300MB881477.AUSP300.PROD.OUTLOOK.COM%3E "[Cryptography] Cryptography's Main-Character-Syndrome Problem") \
 *Sat Dec 19 22:23:43 EST 2026*

- Previous message (by thread): [\[Cryptography\] The October 2008 whitepaper draft against the January 2009 copy: observations and one inference](https://www.metzdowd.com/pipermail/cryptography/2026-December/039868.html)
- Next message (by thread): [\[Cryptography\] Everbit: post-quantum recursive proofs over binary fields](https://www.metzdowd.com/pipermail/cryptography/2026-December/039871.html)
- **Messages sorted by:** [\[ date \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/date.html#39869) [\[ thread \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/thread.html#39869) [\[ subject \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/subject.html#39869) [\[ author \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/author.html#39869)

* * *

```
My contribution to the debate:

Cryptography's Main-Character-Syndrome Problem

This morning I got the daily notification of data breaches, six today so far,
with 164 total in the last week for Aus/NZ alone
(https://dailybriefing.groundwiresecurity.com/nz).  Those are relatively
modest numbers, the Netherlands alone had five hundred in the past week
(https://nos.nl/artikel/2644306-aantal-datalekken-schiet-omhoog-door-ai-ruim-500-in-een-week).
Many of these are close to top-to-bottom compromises, not just "the attackers
may have got your email address and pizza topping preference".

At the same time I also got my daily dose of cryptography blind panic, today
from Microsoft, over either a threat that after 25 years of effort and
hundreds of millions of dollars spent no-one has been able to prove exists
(https://www.cs.auckland.ac.nz/~pgut001/pubs/bollocks.pdf) or a different
threat where even the people who announced it said it wasn't practical
(https://hexagonmath.org/2612.03048v1).

Let's go back in time a bit.  In 2012 a number of researchers independently
discovered that the keys that a great many sites were using for DKIM email
protection were extremely weak, going as low as 384 bits for RSA.  This use of
weak keys was pervasive across a who's-who of sites that were tested,
including Amazon, Apple, Dell, eBay, HP, HSBC, LinkedIn, Match.com, PayPal,
SBCGlobal, Twitter, US Bank, and Yahoo.  Out of a total of nearly 12,000 DKIM-
using domains, over 4,000 were using keys so weak that they could be broken by
a dedicated individual.  A full fourteen years later there were still nearly
2,500 organisations using keys under 1024 bits, alongside 18 who had published
their DKIM private keys in the DNS.

Aaaand... nothing happened.  Despite many of the DKIM keys being laughably
weak, there is no evidence that anyone ever attacked them because they weren't
protecting anything worth attacking.  The lack of effectiveness was informally
confirmed more than a decade later when an evaluation of a range of email
providers and software that used DKIM (alongside other email-protection
mechanisms like SPF and DMARC) found that all of them were vulnerable to a
range of spoofing attacks, making the strength, or lack thereof, of the crypto
used irrelevant

There was a quote at an OWASP conference two years ago
(https://appsec.org.nz/conference-2025/) by someone who worked for a large
pen-testing/audit organisation:

  "Nobody ever got compromised running TLS 1.0"

Let me put that into more perspective by extending it a bit:

  "Nobody ever got compromised running TLS 1.0 with its half-century-old crypto"

Attackers don't care what algorithm you use or what key size you use or
whether you're following the latest crypto fashion statement or not
(https://kiwicon.org/site_media/poster_shit.pdf), because the crypto isn't
defending against anything that they're doing.  Use literally any algorithm or
key size (apart from the completely broken ones) and it won't make any
difference.  Use half-century-old Diffie-Hellman + RSA + triple DES encryption
(TLS 1.0, see above) and you'll be just as secure (probably more so because
it's had more battle-hardening and time-testing) than if you use AES-SIV and
ML-KEM and SLH-DSA because it's not something the attackers care about.
Cryptographers will argue endlessly that their particular fashion statement is
EUF-CMA while the other side's fashion statement isn't (you've probably never
heard of EUF-CMA and its close cousin SUF-CMA, they're part of a bunch of
things cryptographers have made up to use against other cryptographers in
arguments over whose design is the more cromulent), but attackers don't even
know EUF-CMA exists when they casually stroll around the cryptography that has
it.

The IETF crypto-related mailing lists are currently an unstoppable firehose of
every random crypto idea anyone has ever had put into RFC form (with
accompanying arguments claiming that my one is better than yours because it's
EUF-CMA), creating an enormous denial-of-service attack because no outside
observer can disentangle the mixed-messaging flood to figure out what to do.
The end result is a trigger for the cryptographic hoarding of toilet paper by
repeatedly telling people that they need to panic but not what the real,
actual threat (rather than the theoretical bogeyman) is or what a single
unambiguous thing to address that threat is.

If instead of spending decades chasing the latest fashion statement in crypto,
and more recently chasing all of them at the same time, all of that effort had
been put into finding buffer overflows, injection vulnerabilities, incorrect
configurations, broken access control, etc, would we be more or less safe than
we are now?  In other words has all the effort put into crypto beyond the
basic stuff above, at the expense of other security work, made us more or less
safe?  (The answer is that we're less safe, in case it's not obvious).
Cryptography isn't part of the solution any more, it's now part of the
problem.

So I have a modest proposal:

We take the cryptography panic-mongers and lock them away in a room somewhere
quiet, with the walls painted in soothing colours, a plentiful supply of
crayons and paper, no access to sharp objects, and leave them to do their
thing in peace.  In the meantime everyone else can focus on dealing with the
attacks that real-world attackers are actually using without being distracted
by today's panic from cryptographers over things that only other
cryptographers (but not any actual attackers) care about.

And that might address cryptography's main-character-syndrome problem.

Peter.
```

* * *

- Previous message (by thread): [\[Cryptography\] The October 2008 whitepaper draft against the January 2009 copy: observations and one inference](https://www.metzdowd.com/pipermail/cryptography/2026-December/039868.html)
- Next message (by thread): [\[Cryptography\] Everbit: post-quantum recursive proofs over binary fields](https://www.metzdowd.com/pipermail/cryptography/2026-December/039871.html)
- **Messages sorted by:** [\[ date \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/date.html#39869) [\[ thread \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/thread.html#39869) [\[ subject \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/subject.html#39869) [\[ author \]](https://www.metzdowd.com/pipermail/cryptography/2026-December/author.html#39869)

* * *

[More information about the cryptography mailing list](https://www.metzdowd.com/mailman/listinfo/cryptography)

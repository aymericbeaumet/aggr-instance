---
title: What is your personal infosec setup?
link: https://lobste.rs/s/l9iu1f/what_is_your_personal_infosec_setup
source: lobste-rs
published: 2026-12-09T10:38:00Z
updated: 2026-12-09T10:38:00Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- by dhruvp
labels:
- ask
- security
summary: With all the recent breaches and lots more to come, what are you all doing for your personal security?
content: extracted
html: 2026-12-09-what-is-your-personal-infosec-setup.html
remote_preview:
  url: https://lobste.rs/touch-icon-144.png
---

Same as it was 10 years ago. Get rid of stuff you don't need. Keep things simple, don't follow every trend, understand what your software is doing. Update your software.

Also makes life in general a lot easier. And also non-software security a lot better, eg. no worries about someone phishing you on services you don't have, copying digital keys you don't have, hacking your (security) camera, pretending to be a someone from some company.

Helped with every big "newsworthy" security scare as well as Archlinux AUR, npm fiascos, Java related holes, etc.

\[The rest of this is extended context\]

I think people would be well served if they just skipped things they don't actually know what they need them for (Kubernetes, Containers, etc. are classics where even self-declared experts tend to fail giving a non-hand wavy reason even though there are good reasons for using them). Subscriptions, memberships, accounts, etc. Virus Scanners, Fortinet are other classics. And especially when doing something professionally or if it is important in any way, make sure you actually have some understanding what you are doing.

I know, it's often borderline irrelevant in terms of careers to have an understanding of what it is that you are doing, but keep in mind that this is true for each and every company to entrust with your data as well. Google, Microsoft, Facebook, Apple, etc. might have hired geniuses, but they likely didn't take a glimpse on whatever you are depending your "life" on. They are huge companies and are bound to have whole teams of people that slipped through the cracks in the interviewing process. Also companies rarely if ever get big and rich by putting large parts of their money into quality. I so want to believe there are exceptions, but it feels like one of my biggest learning.

The same is of course also true for open source and non profit communities at large, even though I like to tell myself that there are some projects out there that focus on quality over fame and donations. It's usually the ones that don't say "yes" to every contribution coming along.

I don't wanna call out anyone and personally think that eg. regulation in terms of guaranteed security/liability and so on are mostly a way for big players to prevent competition. I also don't think it's ethically bad to give in to the market demanding bad crap. But I think on a personal and state level less is more and the need of Web Application Firewalls, Fortinet, and other dedicated solutions is a sign that you *might* be doing something wrong. And I know a lot of it is also for compliance, insurance and so on. But see the struggles of people and companies with fancy security software that didn't prevent ransomware, while a simple but proper backup would have driven criminals out of business.

I don't think that LLMs change a whole lot there. LLMs if anything made this a whole lot more obvious and to some degree measurable especially in terms of smaller projects focusing on simplicity that tend to stand out in terms of security issues.

And we've known this from physical security. You want the thing that prevents people from dying to not be some fancy thing with a microchip and software, maybe even software that needs regular updates, but something that in best case only relies on basic physics and simple verifiable mechanisms.

Of course all of that is not always possible, but it should be a goal for anyone who does security and not security marketing.

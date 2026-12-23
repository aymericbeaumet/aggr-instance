---
title: Please just email me security reports
link: https://lobste.rs/s/u6lrzv/please_just_email_me_security_reports
source: lobste-rs
published: 2026-12-23T14:38:59Z
updated: 2026-12-23T14:38:59Z
first_seen: 2026-12-23T17:51:05.916985433Z
authors:
- by pushcx
labels:
- meta
- security
summary: 'Quick reminder. My profile and our repo''s SECURITY.txt have said for years to email me to report potential security problems. Like every open source maintainer, I''ve seen a sharp increase in reports this year. I take security reports seriously, I try to give credit how people prefer (not at all, in the commit message, with a hatted comment on their blog post submitted to the site, in a reference letter). I''m not any kind of security expert (obvious from the commit log) or especially familiar with security culture norms, but please don''t do whatever this is. Because Lobsters is an entirely noncommercial hobby project I can post about this and as promised get blacklisted, even get 0-days dumped or sold. But please just talk to me instead. From: KVC Onboarding kvc-onboarding@kohirc.com To: peter@push.cx Subject: [Kohi Vulnerability Coordination] 55 validated security finding(s) in Lobsters: one in full, the rest when you join KVC Date: Wed, 23 Dec 2026 08:28:19 -0000 Message-ID: 179801449961.1.15554910020805703304@kohirc.com Auto-Submitted: auto-generated X-KVC-Outbox: 147 List-Unsubscribe: https://kvc.bspider.io/onboarding/stop/[redacted] MIME-Version: 1.0 Content-Type: multipart/alternative; boundary="===============1631897850369701923==" Lines: 2203 Tags: $HasAttachment KVC Kohi Vulnerability Coordination Validated findings for Lobsters Hello Lobsters, Blue Spider, an automated source-code auditor, found and proved 55 validated finding(s) in Lobsters 9a4b9e7, pinned to commit 9a4b9e74b291, filed as KVC-2026-01161 to KVC-2026-01215. We coordinate the disclosure, free of charge, so you can fix it before it is public. New to KVC? The Guide (https://kvc.bspider.io/guide) walks through every step, from this email to publication, with the dates. High: 2 Medium: 38 Low: 14 One finding in full This first email shows one finding in full, handpicked by KRC to show that the findings are real: Unused ActiveStorage routes let anonymous visitors write arbitrary files into the volume that holds the SQLite databases (High, CWE-770, KVC-2026-01162). Its write-up, the working proof of concept, the exact request and response and the evidence are in one password-protected zip held on KVC. We send the link, never the file. Download the evidence (.zip) (https://kvc.bspider.io/bundle/[redacted]) Password: [redacted] The other 54 findings What they are, by class of weakness. No title and no detail of them is given before Lobsters has joined; each opens on your KVC dashboard once it has. Weakness Severity Found CWE-407 Inefficient Algorithmic Complexity High 1 CWE-863 Incorrect Authorization Medium 4 Low 1 5 CWE-200 Information Disclosure Medium 4 CWE-602 Client-Side Enforcement of Server-Side Security Medium 1 Low 2 Unrated 1 4 CWE-770 Allocation of Resources Without Limits or Throttling Medium 4 CWE-841 Improper Enforcement of Behavioral Workflow Medium 3 CWE-345 Insufficient Verification of Data Authenticity Medium 2 CWE-672 Operation on a Resource after Expiration or Release Medium 2 CWE-799 Improper Control of Interaction Frequency Medium 2 CWE-1462 Improper Session Management Medium 1 Low 1 2 CWE-201 Insertion of Sensitive Information Into Sent Data Medium 1 CWE-204 Observable Response Discrepancy Medium 1 CWE-213 Exposure of Sensitive Information Due to Incompatible Policies Medium 1 CWE-294 Authentication Bypass by Capture-replay Medium 1 CWE-319 Cleartext Transmission of Sensitive Information Medium 1 CWE-349 Acceptance of Extraneous Untrusted Data With Trusted Data Medium 1 CWE-352 Cross-Site Request Forgery (CSRF) Medium 1 CWE-598 Use of HTTP Request With Sensitive Query String Medium 1 CWE-620 Unverified Password Change Medium 1 CWE-640 Weak Password Recovery Mechanism for Forgotten Password Medium 1 CWE-650 Trusting HTTP Permission Methods on the Server Side Medium 1 CWE-703 Improper Check or Handling of Exceptional Conditions Medium 1 CWE-807 Reliance on Untrusted Inputs in a Security Decision Medium 1 CWE-918 Server-Side Request Forgery (SSRF) Medium 1 CWE-1188 Initialization of a Resource with an Insecure Default Medium 1 CWE-367 Time-of-check Time-of-use (TOCTOU) Race Condition Low 2 CWE-93 Improper Neutralization of CRLF Sequences Low 1 CWE-223 Omission of Security-relevant Information Low 1 CWE-288 Authentication Bypass Using an Alternate Path or Channel Low 1 CWE-359 Exposure of Private Personal Information to an Unauthorized Actor Low 1 CWE-451 User Interface (UI) Misrepresentation of Critical Information Low 1 CWE-697 Incorrect Comparison Low 1 CWE-837 Improper Enforcement of a Single, Unique Action Low 1 CWE-1220 Insufficient Granularity of Access Control Low 1 Answer each finding, report the fix and reach disclosure in your KVC dashboard, with the people of your organisation you invite. One place for every finding about your software, now and later. Join KVC (https://kvc.bspider.io/invite/[redacted]) 21 days to join, then 45 days for each finding Lobsters has 21 days from this email to join KVC: the last day is 13 January 2027. That time is for joining, not for fixing. Each finding''s 45 days start the moment someone from Lobsters joins through the link in this email, the finding shown in full included; when they end, a finding not fixed is published in full with its proof of concept. Nothing extends either clock. A finding you report fixed before then is published with your fix. What not joining costs A blacklist, and full disclosure. If nobody from Lobsters has joined by 13 January 2027, Lobsters is blacklisted on KVC and every finding in github.com/lobsters/lobsters is published in full, with its proof of concept. A vendor with reputation on KVC is first restricted, as a warning. Your whole software line. A blacklist is the vendor''s, not one product''s: it covers every software Lobsters publishes, also what it releases later. Each is rated "Acted in bad faith" on KVC, the blacklist has no end date, and the operators of that software are warned. Mothra. A finding that leaves coordination may be sold on the Mothra marketplace instead of being coordinated with you. What joining gives A public ranking that speaks for you. KVC ranks vendors by how they answer and fix. Every answer and every fix earns Lobsters points, and the people who run your software see them. A free full audit. Fix 70 percent of an audit''s findings through Mutual Coordination (your fix, confirmed by both sides and signed off by you by email) and Lobsters earns one full Blue Spider audit of any codebase it owns, free of charge. Where coordination happens On KVC, and nowhere else. Kohi Research Collective coordinates every finding on KVC. It does not move a case to Lobsters''s own ticketing system, to HackerOne, Bugcrowd or any other bug-bounty or vendor platform, and files no report there. Replies to this email are not read: once Lobsters has joined, every finding is answered on KVC, in its own thread. Paid work. Coordination costs nothing. If Lobsters wants Kohi Research Collective''s paid work, an audit of another codebase, a re-test of a fix or ongoing auditing, write to kvc@kohirc.com. Reminders, and opting out Until someone from Lobsters has joined, KVC writes to this address again on day 7 (30 December 2026), day 14 (06 January 2027) and day 19 (11 January 2027). The reminders stop the moment someone joins. Opt out of onboarding (https://kvc.bspider.io/onboarding/stop/[redacted]) only to refuse coordination: Lobsters is then blacklisted on KVC at once and cannot join afterwards, the links to join in KVC''s emails stop working, and on 13 January 2027 every finding is published in full, with its proof of concept, or sold on the Mothra marketplace. The emails stop with it. Replies to this email are not read. Answer in KVC, under Threads: every question, dispute or fix notice is a numbered thread there, and KRC answers within two working days. KVC is not offered in every country. If its pages do not open from your network, ask for an exception at ban.kohirc.com (https://ban.kohirc.com). The Guide: how coordination on KVC works, step by step (https://kvc.bspider.io/guide) Our vulnerability coordination guidelines (https://kvc.bspider.io/policy/coordination) Our privacy policy (https://kvc.bspider.io/policy/privacy) Scanned by Blue Spider This audit was produced by Blue Spider, Kohi Research Collective''s zero-day engine. KVC, Kohi Vulnerability Coordination, run by Kohi Research Collective. You received this because validated findings about your software were filed with us.'
content: extracted
html: 2026-12-23-please-just-email-me-security-reports.html
remote_preview:
  url: https://lobste.rs/touch-icon-144.png
---

Quick reminder. [My profile](https://lobste.rs/~pushcx#:~:text=E%2Dmail%20my%20first%20name%20@push.cx%20regarding%20site%20security) and our repo's [SECURITY.txt](https://github.com/lobsters/lobsters/blob/main/SECURITY.md) have said for years to email me to report potential security problems. Like every open source maintainer, I've seen a [sharp increase in reports](https://lobste.rs/c/c2z24c) this year. I take security reports seriously, I try to give credit how people prefer (not at all, in the commit message, with a hatted comment on their blog post submitted to the site, in a reference letter). I'm not any kind of security expert (obvious from the commit log) or especially familiar with security culture norms, but please don't do whatever this is. Because Lobsters is an entirely noncommercial hobby project I can post about this and as promised get blacklisted, even get 0-days dumped or sold. But please just talk to me instead.

From: KVC Onboarding [kvc-onboarding@kohirc.com](mailto:kvc-onboarding@kohirc.com) To: [peter@push.cx](mailto:peter@push.cx) Subject: \[Kohi Vulnerability Coordination\] 55 validated security finding(s) in Lobsters: one in full, the rest when you join KVC Date: Wed, 23 Dec 2026 08:28:19 -0000 Message-ID: [179801449961.1.15554910020805703304@kohirc.com](mailto:179801449961.1.15554910020805703304@kohirc.com) Auto-Submitted: auto-generated X-KVC-Outbox: 147 List-Unsubscribe: [https://kvc.bspider.io/onboarding/stop/[redacted]](https://kvc.bspider.io/onboarding/stop/%5Bredacted%5D) MIME-Version: 1.0 Content-Type: multipart/alternative; boundary="===============1631897850369701923==" Lines: 2203 Tags: $HasAttachment

KVC

Kohi Vulnerability Coordination

Validated findings for Lobsters

Hello Lobsters, Blue Spider, an automated source-code auditor, found and proved 55 validated finding(s) in Lobsters 9a4b9e7, pinned to commit 9a4b9e74b291, filed as KVC-2026-01161 to KVC-2026-01215. We coordinate the disclosure, free of charge, so you can fix it before it is public.

New to KVC? The Guide ([https://kvc.bspider.io/guide](https://kvc.bspider.io/guide)) walks through every step, from this email to publication, with the dates.

High: 2 Medium: 38 Low: 14

One finding in full

This first email shows one finding in full, handpicked by KRC to show that the findings are real: Unused ActiveStorage routes let anonymous visitors write arbitrary files into the volume that holds the SQLite databases (High, CWE-770, KVC-2026-01162). Its write-up, the working proof of concept, the exact request and response and the evidence are in one password-protected zip held on KVC. We send the link, never the file.

Download the evidence (.zip) ([https://kvc.bspider.io/bundle/[redacted]](https://kvc.bspider.io/bundle/%5Bredacted%5D))

Password: \[redacted\]

The other 54 findings

What they are, by class of weakness. No title and no detail of them is given before Lobsters has joined; each opens on your KVC dashboard once it has.

Weakness Severity Found

CWE-407 Inefficient Algorithmic Complexity High 1

CWE-863 Incorrect Authorization Medium 4 Low 1 5

CWE-200 Information Disclosure Medium 4

CWE-602 Client-Side Enforcement of Server-Side Security Medium 1 Low 2 Unrated 1 4

CWE-770 Allocation of Resources Without Limits or Throttling Medium 4

CWE-841 Improper Enforcement of Behavioral Workflow Medium 3

CWE-345 Insufficient Verification of Data Authenticity Medium 2

CWE-672 Operation on a Resource after Expiration or Release Medium 2

CWE-799 Improper Control of Interaction Frequency Medium 2

CWE-1462 Improper Session Management Medium 1 Low 1 2

CWE-201 Insertion of Sensitive Information Into Sent Data Medium 1

CWE-204 Observable Response Discrepancy Medium 1

CWE-213 Exposure of Sensitive Information Due to Incompatible Policies Medium 1

CWE-294 Authentication Bypass by Capture-replay Medium 1

CWE-319 Cleartext Transmission of Sensitive Information Medium 1

CWE-349 Acceptance of Extraneous Untrusted Data With Trusted Data Medium 1

CWE-352 Cross-Site Request Forgery (CSRF) Medium 1

CWE-598 Use of HTTP Request With Sensitive Query String Medium 1

CWE-620 Unverified Password Change Medium 1

CWE-640 Weak Password Recovery Mechanism for Forgotten Password Medium 1

CWE-650 Trusting HTTP Permission Methods on the Server Side Medium 1

CWE-703 Improper Check or Handling of Exceptional Conditions Medium 1

CWE-807 Reliance on Untrusted Inputs in a Security Decision Medium 1

CWE-918 Server-Side Request Forgery (SSRF) Medium 1

CWE-1188 Initialization of a Resource with an Insecure Default Medium 1

CWE-367 Time-of-check Time-of-use (TOCTOU) Race Condition Low 2

CWE-93 Improper Neutralization of CRLF Sequences Low 1

CWE-223 Omission of Security-relevant Information Low 1

CWE-288 Authentication Bypass Using an Alternate Path or Channel Low 1

CWE-359 Exposure of Private Personal Information to an Unauthorized Actor Low 1

CWE-451 User Interface (UI) Misrepresentation of Critical Information Low 1

CWE-697 Incorrect Comparison Low 1

CWE-837 Improper Enforcement of a Single, Unique Action Low 1

CWE-1220 Insufficient Granularity of Access Control Low 1

Answer each finding, report the fix and reach disclosure in your KVC dashboard, with the people of your organisation you invite. One place for every finding about your software, now and later.

Join KVC ([https://kvc.bspider.io/invite/[redacted]](https://kvc.bspider.io/invite/%5Bredacted%5D))

21 days to join, then 45 days for each finding

Lobsters has 21 days from this email to join KVC: the last day is 13 January 2027. That time is for joining, not for fixing. Each finding's 45 days start the moment someone from Lobsters joins through the link in this email, the finding shown in full included; when they end, a finding not fixed is published in full with its proof of concept. Nothing extends either clock. A finding you report fixed before then is published with your fix.

What not joining costs

A blacklist, and full disclosure. If nobody from Lobsters has joined by 13 January 2027, Lobsters is blacklisted on KVC and every finding in github.com/lobsters/lobsters is published in full, with its proof of concept. A vendor with reputation on KVC is first restricted, as a warning.

Your whole software line. A blacklist is the vendor's, not one product's: it covers every software Lobsters publishes, also what it releases later. Each is rated "Acted in bad faith" on KVC, the blacklist has no end date, and the operators of that software are warned.

Mothra. A finding that leaves coordination may be sold on the Mothra marketplace instead of being coordinated with you.

What joining gives

A public ranking that speaks for you. KVC ranks vendors by how they answer and fix. Every answer and every fix earns Lobsters points, and the people who run your software see them.

A free full audit. Fix 70 percent of an audit's findings through Mutual Coordination (your fix, confirmed by both sides and signed off by you by email) and Lobsters earns one full Blue Spider audit of any codebase it owns, free of charge.

Where coordination happens

On KVC, and nowhere else. Kohi Research Collective coordinates every finding on KVC. It does not move a case to Lobsters's own ticketing system, to HackerOne, Bugcrowd or any other bug-bounty or vendor platform, and files no report there. Replies to this email are not read: once Lobsters has joined, every finding is answered on KVC, in its own thread.

Paid work. Coordination costs nothing. If Lobsters wants Kohi Research Collective's paid work, an audit of another codebase, a re-test of a fix or ongoing auditing, write to [kvc@kohirc.com](mailto:kvc@kohirc.com).

Reminders, and opting out

Until someone from Lobsters has joined, KVC writes to this address again on day 7 (30 December 2026), day 14 (06 January 2027) and day 19 (11 January 2027). The reminders stop the moment someone joins.

Opt out of onboarding ([https://kvc.bspider.io/onboarding/stop/[redacted]](https://kvc.bspider.io/onboarding/stop/%5Bredacted%5D)) only to refuse coordination: Lobsters is then blacklisted on KVC at once and cannot join afterwards, the links to join in KVC's emails stop working, and on 13 January 2027 every finding is published in full, with its proof of concept, or sold on the Mothra marketplace. The emails stop with it.

Replies to this email are not read. Answer in KVC, under Threads: every question, dispute or fix notice is a numbered thread there, and KRC answers within two working days.

KVC is not offered in every country. If its pages do not open from your network, ask for an exception at ban.kohirc.com ([https://ban.kohirc.com](https://ban.kohirc.com)).

The Guide: how coordination on KVC works, step by step ([https://kvc.bspider.io/guide](https://kvc.bspider.io/guide)) Our vulnerability coordination guidelines ([https://kvc.bspider.io/policy/coordination](https://kvc.bspider.io/policy/coordination)) Our privacy policy ([https://kvc.bspider.io/policy/privacy](https://kvc.bspider.io/policy/privacy))

Scanned by Blue Spider This audit was produced by Blue Spider, Kohi Research Collective's zero-day engine.

KVC, Kohi Vulnerability Coordination, run by Kohi Research Collective. You received this because validated findings about your software were filed with us.

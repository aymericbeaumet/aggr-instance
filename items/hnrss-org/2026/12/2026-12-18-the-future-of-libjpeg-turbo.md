---
title: The Future of Libjpeg-Turbo
link: https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959
source: hnrss-org
published: 2026-12-18T14:18:32Z
updated: 2026-12-18T14:18:32Z
first_seen: 2026-12-18T19:39:56.170984405Z
authors:
- Y-bar
content: extracted
html: 2026-12-18-the-future-of-libjpeg-turbo.html
remote_preview:
  url: https://opengraph.githubassets.com/19e861685c297e69f8111d0bf6cec1923480740129f419e7cb18c16189c97234/libjpeg-turbo/libjpeg-turbo/discussions/959
  alt: I won't mince words. The future of libjpeg-turbo is very uncertain. AI has increased the pace of bug reports by at least 10x. I will grant that the false positive rate is a lot lower than it used t...
---

I won't mince words. The future of libjpeg-turbo is very uncertain.

AI has increased the pace of bug reports by at least 10x. I will grant that the false positive rate is a lot lower than it used to be, so LLMs are getting better. However, the issues they are finding are incredibly pedantic and unlikely to be encountered by real-world applications. AI has created an arms race for security research, as well as a perverse incentive to find issues in ubiquitous open source software such as libjpeg-turbo. Security researchers want to be the first to report such an issue, and they often seem to care more about receiving prominent credit than about the health of the project they are reporting against. (Open source projects have traditionally not credited bug reporting, in part because it creates that perverse incentive.) Thus, the field of security research has expanded to practically anyone who can write an AI prompt, and it has become much more difficult for open source project maintainers to separate the wheat from the chaff. (I've had to shut down public access to our pull request and security advisory systems because of AI spam.)

AI has made it possible to find and report bugs at superhuman speed, but it still takes the same or a greater amount of human effort to do due diligence on those reports. (It often takes more effort to process an AI-generated bug report, because LLMs tend to beat 15 dead horses over 5 pages before finally reaching the point.) I want libjpeg-turbo to be bug-free, but the reality is that I now have to field 5 years' worth of bug reports in a matter of months. It has completely overwhelmed the General Fund to the point that I have had to contribute 300 hours of unfunded labor in the last 6 months, most of it toward bug fixes or doing due diligence on false positives. Assuming current levels of individual and corporate sponsorship, and assuming I translate donations into hours at a meager rate, the General Fund replenishes at a rate of about 25 hours/month, so do the math. I was 200 hours in the hole as of the 3.2.1 release in late October. 6 weeks later, I'm putting out yet another bug-fix release, even though the normal release cycle is 3 months, and I'm now 300 hours in the hole.

I can't use AI to speed up my workflow, because:

- LLM code "borrowing" absolutely does occur, and I have seen it first-hand.

  There are few code bases from which an LLM can "learn" how to write JPEG algorithms. If it doesn't learn from our code base, then the odds are good that it learned from a code base that is license-incompatible with ours. It is impossible to know whether such code "borrowing" occurred or the source from which the code was "borrowed", so it is impossible to do due diligence on AI-generated code.

- International copyright law is currently a hot mess with regard to AI-generated code.

  Whether such code is even copyrightable/licensable depends on how and where on the globe it was generated. Addressing this will probably require a new copyright treaty.

- I simply don't have the budget for subscriptions to AI tools (e.g. Claude) that might reduce my workload in a meaningful way.

  I also strongly suspect that those tools will become more expensive once the market starts pricing in the actual cost of data centers.

The hell of it is that AI is also killing our project from the funded development direction. Companies that previously would have paid for my labor to implement a feature upstream are now willing to maintain a downstream AI-generated fork that is good enough for them, so the intrinsic value of the time and experience necessary to make that feature good enough for the whole world is now approximately zero. A lot of the pedantic bugs that AI has discovered have been in recent features, so going forward, it will be necessary to price ongoing feature maintenance into funded development proposals rather than assume that the General Fund can cover it. That makes it even more unlikely that companies will be willing to pay for new feature development.

To say that this is unsustainable is putting it lightly. It is taking a physical, mental, and financial toll on me. libjpeg-turbo is feature-frozen until at least 2028, because that's the only way that the expected ongoing funding has any hope of catching up to the deficit. If the pace of AI-generated reports continues, then funding may never catch up.

Moving forward, the choices for the overall industry are probably as follows:

1. Live with an industry-standard JPEG library that is feature-frozen and may have a few incredibly pedantic bugs that are unlikely to be encountered by real-world applications, and stop treating every nit-pick issue with that library as a zero-day hair-on-fire emergency.

   Even if a potentially exploitable class of bug existed in libjpeg-turbo, this is still an image codec, not a security library. An actual exploit would also require very specific, usually bad, behavior on the part of a security-critical application, so fixing these pedantic bugs is mostly an exercise in hardening/user-proofing. The browser developers are on the front lines of security, and I take any security report from them very seriously. However, it has been years since I have received such a report. libjpeg-turbo is thoroughly and continuously fuzz tested, which ensures that the vast majority of workflows can withstand malformed images.

2. Pony up the money necessary to make this project sustainable and keep it moving forward.

3. I completely burn out, libjpeg-turbo stops being updated, and chaos ensues as forks vie to become its replacement.

   Many of those forks would contain AI-generated code, which may be legally problematic for certain organizations and countries. Most of them would likely also lack libjpeg-turbo's stringent quality standards and rigorous test infrastructure.

Individual donations through [https://github.com/sponsors/libjpeg-turbo](https://github.com/sponsors/libjpeg-turbo) do help, and I sincerely appreciate them. However, this is more of a call for the companies that benefit from libjpeg-turbo to decide whether my 17 years of experience with this code base are worth something. I got into open source software because I believed in the disruptive movement that it represented. (Note past tense.) I have sacrificed millions of dollars of potential income in order to make enterprise-quality software-- libjpeg-turbo, [VirtualGL](https://github.com/VirtualGL/virtualgl), and [TurboVNC](https://github.com/TurboVNC/turbovnc)-- available for free. I never expected to get rich off of these projects, and I certainly haven't. (In a good year, I net about 5-6x less than what I could make at a corporate job. In fact, my current income is barely more than the starting salary at my first job 30 years ago.) I only expected to receive the equivalent of a living wage. That doesn't seem to be too much to ask for work that is saving the industry many millions of dollars a year. It just requires that the industry collectively stop taking that work for granted.

An update of the [xkcd cartoon](https://xkcd.com/2347/):\
 [![dependency](https://private-user-images.githubusercontent.com/651941/747068742-7ac9f058-f3c3-4005-b6fa-b160742f06ba.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc2MjI5ODksIm5iZiI6MTc5NzYyMjY4OSwicGF0aCI6Ii82NTE5NDEvNzQ3MDY4NzQyLTdhYzlmMDU4LWYzYzMtNDAwNS1iNmZhLWIxNjA3NDJmMDZiYS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjE4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIxOFQxOTM4MDlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01MTk4MDVmOTY5ZmVjYWE3MmYwZTlhYTc4OGY1ZGY0N2JlNjU5MzVkZDVhMjhmZjhmYzAwYmE1NjhjMmZmNzhkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.t9981QM1sUqEVmI-uEMFr1aWY7h_0D3oI70a1YP_RGo)](https://private-user-images.githubusercontent.com/651941/747068742-7ac9f058-f3c3-4005-b6fa-b160742f06ba.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc2MjI5ODksIm5iZiI6MTc5NzYyMjY4OSwicGF0aCI6Ii82NTE5NDEvNzQ3MDY4NzQyLTdhYzlmMDU4LWYzYzMtNDAwNS1iNmZhLWIxNjA3NDJmMDZiYS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjE4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIxOFQxOTM4MDlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01MTk4MDVmOTY5ZmVjYWE3MmYwZTlhYTc4OGY1ZGY0N2JlNjU5MzVkZDVhMjhmZjhmYzAwYmE1NjhjMmZmNzhkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.t9981QM1sUqEVmI-uEMFr1aWY7h_0D3oI70a1YP_RGo)

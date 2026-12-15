---
title: The Apparent End Of The Road For Oracle VirtualBox
link: https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End
source: lobste-rs
published: 2026-12-15T04:13:52Z
updated: 2026-12-15T04:13:52Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- phoronix.com via muirrum
labels:
- virtualization
summary: Comments
content: extracted
html: 2026-12-15-the-apparent-end-of-the-road-for-oracle-virtualbox.html
remote_preview:
  url: https://www.phoronix.net/image.php?id=2024&image=virtualbox_71_1
---

![ORACLE](https://www.phoronix.com/assets/categories/oracle.webp)

It looks like it's the end of the road for the Oracle VirtualBox virtualization software... Another open-source software project from their Sun Microsystems project facing a sad demise.

Oracle VirtualBox hasn't seen much vigor in recent years and even for the VirtualBox 7.2 series has just been seeing more and more point releases, currently at VirtualBox 7.2.22. With other virtualization solutions like Linux's KVM taking the spotlight and with improved GPU support in the open-source virtualization stack replacing some of the former benefit of VirtualBox from years ago, there isn't much modern advantage to VirtualBox. After being tipped off today by a Phoronix reader about VirtualBox development potentially ceasing, unfortunately, the outlook is dim for another open-source project under Oracle's hands.

![VirtualBox on Linux](https://www.phoronix.net/image.php?id=2024&image=virtualbox_71_1_med)

A recent [comment](https://github.com/flathub/flathub/pull/6985#issuecomment-7242161088) on a Flathub pull request around adding VirtualBox was pointed out to me by a [Phoronix Premium](https://www.phoronix.com/phoronix-premium) reader. Longtime VirtualBox developer Klaus Espenlaub remarked:

> "If only things were this simple (and no, I'm not moaning about getting more work assigned "for free", my objection is more basic): none of the people you pinged are able to update the official VirtualBox repository any more."

Hmmm? And then a few hours after that was another [comment](https://github.com/flathub/flathub/pull/6985#issuecomment-7244297296) by a newly-created GitHub user:

> "Don't expect any reaction from upstream whatsoever, Oracle laid of the entire development team and abandoned the project."

I haven't seen any formal announcement from Oracle about plans for deprecating or end-of-life VirtualBox, but its current level of code activity certainly looks bleak:

[![VirtualBox Git activity over 2 years](https://www.phoronix.net/image.php?id=2026&image=virtualbox_2_year_med)](https://www.phoronix.com/image-viewer.php?id=2026&image=virtualbox_2_year_lrg)

When looking at the VirtualBox Git activity over the past two years, there was a sudden drop in activity since the end of September (end of Q3). The [VirtualBox Git activity](https://github.com/VirtualBox/virtualbox/commits/main) since September has just been mostly maintenance changes with updating bundled libraries and other basic maintenance items, mostly from one individual.

I've also found a number VirtualBox developers are no longer employed by Oracle, ending in the past two months. Most notable is Knut St. Osmundsen no longer being employed by Oracle since October. Knut St. Osmundsen was the owner and architect of VirtualBox going back to 2002 during the InnoTek days prior to its acquisition by Sun Microsystems. Knut St. Osmundsen stuck it out from the first day of InnoTek through the Sun days and the Oracle acquisition and worked on VirtualBox for 24 years but since October is no longer employed by Oracle and now working for a security company as noted on [LinkedIn](https://www.linkedin.com/in/kosmundsen/).

Another Oracle engineer, Vadim G, who was with Oracle for 5+ years and responsible for VirtualBox kernel modules with a focus on the Linux support is no longer employed by Oracle since November, per [LinkedIn](https://www.linkedin.com/in/vadimgalitsyn/).

There are also several other Oracle VirtualBox developers now "open to work" too.

So while no formal announcement has yet been made by Oracle about the future of VirtualBox, it doesn't look bright given the GitHub comments and various VirtualBox engineer departures, especially Osmundsen's departure. The drop in Git activity is also quite evident. We'll see if they end up discontinuing it outright or just keeping it in a long-term maintenance mode for enterprise customers akin to what they've done with Solaris.

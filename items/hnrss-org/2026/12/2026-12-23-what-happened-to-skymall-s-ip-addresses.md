---
title: What happened to SkyMall's IP addresses?
link: https://quin.fyi/posts/skymall.html
source: hnrss-org
published: 2026-12-23T17:58:39Z
updated: 2026-12-23T17:58:39Z
first_seen: 2026-12-23T22:48:37.762340747Z
authors:
- todsacerdoti
content: extracted
html: 2026-12-23-what-happened-to-skymall-s-ip-addresses.html
---

I went looking for Enron's IP addresses and got sidetracked by the folks who put the catalogs in the seat pockets on airplanes. I'd given about as much thought to SkyMall having IP addresses as I suspect most of you have, but now that I knew they had 2,048 of them I wanted to know what the hell they'd done with them.

I should probably explain what I was doing looking up Enron's IP addresses in the first place.

## What happened to Enron's IP addresses?

I wrote a little command line utility called [ipstory](https://github.com/trypsynth/ipstory) that downloads the transfer logs from all five regional Internet registries and sticks them in a SQLite database. You can give it an IP address and it'll tell you who's transferred it to whom, or you can give it the name of an organization and it'll tell you about all the transfers it can find involving that organization.

One of the things I learned in the process of doing this is that Costco transferred 65,536 IP addresses to Costco. I figured it'd be more interesting to look up some companies that hadn't been around for a while, so, among other things, I ran `ipstory org Enron`.

On October 9, 2018, Enron Gas Services transferred `192.189.205.0/24` to Oak Point Partners. That's 256 IP addresses, from `192.189.205.0` through `192.189.205.255`, and the original registration dates back to July 30, 1992. I couldn't think of a good reason for Oak Point Partners to want a block of Enron's IP addresses in 2018, so I ran `ipstory history 192.189.205.0/24 --live`. The `--live` tells it to go ask the registry who the addresses are registered to now.

Oak Point had them for all of 51 days before transferring them to an organization called `22-3791112`. That's still who they're registered to. The network is called `FG-235`, and ARIN's full record has an address in Little Ferry, New Jersey, and a contact email at `thefidelisgroup.net`. Two digits, a hyphen, and seven more digits is also what a US employer ID number looks like, so my best guess is that somebody at the Fidelis Group put their tax ID in the box for the company name.

That still didn't tell me what Oak Point wanted with them, so I ran `ipstory transfers --to "Oak Point Partners" --limit 0` to see what else they'd gotten. There were 124 transfers. Some of the names I recognized were Borders, Montgomery Ward, The Musicland Group, Hills Department Stores, Krause's Sofa Factory, and SkyMall. Oak Point [buys whatever's left over](https://oakpointpartners.com/) when a company goes bankrupt.

## SkyMall

Here's part of the output of `ipstory history 204.48.8.0/21 --live`.

```
1. 2021-05-11: 204.48.8.0/21, 2,048 addresses
From: SKYMALL, LLC (US)
To: Oak Point Partners (US)

2. 2021-06-28: 204.48.8.0/21, 2,048 addresses
From: Oak Point Partners (US)
To: SpaceX Services, Inc. (US)
```

SpaceX has a fair number of uses for IP addresses, so I went down to the end of the output to see what they'd called the network.

```
  Range: 204.48.8.0 to 204.48.15.255
  Registrant: SpaceX Services, Inc.
  Network name: SPACEX-STARLINK-IPV4
```

SkyMall filed for bankruptcy in 2015, and [Oak Point bought the leftovers](https://www.oakpointpartners.com/portfolio/skymall-llc) in January 2018, but the transfer didn't show up in the log until May 2021. 48 days after that, all 2,048 of SkyMall's IP addresses went to Starlink. I'd love to know if anybody's ever used the Wi-Fi on an airplane to order something off the Internet from an IP address that used to belong to SkyMall.

## What about the airlines?

Since I was already on the subject of airplanes, I went through and looked up a bunch of airlines. US Airways transferred 65,536 IP addresses and an autonomous system number to American Airlines, Virgin America transferred 512 addresses and an autonomous system number to Alaska Airlines, and Pan American transferred 65,536 addresses and an autonomous system number to the University of Texas Rio Grande Valley.

Wait...what?

```
Matched 1 published name by words. They may be unrelated companies:
  The University of Texas - Pan American
```

I wrote that warning. I also put it *above* the list of transfers, presumably so I'd read it before I got to the list of transfers.

Then there's American Airlines. In 2016 they got 65,536 addresses from US Airways and transferred 65,536 addresses to Sabre. If you're curious how long American hung on to US Airways' IP addresses before giving them to Sabre, it was about minus three and a half months.

A `/16` is 65,536 IPv4 addresses, and these were two different /16s. American transferred `151.193.0.0/16` to Sabre on May 5, and got `162.92.0.0/16` from US Airways on August 22. It helps considerably if you bother to read the IP addresses, which, you may recall, was the entire point of writing the program.

## Amazon got the IP addresses, too

On May 8, 2019, Toys "R" Us transferred two /16s to Wayne Services Legacy Inc., which is the name the Toys "R" Us bankruptcy was wound down under. On July 10, Wayne transferred two /16s to Amazon Technologies. I checked. They were the same two, `206.70.0.0/16` and `162.137.0.0/16`.

Transform is the company Eddie Lampert's hedge fund set up to buy Sears out of bankruptcy. On February 26, 2021, Transform SR Holding Management got five /16s from various incarnations of Sears and Kmart. On March 23, four of those went to Amazon. So between Toys "R" Us, Sears, and Kmart, Amazon wound up with 393,216 IP addresses, which I thought was a little on the nose.

That left one, so I ran `ipstory history 166.76.0.0/16 --live`.

Sears, Roebuck & Co transferred it to Transform on February 26, 2021, and that's the only transfer in the log. The original registration dates back to November 3, 1993. My favorite part of the whole thing is what they still call the network 33 years later.

```
  Range: 166.76.0.0 to 166.76.255.255
  Registrant: Transform SR Holding Management LLC
  Network name: SEARSNET
```

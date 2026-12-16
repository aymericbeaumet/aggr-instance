---
title: So much crawling goes to waste. We looked at how to make it smarter.
link: https://blog.cloudflare.com/crawler-waste-freshness/
source: blog-cloudflare-com
published: 2026-12-16T14:00:00Z
updated: 2026-12-16T14:00:00Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- Anant Jain
- Oscar Chen
labels:
- ai
- ai search
- bots
- crawlers
summary: About one in three crawler requests fetches something the crawler already has. Here's what we measured, why it happens, and what would help crawlers come back only when something has changed.
content: extracted
html: 2026-12-16-so-much-crawling-goes-to-waste-we-looked-at-how-to-make-it.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01M9XTXT700C6Y8ZSFKMQMM16J.png
---

Somewhere right now, a crawler is asking a website for a page it fetched an hour ago. Nothing on the page has changed, but the crawler has no way to know that without asking. The site’s server builds it again and sends it again, and the crawler receives a copy identical to the one it already had. Tomorrow the crawler may come back and do the same thing.

Nobody gains from a request like that. When a response isn’t cached, the site’s origin pays to serve it, while the crawler spends part of its budget fetching it and risks being blocked if it asks too often. And the person asking an AI assistant a question gets an answer no fresher than what was available before.

Crawling can work better than this. Every useful page should be found. A crawler should come back when something changes, whether that’s breaking news, a new price, or a rare update to a page that usually stays the same. And when nothing has changed, it shouldn’t need to make the trip at all.

In July, we [launched a research program](https://blog.cloudflare.com/making-ai-search-smarter/) to help make AI search smarter and cut wasted crawls. We expected to start by addressing those wasted crawls. But we soon ran into something even more important: crawlers were missing a huge number of useful pages altogether. In October, we shared [early results from our pilot](https://blog.cloudflare.com/cloudflare-openai-discovery-agentic-web/), where insights from participating sites, about 1% of Cloudflare’s network, helped discover and index hundreds of millions of new pages. Earlier this month we [announced](https://blog.cloudflare.com/ai-discovery/) the same benefit for every site using Cloudflare.

This post returns to where we thought we’d start, with the trips that didn’t need to happen. But we hadn’t yet answered one question precisely: How often does a crawler fetch something it already has? So we measured it, request by request, for every named crawler sending requests through our network. The results describe crawling as a whole, not any one crawler or company.

## Key takeaways

- **One in three requests from named crawlers is redundant.** In November 2026, 32 of every 100 requests got an answer the crawler already had. Of those 32, 14 were loops, where a crawler asks for the same address again within a minute. Another 11 fetched pages and files that hadn’t changed, and six asked again for an address the site had already said was gone, blocked, or moved. The rest were crawlers re-reading a site’s robots.txt file.
- **Search crawlers are about twice as likely as training crawlers to make a redundant request**. A third of search crawlers’ requests are redundant, whether or not the search is AI-powered, compared to 17% for training crawlers. Training crawlers mostly collect a page once. Search crawlers have to keep coming back to stay current, and when they do, they can’t tell beforehand whether the page has changed.
- **Web pages are the hard case.** Most redundant requests never reach a site’s server, because Cloudflare answers them itself. Only 29% get through. For web pages, 79% do. Pages are often built fresh for each visitor, so they aren’t cached unless the site turns that on.
- **Some repeats have a fix today. The rest need information crawlers don’t have.** A stuck loop can be stopped by the crawler or by a rate limit on the site, and unchanged files are already handled by conditional requests and caches. Unchanged pages, and addresses that are gone, blocked, or moved, are different. The crawler can’t tell whether anything has changed without asking again, unless someone who already knows tells it first.

## How we measured it

Our study looked at crawling across Cloudflare’s whole network. The numbers cover named crawlers on every site using Cloudflare, from our request logs for November 16-29, 2026, with history back to November 5. We ran the same measurement for October 12-25.

**Named crawlers** are bots that identify themselves and that we can tie to their operator, for example through published IP ranges or [Web Bot Auth](https://blog.cloudflare.com/web-bot-auth/) signatures. A request that uses a crawler’s name but doesn’t come from its operator isn’t counted.

Most of what we count needs only those logs. The exception is unchanged pages. What matters to a crawler is whether a page’s content has changed, not whether its HTML differs byte for byte, so there we used content fingerprints. At the time of this measurement, Cloudflare recorded them for a subset of sites. We measured how often pages were unchanged on those sites and applied that rate to the rest, by time since the last visit. We didn’t fetch any websites.

We sampled sites and scaled the redundant shares to network totals, with 95% ranges. The figures on loops, timing, and who answers a request describe the sample itself.

## What counts as redundant

Think of a customer who keeps walking up to the counter to ask whether their order is ready. They can’t see into the kitchen, so asking is the only way to find out. Sometimes it’s worth asking, sometimes it won’t make a bit of difference. Either way, someone behind the counter has to stop and check.

We looked at crawlers the same way, following each crawler’s requests to each web address in time order. A request is redundant only when an earlier request from the same crawler to the same address got the same answer, and nothing had changed. A crawler’s first request for an address in our data never counts, even though it may repeat one we can’t see. And we never guess. A page counts as unchanged only when its fingerprint matches, not because its address or date makes it look old.

Redundant requests fall into four groups:

- **Loops:** asking for the same address again within a minute
- **Unchanged content:** fetching a file again at the same size, or a page again when its content fingerprint hasn’t changed
- **Gone, blocked, or moved:** asking again for an address after the site has already said “forbidden” (403), “gone” (404 or 410), or “moved permanently” (301 or 308)
- **Rules read too often:** fetching robots.txt again within a day, when [the standard](https://www.rfc-editor.org/rfc/rfc9309) lets crawlers keep a copy for up to 24 hours

We never count normal repeats: content that changed, a “304 Not Modified” reply (the cheap, correct way to check for changes), a temporary redirect, or a retry after “slow down” (429) or a server error. And we tested each rule before relying on it. After a “forbidden” or a “not found”, for example, the same crawler’s next request within a week got a normal page about 1% of the time or less.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9XTXPSXC9DRNF6M6D8CKMHP.png&w=1430&h=708&f=webp&fit=cover&position=center)

## One in three crawler requests is redundant

In the second half of November, 32% of requests from named crawlers were redundant, and so were 22% of the bytes sent in reply. A month earlier, we saw the same.

The share depends on what a crawler is for, going by the purpose its operator states. About a third of search crawlers’ requests were redundant, whether or not the search is AI-powered. For AI training crawlers it was about half that, at 17%. Training crawlers mostly collect a page once. Search crawlers have to come back to keep their indexes current, and those return visits are where repeats pile up.

We’ve shared estimates before that put re-fetches of unchanged pages at more than half of good-bot crawling. This measurement is stricter: it’s a share of all requests, and it counts only the repeats we can prove one by one, which makes it a floor.

## Most loops come from a few crawlers on a few sites

The largest kind of redundancy is also the simplest, and it’s concentrated. Take each pairing of one crawler with one site. Of the roughly 714,000 pairings in our sample that loop, the top 100 send 51% of these repeats and the top 1,000 send 85%. Fixing just those top 100 would remove half the loops we saw.

The worst cases look like stuck loops. On one site, a crawler that checks ad landing pages requested the same 2,273 addresses nearly 15 million times in a day. That is each address about once every 13 seconds, all day. Cloudflare’s cache answered almost all of them, so the site’s server barely noticed.

Of course, not every loop is a fault. A crawler that has to react in real time, to a live score or a price, can only keep asking, because nothing tells it when the answer changes.

## Crawlers can’t see when a page changes

The next largest source of redundancy is fetching unchanged content again. A crawler may have good reasons for its schedule, such as visiting busy pages more often. But if it could see when a page changes, its return visits would find the page unchanged less often than other visits do. We checked.

Content fingerprints make this testable. Cloudflare records one when a page passes through its network from a site’s server. It is a short one-way hash of the page’s cleaned-up text, never the text itself. We found about 600,000 crawler return visits with a fingerprint recorded at both visits. We then compared how often the crawler found the page unchanged with how often the same page was unchanged between any two fetches, by any visitor, a similar time apart.

At every interval, from under an hour to more than two weeks, the two were within about a point and a half of each other. Within an hour, 64% of return visits found nothing new. Between three days and a week later, 22% still did. Across all of them, three in ten return visits found the page unchanged. This doesn’t show that crawlers’ schedules lack logic: a crawler that visits fast-changing pages more often would produce the same result. It shows that when a crawler comes back, it can’t tell beforehand whether the page has changed.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9XTXKJ3FD5SDM1VNQMRNQBS.png&w=1430&h=800&f=webp&fit=cover&position=center)

## Web pages are the hard case

Most redundant requests never reach a site’s server. Cloudflare answers 71% of them from its cache or its rules, so only 29% get through. Web pages are the exception. They are often dynamic or personalized, so Cloudflare caches them only when a site turns that on, and 79% of unchanged pages reach the server.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9XTXRBXQ9VCPDRZWGC8GPKX.png&w=1430&h=558&f=webp&fit=cover&position=center)

HTTP has a way to avoid this. A crawler can send a conditional request, and the server can answer “304 Not Modified” instead of sending the page again. For static files it works: when a crawler asks, it gets a 304 nine times in ten. For web pages it mostly doesn’t. Only 16% of the pages a site’s server sends to crawlers carry a Last-Modified date, and about 60% of those dates are stamped within five seconds of the request. They record when the page was generated, not when its content last changed. When a crawler does ask about a page, it gets a 304 about one time in ten.

## What we can do about it

Each kind of redundancy has a different fix, and only some of them need anything new.

Some of them have a fix available today:

- **Stuck loops:** the crawler can stop them, or the site can with a rate limit, or by caching the pages so that Cloudflare answers them
- **Unchanged files:** conditional requests work for them nine times in ten, and Cloudflare’s cache answers most of the rest
- **Rules read too often:** the crawler only needs to keep its copy of robots.txt for a day

The others need information the crawler doesn’t have:

- **Desirable loops**: a crawler watching a live score or a price needs to be told when it changes
- **Unchanged pages:** these need a way to know that a page hasn’t changed without fetching it
- **Gone, blocked, or moved:** a crawler can remember what it was told, but knowing beforehand whether an address loads would spare it checking again

The second group all have the same problem: the crawler has no indication from the website about whether anything has changed since it last asked. Today the only way to check is to ask again. Unchanged pages and addresses that are gone, blocked, or moved are about 9% of crawler requests on their own, and that is a floor. A page counts as unchanged only when a fingerprint proves it, and fingerprints err toward “changed”. The timing result says more: three in ten return visits to a page find nothing new.

These are facts about the website, and Cloudflare is well placed to supply them. Requests for those pages already pass through our network, so we can see what an address returned and whether its content differs from last time, without anyone sending an extra request. It’s the shop texting you when your order is ready.

That’s the idea behind the insights in [our announcement](https://blog.cloudflare.com/ai-discovery/) earlier this month. For each page, they say that it exists, whether it loads, whether it has changed, and how much interest it gets. That post covers what is shared, what isn’t, and how a site can turn it off.

The pilot showed that insights help a crawler find pages it didn’t know about. The same insights work the other way too. When a page does change, whether it’s a new price or a rare update to a page that usually stays the same, a crawler that knows that can come sooner. What we haven’t measured yet is how many repeat visits they save. The numbers in this post are the baseline for that.

## What the data tells us, and what it doesn’t

We’re confident in the size and direction of these numbers, but the exact values are estimates. The main limits:

- **The figures are a floor.** A repeat only counts when we can see the earlier request, and our history starts eleven days before the window. When we tested this by setting aside half the logs for the busiest sites, the measured share fell. So complete logs would show more redundancy, not less.
- **Content fingerprints are conservative.** Fingerprinting a page’s cleaned-up text ignores raw HTML churn like markup tweaks or ad scripts, but dynamic text such as a ticking counter can still change the hash. In our data, two fingerprints of the same page taken less than a minute apart differed about three times in ten. Some unchanged pages therefore look changed, which keeps our count low.
- **“Redundant” describes requests, not intent.** A crawler may re-check a page on purpose. It still got an answer it already had.

## What you can do today

If you run a crawler, the first list above shows which repeats you can address yourself. Two more things can help:

- **Send conditional requests,** so an unchanged file costs a “304 Not Modified” and not a full download. For files, they work nine times out of ten.
- **Make your crawler verifiable** with [Web Bot Auth](https://blog.cloudflare.com/web-bot-auth/), so sites can tell it from an impostor.

If you run a website, [AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) shows which crawlers visit and what they fetch, and [rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/) stop a loop. You can also [cache HTML](https://developers.cloudflare.com/cache/how-to/cache-rules/) where it’s safe, and send validators that are true: an ETag, or a Last-Modified date that means what it says.

## Fewer trips, fresher answers

One in three crawler requests asks for something the crawler already has. Often, the answer is a fact someone already knows, and sharing it helps everyone. Sites serve fewer wasted requests, crawlers spend their budgets on what’s new, and real humans get fresher answers.

Next, we’ll measure how much redundant crawling these insights eliminate when crawlers use them, and share what we learn.

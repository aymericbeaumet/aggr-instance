---
title: Making sites using Cloudflare easier to find
link: https://blog.cloudflare.com/ai-discovery/
source: blog-cloudflare-com
published: 2026-12-08T19:06:08Z
updated: 2026-12-08T19:06:08Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- Matthew Conroy
- Jack Galilee
- Lara Cohen
labels:
- ai
- ai search
- bots
- crawlers
- discovery
summary: Our pilot helped discover hundreds of millions of new pages using just 1% of our network. Now we're bringing the same benefit to every site using Cloudflare.
content: extracted
html: 2026-12-08-making-sites-using-cloudflare-easier-to-find.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01M9BARZNR2915GD421HBAZJQ5.png
---

In October, we [shared early results](https://blog.cloudflare.com/cloudflare-openai-discovery-agentic-web/) from our research pilot. Using insights from sites that made up only about 1% of Cloudflare's network, OpenAI discovered and indexed hundreds of millions of web pages it hadn't seen before. Those pages were public — they were just hard to find.

The other 99% of our network wasn't part of the pilot. Starting January 15, 2027, we're extending this to every site on Cloudflare, on every plan. A new setting, **Share site and page insights**, helps your site get discovered, and helps search and AI services keep up as it changes. The goal is for more of your pages to be found, with fewer wasted requests to your site. We're enabling it for everyone, but you remain in control. A single switch in your dashboard turns it off.

Here's what we share, what we don't, how your existing controls apply, and how to opt out.

## Being found comes first

How people find information is changing. Think about why you choose the small businesses in your life. You go to the deli because the person behind the counter remembers your name, or to the dry cleaner because it's on your way home. More and more, though, an AI assistant or agent does the looking for you, and it cares about neither. It has all the time it needs, and it picks what it knows the most about.

That favors whoever is already well known. A lot of what's useful on the web is specific and rarely linked to: the application deadline for a local arts grant, the events calendar at an independent bookshop, this week's timetable at a local swimming pool. Crawlers find most pages by following links, so pages like these get missed. And if an assistant or agent doesn't know your page exists, it can't cite it, recommend it, or send anyone to it.

Cloudflare knows these pages exist because requests for them pass through our network. That traffic tells us a page is there, whether it loads, and how much interest it gets. Each of these is an insight: a line of data about a page, such as “the page /events/spring-fair exists, it loads, and its content has recently changed.” We can pass that on to a search or AI service without sharing any of your content. That is what the pilot tested, and it worked.

There's a second benefit we're working toward. In November, more than 30% of named crawler requests were redundant, fetching the same data multiple times. Cloudflare handled most of these for you with our cache and rules engine, but you may still be paying to serve any request that gets through. A crawler that knows a page is unchanged can skip the trip, making the Internet more efficient.

These insights can help with that. A service that knows a page is broken or redirects elsewhere can skip it without sending a request. A service that knows a page is unchanged can skip that trip too. Cutting those repeat visits is what we're measuring next, and we'll share what we learn. Some sites may see more crawling at first, as pages that had never been found are indexed for the first time.

## What we share, and what we don't

We share a few insights about each page: that it exists, whether it loads, whether it has changed, and how much interest it gets. We don't share what's on the page.

These insights reflect three things a search or AI service wants to know about a site:

- **What exists:** addresses of public pages, whether they load, and what kind of page each one is, such as a regular web page, an RSS feed, or an API endpoint
- **What's changed:** an indication that a page's content is new or different since it was last seen
- **What matters:** how much interest your site and its pages get from humans and bots, in which countries, and whether Cloudflare's own security systems have flagged the domain

These insights are built on what Cloudflare itself observes about your site on our own network, along with public records such as when a domain was registered. The insights we share will evolve as we learn what helps. Our [developer docs](http://developers.cloudflare.com/agent-readiness/features/page-insights/) always have the current list.

What we don’t share:

- **Your content:** An insight is data *about* a page, such as its address, whether it loads, and whether it has changed. We don’t share the text, images, or files on your pages, and the insights don't grant anyone else permission to access your pages.
- **Anything about individual visitors:** No IP addresses, cookies, or accounts. Anything we share about traffic is an aggregate. For example, an insight might say a page was requested about 2,000 times in a day, mostly from Germany, but never who made those requests.
- **Pages that aren’t meant to be found:** Our goal is to help public pages get discovered, so we take steps to leave out addresses that may be meant for one person, like an unsubscribe link.

## Your controls always win

Sharing insights doesn't override any rule you've set.

The choices you've already made in WAF rules and bot management, including AI Crawl Control, still apply without you doing anything.

We also choose who we work with. We share insights with services whose crawlers follow our [responsible AI bot principles](https://blog.cloudflare.com/building-a-better-internet-with-responsible-ai-bot-principles/): they say who they are and what they're for, and they respect the choices you've made.

## An easy way to turn it off

In the dashboard, go to **Agent Readiness → Overview**. This is already where you go in the dashboard to optimize and manage your site for agents. If you’d like to no longer share insights, turn off **Share site and page insights**.

![screenshot-site-sharing](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9BARVP2HVCVV9ZY2C63P502.png&w=1430&h=866&f=webp&fit=cover&position=center)

- One setting per domain covers every insight and every recipient.
- Turning this off stops us from sharing the insights that help crawlers find your pages. It doesn't block them: crawlers you allow will still visit.

Every site on Cloudflare gets the benefit, on every plan. New sites are included from signup, starting today, December 8. We’ll start sending insights for existing sites on all plans from January 15, 2027.

If you'd rather not take part, turn the setting off before January 15 and nothing is shared. You can also turn it off, or back on, at any time after that.

## Why we’ve turned this on

Discovery is what powers an open and diverse Internet, and these insights help sites of all sizes get found. Services can't cite, recommend, or send anyone to a page they doesn't know about. In our pilot, sharing these insights brought hundreds of millions of previously undiscovered pages into view. If you care about whether, and how, your site shows up in AI services, this is where to start.

These discovery signals are designed to make crawling less wasteful over time. A service that knows which pages exist, which are broken, and which have changed needs fewer requests to stay up to date, and you serve fewer requests that don’t bring you business.

None of this changes who can access your site. If you've blocked a crawler, it stays blocked.

A benefit like this shouldn't depend on finding a setting. So every site gets it from the start, and one control turns it off.

## A verifier that says who it is

Seeing a page pass through our network doesn't necessarily tell us whether a search service can fetch it. The page might sit behind a login, or the site's own security rules might turn that service away. Pointing services at pages they can't reach wastes their requests and your resources.

Soon, we'll introduce a Cloudflare verifier. It checks that pages we've observed can be fetched and notes when they've changed, including pages that need JavaScript to render. We’re designing it to:

- visit only sites that are sharing insights
- fetch individual pages we already know about to check for changes, rather than following links to explore your site
- identify itself in your logs, and be blockable in WAF rules and bot management, including AI Crawl Control

## What you need to do

For most sites, you don’t need to do anything. From January 15, 2027, your pages will be easier for search and AI services to find.

To check or change the setting, open **Share site and page insights** in [your dashboard](https://dash.cloudflare.com).

The web works best when the most useful page gets found, whoever published it. For that to stay true as more people turn to AI, assistants need to see more of the web, crawlers need to waste less of everyone's resources doing it, and site owners need to stay in charge of who gets in. That is what helping to build a better Internet means to us, and this is one more step toward it.

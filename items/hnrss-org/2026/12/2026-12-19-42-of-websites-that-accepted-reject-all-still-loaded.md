---
title: 42% of websites that accepted "Reject all" still loaded trackers
link: https://opendingo.com/research/2026-11-popular-websites
source: hnrss-org
published: 2026-12-19T05:17:10Z
updated: 2026-12-19T05:17:10Z
first_seen: 2026-12-19T08:29:15.049705392Z
authors:
- ravipatib
content: extracted
html: 2026-12-19-42-of-websites-that-accepted-reject-all-still-loaded.html
remote_preview:
  url: https://opendingo.com/research/img/2026-11-popular-websites-16x9.png
  alt: 'OpenDingo research: “Reject all” didn’t stop tracking on 2 in 5 popular websites where the click worked'
---

[Research](https://opendingo.com/research) · Data collected November–December 2026 · OpenDingo

OpenDingo Research Report 1

## Abstract

In November and December 2026 OpenDingo checked 40,215 websites from the EU for tracking, outdated code and basic security settings. 13,235 of the sites showed a cookie banner. On 9,260 of them OpenDingo’s “Reject all” click was confirmed to work, and on 42% of those sites well-known tracking services kept loading after the click. Half of all sites loaded well-known trackers before the visitor made any choice. When a tracking service had loaded while the banner was waiting, it loaded again after “Reject all” on 27% to 87% of sites, depending on the service. Sites with an EU or EEA country ending kept tracking after the click less often than .com sites (34% against 44%). 28% of all sites used a JavaScript library with a known flaw, and 12% used an old jQuery version with a flaw on the US CISA list of exploited vulnerabilities. 48% of the sites got a D or an F on the OpenDingo report card.

## Key findings

- On 42% of the 9,260 sites where the “Reject all” click was confirmed to work, well-known trackers kept loading after the click, which is 10% of all 40,215 sites.
- Of the 3,877 sites that kept tracking, 3,747 had already loaded well-known trackers while the banner was waiting for an answer.
- Google Analytics loaded after “Reject all” on 15% of the sites with a confirmed click, and Google’s advertising services on 15%.
- Half of the sites (50%) loaded well-known trackers before any choice was made.
- 1 in 8 used an old jQuery version with a flaw that attackers have exploited.
- 48% got a D or an F. 1 in 4 got an A or a B.

## 1\. Introduction

Under EU law, a website needs the visitor’s consent before it stores or reads cookies and similar identifiers that it doesn’t strictly need, such as those used for advertising and analytics. Most sites ask for that consent with a cookie banner. European regulators have said that refusing should be as easy as accepting, and many banners now have a “Reject all” button.

A visitor can see the banner and the button. The visitor can’t see whether the site keeps its promise after the click. OpenDingo measured that, along with two problems that visitors can’t easily check: outdated code with known security flaws, and missing security settings that cost nothing to add.

OpenDingo ran its free report card on 40,215 websites. 24,203 of them came from a public ranking of the most visited websites and 16,012 were smaller sites shared in technology news discussions, such as company sites, blogs and software projects. Government, military and central bank sites, public hospitals and pages that only show a login form were left out. Each site was visited from the EU, where the consent rules apply. All figures are of these 40,215 sites unless the text names another group.

13,235 sites (32.9%) showed a cookie banner. On 9,260 of these, or 70% of the sites with a banner, OpenDingo’s “Reject all” click was confirmed to work. The reject button in the banner was clicked, and the banner accepted the choice. OpenDingo then recorded the services that loaded. On the other banners there was no reject button on the first screen, or the click could not be confirmed, and those sites are left out of the “after” figures.

A site counted as tracking only when a well-known tracking or advertising service loaded, such as Google Analytics, Google Ads, Meta Pixel, LinkedIn Insight or Microsoft Clarity. Consent banners, bot protection, fraud checks, cookie-free site statistics and Google tags that mark the visit as “consent denied” didn’t count.

Table 1. Tracking around the cookie banner
| Measure                                                                                                     | Sites | Share |
| ----------------------------------------------------------------------------------------------------------- | ----- | ----- |
| Kept loading well-known trackers after “Reject all” (of 9,260 sites with a confirmed click)                 | 3,877 | 41.9% |
| Same, counting lesser-known services as well                                                                | 5,041 | 54.4% |
| Loaded well-known trackers while the banner was still waiting for an answer (of 13,235 sites with a banner) | 7,869 | 59.5% |
| Told Google the visitor had agreed to tracking after “Reject all” (of 9,260)                                | 206   | 2.2%  |

On sites that kept tracking after the click, the median number of well-known services was 2. 1,719 of the 3,877 sites loaded one service, 1,460 loaded two or three, and 698 loaded four or more.

Of the 9,260 sites with a confirmed click, 5,502 had loaded well-known trackers while the banner was waiting. 3,747 of those 5,502 (68.1%) still loaded well-known trackers after “Reject all”. 130 sites started loading well-known trackers after the click.

The lesser-known services in the broader figure stay out of the main figures because some of them may not track visitors. The main figures are therefore a lower bound.

## 3\. Which services kept loading

Table 2 lists the most common tracking services. Google’s advertising services (Google Ads, DoubleClick and AdSense) are counted together, and so are HubSpot’s marketing and analytics services. The last column covers sites with a confirmed click where the service loaded while the banner was waiting. The figure is the share of those sites where the same service loaded again after “Reject all”.

Table 2. Tracking services before and after “Reject all”
| Service              | Loaded before a choice (of 40,215 sites) | Loaded after “Reject all” (of 9,260 sites) | Loaded again after the click, when it had loaded while the banner waited |
| -------------------- | ---------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------ |
| Google Analytics     | 33.9%                                    | 14.9%                                      | 46.3% of 2,791                                                           |
| Google advertising   | 28.1%                                    | 15.1%                                      | 35.3% of 3,706                                                           |
| Meta Pixel           | 12.1%                                    | 8.2%                                       | 55.9% of 1,264                                                           |
| Microsoft Clarity    | 6.5%                                     | 6.6%                                       | 79.3% of 744                                                             |
| LinkedIn Insight     | 5.0%                                     | 5.3%                                       | 70.0% of 647                                                             |
| Microsoft Ads (Bing) | 3.9%                                     | 4.3%                                       | 75.9% of 510                                                             |
| HubSpot              | 3.5%                                     | 6.1%                                       | 87.0% of 646                                                             |
| Amazon Ads           | 2.9%                                     | 3.6%                                       | 42.1% of 646                                                             |
| TikTok Pixel         | 2.7%                                     | 2.1%                                       | 78.8% of 236                                                             |
| Criteo               | 2.1%                                     | 3.7%                                       | 33.5% of 322                                                             |
| Comscore             | 1.8%                                     | 2.2%                                       | 43.3% of 397                                                             |
| Adobe Analytics      | 1.5%                                     | 1.1%                                       | 27.1% of 306                                                             |

The two Google services were the most common after the click, because they are the most common overall. Measured against how often a service had loaded while the banner waited, HubSpot (87%), Microsoft Clarity (79%), TikTok Pixel (79%), Microsoft Ads (76%) and LinkedIn Insight (70%) loaded again most often. Google Analytics loaded again on 46% of such sites, and Adobe Analytics on 27%.

OpenDingo counted a service when the requests it made matched a public list of tracking services.

## 4\. Tracking before a choice

19,923 sites (49.5%) loaded at least one well-known tracking service before the visitor made any choice, either while a banner was waiting or on a page with no banner. Counting lesser-known services as well, the share was 55.8%.

Table 3. Tracking before a choice
| Group                                 | Sites  | Loaded well-known trackers |
| ------------------------------------- | ------ | -------------------------- |
| Sites with a banner, before an answer | 13,235 | 59.5%                      |
| Sites with no banner                  | 26,980 | 44.7%                      |
| All sites                             | 40,215 | 49.5%                      |

The median site that tracked before a choice loaded 2 well-known services. 4,261 sites (21% of those that tracked) loaded five or more.

3,576 sites (8.9%) loaded a service that records how visitors use the page (session recording). Microsoft Clarity was on 2,675 of them and Hotjar on 849. 2,402 sites (6.0%) used browser fingerprinting before any choice, a way to recognise a browser without cookies.

## 5\. Differences between groups of sites

### By position in the popularity ranking

Table 4. Results by group of sites
| Group                                 | Sites  | Showed a banner | Tracked after “Reject all” | Tracked before a choice | Exploited jQuery flaw | A or B | D or F |
| ------------------------------------- | ------ | --------------- | -------------------------- | ----------------------- | --------------------- | ------ | ------ |
| Ranked 1 to 10,000                    | 5,217  | 48.8%           | 40.4% of 1,974             | 58.0%                   | 15.9%                 | 22.4%  | 58.8%  |
| Ranked 10,001 to 30,000               | 10,485 | 46.5%           | 44.2% of 3,554             | 59.5%                   | 17.2%                 | 19.9%  | 59.6%  |
| Ranked below 30,000                   | 8,501  | 41.5%           | 43.7% of 2,371             | 61.0%                   | 19.3%                 | 20.2%  | 58.5%  |
| Shared in technology news discussions | 16,012 | 14.2%           | 34.8% of 1,361             | 34.1%                   | 4.6%                  | 33.2%  | 31.2%  |

Within the ranking, the most visited 10,000 sites tracked after “Reject all” a little less often (40.4%) and used the exploited jQuery flaw less often (15.9%) than lower-ranked sites. Their grades were about the same.

The sites shared in technology news discussions differed more. Only 14.2% showed a cookie banner and 34.1% tracked before a choice. When they did show a banner and the click worked, 34.8% kept tracking. Fewer of them used old jQuery (4.6%), and a third got an A or a B.

### By domain ending

Table 5. Results by domain ending
| Domain ending                                         | Sites  | Showed a banner | Tracked after “Reject all” | Tracked before a choice | A or B | D or F |
| ----------------------------------------------------- | ------ | --------------- | -------------------------- | ----------------------- | ------ | ------ |
| .com                                                  | 19,170 | 36.2%           | 43.7% of 5,116             | 53.2%                   | 22.5%  | 51.7%  |
| EU and EEA country endings (.de, .fr, .eu and others) | 3,379  | 60.3%           | 34.3% of 1,415             | 38.4%                   | 32.7%  | 46.4%  |
| .uk                                                   | 443    | 62.3%           | 54.1% of 229               | 51.9%                   | 18.1%  | 57.6%  |
| Other country endings                                 | 7,854  | 27.0%           | 43.4% of 1,246             | 56.9%                   | 24.2%  | 50.2%  |
| .org and .net                                         | 4,579  | 24.5%           | 37.4% of 816               | 44.7%                   | 23.8%  | 46.4%  |
| Other generic endings (.dev, .app, .xyz and others)   | 4,790  | 15.6%           | 42.2% of 438               | 35.1%                   | 37.7%  | 31.0%  |

Sites with an EU or EEA country ending showed a banner most often (60.3%) and kept tracking after “Reject all” least often (34.3%). Sites ending in .uk showed a banner just as often, but 54.1% of those with a confirmed click kept tracking, the highest share of any group. The .uk group is small (229 sites with a confirmed click), so its figure is less certain than the others. A domain ending doesn’t always match where a site’s owner or visitors are.

## 6\. Time of day and repeat visits

Tracking after “Reject all” varied with the time of day. Of the 5,238 sites checked during the European day, 40.1% kept tracking. Of the 4,022 sites checked overnight, 44.1% did. Because the day and night groups are different sites, the gap could also come from the sites themselves. Other figures differed by about 2 percentage points or less between day and night.

To test repeatability, OpenDingo visited random sites from the sample a second time. 300 random sites from November were checked again 4 to 5 days later, and 296 of them loaded fully. Tracking before a choice gave the same result on 292. The click was confirmed on both visits for 161 sites, and on 155 of them the result after “Reject all” was the same. 264 sites got the same grade.

Three more samples of 30 sites came from the sites added on 2, 3 and 8 December. 88 of the 90 sites loaded fully both times, and tracking before a choice gave the same result on all 88. The result after the click matched on 18 of the 19 sites with a confirmed click on both visits. 81 of the 88 got the same grade. Most differences came from content that changed between visits, such as which ads loaded.

## 7\. Outdated code with known flaws

Most websites use shared JavaScript libraries. When a library gets a security fix, each site has to update its copy.

Table 6. Outdated code
| Measure                                                                                                                 | Sites  | Share |
| ----------------------------------------------------------------------------------------------------------------------- | ------ | ----- |
| Used at least one JavaScript library with a known security flaw                                                         | 11,450 | 28.5% |
| …including a flaw on the US CISA list of exploited vulnerabilities                                                      | 5,026  | 12.5% |
| Loaded a library from a public code host without an integrity check                                                     | 4,622  | 11.5% |
| Loaded code from a risky source (a blocklisted, known-compromised, look-alike, unregistered or newly registered domain) | 947    | 2.4%  |

Table 7. Libraries with known flaws, by sites affected
| Library   | Sites | Share of all sites |
| --------- | ----- | ------------------ |
| jQuery    | 5,026 | 12.5%              |
| Next.js   | 3,348 | 8.3%               |
| Swiper    | 1,269 | 3.2%               |
| Bootstrap | 1,121 | 2.8%               |
| jQuery UI | 1,104 | 2.7%               |
| DOMPurify | 554   | 1.4%               |
| Moment.js | 337   | 0.8%               |
| Vue       | 314   | 0.8%               |
| AngularJS | 244   | 0.6%               |

All of the exploited-flaw cases were versions of jQuery older than 3.5, which was released in April 2020. jQuery versions before 3.5 have a cross-site scripting flaw, CVE-2020-11023, which is on the CISA list. Of the 5,026 sites with such a version, 2,934 (58%) used jQuery 1, 769 (15%) used jQuery 2 and 1,323 (26%) used a version from 3.0 to 3.4. An attack is possible only if the site uses jQuery in certain ways, but an update to a current version removes the flaw.

Most of the Next.js advisories concern code that runs on the server, so the site owner has to check the server to know whether it is affected.

Risky sources caused the 2024 polyfill.io attack. A new owner took over a domain that served code to many sites, and those sites then ran the new owner’s code for their visitors. Risky sources were rare in the sample, but one such source can reach every visitor to a site. 448 of the 947 sites with a risky source loaded code from a domain on a public malware and phishing blocklist, often advertising or pop-up networks.

## 8\. Basic security settings

Each of these settings is free to use.

Table 8. Missing or weak security settings
| Setting                                                                     | Share |
| --------------------------------------------------------------------------- | ----- |
| No Content Security Policy, or one that is easy to bypass                   | 97.0% |
| Missing or weak protection against fake email sent in the site’s name       | 59.6% |
| Other sites can embed the site in a frame (a clickjacking risk)             | 56.8% |
| No HSTS (which keeps browsers on HTTPS), or set too short                   | 48.6% |
| Accepted TLS 1.0 or 1.1, which were retired in 2021                         | 25.5% |
| Cookies that can be sent without encryption                                 | 19.5% |
| Published a security.txt file that tells researchers how to report problems | 4.9%  |

Only 963 sites (2.4%) had all three of a strong Content Security Policy, HSTS and protection against framing. 143 sites passed every check on the report card.

Two more serious problems were less common. 171 of the 34,062 sites where the check could run had a subdomain that another person could take over. 455 sites (1.1%) did not use HTTPS, or used a certificate that browsers don’t trust.

## 9\. Grades

Table 9. OpenDingo report card grades
| Grade | Sites  | Share |
| ----- | ------ | ----- |
| A     | 2,105  | 5.2%  |
| B     | 8,186  | 20.4% |
| C     | 10,640 | 26.5% |
| D     | 10,541 | 26.2% |
| F     | 8,743  | 21.7% |

7,098 of the 8,743 sites with an F (81%) loaded a well-known tracker before consent, without a banner, or after “Reject all”. OpenDingo rates this tracking as high severity because it goes against what the site told the visitor, or against the law. 726 sites (1.8%) had a critical issue, such as code from a domain on a malware blocklist.

## 10\. Discussion

A cookie banner tells the visitor that the site will respect a choice. On 42% of the sites where the reject click worked, well-known services kept loading. Most of these sites were already tracking before the visitor answered, and the click left part of that tracking in place.

Services differed widely. Google Analytics and Google’s advertising services loaded again on fewer than half of the sites that had loaded them before the click. HubSpot, Microsoft Clarity, TikTok Pixel, Microsoft Ads and LinkedIn Insight loaded again on 70% or more. Each site decides how its services are set up, so these rates describe the sites that use a service and how they set it up.

Sites registered under EU and EEA country endings did best on consent, and sites under .uk did worst. A domain ending is only a rough guide to where a site is aimed. OpenDingo did not check where each owner is based.

The sites shared in technology news discussions tracked less, used less old code and got better grades. They were also more likely to miss the settings that protect against fake email and clickjacking.

The figures describe what loaded during OpenDingo’s visits from the EU in November and December 2026. Sites change over time, and a site may behave differently for visitors in other places. Because the tracking figures count well-known services only, they are a lower bound.

## 11\. Advice for website owners

1. Click “Reject all” on your own site and check which services still load. Every tag that tracks should wait for consent, including tags added directly to the page.
2. Include session recording, chat and marketing tools in that check, as well as analytics and advertising.
3. Update jQuery to version 3.5 or later, and remove copies of old libraries that the site no longer uses.
4. Add HSTS, a Content Security Policy and protection against framing. They are free.
5. Publish SPF and DMARC records for your domain, as described in [Report 2](https://opendingo.com/research/2026-12-email-spoofing).

You can [get a free report card for your own site](https://opendingo.com/).

## Revision history

8 December 2026: OpenDingo has now checked 40,215 websites, up from 23,087. Most of the added sites were shared in technology news discussions, and many are smaller company sites, blogs and software projects. The share that kept tracking after “Reject all” stayed at 42%. Most other figures fell, because the added sites track less and use less old code than the most visited sites: trackers before a choice went from 59% to 50%, old jQuery with an exploited flaw from 18% to 12%, and D or F grades from 59% to 48%. Missing protection against clickjacking rose from 47% to 57% and weak protection against fake email from 49% to 60%. A few checks were also corrected, which changed the figures by less than 1 percentage point. The report was also rewritten with more detail, including the tables on services, groups of sites and domain endings.

3 December 2026: OpenDingo checked 2,962 more websites, for 23,087 in all. The added sites are finance and healthcare providers, which the earlier versions left out. The share that kept tracking after “Reject all” moved from 43% to 42%, and the other figures changed by 2 percentage points or less.

Correction, 2 December 2026: earlier versions of this report said tracking continued after “Reject all” on 1 in 3 sites (33%). Those versions also counted sites where the click could not be confirmed to have worked. On those sites a click that failed looked the same as one the site respected, which lowered the share. Counting only sites where the click was confirmed to work, the share is 43% (40% for sites checked during the European day and 46% overnight, up from 32% and 35%). The broader figure that includes lesser-known services rose from 44% to 56% for the same reason. Pages that turned out to be bot checks, error pages or region blocks are no longer counted as checked, and a few security checks were made stricter. The other figures changed by 1 percentage point or less.

2 December 2026: the first version of this report covered 5,001 sites, and the update of 28 November covered 10,125. OpenDingo checked 10,000 more, for 20,125 in all. The added sites include schools and universities, insurers, brokers, payment companies and health information sites, which the earlier versions left out.

## Data and licence

The tables in this report can be downloaded as one CSV file: [2026-11-popular-websites.csv](https://opendingo.com/research/data/2026-11-popular-websites.csv). The file holds totals only and names no websites.

The text and tables of this report are published under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). They may be copied, shared and adapted, including for commercial use, with credit to OpenDingo and a link to this page. The licence does not cover the OpenDingo name or logo.

## About OpenDingo

OpenDingo is a free security and privacy report card for any website. A visitor pastes a website address and gets a grade from A to F, with findings in plain language on tracking, risky code and basic security settings. It needs no account or email address and shows no ads. Its research reports publish totals from the same checks.

## How to cite this report

OpenDingo. “Reject all” didn’t stop tracking on 2 in 5 popular websites where the click worked. OpenDingo Research Report 1, data collected November–December 2026, 40,215 websites. https://opendingo.com/research/2026-11-popular-websites

OpenDingo publishes totals only.

Next report: [60% of the 100,000 most popular domains don’t ask mail providers to block fake email in their name](https://opendingo.com/research/2026-12-email-spoofing).

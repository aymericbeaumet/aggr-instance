---
title: Bringing consent-aware real user monitoring to Cloudflare Zaraz
link: https://blog.cloudflare.com/consent-aware-rum-zaraz/
source: blog-cloudflare-com
published: 2026-12-09T14:00:00Z
updated: 2026-12-09T14:00:00Z
first_seen: 2026-12-09T18:48:32.304170480Z
authors:
- Jonas Weichenhain
labels:
- internship experience
- performance
- product news
- speed & reliability
- web analytics
- zaraz
summary: Cloudflare RUM now integrates with our tag manager Zaraz, letting you collect performance data with visitor consent, including in the European Economic Area, the UK, and Switzerland. RUM excludes these regions by default on Free plans.
content: extracted
html: 2026-12-09-bringing-consent-aware-real-user-monitoring-to-cloudflare.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01M992HZDMQKWFN9QSZVT937GV.png
---

Your website may load quickly on your laptop, but what do your visitors experience? A different device or browser, a slower connection, or a visitor on another continent can produce a very different result. Real User Monitoring (RUM) tools such as Cloudflare RUM answer that question with performance measurements taken from real visits.

Cloudflare [RUM is designed to be privacy-first](https://blog.cloudflare.com/the-rum-diaries-enabling-web-analytics-by-default#what-does-privacy-first-mean): it sets no cookies. It does read performance information from the visitor’s browser, though, and in some jurisdictions that access alone requires consent, even when no cookies or personal data are involved. For that reason, the default setup on the Free plan [excludes visitors in the European Economic Area (EEA), the United Kingdom, and Switzerland](https://developers.cloudflare.com/speed/observatory/rum-beacon/#rum-excluding-eeagbch). That leaves out regions accounting for more than one in five HTTP requests observed by [Cloudflare Radar](https://radar.cloudflare.com/traffic?dateStart=2026-11-01&dateEnd=2026-11-30), including every visitor who would have agreed to be measured. If your site is slow in Frankfurt or Manchester, you can’t see it, and you can’t confirm that a fix worked.

To make it easier to measure performance in these regions, while leaving the choice with each visitor, we are bringing Cloudflare RUM to Zaraz, our tag manager with a built-in consent management platform (CMP). You choose the regions where Zaraz asks for consent, and in those regions RUM runs only for visitors who agree. It uses the same consent flow as the rest of your Zaraz tools and can even integrate with third-party CMPs, with no custom code to load the RUM beacon.

Turning it on takes a few clicks in the [Zaraz dashboard](https://dash.cloudflare.com/?to=/:account/tag-management/zaraz), and it costs nothing to start: Cloudflare RUM is free, and every Cloudflare account gets one million Zaraz events a month, meaning most Cloudflare users will be able to start using the feature free of charge.

## Understand real-world performance beyond your test environment

Cloudflare RUM collects browser performance measurements, including the Core Web Vitals: Largest Contentful Paint (LCP) for loading performance, Interaction to Next Paint (INP) for responsiveness, and Cumulative Layout Shift (CLS) for unexpected layout shifts.

Each metric can reveal a different aspect of how the same website performs across markets: localized images can affect LCP, regional integrations can affect INP, and translated content or different fonts can affect CLS. Measurements from actual visits complement controlled tests by showing how these variations affect visitors and helping you evaluate whether changes improve their experience.

## Zaraz x RUM: from custom beacon code to managed, consent-aware loading

Previously, loading RUM through Zaraz meant using a Custom HTML component and maintaining the beacon-loading code yourself. The new Cloudflare RUM managed component replaces that custom loading code with a dedicated entry in the tool catalog, alongside tools such as Google Analytics and Amplitude.

![dash-config.png](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9BGX298VCAZVZEFAC3Q65DJ.01M9BGX2NX8FY2PNEHGBDPC9QD.png&w=1430&h=1106&f=webp&fit=cover&position=center)

This adds an optional way to set up and manage RUM, without changing what it measures. The RUM beacon still runs in the visitor’s browser, where it can access browser performance measurements. You can use Zaraz to load the beacon client-side. It does not move that measurement to the server. Measurements will be visible in the same [RUM dashboard](https://dash.cloudflare.com/?to=/:account/web-analytics) as before.

Existing RUM users do not need to change their settings or move to Zaraz. However, by managing RUM through Zaraz, you can take advantage of additional features, including Zaraz consent management.

## Put those measurements to work: investigating a shifting product page

Suppose you run an online store with English and German storefronts. You add a seasonal sale banner, and it looks fine on your laptop. Then a shopper in Germany reports that the product grid jumps as the page loads. Both storefronts display the banner after the grid has rendered, without reserving space for it. On the same narrow screen, the English offer fits on one line, while the German offer adds a local shipping message and wraps to four lines. Both grids move, but the German grid moves farther.

![](https://blog.cloudflare.com/_emdash/api/media/file/01M992J3MWV5GFYGF9J6SP1JMZ.gif)

CLS measures this kind of unexpected movement. In our controlled demo, RUM reported a 75th-percentile (p75) CLS of 0.064 for the English storefront and 0.135 for the German storefront. A CLS of 0.1 or less at the 75th percentile is considered good, so only the German storefront exceeded that threshold (see the screenshot below). We then reserved space for the full banner on each storefront and repeated the test with the same copy and timing. Both grids stayed in place, and p75 CLS fell to 0.000 for both.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M992HW5ZWC8QZB494BJXYMDJ.png&w=1430&h=426&f=webp&fit=cover&position=center)

With the Free plan’s default regional exclusion, you have the shopper’s report, but no RUM measurements from Germany to tell you how widespread the layout shift is or whether the fix helped.

## Set up consent for RUM in Zaraz

To include consenting visitors in investigations like this, you can configure Zaraz to load the RUM beacon only after a visitor grants consent. To do that, assign the RUM component to a consent purpose in Zaraz CMP.

You can use the same consent workflow for all visitors or configure different handling by location. In the example below, consent is requested in the EEA, United Kingdom, and Switzerland, matching the scope of the default RUM regional exclusion option. The [Consent API guide](https://developers.cloudflare.com/zaraz/consent-management/api/#restricting-consent-checks-based-on-location) explains how to enable Zaraz CMP only for selected regions and countries.

If you use another CMP, you can keep using it and pass its consent choices to Zaraz through the [Consent API](https://developers.cloudflare.com/zaraz/consent-management/api/) and assign RUM to the corresponding purpose.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M992J1MW5RPT50SGYP0JHZJN.jpg&w=1430&h=786&f=webp&fit=cover&position=center)

## Get ready to use RUM in Zaraz

You can use Zaraz to load the RUM beacon whether you’re setting it up for the first time or switching from an existing installation. Start by checking if and how your site already loads RUM. This determines whether you’re setting up a new installation or replacing an existing loading method.

In Zaraz History, turn on Preview & Publish Workflow, then add Cloudflare Real User Monitoring from the tool catalog. If your domain doesn’t have a Web Analytics site yet, the setup wizard creates one in **JS snippet installation** mode. If RUM is already running, use the checklist below before publishing to switch to loading the beacon with Zaraz, avoid duplicate measurements, and keep beacon loading aligned with your consent settings.

**Before you publish: your Web Analytics regional exclusion doesn’t carry over when you use Zaraz to load the beacon**. To require consent in the regions you choose, assign RUM to a consent purpose and review where you’ve configured Zaraz to ask for consent.

|                                                                                  |                                                                                                                                                                                                                                                                                                                   |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Current RUM setup                                                                | Action required before publishing                                                                                                                                                                                                                                                                                 |
| “Enable”, “Enable, excluding visitor data in the EU (EEA, GB, CH)”, or “Disable” | When you’re ready to publish, select “Enable with JS Snippet installation” in your Web Analytics site settings and click “Update”. Depending on the previous setting, this will turn off automatic injection. You don’t need to paste the snippet into your site; Zaraz handles beacon loading after you publish. |
| “Enable with JS Snippet installation”                                            | Keep this setting. Remove the existing beacon snippet from your site.                                                                                                                                                                                                                                             |
| Cloudflare Pages                                                                 | Disable Web Analytics in your Pages project’s settings before publishing the Zaraz configuration.                                                                                                                                                                                                                 |
| Zaraz Custom HTML                                                                | Deactivate or delete the Custom HTML component that previously loaded RUM.                                                                                                                                                                                                                                        |

To stop loading RUM through Zaraz, deactivate or delete the RUM component in Zaraz and publish that change before changing your RUM settings to avoid double injection of the beacon.

## Set up RUM through Zaraz

To investigate performance for visitors your regional exclusion currently leaves out, bring RUM into Zaraz and connect it to your consent workflow. To recap:

1. Turn on Preview & Publish Workflow in Zaraz History.
2. Add Cloudflare Real User Monitoring from the [Zaraz tool catalog](https://dash.cloudflare.com/?to=/:account/tag-management/zaraz).
3. Configure consent-aware loading by assigning RUM to a purpose in Zaraz CMP.
4. Choose your regional CMP scope using the [Consent API’s location-based configuration](https://developers.cloudflare.com/zaraz/consent-management/api/#restricting-consent-checks-based-on-location).
5. Publish your Zaraz configuration to make the RUM tool and its consent settings live.

Follow the [setup guide for detailed instructions](https://developers.cloudflare.com/web-analytics/get-started/#set-up-rum-with-zaraz), and use the checklist above if you’re replacing an existing installation.

If you’re on Zaraz Free, you can track your event usage in Zaraz Monitoring. We’ll email you as you approach your free allowance. If you exceed it without [enabling Zaraz Paid](https://developers.cloudflare.com/zaraz/pricing-info/), Zaraz pauses until the next billing cycle.

Once it’s live, visitors who opt in appear in your RUM dashboard alongside everyone else, so you can catch layout shifts, slow loads, and sluggish interactions in markets that were missing from your data, and check whether your fixes worked.

Have questions or feedback? Share your experience in the [Cloudflare Community](https://community.cloudflare.com/tag/zaraz/455).

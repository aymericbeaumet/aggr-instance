---
title: Fake Meta Ads Manager apps passed App Store review; two ran as Apple's top ad
link: https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/
source: hnrss-org
published: 2026-12-01T13:36:15Z
updated: 2026-12-01T13:36:15Z
first_seen: 2026-12-01T20:50:21.661711441Z
authors:
- itshusseinsaleh
labels:
- app review
- app store
- apple
- apple search ads
- meta
- phishing
content: extracted
html: 2026-12-01-fake-meta-ads-manager-apps-passed-app-store-review-two-ran.html
remote_preview:
  url: https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-cover.webp
---

Apple reviews every app before it reaches the App Store. That review is the reason people trust what they download. But review happens once, and an app can show the reviewer one thing and everyone else something else. The attacker decides which.

On November 30, 2026 I searched the App Store for **"ads manager"**. The first result, marked **Ad**, was not Meta's app. It was **AdCampaign Analytics**, a two-week-old app with no ratings, an icon that looks like Meta's, and a developer account in an individual's name. Meta's real Ads Manager and Business Suite came after it. The next day a different fake app held the same paid slot.

Apple approved these apps as a quotes tool, a shop ledger and an audience map. When you open one, it becomes **"Meta Ads Manager"**, opens Facebook's real login inside the app, and takes your logged-in session.

I reported this exact scheme to Apple in **July 2025** (report `OE110287657691`), with samples, hashes, network captures and recordings. Apple removed the apps one at a time and closed the report as out of scope. Sixteen months later there are **19 new ones, released in 12 days**, and Apple is selling them its top search ad slot.

![App Store search for ads manager showing AdCampaign Analytics marked Ad above Meta Ads Manager and Meta Business Suite](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-apple-ad-above-meta-2026-11-30.webp)\
App Store search, November 30, 2026, 11:29. The paid "Ad" slot goes to AdCampaign Analytics, above Meta's own apps.

* * *

## Summary

- **The flaw:** Apple's App Review sees only what the attacker lets it see. Each app carries a harmless decoy for review and a hidden part that a switch on the attacker's side turns on after approval. No update, nothing new to review.
- **The ad problem:** two of these apps bought Apple's paid Search Ad slot for "ads manager" on two days in a row, placing them **above Meta's real app**, with a lookalike icon and the brand's name in the title. The same happened in 2025.
- **What they take:** the apps open the real facebook.com login inside their own browser, so they can read Facebook's session cookies. All three I downloaded contain those cookie names (`c_user`, `xs`, `datr`…) and storage keys like `saved_fb_c_user`. Two-factor authentication doesn't help.
- **What happens next:** when I logged in to one with a Meta test account in 2025, its ad account and business portfolio vanished within two to four hours, and posts promoting dangerous organizations appeared under my name.
- **Proof of the switch:** with airplane mode on, one of the apps works as a harmless business tool. Seconds after going online, the same app turns into Meta Ads Manager. Recorded December 1, 2026.
- **The scale:** 19 apps in 12 days, November 18–30, 2026, from 19 different developer accounts.
- **Not only Meta:** nothing in the method is specific to Facebook. The same decoy, switch and in-app login work for any company whose customers log in.
- **Apple knew:** I reported it on July 19, 2025. Apple's rules already forbid hidden features and misleading ads, and on October 16, 2026 Apple made the hidden-features rule stricter, six weeks before this wave.

* * *

## The flaw: the attacker decides what App Review sees

Each app is **two apps in one**:

1. **The decoy**, a real, working, harmless app. In 2025 it was a notepad, a map or a wallet. In 2026 it's a "sample workspace" sales, catalog or gift-card dashboard filled with placeholder data. This is what the App Store screenshots and description show, and what Apple's reviewer sees.
2. **The hidden part:** the Meta splash screen, the "Log in with Facebook" screen and the in-app browser that loads facebook.com.

**A switch on the attacker's side decides which one opens.**

- **During review the switch is off.** The reviewer gets a plain business tool with no Facebook and no login, and approves it.
- **After approval the attacker turns it on.** From then on, people who open the app get the Meta screens and the Facebook login, while the App Store page still shows the decoy.
- **The app itself never changes.** No update is submitted, so there is nothing new for Apple to review. The switch can be turned off again whenever someone looks closer.

That's why the listing and the app don't match at all.

**I watched the switch happen.** In July 2025 I checked the App Store every day for a week for new apps from this group. When a new one appeared, I downloaded it within a few hours of it going live. When I opened it, it was a plain **notepad**, a working app with nothing about Facebook. I left it installed and didn't update it. **The next day I opened the same app again, and it was a fake "Meta Business Suite" asking me to log in with Facebook.** Same app, same version, no update in between. Only the attacker's switch had changed. I recorded this and sent the recordings to Apple on July 25, 2025.

**I tested it again today, offline.** On December 1, 2026 I opened another of the apps, **Ads Manager Offer Lap** (developer shown: *RECHELLE MARFORI*), with **airplane mode on**. It worked as a normal business tool: offers, price scenarios, stock, a decision journal, all filled with demo data. That is the version a reviewer would see if the switch is off. Then I turned airplane mode off. A few seconds later the same app, with no update, became **"Meta Ads Manager"** and showed the Facebook login.

![Ads Manager Offer Lap in airplane mode shows a business tool; online the same app shows Log in to Meta Ads Manager with Facebook](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-airplane-vs-online.webp)\
December 1, 2026, 16:51. Left: airplane mode on. Right: seconds after turning it off.

Screen recording: the app offline, airplane mode turned off, then the switch to the Meta login.

### Apple's own rules already forbid this

Apple's App Review Guidelines have banned hidden features for years. The version in force when I filed my report (June 9, 2025), guideline **2.3.1(a)**:

> "Don't include any hidden, dormant, or undocumented features in your app; your app's functionality should be clear to end users and App Review."

On **October 16, 2026** Apple moved the rule into its own guideline, [2.5.19](https://developer.apple.com/app-store/review/guidelines/), and made it stricter:

> "Attempting to hide undocumented features in your app binary, such as through code obfuscation or other methods, is grounds for removal of your app from the App Store and termination of your developer account."

Six weeks later, between November 18 and 30, 19 apps built around a hidden Facebook login passed App Review, and Apple Search Ads put two of them first. A rule checked at submission can't catch a feature that's turned on afterwards. Enforcing it means watching what live apps actually do after approval.

### Why deleting apps doesn't stop it

The scheme doesn't live in any one app. It's a template plus a remote switch. When an app is removed, a new one appears under a new developer account, with a new name, icon and bundle ID and the same decoy-then-switch design. Removing apps takes care of each copy, but the gap in review that lets them through stays open.

* * *

Getting past review is half of it. The other half is being found, and Apple sells that.

Anyone can bid on a search term in Apple's ad system. When a business owner types **"ads manager"** looking for Meta's app, the paid result appears **first, above the real one**, in the same layout as a normal result. The only difference is a small blue **Ad** label.

![December 1, 2026: Ads Manager Marketing Suit marked Ad as the first result above Meta Ads Manager](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-marketing-suit-apple-ad-2026-12-01.webp)\
December 1, 2026, 10:46. Ads Manager Marketing Suit in Apple's paid "Ad" slot, above Meta Ads Manager.

Everything else is built to blend in:

- **The icon** copies Meta's: a blue circle with a white arrow or chevron.
- **The name** starts with "Ads Manager", the brand's own product name.
- **The position** is above the official app, which most people tap without reading the developer name.

Apple's own [advertising policies](https://ads.apple.com/app-store/policies) (last updated February 26, 2025) rule this out:

> "1.4 … The inclusion or use of any other party's intellectual property, logo, graphic, artwork … must be properly licensed for use."\
> "1.7 Ad content may not deceive users into providing personal information … under misleading or false pretenses …"\
> "1.8 Your app title, description, images, and previews on the App Store must accurately reflect the app's intent …"

An app titled "Ads Manager", with a Meta-style icon, listed as a quotes tool and opening a Facebook login, breaks all three. It still got the ad slot, twice in two days, and in 2025 as well.

* * *

## What the victim sees

![Three steps: the App Store listing shows a quotes app, it opens as Meta Ads Manager, then shows the real Facebook login inside the app](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-hero.webp)\
The whole trick in three screens, from my December 1, 2026 recording.

On December 1, 2026 I installed **Ads Manager Marketing Suit** (developer shown: *Bochu Anantha Rao*) from that paid ad on an iPad, and recorded the screen.

**1\. The App Store listing describes a wholesale quotes app.** Its description begins: *"Ads Manager Marketing Suit — Wholesale Quotes & Orders. Business Quote Flow is a practical business management application…"* The screenshots show quote lists and catalogs. Nothing mentions Facebook or logging in.

![App Store listing of Ads Manager Marketing Suit describing a wholesale quotes app](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-listing-wholesale-quotes.webp)\
The listing: "Business Quote Flow", wholesale quotes and orders.

**2\. On launch, it shows Meta Ads Manager.** A white screen with Meta's logo and "Meta Ads Manager", then *"Log in to Meta Ads Manager with Facebook"* and a blue **Continue** button. Both screens are the app's own.

![The app's launch screen showing the Meta logo and Meta Ads Manager](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-launch-meta-splash.webp)\
The first screen after launch.

![Log in to Meta Ads Manager with Facebook screen with a Continue button](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-fake-continue-screen.webp)\
The app's own "Log in with Facebook" screen.

**3\. Continue opens the real Facebook login, inside the app.** A sheet slides up showing facebook.com's own login page: "You must log in first", email and password fields, "Meta © 2026". There is **no address bar**, and iOS does **not** show its normal *"\[App\] wants to use facebook.com to sign in"* prompt.

![The real Facebook login page loaded inside the app with no address bar](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-real-facebook-login-in-app.webp)\
Facebook's real login page, running inside the app's own browser.

The recording, shortened to the key moments: the paid ad, the listing, the install, the launch and the Facebook login:

Screen recording, December 1, 2026, 10:46–10:48: listing, install, launch, real Facebook login.

The victim logs in with their real password and real 2FA code, because it *is* Facebook. The app then seems not to work. They close it and move on. Nothing looked fake, so they have no reason to change their password.

* * *

## Why a real login page is worse than a fake one

A fake login page steals a password, and two-factor authentication often stops that. This scheme gets around 2FA:

- The page is the real facebook.com, so the password and the 2FA code work, and Facebook creates a fully logged-in session.
- That session lives in the app's own browser. An app that owns its browser can read every cookie in it, including Facebook's `c_user` (the account ID) and `xs` (the session secret).
- Those two cookies are the session. Loaded into another browser, they open the account as the victim, 2FA already passed, including **Meta Business Suite and Ads Manager on the web**, ad accounts, payment methods and Pages.
- The victim saw a real Facebook page, so they don't change their password or log out other sessions, and the access stays open.
- Checking Facebook's list of logged-in devices doesn't help. The session was created on the victim's own phone, from their own location, so it shows up as a normal login of theirs.

Apple provides a safe way to "Log in with Facebook": the system sign-in window (`ASWebAuthenticationSession`), which shows the website's name and keeps its cookies away from the app. Meta's own login kit uses it. These apps use neither.

### What happened when I logged in

In 2025, before reporting to Apple, I logged in to one of these apps myself with a **Meta test account**, a separate account Meta provides for security testing that doesn't belong to a real person. I didn't touch the account afterwards. **Within two to four hours:**

- the test account's **ad account and business portfolio disappeared** from it;
- **posts promoting dangerous organizations** appeared on the account, published as me. I never wrote them.

That's the full pattern: take the business assets, then post content that Meta bans accounts for. On a real account, that ban is what locks the owner out for good. The ad accounts and payment methods stay with the attacker, and the owner is left appealing a ban for posts they never made.

Because it was a test account, no real person or business lost anything. On a normal account the same two to four hours would cost the owner their ad accounts, their business portfolio and the Facebook account itself.

* * *

## Inside the apps: a hidden Facebook cookie stealer

On December 1, 2026 I downloaded three of the apps from the App Store and looked inside them. They come from three different developer accounts and use different names and categories:

| App                                                                    | Developer shown   | Internal name       | Released   |
| ---------------------------------------------------------------------- | ----------------- | ------------------- | ---------- |
| Ads Manager Marketing Suit `id6838785836` (the paid Apple Ad on Dec 1) | Bochu Anantha Rao | `BusinessQuoteFlow` | 2026-11-25 |
| AdCampaign Analytics `id6833897528` (the paid Apple Ad on Nov 30)      | VIPUL MADOTRA     | `AudienceMap`       | 2026-11-18 |
| Ads Manаger Retail Ledger `id6837371173`                               | ALLOUBANI AMIRA   | `ShopLedger`        | 2026-11-20 |

On the surface they're a quotes app, an audience map and a shop ledger. Underneath, **all three contain the same hidden code**:

1. **The names of Facebook's session cookies:** `c_user`, `xs`, `datr`, `fr`, `sb`, `fbl_st`, `wl_cbv`. A quotes app has no reason to know them.
2. **Keys for keeping them:** `saved_fb_c_user`, `saved_user_name`, `saved_chec`, `pending_switch_backup_cookies`.
3. **A Facebook page detector:** words and title patterns such as "ads manager", "meta business", "checkpoint", "security check", "news feed", "| Facebook", "on Facebook", "| Meta". This lets the app recognise when the victim is logged in, or stuck at a Facebook security check.
4. **Vietnamese text** in the same kit: *trình duyệt* (browser), *hỗ trợ* (support), *Trên Facebook* (on Facebook).
5. **The tools to take the cookies:** Apple's in-app browser cookie store (`WKWebsiteDataStore`), `NSHTTPCookie`, scripts injected into the loaded page (`WKUserScript`), base64 encoding and network upload (`URLSession`).

What's **missing** matters as much. None of the three use Apple's safe sign-in framework (`AuthenticationServices`), Safari's (`SafariServices`) or Meta's official Facebook SDK, and none declare a Facebook app ID. A real "Log in with Facebook" app has those. These apps load facebook.com in their **own** browser (`WebKit`) instead, where they can read the cookies.

Three "different" developers shipping the same cookie list, the same storage keys and the same Vietnamese strings means one template and one operator.

*How I checked: Apple encrypts an app's main code, but the part of the file with text constants and the list of system functions the app calls stays readable. File hashes are in the [indicators](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#iocs) below. The server address isn't in plain text, since the apps decode it at runtime.*

* * *

## How I investigated it, step by step

### 2025

1. **Found the first apps.** In July 2025, searching for Meta's ad apps, I found three lookalikes: "Ads Manager-Business Suites", "Ads Suite Manager" and "Suites Ads Manager-Business". One showed a notepad, one a map, one a wallet.
2. **Opened the app files.** All three were built with Flutter and contained the same server addresses in their code, an in-app browser framework (`flutterinappwebviewios.framework`) for loading remote pages, and an internal code package named `try_hive`.
3. **Captured the traffic.** With network monitoring running, I followed what the apps sent: data posted to `openapi[.]az-sellers[.]com/black-team/telegram-bot/test-flight-v2/send`, a path that points to a Telegram bot, and the victim's IP looked up through `ipinfo[.]io`.
4. **Logged in with a test account.** I used a Meta test account (not a real person's). Within two to four hours its ad account and business portfolio disappeared, and posts promoting dangerous organizations appeared under my name ([details above](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#real-login)).
5. **Reported it to Apple** on July 19, 2025, with the three apps, their bundle IDs, SHA-256 hashes, the server address and steps to reproduce. When Apple asked for video on July 24, I sent two screen recordings the next day.
6. **Watched for new apps for a week.** I checked the App Store every day. New apps appeared under new names, and I downloaded each within hours of release. They opened as a notepad, then switched to a fake Meta Business Suite login the next day, with no update ([details above](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#switch)).
7. **Kept reporting.** I sent Apple two new apps on July 31 and two more on August 12, including one running Apple Search Ads. I also reported the apps to Meta.
8. **Checked again on September 6, 2025.** One of the apps I'd reported on August 12 was still live and still marked **Ad** above Meta's apps, and another new one opened straight to a "Meta Business Suite" login.

### 2026

1. **Searched the App Store again** on November 30, 2026: "ads manager" showed AdCampaign Analytics as the paid Ad above Meta's apps. I screenshotted every lookalike in the results.
2. **Mapped the whole wave.** Using the App Store's own search, I ran 12 related search terms across 10 countries' stores and recorded each lookalike's ID, developer, bundle ID, size and release date. 19 apps, all released November 18–30.
3. **Checked the 2025 apps.** All 10 app IDs I had reported or recorded in 2025 now return nothing, so they were removed, and replaced.
4. **Installed one from the ad.** On December 1 I searched again. A different app, Ads Manager Marketing Suit, held the Ad slot. I installed it from the ad on an iPad and recorded everything from search to the real Facebook login inside the app ([video above](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#what-you-see)).
5. **Downloaded three apps and opened them:** Marketing Suit, AdCampaign Analytics and the "Ads Manаger Retail Ledger" with the Cyrillic letter. They came from three different developer accounts and all carry the same hidden Facebook cookie-stealing kit ([details above](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#inside-the-apps)).
6. **Checked Apple's own rules.** I compared archived copies of the App Review Guidelines from 2025 and 2026 to confirm when the hidden-features rule existed and when it became 2.5.19, and read Apple's advertising policies on logos and misleading ads.
7. **Checked earlier reporting** on fake Meta apps from 2022 onwards ([below](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#not-new)).

Every screenshot and recording in this article is mine, taken on the dates shown. The app files and the full Apple report thread are kept with their hashes.

* * *

## Not only Meta: this works on any company

Meta Ads Manager is the target here because business accounts with ad budgets and payment cards are worth a lot. But none of the method is specific to Meta:

- **The decoy and the switch** work for any app. Review sees the decoy whatever the hidden part is.
- **The in-app login** works for any website. Load a bank's, Google's, Microsoft 365's, PayPal's or a crypto exchange's real login page inside the app's own browser, and the app can read that session the same way.
- **The ad** works for any brand name. Anyone can bid on "bank", "wallet", "authenticator" or a company's product name.

So the same template could put a fake banking app above the real bank, or a fake wallet above the real exchange, as long as review only checks the decoy and ads are sold without checking who's using the brand.

* * *

## The 2026 wave: 19 apps in 12 days

I searched the App Store for 12 related terms in 10 countries on December 1, 2026. These 19 apps match the pattern. Every one has no ratings, is 2.5–10 MB, uses an individual's name as developer, and was released November 18–30, 2026.

![Ads Manager Offer Lap and Ads Manager Marketing Suit in App Store results](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-clones-offer-lap.webp)\
Ads Manager Offer Lap, between other apps

![Ads Manager Commerce Studio and Ads Manager Sales Hub in App Store results](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-clones-commerce-studio-sales-hub.webp)\
Commerce Studio, Sales Hub

![Ads Manager Hub Suit between Facebook and TikTok in App Store results](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-clones-hub-suit.webp)\
Hub Suit, between Facebook and TikTok

**All 19 were still live on the App Store on December 1, 2026.** Each App ID below links to its App Store page.

**All 19 App Store pages were archived on the Wayback Machine on December 1, 2026**, so each listing stays checkable even if Apple removes the app. The "Archived copy" link next to each app opens that saved page.

Signs of one operator:

- **Names built from the same parts:** "Ads Manager" + Hub / Suit / Studio / Desk Pro / Offer Lap. "Suit" is misspelled on several.
- **Icons copying Meta's:** a blue circle with a white arrow or chevron.
- **Bundle IDs unrelated to the name:** `com.dragon.audiencemap`, `com.giftcar.dledger`, `com.business.quoteflow`. These are left over from the decoy app that went through review.
- **A look-alike letter:** app 6837371173 is named "Ads Man**а**ger Retail Ledger", with a Cyrillic **а** (U+0430) where the Latin "a" should be, a known trick for slipping past name filters.
- **Same screenshot style:** "Sample data", "Sample workspace", "Demo workspace shown".

| App ID (App Store link)                                   | Name                                                                           | Developer shown                    | Bundle ID                                       | Released   | Archived copy                                                                                                                    |
| --------------------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------- | ----------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| [6833897528](https://apps.apple.com/lb/app/id6833897528) | AdCampaign Analytics **(Apple Ad #1)** **(analyzed)**                          | VIPUL MADOTRA                      | `com.dragon.audiencemap`                        | 2026-11-18 | [Wayback](https://web.archive.org/web/20261201130432/https://apps.apple.com/lb/app/adcampaign-analytics/id6833897528)           |
| [6836327657](https://apps.apple.com/lb/app/id6836327657) | Ads Smart Manager                                                              | Dharmakkolla Laxmi                 | `com.booth.batch`                               | 2026-11-19 | [Wayback](https://web.archive.org/web/20261201130458/https://apps.apple.com/lb/app/ads-smart-manager/id6836327657)              |
| [6836773252](https://apps.apple.com/lb/app/id6836773252) | Ads Manager Commerce Studio                                                    | MCGANN DAVID FRANCIS               | `com.adscommercestudio.manager`                 | 2026-11-19 | [Wayback](https://web.archive.org/web/20261201130530/https://apps.apple.com/lb/app/ads-manager-commerce-studio/id6836773252)    |
| [6837339682](https://apps.apple.com/lb/app/id6837339682) | Business Tracking Manager Suit                                                 | DUPPATI NARESH                     | `com.retailgrow.thcommand`                      | 2026-11-20 | [Wayback](https://web.archive.org/web/20261201130559/https://apps.apple.com/lb/app/business-tracking-manager-suit/id6837339682) |
| [6837371173](https://apps.apple.com/lb/app/id6837371173) | Ads Man**а**ger Retail Ledger (Cyrillic а) **(analyzed)**                      | ALLOUBANI AMIRA                    | `com.shopledger.ios`                            | 2026-11-20 | [Wayback](https://web.archive.org/web/20261201130647/https://apps.apple.com/lb/app/ads-man%D0%B0ger-retail-ledger/id6837371173) |
| [6837755216](https://apps.apple.com/lb/app/id6837755216) | Ads Manager Campaign Planner                                                   | VON AULOCK ANTON PETER             | `com.formamarket.ads`                           | 2026-11-21 | [Wayback](https://web.archive.org/web/20261201130711/https://apps.apple.com/lb/app/ads-manager-campaign-planner/id6837755216)   |
| [6838016886](https://apps.apple.com/lb/app/id6838016886) | Ads Manager Sales Hub                                                          | Rian Hidayah                       | `com.mocpho.shop`                               | 2026-11-22 | [Wayback](https://web.archive.org/web/20261201131811/https://apps.apple.com/lb/app/ads-manager-sales-hub/id6838016886)          |
| [6837971499](https://apps.apple.com/lb/app/id6837971499) | Ads Manager Creative Studio                                                    | BRISSA GUADALUPE SANTANDER BONILLA | `local.creativestudio.AdsManagerCreativeStudio` | 2026-11-22 | [Wayback](https://web.archive.org/web/20261201131856/https://apps.apple.com/lb/app/ads-manager-creative-studio/id6837971499)    |
| [6838517983](https://apps.apple.com/lb/app/id6838517983) | Ads Digital Manager                                                            | ELLIS LINCOLN NOEL                 | `com.repeatpurchase.planner`                    | 2026-11-24 | [Wayback](https://web.archive.org/web/20261201132016/https://apps.apple.com/lb/app/ads-digital-manager/id6838517983)            |
| [6839288525](https://apps.apple.com/lb/app/id6839288525) | Ads Manager Desk Pro                                                           | Thelapalli Aravind                 | `com.judedawson.adsmanagerbusinesspro`          | 2026-11-25 | [Wayback](https://web.archive.org/web/20261201132144/https://apps.apple.com/lb/app/ads-manager-desk-pro/id6839288525)           |
| [6838811702](https://apps.apple.com/lb/app/id6838811702) | Ads Manager Offer Lap **(airplane-mode test)**                                 | RECHELLE MARFORI                   | `com.pulutus.adsmanagerofferlap`                | 2026-11-25 | [Wayback](https://web.archive.org/web/20261201132228/https://apps.apple.com/lb/app/ads-manager-offer-lap/id6838811702)          |
| [6838900571](https://apps.apple.com/lb/app/id6838900571) | Ads Manager Tracker Suit                                                       | AJENG HAWA NISHFIYAH AR            | `com.cataloglead.tracker`                       | 2026-11-25 | [Wayback](https://web.archive.org/web/20261201132312/https://apps.apple.com/lb/app/ads-manager-tracker-suit/id6838900571)       |
| [6839207182](https://apps.apple.com/lb/app/id6839207182) | Ads Manager Hub Suit                                                           | MCALISTER JASON ROBERT             | `com.giftcar.dledger`                           | 2026-11-25 | [Wayback](https://web.archive.org/web/20261201132357/https://apps.apple.com/lb/app/ads-manager-hub-suit/id6839207182)           |
| [6838785836](https://apps.apple.com/lb/app/id6838785836) | Ads Manager Marketing Suit **(Apple Ad #1 on Dec 1, recorded)** **(analyzed)** | Bochu Anantha Rao                  | `com.business.quoteflow`                        | 2026-11-25 | [Wayback](https://web.archive.org/web/20261201132441/https://apps.apple.com/lb/app/ads-manager-marketing-suit/id6838785836)     |
| [6840089763](https://apps.apple.com/lb/app/id6840089763) | Ads Manager Parcel Studio                                                      | HERRON JASON L                     | `studio.parcel.AdsManagerParcelStudio`          | 2026-11-29 | [Wayback](https://web.archive.org/web/20261201132525/https://apps.apple.com/lb/app/ads-manager-parcel-studio/id6840089763)      |
| [6840560637](https://apps.apple.com/lb/app/id6840560637) | Ads Manager Tools Pro                                                          | Emre Sinan TOPRAK                  | `com.return.costledger`                         | 2026-11-30 | [Wayback](https://web.archive.org/web/20261201131205/https://apps.apple.com/lb/app/ads-manager-tools-pro/id6840560637)          |
| [6840600227](https://apps.apple.com/lb/app/id6840600227) | Ads Manager Consign Desk                                                       | Vuralcan SANDAL                    | `com.local.consigndesk.app`                     | 2026-11-30 | [Wayback](https://web.archive.org/web/20261201131234/https://apps.apple.com/lb/app/ads-manager-consign-desk/id6840600227)       |
| [6840375283](https://apps.apple.com/lb/app/id6840375283) | Ads Manager Retail Exchange                                                    | Phung Van Thanh                    | `vn.nep.shop`                                   | 2026-11-30 | [Wayback](https://web.archive.org/web/20261201131303/https://apps.apple.com/lb/app/ads-manager-retail-exchange/id6840375283)    |
| [6840379807](https://apps.apple.com/lb/app/id6840379807) | Ads Manager Shop Tracker                                                       | Nguyen Sam Duong Duc               | `com.milovance.adsmanagershoptracker`           | 2026-11-30 | [Wayback](https://web.archive.org/web/20261201131340/https://apps.apple.com/lb/app/ads-manager-shop-tracker/id6840379807)       |

*Developer names are shown as they appear on the App Store. Accounts like these are often bought or registered with other people's identities, so the names identify the listings and are not an accusation against those people. I analyzed three of these apps (marked **(analyzed)** above; see the [analysis](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#inside-the-apps)). The rest match the pattern but weren't opened.*

* * *

## 2025: what I reported, and what Apple said

On **July 19, 2025** I filed report `OE110287657691` with Apple Product Security: *"Multiple Malicious Apps Bypassing App Store Review Using Polymorphic Evasion Techniques."* It listed three live apps with their bundle IDs and SHA-256 hashes, the server they sent data to, and steps to reproduce.

![Apple Security Research report OE110287657691 status: We're unable to identify a security issue in your report](https://husseinsaleh.com/wp-content/uploads/2026/12/apple-report-oe110287657691-status.webp)\
The report's status on Apple's portal: "We're unable to identify a security issue in your report."

Over the next month I kept adding evidence, including screen recordings and new apps as they appeared. Apple's replies:

![Apple Product Security reply July 30, 2025: forwarded, recommend Feedback Assistant](https://husseinsaleh.com/wp-content/uploads/2026/12/apple-reply-2025-07-30-forwarded.webp)\
July 30, 2025: forwarded to "the appropriate team", with a suggestion to use Feedback Assistant.

![My August 12, 2025 update reporting a new app running Apple Search Ads](https://husseinsaleh.com/wp-content/uploads/2026/12/report-update-2025-08-12-new-apps-ads.webp)\
August 12, 2025: I report "Ads Campaigns Manager", running Apple Search Ads to appear first. It was still running as an Ad on September 6.

![Apple Product Security reply August 12, 2025: forwarded the additional apps](https://husseinsaleh.com/wp-content/uploads/2026/12/apple-reply-2025-08-12-forwarded.webp)\
August 12, 2025: "We have forwarded the additional apps to the appropriate team to investigate."

![Apple Product Security reply August 15, 2025: still falls under malicious apps, out of scope](https://husseinsaleh.com/wp-content/uploads/2026/12/apple-reply-2025-08-15-out-of-scope.webp)\
August 15, 2025: "This still falls under malicious apps, which is out of scope for the Product Security team."

On August 13, 2025 Apple also wrote that malicious apps were *"out of scope for the product security team. The team responsible for investigating apps has other mitigating procedures to remove repeating offenders from the App Store."*

Three weeks later, on **September 6, 2025**, one of the apps I had reported on August 12 was still live, and still marked **Ad** above Meta's apps. Another new one opened straight to a "Meta Business Suite — Sign in with your Facebook account" screen.

![September 6, 2025: Ads Campaigns Manager marked Ad above Meta Ads Manager and Meta Business Suite](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-apple-ad-above-meta-2025-09-06.webp)\
September 6, 2025: "Ads Campaigns Manager", marked Ad, above Meta's apps.

![September 6, 2025: an app showing Meta Business Suite, Sign in with your Facebook account](https://husseinsaleh.com/wp-content/uploads/2026/12/fake-ads-manager-meta-business-suite-screen-2025-09-06.webp)\
September 6, 2025: another app opening as "Meta Business Suite".

### I asked Apple to fix the review, not just remove apps

From my first follow-up, my point was the same: the problem isn't these particular apps, it's that Apple's review can't see what an app does after approval. Removing apps one at a time leaves that open.

![My July 30, 2025 message to Apple: a systemic vulnerability in the App Store review mechanism itself](https://husseinsaleh.com/wp-content/uploads/2026/12/report-update-2025-07-30-systemic-review-flaw.webp)\
July 30, 2025 (excerpt): "this issue is not just a user-facing bug or a developer guideline violation — it's a systemic security vulnerability in the App Store review mechanism itself."

![My August 3, 2025 message to Apple: are you fixing the review system or just removing the individual apps?](https://husseinsaleh.com/wp-content/uploads/2026/12/report-update-2025-08-03-review-process-not-apps.webp)\
August 3, 2025: "Are you treating this as a security vulnerability in your review system that needs to be fixed, or just removing the individual apps? If you're only removing apps, the underlying security flaw remains and will be exploited again."

Apple never answered that question. Every reply was about the apps: forwarded, sent to the responsible team, "other mitigating procedures to remove repeating offenders." The apps were removed. The review process stayed the same. Sixteen months later the same operator is back with 19 apps, which is what I said would happen.

### Timeline

| Date               | What happened                                                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2025-07-19         | Report `OE110287657691` filed: 3 apps, hashes, server URL, steps.                                                                                            |
| 2025-07-21         | Status set to "We're unable to identify a security issue in your report."                                                                                    |
| 2025-07-24         | Apple asks for a video.                                                                                                                                      |
| 2025-07-25         | I send two screen recordings showing the switch and the login.                                                                                               |
| 2025-07-30         | Apple: forwarded; suggests Feedback Assistant.                                                                                                               |
| 2025-07-31         | Apple sends its standard Developer ID revocation notice. I report two new apps published under new names.                                                    |
| 2025-08-12         | Two more new apps, one running Apple Search Ads. Apple: forwarded.                                                                                           |
| 2025-08-13         | Apple: malicious apps are out of scope for Product Security; the App Store team "has other mitigating procedures to remove repeating offenders."             |
| 2025-08-15         | Apple: "This still falls under malicious apps, which is out of scope."                                                                                       |
| 2025-08-16 – 08-25 | I follow up several times. No reply.                                                                                                                         |
| 2025-09-06         | A reported app is still live and still running as an Apple Ad above Meta's apps. A new app opens as "Meta Business Suite".                                   |
| 2026-10-16         | Apple updates its guidelines: hidden features now get their own rule, 2.5.19.                                                                                |
| 2026-11-18 – 11-30 | 19 new lookalike apps published.                                                                                                                             |
| 2026-11-30         | AdCampaign Analytics holds the paid Ad slot for "ads manager", above Meta's apps.                                                                            |
| 2026-12-01         | Ads Manager Marketing Suit holds the same Ad slot. I install it from the ad and record it opening as "Meta Ads Manager" with the real Facebook login inside. |
| 2026-12-01         | Airplane-mode test: Ads Manager Offer Lap shows a business tool offline and switches to the Meta login seconds after going online.                           |
| 2026-12-01         | All 10 app IDs from 2025 are gone from the App Store. I download three of the new ones and find the same cookie-stealing kit in each.                        |

* * *

## This has been public for years

Fake Meta ad-manager apps on the App Store are not new, and that makes the lack of a fix harder to explain:

- **2022:** [Business Insider](https://www.businessinsider.com/scam-facebook-ads-manager-app-locking-users-out-of-accounts-2022-8) reported a fake Ads Manager app locking business owners out. Meta [reported about 400 login-stealing apps](https://thehackernews.com/2022/10/facebook-detects-400-android-and-ios.html), with many of the iOS ones posing as business tools.
- **2023:** [SMEX](https://smex.org/fake-meta-business-manager-app-is-a-hacking-tool/) documented a fake Meta Business Manager app.
- **September 2025:** [Sublime Security](https://sublime.security/blog/fake-meta-ads-manager-in-app-store-and-testflight-used-to-phish-meta-ad-accounts/) found a fake Meta Ads Manager on TestFlight and the App Store.

What this adds: Apple was told directly, with evidence, in July 2025. The current wave is **19 apps in 12 days**. Apple **sold the top search ad slot** to two of them on consecutive days. And the apps use the **real** Facebook login inside their own browser to take the session.

* * *

## If you manage Facebook ads

- Meta's only official apps for this are **Meta Ads Manager** and **Meta Business Suite**, both published by **Meta Platforms, Inc.** Check the developer name, not the icon.
- Ignore the first search result if it's marked **Ad**.
- If you logged in through any other "Ads Manager" app:
  1. **Change your Facebook password now**, and when asked, choose to log out of all other sessions. That ends the stolen session too.
  2. **Don't rely on "Where you're logged in" to tell you whether you were hit.** The stolen session was created on your own phone, from your own location, when you logged in. In *Settings → Accounts Center → Password and security → Where you're logged in* it looks like a normal login of yours. Nothing there looks wrong, so log out of everything anyway.
  3. In **Business Settings**, check people, partners and admins on your business portfolio and ad accounts, and remove anyone you don't know.
  4. Check your ad accounts' payment methods and recent spending.
  5. Delete the app and report it on [reportaproblem.apple.com](https://reportaproblem.apple.com) (Report a scam or fraud).

* * *

## What Apple should change

- Flag apps that load a third-party login page (facebook.com, accounts.google.com…) inside their own browser, and require the system sign-in window, which shows the website and keeps its cookies from the app.
- Check approved apps again after approval, on real devices and from different regions, instead of only at submission.
- Check before selling Search Ads to brand-new developer accounts whose names and icons copy a major brand, and block look-alike letters in app names.
- Offer outside reporters a way to report abuse that repeats across many apps, separate from one-off app reports.

* * *

## Indicators

### 2026 (downloaded December 1, 2026)

| App ID     | Bundle ID                | IPA SHA-256                                                        |
| ---------- | ------------------------ | ------------------------------------------------------------------ |
| 6838785836 | `com.business.quoteflow` | `93cc0ced6103fda928ed627b4b65d1074f0e958809fc6eb52fd039fca9675a89` |
| 6833897528 | `com.dragon.audiencemap` | `b5b9cf7d556a7650d45d2fa3b6752957cb9f3465b02e4d8a8e0f6fd1406f3369` |
| 6837371173 | `com.shopledger.ios`     | `439975cd408390eb5d7e6700afaef3d6f58542ce0993ab7eb6d6e1e6088cbcaf` |

Strings shared by all three: `saved_fb_c_user`, `pending_switch_backup_cookies`, `saved_chec`, `saved_user_name`, and the cookie list `c_user, xs, datr, fr, sb, fbl_st, wl_cbv`. App Store files are encrypted per download, so IPA hashes from another account will differ. The strings and bundle IDs are the stable markers. The 19 app IDs and bundle IDs are in the [table above](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/#wave-2026).

### 2025 (all removed)

| Type             | Value                                                                                                                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| App IDs          | 6747973564, 6748696325, 6748807698, 6749048206, 6749757185, 6749569085, 6748263001, 6748263489, 6748690080, 6751633011                                                                                   |
| Bundle IDs       | `com.notepadchinsufut.muller`, `Yourworld.Poii.Sewur`, `com.lamlynescafe.three`                                                                                                                          |
| SHA-256          | `666dd6b05d88143cd3dda984a9a409f284642c905ded7ac3c7563dda0e02af24` `d93ef083944fb62db76b739ac62032b20f2ab2c8266910a8b88127818db187fe` `a74c69d9627b5fb62698393496a7835aa303940bc04739f89be1787664173506` |
| Exfiltration URL | `hxxps://openapi[.]az-sellers[.]com/black-team/telegram-bot/test-flight-v2/send`                                                                                                                         |
| Other            | `ipinfo[.]io` token `c6a999b738853f`; framework `flutterinappwebviewios.framework`                                                                                                                       |

* * *

## Using this research

You're welcome to use the screenshots and video in this article with credit and a link to this page.

Not everything fits in an article. Security teams and journalists who want to verify the findings can ask via hello@husseinsaleh.com or the [contact page](https://husseinsaleh.com/contact/) for what isn't published here: the **app files** themselves (for their own analysis), the **2025 recordings and network captures** I sent to Apple, and the **uncut 2026 recording**.

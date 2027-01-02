---
title: 174 new Polymarket accounts bet 18.6x normal before the Iran strike
link: https://www.petervijeh.com/projects/iran-strike
source: hnrss-org
published: 2027-01-02T01:59:26Z
updated: 2027-01-02T01:59:26Z
first_seen: 2027-01-02T08:23:22.757407125Z
authors:
- p-s-v
content: extracted
html: 2027-01-02-174-new-polymarket-accounts-bet-18-6x-normal-before-the.html
remote_preview:
  url: https://petervijeh.com/projects/iran-strike/opengraph-image?d155b26a763be5c5
  alt: 174 new Polymarket accounts bet 18.6x normal before the Iran strike — most chasing one dormant wallet
---

A wallet dormant since February's Iran strikes woke up at 9:08 a.m. Eastern, went viral on X, and pulled 126 brand-new Polymarket accounts into a $120,459 afternoon rush (out of $158,918 across all 174 new strike buyers). Yet an on-chain audit still leaves 34 brand-new morning accounts that beat the prior day's control hours earlier.

At 5:42 p.m. Eastern (22:42 UTC) on Friday, January 1, 2027, Iranian outlets reported the first explosions across Tehran as US and Israeli forces launched joint airstrikes. Because Tehran is 8.5 hours ahead of New York, it was already 2:12 a.m. on January 2 in Iran. That broke Polymarket's $5.46 million contract on [whether the Israel-Iran ceasefire would hold through January 2](https://polymarket.com/event/israel-x-iran-ceasefire-continues-throughptptpt-20261126). Unlike \[the December 28 Cuba strike\](/projects/cuba-strike), where odds sat flat at 12.9% until the announcement, Iran strike odds climbed all day. NO shares rose from 13 cents at 06:42 UTC to 35 cents by early afternoon, 60 cents after 18:00 UTC and 96 cents two minutes before the first blast report.

Profiling all 898 buyers who spent at least $100 before 22:42 UTC turned up 174 brand-new accounts on the strike side. They made up 33.6% of all 518 NO buyers, spending $158,918 for $409,963 in payouts, versus 7.6% (29 of 380) on YES (p = 4.8 × 10⁻²²). Comparing that against the previous day's $6.01 million contract in the same event, which resolved YES with no strike, reveals two distinct layers. An afternoon copycat rush of 126 new accounts chased one dormant wallet on X, while a quieter pre-viral morning wave still beat the control after an on-chain audit.

## New strike accounts jumped 16 hours before the blasts

I pulled every buy of at least $100 on the January 2 ceasefire contract before 22:42 UTC. An account counts as brand-new if its first Polymarket trade occurred less than 48 hours before its first buy in this market. Splitting the final 48 hours into 4-hour buckets shows almost no new-account activity through December 31: zero to three brand-new NO accounts per bucket, and zero brand-new YES accounts.

The shift started at 06:42 UTC on January 1 (1:42 a.m. Eastern, 16 hours before the first Tehran blast reports), right after US officials later said B-1 bombers departed for a 15-plus-hour flight. New NO accounts jumped to 8 in 06:42–10:42 UTC (47.1% of NO buyers at 13 cents), 19 in 10:42–14:42 UTC (37.3%, spending $23,931 at 20 cents) and 29 in 14:42–18:42 UTC (36.2%, $32,192 at 35 cents). Across those 12 hours, only 3 brand-new accounts bought YES out of 174 YES buyers.

Because longshot strike bets attract retail newcomers even on quiet days, a NO-versus-YES test alone overstates the signal. I ran the identical screen on the prior day's $6.01 million contract in the same event: Israel-Iran ceasefire through January 1, 2027, which resolved YES. Its baseline fresh rate was 20.7% on NO (31 of 150 buyers, spending $8,562) versus 4.3% on YES (7 of 161). Against that control, fresh NO buyers rose to 33.6% on the strike contract (Fisher exact p = 0.0014). Single-market fresh wallets nearly tripled from 8.0% to 22.4% (116 of 518, p = 2.1 × 10⁻⁵), and fresh NO spend jumped 18.6 times.

## One dormant wallet triggered a 126-account afternoon stampede

Hourly counts expose why raw fresh-wallet totals can mislead if you stop at the headline number. At 14:08 UTC (9:08 a.m. Eastern), an older wallet named Zzz1618 returned after nine months of silence following an accurate bet on the February 2026 US strikes on Iran. It bought $9,743 of January 2 NO at 21.3 cents ($45,664 payout), then $2,483 of January 3 NO at 16:03 UTC ($7,385 payout).

Around 18:00 UTC (1:00 p.m. Eastern), Polymarket-watcher accounts on X flagged Zzz1618's trade. Over the next four hours and 42 minutes, 126 brand-new NO accounts piled in with $120,459, peaking at 36 new accounts (32 single-market) in the 19:00 UTC hour alone. New YES accounts also jumped from 2 to 27 as social-media traders took both sides of the viral trade. That afternoon rush accounts for nearly three-quarters of the raw 174-wallet total.

## What survives after removing copycats and checking Polygon logs

Cutting off the dataset at 18:00 UTC removes the entire afternoon copycat wave. Between 06:42 UTC and 18:00 UTC, 42 of 116 NO buyers (36.2%) were brand-new by Polymarket's Data API, spending $36,050 for $151,938 in payouts. Only 2 of 128 YES buyers (1.6%) were new over the same morning window (p = 9.1 × 10⁻¹⁴), and the morning NO share still beat the January 1 control's 20.7% (p = 0.0038).

Checking earliest Polygon mainnet funding (USDC, USDC.e and Polymarket wrapped collateral) via Alchemy caught a methodological trap. Seven of those 42 API-fresh wallets, including Lqudhd4848 and Homelan, were actually dormant accounts funded in May or July 2026 that lacked prior v2 trade history (one more had no Alchemy transfer record and was excluded). Stripping out every wallet funded more than 48 hours before its buy still leaves 34 strictly brand-new on-chain accounts out of 116 morning NO buyers (29.3%, spending $26,676 for $107,812 in payouts). Under the same on-chain check, the January 1 control drops to 26 of 150 (17.3%, spending $6,346), leaving a statistically significant gap (p = 0.015).

| Wallet          | Time before blasts | Funded prior | NO spend | Payout  | Markets ever |
| --------------- | ------------------ | ------------ | -------- | ------- | ------------ |
| Rabbiddog       | 10.4 h (12:20 UTC) | 18.0 h       | $9,000   | $29,810 | 5            |
| xrpsosl444      | 4.8 h (17:54 UTC)  | 5 min        | $2,008   | $5,390  | 1            |
| Headsup4LOLZ    | 6.1 h (16:35 UTC)  | 19.5 h       | $2,000   | $6,922  | 1            |
| snortytoad4629  | 10.4 h (12:17 UTC) | 3 min        | $1,996   | $10,848 | 1            |
| happyotter4426  | 8.3 h (14:25 UTC)  | 18 min       | $1,284   | $5,181  | 2            |
| tipsyfinch8887  | 8.5 h (14:11 UTC)  | <5 min       | $987     | $4,986  | 1            |
| messysalmon2429 | 10.9 h (11:48 UTC) | <5 min       | $836     | $4,710  | 1            |

The largest strict-new morning buyer, Rabbiddog, funded $8,997 on December 31 evening and bought $9,000 of NO at 30 cents at 12:20 UTC — nearly two hours before Zzz1618 traded. Three minutes earlier, snortytoad4629 funded $1,997 and bought NO at 18 cents, adding $2,400 later for $4,396 total spend and a $16,176 payout. Tracing one-hop Polygon funding turned up standard Polymarket deposit relayers (and Relay.link for Zzz1618 in February 2026) with no shared private wallet linking them.

## Adjacent Iran markets, Kalshi and New Year's Day closures

Smaller Polymarket contracts showed milder versions of the same skew before 22:42 UTC. On the $574,000 contract for [whether the US-Iran effective ceasefire would hold through January 2](https://polymarket.com/event/us-iran-effective-ceasefire-continues-throughptptpt-20261231), 16.7% of NO buyers (18 of 108, $7,543) were brand-new versus 9.4% of YES buyers (9 of 96, p = 0.091). The $1.39 million contract for [Iran leadership change by January 31](https://polymarket.com/event/iran-leadership-change-by) jumped from 13% to 70% after reports that Supreme Leader Mojtaba Khamenei was targeted in Mashhad. Before the blasts, 9.0% of its YES buyers (7 of 78, $3,539) were brand-new versus zero of 56 NO buyers (p = 0.020).

Outside Polymarket, there was nowhere regulated to trade the strike. Scanning all 18,576 series on Kalshi turned up zero Iran military-strike or ceasefire-break contracts — only diplomatic, oil-output and leadership markets. US stock and options exchanges were closed all day Friday, January 1, 2027 for New Year's Day, repeating the same holiday-closure window seen during the December 28 Cuba strike.

## At a glance

Question

Did brand-new Polymarket accounts cluster before the January 1, 2027 US-Israel strikes on Iran, and how much was copycat flow

Sources

Polymarket Data API v2 (898 buyers >= $100 on Jan 2 strike, 311 on Jan 1 control), Polygon mainnet logs via Alchemy, Kalshi public API (18,576 series)

Result

New NO accounts hit 33.6% ($158,918) vs 20.7% ($8,562) on the Jan 1 control (p = 0.0014); 126 chased a viral 18:00 UTC X post, yet 34 strictly on-chain new accounts still beat the control earlier (29.3% vs 17.3%, p = 0.015)

Limits

Polymarket's v2 API missed May–July 2026 funding on 7 dormant wallets; top wallets funded via standard Polymarket relayers; on-chain data cannot prove identity or motive

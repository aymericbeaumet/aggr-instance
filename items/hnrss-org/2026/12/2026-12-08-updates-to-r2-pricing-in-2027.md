---
title: Updates to R2 Pricing in 2027
link: https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/
source: hnrss-org
published: 2026-12-08T15:11:58Z
updated: 2026-12-08T15:11:58Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- esnard
content: extracted
html: 2026-12-08-updates-to-r2-pricing-in-2027.html
remote_preview:
  url: https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/og.png?v=18f25958540ef033
---

[R2](https://developers.cloudflare.com/r2/) Standard storage pricing is changing from $0.015 per GB-month to $0.0185 per GB-month. As hardware costs rise globally, this change lets Cloudflare keep offering R2 without egress fees, delivered over Cloudflare's global network.

- **New pay-as-you-go subscriptions:** If you subscribe or re-subscribe on or after January 1, 2027, you pay $0.0185 per GB-month from the start.
- **Existing pay-as-you-go subscriptions:** If your subscription started before January 1, 2027, you keep the $0.015 per GB-month rate until March 15, 2027, then pay $0.0185 per GB-month.
- **Contract customers:** You keep your current contract rates until your contract renews.

All other R2 rates stay the same, and egress stays free.

| Item                               | Current                                                                         | New                                                                             | Effective                                                                                                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Standard storage                   | $0.015 / GB-month                                                               | $0.0185 / GB-month                                                              | January 1, 2027 for new pay-as-you-go subscriptions, March 15, 2027 for existing pay-as-you-go subscriptions. Current contract rates apply until renewal. |
| Infrequent Access storage          | $0.01 / GB-month                                                                | $0.01 / GB-month                                                                | No change                                                                                                                                                 |
| Class A operations                 | Standard: $4.50 / million requests, Infrequent Access: $9.00 / million requests | Standard: $4.50 / million requests, Infrequent Access: $9.00 / million requests | No change                                                                                                                                                 |
| Class B operations                 | Standard: $0.36 / million requests, Infrequent Access: $0.90 / million requests | Standard: $0.36 / million requests, Infrequent Access: $0.90 / million requests | No change                                                                                                                                                 |
| Data retrieval (Infrequent Access) | $0.01 / GB                                                                      | $0.01 / GB                                                                      | No change                                                                                                                                                 |
| Egress                             | Free                                                                            | Free                                                                            | No change                                                                                                                                                 |

New high-bandwidth options are available for workloads that need faster throughput for data ingestion or delivery:

- **Reserved bandwidth:** Guaranteed bandwidth through dedicated network links, reserved for your usage. Dedicated network links are available in increments of 100 Gbps.
- **Higher bandwidth limit:** A higher R2 bandwidth limit across locations in Cloudflare's shared network.

Your account's current R2 bandwidth limit does not change. The default is 100 Gbps for uploads and 100 Gbps for downloads, and you can find your account's limit on the R2 **Metrics** page. To learn more about high-bandwidth options, contact the Cloudflare Sales team or your account team.

For full pricing details, refer to [R2 pricing](https://developers.cloudflare.com/r2/pricing/).

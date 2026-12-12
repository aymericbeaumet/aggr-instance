---
title: 'Billing customizations: change how Stripe creates invoices'
link: https://stripe.dev/blog/billing-customizations-change-how-stripe-creates-invoices
source: stripe-com
published: 2026-12-11T00:00:00Z
updated: 2026-12-11T00:00:00Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- Anjali Gola
summary: Stripe’s default invoicing can prorate prepaid credit packs, combine charges that separate departments pay, or put a one-time purchase on an unrelated subscription invoice. This post shows how to use a TypeScript extension to control which invoice items Stripe creates, when it bills them, and how it groups them.
content: extracted
html: 2026-12-11-billing-customizations-change-how-stripe-creates-invoices.html
remote_preview:
  url: https://stripe.dev/og/blog/billing-customizations-change-how-stripe-creates-invoices.png
  alt: 'Stripe Developer Blog: Billing customizations: change how Stripe creates invoices'
extra:
  content:interactive: true
---

As your business grows, your invoices can become more complex. This article shows how to customize invoices for your business’s unique needs. Stripe Billing customizations let you replace Stripe’s default behaviors with your own logic. The following examples present three scenarios where that customization and control matter.

## Prevent time-based proration for consumption-based add-ons

If your business sells consumption-based add-ons for a time-based subscription, default proration behavior can treat these consumption-based items as time-based charges. Stripe provides [usage-based billing](https://stripe.com/billing/usage-based-billing) for metering consumption, but if you manage usage on your own while using Stripe for Billing and Invoicing, you need control over how those add-ons appear on the invoice.

Consider an AI software company that sells credit packs as recurring subscription add-ons to a base $50 subscription. A customer can purchase these add-ons at any time; for example, purchasing 100 AI credits for $10 per month halfway through a 30-day billing cycle. The base subscription charge has to prorate normally. If the add-on is treated as another product on the subscription, default time-based proration charges halves it to $5. However, the company grants all 100 credits through its own credit management system immediately. The pack’s value is based on the number of credits granted, not the time remaining in the billing period, so the company needs to charge the full $10 and keep charging it on future renewals.

You can solve this by using the [item handling](https://docs.stripe.com/billing/scripts/item-handling) extension point. Extension points are designated places in Stripe where you can run custom logic. The item handling extension point lets you control how subscriptions create invoice items. When Stripe creates invoice items, it checks if an extension is activated for the item handling extension point and if found, runs the custom logic in the extension.

Before each invoice item is created, your custom logic tells Stripe to review the charge and determine whether it’s time-based and should be prorated. If it is a time-based charge, prorate as normal. If it’s not a time-based charge, skip adding the item to the invoice. This ensures that when a customer buys a credit pack, it is not prorated. This logic can involve multiple conditions and evolve as your billing setup changes. Writing this logic as a script extension - a TypeScript script that runs in Stripe’s runtime - makes it readable, testable, and easy to maintain.

Scripts are made available to a Stripe account by bundling them in a [Stripe App](https://docs.stripe.com/stripe-apps). Inside the app, you define an [extension](https://docs.stripe.com/extensions/how-extensions-work) that targets a specific extension point like item handling. The extension contains your TypeScript script. By default, when you upload the app to your account, it is available only on your account. To share it with others, use app [distribution options](https://docs.stripe.com/stripe-apps/distribution-options).

### Getting started

First, follow these steps in your development environment to scaffold [a Stripe app with an empty script extension](https://docs.stripe.com/billing/scripts/author-your-own#build-and-upload-your-script) for the item handling extension point. Then, use the `beforeItemCreation` method to loop over each item to check its metadata and decide if proration is required. If not, return `doNotCreate`.

```
  export default class SuppressCreditPackProrations
    implements Billing.RecurringBillingItemHandling<Config>
  {
    beforeItemCreation(input, config) {
      return {
        items: input.items.map((item) => {
          const product = item.priceKind === 'price' ? item.price.product : null;
          const isCreditPack = product?.metadata[config.metadataKey] === config.metadataValue;
          // Suppress prorations for credit packs; prorate everything else normally
          return {
            key: item.key,
            creationStrategy: item.isProration && isCreditPack ? 'doNotCreate' : 'invoice',
          };
        }),
      };
    }
  }
```

After uploading this script to your [sandbox](https://docs.stripe.com/sandboxes) account, install the app. The script extension you created is then available as an option in Billing settings, where all Billing customization options for your account are available. Once enabled, any subscription updates to purchase the add-on that has the matching metadata will no longer be prorated, while others will be time-prorated as normal.

You still need to charge the customer for the add-on; you can do this by passing `add_invoice_items` on the [subscription update](https://docs.stripe.com/api/subscriptions/update) API call. This adds a one-time line item to the invoice that bypasses proration. Your customers now see invoices that match what they are paying for with the credit pack not prorated against time.

![Before and after invoices showing a credit pack charged in full instead of time-prorated](https://stripe.dev/images/billing-customizations-change-how-stripe-creates-invoices/image1.jpg)

If your business offers both a fixed platform license and metered API usage, your customers might need more clarity when these charges show on the invoice. Your customer may have different departments paying for different charge types; for example, a customer’s IT operations team could be responsible for the license cost, while each product engineering team is responsible for the metered API cost. Sharing the same invoice among different departments requires each team to figure out which charges are theirs and slows down invoice resolution. You can reduce this confusion by separating different types of items into different invoices.

You will again use the item handling extension point, but this time you will use a different method: `groupItems`. This method is called before invoices are created. In this method, you return groups of items and each group becomes a separate invoice.

```
export default class SplitByChargeType
    implements Billing.RecurringBillingItemHandling<Config>
  {
    groupItems(input, config) {
      const licensed = [];
      const metered = [];
      for (const item of input.items) {
        // Rate card rates and usage-based prices are metered
        const isMetered =
          item.priceKind === 'rateCardRate' ||
          item.priceKind === 'customPricingUnitOverageRate' ||
          (item.priceKind === 'price' && item.price.recurring?.usageType === 'metered');
        if (isMetered) {
          metered.push({key: item.key});
        } else {
          licensed.push({key: item.key});
        }
      }
      // Each group becomes a separate invoice; one must set setsLatestInvoice
      const groups = [];
      if (licensed.length > 0) {
        groups.push({items: licensed, setsLatestInvoice: true});
      }
      if (metered.length > 0) {
        groups.push({items: metered, setsLatestInvoice: licensed.length === 0});
      }
      return {groups};
    }
  }
```

You can see the full example [here](https://docs.stripe.com/billing/scripts/item-handling#separate-metered-items-onto-supplementary-invoices). Instead of checking for metered or licensed items, you can use any criteria to route the items to different invoices, for example by product line, cost center, or billing frequency. You return the groups object and each group in the output becomes a separate invoice. This transforms one invoice into multiple invoices grouped by your criteria.

![Before and after invoices splitting licensed seats and metered API usage](https://stripe.dev/images/billing-customizations-change-how-stripe-creates-invoices/image2.jpg)

As a business, you have to make the judgment call for when you want a customer to pay for different products. Sometimes, asking too early can discourage adoption, while other times, waiting too long can mean lost revenue. Charging similar things together makes for cleaner invoices. Imagine a meal kit company selling two subscriptions: a weekly meal kit and a monthly wine pairing. If a customer buys a one-time specialty ingredient kit for $5, Stripe creates a pending invoice item, and by default sweeps it into whichever subscription invoice comes next. If the wine invoice is due tomorrow, the specialty ingredient kit lands in that invoice. It would be a more intuitive experience to include the specialty ingredient kit on the weekly meal kit invoice. To get finer control on how this single purchase item gets invoiced, you can manage it on your Stripe integrations or you can configure this through a script.

You can use `filterItems` to defer the one-time specialty kit ingredient until the meal kit subscription’s next invoice. This method runs after items are created but before the invoice is finalized. Items you return as the method’s return object are included on the invoice. Items you omit are deferred as pending invoice items for a future invoice. In the example below, the script looks at recurring items already in the invoice to determine which category this invoice belongs to, then only includes items that match. The product metadata indicates the category that each recurring or one-off item belongs to. When there is a pending item that matches the category of the subscription that triggered the script, the pending item is added to the invoice.

```
export default class MatchItemsToSubscription
      implements Billing.RecurringBillingItemHandling<Config>
    {
      filterItems(input, config) {
        // Determine this invoice's category from its recurring items
        const categories = new Set(
          input.items
            .filter((item) => item.priceKind === 'price' && item.price.type === 'recurring')
            .map((item) => item.price.product.metadata['category'])
        );
        return {
          items: input.items
            .filter((item) => {
              // Recurring charges always belong on their own invoice
              if (item.priceKind === 'price' && item.price.type === 'recurring') {
                return true;
              }
              // One-time items: include only if their category matches this invoice
              if (item.priceKind === 'price') {
                return categories.has(item.price.product.metadata['category']);
              }
              return false;
            })
            .map((item) => ({key: item.key})),
        };
      }
    }
```

While `doNotCreate` removes items entirely, `filterItems` just defers them. The next time an invoice is created, Stripe runs through filterItems again. If no matching subscription invoice is found, the item continues to be deferred to subsequent invoices.

![Before and after invoices routing a one-time spice kit onto the meal kit subscription](https://stripe.dev/images/billing-customizations-change-how-stripe-creates-invoices/image3.jpg)

## Putting it all together

Your business model may need all three of these customizations. You want to suppress proration for credit packs. You then want to split charges into different invoices by type and you want to defer one-time add-ons until the matching subscription invoices. This one script can handle all three. The three methods execute in this order: `beforeItemCreation → filterItems → groupItems`. Each method has a different consequence:

- `beforeItemCreation`: item exists (return `invoice`) or doesn’t (return `doNotCreate`)
- `filterItems`: item appears on this invoice or gets deferred as a pending invoice item
- `groupItems`: item lands on this invoice or a separate one

These three controls help invoices better reflect how your business sells and when customers receive value. To explore the full item handling extension point, including input types and execution orders, see the [item handling reference](https://docs.stripe.com/billing/scripts/item-handling). To get started building a full script, follow the [extension walkthrough](https://docs.stripe.com/extensions/scripts/build-prorations-extension).

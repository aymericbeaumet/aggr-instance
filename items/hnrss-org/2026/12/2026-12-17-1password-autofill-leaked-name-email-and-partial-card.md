---
title: 1Password autofill leaked name, email and partial card numbers
link: https://www.terra.security/blog/1leak-1password-autofill-leak
source: hnrss-org
published: 2026-12-17T17:43:42Z
updated: 2026-12-17T17:43:42Z
first_seen: 2026-12-17T23:00:36.153777288Z
authors:
- mkmk
content: extracted
html: 2026-12-17-1password-autofill-leaked-name-email-and-partial-card.html
remote_preview:
  url: https://cdn.prod.website-files.com/69ae0fbab3042e626006d4c5/6ac637c1d7ec90ffc148695f_Rocks%201.png
---

We found that [1Password's](https://1password.com/) autofill menu leaked your name, your email addresses and the first and last four digits of every saved card to any web page you visited while your vault was unlocked. A page could do all of it in the background, with its field and the 1Password menu completely hidden.

1Password fixed leaking the card digits in version 8.12.48.25 and the names in version 8.12.50.20, but email addresses still leak on default settings. So update your extension, turn off Show emails and usernames in autofill suggestions in its settings, and then open our [demo page](https://1leak.orentest.workers.dev/) with your vault unlocked to see what yours still leaks.

The page can't actually see 1Password's autofill menu. The browser keeps the menu's content away from the page, and that protection holds. But the page can still tell how tall the menu is, and it turns out that's enough. 1Password filters the menu as you type, so our page writes a guess into its own field and checks if the menu is still there. If it is, something you saved contains that guess, and we add one more character and try again.

![__wf_reserved_inherit](https://cdn.prod.website-files.com/69ae0fbab3042e626006d4c5/6b153aaa2789119acce73750_image6.png)

## How a Page Measures a Menu It Can't See

The inline menu is the drop-down the 1Password browser extension shows under a name, email or card field, offering to fill it. The extension draws it inside a [**closed shadow root**](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot/mode), a part of the page that the page's own JavaScript cannot look into, so the entries stay unreadable to the page.

![__wf_reserved_inherit](https://cdn.prod.website-files.com/69ae0fbab3042e626006d4c5/6b153ad05f7d9ec6ef39a5f6_image1.png)

1Password filters the menu as you type. Entries that don't contain the text in the field drop out, and the menu gets shorter. The field belongs to the page, so our page focused one of its own inputs to open the menu and wrote the text itself.

The page then asks the browser which element sits at a point on screen:

![__wf_reserved_inherit](https://cdn.prod.website-files.com/69ae0fbab3042e626006d4c5/6b152f02f91adc1d38f0d735_image4.png)

Checking points further and further below the field finds where the menu ends, and that tells the page how tall the menu is.

## Brute Forcing One Character at a Time

The page writes a guess and checks if the menu is still there. If the menu is gone, nothing you saved contains that guess, and the page drops it. If the menu is still there, something you saved does, and the page adds one more character and tries again. Each try takes a single frame of rendering.

![__wf_reserved_inherit](https://cdn.prod.website-files.com/69ae0fbab3042e626006d4c5/6b152f1056decc51e916a7b6_image2.png)

It's a simple brute force, but it's fast. On our vault it took about 15 seconds to get the first and last four digits of 3 saved cards, and less than 30 to additionally get a full email address. Names came out the same way.

![__wf_reserved_inherit](https://cdn.prod.website-files.com/69ae0fbab3042e626006d4c5/6b152f6e3ddc593f4ac6cf61_image5.png)

The page can run the whole brute force with its field and the 1Password menu completely hidden, so it looks like any other page while it reads your vault. The hiding technique comes from Marek Tóth's [DOM-based extension clickjacking](https://marektoth.com/blog/dom-based-extension-clickjacking/) research, presented at DEF CON 33.

## What Leaked and What Still Leaks

Any page you opened while your vault was unlocked could read:

| Data                                                        | Status                         |
| ----------------------------------------------------------- | ------------------------------ |
| Your full name (or however you label your saved Identities) | Fixed in 8.12.50.20            |
| The first and last four digits of each saved card           | Fixed in 8.12.48.25            |
| Your email addresses                                        | Still leak on default settings |

1Password's [advisory on clickjacking](https://support.1password.com/kb/202508) says "no webpage can directly access your information without interaction with the browser extension's autofill element." Our page read the data with no interaction at all.

## Disclosure and Fix Status

- October 2026. We reported this to 1Password through their bug bounty program on HackerOne, against version 8.12.41.1 of the browser extension on default settings. 1Password later confirmed that a page can use inline suggestions to infer saved information without autofilling an item.
- December 1, 2026. Version 8.12.48.25 fixed the card leak: card suggestions now match on the item's title, so the card number is out of the menu's search. For names and email addresses, 1Password had told us that matching on those fields helps people find the right entry, so "we've decided to retain field matching and accept the residual exposure for those fields."
- December 8, 2026. 1Password told us it will remove first and last name matching from Identity suggestions, and add a setting for email and username suggestions.
- December 15, 2026. Version 8.12.50.20 shipped with both changes. We tested it: names no longer leak, and email addresses still do.

The menu still gets shorter as entries drop out, which 1Password chose to keep, so on 8.12.50.20 email addresses leak the same way as before. The new setting, Show emails and usernames in autofill suggestions, sits under Settings, Autofill & save, Suggestions. It is on by default, so you have to turn it off yourself.

![__wf_reserved_inherit](https://cdn.prod.website-files.com/69ae0fbab3042e626006d4c5/6b225b404342a601752d8fa9_image4.png)

Visit [https://www.terra.security/category/research](https://www.terra.security/category/research) for more research.

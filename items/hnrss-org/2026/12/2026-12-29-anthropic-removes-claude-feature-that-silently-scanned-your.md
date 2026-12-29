---
title: Anthropic removes Claude feature that silently scanned your devices
link: https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner
source: hnrss-org
published: 2026-12-29T11:12:53Z
updated: 2026-12-29T11:12:53Z
first_seen: 2026-12-29T18:43:10.558313797Z
authors:
- frabjoused
content: extracted
html: 2026-12-29-anthropic-removes-claude-feature-that-silently-scanned-your.html
remote_preview:
  url: https://platform.theverge.com/wp-content/uploads/sites/2/2026/12/STKB364_CLAUDE_2_C_96d15c-3.jpg?quality=90&strip=all&crop=0%2C10.732984293194%2C100%2C78.534031413613&w=1200
  alt: STKB364_CLAUDE_2_C_96d15c (3)
---

[![Jess Weatherbed](https://platform.theverge.com/wp-content/uploads/sites/2/chorus/author_profile_images/195820/JESSICA_WEATHERBED.0.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=96)](https://www.theverge.com/authors/jess-weatherbed)

 Jess Weatherbed

is a news writer focused on creative industries, computing, and internet culture. Jess started her career at TechRadar, covering news and hardware reviews.

Anthropic has removed an intrusive module from the Claude Desktop app that was used to silently gather information about some users’ devices, following backlash that described [the inspection feature as “spyware.”](https://www.reddit.com/r/singularity/comments/1yw8c4o/update_on_the_intrusive_claude_desktop_scanner/) The undisclosed [“Umber Finch” module](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md) was uncovered by Chinese developer [WildVariable](https://x.com/addyosmani/status/2137276318526148657), who found that it performed 153 native system queries about his PC and generated a report containing 136 data fields. Information gathered by the feature included details about hardware specifications, security software, and even user activity.

In an [updated Claude Support article](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), Anthropic said the module was a “fraud prevention test” that ran between December 15th and December 27th on fewer than 10 percent of Free, Pro, Max, and Ultra accounts. The company said the test “did not read your chats, documents, or anything you typed,” and that it was introduced after detecting a spike in account abuse, including fake accounts being created and then sold to users who don’t live in regions that support Claude Desktop, or have previously been banned from the service.

Anthropic says it has now terminated the test, removed its code from the app, and are deleting the data that was gathered using it. Users can also remove any inactive code by updating to the latest version of the Claude Desktop app. In the support page update, Anthropic said:

> “Preventing fraud is important, but with this test we added code to our app that led to confusion about what data we were collecting, and why. While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we did not collect. We will find ways to be more transparent with users when conducting similar tests in the future.”

**Follow topics and authors** from this story to see more like this in your personalized homepage feed and to receive email updates.

- Jess Weatherbed
-
-
-
-
-

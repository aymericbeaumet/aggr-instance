---
title: davidcel.is
link: https://davidcel.is/notes/2129993783050776300
source: davidcel-is
published: 2026-12-07T17:37:46Z
updated: 2026-12-07T17:37:46Z
first_seen: 2026-12-07T21:43:23.387920361Z
content: feed
html: 2026-12-07-davidcel-is.html
remote_preview:
  url: https://davidcel.is/assets/me-46c38f84.jpg
  alt: A sketch of a bearded man with long, curly hair from the side, seated with his hands clasped in his lap while wearing light shorts, a black shirt, black sneakers, and a black baseball cap as a thought bubble expands from his head containing a slice of pepperoni pizza.
---

just logged on to a review request for a PR that’s basically just a 5 line CSS fix, but it included something i’ve never seen before:

a twenty line RSpec context (yes, a RUBY spec) that reads the HTML template with `File.read` and just… asserts it includes the new CSS. what are we even doing here

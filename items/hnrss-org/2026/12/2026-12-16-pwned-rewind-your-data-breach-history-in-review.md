---
title: 'Pwned Rewind: Your Data Breach History in Review'
link: https://www.troyhunt.com/introducing-pwned-rewind-your-data-breach-history-in-review/
source: hnrss-org
published: 2026-12-16T10:19:51Z
updated: 2026-12-16T10:19:51Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- meysamazad
labels:
- have i been pwned
content: extracted
html: 2026-12-16-pwned-rewind-your-data-breach-history-in-review.html
remote_preview:
  url: https://storage.ghost.io/c/fb/33/fb3391dc-723d-4e74-b95a-d641b5feb38e/content/images/size/w1200/2026/12/2026-12-15_16-12-08.jpg
---

I found my Spotify "Wrapped" review of 2026 kinda interesting. The Duolingo equivalent was also pretty neat. But given the current unprecedented climate of data breaches, where's my Have I Been Pwned version? Pondering this right as ChatGPT Astra 6.3 dropped and people started building (even more) amazing things with a few prompts, I decided to just get on and build it. Ok, have the AI build it, and here it is:

![](https://storage.ghost.io/c/fb/33/fb3391dc-723d-4e74-b95a-d641b5feb38e/content/images/2026/12/2026-12-15_16-12-08.jpg)

But a static image would never do it justice, [so here's a link to run the entire Rewind for one of my own email addresses](https://rewind.haveibeenpwned.com/?ref=troyhunt.com#v1.cv064H7sc29jVacyiQ-WJP1f3YRCW3POi3x1R1DQoS_fvf-5ZsxwKoyHEjzxZGf0GUL4yMaaXNUZOccRdwa0_p7kz8-3uB5UcVqRqnuje-EHMjtARpY35r4RHZ9KFuAckiYQCwOvlrwRzS944rnQzT0kiDbEeq1zB7qZ7hNYZHXkWJ7wiEhVUciqobvNgwLkP-XAdXy2MhNjUd7QjO). Depending on how many breaches you've been in and when they occurred, you'll get a different timeline highlighting different things. You can easily run your own via the button we've just dropped in after [searching on the main HIBP website](https://haveibeenpwned.com/?ref=troyhunt.com):

![](https://storage.ghost.io/c/fb/33/fb3391dc-723d-4e74-b95a-d641b5feb38e/content/images/size/w2400/2026/12/image.png)

And that's pretty much it - your pwned history rewound!

## Techie Bits

If you want to skip my explainer, [everything is open source and available on GitHub](https://github.com/HaveIBeenPwned/Rewind?ref=troyhunt.com). Delve through what's there, and you'll see the way we pass the context of the breaches to show from the main site to Rewind is by representing each incident as a partial hash and base64 encoding it. What that means is that we're only passing over a list of breaches; there's no PII (such as an email address) sent to Rewind. And because it appears after the hash fragment in the URL, the list is never sent to the server and always just remains in the browser.

Speaking of the server, this is a static website served by Cloudflare Pages. Processing happens entirely on the client by pulling down [the total list of breaches from the HIBP API](https://haveibeenpwned.com/API/v3?ref=troyhunt.com#AllBreaches) and then matching them to the encoded list passed in the URL.

Here's a Copilot explainer:

![](https://storage.ghost.io/c/fb/33/fb3391dc-723d-4e74-b95a-d641b5feb38e/content/images/2026/12/image-1.png)

That means you can share a Rewind URL that shows your breach history without disclosing your email address. That does, of course, show which breaches you've been in, so don't share it if that's a problem for you. Breaches flagged as [sensitive](https://haveibeenpwned.com/FAQs?ref=troyhunt.com#SensitiveBreach) never appear in public results so should also never end up in a Rewind link, but if someone reconstructs the URL and manually adds them in, they'll be filtered out before the Rewind plays anyway.

Building Rewind was just a fun little exercise to try and add a bit more interest to the way data breaches are presented at a time where everyone is talking about them. I don't know if it'll stick around after Xmas, we'll see what the feedback is like. Feel free to open issues or submit PRs in the repo too if you have any brilliant ideas. I've built all this with GitHub Copilot on Astra 6.3, but at the rate things are changing, there'll probably be an even better approach by the time you read this. Until then, have some fun with it, and I hope you enjoy this little project.

[Have I Been Pwned](https://www.troyhunt.com/tag/have-i-been-pwned-3f/)

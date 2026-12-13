---
title: Debugging Routers
link: https://lucumr.pocoo.org/2026/12/12/debugging-routers/
source: lucumr-pocoo-org
published: 2026-12-12T00:00:00Z
updated: 2026-12-12T00:00:00Z
first_seen: 2026-12-13T01:28:32.543058621Z
authors:
- Armin Ronacher
labels:
- ai
- networking
content: extracted
html: 2026-12-12-debugging-routers.html
remote_preview:
  url: https://lucumr.pocoo.org/social/2026-12-12-debugging-routers-social.png
---

I have been using [Pi](https://pi.dev/) quite excessively for things that are not coding. In particular, troubleshooting. Because it runs in a terminal, you can have it running on remote servers trivially and even in recovery consoles.

Models for a while have also been really quite good at debugging networking equipment. Except that when that is your actual internet, then having it mess with the router often means that it loses connection to the token source, as it needs an internet connection to work.

Last night I asked my agent to have a look at the modem that the ISP gave me. The customer support was already offline, and they did not send me the credentials for the connection yet, but I knew they were somewhere in the rental modem. Pi within a minute found the credentials hidden in plain text on the HTML status page of the router.

Hilariously enough though, my Netgear Orbi, on the other hand, gave me a 500 Internal Server Error when I tried to save those credentials myself in the UI.

I then had the agent figure out what is going on. Apparently, there were some invisible hidden inputs with bad data that caused the issue. But to make all of this work, the trick is to use an iPhone or other device with USB tethering and to have it prioritize this connection over the Wi-Fi.

In **System Settings → Network → Set Service Order** and drag **iPhone USB** above **Wi-Fi** or whatever you use. That was not entirely obvious from the dialog. You can, however, also have your agent do the same thing. With that, the Mac uses the phone for internet access but can still talk to the router over Wi-Fi. If you tell it, it will also understand what is going on and issue the right commands to always do the requests to the right network to validate that stuff works.

Also, a great use case is to have the agent just take a look at the networking settings and see if it can optimize something. In my case, it definitely identified some rather unfortunate settings choices, and it managed to finally unfuck my IPv6 setup, which I just really did not have the motivation for myself.

This entry was tagged [ai](https://lucumr.pocoo.org/tags/ai/) and [networking](https://lucumr.pocoo.org/tags/networking/)

[copy as](https://lucumr.pocoo.org/2026/12/12/debugging-routers.md) / [view](https://lucumr.pocoo.org/2026/12/12/debugging-routers.md) markdown

---
title: The Death of Flash
link: https://www.selfawaresoup.com/notes/2026/12/21/the-death-of-flash/
source: lobste-rs
published: 2026-12-21T23:11:01Z
updated: 2026-12-21T23:11:01Z
first_seen: 2026-12-23T10:49:30.416547808Z
authors:
- selfawaresoup.com via FedericoSchonborn
labels:
- web
summary: Comments
content: extracted
html: 2026-12-21-the-death-of-flash.html
remote_preview:
  url: https://www.selfawaresoup.com/assets/2026/flash.jpg
  alt: Flash logo, a curvy letter f on a red circle, with a noise and chromatic aberration effect on it
---

*A bit of a rant on the early web standards movement and Steve Jobs' stolen valor.*

*2026-12-21*

![Flash logo, a curvy letter f on a red circle, with a noise and chromatic aberration effect on it](https://www.selfawaresoup.com/assets/2026/flash.jpg)

*This is going to be a bit of a rant, OK?*

*OK.*

Hbomberguy released [a new video](https://www.youtube.com/watch?v=5Xhs11FMI0w) recently and it’s really good. It starts by talking about what [Flash](https://en.wikipedia.org/wiki/Adobe_Flash) was, what it was used for, the culture around it, and how it eventually died. The video then goes more into why corporate monopolies on creative tools are terrible. Go watch it. It’s worth the time. Yes, the whole 4.5h!

While I largely agree with the point he makes about the harmful concentration of power in tech companies, I think he’s leaving out some important history when it comes to the demise of Flash by attributing it mainly to Steve Jobs of all people.

So, a quick summary of how that story goes: When Apple released the iPhone in 2007, it was a fully locked down platform. The App Store wouldn’t come around until about a year later. The only way to run custom software on it was through its web browser on a web page. At the time, Adobe’s Flash was widely used for interactive content on web pages. In order to run a Flash app, you had to install a plugin from Adobe for your web browser. Apple however didn’t allow plugins for the iPhone’s browser so there was no Flash on the iPhone and tons of websites didn’t work on it, especially early online video websites that relied on Flash in lack of browser support for video content at the time. Despite this limitation however, the iPhone became a massive hit, putting Apple in a position where they really didn’t have to allow Flash on it and could just wait this out. On top of that Steve Jobs was infamously a massive megalomaniac about everything and made it his personal crusade to keep Flash off the iPhone, eventually being such a jerk about it that it died. Turning a whole ecosystem of online content obsolete effectively over night.

That’s roughly the story as presented in the video. And it’s not strictly wrong. Jobs was a massive dickhead, by all accounts a terrible boss to work for, and liked to make business issues into personal vendettas. The guy sucked, a lot. And he did have his weird personal feud with Adobe. But giving him the sole credit for killing Flash is missing a major part of the story and it pisses me off personally because I was a small part of that other part, along with thousands and thousands of other professionals in our industry.

**Steve Jobs stole valor for killing Flash and I’m still mad about it!**

* * *

I’ve been a web developer since the late 1990s, first as hobbyist and later as my main career until 2023. I was there for the first browser wars and the heyday of browser plugins. (Honk, if you remember RealPlayer and VRML.) I also used Flash to make money around its peak in the early 2000s, and I fought tooth and nail along with many others to kill it when its time had come to an end.

Over the 2000s web browsers started to take their role as software platforms more seriously. Before, web pages were mostly seen as fancy documents. Maybe someone made a little animated navigation menu in JavaScript but nobody took the client side of the web, the browser, seriously as a programming environment. If you wanted to make web applications that actually *did stuff* instead of just presenting static text and images, you made that happen on the server with programming languages like PHP, Java, and even Perl at the time. Each interaction from the user would send some information to the server which would return a whole new web page that reflected the updated state of the program. Think placing an item into an online shopping cart. You click the link that says “add to cart”, the whole page reloads and now the little cart icon on top says “1 item”.

As JavaScript, the programming language widely available in web browsers by then, became more capable and libraries like jQuery appeared that made it much easier to use, developers started to make web pages more interactive. Instead of reloading the whole store page, now when you clicked “add to cart”, a little JavaScript program would inform the server about what you did, wait for a response with the new shopping cart state and update the little icon accordingly. It wasn’t necessarily faster, but to many users it *felt* faster. Many of us working in the industry saw the writing on the wall. The future was one where web pages were pretty complex applications that could do all sorts of things. A lot of the building block for that weren’t there yet, but browser vendors started to catch on and enter a race to include more features like new HTML tags and JavaScript APIs that would enable this future. And if something wasn’t quite there yet, we developers on the ground helped ourselves with the [polyfill](https://en.wikipedia.org/wiki/Polyfill_\(programming\)), a drop-in replacement that would emulate an upcoming browser feature until it was natively available.

*And we hated Flash with a passion.*

Flash had become a liability at this point. It had always been a huge security issue, even before Adobe bought it, but rapidly increasing popularity of the web in the 2000s had made the attack surface ridiculously large, too large to be deployed responsibly. As a platform for developing non-trivial software, including games, it always kind of sucked because unsurprisingly pressing vector animation and programming into one tool resulted in serious compromises: a mediocre animation tool and a barely usable programming environment. Flash was never popular because it was good. It was popular because for a few critical years it was the only game in town.

Even those of us who had worked with it years before were now on board with getting rid of it. We had the frustrating conversations with product managers to justify the extra effort of implementing non-flash versions of things. We took the blame when one of those solutions didn’t work out because web browsers weren’t quite there yet. And then we kept going, for years. It was thankless work and more often than not it sucked.

We made sure to teach the next generation of developers that they didn’t need Flash anymore. We gave conference talks about the new browser APIs that would make Flash more and more obsolete.

*But it worked.*

And then everyone only talked about how Steve Jobs had supposedly done it just by being a dick.

* * *

By the time Jobs went on his crusade against Flash, also using many of the talking points that web developers had established in the years prior, it was well on its way out. Without him putting his thumb on the scale, it may have taken a few years longer, and maybe the way it ended would have been more graceful. But to claim that it was his doing is an insult to everyone who did the actual work on the ground for years and years. These [“great man” narratives of history](https://en.wikipedia.org/wiki/Great_man_theory) are popular because they’re simple, unlike actual reality.

*Fuck Adobe, and Apple, and Steve Jobs specifically.*

And to everyone who helped keep the web free and open back in the day: *Thank you, it’s been an honor.*

---
title: AI Computers
link: https://stratechery.com/2026/ai-computers/
source: stratechery-com
published: 2026-12-14T11:45:43Z
updated: 2026-12-14T11:45:43Z
first_seen: 2026-12-14T23:15:42.436311518Z
authors:
- Ben Thompson
labels:
- articles
summary: The last paradigm was one device and many apps; the new paradigm is one AI and many devices.
content: extracted
html: 2026-12-14-ai-computers.html
remote_preview:
  url: https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-2-2.png?fit=1200%2C900&ssl=1
---

**Listen to this post:**

Apple’s new MacBook Pro was the computer I’ve been waiting for for many years: powerful M5 Pro and Max chips, and an OLED touch screen (finally!). And, in a very pleasant surprise, the new computers are actually *lighter* than their predecessors. More power, more capability, and a smaller package. Amazing!

Ultimately, however, my newest computer went in a decidedly different direction: it has terrible performance, no keyboard or mouse (much less touch), and weighs a whopping 231 pounds. Here’s the picture from [the manufacturer’s webpage](https://www.uline.com/Product/Detail/H-6342-MAP/Deluxe-Workstations/Deluxe-Workstation-Starter-Table-72-x-30-Maple-Top):

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-1.png?w=1930&ssl=1)

This, to a much greater extent than a MacBook Pro — or any Apple product for that matter — is an AI computer. Here it is in my workroom:

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-2-2.png?resize=2048%2C1537&ssl=1)

I wrote earlier this year that [Thin Is In](https://stratechery.com/2026/thin-is-in/); this is the thickest thin client you’ve ever seen.

### The Bench Computer

I have been talking in recent weeks, including in [Agentic Commerce and Cart Construction](https://stratechery.com/2026/agentic-commerce-and-cart-construction/), about how the real value of AI is not in making a transaction, but in working with you at a higher level of abstraction:

> The new paradigm, however, is not a purchaser, but a partner. It’s the digital manifestation of Jim, working with me to solve a problem, and then constructing carts across the Internet that provide the pieces to enact a solution. And, in this framing, I couldn’t be less interested in Alexa for Shopping: I don’t iterate on my problem with a shopping bot, I do that with the agent I’m working with on the overall project; it follows that when it is time to buy, it is absurd to think that any agent can fill my carts. The agent that I want to help me buy is the agent who helped me understand and craft a solution to my problem.

My new computer is for the part of the journey that happens after my orders are delivered; now I have to actually do something with them. And, it turns out, using AI at something like a workbench is a big pain: if you use your phone, you have to find it, unlock it, navigate to the app, take a picture (which entails five taps), and try and follow along to a chat interface that isn’t necessarily suited to the problem at hand (and which may be busy on a host of other jobs).

One solution is to actually have a real computer on hand, and I do! There is a Mac mini mounted behind the pegboard with a monitor, keyboard and mouse, and, critically, a microphone, because that really is the best way to interact with AI. Still, this is pretty annoying too: imagine you are measuring something and passing the numbers to the AI; you have to measure it with two hands, then go to the computer, invoke the mic, say the number, press enter — these sound like small things, but small things, when you’re trying to do something else, add up!

That’s where my new computer comes in; technically speaking, the computer is a Raspberry Pi 5, with a mic, a camera, a screen, and a set of pedals:

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-3.png?w=1928&ssl=1)

In practice, however, the purpose of these electronics is to make the workbench itself an extension of my AI agent. The camera is its eyes; I take a picture by pressing the left pedal (or the agent can take a picture on its own, usually when I’ve asked it to from my phone); the mic is live when I press the middle pedal, and it’s how I talk to the agent. And, if we’re working on a project with step-by-step instructions, the right pedal goes to the next step. Here is a video — edited by Claude — that shows it in action (and yes, Claude created the entire recording program that works across the bench camera and mic, room camera, and iPhone camera):

This is a job that I did do previously, so it’s not entirely authentic, but it very much is representative; it’s incredible how much of a difference having a dedicated computer makes — particularly if that computer is an entire workbench!

This isn’t the only way I work with AI; you might have noticed that the bench display normally displayed a summary of my ongoing conversation, plus a list of items for me to attend to, and what my agent was currently doing.

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-4-1.png?resize=2048%2C1537&ssl=1)

That view can also be displayed on any TV in my house:

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-5-1.png?resize=2048%2C1537&ssl=1)

It also appears in an iOS app, where I can act on the list of items; those items can have images and custom responses as appropriate.

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-8-1.png?resize=2048%2C964&ssl=1)

This lets me keep up even as the chat list fills up, or if I step away for a few hours. Of course I can use this functionality for other things as well, like a workout screen in the gym (this is Codex; both use the same display service):

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-6-1.png?resize=2048%2C1194&ssl=1)

What I was measuring, by the way, was the camera mount for a wand I plan on building:

![](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/12/ai-computer-7-1.png?resize=2048%2C1152&ssl=1)

That’s another new computer, by the way, this time with a Raspberry Pi Zero; the concept is the same as the bench: instant input to the agent, with the output probably on a TV, but a small screen for step-by-step instructions.

### Apple Blindness

There was, on the workbench, my iPhone Duo. It is the best AI computer ever made. I was worried before launch about how input would work on the squatter screens, given how much space the keyboard takes up, but the answer, at least when it comes to working with AI apps, is obvious: you just talk to it. Transcription in ChatGPT and Claude works perfectly, and then you have that big beautiful display to see the output. This is, in my estimation, the ideal AI workflow: speaking and reading.

The problems with the Duo are entirely software. First, there is the fact that everything requires too many taps, even within the AI apps themselves. Second, using any other app is painful, because Apple’s transcription is so poor. Yes, there are third-party keyboards, but they are janky, particularly when it comes to dictation; my solution is to use my own transcription service — the same one I use on my workbench — running on my own server. It is fast and accurate, and makes my iOS apps feel like the AI companies’.

Then there is the fact that the only AI that actually can reach into my apps is Siri, which is to say that for my purposes, there is no AI that can reach into my apps. Honestly, though, I don’t feel the loss: most apps were made for a pre-AI era, and much of the functionality they provide is better done by the AI directly.

What this means is that I disagree with how CEO John Ternus talked about AI at [September’s iPhone keynote](https://www.youtube.com/watch?v=39BalPDuTo0):

> As we look ahead, we see a future filled with enormous discovery and transformation. AI makes entirely new kinds of experiences possible, and AI can become even more useful when it brings together your life, with the apps, services, and products you use every day. Then this means the product at the center of your experiences becomes even more essential, what I like to think of as an intelligent personal hub. It’s the intersection of broad new capability and a deep understanding of your personal context that makes this idea so powerful.
>
> Now, If you were designing the ideal version of this hub from scratch, how would you do it? Well, first, you would want something that is always with you, deeply personal and able to bring intelligence to the moments when it matters most. You’d require a powerful processor that can run incredibly capable on-device models to quickly answer questions in the moment and pervasive networking access to knowledge and even more capable models in the cloud. You need a large, beautiful display to show rich content. You’d add high-quality cameras and microphones, so you could see and hear and reason over the sights, sounds, and the world around you. Of course, you’d give it all day battery life. You’d want it to be super easy to use without a big learning curve, and finally, you’d want it to work seamlessly with your other devices, apps and services so it feels like one integrated experience. In other words, you would arrive at something remarkably familiar, because there’s no product in the world better designed to be your intelligent personal hub than iPhone.

This is deeply, profoundly wrong, in the way that only an incumbent with a vested stake in preserving the status quo can get it wrong; Apple is talking about AI the way that Microsoft used to think about mobile. [Here’s how the company characterized Windows CE](https://news.microsoft.com/source/1996/11/19/microsoft-announces-broad-availability-of-handheld-pcs-with-windows-ce), its first foray into mobile devices:

> The handheld PC, with Windows CE, is designed to provide the millions of mobile professionals using Windows-based personal computers with an affordable, easy-to-use mobile PC companion to keep their most important information up-to-date and close at hand. “The handheld PC with Windows CE allows users of Windows to take the productivity of their desktop with them wherever they go,” said Craig Mundie, senior vice president, consumer platforms division at Microsoft. “With its easy-to-learn user interface, familiar companion applications, automatic desktop synchronization, broad communications capabilities and numerous third-party solutions, the handheld PC is well on its way to becoming the next essential business tool for mobile professionals.”

That was 1996, but by the time the iPhone rolled around, the company was still thinking that mobile devices were extensions of the PC; from the [February 2007 press release](https://news.microsoft.com/source/2007/02/11/microsoft-reveals-new-windows-mobile-6-smartphone-software-improves-worlds-fastest-growing-mobile-operating-system/) — a month after the iPhone was announced — announcing Windows Mobile 6:

> Microsoft Corp. today unveiled Windows Mobile® 6, the newest version of its mobile software platform. By improving usability and adding support for Microsoft® Office features previously available only on PCs, Microsoft Windows Mobile 6 delivers to the small screen a familiar and rich experience that meets the needs of work and life while on the go, all with a single device…Windows Mobile 6 delivers the ability to view e-mails in their original rich HTML format with live links to Web and SharePoint® sites, which means text and images are displayed as they would be on a PC, and are available from a corporate e-mail server such as Exchange Server 2007, from Web-based accounts such as Windows Live™ Hotmail or from a myriad of other popular service providers.

As I wrote in 2014, Microsoft didn’t miss mobile; they just thought about it the wrong way. Apple is making the same mistake: an iPhone is the best device to access intelligence; that doesn’t mean it is the intelligence hub.

### The Gen AI Bridge to the Future

Last week in Bloomberg, Mark Gurman wrote that [Apple Needs to Reinvent iOS for AI, Not Replace the iPhone](https://www.bloomberg.com/news/newsletters/2026-12-06/apple-discusses-ai-agent-app-store-exploring-leather-like-techwoven-replacement):

> We’ve been living in the world of what is now known as iOS for two decades. But we’re now at another inflection point, entering a time that increasingly trades browsing and apps for proactive information, artificial intelligence and AI agents. Yet, unlike in 2007 when Apple reinvented its software for mobile computing, there appears to be little momentum within the company to rearchitect iOS for this new age.
>
> Instead, for the past few years, Apple has been layering AI technology and Siri assistant capabilities within its existing app-based operating system and interface, rather than fundamentally rethinking its software for a new computing paradigm. In 2025, it redesigned iOS with the Liquid Glass interface, but the change was far from a fundamental rethink around AI…
>
> That’s the dilemma facing Apple: Reinventing its core software platform for the next phase of computing could come at an enormous short-term financial cost and alienate some loyal users today. But failing to cannibalize its own businesses, as it successfully did time and again during the Jobs era, would undoubtedly come at an even greater cost over the long term. Apple is facing the innovator’s dilemma and is at risk of becoming obsolete like so many companies before it.

Gurman’s article elicited a lot of strong reactions, but I think he was spot on. I wrote in [Wednesday’s Update](https://stratechery.com/2026/ios-and-ai-the-app-inversion-ai-abstraction/):

> This gets at a critical point that pushes back on [Gruber’s assertion](https://daringfireball.net/2026/12/britches_resizing) that the current iOS paradigm has another 20 years in front of it, just like the Mac paradigm did when the iPhone was introduced: the fact of the matter is that AI threatens both paradigms at the same time, precisely because it takes aim at apps, at least apps as we always understood them.
>
> Specifically, apps were purpose-built programs built by developers for widespread use, taking advantage of the fact that software is expensive to build but endlessly replicable. Value accrued to platforms that had the most apps, because users wanted all kinds of different software, and thus preferred platforms that had the most (and best) apps; that has definitely been iOS, and, particularly when it comes to “best”, the Mac as well.
>
> AI is the exact opposite. Software is cheap to build, whether that be an actual app, or simply the answer to a question, whether that be text, a graph, or an interactive UI; AI output is completely disposable, and intended for one person. Sure, you can try to sell it, but ultimately, given the minimal barrier to entry, the market for new apps (and, my bet is, for old apps) is going away. Why pay for someone else’s app when you can get exactly what you want on demand, either in ephemeral fashion or merely disposable?

This is what I demonstrated at the beginning of this Article, and it’s a paradigm shift I’ve been forecasting for a while. From 2024’s [The Gen AI Bridge to the Future](https://stratechery.com/2024/the-gen-ai-bridge-to-the-future/), while talking about Meta’s Orion glasses:

> This, I think, is the future: the exact UI you need — and nothing more — exactly when you need it, and at no time else. This specific example was, of course, programmed deterministically, but you can imagine a future where the glasses are smart enough to generate UI on the fly based on the context of not just your request, but also your broader surroundings and state.
>
> This is where you start to see the bridge: what I am describing is an application of generative AI, specifically to on-demand UI interfaces. It’s also an application that you can imagine being useful on devices that already exist. A watch application, for example, would be much more usable if, instead of trying to navigate by touch like a small iPhone, it could simply show you the exact choices you need to make at a specific moment in time. Again, we get hints of that today through deterministic programming, but the ultimate application will be on-demand via generative AI.
>
> Of course generative AI is also usable on the phone, and that is where I expect most of the exploration around generative UI to happen for now. We certainly see plenty of experimentation and rapid development of generative AI broadly, just as we saw plenty of experimentation and rapid development of the Internet on PCs. That experimentation and development was not just usable on the PC, but it also created the bridge to the smartphone; I think that generative AI is doing the same thing in terms of building a bridge to wearables that are not accessories, but general purpose computers in their own right.

Half-right, half-wrong, I think. What is right is that the future is generative UI; indeed, a whole swathe of applications have long since been replaced by text output. Now models do charts and graphs and images and yes, entire user interfaces. What was wrong was my focus on wearables, particularly the assertion that they would be “general purpose computers in their own right”. No, the computer that matters is the AI agent; the hardware that is necessary is anything and everything that gives the agent input on the world, and a way to display output.

That’s why I can start with TVs and Raspberry Pis, and get a genuinely more useful experience — at least for some particular workflows — than I do on a Mac or an iPhone. The surest sign that AI is a revolutionary new paradigm — to echo Steve Jobs’ words in the initial iPhone launch — is that it is pulling new hardware into existence. This is in contrast to, say, Meta’s struggles with VR; from [a 2022 Update](https://stratechery.com/2022/musk-makes-twitter-bid-facebook-ar-plans-an-interview-with-adam-mosseri-about-creators-blockchains-and-tiktok/):

> This all sounds very cool; it also sounds very, very early. In fact, the degree to which Meta is having to invent everything reminds me of [General Magic](https://en.wikipedia.org/wiki/General_Magic), a much ballyhooed startup founded by Apple veterans Bill Atkinson, Andy Hertzfeld, and Marc Porat in 1990; their goal was to create a handheld touch device for email, gaming, streaming, e-commerce…basically a smartphone! The problem, though, is that this was the 1990s, so they had to invent almost everything themselves; their first product looked like this:
>
> ![](https://i0.wp.com/stratechery.com/wp-content/uploads/2022/04/SonyMagicLink.jpg?w=500&ssl=1)\
> Image from Josh Carter, [\
> CC-SA](https://creativecommons.org/licenses/by-sa/3.0/)
>
> The Magic Link was a technical marvel, but General Magic was a failure of a business: it was just too early. The components weren’t ready, and the market wasn’t there. It would take another 13 years for the iPhone to take General Magic’s ideas mainstream, after a whole bunch of technological improvements — driven by products like PDAs, keyboard-driven smartphones, and the iPod — had happened in the meantime (not to mention software: OS X had to walk before iOS could run).

Meta’s current positioning actually makes the case even stronger: after over a decade of trying to find a use case for glasses and goggles, glasses and goggles suddenly seem obvious, not because the hardware got good enough, but because a new paradigm is here. More importantly, that paradigm doesn’t depend on the phone, because the phone is not the intelligent hub: AI is, and it’s in the cloud.

### Demoting the iPhone

This concept isn’t completely foreign to Apple; it goes back to Steve Jobs’ final keynote, just months before his death.

> About 10 years ago, we had one of our most important insights, and that was that the PC was gonna become the digital hub for your digital life. What did that mean? Well, it meant that that’s where you were going to put your digital photos. Where else were you going to put them? Your digital video off your digital camcorder. And of course, your music. Right? You were going to acquire it in the device or potentially on your Mac, uh, and you were gonna basically sync it to the Mac, and everything was gonna work fine.
>
> And it did for the better part of 10 years, but it’s broken down in the last few years. Why? Well, because the devices have changed. They now all have music. They now all have photos. They now all have video. And so if I acquire a song, I buy it right on my iPhone. I want to get that to my other devices. Right? I pick up my iPad and it doesn’t have that song on it. So I have to sync my iPhone to my Mac. Then I have to sync my other devices to the Mac to get that song. But then they’ve deposited some photos on the Mac, so I have to sync the iPhone again with the Mac to get those photos. And keeping these devices in sync is driving us crazy.
>
> So we’ve got a great solution for this problem. And we think this solution is our next big insight, which is we’re going to demote the PC and the Mac to just be a device. Just like an iPhone, an iPad, or an iPod touch. And we’re going to move the digital hub, the center of your digital life, into the cloud. Because all these new devices have communications built into them. They can all talk to the cloud whenever they want. And so now if I get something on my iPhone, it is sent up to the cloud immediately. Let’s say I take some pictures with it. Those pictures are in the cloud, and they are now pushed down to my devices completely automatically. And now everything’s in sync with me not even having to think about it. I don’t even have to take the devices out of my pocket. I don’t have to be near my Mac or PC.

iCloud had its rough patches, but it has by and large been a successful product; still, while Jobs went on to make clear that iCloud was more than a “hard drive in the sky”, thanks to iCloud’s integration into apps, it still is premised on the concept of sync. Indeed, this was the example of having multiple general purpose computing devices I referred to above: the reality is that an iPhone or iPad was a thick client in its own right, which is why they needed to be in sync with your Mac.

Interacting with agents, on the other hand, is not about syncing state; it’s about a continuous process that you check in with at any time, from any device. That process does not live locally; it lives in the cloud — that’s why [Thin Is In](https://stratechery.com/2026/thin-is-in/):

> The point of an agent is not to use the computer for you; it’s to accomplish a specific task. Everything between the request and the result, at least in theory, should be invisible to the user. This is the concept of a thin client taken to the absolute extreme: it’s not just that you don’t need any local compute to get an answer from a chatbot; you don’t need any local compute to accomplish real work. The AI on the server does it all.

That’s my bench computer in a nutshell: I have the bare minimum of local compute, and yet I’m doing real work, because that work isn’t happening locally; it’s happening on a server. That’s why, to take this back to Apple, the answer isn’t to make the iPhone the intelligent personal hub; it’s to put AI at the center, and demote the iPhone.

### Siri and Apple’s Future

Now I personally would love it if I could substitute Siri for the AI agent of my choosing; the problem for Apple, however, is that that would sever the link between their hardware and the most important software on their device, and that is a step the company certainly won’t make, and probably, for now, should not make. That means the answer is Siri, for better or for worse.

The problem for Apple is that Siri just isn’t very good. You can chalk that up to Apple’s lack of talent in terms of developing AI, of course, but I actually think the biggest problem is one of Apple’s own making: Siri is designed to work with apps. This is a massively difficult problem! Every other agent takes it for granted that it has to do everything itself, but that is actually ideal in a world of generative UI; Apple’s attempt to get Siri to work with the app ecosystem is a millstone around its neck. If Siri is ever going to be good and competitive in an agentic world, it won’t be because it works with your apps; apps are the old way of using a device. Siri needs to embrace the future.

This, then, is the answer to Gurman’s exhortation: the way that Apple “reinvents iOS for AI” is by making Siri the best possible agent it can be, one that sits alongside the apps on your iPhone, but is not dependent on them, or anchored down by them. Apps were Apple’s biggest advantage in the deterministic software era; they are their biggest obstacle in the probabilistic one.

What remains is Apple’s ultimate differentiator: the company still makes the best hardware, by a significant margin, and they just promoted their head of hardware to CEO. What the company needs to do is dramatically expand the number of hardware devices it makes. If Siri is the center, then suddenly a lot more than iPhones or Macs makes sense: you can have glasses, or Homeviews that are actually useful, or even workbenches. The more sensors you have, the better AI is: Apple should be making mics and cameras and everything in between. The iPhone combined lots of individual gadgets into one device; AI increases in utility the more gadgets it has access to. To put it another way, the previous paradigm was about one device with tons of apps; the new paradigm is about one AI with tons of devices.

This, in the long run, is how Apple makes up for the app revenue that is going to start to diminish: they simply sell more devices to their customers. They already made a good move in this regard with iPhone Handoff; as much as I love the Duo, it is a bit awkward in public, so I’m happy to occasionally carry my Air. That’s only baby steps, though: if you don’t need to build a general purpose computing device, you can build almost anything, and Apple devices will be the best argument for using Siri — but only if Siri works.

That means embracing the future, which is not apps; people will still use apps on their iPhone, just as legacy businesses still use PCs and mainframes. Tech mainstays don’t suddenly disappear, but they are eclipsed, and that is exactly what AI is doing to everything that Apple thought made it special — except the oldest thing. Apple is *the* hardware company in Silicon Valley, and it’s the biggest reason to believe in their future, but only if they actually start living in the future instead of the past.

* * *

Presented by

![Stripe](https://i0.wp.com/stratechery.com/wp-content/uploads/2026/10/Stripe-wordmark-Blurple-Small.png?resize=330%2C138&ssl=1)

One of the big questions coming 2026 was whether intelligence would become a commodity. The assumption, of course, was that this would be bad news for the companies selling the most expensive intelligence.

Well, there’s some really interesting data on this from OpenRouter. Because OpenRouter gives developers access to hundreds of models through a single API, it has a unique view into how the market for intelligence is evolving. Its annual [State of AI report](https://stripe.com/blog/analyzing-quadrillions-of-tokens-processed-on-openrouter-2026?utm_source=stratechery&utm_campaign=paid-newsletter) analyzes 3.1 quadrillion tokens and 209 billion requests.

Their research showed in 2026, open-weight models accounted for 78% of token consumption, yet closed-weight models still captured nearly three-quarters of spend. Even as cheaper models became more widely used, spending on closed-weight models grew nearly sixfold from January to mid-November.

This is where Jevons paradox gets particularly interesting in the context of AI. As the cost of intelligence comes down, it’s not just that existing applications get cheaper to run. There are entire categories of applications that now make economic sense that didn’t before. And those applications might use cheap models for the vast majority of their work, but still rely on frontier models for the hardest problems.

In other words, the proliferation of open-weight models may actually be good for the frontier labs.

You can read the full report at [openrouter.ai](http://openrouter.ai/state-of-ai/2026)

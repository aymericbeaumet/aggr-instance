---
title: Contabo got pwned. How bad is it? They'd like to know too
link: https://chalmovsky.com/posts/contabo
source: hnrss-org
published: 2026-12-18T14:10:45Z
updated: 2026-12-18T14:10:45Z
first_seen: 2026-12-18T19:39:56.170984405Z
authors:
- chalmovsky
content: extracted
html: 2026-12-18-contabo-got-pwned-how-bad-is-it-they-d-like-to-know-too.html
---

Contabo is a small indie hosting company from Munich, with only [450,000 servers](https://contabo.com/en/about-us/) on four continents. In 2022, a majority of it was [bought by KKR](https://www.kkr.com/content/dam/kkr/country-sites/de/press-release/20220608-pressemitteilung-kkr-erwirbt-mehrheitsbeteiligung-am-globalen-cloud-infrastruktur-und-hosting-anbieter-contabo.pdf), a small indie private equity firm with only hundreds of billions of dollars. So let's not be too hard on them.

This week I got an email from the Contabo Security & Incident Response Team. Two of my servers "belong to a group with an elevated risk profile." Somebody broke into Contabo in November, and about my servers they write:

> We cannot rule out that the unauthorized party was able to access them. Based on our investigation so far, we have no evidence that that data was altered, copied, or deleted.

Let me translate this from Incident Response into English: we have no fucking clue, we are totally clueless about what the fuck happened.

And look at the dates. They noticed the break-in on 14 November. They told me that my servers might be affected on 17 December. THIRTY-THREE DAYS. ARE YOU CRAZY? Somebody may have been walking around in my servers, and you let me know in time for Christmas?

The same email says: "Attacks on hosting infrastructure are becoming faster and more automated, so we did not limit ourselves to a formal investigation, but immediately took action."

Immediately! The nerve to write this...

## Kind regards

The first email came on 17 November and it's about a "potential security incident," and then the second sentence says "we have detected an unauthorized access to our systems." So what's potential about it?

Some of the highlights: "external incident response specialists," "enable multi-factor authentication," and "always change default passwords."

It says that "Contabo operations continue as usual." Remember this sentence, we'll need it in a minute.

And near the end:

> We kindly ask for your understanding as we currently may not be able to answer individual inquiries regarding this situation.

There's a difference between being professional and appearing professional. Most companies manage at least the latter. Contabo is dogshit at both.

## \[Resolved\] or is it?

The break-in lasted from 13 November 15:29 to 14 November 11:28.

Contabo promised daily updates on the [incident page](https://help.contabo.com/en/support/solutions/articles/103000426255-potential-security-incident-of-14-november-2026). Three of those say: "There are no new findings to report at this stage."

On 20 November they emailed the customers whose servers were at higher risk, and everybody else was told: "If you did not receive any email: we have no indication that your server is affected." They hadn't emailed me about my servers.

On 26 November they announced that the forensic investigation was complete, and put the updates "on hold."

Three weeks later I got another email:

> Through this work, we identified an additional access path that the unauthorized party may have used.

What path? Open since when? Could somebody read my disks from the outside, without ever logging in? They don't say. The public incident page doesn't mention an additional path at all. It says that some more customers "were directly contacted by email." And the title of that page, today, still has this word in it: **\[Resolved\]**.

## But there's more!

While checking the servers I noticed that my Contabo Object Storage is dead.

My key worked on 13 November at 02:31 UTC. The next night: `InvalidAccessKeyId`. The breach started in between. Coincidence? Did they kill the key? I don't know. Did somebody else? Who the fuck knows? Nobody told me anything. Contabo operations continue as usual.

My app's backups went to the same storage, so they're also fucked. Thirty-five nights in a row. (It wasn't anything of high importance.)

Now behold the new and improved and wonderful control panel. Storage status: "Ready." Click on it and this ugly red banner shows up:

> We were unable to perform the request (403). Please retry or contact the support.

Software is solved.

And under this error a little drawing of an empty box:

> No buckets in your storage yet. Create your first bucket to start storing objects.

MY FIRST BUCKET... I HAD SIX, YOU MORONS!!! Where are they?! Are they gone? Is the panel just broken?

I generated a new secret. Also dead. Then I tried a key I made up, all zeros, and it got a *different* error than my real one.

Fun, eh?

## Introducing ContaBro

"Please retry or contact the support." Okay. Let's contact the support.

Nothing delights me more than having to talk to a chatbot before I can open a ticket, when I already know the bot will not help me. Its name is ContaBro. Let that sink in. Somebody got paid for this, and then probably presented it at some shitty all-hands: "We're thrilled to announce that ContaBro has reduced our average handling time by 80%!"

After an awful back and forth, ContaBro shows me a form with checkboxes and promises to create a ticket after that. I tick the services that are broken. There is one more checkbox, which says "I changed my mind, don't create a ticket." I leave that one empty. DUH!

ContaBro: okay, I won't create a ticket.

At this moment I'm already fuming.

I try opening a new chat and paste a complete report: timestamps, error codes, a request ID, and three questions about the state of my services.

ContaBro:

> There's no need to open a separate ticket for this, because it can't be answered individually right now.

WHAAAT, YOU ABSOLUTE SACK OF SHIT, YOU MORON, YOU FUCKER, you useless cunt.

I write:

> CREATE TICKET U MORON

ContaBro:

> I get why you're angry, but we're not creating a separate ticket for this right now.

In other words: "go fuck yourself."

It says my problem is a known incident and sends me to the [status page](https://contabo-status.com/). The known incident is from 7 December and it's about "slower response times and occasional request timeouts." My key stopped working three weeks before that.

A funny thing is that I very much like AI. I use it every day. Claude went through both servers and found the dead storage in less time than it took ContaBro to not create a ticket. This technology is a miracle, and these idiots are giving it a bad name. Contabo is definitely not the only company guilty of this, but let's focus.

I bet they use bots to talk to each other on the company chat too. ContaBro tells ContaBoss that everything is resolved, ContaBoss replies with a thumbs up, and the world keeps turning.

## We are obsessed with security and other horseshit

Straight from [Contabo's own website](https://contabo.com/en/about-us/):

"We are obsessed with security."

"Each Data Center is equipped with CCTV and physical access control. This way we can prevent unauthorized access to any server."

"We are insisting on using 2 Factor Authentication." And the email I got this week, after the breach, says that "in the coming weeks" they "will share more about additional measures to protect your account, including two-factor authentication." So they insist on it, and they'll get back to me about it.

"Every customer deserves a Premium Support Experience."

And from the [home page](https://contabo.com/en/): "Rapid Response: Immediate assistance is our standard for your concerns."

## Individual inquiries

Everybody gets breached, and I can forgive that. In fact, I was ready to just wave my hand and move on, fortify the servers a bit more, rotate the keys. But I can't get over this much BULLSHIT that I'm PAYING for: being treated like an idiot, being told "resolved," then "actually, maybe you too," then nothing.

I have four questions for you, Contabo:

1. Was somebody in my servers, yes or no? If you don't know, write "we don't know."
2. What was the additional access path, and how long was it open?
3. Who killed my storage key, and why did nobody tell me?
4. Where the fuck are my buckets?

And to whoever broke in: you spent almost twenty hours inside Contabo's systems, so by now you probably know them better than Contabo does. Could you please tell me where my buckets are?

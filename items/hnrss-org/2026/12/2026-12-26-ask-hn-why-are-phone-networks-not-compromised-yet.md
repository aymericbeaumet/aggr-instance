---
title: 'Ask HN: Why are phone networks not compromised yet?'
link: https://news.ycombinator.com/item?id=51061126
source: hnrss-org
published: 2026-12-26T14:04:54Z
updated: 2026-12-26T14:04:54Z
first_seen: 2026-12-26T20:03:25.409888038Z
authors:
- ilumanty
summary: 'Excuse the naive question, but since everyone and their mum are apparently getting hacked these days, how are traditional phone networks still safe / how haven''t we heard of any major incidents yet? Comments URL: https://news.ycombinator.com/item?id=51061126 Points: 130 # Comments: 121'
content: extracted
html: 2026-12-26-ask-hn-why-are-phone-networks-not-compromised-yet.html
---

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

It’s probably the state keeping out the other attackers

![](https://news.ycombinator.com/s.gif)

cousinbryce, just fyi your comment isn't hard to understand. I'm not sure why all four (as of this writing) of the replies misunderstood it, but know the problem is not on your side.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Maybe I misinterpreted but I don't think the parent comment was suggesting the state hasn't compromised the phone networks, merely that they are also keeping other attackers out to keep access for themselves.

![](https://news.ycombinator.com/s.gif)

Are you missing a /s or are they really people that still completely missed the lessons learned from the last 3 decades?

![](https://news.ycombinator.com/s.gif)

My interpretation of what they said is that the state actors are keeping out the OTHER attackers, because they want to be the only attackers with access to the data

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Agreed. I would trust Signal a lot more if the government had backdoor access, since that would mean they can protect us from other attackers getting access.

![](https://news.ycombinator.com/s.gif)

They already are. Surveillance firms like Intellexa (and figures like Tal Dilian) have been actively exploiting SS7 and Diameter vulnerabilities to track targets for years. All it takes to tap into the global SS7/Diameter network is a single point of entry via the backbone of a telecom operator with international roaming agreements, either by compromising one or simply leasing access. Once inside, you only need a single identifier (a phone number or an IMEI) to query the network; that single piece of data is enough to resolve the other and pull a target's real-time location and other cellular metadata.

Because these signaling messages route globally across roaming interconnects without geographic checks, an actor sitting, say, in the US can run continuous surveillance operations in Spain or Italy, or anywhere else, without ever setting foot in the country, chaining signaling access with other protocols to extract massive amounts of intelligence.

[https://citizenlab.ca/research/uncovering-global-telecom-exp...](https://citizenlab.ca/research/uncovering-global-telecom-exploitation-by-covert-surveillance-actors/) (2026)

[https://www.bastionzero.com/blog/ss7-diameter-attacks-teleco...](https://www.bastionzero.com/blog/ss7-diameter-attacks-telecom-signaling-flaws-expose-phones) (2026)

[https://www.p1sec.com/blog/location-tracking-attacks-how-adv...](https://www.p1sec.com/blog/location-tracking-attacks-how-adversaries-exploit-mobile-networks-to-follow-you) (2025)

And when you add local-area surveillance tools like IMSI catchers or Stingrays (which are far more commonly employed than most people think) that rely on unencrypted pre-5G standards, all of this makes it clear that the current state of cellular communications still has a long way to go.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

But in the SS7 model, being able to do those things is basically intended. They're part of the designed API surface, not the vulnerability surface.

What the OP is imagining, I think, is "compromising the phone network" more in the sense of debilitating it / holding it hostage (as with all the other recent cyberattacks), rather than in the sense of pulling data from it.

![](https://news.ycombinator.com/s.gif)

It is really shocking how much of a disaster SS7 is. All of telecom held together with bubblegum and duct tape. Good though, we don’t fix anything until it really breaks, so I encourage outright system abuse.

![](https://news.ycombinator.com/s.gif)

I think of there being two levels of compromise. One being compromised to allow eavesdropping, which has been the situation for a long, long time. Then there’s compromised at a level that would allow phone networks to be *shut down*, as has happened to portions of some electrical grids. It’s probably more valuable at the moment to eavesdrop on the system than shut it down. But countries have to prepare for attacks that would shut down their electrical and communications systems. And maybe just about everything else, to a first approximation. I think the attack that turned up the temperature in French supermarket freezers and destroyed millions of dollars in food was a *small* sample of what’s to come.

![](https://news.ycombinator.com/s.gif)

I'm thinking of a third option. Spambots. Every ISP-provided wifi point I've ever had eventually gets rooted and uses up all the bandwidth doing god knows what. But yet I've never heard of a decade-old phone ever getting used that way. And there has to be millions of unpatched/unsupported phones connected 24/7 to the internet. Why do we never hear about those?

![](https://news.ycombinator.com/s.gif)

\> I think of there being two levels of compromise.

I'd extend that to five types of phone network compromise:

1\. Obtaining free calls or service. While free personal calls is of little value these days, it was the OG compromise back when long distance and international calls were very expensive, though it still exists at carrier scale as toll fraud / IRSF. Phone phreaking had been happening for quite a while but rose to public awareness with in-band hacks like tone-generating 'blue boxes' which could be made from Radio Shack parts.

While the upgrade to digital out-of-band signaling like SS7 in the 80s was designed to end such hacks, some elite phone hackers were still able to compromise the systems, though it was much more difficult. I knew a guy in the early 90s who was in an underground group that went by the name "SS7 User's Group" :-). And SS7 is still being exploited today, except more by nation-states and criminal groups bribing shady telecom operators to use their carrier-level identifier than underground hobbyists.

*"In December 2024, U.S. senator Ron Wyden released information showing that the United States Department of Homeland Security believes China, Russia, Iran, and Israel are the primary countries exploiting SS7 for espionage."* [https://en.wikipedia.org/wiki/Signalling_System_No._7](https://en.wikipedia.org/wiki/Signalling_System_No._7)

2\. Denial of service such as shutting down an exchange or just certain numbers.

3\. Eavesdropping not just on calls or texts but also getting metadata like numbers called and location.

4\. Hijacking a number to compromise 2FA.

5\. Inserting bulk spam calls.

![](https://news.ycombinator.com/s.gif)

Isn't OP talking about cybercriminality rather than state surveillance?

![](https://news.ycombinator.com/s.gif)

State actors are keeping the systems up for surveillance, inside and outside the so-called owners of the networks.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

huawei's widespread usage in Europe is one of the reasons the USA has dragged its feet a bit on NATO communications interoperability. certain european comm systems are presumed compromised by the US IC, precisely because of Huawei

![](https://news.ycombinator.com/s.gif)

exactly. infrastructure for communication have soooo many backdoors that they are well past being compromised. i bet state actors discuss optimizations to using the backdoors instead.

![](https://news.ycombinator.com/s.gif)

They are under significant attack from both state and private actors (source: our account manager at a top-level network in the UK).

Most have invested extensively in security hardening in the last 12-18.

Also, as significant public infrastructure they get a lot of government cyber support (at least in the UK)

![](https://news.ycombinator.com/s.gif)

Same in other EU countries, almost every country has a cyber security assistance desk at governmental level.

![](https://news.ycombinator.com/s.gif)

12 to 18 what?

![](https://news.ycombinator.com/s.gif)

Years, obviously. By 2018 they were hardened enough so they stopped.

![](https://news.ycombinator.com/s.gif)

Easily years, if you consider 3G->4G->5G progression

![](https://news.ycombinator.com/s.gif)

Hah sorry corporate lingo crept in; months

![](https://news.ycombinator.com/s.gif)

Minutes.

![](https://news.ycombinator.com/s.gif)

Seconds.

![](https://news.ycombinator.com/s.gif)

Months probably

![](https://news.ycombinator.com/s.gif)

I am always amused at the idea the UK government has any sort of cyber defence, given the salary they offer is only as good as a middle to low paid solicitor.

![](https://news.ycombinator.com/s.gif)

UK is atypically competent in this regard despite any apparent structural deficits. Much of effective cyber defense is about discipline and diligence, neither of which requires unreasonable amounts of money.

It doesn't require paying outrageous sums to "super hackers" or some such. Also, many people that work in this space are in it for the love of the game.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I'm amused at the idea that paying more automatically produces a better result.

![](https://news.ycombinator.com/s.gif)

Naturally, if you want the best result, you have to pay the most.

![](https://news.ycombinator.com/s.gif)

This is why I always buy Oracle everything.

![](https://news.ycombinator.com/s.gif)

That isn’t what the OP said at all.

Crap pay attracts uninteresting employees.

There might also be good employees willing to work for that pay for various reasons.

Good luck replacing them, though.

My employer is a case study.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Shall we play a game?

![](https://news.ycombinator.com/s.gif)

Maybe. Depends on the game :)

I don't know the reference, unfortunately :-/ (it appears to be an iconic line from a 1983 techno-thriller, but I haven't seen it)

![](https://news.ycombinator.com/s.gif)

Because they are not secure, there is nothing to compromise.

There have been a tons of incidents with numbers being hijacked

![](https://news.ycombinator.com/s.gif)

Let's be clear though, "everyone and their mum" are getting hacked via misconfigurations or vulnerabilities within IT environments (incl web apps). Critical National Infrastructure (CNI) isn't the same and is generally within Operational Technology (OT) environments, most of which isn't internet-facing. The hacks we're seeing are against internet-facing infrastructure, mostly web apps. The criminals running these AI tools are fairly unsophisticated, running tools which upskill them. Yes, already skilled attackers are getting a greater uplift, but they're not the ones pointing ARTEX, prompting "get root on X".

As someone pointed out, state actors have a long history of compromising CNI, including Telcos. Read up on Salt Typhoon.

![](https://news.ycombinator.com/s.gif)

The telcos that I am familiar with have all had industrial grade security teams for decades, on top of that they run a lot of their infra separate from the internet, which makes it a lot harder to compromise them. Out of band signalling also helps, the days that you could 'privilege escalate' with a whistle are mostly behind us.

That said: nation state adversaries have been hacking telcos for years, sometimes undetected. Belgacom for instance ([https://en.wikipedia.org/wiki/Operation_Socialist](https://en.wikipedia.org/wiki/Operation_Socialist) by the British) and there are many other such attacks and attempted attacks, for instance, here is one that happened in Germany: [https://www.tuev-nord.de/en/knowledge/explore/deutsche-telek...](https://www.tuev-nord.de/en/knowledge/explore/deutsche-telekom-cyber-attacks/)

I am far more worried about energy infra than telco infra, energy companies are not traditionally very security minded.

![](https://news.ycombinator.com/s.gif)

Targeting business leaders or politicians would probably yield juicy stuff, but for most people it would be super boring vs their other digital communications. I presume even though voice to text is easy now, it would take a lot more compute to do something with it, outside those high value targets.

![](https://news.ycombinator.com/s.gif)

Why are “government employees” told to physically remove the sim in the phone and get in big trouble for not doing so? phone off is not enough. There have been major incidents

![](https://news.ycombinator.com/s.gif)

Where is this happening? No one has been allowed to bring a phone into sensitive government facilities in many countries for decades. Whether or not it has a SIM is irrelevant.

These facilities all provide designated quarantine areas with lockers for all electronics.

![](https://news.ycombinator.com/s.gif)

That hasn't been the case for 20 years. You leave your whole phone in a locker, along with every other bit of electronics.

![](https://news.ycombinator.com/s.gif)

Because it is ~ trivial to get your phone's location otherwise.

SS7 (which is one of the protocol stacks that networks use to exchange information) basically doesn't have any auth.

If somebody hacks, let's say, a Vietnamese operator that could take you when you're roaming in Vietnam, they can have that operator just ask your network for your details, as if you were in Vietnam and trying to roam, and your network will just happily send them over. There is no requirement for them to show that your SIM is physically located in Vietnam.

Turning off the phone would work just as well, but then you wouldn't be able to use it (securely, over WiFi and a VPN that makes you appear as if you were still in your home country).

![](https://news.ycombinator.com/s.gif)

Supposedly phone off doesn’t help against the vulnerability.

![](https://news.ycombinator.com/s.gif)

In part that is because the phones themselves aren't trusted. When batteries were removable 'battery out' was the rule for confidential conversations beyond a certain level.

![](https://news.ycombinator.com/s.gif)

I imagine nowadays that entry to confidential meetings is predicated on leaving your phone in a bucket stored far away from the room.

I remember reading something quite a while ago (this was really before the AI boom, IIRC) wherein you could train a phone to approximate what keys were being pressed on the keyboard, just from the microphone input. Quite scary.

Microphones are slightly unsettling in general: I'm aware that they essentially create a one-way communication medium, which has (IIRC) been exploited by TV advertisers in the past to collect more data...

![](https://news.ycombinator.com/s.gif)

And: *everything* is a microphone. You can basically get audio readings from any piece of electronics even if there is no 'actual' (as in meant to be) microphone in the circuit. A coil, a capacitor, a speaker, an accelerometer, all of these can serve to some degree (and sometimes a very high degree) as microphones.

To the point that making something that isn't accidentally also a microphone can be quite hard. And now with mems microphones can be so small you might not even recognize one as such.

[https://en.wikipedia.org/wiki/Microphonics](https://en.wikipedia.org/wiki/Microphonics)

[https://www.digikey.nl/nl/ptm/c/cui-inc/mems-microphones](https://www.digikey.nl/nl/ptm/c/cui-inc/mems-microphones)

Then there are windows and other shiny surfaces that you can bounce lasers off to get audio readings and all kinds of other tricks. Obligatory mention of 'The Thing'...

![](https://news.ycombinator.com/s.gif)

From 12 years ago, [https://news.mit.edu/2014/algorithm-recovers-speech-from-vib...](https://news.mit.edu/2014/algorithm-recovers-speech-from-vibrations-0804)

\> Extracting audio from visual information

\> Algorithm recovers speech from the vibrations of a potato-chip bag filmed through soundproof glass.

\> Researchers at MIT, Microsoft, and Adobe have developed an algorithm that can reconstruct an audio signal by analyzing minute vibrations of objects depicted in video. In one set of experiments, they were able to recover intelligible speech from the vibrations of a potato-chip bag photographed from 15 feet away through soundproof glass.

\> In other experiments, they extracted useful audio signals from videos of aluminum foil, the surface of a glass of water, and even the leaves of a potted plant.

![](https://news.ycombinator.com/s.gif)

\> In other experiments, they extracted useful audio signals from videos of aluminum foil, the surface of a glass of water, and even the leaves of a potted plant.

Not gonna happen with a typical smartphone camera in a random situation though (as opposed to carefully prepared setup in perfect conditions with high speed professional cameras), for multiple reasons.

![](https://news.ycombinator.com/s.gif)

Yes, the article mentions:

\> In other experiments, however, they used an ordinary digital camera. Because of a quirk in the design of most cameras’ sensors, the researchers were able to infer information about high-frequency vibrations even from video recorded at a standard 60 frames per second. While this audio reconstruction wasn’t as faithful as that with the high-speed camera, it may still be good enough to identify the gender of a speaker in a room; the number of speakers; and even, given accurate enough information about the acoustic properties of speakers’ voices, their identities.

![](https://news.ycombinator.com/s.gif)

FWIW, government security services are much more concerned with the camera than the microphone. This is why you are often required to immediately tape your camera even if the camera is never leaving the insecure entry annex.

![](https://news.ycombinator.com/s.gif)

how do we do this in the age of eSIMs?

![](https://news.ycombinator.com/s.gif)

I don’t know if this is the complete equivalent: on iOS, go to Settings->Cellular (or Mobile Data->SIMS->choose the SIM->Turn On This Line toggle.

![](https://news.ycombinator.com/s.gif)

\> how do we do this in the age of eSIMs?

That’s the neat part! You don’t!

![](https://news.ycombinator.com/s.gif)

What is your definition of hacked?

![](https://news.ycombinator.com/s.gif)

Came to say the same... I get spam calls and messages all day long, IMO, phone networks have been "hacked" for as long as they've been around... robo-dialers being one of the earlier examples.

If you limit the conversation to actual infrastructure hacking, then state-level organizations have been successful for decades as well.

![](https://news.ycombinator.com/s.gif)

But spam is not hacking, it's a billing problem on the MNO side, or rather, the lack of one - if the money is right there is nothing to fix.

![](https://news.ycombinator.com/s.gif)

As the recipient of the spam, it's "hacked" to me... that the system was trivially easy to abuse matters not to me as a consumer.

![](https://news.ycombinator.com/s.gif)

btw, the biggest mistake is to use MFA under SMS

![](https://news.ycombinator.com/s.gif)

I think it's a reasonable security/convenience tradeoff. It's worse in theory than in practice.

![](https://news.ycombinator.com/s.gif)

Agree. It's not particularly robust to state funded adversaries and professional hackers but it's great for the 90%. I can't login to my mum's bank even if I know she uses favoriteSon1991 for her password everywhere.

Additionally, when she gets a new phone and inadvertently tosses her hardware backed passkeys and intentionally-hard-to-migrate Google Authenticator TOTP tokens (admittedly they made it easier to migrate but mum doesn't think to take 6 QR code pics to transfer them before tossing the phone), her logins still work. I didn't put too much thought into until recently.

I spent 90 mins helping grandma get back into her accounts after she traded in her iPhone and iPad and consequently lost access to all her passkeys. Of course these are the same passkeys protecting email which is needed to reset and enroll other factors. Luckily her Gmail was still logged in on an old Chromebook and enough perseverance with password reset flows eventually got Yahoo, Google, and iCloud working with SMS resets and the logged in Gmail.

A week later I'm upgrading the NIC in my mum's desktop and it's not detected. I upgrade the UEFI hoping that fixes it and it ends up wiping the TPM--bye bye passkeys again. Luckily she had other devices enrolled. Later I learned Intel BE200 chip just straight up doesn't work on most modern AMD systems--apparently some hardware incompatibility no one's nailed down the cause of.

On the other hand, mum was happy when I setup Lastpass "password less login" so she could login using TPM backed passkey protected by Windows Hello using same PIN as her PC login. Then again, free tier Lastpass didn't seem to allow multiple hardware backed passkeys for passwordless login (desktop, laptop, phone)

Either way, hardware backed MFA in the real world for lesser technical users looks a lot different than "imprenetrable cryptography"

![](https://news.ycombinator.com/s.gif)

Excellent personal example of the critical weakness of passkeys in ordinary life. I tell my family members to stay away from them.

![](https://news.ycombinator.com/s.gif)

Definitely. There is always a trade off, and this may be different for different people, and for different threat scenarios.

![](https://news.ycombinator.com/s.gif)

Hasn’t sim-jacking been a thing of the past for the better part of a decade now?

![](https://news.ycombinator.com/s.gif)

I've really struggled to e.g. find brokerages or banks of serious repute that let you turn off SMS. E.g., vanguard let's you kinda do it, but still has SMS escape hatches even if you have two YubiKeys.

![](https://news.ycombinator.com/s.gif)

MFA isn't terrible for most people for most services. At least it's a second factor.

Account recovery over SMS is a terrible idea though.

![](https://news.ycombinator.com/s.gif)

You're not wrong, but if your retirement account suddenly requires your phone number "for security reasons" and then later chooses to let you bypass your password with an SMS flow, how do you fight against that institutionalized stupidity in the first place?

![](https://news.ycombinator.com/s.gif)

They absolutely are?

![](https://news.ycombinator.com/s.gif)

Kevin Mitnick was redirecting the phone calls going to the FBI Agent investigating him , while he was hacking the planet from his completely free and nearly untraceable cellphone with a dial in modem. The book, The Cyberthief and the Samurai, is a great read.

![](https://news.ycombinator.com/s.gif)

phone networks have been compromised since almost the beginning

![](https://news.ycombinator.com/s.gif)

What makes you think they aren't?

![](https://news.ycombinator.com/s.gif)

I have not read this in detail, but Signalling System 7 is a core question for voice calls and SMS.

"SS7 has been shown to have several security vulnerabilities, allowing location tracking of callers, interception of voice data, intercept two-factor authentication keys, and possibly the delivery of spyware to phones."

[https://en.wikipedia.org/wiki/Signalling_System_No._7#Protoc...](https://en.wikipedia.org/wiki/Signalling_System_No._7#Protocol_security_vulnerabilities)

![](https://news.ycombinator.com/s.gif)

Do you mean the way I get spam calls after I check in on dad?

![](https://news.ycombinator.com/s.gif)

Why only ask about phone network.

Why not the internet as well?

![](https://news.ycombinator.com/s.gif)

Hacking an ISP, even a tier1 transit provider, gives you a lot less bank for the buck than hacking a phone provider.

On the internet, ~ everything is encrypted, and after the Snowden leaks, that even includes cross-datacenter traffic. This isn't true on the phone network, which largely operates on the "if you can connect, you are trusted by definition" principle, with most data being in cleartext except on the radio link.

The internet operates on security-by-impossibility (it should be impossible to hack you, no matter how hard they try), while phone networks largely operate on security-by-illegality (they can hack you, but you know who they are and can simply send the FBI after them if they try). That worked when the only people with access were a few large companies (or even just a few different branches of one large company). It works much less well now, with plenty of tiny operators, much more international traffic and access to these networks being much easier to get for bad actors.

![](https://news.ycombinator.com/s.gif)

\> everything is encrypted

Using certs verified using which means? ;)

![](https://news.ycombinator.com/s.gif)

TLS is pesky

![](https://news.ycombinator.com/s.gif)

They are.

![](https://news.ycombinator.com/s.gif)

They are. Zero security.

![](https://news.ycombinator.com/s.gif)

Maybe they are hacked.

![](https://news.ycombinator.com/s.gif)

What makes you think they are not? Are you expecting them to be shut down or debilitated for no good reason? If I compromised all the phone networks it would be a one time highest value hack of all time and I would save it for something massive.

![](https://news.ycombinator.com/s.gif)

By design they don't even need to be hacked because anyone can spoof anyone's number. And it has been done at global scale for decades.

There is absolutely zero expectation of trust, authentication or confidentiality in phone networks and it has been the case from day 1.

![](https://news.ycombinator.com/s.gif)

It's been many years since the time that, when I heard a phone ring, I could have reasonable confidence that picking up and answering would have positive expected value. What further compromise do you even have in mind?

![](https://news.ycombinator.com/s.gif)

Heh, good one. I wasn’t referring to robocalls though. To rephrase: “How haven’t we heard of wide-scale hacker-led wiretapping scandals yet” (as opposed to government actors)?

![](https://news.ycombinator.com/s.gif)

Stealing two factor authentication texts?

![](https://news.ycombinator.com/s.gif)

They’ve been compromised in every conceivable way long before AI made it easier. State actors have legal backdoors into every network, as well as numerous reports of the radio chips that connect to the network being totally broken for at least 20 years. I don’t know if that situation improved at all but I suspect not. Anyone going to China or Russia is told not to take your own phone as it’ll be immediately broken upon entry to the country.

At the criminal level, phone networks have data breaches all the time. TalkTalk in the UK is famous for a massive one in 2015, with a smaller one last year (2025).

Basically, AI isn’t needed at all.

![](https://news.ycombinator.com/s.gif)

When was it not? ;)

I am more surprised that the core internet infrastructure is holding so tight. DNS registrars, core BGP routers of major IXPs, DNSSEC not being bombarded with easy to find DoS vulns, etc etc.

![](https://news.ycombinator.com/s.gif)

LLMs have greatly reduced the level of effort for drive-by attacks motivated by revenge, pettiness, etc. Hacking telecom infra takes a fair level of sophistication and carries very heavy penalties if you succeed. Better for script kiddies to pop random startups than Ma Bell.

![](https://news.ycombinator.com/s.gif)

Spoiler: they are.

![](https://news.ycombinator.com/s.gif)

If they were hacked, who exactly would both have evidence of that fact and be both willing and able to disclose it?

![](https://news.ycombinator.com/s.gif)

I’d not use the words “not compromised” when random scammers overseas can make everyone’s phone ring all day with a completely fake source number attached, and this has been going on for like 10 years.

![](https://news.ycombinator.com/s.gif)

You only know of recent compromises because current crackers are loudmouths. State-backed hackers do what they have to and not even the telecom company will be none the wiser.

![](https://news.ycombinator.com/s.gif)

Phone networks are famous for "badge of honor" for any hacker. They are owned sidewards already.

SS7 and other services are not systems build with security in mind.

![](https://news.ycombinator.com/s.gif)

They are. But a burglar is not going to burn the bridge down he is using to get to your house.

![](https://news.ycombinator.com/s.gif)

Cybersecurity is also full of theatre these days, a lot of what’s broadcasted has more to do with stock price, regulatory capture, and politics

![](https://news.ycombinator.com/s.gif)

Osmocom, bb. IMSI ka-tching ! 2G downgrade ? And so many more...

![](https://news.ycombinator.com/s.gif)

I don't see how with local models being as, eh, serviceable as they appear to be every child and whoever isn't right now generating nudes of your daughter that he's in the same class with. Really, doesn't seem reasonable to me that everything isn't breaking -- it's obviously going to get hacked, even for lulz alone everyone can do it today. So easy wreck a country's infra, somewhere you don't live -- why not? I'm sure everyone is doing it, or soon enough will en masse drown us in it.

![](https://news.ycombinator.com/s.gif)

i would consider them compromised.

![](https://news.ycombinator.com/s.gif)

\>how are traditional phone networks still safe

They're not and they never were. There were always backdoors "for the good guys" (despite there being no such thing as a backdoor that only "the good guys" can use), and now "the bad guys" use those backdoors too.

![](https://news.ycombinator.com/s.gif)

Better question is, why haven’t the IRS and state tax authorities not been hacked six ways to Sunday by now? They must have the best security systems, ever

![](https://news.ycombinator.com/s.gif)

How cute.... bless your heart.

![](https://news.ycombinator.com/s.gif)

Who said they are not ?

![](https://news.ycombinator.com/s.gif)

They were never not compromised

![](https://news.ycombinator.com/s.gif)

I think the question is why the current hacking explosion hasn't compromised the phone system in particular (we know it's been compromised at times in the past but that's a different point).

As I understand it, the main AI hacking systems have involved agent loops exploiting already existing semi-holes in the computer systems - basically systems whose the developers only did half-assed security from the start (see earlier discussion "this is technical debt coming due"). So systems that have been systematically hardened, that haven't been built with Internet-level standards, are indeed less likely to be targeted.

That doesn't mean every infrastructure level thing is safe. As I understand it, small municipal water companies, *just in the last few years*, have installing Internet access to their operations - letting engineers work from home on weekends clearly is more important than everything learned about security previously /s.

![](https://news.ycombinator.com/s.gif)

Because these networks have security as a primary design goal - mostly to ensure there is no theft of service, or even worse, anonymous users. At the same time the only thing most "attackers" are interested in are new ways to enable spam and fraud, not so much attacking the network itself, which like "the internet" is just a way to get the job done. And yes there is the use/abuse of lawful interception interfaces and intelligence agencies doing the usual stuff, but that is rather low key and not a full on assault.

![](https://news.ycombinator.com/s.gif)

Wat.

![](https://news.ycombinator.com/s.gif)

I don't accept phone calls, period. Everyone who needs to get in touch with me have a better way of doing so. iOS has a nice feature for silencing callers: [https://support.apple.com/en-us/111106](https://support.apple.com/en-us/111106)

![](https://news.ycombinator.com/s.gif)

Do you make outgoing calls? Because a compromise would affect those too. That iOS feature you linked is just about silencing inbound calls from unknown numbers not in your contacts.

I used to ignore unknown numbers, but now that I'm managing a home renovation, I have to pickup calls since they might be random contractors.

![](https://news.ycombinator.com/s.gif)

Same unless I know the number. If it's a real or important call, they'll leave a voicemail. That iOS call screening feature is so good.

![](https://news.ycombinator.com/s.gif)

Said the man without older family and children.

![](https://news.ycombinator.com/s.gif)

My older family uses WhatsApp or FaceTime calling here in India because they want to see me. Even the one who were born in the 1940s. For quick check-ins, we just use the audio calls on same platforms. The young ones prefer text.

![](https://news.ycombinator.com/s.gif)

\> WhatsApp

Is this spam free? Thanks.

![](https://news.ycombinator.com/s.gif)

They have smartphones and use internet.

![](https://news.ycombinator.com/s.gif)

A related question: why aren't phone providers selling our conversations yet?

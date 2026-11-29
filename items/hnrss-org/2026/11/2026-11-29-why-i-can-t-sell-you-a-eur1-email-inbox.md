---
title: Why I can't sell you a €1 email inbox
link: https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/
source: hnrss-org
published: 2026-11-29T18:35:02Z
updated: 2026-11-29T18:35:02Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- amaccuish
content: extracted
html: 2026-11-29-why-i-can-t-sell-you-a-eur1-email-inbox.html
remote_preview:
  url: https://www.jannis.io/content/images/2026/11/mp-og-fd0dc740-3fbd-4b86-8659-3d0b258bb27c.png
---

For the past few days, I've been building something I was really excited about: email inboxes for [Magic Pages](https://www.magicpages.co/?ref=jannis.io) customers. Nothing fancy. Just an address at your own domain, an inbox you can open on your phone, with servers running in Europe, for €1 a month.

The idea came from something that has bugged me for a while. Ghost can send your newsletter from your own domain, but it can't receive email. For me, that's just how email works. Sending and receiving are two different things. But if you're a publisher and simply want to write, it's confusing. Your readers see `hello@yourdomain.com` on every newsletter. So why can't they respond there?

When customers ask us about it, we usually recommend [Proton](https://proton.me/?ref=jannis.io) or [mailbox.org](https://mailbox.org/?ref=jannis.io). But whenever I look at where those same customers actually end up running their email, it's mostly Google and Microsoft, with a bit of Zoho. For a company that has been about privacy-focused, European hosting since I started it in 2023, that always felt like a gap. Publishing your thoughts shouldn't require an IT degree. Or a Google account.

So in mid-November, we asked our customers. I put a small survey on the billing page of the Magic Pages customer portal, and 23 customers said they'd pay for an inbox, somewhere between €1 and €3 a month. The majority wanted to pay €1. Not a huge number. But I had never advertised the idea, so to me that read like "please build this".

So, I did. Right now it's sitting on a server at Hetzner in Falkenstein. It's working well. I can send emails. I can receive them. I have a way of provisioning inboxes for customers.

**But I can't sell it.** The reason is a European law. And while I support the idea of it, the implementation is far from the reality of the European tech landscape.

## Why small publishers need European email

But let's quickly take a look at why this matters so much to me. Because frankly, nobody gets rich from €1 inboxes. The customers that responded positively to the survey would have barely covered the infrastructure cost on our end.

But for me, Magic Pages is bigger than making everything profitable. We have a healthy subscription business that covers our salaries, infrastructure, and the time it takes to think about little things like these.

And where small publishers' email ends up matters to me. Both personally, and ideologically from the perspective of Magic Pages as a business. Some of our publishers write about local politics, privacy or press freedom. They write about sensitive topics, receive confidential information from their readers, or simply want to have conversations with their readers that are truly private.

Yet the majority of their inboxes sit with US companies, which are all subject to their dystopian "national security" laws.

There's a case from last year that pretty clearly shows why that's a problem. In May, [AP reported](https://apnews.com/article/icc-trump-sanctions-karim-khan-court-a4b4c02751ab84c09718b1b95cbd5db3?ref=jannis.io) that Microsoft cancelled the email address of the International Criminal Court's chief prosecutor after the US sanctioned him. He then moved to Proton Mail. Microsoft's president [later said](https://www.politico.eu/article/microsoft-did-not-cut-services-international-criminal-court-president-american-sanctions-trump-tech-icc-amazon-google?ref=jannis.io) they hadn't cut off the court itself, as if cancelling the email of the court's chief prosecutor wasn't bad enough.

A month later, Microsoft France's director of public and legal affairs told a French Senate inquiry, under oath, that he [could not guarantee](https://www.senat.fr/compte-rendu-commissions/20250609/ce_commande_publique.html?ref=jannis.io) French customer data would not be handed to US authorities.

So my plan was simple: an email inbox. No tracking. No AI reading your mail. No US dependency. And a price low enough that it's never the reason to stay with Google.

Under the hood, I set up an open-source mail server ([Stalwart](https://stalw.art/?ref=jannis.io)), with its own sending IP, webmail, IMAP and POP3, spam filtering and backups. Hetzner already hosts everything else Magic Pages runs, so there wasn't even a new subprocessor to add.

Yesterday I added a test domain and sent some stuff around. I also ran a test on [mail-tester.com](https://mail-tester.com/?ref=jannis.io) and it scored 10 out of 10. So...ready to launch for beta users, I thought.

Then I stumbled across some EU legislation, after doing some due diligence. Sigh...

## The EU treats your inbox like a phone network

[NIS2](https://digital-strategy.ec.europa.eu/en/policies/nis2-directive?ref=jannis.io) is the EU's cybersecurity directive. And it's a good thing. It lays out the process and framework to uphold cybersecurity in critical sectors across the Union. Most companies only fall under it once they have 50 employees or €10 million in turnover. And if there's one thing I can guarantee you it's that Magic Pages is nowhere near that.

But [Article 2(2)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng?ref=jannis.io) has a short list of exceptions that apply "regardless of their size". One of them is "*providers of publicly available electronic communications services*". Wait, what??

I did some digging and found the [European Electronic Communications Code](https://eur-lex.europa.eu/eli/dir/2018/1972/oj/eng?ref=jannis.io), which defines that term. And yes, it includes email.

It wasn't always that way though. In 2019, the Court of Justice of the EU [ruled](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62018CJ0193&ref=jannis.io) that Gmail was ***not*** an electronic communications service. The Code then changed the definition, and since December 2020 an email inbox has been in the same legal category as a physical phone network.

Austria, where Magic Pages is based, put the same rule into § 24 of its [NISG 2026](https://www.ris.bka.gv.at/GeltendeFassung.wxe?Abfrage=Bundesnormen&Gesetzesnummer=20013065&ref=jannis.io): providers of public communications services are so-called "important entities", "unabhängig von ihrer Größe" (regardless of their size). And according to the [FAQ of the Austrian Bundesamt für Cybersicherheit](https://www.bundesamt-cybersicherheit.gv.at/faq/massnahmen.html?ref=jannis.io), the whole company falls under the law.

Effectively that means that the first €1 inbox I sell would make all of Magic Pages subject to the NIS2 legislation, including the hosting for Ghost.

That alone isn't bad though. Making hosting providers aware of their obligations in terms of cybersecurity is a good thing, in my eyes. It's just that...nobody actually looked at the reality of the businesses that this would affect. Putting a managed hosting company at the same level as a phone network. Ooff...I don't know...

## The security documentation I'd happily do for Europe

But hey, honestly, I would have done it. I was prepared to submit the paperwork. After all, most of the documents were already written down in one form or another. We just had to bring it into the right format.

In my reading of the Austrian law (I've asked my chamber of commerce to double-check), being an "important entity" under current legislation would mean:

1. Registering with the Bundesamt für Cybersicherheit within three months of launch (an online form, easy).
2. Writing a risk analysis and a security policy, signed off by management (that's me, and we already have that – so also easy).
3. Reporting significant incidents with an early warning within 24 hours, a report within 72 hours and a final report within a month, and telling affected customers (we haven't had a "significant" cybersecurity incident, but all incidents on Magic Pages are handled transparently already).
4. Keeping a list of every system and supplier, testing backups and using multi-factor authentication everywhere (we do all of that).
5. Taking a cybersecurity course for managers, sending in a self-declaration within 12 months and reviewing everything once a year (this one would be new, but I am pretty sure my chamber of commerce would offer something).

Overall, I'd probably have spent about a day or so on the documentation. Nothing seems overly complicated and we have tested backup restoration, enforce MFA everywhere, and know who our suppliers are. The small parts we're missing are things that make sense to do, regardless of the legislation. I'd have happily sent the documents to Vienna and moved on to giving customers access to our mailboxes.

If you know me, I consider myself a European patriot. I believe in the EU as a project and advocate for closer integration. I've also defended the GDPR in online and offline debates for years, and I've even argued that a bit of bureaucracy can be a good thing, because it makes you write down what you'd otherwise just assume. Looking at the world right now, I want a Europe that takes the security of its infrastructure seriously. So, I wholeheartedly support what NIS2 is trying to do.

## Hey single market, where are you?

Until I got to [Article 26](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng?ref=jannis.io)...

Under NIS2, a business normally deals with the authority of the country it's established in. Easy peasy. Cloud providers, data centers and hosting companies like Magic Pages get exactly that.

However, telecom providers don't. Article 26(1)(a) says they "*shall be considered to fall under the jurisdiction of the Member State in which they provide their services*".

What the...

The [European Commission's FAQ](https://digital-strategy.ec.europa.eu/en/faqs/directive-measures-high-common-level-cybersecurity-across-union-nis2-directive-faqs?ref=jannis.io) confirms it, and Belgium's cybersecurity authority [spells it out](https://ccb.belgium.be/open-media/780/download?inline&ref=jannis.io) for foreign companies: you register in Belgium if you "provide electronic communication services or networks in Belgium".

Right now, Magic Pages doesn't do either. We provide managed hosting to customers in Belgium. But we don't provide electronic communication services or networks. So today, this rule doesn't touch us.

The Belgian [FAQ](https://ccb.belgium.be/open-media/780/download?inline&ref=jannis.io) even gives an example: a provider offering electronic communication services in Belgium, Luxembourg and Germany "*has to respect the NIS2 transposition laws of Belgium, Luxemburg and Germany*", and "*the strictest rules will have to be respected*". Honestly, I'd be fine with following the strictest rules. But that still means registering, updating details and reporting incidents in every single one of those countries.

Now take that from three countries to 25. That's how many EU countries Magic Pages has customers in right now. And if you remember, an email inbox would count as an "electronic communication service".

So offering a €1 email inbox would mean I would have to register 25 times, through 25 national portals, under 25 national versions of the same directive.

Not only that. Security incidents get reported to every country where customers are affected, and every new IP range we use has to be updated 25 times.

That's truly insane.

The big players won't even notice. Magenta in Austria and Telekom in Germany belong to the same group. That group has subsidiaries in several EU member states and well, each of them registers once. Google and Microsoft have legal departments for exactly this kind of thing.

The people this actually hits are small providers offering email across borders inside the single market – **the decentralised, European alternatives everyone in Brussels says they want right now.**

But instead, what we get is a few big corporations that can afford this process. And while Telekom, IONOS, and OVH are better than Microsoft and Google, I'd personally rather see small players on the market where a single incident cannot take down half a country.

## How do the others do it?

I was curious how the providers we usually recommend handle this, so I went looking. mailbox.org is run by a company in Berlin, and its own [terms of service](https://mailbox.org/de/agb/?ref=jannis.io) treat it as a telecom provider under German law. In January, they published a [blog post](https://mailbox.org/en/blog/nis-2-implementation-act-germany-obligations-business-continuity/?ref=jannis.io) explaining that "important and particularly important institutions are obliged to register" with Germany's BSI. It's written for their customers though, and ends with a pitch for their backup communication product. Whether mailbox.org itself is registered isn't mentioned.

Proton is Swiss and only names a [representative in Luxembourg](https://proton.me/legal/privacy?ref=jannis.io) for GDPR purposes. Its [trust center](https://proton.me/business/trust?ref=jannis.io) mentions NIS2 only as a framework that wants companies to use "providers with state-of-the-art security". So Proton talks about NIS2 as its customers' problem, not its own.

And you can't really check it either. Email providers don't even show up in Germany's telecom register, because they're [exempt from that notification](https://www.bundesnetzagentur.de/DE/Fachthemen/Telekommunikation/Unternehmenspflichten/Meldepflicht/start.html?ref=jannis.io) – which is a different law than NIS2. An Austrian consultancy [points out](https://nexus-governance.at/insights/nisg-2026-telekom-anbieter-betroffen?ref=jannis.io) the same trap here: "*Wer nicht im Register der Regulierungsbehörde steht, kann daher trotzdem vom NISG 2026 erfasst sein*". That translates to "*Not being in the regulator's register doesn't mean you're outside the NIS2 law*".

And none of the NIS2 authorities I looked at publish who has registered. Maybe they've quietly done it 25 times. Maybe nobody has asked them yet. I honestly don't know, and if anyone from mailbox.org or Proton reads this, I'd love to hear how you handle it.

So could I simply resell their inboxes under the Magic Pages name instead? Unfortunately not. As far as I understand Austrian telecom law, whoever sells the service to the customer in their own name counts as the provider. And that would still be me.

And why not just sell it to Austrian customers? Only a small portion of Magic Pages customers are based in Austria. And even if I wanted to, it would make the single market absurd. An Austrian company that has to register with a second national authority to sell a €1 inbox to a publisher in Bavaria, an hour's drive from where we are located? That's not what the single market was built for.

## So, who caused this mess?

My first guess was that the telecom lobby had pushed for this. It kinda fits the picture everybody tries to paint of the EU. A couple of lobbyists influencing laws.

But reality might even be worse. I went through the legislative history and looked for press coverage. Apart from law firms noting, very matter-of-factly, that telecom providers may need [multiple registrations](https://www.shoosmiths.com/perspectives/stories/articles/cyber-resilience-telecoms-under-pressure?ref=jannis.io) across Europe, I found nothing. And as far as the public record goes, nobody actively decided it on purpose. It just...happened.

In December 2020, the Commission's [first draft of NIS2](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52020PC0823&ref=jannis.io) put *every* company under every country where it provides services. Only cloud providers, data centres, DNS providers and content delivery networks got to answer to their home country. The Commission even explained why: "*to ensure that such entities do not face a multitude of different legal requirements, as they provide services across borders to a particularly high extent*".

![](https://static.klipy.com/ii/84b4c0b02782dda9051003f9e36484ec/4a/e9/KyxKSnCN.gif)

Well...that sentence describes an email provider perfectly. Email crosses borders with almost every message, and an inbox is about as cloud-based as a service gets. Still, email providers sat in the very same annex as cloud and data centres, and they weren't on that list.

A year later, the member states in the Council [flipped the default](https://data.consilium.europa.eu/doc/document/ST-14337-2021-INIT/en/pdf?ref=jannis.io), because they had "*expressed concerns with the consequences of having a differentiated jurisdiction for entities in the ICT sector*". Energy, banks, hospitals and transport all moved to the country of establishment. Telecom providers were left where they were, and in the final negotiations in 2022 that leftover was written into Article 26(1)(a) as an explicit exception.

I couldn't find a single document or statement explaining why. My guess is that national telecom regulators had regulated their operators country by country for decades and nobody wanted to take that away from them, but nobody wrote that reasoning down anywhere.

What I did find is someone who saw the problem coming. In March 2021, the industry association DIGITALEUROPE [asked](https://cdn.digitaleurope.org/uploads/2021/03/DIGITALEUROPE-position-on-NIS2-Directive.pdf?ref=jannis.io) for electronic communications services to be supervised by the country of their main establishment. They pointed to "*the expanded scope of interpersonal communications services under the EECC, many of which are inherently cloud-based and cross-border in nature*". Yup. That also describes email.

To be fair, DIGITALEUROPE's members include Google, Microsoft and Meta, so they weren't exactly speaking for companies like Magic Pages. Still, the only lobbying I could find on this rule argued for the fix that makes sense. Nobody seems to have argued *for* the 25 registrations. As I wrote above: they just happened 🤷

And nobody is fixing it now, either. In January 2026, the Commission proposed [targeted amendments to NIS2](https://data.consilium.europa.eu/doc/document/ST-5627-2026-INIT/en/pdf?ref=jannis.io) to "simplify" the directive. Micro and small DNS providers would be taken out of scope. Good for them, honestly! Small email providers would not be taken out though. The rewritten Article 26 repeats the telecom exception once more. A separate proposal would create a single EU entry point for incident reports, which would help with reporting. That is a great and necessary change. But registering would still happen 25 times.

## "Nobody's going to enforce this against a tiny Austrian company"

Maybe. Probably, even. But Austria's law allows fines of up to €7 million or 1.4% of turnover for important entities, and since Magic Pages is a sole proprietorship, any fine is my private liability. Even if Magic Pages was a limited liability corporation (GmbH), I'd argue that knowing about the law and ignoring it would make me personally liable as managing director.

So, I'm not going to build a service on the hope that I'm too small to be noticed in 24 other countries.

So what happens now? Honestly, I don't know yet. The server keeps running, but nobody gets an inbox for now. I've asked my chamber of commerce whether my reading of the law is correct, and I'll update this post once they get back to me.

There's an old joke that America innovates, China copies and Europe regulates. These days it often comes with a punchline about the most famous thing Europe has shipped in years being a [bottle cap](https://eur-lex.europa.eu/eli/dir/2019/904/oj/eng?ref=jannis.io) you can't take off. I've argued against that joke more times than I can count.

And yet, this time I don't have a good answer. I built a sovereign European inbox in a few days but cannot sell it without 25 national registrations.

As long as Europe keeps doing this to its own alternatives, I am afraid the bottle cap – as smart as it is – is what the rest of the world will remember us for.

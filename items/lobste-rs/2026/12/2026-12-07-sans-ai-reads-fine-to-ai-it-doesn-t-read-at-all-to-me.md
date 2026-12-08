---
title: Sans AI reads fine to AI. It doesn't read at all to me
link: https://xogium.me/sans-ai-reads-fine-to-ai
source: lobste-rs
published: 2026-12-07T13:32:28Z
updated: 2026-12-07T13:32:28Z
first_seen: 2026-12-08T07:33:43.175335559Z
authors:
- xogium.me via ettolrach
labels:
- a11y
summary: Comments
content: extracted
html: 2026-12-07-sans-ai-reads-fine-to-ai-it-doesn-t-read-at-all-to-me.html
remote_preview:
  url: https://xogium.me/img/avatars/t.png
---

Here we go again. Another font that promises to stop AI from reading your writing, and once again, the only reader it actually stops is the one using a screen reader. One of the first in this wave, Ghost Font, was an anti-AI font made with AI, and AI people laughed it off the internet. This one is harder to laugh off, because it comes from a university: RMIT, in Melbourne. People will trust it, use it, and never find out what it does to blind readers. So here's what it does.

### What Sans AI is

[Sans AI](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai) is a font plus a Chrome extension from RMIT's School of Media and Communication. You highlight your text, obscure it, and publish it with the Sans AI web font. A PDF converter does the same for screenplays and manuscripts. Under the hood, every character is swapped for a random code that only that document's copy of the font can draw correctly. On screen it looks normal. Underneath, the text is gone.

“Underneath” is exactly where my screen reader lives.

### What I tested

I took the sample PDF published with PC Gamer's coverage of the font ([the file](https://cdn.mos.cms.futurecdn.net/D4JCHmy6T7YC7rpLYfYctL/Untitled%20document%20\(4\)%20-%20Sans%20AI.pdf)): one page, nine short paragraphs of plain English. Then I tried to read it.

- Preview, with VoiceOver: “content is empty”.
- Quick Look, with VoiceOver: “content is empty”.
- Chrome, with VoiceOver: nothing at all. Not a scrambled word, not a single symbol. Just VoiceOver's sounds telling me I was moving through a document that, as far as I could tell, contained nothing.
- VoiceOver's local image recognition (new in macOS 27): a three-sentence description of the page, written by an AI. Something like: a block of monospaced text about a font plugin called Sans AI, made by RMIT researchers, with a test where a chatbot failed to read it. That's not the article. That's a summary of it. And it was different every time I scanned. Sometimes the chatbot test was in it, sometimes not. The version I just quoted was a lucky one.

Then I gave the same PDF to Claude, an AI model, and asked it to read it. Plain text extraction gave it nothing, same as VoiceOver. So it looked at the rendered page as an image instead, and read every word of all nine paragraphs, in seconds.

So here's the scoreboard. A sighted reader gets the article. The AI gets the article, word for word. I get “content is empty”, silence, or a different AI-written summary each time I ask.

A font built to keep AI away from text ended up making AI the only way a blind reader can get anywhere near that text. Even then, I only get a paraphrase.

### This isn't a matter of opinion. It fails WCAG by definition.

The [Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG22/) define text as a “sequence of characters that can be programmatically determined, where the sequence is expressing something in human language”. Programmatically determined means software, including assistive technology, can pull it out and present it in another form: speech, braille, magnification, translation.

Sans AI breaks that on purpose. That's the entire mechanism. So under WCAG's own definitions, a document run through Sans AI no longer contains text. It contains pictures of letters with no text alternative. That fails:

- 1.1.1 Non-text Content (Level A): non-text content needs a text alternative. There is none.
- 1.4.5 Images of Text (Level AA): if the technology can present real text, real text must be used. It could. It was deliberately replaced.

### RMIT's own rules say this shouldn't exist

RMIT's [accessibility page](https://rmit.edu.au/utilities/accessibility) says the university is committed to WCAG 2.2 Level AA for its web content and digital systems. It talks about being “Inclusive by design. Everyone. Everywhere. All the time.”

RMIT's [Digital Accessibility Procedure](https://policies.rmit.edu.au/document/feedback/comments.php?id=952) goes further. It covers content RMIT may be legally responsible for under the Disability Discrimination Act 1992, explicitly including PDFs. It says PDFs should be tagged, with a logical structure, following WCAG's PDF techniques. It ties all of this to RMIT's anti-discrimination obligations under the DDA and the Disability Standards for Education 2005. And it says the Accessibility Working Group must consult people with disabilities.

Meanwhile, the Sans AI page says the tool is free for RMIT staff and students. So the university is handing its own staff a tool whose output breaks the university's own accessibility procedure.

The page does have a compatibility warning. It says scrambling the text might affect copying, searching, and automatic translation. Screen readers aren't mentioned once. In the same section, RMIT admits that systems reading text from images can still read the words, and that the tool only targets mass passive scraping, not screenshots. So they know the image route works. They just didn't notice it's the only route left for blind people.

### “Just use OCR” is not an answer

I can already hear it, so let's deal with it now.

- It's backwards. The fix for a font that blocks AI can't be “blind people should use AI to read”. That makes disabled readers the only people forced to rely on the exact technology the tool exists to keep out.
- It's not the text. VoiceOver's recognition gave me a summary, not the article, and a different summary every time. I can't quote it, check it, search it, or know what it dropped. Try working on a screenplay from that.
- It loses everything that makes a document usable. Headings, structure, links, reading order, braille output, searching, selecting, copying. This is exactly why WCAG has a rule against images of text, and why RMIT's own procedure demands tagged PDFs.
- It needs brand-new tools. My only fallback came with this year's macOS. Anyone on older hardware, another platform, or a braille-only setup gets nothing at all.
- It moves the work onto the disabled person. Accessibility law exists to stop exactly that.

### It's not just RMIT

Sans AI is part of a whole wave of “anti-AI” fonts released this year. They use different tricks, and they all end up in the same place.

- [ShieldFont](https://github.com/isaqueseneda/shieldfont), by the studio Seneda & Abrucio with the type foundry Playtype, swaps [about a quarter of the words](https://www.theregister.com/a/5281303) in the page source for grammatically plausible decoys, then uses OpenType substitution to draw the real words on screen. A scraper gets fluent nonsense, and so does a screen reader. To be fair, they know this, and their README is unusually honest. It hides the decoy from screen readers, ships the real words encrypted, and makes the reader's browser solve a puzzle to unlock them: JavaScript required, and several seconds of waiting for access everyone else gets instantly. The same README admits that Safari ignores the attribute that hides the decoy. That means VoiceOver in Safari, the default on every Mac and iPhone, reads the fake words aloud. In practice it's worse: I opened ShieldFont's own demo on shieldfont.org in Chrome, not even Safari, and VoiceOver read out random words that made no sense. The notice and unlock button the README promises for screen reader users? Nowhere on the page. Not on their own demo. Their own verdict: if accessibility law applies to your site, or you claim WCAG conformance, don't shield that content. “This makes a shielded page humane. It does not make it compliant.”
- [Ghost Font](https://www.mixfont.com/ghost-font), by Eric Lu of Mixfont, isn't a font at all. It's a [video](https://www.popsci.com/technology/font-optical-illusion-hide-ai/): words made of dots moving one way over dots moving the other way, so any single frame is noise. There is no text for a screen reader to find, and Popular Science's reviewer found it hard on the eyes within seconds and called it probably useless for anyone with visual disabilities. Fast Company's headline about it: [“This anti-AI font was made with AI.”](https://www.fastcompany.com/91574976/this-anti-ai-font-was-made-with-ai)
- [Decoy Font](https://dezeen.com/2026/07/31/decoy-font-ai-mixfont/), also from Mixfont, is a visual trick. Each letter is a crisp outline drawn over a different, blurry dark letter. Humans tend to notice the blurry one, AI models read the crisp one. It comes as a web app that produces images, and as a downloadable font. None of the coverage I found mentions screen readers or low vision at all, and I couldn't find a sample text to test it myself. A typeface whose whole point is “squint and you'll see the real letter” is, by design, aimed at people with good eyesight.

ShieldFont deserves credit: it's the only one that even tried, and the only one that's honest about failing. But a warning in a README is just advice. People will grab these fonts because using them feels like fighting back. Most of them won't think about who they're locking out, because they've never been locked out themselves. And when the most careful project in the whole wave still concludes “not compliant”, that says something about the idea itself, not just the execution. Andrew Yaros made the same case in August: [anti-AI fonts are useless and harmful](https://boingboing.net/2026/08/21/anti-ai-fonts-considered-harmful.html).

### What I want from RMIT

I don't think the people behind Sans AI set out to lock blind readers out. I think they never checked. That's the problem. An institution that writes “Everyone. Everywhere. All the time.” on its website doesn't get to forget an entire group of readers when it ships something shiny.

So I've sent RMIT a formal complaint, as an [open letter](https://xogium.me/open-letter-and-formal-complaint-to-rmit-university-about-sans-ai). By email, because RMIT's online complaints form turned out to be unusable with VoiceOver too. Of course it did. In short, I'm asking them to:

- stop promoting Sans AI to staff and students until it works with screen readers,
- state clearly on the Sans AI page that it breaks access for screen reader and braille users,
- say whether anyone with a disability was consulted before release, as their own procedure requires,
- and fix it properly, or withdraw it.

If you're thinking of using Sans AI on your own writing: please don't. It won't stop anyone who actually wants your words. A screenshot does it. It will stop me.

[# Accessibility](https://xogium.me/tag:Accessibility) [# a11y](https://xogium.me/tag:a11y) [# Blind](https://xogium.me/tag:Blind) [# ScreenReader](https://xogium.me/tag:ScreenReader) [# SansAI](https://xogium.me/tag:SansAI) [# RMIT](https://xogium.me/tag:RMIT) [# ShieldFont](https://xogium.me/tag:ShieldFont) [# Typography](https://xogium.me/tag:Typography) [# VoiceOver](https://xogium.me/tag:VoiceOver) [# WCAG](https://xogium.me/tag:WCAG)

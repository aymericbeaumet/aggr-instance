---
title: I send HTML email, and you probably should, too
link: https://roblillack.net/write-html-email
source: lobste-rs
published: 2026-12-31T13:38:29Z
updated: 2026-12-31T13:38:29Z
first_seen: 2027-01-01T20:25:11.738412999Z
authors:
- roblillack.net by da_rob
labels:
- a11y
- email
- unix
summary: Comments
content: extracted
html: 2026-12-31-i-send-html-email-and-you-probably-should-too.html
remote_preview:
  url: https://roblillack.net/_astro/outlook-express._Q7H3ZlC_Zy0h19.webp
---

## TL;DR

Plain text only, wrapped at 72 characters: these rules made sense once, but they don’t fit the way people use email today. I think we should send simple, well-structured HTML by default, expect every mail client to display it properly, even in a terminal, and include plain text only for backwards compatibility.

Remember that dude in college who belittled everyone for sending mail with Outlook Express, just because they didn’t know any better? Yeah, that asshole was me.

I knew the rules, and I forced being “inclusive” onto everyone: plain text only, never HTML, a line break after 72 characters at the latest. Someone in our study group may be using a text-based terminal to work through their email and we want them to be able to participate in our musings, right? If you broke the rules, I would let you know.

Today, not only am I a tiny little bit wiser, but our use of email moved on, so I think as a hacker community, we need to revisit those rules.

![The main window of Outlook Express 6 on Windows 2000, showing one unread message](https://roblillack.net/_astro/outlook-express._Q7H3ZlC_13m6c1.png)\
Outlook Express 6 running on Windows 2000. Screenshot courtesy of [guidebookgallery.org](https://guidebookgallery.org/).

## The plain text rules

So, where is it actually defined that plain text mail is better? Well, as with any good standard, there’s more than one. Some of it is in RFCs, some of it on websites made for the cause, and a lot of it in the rules of mailing lists.

### The classics

**[RFC 1855](https://www.rfc-editor.org/info/rfc1855/)**, the “Netiquette Guidelines” from October 1995, is the closest thing we have to an official version:

> Limit line length to fewer than 65 characters and end a line with a carriage return.

**[RFC 5322](https://www.rfc-editor.org/info/rfc5322/)**, which defines what an email message looks like, says that lines *must* not be longer than 998 characters and *should* not be longer than 78. The reason given for the latter is programs that “may truncate, or disastrously wrap” anything longer. The same paragraph calls these programs “non-conformant to the intent of this specification”.

**The [ASCII ribbon campaign](https://en.wikipedia.org/wiki/ASCII_ribbon_campaign)** started in 1998 and put its message into people’s signatures:

```plaintext
()  ascii ribbon campaign - against HTML e-mail
/\  www.asciiribbon.org   - against proprietary attachments
```

**[useplaintext.email](https://useplaintext.email/)** is the modern home of the movement, with setup instructions for dozens of clients and the most complete list of arguments: phishing, tracking, spam, security holes, accessibility, and clients that can’t show HTML at all. It asks the authors of mail clients to “hard-wrap their lines at 72 columns”, or to use `format=flowed`, which I’ll get to.

### The mailing lists

Nobody takes the rules as seriously as the people who build operating systems. On the **[Linux kernel](https://subspace.kernel.org/etiquette.html)** lists, “Send ‘plain text’ mail only” is the very first one, and adding a plain text version to your HTML doesn’t help:

> Messages that send both plain text and HTML parts are often seen as unnecessary bloat that just consumes resources. For these reasons almost all kernel mailing lists will reject HTML email.

**[Arch Linux](https://wiki.archlinux.org/title/General_guidelines#Plain_text)** doesn’t leave room for discussion, either:

> Plain text is the Unix and email standard. HTML is unnecessary and, for those using command line clients, unwelcome. Keep your line lengths reasonable: 72 characters is considered the default to wrap at.

They are in good company: [OpenBSD](https://www.openbsd.org/mail.html), [NetBSD](https://www.netbsd.org/mailinglists/), [FreeBSD](https://docs.freebsd.org/en/articles/mailing-list-faq/), [Debian](https://www.debian.org/MailingLists/), [GCC](https://gcc.gnu.org/lists.html), and [SourceHut](https://man.sr.ht/lists.sr.ht/etiquette.md) all ask for plain text, too. They just can’t agree on where a line should end.

So the limit is 65, 72, 75, 78, or 80 characters, depending on whom you ask. What almost everybody agrees on is that the *sender* decides where your lines end.

## What happened since

### Screens stopped being 80 characters wide

Hard-wrapping works if everybody has the same screen. RFC 1855 itself warns you not to “assume your screen size is the same as everyone else’s”, right after telling you to press Return at the end of each line. In 1995, that was a reasonable compromise. Here is what the announcement of OpenBSD 8.0 looks like on my iPhone:

![The plain text announcement of OpenBSD 8.0 in the mail app of an iPhone: many lines are wrapped a second time, which leaves a few words on lines of their own, and the indentation of the lists is broken](https://roblillack.net/_astro/openbsd-announcement.B3auPIq2_14BDNg.png)\
The announcement of OpenBSD 8.0, wrapped by the sender, and then once more by the phone.

And if you have a wide screen and would like longer lines, or a larger font and need shorter ones, you’re out of luck. A line break in the middle of a sentence carries no meaning. It’s a guess about somebody else’s window.

### Quoting breaks it

Every reply puts another `>` in front of each line, until the lines are too long and get wrapped again. This is so common that [RFC 3676](https://www.rfc-editor.org/info/rfc3676/) has a name for it, “embarrassing line wrap”:

```plaintext
>>>>>>This is a comment from the first message to show a
>quoting example.
>>>>>This is a comment from the second message to show a
>quoting example.
```

### The plain text fix didn’t catch on

That RFC is also the one that specifies `format=flowed`, which marks the line breaks that a client may undo.[^1] It’s a neat idea, but none of the major webmail providers supported it, and neither did Outlook. Apple Mail did, but [removed it again](https://alexanderclarke.id.au/apple_mail_10dot6dot2_update_changes_mail_line_wrapping.html) with Mac OS X 10.6.2 in 2009. The [kernel documentation](https://www.kernel.org/doc/html/latest/process/email-clients.html) even tells you to turn it off, because it breaks patches.

HTML never had this problem. A paragraph is a `<p>`, a quote is a `<blockquote>`, and where the lines end is up to the reader’s device.

I like to call the attempt “format=flawed,” and I’m probably [not](https://incenp.org/notes/2022/no-format-flowed.html) the [only one](https://news.ycombinator.com/item?id=20091917).

In 2016, Fastmail concluded [why they would probably never implement it](https://www.fastmail.com/blog/format-flowed/):

> In yet another area, HTML has mostly won, and there are only a couple of places (mostly technical communities) where people still use text only emails.

### Accessibility needs structure

useplaintext.email says that plain text is “a breeze in comparison” for screen readers. Compared to the average newsletter, built from nested tables and images, I believe that. But that’s an argument against bad HTML. Plain text has no headings, lists, or links, only characters that look like them if you can see them. Mark Robbins, who works on email accessibility, [puts it like this](https://parcel.io/blog/accessibility-in-plain-text-email):

> Plain text emails lack structure. With HTML we can break the content up into manageable chunks. Looking at headings a user can quickly navigate to the relevant part of the email that they want to read.

Then there is magnification. The web accessibility guidelines ask for [content that reflows](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) down to a width of 320 CSS pixels, which is what is left of a 1280 pixel wide window at 400% zoom. In a typical 16 pixel monospaced font, that’s about 33 characters. Mail wrapped at 72 doesn’t stand a chance.

### What they are still right about

Tracking pixels are real, and so are links that lie about where they go. But a mail client doesn’t have to load remote images, run scripts, or hide where a link leads. These are reasons to be picky about how you *display* HTML, not reasons against writing a paragraph as a paragraph.

And fair enough, if a mailing list asks for plain text, that’s what it should get. But for everything else, I think it’s time for us to improve the way we display HTML mail instead of outright rejecting it.

### The ship that has sailed

I mean, [I like small, strict formats](https://github.com/roblillack/ftml). If we could start over, I wouldn’t pick HTML for email. But we can’t start over: [three billion people use Gmail](https://blog.google/products-and-platforms/products/gmail/gmail-is-entering-the-gemini-era/), according to Google, and that’s just one provider. They open a website or an app, type, and press Send. What comes out is HTML, and reasonably clean HTML at that: some `<div>`s, a list where they made a list, and a `<blockquote>` around the message they reply to.

Most of them have no idea. They never decided against plain text, they have never heard of it, and no etiquette guide will ever reach them. They are the Outlook Express people from college, except that now they are nearly everybody. And they’re not doing anything wrong.

## My proposal for new email rules

The old rules don’t fit the way people use email today. So here are the ones I’d like to propose instead:

1. **Send HTML by default.** It’s the format for email now, not the exception you have to apologize for. But write structure, not layout: paragraphs, headings, lists, quotes, and links are welcome. Fonts, colors, and background images are not needed to announce a new release. And where the lines end is up to the device that shows them.
2. **Reading HTML is a must-have.** A mail client has to show a simple HTML message in a readable way, without any setup. Running in a terminal is no excuse. If a message comes as both HTML and plain text, the HTML version is the one to show. And the client has to protect its reader: don’t run scripts, don’t load remote content without asking, and show where a link really goes.
3. **Include plain text for backwards compatibility.** Let your mail client generate it, for the software that can’t do any better yet. It’s a fallback, not the real message.

Most of these are rules for software, not for people. That’s the point. We spent thirty years asking people to adapt to our mail clients, and it should have been the other way around.

## How the mail clients are doing

So, how far along is the software? On the web, this is a solved problem: the interfaces of [Gmail](https://support.google.com/mail/answer/8260) and [Fastmail](https://www.fastmail.help/hc/en-us/articles/360058753734) are fantastic at both reading and writing HTML mail.

The big graphical applications handle it well, too, be it Apple Mail and Outlook, which are [among the most used mail clients](https://www.litmus.com/email-client-market-share) of all, or Thunderbird. But there are exceptions, and **[Claws Mail](https://www.claws-mail.org/faq/index.php/General_Information)** is even proud to be one:

> “No HTML message creation” is a feature. A discussion has gone around over this topic, and the outcome was that HTML mail is not wanted.

In the terminal, it’s more complicated. **[Mutt](http://www.mutt.org/doc/manual/)**, probably the most widely used mail client there, prefers the plain text version, and shows you the raw tags if there isn’t one, until you [tell it which program can read them](http://www.mutt.org/doc/manual/#auto-view). [NeoMutt](https://neomutt.org/guide/mimesupport) and [mblaze](https://github.com/leahneukirchen/mblaze) don’t convert HTML out of the box, either.

But things are improving:

- **aerc** still prefers plain text, but its [default configuration](https://github.com/rjarry/aerc/blob/0.20.1/config/aerc.conf#L770) now comes with a filter for HTML.
- **meli** prefers plain text, too, but hands HTML to `w3m` unless you [choose another filter](https://manpages.debian.org/trixie/meli/meli.conf.5.en.html#html_filter).
- **alot** [prefers the HTML version](https://alot.readthedocs.io/en/latest/configuration/config_options.html#prefer-plaintext) by default. You still have to [set up a program to display it](https://alot.readthedocs.io/en/latest/faq.html#faq-1), though.
- **Alpine** converts HTML to text all by itself. If you’d rather see the plain text version, [that’s an option](https://alpineapp.email/alpine/UW/pipermail/alpine-info/2011-November.txt), and not the default.
- **nmh** [shows the “best” version](https://manpages.debian.org/trixie/nmh/mhshow.1mh.en.html) of a message, which is usually the HTML one. It [uses](https://cgit.git.savannah.gnu.org/cgit/nmh.git/tree/etc/mhn.defaults.sh#n256) `w3m`, `lynx`, or `elinks`, whichever it finds when it is built.

So the terminal isn’t the problem.

## My personal setup

I like reading my mail in a terminal, but most of the mail I get is HTML, and I never found a setup that handled both well enough for me. That was one of the reasons why I started working on [Elma](https://roblillack.net/software/elma), a terminal mail client, in 2018, and later on [Pure](https://roblillack.net/software/pure), a word processor that runs in the terminal, too.

### How I read mail

In [Elma](https://roblillack.net/software/elma), HTML isn’t an afterthought that needs a filter or an external viewer. This is what an HTML mail looks like when I open it:

![An HTML mail about a disk that is almost full, shown by Elma in a terminal window: with a centered title, a table, a heading, and a numbered list that contains a code block](https://roblillack.net/_astro/elma-html-mail.BXXPFnG1_2lGfSH.png)\
A monitoring alert from Elma’s demo mailbox. It was sent as HTML, and it’s still just text in a terminal.

The title, the table, the numbered list, and the code block all look like what they are, because the HTML says what they are. There is nothing to set up for that:

- **HTML comes first.** If a message has both an HTML and a plain text version, Elma [shows the HTML](https://github.com/roblillack/elma/blob/master/docs/reading.md#the-parts-of-a-message). The plain text is just one key away.
- **Elma renders it itself.** There is no `w3m` or `lynx` involved, and no `mailcap` file to maintain.
- **Links are links.** I can go through them with Tab, and Elma [shows me where each one leads](https://github.com/roblillack/elma/blob/master/docs/reading.md#links) before I open or copy it.

And since the sender didn’t decide where the lines end, the same message looks perfect in the mail client on my iPhone, too. Accessibility: Check.

Elma runs no scripts and loads nothing from the internet. If a message really depends on its layout or its images, I press o to open it in the browser, where the same rules apply unless I decide otherwise.

### How I write mail

I don’t write any HTML by hand, of course. I write my mail in Pure, and Elma sends the result as HTML, with a generated plain text version next to it. All it takes are two lines in Elma’s configuration:

```toml
editor = "pure --locked-blocks"
editor_format = "html"
```

A heading is a heading while I type it, a list is a list, and I never press Return at the end of a line. If you’d rather keep the editor you already use, that works, too: by default, Elma lets you write Markdown and turns that into HTML.

When I reply to a message or forward it, I get the original as a real quote, which I can trim or split to answer in between, just like the netiquette always wanted me to. Here, I’m forwarding the alert from above, with everything but the table removed from the quote:

![The mail about the full disk being forwarded, with the message written in Pure: the table from the original message is quoted, with a bar on its left, between two paragraphs of new text](https://roblillack.net/_astro/pure-html-forward.DW7rv-ct_207Uxm.png)\
Forwarding the alert, written in Pure. The quoted table is still a table.

What you see at the bottom is Pure’s rendition of the [HTML signature](https://github.com/roblillack/elma/blob/master/docs/writing.md#signatures) I have configured for this account.

The parts of the quote I don’t touch are sent the way they were written, no matter how many times the message goes back and forth.

And when I write to a mailing list that wants plain text, it gets plain text: Ctrl+T leaves the HTML out and wraps the text at 72 characters. For the lists Elma knows about, I don’t even have to think about it:

```toml
plain_text_lists = ["@vger.kernel.org"]
```

That’s how it should be, I think: the software knows the rules, so that people don’t have to.

So, if you ever got a lecture from me about your mail client: you were right, and I was wrong. I still owe you an apology. You’ll get it as HTML, with a plain text version for backwards compatibility.

[^1]: An earlier, short-lived attempt had been [`text/enriched`](https://www.rfc-editor.org/info/rfc1896/), an “extremely simple” format for mail with a bit of formatting. Its authors knew that it wouldn’t be the last word. It was “only intended to be used in the short term until other MIME types for text formatting in Internet mail are developed and deployed”. The authors of `format=flowed` noted that both `text/enriched` and HTML had met “[an often hostile user reaction at the receiving end](https://www.rfc-editor.org/info/rfc3676/#section-1)”. Only one of the two survived the hostility.

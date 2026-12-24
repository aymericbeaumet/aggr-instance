---
title: Migrating off Gmail in 14 easy steps
link: https://leahneukirchen.org/blog/archive/2026/12/migrating-off-gmail-in-14-easy-steps.html
source: lobste-rs
published: 2026-12-23T21:12:05Z
updated: 2026-12-23T21:12:05Z
first_seen: 2026-12-24T22:44:51.721847881Z
authors:
- leahneukirchen.org via fanf
labels:
- email
summary: Comments
content: extracted
html: 2026-12-23-migrating-off-gmail-in-14-easy-steps.html
---

I’ve been a happy Gmail user since its beta phase of 2004. However, in November 2026 Google decided to deprecate an essential feature for me, scheduled for removal in January 2027: sending mail via foreign SMTP servers. I need this since I use `leah@vuxu.org` as my main address, and if I can’t reply to mail with this as `From:` address, it’s of no use.

I expected the writing on the wall already, as Google has a good track record of ruining all services they once were popular for, and already looked into alternative email hosting services back in 2024. (I have to say that the only real booboo Google had related to Gmail was in 2020, when they rejected mail to all mailboxes with “permanent” error status due to a temporary authentication system outage.)

\[Update 2026-12-24: Gmail has [reverted their decision](https://support.google.com/mail/answer/17101213?hl=en) and decided to **not drop** sending via foreign SMTP by 2027. However, I already had planned and performed the migration, before learning about this, and have no reason to go back now.\]

My requirements were very simple: good IMAP support, and I wanted IPv6 support *on their MX*, which made the list extremely short: stick to Gmail or use [mailbox.org](https://mailbox.org/). Since mailbox.org has been around for over a decade and is in the hands of technically capable people, it was an easy choice. With yearly payment it costs me 3€/month, which I consider decent for 20GB of mail space. (And additional cloud storage I don’t care for.)

I thus signed up for mailbox.org and gave it a spin, and long story short, their web mailer is not so convincing (it lacks basic features like “go to next mail using a keyboard shortcut” or “show all starred mail”), but their IMAP works really well, which is good enough for me.

#### A short overview of my mail setup

Previously, all mail was stored on Gmail, and synced to my notebook using [`offlineimap`](https://www.offlineimap.org/) into a Maildir store. There, I could work offline and locally with the mail using [mblaze](https://git.vuxu.org/mblaze/about/), or have a local Dovecot serve it to [Gnus](https://www.gnus.org/) via IMAP. (Why? Because Gnus is faster with IMAP than with Maildir.)

I wanted to get rid of `offlineimap` and replace it with `mbsync` (from [isync](https://isync.sourceforge.io/)), which is more efficient as it’s not written in Python. I couldn’t do this before, because `mbsync` was too slow to use with Gmail’s IMAP, and ran into timeouts on my fairly large mailboxes.

Ideally, I wanted to keep my Maildir store the same, replace `offlineimap` with `mbsync`, and replace Gmail’s IMAP server with mailbox.org’s.

Luckily, I don’t really use Gmail labels, so it’s okay to treat IMAP folders as real folders.

#### A digression on IMAP semantics

IMAP is a session based mail access protocol, where the client `SELECT`s a mailbox to operate on the mails within. To specify which mails you want to fetch, move or delete, you can identify them in two ways: message number or UID. The message number goes from 1 to N for a mailbox with N messages. However, the message number is not permanent: if you delete the message 6, the message 7 will instantly become the new message 6. Since this is dangerous when multiple sessions access the same mailbox, most clients use UIDs instead: every mail stored in a mailbox gets a fresh, increasing UID. If you delete mails, the list of UID becomes non-contiguous.

`mbsync` works by computing a bijection between the UIDs on the server and UIDs on the local Maildir store. By default, the UIDs on the local side is stored in the filename using a scheme like `,U=1234`.

Here comes the problem: `offlineimap` uses the same UID storage scheme, but I think it stores the *IMAP-side* UID there. Anyway, I had lots of mails with UIDs assigned already, and didn’t want `mbsync` to rename it.

However, when `mbsync` initially syncs a folder, it starts by assigning *new* consecutive UIDs to all mails and then uploads them, creating the UID mapping. (There’s another problem lurking here: `mbsync` assigns the fresh UIDs by sorting the Maildir filenames in a way incompatible with `offlineimap`‘s scheme, so the partial order given by the `offlineimap` UIDs is not preserved in the `mbsync` UIDs. This doesn’t sound so bad, as long as it preserves all mail, but is very annoying in practice: for example, in Gnus, the “show 100 more mails” feature uses the UID order, so if the UIDs are not related to delivery time, “old” messages appear all over the place.)

It turns out, I could write [a small patch for `mbsync`](https://leahneukirchen.org/patches/isync-1.5.1-uid-import-hack.patch) to make it not assign new UIDs but keep the ones it already finds. **This patch is only necessary for the import step;** after the UID mapping is created you can use the regular upstream `mbsync` to keep the mailboxes up to date.

#### Migration steps

To perform the migration, I did the following steps in order:

1.  The day before: decrease DNS TTL for MX records and SPF TXT on `vuxu.org`.

2.  Setup the domain on mailbox.org, which requires adding a TXT record to DNS for validation.

3.  Change the mailbox.org default address to `leah@vuxu.org`, which is the new username you have to use for IMAP and SMTP AUTH.

4.  Add all mailbox aliases you want to mailbox.org.

5.  Export the Gmail mail filters as XML, and use [`gmail-to-sieve`](https://github.com/tomrittervg/gmail-to-sieve) to convert them to Sieve syntax. Patch `gmail-to-sieve` to ignore stuff it can’t parse.

    Remove obsolete crud rules of the last 20 years. Use Emacs `M-x manage-sieve` and upload them to mailbox.org.

6.  Delete all mail already on mailbox.org (or move to a new folder that doesn’t exist locally), so INBOX is empty.

7.  Disable Postfix on `vuxu.org`, so no new mail arrives during the next steps.

8.  Final sync from Gmail to local Maildir using `offlineimap`.

9.  Backup and archive the local Maildir.

10. Import the Maildir to mailbox.org using patched `mbsync` (which took <2h for 430k mails totalling ~12 GB, on a line with 40mbit uplink).

11. Add new MX, DKIM, DMARC records to vuxu.org. Now new mail can arrive.

12. Enable mail forwarding on Gmail, so mails to the legacy Gmail address arrive at the new inbox.

13. Relax DNS TTL again when everything works fine.

14. Make my local OpenSMTPd relay to mailbox.org by default instead of gmail.com. Keep the old Gmail relay config for mails with `From: ...@gmail.com`.

(It would have been possible to do this without downtime, but mail is robust enough a few hours of downtime don’t hurt.)

#### Benefits of the migration

`mbsync` is a lot faster than `offlineimap` (also the mailbox.org IMAP is *a lot* snappier than Gmail’s). A sync takes roughly 4s now, instead of 40s previously.

I can remove my murky mail forwarding setup *into* Gmail which ran on ancient Postfix and PostSRSd, from a host which had no DKIM or DMARC. (Sounds awful but to the best of my knowledge no mail was lost!)

By the way, the default Android Gmail also works okay with the IMAP account. I had occasional fetching errors which resolved on their own by waiting long enough… Note that the “Unread” and “Starred” views only operate on mail that has been fetched already, which is a bit surprising.

As you can guess, all of this was a big pain, but I’m happy with the final outcome and it works a fair bit better than before.

Some issues remain: search in the web mailer sometimes times out. Also the search itself is pretty bad, there seems to be no proper stemming or lemmatization. I’ll probably investigate local search engines for this.

mailbox.org doesn’t automatically save all mail sent via SMTP into the Sent folder, so you need to configure your MUAs to do this.

NP: Simon Joyner—There Will Be a Time

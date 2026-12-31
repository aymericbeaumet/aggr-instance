---
title: WhatsApp's metadata collection undermines end-to-end encryption
link: https://symbolic.software/blog/2026-12-30-whatsapp/
source: hnrss-org
published: 2026-12-31T06:05:35Z
updated: 2026-12-31T06:05:35Z
first_seen: 2026-12-31T09:15:03.140523758Z
authors:
- rzk
labels:
- end-to-end encryption
- privacy
- reverse engineering
content: extracted
html: 2026-12-31-whatsapp-s-metadata-collection-undermines-end-to-end.html
remote_preview:
  url: https://symbolic.software/og/post_hu_bdea773d9dde08fb.png
  alt: WhatsApp's Metadata Collection Undermines End-To-End Encryption
---

### What one record can reveal about a relationship

WhatsApp has a 198-field record for a single chat. We gave two chats the same number of incoming and outgoing messages. In Chat B, you added the person to your contacts after the chat began, opened their profile three times and let two messages disappear unread.

Field**Chat AChat B**

Show 9 more fields Show fewer fields

The app can record each of those details without reading the messages. Select a row to inspect the field.

### WhatsApp can tell when you start typing and when you clear the draft

Before you send a message, the Mac app can register that you’ve started a reply. If you clear the box, it can record that too. The app checks the time in both cases.

What the message box records

You start typing text\_message\_typing\_start

You clear the box text\_message\_cleared

Neither event included the words you typed. Clearing the box alone doesn’t prove you abandoned the reply. We couldn’t verify whether these events reach WhatsApp’s servers.

### What WhatsApp measures when you record and play a voice note

While you record, WhatsApp can measure the volume of your voice and the background noise separately. It can count how often you pause and replay the draft. A separate record shows how much of a voice note you played.

The playback record has no chat ID. The fraction played stops at 100%, even if you listen for longer than the clip lasts.

Recording volume and draft activity

We couldn’t tell whether discarding a draft generates a report. This record has no chat ID.

Transcription requests

The playback and transcription records can carry the same message identifier. We found no transcript text in this record.

### A blocked screenshot attempt can still appear in a report

When you try to take a screenshot of a View Once photo, WhatsApp can record the chat ID, the type of media and whether it blocked the attempt. We found similar code for screen recording.

What an attempt can reveal

The report contains no image or recording. We couldn’t confirm which capture methods, if any, trigger these events on a Mac.

### Who turned on Advanced Chat Privacy?

In a one-to-one chat, WhatsApp can record which of you turned on Advanced Chat Privacy. In our tests, changing who turned it on changed two fields in the same record as the chat ID, profile views and View Once opens.

In group chats, the app skips the update to the second field. WhatsApp can also record the change separately.

### How often you open the Locked Chats folder

You can hide the folder behind a secret code. WhatsApp’s daily report can still show that you hid it, how many chats it holds and how often you opened it.

Activity in the locked folder

How you protected it

The report says whether you set a code. It contains neither the code nor the names of the people in those chats.

### The block report keeps the contact’s address intact

When you block someone, WhatsApp estimates how many messages each of you sent and how long you’ve been talking. It adds a random amount to those estimates. In our tests, the contact’s address stayed the same in every report.

We used a fictional address, 128 sent messages, 64 received messages and one hour of elapsed time. Change the random value to compare the three reports.

### Seven reports can refer to the same conversation

WhatsApp can use the same monthly chat ID in seven reports. Someone with access to the reports could match the number of declined calls in a chat to a separate record showing that you blocked or reported the contact.

We tested each report separately with the same fictional identifiers. We didn’t observe whether WhatsApp combines these reports on its servers.

### WhatsApp counts missed and declined calls separately

If five calls go unanswered, the report could show that three were missed and two were declined. It can also show the total time spent on calls in that chat.

How the calls ended

Incoming calls, outgoing calls and time spent talking

What a second record can add

The monthly chat ID can link those counts to a block or report. The counts alone can’t establish which happened first.

### WhatsApp can count messages that disappeared before you read them

Suppose someone sends you ten messages on a seven-day timer and you read two. Once the messages disappear, the record for that chat can still show that eight expired unread.

We found 40 counters covering five timers, two message types and four outcomes. A message that expires unread can increment both expiry counts. The code doesn’t tell us which timers appear in your settings.

### Deleting a message and tapping Undo can leave two records

Both records can identify the chat, the type of media and how many messages you deleted or restored. If you choose to keep a disappearing message, a third record can include its expiry timer.

Delete messages

Undo a deletion

Keep a disappearing message

The records don’t establish which specific deletion you undid.

### An “anonymous” error log that still carries the sender’s address

When WhatsApp can’t decrypt a message, it can put the message ID and the sender’s address in the same error report. In our tests, the app used the account address whenever the device address was missing.

We supplied fictional addresses. We couldn’t tell whether a real address would identify the sender. Two parts of the app always mark the session as having no post-quantum protection, so that field can be misleading.

### WhatsApp can rebuild your history with each contact on your Mac

Four tables on your Mac can store when you first and last exchanged messages with someone, how long you spent on calls and how often that person wrote in each group. WhatsApp can fill these tables from earlier activity.

Messages with one person

Messages received incoming\_message\_count

Messages sent outgoing\_message\_count

First message first\_message\_timestamp\_ms

Last message last\_message\_timestamp\_ms

Calls with one person

Incoming calls incoming\_call\_count

Outgoing calls outgoing\_call\_count

Total seconds on calls call\_duration\_seconds

First call first\_call\_timestamp\_ms

Last call last\_call\_timestamp\_ms

Activity across a group

Message count user\_message\_count

Active participants active\_participant\_count

First activity first\_activity\_timestamp\_ms

Last activity last\_activity\_timestamp\_ms

One person’s activity in each group

Contact ID contact\_id

Group ID group\_id

Their message count contact\_message\_count

Their first activity first\_activity\_timestamp\_ms

Their last activity last\_activity\_timestamp\_ms

The daily analytics report can show whether the app finished these calculations. We found no evidence that WhatsApp uploads the individual rows.

### How fast you open someone’s messages

With read receipts on, WhatsApp can group messages by how long they sat unread. The default 24-hour interval puts a message you opened in two minutes in the same group as one you opened after 23 hours. Shorter intervals can distinguish the two.

The code we traced skips this calculation when you turn off read receipts. The record gives a range for the delay.

### When a conversation starts and ends

If you send the first message, WhatsApp can record the start and end of the exchange to the millisecond. It can also count how many messages each of you sent during that time.

If the other person sent the first message, WhatsApp skips this log. The span includes idle time spent away from the chat.

### Your average response time for each chat

In one test, we opened a notification after two seconds and replied to another after eighteen. WhatsApp recorded a ten-second average for that chat, along with one tap and one reply.

What the daily average covers

Call notifications count too

Swapping the two delays produced the same result. The daily report can’t tell you which notification got the faster response.

### Replying to one notification can list the others in your tray

When you act on a business notification, WhatsApp can include identifiers for other WhatsApp notifications still in your tray. In our test, replying to A produced a record listing A, B and C.

Only WhatsApp’s own notifications appear in the list, not other apps. Sampling defaults to 1 in 10,000 unless overridden remotely.

### How long you kept a group chat open

You can open a group chat and leave without posting anything. WhatsApp can record how long the chat stayed open, the highest number of members online during that time and how many were online when you left.

What the group record shows

These counts don’t identify the other members who were online or say whether you read anything.

### Channel and music searches can include the words you typed

WhatsApp can record the words you used to find a channel alongside an ID for that search and another for the session. In the music picker, it can also record which songs you previewed and which you chose.

Channel searches

Music searches

We couldn’t tell how WhatsApp filters the words before logging them. These findings don’t cover searches inside private chats.

### Which links you open in WhatsApp’s browser

In a marketing message, WhatsApp can tell whether you clicked a button or a link in the text. It can record that choice with coded identifiers for the message and chat. For one type of ad, we found that WhatsApp could log the full destination URL.

None of the seven cases we traced put the destination URL and the message or chat IDs in the same record.

### Two privacy settings have their own daily reports

WhatsApp has separate daily reports for two choices. One says whether you disabled link previews. The other says whether you route calls through a server to avoid a direct connection with the other person.

Link previews

Call routing

The app uses its anonymous reporting function for link previews and its standard one for call routing.

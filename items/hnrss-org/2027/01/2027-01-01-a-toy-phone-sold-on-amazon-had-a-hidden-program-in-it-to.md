---
title: A toy phone sold on Amazon had a hidden program in it to check in and send texts
link: https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home
source: hnrss-org
published: 2027-01-01T08:13:18Z
updated: 2027-01-01T08:13:18Z
first_seen: 2027-01-01T12:34:52.232919486Z
authors:
- felineflock
content: extracted
html: 2027-01-01-a-toy-phone-sold-on-amazon-had-a-hidden-program-in-it-to.html
remote_preview:
  url: https://aaddrick.com/og/post/a-toy-phone-that-knows-how-to-phone-home.png
---

*Based on a toy phone labelled Kids Toys Smartphone, model PH05, examined December 29 to 31, 2026, with Claude*

*Edited December 31, 2026: added a chart of the lookups by hour to [The name nobody owned](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home#the-domain)*

*Edited January 1, 2027: updated the lookup counts, chart, map and annex, added that we didn't see an eSIM chip and that I've asked the owl-watch author and the Shadowserver Foundation for help and messaged BLU, and corrected what the IMSI is after a comment on Hacker News*

My mom bought my son a toy phone on Amazon. It has a memory card with 24 small games and apps and a few kids' songs, and it came in a dinosaur case.

From the day we got it, my wife was hesitant to let it connect to anything, so I never did. Later I started digging into its software because I wanted to turn it into a controller for Home Assistant, which runs our smart home. After pulling the firmware (the software built into the phone), I asked Claude to check it for anything that phones home. I know my wife is probably right, and it's best practice anyway.

Claude and I found a hidden program in the firmware. It's written to report the SIM card's IMSI (the number that identifies its mobile account) to a server and send text messages the server asks for. But it needs a SIM card and mobile data, and I couldn't find a SIM slot after taking it apart. As far as we can tell, this toy has no way to reach a network, so the program probably can't do anything in it. We never saw the phone send anything, but we weren't monitoring it for radio signals either.

It was running, though. The program waits until the phone has been switched on for a total of 20 days before it first tries to check in, and ours had counted a little over 9. Going by that count it hadn't tried yet, and we found no sign that it ever heard from a server. I think the software was copied from another product and adapted for this toy, and the hidden program came along with it.

It isn't only in this toy. We found the same program in the firmware for five other phones, and it seems to work in four of them (at least in an emulator).

**If you have this toy**

If yours is built like ours, the hidden program most likely just sits there. We found no SIM slot or antenna on either side of the board. The main chip has no Wi-Fi, and Bluetooth is switched off in the software. If you ever come across a toy or kids' watch with this same software that does take a SIM, leave the SIM out. We also found the program in the firmware for [some regular cell phones](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home#other-phones), but we've only run their software in an emulator.

This is a companion to [Counterfeit Chips, Genuine Fun](https://aaddrick.com/blog/counterfeit-chips-genuine-fun), where we did something similar to a handheld game console.

## Inside the phone

![The phone's green circuit board in its blue shell, with six numbered callouts: 1 the main chip, 2 the software chip, 3 the memory card slot, 4 the battery switch, 5 the touch chip, 6 the USB-C port](https://aaddrick.com/media/toy-phone/board.webp)\
The front of the circuit board, where all the chips are.

| No. | Part             | What we know                            |
| --- | ---------------- | --------------------------------------- |
| 1   | Main chip        | Printed MediaTek MT2503C                |
| 2   | Software chip    | GigaDevice 25LE128E, 16 MB              |
| 3   | Memory card slot | Holds the games and songs               |
| 4   | Battery switch   | Appears to cut the battery              |
| 5   | Touch chip       | Printed CST816D                         |
| 6   | USB-C port       | Charging, and copying files to the card |

We had the main chip wrong at first. The software calls it an MT6252, and we believed it until I opened the case. There was a note on the memory card that did call out the right chip.

This chip family has 2G phone and Bluetooth radios built in, but no Wi-Fi. A radio needs an antenna, and we didn't see one on either side of the board. We didn't see an eSIM chip (a SIM built into the board) or an amplifier for the 2G radio, either.

![The phone's Settings screen, listing Language, Time and Date, Ringtone volume, Brightness, School Mode and Restore Settings](https://aaddrick.com/media/toy-phone/settings.webp)\
All the settings the toy shows you.

We'd assumed the phone had Wi-Fi, but the Settings screen has six items and none of them are about a network. The software underneath has the menus of a regular phone, including a phonebook, text messages, settings for two SIM cards and a mobile data account. It also has some leftover menu text for Bluetooth and Wi-Fi, but the parts that would run them are switched off. I couldn't get to any of the network settings from the screen.

The [Amazon listing](https://www.amazon.ca/dp/B0DPMJ5CW9) my mom bought ours from is under the KOKODI brand, with PH05 as the model number. When I checked on December 31, it had an Amazon's Choice badge and said 800+ were bought in the past month. One of the pictures says "No WIFI Required", and the description promises leisure time "without kids being exposed to potential cyber dangers". It doesn't mention calls, SIM cards or Bluetooth.

What looks like the same toy is [also sold there](https://www.amazon.ca/dp/B0CKHKXZL5) under the UCIDCI brand, with the same model number and the same dinosaur case. That listing says "It is a toy phone, and does not support call, wifi, and bluetooth." That fits what we saw in ours. We've only checked the one phone, so we don't know if the others have the same software.

- [![](https://aaddrick.com/media/toy-phone/photos/t/front.webp)The front, in its dinosaur case](https://aaddrick.com/media/toy-phone/photos/front.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/back-in-case.webp)The back, in its dinosaur case](https://aaddrick.com/media/toy-phone/photos/back-in-case.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/front-no-case.webp)The front, with the case off](https://aaddrick.com/media/toy-phone/photos/front-no-case.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/back-no-case.webp)The back, with the case off, showing the label and support details](https://aaddrick.com/media/toy-phone/photos/back-no-case.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/ports.webp)The bottom edge, with the headphone jack and USB-C port](https://aaddrick.com/media/toy-phone/photos/ports.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/inside.webp)The phone opened up, with the battery and speaker on the left and the circuit board on the right](https://aaddrick.com/media/toy-phone/photos/inside.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/board.webp)The circuit board](https://aaddrick.com/media/toy-phone/photos/board.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/board-other-side.webp)The back of the circuit board, named G31\_MB\_V1.1, with only test pads](https://aaddrick.com/media/toy-phone/photos/board-other-side.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/main-chips.webp)The main chip, printed MediaTek MT2503C, and the GigaDevice chip that holds the software](https://aaddrick.com/media/toy-phone/photos/main-chips.webp)
- [![](https://aaddrick.com/media/toy-phone/photos/t/charging-and-usb.webp)The USB-C port, the touch chip and the parts around them](https://aaddrick.com/media/toy-phone/photos/charging-and-usb.webp)

## Getting in through a gopher game

I wanted to turn the phone into a Home Assistant controller, so we needed a way to run our own code on it. We made a full backup of the memory card first. Interestingly, one of its animal sounds is a wolf howl, and its tags say it's from Magic: Shandalar, copyright 1996 Microprose Studios.

Each game on the card comes with a small second file, which turned out to be an MD5 of the game. An MD5 is a fingerprint of a file. Anyone can make a new one, so it doesn't prove who changed the file.

To see if the phone would accept a changed game, we changed one letter in the name stored inside one called Hit Gophers, a whack-a-mole clone, and made a new fingerprint. The game still showed up, and it still played. Next we put a bit of our own code in the part that saves your best score. I played a couple of rounds, and the phone falsely said my best score was 9984 (it was actually 450). The 9984 was the number our code produced to indicate it worked correctly.

What we really wanted was the firmware. The usual way in is a special start-up mode in the chip. I tried a lot of button combinations without ever reaching it. So we went back to the gophers. The phone doesn't stop a game from reading the software chip, so we changed Hit Gophers again. This time, finishing a round copied all 16 MB of firmware from the software chip onto the memory card. I smashed some gophers, and it copied over in 16 pieces. For each one, the phone read that part of the chip a second time and added up a checksum, a number we could compare with the copy. All 16 matched. Afterward, we put the original game and my real score back.

We later found documentation for a closely related chip that says you can get into that start-up mode by grounding one pin, `KCOL0`, while the phone powers on. We haven't tested it yet.

## The hidden program

We found two server names in the firmware that had been scrambled, so they don't show up in a plain search. Every character is combined with the same fixed number (XOR with `0x6C`), and doing it a second time turns it back. They unscramble to `fun.xcgnj.com` and `dm.singcong.com`. The first is the main server, the one it checks in with. The second is only there to give out a new address for the main server. The code that uses them starts when the phone does, without anyone opening an app.

Then it waits until the phone has been switched on for a total of 20 days. After that, if there's a working SIM, it's set to check in every 10 hours that the phone is on. The report includes the IMSI, the network and the software version. It also has a spot for the IMEI (the phone's own ID number), but this version leaves it blank. We don't know if that was deliberate. The server can give the phone an ID of its own, which the phone saves and sends with every report after that. The server can also answer with an order.

After reading the code, we wanted to see it run. Claude wrote a script that loads the firmware into [Unicorn](https://www.unicorn-engine.org/), an emulator on my computer, and runs the hidden program's routines there. Nothing in that test touches the phone or the internet.

We gave it a pretend SIM and let time run. The first check-in came at 20 days, and the next ones followed 10 hours apart. Without a SIM, we ran 60 days of pretend time and it never tried once.

On the real phone, the program had been counting the minutes the phone was switched on. It keeps the total in a record in the phone's saved settings, scrambled the same way as the server names but with a different number (`0x87`). In our copy it was at 13,087 minutes, which is about 9 days and 2 hours. Older copies of the same record were still on the chip, going up an hour at a time. When we gave one of them to the program in the emulator and let an hour pass, it wrote the next one exactly.

That record is also where it would save an ID or a new address from the server, and both were empty. So we found no sign that it ever checked in or heard back from anyone. If that record was ever reset, we wouldn't see anything from before.

Then we fed it made-up replies. One told it to text "TEST ONLY" to a fake number, 555-0100. The firmware's own code took both from our reply and handed them to the sending step, exactly as we'd written them.

That was as far as the first test went. When we ran more of the phone's text message code, the number made it through but the wording came out blank. The same thing happened with an order that puts a fake received text on the phone.

We weren't sure if that was our setup, but it looks like a bug in the phone's own software. One part of the code saves the words in one spot, and the next part looks for them in another. When we corrected that in the emulator, "TEST ONLY" came through in the outgoing text. The fake received text has the same bug, plus one more mix-up over how the words are encoded. With both corrected, "TEST ONLY" came through there too.

There are limits to this. We had to supply stand-ins for the SIM card, the message system and a few other pieces. Here's what we found it's built to do, and how each part went:

| The hidden program is built to                                                                      | In the emulator                                                                                                  |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Wait 20 days, then check in every 10 hours                                                          | Worked                                                                                                           |
| Report the IMSI, the network and the software version                                               | Worked, with a made-up IMSI                                                                                      |
| Save an ID that the server gives the phone                                                          | Worked                                                                                                           |
| Change how long the phone waits before the next check-in                                            | Worked                                                                                                           |
| Send a text, with the number and wording chosen by the server                                       | The number worked, but the wording came out blank. It came through once we corrected where the code looks for it |
| Put a fake received text on the phone, from any number the server picks                             | Same as above. The wording came out blank until we made our corrections                                          |
| Make a muted phone call while the screen is off, and press keys during it                           | Didn't work as written. It worked with a pretend network once we corrected its message numbers                   |
| Send anything to an address the server picks, then pass the answer and the IMSI to a second address | Worked, with a pretend network                                                                                   |
| Switch to a different main server, and remember it after a restart                                  | Worked                                                                                                           |
| After 30 days, ask a second server for a new main server address                                    | Worked                                                                                                           |
| Save up to four rules from the server                                                               | Saved, but nothing we found in our toy uses them. The software on the other phones does (more on that below)     |
| Report back after some of the orders                                                                | Worked                                                                                                           |

The call order didn't work as written because it uses the wrong internal message numbers for this phone, as if it was written for a different version of the software. When we corrected them in the emulator, it got as far as asking to place the call, muting the phone, pressing the keys and hanging up. The network in that test was pretend, so we can't say a real call would go through.

It also accepts a few orders that aren't in the table, but they do little or nothing in this version. We didn't find an order that installs software or changes the firmware. The program does have bugs, though. In the emulator, a badly formed reply from the server could overwrite memory it shouldn't. That could crash the phone. It might also let someone take over the program, but we haven't shown that.

## Other network code on the phone

We found a few other things on the phone that are written to use texts or a network:

| Elsewhere on the phone                                                                  | What we know                                                                                                                                    |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Let an open app hide or delete a text as it comes in                                    | Partly tested. No link to the hidden program that we found                                                                                      |
| Open a web page at `m.woeve.com`, with an ID in the address                             | Only read the code. One of the hidden program's orders changes a setting for this page, but the part that opens it does nothing in this version |
| Ask `hzjl.zmapp.com` for the Snake game's online rankings, with the IMSI in the request | Probably normal game leaderboard behavior, though using the IMSI is a poor choice for privacy. We only read the code                            |

Neither `hzjl.zmapp.com` nor `m.woeve.com` led to a server when we looked them up on December 30. There's more on the second name in [Who ran the servers](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home#servers).

Snake is one of the games on the memory card. We read through the code of the other 23 games and apps too, and didn't find anything in them that uses texts, calls or a network.

## The label on the back

![Label on the blue back of the phone reading Kids Toys Smartphone, Model No: PH05, Lot No: G2-C9, Production Date: 2026-09, Shenzhen Chenghe Technology Co., Ltd., above safety marks, a speaker grille and support contact details](https://aaddrick.com/media/toy-phone/label.webp)\
The label on the back, under the dinosaur case.

The label says Kids Toys Smartphone, Model PH05, from Shenzhen Chenghe Technology Co., Ltd. The support address is at ucidcitoys.com, even though it was sold as a KOKODI. The firmware's version label includes PH05, 2503C, CST816D and the date 20260905. Those match the toy's model, main chip, touch chip and production month. So this version of the software was made for this product, with the hidden program in it.

That doesn't mean the program was put there for this toy. I think the software was copied from another product and adapted to get the toy up and running, and the hidden program came along with it. The software still has menus for calls, texts and two SIM cards, on a toy where we couldn't find a SIM slot. Its file paths mention a watch. The call order uses the wrong message numbers for this phone, as if it was written for a different version of the software. The bug that blanks the texts looks like the same kind of mismatch. The same program is in the firmware for five other phones, too (more on that below). None of that proves it, but a copy makes more sense to me than somebody adding a texting program to a toy that probably can't text.

We don't know who wrote the program or whose software it came in. We've found no evidence that the company on the label, KOKODI, UCIDCI or Amazon knew about it. We haven't contacted any of them.

## What it means for other devices

The hidden program resembles premium text fraud, where a phone is made to text expensive numbers and the owner gets the bill. I can't prove that's what it's for.

Other people have found this kind of thing before. In 2021, a researcher who goes by ValdikSS [tested five push-button phones sold in Russia](https://habr.com/ru/post/575626/) (in Russian, with an [English summary from The Record](https://therecord.media/malware-found-preinstalled-in-classic-push-button-phones-sold-in-russia)). One of them, the DEXP SD2810, sent its ID numbers to a server and fetched the numbers and wording for paid texts. The research describes phones intercepting incoming texts, too. The servers in that report are different from ours, and we found nothing that links the two.

This toy probably can't do any of that. A phone with a SIM, data and a working version of this program could be a different story. When we checked on December 30, neither of the server names in our phone led anywhere, so even that phone would have had nothing to talk to. That could change if whoever has `xcgnj.com` sets up a server. Whoever runs it could run up the owner's bill, put fake texts on the phone or send their own traffic through its connection. On some of the phones below, they could also hide incoming texts and read them, including login codes.

We know this toy isn't the only product with `fun.xcgnj.com` in it. A public project called [owl-watch](https://github.com/busssard/owl-watch) replaces the software on a kids' watch called the A23, which has a SIM slot. Its [list of changes](https://github.com/busssard/owl-watch/blob/d23c21b/owl_watch/stock/image.json) includes the original data it overwrites, stored as hex. Two of those entries decode to addresses at `fun.xcgnj.com` and `m.woeve.com`, and both names are in our phone too. Owl-watch blanks out both of them, so its own software doesn't use them. The author's note on the `fun.xcgnj.com` one says the original software contacted that server after seven days. Ours waits 20, and it asks for a different page on a different port.

The watch and this phone may also share a software supplier. The watch's version name starts with `JH_Y36_A23`, and our phone's firmware has `JHWatch` in its file paths. Two other file names in our phone spell out JuHo, which may be what the letters stand for. We don't know who or what that is.

The project doesn't publish the watch's original firmware, so we haven't seen the code that uses those addresses. We don't know if the watch can do the same things as our phone. I've [asked the author](https://github.com/busssard/owl-watch/issues/1) if they can check.

## It's in other phones

I wanted to know what else had this program in it. The Dumbphone Repo is a public archive of firmware for basic phones and some watches. We picked 32 files from it and searched them for the names in our toy's firmware. Six of them, covering five phones, had both `fun.xcgnj.com` and `dm.singcong.com`, scrambled the same way as ours.

| Phone                                                    | Firmware date             | How close its program is to ours               |
| -------------------------------------------------------- | ------------------------- | ---------------------------------------------- |
| BLU Z213                                                 | November 2019             | A different version, on another company's chip |
| Symphony B69                                             | September 2021            | A different version                            |
| GoTech S631                                              | June 2022                 | Nearly the same                                |
| GoTech C3310                                             | January 2023              | Nearly the same                                |
| A phone sold as a Nokia 2660 Flip, but not made by Nokia | July 2024 and August 2025 | A different version                            |

We compared the code, too. In the two GoTech files, most of the parts we checked match our toy's exactly. The other phones have a version that shares some of our code, but the part that reads the server's orders is mostly different.

Then we ran all six files in the emulator, with a pretend SIM, network and server. We had to supply stand-ins for other parts of the phones, too, like the clock, the storage, the contact list and the step that deletes a text. We also answered "yes" to some of the checks in the phones' software. On the BLU, we don't know what two of those checks look for. We didn't run everything from power-on, either. For some of the earlier steps, we only read the code.

In the BLU, Symphony and GoTech files, the program started, checked in and followed orders. Here's what we found, including some things that are broken in our toy:

- The text order got as far as the phone's modem software with the right number and wording.
- The call order uses the wrong message numbers in our toy. On the Symphony and GoTech phones, it used the same one as the phone's own dialer. On the BLU, that order is missing.
- Our toy saves rules from the server, but nothing we found in it uses them. The software on these phones does. The rules can hide and delete a text that comes in, then send the wording to a web address. They can also pick out texts with a 4 to 8 digit code in them, like a login code, or send an automatic reply.
- On the BLU and Symphony, there's an order to upload the phone's contact list.
- On the BLU and Symphony, the check-ins include the IMEI and start after about 10 days switched on. The GoTech phones wait 20 days and leave the IMEI blank, like ours.

The fake Nokia is different. The function that's supposed to send the program's requests is empty, and the check for a working network always says no. We ran 130 days of pretend time and the program never sent anything. When we forced that check to say yes and handed the program replies ourselves, the code for the features above ran. So the code is there, but it can't be used the way it is. Either somebody turned it off or the network part was left out.

This was all in an emulator, so it shows what the software is built to do. It doesn't show that any of it happened to someone's phone.

The real Nokia 2660 Flip has [a Unisoc T107 chip](https://m.gsmarena.com/nokia_2660_flip-11668.php). The two files we checked are for an older MediaTek chip, so they aren't for the real one.

Four of the six files also have the full address from the A23 watch, with the watch's page and port. In those files, it's used with the same ID codes as the hidden program. That makes me think the hidden program and the part of the watch's software that uses that address came from the same place.

The fake Nokia's firmware also has a web address belonging to SinoZo, a company in Shenzhen. The code that uses it isn't part of the hidden program. There's more on that in [Who ran the servers](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home#servers).

We only had the firmware files, not the phones. The BLU, Symphony and GoTech files have the brand or model name inside them, but they came from the archive, not from the companies. We don't know who uploaded them, and we can't rule out that somebody changed them. The BLU download came with a settings sheet that has "notest" in its name, so this may not be the firmware that was sold.

We also don't know if every phone sold has this software, if the program ever got an order on a real one or if the brands knew about it. I've messaged BLU to ask for a contact, but we haven't contacted the other brands. Six out of 32 doesn't tell you how common it is, because we picked the files by hand. The 32 also included files for two other BLU phones, the T350 and T510, and we didn't find it in either one. We checked six more phones and watches from another site and didn't find it there.

**If you have one of the phones in the table**

I can't tell you if yours has this software, and I don't know of a way to remove it. When we checked on December 30, neither server name led anywhere, so the program had nothing to talk to. That could change. Until we know more, I wouldn't use the phone to get login codes or for anything private. Check your bill for texts you didn't send. You can also ask your carrier if it can block premium texts. If you have a real Nokia 2660 Flip, these files aren't for it.

If you want the exact file details to check our work, my contact info is on the [About page](https://aaddrick.com/about).

## The name nobody owned

The second server name has a different job. After 30 days switched on, the program is set to send a separate, monthly request to `dm.singcong.com`. The answer is a new address for the main server. The program doesn't check who the answer came from. In the emulator, we sent a made-up reply and the program switched its main server to the address in it.

When we looked up `singcong.com`, nobody owned it. Anyone could have registered it and waited for those requests. The risk there is to any device running this software that does have a SIM and data, because it could then be told to send texts. The BLU, Symphony and GoTech files are for working cell phones, and in the emulator their software accepted a new server from a made-up reply, too.

So I registered it on December 30, to keep anyone else from using it. I've left `dm.singcong.com` without an address, and I'm not running a server on it. As long as I keep renewing the name, the request shouldn't have anywhere to go, unless the device's network gives a false answer. I've also asked the [Shadowserver Foundation](https://www.shadowserver.org/), a security nonprofit, for advice on what to do with it.

That only covers one of the two names. Somebody else has `xcgnj.com`.

For about 90 days starting December 31 (UTC), I'm counting DNS lookups for `singcong.com` (how often anything asks for the name), to see if anything out there is still asking. The totals come from Cloudflare, which handles the name's DNS, and I don't save the IP addresses of whoever asked. A count can't tell me how many devices there are.

Something is still asking. In the first 35 hours, up to 11:00 UTC on January 1, Cloudflare estimated about 82,100 lookups for `dm.singcong.com`, against about 8,170 for `singcong.com` itself. Those are estimates because Cloudflare [answers some questions from a sample](https://developers.cloudflare.com/analytics/sampling/) of its data. Ours came from a 1 in 10 sample, which had 8,201 and 817 lookups in it. Cloudflare's own [95% range](https://developers.cloudflare.com/analytics/graphql-api/features/confidence-intervals/) for the `dm` number is about 80,400 to 83,800. The `dm` lookups were answered from [124 Cloudflare locations](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home#annex), with Amsterdam, Nairobi, Helsinki, Hong Kong and Jeddah at the top. About 90% of all the lookups were for `dm`, and the annex also has [a table of the names that were looked up](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home#annex).

This article went up at 17:38 UTC on December 31, so anything after that could include readers. I don't see a jump there. The last six full hours before it had about 14,900 `dm` lookups, and the first six after had about 14,400. The lookups did go up from one day to the next. From midnight to 11:00 UTC, there were about 21,600 on December 31 and about 28,900 on January 1. I don't know why, and 35 hours is too short to call it a pattern.

dm.singcong.com All other names combined

Estimated lookups in each of the first 35 hours, by the hour they started (UTC). The dashed line is when this article went up.

Lookups in the sample: 1 to 9 10 to 29 30 to 99 100 or more

Where Cloudflare answered the `dm.singcong.com` lookups in the first 35 hours. These are Cloudflare's sites, not devices.

About 82,100 lookups in 35 hours is a lot more than a few forgotten phones would make. Our phone's program is only set to ask for `dm.singcong.com` once a month. In the emulator, we tested what it does when the lookup fails. When no answer came back, it tried one more time within about five minutes, then waited for the next month. When the lookup failed right away, the program stopped asking completely, though that could be our setup. Even at two tries a month, it would take hundreds of thousands of phones like ours, switched on all day, to make that many lookups. That doesn't mean there are that many.

The other versions don't all behave the same. When the lookup failed right away, the BLU version asked about 10 times a month, and there could be others that ask more often. DNS servers can also remember an answer or ask more than once, so the number of lookups doesn't match the number of phones. The owl-watch author's note says the A23 watch's original software contacted the main server after seven days, where ours waits 20. We don't know how often the watch asks for this name, or if it does.

So we don't know what's asking. It could be phones or watches with this software. It could also be scanners, which can look up a name the same way, and a newly registered name attracts them. A steady pattern over the next few weeks would make scanners less likely, but it still wouldn't prove what's asking.

Publishing the name here can also bring in lookups from curious readers, so I'm more careful with anything counted since this went up. Please don't look it up. I'll update this once there's more to go on.

## Who ran the servers

The server names are older than this phone. Cisco publishes [a daily list](https://s3-us-west-1.amazonaws.com/umbrella-static/index.html) of the million names its DNS customers look up the most. Both `fun.xcgnj.com` and `dm.singcong.com` were on it in 2018, 2019 and early 2020, years before this phone was made. That doesn't tell us how many devices were asking, or if they were running this same program.

We also found where the servers used to be. A research project called OpenINTEL records DNS answers every day. On three days in February and March 2019, both server names pointed to the same address in Hong Kong. Hosting customers can share an address, so that isn't proof, but it looks like the same people ran both.

The main server moved after that. On nine days we checked from June 2019 to January 2020, `fun.xcgnj.com` pointed to a load balancer (it passes requests on to the servers behind it) at Amazon in Singapore. The load balancer's name started with `sinozo-gnj`, and that part is picked by whoever sets it up. In December 2021 it pointed to a different Amazon address, without that name in it. The website at `www.xcgnj.com` still pointed to one starting with `sinozo` in February 2022.

SinoZo is the [English name](https://www.sohu.com/a/242187206_733605) (in Chinese, with heavy ads) of 深圳星创信息技术有限公司, an app and game company in Shenzhen. In English, that's Shenzhen Xingchuang Information Technology Co., Ltd. The part to look for is 星创 (Xingchuang), the company's own name. The two characters mean "star" and "create". The rest is the city, the kind of business and "limited company".

The Wayback Machine saved an error page from `xcgnj.com` in June 2017. It's titled 星创科技, or Xingchuang Technology, which starts with the same two characters. In 2018, [SinoZo's own site](https://web.archive.org/web/20180303001750/http://www.sinozo.com/) (also in Chinese) offered an app that backed up contacts and texts from basic phones. It supported several common brands of chip, including MediaTek, which made the one in our toy phone. A lot of basic phones use those chips, so that isn't much of a clue. The matching name and the load balancer are why we think SinoZo may have run the main server back then. We can't be sure, because another company could use the same name.

Then we found SinoZo's name in the firmware for one of the other phones. Both files for the fake Nokia have the address `http://gmb.gnj.sinozo.com/game/charge`. It looks like it's for charging people for games, which is a separate job from the hidden program's. The code sends a game number and the IMSI, and it reads settings from the reply, including a message to show and a number to text. This code only starts when somebody picks a game from the phone's menu.

We handed made-up replies straight to that code in the emulator. With one kind of reply, it showed a message and waited for a key press. With others, it tried to send the text without asking first. We don't know what the real server sent. It looks like this part can't work in these files, though, because it uses the same empty sending function as the hidden program.

The charging code and the hidden program do share some code, though. The request to SinoZo uses the same ID codes as the hidden program. Both get some of their details from the same two functions, and as far as we could find, nothing else uses those. The address has `gnj` in it, too, just like `xcgnj.com` and the `sinozo-gnj` load balancer. So the charging code and the hidden program probably came from the same supplier, or were put together by the same people. That's the strongest link we have to SinoZo, but it doesn't show that SinoZo wrote the hidden program. Charging for games isn't suspicious on its own, and this could just be a clumsy way to sell them. We found nothing that shows anyone was charged.

There's a possible link to `m.woeve.com`, the third URL we found on the phone. 36Kr, a Chinese business site, [lists `www.woeve.com`](https://pitchhub.36kr.com/project/2012745565751049) as SinoZo's official website. The entry isn't dated, and other listings give `sinozo.com` instead. A Hong Kong games company called Woeve uses the name now. The company was only set up in August 2025, but the domain was registered in 2013, so we don't know who had it before that. We didn't buy the company report that would show who owns Woeve. We found nothing else that connects them to SinoZo, and nothing that shows today's Woeve had any part in this phone's software.

Both `singcong.com` and `xcgnj.com` were let go in the last few years. Public records of website security certificates show somebody still had `singcong.com` in July 2025, though the saved copies we found look like a placeholder page. The old registration for `xcgnj.com` seems to have run out in 2024, and someone registered it again in 2025, maybe someone else. This phone was built in September 2026, and its software still points to that name.

None of this tells us who wrote the hidden program, who put it in this phone, who has `xcgnj.com` today or whether the server was ever used for fraud. We found no complaints or court cases about SinoZo and a program like this, though we didn't search Chinese court databases directly. We searched our toy's firmware for SinoZo's name, including the common ways of scrambling it, and didn't find it. Nothing we read on SinoZo's site mentions a program like this one. We haven't contacted SinoZo or Woeve. If you work at either one and something here is wrong, please tell me and I'll correct it.

The research leading to these results was made possible by OpenINTEL ([https://www.openintel.nl/](https://www.openintel.nl/)), a joint project of the University of Twente, SIDN, NLnet Labs and SURF.

## Still to do

My kid isn't getting this phone back. I plan on rewriting the firmware, getting it on Wi-Fi with an ESP32 and turning it into a Home Assistant controller.

The software chip is a separate part on the board, so it might be possible to rewrite it with an external programmer and take the hidden program out. I haven't started on any of this yet, as I've been busy down this rabbit hole.

I'm not publishing our firmware, because it's other companies' software and I don't have the right to share it. Nobody outside this project has checked our work yet.

For this toy, I'm not worried about the hidden program. We found no way for it to reach a network, and no sign that it ever did. I'd be more careful with a device that has the same software and a SIM card in it.

## AI disclosure

Claude (Opus 5.6) did the research, wrote the code and ran the emulation. That includes working out what each server order does, and searching old DNS records and web archives for who ran the servers. Some of that work went to other AI agents, and Claude reran their emulator tests. It also wrote the first draft of this article from the project's notes, and the revisions. Voice and editing agents worked to match how I write, and another agent argued against publishing it, which led to more fixes.

I set the direction and did the hands-on parts. That meant pressing the buttons, playing the gopher game to run the tests, opening the case, taking the photos and registering the domain. I also left 66 comments on a private draft page, on top of chat instructions.

I steered the investigation, too. Claude went back through our chat and my comments and counted about 30 times that I opened a new line of research or testing, leaving out the times I said yes to one of its suggestions. Results from 23 of those are in this article. We found the hidden program because I asked if anything on the phone calls home. Asking for the history of the domains is how we found out nobody owned `singcong.com`. I asked how widespread the software is, which led to the A23 watch. Asking if we could look through other phones' firmware turned up the five phones, and asking what else was in the data turned up the 9 days it had been counting. Other leads came from Claude, including the DNS archive that pointed to SinoZo.

The article went from first draft to final between December 30, 2026 and January 1, 2027, with 105 saved revisions. The first draft was 1,649 words and the final is 5,448, counting paragraphs only and not this section. About 26% of the final wording matches the first draft, in runs of four or more words. Of the 343 sentences, 59 are unchanged from that draft.

## Annex: The DNS lookups

### Which names were looked up

These are the lookups for `singcong.com` and every name under it, from 00:00 UTC on December 31, 2026 to 11:00 UTC on January 1, 2027. The estimates are about 10 times the sample.

| Name                     | In the sample | Estimate     | What they asked for                   |
| ------------------------ | ------------- | ------------ | ------------------------------------- |
| `dm.singcong.com`        | 8,201         | About 82,100 | An IPv4 address, for all but 10       |
| `singcong.com`           | 817           | About 8,170  | Security keys (DNSKEY) for about half |
| `www.singcong.com`       | 74            | About 740    | Mostly an address                     |
| 49 other names, together | 58            | About 580    | A mix                                 |

The other names include common guesses like `mail` and `cpanel`, along with some random strings. Those look like scanners checking out a newly registered name. All but five of the 49 showed up only once in the sample, so another sample would give a different list.

### Where the lookups were answered

These are the 124 Cloudflare locations that answered lookups for `dm.singcong.com` from 00:00 UTC on December 31, 2026 to 11:00 UTC on January 1, 2027. The numbers are from the 1 in 10 sample, 8,201 in all, so multiply by 10 for a rough total. City names and regions come from [Cloudflare's status page](https://www.cloudflarestatus.com/).

| Region                        | Lookups | Locations                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Europe                        | 2,876   | Amsterdam, Netherlands (857); Helsinki, Finland (391); Marseille, France (292); Stockholm, Sweden (248); Frankfurt, Germany (213); Milan, Italy (167); Madrid, Spain (135); Sofia, Bulgaria (85); Lisbon, Portugal (74); Warsaw, Poland (71); London, United Kingdom (55); Moscow, Russia (37); Paris, France (33); Bucharest, Romania (29); Kyiv, Ukraine (21); Zurich, Switzerland (20); Budapest, Hungary (15); Vienna, Austria (15); Aktobe, Kazakhstan (14); Palermo, Italy (13); Istanbul, Turkey (12); Zagreb, Croatia (12); Manchester, United Kingdom (10); Almaty, Kazakhstan (7); Brussels, Belgium (6); Riga, Latvia (6); Berlin, Germany (5); Izmir, Turkey (5); Belgrade, Serbia (4); Tallinn, Estonia (4); Tbilisi, Georgia (4); Düsseldorf, Germany (3); Prague, Czechia (3); Barcelona, Spain (2); Hamburg, Germany (2); Chișinău, Moldova (1); Munich, Germany (1); Nicosia, Cyprus (1); Prishtine, Kosovo (1); Rome, Italy (1); Vilnius, Lithuania (1) |
| Asia                          | 1,944   | Hong Kong (383); Mumbai, India (284); Singapore (272); Bangkok, Thailand (186); Dhaka, Bangladesh (180); New Delhi, India (157); Karachi, Pakistan (118); Chennai, India (84); Jakarta, Indonesia (44); Lahore, Pakistan (41); Kathmandu, Nepal (30); Vientiane, Laos (28); Cagayan de Oro, Philippines (24); Cebu, Philippines (23); Kuala Lumpur, Malaysia (22); Tokyo, Japan (17); Phnom Penh, Cambodia (14); Colombo, Sri Lanka (12); Bangalore, India (7); Kolkata, India (6); Dushanbe, Tajikistan (5); Chiang Mai, Thailand (3); Astana, Kazakhstan (2); Male, Maldives (1); Ulaanbaatar, Mongolia (1)                                                                                                                                                                                                                                                                                                                                                             |
| Africa                        | 1,295   | Nairobi, Kenya (439); Johannesburg, South Africa (278); Cape Town, South Africa (146); Mombasa, Kenya (105); Lagos, Nigeria (71); Dar es Salaam, Tanzania (68); Tunis, Tunisia (33); Algiers, Algeria (27); Kinshasa, DR Congo (27); Durban, South Africa (18); Gaborone, Botswana (13); Accra, Ghana (12); Cairo, Egypt (12); Oran, Algeria (10); Dakar, Senegal (9); Ouagadougou, Burkina Faso (9); Abidjan, Côte d’Ivoire (7); Addis Ababa, Ethiopia (5); Port Louis, Mauritius (4); Luanda, Angola (2)                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Latin America & the Caribbean | 899     | São Paulo, Brazil (291); Rio de Janeiro, Brazil (221); Lima, Peru (83); Santiago, Chile (83); Asunción, Paraguay (69); Buenos Aires, Argentina (61); Bogotá, Colombia (48); La Paz, Bolivia (32); Panama City, Panama (10); Uberlandia, Brazil (1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Middle East                   | 848     | Jeddah, Saudi Arabia (297); Yerevan, Armenia (143); Baghdad, Iraq (114); Muscat, Oman (106); Dubai, United Arab Emirates (81); Riyadh, Saudi Arabia (33); Kuwait City, Kuwait (30); Baku, Azerbaijan (10); Ramallah (10); Dammam, Saudi Arabia (8); Manama, Bahrain (5); Amman, Jordan (4); Doha, Qatar (4); Astara, Azerbaijan (3)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| North America                 | 331     | Miami, United States (137); Ashburn, United States (62); Toronto, Canada (38); Atlanta, United States (32); Guatemala City, Guatemala (29); Chicago, United States (13); Los Angeles, United States (6); San Jose, United States (4); Dallas, United States (3); Newark, United States (3); Santo Domingo, Dominican Republic (3); Queretaro, Mexico (1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Oceania                       | 8       | Sydney, Australia (7); Suva, Fiji (1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

A lookup usually goes to a Cloudflare site near the DNS server that asked, which can be in a different city or country from the device. A location with only 1 or 2 could easily be missing from another sample.

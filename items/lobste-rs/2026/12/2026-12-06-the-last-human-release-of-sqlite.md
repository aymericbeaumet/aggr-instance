---
title: The Last Human Release of SQLite
link: https://hackernoon.com/the-last-human-release-of-sqlite
source: lobste-rs
published: 2026-12-06T21:35:36Z
updated: 2026-12-06T21:35:36Z
first_seen: 2026-12-09T18:48:32.304170480Z
authors:
- hackernoon.com via ahobson
labels:
- databases
- person
summary: Comments
content: extracted
html: 2026-12-06-the-last-human-release-of-sqlite.html
remote_preview:
  url: https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-eg83e04.jpeg
extra:
  content:interactive: true
---

### D. Richard Hipp built the world's most deployed database to last for decades. In a new interview, he explains why that deliberate work is exactly what lets his tiny team keep up with the flood.

* * *

## I. The Last Human Release

The bug reports come in all day now.

They come in constantly, he says, and they keep coming while a man in his sixties sits in Charlotte, North Carolina, reading them one by one. Some days there are ten, some days twenty. On a couple of days this autumn there were more than forty. On the morning I talk to him, December 3, 2026, thirteen had already come in.

Most of them weren't written by a person.

"Something happened in the middle of October, and I don't know what," **D. Richard Hipp** tells me over a video call. "Suddenly we just got this huge onslaught." Most of the reports are "trivial little things that a human would never hit." Many aren't bugs at all; the machine has misread the documentation. "But regardless of whether they're true or false, they still have to be analyzed and classified and dealt with, and it takes time." His team used to handle three or four bugs a day.

He hasn't been away from the screen much since. "I feel like the past few months I've been at battle," he says. "… Bugs are coming in constantly, and the orc hordes are at the gate; I have to hold the line."

The line he's holding is **SQLite**, the most widely deployed database engine in the world. It runs in every iPhone and Android phone, in Chrome, Firefox and Safari, and in the flight software of the Airbus A350. Its makers estimate that more than a trillion SQLite databases are in active use. If you stopped a hundred software engineers on the street in San Francisco, maybe three could pick Hipp out of a photo lineup.

Then he tells me this.

"SQLite version 3.54.1, which is the last public release, was 100% human written. That will be the last release like that."

He has been programming for more than fifty years. The tools got better and the machines got faster, he says, "but it's still basically been the same job all 50 years. But as of three months ago, it's not."

He reaches for an old American ballad to explain it. "I feel like John Henry. You know who I'm talking about? The steel-driving man?" One man holds the drill bit while another swings the hammer, and slowly they cut the hole for the dynamite. "And then they invented the steam drill. And that job went away. … The whole LLM AI thing is the steam drill. It's changing everything."

Where it's going, he won't pretend to know. Plenty of pundits will tell you, he says, and "some of them will state with great confidence, 'This is what's going to happen.' They're guessing too. Nobody really knows. We're running this experiment together in real time."

The experiment is running at Silicon Valley speed, the speed the Valley has always loved. For most of two decades it lived by a slogan: *Move fast and break things.* It was printed on the walls at Facebook and repeated at demo days, in pitch decks and at offsites in Sonoma. It meant you ship, you iterate, you break things and fix them in production, you raise a Series B, and if the code rots in three years, well, three years is a lifetime and the code was never the point. The point was the exit.

Hipp built the opposite: software meant to last. He has promised to support SQLite until the year 2050, and he has spent a quarter century making it the kind of thing that can keep that promise. Now the fastest machines ever built are probing every corner of it at once.

The surprise is how well the slow work is holding up.

* * *

## II. The Destroyer

![USS Oscar Austin (DDG-79), the Arleigh Burke-class destroyer where SQLite was conceived](https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-2026-12-04T18:59:59.055Z-m0kf4vgyq22wc0czn3ldkkm3?auto=format%2Ccompress&w=3840)\
USS Oscar Austin (DDG-79), the Arleigh Burke-class destroyer where SQLite was conceived

*USS Oscar Austin (DDG-79). SQLite grew out of damage-control software for this destroyer, software that had to keep working after the ship took battle damage.*

Go back to the year 2000. The Nasdaq is a balloon that has started to pop, and Pets.com is about to become a punchline. Richard Hipp is not in any of it. He has a Duke Ph.D., looked at academia, found the job market saturated, and walked away to run a small consulting shop with his wife, Ginger Wyrick.

One of his clients is Bath Iron Works, the shipyard in Maine that builds destroyers for the United States Navy.

Picture the ship: the **USS *Oscar Austin***, DDG-79, an Arleigh Burke-class guided-missile destroyer, built to take a hit and keep fighting. When a pipe ruptures deep in the hull, the crew has to know which valves to close to isolate the break. Fast.

Hipp is a contractor on the damage-control software that works out those valve settings. Underneath it sits **Informix**, a big, respectable client-server database.

And sometimes the database server goes down.

When it does, the damage-control software won't run. Sailors double-click the icon and a dialog box pops up: *Can't connect to database server.* Hipp thinks about what that means: a warship whose ability to save itself depends on a separate process staying alive somewhere on a network. The software, in his words, "is supposed to be able to work if you take battle damage." A torpedo hits, the server hiccups, and nobody knows which valves to close.

*Why,* he thinks. *Why does there need to be a server at all?*

What if the database were just a **library**, code linked straight into the program, reading and writing an ordinary file on an ordinary disk? No server, no network, no administrator, no configuration. If the program is running, the database is running, because they are the same thing. There is nothing in between to fail.

On **May 29, 2000**, the first code goes into the repository. From its first line, it was software that was not allowed to break.

* * *

## III. All the Money in the World

Then he gives it away.

He doesn't use the GPL, MIT or Apache. He puts SQLite into the **public domain**, which almost nobody does: anyone can copy it, sell it or strip it for parts, with no attribution and no royalty. He did it because it was the simplest thing to do. Later, in a rare unguarded moment, he admitted that if he had known what this would become, he "might have been seduced by the love of money and tried to license it."

He didn't know. So instead of a fortune, he got a trade.

**Motorola** wants SQLite inside a new cell-phone operating system and needs some enhancements. Hipp comes up with a price, **$80,000** "or something like that," and he thought it was "a quote for all the money in the world." Motorola takes the deal. He brings in three colleagues and learns the lesson that will shape the rest of his life: you can give the work away and still make a living maintaining it. "Beginning in 2008," he said, "SQLite is all I do."

The code is free. Looking after it is not. Hipp likes a line he didn't coin: there's "free as in speech," there's "free as in beer," and there's **"free as in puppies."** "When somebody gives you code, that's like a free puppy," he tells me. "It didn't cost you to acquire the code, but it sure costs you a lot to maintain it long-term."

So SQLite is **open source, not open contribution**. "The folklore on the internet is that SQLite does not accept contributions from the public," he says. "Which is approximately true." You can contribute, but there's paperwork to prove your work is in the public domain, and the patch had better be important, "and/or you need to promise to be around here to support it long-term." Every code author, along with a representative of their employer, signs a **physical affidavit** dedicating the work to the public domain. The originals sit in a **fire-safe** at the offices of Hwaci, Hipp's company, in Charlotte.

For nervous corporate lawyers, Hwaci sells a **Warranty of Title** certifying who wrote the code. That, plus support contracts and consortium memberships, pays for the work. There's no venture capital, no board, no investors asking where the hockey stick is. The people who pay are the ones who most need the thing never to break.

* * *

## IV. Under a Megabyte

![The layered architecture of SQLite: from SQL text down through the virtual machine to the B-tree and the file system](https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-2026-12-04T18:59:59.056Z-it7u8pz2i0u2xlkg8rtqo6t3?auto=format%2Ccompress&w=1920)\
The layered architecture of SQLite: from SQL text down through the virtual machine to the B-tree and the file system

*SQLite's layered architecture. SQL is tokenized, parsed and compiled into bytecode, which runs on a virtual machine above the B-tree, the pager and the operating system.*

The modern software world runs on **bloat**. Phone apps weigh tens or hundreds of megabytes, and nobody seems to mind.

SQLite, a complete relational database engine with transactions, indexes, triggers and a SQL compiler, compiles to about **860 kilobytes** when built for size. "We keep track of it closely," Hipp says.

Some of his customers keep track of it even more closely. In the flip-phone era, the phone makers would call: "Dude, this is over 200 kilobytes. Can you make it smaller?" Today it's the smartwatch engineers: "Richard, you got to watch the growth on this, man."

So he watches. Every proposed change gets the same test: how many bytes of machine code did it add? Full Unicode case folding, for instance, would need lookup tables "larger than the entire SQLite library itself," so SQLite does only ASCII by default. If you need more, you can link in the ICU Unicode library, which is "literally an order of magnitude larger than SQLite," and carry that weight yourself.

He has also learned what saying yes costs. Ask him which features he regrets, and he has answers ready. **Shared-cache mode**, built in the 2000s for a phone customer (Symbian or Motorola; he no longer remembers which) so a flip phone could look up a caller's picture while the database was busy. "They were willing to pay us money. I said, 'Oh, sure, yeah, whatever,'" he says. "I regret doing that." And **UTF-16** text encoding, which he supports and can't stand: "Our lives would be so much better if it were 100% UTF-8."

Features that paying customers insist on, but that he won't carry on the main line forever, get parked on a branch or in an extension: **WAL2**, which alternates between two write-ahead log files; `BEGIN CONCURRENT`, which lets writers work in parallel. Even full-text search began as an extension. Google asked for it in the early 2000s, before Chrome existed, and Hipp guessed it would take several tries to get right. "And sure enough," he says, "we're on version 5."

Inside, the code is built like good joinery: every piece carries a load and nothing is decoration. Hipp even wrote his own parser generator, **Lemon**. Nothing is clever for its own sake. It is written to be read decades from now by someone else.

* * *

## V. A Year of Sixty-Hour Weeks

Then come the bug reports, and the airplane people.

Google ships **Android** with SQLite at its core. Suddenly the little library from Charlotte is running on millions of devices with different chips, different flash memory and different power-failure habits. At that scale, a bug that shows up once in a billion operations shows up every day. "They were getting crashes constantly," Hipp recalled.

Around the same time, the avionics maker **Rockwell Collins** introduces him to **DO-178B**, the quality standard for software that flies. "Look here. This is my copy, and look how thin it is," he tells me. Other quality standards, he found, were "a bookshelf full of text, cross-referenced every which way, and totally undigestible." This one he could learn. (The current version, DO-178C, costs hundreds of dollars. "I'm too stingy to pay for it," he says.)

He commits SQLite to the standard's strictest testing requirement: **100% MC/DC**, Modified Condition/Decision Coverage, and it is brutal. It isn't enough for every line of code to run in a test. Every condition inside every decision has to be shown to **independently** change the outcome. Every `&&`, every `||`, proven to matter on its own.

It took **"a year of 60 hour weeks."** Picture the seasons turning outside the window in Charlotte while one man writes test after test, trying to corner every logical path through a database engine the way a mathematician corners every case in a proof.

There was a business plan behind it, too. Hipp thought he would package the DO-178B paperwork and sell it to aerospace companies. "That didn't really work out," he says. But the tests themselves paid off in a way he hadn't planned. "Once we got to that point," he said years ago, "we stopped getting bug reports from Android." They didn't slow down. They stopped.

By the project's own count, about **156,000 lines** of production C are checked by about **92 million lines** of test code and scripts, roughly 590 to one. Hipp is careful about that number: "a lot of that 600 lines is data." Count only the procedural test code, he says, and the multiple "is probably in the range of double digits." Either way, the tests dwarf the product. They fail memory allocations one by one, fail the disk mid-write and pull the plug mid-transaction, and the requirement never changes: **no leaks, and no corrupted database.**

Years ago, Hipp gave the keynote at the annual Postgres conference. The two projects are friendly; they solve different problems. He went with a question: Postgres doesn't have a test suite like SQLite's, so how does it keep its quality? What he found was a different strategy. "They just change things very slowly, and they have a huge army of developers looking at every single change," he says. "And hey, that works for them, and that's great, and I'm happy for them. But here, it's mostly just me and Dan looking at it."

A small team can't afford an army of reviewers. So it built tests instead.

* * *

## VI. Forty Years at Thirty Thousand Feet

![An Airbus A350 XWB. SQLite runs in its flight software, and support is pledged through 2050](https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-2026-12-04T18:59:59.057Z-oxa2j9bdhxz9h03605457i2y?auto=format%2Ccompress&w=3840)\
An Airbus A350 XWB. SQLite runs in its flight software, and support is pledged through 2050

*An Airbus A350 XWB at the ILA Berlin Air Show, 2016. In 2010, Airbus asked Hipp to support SQLite for the airframe's 40-year life.*

Then Airbus calls.

It's 2010, and Airbus is designing the **A350**. Hipp tells the story like a punchline. "They called me up and said, 'Can you support SQLite for the life of the airframe?' 'How long is that?' '40 years.' 'Sure, why not?'"

That's where the date comes from. Today the SQLite website says it plainly: "The intent of the developers is to support SQLite through the year **2050**," with the file format and the C API kept **fully backward compatible**.

What SQLite actually does on the plane, Airbus doesn't say. Hipp's understanding is that modern airliners keep a running list of everything wrong with the aircraft — "there's always something wrong with an airplane like that. Always." — and print it out for the maintenance crews after landing. That list of faults, he believes, lives in SQLite. He suspects the FAA's distribution of NOTAMs, the safety notices pilots check before every flight, runs through it too, though he isn't sure how. "So I love it," he says.

Airbus's support contract ran two or three years, he thinks. Hipp doesn't mind. "They got it working and it works, and they didn't have any trouble." He imagines they're still flying the original copy. That's how avionics works. "Don't change a thing," he says. "If it works, you don't mess with it."

In Silicon Valley, where frameworks are lucky to last four years, a forty-year commitment is close to unthinkable. In Charlotte, it changed how everything gets decided. Every new feature now carries a twenty-five-year mortgage: is it useful today, and are we willing to maintain and test it every day until 2050? Usually the honest answer is no. The Valley measures progress by what you add. Hipp measures it by what you refuse to add.

* * *

## VII. Everything on His Back

![A backpacker on a mountain trail, carrying everything they need](https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-2026-12-04T18:59:59.057Z-jjndykysmxpnz822oos286ev?auto=format%2Ccompress&w=3840)\
A backpacker on a mountain trail, carrying everything they need

*A backpacker in Alaska's Tongass National Forest. "Freedom means taking care of yourself," Hipp says.*

Look at Hipp's tools and you start to see the shape of the man.

His parser generator: he wrote it. His bug tracker: he wrote it. His web server, which serves sqlite.org: he wrote it. His version control system, **Fossil**: he wrote it, because he found Git "a perfectly atrocious version control system for working for SQLite." Fossil has no rebase command, on purpose; it records what actually happened, wrong turns included.

The whole SQLite world rests on a C compiler, the standard C library and almost nothing else. A dependency is a door someone else can lock from the outside, and something meant to last until 2050 can't rely on things that might not.

On a podcast years ago, he explained it with an image you wouldn't expect from a database engineer: "Freedom means taking care of yourself." He was talking about backpackers, people who go on long hikes "where they carry everything they need on their back and they talk about how freeing that is because they are taking care of themselves."

The team is as lean as the toolchain. SQLite has six committers, and "really three of them are active," Hipp says. "So it is a small team. And that's deliberate." Most of the major bugs go to him and **Dan Kennedy**, who has worked with him since 2003 or 2004.

He knows it's partly temperament. "I would not do well pair programming with another person," he says. "I love people, but leave me alone when I'm coding. Put me in a room by myself, push pizzas under the door, leave me alone." In graduate school, there was a programming contest: six problems, two hours, contestants in pairs. There was an odd number of students, so Hipp worked alone.

"I won," he says. "I think that's telling."

* * *

## VIII. The Onslaught

![The Chromium logo](https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-2026-12-04T18:59:59.617Z-dynbp08g1s1my9gyc8awqjzl?auto=format%2Ccompress&w=1920)\
The Chromium logo

*The Chromium logo. In 2018 the Magellan flaws in SQLite exposed Chromium-based browsers such as Chrome, Opera and Brave.*

Careful work isn't the same as perfect work, and SQLite has been cracked before.

In December 2018, **Tencent's Blade Team** disclosed a set of flaws it named **Magellan**. They lived in **FTS3**, an early version of the full-text search extension Google had asked for. Crafted data in its hidden index tables could make an integer overflow and the code write past the end of a buffer. The bug was SQLite's own; **C**, which doesn't check where a write lands, turned it into a weapon. Because Chromium let web pages run SQL directly, a single malicious page could potentially reach billions of browsers. SQLite **3.26.0** shipped the fix on December 1, 2018, Google pushed it into **Chrome 71** three days later, and Hipp's team added a "defensive" switch against similar attacks.

Notice where the flaw was hiding. FTS3 had already been superseded by FTS5, but it was still in the tree, kept "for compatibility." That's the price of a promise never to break anyone's software: old code stays alive, and old code is where attackers go looking.

In 2018, finding Magellan took a team of skilled human researchers. In 2026, the machines go looking everywhere at once. Hipp first noticed AI-generated bug reports in the spring. "We were able to keep up fine," he says. Then came October. On the morning we talk, maybe as many as half of the thirteen new reports needed no code change at all. One was against an extension that had sat in the source tree for years: "not tested, not supported," written because "some customer years ago asked us to write something for them, and we did it and stuck it in the source tree and forgot about it." Others probe "language features that no human would ever think to do. It's just mind-boggling what these AIs can come up with."

There are two ways to answer a threat like this.

One is to start over. **Turso**, a venture-backed startup, is rewriting SQLite from scratch in **Rust**, a memory-safe language in which a Magellan-style overflow would most likely crash the program instead of handing it to an attacker. Turso is also building concurrent writes into its main engine. In October 2026, **Supabase** announced it would acquire Turso, alongside $150 million in new funding. The SQLite developers' position is posted on their website, on a page called *Why Is SQLite Coded In C*: a rewrite "would probably introduce far more bugs than would be fixed," and Rust should first "stop changing so fast, and move further toward being old and boring."

The other answer is the one Hipp started building nearly two decades ago: test everything, all the time.

"I think the fact that we do have 100% MC/DC has helped immensely," he says. He's careful to call this his impression, not a study. "We can fix a bug and then run all the tests, and if they all pass, and we have 100% MC/DC, that means there's a high probability that we didn't introduce three more bugs in the process of fixing that one." That, he thinks, is a problem other organizations have: "You fix one bug and introduce two or three more."

Hwaci has bought big machines with lots of cores. A full-coverage regression run takes about **thirty seconds**. Without that, he says, keeping up with twenty bug reports a day would be impossible.

The year of sixty-hour weeks was an investment. Nearly two decades later, it's paying off.

* * *

## IX. The Steam Drill

![The John Henry statue in front of the Great Bend Tunnel in Talcott, West Virginia](https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-2026-12-04T18:59:59.616Z-n2htv7s4akfwdmgz8xl9m9ic?auto=format%2Ccompress&w=3840)\
The John Henry statue in front of the Great Bend Tunnel in Talcott, West Virginia

*The John Henry statue outside the Great Bend Tunnel near Talcott, West Virginia, where legend places his race against the steam drill.*

In the ballad, John Henry beats the steam drill and dies with his hammer in his hand. Hipp has made a different choice. He has started using the machine himself.

The tests can tell him whether a fix is safe. They can't write the fix. To keep up, Hipp and his team now hand bug reports to AI agents. "I say, 'Hey, look at this bug report. Tell me what you think.' And it'll propose a patch and some test cases. But then I'll push back. I say, 'Well, is that the right way to do it? What about this other way?' And 'Oh, I didn't think of that.'" He usually goes back and forth several times before it's right. A typical patch is one or two lines of code, with thirty or forty lines of new tests, and the agents, he says, "are very good at writing that test code."

That same morning, a report came in against one of those forgotten, undocumented extensions. "I gave it to Claude, Claude came up with a solution in two minutes, I checked it in."

Supervision is not optional. "We tried letting them run open-loop; that did not work out well," he says. Left alone, agents produce what someone on X that morning had called "a ball of mud." "That may have been a euphemism," Hipp adds. "Tightly supervised, they're very, very helpful." The team now gets through about twenty bugs a day.

He doesn't trust them, though. The agents run only on throwaway virtual servers in the cloud that hold no passwords, no customer data and nothing proprietary. "It could die tomorrow, it doesn't matter; we'll just bring up a new one," he says. "Maybe I need to be wearing a tinfoil hat, but I just don't trust the agents."

Every agent patch also gets the old checks. When a fix comes back, one of the first things Hipp does is measure how many bytes of machine code it added. Dan Kennedy has put a new vector-search extension into the source tree before it's finished, partly so that "the robots will see it and find bugs for us."

And the public-domain promise, guarded for twenty-five years with signed affidavits in a fire-safe, now has a new chapter. "We are operating under the assumption that agentic code is public domain," Hipp says. "That's untested legal ground; that's what we're going with." His standard for the code itself is strict: "You cannot tell which part is written by us and which part is written by the agents. If you can tell, then we have not done it right."

Then he says the thing a man who promised to keep going until 2050 doesn't usually say out loud.

"Anytime now, you might be able to type it in the Claude prompt: 'Write me a clone of SQLite that is smaller, faster, has fewer bugs, and has this extra cool feature that I want.' And it'll just do it. And at that point, I think my job is done, right?" Maybe it would cost a thousand dollars in tokens. Maybe it would be this time next year. "Am I going to keep going through the year 2050 before that happens? It's not clear to me."

There's a question underneath that, and nobody can answer it yet. If a machine ever does write a better SQLite, it will have learned from somewhere. For twenty-five years the code, the tests, the documentation and the reasoning behind each decision have been public, free to anyone, owned by no one. Knowledge given away has a way of compounding, the way the printing press compounded what people knew. It may turn out that SQLite's greatest gift wasn't the database. It may be that SQLite taught its successors how a database should be built.

Or the hand-built, hand-tested original may simply keep running, the way Airbus's copy does. Hipp, true to form, won't predict. For now, he insists, the agents need a human in the loop. "I could be wrong," he says, "and maybe next year I will be."

* * *

## X. Hot Water

![The Charlotte, North Carolina skyline, home of Hwaci and SQLite](https://hackernoon.imgix.net/images/bI3BzyBanbVxEZqmLV7jRnw6d9o2-2026-12-04T18:59:59.565Z-llscfpbph3f4s3jp4uql4xjj?auto=format%2Ccompress&w=3840)\
The Charlotte, North Carolina skyline, home of Hwaci and SQLite

*Charlotte, North Carolina, at night. SQLite is maintained here by Hwaci, a small company with no venture capital behind it.*

The fight has cost him. This time last year, Hipp was running thirty or thirty-five miles a week. "Now I'm doing well to get 20; it's usually more like 15." He doesn't follow the news. He and his wife Ginger don't own a television; maybe they watch a YouTube video or two before bed. In the mornings he searches Twitter for "SQLite," just to get a sense of what people are saying. He has told Ginger that the current pace is unsustainable.

But the reports are slowing, and they're getting stranger, which he takes as a good sign. "Knock on wood," he says. Later in our conversation, he sounds more confident: "Lately I'm beginning to think the lines will hold, and that we will be able to prevail against the onslaught. That's not completely settled, but it's looking hopeful."

I ask him about the Valley, about the founders who want fame and money and move fast and break things. He is fairer about it than you might expect. "There is merit in that," he says. For two decades he laughed at Elon Musk. Build a car out of laptop batteries? Land a rocket booster back on its launch pad? He studied control systems, and he knew how hard that was. "I've learned not to second-guess Elon," he says, "because he's made me eat crow so many times."

"But there's also something to be said for stability," he goes on, "for things that need to last, for things that are timeless, that are just there and just work."

At one point he asks me about my morning.

"You got up, maybe you showered, maybe you just turned on the spigot and got running hot water. Potable hot water. What an incredible miracle! Have you ever thought how amazing that is? Who in the history of the world has had hot running water at the twist of a knob? The height of luxury! Unspeakable luxury!"

Nobody thinks about it, he says, "until your hot water heater goes out, then you think about it! Oh man, do you ever think about it. I want SQLite to be the same thing. It's just there, you use it, and you never even think about it. It just does its job and doesn't give trouble."

The plumbing behind the wall can change. You can replace the tank with a tankless heater, and nobody at the sink will ever know. "You just turn the knob and it comes out. That's all that matters to them." What you don't want, he says, is for the spigot "to go fast and break things. You just want hot water in the morning."

Sometimes he goes out in public and looks around at all the people on their phones, every one of them, almost certainly, running his code.

"Here I am walking amidst them," he says, "and they do not even know that I'm here."

* * *

*Note: This profile draws on the author's video interview with D. Richard Hipp on December 3, 2026, as well as Hipp's earlier public interviews, the SQLite project's documentation and published reporting. Quotations from the December 2026 interview are presented in the present tense ("he says," "he tells me"); quotations from earlier interviews are in the past tense. Scenes from SQLite's history are reconstructed from those sources.*

* * *

#### References

1.  Interview with D. Richard Hipp by the author, video call, December 3, 2026
2.  The Untold Story of SQLite – CoRecursive Podcast, [https://corecursive.com/066-sqlite-with-richard-hipp/](https://corecursive.com/066-sqlite-with-richard-hipp/?ref=hackernoon.com)
3.  Why SQLite succeeded as a database, with Richard Hipp – The Changelog #201, [https://changelog.com/podcast/201](https://changelog.com/podcast/201?ref=hackernoon.com)
4.  Dr Richard Hipp, Geek of the Week – Simple Talk, Redgate, [https://www.red-gate.com/simple-talk/opinion/geek-of-the-week/dr-richard-hipp-geek-of-the-week/](https://www.red-gate.com/simple-talk/opinion/geek-of-the-week/dr-richard-hipp-geek-of-the-week/?ref=hackernoon.com)
5.  D. Richard Hipp – Wikipedia, [https://en.wikipedia.org/wiki/D._Richard_Hipp](https://en.wikipedia.org/wiki/D._Richard_Hipp?ref=hackernoon.com)
6.  SQLite – Wikipedia, [https://en.wikipedia.org/wiki/SQLite](https://en.wikipedia.org/wiki/SQLite?ref=hackernoon.com)
7.  Most Widely Deployed SQL Database Engine – SQLite, [https://www.sqlite.org/mostdeployed.html](https://www.sqlite.org/mostdeployed.html?ref=hackernoon.com)
8.  About SQLite, [https://www.sqlite.org/about.html](https://www.sqlite.org/about.html?ref=hackernoon.com)
9.  Why SQLite Uses Bytecode, [https://www.sqlite.org/whybytecode.html](https://www.sqlite.org/whybytecode.html?ref=hackernoon.com)
10. How SQLite Is Tested, [https://www.sqlite.org/testing.html](https://www.sqlite.org/testing.html?ref=hackernoon.com)
11. TH3 – SQLite, [https://sqlite.org/th3.html](https://sqlite.org/th3.html?ref=hackernoon.com)
12. Well-Known Users of SQLite, [https://www.sqlite.org/famous.html](https://www.sqlite.org/famous.html?ref=hackernoon.com)
13. Long Term Support – SQLite, [https://www.sqlite.org/lts.html](https://www.sqlite.org/lts.html?ref=hackernoon.com)
14. SQLite Copyright, [https://www.sqlite.org/copyright.html](https://www.sqlite.org/copyright.html?ref=hackernoon.com)
15. SQLite Pro Support, [https://www.sqlite.org/prosupport.html](https://www.sqlite.org/prosupport.html?ref=hackernoon.com)
16. Fossil Versus Git – Fossil SCM, [https://fossil-scm.org/home/doc/tip/www/fossil-v-git.wiki](https://fossil-scm.org/home/doc/tip/www/fossil-v-git.wiki?ref=hackernoon.com)
17. Magellan: Remote Code Execution Vulnerability in SQLite Disclosed – Tenable, [https://www.tenable.com/blog/magellan-remote-code-execution-vulnerability-in-sqlite-disclosed](https://www.tenable.com/blog/magellan-remote-code-execution-vulnerability-in-sqlite-disclosed?ref=hackernoon.com)
18. SQLite bug impacts thousands of apps, including all Chromium-based browsers – ZDNet, [https://www.zdnet.com/article/sqlite-bug-impacts-thousands-of-apps-including-all-chromium-based-browsers/](https://www.zdnet.com/article/sqlite-bug-impacts-thousands-of-apps-including-all-chromium-based-browsers/?ref=hackernoon.com)
19. CVE-2018-20346 – Debian Security Tracker, [https://security-tracker.debian.org/tracker/CVE-2018-20346](https://security-tracker.debian.org/tracker/CVE-2018-20346?ref=hackernoon.com)
20. Re: Magellan and the defensive flag – sqlite-users mailing list, December 2018, [https://mail-archive.com/sqlite-users@mailinglists.sqlite.org/msg113218.html](https://mail-archive.com/sqlite-users@mailinglists.sqlite.org/msg113218.html?ref=hackernoon.com)
21. Why Is SQLite Coded In C – SQLite, [https://sqlite.org/whyc.html](https://sqlite.org/whyc.html?ref=hackernoon.com)
22. Meet Turso, a Rust-Based Evolution of SQLite – OpenReplay Blog, [https://blog.openreplay.com/turso-rust-sqlite-evolution/](https://blog.openreplay.com/turso-rust-sqlite-evolution/?ref=hackernoon.com)
23. Supabase Is Acquiring Turso – Supabase Blog, [https://supabase.com/blog/supabase-is-acquiring-turso](https://supabase.com/blog/supabase-is-acquiring-turso?ref=hackernoon.com)

#### Image Credits

1. D. Richard Hipp, 2009 – D. Richard Hipp, CC BY 2.0, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:D._Richard_Hipp,_2009年.jpg](https://commons.wikimedia.org/wiki/File:D._Richard_Hipp,_2009%E5%B9%B4.jpg?ref=hackernoon.com)
2. USS Oscar Austin (DDG 79) – U.S. Navy photo by MCSA Matthew D. Williams, Public domain, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:USS_Oscar_Austin_(DDG_79).jpg](https://commons.wikimedia.org/wiki/File:USS_Oscar_Austin_(DDG_79).jpg?ref=hackernoon.com)
3. SQLite Architecture – SQLite code authors, Public domain, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:SQLite_Architecture.svg](https://commons.wikimedia.org/wiki/File:SQLite_Architecture.svg?ref=hackernoon.com)
4. Airbus A350-941 F-WWCF, ILA Berlin 2016 – Julian Herzog, CC BY 4.0, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:Airbus_A350-941_F-WWCF_MSN002_ILA_Berlin_2016_23.jpg](https://commons.wikimedia.org/wiki/File:Airbus_A350-941_F-WWCF_MSN002_ILA_Berlin_2016_23.jpg?ref=hackernoon.com)
5. Backpacking Deer Mountain, Tongass National Forest – USDA Forest Service Alaska Region, Public domain, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:Backpacking_Deer_Mountain-Tongass-AMB-007_(52503134525).jpg](https://commons.wikimedia.org/wiki/File:Backpacking_Deer_Mountain-Tongass-AMB-007_(52503134525).jpg?ref=hackernoon.com)
6. Chromium logo – The Chromium Authors, Public domain, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:Chromium_Logo.svg](https://commons.wikimedia.org/wiki/File:Chromium_Logo.svg?ref=hackernoon.com)
7. John Henry statue and the Great Bend Tunnel – NPS photo by Dave Bieri, Public domain, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:John_Henry_statue_and_the_Great_Bend_Tunnel.jpg](https://commons.wikimedia.org/wiki/File:John_Henry_statue_and_the_Great_Bend_Tunnel.jpg?ref=hackernoon.com)
8. Charlotte night skyline, 2016 – Nan Palmero, CC BY 2.0, via Wikimedia Commons, [https://commons.wikimedia.org/wiki/File:Charlotte_night_skyline_2016.jpg](https://commons.wikimedia.org/wiki/File:Charlotte_night_skyline_2016.jpg?ref=hackernoon.com)

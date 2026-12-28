---
title: Playing chess with Astra and Fable
link: https://alexandershov.github.io/playing-chess-with-astra-and-fable/
source: hnrss-org
published: 2026-12-28T08:31:20Z
updated: 2026-12-28T08:31:20Z
first_seen: 2026-12-28T19:57:41.874853745Z
authors:
- NigelTufnel
content: extracted
html: 2026-12-28-playing-chess-with-astra-and-fable.html
---

## Introduction

I fucked your mom.

Now that you know that this post was not written by an LLM, we can both relax: I will write this post like it's early 2022, so you can read it like it's early 2022.

One honest caveat more thing though — (hell yeah that was an em-dash) since part of my experiment was asking LLMs to analyze chess games, it will contain some LLM-generated text with the chess analysis. All of this text will be preceded by "Astra/Fable wrote ..." and this text will be blinking for an extra annoyance.

With that out of the way, let's get to the real introduction.

## The Real Introduction

Are LLMs intelligent? I don't know, but let's find out.

Chess is an interesting benchmark to probe LLM capabilities: it's a rich source of novel and easily verifiable situations that are not in the training set. It's also fun. I also hope that labs don't invest heavily in benchmaxxing chess.

In this post I will play five games with Astra 6.2, then play five games with Fable 5.2 (math aficionados among the readers can quickly notice that it's ten games in total) and then analyze those games with LLMs (and Stockfish to compare notes).

Based on these ten games I will make grandiose conclusions about the capabilities of LLMs, fate of human race, and maybe even about the future of software engineering as a profession. I can do this because ten games is a statistically significant amount - ten is a round number.

My setup for this experiment was: Astra 6.2 running on xhigh reasoning and Fable 5.2 running on high. Fable was too expensive on max (I've spent several dollars on six moves) and since litellm has quite peculiar setup (I'll get to that later) I settled on high. Time control was essentially infinite.

Disclaimer: although I use LLMs a lot (like, *really* a lot) at my day job, on a spectrum between "Anti-AI" and "Pro-AI" I'd put myself closer to "Sam Altman is a child of Satan", so take everything I say with a grain of salt.

Let's jump right into action.

## Dramatis Personae

- Me: software engineer by day and rusty ~2100 (FIDE classical) and ~2300 (lichess/\*\*\*\*\*.com blitz) chess player by night.
- Astra 6.2 xhigh: Large Language Model skillfully coded by Sam Altman.
- Fable 5.2 high: Superhuman-level Artificial Intelligence that cannot consistently follow the rules of a simple board game.

## Act 1 or (Whoops)

Although I was very rusty (I haven't played a rated game of chess of *any kind* in almost two years) I expected to bulldoze through those stupid LLMs. Boy, was I wrong.

Here's my first game with Astra:

On top of being very rusty I've made a dumb decision to enter Marshall/Anti-Marshall complex in Ruy Lopez, which was never my main or even my secondary weapon.

Of course Astra have chosen the most annoying line in Anti-Marshall. During the course of the game it made some inaccuracies, but nothing serious, and I played terrible. My knight maneuver Na5-Nb7-Nc5-Nb3-Na5 was something straight out of Laurel and Hardy.

I was expecting blunders from Astra, but I didn't get any, and at 26\. Nf5 I said "Ni huya sebe!" out loud.

Next game I was playing white, I went for the Evans Gambit.

That was a satisfying win. Astra messed up in the opening, then put up a lot of resistance, but eventually crumbled apart.

Since I felt that I was at the limit of my abilities, I decided to give myself a week to unrust myself (by solving puzzle rush and playing blitz) and meanwhile play 5 games with Fable which is supposed to be a weaker opponent.

## Act 2 or (Fable)

I've built my own setup to connect LLMs to chess GUI (I'll get to that later) and part of the prompt was Return the move in UCI format (like e2e4), because LLM output went straight into the UCI-compatible GUI.

Instead of simply responding e2e4 on a first move, Fable immediately started blabbering and vomited the following text:

> e2e4
>
> This is the starting position, so there is no single provably best move; I'm choosing the king's pawn opening, which takes the centre and opens lines for the queen and bishop

I've rolled my eyes and thought something like "shut the fuck up and just play the damn game". That was like the early days of LLMs when they were afraid to directly answer innocent queries like "recommend 10 best movies of 2020s".

Obviously this text had crashed the GUI, so I've added Don't return anything else except for the best move, your output will be fed directly into UCI-compatible GUI. to the prompt. After this we've played the following game:

Fable allowed Marshall Attack, made 20 theoretical moves and then collapsed. It ended the game in style by making an illegal move - it responded g1 instead of f2g1. Following the rules of chess in general is not very complicated and UCI protocol is [quite simple](https://www.wbec-ridderkerk.nl/html/UCIProtocol.html), but Fable struggled with this in every game.

Next game I was playing white, it was my usual Evans Gambit.

By some bizarre coincidence Fable choose the same line as Astra in our second game - the first eleven moves were the same. It also made the same dumb maneuver Be6-Bd7 (although in a slightly different way).

The game ended prematurely: after Re8+ Fable responded with e8d7 instead of c8d7. I judged it as a loss (and Fable indeed have a losing position here), truth to be told I was too lazy and didn't want to play out a dull endgame with:

1. an extra piece
2. a total idiot who can't follow the rules

The next game was in our favourite Marshall.

Similar story as in our previous Marshall game: 20 moves from the book, and then a blunder. Here it blundered mate in one.

On a move 24 it responded with

> f4e3 Wait, that is not a legal move for White — correcting: e3f4

"Wait?" Can you please return the legal move without self-reflection? But at this point I was already sufficiently invested in this project, so I continued to play.

It's interesting that Fable struggled with following the UCI format mostly in bad positions.

After the game I asked Fable to analyze it (game text didn't contain the last mating move) and I got this pearl:

> 24...Re2?? was the decisive mistake. It left the d6 bishop hanging, and the rook on e2 created no real threat.

It just didn't see that I threaten mate in one and was confidently shitting on me with the "decisive mistake"! To be fair 24..\. Re2 was indeed a mistake, but Fable needed to give up its queen for a rook and a bishop to exploit that.

At game 4 I started playing completely relaxed and like a total clown (19\. Nf5 what the hell was that?). It was still enough to win:

I played badly, but Fable ... Five times it was not able to follow the rules. Is it that hard for AGI to follow rules of chess and UCI protocol?

- Exhibit A, move 14: c8c5 Wait — correcting to the intended move for the bishop on b4: b4c5
- Exhibit B, move 17: d7... f6d7.
- Exhibit C, move 39. It tried to play f8f8. Interesting choice to move from f8 to ... f8, especially considering that black has no pieces at f8.
- Exhibit D, also move 39! It tried to play a8f8, Interesting, rook jumps over the bishop.
- Exhibit E, you guessed it, also move 39! It tried to play a8f8 one more time. Fable attempted to make an illegal move on move 39 three times! Finally it succeeded by playing 39..\. Bd7. I played this game the next day after the Rieman Hypothesis fell. And here I am trying to coerce AGI into following the rules of chess!

In our final game with Fable I went for the Sicilian:

I misplayed the opening (ahem, I meant to say I was completely lost), but Fable quickly lost all of its advantage, got a losing position, and finally blundered a piece.

At move 19 I was once again asked to "wait" when "illegal move, wait, the right move is ..." made a comeback. In the post-game analysis Fable proposed:

> 18...g6 (yours, inaccuracy): This weakened the dark squares around your king when you had no dark-squared bishop, and gave me Qf4–f6. 18...O-O looked safer.

18..\. 0-0 indeed looked safer but it had one problem: it loses the queen to 19\. Bh7+

This concluded my match with Fable, final score is 5-0.

## Intermezzo or (Low-Level Programming in 2026)

As I mentioned I'm a software engineer by day, so I wrote the glue code that connects LLMs to the chess GUI.

I'm quite fond of the low-level programming, and to be as close to the metal as possible I've decided to use Python instead of English. I don't write code by hand at my day job, so I thought it would be good to try that at home.

And you know what? Writing code by hand is not so bad! It's fun! You learn new things! E.g. I've learned that [task groups](https://docs.python.org/3/library/asyncio-task.html#task-groups) in asyncio are pretty awesome! I've learned how [UCI protocol](https://www.wbec-ridderkerk.nl/html/UCIProtocol.html) works! I've learned how to read stdin asynchronously. And I just loved, loved the UX of [uv](https://docs.astral.sh/uv/). I wouldn't experience those things by just clauding it.

I actually went almost LLM-free in this project. I didn't even use LLMs as a "better search engine" (which it definitely is). Instead, I googled (adding *-ai* to my queries) and stackoverflowed like our grandfathers did.

The only time I used LLM in this project was to review the code (just once! pinky promise!) at the very end. This code review found two bugs ([first](https://github.com/alexandershov/bagirov/commit/b86edb45d78fac3e82dfeb058de2fa3a5a8cf464), [second](https://github.com/alexandershov/bagirov/commit/909c5895ef302e732949f54889a06df84c3d252c)). Nobody's perfect.

I like to live dangerously, so for interacting with LLM providers I decided to use the latest version of litellm. I'll talk more about litellm in the Appendix.

With great sadness I must report that Intellij IDEA potihonku poshla po pizde. I've encountered more bugs than in the good ol' times. They are also [redefining the IDE](https://blog.jetbrains.com/blog/2026/12/15/redefining-the-ide-intelligence-delivered-everywhere/) . Ah, what the hell, I'm just grumpy, IntelliJ is actually still great (and you can turn off all AI features) and miles ahead of other IDEs. Jetbrains one love.

To sum it up: coding by hand - highly recommended. Source code of my UCI "engine" is [here](https://github.com/alexandershov/bagirov).

Now let's continue to My Final Three Games with Astra.

## Act 3 or (My Final Three Games with Astra)

The week (or something like this) has passed and now I was ready to face Astra again. Game 3:

And I just had no chance! I've made one mistake on a move 18, and Astra converted cleanly, playing essentially a perfect game. Just wow.

I didn't have much hope for the next game, but still went for the Evans Gambit.

I got a good position out of the opening, then messed it up, then equalized. Then Astra messed up big time (move 24) blundering mate, but I didn't notice it. Luckily I still had a winning position, then Astra blundered the same mate idea and this time I've delivered.

At this point my score with Astra was 2-2 and before our last game I took an extra week to prepare (puzzle rush, blitz), since the future of the human race depended on this game.

Here's the last game with some comments:

I've blundered in the opening, then endured, in enduring grew stronger, and eventually outplayed Astra in the rook ending.

As cherry on top Astra finally made an illegal move (it was its only illegal move during our five games). It tried to play 69\. Kf4. How can I lose to this idiot a chess player that is not able to make a legal move in this position?! I didn't play on after this move, extra queen is enough.

I've won the match 3-2, the fate of humanity was saved and everything was as wonderful, wonderful, wonderful, wonderful as it had been.

## Epilogue or (The Good, The Bad and Retarded)

### The Good

Both models played/regurgitated fantastic in the early opening.

It gave a strange feeling: I'm conditioned to expect an inevitable loss when I'm vastly outprepared in the opening, but both Astra & Fable gave me a lot of chances after the opening phase.

Astra is a strong ([game 3](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-3), wow), but uneven chess player capable of both making great moves (like 22... Nd5 in [game 4](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-4)) and also blundering mate (literally two moves later in the same [game 4](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-4))

I would estimate Astra 6.2 (xhigh reasoning) FIDE classical Elo at about 1900. I'm 2100 chess player myself, but I'm very rusty, so let's deduct 100 points from my current rating, also I was not playing in the tournament conditions and still won the match, so 1900 sounds about right.

Actually, at this moment (I'm writing this in December 2026) I consider Astra a better chess player than a software engineer: I'm yet to see a software project done by unsupervised Astra that makes me to say "wow, this is close to perfection", but it did produce an almost perfect chess game. Probably Altman is going after the lucrative chess market. To the best of my knowledge Astra didn't cheat - I haven't seen any tool calls in its output.

### The Bad

Fable is really terrible at chess. Just take a look at its last move in our [game 4](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#fable-game-4), it blundered a rook, bishop, and mate in one simultaneously. Or 31\. Bxd5 in our [game 5](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#fable-game-5).

Okay, terrible at chess, no big deal, but I would at least expect that, ahem, AGI should be able to follow instructions and rules of chess consistently. In every game Fable made at least one move that either didn't follow the rules of chess or UCI protocol. It's true that humans also sometimes make impossible moves, but not like this! Usually beginner players miss that their king is at check. They don't jump with their rooks over other pieces.

I would estimate Fable 5.2 (high reasoning) FIDE classical Elo to be less than 1000 - it has really low lows. I'm not sure why Astra & Fable have such dramatically different chess capabilities (given that their coding capabilities are more or less the same). Was it xhigh vs high reasoning? Did Astra go through the chess-specific training? I don't know.

Now it always gives me a good chuckle when I hear that Fable is an amazing strategic planner. It can not consistently follow the rules of chess! This game is so simple that even a bored 16th century king was capable of doing that.

To the people blindly trusting LLMs in slightly novel problems with no clear verification loop, I want to wish you all good luck. You're going to need it.

### Retarded

I've mentioned earlier that I've asked LLMs to analyse the games we've played. And boy, they didn't disappoint. That was the funniest stuff I've read since "Three Men in a Boat".

Their judgement is terrible: they just don't understand what's important and what's irrelevant. They also don't understand shit and confidently write bullshit.

**Astra, [game 1:](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-1)**

> 44.Kb5 was my clearest inefficiency. I’d just played \`Kc6\` and immediately walked back

It doesn't matter, you idiot, you're winning either way!

**Astra, [game 2:](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-2)**

> I saw the chance to give check on c1; I missed that after your king moved, the mate threat was still there.

Of course the mate threat was still there, you imbecile! There's nothing to miss there.

Hmm, I just realized that although blinking text is pretty funny, it's also really distractive (and my eyes starting to hurt), so from now on I'll put slop in *italics*.

You've already seen Fable missing mate in one, here's another instance, **Fable, [game 4](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#fable-game-4)** analysis of the position after 46..\. Re8:

> *You have queen, knight and six pawns against my two rooks, bishop and three pawns. With your connected passed pawns, White is clearly better and probably winning.*

Of course I'm winning, I have mate in one.

And another missed mate in one, **Fable, [game 5](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#fable-game-5)**, position after 38\. Qd1:

>  *You are winning. You have an extra bishop and pawn plus an attack on g2, and a move like ...Bd5 looks very strong.*

Of course I'm winning, I have mate in one!

**Astra, [game 3](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-3)**

> *My clearest missed improvement was 50.f7?!. It still won, but allowed 50...Kxe7*

I'm terribly sorry, but 50\. f7 is completely irrelevant to the game outcome.

**Astra, [game 4](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-4)**

>  *13.a4?! had an idea—a5 would hit my bishop on b6—but 13.Nc3 develops a piece while you’re still a pawn down in the Evans Gambit. In the game I got in 13...d5, and your b1-knight didn’t move until move 20.*

Nope, 13\. a4 was much better, and what an amazing confidence in talking bullshit!

>  *23.Nh4 Qh6 24.Nhf3?! was a missed opportunity. My 22...Nxd5 had cleared the diagonal from your bishop on d6 to my rook on f8. 23.Bxf8 was the direct way to exploit that: if 23...Kxf8, you’ve traded a bishop for a rook. Chasing my queen and then moving the knight back gave me time for 24...Rf7.*

Wow, such confident gibberish. As we know 24..\. Rf7 blunders mate! Also, 24\. Nhf3 (the best move in the position) is marked with ?! for some reason.

**Astra, [game 5](https://alexandershov.github.io/playing-chess-with-astra-and-fable/#astra-game-5)**

> *My clearest mistake was 65.Rd7: I played it as though it were check, but my own king blocked the d-file*

Absolutely not, that's not a mistake, you're already lost here.

>  *68...Qd2+ still wins, but 68...Qxe4+! was simpler. After 69.Kxe4, you have a rook and two pawns against two pawns, with no more rook checks to calculate. In the game, 69.Kf4+ was actually a \*discovered check\* from my rook on e4—though you’re still winning.*

I've noticed that LLMs are super cautious in coding: kak by chego ne vyshlo. And here Astra tries to be super safe in a completely irrelevant moment. By the way 69\. Kf4+ is not a discovered check, it's an illegal move! What an idiot!

> *The biggest takeaway for me is that the same line-of-sight detail mattered twice: my king on d3 made 65.Rd7 \*not\* check, and moving my king off e3 made 69.Kf4+ \*a check\*. The first one decided whether your pawn could promote immediately.*

Here Astra makes profound observations about absolutely basic rules of chess in the completely irrelevant moments. If we would blindly trust Astra here, we would know NOTHING about the critical moments of this game. E.g. Astra didn't mention 14..\. c5 at all when I blundered a pawn. It essentially missed every single important moment of the game and instead concentrated on the irrelevant banalities like goddamn "line-of-sight detail". And it's all being said with incredible confidence.

Phew! I got really angry here. From now on I'll try to be more polite.

## Appendix or (Litellm: Fucktard of Bad Design)

As I mentioned earlier I wrote the code of the UCI "engine" by hand and I used litellm to interact with the LLMs. Now that I've used litellm, I understand that the fact that they have been pwned twice is not a coincidence.

Here are my short notes on using litellm. I'll be using a lot of insults and explicit sexual imagery here, hopefully creators of litellm won't take it personally. And they really shouldn't take it personally - it's not like they wrote or read the code.

When I implemented the first version of my engine I noticed that it starts visibly slow, like a second or something. Did I become that bad after several months of vibecoding? Nope, I did some digging and turned out that litellm makes an HTTP request to fetch some model data at every import! Luckily they make this request to github, so it's always fast and reliable.

One can disable this "feature" by using an [environment variable](https://docs.litellm.ai/docs/completion/token_usage#:~:text=Don't%20pull%20hosted%20model_cost_map), but that comes with another "feature". As of litellm==1.109.0 this makes Fable 5.2 to stop supporting xhigh reasoning effort. That's why I ended up with Fable on a high reasoning. Also for some reason litellm+Astra 6.2 doesn't support xhigh on completions API, but it supports xhigh on responses API. I've checked, vanilla OpenAI API supports everything. It's all totally random. Maybe even stochastic.

Now let's talk about the "lite" part of litellm. I needed it to make requests to OpenAI & Anthropic APIs. Whoops, installing litellm brings in ~60 transitive dependencies. One of these dependencies is boto3 for some reason.

There's a separate package litellm-core that tries to make litellm, ahem, lighter. I propose to rename it to litelitellm. It has ~50 transitive dependencies.

In general litellm is what you get when you let AI drive autonomously. AI has a terrible judgement, so you end up with making uncached HTTP requests during the import time. Speaking of terrible judgement: just for fun I've asked Astra 6.2 to implement my engine code from scratch and it ended up with the this monstrosity:

```
with ThreadPoolExecutor(max_workers=1) as worker:
  server = worker.submit(asyncio.run, serve())
```

I don't have a problem with a 10% chance of AI wiping out humanity, but can we please start an event loop on the main thread?

And this is all I have for today. These are difficult times, so take care of your mental health and give my best to your mom.

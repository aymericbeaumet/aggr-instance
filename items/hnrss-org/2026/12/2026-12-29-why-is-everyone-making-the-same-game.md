---
title: Why is everyone making the same game?
link: https://hkattelu.com/blog/why-is-everyone-making-the-same-game/
source: hnrss-org
published: 2026-12-29T22:09:08Z
updated: 2026-12-29T22:09:08Z
first_seen: 2026-12-30T00:23:04.377191034Z
authors:
- chungusman
content: extracted
html: 2026-12-29-why-is-everyone-making-the-same-game.html
remote_preview:
  url: https://hkattelu.com/images/mirage/neon-breaker-zh_hu_6cf982bcfb24e77e.jpg
  alt: The Neon Breaker title screens side by side, in Chinese on the left and English on the right.
---

These last couple of weeks, I’ve been seeing a flood of posts about people making browser games across my various social feeds at a rate that I had never seen before.

Now, obviously this is to be expected as more and more people are using LLMs to code. But you might be mistaken in thinking that this is due to some *increased* *interest* in video games.

Every single time I would open my app or refresh a feed, I would see a game post from a different person, and I wasn’t even engaging with any of them! So, I started to look a little closer and started to recognize a few patterns.

I think a big part of this boom is the **sunk-cost fallacy for AI subscription quota**. Since subscription usage expires if you don’t use it and a browser game is an easy thing to spend it on, especially if it’s a personal account and not a business account.

- Tibo from OpenAI [has announced quota resets for the holidays](https://x.com/thsottiaux)
- [Claude has been offering 2x usage](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion)
- Devin, Stanley, and other companies have been doing [huge referral bonuses](https://x.com/cognition/status/2135084510580785450)

Now, it turns out most people simply don’t have that much work to do outside of their jobs. And at the same time, [when you know that Codex is completely resetting quota daily](https://www.macobserver.com/news/openai-may-reset-codex-usage-limits-every-day-during-the-holidays/), you are incentivized to try to get the most out of it by burning your entire allowance daily.

One emerging trend is to blow this on a three.js browser game and nice visuals, which seem to do well in social media feed engagement.

Now, an interesting side effect, is that people who don’t know anything at all about video games, will kind of just prompt claude or codex to make a AAA game for social media engagement. This actually results in similar game results from completely different sides of the internet.

The first egregious example I found was about cyberpunk racers.

> @TokenGremlin Dec 13 Prompt on X ↗
>
> [@TokenGremlin on X](https://x.com/TokenGremlin/status/2132063169350615307)

> “… Build everything from scratch without external assets, and continuously test and refine until it looks and feels like a genuine AAA racing game.”

[![Behind an orange sports car at zero on a rain-slick city street. A dragon hangs over the road, a map sits bottom left and the speedometer sits bottom right.](https://hkattelu.com/images/mirage/shuto-edenfall_hu_2bd5f22706e195c0.webp)](https://hkattelu.com/images/mirage/shuto-edenfall.jpg)

> @aliromman Dec 15 Prompt on X ↗
>
> [@aliromman on X](https://x.com/aliromman/status/2132921467285200954)

> “… Build everything from scratch without external assets, and continuously test and refine until it looks and feels like a genuine AAA racing game …”

[![Behind a silver sports car on a wet neon street, with a red strip of tail lights, key hints along the bottom and a speedometer reading zero at bottom right.](https://hkattelu.com/images/mirage/romman-cyberpunk_hu_845091d2cf654810.webp)](https://hkattelu.com/images/mirage/romman-cyberpunk.jpg)

“A genuine AAA racing game”

Look pretty similar if you ask me, down to the 23 words in a row that [Token Gremlin](https://agentplugins.pro/ai-games/gpt-6-3-astra/cyberpunk-open-world-racing/) and [Ali Romman](https://agentplugins.pro/ai-games/gpt-6-3-astra/one-shot-cyberpunk-city-racer/) used in their prompts.

Then there are the city games.

> @asadbek Dec 23 Post on X ↗
>
> [@asadbek on X](https://x.com/asadbek/status/2135543819357819005)

> “I asked claude opus 5.6 to make it. 23.7 hours later you can ride an e-scooter around the whole city in your browser”

[![Looking straight down California Street in San Francisco, with scooter handlebars below, cable car tracks on the left and downtown towers ahead.](https://hkattelu.com/images/mirage/ride-around-sf-california_hu_b4cd55290666ad0d.webp)](https://hkattelu.com/images/mirage/ride-around-sf-california.jpg)

Apparently both of these people saw [*Bike Around NYC*](https://neongamewall.com/game/bike-around-nyc) and decided to make their own versions.

### How often did the prompts match?

Of the [43 entries with prompt text](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/prompts.csv) in the December 27 snapshot of AgentPlugins’ [Astra](https://agentplugins.pro/ai-games/gpt-6-3-astra/) and [Opus](https://agentplugins.pro/ai-games/claude-opus-5-6/) galleries, three pairs shared at least ten consecutive words. In two pairs both posts came from the same account, leaving the two racers above as the only match across accounts at that cutoff.

The comparison used all 903 possible pairs, ignoring capitalization and treating each run of letters or digits as a word. This works better in some languages than others, and some entries only include excerpts.

A third racing game shows up in [Jason Zhu’s Prompt archive](https://jasonzhu.ai/en/prompts), where [Token Gremlin’s two prompts](https://jasonzhu.ai/en/prompts/gpt-6-3-astra/2132062028676112460) and [August’s](https://jasonzhu.ai/en/prompts/gpt-6-3-astra/2133580606076297447) match for **all 234 words** after excluding the labels between the prompts.

## Friday-night quotas

This wave coincides with two model launches ten days apart. On December 11, [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) announced three times as much GPT-6.3 Astra usage as GPT-6.2 Astra on ChatGPT Plus, Pro and Business. On December 21, [Anthropic released Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) and began a [holiday promotion](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion) doubling usage on eligible Claude plans through January 3. Some subscribers also got a one-time reset to use by 11:59 p.m. Pacific on Christmas Eve.

Suppose it’s Friday night and you’ve used 42% of your coding plan with eleven hours to go before it resets. You could start a long-running job to just make a game!

- In the [README](https://github.com/RiteshPokharel/endless-surf/blob/b43e3dc57491e349f2116ba33ac514ffb21d5a1b/README.md) for [*Endless Surf*](https://surf.riteshpokharel.com.np/), Ritesh Pokharel writes “claude gave everyone 2x tokens for christmas so I had to burn them all lol.”
- There’s a Claude Code plugin called [burn-my-usage](https://github.com/FantasticSalad/burn-my-usage).
- [High Sierra Labs](https://highsierralabs.github.io/End_of_week_challenge/) lists 18 leftover-quota projects, including an interactive polyhedron and a cosmic ray simulation.
- [One Reddit poster](https://www.reddit.com/r/ClaudeCode/comments/1wydcos/i_gave_cc_10_hours_and_50_of_my_weekly_x20_limit/) gave Claude Code ten hours and half a weekly allowance to make a deliberately pointless game. [Another](https://www.reddit.com/r/ClaudeGameDev/comments/1xaaqgn/what_one_claude_max_weekly_limit_can_build_a/) framed a space sim around a week’s Claude Max limit.
- Reformed IT, a British IT company, [built 24 arcade games](https://reformed-it.co.uk/how-we-built-advent-arcade-with-claude-code/) for an Advent calendar in about two days. They used at most 22% of one week’s Claude allowance, which they price at £4.57.
- On Christmas night, [an Ask HN poster](https://news.ycombinator.com/item?id=51055923) had a holiday reset and a weekly reset coming up. One of the jobs they queued was polishing a 3D browser game they estimated was already 80% done.

Some people even report how much of their quota a game took, in this case 2% and 4% of two different plans.

[Token Gremlin ↗](https://x.com/TokenGremlin/status/2131546330287784256) GPT-6.3 Astra built this game in 50 minutes, using 2% of the $200 Pro plan quota.

[Binkg ↗](https://x.com/dummerspast39/status/2135111025188065743) 44 minutes later I had a photorealistic shooter running in my browser, for about 4% of my Ultra plan's weekly limit.

[![A rifle points down a rain-soaked street toward zombies, a burning car and a neon hotel sign.](https://hkattelu.com/images/mirage/blackrain_hu_23e2fc3b37f33ad8.webp)](https://hkattelu.com/images/mirage/blackrain.jpg)\
*Black Rain: Requiem*. Token Gremlin used Astra and Binkg used Opus. [NeonGameWall ↗](https://neongamewall.com/game/black-rain-requiem)

Most people who have AI plans will have leftover quota. In fact, that model is probably how token cost is getting subsidized, similar to gym memberships where most people who have them aren’t going in most of the time.

Previously this might have been allocated to **obvious AI slop** images or videos, relegated to facebook feeds or WhatsApp groups. But this specific trend seems to be doing better in “techy” and “professional” feeds.

## A wall of clones

Apparently BananaOfMercy spent [a week in November](https://x.com/BananaOfMercy/status/2123037856398733438) telling Fable 5.2 about the handling on a downhill mountain bike game called *Fall Line*. Nine days after the [December 13 camera update](https://x.com/BananaOfMercy/status/2132060849145819221), another game with the exact name pops up.

> @RasterRain Dec 22 Post on X ↗
>
> [@RasterRain on X](https://x.com/RasterRain/status/2135327258609156525)

> “We asked GPT-6.3 Astra and Meshy Agent to build a first-person downhill game. Four days of testing later, it runs right in your browser.”

[![Looking over a mountain bike’s handlebars and orange sleeves on a dirt trail lined with ferns in the misty Wildwood forest.](https://hkattelu.com/images/mirage/fall-line-wildwood_hu_e2874d104803c5ca.webp)](https://hkattelu.com/images/mirage/fall-line-wildwood.png)

Both games are called *Fall Line* and pressing **R** moves you back.

I found it funny that these had name collisions though, so I wondered what the people making other sports games had settled on.

Compare the title screens

[![The skier faces the camera at the start gate. A white double peak and slanted Frostline lettering sit in the upper left.](https://hkattelu.com/images/mirage/frostline-ski-title_hu_4d4986fd1d586d25.webp)](https://hkattelu.com/images/mirage/frostline-ski-title.png) [![A snowboarder jumps beside the slanted white Frostline title and yellow Wildrun subtitle. A white mountain logo sits in the upper left.](https://hkattelu.com/images/mirage/frostline-wildrun-title_hu_8585f1775b8687e3.webp)](https://hkattelu.com/images/mirage/frostline-wildrun-title.png)

To be fair, these games are a bit different, but again, one’s called *Frostline* and the other’s called *Frostline Wildrun*.

But let’s not forget zombie shooters!

Compare the gameplay

[![A pistol points across the wet deck of the Blackwake at night. The round is at top left, health at bottom left and ammunition at bottom right.](https://hkattelu.com/images/mirage/dead-signal-blackwake_hu_bb320e3eb20baa06.webp)](https://hkattelu.com/images/mirage/dead-signal-blackwake.png) [![A pistol points across a wet Tokyo intersection at night. The score is at top left, health at bottom left and ammunition at bottom right.](https://hkattelu.com/images/mirage/dead-signal-tokyo-crossing_hu_c7b06b8d3a683fb1.webp)](https://hkattelu.com/images/mirage/dead-signal-tokyo-crossing.jpg)

Yea bro you can have the homework just change it a little

In both games you’re looking down a pistol at a stretch of wet ground, with your health in the bottom left and your ammo in the bottom right.

Another great name collision is *Low Sun*, a sunset game where you move fast on 4 wheels!

Compare the gameplay

[![A coupe heads down a boulevard with palm trees and a beach in warm evening light.](https://hkattelu.com/images/mirage/low-sun-boulevard_hu_bf8887623e3f6476.webp)](https://hkattelu.com/images/mirage/low-sun-boulevard.jpg) [![Looking over a longboarder’s shoulder on a downhill road as evening sun flares through the trees. The speed reads 51 mph.](https://hkattelu.com/images/mirage/low-sun-longboard-trees_hu_74342f15c58f6e79.webp)](https://hkattelu.com/images/mirage/low-sun-longboard-trees.jpg)

Well, they both have 4 wheels

NeonGameWall, a browser game aggregator, added [“Longboard”](https://neongamewall.com/game/low-sun-longboard) to resolve the name collision. The [car game](https://neongamewall.com/game/low-sun) won out! Odin’s [original racer](https://browsergaming.com/games/low-sun/) was already out earlier to be fair, and his post was just an update.

*Dusk Patrol*(s) is a great example of how even the controls and the displays are the same!

Compare the gameplay

[![A twin-engine jet flies away from the camera over water toward the sun between pink hills.](https://hkattelu.com/images/mirage/dusk-patrol-wave_hu_d5999c169b79a300.webp)](https://hkattelu.com/images/mirage/dusk-patrol-wave.png) [![A twin-engine jet flies away from the camera just above water, with the sun between the hills on the horizon.](https://hkattelu.com/images/mirage/dusk-patrol-skim_hu_180999d2d61834a7.webp)](https://hkattelu.com/images/mirage/dusk-patrol-skim.webp)

F to fire, Shift to boost, but R is different depending on which one you’re playing.

Both projects credit Claude Opus 5.5 in their histories. [Josh Hamilton’s](https://github.com/nearbycoder/dusk-patrol/commit/32110faef8702972404ae95527437ed0e9b70ad3) is just about flying. In [jeiel85’s](https://github.com/jeiel85/dusk-patrol/commit/a79b65bbf6a69b750af9c28a0ba38fc3f9d6d2ed), you’re fighting off waves of enemies.

More games with similar names

Even a simple brick breaker gets the same name twice.

Compare the gameplay

[![A ball rests on a glowing cyan paddle under four straight rows of green and blue bricks.](https://hkattelu.com/images/mirage/neon-breaker-rows_hu_6dfdd308be5aa341.webp)](https://hkattelu.com/images/mirage/neon-breaker-rows.png) [![A ball rests on a glowing cyan paddle under a diamond of neon bricks.](https://hkattelu.com/images/mirage/neon-breaker-diamond_hu_73835a91d260bdb9.webp)](https://hkattelu.com/images/mirage/neon-breaker-diamond.png)

Two games called *Neon Breaker*, in two languages

I couldn’t establish whether either [Neon](https://github.com/guozihan851-sys/neon-breaker) [Breaker](https://github.com/pikachu-code-ai/neon-breaker) developer used AI, though.

Compare the gameplay

[![A small pixel character explores the torchlit tiles of the Pale Cellars in an overhead view of the first floor.](https://hkattelu.com/images/mirage/emberdeep-cellars_hu_122c56938f164be2.webp)](https://hkattelu.com/images/mirage/emberdeep-cellars.png) [![A knight starts on a dark tiled dungeon floor surrounded by rocks, viewed from above.](https://hkattelu.com/images/mirage/emberdeep-knight_hu_ea2bc44f94fc461d.webp)](https://hkattelu.com/images/mirage/emberdeep-knight.png)

They agree on the name, the gold lettering and the word *descent* in small type underneath.

[A-z-i-z-z](https://github.com/A-z-i-z-z/emberdeep#built-100-locally-with-qwen4-strata-studio) describes building the nine-floor version locally with Qwen. The [first commit](https://github.com/jeffrichards314/emberdeep/commit/48454e2dcaf331b6869658f8e8899180392eac1e) for the endless one credits Claude Sonnet 5.5. Some of these games go back to October.

Once you start looking for lanterns you get a lot of moths. I found two games called *Mothlight*, though they are pretty different.

Compare the gameplay

[![Four brightly colored moths trace loops through dots of light in a deep purple arena.](https://hkattelu.com/images/mirage/mothlight-trails_hu_23bc7a6799b6848a.webp)](https://hkattelu.com/images/mirage/mothlight-trails.png) [![One moth waits below a row of glowing lanterns against purple hills and a crescent moon.](https://hkattelu.com/images/mirage/mothlight-leap_hu_b89810d883dfeffe.webp)](https://hkattelu.com/images/mirage/mothlight-leap.png)

One is a party game and the other is more of an arcade game

## NO GAME ENGINE BRO!!!!!

One thing that I find insanely annoying is how often the phrase “no game engine” pops up. Or some variation of “Completely free. In the browser. No game engine required”.

[Harukjan ↗](https://x.com/Haruk9an/status/2132571670464356584) Rockstar needed … 13 years for GTA 6. I needed ChatGPT Astra 6.3 and 58 minutes. … No Unreal Engine. No Unity.

[shmopix ↗](https://x.com/shmopixbzn/status/2132968379543920678) Rockstar spent 13 years on this water. Astra 6.3 did it in 47 minutes. … No Unreal. No Unity. Just a browser tab.

Just looking at surfing games, I found the exact phrase “no game engine” in two posts and two READMEs. I threw in *Offshore* and *Lướt Sóng* at the bottom for comparison.

If you ever get lost in either of the first two games, keep the mountains on your left and the wall of turquoise water on your right.

Also, how did *Surf* and *SurfSaga* manage to list “the wave, sky, cliffs, surfer” in the exact same order?

The thing that frustrates me about “no game engine” is that it’s something you would say only if you knew absolutely nothing about video games, or if you were an AI writing up the post.

Anything that can execute code and render graphics is a game engine, so the browser has always been a game engine. We literally have have browser games and flash games for decades.

For me its a giveaway that these experiences are made by people who know absolutely nothing about games or front-end development. Which is fine, I guess.

## Why do they all look the same?

In May, Cornell researchers Sil Hamilton and David Mimno posted [*Elias in the Lighthouse, Again?*](https://arxiv.org/abs/2605.26492). They sampled 20,000 stories from four models using five prompts. **88.3%** contained at least one word from a list of eleven, including ***Mara***, *Elias*, *lighthouse* and *clockmaker*. More than half featured a lighthouse.

Now go look at [*Lantern Cove: The Borrowed Light*](https://lantern-cove.akartit.chatgpt.site/). Its opening line is “The lighthouse has gone dark.” Sure enough, the protagonist is named **Mara.**

[![A moonlit harbor with lanterns over a shop door, a dark lighthouse and a treasure chest.](https://hkattelu.com/images/mirage/harbor_hu_d90ba94cfa069ad3.webp)](https://hkattelu.com/images/mirage/harbor.png)

**In 20,000 stories**

lighthouse

51.2%

keeper

48.1%

Mara

16.7%

Harbor artwork from [*Lantern Cove* by AK](https://lantern-cove.akartit.chatgpt.site/). The percentages show how often each word appeared in [Hamilton and Mimno’s stories](https://arxiv.org/pdf/2605.26492#page=2). One story can count toward all three.

One wrinkle with counting words is that if you look for the word *ember* you’ll find [GPT-6 Astra’s *EMBER DEEP*](https://jerryliu369.github.io/noita-benchmark/astra/) and completely miss [Claude Opus 5.5’s *EMBERDEEP*](https://jerryliu369.github.io/noita-benchmark/opus55/). These two were entries in [the same benchmark](https://github.com/JerryLiu369/noita-benchmark).

So I tried it both ways on [all 635 games in the December 13 version of Frontier Games](https://github.com/theolundqvist/frontier-games/blob/13118d66ba0c4af2dd5aefaceb5caaa3e3d1f8ae/README.md). Six titles contain *tide* and six contain *ember*. Half the *ember* ones are variations of *Emberdeep*, including, of course, [*Emberdeep: The Lantern Keeper*](https://github.com/theolundqvist/frontier-games/blob/13118d66ba0c4af2dd5aefaceb5caaa3e3d1f8ae/catalog/adventure.md#work-emberdeep-the-lantern-keeper).

**How many game titles contain these words?** 635 games in Frontier Games, December 13, 2026. Open a row to see the titles.

Whole word Part of a longer word

rain 2 as a whole word, 7 inside another word, **9 in total**

neon 8 as a whole word, **8 in total**

ember 3 as a whole word, 3 inside another word, **6 in total**

tide 3 as a whole word, 3 inside another word, **6 in total**

lantern 4 as a whole word, 1 inside another word, **5 in total**

wave 1 as a whole word, 1 inside another word, **2 in total**

solar **0 in total**

[All 635 titles and links (CSV)](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/game-titles.csv) · Case ignored. Each title counts once per row. Frontier Games gives untitled clips descriptive names.

I also got nine hits for *rain*, which seemed reasonable enough until I realized that five of them were trains, one was a rainbow and one was [*A Garden in a Grain*](https://github.com/theolundqvist/frontier-games/blob/13118d66ba0c4af2dd5aefaceb5caaa3e3d1f8ae/catalog/puzzles.md#work-a-garden-in-a-grain).

Even [Fal’s own game tutorial](https://fal.ai/learn/tools/how-to-build-a-game-with-gpt-6-astra) tells the model to make the rim light amber. I would guess that this tutorial was made with AI as well.

My hypothesis is that this phenomemon of very low quality prompts causes convergence in ideas at a large scale.

## The platform gold rush

Many companies have popped up to host games and try to make money off of this “gaming boom”.

I keep seeing new places to put a browser game, and I was starting to wonder **who exactly these sites were being marketed to**. Here’s how Playgama describes itself in two different browser tabs.

- [Playgama](https://playgama.com/) — “Free Online Games — Play now on Playgama”
- [Playgama for coding agents](https://playgama.com/mcp) — “Your Agent Publishes, We Bring the Players”

Just for browser games, I found **30 sites** where the same coding assistant that made your game can help you get it online.

I figured I’d stacked the deck pretty heavily in favor of developers by picking the sites that way. But when I went back and looked at [what each homepage was asking me to do](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/#homepage-check), **19 of the 30** wanted me to play a game. Six led with making or publishing one and five pitched me on both.

Here’s how I grouped them. The links go to each site’s publishing instructions.

Now, there’s a pretty big difference between Dedi giving me a link I can send to my friends and Playgama offering to go out and find me some players.

Some sites like Gamealia, GameFoundry and [Jest](https://docs.jest.com/dev-console/apps), requires games to pass review before they go live.

If you went by [Spawn’s](https://www.spawn.co/) browser tab, “Your Place to Make Games with Friends,” you’d probably think it was aimed at people making games. When I opened it, the big Play button was for a game called *earth (modded)* and “Make a game” was a little button up in the corner.

I went back and looked for that little button on the other sites too. On **12 of the 18** that led with play in [the original homepage survey](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/#homepage-check), I could see something like “Make a game,” “Upload a game” or “For developers” without scrolling.

**PLATFORM COMPANIES ARE MARKETEING TO DEVELOPERS WITH EXCESS QUOTA, NOT PLAYERS**

## Who’s filling up all these sites?

[AIGameShare](https://www.aigameshare.com/stats) added 57 games in four weeks and then **547** in the next four. I wanted to know how many more people had started putting their games up over Christmas, so I went through [the listings](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/aigameshare-listings.csv) and counted the accounts.

I kept ending up on [the profile of Nil Ni](https://www.aigameshare.com/profile/nil), [the guy who built AIGameShare](https://www.aigameshare.com/about).

**New games on AIGameShare** Each bar covers four weeks in 2026.

Nov 2–29**57 games**

Nil’s account (13) All others (44)

Nov 30–Dec 27**547 games**

Nil’s account (476) All others (71)

[Game listings (CSV)](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/aigameshare-listings.csv) · [How I matched the accounts](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/#listing-sources)

Of the 490 extra listings, **463 came from Nil’s account**. I have no idea how many of those games he made himself, or when.

The [number of other accounts posting games](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/#listing-sources) went from eight to 30. Between them they put up 71 games over the holidays, up from 44.

On December 11, [Thomas Ricouard](https://x.com/Dimillian/status/2131480908460957867) posted his Paris Métro simulator and the next day [Nil Ni](https://x.com/_nilni/status/2131881125442420767) shared his. You can drive all 16 lines in both [Thomas’s *Métro Paris*](https://metro-paris-simulator.openai.chatgpt.site/) and [Nil’s *Paris Metro Driver*](https://www.aigameshare.com/games/paris-metro-driver).

Both screenshots show Line 6, which is an interesting coincidence .

Now, **if you tried both games just to see how similar they are, then you technically gave them both a player**.

One site, [AIGameShare, actually shows you how long people played Nil’s game](https://www.aigameshare.com/games/paris-metro-driver#activity-title). When I checked on December 28, it had recorded 1,261 plays and 42 hours and 27 minutes of playtime over the last 30 days, or about two minutes a play.

**How long did 67 plays last?** Each dot is a day with at least one play of *Paris Metro Driver*. The two pink dots have the same play count.

[Daily figures](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/paris-activity.csv) from [AIGameShare](https://www.aigameshare.com/games/paris-metro-driver#activity-title), Nov 29–Dec 28, 2026. Dec 28 was still in progress.

December 17 and 27 both had exactly 67 plays, but people spent almost two and a half times as long playing on the 17th. Already that’s a little weird, but also there are no numbers on retention.

But enough about AiGameShare. Let’s get to the point of this.

## Developers are the target for platform companies. Not players.

These posts come up daily, but are people actually playing them?

The biggest AI game hosted site I could find is Astrocade. If I am a developer with excess holiday quota, I can [publish straight from Codex or Claude Code](https://www.astrocade.com/blog/introducing-astrocade-mcp) and Astrocade will [put my game in front of a random sample of its players](https://www.astrocade.com/blog/analytics-transforming-creation). Do you know how hard it is to get a bunch of strangers to playtest an indie game?

Sequoia [co-lead a $60 million round in Astrocade with Peak XV](https://www.astrocade.com/blog/astrocade-125-million-funding), bringing the total raised by the company to $125 million.

[Gamesbeat reports Astrocade had 10m monthly players](https://gamesbeat.com/astrocade-hits-10m-monthly-players-for-its-ai-assisted-ugc-casual-games-platform/) in october.

**This is extremely, extremely odd.**

Aren’t most kids on minecraft and roblox? And the # of views on even the viral post links to the games are pretty low.

Well, [PlayToEarn’s article claims that Astrocade’s core audience is women aged 20 to 45](https://playtoearn.com/news/astrocade-triples-to-15-million-monthly-users-and-raises-60-million-usd-as-the-race-for-ai-made-games-heats-up). So many it’s women playing the games?

When [Dentsu Ventures announced its investment in May](https://www.group.dentsu.com/en/news/release/001671.html), one of the things it singled out about Astrocade’s founders was that they were looking at this from outside the games industry. Dentsu said it could help them expand in Japan through the creators and brands it works with. So perhaps many players are japanese or asian.

Still, the numbers are crazy high. In its [December 9 funding announcement](https://www.astrocade.com/blog/astrocade-125-million-funding), Astrocade gave figures for two months, both well before the holiday promotions. I added the last column.

| Month           | Monthly players | Plays     | Plays per player |
| --------------- | --------------- | --------- | ---------------- |
| About 5 million | 140 million     | About 28  |                  |
| Over 15 million | 350 million     | Under 23⅓ |                  |

The audience roughly tripled while plays per player appear to have gone down. That’s just strange. It could indicate a drop in quality per game, but its hard to tell without retention numbers.

I spent a LOT of time trying to find retention numbers, and **I could not find ANY numbers on retention**. [The founders explicitly deny sharing retention numbers with tech crunch.](https://techcrunch.com/2026/12/09/sequoia-backed-astrocade-bets-ai-generated-games-can-hook-you-but-roblox-and-google-are-building-rivals/)

[Cahn (Who i went to high school with!) also says](https://x.com/DavidCahn6/status/2130742601351610419) that “many users” spend an hour a day playing. Out of 15 million people, how many is “many”?

So how does Astrocade define a play?

Well, it looks to be pretty different depending on whether you are a player, an influencer, or a developer.

1. For players - you can see a count on great, safe for kids games such as [Lab to kill monke](https://www.astrocade.com/games/lab-to-kill-monke/01MA8EARHP87JY0XNRVT7CTC4J) which claim over 500k.
2. For developers, the [creator program](https://www.astrocade.com/create/earn) says that a significant play means [somebody stuck around for at least 30 seconds](https://www.astrocade.com/blog/analytics-transforming-creation)
3. For “creators” (a play and social media view count the same, so it could be an influencer or a developers or both) in the [Creator contest](https://www.astrocade.com/contests/100k-creator-contest-2026), it simply says [“10.2 Plays are determined solely by Astrocade.](https://www.astrocade.com/contests/100k-creator-contest-2026/rules). Under [the scoring rules](https://www.astrocade.com/contests/100k-creator-contest-2026/rules), I’d get as many points for 1,000 qualifying views of a TikTok about my surfing game as I would for 1,000 valid plays of the game itself.

Maybe this is just my bias as a game developer, but when you tell me that 350 million games were played on your platform in October, my very next question is how many of those people came back the following day.

If I tried six surfing games in one night and never opened Astrocade again, would I look any different in October’s numbers from someone who played the same game six days in a row?

I’d imagine Sequoia had access to considerably more information than I do. But for a company that’s published so many impressive numbers about how much people are playing its games, I’m genuinely surprised by how difficult it is to find anything about retention.

From the outside looking in, I find it really difficult to evaluate a gaming platform when I don’t know exactly what constitutes a play or how many of its players are consistently coming back.

[Astrocade already tracks return visits and how much people interact with a game](https://www.astrocade.com/blog/hardest-recommendation-problem-in-tech). If I were sitting in on that Sequoia meeting I’d want to see a graph for each week’s new players, leaving out anybody who’d published a game. **What percentage came back the following week and spent at least 30 seconds playing somebody else’s game?**

What’s even more weird is that according to app brain, [the android app only has 7.3million installs total and about 59k a day](https://www.appbrain.com/app/astrocade-play-make-games/com.astrocade.app). Even if you took every single install and they played every single day, that’s barely half of the numbers they’re claiming.

On iOS they only have 279 app ratings. Which is a little odd, but hey, maybe most users are android and browser based gamers.

If you look at [how Astrocade pitches the iPhone app to players](https://www.astrocade.com/blog/astrocade-now-on-ios), it’s a quick race on the bus or a puzzle while you’re waiting for a friend. [Sequoia’s David Cahn](https://x.com/DavidCahn6/status/2130742601351610419) actually compares the way people use Astrocade to TikTok. I think the competition here is whatever you’d normally be scrolling through on the bus.

This sort of aligns, but it would mean that around half of the userbase is on mobile web if people are indeed playing in portrait mode.

## A personal note

Anyway, I started writing this because I just annoyed by all of these shitty browser games. I think my feed could’ve filled up with browser games over Christmas just from people trying to use up their extra quota, even if the audience for those games hadn’t grown at all.

**In the holiday subscription reset era, you are actively incentivized to blow all your quota on making things that can make you money**

Astrocade, and other platform companies are trying to take advantage of this. They’re positioning themselves as selling shovels in a gold rush.

But there is really very little evidence to me - as both a developer and player of games - that there are people consistently playing these games.

Or maybe I’m just lying to myself and I should get in on the rush instead of making a console-based comedy game.

*If you want to see what I’m working on, check out [Real Bizarre Software](https://www.realbizarresoftware.com/), [sign up to playtest my game](https://www.realbizarresoftware.com/plus-one), or follow me on [X](https://x.com/HimanMakesGames), [Threads](https://www.threads.com/@realbizarresoftware) or [YouTube](https://www.youtube.com/@Glowstringman).*

## Appendix and sources

- [Every external link in this article, grouped by section (CSV)](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/references.csv) including the posts, games and screenshot credits in the comparisons.
- [All 1,623 posts with links to the directories that listed them](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/screened.csv) and [just the 248 posts from December 12 and 22](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/posts.csv).
- [The 43 prompt entries and their matches](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/prompts.csv). Each match appears on both rows so you can follow it in either direction.
- [Daily plays and minutes for *Paris Metro Driver*](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/paris-activity.csv) and [the live activity chart](https://www.aigameshare.com/games/paris-metro-driver#activity-title).
- [Python script to check the counts](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/check-counts.py). Save it alongside the four data files above and run `python check-counts.py`. It uses the saved numbers and links, so you don’t need an X account.

The same script can also recount the [635 titles](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/game-titles.csv), [29 homepages](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/platforms.csv), [social posts](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/social-posts.csv) with [the account list](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/social-accounts.csv), [catalogue totals](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/aigameshare-growth.csv) and [individual listings](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/aigameshare-listings.csv) if you save those files alongside it. For the [TikTok review](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/#tiktok-check), include [Discover](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/tiktok-discover.csv), [the hashtag results](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/tiktok-hashtag.csv) and [my notes on the videos](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/tiktok-videos.csv).

How did I count the publishing sites?

I counted a service once if its own instructions showed how a coding assistant could upload or import a browser game for testing, review or publication. I included game hosts and playtest links, and left out general web hosting and sites where I could only upload a ZIP by hand. The [links in the list](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/#publishing-sites) go to those instructions. I didn’t try publishing a game on all 29.

Here are five dated examples from 2026. The dates are from the pages themselves, so a feature may have been available earlier.

| Site                                                                   | What the developer can do |
| ---------------------------------------------------------------------- | ------------------------- |
| [Publish through an AI tool](https://www.aigameshare.com/developers). |                           |
| Put a build in the Sandbox for its first players.                      |                           |
| Send a game straight to the feed.                                      |                           |
| Submit a build and see who played past 30 seconds.                     |                           |
| Publish to the feed from the same chat.                                |                           |

My [earlier title count](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/platforms-original.csv) included [CrazyGames](https://docs.crazygames.com/), [Arkadium](https://corporate.arkadium.com/newsroom/arkadium-unveils-new-third-party-publishing-for-game-developers-alongside-its-apf1-one-million-dollar-fund/) and [Neon Gamewall](https://neongamewall.com/about). Those three are outside the 29. Arkadium had already announced a $1 million publishing fund in 2024. Neon Gamewall reviews games hosted elsewhere and said it had picked six of 92 submissions.

Who was each homepage talking to?

On December 28, 2026, I opened each of the 29 homepages in a fresh browser session, signed out, with the language set to US English. I used a 1366 × 768 window and looked at what was visible before scrolling. [GameFoundry](https://www.gamefoundry.net/) and [Phaser](https://phaser.io/) showed me verification screens, so I used the text of their homepages from the search index. Leaving those two out gives me 18 for play, four for making games and five for both.

I went by the headline, the most prominent buttons and what took up the most space. A featured game or a catalogue counted as *Play*. A prompt to make a game, a set of development tools or an offer to host my game counted as *Make*. I counted invitations to first-time creators as well as pitches to professional developers. I used *Both* when the page made a big pitch for each. [Nimble Fox](https://nimblefox.ai/) literally split the screen down the middle. [Clawcade](https://clawcade.gg/) was a closer call because it offered to make a game for me right above two rows of games I could already play.

On the 18 pages I put under *Play*, I also looked for a button or link with words inviting me to make, submit or publish a game, or a link explicitly for developers. I left out unlabeled icons and anything I’d have to open a menu to find.

| Homepage | Main pitch                                                                                                                                     | What I saw |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| Play     | Tank Rush Multiplayer fills the banner, with a Play Now button beside the game art. *Also visible — “Upload a game”*                           |            |
| Play     | Trending and New Games fill the page. Create and share sits in the sidebar. *Also visible — “Create and share”*                                |            |
| Play     | The page invites you to browse or play Duck Loop. Submitting a game is a smaller text link. *Also visible — “Submit a game”*                   |            |
| Both     | The headline pairs making and playing. A Studio link sits next to the console download.                                                        |            |
| Play     | A motorcycle game appears next to a pitch to play and get the app, with recommendations below. *No visible creator label.*                     |            |
| Both     | A banner invites you to request a custom game just above two rows of games to play now.                                                        |            |
| Make     | The main button deploys your game. The demo shows what the hosting service can do.                                                             |            |
| Play     | A weekly list of new releases and a game of the day with a Play button take up the main area. *Also visible — “Create”*                        |            |
| Play     | The main grid ranks games for today and offers genre filters and recommendations. *No visible creator label.*                                  |            |
| Make     | The opening text offers tools for indie developers and a form for describing a game. *Based on indexed text.*                                  |            |
| Make     | The headline offers help shipping a game. A creation prompt appears above a gallery of games, tools and assets.                                |            |
| Play     | A featured PC game, Camp Sunshine, leads into a store with releases, deals and demos. *No visible creator label.*                              |            |
| Play     | A phone preview offers Space Empire and a Play now button next to a QR code. Developers get a separate link. *Also visible — “For developers”* |            |
| Play     | Rows of PC and mobile games dominate the page. The invitation to make one sits in the header. *Also visible — “Make a game free”*              |            |
| Play     | Butter Fingers fills the screen with an invitation to pull off a heist with friends and a Play Now button. *No visible creator label.*         |            |
| Play     | Gummy Cat Cottage gets a full-width feature and a Play now button above a shelf of games. *Also visible — “Create”*                            |            |
| Both     | The opening panel explains how to play, change someone else’s game and make your own above a grid of games.                                    |            |
| Both     | The screen is split down the middle between Play and Create.                                                                                   |            |
| Make     | Start creating is the main button. Offers for models, the engine and developers sit below it.                                                  |            |
| Make     | The homepage offers a game creation tool and a framework for writing your own code. *Based on indexed text.*                                   |            |
| Play     | A featured racing game, Afterthrone, leads into genres and games to play with friends. *Also visible — “Create”*                               |            |
| Play     | Trending games and genre shortcuts fill the page. The publishing button sits next to the search bar. *Also visible — “Publish game”*           |            |
| Both     | The headline invites you to play and publish. An upload panel sits beside featured games and above matchmaking.                                |            |
| Make     | The main prompt asks what game you want to make. The examples below show what others have made.                                                |            |
| Play     | Fluid Canvas Sandbox has a Play button, followed by a For You feed of games and interactive posts. *No visible creator label.*                 |            |
| Play     | The featured game, earth (modded), has a big Play button. Make a game sits in the top navigation. *Also visible — “Make a game”*               |            |
| Play     | The page opens with genre filters and a catalogue of games. Publishing tools are in the header. *Also visible — “Submit Game”*                 |            |
| Play     | A featured mod has a Play now button. A smaller link underneath invites you to share your own game. *Also visible — “Made a game? Share it”*   |            |
| Play     | The feed opens on a single game, Pata Turbo, with a large play button and controls to move to the next game. *No visible creator label.*       |            |

By coincidence, *play* appeared as a whole word in 18 page titles too. Only 13 were the same sites. [Download my notes and all 29 titles](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/platforms.csv) if you want to change any of my calls and [rerun the count](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/check-counts.py).

I picked these sites because they support publishing from a coding assistant. This tells me what they put on the homepage that day. I don’t know who actually visited or where the companies spent their advertising money.

Did people get more views and likes talking about making games?

I went back to the [same 148 posts](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/social-posts.csv) and split the ones aimed exclusively at creators into three groups. I put game design, development tools, mods and interviews about making games under *Make*. I kept the requests for submissions and publishing instructions separate. The rest included things like funding, analytics and avatar tools.

| Topic on X | Posts | Median views | Median likes |
| ---------- | ----- | ------------ | ------------ |
| 49         | 111   | 2            |              |
| 14         | 536.5 | 8.5          |              |
| 7          | 27    | 1            |              |
| 8          | 358   | 10           |              |
| 8          | 1,705 | 25.5         |              |
| 22         | 1,586 | 20.5         |              |

Combining those three groups on X gives me 29 posts with a median of 366 views and 5 likes. I used the opening post’s counters even when the game link was in a reply. [X counts repeat views and includes promoted posts](https://help.x.com/en/using-x/view-counts). I can’t tell how many people clicked a link or whether anyone paid to promote a post.

For the [three Astrocade threads](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/#game-post-views), I checked the [account timeline](https://www.nitter.cf/playastrocade) against the individual post IDs. In [the spreadsheet](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/social-posts.csv), filter to `site = Astrocade`, `network = X` and `focus = Play`. The opening post has its own URL and view count (`post_url`, `x_views`). The reply with the game link has a different pair (`thread_followups`, `x_reply_views`). I used UTC dates and left out the counters on posts by anyone Astrocade quoted, including Sam Altman. A person can see both posts, so adding the counters wouldn’t tell me how many people saw the game.

Ten of the 49 recommendations came from PlayDrop in the last three days. Leaving that account out raises the median from 111 to 345 views.

I used the public counters I saved on December 28, Eastern time. The X mirror showed a heart with no number 29 times, including 22 game recommendations and one post about making games. I counted those as zero. Leaving them out gives me 4 likes for *Play* and 10 for *Make*.

Some posts had weeks to pick up views and others had hours. If I cut December 26–28 from both groups I get 359 views for *Play* and 536.5 for *Make*. Comparing medians within each account, game recommendations got more views at GameFoundry, Phaser, Playgama and Rosebud. Genex went the other way. Each comparison had just one or two posts on at least one side.

On LinkedIn I could only see reactions, with a median of 0 reactions on 12 game recommendations, 4.5 on eight posts about making games and 10 on four about publishing. Fifth Door alone accounted for ten of the 12 recommendations.

[Post and reply counts](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/social-posts.csv) · [Run the comparisons](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/check-counts.py)

What showed up under #astrocade on TikTok?

On December 28, 2026 (US Eastern time), I saved [16 results from Discover](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/tiktok-discover.csv) while signed out and [59 from the hashtag page](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/tiktok-hashtag.csv) while signed in. Eleven videos appeared on both pages. I removed those duplicates and six about [the old Bally console](https://www.tiktok.com/@retrotecheq/video/7108397774185581830), leaving [58 videos from 32 accounts](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/tiktok-videos.csv). Your feed may look different.

I looked at the captions first. On the hashtag page, 37 videos about the platform actually had #astrocade in the caption. Seven asked me to play, four pitched making games and 26 did neither. For example, I counted [a request to comment for a game link](https://www.tiktok.com/@kevingamesit/video/7724507537474686260) as *Play* and [a pitch for the MCP integration](https://www.tiktok.com/@xtrm_raze3/video/7700017699945975073) as *Make*. [“did she get my hint”](https://www.tiktok.com/@genee.lee/video/7716875219259968798) went in the unclear group.

I sampled nine frames from near the beginning to near the end of each of the 58 videos and checked extra frames on eight. I also ran a local speech recognizer on 16 clips as a spot check. I based the counts below on what I could see, so I could have missed a quick cut or a spoken pitch.

I counted a game or quiz in progress as *Game*, even if the person never told me to play. *Make* covers a walkthrough of how to create or submit a game, or an explicit invitation to do it. I used *Both* for videos that pitched playing and creating, and left things like skits with a random matchup filter in *Other*.

| Videos | Game | Make | Both | Other |
| ------ | ---- | ---- | ---- | ----- |
| 37     | 6    | 2    | 13   |       |
| 28     | 3    | 2    | 4    |       |
| 23     | 0    | 0    | 3    |       |

Each row is a subset of the one above it. Of the 26 with unclear captions, 12 showed a person above the game with the Astrocade name on screen. Nine were [the same guy playing the same word game](https://www.tiktok.com/@genee.lee/video/7716875219259968798). Across all 58, I saw the split screen with Astrocade branding 17 times.

The four videos asking for the same comment came from three accounts across the full sample. [One used #astrocadepartner](https://www.tiktok.com/@chuddlercheese/video/7724530303980621057) so it’s outside the 37 with the exact hashtag. I don’t know whether somebody sent them a template or they copied each other.

You can also miss the pitch if you only watch the first few seconds. In [this dating skit](https://www.tiktok.com/@nuju_08/video/7719403455856528653) I didn’t see the Astrocade logo until about 52 seconds into a 57-second video.

The player labeled [*Mermaid Lagoon*](https://www.tiktok.com/@vibecreai/video/7720935959059008774) “Promotional content.” [TikTok uses that label for self-promotion](https://support.tiktok.com/en/business-and-creator/creator-and-business-accounts/promoting-a-brand-product-or-service?lang=en) and a separate “Paid partnership” label for third-party branded content. I couldn’t verify which creators, if any, Astrocade paid for these videos.

The LaunchPoint offer counts the first 14 days and pays once per video based on the platform where it got the most views. TikTok was one of four eligible platforms. The separate creator contest excludes paid amplification under section 10A.5. Neither program tells me how much Astrocade spent on ads or how it counted plays in October.

How did I check who posted the games on AIGameShare?

I saved [the daily catalogue totals](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/aigameshare-growth.csv) from [AIGameShare’s stats page](https://www.aigameshare.com/stats) at 9:45 p.m. UTC on December 28 and matched them to [the first 17 pages of listings](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/aigameshare-listings.csv) sorted [newest first](https://www.aigameshare.com/games?sort=new#all-games). I compared two four-week periods ending on Sundays and left out December 28, which was still in progress. The site only counts games still up when I checked.

On December 26 alone, 237 of the 239 games linked back to Nil’s account. The other two were [*Alien Shipwrecks*](https://www.aigameshare.com/games/alienshipwrecks) and [*TIME SCAR*](https://www.aigameshare.com/games/timescar).

The listings file shows the date inferred from that order and the profile credited on each game. I checked the publication times on both sides of the cutoffs and on the two December 26 games credited to other accounts. Those 12 timestamps are in the last column. I also checked the links against [Nil’s profile](https://www.aigameshare.com/profile/nil). A game listed under an account could have been made earlier or by somebody else.

Which sites did I check and what counts as a duplicate?

The December 27 snapshot covers posts dated August 24 through December 27, 2026. Here’s how many distinct X posts I found in each source.

| Source | Posts |
| ------ | ----- |
| 648    |       |
| 559    |       |
| 235    |       |
| 193    |       |
| 161    |       |

That adds up to 1,796 because, for example, four sites linked to [the same post about *Slopwater*](https://x.com/theo/status/2131472985521607127). I counted each post ID once, took its date in UTC from the ID and ignored capitalization when counting handles. I dropped a truncated link to [*Blackout District*](https://neongamewall.com/game/blackout-district) that was also present in full.

In the full file, each directory column links to the listing where I found the post. GameLists is the two AgentPlugins galleries. One post appears on two NeonGameWall pages, so I kept the second link in an extra column. In the smaller file, 1 means I found the post there and 0 means I didn’t.

I used genre searches on NeonGameWall and looked at Player1AI pages updated since November 1. The directories also include updates, reposts and demos that aren’t games. Where X wouldn’t load I used the copies on the listing pages. The pictures earlier in the article include games I found separately on GitHub.

Where did the playtime and player numbers come from?

I copied the daily labels from AIGameShare’s 30-day chart on December 28. They add up to 1,261 plays and 2,540 minutes. The site’s separate total for the period was 2,547 minutes, which is what I used for the average. The daily labels only show whole minutes. The chart above leaves out the 13 days with zero plays.

For Astrocade I divided [each month’s plays by that month’s players](https://www.astrocade.com/blog/astrocade-125-million-funding). For October, 350 million divided by 15 million is 23⅓. Astrocade says it had *more than* 15 million players, so the actual ratio would be lower using that play count.

The [creator dashboard](https://www.astrocade.com/blog/analytics-transforming-creation) explains the 30-second threshold. The [contest rules](https://www.astrocade.com/contests/100k-creator-contest-2026/rules) define a play for that competition and describe how Astrocade handles invalid plays in sections 10.2 and 10.3.

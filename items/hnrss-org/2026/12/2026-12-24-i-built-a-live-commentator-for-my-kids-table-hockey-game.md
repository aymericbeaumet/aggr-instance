---
title: I built a live commentator for my kids' table hockey game
link: https://simedw.com/2026/12/23/tinyrink-ice-hockey/
source: hnrss-org
published: 2026-12-24T10:33:33Z
updated: 2026-12-24T10:33:33Z
first_seen: 2026-12-25T02:59:20.569368609Z
authors:
- Brajeshwar
content: extracted
html: 2026-12-24-i-built-a-live-commentator-for-my-kids-table-hockey-game.html
remote_preview:
  url: https://simedw.com/2026/12/23/tinyrink-ice-hockey/images/tinyrink-cover.jpg
  alt: I built a live commentator for my kids' table hockey game
---

TL;DR: TinyRink is an iPhone app that tracks the puck and players in a game of table hockey in real time, does live commentary and puts together a highlight reel afterwards.

Your browser does not support the video tag. \
*I cut a six-minute game down to 51 seconds. On the right you can see where the phone thinks everyone is. I added the commentary and sound effects afterwards and corrected the score (more on that later).*

I'm currently up in northern Sweden on our annual family skiing trip. We've never been particularly strict about when you're allowed to open Christmas presents, so a few days ago my kids got a table hockey game.

Unfortunately, I injured my foot a while back and haven't been able to join the others skiing. This left me with some downtime.

After playing a few games with the kids I started thinking it would be quite fun to have someone enthusiastically commentate on our games the way they do on TV.

## Mounting the camera

Had I been at home I would probably have set up two or three cameras at different angles. Here I had my phone and a lamp which conveniently hangs quite low over the kitchen table.

I didn't really have any tools available so I went to the store and bought some steel wire and made a tiny harness for my phone.

![My iPhone hanging in a steel wire harness from the lamp above the table hockey game](https://simedw.com/2026/12/23/tinyrink-ice-hockey/images/tinyrink-lamp.jpg)

![View from above showing the steel wire holding the iPhone against the lampshade and the puck circled on screen](https://simedw.com/2026/12/23/tinyrink-ice-hockey/images/tinyrink-overhead.jpg)

*I suspect MacGyver would have managed without the trip to the store.*

Getting the whole game in the picture took a few attempts. Keeping it there is a bit tricky as we tend to move the game around while playing.

## Tracking

It seemed like a pretty simple computer vision problem. We have a large white rectangle, a black puck on a mostly white background and 12 players who are very limited in where they can go.

I started off by taking a photo of the game and drawing in all the tracks the players can move along. Now I just needed to figure out how to map whatever the phone was seeing back onto my photo.

All the advertising on the ice is quite handy for this. Every so often I use ORB in OpenCV to match little details in the logos to the ones in my photo. From those matches I calculate a homography which gives me the same overhead view each time. In between I follow the points using optical flow.

I got this working in the morning. By the time the skiers came home in the evening (I'm using evening very liberally here as the sun sets before 3 pm) the lighting had changed and I couldn't find the players.

Luckily I know which bits of the ice are supposed to be white. I use those to adjust the red, green and blue channels in 12 different areas and interpolate between them.

I look for a blue helmet next to a yellow jersey or a red helmet next to a white one. From the position of the helmet I can work out roughly where the player's feet ought to be and which tracks he could be on. I do the matching for all 12 players in one go as otherwise two neighbouring rods can end up claiming the same helmet.

## The puck

All the advertising on the ice was considerably less handy for finding the puck.

There are also 12 black lines on the ice, all with nice rounded ends, and occasionally someone will park a player on top of the puck.

I started off looking for dark round things of roughly the right size. This worked surprisingly well apart from the puck occasionally teleporting from one end of the rink to the other and back again.

With a Kalman filter I can use the position and velocity of the puck to get a pretty good idea of which of the dark round things is the puck in the next frame. Until someone hits it.

I trained a tiny CNN (4,761 parameters) to score how likely each of these dark round things is to actually be a puck.

![The same patch of ice 42 ms ago, 17 ms ago and now, with the puck coming into view](https://simedw.com/2026/12/23/tinyrink-ice-hockey/images/tinyrink-puck.png)

I crop out the same patch of ice in three frames and shrink each crop to 20 × 20 pixels. If I'm looking at the end of one of the tracks it'll most likely have been there 42 ms ago as well. The network gets the current crop in colour and the two older ones in greyscale. The weights and biases take up all of 19 kB.

I ran an earlier 54-second recording through each version of the tracker. I marked the puck by hand in 67 frames, deliberately picking some tricky ones. Anything within 14 pixels of my mark counted, including guesses based on where the puck was heading.

For the teleports I could be a bit lazier. I counted jumps of more than 90 pixels from one frame to the next across all 6,422 frames.

| Version             | Found the puck (67 frames) | Teleports (6,422 frames) |
| ------------------- | -------------------------- | ------------------------ |
| Original            | 49/67                      | 68                       |
| Kalman filter       | 56/67                      | 7                        |
| Kalman filter + CNN | 63/67                      | 1                        |

There's a fairly easy way of getting the last column down to 0 by never reporting a puck. The last version did in fact give up on about 14% of the frames. I also did most of the tuning on this game so take the numbers with a pinch of salt.

## Keeping score

In the six-minute game at the top of this post I beat my son 3–2.

According to the app I lost 0–2, much to his delight. It got both of his goals and missed all three of mine.

The problem with detecting a goal is that the puck disappears. It also disappears when the goalie saves it, so I look at where the puck was heading as it disappeared and wait about 0.4 seconds to see if it comes back out again.

For two of my goals the tracker immediately found a puck elsewhere on the board and decided the shot had been saved. Looking back a few frames I could see that the new "puck" had been sitting there all along. So now I check for that. The other goal was from so close to the net that I didn't have enough points to work out where the puck was heading.

After fiddling around with this a bit I managed to get all five goals running the same game through again. You can also just correct the score in the app.

I didn't want to depend on an internet connection for any of the commentary. Initially I tried Kokoro, which is a very capable local text-to-speech model, but I couldn't really get it to sound excited enough whenever a goal was scored.

Since there's a fairly limited number of things that can happen during a game I decided to pre-generate all the audio instead. I went with Gemini 3.8 Flash TTS which I've used for a bunch of other projects.

It turns out the tricky bit is getting him to shut up.

I ran that same 3–2 game through the commentator again. With the score at 2–2 he decided the puck was stuck and started saying "We may be here until spring". 0.7 seconds later Red scored the winning goal.

*I put this together from the app's sound clips using the timings from the replay.*

If someone scores while he's talking I cut him off mid-sentence. I pick the clip before updating the score so I know if Red just equalised, took the lead or made it 7–1.

For the rest of the commentary I keep track of how long the puck's been in each part of the rink and how far it's moved recently. If it goes into a corner I wait 320 ms to see if it's still there before saying anything. In front of the goal I'm a bit more impatient and give it 120 ms.

Even then he'd happily tell you the puck was up against the boards several times in a row. Here's a slightly shortened version of the Swift code that decides whether he gets to say anything.

```
let pause = event.urgent ? 2.25 : 3.25
let repeatAfter = event == .boards ? 12.0 : 6.0

guard time - lastCall >= pause,
      time - (history[event] ?? -.infinity) >= repeatAfter
else { return nil }

history[event] = time
lastCall = time
return playByPlay.next(event)
```

*All times in seconds.*

If he's still talking when an ordinary comment comes along I just throw it away. There's very little point in queuing up a bunch of observations about where the puck used to be.

We spend quite a bit of time trying to get the puck out of places neither of us can reach. If it stays in roughly the same spot along the boards or behind the goal for a couple of seconds he gets to make fun of us. I give it a little leeway as we're usually poking at it.

I now have a variable called `jokeLocation`. If the puck is still there a few seconds after the first joke he gets to have another go. "It’s moving! No, sorry. That was my chair."

If we do manage to get it out onto the open ice he can interrupt himself to announce that as well.

I had to add quite a lot of variation here as it got very repetitive very quickly. I'm up to 197 sound clips, 50 of which are variations of someone shouting that there's been a goal.

## Highlights

I record at 120 fps to have a fighting chance of tracking the puck when someone hits it really hard. A nice side effect is that I can slow the video down to a quarter of the speed and still have 30 fps. The phone doesn't always keep up with the analysis though. In our six-minute game I recorded 42,996 frames and managed to look for the puck in 35,132 of them.

At the end of the game the app puts together a highlight reel showing each goal at normal speed and then again in slow motion.

## Which way is the player facing?

I also wanted to work out who's got the puck. There's quite a difference between having it right in front of your stick and having it the same distance behind your back.

The app uses another CNN on 64 × 64 pixel crops of the players to estimate the angle of the stick. I use this to estimate possession in the post-game stats. The commentator doesn't use it yet.

Then I remembered some work I used to do with 6D pose estimation. Normally you'd have to figure out the position and rotation of an object in 3D. Here the poor guy is screwed to a rod so I only have to figure out how far along the track he is and how much he's rotated.

I made a little 3D model of the player and rendered him at different positions and angles to see how well the outline, colours and stick lined up with the camera image.

Your browser does not support the video tag. \
*In this shot from another recording he turns into a blur. I've assumed he did one full turn. He could just as well have done two.*

Going halfway between the two estimates worked best. For the skaters I'd managed to find, the average error went from 11.6 to 10.5 degrees on the clips I'd used for tuning.

I didn't think a single degree was worth the extra complexity, so the 3D model stayed on my laptop.

## Heatmaps

I was curious how much we actually use the different players. I know where each player can go as I've drawn the tracks myself. What I didn't know was how much time one of them spent parked behind the other team's goal.

![The puck spent time all over the rink, particularly along the boards and behind Blue's goal on the left.](https://simedw.com/2026/12/23/tinyrink-ice-hockey/images/tinyrink-heat-puck.png) ![The player on Red's fifth rod follows a curved path along the bottom left boards and behind Blue's goal.](https://simedw.com/2026/12/23/tinyrink-ice-hockey/images/tinyrink-heat-red.png)

*Same six-minute game. Blue's goal is on the left. The colours are relative to each map's busiest spot.*

The chap on Red's fifth rod spent just over a minute in that one little spot behind Blue's goal. He spent all of 36 seconds sliding back and forth along his track. In his defence, I'm the one operating the rod.

## Conclusion

My foot is feeling better so I can hopefully join the others skiing soon. This was a fun project. It's not often I get to work on a computer vision problem where I can sit down and draw in all the possible places each player can be.

The kids are enjoying it too, although I suspect my son preferred the version that missed all my goals.

If people are interested I might clean up the app and release it.

Merry Christmas.

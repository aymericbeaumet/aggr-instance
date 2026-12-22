---
title: Simulated Violin
link: https://www.virtu.is/p/simulated-violin
source: hnrss-org
published: 2026-12-21T10:33:00Z
updated: 2026-12-21T10:33:00Z
first_seen: 2026-12-22T18:12:58.131718624Z
authors:
- chaosprint
content: extracted
html: 2026-12-21-simulated-violin.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!G3G-!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F04f9e3fb-b1a0-441d-a4f4-90d26df91524_1920x1080.png
---

I made a playable, physical model of a violin. Strings, body, bow and fingers are all simulated from published measurements and friction laws. There's no machine learning, no recorded samples, and no signal processing to make the sound. The simulation can also be visualized.

Disclaimer: this is a technical experiment, not a performance. The more of this work I do, the more firmly I'm convinced that artistic expression is what defines us. For me, building the simulation was the work, not the humanless (soulless) output produced. I'm moved infinitely more by a live performance. Go see local chamber music. Take music lessons. Donate to a community theatre group. Get around a table with others and sing folk songs.

That being said, I had several moments of true joy being able to see how complicated the human biodynamic system is, and all the variables that virtuoso strings players command effortlessly in realtime. Taking it apart and studying it didn't make it any less miraculous to me. Now to the details.

- The strings, bridge, and body are solved into a single set of resonances.

- Every resonance is computed by its exact solution at each step continuously.

- The force push step is also applied exactly.

A plucked or ringing string sounds at exactly its computed frequencies and dies away exactly at its computed rate. Steps are computed 96,000 times a second, and the player's movements are calculated at 3,000 times a second.

I've been experimenting with generated classical performance over the last few months, using ML techniques and plain old sample synthesis. I haven't written up my choral or accompaniment work yet, but I was working on that when I needed some strings. I did basic sampling and they sounded terrible. Then I tried some neural models based on real playing input. The first one turned out okay but wasn't compelling. When I tried to simulate resonances and double stops it fell apart. I messed with [BigVGAN](https://research.nvidia.com/labs/adlr/projects/bigvgan/), a diffusion transformer based on [VIOLET](https://arxiv.org/abs/2608.07944), and tried improved sample techniques. Others have done this successfully, but I was pretty disappointed.

Then I thought — what if I just made the violin itself? Could I model it entirely with the math and physics models and create a virtual version of the instrument that behaves like the real one? Was that crazy?

![](https://substackcdn.com/image/fetch/$s_!Cg0v!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F875585c6-3169-457e-87e2-2c8be979a944_1745x779.png)

It was crazy, and it also worked. There's a wealth of open material on string models, equations, friction, radiation, etc., and a lot of open simulation data, but I couldn't find anything that ran a simulation you could play and listen to. I also have an interest in simulating human imperfection, and samples and neural modeling didn't allow for unusual acoustic techniques, preparing the violin, or plain old overpressure and poor technique. I wanted an instrument I could play both well and terribly. So I set out to do it.

![](https://substackcdn.com/image/fetch/$s_!NmT1!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F746dd769-7a68-4a16-a71d-d6caf7a9c52e_1701x738.png)

Left: an open G midpoint, moving with the bow and towards the instrument. Right: the string velocity over two periods: sideways, twist, and toward the instrument.

First, I modeled the way the string moves, twists, and bends. Four times for four strings, and then join to the bridge and the body of the violin. This created a single mass, damping, and stiffness system. The first version of the simulation then solved that system to get the complex resonances of the actual instrument.

![](https://substackcdn.com/image/fetch/$s_!6cuc!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb29be9a6-1aba-499d-b067-840c96b40cb5_1534x802.png)

Violin resonance of strings and body, by frequency and decay.

![](https://substackcdn.com/image/fetch/$s_!xC-V!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbe29668e-f76d-4c69-95b8-f74fea1e6ea6_1468x1015.png)

Bowing an open D with its sympathetic resonances.

That solution, surprisingly (to me), immediately produced a lot of the real violin sounds, including unplayed strings ringing in sympathy and the beginnings of an open [wolf note](https://www.nature.com/articles/097362a0). One theme here is that there were plenty of places at which I might have stopped in wonder, but instead pressed on, hopefully to come back later. At any rate, I had a virtual, physical, violin.

![](https://substackcdn.com/image/fetch/$s_!crSM!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F25c3fd8f-cfe3-4b1f-91a0-51f30017adfc_1770x676.png)

Bow friction while bowing the open G. Left, a classic friction curve; middle, a thermal law; right, the enhanced law the simulation uses. (You can see the string sticking to the bow on the left side of each.)

![](https://substackcdn.com/image/fetch/$s_!ABkP!,w_1456,c_limit,f_auto,q_auto:good,fl_lossy/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa43253be-be90-4614-869f-d648be745862_728x419.gif)

Bow movement on string, 0.1x realtime.

Then to the bow. I looked at recent work on rosin friction, which produced a friction curve in sliding speed, computing contact heat, which, again surprisingly (to me) directly solved the bow sticking and slipping over the strings. The bow got a seeded unevenness to make it hiss a little. Then I generated the bow object. The interaction between bow and violin allowed it to fall onto the string or bounce off of it. The model is single-contact (where in reality it has a width and a couple hundred hairs.) I'm not sure how much that impactd simulation fidelity or the ability to produce certain faults like incorrect bow contact.

![](https://substackcdn.com/image/fetch/$s_!Jeqy!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9b8be84b-4225-40ff-abb9-0faf33041898_1495x984.png)

Note production as a function of bow force.

![](https://substackcdn.com/image/fetch/$s_!k4f3!,w_1456,c_limit,f_auto,q_auto:good,fl_lossy/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F114d9a40-0109-43a5-89af-dd757fa2d43d_728x273.gif)

String shape under increasing finger force.

Then the fingers. Or, more precisely, a pretty basic model of fingertip pads. The pads are two contact points 8mm apart, which press the string onto the fingerboard. Fingers create some of the dynamics heard on the real instrument. Pressing hard stops the note; light press creates harmonic; half-pressing causes buzzing.

After building the full model simulation, I ran into my first major problem as soon as I tried to test it. As it is a "real" instrument that responds mostly like a real one, and learning violin isn't too easy, I needed to teach something to play the violin. My own mediocre playing certainly didn't qualify.

Accordingly, I had to begin relying on my ear. I calibrated a few basic parameters from the physical model. Does the string slip or glide evenly across the string? Is it in tune? Does it start quickly when the bow is drawn over the string? Is it loud for heavy strokes and softer for lighter strokes? Where do notes disappear into scratch? These are all things strings players know instinctively and respond to in real-time. No longer bounded by real-time physics, I just started running brute-force trials against each string of each instrument, for each note, and listened to the results.

![](https://substackcdn.com/image/fetch/$s_!I7uY!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Febd33e8d-630e-48dd-ba73-333257cea345_1192x779.png)

Practicing a single note. How many vibrations did it take for the note to sound clean, based on bow weight and acceleration? Repeated for every note, double-stop, and transition, this became unwieldy.

At this point I also considered and opted not to include a person’s arm and the rest of their body in the simulation. I think it could be done, and the impact in weight and body structure on sound could be measured. Another point of wonder I just ignored. (But this would come back into play during the visualization phase as a limitation.)

At first I settled for learning each note individually, by semitone, finding the best sound for each one. Then I could have it play a chromatic scale, and I thought maybe that would be enough to simulate the whole instrument.

0:00

-0:11

Nope. In isolation, one copy of each note is essentially the same as a recorded sample. In reality, every transition, bow between multiple notes, changing strings, all of the subtleties in actual performance, all sound different in context. I built in a "rehearsal" to practice every individual note transition, double stops, runs, speed, and volume. Too many variables, and they were really difficult to manage. Then I realized I probably couldn’t even model sliding the finger up the strings or even trills. Way too many data points.

This is also where I learned that the system couldn't produce natural phrasing. You can hear this in the video where the performance clearly plays some phrases incorrectly. This is fixable, I think.

![](https://substackcdn.com/image/fetch/$s_!UxpE!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe61b5fc0-a928-4026-8cf5-e80663de5f0f_1452x1108.png)

Practicing a bow change between two notes.

After a lot of messing around, I realized this trial system was brittle and was never going to give a solid model, especially if I wanted to then apply this model to the rest of the string instruments. I also spent a lot of time here looking at comparative datasets for viola and cello and where technique is shared/not shared between instruments. Because the data varied so much between instruments, I used some instinct as to what research might transfer.

Finally, I reached a rule-based system that allows the player to play the instrument consistently in a reasonable series of cases. The instrument "supports" techniques like pizzicato, *sul ponticello,* and so forth, but the player program needs to learn how to "play" any of these techniques. (The word "supports" is sort of odd here since as a continuous model it does basically whatever a violin would.)

![](https://substackcdn.com/image/fetch/$s_!W9lP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F40c29217-ea7e-492b-8b58-58b699017b27_803x661.png)

Bow speed vs. stroke length. This is from actual motion capture of violinists

This, in turn, opened up some interesting possibilities. There are some datasets with faults or unusual techniques, but a sample instrument you can just prepare the strings on, knock on its body, or drop it on the ground is really intriguing. Some examples, generated directly from the physical model:

tapping on the body with a knuckle

0:00

-0:08

preparing the strings with items, like a paperclip or bolt

0:00

-0:07

dropping the violin on the ground

0:00

-0:03

I spent some time modeling violin damage, too, but then the simulation needs to care about gravity, broken wood, and a bunch of other physics I don’t know anything about, so I stopped fooling around and got back to work.

I then proceeded to replicate the systems for the viola, cello, and double-bass. I should go into that process in a separate post at some point, but "a viola is just a bigger violin" is... well, viola player jokes aside... It's true in some ways and not in others. Cellos and double-basses are larger and have more complex and lower resonance systems, and I just brushed the edge of what must be extremely interesting acoustic science on why we find their tone so appealing. Another point of wonder for later!

My first attempt at a string section was poorly balanced, which set off another iteration around mixing instruments with themselves and with each other, and I developed renewed appreciation for Bach's genius in arranging strings parts. It holds up to mathematical analysis centuries later. (So much of this modern apparatus just to tell us things we feel and know already.)

I created some small variation in individual performances and instruments so that it didn't sound like the same performer tracking themselves on every line — another benefit of a simulation, because I can tweak even tiny things like sub-millimeter bridge length, string characteristics, and tone, as well as how faithfully a player plays the music, whether they're likely to come in early or late... just a wealth of little details to increase realism.

Finally, after a lot of work, I mixed it all together and produced a fully simulated piece with *zero* string samples. (The continuo is a harpsichord sample.) And thus, [my favorite Baroque concerto](https://www.bachvereniging.nl/en/bwv/bwv-1048/).

Brandenberg Concerto #3, J.S. Bach, BWV 1048, first minute of first movement

0:00

-1:00

This was really rewarding, and I thought, great, amazing. I'll stop here. Ship it. Then... I thought about all the other telemetry the simulation produced, and I had *another* idea.

I could hear the violin. Could I *see* the violin?

![](https://substackcdn.com/image/fetch/$s_!oIQ2!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff05fe127-7fa0-4100-9724-24e9587d3c42_960x540.png)

I had sort of been tracking what I was building into the model and what it implied, but I wasn't thinking about doing any visuals. When I stopped to check, we had finger pads, bow angle, speed, attack, string behavior, and so forth. That implied we had fingering — sort of — but not necessarily plausible fingering. If it sounded good to me it didn't really matter how it was played. All of these simulated performers have a skill level gradient where 1.0 is "anything humanly possible", but my only real check on humanly possible was that it was real music people play. And I certainly hadn't bothered to simulate the entire human body, only the relevant contact points for playing.

I tested this by rendering a "contact track", which showed the positions of the fingers 3,000 times a second on the strings, as well as the speed, distance, and force of the bow. This came out as a companion track to the audio, although I suppose it could be used in concert with the simulation to re-create the audio too.

And so the second torturous phase began: aligning the instrument system with reality, so that what I saw matched what I heard. Some obvious errors in the physical model were fixed quickly with no real output on sound. But then came reverse-computing the hand position from the finger contacts, which was a whack-a-mole nightmare. The contact track doesn't specify how the fingers reach the position they need to be in by the next note. This required a lot of extrapolation from human body limits to make sure the hands and fingers don't move unrealistically and don't collide with the other objects in the system. I studied fingering systems and quickly got out of my depth. I suspect this shows as inaccuracy to trained violinists in the video, and I apologize.

Eventually I was able to force the two systems together so that the instrument as played was compatible with the visualization as rendered. This required dealing with floppy fingers, the hand colliding with itself, going into the violin, pressing too far into the board, how much give the strings could tolerate, etc., etc., and it was not fun or pretty. Where the visual model and the simulation conflict, I allowed a little inaccuracy in the visualization, or I'd still be tuning it.

Performances broke over and over again, with lots of regression as I tried to get to each checkpoint. Finally I managed to get an okay looking scale performance. Then scales in intervals, then simple melodies, and finally arrived at what I'd call "close enough".

![](https://substackcdn.com/image/fetch/$s_!5Wie!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd7e83bb0-233f-4f81-b1e0-eb145d4c8baa_960x540.png)

![](https://substackcdn.com/image/fetch/$s_!Wd1K!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F15a61020-32d4-468f-9e8f-1b89f23924ae_1600x900.png)

Terrible looking fingers.

![](https://substackcdn.com/image/fetch/$s_!tIOb!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F16a97bfc-039f-414e-8ccd-659cc47616a8_1600x900.png)

Collisions between hand and violin body.

Unfortunately, it's still not fast or especially effective. Solving the fingering positions believably runs at only about 0.15x realtime. The fingers contort into unusual, weird, and occasionally broken positions. There are still collisions here and there. I tried to solve all checks simultaneously but I think it would require going back into the audio and modeling more of the fingering and performance, and that would in turn likely regress the sound.

I won't claim the result is fully accurate or perfect, but it is essentially consistent as a full simulation of fingers, bow, and violin. That is to say: the functional part of this visualization emerges from the simulation. The visualization shows the instrument as it's actually being played, and playing the instrument produces this visualization.

The initial visualizations were just a static violin and the hands. It looked really dead, so I added some visual flair to make it look slightly more realistic. The model moves its eyes, breathes, and sways a bit with the music, just to give some impression of a live performance. This part is decorative only, and isn't part of the simulation or system. But it's always fun to do a little front-end polish.

Once I had that down, I created an environment, tracking cameras, and an edit list. I initially included some impossible camera angles like "on the bow", which made me nauseated, and "inside the instrument", which didn't show much. I settled on a concert hall venue with a very distant, low-depth-of-field audience and a spotlight on the performer. The tracking was all moved into [Blender](https://www.blender.org/) in order to render an entire performance. The edit list was then adjusted to use the audio and contact tracks as measures of "drama level" and "how busy the fingers are" to add some dynamism in the edit itself.

Then, the remaining boring model work. Getting the colors tuned properly, filters and motion blur, titles, focus, and an overnight cycle to produce the video you see at the top of this post.

![](https://substackcdn.com/image/fetch/$s_!CVES!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe49a52b3-bea8-45d3-a449-10bb7cce0aab_2880x1080.png)

The performer is still too stiff. A fully automated pipeline doesn't necessarily understand the "meaning" of what it's playing, or how the expression should emerge from the piece and the meaning itself. Motion capture is the traditional path, but some of my work on choral performances and translated recitation suggests some additional work.

The phrasing is wrong in places. There are still errors in playing. The audio system reads the music, but if the artistic choices aren't in the score, the player can't make them. Dynamics are followed, but abruptly.

These models run entirely locally, and they are comparatively slow. I've run compilation and optimization steps on each iteration, but it can still take a very long time to build, simulate, and render. Adding more rules or fidelity slows it back down again. The whole thing feels clumsy compared to how a human simply picks up a pound of wood and metal and extracts bliss. I'm okay with that.

I added a violin to my Christmas list. The real thing is always better.

I stood on the shoulders of many, many giants to produce this.

- Percival, [Physical modelling meets machine learning: performing music with a virtual string ensemble](https://theses.gla.ac.uk/4253) (Glasgow 2013); [SMC 2011 paper](https://zenodo.org/records/849976/files/smc_2011_057.pdf)

- Mansour, Woodhouse and Scavone, [Enhanced wave-based modelling of musical strings, Part 2: bowed strings](https://caml.music.mcgill.ca/lib/exe/fetch.php?media=publications%3Amansour_stringmodellingpt2_aauwa_2016.pdf) (Acta Acustica 2016); [Part 1: plucked strings](https://www.repository.cam.ac.uk/handle/1810/261228)

- Woodhouse, [Euphonics 9.6: friction and rosin](https://euphonics.org/9-6-friction-and-rosin-a-sticky-problem/); [9.6.2: thermal friction models](https://euphonics.org/9-6-2-varieties-of-thermal-friction-model/)

- Desvages and Bilbao, [Two-polarisation finite difference model of bowed strings with nonlinear contact and friction forces](https://www.ntnu.edu/documents/1001201110/1266017954/DAFx-15_submission_71.pdf/680773a8-e63b-4bf8-8e15-e83f8b75f96b) (DAFx-15)

- Maestre, Spa and Smith, [A bowed string physical model including finite-width thermal friction and hair dynamics](https://speech.di.uoa.gr/ICMC-SMC-2014/images/VOL_2/1305.pdf) (ICMC-SMC 2014)

- Demoucron, [On the control of virtual violins](https://www.diva-portal.org/smash/get/diva2:113911/FULLTEXT01.pdf) (KTH thesis, 2008)

- Beigi and Conneely, [Learned bow control on a measured bowed-string model](https://arxiv.org/pdf/2609.14990) (Columbia technical report, 2026)

- [Exploring the behavior of a strung computational Stradivarius violin](https://www.nature.com/articles/s44384-026-00049-6) (2026)

- Pauget Ballesteros, Lalitte, Lostanlen and Fritz, [CNSM violin dataset](https://doi.org/10.5281/zenodo.18696785) (CC BY 4.0); Mayer and Pàmies-Vilà, [mdw cello bridge measurements](https://doi.org/10.5281/zenodo.20797149) (CC BY 4.0)

- CNSM violin dataset (bridge admittances, recordings, motion capture of bow and violin), Pauget Ballesteros et al., 2026, CC BY 4.0. [https://doi.org/10.5281/zenodo.18696785](https://doi.org/10.5281/zenodo.18696785)

- "Dataset for the assessment of presence and performance in an augmented reality environment for motor imitation learning: a case-study on violinists" (motion capture of violinists' bodies, violins and bows), Ghent University, CC BY 4.0. [https://doi.org/10.5281/zenodo.8147435](https://doi.org/10.5281/zenodo.8147435)

- mdw cello bridge measurements, CC BY 4.0. [https://doi.org/10.5281/zenodo.20797149](https://doi.org/10.5281/zenodo.20797149)

- Fingering: Maezawa, Itoyama, Komatani, Ogata and Okuno, "Automated violin fingering transcription through analysis of an audio recording", [Computer Music Journal 36(3), 2012](https://repository.kulib.kyoto-u.ac.jp/dspace/handle/2433/198554).

- Woodhouse and Galluzzo, [Enhanced Tribological Modelling of Violin Rosin](https://link.springer.com/article/10.1007/s11249-025-02062-4) (Tribology Letters 73, 128, 2025)

- "Violin" by Voldepreuss, CC BY 4.0. [https://sketchfab.com/3d-models/violin-0162dea1b1044cd281c57af5e5fc2046](https://sketchfab.com/3d-models/violin-0162dea1b1044cd281c57af5e5fc2046)

- "Violin Home Work" by Matterhorn, CC BY 4.0. [https://sketchfab.com/3d-models/violin-home-work-0f09db23abbf435dae63a2623a1fb048](https://sketchfab.com/3d-models/violin-home-work-0f09db23abbf435dae63a2623a1fb048)

- The human figure: MakeHuman / MPFB (MakeHuman Plugin for Blender), code GPL-3.0-or-later, core assets CC0, by the MakeHuman community. [https://static.makehumancommunity.org/mpfb.html](https://static.makehumancommunity.org/mpfb.html)

- The figure's proportions: [ANSUR II](https://www.openlab.psu.edu/ansur2/) (US Army anthropometric survey, public domain) for the upper arm's length.

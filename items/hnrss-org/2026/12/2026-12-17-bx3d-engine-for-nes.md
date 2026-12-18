---
title: BX3D Engine for NES
link: https://www.bxfoundry.com/bx3d/
source: hnrss-org
published: 2026-12-17T14:05:39Z
updated: 2026-12-17T14:05:39Z
first_seen: 2026-12-18T02:05:21.342964636Z
authors:
- npongratz
summary: 'https://x.com/benjedwards/status/2133306912720486587 Comments URL: https://news.ycombinator.com/item?id=50935913 Points: 108 # Comments: 15'
content: extracted
html: 2026-12-17-bx3d-engine-for-nes.html
remote_preview:
  url: https://www.bxfoundry.com/bx3d/og-bx3d-oblo-v1.jpg
  alt: Oblo the gnome in his red cap beside the BX3D Engine for NES title.
---

**Release plans**\
I'm still working on smoother movement, fixing graphics glitches, and expanding BX3D. I plan to release more technical details and demo ROMs after those improvements.\
-- Benj Edwards, December 2026

## From a cave to an island

First of all, you’re looking at a very early incomplete, experimental 3D engine prototype for the NES. It’s still being actively developed and optimized, so this is just an early look.

Oblo the gnome is a character in a fantasy novel I began writing around 2006 and never finished, based on lore from my MUSH (a text-based online game). The novel gave its name to [*Breathing Earth*](https://www.bxfoundry.com/breathing-earth-nes/), a first-person NES game set in a network of torchlit caves that I created using Claude Code and Opus 5.5 in October.

I wanted a 1990s full-screen, full motion video look similar to a Sega CD game, but even more fluid. To make it happen, I asked Claude to render views of the tunnels ahead of time in a 1990s ray-traced style and divide each picture into tiles the NES could display.

![A Breathing Earth cave view with one 8 by 8 pixel tile enlarged](https://www.bxfoundry.com/bx3d/img/still-nes-tile.jpg)\
*Breathing Earth*’s caves are built from 8 × 8 pixel NES tiles.

Once I had an engine that could slice scenes into gradient tiles for shading, I thought: Why not develop a universal gradient library that can render any 3D object on the NES?

That idea led to a series of demos where Codex developed a tool that can display any 3D object on the NES by slicing it up into a tile library. After that, I decided to try to apply these techniques to a Super Mario 64-style 3D platformer. That led to *Oblo at River Fork*, a platform game demo in which the player can run across an island and turn the camera around Oblo.

## How BX3D draws River Fork

The cartridge stores 32 views of the island, one for each camera angle. All 32 share a library of 8 × 8 pixel tiles. Patterns of light and dark pixels give the hills their gradual shading, a technique called dithering.

![River Fork island scene beside the text 32 views, one tile set](https://www.bxfoundry.com/bx3d/img/still-32-views.jpg)\
River Fork’s 32 camera views share one set of tiles.

As Oblo moves, the NES tracks his position, the height of the ground beneath him and the direction the camera faces. It uses that information to select the tiles for the current view. In one section of the demo video, the gold rectangle on the island map in the BX3D overview shows which part of the landscape appears on the TV. The map appears only in the overview.

Even so, the game runs entirely independently on a real NES using no hardware acceleration beyond what an MMC5 mapper can do. Konami used Nintendo’s MMC5 mapper chip in Castlevania III for the NES in 1990, and it allows each 8 × 8 tile to pick its own palette, making for smoother transitions.

The cartridge stores Oblo’s sprite in 16 sizes. The NES switches between them as he runs toward or away from the camera. When he runs behind a hill, the NES hides the part of the sprite that the hill obscures.

![Oblo the gnome sprite shown at five of its 16 sizes](https://www.bxfoundry.com/bx3d/img/still-sprite-sizes.jpg)\
Oblo’s sprite comes in 16 sizes.

The BX3D overview combines footage of an original NES running the demos on an EverDrive N8 Pro with recordings from the Mesen emulator. The River Fork clip shows 38 seconds of uninterrupted gameplay on the original NES, filmed directly from a CRT television.

![Oblo at River Fork on a CRT television](https://www.bxfoundry.com/bx3d/img/still-real-nes-crt.jpg)\
*Oblo at River Fork* running on an original NES, filmed from a CRT television.

## Related Work

After creating this demo, I searched for prior art. I found earlier examples of 3D graphics on the NES include the wireframe space scenes in *Elite* and the rotating objects in vidstige’s [*nes3d*](https://github.com/vidstige/nes3d) demo. The latter independently explored similar ideas in tile-based compression. BX3D applies these principles to interactive 3D environments with player-controlled movement and camera positioning.

As stated above, I was mainly inspired by full-motion video codecs for Sega CD games. I also recalled Cinepak video compression techniques used in 1990s CD-ROM games. My leap was to take the idea of a video codec and turn it into a 3D codec. It turns out [other people have done that too in the past](https://graphics.stanford.edu/papers/light/).

## Credits

Benj Edwards designed and directed BX3D. OpenAI’s Codex, running the GPT-6.3 Astra model, wrote all of the code for the Oblo demo. The earlier tile compression technique for [*Breathing Earth*](https://www.bxfoundry.com/breathing-earth-nes/) was coded with Claude Code.

The project used [Three.js](https://threejs.org/) for 3D rendering, [NumPy](https://numpy.org/), [SciPy](https://scipy.org/) and [Pillow](https://python-pillow.org/) for image processing, [Clang](https://clang.llvm.org/) and the [cc65](https://cc65.github.io/) tools to build the NES demos, [Mesen](https://www.mesen.ca/) for emulator footage and [FFmpeg](https://ffmpeg.org/) for video production.

## BX3D FAQ

### Does it run on a real NES?

Yes, it runs on original hardware using only the MMC5 mapper found in Castlevania III (1990). However, it's a ROM file and currently requires a flash cartridge with MMC5 support like the EverDrive N8 Pro.

### Does it need 3D acceleration?

No, the demo runs without a dedicated 3D processor. The EverDrive mimics Nintendo’s MMC5 cartridge chip, which helps the NES access better color graphics and do basic math.

### How is this possible?

A computer prepares views of the island from different angles ahead of time. A tiny pattern of pixels, called a tile, might appear on several hills. BX3D saves space by storing that pattern once and reusing it. As the player moves, the NES assembles the 3D view dynamically from those tiles.

### Is it really 3D?

All 3D rendered on a computer is an illusion of one kind or another. Mathematically, the NES tracks Oblo’s position in three dimensions. If he disappears behind a tree, the player can leave him there and turn the camera until he comes back into view. The camera turns through a fixed set of angles, and Oblo is a flat image called a sprite that changes size with distance.

### How can I play it?

I plan to release a ROM once I get farther along with the game. I didn’t plan to release this page until a small preview of the game went viral on social media in December 2026. This is a bleeding-edge early prototype, with many more optimizations to go.

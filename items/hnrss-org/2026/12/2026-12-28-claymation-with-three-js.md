---
title: Claymation with Three.js
link: https://github.com/fournarin/claymation
source: hnrss-org
published: 2026-12-28T16:52:49Z
updated: 2026-12-28T16:52:49Z
first_seen: 2026-12-28T19:57:41.874853745Z
authors:
- _doctor_love
content: extracted
html: 2026-12-28-claymation-with-three-js.html
remote_preview:
  url: https://repository-images.githubusercontent.com/1492355998/c19f4932-8d42-43ad-aeaa-0de4e45ad043
  alt: Draw something and it comes alive in clay. A stop-motion clay kit for three.js, with a skill for your coding agent. - fournarin/claymation
---

## [![claymation](https://github.com/fournarin/claymation/raw/main/gallery/title.webp)](https://fournarin.github.io/claymation/)

**A clay kit for three.js and your coding agent.**\
Draw something and it comes alive. Describe a scene and it becomes a film.

[![A red clay cat stands on paper. A finger draws a blue circle beside it, which swells into clay and opens its eyes, then gets two legs and two arms pulled out of it. The pair turn up in a clay pond, on a floating island and beside HAPPY NEW YEAR in clay letters](https://github.com/fournarin/claymation/raw/main/gallery/draw.webp)](https://fournarin.github.io/claymation/)

[**Draw your own in the browser**](https://fournarin.github.io/claymation/)\
Nothing to install, nothing uploaded, and it works on a phone, so hand it to a child. Put your creature in a clay pond, on a floating island or beside your own words, and keep the film. Then [show us what came out](https://github.com/fournarin/claymation/discussions/32), the ugly ones too.

claymation is a clay kit for three.js, with a skill that teaches your coding agent to use it. Describe a scene, and the agent sculpts it, lights it, animates it twelve poses a second and renders the video. Every shape is made in code, with no downloaded models and no video AI.

Good for launch loops, page heroes, greetings, title letters and small games.

```shell
npx skills add fournarin/claymation
```

It works in Claude Code, Codex, Cursor and [many others](https://github.com/vercel-labs/skills). You need Node 22.20 or newer, and ffmpeg for video. Then ask for something:

> A clay cat asleep on a windowsill while rain runs down the glass, as a 6 second loop.

In our [test runs](https://github.com/fournarin/claymation/blob/main/evals/README.md) a scene took an agent 3 to 21 minutes. Those runs are all published, misses included.

## Four scenes that ship with it

|                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [![A clay breakfast: fried egg on toast, strawberries, a steaming mug, jam and daisies](https://github.com/fournarin/claymation/raw/main/gallery/breakfast.webp)](https://github.com/fournarin/claymation/blob/main/gallery/breakfast.webp) *"A clay breakfast on a wooden table: fried egg on toast, strawberries, a mug of coffee with steam, jam and daisies."* | [![A red and cream hot-air balloon beside a floating island with a cottage](https://github.com/fournarin/claymation/raw/main/gallery/balloon-hill.webp)](https://github.com/fournarin/claymation/blob/main/gallery/balloon-hill.webp) *"A hot-air balloon bobbing beside a little floating clay island with a cottage and a tree, birds and clouds drifting by. Loops."*                        |
| [![A clay frog hopping across drifting lily pads](https://github.com/fournarin/claymation/raw/main/gallery/pad-hop.webp)](https://github.com/fournarin/claymation/blob/main/gallery/pad-hop.webp) [Play it](https://fournarin.github.io/claymation/games/pad-hop/): *"A frog crosses an endless pond by hopping onto drifting lily pads."*                        | [![Clay letters spelling HELLO hop one after another beside a beating clay heart](https://github.com/fournarin/claymation/raw/main/gallery/clay-letters.webp)](https://github.com/fournarin/claymation/blob/main/gallery/clay-letters.webp) *"Rolled clay letters spelling HELLO hop one after another on a craft table, then the clay heart cut from a sheet beside them beats twice. Loops."* |

We polished these by hand over many rounds. The [films page](https://fournarin.github.io/claymation/showcase/) also has the ones made from a single sentence, labelled with how long each took.

## Without an agent

Edit a scene in the [playground](https://fournarin.github.io/claymation/playground/), or use the kit from npm:

```shell
npm install claymation three@0.162.0
```

[![A pink clay bunny with a red nose hops on the spot](https://github.com/fournarin/claymation/raw/main/gallery/bunny.webp)](https://github.com/fournarin/claymation/blob/main/gallery/bunny.webp)

```js
// bunny.js
export const meta = { seconds: 2, light: 'studio', set: { backdrop: 0xf3c871 }, lens: { vignette: 0, blur: 0 } };

export function build({ kit, scene, camera, aspect }) {
  const { sd, op, piece, eye } = kit;
  kit.frame(camera, aspect, { target: [0, 0.82, 0], dir: [0.12, 0.3, 1], width: 2.3, height: 2.3 });

  // kit.sd has the shapes and kit.op joins them. A piece is a shape, the box it fits in (two corners) and a colour.
  const ear = (side) => sd.capsule([side * 0.15, 0.75, 0], [side * 0.22, 1.22, 0], 0.1, 0.075);
  const body = op.blend(0.08, sd.ellipsoid(0, 0.42, 0, 0.42, 0.42, 0.36), ear(-1), ear(1));
  const bunny = piece(body, [-0.6, -0.1, -0.5, 0.6, 1.4, 0.5], 0xf58aa5, { material: { hand: 1 } });
  scene.add(bunny);

  for (const side of [-1, 1]) {
    const e = eye(0.09); e.position.set(side * 0.13, 0.54, 0.33); e.rotation.x = -0.3; bunny.add(e);
  }
  const nose = piece(sd.sphere(0, 0, 0, 0.05), [-0.1, -0.1, -0.1, 0.1, 0.1, 0.1], 0xd8435f);
  nose.position.set(0, 0.42, 0.37); bunny.add(nose);

  // Called twelve times a second with the time in seconds.
  return {
    update(t) {
      const h = kit.hop(t, 1, 0.35);          // one hop a second, 0.35 high
      bunny.position.y = h.y; kit.squash(bunny, h.s);
      bunny.rotation.z = 0.08 * Math.sin(Math.PI * t);
    },
  };
}
```

```shell
npx claymation bunny.js --mp4      # or --webp, --gif, --still 0.5 --size 4k, --glb for Blender
```

The command line needs three.js 0.162. In a page of your own, newer releases work too.

npm 12 skips the install scripts of packages you haven't approved, so `gl` is left unbuilt and the render stops with "Could not locate the bindings file". Approve it once and build it:

```shell
npm install-scripts approve gl
npm rebuild gl
```

### On a web page

The same files play live. This puts the balloon island into a page ([see one](https://fournarin.github.io/claymation/pages/landing/)):

```text-html-basic
<script type="importmap">{ "imports": {
  "three": "https://cdn.jsdelivr.net/npm/three@0.162.0/build/three.module.min.js",
  "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.162.0/examples/jsm/"
} }</script>
<canvas id="hero" style="display: block; background: #9fd3ea; width: 100%; aspect-ratio: 16 / 9"></canvas>
<script type="module">
  const kit = 'https://cdn.jsdelivr.net/npm/claymation@1.5.0/skills/claymation/assets/';
  const { mountStage } = await import(kit + 'stage/stage.js');
  await mountStage({ scene: kit + 'scenes/balloon-hill.js', canvas: document.querySelector('#hero'), clear: true });
</script>
```

It downloads about 210 KB, three.js included, and sculpts the island in the browser. `clear` leaves the paper out, so the island floats on any colour of yours. The canvas keeps its size, plays while it is on screen, and holds still for people who ask for less motion.

With a bundler, `npm install claymation three` and import it. In React:

```js
import { useEffect, useRef } from 'react';
import { mountStage } from 'claymation/mount';
import * as island from 'claymation/scenes/balloon-hill.js';

export function Clay({ scene = island }) {
  const box = useRef(null);
  useEffect(() => {
    const canvas = box.current.appendChild(document.createElement('canvas'));
    canvas.style.cssText = 'display: block; width: 100%; height: 100%';
    const stage = mountStage({ scene, canvas, clear: true });
    return () => { canvas.remove(); stage.then((s) => s.dispose()); };
  }, [scene]);
  return <div ref={box} style={{ aspectRatio: '16 / 9' }} />;
}
```

[Using the kit in your own code](https://github.com/fournarin/claymation/blob/main/docs/library.md) covers Vue, clay letters and logos, drawings, and exporting.

## What makes it look like clay

[![One frog three times: plain smooth shapes, then with lumps and dents, then with the clay surface, light and lens](https://github.com/fournarin/claymation/raw/main/gallery/breakdown.jpg)](https://github.com/fournarin/claymation/blob/main/gallery/breakdown.jpg)

Smooth shapes come first. Then they are pressed: lumps, thumb dents, joins that melt together. Then come the waxy surface with its finger marks, a warm lamp over a paper backdrop, and a macro lens that makes it all look a hand's width tall. Poses change twelve times a second, and the surface shifts a little each time, as if somebody had touched it.

## Why not a video model?

|                  | claymation                            | AI video      |
| ---------------- | ------------------------------------- | ------------- |
| Change one thing | Edit a line. The rest stays put.      | Prompt again. |
| Loop             | The first and last pose are the same. | Often jumps.  |
| On a web page    | Runs live and reacts.                 | A video file. |

A video model is still the better choice for a crowd, a real face or a camera flying through a city. This is for small sets and a few characters, seen close.

## Limits

Your agent makes its films without a browser or a screen, and three.js 0.162 is the last release that can do that. In a page of your own, newer releases work too, up to 0.188 when we last looked. Detailed scenes take a few seconds to sculpt before the first frame. Hands and human faces are hard to do well.

## Come and help

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![A red clay creature with cat ears, waving](https://github.com/fournarin/claymation/raw/main/gallery/people/fournarin.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/fournarin.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/fournarin.png)](https://github.com/fournarin) [fournarin](https://github.com/fournarin) started it                                                                                            | [![A green clay frog under a striped umbrella in the rain](https://github.com/fournarin/claymation/raw/main/gallery/people/flaviomartil.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/flaviomartil.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/flaviomartil.png)](https://github.com/flaviomartil) [flaviomartil](https://github.com/flaviomartil) Pad Hop's sounds, the rainy light                                                     | [![A blue clay creature hopping with a gold cup held over its head](https://github.com/fournarin/claymation/raw/main/gallery/people/Song-d-s.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/Song-d-s.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/Song-d-s.png)](https://github.com/Song-d-s) [Song-d-s](https://github.com/Song-d-s) Pad Hop's best score                                                                                 |
| [![A purple clay creature holding a light bulb that comes on](https://github.com/fournarin/claymation/raw/main/gallery/people/MalcolmChen97.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/MalcolmChen97.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/MalcolmChen97.png)](https://github.com/MalcolmChen97) [MalcolmChen97](https://github.com/MalcolmChen97) no more black pictures                                        | [![An orange clay creature with long ears keeps sitting on a flat lump of clay, which looks up at it](https://github.com/fournarin/claymation/raw/main/gallery/people/yuvvalhushcoder.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/yuvvalhushcoder.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/yuvvalhushcoder.png)](https://github.com/yuvvalhushcoder) [yuvvalhushcoder](https://github.com/yuvvalhushcoder) the page for wrong links | [![A teal clay creature looking round through a magnifying glass, one eye huge behind it](https://github.com/fournarin/claymation/raw/main/gallery/people/humoge7502.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/humoge7502.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/humoge7502.png)](https://github.com/humoge7502) [humoge7502](https://github.com/humoge7502) scenes that aren't there                                           |
| [![A yellow clay creature pressing two big keys in turn, one with an arrow to the left and one with an arrow to the right](https://github.com/fournarin/claymation/raw/main/gallery/people/jay23606.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/jay23606.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/jay23606.png)](https://github.com/jay23606) [jay23606](https://github.com/jay23606) Home and End in the playground | [![A pink clay creature with long ears holding a list and ticking off three lines](https://github.com/fournarin/claymation/raw/main/gallery/people/devkappiushon.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/devkappiushon.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/devkappiushon.png)](https://github.com/devkappiushon) [devkappiushon](https://github.com/devkappiushon) everything a creature can do                            | [![A lime clay creature with cat ears holding up a web page with a small island floating in it](https://github.com/fournarin/claymation/raw/main/gallery/people/AbdulJAbbarMahar.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/AbdulJAbbarMahar.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/AbdulJAbbarMahar.png)](https://github.com/AbdulJAbbarMahar) [AbdulJAbbarMahar](https://github.com/AbdulJAbbarMahar) the island on a Vue page |
| [![A brown clay creature in pink earmuffs, while music notes bounce off](https://github.com/fournarin/claymation/raw/main/gallery/people/VSK-18.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/VSK-18.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/VSK-18.png)](https://github.com/VSK-18) [VSK-18](https://github.com/VSK-18) Mute that stays muted                                                                        | [![A light blue clay creature holding a strip of film, moving it one picture on and one picture back](https://github.com/fournarin/claymation/raw/main/gallery/people/hansliu-dev.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/hansliu-dev.webp) [![](https://github.com/fournarin/claymation/raw/main/gallery/people/hansliu-dev.png)](https://github.com/hansliu-dev) [hansliu-dev](https://github.com/hansliu-dev) one frame at a time                              | [![A plain lump of clay that opens its eyes, looks round and gives a hopeful bounce](https://github.com/fournarin/claymation/raw/main/gallery/people/you.webp)](https://github.com/fournarin/claymation/blob/main/gallery/people/you.webp) you? [pick something small](https://github.com/fournarin/claymation/labels/good%20first%20issue)                                                                                                                                                        |

Get a pull request merged and you get a clay creature here too, with something from what you did.

Some of it needs no setup at all, like [a translation](https://github.com/fournarin/claymation/blob/main/CONTRIBUTING.md#something-small). The rest is in [CONTRIBUTING.md](https://github.com/fournarin/claymation/blob/main/CONTRIBUTING.md). Not sure about something, or have an idea? [Ask here](https://github.com/fournarin/claymation/discussions).

MIT licence.

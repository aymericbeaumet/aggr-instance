---
title: An exhaustive review of design tool hover areas
link: https://tldraw.dev/blog/a-review-of-design-tool-hover-areas
source: hnrss-org
published: 2026-11-28T14:49:00Z
updated: 2026-11-28T14:49:00Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- bpierre
content: extracted
html: 2026-11-28-an-exhaustive-review-of-design-tool-hover-areas.html
remote_preview:
  url: https://cdn.sanity.io/images/ij3ytvrl/production/a375128226d836e98c9595e1c1f1e3b9f5c27c97-1200x630.png?w=1200&fit=max
---

This weekend, while working on a re-design of tldraw's overlays, I found myself reviewing the geometries that we use for our selection box. When a user has one or more shapes selected, we display an interactive overlay that allows the user to transform their selection: a drag inside the box will translate the selection; a drag on the edges will resize along that axis; a drag from the corner will resize along both axes; and a drag from further out on the corners will rotate the selection.

Like many features in tldraw, my design here was meant to follow the conventions of design tools. This meant a broad survey of other applications, both new and old, reconciling differences between them, and picking a design that I felt best served the user while remaining conventional.

With the selection box, I remember being surprised by how much variation I found between tools. Some apps let me resize from edges, some didn't. The rotation corners were less common than I thought, perhaps because they're less discoverable than a rotation handle. Even the interactions, like flipping from a right edge side across the left edge, were only variously supported or weirdly divergent.

One of the most interesting questions was: where are the different hover areas? If a user could drag both the edges and the corners, how did those two hit areas fit together? Where was the rotation area? Every app I tried seemed to do things in a slightly different way. Working on my design in 2021, I struggled to find the patterns. Because there was no way to *see* the hit areas, my investigations were limited to moving my mouse around very carefully and seeing where the cursor changed.

Coming back to the issue five years later, I decided to find out for sure.

To do this, I fired up Claude Code and put together a Hammerspoon script that would move my mouse in a 50x50 grid, keep track of what the cursor was at every position, and then generate a PNG of the result.

And here are the results:

### tldraw

As a baseline of correctness and perfection, here are tldraw's own hit areas looks. The resize corner area is a square slightly offset from the box geometry's corner, with an area slightly bigger than the edges. The rotate area is also a square with its inside corner at the geometry corner.

![A visualization of selection hover areas for tldraw](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2Fb5a3a8addc94f9a05f780bfddc95fb81f8033762-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Figma

In Figma, the edges are bigger, the rotate area a circle that shares the outer edges with the edge hit areas, but is smaller than the edges. The rotate area is an arc segment that wraps around the corner. The yellow area is the corner radius control.

![A visualization of selection hover areas for Figma](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F0c75b798e8eb7b320e004985356ad2d483656891-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Sketch

Sketch uses a similar wrapping corner radius, though it is a square centered on the corner control. Its edges are smaller, with a slightly larger corner area, similar to tldraw's.

![A visualization of selection hover areas for Sketch](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2Ffeacae686ec23c32344f68b30604731e5fbe5f75-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Paper

Paper's results were unusual: it looks like the app uses a square rotation handle, pinned to the inside corner of its edges, with a "teardrop" shaped resize handle formed of a circle and square.

![A visualization of selection hover areas for Paper](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F9beed6098c5a3221f1d9016c53b59610d39980f3-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Framer

Framer sadly must lose a point due to its right edge overlapping slightly the top edge. The corner resize area is a circle centered on the corner of the shape geometry with the same radius as the edges, and a healthy rotate area aligned to the inside of the edges.

![A visualization of selection hover areas for Framer](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F60e07f688f88cc73e670acde758a7c7e4fd2eea7-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Excalidraw

A beacon of rationality, Excalidraw uses the same size used for edges and corner. No rotation handle here, as the app uses a rotation knob instead. The yellow area here shows a resize cursor. Most applications surveyed here don't show this until the user starts a click, or long press in tldraw's case.

![A visualization of selection hover areas for Excalidraw](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F409990ae7e3f0a5b8c8f9f867368b8fde370078e-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Pencil

A new entrant to the design tools space, Pencil also uses the same size for both its corner and edge areas, with an offset square rotation area centered on the geometry corner and clipped from the internal space of the geometry. Similar to Sketch but without the slightly more narrow edges.

![A visualization of selection hover areas for Pencil](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2Fcd22069ae315f41289f2bd13eb2c511d4e6def65-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Mural

Similar to Excalidraw, Mural also uses the same size for both its corner and edge areas, though with more generous spacing overall, and a healthy offset for its rotation area.

![A visualization of selection hover areas for Mural](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2Fd9e101192ae187a9a161f2aac97f68dce9493090-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Canva

Canva also uses the same size for its corner and edge areas, though Canva's outside corner is rounded off. Fantastic! It uses a separate knob for rotation, so no area for rotation here.

![A visualization of selection hover areas for Canva](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2Ff366c1e914edad035f5945c4493c86d68514a7db-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Miro

Miro's hover areas are in a poor state, with a corner area smaller than its edges as well as edges that overlap. It also uses a rotation knob so no rotation area here either.

![A visualization of selection hover areas for Miro](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F82ea616bf4e0d1bc479e5322c4e48078c2b0e069-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Spline (3D)

Spline is an interesting case because it actually appears twice on this list. These are the areas for its 3D app's corner and edge areas. Rotation is handled with a widget. The app gets extra credit because it handles edge and corner resizing in three dimensions quite reliably.

![A visualization of selection hover areas for Spline](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F8f77c7d5500433a80ba7b10a2844bf0ff15aea3a-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Spline (2D / Hana)

Spline's *other* editor is their 2D application, Hana, that has my personal favorite in niche designs for hover areas. Its edges are tapered! Its corner is a circle, centered on the corner of the selection geometry, with a second circle for rotation aligned to the inside corner. How strange!

![A visualization of selection hover areas for Hana](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F623f28aa013d7f64819573c020726032d58e0aef-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Draw.io

With no edges, Draw.io's only claim to fame on this list is that its rotation area is placed *in front of* its corner resize area.

![A visualization of selection hover areas for Draw.io](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F0e7783afd57363b1a27ff41b75704c09704d23a6-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Adobe Illustrator

This unusual result from Adobe Illustrator is quite interesting. Illustrator has separate interaction controls for its edges, which do not include a change in cursor, and which take precedence over the corner resize and rotate controls. These are centered on the outside of the selection geometry.

![A visualization of selection hover areas for Adobe Illustrator](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F90901d9a75d1c9a68cdf7d03badd1662114a3f59-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### MSPaint

Well, at least [JSPaint](https://jspaint.app/). What is lost from edge resizing is made up for by a big honking corner resize.

![A visualization of selection hover areas for MSPaint](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F87cfe3191b023d04048e2ac85e593604c02a3b8a-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

### Rive

Finally, the most unusual of the group belongs to Rive, an animation tool whose selection box features large edges, a very large corner rotation, and a bizarre arc for rotation that to my practiced eyes appears to be rotated by degrees, rather than radians, or perhaps a misplaced decimal. -4.5° rather than -45°?

![A visualization of selection hover areas for Rive](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F1d47171def8d205fbd98b80137a4a6ce1037fb5d-400x400.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

## Conclusion

What a lovely collection of hover areas, and so diverse as well.

![A collection of all of the results in a single image.](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2Ff0f1c872a25874e38b4c90cb5b73a53ef0ca456b-2000x1200.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

Upon reflection, maybe I shouldn't have been so surprised: every time I've done these deep explorations of application features, I've found the canvas to be filled with slight variations and interpretations of the conventions of canvas software. There are just so many.

In any case, I might tweak tldraw's resize areas to be even more general and rational in design. While there are many ways to do this design, at least all of the downstream applications that use the tldraw SDK will benefit from having consistency among their hover areas. If we do our jobs right, and those designs diffuse via the SDK to thousands of dependent apps, then perhaps we'll define the next conventions. I hope we get it right!

![](https://tldraw.dev/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fij3ytvrl%2Fproduction%2F406519428c6a641d402a6c2eaee7066fc7597572-835x411.png%3Fw%3D1600%26fit%3Dmax&w=3840&q=75)

After I [posted about this on Twitter/X](https://x.com/steveruizok/status/2041118812926308568), Egor Chistyakov pointed out another article on the same topic by the team at Bjango. If you need even more design tool area discourse, check it out [here](https://bjango.com/articles/designtoolcanvashandles/). If you would like to read more like this about tldraw, you're on the right blog! [Follow me](https://x.com/steveruizok) on Twitter/X at steveruizok and follow [tldraw](https://x.com/tldraw), too.

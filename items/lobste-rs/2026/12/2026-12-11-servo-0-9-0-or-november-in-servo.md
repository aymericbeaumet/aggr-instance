---
title: Servo 0.9.0 (or November in Servo)
link: https://servo.org/blog/2026/12/11/servo-0.9.0-release/
source: lobste-rs
published: 2026-12-11T11:58:35Z
updated: 2026-12-11T11:58:35Z
first_seen: 2026-12-11T17:58:19.438938184Z
authors:
- servo.org via joshsharp
labels:
- browsers
- release
- rust
summary: Comments
content: extracted
html: 2026-12-11-servo-0-9-0-or-november-in-servo.html
remote_preview:
  url: https://servo.org/svg/servo-color-positive.svg
  alt: Servo logo
---

Plus CSS align-content and text-underline-offset properties, random() function, and performance improvements.

[**Servo 0.9.0**](https://github.com/servo/servo/releases/tag/v0.9.0) is out, with **585 commits** since 0.8.0! This time we’re trying something different for this blog post, instead of going through every change in detail, we’ll cover the highlights in the post, and you can find all the details about the changes in our new **curated changelog**, included [with the release](https://github.com/servo/servo/releases/tag/v0.9.0). Thanks to all **67 contributors** who made this release happen.

[![Churuleto, a grey cat, with boxes showing new features in Servo 0.9.0: popover, :user-valid and :user-invalid, RTL lists, random(), align-content and text-underline-offset](https://servo.org/img/blog/2026-12-servo-0.9.png)](https://servo.org/img/blog/2026-12-servo-0.9.png)

## Popovers and dialogs

Servo now supports the **popover** attribute, so you can build things like menus or tooltips without JavaScript. Popovers close when you click outside them (light dismiss) or press Esc, and dialogs can do the same with **closedby=“any”**. **Modal dialogs** now block the rest of the page.

These are rendered in the **top layer**, supporting the **::backdrop** pseudo-element which allows styling the area behind a popover or modal dialog.

servoshell 0.9.0 showing a sleeping orange cat (Mango). Clicking the page opens a modal dialog asking "Do you want to wake up Mango?", and clicking "Yes" changes the picture to one where the cat is awake.

## Smarter forms

Forms got a lot better in this release with the addition of several features:

- The **:user-valid**, **:user-invalid**, **:required**, **:optional**, **:in-range**, **:out-of-range** and **:default** pseudo-classes are supported, so you can customize your form further.
- The **:focus-visible** pseudo-class makes the default **focus ring** show up only when it’s useful, like in keyboard navigation. **:focus-within** is supported too.
- **showPicker()** method on `<input>` elements.
- The **inputmode** attribute, so text fields can choose which virtual keyboard to show on touch devices (only supported on OpenHarmony for now).
- `<select>` dropdowns now open on mousedown, like in other browsers.

## New in CSS

- **align-content** now works on block containers and table cells, so you can center content vertically easily.
- **text-underline-offset** property.
- The **random()** function.
- Partial support for **dominant-baseline**.
- Registered custom properties (**@property**) now animate smoothly in transitions and animations.

We’ve also fixed some issues on right-to-left pages, where scrolling now starts on the right side and lists indent properly.

## Real world compat

**Google Docs** now loads in Servo when experimental web platform features are enabled (`--enable-experimental-web-platform-features`)!

[![servoshell 0.9.0 showing a Google Docs document titled 'Servo example', with the toolbar, the document tabs sidebar, and the text 'Servo can now render Google Docs!' followed by a list with three items in different colours](https://servo.org/img/blog/2026-12-google-docs.png)](https://servo.org/img/blog/2026-12-google-docs.png)

WebGPU content works nicely too when enabled with the same flag, like this cloth simulation from [mrdoob’s Codevember 2026](https://mrdoob.github.io/codevember-2026/01/):

[![servoshell 0.9.0 running mrdoob's Codevember 2026 'Fold' WebGPU demo: a glossy, rainbow-coloured cloth falling and folding onto the floor](https://servo.org/img/blog/2026-12-webgpu-codevember.png)](https://servo.org/img/blog/2026-12-webgpu-codevember.png)

Cookiebot consent dialogs (used on many news sites) are no longer slow, and Cloudflare’s challenge widget now shows up, although verification doesn’t pass yet.

We’re interested to hear how well your favourite websites run in Servo! Report successes in [this Zulip thread](https://servo.zulipchat.com/#narrow/channel/263398-general/topic/Servo.20web.20compat.20success.20stories/with/612898341) or [this GitHub discussion](https://github.com/servo/servo/discussions/49037), and failures [in our GitHub issues](https://github.com/servo/servo/issues).

## Faster and leaner

We’ve been working on performance over the last few months, including this last release.

Running the official **[Speedometer 3.1](https://browserbench.org/Speedometer3.1/)** on the same laptop, Servo’s score went from 7.66 in 0.6.0 (September) to 11.84 in 0.9.0, a **55% improvement**. Each iteration now takes 2.68 seconds instead of 10.65 seconds, about **4 times faster**. Memory use is also much lower, with the average going from 2,833 MB to 1,063 MB and the peak from 4,883 MB to 1,255 MB.

In this release, the text shaping backend has been moved to **[HarfRust](https://github.com/harfbuzz/harfrust)**, a Rust port of HarfBuzz, by default. In local testing it’s as fast as HarfBuzz in Servo. We have also made several performance related patches on this release, like sharing system fonts between documents, making `matches()`, `closest()` and `querySelector()` cache parsed selectors like other browsers, and fixing memory growing to several GB on pages with many images that use the same source. You can find the rest of the performance improvements in the changelog.

## For embedders

These are the most important changes in the Servo embedding API in this release:

- **Android**: Shows and hides the on-screen keyboard by itself. There are simple callbacks to notify about page loads.
- **C API**: Apps using this API can now decide when Servo draws each frame, which is useful when rendering broadcast graphics.
- **WebDriver**: Waits for pages to finish loading and for new windows to open.
- **TLS**: Embedders can chose their own crypto provider for secure connections, instead of the built-in one.

## In the works

As usual we’re working on many other things that are still behind runtime flags, you can try most of them with `--enable-experimental-web-platform-features` (or the *Enable experimental prefs* button ☢️ in servoshell). Some highlights:

- **Vertical writing modes**: Layout code has been refactored to be able to support vertical writing modes in Servo.
- **WebGL 2**: 3D scenes built with popular libraries like three.js, Babylon.js and PlayCanvas render much closer to other browsers, including proper lighting.
- **Accessibility**: Screen readers can now navigate pages and activate links.
- **Rich text editing** in contenteditable now shows the caret, and the `outdent` command is supported.
- **Folder uploads**: Websites can let you pick or drag a whole folder.
- **aspect-ratio** on blocks, flex and grid containers.
- Saving the **HTTP cache** to disk.

**WebXR** also works again with OpenXR headsets on Windows, like the Meta Quest 3.

## New contributors

A special thanks to the following people for landing their first patch in Servo:

- Drin ([@drindr](https://github.com/drindr), [#50168](https://github.com/servo/servo/pull/50168))
- Elliot Zhang ([@z11i](https://github.com/z11i), [#49772](https://github.com/servo/servo/pull/49772))
- Flawed ([@Flawedsora](https://github.com/Flawedsora), [#50071](https://github.com/servo/servo/pull/50071))
- hhhwsqhhh ([@hhhwsqhhh](https://github.com/hhhwsqhhh), [#47980](https://github.com/servo/servo/pull/47980))
- Jacob MacKenzie-Websdale ([@mwja](https://github.com/mwja), [#49724](https://github.com/servo/servo/pull/49724))
- Mac Mansfield-Parisi ([@Macman1234](https://github.com/Macman1234), [#50166](https://github.com/servo/servo/pull/50166))
- Mrinal Joshi ([@thepigdestroyer](https://github.com/thepigdestroyer), [#49944](https://github.com/servo/servo/pull/49944))
- rooiratel ([@rooiratel](https://github.com/rooiratel), [#50324](https://github.com/servo/servo/pull/50324))
- Russell Bicknell ([@bicknellr](https://github.com/bicknellr), [#50105](https://github.com/servo/servo/pull/50105))
- sageliem ([@sageliem](https://github.com/sageliem), [#49690](https://github.com/servo/servo/pull/49690))
- ZettaScript ([@ZettaScript](https://github.com/ZettaScript), [#49694](https://github.com/servo/servo/pull/49694))

Interested in helping build a web browser? Take a look at our [curated list](https://starters.servo.org) of issues that are good for new contributors!

## Donations

Thanks again for your generous support! We are now receiving **7854 USD/month** (-3% from October) in recurring donations. This helps us cover the cost of our **[speedy](https://ci0.servo.org) [CI](https://ci1.servo.org) [and](https://ci2.servo.org) [benchmarking](https://ci3.servo.org) [servers](https://ci4.servo.org)**, one of our latest **[Outreachy interns](https://www.outreachy.org/alums/2026-05/#:~:text=Servo)**, and funding **[maintainer work](https://servo.org/blog/2026/09/15/one-year-of-sponsorship/)** that helps more people contribute to Servo, **[feature development](https://github.com/servo/project/issues/252)**, and the **[split-off of SmallVec](https://github.com/servo/project/issues/254)** into its own independent project.

Servo is also on [thanks.dev](https://thanks.dev), and already **39 GitHub users** (+2 from October) that depend on Servo are sponsoring us there. If you use Servo libraries like [url](https://crates.io/crates/url/reverse_dependencies), [html5ever](https://crates.io/crates/html5ever/reverse_dependencies), [selectors](https://crates.io/crates/selectors/reverse_dependencies), or [cssparser](https://crates.io/crates/cssparser/reverse_dependencies), signing up for [thanks.dev](https://thanks.dev) could be a good way for you (or your employer) to give back to the community.

We now have [**sponsorship tiers**](https://servo.org/blog/2025/11/21/sponsorship-tiers/) that allow you or your organisation to donate to the Servo project with public acknowledgement of your support. If you’re interested in this kind of sponsorship, please contact us at join@servo.org.

**7854** USD/month

**10000**

Use of donations is decided transparently via the Technical Steering Committee’s public **[funding request process](https://github.com/servo/project/blob/main/FUNDING_REQUEST.md)**, and active proposals are tracked in [servo/project#187](https://github.com/servo/project/issues/187). For more details, head to our [Sponsorship page](https://servo.org/sponsorship/).

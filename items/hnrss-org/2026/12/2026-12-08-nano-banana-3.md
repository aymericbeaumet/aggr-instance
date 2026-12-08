---
title: Nano Banana 3
link: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
source: hnrss-org
published: 2026-12-08T17:03:55Z
updated: 2026-12-08T17:03:55Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- ollin
content: extracted
html: 2026-12-08-nano-banana-3.html
remote_preview:
  url: https://storage.googleapis.com/gweb-uniblog-publish-prod/images/nano-banana__blog-header__light__16-9.width-1300.png
---

Nano Banana 3 is our best and most precise image model yet. Pick out any object in an image and edit it while the rest of the scene stays intact. It also brings transparent backgrounds, more consistent characters, and edits that hold up over many turns.

* * *

Bea Alessio

Group Product Manager, Google DeepMind

Nicole Segaran

Associate Product Manager, Google DeepMind

* * *

![an illustration of a person standing on a landscape with colorful carpets](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/nano-banana__blog-header-no-bran.width-2200.format-webp.webp)

Today we’re introducing [Nano Banana 3](http://deepmind.google/models/nano-banana/nano-banana-3) — our best image model yet, built to give people more precision and control over their creations. It directly addresses top user feedback from the past year, introducing more granular controls, transparent backgrounds, reliable character consistency, and high-quality multi-turn edits.

Nano Banana 3 lets you tweak, build, and polish your work step by step. Swap a poster headline without breaking the layout, move a product while the lighting adjusts automatically, recolor an asset with exact hex codes, or export clean logos on transparent backgrounds.

Here are all the new capabilities that are available within the Nano Banana 3 API, with specific features varying by product.

## What’s new in Nano Banana 3?

Nano Banana 3 has a better understanding of what's in an image. It recognizes the individual objects, subjects and details, and can separate them into distinct pieces. That means you can change one piece at a time, instead of starting over every time you want something different.

- **Isolate anything with a tap or prompt:** Nano Banana 3 uses spatial understanding to identify and isolate the pixel boundaries of objects from a simple tap, doodle, or prompt description. This lets users target and edit a single object while keeping the rest of the scene completely untouched.

**Split any image into layers:** Prompt a flat image into separate layers: the background, the objects, and the text. Nano Banana 3 fills in what was hidden behind each piece, so you can work on one layer without disturbing the others.

**Color and font control:** Recolor an object with a specific hex code, or restyle text by naming a font.

**Make any background transparent:** Create stickers, icons, and assets on transparent backgrounds, or pull subjects out of existing images.

![Stickers with transparent backgrounds](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/04_-_Transparent_stickers.width-2000.format-webp.webp)

- **Live editable text and scene-aware effects:** Request SVG outputs in the API or Google Flow to upgrade from static layers into live editable text and scene-aware effects, giving you layered, customizable files instead of flat images.
  - **Fully editable text:** Rewrite, restyle, or reposition copy directly inside the vector file.
  - **Adaptive scene effects:** Shadows shift dynamically, labels conform to curved surfaces, and reflections react to background elements like water.

## What’s improved in Nano Banana 3?

We also worked on the things you rely on most, wherever you use Nano Banana 3.

- **Multi-turn consistency:** Refine your scene step by step. The model follows evolving requests more closely while the rest of the composition stays the same.

- **Subject consistency:** Keep characters and products recognizable from scene to scene.
- **Text rendering and localization:** Render crisp, legible text, or translate copy inside existing visuals.
- **Visual quality and upscaling:** Experience richer lighting, finer textures, and improved instruction following across native 1K and 2K outputs, with options to upscale up to 4K and 8K.

![a pair of glasses shown across multiple images](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/Consistency.height-1210.format-webp.webp)

![Original language text](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/nano-banana-text-rendering-09-w.height-1210.format-webp.webp)

![Localized text](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/Translation.height-1210.format-webp.webp)

![High quality visual](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/nano-banana-visual-quality-03-w.height-1210.format-webp.webp)

- **Brand and style control:** Keep a style consistent across images using multiple reference images, so a set of visuals follows the same design system.
- **Real-world knowledge:** Grounded in the Gemini model’s real-world knowledge and web search, Nano Banana 3 more accurately renders specific subjects and real-world concepts.
- **Aspect ratios:** Adapt images to different aspect ratios.

![a collage of pictures showing boxes, a book and a room with similar script reading \"trace\"](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/BrandControl.height-1210.format-webp.webp)

![A magnet attracting small particles of metal](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/nano-banana-world-knowledge-02-.height-1210.format-webp.webp)

![A vase at different aspect ratios](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/nano-banana-aspect-ratios-03-wm.height-1210.format-webp.webp)

## Building with and for creatives

Nano Banana 3 was built to push the boundaries of design and creative development, amplifying human craft and serving as a tool for creators. We’ve listened to what creatives, builders, and designers need to help shape this model, and we’re excited to bring these capabilities directly into the products where they already live and work. We’re starting with integrations rolling out in platforms like Adobe, Figma Weave, Comfy, and Unreal Engine, so users can explore even more freely within their existing workflows.

With spatial intelligence, native layering, and precise brand control, the model opens up new creative avenues across disciplines — from architecture and fashion to game design, typography, and beyond.

We’re collaborating closely with leading creatives across some of these domains, like Zaha Hadid Architects and Temi Coker, to build with Nano Banana 3 in real-world creative workflows. We look forward to sharing more of what they create in the coming months.

## What partners are saying

We’re already seeing developers, creative platforms, and enterprise teams integrate Nano Banana 3 into their products. Here’s what early partners are saying:

## Providing clear ways to verify content

As image models become more capable, we believe it’s critical to give people the tools they need to verify whether an image was created or edited with AI. Every image generated or edited with Nano Banana 3 carries our imperceptible [SynthID watermark](https://deepmind.google/models/synthid/) and [C2PA Content Credentials](https://blog.google/technology/ai/google-gen-ai-content-transparency-c2pa/), making it possible to see a visual’s origin and edit history. You can check image origin directly in the Gemini app, Google Search, and Gemini in Chrome, or upload media to [SynthID Detector.](https://synthid.com/)

## Try Nano Banana 3

Starting today, Nano Banana 3 is rolling out globally:

- **For everyone** [1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/#footnote-1) **:** Try it in the [Gemini app](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/), [Google Search](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/), and [Gemini Notebook](https://blog.google/innovation-and-ai/products/gemini-notebook/comic). If you’re a Google AI Pro, Ultra, or AI Pro for Education subscriber, try it in the [Google Pics](https://blog.google/products-and-platforms/products/workspace/nano-banana-google-pics/) app and inside Google Docs, Slides, and Drive.
- **For creatives and designers:** Try it in [Google Flow](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/) with access to additional tools for [Google AI Pro and Ultra subscribers,](https://one.google.com/about/google-ai-plans/#creativity) or try it in the creative tools you already use like Adobe, Comfy, Figma Weave, and many more.
- **For builders:** Try it in [Google Antigravity](https://antigravity.google/blog/nano-banana-3/), build with the Gemini API paid tier, and try it in Google AI Studio with a paid API key or if you’re a Google AI Pro or Ultra subscriber.
- **For enterprises:** Try it in [Gemini for business](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) via the API and rolling out to the agent, in the [Google Pics](https://blog.google/products-and-platforms/products/workspace/nano-banana-google-pics/) app and inside Google Docs, Slides, and Drive for select Google Workspace Business and Enterprise subscriptions, and in [Google Ads](https://ads.google.com/aw/assetstudio).

Nano Banana 3 turns image generation into a true editing workflow. We look forward to seeing how users push the boundaries of what’s possible.

## Get the latest news from Google in your inbox

Sign up for our newsletters with product updates, event information, special offers, and more.

Your information will be used in accordance with [Google's privacy policy.](https://policies.google.com/privacy) You may opt out at any time.

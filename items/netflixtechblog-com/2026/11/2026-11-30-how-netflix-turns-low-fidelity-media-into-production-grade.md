---
title: How Netflix Turns Low-Fidelity Media into Production-Grade HDR with GlowNet
link: https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-11-30T17:01:05Z
updated: 2026-11-30T18:29:16.646Z
first_seen: 2026-12-01T03:02:15.347658538Z
authors:
- Netflix Technology Blog
labels:
- computer-vision
- generative-ai
- image-processing
- machine-learning
- media
content: feed
html: 2026-11-30-how-netflix-turns-low-fidelity-media-into-production-grade.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*FtOJVAJTnNud559591WOGA.jpeg
---

[*Leo Isikdogan*](https://www.isikdogan.com/)*, Adam Davis, Francesco Luigi Giardiello, Benjamin Babcock, Carolyn Soo, Ananya Poddar, Nagendra Kamath, Patrick Hulce, Dao Mi, Pablo Delgado, Joseph McCormick, Paul Debevec*

Image quality is often reduced to one number: resolution. But in professional media production, more pixels barely scratch the surface. It’s only one dimension of improving an image. Each pixel also needs enough bit depth, dynamic range, and color information to survive compositing, color grading, and HDR finishing.

GlowNet is an image and video enhancement model that helps us meet those real production needs. It takes compressed, low-fidelity, display-referred SDR media and reconstructs an uncompressed, high-fidelity, scene-referred representation. Using a single workflow, it cleans up compression artifacts, increases bit depth from 8-bit to 16-bit, expands dynamic range and color gamut, and upscales resolution to 4K.

We had the first working version of GlowNet in late 2024 and improved it iteratively based on artist feedback. To the best of our knowledge, GlowNet was the first video model ever to produce production-grade, scene-referred HDR.

![](https://cdn-images-1.medium.com/max/1024/1*FtOJVAJTnNud559591WOGA.jpeg)\
GlowNet converts low-fidelity SDR images and video into high-fidelity, wide-color-gamut, scene-referred data. Color pipeline for visualization: ACES2065-1 → lower exposure by two stops → ACES2 Rec.709 ODT.

### Beyond More Pixels: Better Pixels

Our goal with GlowNet is not only to make a video look better on screen but also to make the underlying data more useful to artists downstream.

Most consumer images are display-referred: their values represent what will be shown on a display. What you see is what you have. There are no values beyond what is already displayed. Bright highlights may already be clipped, shadow detail may be compressed, and the limited value steps of an 8-bit image can turn smooth gradients into visible bands, especially when the image is graded in post.

High-end cameras used in production capture more image information than most displays can show. They record original camera footage in scene-referred space, which represents the real world, rather than the light leaving the screen. This footage typically has a higher bit depth, wider dynamic range, and wider color gamut than conventional consumer images. That extra latitude is what lets a colorist change exposure, shape highlights and shadows, and build a look without the image falling apart.

Not every image has that same flexibility. An image can look convincing on a laptop and still be difficult to finish. Many generative image and video models, for example, produce 8-bit sRGB or Rec.709 output. The pixels may look polished, but the underlying data often lacks the latitude needed for professional color grading. The same challenge appears in archival footage, stock material, and footage from cameras that were never designed for a high-end HDR finish.

Preserving richer image information in a standardized, scene-referred format also makes assets more adaptable over time. Rather than baking today’s display limitations into the image, it gives future artists and tools greater freedom to remaster the material for new displays, delivery formats, and creative uses.

![](https://cdn-images-1.medium.com/max/1024/1*n4BSqDH8YfFyyAZPUvoC4g.png)\
GlowNet acts as a bridge between low-fidelity display-ready media and high-fidelity scene-referred production media. It allows for integrating lower fidelity media entering a production ACES pipeline.

In modern production, making that data useful downstream means bringing it into a shared, color-managed workspace. The industry standard for this is the Academy Color Encoding System (ACES), which lets footage from cameras, CGI, and other sources move predictably through compositing, visual effects, grading, and finishing. Because VFX studios commonly expect material in ACES, delivering it in this format removes a significant barrier to using restored and generative imagery in professional pipelines.

GlowNet natively produces scene-referred ACES2065-1 data, giving restored media a standardized, interoperable foundation for production. It can enter an ACES workflow directly and later be transformed consistently for SDR, HDR, or other display targets.

This distinguishes GlowNet from HDR models that produce display-referred output. By producing scene-referred data natively, GlowNet delivers outputs that are not only higher quality but also more useful throughout production.

### What GlowNet Does

GlowNet combines several fidelity improvements in a single workflow. It cleans up compression artifacts without requiring the original codec settings, converts 8-bit inputs into 16-bit outputs, expands dynamic range and color gamut, and upscales resolution to 4K, using information from neighboring frames to recover detail faithfully.

These tasks are related, but are not identical. A monolithic model optimized simultaneously for pixel-level fidelity and large-scale color and tonal shifts would face conflicting objectives. For example, it could try to fix codec artifacts by shifting tone, or absorb tonal errors into what should be artifact correction. GlowNet therefore decomposes video fidelity enhancement into three cooperating modules: structure, scene, and color engines.

**Structure Engine:**

Performs structural enhancements (compression artifact removal, bit-depth upsampling, and super-resolution) on degraded inputs without changing color.

It is essentially a video restoration and upscaling model that addresses shortcomings of off-the-shelf models. For example, shallow depth of field and motion blur are often intentional in cinematography and this kind of blur shouldn’t be “corrected” during super-resolution. Video restoration and super-resolution models tend to oversharpen or add noise to those intentionally blurry areas.

We tuned our model to handle those cases as well as to reduce common video-restoration failures such as ghosting, banding, checkerboard patterns, text scrambling, flicker, color shifts, and unnatural texture in defocused backgrounds.

![](https://cdn-images-1.medium.com/max/1024/1*2H-3uWxySzHM1zNvFZz4AQ.jpeg)\
The structure engine cleans up compression and downscaling artifacts. Images from StEM2 courtesy of the American Society of Cinematographers.

**Scene Engine:**

Looks at the image as a whole and estimates the luminance and color characteristics of the scene. It predicts how the input should move toward a plausible scene-referred representation.

This cannot retrieve the exact photons that were never recorded. It can, however, model how light, color, and materials typically interact in the real world, such as how bright the sun is relative to the sky at sunrise and how the greens in foliage vary between direct sunlight and shadow, and the way skin tones respond to warm and cool illumination.

**Color Engine:**

Adjusts colors based on scene features to expand dynamic range and color gamut. It captures complex cross-channel conditional relationships using a mixture of 3D Gaussians defined in ACEScct color space.

Together, these three components provide an end-to-end solution for scene-referred data restoration and reconstruction from incomplete data.

![](https://cdn-images-1.medium.com/max/1024/1*9MHLAKbgO2JofMHimE-qNQ.png)\
*Components of GlowNet.*

### The HDR Media Table

GlowNet needs examples that reflect the professional, color-managed workflows it is designed to support. Because it produces scene-referred data, display-referred HDR images are not sufficient training targets.

We built an HDR media dataset to provide that material. It is a curated, queryable collection of high dynamic range, wide color gamut media, curated for model development and evaluation. It builds on [Netflix’s move from one-off datasets toward reusable data foundations for media machine learning](https://netflixtechblog.com/from-facts-metrics-to-media-machine-learning-evolving-the-data-engineering-function-at-netflix-6dcc91058d8d).

The pipeline selects representative frames from low-resolution proxies, retrieves clean scene-referred versions, normalizes their metadata, and calculates signals such as image quality and content similarity. These signals help us filter the material and sample a broad range of subjects and capture conditions.

The table also gives us a consistent way to examine how the model behaves across different kinds of content, which helps us assess image quality, identify the gaps, and assess production readiness.

### Artists’ Perspectives

Image quality has objective components, but production readiness is ultimately experienced by artists. Colorists describe a useful image in terms such as malleability, predictability, and feel. They test it by changing exposure, looking at highlight and shadow behavior, switching into log views, and searching for artifacts such as noise, banding, and pixelation.

We therefore evaluated GlowNet in a blind study with professional colorists at EnergaCAMERIMAGE 2025. Participants used DaVinci Resolve to grade anonymized images toward creative references. The study compared GlowNet with conventional reconstruction techniques as well as commercial HDR models available at the time of the study. The order and labels were randomized to reduce bias.

> **GlowNet images were easier to grade.**

Participants reported greater success matching the reference looks with GlowNet than with the other methods in the study.

> **GlowNet had the lowest rejection rate among the tested treatments.**

Rejection is a last resort and it generally means more VFX work, more time, or replacement of the asset. Lower rejection suggests that more images can remain workable inside the finishing process.

> **Color depth and dynamic range mattered more than resolution.**

Colorists treated 4K resolution as table stakes. Once that baseline was met, the ability to shape tone and color became more important than simply adding pixels.

We also received feedback on specific aspects of the model’s behavior and have already used it to improve GlowNet. For example, the latest version handles shadows significantly better and further expands dynamic range and color gamut. Its output comfortably supports exposure adjustments from −3 to +3 stops without causing images to fall apart.

![](https://cdn-images-1.medium.com/max/1024/1*VRwdImQgfSGuaaRbdMhMNQ.jpeg)\
Comparison of GlowNet with other methods at different exposure-adjustment levels on AI-generated inputs. Inputs are shown at EV0. At EV+3 (top), GlowNet avoids the checkerboard and blocking artifacts and hard clipped shadows visible in others. At EV-3 (bottom), GlowNet produces scene-referred values that extend dynamic range and color gamut beyond display-referred HDR methods while better preserving detail. GlowNet preserves coherent highlight structure, color, and contrast under substantial exposure changes.

### What We Are Learning From The Pilot

GlowNet is now being piloted with a small set of productions through Netflix’s media tools environment. We are using the pilot to learn not only whether the output is useful, but also what it takes to operate the capability responsibly: where it fits in a workflow, how teams discover and evaluate it, how much support they need, and how shared compute behaves under real production demand.

Several practical considerations are guiding how we use and evaluate GlowNet during the pilot:

**Place the tool before the creative work becomes expensive**

GlowNet is most useful on source elements before compositing and final color, not as a last-minute pass over an already finished grade. Earlier placement gives downstream artists more data to work with and reduces the chance of amplifying baked-in artifacts.

**Test on real material**

A useful pilot starts with a documented fidelity issue on material that matters to the production. Teams compare input and output and evaluate whether the outputs behave better for the artist and whether the result actually saves effort or avoids rework.

**Keep a human in the loop**

Fidelity restoration is context-dependent. GlowNet is designed to improve the fidelity and flexibility of source material, not to replace creative decision-making. Therefore, human review remains essential for any shot that may become a final pixel.

**Workflow fit can matter as much as model quality**

Colorists and VFX artists prefer capabilities that meet them in familiar tools and color-managed workflows. A strong model hidden behind a confusing handoff will not deliver its full value. Our current pilot favors controlled access and guided feedback so we can learn where future integrations will have the greatest impact.

### Where We Go Next

We established a system that could turn degraded SDR media directly into production-grade ACES2065-1 scene-referred data.

The next phase is less about proving that the transformation is possible and more about learning where it creates durable production value. We are continuing to improve the failure modes that artists notice first, expanding evaluation from images to video, and studying how GlowNet can fit into the tools productions already use.

Building on this pilot, we are making GlowNet more broadly available within the Video Enhancement and Upscaler Tool in Netflix’s [Media Production Suite](https://netflixtechblog.com/globalizing-productions-with-netflixs-media-production-suite-fc3c108c0a22) Tool Library, making it easier for production teams to bring lower-fidelity material into production-ready, color-managed workflows.

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=a13b8b1ae8da)

* * *

[How Netflix Turns Low-Fidelity Media into Production-Grade HDR with GlowNet](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

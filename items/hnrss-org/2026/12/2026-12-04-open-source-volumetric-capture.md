---
title: Open Source Volumetric Capture
link: https://ritmps.github.io/chumps/
source: hnrss-org
published: 2026-12-04T18:01:59Z
updated: 2026-12-04T18:01:59Z
first_seen: 2026-12-05T01:42:56.675828167Z
authors:
- bongoherbert
content: extracted
html: 2026-12-04-open-source-volumetric-capture.html
remote_preview:
  url: https://ritmps.github.io/chumps/assets/images/LogoBlue.png
---

### What is OpenVolCap?

OpenVolCap is a free and open source volumetric capture system for capturing 4-dimensional human performance data. Using DIY Raspberry Pi-based cameras, the “Chump” system allows for simple, affordable “one-click” capture and data processing pipeline to Postshot and Instant NGP formats. OpenVolCAp allows for easy training with the light field optimization method of your choice, whether it be gaussian splatting, neural radiance fields, or any other volume rendering technique.

Example output from our 8 camera OpenVolCap setup.

### Intuitive User Interface

![Screenshot of UI](https://ritmps.github.io/chumps/assets/images/gui.png)

**Simple UI** OpenVolCap is operated using a single 8-panel GUI, which serves as a one-stop shop for camera control, intrinsic and marker calibration, and dataset preparation.

### DIY Cameras

![Image of Chumper in Stereo Configuration](https://ritmps.github.io/chumps/assets/images/camerav2.jpg)

**Raspberry Pi-based cameras** Chumps uses Raspberry Pi-based cameras in 3D printed enclosures to allow for 24 or 30 fps synchronized PoE capture systems at an affordable price. The chump system is modular and upgradable, and can be built in mono, stereo, and RGB-D configurations.

### Automatic Calibration

![Image of Apriltag Setup in Lab](https://ritmps.github.io/chumps/assets/images/apriltags.jpg)

**Apriltag Calibration** Instead of relying on structure from motion techniques like COLMAP, Chumps uses Apriltags to allow for automatic per-capture or per-frame camera calibration, allowing for faster setup, and sparse camera arrays.

### Configurable Image Processing

![Image of Depth Map](https://ritmps.github.io/chumps/assets/images/ster_depth_hd.png)

**Automatic Processing** With a single click, prepare volume datasets into Postshot or Instant NGP formats with optional subject masking, as well as stereo and monocular depth pipelines.

### Pointcloud and Preview Mesh Sequence Creation

![Screenshot from blender preview mesh](https://ritmps.github.io/chumps/assets/images/blender.png)

**Geometry Creation** Chumps creates initialization point clouds using stereo projection and voxel carving methods. Additionally, chumps will generate a blender scene with preview mesh sequences for verification and previsualization.

### 3D Printed Enclosure ("Chumper")

The node case is 3D printed, housing the Raspberry Pi 5, PoE hat, and swappable camera lid configurations.

Drag to rotate • Scroll to zoom

### Check out our proof of concept film!

[YouTube video player](https://www.youtube.com/watch?v=cbOWXawo_xM)

Here is a short film we made as a proof of concept for our system, enjoy!

### Citation

```
@misc{montag2026opensource,
  title={An Open Source Volumetric Capture System for Production Applications},
  author={Montag, Aidan and Phillips, Flip},
  year={2026},
  howpublished={Capstone Project Report, Rochester Institute of Technology},
  institution={Rochester Institute of Technology, Motion Picture Science}
}
```

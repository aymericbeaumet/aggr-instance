---
title: The next generation of game development
link: https://openai.com/index/next-generation-game-development
source: openai-com
published: 2026-12-21T05:44:00Z
updated: 2026-12-21T05:44:00Z
first_seen: 2026-12-21T16:03:31.861627389Z
labels:
- publication
summary: OpenAI used GPT-Ada to build two games in two weeks. We adapted CRITTERZ with the filmmakers and built Bite Size Town from scratch.
content: extracted
html: 2026-12-21-the-next-generation-of-game-development.html
remote_preview:
  url: https://images.ctfassets.net/kftzwdyauwt9/5gUYmbRL63L1rg0yTMaaS3/8e0c41df6661f49aa6bf3475dbbc2595/f39aa83f7f4f43e29e9637ef10bdc9fe.png?w=1600&h=900&fit=fill
---

The time and cost of building a game often determine which ideas get explored and which features get developed. With our latest AI models, game developers can test more ideas in less time, take on more ambitious projects, and spend more time refining what makes a game fun to play.

Through [OpenAI Voyager](https://openai.com/index/voyager/), we’re giving select companies and research organizations earlier access to our most advanced AI capabilities. The first model we are making available through the Voyager program, GPT‑Ada, can create increasingly realistic, fully editable 3D worlds. They can handle much of the technical work involved in building those worlds while giving artists precise control over everything from the way a character moves to how light falls across a room.

To explore what these capabilities could mean for game developers and animation studios, we used GPT‑Ada to build two games.

- Alongside filmmakers at [Native Foreign](https://nativeforeign.co/) and [Amersia](https://amersia.ai/), we turned the world of their upcoming animated film CRITTERZ into a playable game. Using footage and concept art from the production, GPT‑Ada recreated the film’s characters and environments and animated them in new situations.

- At OpenAI, a small team built an original game from scratch in [Unreal Engine](https://www.unrealengine.com/), drawing on what we learned from experts at Epic Games. With GPT‑Ada, the team tested dozens of prototypes and created a world in which players could break apart hundreds of individually modeled objects.

For game studios, faster prototyping gives developers greater creative freedom to explore ideas in parallel. For filmmakers, it could make it practical to develop a game alongside a film, with each informing the other as the story evolves.

Here’s what we learned while building two games in two weeks.

*Note: The CRITTERZ game is a research preview. Performance may vary, and the game may not run on all devices. The file size is approximately 1.8 GB.*

Native Foreign, the studio behind the animated short CRITTERZ, is now developing a feature-length animation with Amersia. In collaboration with the filmmakers, a small team at OpenAI used footage and concept art from the production to recreate the film’s island in Unreal Engine using GPT‑Ada.

Adapting an animated film into a game requires creating a world that players can explore from any angle and characters that can respond to situations the filmmakers never animated. GPT‑Ada’s advances in video understanding, 3D modeling, and animation helped us do this while preserving the visual style and personality of the original film.

We wanted players to recognize Skye, the film’s main character, from her first few steps.

Given clips from the film and 2D concept art, GPT‑Ada identified the timing of Skye’s movements and the subtleties of her gestures. It used that understanding to create a playable 3D character, generating the geometry, textures, materials, and animations that determine how she looks and moves.

GPT‑Ada could then draw on those movements to animate Skye in situations that never appeared in the film. When Skye climbs out of a pond, for example, she shakes herself dry in a way that’s consistent with how she moves on screen.

To give artists finer control over Skye’s expressions, we used Codex to build a custom tool called Character Studio. Artists could adjust Skye’s eyebrows, eyelids, and mouth independently, then experiment with different versions of the same expression.

GPT‑Ada also built the island’s landscape and the systems that govern how players interact with it.

It sculpted mountain ridges, shaped winding tree roots, and scattered ferns along the trails. It created the meshes and textures for the landscape, shaders that made grass bend as Skye passed, and reflections that rippled across the lake. It also implemented the physics governing Skye’s glider, accounting for how wind and gravity affect her flight at different speeds.

GPT‑Ada’s ability to work across these disciplines in parallel meant the team could experiment with gameplay while the island was still taking shape. As we refined the landscape, we could also test how Skye moved through it and how the environment responded to her.

Once we had the character and the world, we turned to the story. Throughout the main missions, Skye needs to navigate broken platforms behind a waterfall, navigate a spider cave, and scale a root wall.

We used GPT‑Ada in Codex to build another custom tool that let us plot Skye’s adventure on a 3D map, place characters, write their dialogue, and trace the route from one challenge to the next. The model turned those instructions into a playable mission. An hour after giving it the map and accompanying details, we were playing through the quest.

A small team at OpenAI built the game prototype in about two weeks, working with the filmmakers. For film studios, this suggests a new possibility: developing a game alongside a film, rather than adapting it only after the film is finished. The two projects can inform one another as their characters, stories, and worlds evolve.

*Note: Bite Size Town is a research preview. Performance may vary, and the game may not run on all devices. Expected to work on Windows 11, and macOS 14 or later.*

For our second project, we wanted to see how far GPT‑Ada could take a small team building a game from scratch in Unreal Engine 5.9, real-time 3D software built by Epic Games.

To better understand the technical and creative challenges of developing AAA games, we turned to the team at Epic. Specialists across art, technical design, gameplay, lighting, physics, and rendering shared how they approach these challenges and where they’re already using AI in their work. What we learned helped us improve our models’ capabilities in game development.

When we started, we didn’t have a story, a character, or even a genre in mind. We treated the first week as a game jam, sketching out ideas and creating early concept art with ChatGPT Images 2.6.

Previously, if two promising ideas emerged from a brainstorm, we might have spent weeks building a prototype of one before knowing whether it was fun to play. With GPT‑Ada in Codex, we could play early versions of both in a single afternoon.

After testing dozens of prototypes, we landed on a game called Bite Size Town. You start as a stapler, small enough to bite a chunk out of a wooden apple, and you grow until the house you’ve been exploring fits between your jaws.

The central challenge in Bite Size Town was making each bite feel convincing as the player grew. That meant creating hundreds of objects that could break apart at different scales, from a small bite out of a piece of wood to an entire house splitting in two.

Take the wooden helmet and duck in the example below. Creating an object with this level of detail might ordinarily take an artist multiple days. Working with GPT‑Ada in Codex, we created and animated it in four hours.

To simulate how a wooden object breaks apart, GPT‑Ada had to reason about its internal structure. Each fragment needs to have the right shape, texture, and material properties, including on surfaces that are invisible until the object breaks apart.

Given design references, GPT‑Ada created a 3D model of the duck, along with 16 larger chunks and 37 smaller fragments. It generated the mesh and textures for each piece, determined how to apply them to the underlying geometry, and inspected its work to correct inconsistencies.

GPT‑Ada mapped the grain of the wood across dozens of individually modeled pieces so the pattern on one fragment continued where it left off on the next. It also accounted for how light would reflect differently off two surfaces of the same fragment. As the pieces separate, you can see how the fragments appear to have come from the same block of wood.

GPT‑Ada assembled the pieces into a Geometry Collection, grouping smaller fragments into larger chunks so Unreal Engine’s Chaos Physics system could simulate how the object breaks apart. It also created efficient collision shapes for the pieces so they could interact realistically with other objects, and animated the duck’s chomping motion.

Creating a single asset with this level of detail might ordinarily take an artist a full week. We gave GPT‑Ada in Codex design references and worked with it to refine the fracture pattern. In four hours, it had created the geometry and textures, set up the nested geometry collection for Chaos Physics, and animated the duck. We then brought this level of detail to approximately 600 more distinct objects in the game, each with their own fracture patterns.

Destruction is a central part of many games, but creating detailed fracture patterns for every object in a world has traditionally required considerable time and effort. GPT‑Ada makes it more practical for developers to build environments where players can interact with and reshape more of the world around them.

1 of 4

Game development is an iterative process. With our latest models, artists and developers can take a character from concept art to a 3D model, experiment with how it moves, and refine its animation and visual effects. Moving through these steps faster gives creators more room to experiment with bringing their creative vision to life.

Below, we show how the quality of the game assets improves as you increase GPT‑Ada’s reasoning effort. We’ve included the prompts so you can try it yourself and include examples built in [Unity](https://unity.com/) with the [Unity CLI](https://docs.unity.com/en-us/unity-cli/unity-cli), [Unreal Engine](https://www.unrealengine.com/), and [Blender](https://www.blender.org/).

To create 3D characters, the latest models receive a reference and instructions to turn the 2D reference into a 3D model.

For animations, we provide the GLB from the 12-hour Persistent run and a simple explanation of the requested animation.

Visual Effect tasks are given the animated GLBs and a simple explanation of the effect to create.

Our latest models can help game developers and filmmakers take on more ambitious projects that would previously have been too expensive or time-consuming to pursue.

If your studio would like to try these models in Codex, [register your interest in OpenAI Voyager](https://openai.com/form/voyager/).

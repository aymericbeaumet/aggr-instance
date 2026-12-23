---
title: Animating worlds
link: https://openai.com/index/animating-worlds
source: openai-com
published: 2026-12-23T00:00:00Z
updated: 2026-12-23T00:00:00Z
first_seen: 2026-12-23T17:51:05.916985433Z
labels:
- research
summary: A deeper preview of how artists can use AI to create and refine fully editable animations.
content: extracted
html: 2026-12-23-animating-worlds.html
remote_preview:
  url: https://images.ctfassets.net/kftzwdyauwt9/4fkgI8MlzFFryqVQCCAc1A/af99f0ac925586101e0e5c5b899cbf85/animating-worlds-social.jpg?w=1600&h=900&fit=fill
  alt: “Animating worlds in Voyager” over a dragon on a beach, shown as a dotted outline on the left and in full color on the right.
---

We’re sharing a deeper preview of how artists can use our most advanced models to help them create fully editable animations. One of the things that excites us most about building more intelligent models is the possibility of helping more people make something beautiful. Advances in coding and tool use have made it possible for these models to build and animate entire worlds, while giving artists precise control over everything from the lighting of a scene to the timing of a character’s smile.

Through [OpenAI Voyager](https://openai.com/index/voyager/), we’re giving select companies and research organizations earlier access to these most advanced AI capabilities.

One of the first models in the program is GPT‑Ada, a model that can write code and use professional 3D tools to create the characters, environments, and camera movements that make up an animated film. Because artists can edit each of these elements independently, they can revisit their creative decisions throughout production, experiment with different directions, and preserve the details of a scene they want to keep.

The opening film and the following studies offer a first look at how artists can use our models for animation. Each study explores a different aspect of the creative process, from building detailed environments and animating characters to experimenting with composition, lighting, and camera movement.

Turn on JavaScript to explore the film gallery.

Building an animated world requires reasoning about how objects move, how light interacts with different materials, and how changes in one part of a scene affect everything around it. Our models can use code to simulate these interactions.

The same underlying 3D world can be adapted for other creative projects. [In game development](https://openai.com/index/next-generation-game-development/), for example, we’ve used GPT‑Ada to turn the world of an animated film into a playable game, giving players the freedom to explore environments and interact with characters beyond the original story.

The film couldn’t load.

Example direction

Carry a red scarf from a market stall to a mountain goat’s horns.

1. Drape

   scarf/costume.py

   ```
   26def draw(s,times):
   27    p,q = map(cloth,times)
   28    n,m = normals(p),normals(q)
   29    s.mesh(p,TRI,mat,end=q,normal=n,normal_end=m,uv=UV)
   ```

2. Camera

   shot.py

   ```
   208def eye(t):
   210    at = _boom(t)
   211    az, el = np.radians(_head(t))
   215    focal = _zoom(t) / 36.
   ```

3. Ikat pattern

   scarf/costume.py

   ```
   9def scarf(s):
   10    color, feature = ikat.swatch()
   ```

GPT‑Ada choreographed the forces acting on the scarf, and the physics simulation worked out how the fabric would respond throughout its journey. Even the moment it catches on the goat’s horns happens within that same continuous simulation.

The film couldn’t load.

Example direction

Follow a handrail down to a city beneath the ice.

1. Handrails

   shot/rail.cpp

   ```
   440barrier(r,in);
   441barrier(r,out);
   ```

2. Platform

   shot/station.cpp

   ```
   395Station kit(s);
   396kit.build(Build(a),portSign(s));
   397a.finish(s).place(s,translate({-17,14,268})*rotateZ(8*deg));
   ```

3. Camera

   camera.py

   ```
   196lens = zoom_at(t) * breathing
   200return Camera(track(t), rotation,
   201              lens=lens, aperture=lens/5., inv_focus=focus)
   ```

4. Ice walls

   shot/ice.cpp

   ```
   15return scene.add(Material{
   16    .inside=Medium::ice, .shader=Shader::wall
   17});
   ```

GPT‑Ada simulated underwater currents across 9 million grid cells to calculate how bubbles move through the lift’s wake. It also traced how light bends and reflects at both surfaces of a glass window.

The film couldn’t load.

Example direction

Start with a drop of dew and pull back to reveal a city in the clouds.

1. Leaf blade

   dew/macro.py

   ```
   27hem.tailor(leaf,mark)
   28v = Varnish(leaf,mark)
   29p,rel,n,tris = blade.mesh(leaf)
   ```

2. Focus

   world/glide.py

   ```
   117def camera(t):
   119    D = focus(t)
   123    return Camera.lens(position(t), basis, mm=mm, focus=1/D, fstop=mm/aperture)
   ```

3. Droplet

   dew/skin.py

   ```
   202M = poise.matrix(poise.times)
   203for i,s in enumerate(take):
   204    s.place(B,f'meniscus{i}',M,poise.times)
   ```

To capture the moment a raindrop breaks free, the model simulated gravity and surface tension at a resolution of 0.14 millimeters, even accounting for how the wind impacts the leaf’s bend.

The film couldn’t load.

Example direction

Give two birds a place to nest inside a rusting machine.

1. Housing

   refuge/mech/collar.py

   ```
   80# The cassette. Hard plane underneath to mount to
   84case = g.plate(body, .171, .019, rounding=.038,pitch=.060)
   ```

2. Fastener

   refuge/mech/collar.py

   ```
   128foot.add(g.lathe(shoulder,rounding=.0008,segments=38), 'ore')
   129foot.bolts([[0,0,.039]], .026, "zinc")
   ```

3. Raindrop

   refuge/rain.py

   ```
   23Bolt = np.array([-.61755, -.89157, .5585])
   84def _center(h, x, y):
   85    return Bolt + np.array([x, y, -h])*.001
   ```

GPT‑Ada was able to visualize the nesting material across four types of simulated fibers, each with its own stiffness and air resistance.

The film couldn’t load.

Example direction

Send a space station falling through Jupiter’s clouds.

1. Station wheel

   fall/station.py

   ```
   35b = Builder(stock)
   36b.install(wheel.ring)
   37self.hoop = b.group()
   ```

2. Spokes

   fall/station.py

   ```
   39b = Builder(stock)
   40b.install(hub.rotor)
   41self.spokes = bend.spokes(b.group())
   ```

3. Sails

   fall/station.py

   ```
   68self.chassis.add(g,t0,t1)
   69for i in range(3):
   70    g.place(self.sails.wing(i,t0,t1))
   ```

4. Atmosphere

   fall/production.py

   ```
   80self.station = station.Station()
   82self.planet = atmos.create(device,quality.bake,palette.air,palette.pigments)
   ```

GPT‑Ada calculated more than 12 million simulated light paths to render how the lightning illuminated the clouds. The model also calculated the sail’s speed and spin at the instant it broke loose, simulating how it would tumble.

Artists can go back and forth with GPT‑Ada as a scene takes shape, input their visual designs, describing what they have in mind, reviewing the results, and refining individual details through follow-up prompts.

In one animation, we asked GPT‑Ada to imagine the world from a dinosaur’s point of view. From there, we explored changes to the lighting, weather, camera angles, and even the dinosaur’s appearance. Artists can keep refining the same scene through conversation or take over and edit it by hand.

The Carry

Salt approaches Bell as the landscape changes. Salt becomes a Triceratops, grows a single curved horn and finally appears as a machine.

1.  Light the valley at sunset.
2.  Fill the valley with trees.
3.  Bring in a rainstorm.
4.  Sweep red dust across the dunes.
5.  Add snow and a feathered crest.
6.  Add copper spines to the crest.
7.  Give the dinosaur three horns.
8.  Give it a curved horn and a frill.
9.  Paint the markings blue.
10. Zoom in on the eye.
11. Make the dinosaur mechanical.

The same ability to reason about what’s happening in a scene extends to sound, helping match sound effects to the action on screen, down to the timing and physics of each movement. Artists can use prompts to experiment with different sounds, then fine-tune individual details by hand.

Animators have helped shape this research from the beginning, showing us where our models are useful and where they fall short.

As we continue this research, we want to understand how these capabilities can help individual artists and small teams take on projects that were previously beyond their reach, and give artists more freedom to experiment throughout production.

We’re continuing that work with partners interested in exploring and shaping these capabilities with us through [OpenAI Voyager](https://openai.com/index/voyager/). If you’re interested in exploring how our latest models could support your work in animation and film, [we’d love to hear from you](https://openai.com/form/voyager/).

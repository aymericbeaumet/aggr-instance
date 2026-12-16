---
title: 'openpilot 1.0: Release Notes'
link: https://blog.comma.ai/1.0release/
source: blog-comma-ai
published: 2026-12-15T19:01:00Z
updated: 2026-12-15T19:01:00Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- openpilot team
summary: openpilot 1.0 is the most important openpilot release to date, and the culmination of a 10-year project to bring full end-to-end driving to openpilot. In 1.0, autospeed (previously called Experimental Mode) is no longer in beta, and is always enabled by default. This means …
content: extracted
html: 2026-12-15-openpilot-1-0-release-notes.html
remote_preview:
  url: https://blog.comma.ai/img/3e0ba8938c14de00/cover.jpg
---

openpilot 1.0 is the most important openpilot release to date, and the culmination of a 10-year project to bring full end-to-end driving to openpilot. In 1.0, autospeed (previously called Experimental Mode) is no longer in beta, and is always enabled by default. This means openpilot can stop for red lights, slow down for curves, and pick appropriate scene-based speeds wherever you enable openpilot. This is made possible by a new modern training stack for openpilot models.

The models are trained with a pre-training stage and a Reinforcement Learning post-training stage inside world model simulation, similar to frontier models. The model ships in full size to chestnut users, which we call Springbok, and a distilled version, Scarab, is shipped to run on-device.

[www.youtube.com](https://www.youtube.com/watch?v=nO-Zst9sWQY)

[Read the launch announcement Introducing openpilot 1.0](https://blog.comma.ai/openpilot1.0/)

## The road to end-to-end driving [Permalink](https://blog.comma.ai/1.0release/#the-road-to-end-to-end-driving "Permalink")

1.  2015 openpilot [drives for the first time](https://www.youtube.com/watch?v=KTrgRYa2wbI) by detecting lane lines
2.  2016 “[Learning a Driving Simulator](https://arxiv.org/abs/1608.01230)” paper outlining end-to-end training in a learned simulator
3.  2021 End-to-end lateral planning goes into beta in [**openpilot 0.8.3**](https://blog.comma.ai/end-to-end-lateral-planning/)
4.  2022 End-to-end lateral planning goes into release in [**openpilot 0.8.15**](https://blog.comma.ai/0815release/)
5.  End-to-end longitudinal goes into beta in [**openpilot 0.9.0**](https://blog.comma.ai/090release/)
6.  “[A drive to Taco Bell](https://blog.comma.ai/taco-bell/)”, demo of end-to-end lateral + longitudinal + navigation
7.  2023 “[commaVQ](https://github.com/commaai/commavq)”, first release of learned driving simulator
8.  2024 Policy trained in a learned world model simulator [goes into beta testing](https://blog.comma.ai/autonomy/#world-model-as-a-simulator)
9.  2025 “[Learning to Drive from a World Model](https://blog.comma.ai/mlsim/)” CVPR paper demonstrating first success of on-policy training in a learned simulator
10. Driving model trained with world model supervision goes into release in [**openpilot 0.10**](https://blog.comma.ai/010release/)
11. 2026 Driving model trained in learned simulation goes into release in [**openpilot 0.11**](https://blog.comma.ai/011release/)
12. Driving model trained with reinforcement learning goes into release in [**openpilot 0.11.2**](https://blog.comma.ai/0112release/)
13. End-to-end longitudinal planning goes into release in **openpilot 1.0**

## New driving model [Permalink](https://blog.comma.ai/1.0release/#new-driving-model "Permalink")

Two new models ship with openpilot 1.0: Springbok, a large model that runs on devices equipped with a chestnut, and Scarab, a small model that runs on-device. Both models are trained with a two-stage training process, with Scarab being additionally distilled from Springbok.

The policies are pre-trained on labeled video from a pool of 2M driving segments (1min chunks), then fine-tuned with reinforcement learning (RL) in a shared world model. The world model itself is trained from data, using a pool of 10M driving segments.

| Phase               | Model     | Trainable parameters | Training segments seen |
| ------------------- | --------- | -------------------- | ---------------------- |
| Policy pre-training | Springbok | 375M                 | 2M                     |
| Policy pre-training | Scarab    | 27.9M                | 2M                     |
| RL post-training    | Springbok | 12.5M                | 100k                   |
| RL post-training    | Scarab    | 6.4M                 | 50k                    |
| World model         | Shared    | 3.91B                | 10M                    |

### Pre-training evaluation [Permalink](https://blog.comma.ai/1.0release/#pre-training-evaluation "Permalink")

Both Springbok and Scarab are significantly better than the previously released models in open-loop pre-training. Pre-training metrics describe how well the model understands the driving scene, and predicts a good driving plan.

[![Open-loop pre-training metrics: plan MAE, lane-line MAE, and lead detection performance.](https://blog.comma.ai/img/3e0ba8938c14de00/policy_pretraining_benchmarks.png)](https://blog.comma.ai/img/3e0ba8938c14de00/policy_pretraining_benchmarks.png "Open image at full size")

Open-loop pre-training metrics: plan MAE, lane-line MAE, and lead detection performance.

### Post-training evaluation [Permalink](https://blog.comma.ai/1.0release/#post-training-evaluation "Permalink")

Pre-training metrics generally correlate with closed-loop driving performance, but they are not sufficient to evaluate the driving model. We evaluate the models in closed-loop simulation, where the model’s actions affect the future state of the world.

The post-training evaluation shows that both Springbok and Scarab have better closed-loop performance than the previously released models across a variety of driving scenarios.

[![Closed-loop post-training metrics: reset-adjusted lateral error and highway convergence pass rates.](https://blog.comma.ai/img/3e0ba8938c14de00/policy_posttraining_benchmarks.png)](https://blog.comma.ai/img/3e0ba8938c14de00/policy_posttraining_benchmarks.png "Open image at full size")

Closed-loop post-training metrics: reset-adjusted lateral error and highway convergence pass rates.

[Model card More about the model training stack and evaluation](https://blog.comma.ai/1.0release-model-card/)

## Smart lead planner [Permalink](https://blog.comma.ai/1.0release/#smart-lead-planner "Permalink")

We train our models to drive like humans. Humans show a wide range of behavior around other cars. To ensure consistent following distances in openpilot, we use a lead planner. To plan, we need to make guesses about the future. Until now, we used a radar-only heuristic: the longer a lead brakes, the longer we expect it will continue braking. This heuristic is wrong in a lot of cases, for example a lead braking for a red light that turned green is expected to stop braking, not brake longer. The driving scene contains a lot of cues the radar is blind to: brake lights, traffic lights, road geometry, other cars, etc. The model can read those cues and make better guesses. In 1.0, we fuse its predictions with radar measurements. This results in smoother behavior around leads.

![future lead position is easily predictable based on the traffic light color. using radar only causes overbraking.](https://blog.comma.ai/img/3e0ba8938c14de00/lead_mpc.gif)

future lead position is easily predictable based on the traffic light color. using radar only causes overbraking.

## Driving personalities [Permalink](https://blog.comma.ai/1.0release/#driving-personalities "Permalink")

When we first introduced driving personalities in [openpilot 0.9.3](https://blog.comma.ai/093release/), the personalities only adjusted following distance and acceleration behind a lead car. With autospeed in 1.0, the driving model chooses the car’s speed from the road ahead. However, many drivers prefer to accelerate faster than the model’s average behavior, especially on open roads and highways.

Now, driving personalities apply to open roads too, affecting both acceleration and cruising speed ([#39248](https://github.com/commaai/openpilot/pull/39248)). The Relaxed personality uses the model’s default end-to-end behavior. Standard and Aggressive boost acceleration when the model isn’t planning to slow down, leaving braking, curves, stop signs, and red lights entirely to the model. As a result, openpilot maintains reasonable speeds on local roads while converging to the set speed on open highways.

![Simulated acceleration from 5 mph with an 80 mph set speed, averaged across a few local roads (average human speed: 41 mph) and highways.](https://blog.comma.ai/img/3e0ba8938c14de00/driving_personalities_v6.png)

Simulated acceleration from 5 mph with an 80 mph set speed, averaged across a few local roads (average human speed: 41 mph) and highways.

## Driver monitoring: sleep detection [Permalink](https://blog.comma.ai/1.0release/#driver-monitoring-sleep-detection "Permalink")

Previous driver monitoring (DM) models mainly used head pose and eye closure to detect distraction, catching some—but not all—cases of sleeping. The [Super Leicht 2](https://github.com/commaai/openpilot/pull/39303) DM model is trained to explicitly detect sleep using labels generated by a vision-language model (VLM), similar to the phone detection labels introduced in 0.11.1.

For a given video, multiple prompts corresponding to different evidence of sleeping are used, then the probabilities are processed to generate a single YES/NO label as the sleep ground truth. This allows the model to learn a more holistic representation of sleep from cues such as eye state and body posture.

### Always-on sleep warning [Permalink](https://blog.comma.ai/1.0release/#always-on-sleep-warning "Permalink")

We added an [always-on sleep warning](https://github.com/commaai/openpilot/pull/39517) that is active even when openpilot is not engaged. After 10 seconds of sleep state confirmed with driver inactivity, a transient orange “Sleep Detected” alert is shown with an audible warning, followed by a 1-minute cooldown period before the next alert can be shown. Unlike regular DM alerts, which call for immediate action, this sleep warning is intended to act as a gentle reminder.

Driver unknowingly falls asleep: awareness drops and openpilot alerts

## comma four UI [Permalink](https://blog.comma.ai/1.0release/#comma-four-ui "Permalink")

The comma four UI got a refresh in 1.0. When you enter the car, your comma wakes up to greet you. On the road now, the driving view is separated from the driver stack for greater clarity. At a glance, the driver monitoring, lead car and driving personality info, and the openpilot status are clearer and more unified than before. When you’re engaged, the wheel goes green.

- **Night mode**: the screen dims further in the dark, so the device blends in better at night ([#39134](https://github.com/commaai/openpilot/pull/39134)).
- **Initial max speed**: choose the max speed openpilot starts at when you engage ([#39081](https://github.com/commaai/openpilot/pull/39081)).
- **Driver camera preview**: now matches the driving view and plays the alerts you’d get as your awareness drops, so you can try out driver monitoring while parked ([#39570](https://github.com/commaai/openpilot/pull/39570), [#39571](https://github.com/commaai/openpilot/pull/39571)).
- **Cleaner alerts**: offroad alerts are now easy-to-read cards ([#39319](https://github.com/commaai/openpilot/pull/39319), [#39345](https://github.com/commaai/openpilot/pull/39345)).

## panda safety [Permalink](https://blog.comma.ai/1.0release/#panda-safety "Permalink")

panda is the microcontroller between comma four and the car. It runs the safety code that decides which CAN messages openpilot is allowed to send. In this release, panda continuously checks its own hardware while driving and computes every safety decision twice.

At boot and at 8 Hz while driving, panda tests its CPU, FPU, RAM, and flash, including a March C- RAM test at startup and a CRC over the signed firmware image ([#2473](https://github.com/commaai/panda/pull/2473)). Hardware configurations like the relay pin, CAN controller, interrupts, and memory protection are read back to verify they have not changed ([#2476](https://github.com/commaai/panda/pull/2476), [#2485](https://github.com/commaai/panda/pull/2485)). A second ADC checks the harness voltage, timers and DMA are checked at runtime, and the external crystal is measured against the internal 32 kHz oscillator ([#2471](https://github.com/commaai/panda/pull/2471)).

To protect against silent computation or memory errors, every safety decision is now computed twice. All safety state and configuration in opendbc live in a single 560 B struct, kept as two copies A and B. Every received, sent, and forwarded CAN message runs through the safety code on both copies, the decisions are compared, and the full copies are compared at 1 Hz ([opendbc#3886](https://github.com/commaai/opendbc/pull/3886), [panda#2510](https://github.com/commaai/panda/pull/2510)).

![Every safety decision is computed twice and compared](https://blog.comma.ai/img/3e0ba8938c14de00/dual.png)

Every safety decision is computed twice and compared

Both copies sit inside a 2 KB MPU-protected region so code outside the safety hooks cannot write to them ([panda#2472](https://github.com/commaai/panda/pull/2472), [#2509](https://github.com/commaai/panda/pull/2509)). In 0.11.2, the safety code used 23.4 KB of RAM because message tables for every car port were copied to RAM at boot even though only one car is active. Packing the message structs, moving changing state out of the tables, and keeping the static tables in flash brought this down to 560 B per copy ([opendbc#3864](https://github.com/commaai/opendbc/pull/3864), [#3870](https://github.com/commaai/opendbc/pull/3870)).

## AGNOS 20 [Permalink](https://blog.comma.ai/1.0release/#agnos-20 "Permalink")

AGNOS 20 is a big cleanup of the operating system on comma four and comma 3X. We removed unused packages, and most of the boot-time setup services have been replaced by a single boot script.

- **3x faster boot**: we improved boot time by cutting out unnecessary work and optimizing every stage of boot: XBL, ABL, kernel, and userspace.
- **Half the size**: the system image is 2.1 GB, down from 4.7 GB, and its compressed download is 480 MB, down from 1 GB. This means it’s faster to download updates and reflash your device.
- **Blacker blacks on comma four**: we retuned the display so true blacks are fully off pixels instead of a faint red glow ([agnos-kernel-sdm845#160](https://github.com/commaai/agnos-kernel-sdm845/pull/160)).
- **Background service isolation**: everything except openpilot, the display, and ADB/SSH sessions runs in a group limited to two CPU cores and 512 MB of memory, so runaway background services can no longer starve openpilot ([#733](https://github.com/commaai/agnos-builder/pull/733)).

comma four boot time, from power on to the first openpilot frame

## Cars [Permalink](https://blog.comma.ai/1.0release/#cars "Permalink")

### Bug fixes [Permalink](https://blog.comma.ai/1.0release/#bug-fixes "Permalink")

- Ford: show an “Electronic Stability Control Active” alert when ABS activates, since the car briefly drops lane assist ([opendbc#3909](https://github.com/commaai/opendbc/pull/3909))
- Rivian: detect temporary EPS faults ([opendbc#4045](https://github.com/commaai/opendbc/pull/4045))
- Toyota and other stock longitudinal cars: fix “Communication Issue Between Processes” disengagements on radar faults ([#39185](https://github.com/commaai/openpilot/pull/39185))
- Fix false “Excessive Actuation” lockouts after hard launches and from loose mounts ([#39384](https://github.com/commaai/openpilot/pull/39384))
- Fix slow CAN messages timing out early thanks to sebxt! ([opendbc#3889](https://github.com/commaai/opendbc/pull/3889))
- Reset calibration as soon as the device is moved to a different car ([#39171](https://github.com/commaai/openpilot/pull/39171), [#39172](https://github.com/commaai/openpilot/pull/39172))

### Enhancements [Permalink](https://blog.comma.ai/1.0release/#enhancements "Permalink")

- Tesla: fingerprint new Model 3 and Model Y EPS firmware so these cars don’t fall back to dashcam mode after recent software updates thanks to keenin, AmyJeanes, and sparc5! ([opendbc#3839](https://github.com/commaai/opendbc/pull/3839), [opendbc#3845](https://github.com/commaai/opendbc/pull/3845), [opendbc#3873](https://github.com/commaai/opendbc/pull/3873), [opendbc#3891](https://github.com/commaai/opendbc/pull/3891))
- Toyota: Sienna 2024-26 now listed as supported thanks to djcarlin! ([opendbc#3901](https://github.com/commaai/opendbc/pull/3901))

openpilot is built by comma together with the openpilot community. Get involved in the community to push the driving experience forward.

- Join the [community Discord](https://discord.comma.ai)
- Post your driving feedback in `#driving-feedback` on Discord
- Get started with [openpilot development](https://github.com/commaai/openpilot#to-start-developing-openpilot)

Want to build the next release with us? We’re [hiring](https://comma.ai/jobs).

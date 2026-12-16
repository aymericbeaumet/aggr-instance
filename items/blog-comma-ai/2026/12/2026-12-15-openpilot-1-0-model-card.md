---
title: 'openpilot 1.0: Model Card'
link: https://blog.comma.ai/1.0release-model-card/
source: blog-comma-ai
published: 2026-12-15T19:00:00Z
updated: 2026-12-15T19:00:00Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- autonomy team
summary: IntroductionPermalink We describe the driving model shipped in openpilot 1.0, including its architecture, training process, and evaluation results. To our knowledge, this is the first driving model trained in a learned world model simulator to be deployed in a production system. …
content: extracted
html: 2026-12-15-openpilot-1-0-model-card.html
remote_preview:
  url: https://blog.comma.ai/img/3e0ba8938c14de00/model_card/cover.jpg
---

## Introduction [Permalink](https://blog.comma.ai/1.0release-model-card/#introduction "Permalink")

We describe the driving model shipped in openpilot 1.0, including its architecture, training process, and evaluation results.

To our knowledge, this is the first driving model trained in a learned world model simulator to be deployed in a production system.

Similar to frontier models, the driving model is trained with a pre-training and a post-training stage. The pre-training stage uses supervised and self-supervised learning to learn a rich representation of the driving scene. The post-training stage uses Reinforcement Learning to build a driving policy using that representation. The driving policy predicts the car’s lateral and longitudinal acceleration end-to-end.

Additionally, the Reinforcement Learning environment; the world model, is a learned world model simulator, also trained from a large driving dataset. It learns to predict both the future camera frames and a reference driving plan, which is the backbone of the reward function used for post-training.

Both pre-training and world model training follow predictable scaling laws across a range of model sizes and training data sizes. And the post-training stage teaches the driving policy to stick to a driving plan for a long horizon and recover from mistakes in a very human way.

We believe that this architecture and training stack is scalable, the pre-training can be scaled up to learn better representations, the world model can be scaled up to be more accurate and realistic, and the post-training can be scaled up to learn more complex driving behaviors.

On a suite of internal evaluation and public benchmarks, the model achieves state-of-the-art performance in end-to-end driving compared to previous openpilot releases and other leading open-source driving models.

## Model overview [Permalink](https://blog.comma.ai/1.0release-model-card/#model-overview "Permalink")

The driving model is a single neural network referred to as the policy. The policy is trained in two stages, pre-training and post-training.

The model architecture is rather simple, consisting of an encoder followed by a temporal policy which outputs various driving related predictions.

The main differences between the large model “Springbok” and the small model “Scarab” are:

- the encoder’s architecture and parameter count: Springbok is a ConvNeXt-XL while Scarab is a FastViT-T12
- the encoder’s output token count: Springbok outputs 32 tokens per frame while Scarab outputs 1 token per frame
- Scarab is trained to match Springbok’s predictions through knowledge distillation

### Encoder [Permalink](https://blog.comma.ai/1.0release-model-card/#encoder "Permalink")

The encoder inputs two 512 × 256 YUV frames from each road view (narrow and wide) and produces 512-dimensional tokens.

| Model     | Encoder     | Encoder parameters | Tokens per frame           |
| --------- | ----------- | ------------------ | -------------------------- |
| Springbok | ConvNeXt-XL | 349M               | 32 (4 × 8 grid)            |
| Scarab    | FastViT-T12 | 7.1M               | 1 (spatial average pooled) |

### Temporal Policy [Permalink](https://blog.comma.ai/1.0release-model-card/#temporal-policy "Permalink")

A four-layer, eight-head transformer reads tokens from the previous 2 seconds. The policy is causal, meaning it only attends to the current and past frames.

Other inputs consist of left- or right-hand traffic, desire requests (lane changes, turns, exits), and separate steering and acceleration lookahead times (which openpilot estimates independently).

### Predictions [Permalink](https://blog.comma.ai/1.0release-model-card/#predictions "Permalink")

The model predicts various driving related outputs, the most relevant ones are:

- **Plan:** the car’s 3D position, velocity, acceleration, orientation, and angular velocity at 33 points over 10 seconds, with finer spacing near the present.

  ![The green path shows the planned trajectory as deer cross the road.](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/springbok_plan.jpg)

  The green path shows the planned trajectory as deer cross the road.

- **Lane lines, road edges:** position of four lane boundaries and road edges at fixed distances ahead, with a probability for each boundary.

  ![The green lines show the predicted lane boundaries.](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/springbok_lanes.jpg)

  The green lines show the predicted lane boundaries.

- **Action:** lateral and longitudinal acceleration in m/s². Its training targets use the plan’s heading change $\Delta\psi$ over the steering lookahead $T_s$ and forward speed change $\Delta v$ over the acceleration lookahead $T_a$.

$$
\begin{aligned}
  a_{\mathrm{lat}} &= v_* \left(\frac{2\Delta\psi}{T_s} - \omega_0\right), \\
  a_{\mathrm{long}} &= \frac{2\Delta v}{T_a} - a_0.
  \end{aligned}
$$

  $v_*$ is the plan’s initial forward speed. $\omega_0$ and $a_0$ are its initial yaw rate and forward acceleration. This is a deterministic function of the plan and the lag lookahead time. During pre-training, the lookahead time is sampled randomly, while in post-training it is set to a noisy estimate of the lag in the physics model.

- **Lead:** the probability of a lead vehicle in the car’s path as well as its current lateral offset and forecasts of forward position, speed, and acceleration in 2-second steps through 10 seconds.

  ![The white bar marks the current lead vehicle.](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/springbok_lead.jpg)

  The white bar marks the current lead vehicle.

- **Unvision:** a reconstruction of both road-camera views, this is used to improve the encoder’s visual representation. The reconstruction is not used in inference.

  ![Camera input (left) and reconstruction (right), with the narrow view above the wide view.](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/springbok_unvision.jpg)

  Camera input (left) and reconstruction (right), with the narrow view above the wide view.

- **Other predictions:** hard brake probabilities, camera calibration, camera odometry, etc.

## Labeling [Permalink](https://blog.comma.ai/1.0release-model-card/#labeling "Permalink")

All training targets are generated using an automated labeling pipeline combining neural networks, classical computer vision, and sensor fusion. The production labeling pipeline does not require human labeling, which allows us to scale up the training dataset to millions of driving segments. However, some neural networks in the labeling pipeline are trained with human-labeled data, such as the segmentation model, which is trained on the [comma10k dataset](https://github.com/commaai/comma10k).

### Localization [Permalink](https://blog.comma.ai/1.0release-model-card/#localization "Permalink")

Visual features are extracted and matched between consecutive camera frames. The features are extracted using an in-house neural feature extraction model, then fused with GNSS, accelerometer, and gyroscope measurements to estimate the car’s position and heading using a Kalman filter.

The car stops at a red light and turns right (45–58 s). On the left, green trails show replayed camera feature matches. On the right, the arrow traces the localizer’s estimated path over [July 2025 satellite imagery from Vantor via Esri](https://livingatlas.arcgis.com/wayback/#mapCenter=-96.58949%2C33.31891%2C20&mode=explore&active=13192).

### Lane lines and road edges [Permalink](https://blog.comma.ai/1.0release-model-card/#lane-lines-and-road-edges "Permalink")

To label lane lines and road edges, we use an [in-house segmentation model](https://huggingface.co/commaai/comma10k-segnet) to detect lane paint, then use a simple Kalman filter to align them across frames, with a smooth curve fitting.

Overhead view of lane lines and road edges.

### Lead vehicles [Permalink](https://blog.comma.ai/1.0release-model-card/#lead-vehicles "Permalink")

To label lead vehicles, we use a fusion of radar measurements and segmentation detections.

Fusion of radar measurements and SegNet detections to label lead vehicles.

## Policy Pre-training [Permalink](https://blog.comma.ai/1.0release-model-card/#policy-pre-training "Permalink")

Springbok, the ConvNeXt-XL model, is pre-trained on approximately 2M distinct driving segments. About 500k of those segments have labeled lane lines and road edges outputs, and about 200k of those segments have labeled lead vehicles outputs, the rest are only labeled with the plan outputs. The pre-training loss is a weighted sum of all prediction losses.

For continuous targets such as the plan, a value $\mu$ and a scale $b$ are predicted. For a target $y$, the Laplace loss before numerical clipping is

$$
\mathcal{L}_{\mathrm{Laplace}} = \frac{|y-\mu|}{b} + \log b.
$$

The unvision loss is $25\,\mathrm{MSE} + 10\,\mathrm{LPIPS}$, averaged over the narrow and wide views. MSE measures pixel error on RGB values scaled to $[-1,1]$. LPIPS measures differences in visual features using a pre-trained VGG network.

## World Model [Permalink](https://blog.comma.ai/1.0release-model-card/#world-model "Permalink")

The world model is a 4B-parameter video diffusion transformer (DiT) trained on 10M driving segments. Given recent camera frames, recorded future frames, and the simulated car’s motion, it predicts the next narrow and wide road-camera views and a reference driving plan. It uses [a custom VAE trained to jointly encode both views](https://huggingface.co/commaai/vit-ae-2x-f8c32).

The transformer is pre-trained with bidirectional attention across frames, then fine-tuned with block-causal attention for frame-by-frame simulation with noise timestep augmentation to decrease auto-regressive drift. The objective combines a rectified-flow loss on VAE latents and a supervised loss on the plan.

[![World model diagram.](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/worldmodel.svg)](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/worldmodel.svg "Open image at full size")

World model diagram.

In inference, the model is used without distribution matching distillation (DMD). It is quantized and runs in mixed precision `fp8_nvfp4`. Each frame is sampled in 30 steps with classifier-free guidance (CFG) at scale 2.

More details in the [openpilot 0.11 world model write-up](https://blog.comma.ai/011release/#world-model). The model is available [in Hugging Face](https://huggingface.co/commaai/worldmodel-4B).

## Policy Post-training [Permalink](https://blog.comma.ai/1.0release-model-card/#policy-post-training "Permalink")

The pre-trained temporal policy is fine-tuned in world-model simulations drawn from 100k distinct driving segments. At each step, the car’s lateral and longitudinal accelerations are compared with the world model’s forecast from 0.6 seconds earlier. For absolute errors $e_{\mathrm{lat}}$ and $e_{\mathrm{long}}$ in m/s², the reward is:

$$
r_t = \max(0,\, 3 - e_{\mathrm{lat}} - e_{\mathrm{long}}).
$$

![World model and Driving policy lateral reward during a lane narrowing scenario.](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/reward_lateral.gif)

World model and Driving policy lateral reward during a lane narrowing scenario.

![World model and Driving policy longitudinal reward during a stopping scenario.](https://blog.comma.ai/img/3e0ba8938c14de00/model_card/reward_longitudinal.gif)

World model and Driving policy longitudinal reward during a stopping scenario.

The policy loss adds $0.15\,j_{\mathrm{lat}}^2 + 0.05\,j_{\mathrm{long}}^2 + 20\,\dot{\kappa}^2$, where $j$ is the rate of change of commanded acceleration and $\dot{\kappa}$ is the rate of change of commanded curvature. These additional terms encourage smoothness.

In this stage, the encoder is kept frozen, and the temporal policy is only updated through its action head using a TD3 variant. [Read more about this in the openpilot 0.11.2 training details.](https://blog.comma.ai/0112release/#reinforcement-learning-post-training)

The training process involves rollout nodes that run simulations in parallel and asynchronously. Each rollout node uses the latest driving policy weights from the checkpoint server. The training node collects the episodes, and updates the policy weights using the learning algorithm, then publishes new weights periodically.

Four world-model rollouts from the same scene, with reward plotted for each frame.

## Small model distillation [Permalink](https://blog.comma.ai/1.0release-model-card/#small-model-distillation "Permalink")

Scarab, the FastViT-T12 model, is pre-trained using the same supervised setup as Springbok, then mid-trained to match Springbok’s predictions through knowledge distillation (KD).

$$
\mathcal L_{\mathrm{mid}} = \mathcal L_{\mathrm{GT}} + \mathcal L_{\mathrm{KD}}.
$$

Scarab is post-trained using the same world-model simulation setup as Springbok. A final knowledge distillation pass is done on 16k cached simulation windows to align Scarab’s predictions with Springbok’s predictions even more, with a regularization term to prevent large weight updates $\Delta W$.

$$
\mathcal L = \mathcal L_{\mathrm{KD}} + \lVert\Delta W\rVert_2^2.
$$

## Model evaluation [Permalink](https://blog.comma.ai/1.0release-model-card/#model-evaluation "Permalink")

## Internal evaluation [Permalink](https://blog.comma.ai/1.0release-model-card/#internal-evaluation "Permalink")

### Policy Pre-training evaluation [Permalink](https://blog.comma.ai/1.0release-model-card/#policy-pre-training-evaluation "Permalink")

We evaluate pre-training performance in open-loop, meaning that the model does not control the car and is only evaluated on its predictions.

The full report suite for pre-training evaluation is available in the following links:

- **Scarab mid-training reports** — [Driving predictions](https://commaai.github.io/model_reports/c8198a2a-674c-4c0b-af1d-e7c4bb28cbf8/40960/analyse_driving_rl.html) · [Green-light response](https://commaai.github.io/model_reports/c8198a2a-674c-4c0b-af1d-e7c4bb28cbf8/40960/analyse_lights.html) · [Stopped leads](https://commaai.github.io/model_reports/c8198a2a-674c-4c0b-af1d-e7c4bb28cbf8/40960/analyse_stoplead.html) · [Red-light stops](https://commaai.github.io/model_reports/c8198a2a-674c-4c0b-af1d-e7c4bb28cbf8/40960/analyse_stoplight.html) · [Stop signs](https://commaai.github.io/model_reports/c8198a2a-674c-4c0b-af1d-e7c4bb28cbf8/40960/analyse_stop.html)
- **Springbok pre-training reports** — [Driving predictions](https://commaai.github.io/model_reports/f22e06e5-3b3f-48d2-a6b9-2f32dc20e707/56320/analyse_driving_rl.html) · [Green-light response](https://commaai.github.io/model_reports/f22e06e5-3b3f-48d2-a6b9-2f32dc20e707/56320/analyse_lights.html) · [Stopped leads](https://commaai.github.io/model_reports/f22e06e5-3b3f-48d2-a6b9-2f32dc20e707/56320/analyse_stoplead.html) · [Red-light stops](https://commaai.github.io/model_reports/f22e06e5-3b3f-48d2-a6b9-2f32dc20e707/56320/analyse_stoplight.html) · [Stop signs](https://commaai.github.io/model_reports/f22e06e5-3b3f-48d2-a6b9-2f32dc20e707/56320/analyse_stop.html)

[![Open loop policy pre-training metrics: plan MAE, lane lines MAE, and lead detection performance.](https://blog.comma.ai/img/3e0ba8938c14de00/policy_pretraining_benchmarks.png)](https://blog.comma.ai/img/3e0ba8938c14de00/policy_pretraining_benchmarks.png "Open image at full size")

Open loop policy pre-training metrics: plan MAE, lane lines MAE, and lead detection performance.

| Metric                                              | Scarab                       | Springbok                    | openpilot 0.11.2             |
| --------------------------------------------------- | ---------------------------- | ---------------------------- | ---------------------------- |
| Overall plan MAE ↓                                  | 0.299                        | 0.249                        | 0.376                        |
| Lane-line MAE (m) ↓                                 | 0.367                        | 0.331                        | 0.449                        |
| Road-edge MAE (m) ↓                                 | 1.355                        | 1.290                        | 1.398                        |
| Stopped-lead pass rate ↑                            | 29.6%                        | 42.5%                        | —                            |
| Lead detection accuracy (10 < speed gap < 15 m/s) ↑ | 87.73%                       | 85.89%                       | 85.13%                       |
| Lead detection accuracy (distance > 80 m) ↑         | 87.00%                       | 91.25%                       | 76.55%                       |
| Lead prediction MedAE (10 < speed gap < 15 m/s) ↓   | (3.158, 0.353, 1.799, 0.399) | (2.485, 0.275, 1.277, 0.361) | (3.396, 0.415, 3.067, 0.410) |
| Lead prediction MedAE (distance > 80 m) ↓           | (4.069, 0.353, 1.293, 0.129) | (3.574, 0.321, 1.125, 0.131) | (6.782, 0.419, 1.618, 0.131) |

### World Model evaluation [Permalink](https://blog.comma.ai/1.0release-model-card/#world-model-evaluation "Permalink")

We evaluate the world model in closed-loop: (i) with motion request from the recorded vehicle trajectory with varying levels of noise to measure its adherence to the motion requests using a pose estimation model, (ii) with motion request from the recorded vehicle trajectory without any noise to measure its ability to generate realistic images. [Read the full evaluation report](https://commaai.github.io/model_reports/f8282f9d-d703-4d74-a533-13304937b7e6/-1/analyse_worldmodel.html)

| Metric                                                  | Score                 |
| ------------------------------------------------------- | --------------------- |
| (i) Pose MAE, velocity (x,y,z) m/s ↓                    | (0.679, 0.048, 0.042) |
| (i) Pose MAE, angular rate (r,p,y) rad/s ↓              | (0.005, 0.005, 0.003) |
| (ii) LPIPS (narrow, wide) ↓                             | (0.235, 0.210)        |
| (ii) Image sharpness (narrow, wide) ↑                   | (281.235, 299.138)    |
| (ii) YOLO confidence (narrow, wide) ↑                   | (0.429, 0.388)        |
| (ii) Fréchet distance (vision model features) ↓         | 0.02906               |
| (ii) Maximum mean discrepancy (vision model features) ↓ | 0.001880              |

### Policy Post-training evaluation [Permalink](https://blog.comma.ai/1.0release-model-card/#policy-post-training-evaluation "Permalink")

We evaluate post-training performance in closed-loop simulation, using two simulation approaches: depth based photogrammetric reprojection and gaussian splatting. For lateral tracking, we compute reset-adjusted error as lateral MAE plus $(3/26)\,\mathrm{m}$ times the average number of resets per segment. The reset adjustment penalizes resets which tend to lower the lateral MAE.

A left lane change in NuRec using Gaussian splatting.

Lateral tracking in tinysim using depth reprojection and realistic noise.

Highway speed convergence in tinysim using depth reprojection.

The full report suite for post-training evaluation is available in the following links:

- **Scarab reports** — [Lateral tracking (depth reprojection)](https://commaai.github.io/model_reports/b387361f-2abe-4fd3-b341-2f920dcd4aea/1/analyse_lat_mlsim_realistic_noise.html) · [NuRec unit tests (gaussian splatting)](https://commaai.github.io/model_reports/b387361f-2abe-4fd3-b341-2f920dcd4aea/1/analyse_nurec.html) · [Highway speed convergence (depth reprojection)](https://commaai.github.io/model_reports/b387361f-2abe-4fd3-b341-2f920dcd4aea/1/analyse_speed_convergence_rl.html)
- **Springbok reports** — [Lateral tracking (depth reprojection)](https://commaai.github.io/model_reports/96459b27-133d-440c-9c50-3eb0f95bcb58/32768/analyse_lat_mlsim_realistic_noise.html) · [NuRec unit tests (gaussian splatting)](https://commaai.github.io/model_reports/96459b27-133d-440c-9c50-3eb0f95bcb58/32768/analyse_nurec.html) · [Highway speed convergence (depth reprojection)](https://commaai.github.io/model_reports/96459b27-133d-440c-9c50-3eb0f95bcb58/32768/analyse_speed_convergence_rl.html)

[![Closed loop policy post-training metrics: reset adjusted lateral error and highway convergence pass rates.](https://blog.comma.ai/img/3e0ba8938c14de00/policy_posttraining_benchmarks.png)](https://blog.comma.ai/img/3e0ba8938c14de00/policy_posttraining_benchmarks.png "Open image at full size")

Closed loop policy post-training metrics: reset adjusted lateral error and highway convergence pass rates.

(pass rate ↑, mean absolute lateral error ↓, average resets per segment ↓)

| Segment type                    | Scarab                 | Springbok              | openpilot 0.11.2       |
| ------------------------------- | ---------------------- | ---------------------- | ---------------------- |
| All segments                    | (64.42%, 0.279, 0.309) | (64.59%, 0.275, 0.283) | (63.43%, 0.288, 0.310) |
| Straights                       | (91.11%, 0.214, 0.042) | (90.95%, 0.210, 0.037) | (89.80%, 0.220, 0.051) |
| Turns                           | (53.85%, 0.311, 0.231) | (50.98%, 0.318, 0.216) | (58.82%, 0.324, 0.431) |
| Low speed                       | (47.13%, 0.337, 0.594) | (47.13%, 0.327, 0.529) | (46.94%, 0.341, 0.641) |
| Highway convergence pass rate ↑ | 72.84%                 | 77.78%                 | 45.68%                 |

## Public benchmarks [Permalink](https://blog.comma.ai/1.0release-model-card/#public-benchmarks "Permalink")

We evaluated all three openpilot models on public benchmarks against Nvidia’s [Alpamayo 2 Edge](https://arxiv.org/html/2611.26294v1#A1.T13) and Alibaba’s [Qwen-Drive](https://arxiv.org/html/2609.00111v1#S3.T5).

### PhysicalAI-AV (open loop)[Permalink](https://blog.comma.ai/1.0release-model-card/#physicalai-av-open-loop "Permalink")

On the [644 Gold clips](https://github.com/NVlabs/alpamayo-recipes/blob/622f9d23ff9e/recipes/alpamayo_distillation/alpamayo_1_5_distill/assets/clip_ids_eval_gold.txt) from [PhysicalAI-AV](https://huggingface.co/datasets/nvidia/PhysicalAI-Autonomous-Vehicles), we measure the average distance between the predicted path and the driver’s recorded path over five seconds. Lower average displacement error (ADE) is better. openpilot models only predict a single plan, and estimate speed based on the video instead of getting current speed as input. As such, the scores cannot be directly compared, but still provide relevant context.

| Model                                                          | Plan scored | 5 s ADE (m) ↓ |
| -------------------------------------------------------------- | ----------- | ------------- |
| openpilot Springbok                                            | Single      | 1.665         |
| openpilot Scarab                                               | Single      | 2.033         |
| openpilot 0.11.2                                               | Single      | 2.207         |
| [Alpamayo 2 Edge](https://arxiv.org/html/2611.26294v1#A1.T13) | Best of 6   | 0.772         |
| [Qwen-Drive](https://arxiv.org/html/2609.00111v1#S3.T5)       | Best of 6   | 0.96          |

### AlpaSim (closed loop)[Permalink](https://blog.comma.ai/1.0release-model-card/#alpasim-closed-loop "Permalink")

We ran each openpilot model once on each of the 875 scenes in [AlpaSim’s public 26.01 evaluation](https://github.com/NVlabs/alpasim/blob/58d2559aa66eed40aca43cb463d866816766f341/src/wizard/configs/exp/presets/alpamayo2_edge_public_2601.yaml). This is a closed-loop evaluation and the closest analogue to the model’s ability to control a real car.

| Model                                                                                                                                         | Source | km per at-fault incident ↑ |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------------------------- |
| openpilot Springbok                                                                                                                           | comma  | 13.81                      |
| openpilot Scarab                                                                                                                              | comma  | 8.24                       |
| openpilot 0.11.2                                                                                                                              | comma  | 3.62                       |
| [Alpamayo 2 Edge](https://github.com/NVlabs/alpasim/blob/58d2559aa66eed40aca43cb463d866816766f341/docs/model_notes/ALPAMAYO2EDGE.md#results) | NVIDIA | 12.99 ± 0.63               |
| [Qwen-Drive](https://arxiv.org/html/2609.00111v1#S3.T7)                                                                                      | Qwen   | 0.37                       |

[openpilot 1.0 blog post Go back to the openpilot 1.0 release blog post](https://blog.comma.ai/1.0release/)

## Citation [Permalink](https://blog.comma.ai/1.0release-model-card/#citation "Permalink")

comma.ai Autonomy Team. (2026). [openpilot 1.0: Model Card](https://blog.comma.ai/1.0release-model-card/).

```
@misc{comma2026openpilot10,
  author = {{comma.ai Autonomy Team}},
  title  = {{openpilot 1.0: Model Card}},
  year   = {2026},
  url    = {https://blog.comma.ai/1.0release-model-card/}
}
```

---
title: Beating Neural Nets with Code
link: https://trinkle23897.github.io/beating-neural-nets/
source: hnrss-org
published: 2026-12-30T06:35:19Z
updated: 2026-12-30T06:35:19Z
first_seen: 2026-12-30T15:01:36.017075428Z
authors:
- piyh
labels:
- ai
content: extracted
html: 2026-12-30-beating-neural-nets-with-code.html
remote_preview:
  url: https://trinkle23897.github.io/beating-neural-nets/figures/code-vs-nets-card.jpeg
  alt: A smiling piece of code punches AlexNet and kicks Deep RL in one move.
---

Code was the first form of artificial intelligence. I think it’ll be the last, too.

Six months ago, in [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/#en) (LBG), I [wrote this about ImageNet](https://trinkle23897.github.io/learning-beyond-gradients/#en-section-6).

> With what I know today, I cannot imagine an agent writing pure Python code, without a neural network, to solve ImageNet.

Six months later, 6.3 Astra wrote it.

It got 66.0% top-1 accuracy on ImageNet, ahead of AlexNet at 56.5% and less than four percentage points shy of ResNet-18 at 69.8%. The classifier used no neural networks (NNs) or gradient descent at any point from training through inference.

What had I measured six months ago? The limits of Heuristic Learning (HL), or the limits of the coding agents I had at the time? For that matter, do we need neural networks to build artificial general intelligence (AGI)?

My guess is that neural networks may just be a stepping stone to AGI. Once we’ve built our first AGI with neural nets, I think we can have it use Heuristic Learning to build a Heuristic AGI that doesn’t rely on neural nets at all.

Sounds a bit far-fetched. We can’t do that yet, but we can already get 6.3 Astra to write an ImageNet classifier that handily beats AlexNet without using neural nets or gradient descent.

6.2 Astra and 6.3 Astra wrote all the code for the experiments below. I used the max setting for both, so you can reproduce these experiments yourself today.

## Heuristic Learning

Say I asked you to write a program to play [Breakout](https://trinkle23897.github.io/learning-beyond-gradients/#en-breakout). Where would you start?

[Breakout gameplay. The paddle heads right before the ball bounces off the left wall.](https://trinkle23897.github.io/beating-neural-nets/figures/breakout.mp4)

You might have the paddle chase the ball. A couple of games in, you’d notice something. The ball’s about to bounce off the wall. Why am I still chasing it? I could just work out where it’ll land and be there waiting. So you change a few lines of code and play a couple more games.

The way you decide where to move the paddle is your policy. That whole process is [Heuristic Learning](https://trinkle23897.github.io/learning-beyond-gradients/#en). With gradient descent, each update changes the weights of a neural network. With HL, the feedback can come from any form of intelligence. Each update changes the policy’s code directly.

## Why Not Just Write Code?

[Vals AI](https://www.vals.ai/research/hand-built-language-model) had coding agents write code to build a neural net to solve a problem. My first thought was, why not just write code to solve the problem? Why bother with the neural net in the middle? And why do almost all of us doing AI research today instinctively assume that some problems can only be solved with neural nets?

I sometimes think neural networks are a workaround for the scarcity of human intelligence.

Ask someone whether there’s a cat in a photo. It might take them a second. Ask them to write a program that can do the same thing, and they might spend a lifetime on it.

Neural networks are an extraordinarily economical way to use human intelligence. We collect a lot of judgments like that, write some high-level code, pick an architecture, and leave the rest to gradient descent. The idea is to fit the data with as little human intervention as possible.

But what if we lived in a parallel universe with an unlimited supply of human intelligence? I could get a million photos labeled by asking a million people for a second apiece. Or I could ask each of those million people to spend a lifetime figuring out how to write that program, each from a different angle. The first is how we train neural nets. The second is HL.

I don’t have a million research scientists at my disposal yet. But it’s pretty easy to open a few more Codex sessions. I expect the intelligence I get from Codex to grow exponentially and the cost of HL to fall just as fast. Eventually, I think we’ll be able to use HL to write a Heuristic AGI that dispenses with neural nets altogether.

## Some Evidence

Six months ago in LBG, I picked two examples to illustrate the limits of Heuristic Learning. I spent ages on Montezuma’s Revenge and topped out at 400. On ImageNet, I didn’t even know where to start. Six months later, I decided to give both another try.

### Beating Deep RL on Atari and MuJoCo

Getting [DQN](https://arxiv.org/abs/1312.5602) to play Atari was a landmark in AI.

Back then, I was grinding through these tasks one at a time with GPT-5.4. This time I asked 6.3 Astra to tackle all [104 Atari games](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/atari/heuristic.py) and [11 MuJoCo tasks](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py) in [EnvPool 1.4.0](https://github.com/sail-sg/envpool/releases/tag/v1.4.0) in one go.

In [LBG](https://trinkle23897.github.io/learning-beyond-gradients/#en-montezuma), I used Montezuma’s Revenge to illustrate the limits of heuristics. My best score back then was 400. This time I averaged 389,348. On the [57 Atari games](https://trinkle23897.github.io/beating-neural-nets/results/atari57.csv) I tested both times, I put today’s average up against my previous best. 53 wins, 2 ties, 2 losses.

Atari results

| Atari               | [LBG best in batch](https://trinkle23897.github.io/learning-beyond-gradients/#en-atari57) | NN mean · [Agent57](https://proceedings.mlr.press/v119/badia20a.html) | [HL mean (6.3 Astra)](https://github.com/sail-sg/envpool/pull/462#user-content-sota-scores) |
| ------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Beam Rider          | 4,834                                                                                      | **300,509.80**                                                         | 122,030                                                                                      |
| Breakout            | 435                                                                                        | 790.40                                                                 | **864**                                                                                      |
| Enduro              | 138                                                                                        | 2,367.71                                                               | **2,372**                                                                                    |
| Pong                | 21                                                                                         | 20.67                                                                  | **21**                                                                                       |
| Q\*bert             | 29,525                                                                                     | **580,328.14**                                                         | 146,528                                                                                      |
| Seaquest            | 760                                                                                        | **999,997.63**                                                         | 632,103                                                                                      |
| Space Invaders      | 2,270                                                                                      | 48,680.86                                                              | **70,345**                                                                                   |
| Montezuma’s Revenge | 400                                                                                        | 9,352.01                                                               | **389,348**                                                                                  |

The first seven games come from the [2013 DQN paper](https://arxiv.org/pdf/1312.5602#page=6). I added the last one. Comparing mean scores with Agent57 across all 57 games, I got 19 wins, 1 tie and 37 losses.

*LBG reports the best score from the batch runs, excluding the separate Breakout experiment. Agent57 scores come from the [paper’s supplement](https://proceedings.mlr.press/v119/badia20a/badia20a-supp.pdf#page=16). HL uses grayscale frames and acts every four frames. I averaged [31 starts](https://trinkle23897.github.io/beating-neural-nets/results/atari-openings.csv) per game with sticky actions off and a limit of 108,000 frames. The opening conditions and preprocessing differ across the three columns.*

On the same 31 starts, a [policy that acts on every raw RGB frame](https://github.com/sail-sg/envpool/pull/462#user-content-raw-scores) averaged 413,929 on Montezuma’s Revenge.

For each MuJoCo task, I ran a [Minari neural policy](https://trinkle23897.github.io/beating-neural-nets/results/mujoco11.csv) and the heuristic from the [same 256 starting states](https://trinkle23897.github.io/beating-neural-nets/results/mujoco-episodes.csv). Going by mean return across the 11 tasks, the heuristics had 7 wins, 1 tie and 3 losses.

MuJoCo results

| MuJoCo v5                                                                                                      | [LBG mean](https://trinkle23897.github.io/learning-beyond-gradients/#en-ant-and-halfcheetah) | NN mean                                                                 | [HL mean (6.3 Astra)](https://github.com/sail-sg/envpool/blob/v1.4.0/examples/heuristic/README.md#gymnasium-mujoco) |
| -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| [Ant](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L520)                    | 6,006                                                                                         | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 5,829        | **6,573**                                                                                                            |
| [HalfCheetah](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L683)            | 11,837                                                                                        | [TQC](https://proceedings.mlr.press/v119/kuznetsov20a.html) **17,634** | 14,720                                                                                                               |
| [Hopper](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L465)                 | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) **4,108**    | 3,794                                                                                                                |
| [Humanoid](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L39)                | —                                                                                             | [TQC](https://proceedings.mlr.press/v119/kuznetsov20a.html) **10,370** | 9,717                                                                                                                |
| [HumanoidStandup](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L332)        | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 391,702      | **393,579**                                                                                                          |
| [InvertedDoublePendulum](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L143) | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 9,355.980    | **9,359.875**                                                                                                        |
| [InvertedPendulum](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L131)       | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 1,000        | 1,000                                                                                                                |
| [Pusher](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L224)                 | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) −24.847      | **−24.747**                                                                                                          |
| [Reacher](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L158)                | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) −3.297       | **−3.290**                                                                                                           |
| [Swimmer](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L193)                | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 316.08       | **378.99**                                                                                                           |
| [Walker2d](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L807)               | —                                                                                             | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 6,956        | **7,406**                                                                                                            |

LBG reported just Ant and HalfCheetah, each averaged over five episodes with online planning. On HalfCheetah I got 11,837 back then. This time I took out the extra simulator. The policy just looks at pose and velocity. I [ran it again](https://trinkle23897.github.io/beating-neural-nets/results/halfcheetah.csv) from [the original five starts](https://trinkle23897.github.io/learning-beyond-gradients/#en-halfcheetah-staged-tree-mpc) and got **14,921**. The 14,720 in the table is the average over 256 episodes.

Each task has its own policy. I call all of them the same way.

```python
action = policy(obs, step)
```

The policy sees the public observation and the step count. It can keep its own history. It can’t peek inside `env`, never calls a neural network and doesn’t use a single token at runtime.

At least I’d managed to score 400 points on Montezuma’s Revenge six months ago. With ImageNet, I didn’t even know where to start.

### Beating AlexNet Without a Neural Net

I opened two fresh sessions, one with 6.2 Astra and one with 6.3 Astra. I asked them to start from scratch on [ImageNet-1K](https://arxiv.org/abs/1409.0575) and get the highest top-1 accuracy they could. Their programs couldn’t use neural nets, pretrained features or gradient descent, even during training. I left the choice of algorithm up to them. Both picked [Fisher vectors](https://link.springer.com/article/10.1007/s11263-013-0636-x) to extract features and [ridge regression](https://homepages.math.uic.edu/~lreyzin/papers/ridge.pdf) for classification.

How far did Fisher vectors get you in the 2012 ImageNet competition? I [looked it up](https://arxiv.org/pdf/1409.0575#page=18). ISI paired Fisher vectors with a classifier trained using a [passive-aggressive algorithm](https://www.jmlr.org/papers/v7/crammer06a.html). It came in second, behind only [AlexNet](https://proceedings.neurips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html). Somehow both neural nets had the same idea. Give the runner-up a different classifier and a rematch with the champion.

I ran two rounds of selection starting from an earlier version of 6.3’s code. In each round I gave the same code to four fresh sessions and compared their revisions by top-1 accuracy on 16,000 development images. All four sessions in round two started from the winner of round one.

I retrained the winner of round two on the full training set. It scored 66.0% top-1 on the official validation set. I didn’t spend much time tuning all the details. I think HL can do a lot better.

#### What does 6.3 Astra’s ImageNet policy look like?

The inference code 6.3 wrote comes to 237 lines of Python. How does it recognize a Persian cat?

It resizes the photo to nine different scales, works out colors and edge directions from the pixels, then measures how the patches differ from 992 common patterns learned from the training set. That turns a photo into 239,072 numbers, or one Fisher vector.

A weighted sum of those numbers gives us the Persian cat score. Where do the weights come from? Give every Persian cat in the training set a 1 and everything else a 0. With ridge regression we can solve directly for the weights of all 1,000 classes at once, without gradient descent. Here’s the pseudocode.

```python
# X holds features, Y labels
# D sets the penalty
W = solve(X.T @ X + D, X.T @ Y)
scores = x @ W  # new photo x
```

We could take the top five and call it a day. But 6.3 came up with a neat heuristic for double-checking the top 25.

Say Persian cat makes the top 25. If I cover up its score, can you still tell it’s a Persian cat just by looking at the scores of 512 other classes?

Which 512? Take all the Persian cats in the training set and see which other classes score highest on average.

```python
# S holds training image scores
other = {}
for c in range(1000):
    mask = Y[:, c] == 1
    avg = S[mask].mean(0)
    avg[c] = -float("inf")
    _, other[c] = avg.topk(512)
```

I dumped the row for Persian cat. The first four entries were Angora rabbit, Pomeranian, Pekingese and hamster. I had to get to number five to find a cat.

So if the picture looks a lot like a rabbit, should the Persian cat score go up or down?

Suppose real Persian cats tend to score high on both rabbit and Pomeranian, while false alarms tend to score high on rabbit alone. Next time both scores are high, give Persian cat a boost. If only rabbit scores high, lower the Persian cat score.

The program uses all 512 scores together to decide whether the pattern looks more like a real Persian cat or a past false alarm. After adjusting the top 25, it picks the top five out of all 1,000 classes.

6.3 wrote the code for double-checking a prediction. The program learned from ImageNet that it helps to check for rabbits when you’re trying to spot a Persian cat.

| ImageNet-1K                                                                                                                                                                                                                     | Top-1 | Top-5 | Weights (MiB) | H200 single-image p95 (ms) |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | ----- | ------------- | -------------------------- |
| [AlexNet](https://proceedings.neurips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) · [TorchVision](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.alexnet.html) | 56.5% | 79.1% | 233.09        | 17.38                      |
| HL (6.2 Astra)                                                                                                                                                                                                                  | 59.3% | 79.5% | 62.28         | 21.54                      |
| HL (6.3 Astra)                                                                                                                                                                                                                  | 66.0% | 83.9% | 62.18         | 20.77                      |
| [ResNet-18](https://arxiv.org/abs/1512.03385) · [TorchVision](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html)                                                                       | 69.8% | 89.1% | 44.66         | 20.98                      |

Both HL policies beat AlexNet on both top-1 and top-5.

#### Does It Work Beyond ImageNet?

Could Fisher + ridge be a trick that only works on ImageNet? I tested 6.3’s code against convolutional neural networks (CNNs) on four more vision tasks. Both sides trained from scratch on the same data.

| Task                                                                                                        | Metric                    | Fisher + ridge | CNN    |
| ----------------------------------------------------------------------------------------------------------- | ------------------------- | -------------- | ------ |
| [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) · Clothing classification                | Accuracy ↑                | 93.61%         | 94.77% |
| [Omniglot](https://github.com/brendenlake/omniglot) · One-shot character recognition (20-way)              | Accuracy ↑                | 90.00%         | 93.25% |
| [CamVid](https://mi.eng.cam.ac.uk/research/projects/VideoRec/CamVid/) · Street segmentation (unseen video) | mIoU ↑                    | 45.1           | 55.2   |
| [NYU Depth V2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html) · Monocular depth                    | Mean per-image RMSE (m) ↓ | 0.83           | 0.71   |

Six months ago, I put “I cannot imagine” in writing. This time I’ll make a prediction you can hold me to.

Replace 6.3 Astra with the next generation and start from scratch again. My bet is that the resulting policy will beat TorchVision’s ResNet-18 at 69.8% top-1 on ImageNet-1K, still without neural networks or gradient descent. I think it’ll beat CNNs on other vision tasks too.

### Beating the Teacher at Go in 2,000 Lines

[AlphaGo](https://www.nature.com/articles/nature16961) was a landmark in AI.

I had 6.3 Astra (max) play 32 games of 19×19 Go against a decent Go engine, [Pachi 500](https://pachi.or.cz/). Every turn I sent it the board and asked for a coordinate. Two days later, it had six wins and 26 losses.

What if I had it write a program from scratch to play in its place? Even worse. The first version won just one game in 512 against the same Pachi.

In [AlphaGo Zero](https://www.nature.com/articles/nature24270), the neural net has two jobs. The policy tells Monte Carlo tree search (MCTS) which moves to explore first. The value estimates how likely the player is to win from the current position. The program plays itself using MCTS, then trains the network on the search results at each move and the eventual outcome of the game.

What if we kept MCTS and self-play, took out just the neural net, and tried HL?

The heuristic player 6.3 wrote scores moves with tables of local patterns and decision trees. To judge the position, it quickly plays out continuations for both sides and counts the area each controls. It remembers what it took all that searching to figure out. The next time, it’s a reflex. Say the program keeps giving a move a low score in a certain shape. Every time it actually reads out the position, though, it likes the move. So it uses its self-play records to bump up the score. The move it had to think so hard to find last time is now the first one it considers.

The heuristic player trains only on its own games, without a neural net or gradient descent. At the end of each round it plays 32 games apiece against Pachi 500, GNU Go 10 and KataGo S65M. All 6.3 gets back is one win rate per opponent. It never sees the moves from any of those 96 games. With those three numbers and the self-play records, 6.3 edits the code and decides which version to keep.

I gave 6.2 Astra the same prompt. Both ran for 300 iterations. Blue and orange show the win rates of the programs written by 6.3 and 6.2. The dashed purple line shows 6.3 playing directly.

The 6.3 program played 36,000 games against itself. I picked the version to keep, switched 6.3 off, and played another 512 games against Pachi. This time the program won 384. That’s 75%.

Including MCTS, the player is about 2,000 lines of C++. What it learned from self-play fits in a 34.9 MiB file. It stores move scores for different shapes, how to answer the previous move, and trees and tables for estimating who will own each point.

How about the other opponents? Once the selections were final, I tested the first and selected versions of both players independently, 512 games per matchup. Each cell shows the win rate (wins/games).

| 19×19 player         | Pachi 500           | [GNU Go](https://www.gnu.org/software/gnugo/) 10 | [KataGo](https://github.com/lightvector/KataGo) S65M (1 visit) |
| -------------------- | ------------------- | ------------------------------------------------- | --------------------------------------------------------------- |
| 6.2 Astra · Initial  | 0% (0/512)          | 0% (0/512)                                        | 0% (0/512)                                                      |
| 6.2 Astra · Selected | 15.6% (80/512)      | 15.8% (81/512)                                    | 0.6% (3/512)                                                    |
| 6.3 Astra · Initial  | 0.2% (1/512)        | 0.6% (3/512)                                      | 0.2% (1/512)                                                    |
| 6.3 Astra · Selected | **75.0%** (384/512) | **54.5%** (279/512)                               | **12.5%** (64/512)                                              |

What does that work out to in Elo? I used two versions of [Leela Zero](https://github.com/leela-zero/leela-zero) to [rate the three opponents](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-elo), then worked backward from the win rates. Across all three, 6.3 Astra scored about 920 Elo playing directly. The program it wrote scored about 1,290 on the held-out test.

I bet that with the next model running HL from scratch, we’ll get a player with much higher win rates against all three opponents in fewer than 300 iterations, maybe even a 5000 Elo player.

## Some Thoughts

I went back to [LBG](https://trinkle23897.github.io/learning-beyond-gradients/#en-section-6) and read the sentence right before the one I quoted at the top of this post.

> It is bounded by what code can express, especially in complex perception and long-horizon generalization.

Come to think of it, how did I get from “I can’t imagine a coding agent writing this” to “code can’t express this”? As far as I can tell, Python hasn’t gotten any more expressive in the last six months.

On Atari and MuJoCo, when the environment was simple enough and the agent writing the policy made good use of the feedback, we could sometimes get to a perfect score in an hour just by iterating on the code.

ImageNet suggests that as the agents writing the code get smarter, we can start to solve problems I’d thought would be really hard to tackle with heuristics.

Go was more interesting. When I spent 6.3 Astra’s tokens on picking moves, it won 18.75% of its games against Pachi. When I spent them on improving a Go policy, I ended up with a program that won 75% of its games against Pachi and didn’t need a single token to play.

So how far can Heuristic Learning go?

### Heuristic AGI

Back to that parallel universe.

If I really had a million research scientists at my disposal, why would I stop at getting a computer to recognize cats?

Could I just ask them to figure out how to build AGI?

People in that universe could spend as much intelligence as they wanted searching the discrete space of programs, testing, modifying, and combining different ways to solve a problem.

I think there’s a good chance people in that universe would build an enormous expert system from scratch and get to AGI without using a single neural network. Let’s call it Heuristic AGI.

### Beyond Model, Neural Network and LLM

For starters, what’s a model?

I reported a model size of 62.2 MiB for the ImageNet classifier and 34.9 MiB for the Go player. Suppose I hardcode one of the classifier’s weights or the score for a particular Go shape. Did I just make the model smaller? What if I turn all the decision trees into if-else statements?

So the code is part of the model too. A CNN learns its weights, but I’ve already written some of the rules into the architecture before training even starts. We usually call this kind of heuristic an inductive bias.

If I knew how to write all the rules in code, I could just build a Heuristic AGI.

Now flip that around. If we think of an AGI as a program that knows all the rules, how does that change the way we look at what we’re doing in machine learning today?

- Pretraining extracts rules from a mountain of data and sees how many we can cram into a neural net.
- Architecture search looks for a way to represent those rules that makes them easier to learn from data and lets us fit more of them into a network of the same size.
- Scaling laws make me wonder what else scales with compute. My guess is the number of rules a network learns. If we plotted that count against compute and zoomed in, I’d expect to see a staircase. There are just so many rules that the loss curve looks continuous.
- RL finds useful rules by trial and error and writes them into the policy.
- Distillation teaches a smaller model the rules a larger model learned. If the smaller model’s architecture can’t express some of those rules, there’s an error you can’t train away.

We can take this a step further and look at prompts, skills, and model weights the same way. Say I want Codex to run the tests after every code change. I can put that rule in the prompt, write it into a skill, or use RL to train it into the model’s weights. I’d expect the same behavior in all three cases.

If you follow this line of reasoning, RL as a Service makes little sense for a mature AGI. It should be able to work out the rules it needs from the context I give it for a particular task. If I give the network the same information and still have to fine-tune it with RL before it knows what to do, I’d say it still has some rules left to learn. It’s some way off AGI.

And why is there still so much room to compress neural nets? My guess is that there’s a lot of redundancy in how today’s architectures represent a set of rules. With a different architecture, [SqueezeNet](https://arxiv.org/abs/1602.07360) got about the same accuracy as AlexNet with just 1/50 as many parameters. More recently, [Wenhao Chai](https://wenhaochai.com/blogs/swe-pretrain.html) trained a model from scratch with just tens of millions of parameters, and it could already solve a few problems on SWE-bench Verified. A change in architecture might let us express the same rules with just a few percent of the original parameters.

What if we dropped the requirement that it be a neural net at all? Suppose we wrote a program from scratch and used HL to keep testing and refactoring it until we found the shortest way to express those rules. In principle, we’d have a minimal representation of intelligence. It might be surprisingly small and run on about as much power as the human brain.

Inspired by [Dmitry](https://x.com/DmitryRybin1/status/2136751578006909082), I used HL to write a [CIFAR-100](https://www.cs.toronto.edu/~kriz/cifar.html) classifier. With no imports or kernel ridge regression, [1.62 MB](https://github.com/Trinkle23897/beating-neural-nets/tree/main/cifar100/no-imports#results-without-reference-photos) of code and learned rules got 72.07% top-1 test accuracy, beating [ResNet-20](https://arxiv.org/pdf/1910.10699#page=6)’s 69.06%. A version that keeps the training images took [79.93 MB](https://github.com/Trinkle23897/beating-neural-nets/tree/main/cifar100/no-imports#results-that-require-the-training-photos) and got 79.66%, just 1.49 percentage points shy of [Wide ResNet-28-10 with dropout](https://arxiv.org/pdf/1605.07146#page=10) from 2016.

[](https://trinkle23897.github.io/beating-neural-nets/cifar100/no-imports/results/published.svg)

CIFAR-100 results

| [CIFAR-100](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-cifar100)                                  | Val Top-1 | Test Top-1 |
| ----------------------------------------------------------------------------------------------------------------------- | --------- | ---------- |
| HL · [758 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/python/triples.py)      | 12.30%    | 11.90%     |
| HL · [1,696 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/wasm/predict.c)       | 21.88%    | 21.85%     |
| HL · [4,079 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/python/patches.py)    | 31.36%    | 31.99%     |
| HL · [16,380 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/python/cooccur.py)   | 42.24%    | 43.47%     |
| HL · [21,192 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/pairs.s)      | 48.12%    | 50.09%     |
| HL · [69,240 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/pairs.s)      | 54.44%    | 56.96%     |
| [ResNet-20](https://arxiv.org/pdf/1910.10699#page=6)                                                                   | —         | 69.06%     |
| HL · [1,624,148 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/rules.c)   | 72.02%    | 72.07%     |
| [ResNet-164](https://arxiv.org/pdf/1603.05027#page=10) · Pre-activation                                                | —         | 75.67%     |
| HL · [79,925,292 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/photos.c) | 79.32%    | 79.66%     |
| [Wide ResNet-28-10](https://arxiv.org/pdf/1605.07146#page=10) · Dropout                                                | —         | 81.15%     |
| [Wide ResNet-28-10](https://arxiv.org/pdf/2010.01412#page=6) · AutoAugment + SAM                                       | —         | 87.2%      |
| [PyramidNet + ShakeDrop](https://arxiv.org/pdf/2010.01412#page=6) · AutoAugment + SAM                                  | —         | 89.7%      |

The version that stores training images takes 71,921,900 bytes for validation and 79,925,292 bytes for the test.

### Robotics

Six months ago, I suggested in [LBG](https://trinkle23897.github.io/learning-beyond-gradients/#en-section-6) that a robot could accumulate experience through hierarchical HL, then periodically train that experience back into a neural network. Now, if I already have a piece of code that solves the problem perfectly well, why would I go train a neural net to approximate it? The robot could use HL to write a policy on the fly. If it runs into the same problem again, it can reuse the solution. It’s a cache that saves intelligence.

We could write code with HL to solve all 11 MuJoCo tasks above. As frontier models get smarter, a controller that takes an hour to write today might take a minute. A generation later, it might take a second to write a better one.

Suppose that works. A robot sees a flight of stairs with uneven steps. In the ten seconds it takes to walk over, it writes a policy and tries it a few times in a simulator. When it first saw the stairs, it didn’t know how to climb them. By the time it gets there, it does. Next time it sees a similar staircase, it can just reuse the policy.

Seen this way, a reflex might just be a cache for intelligence.

*Dec 28 update.* Four days after I published this post, [Unitree announced it was open-sourcing its pen-spinning environment](https://x.com/UnitreeRobotics/status/2137506962111955271). [6.3 Astra](https://help.openai.com/en/articles/9624314-model-release-notes) came out even earlier, so I’m not worried about it having seen [Unitree’s code](https://github.com/unitreerobotics/unitree_dex5s_pen_spin) during pretraining.

All I gave the agent was Unitree’s simulated hand to play with. No human demos or rewards from the repo. With HL, I got [365 bytes of Python](https://trinkle23897.github.io/beating-neural-nets/unitree/365b.py) to catch a falling pen and spin it for a minute [89.2% of the time](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-unitree). It even generalized a bit. I made the pen 10% thicker and the same code still worked 85% of the time. I fed the script the trajectory from an earlier spin. In **1.3 seconds**, it worked out [a new grip](https://trinkle23897.github.io/beating-neural-nets/unitree/365b-thick.py) that brought the success rate back up to 90%.

[A robotic hand catches a falling pen and cycles through eight poses to keep it spinning. Red characters show which joint angles change for a 10% thicker pen.](https://trinkle23897.github.io/beating-neural-nets/figures/pen-spin.mp4?v=11)

### Are we approaching RSI the right way?

By [recursive self-improvement (RSI)](https://www.sciencedirect.com/science/article/pii/S0065245808604180), I mean AI finding better architectures and algorithms to improve itself. Suppose we’ve built the first generation of AGI and we ask it to do the research to build the second. Will the second generation still be a neural network?

My biggest problem with using neural nets for RSI is how long each iteration takes. You find a problem, collect data, run experiments, see if your idea works, then scale it up to a frontier model. There’s no way to do all that in a few seconds. Some ideas take a whole new pretraining run just to test.

With a Heuristic AGI, in principle I could look at the code that handles the problem, fix the part that’s wrong, and run a regression test. Sometimes that whole iteration might take a few seconds. It could also support continual learning without catastrophic forgetting. I’d change just the behavior I wanted to fix and use tests to check that everything else still worked as before.

If I could formalize how a Heuristic AGI behaves, I could explain why it did something and check whether it followed the rules I gave it, which should make it easier to align.

Of course, we might stick with neural nets all the way. Start with a simple [Transformer](https://arxiv.org/abs/1706.03762) and keep doing architecture search. The architecture gets more complex and more efficient at extracting rules from data. Maybe the architecture itself eventually encodes so many rules that the thing works at random initialization, with no training at all. Haven’t we just built one enormous Heuristic AGI by hand?

Earlier, when I was trying to work out whether Heuristic AGI was feasible, I imagined a parallel universe with an unlimited supply of human intelligence. But if we actually train a neural net to the point of AGI, the number of copies I can put to work on research at the same time will pretty much depend on how much compute I have. With enough compute, I’d have a pretty good approximation of that parallel universe.

So why not have the first neural AGI build us a Heuristic AGI from scratch? If that works, we can use code to improve code from then on.

Neural networks are the best way to build AGI today because we don’t have AGI yet.

## Disclaimer

These are my personal views. They do not represent my employer’s position. This article is unrelated to any specific company project, product plan, or internal work.

## Acknowledgments

Many of the ideas here grew out of everyday conversations with [Siping Wang](https://github.com/wangsiping97). Thank you, Siping.

Thanks to [Tairan He](https://tairanhe.com/), [Chenyang Zhao](https://zhaochenyang20.github.io/Chayenne/), [Zhezheng Luo](https://www.linkedin.com/in/zhezheng-luo-707394231), [Jiashuo Liu](https://ljsthu.github.io/), and [Cheng Lu](https://luchengthu.github.io/) for the feedback.

## Citation

To cite this post in LaTeX, you can use the following BibTeX entry.

```bibtex
@misc{weng2026beating_neural_networks_with_code,
  title = {{Beating Neural Nets with Code}},
  author = {Weng, Jiayi},
  year = {2026},
  month = dec,
  howpublished = {\url{https://trinkle23897.github.io/beating-neural-nets/}},
  note = {Blog post}
}
```

## Appendix: Reproducing the Experiments

You can check the ImageNet and CIFAR-100 scores and replay all 6,144 Go test games on a laptop. The [repository](https://github.com/Trinkle23897/beating-neural-nets) includes the code, weights and experiment records.

Start with the data for [Atari](https://trinkle23897.github.io/beating-neural-nets/results/atari57.csv), [MuJoCo](https://trinkle23897.github.io/beating-neural-nets/results/mujoco11.csv), [four more vision tasks](https://trinkle23897.github.io/beating-neural-nets/four-cv-tasks/scores.csv), [CIFAR-100](https://trinkle23897.github.io/beating-neural-nets/cifar100/no-imports/results/predictions.csv.gz) and [Go](https://trinkle23897.github.io/beating-neural-nets/results/go.csv). Individual ImageNet predictions and Go game records are linked below.

### A.1 Prompts and skills

To have Astra write a new program, start a separate session for each letter. 6.3 Astra wrote the initial ImageNet classifier from scratch. Z won the first round and became the starting point for the second. U won the second round and scored 66.0% in the article.

| Experiment                     | Prompt                                                                                                                                                                                           | Skill                                                                                                                 | Other inputs                                                                                                                                                                                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ImageNet 6.2 Astra · 59.3%     | [From scratch](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.2/prompt.txt)                                                                                              | None                                                                                                                  | [task.md](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.2/task.md)                                                                                                                                                                         |
| ImageNet 6.3 Astra · Seed      | [From scratch](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/seed.md)                                                                                                 | [Original](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/original/explore-policy/SKILL.md) | [Full LBG](https://raw.githubusercontent.com/Trinkle23897/learning-beyond-gradients/01505855120ba5fe801fc0f701b42b7c4594ff81/learning-beyond-gradient.md)                                                                                                          |
| 6.3 Astra · Round 1            | [W, Z](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/base.md) / [X, Y](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/extended.md)          | [Original](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/original/explore-policy/SKILL.md) | [task.md](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/round-1/task.md) · [LBG excerpt](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/lbg.md)                                                                |
| 6.3 Astra · Round 2            | [S, T](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/base.md)                                                                                                         | [Original](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/original/explore-policy/SKILL.md) | [task.md](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/round-2/task.md) · [LBG excerpt](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/lbg.md)                                                                |
| 6.3 Astra · Round 2            | [R, U](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/revised.md)                                                                                                      | [Revised](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/revised/explore-policy/SKILL.md)   | [task.md](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/round-2/task.md) · [LBG excerpt](https://trinkle23897.github.io/beating-neural-nets/prompts/imagenet/6.3/lbg.md)                                                                |
| Pen spinning · Independent run | [Initial prompt](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/prompt.txt) · [Follow-up](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/followup.txt) | No task-specific skill                                                                                                | [Task](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/TASK.md) · [Simulator](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/arena.py) · [Setup](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-unitree) |
| 19×19 Go · Both versions       | [From scratch](https://trinkle23897.github.io/beating-neural-nets/prompts/go/prompt.txt)                                                                                                        | [skill.md](https://trinkle23897.github.io/beating-neural-nets/prompts/go/skill.md)                                   | [API.md](https://trinkle23897.github.io/beating-neural-nets/prompts/go/API.md)                                                                                                                                                                                     |

The Go prompt, all skills and the LBG readings are the original Chinese inputs. The longer ImageNet prompts and task files retain the search instructions, constraints and deliverables with machine and scheduling details removed. The Go API describes the public runner. See [ImageNet](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-imagenet) and [Go](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-go) for the setup. A new search can produce a different program. To verify the published scores, [check the recorded results](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-verify).

### A.2 Get the code and weights

The [repository](https://github.com/Trinkle23897/beating-neural-nets) uses [Git LFS](https://git-lfs.com/) for weights, prediction arrays and self-play training data. Install Git and Git LFS first. Access is required while the repository is private.

```sh
git lfs install
git clone https://github.com/Trinkle23897/beating-neural-nets.git
cd beating-neural-nets
git lfs pull
```

To check just the reported numbers, prefix the clone command with `GIT_LFS_SKIP_SMUDGE=1` and skip the last line. Run `git lfs pull` later when you need the models.

Run the commands below from the repository root. Use Linux, Bash and Python 3.12 with separate environments for each experiment. Supply your own datasets, game ROMs and third-party engines.

### A.3 Check the results on a laptop

The first two commands use only the Python standard library. The second checks the legality of the moves and independently scores completed games. Install NumPy and Matplotlib to redraw the plots.

```sh
python3 verify.py
python3 go/replay.py
python3 -m pip install numpy matplotlib
python3 figures/plot.py
```

The verifier recomputes [Atari 57](https://trinkle23897.github.io/beating-neural-nets/results/atari57.csv) means from the individual games, compares them with LBG and Agent57, and recomputes the [11 MuJoCo comparisons](https://trinkle23897.github.io/beating-neural-nets/results/mujoco11.csv) from [2,816 episodes](https://trinkle23897.github.io/beating-neural-nets/results/mujoco-episodes.csv). It checks the earlier CIFAR-100 KRR scripts against their sizes and checksums and tallies the predictions for each image. It also recomputes ImageNet accuracy and latency per image, reads the four CV tasks from their summary, and checks every point and denominator in the [Go results](https://trinkle23897.github.io/beating-neural-nets/results/go.csv). Pull the LFS files to verify all four CV tasks directly from the predictions. The plot script writes three figures to `runs/`.

### A.4 Atari and MuJoCo

[EnvPool](https://arxiv.org/abs/2206.10558) [1.4.0](https://pypi.org/project/envpool/1.4.0/) ships the [104 Atari policies](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/atari/heuristic.py) and [11 MuJoCo policies](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py) used here. Each policy can remember its own history and receives only the public observation and step count at runtime. LBG used [EnvPool 1.1.1](https://github.com/Trinkle23897/learning-beyond-gradients/blob/720eee2ea26ab72183c0f3614bd97439c0879b75/README.md?plain=1#L88).

#### Atari

```sh
python3 -m pip install envpool==1.4.0 numpy==2.2.6 gymnasium==1.2.3 ale-py==0.11.2 opencv-python-headless==4.12.0.88
python3 env/atari.py Breakout --noops 0
python3 env/atari.py DoubleDunk
python3 env/atari.py all57
```

The script loads the players from `envpool.atari.heuristic`. Gymnasium and ALE handle resets and scoring.

Breakout scores 864 with no wait. Double Dunk averages about 23.4 across 31 starts. The [Breakout clip](https://trinkle23897.github.io/beating-neural-nets/figures/breakout.mp4) comes from an 864-point game with [the same player](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/atari/_paddle.py#L169) and a default reset (seed 743563, one frame of FIRE).

For the table, the discrete controller waits 0 through 30 frames with no automatic FIRE and no sticky actions. It takes one action every four frames given four 84 × 84 grayscale frames. The 108,000-frame cap includes the opening wait. LBG reported the best score in the batch run. Agent57 scores come from the [paper supplement](https://proceedings.mlr.press/v119/badia20a/badia20a-supp.pdf#page=16). The opening and preprocessing protocols differ across sources.

The [57-game table](https://trinkle23897.github.io/beating-neural-nets/results/atari57.csv) uses the discrete joystick means in the NOOP openings column of [PR #462](https://github.com/sail-sg/envpool/pull/462#user-content-sota-scores). The script looks up the seed for each opening. There are 31 starts for each of 104 NoFrameskip and eight Raw players, [3,472 games in all](https://trinkle23897.github.io/beating-neural-nets/results/atari-openings.csv). See the [original episode returns](https://github.com/sail-sg/envpool/pull/462#issuecomment-8087040439) and [revisions used for scoring](https://github.com/sail-sg/envpool/pull/462#user-content-score-versions). Some openings were also used during tuning. Some policies drew on [walkthroughs or emulator internals](https://github.com/sail-sg/envpool/blob/v1.4.0/examples/heuristic/atari_sources.md) during development.

Run `python3 env/atari.py MontezumaRevenge` for the [grayscale player](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/atari/_pyramid.py#L34) (mean 389,348). Add `--raw` for a decision on every RGB frame (mean 413,929). In a [separate test with a 400,000-frame cap and 25% sticky actions](https://github.com/sail-sg/envpool/pull/462#user-content-montezuma-at-the-papers-time-limit), the grayscale player averaged 15,973.

The same Centipede policy averaged 91,188 originally and 94,979 on a rerun with NumPy 2.3.5. The [OpenBLAS kernel](https://github.com/sail-sg/envpool/pull/462#user-content-across-machines) can affect which way the player moves even on identical frames. The table uses the PR measurements.

With zero NOOPs, Seaquest scored 615,070 on Linux x86-64 and 569,800 on macOS arm64. At frame 9,544, one pixel on the edge of the submarine had a gray value of exactly 161.5 after resizing. OpenCV returned 161 on Linux and 162 on macOS. [Changing that one pixel for a single frame](https://github.com/sail-sg/envpool/pull/462#issuecomment-8088625760) reproduced both scores on the same Linux machine. The player scored 45,270 more points when it mistook an enemy submarine for its own.

#### MuJoCo

For the [11-task table](https://github.com/sail-sg/envpool/blob/v1.4.0/examples/heuristic/README.md#gymnasium-mujoco), use Linux x86-64, Python 3.12 and the MuJoCo 3.11.0 simulator bundled with EnvPool 1.4.0. Each task uses the v5 defaults and seeds 60,040,000 through 60,040,255, including failures.

```sh
python3 -m pip install envpool==1.4.0 numpy==2.2.6 gymnasium==1.2.3
export NPY_DISABLE_CPU_FEATURES=AVX512F
python3 env/mujoco_eval.py all11
```

| Policy                                                                                                            | Command                                                |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| [Ant-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L520)                    | `python3 env/mujoco_eval.py Ant-v5`                    |
| [HalfCheetah-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L683)            | `python3 env/mujoco_eval.py HalfCheetah-v5`            |
| [Hopper-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L465)                 | `python3 env/mujoco_eval.py Hopper-v5`                 |
| [Humanoid-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L39)                | `python3 env/mujoco_eval.py Humanoid-v5`               |
| [HumanoidStandup-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L332)        | `python3 env/mujoco_eval.py HumanoidStandup-v5`        |
| [InvertedDoublePendulum-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L143) | `python3 env/mujoco_eval.py InvertedDoublePendulum-v5` |
| [InvertedPendulum-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L131)       | `python3 env/mujoco_eval.py InvertedPendulum-v5`       |
| [Pusher-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L224)                 | `python3 env/mujoco_eval.py Pusher-v5`                 |
| [Reacher-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L158)                | `python3 env/mujoco_eval.py Reacher-v5`                |
| [Swimmer-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L193)                | `python3 env/mujoco_eval.py Swimmer-v5`                |
| [Walker2d-v5](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L807)               | `python3 env/mujoco_eval.py Walker2d-v5`               |

On the same machine, Ant averaged 6,546.49 by default and 6,572.79 with AVX-512 disabled in NumPy. With that setting, the return, step count and outcome matched the original records for all [2,816 episodes](https://trinkle23897.github.io/beating-neural-nets/results/mujoco-episodes.csv).

The NN column comes from [PR #461](https://github.com/sail-sg/envpool/pull/461). Add `--nn` to download the pinned [Minari checkpoints](https://trinkle23897.github.io/beating-neural-nets/results/mujoco11.csv) and rerun them on the same starts with deterministic actions. The HumanoidStandup network uses only the first 45 observation entries.

```sh
python3 -m pip install stable-baselines3 sb3-contrib huggingface-hub
NPY_DISABLE_CPU_FEATURES=AVX512F python3 env/mujoco_eval.py all11 --nn
```

The developers studied reference gaits and used [trajectory fitting, evolutionary search and policy gradients](https://github.com/sail-sg/envpool/blob/v1.4.0/examples/heuristic/README.md#gymnasium-mujoco) to tune the controllers. Some HumanoidStandup starts were used to select the controller. The [768 extra starts](https://github.com/sail-sg/envpool/pull/461) compare the old and new controllers. The gains over SAC on Pusher and Reacher were both within two paired standard errors.

A separate [five-start HalfCheetah experiment](https://trinkle23897.github.io/beating-neural-nets/results/halfcheetah.csv) compares the [original LBG controller](https://github.com/Trinkle23897/learning-beyond-gradients/blob/720eee2ea26ab72183c0f3614bd97439c0879b75/mujoco/halfcheetah/heuristic_halfcheetah_v5.py) with the one in `envpool.mujoco.gym.heuristic`. Both run in Gymnasium with seeds 100–104 and a 1,000-step limit.

```sh
python3 -m pip install envpool==1.4.0 numpy==2.2.6 'gymnasium[mujoco]==1.2.3' mujoco==3.6.0
python3 env/halfcheetah.py
```

The new controller averaged 14,921.29 on both macOS arm64 and Linux x86-64. The old controller without planning averaged 4,785.30 in the archived macOS run and 3,976.97 in the Linux replay. The 11,837 quoted in the article came from [LBG with online planning](https://trinkle23897.github.io/learning-beyond-gradients/#en-halfcheetah-staged-tree-mpc).

#### Pen spinning

How do I rerun the independent experiment with 6.3 Astra?

Use a fresh Python 3.12 environment on Linux with an NVIDIA GPU. From the repository root, install the [dependencies](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/requirements.txt) and run the [setup script](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/prepare.py) to put the task and the 16 mm pen simulator in a new directory.

```sh
git lfs pull -I unitree/scene.npz
python -m pip install -r prompts/unitree/requirements.txt
python prompts/unitree/prepare.py ../pen-run
```

Start a fresh session with access only to `pen-run` and send the [initial prompt](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/prompt.txt). The agent can try actions, inspect its own trajectories and design its own scoring function. Once it has a working version, send the [follow-up on speed and code size](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/followup.txt).

After the agent freezes its submission, evaluate `plan(eye)` from `freeze/nominal/policy.py` on 1,024 fresh drops using the [task rules](https://trinkle23897.github.io/beating-neural-nets/prompts/unitree/TASK.md). The CPU commands below run the programs from the video.

[The 365 bytes](https://trinkle23897.github.io/beating-neural-nets/unitree/365b.py) encode eight poses of 22 joints each. The pen’s height and orientation at release tell the hand where to start in the loop. It switches poses every 120 ms without looking again.

During iteration, the program scored its own attempts using the pen’s position, orientation and rotation in simulation. Unitree trained its network to follow a demonstration with the pen already in hand. In my test, the hand has to catch the pen first and can then spin it any way it likes. In the video, both controllers faced the same 1,024 drops. The 365-byte program passed 913 (89.2%). Unitree’s network with a reference selector passed 71 (6.9%).

On the same drops with a 17.6 mm pen in place of the 16 mm one, the original program passed 869 times (84.9%) and the [adjusted grip](https://trinkle23897.github.io/beating-neural-nets/unitree/365b-thick.py) passed 923 times (90.1%). The 1.3 seconds covered reading eight seconds of simulated motion with the original pen, computing new joint angles and writing the code. The hand got no practice drops with the thicker pen.

The [evaluator](https://trinkle23897.github.io/beating-neural-nets/unitree/eval.py) and both scenes are in the repository’s `unitree/` directory. Use a fresh Python 3.12 environment. The CPU evaluator defaults to a separate set of 128 drops, so expect some variation in the success rate.

```sh
git lfs pull -I unitree/scene.npz
python -m pip install numpy==2.2.6 mujoco==3.15.0
python unitree/eval.py
python unitree/eval.py --thick
python unitree/eval.py --thick unitree/365b-thick.py
```

The wrist stays fixed while the pen drops from a random height and angle. The hand must touch the pen, keep it off the floor for 60 seconds and make at least 10 effective turns. Reversals cancel and near-vertical spins barely count.

To try your own changes, copy `unitree/365b.py` to `unitree/mine.py`, edit it and run `python unitree/eval.py unitree/mine.py`. Both runs use seeds 845230–845357. Add `--view --trials 1` to watch one drop. Use `mjpython` for the viewer on macOS.

### A.5 ImageNet

What goes into a fresh ImageNet search?

Start with an empty workspace for each session. Send the [prompt for that run](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-prompts), put its companion files in the workspace root and save the skill as `explore-policy/SKILL.md`. Keep the full repository, other candidates and validation images outside the workspace.

- 6.2 received the prompt, `task.md` and development data, with an optional reader in `imagenet/6.2/training/dataio.py`. It received no LBG reading or search skill.
- The initial 6.3 run read all of `learning-beyond-gradient.md` and used a separate split of 1,265,167 fit and 16,000 dev images. The two rounds reused source code, refitted the starting program on a new split and used only the excerpt in `lbg.md`.
- Start four independent sessions per round. Each gets the same seed code in `seed/`. Round two also gets the winner of round one in `start/`. Prepare the starting model and dev predictions as described in that round’s `task.md`. Freeze all four submissions. Rank by dev Top-1 hits, breaking ties by Top-5 hits and then alphabetically. Release the extra 20,000 training images only after selection.

Use these commands for 6.2 or the two 6.3 rounds. Give each session access only to its own `data/` output. For the full refit, omit `--development` and choose a fresh output directory.

```sh
python3 imagenet/prepare.py 6.2 train run62/data --development
python3 imagenet/prepare.py 6.3 train run63/data --development
```

The archive omits the initial 6.3 split, some round-one helpers and intermediate caches. To start at Z, take `start/`, `seed/` and `starter.npz` from `imagenet/6.3/training/`. Put the development `data/` in a writable copy of `start/` and rebuild the caches in the order listed in the second `task.md`. The refit commands below work directly with the selected program.

Download the per-image labels, ranks and latencies for [6.2 Astra](https://trinkle23897.github.io/beating-neural-nets/imagenet/6.2/evaluation/valid.csv.gz) and [6.3 Astra](https://trinkle23897.github.io/beating-neural-nets/imagenet/6.3/evaluation/valid.csv.gz), the [class mapping](https://trinkle23897.github.io/beating-neural-nets/imagenet/6.3/evaluation/classes.csv) or the [TorchVision timings](https://trinkle23897.github.io/beating-neural-nets/results/torchvision.csv.gz).

Both full fits used all 1,281,167 training images and seed 0. During development, 1,245,167 images were used for fitting, 16,000 for selection and 20,000 reserved until the full fit. The 6.3 run started from an earlier implementation and selected one of four candidates in each of two rounds. The 6.2 release includes the fix for memory use. Development weights are under `training/choice/`. Use `model/` for the final results.

#### Inference and timing

Use CUDA-enabled PyTorch, Triton, NumPy and Pillow. Reference versions include Python 3.12, CUDA 13, PyTorch 2.11, NumPy 2.3.5 and Pillow 12. Install matching TorchVision for the neural baselines. Supply one photo or put the 50,000 original validation JPEGs under `val/`, preserving filenames and bytes.

```sh
python3 imagenet/evaluate.py 6.3 photo.jpg
python3 imagenet/evaluate.py 6.3 val --save predictions63.csv
python3 imagenet/evaluate.py 6.2 val --save predictions62.csv
python3 imagenet/evaluate.py alexnet val
python3 imagenet/evaluate.py resnet18 val
```

The zero-based class IDs follow sorted WNIDs in each model’s `evaluation/classes.csv`. The separate ImageNetV2 Matched Frequency predictions are excluded from the article’s 50,000-image validation scores. The 6.3 model gets 32,997 images right at Top-1 and 41,948 at Top-5.

Weight sizes count deployed parameter files in MiB, with 1,048,576 bytes per MiB. P95 was measured on H200 after warmup, one image at a time. The timer starts with decoded RGB on CPU and stops after the top five predictions return to CPU, including preprocessing and synchronization. Latency depends on the hardware and software stack. The article uses TorchVision’s V1 accuracy for AlexNet and ResNet-18 and measured latencies for both.

#### Refit from the training images

Arrange [ImageNet-1K](https://www.image-net.org/challenges/LSVRC/2012/) as `train/n01440764/n01440764_10026.JPEG` and so on. Choose one of the commands below and a new output directory. The fitting code uses two visible CUDA devices. Allow several hundred GB for image shards and intermediate features.

```sh
bash imagenet/refit.sh 6.3 train work63
bash imagenet/refit.sh 6.2 train work62
```

The packer checks every JPEG’s SHA-256 and writes 1,000 images per shard in the original order. The refit re-extracts features with the selected dictionaries, fits the classifier and quantizes it. It does not repeat model selection. Each recipe is in `training/freeze.md`. To evaluate new weights, run `python3 imagenet/evaluate.py 6.3 val --weights work63/submission` or substitute 6.2 and its output folder. Byte-level checks on some caches can fail across numerical libraries or hardware.

#### Beyond ImageNet

[All scores](https://trinkle23897.github.io/beating-neural-nets/four-cv-tasks/scores.csv) come from a separate 6.3 implementation written from scratch. Each task gets a new dictionary and classifier. Only NumPy is needed to check the archived predictions.

```sh
python3 -m pip install numpy
python3 four-cv-tasks/verify.py
```

Fashion-MNIST uses 10,000 test images. Omniglot uses 20 episodes of 20-way one-shot recognition. Both methods can use labels for the background alphabets. CamVid uses 171 frames from Seq05VD, a video unseen in training. NYU Depth V2 uses 654 test images, filled depth, the Eigen crop and the mean of per-image RMSE.

For training, place the archive files specified in `four-cv-tasks/sources.json` under `datasets/`. That file lists the URLs and checksums. Install PyTorch, NumPy and OpenCV. Choose the relevant lines below and use a fresh copy for each new run. Dense prediction can use hundreds of GB of scratch space. Predictions and training code are included. CNN checkpoints are not included.

```sh
export TASK_DATA="$PWD/datasets"
bash four-cv-tasks/train.sh fashion
bash four-cv-tasks/train.sh omni
bash four-cv-tasks/train.sh camvid
bash four-cv-tasks/train.sh nyu
```

### A.6 19×19 Go

How do I run 300 rounds and return just three win rates?

Give 6.2 Astra and 6.3 Astra separate sessions with the [same prompt and skill](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-prompts). Copy the three files from `prompts/go/` plus `api.h`, `board.h`, `main.cc`, `fit.cc` and `Makefile` from `go/`. Each author can inspect and train on its own self-play games only.

Run the evaluator separately with all three opponents installed as described below. For example, score the first 6.3 player at round 0. Supply the current player and optional state for rounds 1 through 300. Return only the three win rates printed by each command. Run `final` once the author has selected a version.

```sh
python3 go/feedback.py 6.3 0 candidate/player
python3 go/feedback.py 6.3 1 candidate/player --policy candidate/state.bin
python3 go/feedback.py 6.3 final selected/player --policy selected/state.bin
```

Each opponent plays 16 paired seeds per round, one game per color, for 32 games. Final evaluation uses 256 separate pairs for 512 games. The script reports rates only. The operator is responsible for isolating the workspaces and permissions.

Use C++17, Make and Python 3.12. Build the players, ask the selected 6.3 player for a GTP move and generate a self-play game. The short self-play example caps search at 64 visits for a quick test.

```sh
make -C go -j4
printf 'genmove B\nstats\nquit\n' | go/6.3/selected/player --policy go/6.3/selected/policy.bin --seed 789692860 --visits 3072
go/6.3/selected/player --policy go/6.3/selected/policy.bin --selfplay 1 --seed 17 --visits 64 > game.txt
```

`start/` is the initial player and `selected/` is the chosen player. The 6.2 selection is iteration 127. The 6.3 selection is the version at iteration 300, first seen at 227. The held-out row labeled 300 marks the end of selection. Each `lineage.csv` identifies code and weights by SHA-256. The source revisions are in `revisions.tar.xz`. Ready-to-play configurations cover the initial and selected players.

#### Play against the external engines

| Game records | Initial                                                                               | Selected                                                                                  |
| ------------ | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 6.2 Astra    | [1,536 games](https://trinkle23897.github.io/beating-neural-nets/go/6.2/cold.csv.gz) | [1,536 games](https://trinkle23897.github.io/beating-neural-nets/go/6.2/endpoint.csv.gz) |
| 6.3 Astra    | [1,536 games](https://trinkle23897.github.io/beating-neural-nets/go/6.3/cold.csv.gz) | [1,536 games](https://trinkle23897.github.io/beating-neural-nets/go/6.3/endpoint.csv.gz) |

Each development round used 32 games against each opponent. The coding agent received only the three win rates. On the win-rate chart, faint lines show individual rounds. The heavier lines average up to ten recent rounds, with the initial player plotted separately. Diamonds show 512 new games. [6.3 Astra playing directly](https://trinkle23897.github.io/beating-neural-nets/results/go-direct.csv) won 6/32 against Pachi, 6/32 against GNU Go and 0/32 against KataGo. Only aggregate counts are available for direct play.

Install the desired engine on PATH. Use [Pachi](https://pachi.or.cz/) 12.90 without DCNN and with its data files, [GNU Go](https://www.gnu.org/software/gnugo/) 3.8, or [KataGo](https://github.com/lightvector/KataGo) 1.18.1 with [S65M](https://media.katagotraining.org/uploaded/networks/models/kata1/kata1-b6c96-s65341184-d9428755.txt.gz) and `go/kata.cfg`. Reference hashes are in `go/opponents.sha256`. Each pair swaps colors.

```sh
python3 go/match.py 6.3 selected pachi
python3 go/match.py 6.2 start gnu
python3 go/match.py 6.3 selected kata --network kata1-b6c96-s65341184-d9428755.txt.gz
python3 go/match.py 6.3 selected pachi --pairs 256 > matches.jsonl
```

The board is 19×19 with 7.5 komi, area scoring, positional superko and no suicide. Two consecutive passes end a game, with a limit of 1,536 plies. Each player has at most 3,072 visits per move against Pachi 500, GNU Go level 10 or KataGo at one visit. Each matchup uses 256 seeds, once per color. Unfinished games and disagreements about the winner stay in the denominator and count as zero wins. Engine builds and floating-point differences can change fresh games.

#### Estimating Elo

[Curve data and test results](https://trinkle23897.github.io/beating-neural-nets/results/go-elo.csv) · [Leela Zero calibration and test games](https://trinkle23897.github.io/beating-neural-nets/go/leela.csv.gz) · [Rating script](https://trinkle23897.github.io/beating-neural-nets/go/elo.py)

I used two Leela Zero 0.17 networks from Go AI Ratings as references, [#43](https://github.com/breakwa11/GoAIRatings/blob/5ad7e97cb08229633224742afc3f953e1756ff8f/cross/LZ17%20043%200.1k.md) (1,418) and [#57](https://github.com/breakwa11/GoAIRatings/blob/5ad7e97cb08229633224742afc3f953e1756ff8f/cross/LZ17%20057%200.1k.md) (1,837). Pachi and GNU Go played 256 games each against each reference, and KataGo played 64 against each. Their estimated ratings were 1,216 for Pachi 500, 1,163 for GNU Go 10 and 1,612 for KataGo S65M. The GNU Go calibration also required capturing dead stones and disabled resignation, but omitted the final test’s `--play-out-aftermath`. All 14 unfinished games stayed in the denominator.

A player rated R is expected to win a fraction `1 / (1 + 10^((A − R) / 400))` against an opponent rated A. For multiple opponents, find the R that makes the average of those probabilities match the observed win rate. These are performance ratings against a particular set of opponents. Changing the opponents can change the estimate.

Each point pools wins and games over the last ten iterations, using fewer at the start and keeping iteration 0 separate. A sweep in either direction has no finite estimate and leaves a gap. The separate final test uses 1,536 games across the three opponents. Direct play by 6.3 Astra uses just 96.

```sh
mkdir -p runs
python3 go/elo.py > runs/go-elo.csv
diff -u results/go-elo.csv runs/go-elo.csv
```

After selection, each program played 64 games against each Leela Zero network. The last column uses only those 128 games.

| Selected player | Leela Zero #43 | Leela Zero #57 | Combined Elo |
| --------------- | -------------- | -------------- | ------------ |
| 6.3 Astra       | 21/64          | 10/64          | 1,364        |
| 6.2 Astra       | 2/64           | 3/64           | 972          |

Install `leelaz` from [Leela Zero 0.17](https://github.com/leela-zero/leela-zero/releases/tag/v0.17) and save the weights as [L43.gz](https://zero.sjeng.org/networks/7fcf3c160712c9b83837688171d623a269b0485702a04d821afb5ed31ac09a98.gz) and [L57.gz](https://zero.sjeng.org/networks/c83e1b6e0ffbf8e684f2d8f6261853f14c553b29ee0e70ff6c34e87d28009c43.gz). Use 100 playouts per move, one CPU thread and default resignation for Leela Zero. The programs share the same seeds and switch colors. Substitute `6.2` for `6.3` to test the other program.

```sh
python3 go/match.py 6.3 selected lz43 --network L43.gz --pairs 32
python3 go/match.py 6.3 selected lz57 --network L57.gz --pairs 32
```

#### Repeat the last fitted update

Install xz and compile the Go code first. These commands refit from 4,290 and 13,312 self-play games respectively and compare the output bytes with the selected weights. Use a 64-bit little-endian system, preferably Linux x86-64 and GCC.

```sh
bash go/refit.sh 6.3 policy63.bin
bash go/refit.sh 6.2 policy62.bin
```

Each refit starts from the weights immediately before that update. It does not repeat the coding and selection decisions across all 300 rounds. To check the win rates alone, run `python3 go/replay.py`.

### A.7 CIFAR-100

Validation holds out the last 50 training images per class. For the official test, each classifier fits on all 50,000 training images and scores 10,000 test images. I used the validation split for tuning. The earlier [KRR experiment](https://github.com/Trinkle23897/beating-neural-nets/tree/main/cifar100#a-760-byte-training-recipe) used the same test set.

Byte counts in the [table](https://trinkle23897.github.io/beating-neural-nets/#en-cifar100) include all files used for inference, excluding the OS and runtime. The 79.93 MB version stores the training images. With 45,000 training images it takes 71.92 MB. It computes pairwise image similarities at runtime and used 41.2 GiB of RAM at peak on the full test.

Run `cifar100/no-imports/run check` from the repository root to recount every HL score and byte total from the records. To rerun the 1.62 MB row, I used Linux with Intel AMX, GCC 13.3 and binutils 2.42. Unpack the [CIFAR-100 Python archive](https://www.cs.toronto.edu/~kriz/cifar.html) and run the following from the repository root.

```sh
run=$PWD/cifar100/no-imports/run
cd "$(mktemp -d)"
"$run" data test /path/to/cifar-100-python
"$run" check rules
```

Expect 1,624,148 bytes and 7,207 correct predictions. Add `--fit` to train from scratch.

[Source, requirements and other versions](https://github.com/Trinkle23897/beating-neural-nets/tree/main/cifar100/no-imports) · [Per-image predictions](https://trinkle23897.github.io/beating-neural-nets/cifar100/no-imports/results/predictions.csv.gz) · [File sizes and checksums](https://trinkle23897.github.io/beating-neural-nets/cifar100/no-imports/results/payloads.tsv)

The neural network sizes in the chart estimate FP32 weights alone, using the parameter counts for the 100-class versions of [ResNet-20](https://github.com/HobbitLong/RepDistiller/blob/master/models/resnet.py), [ResNet-164](https://arxiv.org/pdf/1603.05027#page=14), [Wide ResNet](https://github.com/szagoruyko/wide-residual-networks/blob/master/models/wide-resnet.lua) and the [SAM models](https://github.com/google-research/sam/tree/main/sam_jax/models). The two Wide ResNets differ slightly in size because the original uses 1×1 projections on shortcuts that change width and the SAM implementation uses zero padding.

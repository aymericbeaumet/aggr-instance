---
title: I spent 4 days trying to fake a human mouse
link: https://sylvestre.dev/blog/human-mouse-movement
source: hnrss-org
published: 2026-12-24T10:27:21Z
updated: 2026-12-24T10:27:21Z
first_seen: 2026-12-27T16:55:22.668496887Z
authors:
- kugurerdem
content: extracted
html: 2026-12-24-i-spent-4-days-trying-to-fake-a-human-mouse.html
remote_preview:
  url: https://sylvestre.dev/og.png
---

I'm currently working on automating a site. Nothing too complicated: open a page, go to a button, click. Except the site managed to block me.

So I did a small test:

- I open the browser with my code, and I click on the button myself: it works
- I open the browser with my code, and my code clicks on the button: blocked

Same browser, same page, same button. The only thing that changes is who is clicking. So the issue was probably around the mouse, no?

I wanted to know for sure. I spent 4 days on it :)

I started with the shape of the movement, then the speed, then I read the code of a library that does it better than me, and I ended up digging into what the browser really sends to the page. And that's where it gets interesting.

I'll go through everything in order, with the code and some diagrams. You don't need to know anything about bots to follow. And if you want to try it, do it on a page of your own.

Let's go.

## 1\. What a page actually sees

* * *

Before faking a mouse, I need to know what the site sees. It doesn't see my hand, and it doesn't see the cursor move like in a video either. It just receives events.

Every time the mouse moves, the browser sends a `mousemove` to the page with the position. To record everything, this is enough:

```
const points = [];

addEventListener("mousemove", (e) => {
  points.push({ t: e.timeStamp, x: e.clientX, y: e.clientY });
});
```

Here is a piece of what it gives with a real human movement:

```
  t (ms)     x     y
      97   397   256
     113   470   277
     129   560   307
     146   655   351
     163   743   400
```

That's all. A time, an x, a y. On a 60 Hz screen we get about 60 lines per second, so a 600 ms movement is a bit less than 40 lines.

If we put these lines on a graph, we get the full movement back:

![A human movement, with the time written next to some of the points](https://sylvestre.dev/uploads/2026/12/c9a9343d61bb98b6.png)

It doesn't look like much, but we can already get two things from it.

The first one is the shape: where the mouse went.

The second one is the speed. Between the line at 113 ms and the one at 129 ms, the mouse did 95 pixels in 16 ms, so it was going at almost 6,000 pixels per second. At the end of the movement, it does 1 pixel in the same time. The site doesn't need us to give the speed, it can calculate it alone.

At first I only thought about the shape. Big mistake.

## 2\. The straight line

* * *

I start with the simplest thing: I use Playwright and call `page.mouse.move(x, y)`.

Result: the mouse teleports. The page receives a single event, directly on the button. For a site, that's a bit suspicious…

Playwright has an option for this, `steps`. With `steps=25`, it sends 25 points between the start and the end. In Python, it's the same as doing this:

```
import math
import random


def straight(a, b, ms=700, hz=60):
    n = round(ms * hz / 1000)
    return [(i * ms / n, a[0] + (b[0] - a[0]) * i / n, a[1] + (b[1] - a[1]) * i / n)
            for i in range(n + 1)]
```

It's better, we finally have a movement. But look:

![A simple move, a move with 25 steps, and the gap between two events compared to a human](https://sylvestre.dev/uploads/2026/12/bb322b629cf35c8f.png)

There are two problems.

First, it's a perfectly straight line. When we move a mouse, the hand turns around the wrist and the elbow, so we always make a small arc.

Then there is the graph on the right. It shows how many pixels there are between two events. With `steps`, it's always exactly 38 pixels, from start to end. For the human, it goes up to more than 100, then drops to almost zero.

Any site that checks a minimum can see this with three lines of code.

## 3\. The Bézier curve

* * *

When you search "human mouse movement" on the internet, you quickly find Bézier curves. The idea is quite simple.

We keep the start point and the end point, and we add two control points. The curve doesn't go through these points, but it is attracted by them. So if I put both on the same side, my straight line becomes an arc.

By picking the side and the strength at random, we get a different curve each time:

```
def bezier_point(a, c1, c2, b, u):
    v = 1 - u
    return tuple(v**3 * a[k] + 3 * v**2 * u * c1[k] + 3 * v * u**2 * c2[k] + u**3 * b[k]
                 for k in (0, 1))


def bezier(a, b, ms=700, hz=60, bend=0.2, ease=lambda u: u, rng=random):
    """Cubic Bezier with both control points pushed to the same random side."""
    dx, dy = b[0] - a[0], b[1] - a[1]
    side = rng.choice((-1, 1))
    k1, k2 = (side * rng.uniform(0.3, 1) * bend for _ in range(2))
    c1 = (a[0] + dx * 0.3 - dy * k1, a[1] + dy * 0.3 + dx * k1)
    c2 = (a[0] + dx * 0.7 - dy * k2, a[1] + dy * 0.7 + dx * k2)
    n = round(ms * hz / 1000)
    return [(i * ms / n, *bezier_point(a, c1, c2, b, ease(i / n))) for i in range(n + 1)]
```

And here is the result, next to a real movement:

![A straight line, a Bézier curve and a recorded human movement](https://sylvestre.dev/uploads/2026/12/d3a820f4c4c8913b.png)

Honestly, for the shape, it's not bad at all! If you only showed me the line, I'm not sure I would see the difference.

But look at the points. On the Bézier curve, they all have the same spacing. On the real movement, they are far apart in the middle and very close at the end, because the person slows down to aim at the button.

I had fixed the shape, but I still had the same speed problem.

## 4\. The speed

* * *

To understand it better, I draw the speed instead of the path:

![The speed over time for three movements](https://sylvestre.dev/uploads/2026/12/f40830b34836c437.png)

On the left, my Bézier curve. It goes at the same speed all the time. It starts at once, it stops at once. Nobody moves like that.

On the right, a human. We accelerate hard, we brake, and there is a second small bump at the end. I'll come back to it just after.

### Accelerating and braking

After some searching, I find [a paper from 1985](https://pmc.ncbi.nlm.nih.gov/articles/PMC6565116) by Flash and Hogan. They studied how we move our arm, and their conclusion is that our body looks for the smoothest movement possible, without jerks. That's why the model is called "minimum jerk".

The formula is one line:

```
def min_jerk(u):
    """Smooth 0 -> 1 progress: zero speed and zero acceleration at both ends."""
    u = min(max(u, 0), 1)
    return 10 * u**3 - 15 * u**4 + 6 * u**5
```

We give it the time, between 0 and 1, and it gives where we are on the path, also between 0 and 1. At 10% of the time, we only did 1% of the path. At half of the time, we are at half of the path. It's the graph in the middle.

It's already a lot better. But for the human, the peak comes earlier: we start fast, and we spend the rest of the time braking.

### How long does a movement take?

One question left: do I use 300 ms? 700 ms? 1 second?

It depends on the distance and the size of the target. A small button on the other side of the screen takes longer than a big button right next to you. There is a law for this, Fitts's law, with [a version adapted by MacKenzie](https://www.yorku.ca/mack/hci1992.html):

```
time = a + b × log2(distance / width + 1)
```

We need to find `a` and `b`. I used 2,350 recorded human movements (I'll tell you below where they come from) and I get 309 and 112 ms.

Be careful, it's approximate. I didn't have the size of the buttons in the data, so I assumed 40 pixels. And more importantly, the distance only explains a small part of the time: for the same path, some people go fast and others take their time. So I add some randomness:

```
def duration_ms(distance, width=40, rng=random):
    """Fitts's law plus human variability."""
    return (309 + 112 * math.log2(distance / width + 1)) * rng.lognormvariate(0, 0.25)
```

## 5\. Putting everything together

* * *

Back to the small bump from earlier. In fact, when we aim at a button, we rarely do a single movement. We do two:

- A first fast movement, that lands more or less in the right place
- A second one, slower, to correct

And the second one starts before the first one is finished. It's the one making the small bump.

So I write a function that adds the two together. I also add a small arc, a bit of noise (the faster we go, the less precise we are), and I round everything to the pixel, because a mouse doesn't send half pixels:

```
def human(a, b, width=40, hz=60, rng=random):
    """A fast first move that misses a little, a slower correction, and some noise."""
    dx, dy = b[0] - a[0], b[1] - a[1]
    dist = math.hypot(dx, dy)
    if dist == 0:
        return [(0, *a)]
    ux, uy = dx / dist, dy / dist            # along the path
    nx, ny = -uy, ux                         # across the path
    total = duration_ms(dist, width, rng)

    # 1. The first move aims near the target and lands short, or slightly past it.
    along = dist * rng.gauss(0.95, 0.04)
    across = dist * rng.gauss(0, 0.03)
    first_ms = total * rng.uniform(0.5, 0.7)
    # 2. The correction starts before the first move is over.
    fix_start = first_ms * rng.uniform(0.7, 0.95)
    fix_ms = total - fix_start
    # 3. The wrist and forearm turn around a joint, so the path bows to one side.
    bow = dist * rng.gauss(0, 0.05)

    points, t, noise, last = [], 0.0, 0.0, None
    while True:
        p1 = min_jerk(t / first_ms)
        p2 = min_jerk((t - fix_start) / fix_ms)
        s = along * p1 + (dist - along) * p2
        lateral = across * p1 - across * p2 + bow * math.sin(math.pi * p1)
        # 4. Noise that drifts, grows with speed, and fades out near the target.
        speed = 0 if last is None else math.hypot(s - last[0], lateral - last[1])
        noise = 0.8 * noise + rng.gauss(0, 0.02) * speed
        last = (s, lateral)
        w = lateral + noise * (1 - p2)
        x, y = round(a[0] + ux * s + nx * w), round(a[1] + uy * s + ny * w)
        # 5. A mouse that has not moved by a full pixel sends nothing.
        if not points or (x, y) != points[-1][1:]:
            points.append((t, x, y))
        if t >= total:
            return points
        t = min(total, t + 1000 / hz + rng.gauss(0, 0.6))
```

I run it three times in a row, and boom:

![Three generated movements and their speed](https://sylvestre.dev/uploads/2026/12/25bf2f15bfded8ad.png)

We do have the big bump and then the small one, on all three. And I didn't draw them, they appear on their own when we add the two movements. I was quite happy :)

### Is it really good?

"It looks human" is not really a proof. So I compare each method with my 2,350 real movements, with the same starts and the same ends.

The first number is the middle value (the median). In brackets, it's the range where 80% of the movements are.

|                       | Straightness        | Speed peak at  | Max / average speed | Number of bumps |
| --------------------- | ------------------- | -------------- | ------------------- | --------------- |
| Straight line         | 1.00                | none           | 1.0                 | 0               |
| Bézier                | 0.97 (0.96 to 0.99) | none           | 1.0                 | 0               |
| Bézier + minimum jerk | 0.97 (0.96 to 0.99) | 50%            | 1.9 (1.9 to 2.0)    | 1               |
| `human()`             | 0.99 (0.96 to 1.00) | 32% (28 to 36) | 2.8 (2.5 to 3.2)    | 1 (1 to 3)      |
| cursory               | 0.97 (0.90 to 0.99) | 26% (9 to 47)  | 4.0 (2.8 to 6.2)    | 3 (1 to 5)      |
| Real humans           | 0.93 (0.68 to 0.99) | 28% (11 to 48) | 4.2 (2.9 to 6.5)    | 3 (1 to 6)      |

(Straightness is the distance in a straight line divided by the distance travelled. 1.00 means perfectly straight. For cursory, I talk about it just after.)

My speed peak is more or less at the right time, that's cool. But look at the brackets: mine is 28 to 36, humans are 11 to 48.

Real people hesitate, go past the button, take detours, stop in the middle. My function always does more or less the same thing. On one movement, it's fine. On a hundred, it starts to show.

## 6\. The cursory method

* * *

I tell myself that someone must have done better already. And yes: [cursory](https://github.com/Vinyzu/cursory), a Python library by Vinyzu.

```
from cursory import generate_trajectory

points, timings = generate_trajectory((250, 650), (1050, 250))
```

I expected to find formulas more complicated than mine. Reading the code, I discover that it's not that at all: there is almost no formula. The library contains 2,356 movements recorded on real people, and it reuses them.

That's where my comparison data comes from.

Here is how it works:

1. It looks for recordings with more or less the same direction and length, and takes a random one among the best
2. It rotates it and changes its size so that it starts and ends in the right place
3. It bends it a little, to never give exactly the same one twice
4. It recalculates the points with the rhythm of the recording

![The steps of cursory](https://sylvestre.dev/uploads/2026/12/0a033ac14ed624bf.png)

It's pretty smart. No need to invent the hesitations and the corrections, they are already in the recordings.

Here are 14 movements from each method, between the same two points:

![Fourteen movements from human(), from cursory and from real humans](https://sylvestre.dev/uploads/2026/12/065ea67c452f17fe.png)

cursory is clearly closer to humans than my function. Okay, let's be honest: I'm comparing it to its own recordings, so it has a small advantage.

### Can we detect it?

The README says that detecting it would need an unrealistic amount of compute power. Of course, I wanted to check.

The recordings are public, anyone can download them. My idea: I put them all in the same format (same start, same end), I generate 2,000 movements with cursory, and for each one I look for the recording that looks the most like it.

![A cursory movement next to its original recording](https://sylvestre.dev/uploads/2026/12/bd18825153dbe509.png)

Result: in 61% of cases, I find exactly the original recording, out of 2,356. And in 80% of cases, it's in the first 5. All of this in about ten seconds on my laptop. So much for unrealistic :)

But careful, here I already knew that the movements came from cursory. If I have to guess, it's harder. If I accept being wrong on 5% of the real recordings, I catch 31% of the cursory movements. If I only accept 1% of errors, I catch 15%.

On a single movement, that's low. But in a session, a user does dozens of movements.

It's still a very good library, and by far better than my function. You just need to know that it only does the movement: clicks, scroll and pauses are up to you.

## 7\. Playing the movement

* * *

Now I have a list of points with their time. I just have to send them to the browser. Easy?

My first idea was the most obvious one: send a point, wait 16 ms, send the next one. Except `page.mouse.move` also takes time to run. In my tests, it's about 14 ms per call when you chain them. With 40 points, that's more than half a second too much, so a 700 ms movement takes almost 1,300. All the work on the speed, in the bin.

The solution is to not wait for a fixed time. We save the start time, and for each point we calculate when it has to leave:

```
import time


def play(page, path):
    start = time.perf_counter()
    for t, x, y in path:
        wait = start + t / 1000 - time.perf_counter()
        if wait > 0:
            time.sleep(wait)
        page.mouse.move(x, y)
```

This way, if one call is a bit slow, the next one waits less, and the delay doesn't add up.

So I have a nice curve, with a nice speed, played at the right rhythm. Normally, now we're good.

## 8\. Still blocked

* * *

After all that, I was still getting blocked. No idea why.

And that's the most annoying part: a site never tells you "your speed is weird" or "your click is fake". It blocks you, and that's it. I changed my curve again, I changed the noise… nothing.

So I kept digging deeper. What if the problem didn't come from the movement at all?

Until now, I was only looking at `t`, `x` and `y`. But an event contains a lot more than that, and the browser sends a lot more than `mousemove`. So I change my method: I make an empty page that records everything, and I look at what Playwright sends when it clicks on a button.

```
  t (ms)   event           x     y   pressure
     0.0   pointermove   140   525   0
     0.1   pointerdown   140   525   0.5
     0.1   mousedown     140   525
     0.1   pointerup     140   525   0
     0.1   mouseup       140   525
     0.1   click         140   525
```

Look at the column on the left. The button is pressed and released at the same time. And the point (140, 525) is the centre of the button, to the pixel.

I had spent days on the curve, while all of this was visible right next to it. From there, I stopped looking at the movement and started looking at the browser.

## 9\. The jump into the iframe

* * *

First thing: iframes.

An iframe is a page inside a page. A lot of sensitive things live in one, like captchas or payment forms. And there is an important detail: when the mouse is over the iframe, the iframe receives the events. The main page doesn't receive anything anymore.

For a human, the two follow each other. The mouse moves on the page, reaches the edge of the iframe, disappears from the page and appears in the iframe, at the same edge.

Here is what happens with Playwright:

![Events received by the page and by the iframe, with and without steps](https://sylvestre.dev/uploads/2026/12/83dd15fad7dcb53d.png)

On the left, with a simple `move`, the mouse was at the top of the page and suddenly appears in the middle of the iframe. The page saw nothing. On the right, with steps, we can see the mouse crossing.

If the site controls both sides (it's the case for a captcha, which has a script in the page and another one in the iframe), it can compare. In the iframe, we send the first point received:

```
// Inside the iframe: report where the pointer first shows up.
addEventListener("pointermove", (e) => {
  parent.postMessage({ x: e.clientX, y: e.clientY }, "*"); // use your real origin
}, { once: true });
```

And in the page, we check if it matches the last known position:

```
// In the main page: compare that point with the last position seen outside.
const frame = document.querySelector("iframe");
let last = null;
addEventListener("pointermove", (e) => { last = { x: e.clientX, y: e.clientY }; });

addEventListener("message", (msg) => {
  if (msg.source !== frame.contentWindow) return;
  const box = frame.getBoundingClientRect();
  const x = box.left + msg.data.x, y = box.top + msg.data.y;
  const jump = last ? Math.hypot(x - last.x, y - last.y) : Infinity;
  const depth = Math.min(msg.data.x, msg.data.y, box.width - msg.data.x, box.height - msg.data.y);
  console.log({ jump, depth }); // big jump + deep inside = the pointer teleported
});
```

On my test page, with a simple `move`, the mouse jumps 541 pixels and lands 40 pixels away from the edge. With 40 steps, it jumps 14 pixels and lands 2.5 pixels away from the edge.

A human moving very fast can also make a big jump. So you have to look at the speed just before, to not block anyone by mistake.

### A bug in Chrome

While searching about iframes, I discover another problem, and this time it comes from Chrome.

Each event has two positions: `clientX/Y`, the position in the page (or in the iframe), and `screenX/Y`, the position on the screen. Playwright and the other tools control Chrome with a protocol called CDP. And for years, when a click went through CDP, Chrome simply copied the first position into the second one.

In an iframe that is 80 pixels high, this gives a `screenY` that is always smaller than 80. For a real click, it would be more like several hundred, since there is the top of the browser and the rest of the page above it. According to [webscraper.io](https://webscraper.io/blog/google-patches-100-precise-cloudflare-turnstile-bot-check), Cloudflare was using it to detect bots with Turnstile.

It was [fixed](https://chromium-review.googlesource.com/c/chromium/src/+/6917162) in September 2025, so from Chrome 142. I tested on Chrome 145 and 159: the positions are correct. If you use an older version, the bug is still there.

## 10\. The pressure of the click

* * *

I was almost sure I had seen something about click pressure in Playwright. So I go check, and it was true!

Events have a `pressure` field. It's made for pens and touch screens, to know if we press hard. A mouse can't measure that, so [the W3C specification](https://www.w3.org/TR/pointerevents3/) sets a value: 0.5 when a button is pressed, 0 otherwise.

On the CDP side, there is a `force` parameter to fill this field. And by default, it's 0. So if the tool forgets to fill it, we get a pressed button with a pressure of 0. A real mouse never does that.

| How we click                        | `pressure` on `pointerdown` |
| ----------------------------------- | --------------------------- |
| Real mouse (from the specification) | 0.5                         |
| CDP directly, without `force`       | 0                           |
| Playwright before 1.53              | 0                           |
| Playwright from 1.53                | 0.5                         |
| Puppeteer 25.2                      | 0                           |

Playwright [fixed it](https://github.com/microsoft/playwright/commit/570a8aafe8360b6b9eb5648f3d7788d95f3c1680) in May 2025. I measured CDP and the recent Playwright on Chrome 159. For the old Playwright and for Puppeteer, I read the code: Puppeteer still doesn't send `force` for the mouse.

### The rest of the click

The pressure is fixed, but we saw in part 8 that two problems are left:

- The button is pressed for 0 to 0.3 ms. With a real finger, it's several tens of milliseconds
- `locator.click()` always clicks right in the centre

On the site's side, it's very easy to check:

```
const button = document.querySelector("#target");
let pressedAt = 0;

button.addEventListener("pointerdown", (e) => {
  pressedAt = e.timeStamp;
  const box = button.getBoundingClientRect();
  const dx = e.clientX - (box.left + box.width / 2);
  const dy = e.clientY - (box.top + box.height / 2);
  console.log("pressure", e.pressure);                          // a mouse gives 0.5
  console.log("offset", Math.hypot(dx, dy).toFixed(1) + " px"); // 0 = exact centre
});
button.addEventListener("pointerup", (e) => {
  console.log("hold", (e.timeStamp - pressedAt).toFixed(1) + " ms");
});
```

And if you click directly in JavaScript with `element.click()`, it's even worse: `isTrusted` is `false`, the position is (0, 0), and there isn't even a `pointerdown` before.

## 11\. The mouse is faster than the screen

* * *

This one is my favourite. You can have a perfect curve, it doesn't change anything.

A gaming mouse sends its position 500 or 1,000 times per second. My screen displays 144 images per second. So the mouse is faster than the screen, and telling the page 1,000 times per second would be useless.

So Chrome [groups the positions](https://developer.chrome.com/blog/aligning-input-events) since version 60. It waits for the next image, and sends a single `pointermove` with everything inside. And we can get the grouped positions back with `getCoalescedEvents()`.

![Several positions grouped in one pointermove, against a single one with Playwright](https://sylvestre.dev/uploads/2026/12/d9bef5998c007608.png)

With my mouse on my 144 Hz screen, I get 3.86 positions per `pointermove` on average.

With Playwright, I send 101 movements and I receive 101 `pointermove`, with a single position in each. Same with `steps`. Always 1, never more.

Why? Because of what we saw in part 7. Playwright sends a point, waits for the browser's answer, then sends the next one. There are never two points in the same image, so nothing to group.

And a site can see it. It calculates the frequency of the mouse on one side, the frequency of the events on the other, and compares:

```
const median = (list) => [...list].sort((a, b) => a - b)[list.length >> 1];

const frames = [];    // time between two pointermove events
const samples = [];   // time between two mouse reports
let merged = 0, events = 0, lastEvent = 0, lastSample = 0;

addEventListener("pointermove", (e) => {
  const list = e.getCoalescedEvents();   // needs https or localhost
  events += 1;
  merged += list.length;
  for (const s of list) {
    const gap = s.timeStamp - lastSample;
    if (gap > 0 && gap < 50) samples.push(gap);   // longer gap = the mouse stopped
    lastSample = s.timeStamp;
  }
  const gap = e.timeStamp - lastEvent;
  if (gap > 0 && gap < 50) frames.push(gap);
  lastEvent = e.timeStamp;
});

const report = () => ({
  samplesPerEvent: merged / events,
  mouseHz: 1000 / median(samples),
  eventHz: 1000 / median(frames),
});
```

On a real PC, the two are often different, and the mouse is close to a known value (125, 250, 500 or 1,000 Hz). With Playwright, the two are the same. My "mouse" runs exactly at the speed of the screen, what a coincidence…

### Half pixels

One last detail on these events. Playwright accepts positions like 87.02, and a curve generator gives them all the time.

In that case, the page receives a `pointermove` at 87.02 and a `mousemove` at 87, for the same movement. A real mouse, on a screen without zoom, gives whole pixels everywhere. That's why I round everything in `human()`.

## 12\. Try it with your mouse

* * *

I made a [small page](https://onecompiler.com/html/45cyt92gz) that shows all of this live. Open it, move your mouse in the preview on the right for a few seconds, click the button and look at your values.

Then do the same thing with Playwright. Here is what I get with headless Chrome:

| Playwright                             | Value  |
| -------------------------------------- | ------ |
| Positions per `pointermove`            | 1.00   |
| Mouse frequency                        | 60 Hz  |
| `pointermove` frequency                | 60 Hz  |
| Pressure                               | 0.5    |
| Button pressed for                     | 0.0 ms |
| Distance from the centre of the button | 0.0 px |

And for this test, I used `human()`, with its nice curve, its noise and its correction. The page didn't even need to look at the movement.

## 13\. Conclusion

* * *

So, did it work? Yes! Once the browser side was fixed, I wasn't getting blocked anymore :)

At first, I just wanted a mouse that moves more or less normally. 4 days later, I am writing this.

My mistake was spending almost all my time on the curve because it's the part we can see. The site looks at everything else too. A perfect curve with a 0 ms click is still a bot. The proof: it's not a better curve that got me unblocked.

Thank you for reading this far, and have a good day 👋

Sylvestre

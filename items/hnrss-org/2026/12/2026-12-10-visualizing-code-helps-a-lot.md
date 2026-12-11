---
title: Visualizing code helps a lot
link: https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot
source: hnrss-org
published: 2026-12-10T20:24:57Z
updated: 2026-12-10T20:24:57Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- robimoller
labels:
- architecture
- claude
- developer-tools
- llm
content: extracted
html: 2026-12-10-visualizing-code-helps-a-lot.html
remote_preview:
  url: https://www.robimoller.com/blog/images/20261210-8629d0fb047048d9b9b5b74510ee2b5d.jpg
---

I'm extremely fatigued by the Text Dumps LLMs throw at me whenever I ask it to explain code. For a minute I thought artifacts were much better, but then the fatigue set in again.

Claude artifacts only work well when I steer the LLM toward something concise and familiar, like ERDs or UMLs. Even then, they tend to pack in so much that I'm left choosing between spending what's left of my parsing energy or giving up on understanding the code.

Eventually, I found out that what I wanted was to see Containers and Relationships.

Please checkout [atlas](https://github.com/papapitufo/atlas)

Let's see how it works ...

I decided to clone [PI](https://https://github.com/earendil-works/pi/tree/main) (the Open Source LLM harness) into my local machine. I've been finding myself using it a lot lately, and now that I have atlas maybe I can look inside and understand it a bit.

 ![Screenshot 2026-12-08 at 10.47.45 PM](https://www.robimoller.com/blog/images/20261209-73000cbf9a104071b44d02198ec6c1f1.png)

First install the plugin in Claude.

```javascript
/plugin marketplace add papapitufo/atlas
/plugin install atlas@atlas
```

Now navigate into the repo and start a new Claude session, then:

```javascript
/atlas
```

Pi is not a large repo, so atlas built it's visualization fairly quick

![Screenshot 2026-12-08 at 11.48.15 PM](https://www.robimoller.com/blog/images/20261209-4e94c8ab5f5c4538848b7a71ebf47bb8.png)Every time I've run it on a repo, Atlas builds the same basic layout: containers for the personas that access the system, one or more containers for the main repo or app, and one container for any outside services or vendors.

The relationships (edges) are the mediums in which these containers communicate or interface.

At the bottom you'll see the last 100 commits, which you can click and or highlight.

This is a good start for me.

![Screenshot 2026-12-08 at 11.48.57 PM](https://www.robimoller.com/blog/images/20261209-bc115a8dbba4493d9832ac2c028d030f.png)If I double-click on the main app (Pi) Now I'm presented with what Claude thinks are the main architectural components.

In other repos, I usually see two containers: Frontend and Backend. The Pi repo is different. Its main interface is the CLI, and a couple of wrappers let people run the harness as Mac and Windows apps.

![Screenshot 2026-12-09 at 12.03.48 AM](https://www.robimoller.com/blog/images/20261209-18732db990c5422993c06d632e54a008.png)

Right-clicking on a container, deploys a number of options:

![Screenshot 2026-12-09 at 12.08.35 AM](https://www.robimoller.com/blog/images/20261209-255775d7257940729164f6ff79d7dd51.png)![Screenshot 2026-12-09 at 12.09.56 AM](https://www.robimoller.com/blog/images/20261209-b1ddffa80e974fd086dc512f3581f000.png)

I seem to be able to have any type of conversation around these containers and edges/relationships, but with some limitations.

![Screenshot 2026-12-09 at 12.16.04 AM](https://www.robimoller.com/blog/images/20261209-8dc873973c5840fea7a2f9d0c26fc3e2.png)I wanted to find the main agent loop, so I asked the pi-ai container about it. The LLM said the visualization was too shallow to answer, so I went back to the CLI and asked it directly. That limit is fine for now. The bigger win is that I already understand which components make up this repo and how they relate, which would have been hard to get from a text dump or an over-explaining artifact.

## Inspecting commits

![Screenshot 2026-12-09 at 12.23.57 AM](https://www.robimoller.com/blog/images/20261209-d72c39e422f54106b9aae7333d83b211.png)One thing I find useful is seeing where changes sit within the overall system architecture. Deltas feel less disconnected this way than they do in a GitHub PR. If I need to see a feature, Atlas can show me the commits involved in a session. A multi-commit session can be viewed as containers and relationships, with much more context. I understand that reviewing PRs and navigating massive codebases to see how changes affect them will become rarer. But in this early age of LLM-assisted development, we still run into LLM-written code that lacks elegance, taste, and sound architectural principles. Being able to visualize massive LLM changes to a codebase helps me understand them.

Perhaps a tool like this can make the flood of changes easier to navigate.

Check out this [video](https://www.youtube.com/watch?v=_z0zGNZT4wo)

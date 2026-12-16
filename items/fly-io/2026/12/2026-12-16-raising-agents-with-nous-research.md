---
title: Raising Agents With Nous Research
link: https://fly.io/blog/raising-agents-with-nous-research/
source: fly-io
published: 2026-12-16T00:00:00Z
updated: 2026-12-16T15:56:03Z
first_seen: 2026-12-16T18:51:15.470109892Z
content: extracted
html: 2026-12-16-raising-agents-with-nous-research.html
remote_preview:
  url: https://fly.io/blog/raising-agents-with-nous-research/assets/girl-with-headphones-riding-a-giant-bird-2566.webp
  alt: A girl wearing headphones rides a huge white bird through a blue night sky, past clouds, stars and two hot air balloons
extra:
  thumbnail: https://fly.io/blog/raising-agents-with-nous-research/assets/girl-with-headphones-riding-a-giant-bird-2566.webp
---

Author

![Daniel Botha](https://fly.io/static/images/danielb.webp)

Name

Daniel Botha

![A girl wearing headphones rides a huge white bird through a blue night sky, past clouds, stars and two hot air balloons](https://fly.io/blog/raising-agents-with-nous-research/assets/girl-with-headphones-riding-a-giant-bird-2566.webp)\
 Image by [Annie Ruygt](https://annieruygtillustration.com/)

[Sprites 2.0](https://fly.io/blog/sprites-2/ "") is the latest update to our computers-for-agents platform. That platform now gives every agent a Sprite, a fast, forkable computer of its own, alongside Fly Machines for services that need to run around the clock and Managed Postgres for the data agents share. We figured the best way to show how this whole thing hooks together would be to look at a customer who’s already using it to build an agentic product for *their* customers.

Nous Research, the team behind the wildly popular Hermes Agent, is that customer. Their managed service, Hermes Cloud, gives every user their own agent on their own computer, and today it runs on Fly Machines. Nous also joined our Sprites 2.0 design partner program, so we got to test the new release against a real agent product while we were still building it.

We asked Ben Barclay, head of engineering at Nous, what they’d do differently if they started again tomorrow. He said, “With Sprites 2 out, we’d build on top of Sprites instead of Fly Machines.” This answer made our week. It also raises a fair question about why anyone would rethink a product that already works.

## Laptop Narcolepsy

[Nous Research](https://nousresearch.com/ "") started out as an open source AI lab, known for the Hermes series of models. These days they’re at least as well known for [Hermes Agent](https://hermesagent.com/ ""), the MIT-licensed personal agent with well over 260,000 stars on GitHub.

Hermes is not a chat window. You install it on a machine and it lives there. You message it from Telegram, Discord or Slack, it runs jobs on a schedule, and it gets better over time at the things you ask it to do. That is mostly thanks to skills Hermes writes and refines for itself. It keeps those, its memory and every past session on its own disk.

At least, that’s how it works as long as the machine stays on. Ben spoke to us about what happened when a user’s laptop took a nap:

“We had a lot of feedback from our users that they could get Hermes running on their local computer without issue, but as soon as they turned it off then everything stopped working. Running Hermes Agent on a server is the solution to that, but most people don’t want to run a server at home, nor should we be asking everyone to learn enough about network security to make it safe to do so.”

This problem is what inspired [Hermes Cloud](https://hermesagent.com/cloud ""), a managed service in which Nous runs your agent around the clock for you. Here’s Ben on who it’s for:

“In many ways, we see ourselves as our ideal customer. If Hermes Cloud means that everyone here doesn’t need a big development machine, and our engineers aren’t dedicating their entire home servers to running their Hermes, then we can be pretty sure that it’ll hold up under nearly any situation that our users will come up with.”

## Everyone Gets a Machine

When Nous architected Hermes Cloud, there were two requirements for the infrastructure:

1. Cost effectiveness.
2. A safe, isolated space for each agent to run in.

As Ben put it:

“We picked Fly.io because it gave us both of those for very little work out of the box.”

Nous’s architecture is simple by design. Every customer gets a Fly Machine running the same Docker image anyone can pull, with a persistent volume attached. Each agent is alone in its own VM, with no credentials to the control plane or to any other agent, and it sleeps when it has nothing to do. Both requirements, met.

![Diagram of Hermes Cloud today: the Nous Portal control plane creates one Fly Machine per user through the Fly API and rolls out new Docker images across the fleet. Each Machine runs the public Hermes Agent image and keeps user data on its own persistent volume](https://fly.io/blog/raising-agents-with-nous-research/assets/hermes-cloud-today.png)

It’s an architecture that does exactly what it needs to, and it’s a good example of the platform doing its job. Machines were the right primitive for Hermes Cloud when Nous built it. They were designed to keep apps running, though, and an agent that lives on a computer of its own gets more out of a primitive designed around that idea. Sprites 2.0 is that primitive, and it’s why Ben would start there if he were building from scratch.

## The Doorbell Conundrum

At home, the Hermes gateway is a process on your machine that holds the connections to your chat platforms. Put the machine to sleep and no one is around to receive your Telegram message. This is problematic, since a sleeping agent can’t *be* the doorbell and listen for it at the same time.

So Nous built a night porter:

“We have a service that sits in front of all the Hermes Agent instances that I’m absolutely not allowed to tell you is called gateway-gateway. When an agent is awake it establishes a websocket connection to GG, which lets GG know that messages are able to be delivered. If there’s no websocket connection open, GG will do a handshake to the network interface of the agent, waking it and allowing it to establish the websocket.”

It was the hardest part of the project:

“Gateway-gateway turned out to be… annoying to develop. It was an essential tool to allow us to take advantage of instances going to sleep, but it presented a few interesting challenges as the first multi-tenant service in the Hermes Agent ecosystem and also with just integrating with the chat platforms we currently support. Turns out most chat providers don’t like you sending 10k requests while integration testing all the possible combinations of ways that users can send/receive messages.”

Sprites 2.0 doesn’t erase the need for services like gateway-gateway. Knowing that a particular person’s Telegram message belongs to a particular sleeping computer will always be Nous’s job. How a platform sleeps and wakes, however, should inform where you build.

Every agent product that wants its agents to sleep when they’re not working relies heavily on the wake. Each original Sprite had a Fly Machine under it, and a Machine lives on one server. If a user came back after months, that server might not have had the resources to run that Sprite, and the whole disk had to move before anything could start. A 2.0 Sprite is a nomad by design. It starts wherever there is capacity and its disk comes to it.

Like any agent worth its salt, Hermes also runs jobs on a schedule, and a sleeping agent has to wake for those too. Sprites now have cron. Problem solved.

## Computer Mitosis

Here is what happens when you click create on Hermes Cloud. Sanity checks, about a second. Database records so the agent can’t be forgotten, half a second. Creating the Machine, about five seconds. Then one to two minutes waiting for everything inside it to be ready. Ben does not love that last number:

“Up there with Hermes Cloud being zero maintenance, scaling infinitely, and costing zero, our biggest aspiration is getting to instant-on agents. A user shouldn’t need to spend a minute waiting for a VM to provision and be configured. We have plenty of ideas on how to get there, from using pre-warmed Machines, or allowing Hermes Agent to support a multi-tenanted always-on deployment topology.”

A much simpler fix, and one Nous investigated as a design partner, is forking, now available in Sprites 2.0. Forking would allow Nous to set up one Sprite with Hermes installed and ready, and then checkpoint it. Each new customer would then get a fork of that checkpoint: their own independent Sprite, with Hermes already configured on its disk. The setup happens once, on Nous’s time, and not once per customer while that customer waits.

## Growing Agents

On Hermes Cloud today, the commands an agent runs execute on the same Machine as the agent. Ben is even-handed about that choice. It’s simple, there are no network hops, and it doesn’t widen the security posture. It also means an agent’s work is capped by the memory of the Machine it lives on, sized for an agent that mostly waits.

Hermes already supports Sprites as a place to run commands, and Nous is looking at turning it on by default “for our power users who want access to more RAM.” A Sprite in 2.0 goes up to 32 GB of memory. Up to 16 GB, a running Sprite is billed for the memory it actually uses, not the memory it reserved.

## The Terrors of the Open Internet

We asked Ben what lives on each agent’s disk and what lives in a shared database, wondering if they had managed to draw a clean line yet.

“At the moment, everything is 100% on the agent’s own disk,” he said. “We’re working on a secure shared database, but haven’t shipped anything there yet. We’ll likely need to spend a lot of time thinking about what to store centrally very carefully, as Hermes Agent stores lots of user data in its SQLite database.”

Nous keeps its agents off its private network on purpose. An agent reads text written by strangers and runs code it wrote itself, so you definitely don’t want to put any credentials to the control plane or to any other agent in its hands. At least, that’s the safe choice when joining a private network means seeing everything on it. The cost is that anything an agent needs to share has to be reachable from the public internet first, and that makes a shared database a hard thing to build.

A Sprite on 1.0 couldn’t privately reach anything else you had on Fly.io. Sprites 2.0 fixes this with a Fly connector that joins a Sprite to your private network. It is scoped: you choose which Sprites get it and what each can reach, down to a single database. The keys that make the connection live outside the VM, so the agent gets the connection without ever holding the means to widen it.

## One Computer Each

Running one environment per customer isn’t a principle for Nous. It’s a function of where Hermes came from:

“Hermes Cloud’s current architecture is largely defined by our history. Hermes Agent was first developed as a local desktop application. It was only later that we put a lot of work into making it safe and easy to run in the cloud. I’d love to get to the point where we have a multi-tenanted deployment mode that has a giant shared agent doing work in a Sprite per user. Lots of design work to get there though.”

That “Sprite per user” future is a use case Sprites 2.0 was designed for: every user keeps a computer of their own, holding their files and running the code their agent writes for them.

That’s the picture we draw now when someone asks what an agent product looks like on Fly.io’s computers-for-agents platform. Every customer’s agent gets its own Sprite, forked from the one you tuned. When the agent builds something that needs to be up 24/7, run it on Machines. Shared data lives in Managed Postgres, reachable privately by the Sprites and Machines you allow.

![Diagram of Hermes Cloud on Sprites 2.0: the Nous Portal control plane wakes each user's Sprite by name. Each user has one Hermes Sprite that sleeps when idle, and the agent forks per-session Sprites from it. User data lives on the Sprite's persistent filesystem, and connector credentials never reach the Sprite](https://fly.io/blog/raising-agents-with-nous-research/assets/hermes-cloud-on-sprites-2.png)

Nous built most of that picture on Fly.io before we’d shipped the newest parts of it. But if you’re starting now, you might as well skip ahead and start where Ben says he would.

Previous post ↓

[Sprites 2.0](https://fly.io/blog/sprites-2/)

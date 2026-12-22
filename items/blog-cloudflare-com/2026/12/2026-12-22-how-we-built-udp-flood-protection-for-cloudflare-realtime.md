---
title: How we built UDP flood protection for Cloudflare Realtime
link: https://blog.cloudflare.com/dos-protection-stun-turn/
source: blog-cloudflare-com
published: 2026-12-22T18:28:16Z
updated: 2026-12-22T18:28:16Z
first_seen: 2026-12-22T23:29:50.029261843Z
authors:
- Tristan-Mihai Radulescu
labels:
- cloudflare realtime
- ddos
- ebpf
- internship experience
- turn server
summary: Cloudflare Realtime powers global, high-performance real-time products. After a traffic burst caused an incident in 2025, we built our own anti-DoS protection using eBPF socket filters at the edge.
content: extracted
html: 2026-12-22-how-we-built-udp-flood-protection-for-cloudflare-realtime.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01MAFFRWFRMCK943B4DKW7HVQF.png
---

[Cloudflare Realtime](https://www.cloudflare.com/products/realtime/) is a toolkit that lets developers build highly performant, worldwide real-time products. This post is related to two of the underlying services: The first is `stun.cloudflare.com`, which is open to anyone on the Internet, and tells you the source IP address and port observed by the STUN server. If another peer can’t reach it, we provide a second service, `turn.cloudflare.com`, that relays data from one peer to the other. TURN is also [reachable worldwide](https://blog.cloudflare.com/webrtc-turn-using-anycast/), but requires authentication.

Both services [are the most performant on the market](https://iceperf.com/), but they need to be resilient, not just fast. To protect them, we built a network filter that drops traffic from very high-rate sources without adding any latency to other users relying on these services. Building a protection suitable for real-time products is challenging, since it must not introduce any latency for users.

Here’s how we built UDP protection for Realtime.

## Are UDP floods still a thing?

DoS attacks can be nasty. The first time I suffered from one was when I was 15 years old, playing Call of Duty. For some reason, someone from the opposite team held a grudge against me. The guy managed to find my IP address and flood it with tens of thousands of packets per second, which was more than enough to bring my poor Wi-Fi down, my router overwhelmed by all this incoming traffic. Fast forward a few years, real-time products like multiplayer games or media servers are often targeted by such attacks because, contrary to classic HTTP traffic, real-time streaming involves ingesting and forwarding a really high throughput of traffic with as little latency as possible and most often uses UDP as its first-class citizen transport protocol. (See this article for more details about

[UDP-based DoS attacks](https://www.cloudflare.com/learning/ddos/udp-flood-ddos-attack/)

.)

Our edge network is a natural fit for distributed media, which led us to introduce Cloudflare Realtime. Common

[uses for it](https://developers.cloudflare.com/realtime/sfu/examples/)

 are video conferencing, video game networking, or cloud gaming (my favorite demo is

[our cloud gaming one](https://developers.cloudflare.com/realtime/sfu/examples/cloud-gaming/)

). Users connect to the nearest point of presence from among Cloudflare’s data centers in

[more than 335 cities](https://www.cloudflare.com/network/)

 around the world. Then, media segments travel between them over Cloudflare's backbone, not the public Internet. Our network is built for fast node-to-node data exchange, so traffic relayed between peers moves with very little added latency. At the time of writing, Cloudflare Realtime's average time to first byte is 4.2 ms between two peers, according to

[iceperf.com](https://iceperf.com)

.

Cloudflare’s TURN service reached general availability in 2024 and has been battle-tested in production for a few years now. Today, this service relays traffic for many millions of concurrent gaming, video conferencing, and telephony users. Our STUN server can be used by anyone, without authentication, as a public service like our 1.1.1.1 DNS resolver.

This article will break down how we managed to make Cloudflare Realtime even stronger against UDP DoS attacks by using eBPF, a powerful Linux technology. We'll also cover the engineering challenges of building low-level protection at the edge.

## STUN/TURN is not like HTTP

Before going deeper into the DoS protection itself, we need to introduce a family of network and media protocols called WebRTC. Feel free to skip this section if you are already familiar with these protocols.

WebRTC is a Web API in your browser and a set of protocols enabling browsers to send/receive audio, video, and any form of data in real time without a plugin. This standard relies on peer-to-peer connections for low-latency interactions. This is where two protocols, STUN and TURN, come into play. [STUN](https://www.rfc-editor.org/info/rfc5389/) stands for Session Traversal Utilities for NAT, and is a protocol that helps people discover their own IP address, similar to a mirror. A STUN client sends a request to a STUN server called a "binding request" and the server answers with a "binding response," which contains the IP and port from where the binding request was sent.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFRV46TNY1MVKJ3REMC1H5.png&w=1430&h=510&f=webp&fit=cover&position=center)

A computer doesn't necessarily know its "public IP address" because it often sits behind a "NAT" (Network Address Translation). There are 3.7 billion public IPv4 addresses available in the world, which is not enough for every device connected to the Internet, so, to solve this issue, network engineers built NATs, which are devices that translate local IP addresses to public IP addresses. This way, multiple devices can share a few public IP addresses to access the Internet. STUN just returns the IP address where you can be reached by other people on the Internet, possibly to establish a peer-to-peer connection.

But sometimes, this connection fails. Some NATs don't allow inbound traffic from IP addresses that don't have an established connection with a device sitting behind the NAT, have other complex behaviors that NAT manufacturers introduced, or simply have firewalls that block the connection.

Therefore, the IETF designed a new protocol called TURN (Traversal Using Relays around NAT), which extends STUN. TURN requires clients to authenticate, but its main purpose is to make communication possible when a direct connection between peers fails. TURN servers act as relays, so peers do not need to connect to each other directly. Instead, they send traffic to a reachable TURN server, which forwards the packets to the other peer.

To use a TURN server, a client sends an Allocate request. If the request succeeds, the server reserves an allocation: a relayed transport address (a public IP address and port) on the server that is leased to the client for a limited time. When this relayed path is used, all traffic between the two peers, including media packets, goes through the TURN server, which forwards it to the other peer. TURN servers must also be publicly reachable, which is why Cloudflare provides the public endpoint `turn.cloudflare.com`.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFRZHWENWA87MZPR86HAY8.png&w=1430&h=670&f=webp&fit=cover&position=center)

TURN servers, especially with the kind of traffic we are dealing with, are very I/O intensive and need to be able to relay traffic as fast as possible to have the best quality of transmission possible. Just like 1.1.1.1, `turn.cloudflare.com` [uses anycast](https://blog.cloudflare.com/webrtc-turn-using-anycast/) so users connect to the closest data center among the 335+ available and send packets from one peer to the other through our network.

## Last time a shared rate limit hurt everyone

Their public nature can make TURN servers targets for attack, and Cloudflare experienced one such UDP flood burst in 2025. In that case, we detected an issue and raised an incident after video communication using TURN was being throttled. On our side we could see that there were a lot of packets being dropped, as if the connections of our customers were hitting a network throughput threshold. Our own DoS protection resulted in packet loss as if our service was under a DoS attack.

The root cause was not from our media services themselves, but the architecture of our edge servers. Every Cloudflare edge service sits under a [DoS protection called denial of service daemon (DoSD)](https://blog.cloudflare.com/deep-dive-cloudflare-autonomous-edge-ddos-protection/). UDP services such as our STUN and TURN servers are protected by a generic protection that defines a maximum number of packets per second that the service can answer. Without such protection, malicious hackers could attempt to use our infrastructure to attack other servers. These types of attacks are called "amplification attacks." Our STUN server amplification factor is a ratio of 1.5, meaning that a binding answer issued by `stun.cloudflare.com` is 50% bigger than the request. If an attacker spoofs the IP of a victim, they can flood this target with massive traffic coming from Cloudflare's infrastructure. To mitigate this, the DoS team built a threshold, dropping egress packets if the limit is crossed.

However, this simple protection has a major flaw: the rate limit budget is shared by every source, meaning that a single end user with enough power can hit this limit, affecting every other person using Cloudflare Realtime.

![screenshot-2.png](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFTPVW149B5H5F0WYZAGAV.01MAFFTQ6MXQ3NSQGXFZBHJ5ZW.png&w=1430&h=744&f=webp&fit=cover&position=center)

We increased the generic UDP limit to leave more headroom for legitimate traffic, but this incident made us realize that we needed a better fix for UDP floods. Realtime needed a smarter, protocol-specific protection against DoS attacks.

## Blocking noise

STUN and TURN mainly run over UDP, although both also support TCP, and TLS over TCP, as fallbacks. The default port for STUN and TURN is 3478 (5349 for TLS), and restrictive firewalls often block these ports. To get around this, TURN servers are often also reachable on port 443, the HTTPS port, because firewalls almost never block it. In practice, Cloudflare's public TURN server, `turn.cloudflare.com`, listens on both port 3478 and port 443. Internet scanners quickly find these open ports and send large amounts of traffic to our servers that is neither valid STUN nor valid TURN. Attackers can also try to flood these servers with random UDP packets, since both ports accept UDP. To defend against this, we first built a custom packet filter.

The goal of this filter was to separate real user traffic from random packets that people send to fuzz publicly available Internet services or to run basic DoS attacks. The basic way to do so is to check that a packet follows the structure of a STUN/TURN message.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFRN6EVFW5XKVFSXYJ71V9.png&w=1430&h=350&f=webp&fit=cover&position=center)

If incoming packets don't fit the structure above, the traffic from this source is most likely not STUN/TURN, so the packets can just be dropped. However, we still had a problem. Our goal was to make sure that packets get dropped as soon as possible in the Cloudflare infrastructure, in order to minimize resource consumption.

## We filter packets really fast

[Cloudflare really likes eBPF](https://blog.cloudflare.com/tag/ebpf/). Extended Berkeley Packet Filter is a Linux kernel technology that lets you run sandboxed hooks straight from the kernel. For example, you can filter traffic as soon as it goes through the network interface of our servers with eXpress data path, or [XDP](https://en.wikipedia.org/wiki/Express_Data_Path). Our edge infrastructure uses it extensively: we load balance traffic between servers in the same data center with [Unimog](https://blog.cloudflare.com/unimog-cloudflares-edge-load-balancer/), we built a super socket called [tubular](https://blog.cloudflare.com/tubular-fixing-the-socket-api-with-ebpf/) with it, and we already filter DNS traffic at the resolver level thanks to eBPF.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFRJJ1GPD1MA460JQZKR0D.png&w=1430&h=132&f=webp&fit=cover&position=center)

XDP would be the perfect hook for the job because our hardware infrastructure supports it and it has the best performance of all the packet filtering techniques available with eBPF. Check our previous post on [benchmarking the different packet filters](https://blog.cloudflare.com/how-to-drop-10-million-packets) that eBPF provides. But in our case, XDP is not the best option.

To understand why, let’s look at the life of a request in Cloudflare's edge servers. A packet sent to `turn.cloudflare.com` is routed to the closest Cloudflare data center using [anycast](https://www.cloudflare.com/learning/cdn/glossary/anycast-network/), then is load balanced thanks to Unimog, then is routed to the correct socket thanks to the Linux routing mechanism, and finally reaches our media servers through a [tubular](https://blog.cloudflare.com/tubular-fixing-the-socket-api-with-ebpf/) socket.

![screenshot-5.png](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFXJCYMQJTFRCEY456HT0D.01MAFFXJR9F2H4HY5HY2QZSPT8.png&w=1430&h=106&f=webp&fit=cover&position=center)

We cannot use XDP to filter STUN/TURN packets since this would involve filtering the packet before the Linux routing mechanism. Thus, it would call our packet filter on **every single packet** going through the network interface, which is fairly dangerous. Any processing ahead of routing sits on the critical path for every packet, so it adds latency to all traffic bound for Cloudflare's edge: on the order of nanoseconds, but nanoseconds matter at this level. The only choice we have at this point is to use a hook that is called after Linux routing at the socket level. This is why we used the [socket filter BPF hook](https://docs.kernel.org/networking/filter.html). This hook is called right after Linux routes a packet to a socket, just before the packet reaches userspace. There, the eBPF program can decide to drop the packet or let it go as described before.

Making sure that packets are well formatted in STUN is pretty straightforward since it is a stateless protocol. You just have to make sure that the structure of the packet follows [RFC 8489](https://www.rfc-editor.org/info/rfc8489/). However, TURN is a bit trickier since it is stateful. As described before, with TURN you are leasing a port and address on a server: an allocation. So, to make sure that packets are correct, you need to make sure that data is sent to an existing allocation and thus you need to keep track of them. The state of these allocations is stored in the memory of the userspace TURN server, so we needed to find a way to let the eBPF program access this data.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFRXTN1WT9BJ7DFR7FV1FP.png&w=1430&h=930&f=webp&fit=cover&position=center)

In eBPF, you have data structures that let you exchange and persist data between the eBPF program and the userspace process that loads it. These data structures are called [maps](https://docs.ebpf.io/linux/concepts/maps/). Each time an allocation is created, updated, or deleted, the userspace replicates the state of the allocation in an eBPF map. This way, each time a media packet is sent through the TURN server, the eBPF packet filter can look up this map and make sure that the targeted allocation exists; otherwise, it drops the packet.

## Deploying the packet filter in production

Cool, we now have a packet filter that is ready to be deployed to all of our edge servers. But could an incident like the one in 2025 still occur after we rolled out this new packet filter? Recall that the incident was caused by a shared DoS-protection limit on the egress path. During a traffic spike, the shared limit was exceeded, and packets were dropped. We added a per-end user rate limiter on every STUN/TURN request and dropped the noise from the traffic, which should reduce the load on the egress path.

Our public STUN server, `stun.cloudflare.com`, received hundreds of thousands of invalid packets over a 72-hour period between November 18 and 21, 2026. The usual is around 20,000 invalid packets per second, so something strange was happening these days. Most likely someone trying to hammer the public STUN server with invalid requests.

![screenshot-7.png](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFVFY388HSJ7B5QNRW5H1J.01MAFFVG9PEN55DCRRJN5AP43C.png&w=1430&h=354&f=webp&fit=cover&position=center)

I checked our Grafana dashboards for our top detections of UDP DoS attacks to see if it was comparable to the chart earlier in this post from the 2025 incident.  Here are the results:

![screenshot-8.png](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01MAFFW0RG1SJZYRTH9B1CGNZM.01MAFFW13NNQSJ09JK6G8ASCJ9.png&w=1430&h=288&f=webp&fit=cover&position=center)

As you can see, there are still some spikes showing UDP bursts, but nothing comparable to what happened during the 2025 incident. This shows that the eBPF DoS protection we implemented truly relieves some pressure on the egress path of both STUN and TURN services.

## eBPF for the win

Most of the technical ideas applied during this project came from our 2019 blog post “[Cloudflare architecture and how BPF eats the world](https://blog.cloudflare.com/cloudflare-architecture-and-how-bpf-eats-the-world)” (this is a hidden gem of our blog, I highly recommend reading it). Marek Majkowski concluded his article with this: *Some say "software is eating the world," I would say that: "BPF is eating the software."* This project shows once again that this sentence is true. If you have to build some sort of DoS protection, it’s worth diving [into the rabbit hole that is eBPF](https://ebpf.io/what-is-ebpf/).

To learn more about Cloudflare Realtime, see the [Realtime developer documentation](https://developers.cloudflare.com/realtime/). If you run STUN/TURN servers or other real-time UDP services, share the DoS mitigations that have worked for you in the [Cloudflare Community](https://community.cloudflare.com/) or on the [Cloudflare Developers Discord](https://discord.com/invite/cloudflaredev).

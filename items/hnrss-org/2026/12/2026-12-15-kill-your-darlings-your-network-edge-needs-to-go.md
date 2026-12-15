---
title: 'Kill Your Darlings: Your Network Edge Needs to Go'
link: https://taggart-tech.com/edge/
source: hnrss-org
published: 2026-12-15T01:44:10Z
updated: 2026-12-15T01:44:10Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- renehsz
content: extracted
html: 2026-12-15-kill-your-darlings-your-network-edge-needs-to-go.html
remote_preview:
  url: https://taggart-tech.com/bad-cables.webp
---

Dunno about y'all, but I have had a *week*. The [trifecta](https://ifin.network/t/cve-2026-142748-remote-code-execution-in-asp-net/1058/) of [IIS/ASP.NET](https://ifin.network/t/cve-2026-145705-windows-http-range-error-allows-crashes-leaks-and-code-execution/1060/) vulnerabilities [launched](https://ifin.network/t/cve-2026-105519-microsoft-issues-emergency-patch-for-yet-another-exploited-iis-asp-net-vulnerability/1073) a tsunami of incident response both internally at `$dayjob` and for IFIN. It wasn't the first time and it won't be the last. I'm in a very odd position with regard to generative AI at this moment: I still loathe the technology, but I am forced to not only use it, but understand and attempt to secure it at work. And as a defender and analyst of the threat landscape, it would be irresponsible to ignore the changes the technology has wrought. This isn't exactly the "vulnpocalypse," but between rapid discovery and exploitation of vulnerabilities and the commoditization and automation of baseline attack techniques, the attackers now move less like a thief in the night and more like a torrential downpour: both are trying to get into your house, but the thief is a slow, singular actor. The rain is relentless, everywhere, and able to find any crack in the edifice it can leak through.

Every cybersecurity vendor is out there using ARTEX & Friends as a marketing pivot, telling you how their product can move at "machine speed" to defend against the latest threats. These threats are not advanced; the automated attack frameworks operate at roughly the skill equivalent of a first-year pentester. Existing endpoint detection and network detection tools—even free ones—can detect and stop these attackers' activities. The primary obstacle is discipline: people need to apply the proper security controls *everywhere*. Attacks of this scale will find the cracks you thought nobody would ever notice. Security through obscurity was always a cheap stopgap; now it's just dead.

This era will be unkind to the undisciplined. The costs will be imposed by the attackers rather than internal decisions about risk. In the long run, I don't think it'll be cheaper to hope nobody notices the legacy server that's gone unpatched and undefended.

Organizations will have a thousand-and-one reasons why *their* special server can't be updated or touched in any way. It's too critical; it's too sensitive; it's too nobody-knows-how-this-works-anymore. Letting sentiments like this drive defense has always been a bad idea, but this age casts a raking light on the security posture of organizations, and those decisions will cast a long shadow for the adversary.

To survive this era, we need to go beyond traditional thinking. We need to let go of our precious preconceptions about what "works." Much of that conventional wisdom no longer applies. The parts of our systems we have held near and dear, imagining them unchangeable and unchanged against the ravages of time, the parts that feel more like furniture than technology—those are the things we need to reexamine. In the words of Stephen King, we have to kill our darlings.

Up first: traditional external network architecture.

## Reduce Risk Centers

Before we dive in, I want to float a concept by you. We know that "cost centers" are parts of a business that generate no revenue, only expenditures. They may be necessary, but they're always a drag on earnings. Security is always a cost center, even when it's preventing financial ruin—the cost, after all, is always realized, while the harms are prevented. To this I'd like to add the "risk center." A risk center is a component of your systems or architecture that always adds risk, even if it's necessary. The exhaust port on the Death Star was one hell of a risk center.

Risk centers are sometimes necessary and can contribute value. You need a front door to get into your building, even if opening the door to the public necessarily invites risk. Traditional networking models produce risk centers by their very nature, based largely on the technical necessities of the time in which they were implemented. Internet, firewall, NAT, DMZ, VPN, internal network—these components still represent the tried-and-true approach to enterprise network design. But should they?

Your public-facing services—including your VPN portal—are significant risk centers. They constitute an attack surface that should be reduced to a bare minimum. Got a DMZ? I bet it's not the only place public services live, or it's not as isolated as you'd like to believe. Got services that are technically internal but you expose them for convenience? Congratulations, you have a pointless risk center.

If you're in the software services business, obviously you need to expose *something* to customers. But that something need not have direct ties to your enterprise network. In fact, it shouldn't. Lateral movement from the public zone to the internal zone should be impossible for an attacker, not just difficult. I'm talking about a wholly separate infrastructure that can't be traversed to your internal "crown jewels" via network protocols alone. If this seems like too much trouble, let me suggest that the work of maintaining proper firewall policies at scale to wholly isolate a DMZ also becomes "too much trouble" over time. Even if the perfect is technically achievable, human laziness makes it nearly unattainable. Don't build systems that you can get right; build systems that you can't get wrong.

Concerning your VPN: odds are, that will be the component that gets popped. How many Palo Alto/Fortinet/Ivanti/SonicWall 0-days does it take to recognize that the VPN portal is giant a risk center? Actually that's underselling it. It's a giant blinking sign that reads "Hack Me" on the side of the internet superhighway. Yes, I'm old. Assuming you need a VPN at all (more on that later), it is at this point deranged to expect these vendors to actually do better on security. They won't, because there is no incentive to do so. No fines, no loss of business, not even a meaningful drop in share price—they've experienced no consequences at all for their shoddy security.

We could imagine an alternative world where one of these companies said something like:

> In the interests of our customers and their future security, we are rebuilding our software stack in a memory-safe language. While security patches will be made available to existing software during this time, no new versions will be released. Upon completion of the new software, upgrade instructions will be available to customers.

But that's fanciful. So back here in our reality, if we can off the crazy train of edge device security, we should.

Here's how I'd build an enterprise network from scratch today.

## WireGuard

You'll be [unsurprised](https://taggart-tech.com/wireguard-) to learn I think WireGuard is a solution. But, it is. WireGuard-based VPNs are more secure and more flexible than traditional IPSec or SSL VPNs, and come with tons of additional options that make designing and building modern networks easy. [Tailscale](https://tailscale.com) is the best-known product, but there are others. [NetBird](https://netbird.io) and [Netmaker](https://www.netmaker.io), among others, make the space competitive. I use NetBird myself and am very happy with it. Although that's for rather small deployments, NetBird and others like it scale to large organizations as well. The point is, with these services, you expose a server's port to negotiate network connection, but after that the connections will be (mostly) peer-to-peer. Most importantly though, there's no thick "portal," no legacy of PHP or C cruft to add risk. While there is a management portal, that's a single allow-from-certain-IPs rule to protect it. Everything you want connected to your distributed network either has a WireGuard client or is exposed by a LAN peer with one. This creates the WireGuard network, but how do we control access to different endpoints?

## Identity-Based Access Control

VLANs and subnets aren't going anywhere internally, but these should not be considered security boundaries. What's more, access control should not be delegated to networking devices like switches. Doing so results in disparate rulesets requiring even more software from the likes of Cisco to manage. That adds complexity which turns into technical debt in no time at all. Instead, every group of assets, every service—especially the remotely-accessed ones—is gated behind access control rules based on identity. When you sign into the WireGuard network with your OAuth 2.0 or OIDC claims, your access is determined based on the verified identity. "Verified" here means strong credentials such as hardware keys, MFA, etc. Authentication then leads naturally to authorization at the networking layer, with identity-based policies in the WireGuard network determining what you can access. It's not about VLAN configs; it's about who you are.

This design makes protecting identity a critical responsibility, but it already was. Getting the basics right—conditional access, strong multifactor, etc.—makes this a reasonably secure access option, and one that's easier to manage. A system that's easier to manage is a system that's harder to misconfigure.

In this regime, even compromising a public host isn't sufficient to compromise the whole network. If authentication for protocols like SSH runs through IAM, the attackers still need a compromised identity to make that pivot.

And when you're really ready to run, you can move to the *good* parts of zero-trust like mutual TLS and hardware-attested credentials, making it even more difficult for remote attackers to move anywhere.

Identity is the new edge, and it should be protected as such. But we should also not be afraid to join identity to network access. Managing one system reduces the space for errors.

## Accept the Challenge

Building a new network like this is easy. The true difficulties lie in migrating legacy architectures to something like this. There will be both technical and human challenges in doing so, especially when the change means loss for certain networking specialists. I can't provide clear-cut solutions to those challenges, but I do believe that territorialism and inertia are poor excuses for getting things right.

And ultimately, the attackers don't care whether it's hard for you. They just want easy-to-compromise systems. Your legacy network architecture? Easy. So you can either figure out how to do the hard things, or wait for a *different* hard thing to do: answering to your customers, shareholders, leaders, and colleagues why you let your network get compromised simply because doing things better was "too hard."

Reduce risk centers. Kill your darlings. Do the hard things now before you're forced to do them later.

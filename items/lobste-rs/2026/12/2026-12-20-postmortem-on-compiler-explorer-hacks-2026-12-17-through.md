---
title: Postmortem on Compiler Explorer hacks 2026-12-17 through 2026-12-19
link: https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593
source: lobste-rs
published: 2026-12-20T15:41:11Z
updated: 2026-12-20T15:41:11Z
first_seen: 2026-12-22T11:21:29.752400763Z
authors:
- patreon.com via scanner_brightly
labels:
- security
summary: Comments
content: extracted
html: 2026-12-20-postmortem-on-compiler-explorer-hacks-2026-12-17-through.html
---

A [new kernel exploit](https://www.cve.org/CVERecord?id=CVE-2026-145930) was used to hack [Compiler Explorer](https://godbolt.org/) on the 17th. It took us the best part of a day to spot, and by that time the attackers had set up an (expensive!) GPU node and were apparently using it (via a tunnel) to run DeepSeek as part of an external scheme. The attackers *were* able to get on to our admin machine and read most of our stored secrets and configuration (which they used later), and did have access to the tables that store short links and the S3 buckets where those links' data is stored, but we have no evidence they were read. We keep pretty good logs on the internals of the site: nothing was modified and the links were not copied in bulk, though we can't rule out individual links having been read (that level of access isn't logged).

After we locked them out, diagnosed the issue and deployed a mitigation for the exploit, we started rolling all our internal credentials. The attacker came back and using the information gleaned earlier was attempting to get back in. They were mostly blocked, but they then used [another kernel exploit](https://www.cve.org/CVERecord?id=CVE-2026-143204) (slightly older) that is still not patched in the Ubuntu kernel we use, and started probing for more. They got root again on a handful of compile nodes for up to half an hour (crashing a fair few along the way), but the previous day's lockdown meant it got them very little, and they were shut out again.

They were then able to use a novel chain of bugs in our [Conan](https://conan.io/) setup to leak new credentials for our Conan node, and then were able to get in to that. We spotted them getting root there and shut that down in minutes. Conan was offline for a few hours while we investigated and did hygiene checks against our backups. That was the main user-facing outage - we lost libraries for a bit. (Claude Explain was also down for a while on the 18th, and some compilations were dropped as nodes crashed on the 19th.)

We've checked the compilers, libraries and site code we serve against known builds and backups, and found nothing altered. As part of the lockdown, programs you run on the site currently can't open network sockets or use io\_uring: we're tracking undoing that [here](https://github.com/compiler-explorer/infra/issues/2914).

The attacks continued until around 23:00UTC on the 19th. We continued to monitor patterns, mitigate new exploit attempts and lock down further. As of writing (23:20 UTC) we seem to be in a stable state.

The attacker was clearly automated and very likely using AI assistance - we have raised this with the provider we believed was involved, and have taken steps to mitigate any agents being "tricked" into helping by being told they're doing security testing.

The total cost of the attack:

- $700 in AWS costs of the GPU node they ran

- $100 of stolen Claude Explain credits

- $350 was spent on our own Mythos agent countermeasures

- We have kept information and disk images for further checks and diagnoses, expected to be less than $50 of storage before we delete permanently

- Around two whole days of Matt's time (priceless, naturally)

Overall, this could have been substantially worse. We've learned a ton from this and if you take a look at the [commits we've made](https://github.com/compiler-explorer/infra/commits/main) in the last few days you'll see quite how much of a kick to lock things down this was.

I'm sending this out now as I *hope* this is over but of course we will remain vigilant. Thanks for reading, and as always for your support. If you spot anything odd, let us know at security@compiler-explorer.com.

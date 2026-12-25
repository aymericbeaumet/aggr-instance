---
title: Anacron was backdoored, what now
link: https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/
source: hnrss-org
published: 2026-12-25T03:05:17Z
updated: 2026-12-25T03:05:17Z
first_seen: 2026-12-25T17:21:49.535424207Z
authors:
- todsacerdoti
content: extracted
html: 2026-12-25-anacron-was-backdoored-what-now.html
---

[Anacron got backdoored](https://www.openwall.com/lists/oss-security/2026/12/24/12) and nobody noticed for about a year. In this case the effective upstream for Anacron is also the Debian maintainer, but also the backdoor was embedded sufficiently weirdly that maintainer review wouldn’t obviously have flagged it. There’s no evidence of the sort of social coercion campaign associated with the xz attack. This backdoor didn’t have the runtime performance impact that the xz backdoor did so was much less likely to be noticed by accident once merged. The bright side is that it seems to have been local privilege escalation rather than any sort of immediate remote vector so given how this year has been going it’s not clear that it actually changed the security posture of an average Linux system.

But the fact that this not only landed in Debian and made it into Testing and also into Ubuntu 26.10 and likely various other derivatives and was only found because Google noticed something somehow is still bad! This could have been something worse and it could have gone unnoticed and it could have sat around for years. Many of the suggested mitigations from the xz case wouldn’t have helped here, either. Nobody socially engineered themselves into a position of responsibility. The backdoor was in the codebase, not partially embedded in artifacts that didn’t exist in git. The code was reviewed by someone else before it landed. How do we avoid this in future?

I don’t think it’s reasonable to blame the maintainer here. We can see the conversation on the bug but not whatever conversation led to the commit being made. Someone was convinced that an issue existed and was presented as a mechanism for avoiding that issue without having to restructure the entire codebase in the process. Sure, it added complexity and moved a bunch of code around and sometimes that’s the most straightforward way to solve a problem and we leave it up to the maintainer’s discretion to determine whether it reaches their standards.

And nor can we realistically require that people offering patches earn trust first, given that (a) the easiest way to earn trust is offering patches that fix bugs, and (b) xz demonstrates that earning trust isn’t sufficient to prevent this sort of thing so burning (a) brings a downside without necessarily bringing an upside. I don’t think that’s a win.

Can we just review patches better? Maybe require more signoffs? I don’t think that flies either. We simply don’t have enough people to have every package require even two signoffs per patch. Even the kernel doesn’t require that in anything other than a very nominal way.

So here’s a heretical question that it’s reasonable for you to have questions about given my employer[^1]. I put the patch into a mid-tier LLM and it immediately flagged it as suspicious. And then I put the binary into the lowest tier model the same vendor offers and it found the backdoor without looking at the source code at all. We’re plausibly at the point where we can find backdoors in proprietary software about as easily as we can in free software.

So. How do we best benefit our users and free software? Maybe I’m wrong and we can fix this at the social level, but if not then we need to figure out whether the right choice is to lean on proprietary LLMs (even if run locally) to protect our users, or to avoid their use and leave greater risk. I don’t know what the right answer is, but I don’t think we serve our users by refusing to discuss it.

[^1]: My employer’s social media policy prevents me from mentioning my employer here, so please do appropriate research

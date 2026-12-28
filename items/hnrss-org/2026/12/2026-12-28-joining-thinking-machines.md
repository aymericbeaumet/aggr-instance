---
title: Joining Thinking Machines
link: https://www.andyrdt.com/posts/joining-thinking-machines
source: hnrss-org
published: 2026-12-28T08:42:48Z
updated: 2026-12-28T08:42:48Z
first_seen: 2026-12-28T19:57:41.874853745Z
authors:
- gwgundersen
content: extracted
html: 2026-12-28-joining-thinking-machines.html
---

*This post was written in a personal capacity, and all views expressed here are my own.*

TLDR: I recently joined Thinking Machines to work on safety and alignment. At a high level, I see two visions for how AI could go. The predominant vision is one of replacement and disempowerment: a centralized “machine god”, better than every human at everything, that outcompetes and eventually replaces existing individuals and organizations. The alternative is one of augmentation and empowerment: every individual and organization has an AI of their own, aligned to their values, that makes them more capable and leaves them in control. I prefer the second vision – I want my AI to work *for me*, aligned to my values and interests rather than those of, e.g., Anthropic. I think the core challenges to achieving the second vision are ones of safety and alignment: (1) how do we empower individuals and organizations without asymmetrically uplifting those who want to cause harm, and (2) how do we make it practical for individuals and organizations to align AI to their own values and interests?

## The machine god

Time

Individuals and organizations Singleton AI

Figure 1. Disempowerment via replacement.

The predominant vision of AI in the Bay Area is one of a “machine god”. One company, or perhaps a few, will build a “[country of geniuses in a datacenter](https://darioamodei.com/essay/machines-of-loving-grace)”: a cognitive entity that is better than every human at nearly every task. It will do anything a human can do, better and faster. Hell, it will do anything a *company* can do, better and faster. Over time, more and more of the economy’s work will move from people into that datacenter, and value and power will concentrate with its owners. People in the Bay already joke, half seriously, about escaping the “[permanent underclass](https://www.nytimes.com/2026/04/30/opinion/ai-labor-work-force-silicon-valley.html)”: the idea that there are only a few years left to build wealth before AI replaces human labor and the class hierarchy is frozen in place.

The frontier “AI labs” have ambitions to grow beyond just selling AI – they want to eat the entire economy. With a country of geniuses in a datacenter, the labs don’t have to settle for just selling tokens to the businesses in each sector; they can compete with them directly. Anthropic says so itself: its IPO filing warns investors that “we currently compete, and may increasingly compete, with some of our own customers”.[^1] It is already shipping products that compete with enterprise software;[^2] it is [building its own biology lab](https://www.anthropic.com/research/claude-discovers-novel-enzyme-system) and [funding its own drug discovery research](https://www.anthropic.com/research/early-progress-drug-development). [All](https://www.datacenterdynamics.com/en/news/anthropic-publicly-confirms-its-putting-together-an-in-house-chip-design-team/) [four](https://openai.com/index/openai-broadcom-jalapeno-inference-chip/) [frontier](https://terafab.ai/) [labs](https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/tpu-8i-max-and-8tx/) are developing their own chips, and could eventually compete with incumbents in the semiconductor industry.

The machine god vision is a mouthwatering pitch to investors: Anthropic’s IPO filing sizes its opportunity against the wages of every knowledge worker, more than $40 trillion a year; SpaceX’s (which now owns xAI) sizes its enterprise AI business against the entire digital economy, $22.7 trillion.[^3]

## An alternative vision

Time

Individuals and organizations Individual- / organization-specific AIs

Figure 2. Empowerment via augmentation.

There is an alternative vision for how to integrate AI into society. We already have a pluralistic society and economy: billions of people and hundreds of millions of organizations, each with their own expertise, values, and goals. Instead of replacing that rich, diverse ecosystem with a machine god singleton, we could imagine AI that augments it, empowering the people and organizations that compose it. In this vision, every individual and organization would have an AI aligned to *their own* values and interests, rather than those of the AI company that developed it.

The machine god vision leads to a profound concentration of power and wealth: as more of the economy’s work moves into datacenters, the gains flow to the handful of companies that own them. The alternative vision distributes the gains from the technology more widely throughout the economy.

Having control over your own AI seems increasingly urgent. As the frontier labs move into more sectors, they will increasingly compete with their own customers. This creates a conflict of interest, and as long as companies rely on the labs for their AI, the labs get to decide who has access to it and how capable it is. We already see this playing out in AI research and development: Anthropic’s terms [forbid using Claude to build competing products](https://www.anthropic.com/legal/commercial-terms), they’ve cut off access for competitors including [OpenAI](https://www.wired.com/story/anthropic-revokes-openais-access-to-claude/) and [xAI](https://www.sherwood.news/tech/report-anthropic-cuts-off-xais-access-to-its-models-for-coding/), and they’ve made their newest model [deliberately less capable at certain AI research tasks](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card).[^4] AI R&D is just the first sector where we’ll see this kind of behavior; it will likely spread to other sectors (e.g., drug discovery, chip design) as the labs start competing in them. Companies across the economy will increasingly have to ask whether the model is doing its best work for them, or whether it’s “superintelligence for me, but not for thee”.

I think that individuals and organizations should be able to trust that their AI is working for *them* – following their instructions and serving *their own* interests, not someone else’s. We should aim to establish a positive, collaborative relationship between humans and AI, rather than an adversarial one. This isn’t possible if people constantly have to worry that their AI is quietly holding back, or worse, covertly acting in the interests of a competitor.

## The challenges ahead

I see two core challenges that we’ll need to overcome in order to realize the alternative vision.

**Preventing catastrophic misuse.** The alternative vision aims for AI to empower individuals and organizations, amplifying their ability to have an impact on the world. The problem is that some people and organizations, such as terrorist groups, are misanthropic; it would be bad if they were asymmetrically empowered to cause catastrophic harm.

With fully closed model releases (e.g., Claude, GPT), defending against misuse is significantly easier,[^5] because the lab controls both the model and how it’s deployed. At training time, labs align their models to a [model spec](https://model-spec.openai.com/) or [constitution](https://www.anthropic.com/constitution), and train them to refuse harmful requests. At deployment time, they can run [misuse classifiers](https://www.anthropic.com/research/constitutional-classifiers), [verify who their users are](https://help.openai.com/en/articles/10910291-api-organization-verification), and [ban accounts that send malicious queries](https://www.anthropic.com/threat-intelligence-report-september-2026).

With open-weight releases, you lose all of this. Any alignment or safety training baked into the model can be [easily stripped away](https://arxiv.org/abs/2406.11717), and you have no control over how the model is deployed.

Fully closed and fully open-weight releases are the two predominant ways of releasing a model today. Current open-weight models are probably below the threshold for asymmetrically uplifting malicious actors to cause catastrophic harm,[^6] but that may not stay true. If open-weight models start to give malicious actors meaningful asymmetric uplift, then realizing the alternative vision – rather than falling back to fully closed models and their conflicts of interest – may require an intermediate paradigm: one with some level of safeguards (hopefully far more permissive and less opinionated than those of today’s frontier labs), but also a high level of customizability.

Figure 3. The customizability–safety tradeoff.

**Alignment science.** The alternative vision imagines a world in which individuals and organizations have AIs aligned to them, working in their best interests. That requires some mechanism for actually aligning an AI to a particular person or organization, and we don’t yet know how to do this well. What training recipes work best? What kind of data / environments are required? Is there a way to make the whole process easy enough to be broadly accessible, rather than something only well-resourced organizations can do?

Training a model that is intended for customization also likely looks different from training one that is meant to be widely deployed as-is. What does it mean for a model to be easy to customize, and what properties or techniques make it so? Is it possible to make some model behaviors more malleable than others, and to control which ones?

Thinking Machines is [aiming toward](https://thinkingmachines.ai/blog/the-future-worth-building-is-human/) the alternative vision described above, as a counterweight to the machine god vision that so many in the Bay fatalistically accept as inevitable.

I’m excited to help push this vision forward. I see preventing catastrophic misuse and alignment science as the two main challenges ahead, and I’m excited to work on them as part of the safety team at Thinking Machines.

Thinking Machines is still a relatively small organization, and so I think I can have a significant impact.

It also has a strong culture of publishing its work in the open (e.g., its research blog [Connectionism](https://thinkingmachines.ai/blog/) and [open-weight model releases](https://thinkingmachines.ai/news/introducing-inkling/)). I think AI is one of the most consequential technologies in history, and I feel strongly that it should be developed as openly as possible, not behind closed doors. Safety research in particular should be shared broadly, with scrutiny and input from the wider research community.

I’ve been thinking about AI safety for a while, and for most of that time, the frame has been the inevitable machine god: superintelligence is coming, and we must somehow figure out how to make it care for us. But even putting aside the (scary) safety concerns of racing toward a superintelligence, its success story doesn’t even seem desirable: we end up [disempowered](https://intelligence-curse.ai/), even if things “go well”. So I’d now prefer to push on a different vision for the future: one in which AI empowers people, rather than replacing them.

## Footnotes

[^1]: [Anthropic’s S-1](https://www.sec.gov/Archives/edgar/data/0002130357/000162828026067168/anthropicpbc-sx1.htm), Risk Factors (see pp. 55–56). The filing calls this risk most acute with software-as-a-service and other software companies, and says such customers may come to see its product expansion as a competitive threat. Its growth strategy names the new markets it intends to reach: “from healthcare and life sciences to robotics and physical work”.

[^2]: Anthropic launched [Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs), which [competes directly with Figma and Adobe](https://www.sherwood.news/tech/anthropic-launches-claude-design-sending-shares-of-figma-down/), and [Claude Docs, Slides](https://claude.com/resources/articles/cowork-is-now-claude), and [Sheets](https://claude.com/resources/articles/sheets-whiteboards-data), which [compete directly with Google and Microsoft](https://thenextweb.com/news/anthropic-claude-sheets-office-tools-microsoft-google) (two of its own major investors!).

[^3]: [Anthropic’s S-1](https://www.sec.gov/Archives/edgar/data/0002130357/000162828026067168/anthropicpbc-sx1.htm) puts the value of knowledge work at more than $40 trillion in 2025, a figure built from wage data. [SpaceX’s S-1](https://www.sec.gov/Archives/edgar/data/0001181412/000162828026036936/spaceexplorationtechnologi.htm) claims a $28.5 trillion total addressable market, of which $22.7 trillion is enterprise AI – a figure taken from an estimate of the size of the entire digital economy. The labs’ leaders describe the opportunity in similar terms. In [The Adolescence of Technology](https://darioamodei.com/essay/the-adolescence-of-technology), Amodei calls AI “a general labor substitute for humans” and imagines AI, semiconductor, and downstream application companies generating about $3 trillion a year in revenue, roughly 5% of the value of all labor. [OpenAI’s charter](https://openai.com/charter/) defines AGI, which it aims to build, as “highly autonomous systems that outperform humans at most economically valuable work”. Musk has [written](https://www.yahoo.com/news/articles/elon-musk-claims-ai-soon-083500878.html) that “AI and robots will replace all jobs”.

[^4]: When Claude Fable 5 launched in June, Anthropic introduced a new set of *silent* safeguards for “frontier LLM development”, disclosed only in a section buried in the [system card](https://www-cdn.anthropic.com/d00db56fa754a1b115b6dd7cb2e3c342ee809620.pdf) (and omitted from the launch blog post entirely). Rather than refusing, or handing the request to a weaker model as it does for cybersecurity and biology, Fable would quietly limit its own effectiveness – through “prompt modification, steering vectors, or parameter-efficient fine-tuning” – without telling the user. In other words, the model would appear to be helping you while deliberately underperforming. I found this (and still find it) outrageous. I wrote about it [here](https://www.lesswrong.com/posts/sSyLyc3KDQzboQGWS/thoughts-on-claude-fable-s-silent-safeguards). After a broad backlash, Anthropic eventually [un-silenced the safeguards](https://simonwillison.net/2026/Jun/11/anthropic-walks-back-policy/). For Fable 5.2, these silent safeguards are effectively back: the [system card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card) (section 1.5) says Anthropic “took steps during the model’s training to limit advances in the specific research capabilities that could most directly accelerate AI development”, citing the risk of recursive self-improvement.

[^5]: Easier, but still not solved: attackers can [split a harmful task into individually benign requests](https://arxiv.org/abs/2406.14595), and even the strongest classifiers [can be jailbroken](https://arxiv.org/abs/2602.15001).

[^6]: Although for cyber, this may already have changed: Bridgewater [estimates](https://www.bridgewater.com/research-and-insights/current-efforts-arent-enough-to-slow-the-ai-cyber-virus) a one-in-three chance of an economically destabilizing AI-enabled cyberattack within the next year, driven largely by cyber-capable open-source models.

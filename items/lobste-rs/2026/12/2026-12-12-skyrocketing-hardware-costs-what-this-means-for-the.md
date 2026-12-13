---
title: 'Skyrocketing hardware costs: What this means for the Wikimedia communities in 2027 and beyond'
link: https://diff.wikimedia.org/2026/12/11/skyrocketing-hardware-costs-what-this-means-for-the-wikimedia-communities-in-2027-and-beyond/
source: lobste-rs
published: 2026-12-12T09:20:25Z
updated: 2026-12-12T09:20:25Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- diff.wikimedia.org via nemoralis
labels:
- hardware
- infrastructure
- main page (en)
- technology
- web
- wikimedia foundation
summary: Comments
content: extracted
html: 2026-12-12-skyrocketing-hardware-costs-what-this-means-for-the.html
remote_preview:
  url: https://diff.wikimedia.org/wp-content/uploads/2021/07/1-1024px-Wikimedia_Foundation_Servers_2015-54.jpg?fit=1024%2C683
  alt: Fisheye image of Wikimedia Foundation servers
---

[![Fisheye image of Wikimedia Foundation servers](https://diff.wikimedia.org/wp-content/uploads/2021/07/1-1024px-Wikimedia_Foundation_Servers_2015-54.jpg?w=1024)](https://diff.wikimedia.org/2021/07/23/june-2021-data-center-switchover/1-1024px-wikimedia_foundation_servers_2015-54/)\
A fisheye image of Wikimedia Foundation servers

If you have tried to buy any advanced electronic device recently – smartphone, game console, laptop – you have likely already experienced the [great sticker shock of 2026](https://www.bbc.co.uk/news/articles/cd95k584pzqo). The unfortunate reality is that hardware prices have skyrocketed over the past year because of a [global shortage of memory chips](https://en.wikipedia.org/wiki/2025%E2%80%93present_global_memory_supply_shortage), [processors](https://www.pcworld.com/article/3099837/cpu-shortages-loom-as-pc-makers-scramble-for-chips.html), and [data storage components](https://www.howtogeek.com/dont-count-on-hdds-to-save-you-from-rising-storage-costs/) driven by the rise of AI data centers. The impact has been wide-ranging for technology organizations, and the Wikimedia Foundation is no exception.

**Our hardware costs have tripled since December 2025 with no sign of easing in the near future.** At the same time, [costly bot and scraper traffic is straining our infrastructure](https://diff.wikimedia.org/2025/04/01/how-crawlers-impact-the-operations-of-the-wikimedia-projects/). This has had a significant impact on the Foundation’s budgeting – investment in the technology behind Wikipedia, including the staff needed to support our open source software, is already [about half the Foundation’s overall budget](https://meta.wikimedia.org/wiki/Wikimedia_Foundation_Annual_Plan/2026-2027/Budget_Overview). Although we have implemented measures to mitigate these technological and financial pressures, we expect these escalating costs to have more far-reaching implications for Foundation spending in the coming years.

## A rapidly moving target

People often find it surprising that a non-profit of our size, with one of the [Top 10 websites in the world](https://www.visualcapitalist.com/ranked-worlds-40-most-visited-websites-2026/), hosts all of its projects on its own servers – approximately 2,500 of them – rather than paying a cloud services provider to host them on our behalf. This approach has both kept costs down and allowed us to uphold our core commitment to user privacy. Even with the rapid growth of Wikipedia in more than 300 languages alongside Wikimedia Commons and [other projects](https://wikimediafoundation.org/what-we-do/wikimedia-projects/), for many years our hardware budget remained relatively stable. For the last couple of years, we have spent $4 to $5 million annually on hardware purchases alone, now rising to $13 million this fiscal year, with costs likely increasing further in the future. This is in addition to all the [other operating costs](https://en.wikipedia.org/wiki/Wikipedia:Internet_hosting_costs) related to maintaining infrastructure – from rackspace, power and cooling, and network connectivity, to the staff that runs our data centers, infrastructure, software, and services.

We now face a new reality: In a world where even large, for-profit companies are struggling to compete with global tech giants for hardware components, the Wikimedia Foundation is also having to allocate a greater proportion of our budget toward infrastructure. “Ongoing price increases have meant that the goal posts for budgeting keep shifting rapidly,” explains Marzanne Collins, Director of Program Management at the Wikimedia Foundation.

Catching up to a moving target has become even more challenging as AI bot and scraper traffic has driven up costs over the last two years. Even with [improved filtering to block abusive traffic](https://diff.wikimedia.org/2026/03/26/quo-vadis-crawlers-progress-and-whats-next-on-safeguarding-our-infrastructure/), we still see periodic [spikes in automated traffic](https://diff.wikimedia.org/2026/10/05/openai-rogue-agent-activities-found-on-wikimedia-projects/) that threaten to consume a disproportionate share of resources. “Managing those spikes in bot traffic and protecting our infrastructure often requires human intervention,” says Mark Bergsma, Vice President of Site Reliability Engineering and Developer Experience, Wikimedia Foundation. “This is disruptive for our staff, takes time away from other tasks, and can occasionally result in slowdowns or outages. Having enough hardware to anticipate and respond to spikes is critical to maintaining reliable and resilient services for our readers and editors.”

## Expanding support for contributors

Beyond maintaining the status quo – keeping our existing Wikimedia projects up and running – we are also prioritizing how we support our volunteer communities and make our sites more attractive for readers through better infrastructure.

To support our volunteers, the Foundation has an ambitious schedule of new features to be developed, tested, and released across Wikimedia projects. These include [Community Wishlist requests](https://meta.wikimedia.org/wiki/Community_Wishlist), as well as features to [engage new readers](https://diff.wikimedia.org/2026/03/10/engaging-and-reengaging-wikipedia-readers/) and encourage newcomers to start editing, with guardrails. As new features are added, we will continue to need to grow our underlying infrastructure and add more server capacity.

The Wikimedia Foundation is also working on new initiatives to make LLMs available to trusted community developers, hosted on our infrastructure, to support the [responsible use of AI](https://wikimediafoundation.org/news/2025/04/30/our-new-ai-strategy-puts-wikipedias-humans-first/). For example, a small group of volunteers have been trying out [AI Source Verifier](https://en.wikipedia.org/wiki/User:Alaexis/AI_Source_Verification), to assist with checking whether a cited source actually verifies the claims made in a Wikipedia article. We want to make the platform available to more community members for similar projects – but again, all of this will require more server capacity and hence more hardware (in this case also including GPUs).

## New playbook, same commitment

There is no magic wand that will solve the hardware conundrum now faced by every organization that needs to buy and run servers. Unlike technology companies, the Wikimedia Foundation can not simply turn to investors to raise another funding round to pay for them.

Over the last two years, we have implemented strategies to manage costs, such as adding other suppliers and streamlining server configurations to allow us to buy more in bulk. We have purchased equipment up front to secure pricing ahead of further increases, and substituted alternative components that are less constrained in supply. We are also taking a closer look at which equipment we could be using over a longer period of time, as well as which servers are best retired earlier.

As we look to the future, we will need to manage operational risk carefully, as we further consolidate hardware and increase efficiency with more extensive use of containerization and server virtualization where possible. We are also exploring potential strategies to use hardware to support mission-critical tasks within the first few years of implementation and then switch to less critical tasks during their last years of life.

While the landscape today is in some ways unrecognizable, there is also a sense that we have been here before. Over the years, and especially in the earlier years of the project, there have been many instances when our Site Reliability Engineers have been called upon to help [“MacGyver”](https://en.wikipedia.org/wiki/MacGyver#Cultural_impact) our way out of situations in which our servers had been stretched to capacity.

The scale and enormousness of these challenges will require ingenuity from all of us. While Wikimedia Foundation’s technology investments over the last three years have meant that we are in a much stronger position to plan and manage growth and risk, skyrocketing costs and increased strain on Wikimedia’s infrastructure pose a new level of challenge to the future of the projects. Navigating this new landscape will require collective problem solving as we work to protect the future of the incredible knowledge resource we’ve built together for the world.

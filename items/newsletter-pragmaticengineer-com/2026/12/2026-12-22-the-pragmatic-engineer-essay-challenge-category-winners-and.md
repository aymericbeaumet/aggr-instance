---
title: 'The Pragmatic Engineer essay challenge: category winners and essays worth reading (Part 2)'
link: https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2
source: newsletter-pragmaticengineer-com
published: 2026-12-22T15:35:03Z
updated: 2026-12-22T15:35:03Z
first_seen: 2026-12-22T18:12:58.131718624Z
authors:
- Gergely Orosz
summary: Building software factories, organizational change from the inside, & reflections from veteran software engineers – plus links to 36 more essays by hands-on software professionals
content: extracted
html: 2026-12-22-the-pragmatic-engineer-essay-challenge-category-winners-and.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!xMvD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac3c42d3-5a39-4c70-b49a-b91174d500d9_1600x852.png
---

Building software factories, organizational change from the inside, & reflections from veteran software engineers – plus links to 36 more essays by hands-on software professionals

Before we start: the lineup for [The Pragmatic Engineer Summit](https://www.pragmaticsummit.com/) is 95% complete. Newly confirmed speakers include Nicole Forsgren (lead author of DORA, SPACE and Accelerate, previously [on the podcast](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole)), Theo Browne (the creator of T3 Code), Will Larson (CTO, author and [recent podcast guest](https://newsletter.pragmaticengineer.com/p/the-revised-rules-of-engineering)), and Will Wilson (I did a [deepdive on his multiverse debugger](https://newsletter.pragmaticengineer.com/p/antithesis) and Antithesis in 2024).

Longtime newsletter readers or podcast listeners speakers will no doubt be familiar with most speakers as nearly all of them have been part of the newsletter, podcast – or both!

[![](https://substackcdn.com/image/fetch/$s_!Wt6q!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcd4198a4-2b3e-4593-844b-cdde2c6a737f_2048x1651.png)](https://substackcdn.com/image/fetch/$s_!Wt6q!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcd4198a4-2b3e-4593-844b-cdde2c6a737f_2048x1651.png)

*An exceptional lineup: The Pragmatic Summit 2027, San Francisco, on Wednesday, 10 February. [The full list](https://www.pragmaticsummit.com/)*

*This year, tickets are going faster than they did last year, and about 75% of the tickets are already sold. [Apply to attend.](https://www.pragmaticsummit.com/)*

[Apply to attend](https://www.pragmaticsummit.com/)

Recently, I marked The Pragmatic Engineer’s fifth birthday with an essay contest, inviting software engineers to write about how things in their job and industry-wide have changed with AI tools, since around 2024. Many more of you sent in essays than we expected, and we received nearly 100 high-quality articles from hands-on tech professionals. The $10,000 cash prize was eventually won by Neil Kakker for his ‘[How software engineering changed: a tale of two eras](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge)’.

Other essays also won in six categories, each receiving a $2,500 prize, and everyone who took part received a gift from The Pragmatic Engineer team. A few weeks ago, [we covered the three](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge) winners in the categories of ‘[What happens when AI writes all the code?’](https://newsletter.pragmaticengineer.com/i/226374821/1-what-happens-when-ai-writes-all-the-code), ‘[Stories from solo builders](https://newsletter.pragmaticengineer.com/i/226374821/2-essays-by-solo-builders-and-tiny-teams)’ and ‘[Reflections on AI](https://newsletter.pragmaticengineer.com/i/226374821/3-reflections-on-ai)’.

Today, we focus on the other three categories:

1. **Building the software factory**. Devs working at small and large companies described putting together custom-built ‘software factories.’ *The winning piece is [Escaping the no-code platform by building a software factory](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/) by CTO Cate Huston*

2. **Organizational change from the inside**. Unsurprisingly, AI is causing large changes inside of companies and tech teams: not just for ‘traditional’ teams, but also AI-native ones! *The winner is [Working with clay: from GitHub to Bluesky in the year AI took over my workflow](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay) by software engineer Brittany Ellich*

3. **Reflections from veteran engineers**. Experineced engineers who don’t rush to benefit technologies often assess both the upsides and downsides with lots of clarity, and we found several essays to do just this. The winning essay is [Tales of an old programmer in a changing software](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing) field by CodeScene founder *Adam Tornhill.*

*The bottom of this article could be cut off in some email clients. [Read the full article uninterrupted, online.](https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2)*

[Read the full article online](https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2)

A good chunk of essays covered the topic of building ‘software factories’; tools, processes, and workflows of agents generating software in ways that weren’t possible before AI.

*Edited excerpt from [Cate Huston’s essay](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/). Cate is CTO of [Twill](https://www.withtwill.com/) (a recruitment startup built on top of referrals), as well as cofounder of [DRI Your Career](https://www.driyourcareer.com/), and is a former engineer and engineering leader at Google, Automattic, and DuckDuckGo.*

As engineers, we plan what we build and also factor in some time to maintain it. Things like Incidents and bugs require a second roadmap which we don’t write down, except when explaining why the first roadmap wasn’t fully delivered!

We’ve all seen the news about Meta’s plan to replace staff with AI, and how it was scaled back. The company’s own data shows that while code changes to internal platforms and infrastructure went up 220%, there was only a 36% increase in changes reaching users. That’s comparable to the increase in major incidents of 40%, while time spent on firefighting such incidents went up by 70%. ([Reuters special report, Katie Paul and Jeff Horwitz](https://www.reuters.com/investigations/mark-zuckerberg-had-bold-plan-replace-meta-staff-with-ai-heres-how-it-imploded-2026-08-26/))

So, it seems that increasing output is not the problem. The real challenge is to turn increased output into business value and that leads us to the topic of guardrails. I’ve been hearing this word a lot, but it rarely includes a definition. Here’s mine.

**‘A guardrail is a way to prevent problems.’**

This is intentionally broad because what constitutes a sensible guardrail varies. We’re talking about them a lot because this has changed so much in the agentic era.

[![](https://substackcdn.com/image/fetch/$s_!xMvD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac3c42d3-5a39-4c70-b49a-b91174d500d9_1600x852.png)](https://substackcdn.com/image/fetch/$s_!xMvD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac3c42d3-5a39-4c70-b49a-b91174d500d9_1600x852.png)

Month-end snapshots of the Twill repo

[![](https://substackcdn.com/image/fetch/$s_!_Bg1!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5d236ed7-0d02-43f0-b8f8-855e46eb7301_1600x1108.png)](https://substackcdn.com/image/fetch/$s_!_Bg1!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5d236ed7-0d02-43f0-b8f8-855e46eb7301_1600x1108.png)

Merged PRs, Apr-Sep 2026: Note how PRs with guardrails included kept going up

Before, the discipline was this: you found a bug and wrote a test so it wouldn’t come back. Good practice. Now, I do that and then ask: how do we guard against this class of problem? Because competent humans rarely make the same mistake twice. AI will make the same mistake endlessly.

Making a class of issues ‘impossible’ is not cheap. This is why we didn’t used to do it and relied on the incident postmortem and code review, and the visceral shared memory of the team about that time we messed up. Nowadays, a minor bug spawns five-plus follow-ups – graduated solutions of increasing complexity.

**The evolution of the factory.** Here’s the arc of how it went.

[![](https://substackcdn.com/image/fetch/$s_!A44z!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F42e4b8cc-2aa2-4d30-9b60-acdbf22bd193_1536x1311.png)](https://substackcdn.com/image/fetch/$s_!A44z!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F42e4b8cc-2aa2-4d30-9b60-acdbf22bd193_1536x1311.png)

PRs merged per month within Twill, with 2x engineers, and 1x intern in July and August

In September, fixes made up more than a third of merged PRs, which includes polish and iteration on things we’d just shipped, as well as bugs.

In the end, my answer to the question of what percentage of output should be guardrails is around a third. This was my intuition and it aligns with the data. Note that this isn’t human time because so much of this work is quite mechanical.

**Operational costs**: In September, our CI spend was higher than our AI spend, in part thanks to the Max subscription, which wouldn’t have been the case on API metered usage. Also a factor was the ability to run the factory during quiet periods – like weekends and overnight – when we don’t need tokens for everything else and CI provides guardrails while humans are resting.

I like to split our running costs into base and velocity costs. ‘Base’ is the cost of running the platform; we’re paying that either way. ‘Velocity’ costs are a function of output, so they should look like good value against what we’ve delivered for the business. August was our first full month of being live, and velocity cost (excl. Claude) made up around half of the base.

The number of guardrails is not the goal, reliable software is the desired outcome; everything needs to add value. I check at least monthly that this is the case.

*[Read the full essay](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/) for more details on how Cate and a small team built this factory, how they operate it, and how to “retrofit” factories for existing teams:*

[Read the full essay](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/)

Essays we especially enjoyed reading and learning from in this category:

- **The software factory at a 10-person, AI-native startup:** ‘[Speed without the Scale](https://www.aarden.com/blog/speed-without-the-scale)’ by Jasper Croome, founding CTO at [Aarden](http://aarden.com/), an AI-native ‘land intelligence’ startup for US land. A summary of how a team of 12 (of whom four are software engineers) ships 300+ PRs per month. An in-depth explanation with diagrams, and descriptions of technical decisions on monorepos, infrastructure-as-a-service (IaaS), agentic code reviews, and more. [Read the full essay](https://www.aarden.com/blog/speed-without-the-scale)

- **When code is cheap, judgement becomes the job**: a dive into [how development has changed at a 21-engineer company](https://swizec.com/blog/when-code-is-cheap-judgement-becomes-the-job) by Swizec Teller, who works as a software engineer at biotech startup [Plasmidsaurus](https://plasmidsaurus.com/), and is also the author of [Scaling Fast](https://www.scalingfastbook.com/). AI writes 97% of Swizec’s code, a good part of the job is reviewing, and Swizec keeps building tools to have more PRs auto-reviewed and auto-merged. He concludes: “we all work like staff+ engineers now.” [Read the full essay](https://swizec.com/blog/when-code-is-cheap-judgement-becomes-the-job)

- **The reality of ‘brownfield’ engineering at Dolby Laboratories**: ‘[Brownfield engineering with AI agents at Dolby OptiView](https://l1minal.substack.com/p/brownfield-engineering-with-ai-agents)’ by engineering manager Daniel Dallos. An interesting story about how a mature engineering team uses AI while working on a cross-platform video player SDK. Two agents write two plans and engineers keep reviewing and approving all the changes. It’s a useful read for anyone without the luxury of building a software factory from the ground up. [Read the full essay](https://l1minal.substack.com/p/brownfield-engineering-with-ai-agents)

- **Building a software factory at a five-person company:** ‘[Learnings from building productivity tools at Aviator](https://www.aviator.co/blog/dev-productivity-tools-ai/).’ The author Ankit Jain is cofounder and CEO of this dev productivity tools startup and documents the journey of the team building their own ‘software factory,’ including a failed AI product called Runbooks (a spec-driven multiplayer framework).

- **AI-native engineering at an AI-native startup**: ‘[How software engineering is changing at Headstart](https://substack.com/home/post/p-222190218)’ by Nicole Hedley, who’s cofounder of the company. As an applied AI services company, Headstart has written more than 90% of its code with AI since 2024, but Nicole insists AI is still not as good at code review as human devs.

- **When AI writes 100% of the code:** ‘[We don’t need more dashboards](https://adilet.fyi/blog/software-changes)’ by Adilet Gaparov, founding engineer at Orbito AI, a 17-person AI startup, headquartered in Madrid, Spain. An overview of Ada, the team’s software factory, plus a look at why they build their own support ticket system.

Do give these other essays by readers a peek:

- **[CI as the bottleneck at 2,000 PRs per week](https://effortless.sh/solving-the-halting-problem/)** by Steven Zimmerman, founder of EffortlessMetrics, which is a consultancy that helps teams find and automate workflow problems.

- **[The reality of factories at very small startups](https://www.connsulting.io/blog/the-evolution-of-software-engineering)** by Brian Conn, a builder at a consultancy helping engineering organizations to adopt AI. Brian works with startups of 3-7 engineers and shares observations such as human code reviews becoming less common.

- **[Designers pushing pull requests at DocuSign](https://medium.com/@abhishekchaturvedi_74630/do-i-still-need-to-understand-the-code-de0d2f0ef146)** by Abhishek Chaturvedi, Fellow at Docusign. Abhishek built an internal cloud coding agents which designers at the company used to send 80 PRs during a ‘Fix-it day.’

- **[Non-engineers authoring Claude Code Skills](https://miro.com/blog/build-the-builder/)** by Theresa Fruhwuerth, Senior AI Engineer at Miro: building tools for non-engineers to create more with AI.

- **[AI adoption at Gradient Labs](https://gradient-labs.ai/blog/trust-the-team-not-the-process-how-ai-adoption-evolved)** by backend engineer Irina Bednova. A story about how AI usage spread organically without a mandate at a startup building tools for regulated industries.

- **[AI tools on a budget](https://medium.com/@manolov.vasil/how-software-engineering-is-changing-4e545fc95083)** by Vasil Manolov: an overview of building new AI tooling on a budget of around $30/month.

- **[Five ways to review less and verify more](https://makimo.com/blog/how-i-learned-to-review-less-and-verify-more/)** by Michał Moroz, founder of software consultancy, Makimo.

- **[Determinism is the missing piece of AI-native software development](https://www.linkedin.com/pulse/determinism-missing-piece-ai-native-software-sinisha-djukic-ibfpf/)** by Sinisha Djukic, GM at Bosch Digital.

- **[How software engineering changed inside of Ren Systems](https://jangiacomelli.com/blog/how-is-software-engineering-changing/)** by backend lead Jan Giacomelli. Investments in codebase standardization, custom linting and AI code review.

The next category of essays documents the ways in which software engineering work has changed inside companies, and how engineers feel about it.

[Brittany Ellich](https://bsky.app/profile/brittanyellich.com) is a product engineer at Bluesky, who also spent four years at GitHub. An edited excerpt from [her essay](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay):

GitHub was an interesting place to learn to use AI. The model-agnostic approach to GitHub Copilot meant I had a lot of opportunity to experiment with outcomes from different models. Working in billing, I had a lot of understanding around how much Copilot I used compared to other people at my organization and beyond. And I had access to dogfood a lot of tools before they were available to the public, which meant I had a lot to say about them in blog posts and conference talks. By the end of 2025, I was fully AI-pilled and very interested in learning how other developers were using AI to expand their development capabilities.

When I left GitHub in May this year, going to Bluesky to work on AI for the Atmosphere ([Bluesky’s network](https://atmosphereconf.org/)) felt like an unbelievably perfect fit. I was delighted by the opportunity to work on something bigger than myself, and to go to a smaller company of very AI-engaged engineers and have a much larger impact compared to being one of thirty engineers in billing at GitHub.

I began as a product engineer; I’ve always been a very [product-minded engineer](https://blog.pragmaticengineer.com/the-product-minded-engineer/) and passionate about being good at more than one thing.

**With AI advancement being where it’s at, now is a great time to expand your skillset so you aren’t dependent on a single thing that can be replaced overnight by AI.** Despite much doomerism and science fiction about the future of AI, no one actually knows what the future is going to look like. AI could easily make major breakthroughs in any skill set, and if it’s one that you’ve become an expert in, then you will likely be out of a job.

It’s not enough to build great software anymore. You have to also get involved in infrastructure, or product, or marketing, or sales. You need more than one skill to be competitive in a world where any one of those skills can be easily made redundant.

**Getting up to speed in a new area without any background in it is now easier than ever.** I had never worked for a social media company before Bluesky, and trust and safety (T&S) work was completely new to me before this role. T&S is a small but very important part of my job. It means preventing folks from using our tool for harassment, illegal content, or just generally doing things they shouldn’t be able to.

I relied on learning with AI, generating data to experiment, and testing the new T&S methods I put in place to understand how well they were working. There’s no way I could have done what I did on the T&S side of the product without using AI to get me there.

I’m not saying there isn’t room for experts in a world where AI is dominant; experts are extremely helpful during the times when you need to quickly understand the risks and what’s at stake, but there are likely to be a lot more generalists than specialists in the world, meaning that being able to quickly take advice or input from someone specializing in a particular role and turn that into actual work to be done is a critical skill.

**I don’t think large teams make sense anymore when engineers are building with AI.** When I was leaving GitHub and still had regular code review sign-offs, and was working at a much slower pace, I realized that there were a lot of people working in one space on my team. You just don’t need that many people to get things done – in many cases it can even become a hindrance.

This realization sucks. I don’t want to grant any weight to claims about being able to cut a workforce by some double-digit percentage due to AI, but I think it’s actually true, which is also why it’s important to work harder now than ever.

The good news is that I think there is a lot of latent demand for software. I’m still hopeful that the overall number of software jobs is not going to reduce. It just means that there may be fewer giant mega-corporations, and more folks working at smaller companies. Having made that switch recently, I can say it’s pretty nice.

**Being AI-pilled is exhausting**. With all the positivity around AI, I think it’s also important to be realistic about what it means day-to-day. Being an extremely AI-pilled developer is exhausting: re-rolling my development setup constantly, context switching between many things at a time, and taking on a lot of responsibilities outside of my normal development work is a lot, and I’m pretty tired.

Building on AI requires a lot of security learning and guardrails that I quite frankly have never been that interested in learning, like building isolated test environments to work from. It invokes an always-on culture that I still don’t think that I’ve mastered. My job is all over the place. Some days I’m planning new features, other days I’m planning communications for our app, and other days I’m interviewing users and providing support for our product. My workday is much less predictable than it used to be, and while it’s intellectually stimulating and I feel challenged in a very satisfying way, it’s also exhausting.

Trying to stay competitive in this world is hard, and there’s a solid chance my theory of trying to expand my skillset and be more of a generalist could be wrong.

**It’s also such an uncertain time economically, politically, and socially.** I have kids; what the hell are they going to be doing for work in a decade from now, what should I be encouraging them to explore? Maybe STEM will truly be left up to the robots and I should actually be encouraging them to follow their artistic passions as that may be the only option available when they become adults.

We’re all just making our best guesses on what the future will be. Some will be right, but that’s really more about luck than anything else. If there’s one thing I’ve learned from my meandering path through my career, it’s that doing a larger variety of things has led to more opportunities. When you do lots of things outside of building software, like writing, speaking, or drawing silly comics, it gives you an additional skill set that can help set you apart from others. So, I suppose that’s the advice for my kids: do lots of different things and follow what sparks joy. Don’t get stuck doing just one thing because you never know when that one thing won’t be enough anymore.’

[Read Brittany’s full essay](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay) for more details on how the Bluesky team operates, and why she believes it’s more important that the app she builds is “good”, rather than how much or how she uses AI.

[Read the full essay](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay)

Other essays in this category that we enjoyed:

- **More AI does not mean fewer engineers**, according to Staff Performance Engineer, Jacob Groß, in his essay ‘[How software engineering is changing at Framer](https://kurtextrem.de/posts/engineering-at-framer).’ In 2025, Framer froze hiring because AI had increased the number of PRs produced. But the PRs got more complex and turnaround time actually went up. While writing the code became faster, reviewing it did not. [Read the full essay](https://kurtextrem.de/posts/engineering-at-framer)

- **Hand-written code fading out at Mercedes-Benz**. In ‘[How software engineering is changing at Mercedes-Benz](https://paulo-aragao.com/post/ai-software-engineering-mercedes-benz/),’ senior software engineer Paulo Aragao summarizes practices like responsible AI usage and AI initiatives. He also writes about things like fear of missing out, isolation, and being overloaded by documentation.

- **The case for adding friction to an AI-native startup**: in the piece ‘[The game hasn’t changed, even if the way we play has](https://arthurshi.bearblog.dev/the-game-hasnt-changed-even-if-the-way-we-play-has/)’, Arthur Shi, founding engineer at [Monaco](https://www.monaco.com), an AI-native sales and revenue startup headquartered in San Francisco, gets into how nearly all code is AI-generated, but earlier this year, a series of incidents plagued the transition to using AI.

- **“No more hand-written code” by mandate**: ‘[A good day’s work looks different now](https://junaid.foo/posts/good-days-work)’ by Junaid Rahim, Software Engineer at dbt Labs. In January this year, the company’s founder mandated that new systems cannot include hand-written code. Junaid recalls the transition was pretty rough, and we appreciate his honesty on both the good and the bad. [Read the full essay](https://junaid.foo/posts/good-days-work)

- **An initial AI skeptic recounts how AI adoption went** in ‘[How software engineering is changing at machtfit](https://medium.com/@diptigautam/how-software-engineering-is-changing-at-machtfit-e1f804ecbcc5).’ Dipti Gautam is a software engineer at Berlin-based B2B platform, machtfit. Dipti was the last on a team of seven to adopt agentic coding, and takes stock of what has gotten better or worse. [Read the full essay](https://medium.com/@diptigautam/how-software-engineering-is-changing-at-machtfit-e1f804ecbcc5)

Thank you to everyone who wrote the essays below about how AI is changing teams and companies; they’re fascinating case studies:

- **[From leading a 100-person team to running 4-person AI-native company](https://andyhartnett.com/blog/how-software-engineering-is-changing)**: Andrew Hartnett left his VP of Engineering job heading up a nearly 100-person org, to lead an AI-native startup.

- **[AI transformed not just coding, but also culture at Delivery Hero](https://www.linkedin.com/pulse/ai-transformed-just-coding-also-culture-sojjwal-kelkar-ijgef)**: Sojjwal Kelkar, Engineering Manager at Delivery Hero lists how engineering practices have significantly changed at the Berlin-based food delivery startup

- **[A 33-fold increase in developer speed at a Japanese company](https://qylog.vercel.app/writing/pe-essay-2026)** by Qin Yinglan, who is a software engineer at a Japanese systems integrator company. Migrating a C# payments module to Java would have taken nearly three years before AI due to the complexity, but Qin completed all the work in a single month with AI.

- **[Bringing 650 engineers into the “agentic era”](https://engleadership.substack.com/p/our-ai-transformation-journey-so)**: Adam Denenberg, EVP of Engineering at VistaPrint, shares how they achieved it, including through an eight-week bootcamp, 200+ shared skills, and more.

- **[A product company reorganizes itself around AI](https://barmac.dev/blog/how-software-engineering-is-changing/)** by Maciej Barelkowski, Senior Software Engineer at Camunda, a workflow automation platform.

- **[A company where designers also ship production code](https://www.ersin.nz/articles/travel-advisory-2026)** by Ersin Buckley, Product Engineering Lead at myWorksites, a New Zealand-based platform for coordinating roadworks.

- **[AI is still no silver bullet at AI-native companies](https://victorgram.com/blog/still-no-silver-bullet)** by Victor Gram Thomsen, cofounder and Head of Infrastructure at [Tryp.com](http://tryp.com), a Danish travel booking site using AI to create low-cost trip packages.

- **[How fintech Clair is collaborating in the agentic world](https://getclair.com/about/news/clair-collaborating-agentic-world)** by senior staff engineer Rob Ambrose at the New York-headquartered HR tech company.

- **[Non-engineers building and running production tools](https://hellorumi.ai/blog/engineering-transformation-at-taleemabad)** is the story of engineering transformation at Taleemabad, written by Chief of Agentic Staff Mashhood Rastgar. Taleemabad is an educational nonprofit in Pakistan.

We very much value the perspectives of tech professionals who have racked up years and decades of experience. This is especially true for folks who are thoughtful about adopting AI, reflect on where it works, and exercise caution about its downsides. This hard-won perspective brings the benefit of insights which aren’t available to folks who are new in the industry, or recently joined.

*Edited excerpt from [the essay](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing) by Adam Tornhill. He’s the founder of code analysis tool [CodeScene](https://codescene.com) and author of the book, ‘[Your Code as a Crime Scene](https://pragprog.com/titles/atcrime2/your-code-as-a-crime-scene-second-edition/).’*

‘Next year, I’m celebrating 40 years as a programmer. It’s an anniversary for a role that is radically different today than just a year ago. Sometime in September 2025, I wrote my final line of code by hand. I’m not planning on going back. Agentic coding has removed several traditional obstacles around intra-team coordination, as well as delivering an average speedup of 2-3x on our tasks.

CodeScene’s products are built and maintained by a small team of 10 engineers. Our core analysis engine has evolved for a decade. At the same time we’re building new products, which means we get to experience AI in two different situations: greenfield, plus a ten-year-old codebase.

**Enter agents, exit TDD**

Test-Driven Development (TDD) has been my default programming mode for 25 years. It’s been an invaluable technique for low-level design. It allows the human programmer to incrementally design code which aligns nicely with our cognition: tackle larger problems in small increments with visible progress.

For agents though, we can take larger steps. In fact, we need to take larger steps to achieve any meaningful speedup, otherwise there’s not much motivation for the significantly more challenging process that comes with AI.

Today, one agentic iteration does what would have previously spanned tens of red-green-refactor cycles with tons of small design decisions. Now, it’s all done in one sweep. So, TDD had to go.

**Beyond code reviews: enforce what you don’t inspect**

As developers, we are accountable for all code we write. AI does not change that. But we need to use our time effectively: trying to grasp generated code in detail is no longer efficient. If we tried, then we’d basically turn ourselves into legacy code maintainers, which is both wasteful and cognitively effortful.

So, I had to accept that I will no longer know every line of code. In fact, I never read all AI-generated code. But – and this is important – I make the code I do read count.

The way this works is by erecting high-level tests as human/agent abstraction boundaries. Once I’m done iterating on a plan for what I want to build, I ask the agent to generate those tests first. I spend 90% or more of my manual review time on those high-level tests.

Unlike TDD, I don’t care much about what the individual building blocks will look like. What I do care about is, a) that the code is maintainable via agents, and b) that the architecture holds up. Code maintainability is largely automated via deterministic tools like linters and code health checks via our MCP, complemented with in-house custom-built domain-specific rule extensions. This determinism is key; we don’t want to bet the future of our codebase on Claude having a good day.

**Learning from failure: adapting to uncertainty**

More specifically, it’s the inherent uncertainty in each task that determines the balance of AI-autonomy vs. human involvement.

Consider a bug fix: these are typically local and naturally constrained, so agents can lean on existing tests and the patterns established in the code. Hence, it’s enough to inspect the evidence of the fix, which means a new test case. I never check the code itself. However, I do start by requiring that the agents create a failing test case for reproducing the bug first. (This double-entry bookkeeping is a part of TDD that has survived). I’ve had several situations where the AI responded to a failing test by either deleting it, or changing the test condition to match the erroneous code. *Phew.*

Now, contrast that scenario with building a new feature. Some features are well-understood and carry low uncertainty. Here, I can usually count on agents to drive them from high-level tests in one sweep, as discussed earlier. But I have to be actively involved to define the acceptance criteria.

Still, the most interesting tasks aren’t anything like this. Our company’s competitive edge is that we base our metrics on research – the real kind with peer reviews. Innovation is motivating, but it’s also never a streamlined process. Rather, our ideas from research come with massive uncertainty and sometimes this uncertainty lies in the practicality of an idea; in almost all cases it’s about expanding our understanding of the problem itself. To learn, we must stay in the loop. Learning is an active mental process, and inspecting an LLM summary is unlikely to do the trick.

I learned this the hard way after multiple times when we had to scrap a whole branch and start over despite spending a day or more on trying to rescue a “solution” that didn’t work or nobody really understood.

**Developer experience: the unsolved agentic problem**

I’ve also noticed that agentic coding comes with a mental cost that I never experienced in the old days: decision fatigue.

This feedback loop is a feature of human problem solving and is not a problem to be solved. The challenge is that manual coding has a natural pacing mechanism, whereas agents compress that timeline. It’s a classic problem that psychologists call ‘decision fatigue’: the quality of our decisions deteriorates with continuous choices. The resultant cognitive load is real.

Consequently, I find that agentic coding is more draining than the old-school way. In fact, I can rarely sustain it for more than a couple of hours without needing an extended break. Oh, the irony: I’m complaining about too much coding time when my original problem was having too little!

To avoid getting bored, it’s tempting to embark on a second and third task in parallel, just to stay busy. This is often a mistake as agents scale, but human attention doesn’t. I try to avoid that temptation by setting a personal rule: I can have one long-running maintenance agent that I don’t need to babysit, and only one focus task that demands my attention. It’s a balance that works for me.

Coding with agents still feels like programming; it’s just harder. Agents are relentless when it comes to architectural slips and poorly captured requirements. Add in the cognitive challenges and a picture starts to emerge: agentic coding won’t mean less engineering. Rather, it will be more engineering, but at a higher level and spanning a broader skill set.

[Read Adam’s full essay](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing) for more learnings and stories such as a colleague who rewrote the company’s Python MCP server to Rust in three hours, and why Adam now thinks that merge conflicts are an architectural ‘smell’ that could indicate deeper problems.

[Read the full essay](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing)

We also recommend the essays below, which contain plenty to learn from:

- **Engineering is getting so fast that QA hiring also has to speed up**: The essay ‘[How software engineering is changing at Broadwise](https://docs.google.com/document/d/1VOyqjmzdD5Zub0IWyjhBCSB1z6h50mQWiposC0Vk7EM/edit?usp=sharing)’ is about a 70-person company in Germany that makes meeting and board governance software. Team lead, Pavlo Honcharenko, shares how after adopting GitHub Copilot agents, engineers started to ship so much faster that QA could not keep up with verifying the output. So, the company is both automating more QA flows and hiring more QA engineers. [Read the full essay](https://docs.google.com/document/d/1VOyqjmzdD5Zub0IWyjhBCSB1z6h50mQWiposC0Vk7EM/edit?usp=sharing).

- **Two years at Atlassian, through the lens of a principal engineer: ‘**[Two years of AI changed 20 years of habit](https://reflectoring.io/two-years-of-ai-changed-20-years-of-habits/),’ by Tom Hombergs, Principal Engineer at Atlassian. He gets into how work changed from 2024, to becoming “AI-pilled” today, including recent radical decisions like archiving all runbooks in order to start from scratch. [Read the full essay](https://helsachan.substack.com/p/working-at-meq-how-ai-is-changing)

- **Same team, twice the work**: ‘[The impact of AI on a small team](https://docs.google.com/document/d/1_1OW7naRpTyTEDm8myfnuXtZFh8lDpS_uCm9-fxcLY0/edit?usp=sharing)’ by Ryan Cogswell, an engineer with 30+ years of experience. Ryan works at the Minnesota-based Data Solution International (DSI), a business with a five-person dev team providing employee surveys and 360-feedback software. His essay also features data points on output, practices, and pushing the limits of multitasking. *We previously covered [Ryan’s story](https://newsletter.pragmaticengineer.com/i/159841910/2-onboarding-to-ai-engineering-as-a-software-engineer) of transitioning to an AI Engineering role.*

[![](https://substackcdn.com/image/fetch/$s_!vloo!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F532d4810-cbb3-476d-b214-ca6c9b5162c0_1544x610.png)](https://substackcdn.com/image/fetch/$s_!vloo!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F532d4810-cbb3-476d-b214-ca6c9b5162c0_1544x610.png)

*Five years of “stability” in the number of files changed: but in 2026, this metric started to visibly grow. Source: ‘[The impact of AI on a small team](https://docs.google.com/document/d/1_1OW7naRpTyTEDm8myfnuXtZFh8lDpS_uCm9-fxcLY0/edit?usp=sharing)’ by Ryan Cogswell*

More reflections from experienced engineers:

- **Building a new service in hours, not weeks:** ‘[How AI is changing software engineering at MEQ](https://helsachan.substack.com/p/working-at-meq-how-ai-is-changing).’ MEQ is a 60-person Australian company producing hardware and software to measure the quality of meat. ML Engineer Helsa Chan discusses how AI makes mundane work faster, how “traditional” code reviews are fading, and the downsides of working in more isolation with AI tools.

- ‘**[The puzzles were never the job](https://x.com/leo_guinan/status/2109375239914496122)**’ by Leo Guinan, researcher at Vext Lab. Leo argues that the job of us engineers is to build systems that verify the output of AI.

- **[The death of a specialist](https://jordanterry.co.uk/the-death-of-aspecialist)** by Jordan Terry, software engineer at Etsy. Jordan writes about how LLMs reduce knowledge sharing between engineers, and the fact that there’s simply less communication between devs.

- **[The journey of a casual games engineer during the AI revolution](https://kobosoft.com/blog/the-journey-of-a-casual-games-engineer-during-the-ai-revolution)** by Alan Morales, founder and CEO of Kobosoft Interactive, and a mobile games engineer on the side. Alan picked up an old project and finished his game in just a few weeks, on the side.

*Phew*! Between [Part 1](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge) and Part 2 today, we’ve spotlighted 82 different essays. Thank you very much to everyone who took the time to write down their personal experiences in tech at this time of change. The essays came from 27 countries, mostly written by engineers at startups, small companies, as well as from engineers working at the likes of high-profile places like Google, Atlassian, Etsy, and Mercedes-Benz.

Across these essays, we’ve observed a few common themes:

- **2026 has been about figuring out how to best use AI agents**. Without exception, writers talk about challenges and learning, and most of them started to get serious about this area at the end of 2025 or early this year.

- **Non-tech companies are far more ambitious than before**. We read of a non-tech business that used to hire external agencies to build its internal software because at its scale, it didn’t make sense to hire a full software team. Today, a single internal senior engineer with AI tooling handles what used to be the work of contracted agency teams.

- **AI is triggering lots of career changes**. We’ve read stories of software engineers leaving their jobs to work on personal projects, or quitting companies because opinions on AI did not align. Also, managers are getting a lot more hands-on.

- **Writing is thinking**. Many essays mentioned how there’s a lot more documentation written and maintained than before because agents generate documents quickly, and agents benefit from the right documentation. A few writers shared that they are using AI to generate documentation for planning, like PRDs (product requirement documents) or RFCs (request for comment documents).

- **More change than ever**. Nearly everyone identifies a rise in the pace and scale of change in workplaces. Writers report a surge in the number of PRs, lines of code, daily builds, and Jira tickets resolved. On top of teams simply shipping more code to production, we also learned about many teams doing projects that wouldn’t previously have been prioritized, or even possible. Examples include AI-assisted framework library migrations, and long-postponed refactors. Teams are finally finding capacity to solve technical debt!

- **Blurred organizational roles**. PMs are building prototypes instead of waiting on engineers to do it, while engineers are building UI mockups instead of waiting on designers. At the team level, there’s less reliance on one another as people are unblocking themselves by using AI.

- **Top-down AI mandates are unexpectedly rare.** Interestingly, there are very few mentions of top-down mandates in readers’ essays, directing engineers to use AI. This might partly be self-selection, of course: perhaps folks who take the initiative to write an essay are more likely to also experiment with new tools.

Do bookmark this deepdive, and [also Part 1](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge), for when you want examples of how companies of all sizes adopted AI in 2026.

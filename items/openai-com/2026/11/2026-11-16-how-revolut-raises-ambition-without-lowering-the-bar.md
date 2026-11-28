---
title: How Revolut raises ambition without lowering the bar
link: https://openai.com/business/customer-stories/revolut
source: openai-com
published: 2026-11-16T09:30:00Z
updated: 2026-11-16T09:30:00Z
first_seen: 2026-11-17T09:02:46.426369911Z
summary: Discover how Revolut uses OpenAI models and Codex to cut coding time by 30–60%, scale financial crime investigations, and innovate without compromising security.
content: extracted
html: 2026-11-16-how-revolut-raises-ambition-without-lowering-the-bar.html
---

## Moving faster on the everyday

[Revolut](http://www.revolut.com) was built to challenge the way people interact with money. That ambition now stretches across more than 40 markets, 800,000 businesses and a consumer base that’s grown by 23% in the last 12 months.

Add to that a company culture that expects small, lean teams to move quickly and it’s no surprise that ChatGPT and Codex have proven a natural fit.

“The perfect description for a high-caliber Revolut person is someone who can identify a problem really quickly, deduce the solution, design four scenarios, identify the best one of those four then take it to market,” says Kim Maniovich, Revolut’s Global Head of Business Marketing.

“Partnering with OpenAI enables us to build a lot of these solutions in a way that’s incredibly lean, cost-efficient and really tailored to the unique way that we work.”

But moving faster is only part of the opportunity. For Revolut, the bigger question is what becomes possible when talented people spend less time on the mechanics of getting things done—and more time tackling problems that could fundamentally change financial services.

## Starting where scale meets impact

As Revolut grows, so does the complexity of protecting its customers. According to [one report](https://gasa.org/knowledge-base/blog/global-scams-on-the-rise-over-half-of-adults-worldwide-report-scam-encounters), over half of adults worldwide reported a scam encounter in 2025.

For Revolut, every transaction creates another opportunity to identify suspicious activity, investigate potential risks and implement robust and tailored protections for its customers. But the sheer volume of those transactions far outstrips the human resources available to any bank.

“The biggest problem we can tackle with AI today is the scaling of humans versus the demand that we get,” says AI Lead David Abitbol. That’s why one of Revolut’s largest AI applications is a FinCrime agent powered by OpenAI models.

Rather than requiring investigators to work through every eligible case manually, the agent can examine information, apply Revolut’s rules and complete the defined process automatically.

The release of GPT‑5.5 was a turning point. It was then, says Abitbol, that the models had become capable and cost-effective enough for Revolut to delegate screening and investigation workflows entirely to the agent. The result is greater capacity to monitor transactions without increasing investigator headcount at the same rate as demand.

That, adds Information Security Engineer Mo Amiri, “translates directly into stronger protection and a more resilient system our customers can trust.”

‘Move fast but build trust’ could easily be Revolut’s internal engineering slogan. While Abitbol points out that Codex has delivered a 30-60% reduction in coding time, he’s also clear that certain guardrails are non-negotiable.

“We have a systematic framework where anyone in the company who’s building anything with AI has the same set of standards across development, A/B testing, and business metric prediction,” he says. “So every engineer is held to the same standard of quality across the company. We started to get enough intelligence for reasonable costs where we could increasingly delegate initial investigations and screenings to the agent.”

## Delegating implementation, not accountability

For Senior Platform Engineer Dmitry Pitik, that 30-60% reduction in coding time became tangible while he was building an internal code-review service. He designed the system, broke it into features and initially assumed he’d need a development team to implement it.

“I realised I don’t need a whole team of developers to implement this,” he recalls. “I can just launch different agents and assign each of them a particular task.” Codex became his implementation team, while Dmitry spent more time designing the system, planning the work and reviewing what came back.

This is a pattern that Abitbol has seen across Revolut. As Codex returns capacity to engineers they’re using that reclaimed time “to spend more time discussing design and the best solution. So we spend more time designing instead of implementing.”

That doesn’t remove the need for engineering expertise, it just changes where that expertise is applied. “Every developer is responsible for the code they produce, and we don’t blindly trust AI,” Pitik says. The result is a different division of work: AI can help with implementation, while engineers devote more attention to the decisions that determine whether the software is useful, reliable and worth building.

That overhead is worth it. As Codex works on one task, Pitik can work in parallel on another. That kind of multitasking is essential in a company where, as Kim Maniovich explains, the average employee has “three different jobs.” Using Codex creates a virtuous (if challenging) flywheel where “month on month the targets we’re setting get more aggressive, but also more attainable. And so the bar keeps moving up. AI is making that possible.”

Examples of what Revolut has been able to do with this new-found capacity include developing a tool to build web UIs for internal apps and external-facing products.

Or turning seven years of design documentation into AI-readable context in a single day, creating a foundation for tools intended to help designers work more effectively. The exercise illustrates how AI can make accumulated organisational knowledge more accessible, reducing the effort required to work with complex systems. “We can shift focus from the things which are important but hard to do without AI to the things which matter for customers,” says Senior Designer Dmytro Pavlov.

> “I realised I don’t need a whole team of developers. I can just launch different agents and assign them a task.”

—Dmitry Pitik, Senior Platform Engineer, Revolut

## Building trust into the system

Mo Amiri’s job is to make sure all of this speed is matched by security—not just for customers but for Revolut’s own employees. That gives him two views of AI at once: how it can help Revolut investigate a problem, and what teams need before they can deploy it safely.

In a phishing investigation, for example, an analyst once had to gather an email, inspect its links and attachments, trace the sender and assemble the evidence manually. “With stronger AI tools, we can uncover those connections instantly, and dig deeper into the questions that really matter,” he says.

While AI does the legwork and presents an investigator with a structured case, it’s still down to the individual to review the original records, decide whether the explanation makes sense and approve any action.

Amiri applies the same thinking when teams bring new AI applications into Revolut. He follows the complete chain: what information the system sees, where that information goes, which tools it can reach, what it can do with that access and what happens when something fails. He also tests whether apparently convincing conclusions are actually supported by the evidence.

“The most critical decision is always about accountability,” he says. “If an AI tool suggests a code change, a human engineer needs to understand that change well enough to stand by it. That directly drives how we design the review process, giving developers the context they need without cluttering their everyday workflow.”

For Revolut, safeguards aren’t separate from innovation. They help establish the conditions under which teams can confidently adopt more capable technology. “That’s how you earn real confidence in AI,” he explains, “by making thoughtful decisions upfront and testing as you go.”

> “You earn real confidence in AI by making thoughtful decisions upfront and testing as you go.”

—Mo Amiri, Information Security Engineer, Revolut

## Results at a glance

- 30–60% reduction in coding time from task start to feature merge

- One engineer built an internal code-review service by delegating implementation tasks to multiple Codex agents

- One day to transform existing design-system documentation developed over roughly seven years into AI-readable context

- One to two days saved on one substantial security code-review task

- More transactions screened through the FinCrime agent without scaling investigators one for one

## Leadership lessons

- **Start with a problem worth solving.** Revolut has put AI to work where demand is growing fastest and the stakes for customers are highest.

- **Use speed to raise ambition, not lower standards.** Time saved on coding and investigation creates room for better design, harder questions and more consequential work.

- **Keep people on the hook.** AI can gather evidence, write code and recommend action. A person still needs to understand the work well enough to stand behind it.

- **Build trust before you scale.** Be clear about what a system can see, what it can do and what happens when it fails—then test those decisions as you go.

- **Make your knowledge usable.** AI works better when it can reach clear, well-organised context. The same exercise often shows where the organisation itself needs to be clearer.

## What’s next

Revolut has already shown how AI can increase the amount and complexity of work its teams can attempt. Its next opportunity is to carry that combination of capability, judgment and design into the way customers interact with their money.

Abitbol imagines a more conversational interface in which customers can ask Revolut to help with everyday financial tasks: blocking a card, managing a subscription or finding ways to save for a trip. Pavlov sees the design challenge underneath that experience—turning complexity into something consistent, familiar and easy to use.

Kim Maniovich connects that future to the culture driving the work. “I hope that we can take the values that we operate by every day—this unapologetic ambition, the desire to never settle—and enable people to apply that to their own lives through the products that we build for them.”

 As AI makes it easier to build, the differentiator becomes knowing what to build—and maintaining the judgment, standards and customer understanding to do it well. For Revolut, that’s the bigger promise of intelligence at work: less time spent on the mechanics of getting things done, and more capacity to make financial services safer, simpler and more useful for everyone.*Banking services provided by licensed Revolut Group entities. Visit* [*Revolut.com*](https://www.revolut.com/)*.*

## Get OpenAI for Business updates

Product updates, practical guides, upcoming events, and more.

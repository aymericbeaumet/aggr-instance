---
title: Size and tune your database with Insights Agent
link: https://planetscale.com/blog/insights-agent-branch-tuning
source: planetscale-com
published: 2026-12-15T00:00:00Z
updated: 2026-12-15T00:00:00Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- Simeon Griggs
labels:
- product
summary: Getting your cluster tuned just right requires a lot of expertise, research, and recent information about the performance of your database. Delegate all that to Insights Agent.
content: extracted
html: 2026-12-15-size-and-tune-your-database-with-insights-agent.html
remote_preview:
  url: https://planetscale.com/assets/insights-agent-branch-tuning-social-DSxZfm_F.jpg
---

Got database problems? Just add more resources. More CPU. More storage. Longer timeouts. `max_connections=1000`. Always works. Right?

Not so much.

[Size and tune your database with Insights Agent](https://www.youtube.com/watch?v=A7lRC-OHsw0)

When you created your database, you estimated the required resources and then maybe never looked at them again. As for your configuration, you may have left it at the defaults and never tuned it for your traffic patterns.

During your last incident you may have hastily updated some parameters … and then never looked at them again.

Right now your database may benefit from upgraded resources, right-sized parameters, or even downsizing. Changes like these can feel risky and uncovering them is a chore, but they're the sort of tedious work agents are great for.

Insights Agent already continuously improves database performance with schema recommendation runs and slow query runs. Now with the addition of a branch tuning run, the database itself can be optimized on a schedule or on demand.

As always, any recommendations require human approval before being applied.

## [Branch tuning](https://planetscale.com/blog/insights-agent-branch-tuning#branch-tuning)

Getting your parameters tuned just right historically involves expertise and research about how databases work, then applying that knowledge in relation to the actual behavior of your production database.

It's a lot to hold in your head and not always easy to test ahead of time.

One of the best uses of agents is to give them a whole bunch of context and ask for direction. That's what the branch tuning run in Insights Agent is for.

A branch tuning run takes the last seven days of query patterns and performance data from Insights, plus CPU and memory metrics and your current parameter configuration, and uses all of it to suggest changes.

Insights Agent can now find that parameter you never knew existed, or the one you never changed back after that incident, or the resources you didn't realize you needed.

Along with recommended changes, Insights Agent will also note any cost implications and whether a restart is required.

Insights Agent shows the evidence for its recommendation, and a risk level, before you apply it. When accepted, these changes queue as normal branch changes in the dashboard.

Keep in mind that since the context given to Insights Agent covers only the last seven days, it may not be aware of events outside that window, or may over-index on traffic within it. For example, a regular monthly spike in traffic may skew recommendations too heavily in favor of that workload.

## [Example fixes](https://planetscale.com/blog/insights-agent-branch-tuning#example-fixes)

While building out the branch tuning feature, we created many different applications in different languages with different database workloads to stress-test this new type of Insights Agent.

One of the apps we built for testing was pinned at 100% CPU. It's never quite clear how many more resources are enough to drop that number to something more reasonable. Insights Agent first checked to make sure no bad queries were to blame, then proposed an upgrade from an M-20 to an M-40 with the prediction that this would keep peaks under 70%. After the change, peak CPU sat at 54%. A week later, it checked again and recommended no further changes.

Another demo app was struggling, starved not for resources, but for connections. Its connection pool settings only allowed four at a time, so queries were waiting in line. Insights Agent recommended raising the pool size to 64. After applying this, the same database still had the same cost, but no more queuing.

And sometimes database performance is improved by dialing settings down. Another one had Postgres `work_mem` set to 256MB. That's memory each sort or join may use, which a busy database can quickly consume. Insights Agent recommended lowering this to 32MB, low enough to help protect the database from consuming all its memory.

While these runs and fixes were all synthetic, based on example applications and databases, they mirror the real challenges we've seen and solved for customers in production.

Insights Agent doesn't just recommend resource upgrades. It may recommend cost-saving downsizes. If there are slow queries that are better candidates to fix first, it may recommend you do that instead. It also prefers parameter fixes over resizes.

Insights Agent can save you money, improve your database performance, or both.

## [Get started](https://planetscale.com/blog/insights-agent-branch-tuning#get-started)

Branch tuning for Insights Agent is available now for Vitess and PlanetScale Postgres databases. You will need to have Insights Agent enabled at the organization level.

You can configure branch tuning runs to be performed on a regular schedule or on demand inside the PlanetScale dashboard.

Since the Insights Agent can be reached via the PlanetScale MCP and CLI, you can also ask your agent to automate branch tuning runs on its own schedule.

You may prefer to use your agent. Just keep in mind we are continually monitoring the impact of Insights Agent. We evaluate new model candidates as they become available and update our prompts to improve the recommendations it makes. So, when you use Insights Agent there's no need to worry that it may become as stale as your database's current parameter settings.

Read the [Insights Agent documentation](https://planetscale.com/docs/insights-agent) for setup, scheduling, and billing details, or ask your agent to kick off a branch tuning run for you.

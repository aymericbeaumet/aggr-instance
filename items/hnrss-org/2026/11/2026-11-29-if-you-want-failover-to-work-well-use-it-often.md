---
title: If you want failover to work well, use it often
link: https://bencane.com/posts/2026-11-25-failover-often/
source: hnrss-org
published: 2026-11-29T17:02:54Z
updated: 2026-11-29T17:02:54Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- madflojo
content: extracted
html: 2026-11-29-if-you-want-failover-to-work-well-use-it-often.html
remote_preview:
  url: https://bencane.com/assets/images/posts/2026-11-25-failover-often.png
  alt: 'Railway tracks with a switching junction with headline: If you want failover to work, use it often'
---

There is an old saying about backups: “Your backups are only as good as the last time you restored them.” The same applies to failover.

If you don’t use it frequently enough, it might not work when you need it to.

## Warm Standby Might Look Ready, But Is It?

Let’s imagine you've got a warm standby environment.

The application is running, the infrastructure is provisioned, and health checks are passing. Everything looks ready for traffic, right?

Maybe, maybe not.

When you start an environment, the application establishes connections to dependencies like databases and caches. Everything works fine at startup, but what happens when that environment sits idle for months?

If you use persistent database connections without appropriate idle timeouts or maximum connection lifetimes, those connections could become stale without your application realizing it.

When a system is idle, dependencies can change, firewall rules can be modified, and credentials can expire without you knowing. Health checks might show the system is working fine, but unless they exercise the same dependencies, network paths, and credentials as real traffic, they might miss important problems.

So when you finally move production traffic to that environment, you might discover problems that have been sitting there for a long time, undetected. It’s never a great feeling finding these problems during an outage.

## Active-Active Isn’t a Silver Bullet

The easy answer might be to run active-active. Yes, having both environments process traffic avoids most of the scenarios I mentioned in passive environments.

But distributing your traffic across 2 or more environments doesn’t instantly solve all challenges.

During normal operations, your traffic is distributed across multiple environments, and everything seems great. But what happens when traffic grows? Maybe each environment handles its share just fine, but when you fail over, the remaining environment suddenly needs to handle significantly more traffic. Can it actually handle that volume?

You might have planned for this capacity, but having a plan and having it execute in production are two different things. I usually see this with teams running three or more environments. Their normal failover takes them down to two, but sometimes they unexpectedly need to run on just one. And that remaining environment might not be capable of handling the full volume.

## Make Failover Part of Normal Operations

These challenges become easier to identify and address when you incorporate failover into normal operations. One effective way to do this is to use failover when you make changes.

Software is constantly changing; you’ve always got a new release coming down the pipeline. Why not leverage that as an opportunity to exercise your failover capabilities?

If your architecture supports it, use your failover mechanism to move traffic away from an environment, deploy and validate your changes, and then move traffic back.

You just exercised a planned failover. Did it work? You’ll know pretty quickly whether it did.

The more frequently you release, the more familiar your operations team becomes with the process. The more frequently they use it, the more incentive they have to automate it. After all, nobody wants to execute the same complicated procedure every week manually.

Over time, failover becomes a nothing-burger: automated, well-understood, and something your teams become very comfortable with. That is very different from a process used only during emergencies or every X months as an “exercise.”

## Frequent Failover Exposes Architectural Opportunities

Regularly using your failover process doesn’t just familiarize people with the process; it also requires you to think about your architecture in a different light.

If you're going to fail over frequently, then you need to ask yourself:

- What happens to data when I fail over? Is it consistent, or will replication delay create a problem?
- What happens with in-flight traffic? Will it fail, will clients retry, or will it impact users?
- How long does failover actually take? Is that time acceptable?

When failover is part of your standard operating model, you have to solve these problems or consciously accept the trade-offs. This strengthens your platform not just for every change, but also during emergencies.

## Final Thoughts

One caveat: using failover during planned changes validates your ability to move traffic, but it doesn’t necessarily validate what happens during an unexpected failure.

If your system relies on automated failure detection and recovery, you still need to test those mechanisms separately. A planned traffic shift and an unexpected failure aren’t the same thing. And if you can incorporate automated failure detection and recovery into your regular testing, even better.

Even if you can’t exercise every failure scenario during normal operations, regularly using your failover mechanisms gives you opportunities to discover problems while you’re still in control. If something doesn’t work, you can often move traffic back and figure out what went wrong.

Finding out your failover has flaws during an emergency is the worst time. There is no fail back and figure it out.

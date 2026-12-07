---
title: 'To Catch an Uplift: Measuring the Impact of Ads on Netflix'
link: https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-12-07T17:01:02Z
updated: 2026-12-07T17:01:02.316Z
first_seen: 2026-12-07T21:43:23.387920361Z
authors:
- Netflix Technology Blog
labels:
- advertising
- causal-inference
- data-science
- experimentation
- surveys
content: feed
html: 2026-12-07-to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*X77zbtWJydcVUqDspsbmxg.png
---

*By* [*Colin Gray*](https://www.linkedin.com/in/colintgray/)*,* [*Qianwei Shen*](https://www.linkedin.com/in/qianwei-shen-a6889320/)*,* [*Yan Yang*](https://www.linkedin.com/in/yan278/)

### Opening Scene

The Netflix Ads tier is a large and growing platform for advertisers, reaching over [250 million](https://variety.com/2026/tv/news/netflix-claims-ad-tier-reaches-250-million-viewers-1236746219/) monthly active viewers worldwide as of mid-2026. Advertisers know that Netflix provides a unique opportunity to reach a diverse and engaged member base, but reach is not enough: they also want to accurately quantify the incremental impact of ads on key outcomes like brand awareness, purchase intent, online engagement, and conversion.

Measuring ad effectiveness is a long-standing challenge in the industry: state-of-the-art non-experimental methods are [unreliable](https://arxiv.org/abs/2201.07055), and geo-based methods are slow to measure. Our advertisers need quick, precise, fine-grained insights into their campaigns’ performance.

This post summarizes how Netflix meets that need with a “ghost ads” framework. We will demonstrate how this method works, how we use it to build real-world measurement products, and how scaling this system benefits our advertising partners.

### **Ghost Ads (Not Too Scary)**

#### **Why Use Ghost Ads?**

Suppose you own an experimentation platform, and you want to determine the effectiveness of a new focal ad campaign. You randomly split the eligible audience into treatment and control. For treated members, you proceed with the usual ad auction. For control members, you prevent the focal ad from taking part in the auction to serve to those members. After the campaign completes, you compare outcomes between the two groups.

You soon see a problem: given limited available ad slots and competition from other advertisers, many members of the treatment group never actually see the ad. Your experiment measured the impact of ad *eligibility*, rather than the impact of ad *exposure*! Since your advertiser partners pay per exposure, they usually want the second number. And the difference matters: when (for example) 20% of treated members see the ad, the former number is 5x too small.

You propose a solution: compare the treated members who actually *see* the ad to the control group. Then you realize why that doesn’t work. The whole point of the experiment was to find a treatment and control group whose *only* difference was ad exposure; adding a filter that only applies to the treatment group invalidates that comparison. For example, if the focal ad is for hats, then you may target the ad towards members who wear hats. Comparing the people who see the ad (mostly hat-wearers) to the whole control group (not all hat-wearers) could lead to biased results.

![](https://cdn-images-1.medium.com/max/1024/1*X77zbtWJydcVUqDspsbmxg.png)\
Figure 1: Treatment vs Control Allocations

Luckily, you remember an idea that you once read in a blog post: compare *exposed* treatment to a control group that *would have been exposed* if not for the experiment. This would let us measure the impact of exposure (not eligibility), while maintaining comparability between our treatment and control groups. Finding the group that *would have* been exposed is non-trivial, since exposure is based on a complex interaction between the attributes of the audience, the campaign, and the ad auction. This is what our ghost ads infrastructure solves.

![](https://cdn-images-1.medium.com/max/1024/1*E2ob2QP9sJ3EPb0pAXgrLA.png)\
Figure 2: Finding a Comparable Control Group

#### Flavors of Ghost Ads

There are a few approaches that researchers have used to find a control group similar to the exposed treated units.

- ***Placebo ads***: For control members, we could swap in a real but unrelated ad (e.g. a charity public service announcement). This isn’t ideal: instead of replicating the counterfactual that treated members would have seen absent our ad campaign, we’re giving them another unrelated exposure that could shift their mood, behavior, or perception of surrounding advertisements.
- ***Ghost ads in a simulated auction:*** The original [implementation](https://ssrn.com/abstract=2620078) of ghost ads excludes the focal ad campaign from control members’ auction entirely, and simultaneously simulates a fake auction that includes the focal ad campaign. This comes at a measurement cost: our comparisons are only as good as our simulated auction model, and even a well-calibrated simulation could drift away from reality over time.
- ***Ghost ads in a live auction***: We can sidestep these limitations by including control members in the real auction. When an opportunity arises to serve an ad to a control member, we follow the same targeting, ranking, and bid evaluation steps as usual. However, if our focal ad wins the impression, the system withholds that ad, serves the runner-up, and logs a ghost impression. This captures the true counterfactual absent our focal ad campaign, without relying on a simulation. However, it requires a heavier engineering lift and careful monitoring, since it touches real delivery decisions in the live auction.

#### Netflix Implementation

To get the most reliable measurements for our advertising partners, we embed ghost ads into the live auction. Ad opportunities for control members enter the live auction, follow the same procedures as for treatment members in our production pipeline, but are then withheld at the very last step. We implement this procedure in three stages:

- ***Randomization***: Instead of precomputing assignments for the eligible population, we assign treatment vs control as members arrive. Specifically, our allocation service hashes the unique campaign id and member id with MurmurHash3, and maps results to treatment or control. This lets us allocate new members flexibly, prevents any one member from systematically being in treatment or control across different focal campaigns, and maintains a consistent assignment for each campaign-member pair over time.
- ***Enforcement:*** Instead of touching the auction pipeline in multiple places, we concentrate our activity in a single stage: after bids are evaluated, but before the ads are actually served. For each focal campaign, we generate a dedicated targeting rule that flags the campaign’s control members. When our system detects that flag, it removes the focal ad, falls back to the next-best bid, and serves as if the focal ad never existed.
- ***Logging***: As part of that process, we log a ghost impression. The moment that this ghost logging occurs is designed to mimic when our ad serving logs record an impression. This means that we can watch ghost impressions accumulate for our control group in parallel to actual impressions that accumulate among our treatment group, generating two comparable member populations.

![](https://cdn-images-1.medium.com/max/1024/1*xEzgyY_qKffr74jhLtHeXw.png)\
Figure 3: Ghost Ads Enforcement and Logging

#### Quality Monitoring

As with any engineering system, it’s possible that bugs or misconfigurations prevent appropriate ghosting or logging. For each experiment, we monitor three (cumulative) metrics over the entire experiment period to confirm that our systems are working as intended. We are alerted promptly whenever any of these metrics falls outside a tight range, letting us quickly diagnose and address any issues before they meaningfully threaten an experiment’s results. Each of these metrics should converge to ~0% as an experiment ramps up.

[cdn.embedly.com](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fdatawrapper.dwcdn.net%2FRaBX6%2F1%2F&amp;display_name=Datawrapper&amp;url=https%3A%2F%2Fdatawrapper.dwcdn.net%2FRaBX6%2F1%2F&amp;image=https%3A%2F%2Fdatawrapper.dwcdn.net%2FRaBX6%2Fplain-s.png%3Fv%3D1&amp;type=text%2Fhtml&amp;schema=dwcdn)

Together these metrics establish the two conditions that accurate lift estimation depends on: (1) our ghost ads mechanism is effectively blocking the focal ad from the control group, and (2) the resulting treatment and control groups look extremely similar. Since ghost ads launched in Q4 2025, the large majority of lift experiments run to date have met our quality bar on all three metrics.

![](https://cdn-images-1.medium.com/max/1024/1*AjQAD7uQ1ranKnfkb5J37g.png)\
Figure 4: Example of Monitoring SRM Components

#### Ecosystem Monitoring

While experiment-level metrics give us confidence in each advertiser’s lift results, our overall infrastructure relies on a fast-moving auction ecosystem that evolves as Netflix launches new ad products and system improvements. We use a separate class of metrics to quickly detect changes in that ecosystem which could impact our measurement results, letting us respond promptly to alert partner teams.

For example, our *rolling podding SRM (rpSRM)* follows a similar definition to the SRM value above, but tracks the SRM along a rolling lookback window (e.g. a few hours) rather than over the lifetime of the experiment. We monitor the median of this value across active experiments to detect shared, high-frequency movements, since these indicate a relevant system change introduced upstream in the auction. We can then alert partner teams quickly, and resolve any underlying issue before it becomes a material problem for any experiment.

### Embedding Ghost Ads into Measurement Products

With ghost ads in place, we can identify a comparable treatment (exposed to focal ad) and control (not exposed but *would have* been). Now we build these into real-world products that measure Brand Lift and Conversion Lift, giving us a fuller view of the funnel from awareness to purchase.

This section discusses how each product works in practice: Brand Lift surveys a sample of members on brand perceptions and then weights responses to be representative of the broader treatment group, while Conversion Lift measures outcomes directly by joining treatment and control to subsequent conversion signals.

#### Measuring Brand Lift

We [rolled](https://www.mediaplaynews.com/netflix-rolls-out-new-ad-tools-powered-by-data-and-ai/) [out](https://about.netflix.com/en/news/netflix-upfront-2025-the-center-of-attention) Brand Lift experiments in 2025 to measure whether an ad campaign changed what people think or feel about a brand. At Netflix, a subset of our ads tier members receive a brief, in-product survey asking attitudinal questions: whether they remember seeing the ad, whether they are aware of the brand, whether they are considering or intending to buy, and how favorable their opinion of the brand is. These outcomes typically sit in the upper and middle parts of the marketing funnel.

Our goal is to measure *incremental* lift: not “what share of viewers who were exposed to the ad like the brand?”, but “how much did the ad *improve* their perception of the brand?” Our ghost ads infrastructure gives us a valid comparison group for who was exposed to the ad. But when our outcome variable comes from a survey, a new challenge arises: members who chose to respond to the *survey* may not be representative of everyone who *saw the ad*. Even if our average lift is accurate for the group of members who responded to the survey, it may not capture the true average lift for the group of members who saw the ad.

Netflix addresses “non-response bias” by reweighting our treatment and control groups before estimating lifts. Specifically, we construct survey weights so that respondents in each arm *t* are representative of all ad-exposed treatment members based on observable characteristics. We operationalize this using an inverse propensity score model, which produces a composite weight *w(x)* as follows:

![](https://cdn-images-1.medium.com/max/1024/1*qHQL0V817qUOKsj76_TlCA.png)

where

- T=1: saw the ad
- S=1: was sent the survey
- R=1: responded to the survey
- X=x: covariates
- A=1: ad eligible (saw ad or would have seen ad)

Comparing weighted responses between treatment and control groups using *w(x)* generates a statistically rigorous estimate for whether our ad improved brand perceptions among the whole ad-exposed population, not just members who answered the survey.

![](https://cdn-images-1.medium.com/max/1024/1*gJuJQn06e9BB809jzdV5CA.png)\
Figure 5: Adjusting for the Composition of Survey Respondents

#### Measuring Conversion Lift

A Conversion Lift experiment measures whether an ad campaign caused people to take a specific downstream action (e.g. subscribing, downloading an app, or making an in-app purchase). This shifts our focus further down the funnel, giving us a clear understanding of how ads on Netflix drive outcomes for our advertising partners.

While we don’t need an in-product survey to measure outcomes (as in our Brand Lift experiments), we still need an additional step to measure conversion lift. Namely, conversion events often happen on the advertiser’s own site or app, not within the Netflix product. Netflix has developed the [Netflix Conversions API](https://about.netflix.com/en/news/netflix-ads-suite-expands-capabilities) (CAPI) and [Netflix Pixel](https://www.adweek.com/convergent-tv/netflix-announces-new-ad-updates-for-measurement-and-capabilities/) to make it easy for advertisers to share these events for measurement purposes. Netflix’s identity resolution then matches them to Netflix profiles using the identifiers the advertiser provides. We report results in aggregate under strict privacy controls.

### Generating Actionable Insights

Our first priority is to provide timely, precise, and granular results to our advertising partners so they can make data-driven decisions with their spend. But scaling these automated systems also lets us better serve our partners in the long run. We are building out capabilities in three categories:

- ***Pre-Flight Planning*:** Netflix works with advertisers to help them plan campaigns that achieve their goals, both via hands-on collaboration and automated systems. Our rich data ecosystem lets us learn patterns from an advertiser’s past experiments that can guide performance for their future campaigns, helping us build a clearer picture of full-funnel incrementality over time.
- ***Mid-Flight Optimization*:** While most campaigns require 2+ weeks to definitively establish performance, the data often give us early signals that we can use. If we see signs of incremental lift for certain member segments after a few days of experimentation, this information can help us suggest adjustments to boost performance. This idea extends to creatives: we are working on related infrastructure to experimentally vary the creatives that we show, quickly learn which creative performs best with certain member segments, and ultimately use these learnings to adjust creative delivery in real time.
- ***Post-Flight Reporting***: With a history of diverse learnings, we can provide our partners with not only clear results but also rich context. We won’t just report how a campaign performed, but how it performed *relative* to an aggregated set of peers, *where* it outperformed, and our best understanding of *why* it outperformed. Throughout this process, we use rigorous privacy guardrails to prevent one partner from ever inferring another partner’s performance; our partners get the benefit of rich context with the security of privacy.

Taken together, our ghost ads infrastructure lets us generate momentum for our advertisers: reliable and granular lifts for a single campaign unlock learnings that we take into future campaigns, letting us build a body of evidence for each advertising partner that helps them maximize their value on Netflix.

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=b5f3e838b56d)

* * *

[To Catch an Uplift: Measuring the Impact of Ads on Netflix](https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

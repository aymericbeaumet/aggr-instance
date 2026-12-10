---
title: How much water and electricity does AI use?
link: https://openai.com/index/how-much-water-and-electricity-does-ai-use
source: openai-com
published: 2026-12-09T09:00:00Z
updated: 2026-12-09T09:00:00Z
first_seen: 2026-12-10T08:11:58.140291815Z
labels:
- global affairs
summary: New research estimates the energy, water and emissions used to answer ChatGPT and Codex queries. Explore the findings, methodology and limits.
content: extracted
html: 2026-12-09-how-much-water-and-electricity-does-ai-use.html
remote_preview:
  url: https://images.ctfassets.net/kftzwdyauwt9/7Aae6wokZ2a4HDnvg2n2sD/a3684220c0b37e946e680650fa819426/how-much-water-and-electricity-does-ai-use-social.png?w=1600&h=900&fit=fill
  alt: How much water and electricity does AI use?
---

Since we launched ChatGPT four years ago, people have wondered how much water and power it takes for AI to answer a question.

Early on, some estimates suggested that generating a single 100-word email used the equivalent of a [bottle of water](https://www.washingtonpost.com/technology/2024/09/18/energy-ai-use-electricity-water-data-centers/), or that creating a five-second AI video used as much electricity as [running a microwave](https://www.technologyreview.com/2025/05/20/1116327/ai-energy-usage-climate-footprint-big-tech/) for more than an hour. More recently, AI companies have published much smaller numbers, like [five drops of water](https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference) for a typical prompt.

So which is it? And why are the numbers so far apart?

The short answer is that different studies measure different things. Some only look at direct use—the water and electricity it takes to run and cool a data center—while others also include indirect use—like the water power plants consume to generate the electricity. And every study uses different assumptions, different locations, and different energy sources.

That’s why we wanted to put together our best estimate of how much water and electricity it actually took to answer a query in ChatGPT and Codex in July 2026, based on real requests and records from the data centers that handled them.[1](https://openai.com/index/how-much-water-and-electricity-does-ai-use#citation-bottom-1) We believe this is the first industry study to report both the water consumed at data centers and the water consumed to generate the electricity used to answer AI queries.

You can read the [full technical report](https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf) here, and we’re sharing the highlights below:

## What we found

It may sound obvious, but the amount of water and power it takes to answer a ChatGPT or Codex query depends on the query. If you’re overhauling code, you’re going to use far more resources than if you’re asking ChatGPT for recipe advice.

That’s why we’re reporting three numbers for each measure: the median, or typical query (half used less, half used more); the average; and the 90th percentile, which includes some of the biggest queries.

A query counts as one request and everything it takes to answer it (i.e., multiple steps, web searches, images, audio) plus the cooling and spare equipment needed to serve it. And because each median is separate rather than different pieces of the same query, they shouldn't be added together.

Electricity:

- **Median:** 0.33 watt-hours, about as much as a TV uses in 15 seconds.

- **Average:** 2.9 watt-hours, a little over two minutes of TV.

- **90th percentile:** 2.7 watt-hours, about two minutes of TV.

Water consumed at the data center:

- **Median:** 0.002 milliliters, a drop about the size of a sesame seed.

- **Average:** 0.97 milliliters, about a fifth of a teaspoon.

- **90th percentile:** 1.0 milliliter, also about a fifth of a teaspoon.

Water consumed to generate electricity (U.S. sites only):[2](https://openai.com/index/how-much-water-and-electricity-does-ai-use#citation-bottom-2)

- **Median:** 0.91 milliliters, about a fifth of a teaspoon.

- **Average:** 11 milliliters, a little over two teaspoons.

- **90th percentile:** 11 milliliters, a little over two teaspoons.

Emissions (U.S. sites only):

- **Median:** 0.15 grams of CO₂ equivalent, about what a gas-powered car emits driving two feet.

- **Average:** 1.5 grams, about 20 feet of driving.

- **90th percentile:** 1.5 grams, about 20 feet of driving.

The median and average electricity numbers are far apart because a small share of long, demanding jobs, like asking Codex to select a leading drug candidate based on lab data, use a lot more power than the typical query. This brings the average up, in some cases even above the 90th percentile.

Water use varies even more, in part because the data centers in our study use different cooling systems. Some use closed-loop cooling, recirculating the same water with very little ongoing water consumption. Others cool through evaporation, which consumes water but can use less electricity. Our figures reflect that mix.

## How it adds up

Watt-hours, milliliters, and grams of CO₂ can be hard to picture, especially when you’re talking about more than one query. So we tried to make things a little more familiar:

### Water at the data center

These comparisons are by volume and don’t include water used to generate electricity.

- **A half-liter bottle of water:** about 250,000 median queries, or 500 at the 90th percentile.

- **A shower (about 60 liters):** 30 million median queries, or 60,000 at the 90th percentile.

- **A day of water use at home for the average American (about 310 liters):** 155 million median queries, or 310,000 at the 90th percentile.[3](https://openai.com/index/how-much-water-and-electricity-does-ai-use#citation-bottom-3)

Chart (chart data)
| Activity            | Amount    | QueryLabel         | QueryCount | Row |
| ------------------- | --------- | ------------------ | ---------- | --- |
| One bottle of water | 500 mL    | 250,000 queries    | 250000     | 0   |
| Water to cook pasta | 6 cups    | 700,000 queries    | 700000     | 1   |
| One shower          | 60 liters | 30 million queries | 30000000   | 2   |

### Electricity

- **Running a microwave for one minute:** 51 median queries, or about 6 average ones.

- **Brewing a pot of coffee:** 364 median queries, or about 40 average ones.

- **Drying a load of laundry in an electric dryer:** 9,700 median queries, or about 1,100 average ones.[4](https://openai.com/index/how-much-water-and-electricity-does-ai-use#citation-bottom-4)

Chart (chart data)
| Activity                      | Amount    | QueryLabel          | QueryCount | Row |
| ----------------------------- | --------- | ------------------- | ---------- | --- |
| 1 minute of microwaving       | ≈17 Wh    | 51 queries          | 51         | 0   |
| Brewing a pot of coffee       | ≈120 Wh   | 364 queries         | 364        | 1   |
| One load in an electric dryer | ≈3,200 Wh | About 9,700 queries | 9700       | 2   |

### Emissions

The average U.S. driver travels about 22 miles a day. That drive produces about as much CO₂e as generating the electricity for 58,000 median queries, or about 5,800 average ones.[5](https://openai.com/index/how-much-water-and-electricity-does-ai-use#citation-bottom-5)

### At scale

A hypothetical one billion queries, with the same mix as our study, would use less than 3% of the electricity that TVs in U.S. homes use on an average day.[6](https://openai.com/index/how-much-water-and-electricity-does-ai-use#citation-bottom-6)

## What we still don’t know

This study offers our clearest look yet at the resources used by AI, but it doesn’t answer everything.

- **It’s a sample.** Our data covers just over a quarter of our inference capacity. The data centers we studied match the rest of our fleet on the measures we checked, but there may be differences elsewhere.

- **Grid water and emissions are U.S.-only.** We didn’t have comparable grid data elsewhere.

- **Emissions reflect the local grid, not clean-energy purchases.** For Google sites, counting the renewable energy our providers buy lowers emissions by 89%.

- **It’s a snapshot.** These are figures from a single month, and models, chips, and usage all change.

- **It’s incomplete.** The headline numbers don’t include training (for one recent flagship model, pretraining works out to about 2.43 watt-hours per query so far, a figure that falls as the model serves more queries), API traffic, building data centers, or manufacturing chips.

- **It measures queries, not communities.** This study doesn’t show our total footprint, or how any particular data center affects a community’s water supply or grid. Because we’ve rented capacity rather than built our own, we don’t have that data.

## How we’re improving

These numbers aren’t fixed: we’re getting more efficient all the time.

From March to July, average electricity per query fell 27% and average water at the data center fell 49%, even though the average query used more tokens. Most of that came from improvements to our software. Of course total use can still grow as more people use our products and ask more of them.

It also matters how we build. For every data center we design, our approach to water reflects local conditions, including closed-loop or low-water cooling where it makes sense.

Those choices involve tradeoffs—cooling without water can take more electricity, which consumes water somewhere else—which is part of why we measure both direct and indirect use. On energy, we pay for the grid upgrades and electrical service our projects need, and work with utilities to support reliable power without passing the costs on to local ratepayers.

## Where we’re headed

If you live near a data center, or one that’s being built, you probably have a different question: how much water and power will that one use? Under our [National Community Compact](https://cdn.openai.com/pdf/community-compact.pdf), every future data center we own and operate will have a custom water plan, and we’ll report the actual amount of water we use publicly.

At some data center campuses, the goal will be to replenish more water than they consume. In Milam County, Texas, for example, OpenAI and SB Energy are aiming to become water positive within the first five years of operations by supporting local water conservation and restoration. At Project Lighthouse in Port Washington, Wisconsin, Oracle and Vantage are trying to do the same.

People are right to wonder what it takes to run AI. By measuring what we use and emit, we’ll be able to make better decisions and give users, communities, and policymakers the information they need to do the same.

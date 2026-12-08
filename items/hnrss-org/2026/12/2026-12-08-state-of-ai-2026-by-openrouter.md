---
title: State of AI 2026 by OpenRouter
link: https://openrouter.ai/state-of-ai/2026
source: hnrss-org
published: 2026-12-08T17:00:16Z
updated: 2026-12-08T17:00:16Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- vinhnx
content: extracted
html: 2026-12-08-state-of-ai-2026-by-openrouter.html
remote_preview:
  url: https://openrouter.ai/images/data/state-of-ai-2026/card-launch.png
---

## Introduction

It's trite to say there are decades where nothing happens and weeks where decades happen.

But this past year was full of decades.

In the week of December 1, 2025, OpenRouter processed 5.4 trillion tokens, with Grok 4.1 Fast leading all models at 652 billion.

In the last full week of November 2026, 250 trillion tokens flowed through the platform. In fact, in every full week since September 28, OpenRouter has processed more tokens than in the entire year from December 2024 through November 2025.

This massive expansion in token usage came from a number of underlying factors, but the advent of truly autonomous agents is first among them. There were glimmers of this future at the end of last year as model deployment stretched beyond single-turn text completion into planning, tool calling, and interacting across extended contexts. But takeoff arrived in early 2026 as the total tokens used by humans on the platform were overtaken by agents. By November, agentic API keys were sending 79% of tokens, up from 19% in December 2025.

Agents use language models in starkly different fashion from someone typing into a chat window. They will often call a model many times to finish one task, employing a number of different tools along the way. In doing so, they end up re-reading their own work dozens or even hundreds of times. In October, the average agentic request carried 86,200 tokens, compared with about 3,500 for API keys we classify as human, a gap of about 24×.

At that scale, tiny differences in token prices add up fast. AI as an industry began to optimize around squeezing every drop of cost efficiency out of the gap between input, output, and cached tokens. Model makers and inference providers worked tirelessly to hold as much of that re-read context in the cache as possible. Compared with a cached input token, the average uncached input token costs the end user nearly 8× as much, and the average output token costs a staggering 28× as much.

Through January and February 2026, only a few model labs had models capable of performing well in this increasingly advanced autonomy. But as the year progressed, the second expansive factor took hold: open-weight models became performant.

Agentic use of open-weight models rewrote our token leaderboard. Open-weight models handled 73% of tokens in the week of November 9 (78% by the week of November 23), up from 31% in the week of December 1, 2025. But due to the cost difference between most open-weight and closed-weight models of note, the open-weight surge in tokens did not result in a similar flip in spend. Closed-weight models still take nearly three-quarters of every dollar spent on OpenRouter.

As agentic usage skyrocketed and open-weight labs became viable options, a question remained: would aggregate spending rise at the same furious pace as token usage? From early January to late November, paid tokens grew 52×, paid spend grew 8.4×, and the average price per token fell 84%. More impressive and cheaper intelligence has unlocked new use cases well beyond what was possible a year ago. But since early October, weekly spend has not kept pace with increased token usage. It's possible that developers and businesses began managing AI costs with more urgency as the appeal of tokenmaxxing faded.

We feel a responsibility to share what we see on OpenRouter as the still-nascent world of AI evolves. Through our single API, developers and companies can use models from dozens of labs, often with several providers competing to serve the same model. This report covers 3.13 quadrillion tokens and 209 billion requests from December 2025 through November 2026. While OpenRouter isn't the whole market, we see a broad, cross-model swath of AI usage.

In the report ahead, we'll cover the year in numbers, the rise of agents, which models customers choose and how quickly they're replaced, pricing within and among model families, the inference marketplace, and how customers decide and limit AI use.

To the numbers.

Part II

## The year in numbers

25× more tokens than the year before

FIG. II.1

### 25× the tokens, 9× the spend

Token usage exploded through two key mechanisms: customers sent more requests and those requests were much longer, on average. Total tokens rose 25×, from 127 trillion to 3.13 quadrillion.

These yearly totals understate how fast usage is growing. In the week of November 9, OpenRouter processed 182 trillion tokens, about 39 times as many as in the same week a year earlier. Nearly half of this year’s tokens arrived in the last eight full weeks.

About 1.8 new models went live on OpenRouter per day in 2026. Total inference providers expanded from 78 to 131 and many of these providers began serving new models which accounts for the rapid rise in endpoints (here defined as 1 combination of model and provider).

Part III

## Agentic takeoff

79% of tokens came from agentic API keys in Nov

FIG. III.1

### Agentic tokens passed human tokens in the week of February 2

Weekly tokens by API key activity type.

February 6 may hold a special place in the history of AI: the first day agents used more tokens than humans.

That agent-to-human token gap grew steadily in the spring and then surged forward in the fall, reaching 8.3× in the week of November 23. But what counts as an agent in our data?

FIG. III.2

### How the agentic classifier works

API keys by monthly agentic score, October.

We give every API key with classified traffic a score from 0 to 1 across a weighted 7-signal classifier. These signals include tool-call rate, time gap between requests, turns per request, and average input tools. Keys that score 0.5 or higher are agentic, keys below 0.25 are human, and the rest are mixed. It's worth noting these labels describe how a key behaves, not specifically who or what is behind it. A person could be closely supervising an agentic key, for example.

Once classified, these keys act in very different ways. In October, agentic keys averaged 112 turns per conversation, compared with 6 for human keys. They used a tool in 80% of requests, compared with 1% for human keys. And the median gap between their requests was just 8.5 seconds, compared with 47 seconds for human keys.

FIG. III.3

### Agents are becoming the dominant consumers of tokens, even though most generations come from non-agentic keys

Agentic share of traffic by tokens, spend, API keys, and generations.

In December 2025, agentic keys accounted for about a fifth of both tokens and spend. By November, they accounted for 79% of tokens and 54% of spend, all while making just 21% of request generations.

Pricing per token for human vs. agentic users went in the opposite direction. At blended effective rates, agentic keys paid more per million tokens than human keys in the week of January 5, at $1.00 to $0.82. By the week of November 9, agentic keys paid $0.12 to human keys' $0.41.

FIG. III.4

### Agentic generations are 24× longer than human ones

API key activity type by month.

Agentic requests started large and kept growing. In December, the average agentic request carried 11× as many tokens as the average human one. By October, it carried 24× as many.

Agents typically send earlier instructions, files, and tool results back to the model at each step, and as such input tokens made up 99% of agentic usage in October. But they're writing more, too. Output (or completion) tokens per agentic request doubled between December and October, with reasoning accounting for 59% of that output.

Human usage follows different patterns. In October, 25% of their requests asked for structured output (a set format that software can read), compared with 5% of agentic requests. It's possible that some of what we're labeling human is really software handling simpler tasks. If so, the agentic share of usage is even larger than the data above would suggest.

FIG. III.5

### Agentic keys now read over 90% of input tokens from cache

Cached share of prompt tokens by key type.

Agentic cache rates improved more than almost any other measure in this report.

That massive gap in cost has spurred the entire industry (both model makers and model providers) to optimize this across many different models. In the week of December 1, 2025, 55% of agentic input tokens were read from cache. By the week of November 9, 91% were. Over the same period, human keys went from just 20% to 27%.

Put another way, the uncached share of agentic input plunged from 45% to 9%. That represents millions of dollars not wasted on re-reading old text at new text prices.

FIG. III.6

### Not every lab went agentic at the same time

Weekly share of tokens sent by agentic API keys, Anthropic vs. DeepSeek.

It is often stated that closed-weight frontier models (like those from Anthropic or OpenAI) are "3-6 months ahead" of the best available open-weight competitors.

The advent of quality agentic work is a great example of what that looks like in practice. In the beginning of December 2025, Anthropic launched Opus 4.5. It was an immediate hit, enabling developers in particular to utilize agents over longer time horizons with minimal feedback. The share of agentic tokens across the entire Anthropic model family spiked from 24% to 42% in a week and never looked back.

DeepSeek, by contrast, saw the share of its tokens classified as agentic linger in the single-digits for months after Opus 4.5 was in the market. It wasn't until V4 Flash arrived in late April that a similar increase in agentic share took hold across DeepSeek token usage.

FIG. III.7

### By November, most labs were majority agentic

Agentic share of each lab’s tokens, monthly.

Of course not all open-weight labs are the same. Anthropic and Moonshot AI both crossed over 50% agentic in January. Between February and March, agentic keys' share of tokens jumped from 41% to 89% at Xiaomi and from 46% to 88% at NVIDIA. DeepSeek followed, from 16% in April to 52% in May, and closed-weight giant OpenAI went from 44% in July to 71% in August.

By November, Google was the only lab still below 50%. Yet this metric doesn't tell the full picture, as the agentic share of Google's most recent models like Gemini 4 Argon is in the upper 80s. Labs where coding traffic makes up the vast majority of work were more sensitive to agentic change, while labs with a broader base of tasks including chat and data work saw agentic share rise more slowly.

FIG. III.8

### What each lab's tokens are used for

Share of each lab’s tokens by task.

Agents are increasingly dominant, but they don't touch all categories of work equally. Software use cases in particular tend to have more agentic traffic.

The mix of work varies widely by lab. Software made up 72% of Moonshot AI's classified tokens but only 17% of Google's, where data work led at 31%. OpenAI was split almost evenly between data work (38%) and software (36%).

There are also specific model makers like TypeSafe (creator of Jev) and Perplexity that specialize their intelligence towards a particular class of work. In the case of Jev, 99% of token usage falls into the data category as it excels at making quick reads on classification tasks. There are likely more pockets of high-volume, narrow work that lend themselves to the specialist models as opposed to the more general intelligence at the frontier.

Part IV

## The model race

84% of tokens in Nov went to models less than 3 months old (Fig. IV.10)

FIG. IV.1

### Open-weight share of tokens and spend

Excludes stealth models.

In last year's report, we wrote that open-weight models had reached an equilibrium at roughly 30% of tokens. That didn't last.

In February, Kimi K2.5 and MiniMax M2.5 climbed to the top of our token leaderboard and pushed open-weight models past 50% for the first time. That lead faded in March when closed-weight releases from Xiaomi (MiMo-V2-Pro) and Alibaba (Qwen3.6 Plus) took turns in the top spot, knocking open-weight share back to 31%. Open-weight reclaimed the majority in late April and never gave it back, reaching 73% by the week of November 9 and 78% by the week of November 23.

While tokens shifted decisively to open-weight, spend stubbornly refused to follow. Open-weight models hovered near 10% of spend through March before nearly doubling in two weeks in July, from 15% to 29%. The catalyst was Moonshot AI's Kimi K3, which launched July 16 and by the week of July 27 had taken 8% of all spend on the platform, less than a percentage point behind Claude Opus 5.

To be clear, closed-weight models aren't shrinking. Spending on closed-weight models still grew nearly 6× from January to mid-November. They simply lost percentage share of a market growing even faster.

FIG. IV.2

### DeepSeek leads open-weight tokens and spend, with Z.ai close behind on spend

Share of open-weight totals by model lab, stealth tokens excluded.

It is a misconception that all open-weight models are low cost. Just as in the closed-weight ecosystem, open-weight models come in all shapes and sizes. Moonshot AI handled 4% of open-weight tokens yet captured 21% of open-weight spend. In October, a million tokens on Kimi K3 averaged $0.66 (blended effective rate), more than OpenAI's GPT-6.1 Sol at $0.53. Developers will happily pay higher prices for an open-weight model if the value is apparent.

DeepSeek led on both volume (46% of open-weight tokens) and spend (31%), with Z.ai nearly matching its spend on roughly a third of the tokens. At the other extreme sits NVIDIA: third in tokens, under 1% of spend, with Nemotron 3 Ultra averaging less than a penny per million tokens.

Seven of the top ten open-weight labs by tokens are based in China. Together they accounted for 83% of open-weight tokens over the full period and 87% in the last eight weeks. Where a model was developed is separate from where it runs. Once weights are published, any provider can serve them (see Part VI). American open-weight players have also moved closer together, with NVIDIA striking a non-exclusive licensing deal with Poolside for its technology in August.

FIG. IV.3

### Top 13 open-weight model families

Share of open-weight tokens by month.

In January 2025, Meta's Llama family accounted for a third of all open-weight tokens. By November 2026, it was below 0.1%. When Meta launched Muse Spark as a closed-weight model in April (while hinting at open-sourcing future versions), Llama had already fallen under 2%.

DeepSeek, by contrast, has proven to be the open-weight leader. Its open-weight share plunged from 30% in January to 17% in March, behind MiniMax, before V4 Flash landed in late April. That release kicked off a run of Flash models that carried DeepSeek to 65% by November. In the week of November 9, V4.1 Flash 1017 alone handled nearly half of all open-weight tokens.

Other open-weight surges proved much less durable. Xiaomi's MiMo family fell from 15% of open-weight tokens in January to 1% in February, and winter spikes from Kimi (19% in February) and MiniMax (22% in March) both failed to translate into enduring market share.

FIG. IV.4

### The closed-model frontier race

Share of closed-model spend by lab. Monthly: models at 2% or more of closed spend in any month. Last 12 weeks: each lab's top three models in the last two weeks; the rest are Other.

On the closed-weight side of the market, the dominance of Anthropic early in 2026 has given way to a competitive race in recent months.

Back in June, Anthropic held 68% of spend across the four closed-weight frontier labs (Anthropic, OpenAI, Google, and xAI). When OpenAI launched GPT-6 Astra on September 3, Astra grabbed 15% of the four labs' spend that month by itself, narrowing the race to 40% Anthropic and 39% OpenAI.

Anthropic answered three weeks later with Claude Opus 5.5, priced at $4 per million input tokens and $20 output (less than half of Astra's $10 and $50 list price). In October, Opus 5.5 took 23% of the four labs' spend on its own and lifted Anthropic back to 52%. Even after that rebound, OpenAI kept most of its year-long climb, ending the period at 27% (up from 12% a year earlier).

Google, which had languished for much of the year, found a spark in the last 30 days. A series of quality model launches led by Gemini 4 Neon vaulted the hyperscaler back into contention. It's fashionable on X to declare this or that lab “cooked” from time to time. The overriding pattern of 2026 shows you're only as good as your last great model.

The last-12-weeks view shows how quickly Google's spark caught. Google held 19% of the four labs' spend in the week of November 9 and 34% two weeks later, when Gemini 4 Neon alone took 12%. Over the same stretch, OpenAI fell from 36% in the week of November 2 to 22%. Anthropic stayed between 42% and 54% every week since October.

FIG. IV.5

### Open-weight models win on volume, closed models win on spend

Top model for each task by share of tokens or spend. Click a group bar to see tasks.

That split between open-weight volume and closed-weight spend holds across nearly every category of work. From October 1 to November 30, DeepSeek V4.1 Flash 1017 led tokens in 29 of 37 tasks despite launching partway through the window, while Claude Opus 5.5 led spend in 18. Software implementation (the largest task by spend) shows the divide cleanly: V4.1 Flash 1017 took 33% of tokens, while Opus 5.5 took 3.5% of tokens and 27% of spend.

There are exceptions. Within software, in the security assessment, which involves evaluating your own code for vulnerabilities, open-weight models led on both tokens and spend. Media workloads (a hefty 12% of classified spend) went largely to dedicated specialists like Nano Banana 2 for images and Seedance 2.5 for video.

Perhaps the most surprising finding: in interactive roleplay, Claude Sonnet 4.5 still led spend at 17% more than a year after launch, outlasting several newer Claude releases. This suggests that there are categories of work where increased intelligence is less valuable than affinity for a given model, whether that's due to writing style or some other quirk of communication.

FIG. IV.6

### The top coding model, week by week

The #1 model's weekly share of programming tokens (or spend), weeks of Dec 1, 2025–Nov 23. Requests classified as programming by topic classifier; the key names each leader.

No model held the top spot in coding tokens for long. Fourteen different models led coding tokens for at least one week. Grok Code Fast 1 led the first nine weeks, starting at 42% in the week of December 1, 2025. Xiaomi's MiMo-V2.5 had the longest run, leading 11 straight weeks from late May and peaking at 44%. Tencent's Hy4 Flash took 42% in the week of November 16.

Claude led coding spend in 44 of 52 weeks, but the leader's share shrank. Opus 4.5 took 74% of coding spend in mid-January. By the week of November 23, the top model, Gemini 4 Neon, held 17%. Only four non-Claude models led a week: GPT-5.2, Z.ai's GLM 5.2, GPT-6 Astra, and Gemini 4 Neon.

Claude models benefitted from a scattered landscape at the start of the year when many key competitors chose to focus on things other than agentic coding. By November, effectively all of the major labs have made programming capability the primary goal with each new model release.

FIG. IV.7

### DeepSeek went from 3% to 36% of coding tokens, but Anthropic still takes the most coding spend

Share of programming tokens (or spend) by lab, 4-week rolling average. Ten largest labs.

Across all closed-weight spend, Anthropic held off OpenAI—but cracks in the coding market specifically appeared by early fall. Anthropic took 76% of coding spend in the week of January 19 and still held 63% through early July. By the week of September 28, OpenAI had passed it, 28% to 25% (four-week rolling averages). Anthropic retook the lead a week later as Opus 5.5 ramped up, reaching 39% by the week of November 9.

Coding tokens changed hands far more often: of the ten largest labs, seven led the group at some point during the year. DeepSeek climbed from 3% to 36% over the year, peaking at 38% in the week of November 9, and has led since late September.

Open-weight labs are taking a serious share of coding spend, too. In the week of November 9, Moonshot AI (13%), Z.ai (12%), and DeepSeek (9%) captured a combined 34% of coding spend, up from 4% in the week of December 1, 2025. That puts the three open-weight labs within five points of Anthropic's 39%. This augurs well for open-weight model economics in the future, given that agentic coding is the most well-established market for frontier AI.

FIG. IV.8

### The smartest models are not always the most used

November share of OpenRouter tokens or spend. Dot size shows the other measure.

2026 also saw an explosion of benchmarks, quantifying the performance of different models, harnesses, and combinations of the two on specific sets of tasks. Benchmarks proliferated at a more rapid clip than the models themselves and it seems as though new assessments launch daily.

However, benchmark leaderboards and real-world traffic tell very different stories. Of the ten highest-scoring models on the Artificial Analysis Intelligence Index, only Claude Opus 5.5 and Claude Sonnet 5.5 took more than 1% of OpenRouter tokens in November. (Six of the ten launched during November, so their shares cover only part of the month.) Opus 5.5 still led all models in spend, at 14%, showing that developers will pay up for frontier intelligence on high-value work.

Token volume is an imprecise measure of utility, but even as a proxy the gap between benchmark rankings and tokens is startling. DeepSeek V4.1 Flash 1017 ranked 19th on the index, with roughly half the score of the top model (Claude Fable 5.2), yet it and the original V4.1 Flash together handled more than a third of all tokens. Price explains a large part of the gap: $0.02 per million tokens on V4.1 Flash 1017 versus $0.59 on Opus 5.5 (blended effective rates), a difference of about 30×. Models that are capable enough at a fraction of the cost can win significant share.

FIG. IV.9

### Model half-lives have gotten shorter

Weekly share of OpenRouter tokens for the 25 most-used models in 2026.

No model spends a full year at the top. Some barely get two weeks. GPT-5.6 Luna peaked at 18% of all tokens in the week of September 7 and lost more than half of that share by the week of September 21. Often the biggest threat is a model's own successor: DeepSeek V4.1 Flash hit 28% of tokens in the week of October 5, then fell to about 10% two weeks later as V4.1 Flash 1017 surged to about 20%.

Open-weight models do have one durability advantage: they can outlive their makers' deprecation schedules. DeepSeek retired V4 Flash from its own API when V4.1 Flash launched in September, yet third-party providers kept serving the weights, and V4 Flash 0731 still handled about 2% of all tokens in mid-November. With a closed-weight model, once the lab turns it off, it's gone.

FIG. IV.10

### Tokens flow quickly to new models

Monthly share of tokens by model age.

Most traffic on OpenRouter now runs on models that didn't exist a quarter ago. By October, 82% of all tokens went to models less than three months old (up from 52% in November 2025), and 43% went to models less than a month old. Over the same stretch, models older than six months dropped from 19% of tokens to just 6%.

This combined with the increased pace of model launches means that each model has a narrower window in which to win and retain new users.

FIG. IV.11

### Lab retention varies widely over time

Accounts using a lab N months after their first month, relative to month 1 (month 1 = 100%), cohorts by first month usage.

Methodology note

Cohorts run Dec 2025–Oct 2026.

Active means at least 100K tokens to that lab in the month (the same bar sets each account’s first month).

All labs shows the Dec 2025–Apr 2026 cohorts combined, sorted by month 6.

Among accounts that first tried a lab between December 2025 and April 2026, no lab had more than 41% as many active accounts in month six as in month one. DeepSeek led at 41%, followed by Google (38%) and Anthropic (37%), while Xiaomi was at just 16%. Indexing to month 1 sets aside accounts that tried a lab once and left. Trying a new lab on OpenRouter can be as simple as changing a model name, so many of those accounts were never intending to incorporate a model fully into their workflows.

The reference timeframe can also change conclusions. Z.ai had 65% as many active accounts in month 2 as in month 1, level with Anthropic and Google, but just 20% by month 6. DeepSeek did the opposite: it was at only 53% in month 2, then held steady and finished first.

DeepSeek's later cohorts held on even better. Accounts that joined in May and June (after V4 Flash launched) had 65% and 68% as many active accounts in month 3 as in month 1, ahead of Anthropic's 51% and 53%. The July cohort was the exception, at 53% against Anthropic's 56%.

FIG. IV.12

### Launch cohorts have higher retention than users who come later

Share each weekly cohort still using the model N weeks after its first week.

Last year, we described the Cinderella "glass slipper" effect: when a new model fits a workload well, its earliest users tend to stick with it, while later adopters move on more quickly. This year's releases follow the same pattern. Across all 11 major 2026 models with enough data to compare, launch-week users were more likely than later cohorts to still be active four weeks after starting (34% versus 11% for GPT-5.6 Luna, and 21% versus 10% for Kimi K3).

So when are these early adopters convinced to switch models? It's most common when a successor model in the same family arrives. DeepSeek V4 Flash held about 20% of its launch-week users for three straight weeks before V4 Flash 0731 launched on July 31. By the week of August 10, that share was down to 14%. GPT-5.6 Luna followed the same curve: its active launch-week share fell by about a third between the weeks of September 14 and September 28, right across GPT-6 Luna's September 22 launch.

It is easy to frame these model swapping decisions as a reflection of "loyalty" to one lab or another, but that may be the wrong frame for this market altogether. In October, accounts spending at least $10,000 a month used an average of 44 models, up from 23 in June. At the high end of the market, customers are running dozens of models side by side and rotating new releases in as they ship.

Part V

## Price per million tokens

−84% blended price per 1M paid tokens, Jan to Nov 2026

FIG. V.1

### Blended price per 1M tokens fell 84%

Weekly spend per 1M paid tokens, Jan–Nov.

In the first full week of January 2026, a million paid tokens on OpenRouter cost users an average of $0.88. By the week of November 23, that same million tokens cost $0.14, a drop of 84%.

Blended prices hovered between $0.60 and $0.80 through the spring, then broke sharply downward in mid-summer, falling from $0.57 in the week of July 13 to $0.28 by early September before grinding down to $0.14 by late November.

FIG. V.2

### Why has price per token fallen?

Decline in blended price per 1M tokens split into component parts.

Methodology note

Shapley decomposition: each driver's effect is averaged over every order of applying the drivers, then shown as its share of the log change in % of the Jan 5 price; each model keeps its own cached and output shares; the caching and I/O steps shift every model by the platform-wide change.

“Billed vs list price” is what remains: billed spend against list prices (cache writes, long-context tiers, provider discounts, fees).

Covers text models with list prices, about 99% of tokens.

January list prices predate our pricing history for most endpoints, so same-model price cuts are measured from each endpoint's first recorded price.

Where an endpoint's billed spend is far from its recorded list price (new Gemini models bill at half their recorded price; Claude Haiku 5.5 bills above), its list prices are rescaled to billing.

There is a seemingly easy story to tell here, one in which labs slashed their list prices in a race to the bottom. And we have seen model makers cut prices on successor models, sometimes dramatically (Haiku 4.5 to Haiku 5.5 fell 85% at a constant token mix, for instance).

Across all AI usage, though, these cheaper successors did little to move prices. Instead, three structural shifts in the traffic itself did almost all of the work: prompt caching accounted for 33 percentage points of decline (as the cached share of paid input jumped from 28% to 85%), traffic migrating to open-weight models accounted for 28 points, and a more input-heavy traffic mix accounted for 16 points.

Newer models launching at lower prices shaved just 3 points off the total. In this view, "newer models" captures traffic moving to successor models or switching to cheaper models within a group; “list price cuts” captures the same model on the same provider getting cheaper.

Launch prices for new models did often fall, but not uniformly. Moreover, the mix of traffic between expensive and cheaper models varied greatly over the year. Moving volume toward cheaper open-weight models pulled the platform average down dramatically, while pricier releases and upmarket shifts at several labs absorbed much of the savings from lower successor prices.

FIG. V.3

### Inference providers improved agentic cache rates dramatically

Each bubble is an inference provider, open-weight models only. Agentic cache rate is the cached share of agentic prompt tokens. Providers with 5B+ agentic prompt tokens and at least 10% cache rate.

Agentic cache turned out to be a bigger cost lever than any cut to list prices. Across the open-weight inference ecosystem, providers raced to pull that lever. In January, only 14 open-weight providers met our threshold for meaningful agentic traffic, and their median cache rate sat at 55%. Only one provider (DeepSeek itself) had crossed 80%.

By November, the field had expanded fivefold to 75 providers, and the median agentic cache rate had climbed to 91%. Sixty-one of those 75 providers were above 80%, and 41 topped 90%, led by DeepSeek (99%), Databricks (98%), Pareto Inference (98%), and Inferact vLLM (96%). Some of the individual turnarounds were dramatic: SiliconFlow went from 16% in January to 91% in November, and NVIDIA climbed from 11% in June to 91% by November.

Had agentic cache rate remained flat over the year, OpenRouter customers would have been hit with hundreds of millions in increased costs.

FIG. V.4

### Open-weight tokens grew faster and prices declined further

Change in weekly paid tokens, total spend, and price per token, indexed to the week of Jan 5.

The second driver of token price decline was a classic mix shift. Between early January and late November, paid open-weight tokens exploded 123×, compared with 15× for closed-weight models. Paid spend followed the same direction on a smaller scale, growing 26× for open-weight models and more than 6× for closed-weight.

Both sides of the market got much cheaper on their own: blended price per token fell 79% for open-weight models and 58% for closed-weight. Yet the overall platform price fell 84%, more than either group individually. Because open-weight models started much cheaper and grew about eight times faster in volume, the shift of traffic toward them pulled the platform average down faster than either group's own price fell.

FIG. V.5

### Agentic keys now send 94 input tokens per output token

Paid input tokens divided by output tokens, split by key type.

The third big driver comes from the shape of agentic traffic. Because output tokens cost several times more than input tokens (and 28× as much as cached input), sending more input for every token of output mechanically lowers a customer's blended price.

Across all paid traffic, the ratio of input to output tokens roughly quadrupled, from 11.5 in early January to 45.7 by late November. Human keys experienced almost none of that shift as they hovered around 8 input tokens per output token all year. Agentic keys drove essentially the entirety of the change from an average of 61 input tokens per output token in January to 94 in November.

FIG. V.6

### 7 of 11 successor models launch at lower list prices

List price per 1M tokens of each family’s most-used January model and its November successor, priced at the January platform input, output, and cache mix.

Finally we arrive at list prices themselves. Model labs rarely discount an existing model. They prefer to reset pricing when they ship a successor. Across 11 major model families (comparing each family's top January model to its November successor at January's platform token mix), seven launched cheaper.

The steepest cuts landed in the smaller, high-volume tiers: Haiku 5.5 led the way at 85% below Haiku 4.5 ($1.08 to $0.16 per million tokens), GPT-6 Luna launched 68% below GPT-5 mini ($0.33 to $0.11), and DeepSeek V4.1 Flash 1017 arrived 37% below V3.2 ($0.25 to $0.16). Even Anthropic's flagship tiers stepped down, with Sonnet 5.5 down 34% and Opus 5.5 down 20%.

Prices can and do increase as well, as labs push upmarket with more capable releases. Moonshot AI's Kimi K3.1 Pro launched 175% higher than Kimi K2 ($0.69 to $1.91), Gemini 3.8 Flash rose 38% over Gemini 3 Flash, and Z.ai's GLM 5.3 climbed 36% above GLM 4.7.

FIG. V.7

### Each lab saw prices fall for different reasons

Blended price per 1M paid tokens by lab. The model category combines list price cuts, the open vs. closed mix, and newer models.

Every major lab saw price per 1M tokens fall in 2026, yet no two labs got there the same way.

DeepSeek saw the sharpest drop of all, dropping 90% from $0.34 to $0.03 per million tokens, driven by cheaper new releases (−43 percentage points of the change) and a massive leap in caching (its cache rate jumped from 8% to 91%).

Anthropic fell 70% ($2.72 to $0.82) and is a great example of the interplay between price cuts and token traffic. List price declines on Haiku 5.5, Sonnet 5.5, and Opus 5.5 combined to cut prices by 31 points (led by Opus at -18 points). Meanwhile, traffic shifted in both directions at once. On the expensive end, Opus grew from 30% to 47% of Anthropic's tokens (and even pricier Fable took 6%). However, cost-effective Haiku also more than doubled from 11% to 24%, leaving family mix at effectively zero.

Moonshot AI moved upmarket with Kimi K3 and K3.1 Pro added 62 percentage points to its price change, yet higher cache rates (37% to 91%) and input-heavy coding traffic pulled its effective price down 30% anyway ($0.63 to $0.44).

Google fell the least, down 27% ($0.72 to $0.52), held back by pricier newer models (+9 points) and a smaller caching gain (29% to 51%) across its more human-heavy traffic.

FIG. V.8

### Agentic traffic saw larger price declines than human traffic

Blended price per 1M paid tokens split by API key type.

Splitting the price drop by key type shows how agentic traffic flipped from the most expensive workload on OpenRouter to the cheapest.

In the first week of January, agentic keys paid $1.00 per million tokens, more than human keys at $0.82. By November, agentic keys were down 88% to $0.12, less than a third of what human keys paid. For agentic keys, the move to open-weight models and higher cache rates carried almost equal weight. Human keys saw much smaller gains from caching and open-weight models, relying mainly on newer models (-24 points) for their savings.

FIG. V.9

### Media creation remains costly per 1M tokens

Share of classified tokens vs. average price per 1M tokens. Bubble size shows the number of requests.

Across 39 tasks in our taxonomy, effective token prices span more than two orders of magnitude, from $0.05 per million tokens for embeddings to $10.87 for speech transcription.

Most high-volume text work clusters in a tight band between $0.07 and $0.28 per million tokens. Software implementation (the largest task, at 18% of classified tokens) averaged $0.15, debugging averaged $0.12, and classification and tagging (the second largest, at 16%) averaged $0.10.

Media workloads sit in an entirely different price regime: image generation averaged $3.15 per million tokens, video generation $6.32, speech synthesis $9.53, and speech transcription $10.87. Media accounted for 12% of classified spend despite generating barely 1% of tokens.

Among pure text workloads, math and logic is the lone outlier at $1.01 per million tokens, more than 6× the blended price of software implementation. It appears solving advanced math requires heavy use of frontier models and long reasoning traces.

FIG. V.10

### The cheapest model in a lab’s family is not always the most used

Models with paid traffic for the ten largest labs, Oct 5–Nov 1.

Methodology note

Each row is a lab, ordered from highest to lowest token-weighted average price.

Each bubble is one model, placed by blended price per 1M paid tokens (log scale).

Paid usage only (see [VIII.2](https://openrouter.ai/state-of-ai/2026#fig-VIII.2)).

These are the ten largest labs on OpenRouter by tokens. Average prices (on a token-weighted basis) span a 36× range, from $0.98 per million paid tokens at xAI and $0.86 at Anthropic down to $0.027 at MiniMax.

At six of the ten labs, traffic pools at the very bottom of the price ladder. MiniMax M3.1 Flash ($0.003 per million tokens) carried 81% of MiniMax's tokens in the four weeks to November 1. DeepSeek's two cheapest Flash releases ($0.023 and $0.038) combined for 84% of its 230 trillion tokens. Even OpenAI, with an enormous catalog of 53 paid models stretching from $0.05 to $19.25, follows the same pattern: its cheapest model, GPT-6 Luna ($0.052), accounted for 45% of its tokens.

But some labs see much less correlation between price and token volume. At Anthropic, the flagship Claude Opus 5.5 ($0.85) handled 47% of the lab's tokens, three times the share of Haiku 5.5. Google's top model, Gemini 3.8 Flash ($0.48, 28% of its tokens), sits well above its cheaper Gemma and Flash Lite options, while Grok 4.7 ($0.89) carried two-thirds of xAI's volume.

Most shockingly, Moonshot AI's Kimi K3 ($0.66) drove 70% of its tokens. An open-weight lab averaged a higher blended price ($0.59) than both Google ($0.56) and OpenAI ($0.36). The automatic assumption that open-weight implies cheap and closed-weight denotes expensive is less and less applicable these days.

FIG. V.11

### Tokens up 52× in 2026, spend up 8.4×

Weekly paid tokens, spend, and average price per token, indexed to the week of Jan 5 (1×), through the week of Nov 23.

Methodology note

Paid usage only: excludes free models, bring-your-own-key (BYOK) traffic, resellers, and internal accounts (see [VIII.2](https://openrouter.ai/state-of-ai/2026#fig-VIII.2)).

For the first nine months of 2026, AI resembled a textbook case of the Jevons paradox. As blended token prices fell, developers kept finding new workflows to automate, pushing aggregate spending up alongside token usage. From the week of January 5 to the week of November 23, paid tokens grew 52×, price per token fell 84%, and total paid spend climbed 8.4×.

There's been a bit of a wobble since. Weekly paid spend reached 8.2× January in the week of October 5 and then flattened for six weeks, sitting at 7.6× on November 16 even as paid tokens rose from 31× to 44×. Spend only passed its October level in the last week of November. Viewed in a month-over-month growth perspective, the divergence is stark: spend growth hovered in low-single digits by late November while token growth stayed at 33%.

There's a distinct possibility that developers and businesses simply got more disciplined about AI budgets after months of rapid expansion, or that ultra-cheap agentic models like DeepSeek V4.1 Flash 1017 temporarily absorbed demand that would otherwise have gone to pricier tiers. We've seen this before. Weekly spend also stalled for about six weeks in October and November 2025, and for about seven weeks at the end of 2024. Both times it roughly quadrupled over the next four months.

Jevons paradox holds that added aggregate consumption can more than offset initial savings—but it doesn't say over what timeframe. We may see this relationship between spending, tokens, and price change drastically over time and yet still fulfill the paradox's definition in the long run.

Part VI

## Inference marketplace

65 → 108 inference providers serving traffic, Dec 2025 vs. Nov 2026

FIG. VI.1

### Open-weight traffic is served by ever more providers

Providers serving each open-weight model with traffic, monthly. The purple dashed line is the 90th percentile: only one in ten open-weight models has more providers.

Once a lab publishes its weights, anyone with GPUs can compete to serve them. In November, 50 different providers served DeepSeek V4.1 Flash 1017 on OpenRouter.

Between December 2025 and November 2026, the number of inference providers serving traffic on OpenRouter grew from 65 to 108. Those providers are not spread evenly across the catalog. The average open-weight model went from 3.3 providers in December to 4.4 in November. Weight that same average by token volume, however, and it quadrupled from 9 providers to 38.

Inference clouds are following the same power law as developers in many ways. Rather than hosting an expanding long tail of releases, providers are swarming the handful of blockbuster open-weight models where agentic volume lives today.

This is a double-edged sword, of course. While it's impressive to watch cost fall and quality rise in the most competitive inference markets, there is some worry that new models will fail to make an impact simply due to lack of available compute.

FIG. VI.2

### DeepSeek V4.1 Flash 1017 has 50 providers and a 17× price range

Effective price per 1M tokens by provider serving DeepSeek V4.1 Flash. One bubble per provider; size = total tokens.

One model, 50 providers all serving the exact same weights. It'd be reasonable to assume that prices would converge on a single commodity rate, but that hasn't taken place. Between October 31 and November 30, effective prices spanned nearly 17×, from $0.0064 to $0.107 per million tokens, with a token-weighted average of $0.019.

Open-weight inference is not a simple race to the lowest sticker price. Speed, uptime, cache hit rates, and available capacity in combination decide where requests are routed. Minute-to-minute swings in performance can also send tokens to new providers on a dime. Then there's the added layer of capacity, as almost no single provider can handle the entire inference load by itself.

FIG. VI.3

### The models with high traffic have the most provider attention

Open-weight models by cost and provider count; bubble size = total tokens.

Perhaps unsurprisingly, models with strong token traffic are the most attractive for inference providers to serve.

Yes, the most crowded models are often remarkably cheap: DeepSeek V4.1 Flash (41 providers at $0.04), DeepSeek V4.1 Flash 1017 (38 providers at $0.02), and GLM 5.3 Flash (42 providers at $0.06).

But low prices aren't what draw the crowd. GLM 5.3 had the most providers on the platform (43) and still averaged $0.22, while Kimi K3 drew 24 providers at $0.59. Meanwhile, some of the cheapest models on OpenRouter—tiny specialists under a fifth of a cent per million tokens—ran on just one or two providers.

Price still matters at launch: a new model (and its providers) needs a competitive price per token to be considered for developer workloads at all. Once a model wins traffic, though, providers follow the volume, whatever it costs.

FIG. VI.4

### No single provider has a permanent lead

Rank among the top providers by share of open-weight tokens served monthly on OpenRouter.

Topping the open-weight provider leaderboard on any given day is tough. Over a full year, the leaderboard sees a lot of variety.

Among the seven largest open-weight inference providers in recent months, six held the number 1 spot for at least one month since last December. MiniMax led four months in the first half of the year before falling to sixth by November. Novita led in January, May, and July, then slid to seventh by October. Relace wasn't even in the top group until August, then vaulted straight to first in September, and sat fifth a month later. Even DeepInfra, who managed to open and close the period on top, dropped as low as fifth in between.

Every time a new flagship model launches, this ranking resets around whichever providers can spin up expansive, fast, well-cached capacity.

FIG. VI.5

### The live marketplace incentivizes faster, higher quality tokens

Each dot is one provider endpoint, daily, Oct 11–Nov 30. Green zone = where the router sends the bulk of requests.

To see why those rankings churn so quickly, it helps to look to the details of how requests get routed. Until October, OpenRouter's default router ranked providers primarily on input token price. That pushed prices down, but with some unintended consequences: cheap endpoints won traffic even if they became slow or unreliable and a low input price didn't always translate into a low effective cost once cached and output tokens were counted.

In late October, we rebuilt the router around a simple question: what does a good answer actually cost? Instead of sticker price alone, the new routing algorithm tracks each endpoint's real-time Routing Cost across realized effective price (including cache hit rates), speed (time to first token and throughput), reliability, rate limits, and output quality (such as well-formed tool calls).

The green zone above shows that marketplace incentive in motion. Endpoints inside the zone (within 1.3× of the best endpoint's expected total cost) capture the bulk of requests, which means a faster, more reliable provider can charge more and still win volume. After the new router rolled out across 100% of traffic in mid-October and expanded to all models in early November, the competitive band tightened dramatically.

Providers responded. On both models, roughly half of all active providers (27 of 51 on DeepSeek V4.1 Flash 1017, and 22 of 41 on GLM 5.3 Flash) broke into the green zone on at least one day in November. That's even more impressive when you consider that the green zone itself has shifted down and to the right, requiring higher speeds and lower all-in price per token across the board.

We expect that future iterations of the routing incentive structure will continue to drive prices down across open-weight models and reward the best inference providers with a higher share of potential tokens.

Part VII

## AI in organizations

3.2 → 4.6 average models used per paid account, Jan vs. Nov 2026

FIG. VII.1

### The most multi-model AI startups now use 19 models a month

Distinct models (or labs) each paid account used per calendar month, Jan–Nov 2026, by customer type.

Methodology note

AI startups are private companies identified as AI companies; enterprises are managed accounts and organizations with 500+ employees; developers are other accounts with coding signals (coding-app traffic, heavy tool calling, or an engineering title).

The median account uses more models than half of its segment, and the 90th percentile account uses more than nine in ten.

As may be expected of OpenRouter users, single-model accounts are few and far between. Between January and November 2026, the average paid account on OpenRouter expanded from 3.2 models to 4.6.

Even at the median, multi-model routing is already the norm: the typical startup ran 4 models across 3 labs in October and the typical enterprise ran 3 models across 2 labs.

By November, the top tenth of startups (90th percentile) were routing across 19 models and 8 labs in a single month, up from 15 models and 7 labs in January. The top tenth of enterprises climbed right alongside them, rising from 14 models to 18.

Even as the number of models per company rises, organizations will often keep the majority of their usage on a single model. This hub-and-spoke approach, where one model serves as the "daily driver" and others fan out to specific workloads, applies to about 60% of the organizations on OpenRouter today.

FIG. VII.2

### 57% of enterprises used more tokens in November than June, yet nearly a third saw spending fall

Enterprise accounts (managed accounts and organizations with 500+ employees) with $100 in spend in June and November. An account spent more if its spending rose at least 10%.

In a more narrow experiment, we tracked 2,734 enterprise accounts that spent at least $100 in June, were still paying in November, and moved their daily paid token volume by at least 10% in either direction. 57% of those accounts sent more tokens per day in November than they did in June. Yet 31% of those growing accounts spent the same or less to do it.

Startups were close behind: 52% sent more tokens in November than in June, and a third of those growing startups spent the same or less.

This is the payoff of a competitive multi-model market: AI usage can grow substantially while spend growth slows or even reverses.

FIG. VII.3

### Which limits do organizations care about most?

Share of guardrails by customer type.

Spend limits are the universal starting point, appearing in nearly half of all guardrails set by large organizations (49%), startups (46%), and developers (45%). Outside of simple spend caps, customers differ widely in their utilization of more targeted restrictions.

Large organizations lean heavily on zero data retention (ZDR; 37% of their guardrails), followed by model allow/block lists (27%) and provider controls (25%). Hobbyists reverse that order, putting provider allow/block lists first at 38% while enforcing ZDR in fewer than one in five guardrails.

Strict data-region pinning remains rare everywhere, showing up in just 4% of guardrails even at large organizations (although demand for in-region routing has spiked in recent months).

FIG. VII.4

### Spend limits are common and rarely reached

100,000+ guardrails set a spend limit in October and % that hit said limit.

43% of the 247,000 guardrails on OpenRouter set a spend limit. Yet in October, almost none of the active API keys under those limits ever tripped them.

95% of spend-limited API keys stayed below 80% of their ceiling and only 2% actually hit it.

Perhaps the spend limits themselves are affecting usage within these guardrail accounts, but it's more likely that they are acting like circuit breakers. They exist to prevent unintended worst-case failures without throttling normal production traffic.

FIG. VII.5

### ZDR is a prerequisite for more and more usage

Accounts with ZDR enforcement (current setting), monthly share.

Zero Data Retention (ZDR), which limits routing to inference providers that have committed not to log or retain prompts and completions, has become a default part of the enterprise AI approach.

The small sliver of accounts with ZDR enabled accounted for 16% of all tokens on OpenRouter and 22% of total spend (up from 9% of spend a year earlier).

ZDR is no longer a niche compliance feature. More than a fifth of every dollar spent on OpenRouter now comes from accounts with ZDR enabled. For inference providers chasing high-value enterprise workloads, supporting ZDR is a prerequisite rather than a differentiator.

Part VIII

## Data and methodology

3.13Q tokens and 209B generations, Dec 2025–Nov 2026

FIG. VIII.1

### Year over year, tokens grew 2,365% and generations 595%

FIG. VIII.2

### Definitions

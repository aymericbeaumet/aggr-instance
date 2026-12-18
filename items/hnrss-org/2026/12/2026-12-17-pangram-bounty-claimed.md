---
title: Pangram Bounty Claimed
link: https://www.pangram.com/blog/false-positive-bounty-update-2026
source: hnrss-org
published: 2026-12-17T22:46:08Z
updated: 2026-12-17T22:46:08Z
first_seen: 2026-12-18T14:54:43.681516705Z
authors:
- Philpax
content: extracted
html: 2026-12-17-pangram-bounty-claimed.html
remote_preview:
  url: https://cdn.sanity.io/images/6vunltag/production/cbd8fbb4591a1577dda6cc5c8da0b1adf96e0bff-1600x836.png?fit=max&w=1200&fm=jpg&q=90
  alt: Pangram Bounty Claimed!
---

On November 30th, 2026, we at Pangram decided to offer a false positive bounty: a $2,500 reward for the first person who was able to provide a human-written text of at least 750 words, published no later than 2021, that Pangram scores as 75% or higher as AI or AI-assisted.

We decided to have this contest because rigorous testing and evaluation is very important to us. Every verifiable false positive we find is valuable, as it tells us something new about Pangram, and ways we can improve it.

Today, we are pleased to announce that the bounty has been claimed!

The bounty winner, who wishes to remain anonymous, tried a couple of different approaches to try to claim the prize, one of which was a large-scale sweep of online content pre-2019. Over the course of three days, they used three small classification models, including a ModernBERT-based model, to score candidate examples based on embeddings and structural features. The winner used these classifiers and 43 subagents to filter over 214 million words of online fiction and 34.6 million Common Crawl pages. Through this process, they narrowed their set down to 9,793 texts, scoring 4.5 million words locally. However, this turned out to not be the winning approach, as none of the documents they tested produced a passing false positive – the closest one was a guided imagery script with a 52% score on 754 words.

In parallel, the tester's intuition led them down a different path than this large-scale agent analysis. They tested an AI transcription of an early-2000s erotic hypnosis audio, and found that Pangram classified some of it as AI. While an AI transcription of an audio file wouldn't meet the bounty criteria, they followed this trail, pointing Google's Gemini 4 Neon at a Google Drive folder uploaded in 2020 containing over 1,000 erotic hypnosis scripts. After ranking and filtering by length, they identified three documents to test with Pangram, and one of them turned out to be an actual false positive that met the bounty criteria.

The submission included a link to the full Google Drive folder, which I will not share here, but I can confirm the Google Drive metadata for the hypnosis scripts folder appears legitimate.

You can find the full Pangram report [here](https://www.pangram.com/history/4b38ce52-cdec-4c84-864c-ddd0581bc2f6?utm_source=pangram_share&utm_medium=copy_link) (content warning: NSFW).

Judging this bounty was quite difficult. We had some early submissions that were close: one collection of real human sentences compiled by a Python script and hosted on GitHub. After a lot of deliberation, ultimately we decided that this wasn't technically "authored by a human". Another submission linked to a faked GitHub repository that had recently been force-pushed with LLM text and forged commit timestamps. Very clever!

What have we learned from this? Well, Pangram's 1 in 10,000 false positive rate for texts above 50 words held up quite well. I think we likely have a much stronger claim at 750 words, given the amount of effort expended while searching for a single 750-word false positive.

But also, thanks to the help of our participants, we have been able to identify a new category of error in Pangram: repetitive, hypnotic text. Thanks again to the winner for helping us find this error so we can continue to improve our model going forward.

Both organizing this contest and finding this false positive took extensive effort from several determined individuals. I am grateful to everyone who helped make this happen. [@nition](https://x.com/Nition) was the one who initially had the idea, and [@cauliflwr\_human](https://x.com/cauliflwr_human) (who originally found that [Tao Lin's whale poem was a false positive](https://x.com/max_spero_/status/2122032840204226687)) was gracious enough to roll over their winnings into a new bounty.

Congratulations again to our winner! I hope to be able to put together another contest in the near future, so keep your eyes out for an announcement in the new year.

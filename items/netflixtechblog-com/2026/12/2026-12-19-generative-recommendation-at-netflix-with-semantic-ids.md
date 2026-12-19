---
title: Generative Recommendation at Netflix with Semantic IDs
link: https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4?source=rss----2615bd06b42e---4
source: netflixtechblog-com
published: 2026-12-19T11:16:31Z
updated: 2026-12-19T11:16:32.384Z
first_seen: 2026-12-19T14:33:10.559674040Z
authors:
- Netflix Technology Blog
labels:
- generative-recommendation
- large-language-models
- personalization
- post-training
- semantic-id
content: feed
html: 2026-12-19-generative-recommendation-at-netflix-with-semantic-ids.html
remote_preview:
  url: https://cdn-images-1.medium.com/max/1024/1*1M8jOLbOfP4tG3IfWwV1GQ.png
---

By Sejoon Oh, Fernando Amat Gil, Evan Smothers, Dan Iter, Mark Thornburg, Dawit Mureja Argaw, Sourabh Medapati, Thea Wang, Ria Verma, Qiuling Xu, Harshit Syal, Ehsan Gholami, Moumita Bhattacharya, and Ashish Rastogi

A newly released show arrives with a synopsis, a cast, and plenty of information about its story. What it does not yet have is much viewing history. For a recommender, that makes finding the right audience harder. At Netflix, we are exploring how a large language model (LLM) can recommend titles and answer questions about them. Semantic IDs (SIDs) connect the model’s understanding of content to specific catalog entries, including titles without viewing history. In this post, we compare two ways of integrating SIDs into the LLM. In our offline experiments across diverse global users, autoregressive SID prediction (i.e., generating one SID token at a time) offered better recommendation quality and lower training cost. Multi-token SID prediction (i.e., generating all its tokens in parallel) served more requests per second & lower recommendation accuracy.

### Giving titles a meaningful identifier: Semantic IDs

A conventional catalog ID is a lookup key. The number itself tells a model nothing about how one title relates to another. A semantic ID (SID) \[1\] represents a title as a short sequence of learned codes derived from its content. In our experiments, each ID contains four tokens, which the language model can learn to generate.

![](https://cdn-images-1.medium.com/max/1024/1*1M8jOLbOfP4tG3IfWwV1GQ.png)\
Figure 1. Content metadata becomes a four-token semantic ID. Similar titles can share a prefix, giving a new release a connection to titles the model already knows. The codes shown are illustrative.

Early codes capture broad similarities; later codes refine the representation. Two related thrillers might therefore share the beginning of their IDs, as Figure 1 illustrates. These codes are learned from content representations (e.g., embeddings), rather than assigned as genre labels.

This helps with cold start: recommending titles before they accumulate viewing history. A new title receives a SID from its content, connecting it to similar titles the model already knows. Therefore, we can recommend this new title to users based on the prefix similarities with existing titles.

### A shared model for recommendations and content questions

We add SID tokens to the LLM’s vocabulary and train it on recommendation examples, questions about titles, and general instructions. For a recommendation request, the model reads a member’s interaction history and context, then generates the SID of a relevant title. For a content question, it produces a hybrid answer of text and SIDs.

Our content questions are generated from title metadata and cover tasks such as describing a movie or comparing two shows. The training examples refer to titles using both their names and their SIDs, connecting the representations used for language and recommendations.

The model uses its standard text-generation output layer for recommendations, replacing a previous catalog-sized ranking layer (i.e., an auxiliary retrieval head). We still evaluate recommendation, content, and language quality separately.

### Generating a single SID token at a time or all at once

![](https://cdn-images-1.medium.com/max/1024/1*KgGGUT4I3CQ7oLFcmfqXbQ.png)\
Figure 2. Autoregressive generation conditions each new token on the existing prefix. MTP predicts the codes in parallel from a shared context. Beam search retains several candidates; only one path is shown.

The first approach uses autoregressive generation, the same basic process an LLM uses to write text. It predicts the first SID token, then predicts the next SID token using the ones that came before it. Beam search keeps several possible SID prefixes in play, comparing them as the sequence grows. The model can explore multiple candidate titles before returning recommendations.

Multi-token prediction (MTP) \[2\] adds separate output layers that predict all four codes in parallel, as shown on the right of Figure 2. Each prediction uses the same context without seeing the other predicted codes. That is faster to serve, but individually plausible choices may form a poor complete SID, as it does not enforce any dependencies between SID tokens.

To strengthen MTP, we add a training objective that rewards ranking the correct title above alternatives. This evaluates the score of the complete SID, helping the parallel predictions work together. We compare this improved version of MTP with autoregressive generation.

For autoregressive retrieval, we also conduct constrained decoding, which constrains every step to valid SIDs in the eligible catalog for that request. This keeps the model from producing SIDs that cannot be resolved to an eligible title. We reuse the computation for a member’s history across beam-search candidates to reduce repeated work.

### Offline results

We evaluated both approaches (single-head autoregressive vs MTP) using Qwen3–8B, an open-weight LLM with eight billion parameters, while keeping the SIDs and training data mixture the same. A smaller model provided an additional check. Our offline tests covered overall ranking, discovery (i.e., predicting titles a user never watched before), members with limited viewing history, and titles introduced after the training cutoff. We also evaluated content question-answering capability and general language capabilities (e.g., IFEval & MMLU).

For recommendations, we use normalized mean reciprocal rank, or nMRR, which rewards placing relevant titles near the top of the results. Content question-answering accuracy is assessed by an LLM judge. The percentages below are relative changes in offline metrics.

### Sequential vs parallel SID prediction

On the 8B model, autoregressive generation improved overall ranking by 2.0% and discovery ranking by 7.3% relative to MTP. Content question-answering accuracy improved by 2.0%, and training cost was 62% lower.

MTP had a clear serving advantage, processing about 75% more requests per second in our setup. It also held a small advantage on new-title ranking: the autoregressive model scored 0.8% lower on that metric. The smaller model favored autoregressive generation across all the quality metrics we reported.

![](https://cdn-images-1.medium.com/max/1024/1*WoSipTzM_0EHhsajU_UjJQ.png)\
Figure 3. Single-head generation versus MTP on Qwen3–8B. Quality changes are relative percentages; system measurements use MTP as 1.0. The comparison with our earlier non-SID model is reported separately in Table 1.

We chose autoregressive generation as the default for this setup because of its overall quality and training cost. MTP remains useful when serving throughput is the priority or when an application needs scores for every title in the catalog.

### Comparison with our previous model

We also compared the complete system, including SIDs and our training optimizations, with the earlier model that used a separate ranking layer and no SIDs. Both used the Qwen3–8B backbone.

![](https://cdn-images-1.medium.com/max/1024/1*kvoCVqQ1Gs8wA9COZBGWcA.png)\
Table 1. Full SID system versus the previous non-SID model on Qwen3–8B. Relative changes after initial fine-tuning, before the additional reinforcement learning stage.

The largest gain (+77.3% accuracy boost) was for new titles, where viewing history offers the least help. This supports using content-based IDs for cold-start recommendations.

However, after fine-tuning with the expanded SID vocabulary, the model performed worse than the non-SID baseline on both instruction-following and general-knowledge benchmarks. A model that recommends well still needs to handle ordinary language requests reliably. Hence, we conducted an additional reinforcement learning stage, which improved instruction following significantly (e.g., IFEval becomes +12.8%).

We also found that training on content questions substantially improved answers to those questions, while leaving overall ranking nearly unchanged. Sharing a model does not guarantee that its tasks will improve one another. This result motivates experimenting with separate stages for learning content in continual pre-training and learning to recommend in supervised fine-tuning.

### Making training more efficient

We also improved the training system. We packed examples of different lengths together to reduce wasted computation on padding, reduced memory use when training over the large vocabulary, and improved how training state is distributed across GPUs.

With the full set of changes, training was about 2.8 times faster and cost 73% less than the previous non-SID baseline. These savings reflect the combined model and systems changes, and allow us to run more experiments within the same budget.

### Next steps

Our next steps include testing these findings in online experiments, exploring different SID lengths and task mixtures, and making the model less sensitive to how a request is phrased. Titles with unfamiliar SID patterns may still need additional content in the prompt or a model update. SIDs give us a useful starting point for those titles, but catalog changes and language quality will remain part of the evaluation.

Please refer to the original paper \[3\] for methodological and experimental details.

### Acknowledgment

We’re deeply grateful to our stunning colleagues and leaders across the AIMS and AIP orgs, and to the Member Foundation team, whose expertise, thoughtful feedback, and collaborative spirit made this work possible.

### References

1. Rajput, Shashank, et al. “Recommender systems with generative retrieval.” Advances in Neural Information Processing Systems 36 (2023): 10299–10315.
2. Fabian Gloeckle, Badr Youbi Idrissi, Baptiste Rozière, David Lopez-Paz, and Gabriel Synnaeve. 2024. Better & faster large language models via multi-token prediction. In Proceedings of the 41st International Conference on Machine Learning (ICML’24), Vol. 235. JMLR.org, Article 629, 15706–15734.
3. Oh, S., Gil, F.A., Smothers, E., Iter, D., Thornburg, M., Argaw, D.M., Medapati, S., Wang, T., Verma, R., Xu, Q., Syal, H., Gholami, E., Bhattacharya, M., Rastogi, A. (2026). Personalized LLM Recommendation with Semantic IDs: Autoregressive Beam Search vs. Multi-Token Prediction. arXiv preprint arXiv:2610.15864.

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=8626c8d802f4)

* * *

[Generative Recommendation at Netflix with Semantic IDs](https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4) was originally published in [Netflix TechBlog](https://netflixtechblog.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.

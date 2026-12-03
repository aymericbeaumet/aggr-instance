---
title: Anatomy of an AI Kill Chain
link: https://ai-killchain.airwars.org/
source: hnrss-org
published: 2026-12-03T08:18:38Z
updated: 2026-12-03T08:18:38Z
first_seen: 2026-12-03T18:44:29.692894986Z
authors:
- tastyface
content: extracted
html: 2026-12-03-anatomy-of-an-ai-kill-chain.html
remote_preview:
  url: https://ai-killchain.airwars.org/images/small-og-image.png
extra:
  content:interactive: true
---

In our story, two neighbouring nations are at war. An advanced military is monitoring a town in the other’s territory, from which the opposing force has launched attacks. Throughout they will be referred to as the Military and the Opposing Army, respectively.

Soldiers rely on a decision support system (DSS)—like the one shown on screen—to monitor the area, aid in military decision making, and coordinate operations.

Data collection and analysis are instrumental to the AI often used within a DSS. Yet faulty sensor outputs and noisy or mislabelled data can impact the reliability and accuracy of these systems.

The Military’s AI algorithms continually scan satellite imagery for anomalies, or changes that could indicate the Opposing Army’s mobilisation or weapons manufacturing. In the past month, the algorithms flagged twelve sites of unusual activity, which have been designated as potential targets.

At one, unmarked trucks were detected coming and going from a disused community center.

Anomaly detection systems can use convolutional neural networks (CNNs) and autoencoders to identify patterns or changes in visual or sensor data. When used by militaries, these algorithms may struggle to distinguish threats from ordinary environmental variation.

To monitor the community center, the Military has geofenced the area, meaning that anyone entering the site is tracked via their phone. Dozens of visits occur daily, each logged and monitored by machine learning algorithms.

An alert appears. A mobile phone SIM has entered the geofenced area. The analyst on shift begins to carry out further surveillance.

Shortly after, the phone sends a text. The message is automatically intercepted and translated.

The analyst wants to interrogate the translation—they can see the original text, but don’t speak the regional dialect. The duty translator is unavailable—they will have to trust the automated translation.

Automated translation tools that rely on large language models (LLMs) are now used extensively by militaries. Yet evidence shows that LLMs are unable to account for nuances in dialect or context—leading to grave translation errors.

The use of “launching soon” in the translated text triggers an emergency protocol.

The operators want to establish who the sim card is registered to. Based on telecoms registration data, the AI-enabled DSS matches the phone to a 30 year-old male called Christo.

The operator must now confirm that Christo poses an imminent threat.

The army relies on a social scoring system to comb through data passively collected from residents: call data records, social media connections, information from open platforms like Telegram, and data from facial recognition cameras. Operators use the algorithms to automatically assign residents a risk score from 1 to 10 judging their ‘likelihood’ of belonging to the Opposing Army.

Christo scores a seven.

The system classifies profiles with ratings of seven and above as members of the Opposing Army. Operators are required to review the supporting evidence to decide whether to confirm or reject the algorithmic rating.

Risk profiling systems rely on decision tree modeling to synthesise data from telecoms providers, social media, and other sources and detect combatants. Yet these models often overclassify civilians as combatants.

The DSS logs the pieces of evidence that inform Christo’s score.

As the threat is deemed imminent, the analyst only has three minutes to review the evidence and pass the decision on.

The time constraint makes it difficult to thoroughly vet each piece of supporting evidence and heightens the risk of automation bias—with the analyst deferring to AI-generated outputs without critically interrogating them.

##### Social media posts

One factor in Christo’s risk score is his connections and activities across social media. In the past three months, two posts he shared on Telegram are classified as supposedly ‘sympathetic’ to his nation’s Military, while two Facebook posts were classified as potentially “endorsing the actions of” the Opposing Army. A number of confirmed Opposing Army personnel liked the latter.

The analyst scrolls through automatically translated titles and captions—the posts appear to bedisplays of supportfor the Opposing Army. In the time allotted, it is nearly impossible for the analyst to verify the translations and the authenticity of the posts themselves. The underlying LLMs are prone to producing ‘hallucinations’.

Militaries use generative AI and LLMs to parse, translate, and classify social media content to build profiles of targets, monitor networks, and flag “high-risk” behaviour. However, LLMs can fabricate outputs and often fail to account for nuance and synthetic information.

##### Link analysis

Approximately 20% of Christo’s Instagram followers and 30% of his Facebook connections are members of the Opposing Army. In the past two weeks, his telecoms provider registered six outgoing calls to members of the Opposing Army.

Militaries use link analysis to establish a person’s social network and identify combatants. Yet the machine learning algorithms, like random forests, trained to detect members of opposing forces can produce false positives, drawing erroneous conclusions from their training data.

##### Location data

The army has hacked into CCTV cameras across the city. Christo has been tracked travelling near a major Opposing Army base three times in recent weeks.

Some computer vision systems identify and track individuals by following a person’s face, gait, or movement across video streams. These systems may misidentify people as combatants because they follow similar routes or resemble those classified as targets.

Given the limited time, the operator skips the remaining evidence and confirms what the social scoring system suggested—Christo seems to be an active member of the Opposing Army engaged in threatening activity and therefore a valid target. The system generates an intelligence report for unit command.

As the operation is high-urgency, command quickly signs off and dispatches a surveillance drone.

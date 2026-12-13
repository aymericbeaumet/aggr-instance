---
title: I found re-used images in Alzheimer's papers
link: https://science.caseyhandmer.com/alzheimers/
source: hnrss-org
published: 2026-12-12T21:44:48Z
updated: 2026-12-12T21:44:48Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- momentmaker
content: extracted
html: 2026-12-12-i-found-re-used-images-in-alzheimer-s-papers.html
remote_preview:
  url: https://science.caseyhandmer.com/alzheimers/media/c9d02a8a-6ac9.png
  alt: Acta 2020 Fig 11 panels aligned with Frontiers 2020 Fig 7 panels
---

Casey Handmer · Dec 10, 2026

While I'm working mostly on a thorough audit of the [astrophysics literature](https://science.caseyhandmer.com/physics/), I decided to point my science error discovery engine at another field, and picked Alzheimer's research. Already wracked by scandal, I thought the odds of additional sloppiness and/or fraud would be quite high.

After burning less than $100 of tokens, I found pretty obvious image recycling in 17 of the top 200 most-cited research groups. Comparing to existing rates of error discovery, corrections, and retractions, ~90% of research errors remain undiscovered.

## Why this matters

The US is a rich country, and like all rich countries, most people survive into old age, at which point a large fraction develop dementia, a horrific debilitating disease. Alzheimer's is not a neglected disease - the policy and philanthropy set are dominated by older folks and staggering resources have been allocated for decades, with almost no progress in treatment or prevention. Care for people dying of Alzheimer's far outstrips the societal cost of their care as children, and public/private paid/unpaid care is already a measurable drag on economic growth. Care for the old is literally dimming the future of the young.

Alzheimer's research also has a well-documented record of unreliable work. Over the last twenty years, a string of prominent researchers have had high-profile papers retracted or investigated, several of them over duplicated or manipulated images, including work that underpinned the field's leading theory and a drug that went to Phase 3. Years of follow-up work, grant money and patients' hopes were built on that record. If a field this important has this problem, the obvious question is how much more of it is sitting in plain sight, and whether a computer can find it.

Millions of Americans and tens of millions worldwide suffer from this disease. We need progress urgently, and for 30 years, the entire field has focused effort on the amyloid plaque/tau tangle damages brain hypothesis, with almost no progress and plenty of evidence that plaque might be a result of underlying inflammation rather than the cause. Researchers that favored investigating different ideas almost never win grants or jobs and leave the field. A lack of progress in a scientific field is usually diagnostic of memetic capture, and for more than a century scientists have remarked that scientific ideas progress one death at a time. The US pours the resource equivalent of the *entire Manhattan project* into dementia research *every year, for decades*, and has so little to show for it. Frankly, I am suspicious.

So I checked, and stumbled on rather obvious cases almost immediately.

Finding them cost about $100 in tokens and a few days on one desktop GPU. NIH spends about $124 per second on Alzheimer's research. This audit cost less than one second of it.

## Standard disclaimer

We are saying that specific figures in specific published papers contain the same image data as figures in other papers, described as different experiments, specimens, treatments or patients. For each one we name the papers and panels, show them side by side and report how closely the pixels agree, so anyone can check our work against the journals' own files. Those are statements about published documents.

We are not saying why it happened, who did it, or that any author intended to deceive anyone. Duplicated images can come from mistakes in figure assembly, mislabelled files, shared folders, or a control group used in two studies and not disclosed, as well as from misconduct. Telling these apart takes the original data and lab records, which only the authors, their institutions and the journals have, and it is their job to do so. We are also not saying that the conclusions of these papers are wrong. Some may stand on other evidence.

When we discuss fraud in Alzheimer's research, we mean the cases where misconduct has been formally found or is the subject of public investigation, and the incentives that make such cases possible. We are not placing the authors named in our findings in that group.

## Eight scandals and counting

In the last twenty years, at least eight prominent Alzheimer's researchers have had their work retracted, investigated or formally found wanting:

- **Sylvain Lesné.** His Aβ56 *Nature* paper was retracted in 2024, and he resigned from Minnesota in 2025 after a university investigation. There is no public misconduct finding.

- **Eliezer Masliah.** The former director of neuroscience (!) at the National Institute on Aging (!!). [132 of his papers have been questioned](https://retractionwatch.com/2026/11/17/eliezer-masliah-nih-aging-institute-image-manipulation-retractions/), [NIH found misconduct in two](https://alzforum.org/news/community-news/data-fabrication-ousted-nia-neuroscience-director-eliezer-masliah), and 32 have been retracted so far.

- **Hoau-Yan Wang.** His work was the science behind Cassava Sciences' simufilam. He was indicted for grant fraud in 2024; the Justice Department later dropped the case. Simufilam failed Phase 3.

- **Berislav Zlokovic.** 35 papers have been alleged, a $30 million stroke trial was paused, and he is on leave. The case is unresolved.

- **Domenico Praticò.** Four retractions.

- **Marc Tessier-Lavigne.** He resigned as Stanford's president. The panel found no fraud by him, but a failure to correct the record, and his 2009 *Nature* paper on APP was retracted.

- **Ryousuke Fujita.** 74 fabricated or falsified panels, per the Office of Research Integrity.

- **Jun Tan's group.** A misconduct finding at USF in 2025.

Almost every one of those cases started the same way: someone with sharp eyes and a lot of spare time spotted the same picture in two places. AI tools make this process approximately 10,000x cheaper and faster.

## The field in numbers

The Alzheimer's literature is about 260,000 PubMed records, and its retraction rate is about twice PubMed's overall rate. Counts are from free sources ([PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=alzheimer*%5Btiab%5D+OR+%22Alzheimer+Disease%22%5BMeSH%5D), [OpenAlex](https://openalex.org), [Retraction Watch](https://retractiondatabase.org)) as of 1 December 2026. No paper in this section has been accused of anything; these are estimates for the field.

| Measure                         | Count   |
| ------------------------------- | ------- |
| PubMed records on Alzheimer's   | 260,047 |
| Research articles (not reviews) | 191,067 |
| Mouse studies                   | 32,727  |
| Published in 2025 alone         | 20,346  |
| Reviews                         | 59,071  |
| Clinical trials                 | 5,808   |

Output roughly doubles each decade: 7,017 records in 2010, 13,879 in 2020.

### Coverage

| Measure                                                   | Papers           | Share |
| --------------------------------------------------------- | ---------------- | ----- |
| Full text in PubMed Central                               | 114,389          | 44%   |
| Free full text anywhere (PubMed filter)                   | 132,050          | 51%   |
| Articles cited 100+ times that are open access (OpenAlex) | 15,450 of 28,253 | 55%   |

PubMed Central's open-access figures can be downloaded free in bulk, which is what we needed.

### Existing retractions

421 papers are retracted (0.16% of records; PubMed overall is 0.087%), 25 carry expressions of concern, and the median time from publication to retraction is 2.2 years. Retractions of papers with "Alzheimer" in the title rose sharply after 2020; the 2023 peak is mostly the Hindawi paper-mill clean-up.

| Reason given in the retraction notice                                                                      | Retractions |
| ---------------------------------------------------------------------------------------------------------- | ----------- |
| Any misconduct-type reason (fabrication, falsification, manipulation, paper mill, fake review, plagiarism) | 69          |
| Image problems (duplication, manipulation, concerns)                                                       | 59          |
| Compromised or fake peer review                                                                            | 59          |
| Paper mill                                                                                                 | 46          |
| Honest error only                                                                                          | 14          |

Reasons overlap, so the rows do not add up to the 184 title-matched retractions. By country of the authors: China 72, United States 25, India 16, Japan 13.

### What is probably still out there

| Problem                                    | Estimate    | How it is estimated                                                                                                                                                                                                                          |
| ------------------------------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Papers with duplicated images              | 2,900–4,300 | 3.8% of biomedical papers in [Bik, Casadevall & Fang's 2016 screen](https://pmc.ncbi.nlm.nih.gov/articles/4941872) of 20,621 papers, applied to the 40–60% of Alzheimer's research articles assumed to carry gel, blot or microscopy images |
| Papers with altered images                 | 700–1,100   | About 1% in the same screen (duplication with alteration)                                                                                                                                                                                    |
| Of those, already retracted                | 60–140      | Image-reason retractions, title-matched and scaled to PubMed's 421, so roughly 80–95% undiscovered                                                                                                                                           |
| Paper-mill products, post-2015             | 2–15%       | The high end is [Sabel et al.'s red-flag tool](https://pmc.ncbi.nlm.nih.gov/articles/PMC12901079/) (11.5% false-alarm rate, disputed); 46 Alzheimer's paper-mill retractions so far                                                         |
| Papers with at least one error (not fraud) | likely most | A blind full-text read in October found a confirmed problem in 55% of 20 random Alzheimer's papers (wide range, 34–74%)                                                                                                                      |

The image estimate rests on one measured rate from another field and one assumption about how many Alzheimer's papers carry images. The screen below is the direct test.

## How we looked

Reading single papers does not easily catch image manipulation. In October a general model found image problems in only 1 of 46 retracted papers. GPU image detectors found a repeated panel in 59% of random papers and 60% of image-retracted ones, because honest papers are full of legitimate repeats (zooms, shared controls, channel splits). A skeptical review of each hit flagged 3 of 25 image-retracted papers and about 4% of random ones. So we looked for what one paper cannot show: the same image in two different papers.

We ranked Alzheimer's researchers by their citations as last or corresponding author on wet-lab papers and took the top 200. For each, we pulled every paper they co-authored, in any author position, from 1995 to 2025, and mapped those papers to PubMed Central. Then we downloaded every open-access figure file at the resolution the journal supplied: the original images, not the PDF.

That is about 28,000 papers in PMC, of which about 14,700 have figure files, holding about 86,000 figure images. A GPU matched every image region against every other image region from the same researcher, looking for the same pixels in two different papers, allowing for cropping, rescaling, rotation, mirroring, recolouring and contrast inversion. That threw up 1,306 candidate pairs, plus 310 more from a second pass that added contrast-inverted copies of every image and fixed two filters that had been throwing away real matches, and each one was checked by eye against the original files and both papers' captions. Most are innocent: brain atlas templates, cartoons, figures reproduced in a review with credit, publishers' correction notices. Every pair reported below was then aligned and its pixel correlation measured. The second pass found no new cases.

We hid three researchers in the list as a recall test, with 42 retracted or flagged papers between them. The test told us nothing. Every one of those 42 papers is in PubMed Central, but PMC's open-access store holds only their text: retracted papers lose their figure files, and many NIH author manuscripts never had them. Overall, only about half of these researchers' PMC papers come with figure files at all.

A clean result here means "nothing obvious found in the figures we could get", not "clean".

We also ran every other check we could automate over the 19,141 of these papers with full text in PMC: reported statistics recomputed from their test values, impossible means on whole-number scales like the MMSE, baseline tables too similar for randomised groups, text recycled between papers, tortured phrases and other paper-mill fingerprints, leftover chatbot text, and hidden instructions to AI reviewers. None of it found anything worse than ordinary error. Of 206 papers with tables we could test for impossible means, 8 failed: 5 were our parser misreading the table, 2 are single cells that look like typing slips, and 1 is a table whose own counts don't match its group sizes. None affects a conclusion. Of 26 pairs of papers sharing at least 30% of their text, 15 are reviews reusing the same authors' earlier reviews and 6 are one paper in two records. One pair of research papers reports the same results twice without citing the other: two of Walter Lukiw's papers on aluminium in the same 511 brain samples. A second match, two Virus Evolution papers on the same HHV-6 genomes, is a 2019 paper retracted for data errors and its corrected re-analysis. Our automated check flagged 66 papers where a result reported as significant seemed to recompute as not significant. On inspection, 17 were the check misreading the paper, and 46 are small slips, such as a p-value rounded to the [wrong side of 0.05](https://en.wikipedia.org/wiki/P-hacking), that no conclusion depends on. In three, a stated conclusion rests on a number that doesn't hold up, and those go on our errata list. One small pilot trial has baseline groups a little too similar for randomisation, a weak flag. There were no paper-mill fingerprints, chatbot leftovers or hidden instructions to AI reviewers. Our methods seemed to be more effective at finding creative image re-use.

## What we found

Six groups reused an image under a different experiment in ways that bear on their papers' claims, three more did so where it matters less, and several others reused images with consistent labels but no credit. Each case shows the side-by-side comparison.

### Isidro Ferrer (University of Barcelona, IDIBELL, CIBERNED)

Ferrer is a recently retired neuropathologist with 863 indexed papers, number 49 on our citation list. He is the corresponding author on all six papers below.

In January 2020 *Acta Neuropathologica* published his group's paper on familial globular glial tauopathy. Figure 11 shows confocal images from the corpus callosum of mice injected with tau from a patient carrying the MAPT P301T mutation, stained for histone marks and phospho-tau. In June 2020 *Frontiers in Molecular Neuroscience* published the group's paper on argyrophilic grain disease. Figure 7 shows the same two confocal fields as oligodendrocytes stained for Olig2, in mice injected with tau from a different disease: identical nuclei, identical speckle, pixel correlation up to 0.88 after alignment. The green channel that is a histone mark in one paper is an oligodendrocyte marker in the other.

![Acta 2020 Fig 11 panels aligned with Frontiers 2020 Fig 7 panels](https://science.caseyhandmer.com/alzheimers/media/c9d02a8a-6ac9.png)\
*Acta 2020 Fig 11 panels (left) aligned with Frontiers 2020 Fig 7 panels (right).*

Figure 10 of the *Acta* paper shows a row of three brown-stained micrographs of the caudate/putamen, from adult mice injected with the familial tau and followed for five months. In April 2022 the *International Journal of Molecular Sciences* published the group's paper on tau seeding in newborn mice. Its Figure 7 shows the same three micrographs, enlarged 14% and shuffled into new positions, as the thalamus of mice injected with sporadic Alzheimer's tau as newborns and again at three months. Two of them are labelled as mice killed at six months, the third as mice killed at nine. Pixel correlation is 0.72, 0.91 and 0.57.

![Acta 2020 Fig 10 m–o aligned with IJMS 2022 Fig 7](https://science.caseyhandmer.com/alzheimers/media/0ce14080-d12d.png)\
*Acta 2020 Fig 10 m–o (left) aligned with IJMS 2022 Fig 7 (right).*

One lane of a 2020 tau blot, the Alzheimer's positive control, reappears in a December 2022 *IJMS* blot: the same bands, the same dust speck. In 2020 the methods say that case was a woman aged 82. In 2022 they say it was a man aged 68.

![The AD lane: Front Mol Neurosci 2020 Fig 2A (woman, 82) beside IJMS 2022 Fig 1B (man, 68)](https://science.caseyhandmer.com/alzheimers/media/cd552801-a13d.png)\
*The Alzheimer's lane: a woman aged 82 in the 2020 paper (left), a man aged 68 in the 2022 paper (right).*

In 2022 the group also published one Western blot, with its bar chart, as Figure 2 of three separate *IJMS* papers: in January, June and December. Each time it is presented as that paper's own characterisation of its transgenic mice. In the June and December versions three lanes have been cut out and the gap closed without a splice mark.

![The 2022 blot, January](https://science.caseyhandmer.com/alzheimers/media/fcec3837-860c.jpg)

![The 2022 blot, June](https://science.caseyhandmer.com/alzheimers/media/4f8cfaa9-3204.jpg)

![The 2022 blot, December](https://science.caseyhandmer.com/alzheimers/media/be1c555d-ad8b.jpg)\
*The same 2022 blot in three IJMS papers: January (with mtWT lanes), June and December.*

Now the part that should make every editor wince. In March 2022 Frontiers published a correction to the grain-disease paper, fixing mislabelled panels in Figure 4: "The original article has been updated." Somebody went back into that paper, looked at its figures and fixed one. Figure 7, three figures further on, carrying another paper's images under a different antibody and a different disease, sailed through. Five weeks later the same group published the paper with the thalamus panels. According to Crossref, PubMed and Retraction Watch, no retraction, expression of concern or further correction covers any of these figures.

### Walter Lukiw (LSU Health Sciences Center, New Orleans)

Lukiw is rank 38 on our list and the corresponding author on both papers. In 2018 *Frontiers in Neuroscience* published a figure of human brain stained for bacterial lipopolysaccharide and for the neuronal marker NeuN. The tissue was superior temporal neocortex (Brodmann area 22) from an Alzheimer's patient with a clinical dementia rating of 2.

In 2019 *Frontiers in Cellular Neuroscience* published the same field (the same two neurons, nuclei and red puncta) as human neuronal-glial cells growing in a dish, stained for LPS and β-tubulin III, with arrows added. 59 of 70 matched features fit a single rescaling, and the green channel correlates at 0.66 after alignment.

![Front Neurosci 2018 Fig 2](https://science.caseyhandmer.com/alzheimers/media/272ec504-347c.jpg)\
*Front Neurosci 2018 Fig 2 (panel D: AD neocortex, CDR 2.0).*

![Front Cell Neurosci 2019 Fig 1](https://science.caseyhandmer.com/alzheimers/media/736785c5-15da.jpg)\
*Front Cell Neurosci 2019 Fig 1 (panel B: HNG cells in culture).*

![2019 panel B warped onto 2018 panel D](https://science.caseyhandmer.com/alzheimers/media/bb63c6cf-5be3.png)\
*2019 panel B warped onto 2018 panel D (left) beside 2018 panel D (right).*

A post-mortem brain section and a cell culture are different experiments supporting different claims. In 2022 the image appeared again, in *IJMS*, as cultured cells "adapted from Figure 1B in reference \[32\]". Reference 32 is a review of gut microbiota and psychiatric disorders.

### Christian Tackenberg and Roger Nitsch (University of Zurich)

Nitsch is rank 43 on our list. Tackenberg is first and corresponding author on both papers; Nitsch is senior author.

In 2013 *Cell Death & Disease* published a supplementary figure showing a dendrite from an untreated slice culture: the control. In 2020 *PLoS ONE* published the same dendrite, rotated 46° and recoloured from grey to green, as a wild-type slice treated for seven days with the E22Δ mutant of amyloid-β. 50 of 64 matched features align, and the correlation is 0.70, against a 2013 file at nearly five times the resolution.

![Cell Death Dis 2013 Suppl Fig S1](https://science.caseyhandmer.com/alzheimers/media/1653d011-0b62.jpg)\
*Cell Death Dis 2013 Suppl Fig S1 (B, "untreated").*

![PLoS ONE 2020 Fig 2](https://science.caseyhandmer.com/alzheimers/media/47ad10ea-6750.jpg)\
*PLoS ONE 2020 Fig 2 (A, "E22Δ Aβ42").*

![2013 untreated dendrite aligned onto the 2020 E22Δ panel](https://science.caseyhandmer.com/alzheimers/media/d93c9832-1b4a.png)\
*2013 "untreated" dendrite rotated and scaled onto the 2020 "E22Δ Aβ42" panel (left) beside the 2020 panel (right).*

That panel is the representative image for the 2020 paper's headline result: E22Δ, unlike the other mutants, does not destroy dendritic spines. An untreated control will reliably show no spine loss. The 2020 paper cites the 2013 one for methods only.

### Richard Killick, Claudie Hooper and colleagues (King's College London)

These are two papers in *Neuroscience Letters* from 2007, with the same first author (Hooper) and the same corresponding author (Killick). Simon Lovestone, rank 52 on our list, is a co-author of both.

In one, a field of nuclei shows p53 in HEK293a cells. In the other, the same field shows a FLAG-tagged CBF-1 protein in SH-SY5Y neuroblastoma cells: a different protein, a different antibody and a different cell line. All six nuclei register under a single rescaling to within half a pixel, and the red signal sits in the same cells.

![Neurosci Lett 2007 p53 and Notch papers](https://science.caseyhandmer.com/alzheimers/media/4ad8b1cc-a45c.png)\
*Top: Neurosci Lett 2007 (p53 paper) Fig 2B top row: Hoechst, anti-tau, anti-p53, merge. Bottom: Neurosci Lett 2007 (Notch paper) Fig 2D: Hoechst, CBF-1-FLAG, merge.*

### Todd Golde and Yong Ran

These are a 2015 *PLoS ONE* paper and a 2017 *EMBO Molecular Medicine* paper from Todd Golde's lab (rank 95 on our list, then at the University of Florida, now Emory), with Yong Ran and Golde corresponding on both. Both test γ-secretase inhibitors on the processing of CD74.

In 2015 one Western blot strip shows the inhibitor DBZ at doses up to 25 µM. In 2017 the same strip, flipped left to right, shows a different inhibitor, PF-3084014, at doses up to 1,000 nM. A second 2015 strip, GSI II, reappears flipped as a third inhibitor, BMS-906024. We checked against the raw gel that *EMBO Molecular Medicine* published as source data, and the doses line up lane for lane: the two DBZ lanes with no 2017 counterpart are the two unlabelled lanes on the raw gel. Lane band intensities agree to within about 1%, against unrelated strips that don't fit. The images can't say which paper carries the wrong label. Either way, at least one figure shows a drug that wasn't on that gel.

![2015 DBZ strip against the EMBO Mol Med source-data gel](https://science.caseyhandmer.com/alzheimers/media/f48ba25c-42fb.png)\
*2015 PLoS ONE DBZ strip (bottom, mirrored) against the EMBO Mol Med source-data gel (top).*

![2015 GSI II lanes against the 2017 BMS-906024 lanes](https://science.caseyhandmer.com/alzheimers/media/8391340d-9539.png)\
*2015 GSI II lanes (bottom, mirrored) against the 2017 BMS-906024 lanes (top).*

### Myeong Ok Kim and Tae Ju Park (Gyeongsang National University)

These are a 2024 *Frontiers in Pharmacology* paper on kojic acid and a 2025 *Frontiers in Cellular Neuroscience* paper on saikosaponin-A, with the same first author and the same two corresponding authors. Myeong Ok Kim is rank 168 on our list.

In 2024, Figure 5C is a Morris water-maze learning curve for four groups of mice: control, bacterial lipopolysaccharide (LPS), LPS plus kojic acid, and kojic acid alone. In 2025, Figure 5A is the same plot for control, ethanol, ethanol plus saikosaponin-A, and saikosaponin-A alone. All twenty points, every error bar and every significance mark sit in the same places. Three of the four bar groups in the Y-maze panels match as well. The 2025 paper cites the 2024 one only for the Y-maze method.

![Water-maze curves, 2024 and 2025](https://science.caseyhandmer.com/alzheimers/media/a9244c3b-dd22.png)\
*Top: Front Pharmacol 2024 Fig 5C (LPS, kojic acid). Bottom: Front Cell Neurosci 2025 Fig 5A (ethanol, saikosaponin-A).*

### Smaller cases

Three more groups have an image under two descriptions where the difference matters less to the papers' conclusions.

- A laminin-stained hippocampus shown as an untreated control in a 2019 *Frontiers in Aging Neuroscience* paper appears, cropped and stretched, as a saporin-treated hippocampus in a 2021 *Acta Neuropathologica Communications* paper (corresponding author Cheryl Hawkes on both; Roxana Carare, rank 155, co-author). Both papers report that saporin didn't change vessel density.

![Hawkes/Carare laminin comparison](https://science.caseyhandmer.com/alzheimers/media/49043ce3-d49a.png)\
*Hawkes/Carare: 2019 control (left), 2021 saporin (centre), overlay (right).*

![Hawkes/Carare 2019 Fig 6D and 2021 Fig 4h](https://science.caseyhandmer.com/alzheimers/media/ceec3de1-1974.png)\
*Hawkes/Carare: 2019 Fig. 6D with the field of 2021 Fig. 4h (lower) marked, the 2021 panel, and the two overlaid after alignment.*

- An H&E ear section shown as 0.2% TECA solution in a 2017 *IJMS* paper appears, squashed about 12% vertically, as 0.5% TECA ointment in a new cohort in a 2019 *Allergy, Asthma & Immunology Research* paper (corresponding author Jin Tae Hong, rank 115).

![Hong ear sections](https://science.caseyhandmer.com/alzheimers/media/7911955e-8496.png)\
*Hong: 2017 ear section, 2019 ear section, difference.*

- Insoluble-fraction blot lanes from mouse brain slices treated with MMP-9 in a 2015 *Frontiers in Aging Neuroscience* paper appear as untreated wild-type and transgenic controls in a 2018 paper in the same journal (corresponding author Christian Humpel, rank 173). The 2015 paper found no MMP-9 effect on that blot.

![Humpel: 2015 MMP-9-treated lanes (left), 2018 untreated control lanes (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/cc412db6-e45c.png)\
*Humpel: MMP-9-treated lanes in 2015 (left), untreated controls in 2018 (centre), overlay (right).*

### Lesser reuse

Some reuse keeps consistent labels but doesn't tell the reader the data were published before. Control and Alzheimer's-tau blot lanes from a 2019 *Frontiers in Aging Neuroscience* paper reappear as the concurrent controls of a 2022 *CNS Neuroscience & Therapeutics* antibody experiment (corresponding author Fei Liu on both, with Khalid Iqbal and Cheng-Xin Gong, ranks 28 and 46 on our list). The likeliest explanation is one experiment split across two papers, but neither paper says so.

![Fei Liu: 2019 Con and AD lanes (left), the same lanes in 2022 (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/34abf9b8-a7e1.png)\
*Fei Liu: control and AD lanes in 2019 (left), the same lanes in 2022 (centre), overlay (right).*

Other groups reused an image with consistent labels but without telling the reader: an immunogold micrograph of amyloid fibrils (Sara Linse and colleagues, 2014 and 2015), a prion-disease brain section shown mirrored and rotated (Bernardino Ghetti and Ruben Vidal, 2021 and 2022), and a woman's PET scan whose colour scale reads 0–2 in one paper and 1–3 in the other (Lisa Mosconi and Roberta Brinton, 2018). In the second hundred, the same micrograph appears as the Tg4-42 control in a 2020 memantine study and a 2021 caffeine study from Oliver Wirths' group, which, the authors told us, shared one control group; neither paper says so. Untreated-control electron micrographs or gels reappear without credit in papers from Salvador Ventura, Subashchandrabose Chinnathambi, and Michele Vendruscolo and Fabrizio Chiti. The labels are consistent in these cases, and we list them for completeness.

![Linse: 2014 immunogold micrograph (left), 2015 (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/dd226b65-2c89.png)\
*Linse: immunogold micrograph in 2014 (left), 2015 (centre), overlay (right).*

![Ghetti/Vidal: 2021 GSS section (left), 2022 mirrored and rotated (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/dc61b776-a404.png)\
*Ghetti and Vidal: GSS brain section in 2021 (left), mirrored and rotated in 2022 (centre), overlay (right).*

![Mosconi/Brinton: one PET scan in two 2018 papers with different colour scales, and overlay](https://science.caseyhandmer.com/alzheimers/media/9e7b868a-de55.png)\
*Mosconi and Brinton: one PET scan in two 2018 papers, with different colour scales, and the overlay.*

![Wirths: 2020 untreated Tg4-42 (left), 2021 vehicle Tg4-42 (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/a4078240-1ab3.png)\
*Wirths: untreated Tg4-42 in 2020 (left), vehicle Tg4-42 in 2021 (centre), overlay (right).*

![Ventura: 2019 TEM (left), 2020 (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/3497521a-0d5d.png)\
*Ventura: electron micrograph in 2019 (left), 2020 (centre), overlay (right).*

![Chinnathambi: 2019 TEM (left), 2020 (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/febf2e87-b58e.png)\
*Chinnathambi: electron micrograph in 2019 (left), 2020 (centre), overlay (right).*

![Vendruscolo/Chiti: 2020 control cells (left), 2021 (centre), overlay (right)](https://science.caseyhandmer.com/alzheimers/media/86d39e1c-4d10.png)\
*Vendruscolo and Chiti: control cells in 2020 (left), 2021 (centre), overlay (right).*

## Two and a half Manhattan Projects

Alzheimer's is a slow-motion catastrophe, and we have been throwing money at it for a generation. Let's get quantitative.

Right now 7.4 million Americans over 65 have Alzheimer's, a number heading for nearly 13 million by 2050. It killed 116,000 Americans in 2024, and one senior in three dies with it or another dementia. Health and long-term care for Alzheimer's and other dementias costs $409 billion a year, of which $263 billion – about $720 million a day – is paid by taxpayers through Medicare and Medicaid. On top of that, families supply 19 billion hours of unpaid care a year, worth about $446 billion. That works out to roughly 2,500 hours a year from each of the 7.4 million: a full-time job, unpaid, usually for a parent who no longer recognizes the person doing it. Worldwide, 57 million people live with dementia and nearly 10 million more join them every year. It cost the world economy $1.3 trillion in 2019.

The response has been one of the largest sustained research efforts in medicine. In 2011 Congress passed the National Alzheimer's Project Act, and the national plan written under it set as its first goal to "prevent and effectively treat" Alzheimer's by 2025. Funding followed. Since 2016 Congress has required NIH to submit a separate "professional judgment" budget for Alzheimer's, a bypass budget that asks for what the scientists say they need rather than what the normal process allows. Congress largely granted it, adding $226–425 million a year on top of the base every year from 2016 to 2023. NIH's Alzheimer's and dementia spending went from about $0.6 billion in 2015 to $3.9 billion today, six-fold in a decade. Add it up from 2005 and NIH alone has spent roughly $33 billion. Over 1995–2021, industry spent an estimated $42.5 billion on clinical trials alone, before counting any lab work, philanthropy or other governments.

The Manhattan Project cost about $2 billion in 1945 money, around $30 billion today. The parts of the Alzheimer's effort we can actually count come to about two and a half of them. The other neurodegenerative diseases of ageing push it toward three: since 2005 NIH has spent roughly $4 billion on Parkinson's and $1.6 billion on ALS ([NIH RCDC](https://report.nih.gov/funding/categorical-spending), [JAMA Netw Open 2020](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2775642), [NINDS](https://ninds.nih.gov/current-research/focus-disorders/focus-amyotrophic-lateral-sclerosis)), the Defense Department's [ALS program](https://cdmrp.health.mil/alsrp/default) another $309 million, and the [Michael J. Fox Foundation](https://www.michaeljfox.org/publication/michael-j-fox-foundation-announces-25-billion-all-grit-no-quit-campaign-accelerate) $3 billion of Parkinson's research. Frontotemporal and Lewy body dementia are already inside NIH's dementia figure. Counting everything, it's probably three or four.

What did it buy? Between 2002 and 2012, 413 Alzheimer's drug trials ran and 99.6% failed. The first antibody approved, aducanumab, was withdrawn by its maker. Its successors, lecanemab and donanemab, slow decline by about a quarter. For lecanemab that is 0.45 points on an 18-point scale after 18 months, at $26,500 a year, plus scans to watch for brain swelling and bleeding, which hit about a quarter of donanemab's trial patients. The 2025 deadline has come and gone. The goal has been carried into a new plan running to 2035.

The Manhattan Project went from a letter to a working bomb in six years (and not much happened in the first 2.5), with a fraction of the budget and slide rules. I'm not saying curing a disease of the aging brain is as easy as building the first ever nuclear weapons and ending the Second World War. I am saying that when you spend this much for this long and get this little, you are entitled to ask whether the foundations are sound.

Every one of those research dollars is spent on top of the published literature. Grant panels read it, drug programs are chosen from it and trials are designed on it. The eight scandals above reach the very top of the field. They include the man who ran the National Institute on Aging's neuroscience division – the office that hands out much of that money – with misconduct found by NIH and 32 papers retracted so far, and a president of Stanford, who resigned after a panel found he had failed to correct the record and his *Nature* paper on APP was retracted. When one image carries two different descriptions, at least one figure shows something other than what its caption says, and every reader who relied on it was misinformed, however it happened. We found that in nine groups out of 200 with the crudest possible search, using only the open-access half of the figures. That is a floor.

## How far does it spread?

A bad figure does its damage downstream. Nobody builds a drug program on one paper, but every paper is built on the ones it cites, and a wrong result that gets cited enough generates its own reality. So we mapped it.

We sorted the 292,000 Alzheimer's and dementia papers in our database into 23 research themes by title – amyloid production, oligomers, tau spread, microglia, vascular, biomarkers, caregiving and so on – and marked 246 papers: the 204 papers from the eight known scandals that are retracted, under an expression of concern, or named in a published investigation (136 of them Masliah's), plus the 42 papers discussed above, including the lesser cases. Those 246 are less than 0.1% of the literature. Then we followed the citations. 6,595 Alzheimer's papers, 2.3%, cite one of them directly. 67,900, 23%, are within two steps: they cite a paper that cites a marked one. Many of Masliah's papers are on Parkinson's disease, so much of their reach falls outside these counts.

The exposure is not evenly spread. It is concentrated in exactly the mechanistic core that drug programs come from.

| Research theme         | Cite a marked paper directly | Within two steps |
| ---------------------- | ---------------------------- | ---------------- |
| Amyloid oligomers      | 15%                          | 61%              |
| Synapses               | 10%                          | 56%              |
| Animal and cell models | 7%                           | 54%              |
| Anti-amyloid therapy   | 6%                           | 47%              |
| Tau spread             | 8%                           | 50%              |
| Biomarkers             | 1.3%                         | 31%              |
| Epidemiology           | 0.7%                         | 16%              |
| Caregiving             | about 0%                     | about 0%         |

The people studying how to measure the disease and how to care for its victims built on solid ground. The people looking for its cause and its cure did not. And it is growing: in 2005, 685 new Alzheimer's papers were within two steps of a flagged paper. In 2024 it was 5,605, almost a third of that year's output.

The seventeen groups involved wrote about 0.7% of the field's papers but collected 2.7% of its citations, and at least $225 million in NIH grants, three quarters of it through the National Institute on Aging – whose neuroscience division was run from 2016 to 2024 by Eliezer Masliah, whom NIH has since found committed misconduct. That is a floor. The full lists for Zlokovic, Lesné and Wang have not been published, so we count only their papers that carry a retraction or expression of concern, and nothing counts fraud nobody has found yet. The papers with duplicated images that we found add about 12% to the direct citations of the known cases (726 more papers), but only 1% to the two-step exposure, because most of the papers that cite them already sit near a known case. Their biggest share is in tau spread, Ferrer's field.

Being cited by a bad paper does not make a paper wrong. Most citations are background. But a field in which more than half the oligomer literature sits two citations from a retracted or flagged paper has no way of knowing which of its results are load-bearing, and it has spent twenty years and tens of billions of dollars not checking.

## The field has not optimized for success

This section is about incentives across the field, drawn from the established cases. We make no claim about why any of the duplications above occurred.

Money attracts cheats. A field that gets a six-fold budget increase in a decade has to turn that money into grants, and grants go to whoever can show preliminary data, a publication record and a story that fits what the study section already believes. Every one of those can be faked more cheaply than it can be earned. A real experiment takes a year and might not work. A relabeled micrograph takes an afternoon and always works. A typical NIH R01 is worth about $2.5 million over five years, and keeping one alive means producing a few papers a year with figures that look like progress. When one image can stand in for another and no reviewer will ever check, the expected cost of cheating is roughly zero and the expected payoff is a lab.

The money also changes who stays. Honest scientists in a field with a 99.6% trial failure rate spend years reporting null results, and they lose grant cycles to colleagues with cleaner stories. People who are willing to "tidy" their data win more funding, train more students, sit on more study sections and decide who gets the next round. After twenty years of this, the selection pressure is obvious. Peer review was built to catch honest mistakes among people who mostly trusted each other, and it has no defense against people optimizing for the metric. We know how this movie ends because we have watched it eight times already: a decade of follow-on work, billions in trials, and a retraction notice that nobody reads.

Desperation makes it worse. Families of patients, advocacy groups and Congress all want a cure, and they reward anyone who says they are close. That is exactly the environment in which a confident claim backed by a pretty picture beats a careful claim backed by an honest error bar.

## What should happen

This wasn't very hard. We are not a forensic lab. The figures came free from PubMed Central's open-access store, the image matching is textbook computer vision in open-source libraries, and the whole screen of 86,000 figure images ran in a few days on one desktop computer with a consumer graphics card. Every journal named here has the original figure files of every paper it has ever published, in higher quality than we could get, plus the papers we couldn't get at all.

None of this needed a sleuth with a magnifying glass. Every journal here has an integrity team, and one of them processed a correction to a paper carrying a figure that also appears in another paper under a different description, without catching it. Screening every submitted figure against the authors' previous papers should be as routine as a plagiarism scan. It costs cents per paper. Funders could require it of every progress report tomorrow.

Editors: run it on your back catalogue. Start with your most-cited papers in your highest-stakes fields, match each one's figures against everything else its authors have published, and look at what comes back. If a project with no journal access can find this much in a few days of compute, you can find more. The full method is written up separately ([ScienceAudit methods page](https://science.caseyhandmer.com/playbook/)): data sources, settings, the pitfalls that cost us matches, and what it costs.

For those of you new to skilled prompting, this is [how to do it](https://science.caseyhandmer.com/image_reuse_howto.md).

- Go to [claude.ai](https://claude.ai), [chatgpt.com](https://chatgpt.com), [gemini.google.com](https://gemini.google.com), [grok.com](https://grok.com), or whatever.

- Sign up, swipe credit card - you'll want the most extreme subscription, it's worth it.

- Open a chat.

- "How to install claude code/codex/antigravity neon on this computer?"

- Follow the instructions.

- Open a new claude code/codex/antigravity project/chat.

- "I want to replicate what Casey Handmer did with the Alzheimer's papers on our back catalog. Walk me through it."

## What they told us

Before publishing, we informed the responsible parties – authors, journals and, where we could, institutions – as we were able. In some cases investigations may have begun.

We wrote to the corresponding authors and the journals' integrity offices for every case above. Replies as of 8 December 2026:

| Who                                                                                          | Reply                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Isidro Ferrer                                                                                | Agreed with all four points. He will ask *Frontiers in Molecular Neuroscience* and *IJMS* to retract two of the papers and ask *IJMS* to correct two more. On the blot lane, he says the sample is the same in both papers and the 2020 paper gave the wrong sex and age for it. MDPI's research integrity team says it is investigating with the *IJMS* editorial office.                                                                                                                                 |
| Roxana Carare                                                                                | The duplication appears to be an unintentional error in figure assembly; she has started looking at the original images and records.                                                                                                                                                                                                                                                                                                                                                                       |
| Cheryl Hawkes                                                                                | Agreed that 2019 Fig. 6A and 2021 Fig. 4g are the same image under inconsistent labels; they will contact the journals about a correction. She disputed our note that 2019 Fig. 6D reappears in 2021 Fig. 4h. We checked again: the 2021 panel is framed differently and includes the brain surface, but below the surface it is the top of the 2019 image, enlarged about 1.7 times. Both are labelled saporin-treated, so the only issue there is the missing citation. We have sent her the comparison. |
| Oliver Wirths                                                                                | Confirmed that the same control image was used in both papers, that the two studies shared one control group, and apologized.                                                                                                                                                                                                                                                                                                                                                                              |
| Myeong Ok Kim                                                                                | Reviewing the behavioral data; requested that we wait.                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Walter Lukiw                                                                                 | Our email to his institutional address bounced, so he hasn't seen it yet. The journals received it, and MDPI says it is investigating. We have re-sent it to another address he uses.                                                                                                                                                                                                                                                                                                                      |
| Christian Humpel                                                                             | No reply from the authors. *Frontiers*' research integrity team says it will investigate under COPE guidelines, won't report progress until there is an outcome, and asked us not to contact the authors in the meantime.                                                                                                                                                                                                                                                                                  |
| Christian Tackenberg, Roger Nitsch, Richard Killick, Fei Liu, Todd Golde's lab, Jin Tae Hong | No reply yet. Springer Nature and *PLOS ONE* sent automatic acknowledgements.                                                                                                                                                                                                                                                                                                                                                                                                                              |

We will update this page as replies and corrections come in.

## Tips

Image reuse is just the misconduct a computer can find on its own. Most of it is invisible from outside a lab. If you work in this field and have seen something you believe is wrong, please reach out. Even better, run your own investigation, publish, and send me a link. This page is a side project on a side project on a side project - I intend to spend approximately zero hours furthering this particular project.

Stuff to look out for:

- images or blots you recognize from another paper, or that look edited;

- data that were invented, or patients, animals or samples that never existed;

- outliers dropped, replicates cherry-picked or statistics run until something came out significant;

- results your lab could never reproduce, or that the original lab quietly stopped mentioning;

- trial data, adverse events or negative results that were left out or buried;

- undisclosed conflicts of interest, ghost-written papers, or authorship given in exchange for favors;

- reviewers or study sections sitting on rivals' work or waving through friends';

- students or postdocs pressured to produce a particular result.

We will check what can be checked against the published record and the public data, and we will never name a source. You don't need proof, or even certainty. A pointer to the right figure, dataset or trial registration is enough to start.

We have performed a cursory examination of the top 200 groups. How many more billions will we spend running Photoshop instead of curing disease?

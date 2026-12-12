---
title: Detecting unreported random number generation in scientific papers
link: https://moreisdifferent.blog/p/detecting-random-number-generator
source: hnrss-org
published: 2026-12-11T21:40:53Z
updated: 2026-12-11T21:40:53Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- RachelF
content: extracted
html: 2026-12-11-detecting-unreported-random-number-generation-in-scientific.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!wHcX!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F63d16086-0c72-4b9c-a0b3-50a18e07b538_2400x1260.png
---

The Metascience Observatory’s latest work on the cutting edge of forensic metascience

An anonymous [PubPeer](https://pubpeer.com/publications/EFB5C468100FD85BE8CC935CC960F7) comment posted in October has now opened the door to detecting large amounts of unreported random number generator (RNG) usage in scientific datasets, tables, and vector graphics figures.

Today [Blacklight](https://blacklight.science/), a new research integrity company, [has announced an initial tranche of 500 papers](https://x.com/BlacklightSci/status/2131172367703605258?a=P_jxJlBPEb6zcSTQLh0&s=20) from [Europe PMC](https://en.wikipedia.org/wiki/Europe_PubMed_Central) believed to have unreported RNG usage, after conducting a large-scale screen with a custom code.

Now I am following by [releasing about 400 papers](https://metascienceobservatory.org/scaling-forensic-metascience/findings) with my own observations of unreported RNG usage, and [open sourcing my detection code](https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector).

Derik Kauffman, the founder of Blacklight, first tipped me off to this method about 6–7 weeks ago, and I promised him I would not reveal anything about it until after he made his announcement.

Derik and I have been chatting regularly since August about our shared interest in how AI can be used for research integrity. In October we both received funding through [Lightcone Commons](https://www.lightconecommons.com/) to work on [scaling deep paper auditing](https://metascienceobservatory.org/scaling-forensic-metascience) (forensic metascience) using AI.

It’s worth pointing out that Derik learned about the PubPeer comment [from this Substack post](https://neuroskepticbsky.substack.com/p/the-sherlock-holmes-of-science-sleuths) by [Neuroskeptic](https://open.substack.com/users/537417379-neuroskeptic?utm_source=mentions), so really this is all due to them! Thank you [Neuroskeptic](https://open.substack.com/users/537417379-neuroskeptic?utm_source=mentions) for your eagle eye on PubPeer.

But first, what was so remarkable about that PubPeer comment?

The PubPeer comment concerns data from the following figure from a [2026](https://www.nature.com/articles/s41551-026-01666-y) *[Nature Biomedical Engineering](https://www.nature.com/articles/s41551-026-01666-y)*[article](https://www.nature.com/articles/s41551-026-01666-y):

[![](https://substackcdn.com/image/fetch/$s_!GIg5!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F413edb60-9885-4db3-817d-37fad5e23c4a_2048x778.png)](https://substackcdn.com/image/fetch/$s_!GIg5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F413edb60-9885-4db3-817d-37fad5e23c4a_2048x778.png)

This is a vector graphic, which means the points are specified numerically to high precision within the PDF. These are the sorts of graphics you can zoom in on and they seem to magically stay high resolution.

The PubPeer commenter goes on to describe how the points in the graphic can be generated using a random number generator in NumPy after setting a seed of 42 using np.random.seed(42).

The generated numbers match the coordinates extracted from the figure to within 3 decimal places. Only the x-coordinate here is generated. When plotted, the figure’s and the generated x-coordinates are indistinguishable:

[![](https://substackcdn.com/image/fetch/$s_!xu4L!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F27cc8ceb-4808-4d30-8058-ff8e6bd705cc_2048x952.png)](https://substackcdn.com/image/fetch/$s_!xu4L!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F27cc8ceb-4808-4d30-8058-ff8e6bd705cc_2048x952.png)

The way these numbers were generated was actually a bit complex. Within each group, they were generated as follows after setting the “seed” to 42:

- 300 values from Normal(center, 3)

- 80 values from Normal(center, 6)

- 10 values from center + Uniform(10, 14)

- 10 values from center - Uniform(10, 14)

The complexity of the generation algorithm suggests that the commenter might be an insider. It seems nearly impossible that a sleuth could have figured this out. The fact that they use an anonymous account handle suggests they may be afraid of retaliation for exposing the random number generator usage. [1](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-1)

While by default NumPy uses a random seed drawn from your system’s default random number source, the number 42 is often used as an example seed in Python tutorials and example code. Apparently some users think that using the number 42 is a best practice, while many others just copy-paste code from online tutorials that includes the np.random.seed(42) statement.

By setting the random seed, the random number generator generates the exact same sequence of numbers every time. For 42, that sequence looks like this:

> 0.37454012, 0.95071431, 0.73199394, 0.59865848, 0.15601864, 0.15599452, 0.05808361, 0.86617615, 0.60111501 …

On October 23, Matteo Lisi [posted on Bluesky](https://bsky.app/profile/mlisi.bsky.social/post/3mykopmciu22l) about how he determined the parameters used to generate data in a scatterplot. He notes that their group suspected something was wrong with the plot because the data didn’t match what was reported in the paper. They guessed that it was from the NumPy generator with seed 42. After vibecoding a search algorithm, they quickly found a match. Matteo dutifully [posted his finding on PubPeer](https://pubpeer.com/publications/3698F41F3E971C4BE9DD228D161E63#2).

Based on the original PubPeer comment, Derik Kauffman from [Blacklight](https://blacklight.science/) started screening the vector graphics from the open access PDFs that are available in Europe PMC (about nine million total).

The basic process is quite simple — you generate a large number of random number generator sequences from different random number generators and seeds, you extract the coordinates of the points from the vector graphics, and then you see if the sequence of coordinate points correlates with any of the random number generator sequences. Here’s a simple illustrative example of something I found:

Pretty soon Derik was finding hits. About two weeks later, I decided to give it a crack. It turns out that searching for a correlation between two strings of numbers is the sort of operation that is perfectly suited for GPUs, so my code runs almost entirely on a GPU in my desktop at home (I am lucky enough to have an RTX 5090 GPU for this, on loan from [RaDVaC](https://radvac.org/)).

I ran my script on the tables in the Europe PMC corpus, the vector graphics, and as many supplementary files as I could. The entire run took something like 8–9 days on the RTX 5090 GPU.

Here’s a breakdown of the random number generators I found being used, unreported:

[![](https://substackcdn.com/image/fetch/$s_!EaTe!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F48f9bdbb-101c-4ce6-8229-3d9c3d820272_1206x756.png)](https://substackcdn.com/image/fetch/$s_!EaTe!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F48f9bdbb-101c-4ce6-8229-3d9c3d820272_1206x756.png)

Here are the most common seeds used:

[![](https://substackcdn.com/image/fetch/$s_!I61g!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbbe49ebe-b675-4073-9002-22586b288661_1650x1590.png)](https://substackcdn.com/image/fetch/$s_!I61g!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbbe49ebe-b675-4073-9002-22586b288661_1650x1590.png)

MATLAB is pretty unique because all random number generators in MATLAB use the same seed by default. [2](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-2)

The “hit rate” from my code is very low. After screening data from tables, vector graphics, and supplementary files for about eight million open access papers downloaded from Europe PMC, I ended up with 419 papers with “top-level” findings (77 from data tables, 237 from supplementary files, and 105 from PDF vector graphics). That corresponds to a “hit rate” of about 5 findings per 100,000 papers (0.0052%). [3](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-3)

Derik told me his hit rate for *Nature Communications* papers in the Europe PMC corpus is 0.45%. That is much higher my hit rate for *Nature Communications*, which was 0.073%.

Derik hasn’t scanned as many papers as I have so far (his article references “over one million”), but he’s scanning them much deeper — testing for many more seeds, more types of generators, and likely more ways the random numbers might be used.

Recall how I said we were both scanning the same papers and supplementary files from Europe PMC. That is largely true, but Derik also did a some more from *Nature* that are not in Europe PMC from what I understand.

The overlap between our findings is not that high:

[![](https://substackcdn.com/image/fetch/$s_!k0LW!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7ccc3484-6aa2-4d78-bc2e-7d0775359dde_1001x747.png)](https://substackcdn.com/image/fetch/$s_!k0LW!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7ccc3484-6aa2-4d78-bc2e-7d0775359dde_1001x747.png)

Now I will discuss a few cases I’ve looked at. I tried to select some of the more interesting and impactful-looking ones:

Xiangyu Zhu, Qiu Han, Lei Xia, Jin Shang, Xianliang Yan. “[Efficacy of two hemodialyses in patients with chronic renal failure complicated by massive intracerebral hemorrhage](https://onlinelibrary.wiley.com/doi/10.1002/acn3.51800)”. *Annals of Clinical and Translational Neurology*. **10** (7), 1186–1199, 2023.\
\[[View in Metascience Observatory Explorer](http://explore.metascienceobservatory.org/doi/10.1002/acn3.51800)\] \
\[[GitHub reproduction repo](https://github.com/Metascience-Observatory-Reproductions/Annals-of-Clinical-and-Translational-Neurology-2023-PMC10351664-10.1002--acn3.51800-edema-plots)\]

This paper reports on a randomized trial from hospitals in Huai’an and Xuzhou, China. It was not preregistered. The work compares two kinds of dialysis in patients with chronic kidney failure who also had a large bleed in the brain: *continuous veno-venous hemofiltration* (CVVH) and *intermittent hemodialysis* (IHD). Two groups of 30 patients were analyzed.

Each patient’s edema volume is plotted as a dot in the box plots of Figures 5, 6, and 7.

The day 7 and day 14 edema volumes are reproduced by R’s random number generator with seed 1, across Figures 5, 6, and 7.

The paper’s Methods section says the volumes were measured on CT scans using the popular 3D Slicer software. There is no mention of any volumes being simulated. Three figures contain randomly generated points. Here’s one:

[![](https://substackcdn.com/image/fetch/$s_!Cv6H!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9424c092-2625-4858-9782-5833f6879a06_1336x1344.png)](https://substackcdn.com/image/fetch/$s_!Cv6H!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9424c092-2625-4858-9782-5833f6879a06_1336x1344.png)

These edema volumes matter because some of the headline results mentioned in the abstract involve the volumes at days 7 and 14. To quote:

> *“Moreover, in the CVVH group, (i) the NIHSS scores on postoperative days 3 and 7 were higher than those on postoperative day 1; (ii) there was no significant difference in NIHSS scores between days 14 and 1; and (iii) **no significant difference in cerebral edema volume was found between postoperative days 1 and 3, 7, and 14.** In the IHD group, the NIHSS scores and **cerebral edema volume on postoperative days 7 and 14 were significantly higher than those on postoperative day 1**.”*

The paper argues that CVVH controls fluid balance better, leading to less edema (brain swelling). This seems like the sort of finding that could affect clinical practice.

I emailed the authors and relevant journal editors about this issue on November 20. On November 26 the two corresponding authors, Qiu Han and Xianliang Yan, emailed back, saying:

> *“We are conducting a full internal review and compiling all retrievable materials. We will complete our assessment and provide a formal response together with all available supporting documents within a reasonable timeframe. We will notify you promptly if any important finding emerges during our review.”*

I haven’t heard anything since. Additional information from the authors could change the interpretation of these observations. If I learn anything further about this case from the authors I will post it here, with their permission.

Hongyin Lin, Quanhui Tan. “[Meta-analysis of efficacy and safety of Yttrium-90 radioembolization (TARE) in the treatment of advanced hepatocellular carcinoma](https://doi.org/10.3389/fnume.2026.1784215)”. *Frontiers in Nuclear Medicine*. **6**, 1784215, 2026. \
\[[View in Metascience Observatory Explorer](http://explore.metascienceobservatory.org/doi/10.3389/fnume.2026.1784215)\]\
\[[GitHub reproduction repo](https://github.com/Metascience-Observatory-Reproductions/Front-Nucl-Med-2026-PMC13044050-10.3389--fnume.2026.1784215-tare-study-characteristics)\]

This case kinda blew my mind. It’s a meta-analysis on some sort of radiotherapy for treating liver tumors. The abstract starts off with this sentence:

> *“Transarterial radioembolization (TARE) using Yttrium-90 microspheres has emerged as a promising locoregional therapy for patients with advanced hepatocellular carcinoma (HCC).”*

I asked Claude Fable if this is true, and it said:

> “**Mostly not true as written.** TARE is heavily studied and in routine use, but in *advanced* HCC specifically, every completed phase 3 trial I found failed to show a survival benefit.” [4](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-4)

Now, here’s what my rng-detect code found: Table 1 (“Characteristics of included studies.”) has 40 rows. In that table the columns Year, Country/Region, Sample Size(TARE), Mean Age(years), and ~half of Male(%) match numbers generated by NumPy’s legacy generator after np.random.seed(42).

The code to reproduce the columns looks like this:

![](https://substackcdn.com/image/fetch/$s_!I_dP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b77daab-8cea-4e4a-86a5-a7e70dc33c1f_2152x740.png)

None of the 40 studies in Table 1 are in the reference list, which is against standard practice for meta-analyses. Furthermore, the counts of studies by type in the text do not match what is in Table 1. (For instance, the text says there were 22 studies using glass microspheres, while Table 1 only has 19.)

When I found these issues, the article already had a comment on PubPeer from about two months prior. The comment points out that many of the DOIs in the references are incorrect.

Altogether, we have what appears to be a completely fake meta-analysis. The fact that this got through editorial review and peer review at *Frontiers in Nuclear Medicine* is a bit telling, but also not that surprising.

According to Fable, the two authors on the study have no obvious relation to the subject at hand, as far as can be gleaned from publicly accessible sources. So it’s unlikely this got past the editor just on the basis of the prestige of the authors.

To their credit, *Frontiers* did move to retract the article relatively quickly – they emailed me about the retraction decision on November 24, just three days after I emailed them, and I think the retraction went live a few days later. The fast retraction may partly be due to the prior PubPeer comment, which Frontiers had acknowledged receiving with their own comment on PubPeer.

While the retraction went up quickly, I’m still waiting for the formal retraction notice to be published, which they said will credit me. Furthermore, [no notification of the article’s retraction appears on PubMed](https://pmc.ncbi.nlm.nih.gov/articles/PMC13044050/) even weeks later, which is really a travesty.

Ernesto De la Paz, et al. “[A self-powered ingestible wireless biosensing system for real-time in situ monitoring of gastrointestinal tract metabolites](https://doi.org/10.1038/s41467-022-35074-y)”. *Nature Communications*. **13**, 7405, 2022. \
\[[View in Metascience Observatory Explorer](https://explore.metascienceobservatory.org/papers/W4310701659)\]\
\[[GitHub reproduction repo](https://github.com/Metascience-Observatory-Reproductions/Nature-Communications-2022-PMC9715945-10.1038--s41467-022-35074-y-glucose-capsule-frequencies)\]

This case includes some authors from the University of California San Diego who appear to be quite big in their field. The last author, [Patrick P. Mercier](https://explore.metascienceobservatory.org/persons/A5044161396), [has an h-index of 60](https://scholar.google.com/citations?user=OmpfNtcAAAAJ&hl=en), and the corresponding author, [Joseph Wang](https://explore.metascienceobservatory.org/persons/A5100668859), has an [h-index of 228](https://scholar.google.com/citations?user=0DEykT4AAAAJ&hl=en), with works cited 203,318 times according to Google Scholar. The paper has been downloaded 40,000 times.

The paper describes a capsule that is swallowed, measures glucose in the gut, and sends the reading out wirelessly. UCSD put out a glowing press release about this biosensor:

[![](https://substackcdn.com/image/fetch/$s_!A9k2!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4f946d45-b229-416a-8163-bde81126aca1_1834x1684.png)](https://substackcdn.com/image/fetch/$s_!A9k2!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4f946d45-b229-416a-8163-bde81126aca1_1834x1684.png)

Figure 4 purports to show data from the device working in pigs: intestinal glucose tracked for several hours after a glucose dose. The device gives data every 5 seconds. The data behind this figure appears in a supplementary file, and that’s what was analyzed by the rng-detect code.

[![](https://substackcdn.com/image/fetch/$s_!txZ9!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe66638c8-4fd6-412b-9236-231fa40e847b_2032x1370.png)](https://substackcdn.com/image/fetch/$s_!txZ9!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe66638c8-4fd6-412b-9236-231fa40e847b_2032x1370.png)

My [rng-detect code](https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector) found that the data behind the three “IGL” curves can be reproduced using the default Mersenne Twister RNG in MATLAB seeded with the default seed (5489 internally, “0” in the code).

The exact way these numbers get reproduced is a bit complex because the numbers are generated along a set of piecewise linear line segments with random noise added. Across the three panels a total of 25 line segments are used, and the segments have different sizes. You might wonder with all the possible segments and many possible choices of segment size and seed if the RNG outputs might have been fit to the data somehow. Claude assures me this is not possible. Even for one of the smaller blocks, with 42 cells, the chances of the data for that block alone matching was estimated to be 10⁻¹²⁵ by Claude. The chance of all the noise on all the blocks matching the outputs from the generator is even lower. Keep in mind these are floating point numbers with five decimal places, and the “replay code” generates them exactly.

I asked Claude to overlay the data from the supplementary file onto the graphs from the paper. The lines don’t match perfectly:

![](https://substackcdn.com/image/fetch/$s_!s2qv!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F65d0f013-0133-4deb-9f43-7447942640a1_1409x443.png)

Claude says that the difference between the blue line and plotted points is just a “small offset” in the case of Figures 4(ii) and 4(iii), but there appear to be more substantial differences between the two lines in Figure 4(i).

So what is going on here? It’s quite possible the data in the paper’s figures is real, but the supplementary file instead gives data from a random number generator “simulation” meant to recreate the data in the images. I have emailed the authors to ask them about this. If they give a clarification I will update this post promptly with it.

I want to emphasize that we should not treat this paper as fake based on this! It’s possible the authors will present the true underlying data or clarify what has happened. If I hear back, I’ll update this post.

Zhiyao Mao, et al. “[Tissue-specific regulation of a sugar transporter mediates both resistance and tolerance responses to attack from a leafminer in potato](https://www.science.org/doi/10.1126/sciadv.adx5951)”. *Science Advances*. **11** (44), eadx5951, 2025. \
\[[View in Metascience Observatory Explorer](http://explore.metascienceobservatory.org/doi/10.1126/sciadv.adx5951)\] \
\[[GitHub reproduction repo](https://github.com/Metascience-Observatory-Reproductions/Annals-of-Clinical-and-Translational-Neurology-2023-PMC10351664-10.1002--acn3.51800-edema-plots)\]

This paper comes from Zhejiang University and the Chinese Academy of Sciences. Its co-corresponding author is Ian T. Baldwin, who has an [h-index of 133](https://scholar.google.com/citations?user=MVeVpjUAAAAJ&hl=en) according to Google Scholar. He’s apparently a well-regarded ecologist, [judging by his Wikipedia page](https://en.wikipedia.org/wiki/Ian_T._Baldwin).

The paper argues that when larvae of the [potato tuber moth](https://en.wikipedia.org/wiki/Phthorimaea_operculella) eat a potato leaf, the plant does two things at once: young leaves grow faster to make up for the damage, and sugar builds up in the leaf, which makes the leaf more resistant to the larvae. The sugar transporter SWEET11 is said to control both responses.

Both parts of this argument rest on data that come out of R’s random number generator. When I analyzed the supplementary file, I found that the data for six figures could be generated with a few lines of R code: Figures 1I, 5B, S1, S6, S12, and S22.

Figure 1I is perhaps the most important of the bunch. It shows how much the larvae weighed after feeding on leaves that were left alone (Ctrl), wounded and treated with water (W + W), or wounded and treated with the larvae’s own oral secretions (W + OS) to mimic an attack.

[![](https://substackcdn.com/image/fetch/$s_!sAAd!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc528b4fd-1bd6-415b-974e-7f747b01d4de_1369x835.png)](https://substackcdn.com/image/fetch/$s_!sAAd!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc528b4fd-1bd6-415b-974e-7f747b01d4de_1369x835.png)

All 216 data points underlying the bars in the “elicited mature leaf” panel can be generated with R’s random number generator after set.seed(1234). The code is short:

![](https://substackcdn.com/image/fetch/$s_!S2Rq!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe1ae2703-dcad-4c5f-8567-9102e6a77373_1578x298.png)

These values matter because they are the paper’s main evidence that an attack makes the mined leaf more resistant. The Results section says:

> *“Herbivory elicitation (W + OS) to mature leaves significantly reduced leaf damage (up to 37.5 ± 10.1%, P = 0.035) and larval growth (up to 28.4 ± 2.6%, P = 8.7 × 10⁻¹²)”*

Claude recalculated these numbers using the data and got the exact same figures.

Another claim the paper makes is that it is the sugar that makes the leaf resistant. To test this, the authors fed sugar into the stems of the plant and put larvae on the leaves. In Figure 5B, the larval masses at 25 and 50 mM sucrose come from the same random number stream, and so do the glucose and fructose results at 25 and 50 mM in Figure S12. These six columns sit back to back in the stream with no gap between them, and any draw that would have given a larva less than 0.1 mg was skipped.

[![](https://substackcdn.com/image/fetch/$s_!idWn!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6c2f38f8-1771-48e2-93a0-31d0751a5159_1400x1049.png)](https://substackcdn.com/image/fetch/$s_!idWn!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6c2f38f8-1771-48e2-93a0-31d0751a5159_1400x1049.png)

The paper never says any values were simulated to represent actual data, and its data statement says all data needed to evaluate the conclusions “are present in the paper and/or the Supplementary Materials.”

The relevant editors and corresponding authors were recently emailed about this. A response from the authors could change the interpretation of these results. If I get a response I will post it here, with their permission.

Cheng Lu, Chuan Liu, Gang Qin, and Guangqing Song. “[Mediterranean diet enhances endurance training adaptation through gut microbiota-derived short-chain fatty acids](https://doi.org/10.3389/fnut.2026.1795528)”. *Frontiers in Nutrition*. **13**, 1795528, 2026.\
\[[View in Metascience Observatory Explorer](http://explore.metascienceobservatory.org/doi/10.3389/fnut.2026.1795528)\]\
\[[GitHub reproduction repo](https://github.com/Metascience-Observatory-Reproductions/Frontiers-in-Nutrition-2026-PMC13057284-10.3389--fnut.2026.1795528-scatter-plot-points)\] \
\[[Zenodo dataset](https://doi.org/10.5281/zenodo.18846564)\]

This paper reports a 12-week randomized controlled trial in 60 competitive endurance athletes from Haihua College in China and Hanyang University in South Korea. It was not preregistered. Half of the participants were put on a Mediterranean diet and half on a control diet, and everyone followed the same training program. The authors then measured gut bacteria, short-chain fatty acids (SCFAs) like propionate and butyrate in the blood, and VO2max, which is a standard measure of aerobic fitness.

The claim is right in the title: the Mediterranean diet improves endurance training *through* the SCFAs made by gut bacteria. That sounds like the kind of finding that ends up on fitness bro YouTube videos and in diet books and sports nutrition advice.

The Metascience Observatory’s rng-detect code flagged data underlying two figures.

Figure 2B is a [Principal Coordinates Analysis](https://en.wikipedia.org/wiki/Multidimensional_scaling#Classical_multidimensional_scaling) (PCoA) of the gut microbiome, where “each point represents an individual sample”.

[![](https://substackcdn.com/image/fetch/$s_!60qb!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fec9a5b60-0fef-4057-838b-a5986010e47b_1394x1297.png)](https://substackcdn.com/image/fetch/$s_!60qb!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fec9a5b60-0fef-4057-838b-a5986010e47b_1394x1297.png)

The x and y coordinates for all four sets of points can be generated from calls to MATLAB’s *randn*() with a seed of 123.

Figure 4 shows each athlete’s change in propionate (4A) or butyrate (4B) plotted against their change in VO2max (55 dots per panel). Once again, the x and y for each point can be reproduced by MATLAB’s *randn()*, this time with a seed of 456.

The code to reproduce Figure 4 is short:

![](https://substackcdn.com/image/fetch/$s_!C_tO!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4f88287f-03bc-4890-8b8e-579d0b07e30d_1884x608.png)

Now look at what the abstract says:

> *“VO2max improvement was greater in the Mediterranean diet group (2.4 ± 1.6 vs. 1.3 ± 1.4 mL/kg/min; adjusted difference: 1.1 mL/kg/min; 95% CI: 0.3–1.9; p = 0.006; Cohen’s d = 0.73).”*

Those numbers, 2.4 ± 1.6 and 1.3 ± 1.4, are exactly the means and standard deviations used in the code above.

But they are *not* the mean and SD of the dots that ended up in the figure, which are 2.24 ± 1.83 vs 1.56 ± 1.73.

This is exactly what you’d expect to see if someone decided what the answer should be and then tried to generate points to match that. (Because the generated points are a finite draw from the distribution, the summary stats from that draw are not expected to match the summary statistics used exactly.)

There is a more innocent explanation, however. It’s also possible they ran the trial correctly and generated summary statistics but then lost the raw data file. Then, they decided to generate “simulated raw data” using the summary statistics. Or maybe, to avoid revealing patient-level data, they simulated the results. This sort of data does not seem like personally identifiable information, but maybe they wanted to be extra cautious and not reveal any raw data.

The data availability statement says “the data presented in the study are deposited in the Zenodo repository.” As part of this investigation I had Claude look at the data.

Buried on the last sheet of the spreadsheet it says:

> “*Purpose: Synthetic practice dataset designed to match the manuscript’s reported statistics; not real participant data.”*

So it appears the data was simulated on purpose to match the trial’s statistics, but this wasn’t explicitly stated in the paper. Claude says this is an ethical issue and a misrepresentation issue according to “Frontiers’ data policy and COPE guidance”.

Clearly this is an issue, but in my mind it does not seem quite as bad from an ethics perspective if the trial was indeed run correctly and the summary stats are from the trial data. There are legitimate reasons to share a simulated dataset, for instance to avoid sharing personal health when it could be used to identify people, or when you don’t have permission to share de-identified health information.

The relevant editors and corresponding authors were recently emailed about this. A day later one of the authors emailed me saying the authors had agreed the article should be retracted.

One of the things that I am hoping to do as part of my “[scaling forensic metascience](https://metascienceobservatory.org/scaling-forensic-metascience)” work is study how the density of particular errors per paper varies across journals and across fields, years, funders, and countries of origin.

In that spirit I decided to do a bit of analysis of the data I have on hand so far from my detector’s run across Europe PMC. First I looked at how many “top-level” hits I had per journal:

[![](https://substackcdn.com/image/fetch/$s_!C9qq!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a818e3e-8695-49d9-b3d1-dfe4aed45295_1650x1050.png)](https://substackcdn.com/image/fetch/$s_!C9qq!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a818e3e-8695-49d9-b3d1-dfe4aed45295_1650x1050.png)

It is not surprising to see *Nature Communications,* *PLOS ONE*, and *Scientific Reports* on top since they are all megajournals that publish large quantities of papers each year.

More importantly, though *PLOS ONE* requires that authors share the data behind every figure, and *Nature Communications* often requires this as well.

So the fact certain journals rank highly should not be interpreted as a bad thing, in fact, it a sign of a good thing.

If we normalize by the total number of papers these journals have in the Europe PMC corpus between 2000–2026, we get a somewhat different ranking:

[![](https://substackcdn.com/image/fetch/$s_!GyzP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa4bfc395-d855-49a9-ad5c-f9b975e6ce34_1650x1086.png)](https://substackcdn.com/image/fetch/$s_!GyzP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa4bfc395-d855-49a9-ad5c-f9b975e6ce34_1650x1086.png)

Derik says:

> *We estimate that the true percentage of empirical papers with random numbers presented as data is over 1%, and we’re working to close that detection gap.*

At first I balked at “over 1%” given how low my detector’s hit rate was during my sweep. However, as I thought about it more, a 1% figure might be plausible. Time for some [Fermi estimation](https://en.wikipedia.org/wiki/Fermi_problem):

A [2022 article reported](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0263023) that 8% of ~6,800 Dutch researchers surveyed to fabricating or falsifying data in the previous three years. And that’s in the Netherlands, not in China, India, Saudia Arabia, or Egypt, where retraction rates are the highest.

[![](https://substackcdn.com/image/fetch/$s_!npr1!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F55bebecc-a9ec-47de-9a8c-918490355d21_1310x1166.png)](https://substackcdn.com/image/fetch/$s_!npr1!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F55bebecc-a9ec-47de-9a8c-918490355d21_1310x1166.png)

From the Metascience Observatory’s [retraction analytics page](https://explore.metascienceobservatory.org/retractions). A paper with authors in several countries counts once for each. Only countries with more than 100,000 retractions between 2000 and 2025 are shown . The Netherlands ranks #43 out of countries, with a rate of 3.53/10,000 papers.

James Heathers [estimates that 14% of papers](https://metaror.org/article/approximately-1-in-7-scientific-papers-are-fake/) contain at least one bit of falsified data.

If we go with a more conservative estimate of 10% of papers containing fabricated data, and assume 30% of those involve using RNG, that would put the RNG usage rate at 3%. Of course, most papers do not share code or data. Claude estimates that overall only about 5% of papers share data (up to 15% in PubMed Central now). If we use the 5% figure, we get 0.15% of papers having numbers from a random number generator in a dataset. If we include vector graphics, which are becoming more and more common, that bumps up the hypothetical fraction of papers with published but unreported RNG data, maybe to 0.2%.

Of course, most RNG usage is probably using a random seed, not a fixed seed that is a small digit integer. So the number of papers with detectable unreported usage is maybe 0.05%

[OpenAlex](https://openalex.org/) indexes roughly 517 million scholarly works (journal articles, conference papers, books, datasets, theses, and preprints), including about 66 million full-text open-access PDFs.

If we assume a conservative hit rate of 0.025% with deeper screening than what I did, **that means there are potentially 16,500 papers with unreported random number generator usage out there to be found.**

Even within Europe PMC there are almost surely hundreds of more cases waiting to be found.

It’s also worth pointing out that AI might be able to improve on techniques cryptographers and mathematicians have developed for determining the seed used for a string of numbers from the widely-used Merssenne Twister algorithm. ([See this video I had Opus 5.5 make](https://www.youtube.com/watch?v=CUM3D15vpkE) on the Mersenne twister and figuring out the seed used).

In the interest of following open science best practices and speeding up the surfacing of unreported RNG usage, [today I am open-sourcing my rng-detect codebase](https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector), for both commercial and non-commercial use.

Feel free to give the codebase to your AI agent and ask how it can be used and improved upon. Fork the code, submit pull requests, all that stuff. Or just create your own - vibecoding is fun and Claude Code is cheap.

I have also developed a custom review webapp designed to help review findings, which I’ve also open sourced (it can be found under “webapp” [in this repo](https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector))

[![](https://substackcdn.com/image/fetch/$s_!EKgA!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fea3a90bc-83d2-4226-9f06-e089cb62c698_3814x1852.png)](https://substackcdn.com/image/fetch/$s_!EKgA!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fea3a90bc-83d2-4226-9f06-e089cb62c698_3814x1852.png)

**Time to get cracking!**

[1](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-anchor-1)

That said, my [rngdetect](https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector) is able to detect the RNG usage in this case, and Derik’s detector flags this case also. My detector clearly flags and surfaces the normal distribution draws to the user. The code also detects the uniform draws, but labels their correlation as “weak”. However, it’s worth noting that supplied this case to Claude Code as an example, and it built the detector to work on it, so the code is clearly going to be a bit “overfit” to this example. Still, it’s possible the PubPeer user found the issue via a code.

[2](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-anchor-2)

Having a lot of people always using the same random seed is very bad practice for research writ large. However, it sort of makes sense because MATLAB is used heavily for teaching, and for classroom demonstrations it’s helpful if code gives the same results every time it is run.

[3](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-anchor-3)

Here “top-level” findings are findings where an AI agent (Sonnet 5.5) has determined that the random number generator usage was undisclosed and doesn’t have an innocent explanation, like [adding jitter](https://www.atlassian.com/data/charts/violin-plot-complete-guide#:~:text=alternative%20strategy%20is%20to%20randomly%20jitter%20points%20from%20the%20center%20line%3B%20jittering%20is%20easier%20to%20perform%2C%20though%20it%20does%20not%20guarantee%20avoidance%20of%20overlaps.) to a violin plot, or a dummy dataset that was accidentally included alongside the paper’s actual data. So far I have reviewed 34 of these cases myself. In 33/34 of these cases (97%) Sonnet has been correct that there was an issue, although the importance of the findings varies enormously from case to case.

[4](https://moreisdifferent.blog/p/detecting-random-number-generator#footnote-anchor-4)

For those interested, [here’s a Claude artifact](https://claude.ai/artifact/CZsRwc2JdTtRM91BkSqwjj#8e3f869a-d09b) showing Fable’s analysis of the trials.

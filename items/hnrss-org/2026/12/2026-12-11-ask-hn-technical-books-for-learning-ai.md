---
title: 'Ask HN: Technical books for learning AI?'
link: https://news.ycombinator.com/item?id=50854831
source: hnrss-org
published: 2026-12-11T15:57:15Z
updated: 2026-12-11T15:57:15Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- Hack3r1729
summary: 'Basically the title. I am just curious and wanted to see if anyone has any recommendations for books to learn about AI. A book (or paper) that goes into the nitty gritty mathematical details would be perfect! Comments URL: https://news.ycombinator.com/item?id=50854831 Points: 216 # Comments: 102'
content: extracted
html: 2026-12-11-ask-hn-technical-books-for-learning-ai.html
---

![](https://news.ycombinator.com/s.gif)

— Jeremy Howard's Deep Learning for Coders would be my first choice. It's practical. It's taught in top-down approach which I love.

— Simon Prince's Understanding Deep Learning (MIT Press) is what I would read next for the theory. There are free Jupyter notebooks for all chapters.

— NYU Deep Learning taught by Yann LeCun and Alfredo Canziani is for going deeper. It's a grad course.

All of the above are free. I would not read Chollet in 2026.

For reading papers, understanding Math, I would go with ESL, and Deep Learning by Bengio et al.

Stanford also has a bunch of good courses like CS231n. Look them up.

Andrew Ng remains a really good intro to ML and DL. There are Machine Learning and Deep Learning "specialization"s on Coursera.

I studied basic Data Science, then ML, then DL, then Vision, and worked mostly in Vision. I studied Physics in undergrad, so I had the Math background.

But everything is LLM nowadays. So choose your own path.

Everything I suggested is good. Give them a go, and go with what suits your style.

One pitfall of Coursera courses are you don't build enough in those. But Andrew Ng is a really good teacher.

![](https://news.ycombinator.com/s.gif)

After doing the courses and having good understanding of the theory, how do i get to ml jobs or at least a group to work with in spare time

![](https://news.ycombinator.com/s.gif)

I built things, did certifications, and had a Master's degree. And recruiters reached out to me.

In some jobs I had to go through 6-7 rounds of interview, in some, only informal chat.

I landed my first one in my last year of college through LinkedIn.

I posted on LinkedIn, Twitter, attended good study groups (where I learned most), I attended MIT study groups during Covid, fast.ai study groups, Cohere study groups, etc. I also organized some of them.

I would suggest having a LinkedIn, a website, active social media participation to be in the loop, paper reading groups, etc.

I just loved the game. I still am in groups, I still learn new things and have serious study sessions for myself.

I suggest cold applying to jobs, attending in-person events (I could not do this), leveraging your network, etc.

You can join study groups, create your own, etc. Have solid projects, too.

I am in the same boat as everyone in terms of AI threatening your jobs, so I don't know if you follow what I say, it will work out.

I did 4/5 paper worthy projects over the years, but couldn’t publish due to IP being owned by company.

Currently trying hard to find some time every day to do original research. It's hard.

A PhD will open many doors. I didn't go that way because I have other priorities right now.

![](https://news.ycombinator.com/s.gif)

Since rito here mentioned paper reading groups, AI has become pretty good at finding reading groups, so if you prompt them with the right keywords they can probably find some for you! I did this a few days ago and compiled them into a list, most of these are paper clubs, there are some that are reading groups as in working through a book. I would say the majority that I listed is open to outsiders i.e. outside academia. These might be too advanced for a beginner, but it can still be good to learn what's out there, once you've got a handle on the basics. You can find the list here \[1\].

\[1\] [https://gist.github.com/total-expectation/9a8e975c5d7730cd94...](https://gist.github.com/total-expectation/9a8e975c5d7730cd9421fe8f0d83953c)

![](https://news.ycombinator.com/s.gif)

Connections through coursework (thesis based Masters) are personally what opened the door for me.

5-7 interviews though is unfortunately fairly standard, back in 2020 and still now.

![](https://news.ycombinator.com/s.gif)

I am a ML researcher so I would start, with something simple like

[https://picogit.com/ml101](https://picogit.com/ml101) (estimation using likelihoods, stochastic gradient descent, autograd for arbitrary nonlinear transformations, how to define input/output for variety of problems...)

for more advanced stuff - RL: [https://spinningup.openai.com/en/latest/](https://spinningup.openai.com/en/latest/)

Also a lot of work recently is on making transformers more efficient, I would go through: - KV cache - grouped query attention - interleaving global and sliding window attention - flash attention

for optimizing accelerator utilization [https://jax-ml.github.io/scaling-book/](https://jax-ml.github.io/scaling-book/)

then RLVR and its challenges: - inference is optimized differently than training (memory vs compute bound) and in RL they are both used in a tight loop - tool calls may add delay so your training should be tolerant to some off-policy

![](https://news.ycombinator.com/s.gif)

Before jumping off the deep end into what we'd call AI today (LLMs), you should probably have a background in deep learning more generally. "Deep Learning with Python" by Francois Chollet is a fantastic overview of neural nets, CNNs, RNNs, LSTMs, gradient boosted trees, etc. It's a good mix between theory and practical applications, though he does use tensorflow which is no longer in vogue, but I don't think that really matters. It was also written in 2022, so it predates the current AI hype cycle, which I think gives you some good context to where the field was before the whole world started watching. It also has some fun predictions that turned out to be hilariously wrong (human-level natural language processing being over a decade away).

![](https://news.ycombinator.com/s.gif)

Agree that understanding deep learning is the most important. I also want to recommend Dive into Deep Learning ([https://d2l.ai/](https://d2l.ai/)), which is very interactive as each section has its own Jupyter notebook walkthrough, but also retain as much mathematical rigor as any university textbooks.

![](https://news.ycombinator.com/s.gif)

This person is spot on - I completed my masters in computer vision in '24 and basically this was the curriculum. I actually like Keras way better than PyTorch from a programmer perspective, but anymore the abstraction is just text, so it's not as important anymore.

"Codex, do me a favor and implement a 10 layer CNN that fits these images" is a LOT easier than writing all the code by hand like I had to just a few years ago? But coming from a math and programmer background the fundamental science behind how vanilla multi-layer perceptrons, CNNs, RNNs, and LSTMs, as well as RL work was super important to my personal and professional growth. I don't think you have to do that in school per se, and I went back to school to boost some credentials after I got sick and couldn't fly anymore, but I'll say that an understanding of these tools and the basics of linear algebra is super super important.

Russel Norvig's text "Artificial Intelligence, a Modern Approach" was super useful to me, as well as the text "Deep Learning" that Bengio is attached to basically made everything comprehensible from a theoretical standpoint, and then for practical implementation there are tons of books like the book mentioned above (in fact I think this book is sitting on my bookshelf too). Buy a few theoretical books that are good to have a reference, then work through some more applied stuff and you'll be amazed at what you can do.

My "go to" project when I am trying to figure out some new concept is often trying to use the lunar lander gym simulator and fitting a model to not crash the lander *even if it's objectively the wrong model for that application.* It's really fun. Good luck!

![](https://news.ycombinator.com/s.gif)

Another +1. A very well done blend of theory and getting your hands dirty doing things. It has a recent update (2025) that covers LLMs and GenAI as well. You can also read it for free here [https://deeplearningwithpython.io/chapters/](https://deeplearningwithpython.io/chapters/)

![](https://news.ycombinator.com/s.gif)

+1 for Deep Learning with Python. It strikes a great balance between theory and practice.

![](https://news.ycombinator.com/s.gif)

\> tensorflow which is no longer in vogue

i think google deprecated this and recommends pytorch now

![](https://news.ycombinator.com/s.gif)

Jax???

![](https://news.ycombinator.com/s.gif)

I started with Make Your Own Neural Network by Tariq Rashid. Teaches you how to build a basic feed forward network in numpy, covers every mathematical detail and is very accessible.

Obviously doesn't include any modern architectures /techniques but the core concepts are still in use today.

![](https://news.ycombinator.com/s.gif)

I’m not convinced spending months learning about everything from LSTMs and basic neural nets to today, using separate books for each written over the past decade, is productive. You’ll get bored before you finish and it has diminishing returns unless a historian.

Deep Learning by Chris Bishop is a pretty good book that goes through everything in a single text. Russell & Norvig may also be worthwhile. After that, papers and blog posts and college course notes imo.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

This and if you want a more hands on intro check out his project nanochat.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

This is a great book and I agree, the "correct" answer to OP's question.

A lot of folks are recommending foundational / classic texts or courses... well, that's great background to have (and I have benefited from some of them myself) *but* if I was giving advice to someone starting out now, who is probably primarily interested in LLMs as their motivation for getting into AI, I would say:

1) Read Raschka cover to cover

2) Hack hands-on with a from-scratch PyTorch implementation of an open weight LLM a bit on your own, using a frontier model as a teacher to help you understand things

3) *only then* go back and read some more classic tests to understand the fundamentals that LLMs and LLM training are built from, like NN's, backprop, gradient descent, and so forth. These are now best read with some 2026 LLM internals experience to relate things back to.

4) If you want, branch out deeper into AI that's not LLMs. Yes, it's still important for many applications. But it's maybe not what the OP is interested in, so I wouldn't *start* there.

Another way of putting this is that your learning trajectory *should not* mirror the development of the field or necessarily even what is most "fundamental" first, nor should it match the learning trajectory of people who got into the field 10 years ago. It's ok to be nonlinear in your learning and start with some exposure to LLM internals without too many prereqs (and Raschka does an *excellent* job of minimizing prereqs), and *then* you go back and dig into fundamentals.

![](https://news.ycombinator.com/s.gif)

It's a great book. I read the whole thing and benefited greatly from it.

I occasionally felt like object-oriented Python got in the way of my understanding. That I was struggling more with the abstractions for the data loader with the structure of the model obscured by indirection, but don't let this criticism dissuade you from enjoying this book. Even if you skip the exercises and the code, it is still a valuable read.

![](https://news.ycombinator.com/s.gif)

AI is a bigger field than LLMs, but I'm willing to bet this is the book OP is after. It's a great book. If you don't already know how to use PyTorch, go straight to Appendix A after Chapter 1, then back to Chapter 2.

![](https://news.ycombinator.com/s.gif)

Cool will look into it

![](https://news.ycombinator.com/s.gif)

I’m looking for a recommendation on specifically running infrastructure for inference. Any suggestions for that?

![](https://news.ycombinator.com/s.gif)

MLOps by Mark Treveil AI engineering by Chip Huyen

I think both of them fit what you're looking for.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Wow this is amazing thanks!

![](https://news.ycombinator.com/s.gif)

That does look nicely-organized and presented. Maybe submit it?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I’m so glad I clicked that link — a very rare event these days! Thanks for sharing.

![](https://news.ycombinator.com/s.gif)

I found that Jeremy Howard's Deep Learning for Coders course was useful for understanding a lot of the math behind AI although I'm not sure it covers LLMs. I think you can buy the book to follow along the video as well.

However, they generally have study groups where you can talk through it and discuss with other people for free and they go through the course week by week.

It might be a little bit dated now, but I found it very very useful at the time and it motivated to build my first Nvidia graphics card homelab server.

[https://course.fast.ai/](https://course.fast.ai/)

![](https://news.ycombinator.com/s.gif)

AIMA by Russell and Norvig is a standard textbook on the subject, but I don't know if the latest edition captures some of the recent developments in the field.

[https://aima.cs.berkeley.edu/](https://aima.cs.berkeley.edu/)

![](https://news.ycombinator.com/s.gif)

I’m torn between upvoting the classic GOFAI textbook for context that so many newcomers are missing, and downvoting because 95% of the book has been made entirely irrelevant and it would be a waste of OP’s time.

![](https://news.ycombinator.com/s.gif)

About 0% of AIMA is "irrelevant". Just because something isn't the trendy "new shiny" of the day doesn't mean that it isn't useful or important.

![](https://news.ycombinator.com/s.gif)

Most of it is irrelevant. I will stand by that. In AIMA-era terms, transformer models are general intelligence, and most of AIMA is about narrow intelligence, and these are categorically different in details.

GOFAI is about formalizing problem domains in ways that make them tractable to machine interpretation, and that just isn’t required anymore by all but a few specialists in the field (e.g. interpretability research).

![](https://news.ycombinator.com/s.gif)

Lots of Norvig's book is about narrow intelligence that provably works and often does so more efficiently (e.g., no token spend), whereas transformer models are general intelligences that hallucinate and are expensive.

They each have their strengths and weaknesses, and remaining ignorant of the history of the field just has you chasing trends instead of doing engineering.

![](https://news.ycombinator.com/s.gif)

Sure, but if your goal, like OP, is to learn more about LLM/agentic AI, then the kind of stuff in Norvig's book isn't relevant. The usual story in this field applies: it is AI until it is well understood, then it is just algorithms. Most of what's in AIMA is now considered just e.g. scheduling systems, path planning, linear optimization, etc. When someone says "AI" now, they mean large neural models architecturally downstream of the "Attention is all you need" paper.

My inner autist is totally in agreement with you, and I'll argue a defense of GOFAI any other day of the week. But if someone is asking "any good resources for learning AI?" I think it be rather disingenuous to offer up AIMA without qualification.

![](https://news.ycombinator.com/s.gif)

FWIW, I'd agree with you about the "without qualification" part. Yes, if one is going to recommend AIMA, it should probably be couched in terms of its role in the "big picture of AI" and clarify the distinction between the more general usage of the term "AI" and the contemporary, colloquial usage.

And while I didn't go into a ton of detail that's what I was shooting for when I brought up Russell & Norvig in my one response:

*A good place to start though, might be Russell & Norvig for an overview of the broader field of AI, and then use a lot of Karpathy's resources (videos, and Github repos) to learn about LLM's. That "Build a Large Language Model (From Scratch)" book by Sebastian Raschka is also pretty good.*

Even I wouldn't suggest that AIMA, by itself, is really sufficient to learn about contemporary AI. Where we may differ a bit (maybe?) is that I think there's still a lot of value in doing both - learning the "AIMA stuff" and also learning about Transformers, LLM's, GenAI and suchlike.

![](https://news.ycombinator.com/s.gif)

With small time budget and only the goal of implementing some basic deep learning stuff, at most you can say it's less valuable than other recommendations. It's no where near irrelevant, especially if you want to be able think beyond small modifications to someone else's work you don't really understand

![](https://news.ycombinator.com/s.gif)

Who is still doing GOFAI stuff in 2026?

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

The Russel and Norvig textbook seems divided into the first 4 chapters nobody else covers and last two that you can find elsewhere. Seems quite a contrast in topic selection.

![](https://news.ycombinator.com/s.gif)

By the time a book has been written it's outdated, things move too fast.

But there are massive and high quality web based guides linked from HN regularly. There's SO much out there on the web, it's never been easier to bootstrap your knowledge. For free!

Search for things like "HN guide to transformers" or put your agent to work to find you some resources.

"Basically the title" is too vague, so there is some narrowing down needed. That's a choice to make. Do you want to learn about machine learning? Transformers? Agents? Robotics & realtime stuff? Decision models? Non-transformer architecture? OCR? CNNs? RNNs? LSTMs? Again - you can help yourself make this choice by pasting in the list to an agent and asking what they are and what else there might be to learn. That list is extremely non-exhaustive - your agent can suggest other areas of interest.

Best of luck and have fun learning!

![](https://news.ycombinator.com/s.gif)

\> book has been written it's outdated, things move too fast.

I thought its just transformer architecture thats been the king for many years. What has changed ?

![](https://news.ycombinator.com/s.gif)

I think an often overlooked fact about “the mathematical details of deep learning” is that surprisingly, there aren’t that many. It’s not a field of deep mathematical insights—I once heard it described half-jokingly as “a blue collar job”.

I think it’s a good analogy. Imagine being an electrician: the basic idea of electricity is pretty simple, all of the complexity of the job is around details of how to actually make the simple idea work well in the real world, and not be a fire hazard.

With that said I recommend Sebastian Raschka’s books!

![](https://news.ycombinator.com/s.gif)

I was reluctant to open the paper \[1\] for a long time because I wasn't in mood to read bunch of continuous math. When I finally opened it I thought I was missing some pages. Its mind blowing simplicity convinced me to look seriously into llms.

\[1\] Attention is all you need [https://arxiv.org/html/1706.03762v7](https://arxiv.org/html/1706.03762v7)

![](https://news.ycombinator.com/s.gif)

Yes, it's an very empirical field, very focused on experiments rather than first principles.

For example, people have learned that a good way to regularize your networks during training is to just throw away half your activations and replace them with a zero, it's called dropout \[1\]. Why does it work? No one really has a good answer.

\[1\] [https://en.wikipedia.org/wiki/Dropout_(neural_networks)](https://en.wikipedia.org/wiki/Dropout_(neural_networks))

![](https://news.ycombinator.com/s.gif)

\> Why does it work? No one really has a good answer.

I mean it works because it regularises your estimates by reducing the likelihood of overfitting.

We have good theory for this in regression (lasso/ridge), but yeah I do take your point that NNs basically explode all of this (beautiful) theory and lol no, we can just add parameters till model goes brrrr.

Looking forward to someone/some model figuring out all of this weirdness.

![](https://news.ycombinator.com/s.gif)

The empirical part of it is very empirical. There's plenty of theory if you care to look.

That being said, the theory is far behind. It's an exciting field to be a theorist, people are constantly doing 'experiments' without you even asking.

![](https://news.ycombinator.com/s.gif)

To be fair, there is a lot of theory you can study around e.g. optimization algorithms, how to efficiently implement them, how to do Bayes-optimal hyperparameter sampling and so on. But yes, neural nets come with sane defaults and are very amateur-tinkering friendly!

![](https://news.ycombinator.com/s.gif)

you are conflating the theory and application side of deep learning. if you reduce the field to applying it, all fields seem a lot simpler than they really are.

![](https://news.ycombinator.com/s.gif)

Haha love the analogy. Thanks!

![](https://news.ycombinator.com/s.gif)

Learn how to ask questions. This is surprisingly hard.

You can always start by asking an LLM something like “What questions would I ask to learn more about \_\_\_\_?”

Then ask those questions and follow the advice. Eventually you will see the pattern of what it means to ask good questions. It will take a while.

Alternatively you can ask the LLM to lead the conversation: “I want to \_\_\_. Ask me questions until you know enough to offer concrete advice.”

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

those are beautiful books!

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

Hah, I knew someone was going to point to that paper here. It's certainly a pretty good paper to read, but the landscape has evolved a lot since then.

![](https://news.ycombinator.com/s.gif)

\> It's certainly a pretty good paper to read

Its a very important paper, but it's really really really badly written.

![](https://news.ycombinator.com/s.gif)

as i also recommended this paper, i’ll push back on this perspective. sure, the landscape has evolved, but unless you’re doing research or optimization, i don’t see much reason to prioritize architectural or optimizer refinements over learning the original transformer.

are the architectures slightly different? sure. if you’re trying to save memory or squeeze down perplexity, the details matter. understanding muon or glus doesn’t seem particularly useful as a starting point, though.

should they learn plain old next token prediction or diffusion llms? i’d start with next token prediction. the original transformer paper has already stood the test of time. if the question is what else is foundational to modern ai, i’d put rl and scaling laws high on the list.

![](https://news.ycombinator.com/s.gif)

Steve Brunton Data Driven Science and Engineering.

Is accessible and rigorous. Does a good sweep and practical of classical methods.

His personal focus is on neural networks informed by dynamics.

![](https://news.ycombinator.com/s.gif)

FWIW Humble Bundle is running a year-end bundlepalooza that I find confusing, but there are multiple bundles that feature books on AI.

HumbleBundle.com

*(Details if you are unfamiliar with Humble Bundle: The bundles are typically a collection of ~30 items, offered for about $35. Each bundle sponsors a charitable organization with a notional amount of about $2. You can choose your price, to encourage a larger donation, and each bundle is up for a couple of weeks. I check for bundles about once a month and get a bundle about twice a year. Otherwise I don't have any connection with them.)*

![](https://news.ycombinator.com/s.gif)

Why Machines Learn: The Elegant Math Behind Modern AI (Ananthaswy)

![](https://news.ycombinator.com/s.gif)

+1

![](https://news.ycombinator.com/s.gif)

I am never one to post a YouTube link over a textbook, but this is the singular exception. If you are just getting started “3 blue 1 brown” on YouTube has the absolute best introduction to machine learning and LLMs from a mathematical perspective. I would recommend this content over any book as your first introduction.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

How's your math skills? Might want to start there. Linear Algebra and calculus. With Calculus you really only need a small subset (using derivatives to find slope) and with linear algebra you really only need Matrix Multiplication. Might be good to start there first.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

The roadmap is roughly:

Math / Stats / Programming prerequisite classes -> Classical Machine Learning -> Deep Learning -> LLMs

The question fast becomes, just *how* strong is your mathematical background? There are recent books that tackle this, and they range from advanced undergrad / grad school level, to industry books made for people with doctorates doing cutting edge research.

And, as with all things related to ML, these books are written by people with different backgrounds...so don't expect any unified type of math notation, if that is something that tends to bug you when reading papers.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

It depends on what level you're starting at. Do you have a good handle on linear algebra? If not, there are countless texts, open courses, video lectures, etc., that will be very helpful. 3blue1brown on youtube is very accessible with proficiency in primary-level (e.g., high school) algebra and geometry.

If you're talking state of the art, then things are moving quickly enough that a book is probably out of the question. Some papers have a pretty good amount of implementation detail. Check out Bienenelfe.

![](https://news.ycombinator.com/s.gif)

Which of these resources is a good overview? I'm not interested in a deep dive, just a reasonable surface-level understanding.

![](https://news.ycombinator.com/s.gif)

For modern transformer/LLM stuff, I really like Speech and Language Processing 3e by Jurafsky and Martin, available online (but not in print): [https://web.stanford.edu/~jurafsky/slp3/](https://web.stanford.edu/~jurafsky/slp3/)

Conceptual, mathy, and very readable.

![](https://news.ycombinator.com/s.gif)

Simon Prince's book is the best starting point, by a long way imo. Sebastian Raschka's books are great practical books for LLMs. Dive into Deep Learning is good too. Nathan Lambert's new book is good too.

![](https://news.ycombinator.com/s.gif)

*The Great Silence* The Science and Philosophy of Fermi's Paradox by astrophysicist Milan M. Ćirković

![](https://news.ycombinator.com/s.gif)

Just ask an LLM! AI has solved AI you don’t need to learn it anymore!

![](https://news.ycombinator.com/s.gif)

The deep learning book by Goodfellow et al.

Reinforcement learning: an introduction by Sutton and Barto

Start from the deep learning book and move to the RL book afterwards.

![](https://news.ycombinator.com/s.gif)

ISLR is a great resource to get started. If you understand the concepts of a typical ML modelling exercise well then you are well set for a starting ML Engineer or Data scientist role.

If you want to understand the intuition behind L1 and L2 regularization then stepping up to ESLR is also a good option.

Good luck, I find Opus 5.5 quite adept in data science these days.

![](https://news.ycombinator.com/s.gif)

First, what do you mean by AI? Do you mean deep learning? Do you mean specifically LLMs?

![](https://news.ycombinator.com/s.gif)

Another question, is there any use for learning this? Seeing I'll never get access to the kind of hardware necessary for doing anything meaningful (and don't compare LoRa to this), it would be a "nice to know"...

![](https://news.ycombinator.com/s.gif)

„Hands-On Machine Learning with Scikit-Learn and PyTorch“ is fan-tastic

![](https://news.ycombinator.com/s.gif)

\- AI engineering

\- illustrated guide for agents

![](https://news.ycombinator.com/s.gif)

it really depends what you want to learn. AI is a huge field with decades of foundation behind it.

for the current era, since you mentioned papers and you’re comfortable with some math, i’d start with the original Attention Is All You Need paper that introduced transformers, the architecture behind modern AI: [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)

its fairly approachable as far as machine learning papers go. only 10 pages sans references and appendix. at a macro level this architecture is essentially unchanged since its publication in 2017–even the encoder is making a comeback in some cases.

the Introduction and Background covers motivations such as why its favored over predecessors like recurrent neural networks. if you can understand figures 1 and 2, as well as equations 1 and 2, you’d be well informed on the architecture side of things to go deeper. there are also numerous (pre-slop) articles on interpreting and understanding this paper if you want additional guidance.

![](https://news.ycombinator.com/s.gif)

What aspect of AI are you interested in? It's a big field!

![](https://news.ycombinator.com/s.gif)

I have to be honest . . . I have no clue. I made the question semi-vague because I just want to get started in the field and to better understand all of the models we see these days. I also thought that, since it is relatively new, it is a small enough subject that could be reasonably learned by one person given enough time, but that misconception might be due to ignorance.

![](https://news.ycombinator.com/s.gif)

You might need to decide what level of abstraction you're interested in:

1) Treating models as black-boxes and focus on the engineering around deploying them and augmenting them (e.g. agent harnesses, calling models via API etc) 2) Understanding how the model code works (PyTorch, Jax etc) 3) Understanding the maths behind them (Multivariable calculus, Linear Algebra, Optimisation etc)

Which one is it? I think the key question is: what's your goal? What are you aiming to get to? Can you write it out in as simple words and as practical terms as possible?

![](https://news.ycombinator.com/s.gif)

In terms of mathematics, I think I already have a decent understanding of the math that's currently necessary to understand a large portion of the field, so I guess my goal would be to move on to the next layer: understanding how that mathematics is actually implemented, aka option 2

![](https://news.ycombinator.com/s.gif)

There's lots of great advice in the comments but just to add a few, and assuming you're interested in learning about LLMs:

Videos: Let's build GPT from scratch, in code, spelled out \[0\]

Books/Course: Sebastian Raschka, Build a Large Language Model from Scratch \[1\]

Code: PyTorch tutorials \[2\] Karpathy MinGPT \[3\]

\[0\] [https://www.youtube.com/watch?v=kCc8FmEb1nY](https://www.youtube.com/watch?v=kCc8FmEb1nY)

\[1\] [https://sebastianraschka.com/llms-from-scratch/](https://sebastianraschka.com/llms-from-scratch/)

\[2\] [https://docs.pytorch.org/tutorials/](https://docs.pytorch.org/tutorials/)

\[3\] [https://github.com/karpathy/mingpt](https://github.com/karpathy/mingpt)

These should help giving you some foundation on the Maths is translated into code for LLMs. There's so much more obviously, but this would be a minimal starting list.

IMO the best way to learn is to just start from anywhere that piques your curiosity and ask questions to an LLM about anything you don't understand.

I assumed you're mainly interested in LLMs. For a broader overview of the field of ML/DL I'd recommend different resources

![](https://news.ycombinator.com/s.gif)

The only new thing is the stuff built on top of agents.

The field of ml/ai is decades old

Even the original transformer paper is almost ten years old now

![](https://news.ycombinator.com/s.gif)

New? The field of AI has been around for at least 70 years\[1\]. :-)

And it's an absolutely huge field. You've got your neural networks, which come in about 500 different flavors, and you've got your symbolic AI, and you've got your evolutionary computation - metaheuristics, genetic algorithms, genetic programming, and so on, and then you've got your traditional machine learning (SVM's, Linear/Logistic Regression, clustering algorithms, and suchlike) and you've got your reinforcement learning, and then you've got your neuro-symbolic AI, and your cognitive architectures (SOAR, ACT-R, Clarion, OpenCog, etc) and then there's your neuromorphic AI, and multi-agent systems, and NLP, and OCR, and computer vision, and robotics, and connections to fields like optimal control, etc., etc..

But if all you want is the currently trendy stuff, then just focus on LLM's. But even then, you've got stuff about the models themselves, and then there's "prompt engineering", "context engineering", "loop engineering", "harness engineering", agents, agent evals, tool calling, RAG, and so on.

A good place to start though, might be Russell & Norvig for an overview of the broader field of AI, and then use a lot of Karpathy's resources (videos, and Github repos) to learn about LLM's. That "Build a Large Language Model (From Scratch)" book by Sebastian Raschka is also pretty good.

\[1\]: [https://en.wikipedia.org/wiki/Dartmouth_workshop](https://en.wikipedia.org/wiki/Dartmouth_workshop)

![](https://news.ycombinator.com/s.gif)

Reinforcement Learning from Human Feeback from Nathan Lambert

![](https://news.ycombinator.com/s.gif)

What do people think of the Little Book of Deep Learning?

![](https://news.ycombinator.com/s.gif)

Why not just chat with an AI to learn about AI? It will happily sit there and explain things to you as you go and you can ask questions to clarify any specific item you don't get, have it fill you in on any background material you were missing, etc.

I say this as someone with a library in their house and several more bookshelves outside it.

![](https://news.ycombinator.com/s.gif)

Neural networks from Scratch in Python

[https://nnfs.io/](https://nnfs.io/)

Good technical nitty gritty. Hands on with python. Good youtube channel. Not affiliated with author/book

![](https://news.ycombinator.com/s.gif)

You start from top-down;

Modern AI is majorly Statistics/Probability plus Neural Networks.

1) *Artificial Intelligence A Modern Approach* by Russell and Norvig - Gives an overall comprehensive picture of the entire field. The book is huge so at first read only the relevant ML/Deep Learning/Robotics chapters.

2) *AI Engineering: Building Applications with Foundation Models* by Chip Huyen - A practical holistic approach to understanding/using AI models.

3) *Designing Machine Learning Systems: An Iterative Process for Production-Ready Applications* by Chip Huyen - A practical holistic approach to understanding traditional end-to-end ML/Deep Learning models.

4) *Essential Math for AI: Next-Level Mathematics for Efficient and Successful AI Systems* by Hala Nelson - A gentle introduction to all the necessary mathematics.

5) *An Introduction to Statistical Learning: With Applications in Python/R* by Gareth James et al. - Fundamental statistics used in AI/ML.

6) *Neural Networks for Applied Sciences and Engineering: From Fundamentals to Complex Pattern Recognition* by Sandhya Samarasinghe - An older book but with crystal clear explanations.

7) *Deep Learning* by Goodfellow et al. - The main book for deep learning.

The above are the main texts which will give you both the externals and internals of AI. You can add more NLP/LLM specific and hands-on/tools based books for practical programming as needed.

![](https://news.ycombinator.com/s.gif)

You can learn AI by using AI. A book can't adapt to your math skills, whereas an AI can adjust to wherever you're starting from.

![](https://news.ycombinator.com/s.gif)

This ignores that the question was explicitly "technical books" but also. Trying to have the AI lead on topics like this is poor reasoning. You want a human that is an expert to map the field, point of where to go, where not to, and then have the AI work within those bounds. Essentially the more complicated the topic the easier it is for the AI to drive you to the morgue instead of the hospital. You need bounds to help the AI know where to go. AI's are great librarians, not so much at writing all the books. Nor should you want them to.

![](https://news.ycombinator.com/s.gif)

disagree...Try Gemini notebooks and as well as its interactive output. So much easier to learn Math.

![](https://news.ycombinator.com/s.gif)

I'm curious which fields or topics in math you've learned using AI. Was it a single small topic, or was it a large foundational body of knowledge?

My experience has been that AI is pretty bad at creating a good path through a subject. It'll put trivial detail next to critically important concepts. It has poor taste in what to emphasize.

But it's a fantastic accompaniment to a good textbook, when there's something you want more explanation for.

![](https://news.ycombinator.com/s.gif)

I told Gemini Neon my math level and asked it to quiz me so it could figure out exactly where I stand. After that, I asked it to ease me through calculus and algebra so I could understand the concepts behind AI development.

![](https://news.ycombinator.com/s.gif)

Crickets...

I guess the Bitter Lesson here is that any technique that we have now to make AI do what we want will be obsoleted by the next generation of models.

The process of publishing a decent book is too long to have the book available to the public during a long enough timeframe to be helpful.

Meta-advice about AI, i.e.: advice that transcends model generations, does not exist yet, or is too scarce to fill a book. I would love to read such a book though.

![](https://news.ycombinator.com/s.gif)

I disagree.

So far everything is trained with (variants of) SGD, evaluation protocols etc. are basically timeless, etc. The basics/fundamentals have \*not\* changed.

A lot of components of even the latest model generations are already in books, some of them mentioned by others in this discussion.

And even knowing things about an "obselete" generation of models might help you understand newer stuff ...

Books often do a better job than papers in terms of explaining and contextualizing -- so keep reading good books, it's usually very good ROI.

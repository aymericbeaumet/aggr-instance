---
title: Some final thoughts for the students in my grad PL class
link: https://decomposition.al/blog/2026/12/15/some-final-thoughts-for-the-students-in-my-grad-pl-class/
source: lobste-rs
published: 2026-12-16T16:05:15Z
updated: 2026-12-16T16:05:15Z
first_seen: 2026-12-17T00:52:37.931924375Z
authors:
- decomposition.al via eatonphil
labels:
- plt
- teaching
summary: Comments
content: extracted
html: 2026-12-16-some-final-thoughts-for-the-students-in-my-grad-pl-class.html
remote_preview:
  url: https://users.soe.ucsc.edu/~lkuper/lindsey_kuper.jpg
  alt: Lindsey Kuper
---

*I posted this message for my [CSE210A](https://decomposition.al/CSE210A-2026-09/) (graduate programming languages) class on Zulip right after submitting final grades a couple hours ago. Here it is, with a few links and footnotes added.*

Hi all!

I’ve had a great time teaching CSE210A this quarter, and I want to thank you all for being part of the fun. A special shout out to everyone for whom this was their first graduate-level course, or first quarter here at UCSC, or first time studying in the US, or all of those things.

This quarter was also a first for me. The courses I’ve taught previously here at UCSC have been undergrad PL, undergrad distributed systems, and graduate distributed systems, as well as a few one-off courses here and there – but never grad PL before! So it was really a joy to get to teach it for the first time. It was a lot of work coming up with everything from scratch, but fortunately, I was lucky to have an amazing TA, [Jonathan Castello](https://jonathan.com/about/), who wrote all of assignment P1, gave feedback on my drafts of all of the other assignments and exams, built the autograding system, did most of the by-hand grading as well, and helped lots of folks in various ways throughout the quarter. (Oh, and wrote a lot of haiku.) Three cheers for Jonathan!

My goal this quarter was to expose you to a *PL mindset*. We’ve spent most of the quarter talking abut *what programs mean* in a formal sense. Especially interesting to us have been *programs that operate on programs*. Those include the usual suspects, like interpreters, type checkers, compilers, program analyzers, debuggers, emulators, and so on – but once you’ve been exposed to a PL mindset, programs that operate on programs will begin to be revealed to you everywhere you look, and many computing problems will begin to take the shape of language design problems. You will, I hope, begin to regard yourself as a language designer, and regard everyday computing tasks as language design tasks. As such, you’ll be empowered to avoid common pitfalls and make more intentional choices, and you’ll appreciate others’ thoughtful designs all the more and be able to get the most out of them.

Returning, now, to the [Mike Hicks blog post](http://www.pl-enthusiast.net/2015/05/27/what-is-pl-research-and-how-is-it-useful/) that you read at the beginning of the quarter about what PL research is:

> To me, a PL researcher is someone who views the programming language as having a central place in solving computing problems. From this vantage point, PL researchers tend to focus on developing *general abstractions,* or *building blocks,* for solving problems, or classes of problems. PL research also considers software *behavior* in a *rigorous and general way*, e.g., to prove that (classes of) programs enjoy properties we want, and/or eschew properties we don’t. This approach has proven to be very valuable for solving a wide ranging set of problems.

To that I would now add another even more fundamental idea, which is the idea that *software behavior can be understood*. Software artifacts are tremendously complex, but with the right mathematical techniques and abstractions, we can understand them in a rigorous way. We can be [naturalists](https://en.wikipedia.org/wiki/Natural_history) of software behavior: observing real software artifacts in the field, scribbling in our notebooks, and building our own understandable models (like the small languages we studied in TAPL) as a way to get at the essence of those artifacts’ behavior. As Shriram Krishamurthi points out[^1], though: unlike the folks who study biological organisms that are found in nature, at the end of the day we are studying synthetic artifacts, which is especially exciting because it means that the insights we glean have some chance of being fed back into practice to make things better.

This quarter, we’ve seen much of what makes software behavior hard to understand, like state, polymorphism, and *names* (notice how that last one connects to both polymorphism and state). That’s not the whole story, because we can’t get to everything in ten weeks (for example, consider concurrency!), but we didn’t hesitate to dive into many of the hard parts. These ideas are challenging, and it might take you many years to absorb them fully. It’s certainly taken *me* a long time, and I too learned a few new things just in the last ten weeks. So, you should view this as the beginning, not the end.

Now, why should we care about any of this when LLMs can apparently generate good-enough software? Why study PL at all?

Well, on one level, when folks realize that they don’t want to live in a world where natural language is the only interface to computation, we PL people will still be here, and we can help them create good abstractions, and who knows, maybe that’s actually a golden opportunity to shed some of the bad PL baggage of the last fifty years. And if we *do* want machines generating code for us, then *specification*, which has always been hard, is going to be more important than ever, which means that understanding type systems is more important than ever. As Conor McBride put it at least a decade ago, well before LLMs came on the scene: “I’m bored of error-policing being the point of types. To me types are for program inference.”[^2] So of course there are still practical reasons to study PL.

But more importantly than any of that: I believe that studying PL is a meaningful act of resistance against a tech oligarchy who would much rather you *not* be able to understand software behavior. They would prefer to rent out that ability to you on a monthly subscription plan. That’s not the future I want for you, and I’m here to fight against it.

As my friend Chris Martens [points out](https://hci.social/@chrisamaphone/116771277724173564) to their students: “it’s both possible and useful to have implementation-independent definitions of programs. you don’t need subscription access to expensive GPUs; you don’t even need silicon and transistors! as long as you can write and think, you can compute, and no one can ever take that away from you.” And to that I would [add](https://recurse.social/@lindsey/116772294847432038) more generally: bosses may fire you, landlords may evict you, governments may take away your rights; but once you have an education, no one can ever take that away from you.

I also have another answer to the question of “Why even study PL at all?” that is much more personal. I love the ideas, but more importantly, I love the *people*. I study PL because I love being around people who study PL. That’s always primarily [what it’s been about](https://lindseykuper.livejournal.com/397458.html) for me. People and relationships are more important than all the rest of it. The best advice I can give you is to use your time in school to cultivate healthy, trusting, and intellectually stimulating relationships with others. That’s more important than anything else you’ll do here at UCSC.

Speaking of which: if you haven’t already, please dispense with titles and just call me Lindsey. Titles might be one way to show respect, but it is even more respectful to call people by the name they tell you they want to be called, and I promise to do the same for you when you tell me what *you* want to be called. ❤️

[^1]: In his POPL 2013 keynote talk ([scroll down to “Supplementary Material” – the relevant part is starting at about 37:55 in the video and lasts for 5 minutes or so](https://dl.acm.org/doi/10.1145/2429069.2429097)), Shriram suggests that PL people should try to look at software artifacts, like languages, libraries, and frameworks that exist in the world, as “found objects in nature”, and try to understand what is essential about them and what is inessential. And then – because these artifacts are *not* actually found objects, but are actually synthetic ones – there’s a possibility of a feedback loop where we could influence future designs. My student [Patrick Redmond](https://curious.software/plr/) liked Shriram’s perspective and used it to frame [his OOPSLA talk on Core ECS](https://www.youtube.com/watch?v=z2vqiVtmsuY) last fall. On a personal note, I was there for Shriram’s POPL talk in 2013, and it made quite an impression on me. The POPL community at the time was dominated by folks who had a very different point of view, or at least that’s how it seemed to me as a grad student.

[^2]: This was something that Conor wrote on Twitter quite a long time ago. I’m not sure if there’s any primary source to link to anymore, but I still [think about it all the time](https://recurse.social/@lindsey/117413194377341264).

---
title: Owning the story and outsourcing visuals to AI
link: https://martinfowler.com/articles/never-send-slides/owning-the-story.html
source: martinfowler-com
published: 2026-12-17T14:36:00Z
updated: 2026-12-17T14:36:00Z
first_seen: 2026-12-17T19:15:14.371200452Z
authors:
- Martin Fowler
content: extracted
html: 2026-12-17-owning-the-story-and-outsourcing-visuals-to-ai.html
remote_preview:
  url: https://martinfowler.com/articles/never-send-slides/index/card.png
---

At a recent event, I noticed many speakers using AI-generated slides. How do I know? Well, many speakers admitted to using AI for their slides. Some apologised for unverified content or slides that were irrelevant to their talk. Many slides had the wordy “death by PowerPoint” design aesthetic — a common feature of indiscriminate AI use.

Now, I don’t enjoy using AI to create slides. Handcrafting slides is slow, and it helps me engage with my narrative in a tactile way. As I build slides, I question and sharpen my narrative. By the time I finish building the slides, I feel confident about what I plan to present. Generating slides using AI deprives me of this [cognitive struggle](https://www.asyncagile.org/blog/dont-delegate-the-cognitive-struggle). If you prefer to engage with your narrative the way I do, I suggest handcrafting your slides.

That said, if you want to delegate slide or video creation to AI, here’s an effective way to go about it.

## Own the narrative

In the book [“Presentation Patterns”](https://www.oreilly.com/library/view/presentation-patterns-techniques/9780132963381/), Ford, McCollough and Schutta describe the [Fourthought pattern](https://presentationpatterns.com/glossary/#fourthought), which is similar to my idea of [nailing the narrative](https://martinfowler.com/articles/never-send-slides/nail-your-narrative.html). The authors describe four creative stages that go into the creation of their slide decks:

- Capturing unstructured ideas;
- Organising the ideas in a sequence;
- Dropping non-essential ideas, so the story stays sharp;
- and as a final step, turning the outline into a slide deck.

Ford et al. recommend avoiding slideware as long as possible. To make the point, they describe Neal’s 2010 RailsConf keynote, where he worked with mind maps and outlines for months and built the slides 24 hours before the talk.

> Constructing the presentation itself was easy: All the hard parts had been resolved during the extensive design phase. He ended up with 108 slides for the 45-minute talk that fit together nicely and delivered the message he wanted.
>
> -- Ford, McCollough and Schutta

Nailing the narrative is the hardest part of presentation design. Once you nail the narrative, you should be able to tell your story without the slides. You can then use slides as the [complementary visual channel](https://martinfowler.com/articles/never-send-slides/slide-principles.html#UseSlidesAsAComplementaryVisualChannel) for your presentation and [couple them tightly to your speech](https://martinfowler.com/articles/never-send-slides/slide-principles.html#CoupleSlidesTightlyWithTheSpeaker).

But AI can’t get into your head and figure out what you want to say. So, how do you get a probabilistic system to design for you? This is where a narration script can come in handy.

## Write your speech

Once you feel comfortable with your narrative, write it down as a speech. Write what you would say if you were to talk about the topic, without slides. The [narrative-based writing technique](https://martinfowler.com/articles/never-send-slides/nail-your-narrative.html#Narrative-basedWriting) is an excellent precursor to this step.

A well-written speech has many benefits. It can help you time your presentation. Assuming a standard speaking rate, a 1,500-word speech will take 10 minutes to present. Take Murphy’s law into account, double that time, and budget 20 minutes for the presentation. More words, more time.

Reading and rehearsing your speech also helps you test the coherence of your idea. If your idea makes sense without slides, powerful visuals will likely enhance your presentation.

And finally, a written speech provides a tight specification for AI to produce your slides. I’ll illustrate this point with an example.

## The script scopes AI’s deliverable

Here’s a video presentation about the perils of brainstorming.

[The case against brainstorming](https://www.youtube.com/watch?v=Ynzgiu5OuO0)

I extracted the speech component of this video by downloading the subtitles. Here is the Google Doc with the full script.

I then provided the subtitles to Claude and instructed it to generate a deck that lets me control the pace of knowledge delivery. I also asked Claude to include clear presenter notes. Below this paragraph, you’ll see AI’s clean room implementation. I gave it zero visual references. It uses PowerPoint’s builds and transitions, so you’ll have to download the file to see how it plays.

Pay attention to a few characteristics of the output. You’ll notice that, unlike the typical, wordy slides that the “build me a deck based on this document” prompt generates, these slides are [minimalist](https://martinfowler.com/articles/never-send-slides/slide-principles.html#PractiseMinimalismByDefault). There are 66 slides and 155 builds and transitions — atypical for the standard presentation deck. Claude has also left a few placeholders, so I can add images to specific slides. It’s a solid starting point to fine-tune the slide pack.

You can go a step further by providing AI with your media assets. When I paired my script with a pack of images, Claude created the slides below. This is a way to exert another level of creative control over AI. The deck below has 61 slides and 107 builds and transitions.

You’ll also notice that both slide decks follow the Thoughtworks brand guidelines because I set that design constraint at the start. Yet another design constraint for AI. If you want to try out this approach to building slides, [here’s a skill you can use](https://drive.google.com/file/d/1upOz8fV9SPbwrB2JwHbUM1Tij6GWjOcG/view?usp=drive_link) in Claude Code. Give it your script, provide your style guide, and it’ll output a Keynote or PowerPoint presentation you can improve by hand.

## Voiceovers provide a spine for AI videos

Like a script constrains AI-generated slides, a voiceover or a piece-to-camera, with its corresponding subtitle file, can constrain AI-generated motion graphics. Let’s continue with the above example. Here’s the clean room video Claude created when I gave it my voiceover recording and the subtitles.

The output improved further when I constrained Claude with the visual assets I shortlisted and asked it to adhere to the Thoughtworks brand. My diagrams. My visual concepts. AI just helped me animate them all.

Generating motion graphics-powered videos can take hours, so I welcome the ability to create these videos using AI. [Here’s a skill I’ve created](https://drive.google.com/file/d/1eHhYIXnthafz42ynpPDLU9zHbZ2-7AWX/view?usp=drive_link) for you to use for such projects. Provide it with your talking head or voiceover, and if possible, give it a subtitle file. It’ll ask you for a style guide and produce videos using either the [Hyperframes](https://hyperframes.heygen.com/) or [Remotion](https://www.remotion.dev/) framework. The beauty of these frameworks is that they generate videos programmatically using web technologies like HTML and React. You have full control over colours, shapes, and illustrations, either using their web-based editors or prompting AI to edit specific scenes in your project.

## Can’t we just one-shot it with AI?

The skills I’ve shared with you do a fair bit of work. In theory, you can make them do even more work. For example, you could give them a rough document, ask them to build the narrative and script for you and then have them go their merry way generating slides and videos for you. I don’t recommend this approach for a few reasons.

Let’s address slide-based presentations first. If you don’t care about spending time on a narrative, perhaps you don’t care much about the topic. In this case, you may be better off delegating the presentation to someone who does care. The world could do without another presenter who has better things to do than nail their narrative.

When you provide AI with a lengthy document or a messy transcript and don’t constrain the slide style, you’ll often get wordy slides like the one below. No one can resist the urge to read ahead when you put up a slide like this. Before you’ve voiced your first sentence, your audience will have stolen your narrative. As a presenter, you’d want to control the narrative, wouldn’t you?

![](<https://martinfowler.com/articles/never-send-slides/index/Ineffective slide.jpg>)

Figure 1: One-shotting slides leads to outputs like this.

With videos, you could one-shot the process, but remember AI tends to create plausible text with little meaning. If you don’t exercise creative control on the narrative, you may end up with good-looking slop. The world could also do with less slop.

Even if AI’s narrative is solid, I don’t recommend using AI avatars, AI-generated footage, or synthetic voiceovers to accompany your AI-generated motion graphics. Unless you have access to high-end models like [Seedance](https://seed.bytedance.com/en/seedance), AI audio and video sound inauthentic. If you care enough about a topic, I suggest lending it your voice or your talking head. Nothing is as authentic as a human being presenting a topic they care about.

Of course, if authenticity isn’t a concern, you can go wild with synthetic media. But remember — the effort you put into your communication signals how much you care. If you don’t lend your voice or face to a video you’re sharing, what signal are you sending to your audience?

If you’re camera-shy, you can avoid the video and stick with a simple voiceover. Your human imperfection will often trump the uncanny perfection of an AI voice. If you’re communicating to a global audience, closed captions can help others understand your accent. There are ways to retain the human touch without compromising comprehension.

Much like AI coding is most useful to skilful engineers, AI-generated slides and videos are most useful to skilful presenters. This article is a detour from the [series of articles](https://martinfowler.com/articles/never-send-slides/) that will help you build those presentation skills. Once you learn these skills, you’ll gain the confidence to steer AI in the creative direction and figure out where AI sits in your creative workflow.

To conclude, here’s what I’ll say — AI can bring your story to life with slides and animations, but it’s your story. Own that narrative, and let it drive AI.

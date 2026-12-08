---
title: Document Everything
link: https://gracefulliberty.com/articles/document-everything/
source: lobste-rs
published: 2026-12-07T13:58:27Z
updated: 2026-12-07T13:58:27Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- gracefulliberty.com by liberty
labels:
- practices
summary: Comments
content: extracted
html: 2026-12-07-document-everything.html
remote_preview:
  url: https://gracefulliberty.com/avatar.png
---

2026-12-06 · 8 min · [#computing](https://gracefulliberty.com/articles/tags/computing)

I envision a world in which the entirety of every tech stack is fully documented. A world where everything from your Web browser to your operating system kernel has detailed documentation integrated into every subsystem. Anyone can use or modify their computers as they wish because they are empowered to *understand* them.

All software should be Emacs, but good.[^1]

We are far from this dream. Documentation for most systems is shared in many different formats, stored in countless different places, and written with wildly different levels of detail.

In our current world, we put endless energy into churning out more code. Little thought is given to explaining how the systems we are building truly operate. In many cases, entire systems are *defined* by a particular collection of poorly documented source files rather than a proper, reimplementable specification.

Consider a Linux distribution. The developers might provide a general-purpose help menu and tutorial, some man-pages for command-line tools, GNU Info documents for others, inconsistent help flags for basic instructions (`-h`, `-help`, `--help`, `-H`), HTML pages that must be rendered in a browser, and yet more tucked into corners of the program or random other spots you'd never look. Maybe you need to install another package to read it.

Sometimes documentation isn't stored on the system at all. Instead, it may be on the Web. If you are lucky, it will live on the appropriate website for the software. More often, it will be spread out across a plethora of forums, blogs, mailing lists, Stack Exchange threads, and unsearchable chatrooms. There is a good chance you will give up on looking for information that does exist *somewhere*.

Even if the documentation exists, it's probably incomplete or out of date. It is rarely cohesive or accessible.

And this is just the user-facing documentation. Internally, the situation is more dreadful.

## OpenBSD Sets an Example

I've been trying to decrease the amount of LLM-generated code I rely upon. This is because I want to avoid catching a ride on the [vibe bobsled](https://dustycloud.org/blog/faulty-towers-vibe-sickness-and-the-vibe-bobsled/). Part of this has been switching to OpenBSD.

OpenBSD does not appear to have an outright ban on LLMs. They are concerned about code quality and including GPL-licensed code. However, their focus on code quality and security makes me believe they are less likely to hop on the vibe bobsled soon.

It has been a joy to use so far. It's documentation is excellent and cohesive. Not only is every command, standard-library function, and configuration file documented, it's done cohesively. If I want to figure out how something works, I run `man <thing>`. If I am not sure about what it's called, I can search with `apropos`. I don't have to think about the documentation's location.

Beyond man pages, the code itself is written simply and documented thoroughly. I can tell that the developers take understandability of the system seriously.

Finally, there's an extensive FAQ describing most of the additional things someone would want to do from a step-by-step perspective.

Linux systems have man pages, of course, but they don't tend to be maintained as thoroughly or as interconnected. The default location for documentation on OpenBSD is the man pages. The default location for documentation on Linux is wherever suits the developer.

## We Can Go Further

I want to see more documentation of full systems like OpenBSD. I want to see it all work together, link together, and act cohesively.

Getting there requires documenting the many systems that are underdocumented and then connecting them. This is a challenge considering the many competing and incompatible ways software is documented.

How might we change this?

One answer is discipline. That's what OpenBSD is built on. They have high standards and demand they be met for included code. It's known as a hostile community because of this ruthless pursuit of quality. It's also how they manage to use C for security-sensitive tasks.

But that's not sufficient. Most developers will not have that discipline for many reasons, including exhaustion, ignorance, and lack of community standards. The Linux kernel also used to have more discipline, until they gave into corporate pressure to embrace LLMs. They have now managed to merge [40k lines of vibecoded ext4 changes](https://www.phoronix.com/news/Linus-Torvalds-EXT4-AI-Big).

We need practices that extend beyond a particular operating system. We need processes that prioritizes documentation so that we never create systems grow faster than their understandability.

One of these practices is literate programming.

If the documentation is written first, prioritizing communicating with other people over machines, it is actually written. Even more, it becomes obvious what parts of the systems are and are not documented, and which are out-of-date.

That documentation can be structured and converted into different forms. For example, man pages could be written intertwined with the code that implements the described features.

This requires investment into documentation. It requires prioritizing documentation as much as code.

Systems, in all their intricacies, should be described clearly for people and computers. This means having both user-friendly and developer-friendly descriptions of software, even as the gap between the two decreases.

This requires more work up front. Documenting code can feel like you are doubling the work to complete any task. But the work pays off in the long-term. If you are forced to explain software to other people, other people understand the software more completely. This means more in-depth bug reports, higher-quality contributed code, and quicker onboarding of more developers to lighten the load.

## Prioritize Cohesion

We can do these things without literate programming, OpenBSD shows. The important part is documenting the software and ensuring that it remains up-to-date, which requires having a process that values documentation.

What we need invariably, however, is cohesiveness. After documentation is written, it needs to be connected to the rest of the system. Users must be able to access the documentation for a system component at the press of a button. This interface needs to be uniform throughout the system.

Emacs is a good example of this, as an operating system on it own. A keybinding (C-h) can be used to find documentation for any part of the system, including any variable, function, or mode. This documentation describes how to use each component, or points to another place that does.

Unfortunately, that's limited to Emacs. I haven't seen a full operating system provide that level of interconnected documentation.

## Small Steps to Better Documentation

For now, there are small steps we can take to make systems more understandable. These are incremental, and we should seek more radical changes, but these are a good start.

### Embrace Man

First, we should embrace man pages for command-line documentation. If you're making anything that has a CLI, it should have a man pages.

Man pages already exist and have the appropriate tooling, they just need some love.

It would also be helpful to have interfaces that transform references to other man pages into links. That would make them more accessible to people who may otherwise find it tedious. I'm aware this already exists, but is implemented irregularly.

### Embrace the Web

Next, we should embrace the Web for graphical documentation. The Web may be a complicated mess, but it's a standard way of distributing documents. It's already used for some popular programming languages (like Rust and Zig), where documentation for code is written in Markdown. Man pages are also regularly converted into websites. Some desktop environments store their documentation as HTML too.

The Web may not be ideal, but we should accept what exists and lean into it rather than trying to adopt wholly new standards and forcing adoption.

The trick is to distribute this HTML documentation with software and make it accessible from within programs. I should be able to go from confusion to understanding with a click of a button without having to search the Web for an answer.

For maximum accessibility, these documents should use widely distributed standards, attach appropriate metadata, and degrade gracefully. They should be usable in any browser, including text-based ones. They also need to be screenreader accessible.

Ideally the Web version is generated from simpler files, allowing more complete system integration and transition over time.

## Conclusion

Documentation is essential for people to understand how the software they use works. Right now, it's incomplete and spread out across entire systems in many different formats.

Instead, every piece of documentation should be pre-generated and available at a click of a button to any user who wants to learn how to do something. This documentation should make liberal use of images and diagrams, and link to other parts of the documentation to explain dependent concepts. The source for all of these should be available and understandable for everyone.

OpenBSD's example shows us documentation can be better, with man pages describing how to use every aspect of the system. Emacs shows us how documentation can be accessible and interactive. Literate programming expands the possibilities even further.

These are the first steps towards cohesive [understandable software](https://gracefulliberty.com/articles/understandable-software/).

[^1]: I love Emacs and use it daily. It has some flaws.

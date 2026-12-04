---
title: Would you reconsider your Tufte CSS sidenotes?
link: https://kyo.iroiro.party/en/posts/why-not-tufte-css/
source: lobste-rs
published: 2026-11-29T16:39:03Z
updated: 2026-11-29T16:39:03Z
first_seen: 2026-12-04T18:55:51.321637215Z
authors:
- kyo.iroiro.party by kana
labels:
- a11y
- css
- design
- web
summary: Comments
content: extracted
html: 2026-11-29-would-you-reconsider-your-tufte-css-sidenotes.html
remote_preview:
  url: https://kyo.iroiro.party/favicon_128.png
---

Call me addicted or whatever. ⊕ Sorry for the troll. Please read on. 🥲 But I find buttons … really tempting. Part of it might come from a bit of a fear of missing out, as [this comment on Lobsters](https://lobste.rs/s/rwdufq/anti_patterns_software_blogging#c_nxebu9:~:text=because%20readers%20can%E2%80%99t%20tell%20up%20front%20whether%20a%20footnote%20is%20worth%20the%20effort%20or%20not) argues (emphasis mine):

> Footnotes are always a mandatory disruption to the flow of reading, because **readers can’t tell up front whether a footnote is worth the effort or not**. Like when reading on paper, **a footnote should always be in view and never require interaction**, so it can be read with just a glance. …

So, when I think clicking on a button might reveal more content, I click on it.

…

…

…

Now, please tell me, did you notice that [“⊕” checkbox label](https://kyo.iroiro.party/en/posts/why-not-tufte-css/#troll-label:~:text=Call%20me%20addicted%20or%20anything%2E%20%E2%8A%95)? If so, did you click on it at first sight? Well, at least for me, I would: I can’t tell whether a footnote is worth the effort or not, so I just un-collapse it to see what it is. Sometimes, I unfortunately catch a glimpse of the very suspicious-looking symbol even before I start reading the paragraph, and have to hold back my thirst for click-click-clicks.

> Also, the “⊕” symbol might be quite confusing. I mean, I wouldn’t expect an [XOR or direct sum symbol](https://en.wikipedia.org/wiki/Circled_plus) there, but I also wouldn’t think of it as a hint for collapsed content: for me, it’s typically used for collapsible lists, generally located over the left margin and definitely never inlined.

And… sometimes it’s even worse, as nice people may considerately make the symbol even larger so that it can be more mobile-friendly. ⋅⋅⋅ I actually planned to make this button do nothing. But that would be too much of a troll. 🥲 And, oh dear, how can I ever resist clicking on this juicy, squishy button?

> And this is when I usually reach for Reader Mode, which, as discussed above, doesn’t really work with inline sidenotes.

Anyway, this clicking, whether tempting or not, is quite against the philosophy of Tufte CSS in my opinion:

- Tufte CSS styles links with only underlines and no special colors, because:

  > Blue text, while also a widely recognizable clickable-text indicator, is crass and distracting.

- It favors sidenotes over footnotes, because:

  > Sidenotes are like footnotes, except they don’t force the reader to jump their eye to the bottom of the page, but instead display off to the side in the margin.

Collapsed sidenotes, likewise, don’t force the reader to move their eyes. Instead, now they require the reader to move their fingers. And with certain styling, they can be as distracting as blue links.

Tufte CSS also explains the collapsible design:

> The goal is to present related but not necessary information such as asides or citations *as close as possible* to the text that references them. At the same time, this secondary information should stay out of the way of the eye, not interfering with the progression of ideas in the main text.

But when sidenotes are collapsed, they are nowhere to be seen and can’t be “as close as possible”; when they are expanded, they do interrupt the text flow.

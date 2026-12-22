---
title: 'Genie Session Recap: Using Google’s Antigravity to Search for Beauty'
link: https://newsletter.kentbeck.com/p/genie-session-recap-using-googles
source: tidyfirst-substack-com
published: 2026-12-22T02:47:32Z
updated: 2026-12-22T02:47:32Z
first_seen: 2026-12-22T03:49:10.579589758Z
authors:
- Kent Beck
summary: About a month ago, I finished a full day of augmented development and realized I felt drained.
content: extracted
html: 2026-12-22-genie-session-recap-using-google-s-antigravity-to-search.html
remote_preview:
  url: https://substackcdn.com/image/fetch/$s_!iTq7!,w_1200,h_600,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-video.s3.amazonaws.com%2Fvideo_upload%2Fpost%2F230334366%2F809eb37f-1231-4e66-9753-82dfccd94d09%2Ftranscoded-00001.png
extra:
  audio_type: audio/mpeg
  audio_url: https://api.substack.com/feed/podcast/230334366/d3a28642ba5db52cc7808baf97c6d17e.mp3
  duration_seconds: 3950
---

About a month ago, I finished a full day of augmented development and realized I felt drained. Numb.

Much of what used to nourish me when I was programming with my meat fingers was gone. Yes, sometimes the genie is pure magic. Other times you spend hours arguing with it—*“Do the thing.” “I did the thing.” “No, you didn’t.”* —over something you could have written by hand in five minutes. Meanwhile, responses take just long enough to shatter your flow, tempting you into multitasking, which is a disaster for both energy and getting anything done.

More and more, we’re being asked to give up our human needs so the genie can get its needs met.

**What would our tools look like if the genie adapted to human needs, instead of the other way around?**

In today’s live Genie Session, nearly 300 of us gathered to explore today’s human need: Experiencing beauty

For this session, I picked a need as far away from an easy ROI pitch as possible: **our need to experience beauty in code.**

Using **Google Antigravity** (who generously sponsored the newsletter for the entire month of December—thank you for keeping me in rent, cheese, and holiday cookies, even while I suggest ideas that might force a rethink of what an IDE looks like!), we poked at my sixth iteration of a **Rust B+ tree**, originally one-shotted with Gemini Neon and tuned to beat the Rust standard library’s `BTreeMap`.

A B+ tree is my favorite benchmark because the external API is tiny (`get`, `put`, `delete`, range `iterate`), while the internals are full of sharp invariants and cache-line-packed raw memory. Since the fastest way to prototype a future environment is to get the current genie to simulate it, we used the genie to hunt for both beauty and ugliness:

- **Where the design sings:** Quarantining all `unsafe` raw-pointer math into a single `node` module while forbidding it everywhere else; packing leaf and interior nodes to fit cache lines with nothing left to remove; fast-path leaf insertions that avoid tracking parent splits the 19 out of 20 times a leaf isn’t full; and a 5-word, register-sized `RawCursor` wrapped by thin permission types (`LeafCursor`, `LeafCursorMut`, `OwnedLeafCursor`) so five subtle boundary cases only have to be right in one place.

- **Making the universe slightly less ugly:** Rather than having the genie lecture us on aesthetics, we asked: *“What’s the ugliest code left in this codebase?”* It pointed straight at some nested inline drop-guard soup in `drop_nodes` and `clone_tree` —code we could all agree looked like crap. We asked for a cleaner structure, replaced the nesting with two small top-level primitives that let Rust’s reverse drop order handle the sequencing, and committed and pushed a slightly more beautiful codebase.

[![](https://substackcdn.com/image/fetch/$s_!0PEd!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e5814d0-8c8d-436d-b55c-48b4a467bc64_1200x1200.png "")](https://substackcdn.com/image/fetch/$s_!0PEd!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e5814d0-8c8d-436d-b55c-48b4a467bc64_1200x1200.png)

Google Antigravity is made for how you actually ship software now. Built with Google’s frontier Gemini models, it lets you direct autonomous agents to plan changes, write code, run terminal commands, and verify their work in a real browser. Review inspectable plans and diffs as you go, from weekend prototypes to production codebases. Get started today. *Rate Limits and Terms apply.*

[Try Google Antigravity](https://antigravity.google/)

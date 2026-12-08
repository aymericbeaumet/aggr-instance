---
title: 'Human Need: Flow'
link: https://newsletter.kentbeck.com/p/human-need-flow
source: tidyfirst-substack-com
published: 2026-12-08T14:02:14Z
updated: 2026-12-08T14:02:14Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- Kent Beck
summary: 'Attention comes in quanta:'
content: extracted
html: 2026-12-08-human-need-flow.html
remote_preview:
  url: https://substack-post-media.s3.amazonaws.com/public/images/d73d5be9-1255-45e5-92ed-dd8ff394675d_2166x1284.png
---

Attention comes in quanta:

- 0.1 seconds of delay is instantaneous

- 1 second makes it easy to stay on task

- 10 seconds makes it easy to lose your train of thought

- 1 minute & you’re doom scrolling

What would the genie look like if it respected precious human attention?

The trend is definitely the other way. What is the Dark Factory but coding that only requires human attention if things go wrong? We’re currently trying to get the genie to do more work even at the expense of longer turns.

And yet, and yet… I see folks complaining about the loss of the flow that came with coding with meat fingers. Or the glorious shared flow of pair programming with someone you trust.

My first response was, “Too bad, so sad. Flow is just gone. That’s the price you pay.” I even wrote a piece in praise of [the return of multi-tasking](https://newsletter.kentbeck.com/p/return-of-multi-tasking). Maybe “praise” is too strong a word, more like “rationalization”.

Flow is both satisfying & productive. I’m not prepared to give it up without seeing what it would be like to preserve it.

This section comes with all the usual caveats. I’m NOT NOT NOT saying “make number go up”. I’m saying that if we successfully cherish human attention through the genie we will naturally see the following numbers improve AS A CONSEQUENCE.

- Turn length. Turns lengths (prompt→work→wait for human) will go down. How far down? Interesting question. Given the quanta above 1 minute is better than 10. 10 seconds is better than 1 minute. 1 second is better than 10 seconds.

- Waiting for human. The system will spend more time waiting for human decisions. (This doesn’t need to be wasted time—there’s interesting work to be done on the equivalent of speculative execution for the genie.)

- Variance. Don’t tell me about average turn length! Not without telling me about the distribution of turn lengths, anyway. Fewer “dang this is taking a long time” turns is better for human attention. (Maybe the genie needs to back up & start over with smaller steps?)

- Question quality. We aren’t allowed to make turn length shorter by asking dumber questions. “Should I type an ‘a’ now? Should I type a ‘f’ now?” Nope. There’s probably some analog of the classic “what percentage of my time do I spend doing satisfying work?”, but for the genie. “What percentage of questions the genie asked am I satisfied that it asked?”

Again, Goodhart & all that. But we should be tracking the baseline of all these numbers, make progress on preserving attention, & seeing how the numbers change as a result.

First, awareness. When have you been in flow recently (programming or otherwise)? What context & prerequisites were required for that to happen? What an you generalize?

Data is another form of awareness. Collect stats on your use of the genie. Start with the ones above and then refine.

Second, experiment. The easiest way is to tell the genie things like, “Never take a turn longer than X. If you exceed X, stop, discard any partial work, and ask me for help.”

More thorough experiments would be to build your own genie, build in those metrics, and see what you can optimize. (Remember Goodhart—trying to make fundamental progress that will be reflected in the data.)

I have a [whole post](https://newsletter.kentbeck.com/p/separate-idea-generation-from-evaluation) on the topic (just made it public). Here’s the basic idea: suppose you accept the challenge above. You think “what would a genie look like that cherishes human attention?” I’m suggesting that if your next thoughts are “well *that* won’t work”, you’re losing value. Let the ideas form fully and *then* evaluate the hell out of them.

I fully expect responses of the form, “Well that won’t work because X.” (You Thinkies fans know what’s coming next mwahahaha.) I’m going to turn that around to, “When not X, then it will work.”

“Short turns won’t work because the genie can’t slice tasks that fine.” → “When the genie can slice tasks finer then we can have shorter turns.” This is Thinkie Can’t Because. Can’t Because turns objections into goals. Try it!

[![](https://substackcdn.com/image/fetch/$s_!0PEd!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e5814d0-8c8d-436d-b55c-48b4a467bc64_1200x1200.png "")](https://substackcdn.com/image/fetch/$s_!0PEd!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e5814d0-8c8d-436d-b55c-48b4a467bc64_1200x1200.png)

Google Antigravity is made for how you actually ship software now. Built with Google’s frontier Gemini models, it lets you direct autonomous agents to plan changes, write code, run terminal commands, and verify their work in a real browser. Review inspectable plans and diffs as you go, from weekend prototypes to production codebases. Get started today. *Rate Limits and Terms apply.*

[Try Google Antigravity](https://antigravity.google/)

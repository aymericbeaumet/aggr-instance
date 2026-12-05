---
title: Why not rewrite ESLint in Rust?
link: https://github.com/eslint/eslint/discussions/21626
source: hnrss-org
published: 2026-12-05T13:19:55Z
updated: 2026-12-05T13:19:55Z
first_seen: 2026-12-05T18:54:22.074425343Z
authors:
- ksec
content: extracted
html: 2026-12-05-why-not-rewrite-eslint-in-rust.html
remote_preview:
  url: https://opengraph.githubassets.com/940de237dab667f1b4738aa76b490d5916f3939aab37c534b93eb8354e353c68/eslint/eslint/discussions/21626
  alt: I’ve been asked this question multiple times over the last couple of years, which is natural considering Rust-based alternatives keep popping up. Unfortunately, most people who ask haven’t thought ...
---

I’ve been asked this question multiple times over the last couple of years, which is natural considering Rust-based alternatives keep popping up. Unfortunately, most people who ask haven’t thought through what such a change would entail. They see that Rust-based linters are significantly faster than ESLint and they just think, “if ESLint did that, then ESLint would be faster too.” Reality, as is often the case, is a lot more complicated than the question indicates.

## Team availability

The first thing to understand about ESLint is the team: everyone is a volunteer who is working in their spare time. ESLint doesn’t have, and has never had, full-time maintainers. The most prolific team members might work 10 hours a week on the project; most work significantly less. That alone makes it challenging to make large scale changes that require coordination and validation.

Doing a complete rewrite of ESLint, regardless of target language, is a lot of work even when using AI. And that work would be in addition to the regular ongoing maintenance work that the project requires. The team doesn’t have the bandwidth available for such a significant project.

## Team and contributor knowledge

Another thing about the ESLint team: these are folks who have deep knowledge of JavaScript and TypeScript. They live and breathe it every day. Part of what attracted them to the project was the ability to meaningfully contribute by writing JavaScript. They enjoy writing JavaScript and figuring out problems in JavaScript.

New contributors are frequently JavaScript developers who use ESLint, find a problem or a feature gap, and are excited to implement it themselves in JavaScript. There’s no context switch, they just take the knowledge they already have and use it to make ESLint better.

Switching to Rust would mean alienating a large portion of the existing team and contributor base. The number of people who know Rust well enough to meaningfully contribute to the project is much smaller than those who know JavaScript. Again, for everyone working in their spare time, asking them to take the time to learn Rust is a huge lift.

As an aside: I did take the time to learn Rust a couple of years ago and it was an arduous journey. I eventually came to appreciate the language, but I was happy to switch back to JavaScript once that project was finished.

## Dogfooding

Part of why ESLint is so good is because we use ESLint to lint the ESLint code base itself. We enable as many rules as possible and use as many plugins and features as we can to thoroughly test ESLint. We are feeling the pain of every ESLint user when something takes too long, or there’s a confusing error message, or there’s a crash. A lot of bug reports are internally generated through this process and feature requests follow team members’ actual pain points as they’re trying to maintain ESLint.

Switching to Rust would mean losing all of those extra testing loops that naturally occur as part of ESLint development. Writing Rust all the time means losing touch with what JavaScript developers are experiencing on a day-to-day basis.

## The JavaScript-based ecosystem

The whole ESLint ecosystem is based on JavaScript: custom rules, parsers, plugins, and processors. Unless we want to completely alienate the ecosystem, a Rust rewrite would need to somehow find a way to run all of the existing npm packages that people rely on. Figuring out this Rust-JavaScript interaction is no small feat, which is why JavaScript-based plugins came late in the development of Rust-based linters. Yes, it’s technically possible, but it’s also technically challenging just to get back to the baseline we already have.

## The performance question

When someone asks, “why don’t you rewrite ESLint in Rust?” what they’re really asking is, “why can’t ESLint be faster?” As an ESLint user, you shouldn’t care what language ESLint is written in so long as it gets the job done in a reasonable amount of time. People have equated Rust with fast executables, so instead of asking the real question, they jump directly to what they believe is the solution. Rust is fast, ESLint is not, therefore ESLint built on Rust is the answer.

Here’s the thing: JavaScript isn’t actually slow. V8 is ridiculously fast and compiles JavaScript into machine code. In Node.js, you can enable the V8 compile cache so JavaScript doesn’t have to be recompiled when it hasn’t changed. The challenge is the many performance footguns that JavaScript has:

- **Deoptimizations:** When the code does something unexpected, V8 can’t compile the code and switches back to interpreting the JavaScript itself. Avoiding deoptimizations is a big part of making JavaScript fast.
- **Garbage collection:** The biggest time sink is often V8 cleaning up old memory references. To me, this is Rust’s real advantage: you write code and never need to worry about garbage collection. In JavaScript, every object you make tips you closer to another GC cycle, and that means you have to be a lot more careful when creating large amounts of objects.
- **Slow paths:** There are often multiple ways to do things in JavaScript and you can accidentally take the slowest option if you’re not careful. For instance, a regular `for` loop is a much faster way to iterate over an array’s elements compared to a `for-of` loop that uses the iterator protocol. For small datasets this doesn’t matter, but it becomes a big issue for large datasets.

I’ve found recently by addressing these issues ESLint’s performance improves substantially. We’re working on rolling out changes related to these bottlenecks. As an example, this [new way of traversing ASTs](https://github.com/eslint/rfcs/pull/156/) reduced ESLint’s runtime by 9-10% on large codebases in my own tests.

I think there’s a lot we can still do to speed up ESLint by writing more efficient JavaScript, and AI tools have made it easier than ever to identify problems and prototype multiple solutions to find the best path forward. I believe we’ll see overall ESLint performance improve noticeably over the next few months as we roll out a series of changes.

## When is ESLint not ESLint anymore?

On a philosophical level, I think it’s also worth asking what it would mean for ESLint to rewrite into Rust. It would mean:

1. **A different team.** I’m not sure how many of the current team members would stick around.
2. **A different core.** New, untested, untrusted code running everything. ESLint benefits from years of development and testing that would all be lost.
3. **Ecosystem turbulence.** If we make it a goal that we need to support all existing ESLint ecosystem packages then that will take a lot of work before a new version can ship. Shipping without this would produce a curiosity rather than a usable tool. Of course, we could decide not to support existing packages, which brings its own challenges.

With all of these changes, could we really call this project “ESLint” anymore? The project name means something to people, and if we change what it means this significantly, should we really continue using the name?

## Why not create a completely new project?

If ESLint would no longer be ESLint after a Rust rewrite, then why not start a completely new project and leave the current ESLint codebase behind? Starting new would certainly be easier than trying to retrofit everything from the current ESLint codebase. It would allow us the opportunity to explore different approaches that just can’t work with ESLint.

After 13 years of maintaining ESLint, I can’t start up an ambitious new project from scratch again. I just don’t have it in me. I’ve been dealing with chronic health issues for over a decade that have left me without the stability of a full time salary let alone the ability to lead a normal life. Starting over from scratch would require both full time effort and full time financial support, and neither is available to me at the moment.

## Not closing the door on Rust...

While I don’t see a Rust rewrite in the future, I do think there are strategic ways to use Rust within ESLint, primarily in the creation of native Node.js modules via `napi-rs`. For example, the new [TypeScript parser](https://github.com/eslint/rfcs/pull/153) is written in both TypeScript and Rust, allowing us to determine if the Rust version gives additional benefits over the TypeScript version. Because writing parsers is a solved problem and no one really likes writing them by hand, using AI to create a Rust version of the parser gives us a good area for exploration without rewriting all of ESLint. If this approach works well, I can see us expanding to the use of native Node.js modules in the project.

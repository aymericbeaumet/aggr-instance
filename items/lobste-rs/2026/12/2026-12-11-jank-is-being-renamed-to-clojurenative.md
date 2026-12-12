---
title: jank is being renamed to ClojureNative
link: https://jank-lang.org/blog/2026-12-11-clojurenative/
source: lobste-rs
published: 2026-12-11T18:09:58Z
updated: 2026-12-11T18:09:58Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- jank-lang.org by jeaye
labels:
- c++
- clojure
- compilers
- lisp
- plt
summary: Comments
content: extracted
html: 2026-12-11-jank-is-being-renamed-to-clojurenative.html
remote_preview:
  url: https://jank-lang.org/img/logo-text-dark.png
---

Hello everyone and happy holiday season! Today, I'm sharing some very exciting news that really warms me up and makes my tail wag. **jank is being renamed to ClojureNative!** I'll be talking more about the migration path later in this post, but the process will span some weeks and will happen prior to the beta release.

## How did this happen?

At Clojure Conj 2026, Rich Hickey approached me and offered the Clojure name to jank. This was an incredible honor. We discussed names like ClojureC++, ClojureCPP, and similar. Rich conveyed that the Clojure community is better united under the Clojure name. Combined with [my talk](https://www.youtube.com/watch?v=tHgApFhevrQ&pp=ugUEEgJlbg%3D%3D) being very well received, this year's Conj couldn't have been much better.

After the Conj, I chewed on the idea of renaming jank for several weeks and weighed the different options. Naturally, changing jank's name is going to be a large endeavor. However, if it's going to be done, the best time to do it is ASAP, especially if we can do it prior to the upcoming beta release. After exploring the existing landscape of Scala Native and Kotlin Native, I proposed ClojureNative to Rich and he accepted.

It's been a long journey since jank transitioned into being a Clojure dialect in 2022. Over the past four years, we've developed entirely in the open, built a growing community, published dozens of blog posts, given several talks, and shared hours and hours of collaboration on [Twitch streams](https://www.twitch.tv/jeayewilkerson). I've mentored four different developers along the way, growing their C++ and compiler hacking skills. One thing I've learned with jank is that successful open source projects are more of a people problem than a tech problem. This is even more the case now that people are completely automating the tech side of things with LLMs. If you've worked on or with jank so far, you've been a part of this journey. Thank you!

## The migration path

I have an [open ticket](https://github.com/jank-lang/jank/issues/1032) describing all of the steps required to complete this migration. It's going to affect everything from our code to our GitHub organization to our published packages, website, and social content platforms. In practical terms for jank users, this means:

- The `jank` package will be called `clojurenative` for Ubuntu, Homebrew, Nix, AUR, etc.
- The `jank` binary will be deprecated in favor of `cljn`
- The `.jank` extension will be deprecated in favor of `.cljn`
- The `:jank` reader conditional will be deprecated in favor of `:cljn`
- The existing lein-jank, jank commons, and other packages will be published under a new clojurenative organization

Just as we have CLJS (JS), CLJR (CLR), and CLJD (Dart), we now have CLJN (Native). I will maintain support for the `jank` binary as a wrapper, `.jank` file extensions, and `:jank` reader conditionals for a while, to aid people in transitioning. Ultimately, these will be removed.

## The future of jank

The jank project has more momentum and interest now than it has ever had. This name change brings us closer to Clojure, strengthens trust in the brand, and demonstrates that I mean for jank to be a top-notch Clojure dialect. This is a great thing.

Now, I need to undo 11 years of saying and typing jank, so please forgive me if I continue to mess this up for a while.

**jank is dead. Long live ClojureNative!**

## Try the ClojureNative mailing list

I know, this post could've been an email. It actually was! Please consider subscribing to ClojureNative's mailing list. It's a great way to make sure you stay up to date with ClojureNative's releases, talks, workshops, and so on. It's very low traffic.

## Would you like to join in?

1. Join the community on [Slack](https://clojurians.net) or [Discord](https://discord.gg/7sSMfKDBU3)
2. Join the design discussions or pick up a ticket on [GitHub](https://github.com/jank-lang/jank)
3. Consider becoming a [Sponsor](https://github.com/sponsors/jeaye)
4. **Hire me to work on ClojureNative!**

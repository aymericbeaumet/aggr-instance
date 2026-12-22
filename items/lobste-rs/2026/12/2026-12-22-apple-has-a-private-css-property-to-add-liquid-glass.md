---
title: Apple has a private CSS property to add Liquid Glass effects to web content
link: https://alastair.is/apple-has-a-private-css-property-to-add-liquid-glass-effects-to-web-content/
source: lobste-rs
published: 2026-12-22T00:26:47Z
updated: 2026-12-22T00:26:47Z
first_seen: 2026-12-22T18:12:58.131718624Z
authors:
- alastair.is via calvin
labels:
- css
summary: Comments
content: extracted
html: 2026-12-22-apple-has-a-private-css-property-to-add-liquid-glass.html
remote_preview:
  url: https://alastair.is/content/images/2025/09/Simulator-Screenshot---iPad-mini--A17-Pro----2025-09-13-at-22.59.48-1.png
---

I have an incredibly boring summer hobby: looking at the changelog for the [WebKit Github repo](https://github.com/WebKit/WebKit?ref=alastair.is). Why? Because I spend a chunk of my professional life working with webviews inside mobile apps and I like to get an early peek into what's coming in the next version of iOS. Since Tim Cook has yet to stand up at WWDC and announce "one more thing... Service Worker support in WKWebView, provided you add the correct entry to the `WKAppBoundDomains` array in your `Info.plist`" (and you know what, he *should*) manual research is the order of the day.

So I was really interested to see, the day after WWDC finished, a pull request named:

> [\[Materials\] Rename "hosted blur" materials to reference "glass"](https://github.com/WebKit/WebKit/pull/46754/files?ref=alastair.is)

[Liquid Glass](https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/?ref=alastair.is) was one of the big takeaways from 2025's WWDC. Probably the biggest change in iOS UI since iOS 7 ditched the skeuomorphic look of the past. But that's all native UI, what does any of that have to do with webviews?

A poke around the context of the PR revealed something really interesting: Apple has a custom CSS property named `-apple-visual-effect` . Not only does it allow the use of Liquid Glass in iOS 26 (via values like `-apple-system-glass-material`) but all versions support using [standard materials](https://developer.apple.com/design/human-interface-guidelines/materials?ref=alastair.is#Standard-materials) with values like `-apple-system-blur-material-thin`.

### Yes it works and no, we can't

Before you, like me, fire up Safari and start editing some CSS, I have bad news: no, it doesn't work on the web. As well it shouldn't. But it *also* doesn't work by default in an app using WKWebView, you have to toggle a setting in WKPreferences called `useSystemAppearance`... and it's [private](https://github.com/WebKit/WebKit/blob/613c42873c56e2b2073f91b2983eec825be6a791/Source/WebKit/UIProcess/API/Cocoa/WKPreferencesInternal.h?ref=alastair.is#L59). So if you use it, say goodbye to App Store approval.

I wanted to try it out all the same so I hacked around to set `useSystemAppearance` to true, set my CSS to:

```css
.toolbar {
  border-radius: 50%;
  -apple-visual-effect: -apple-system-glass-material;
  height: 75px;
  width: 450px;
}
```

lo and behold, it works!

0:00

/0:09

With thanks to MapboxGL JS for the beautiful background

![](https://alastair.is/content/media/2025/09/glass_with_ipad_new_frame_thumb.jpg)

Whoever it was at Apple that decided to make this a CSS property is a genius because it makes it incredibly easy to provide different rules based on Liquid Glass support:

```
.toolbar {
  border-radius: 50%;
  height: 75px;
  width: 450px;
  background: rgba(204, 204, 204, 0.7);
}

@supports (-apple-visual-effect: -apple-system-glass-material) {
  .toolbar {
    background: transparent;
    -apple-visual-effect: -apple-system-glass-material;
  }
}
```

## Who cares?

It's an interesting piece of trivia but no-one outside of Apple can use it. So what does it matter? It doesn't. Except for the implication for what I'll call Alastair's Grand **The Toupée Theory of In-App Webviews** (thanks to [graypegg](https://news.ycombinator.com/item?id=45250878&ref=alastair.is) on Hacker News for the rename). Industry wide they don't have a great reputation. But my suggestion is this: **the main reason webviews in apps have such a bad reputation is because you don't notice the webviews that are integrated seamlessly.**

It stands to reason that Apple wouldn't have developed this feature if they weren't using it. Where? We have no idea. But they must be using it *somewhere*. The fact that none of us have noticed exactly where suggests that we're interacting with webviews in our daily use of iOS without ever even realising it.

Food for thought!

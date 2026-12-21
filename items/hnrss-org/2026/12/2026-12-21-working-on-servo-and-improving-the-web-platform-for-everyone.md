---
title: Working on Servo and improving the web platform for everyone
link: https://blogs.igalia.com/mrego/working-on-servo-and-improving-the-web-platform-for-everyone/
source: hnrss-org
published: 2026-12-21T09:47:28Z
updated: 2026-12-21T09:47:28Z
first_seen: 2026-12-21T16:03:31.861627389Z
authors:
- robin_reala
content: extracted
html: 2026-12-21-working-on-servo-and-improving-the-web-platform-for-everyone.html
remote_preview:
  url: https://blogs.igalia.com/mrego/img/igalia-logo.png
  alt: Igalia
---

- 21 December 2026
- [English](https://blogs.igalia.com/mrego/tags/english/)
- [Planet](https://blogs.igalia.com/mrego/tags/planet/)
- [Servo](https://blogs.igalia.com/mrego/tags/servo/)

As you probably know [**Igalia**](https://www.igalia.com/) has been working on [**Servo**](https://servo.org/) in the last years. A few weeks ago we were taking a look at Servo performance, and starting to pay more attention to [the **Speedometer** benchmark’s](https://browserbench.org/Speedometer3.1/) results in Servo (you can read more details about that work in the last [Servo blog post](https://servo.org/blog/2026/12/11/servo-0.9.0-release/#faster-and-leaner)). As part of that investigation we identified an issue related to [the `focus()` method](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus), which ended up becoming [a fix to the HTML spec itself](https://github.com/whatwg/html/pull/13281). In this blog post we’ll explain all the details about how this happened.

## Performance investigation

Among other things, when checking Speedometer’s performance on Servo, we realized that Servo was spending too much time in the [TodoMVC-jQuery suite](https://browserbench.org/Speedometer3.1/?suite=TodoMVC-jQuery). Analyzing this suite, in each iteration it adds, marks as done, and removes 100 items, and after each action it rebuilds the TODO list and calls `focus()` on the text input. That input already has focus, resulting in 300 `focus()` calls per iteration. In each of these `focus()` calls, Servo was redoing work, like doing a full layout and scrolling the element into view.

This is something that happens on other websites, that often ask the browser to focus an element that already has focus (some popular libraries like [Radix UI](https://www.radix-ui.com/) or [React Select](https://react-select.com/) do it all the time). Other browsers have been ignoring these calls when an element is already focused (a kind of fast path or optimization in this case to avoid doing extra work), but Servo wasn’t doing that for a good reason, **Servo was following the spec**.

The [spec originally said](https://html.spec.whatwg.org/commit-snapshots/3d0568e684c4fb52e94c839a21247f237504b93e/#dom-focus):

> 1. If the allow focus steps given this’s node document return false, then return.
> 2. Run the focusing steps for this.
> 3. If *options*\[“`focusVisible`”\] is true, or does not exist but in an implementation-defined way the user agent determines it would be best to do so, then indicate focus.
> 4. If *options*\[“`preventScroll`”\] is false, then scroll a target into view given this, “`auto`”, “`center`”, and “`center`”.

As you can see the spec runs the [focusing steps](https://html.spec.whatwg.org/commit-snapshots/3d0568e684c4fb52e94c839a21247f237504b93e/#focusing-steps) and then always does 3 and 4. But actually browsers are skipping those when the focus doesn’t move.

One way to reproduce it and see a different behavior in Servo compared to other engines was to focus an element that already has focus when scroll has moved it out of view. By following the spec, Servo was scrolling the element into view, while the rest of the browsers don’t do it (see [this comment](https://github.com/whatwg/html/issues/4512#issuecomment-6973057981) for an example).

Given that all browser engines that we tested were doing something else (while only Servo was following the spec), and that modifying this behavior will improve performance on Servo, we decided to **change Servo but also fix the spec**, so it describes accurately what browsers are doing.

## HTML spec fix

So, we [modified the spec](https://github.com/whatwg/html/pull/13281) mostly in 2 parts:

- [The focusing steps](https://html.spec.whatwg.org/multipage/interaction.html#focusing-steps), so they now **return a boolean** indicating whether they ran the focus update steps.
- And [the `focus()` method steps](https://html.spec.whatwg.org/multipage/interaction.html#dom-focus), so it **skips steps 3 and 4** if focus hasn’t been updated. The new text of this section so you can easily compare with the old one above (changes are in bold):

> 1. If the allow focus steps given this’s node document return false, then return.
> 2. **Let *focusUpdated* be the result of running the focusing steps for this.**
> 3. If ***focusUpdated* is true, and** *options*\[“`focusVisible`”\] is true or does not exist but in an implementation-defined way the user agent determines it would be best to do so, then indicate focus.
> 4. If ***focusUpdated* is true and** *options*\[“`preventScroll`”\] is false, then scroll a target into view given this, “`auto`”, “`center`”, and “`center`”.

Of course, as any spec change, it also involved adding the [required WPT tests](https://github.com/web-platform-tests/wpt/pull/65371) to cover this behavior and avoid similar interoperability issues in the future.

## Servo fix

With all this information we filed a [**Servo issue**](https://github.com/servo/servo/issues/50033), and mentioned that we were also proposing to update the spec so it aligns with what browser engines do. Luckily, [webbeef](https://github.com/webbeef) from Servo’s community was already working on a [**fix for this issue**](https://github.com/servo/servo/pull/49180), which got reviewed and merged in the next days.

In the TodoMVC-jQuery suite in Speedometer, the fix **reduced its time by 54%**. The impact in the whole Speedometer benchmark is smaller but still relevant, +3.4% in score and -26% in time per iteration (note that Speedometer has a collection of suites and the score is a geometric average, thus the smaller impact). On real websites we couldn’t find a case like this (though maybe it exists somewhere), and the change in some of the popular libraries is more in the level of microseconds, so not actually noticeable for the end user.

This fix adds to a bunch of other improvements the Servo project has been doing around the Speedometer benchmark in both performance and memory consumption, as you can read in the [Servo 0.9.0 announcement blog post](https://servo.org/blog/2026/12/11/servo-0.9.0-release/#faster-and-leaner).

## Side quest

When initially testing this, while seeing a different behavior in Servo vs other engines when re-focusing an element and scrolling it into view, we found a **weird issue that only happened in WebKit**.

In WebKit the following example scrolled to the target element, while in the other engines (including Servo) the page stayed at the top:

```html
<div id="target" tabindex="-1" style="margin-top: 200vh">target</div>
<script>
  target.focus();
  window.scrollTo(0, 0);
</script>
```

We reported the [issue upstream](https://bugs.webkit.org/show_bug.cgi?id=332164), and when checking the related WebKit code, we realized that the fix was a one-liner (`target.focus()` schedules a scroll and it wasn’t cancelled due to an early return in `window.scrollTo()`). So we went ahead and [sent a patch to fix it](https://github.com/WebKit/WebKit/pull/81405), with the corresponding WPT test to prevent regressions in the future. The patch has been approved and merged in WebKit upstream, so **one less interop issue for web developers**.

## Conclusion

This is one of the best parts of working on a project like Servo, finding issues in specifications like this case, even after years and years of them being shipped in the different browsers. As a result of this work we have got a spec that reflects what web engines do, a faster Servo, and one less interop issue in WebKit.

It’s really cool how **working on a new web engine can help to improve the web platform for everyone else too**.

- Previous: [aamtest: Testing accessibility in WPT](https://blogs.igalia.com/mrego/aamtest-testing-accessibility-in-wpt/)

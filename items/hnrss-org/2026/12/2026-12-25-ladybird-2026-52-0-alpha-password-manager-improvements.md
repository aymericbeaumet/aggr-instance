---
title: Ladybird 2026.52.0 (alpha); password manager improvements, among others
link: https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0
source: hnrss-org
published: 2026-12-25T14:05:26Z
updated: 2026-12-25T14:05:26Z
first_seen: 2026-12-25T22:08:52.996267505Z
authors:
- vegetable
content: extracted
html: 2026-12-25-ladybird-2026-52-0-alpha-password-manager-improvements.html
remote_preview:
  url: https://opengraph.githubassets.com/1205f539fe9814625841f3996b48665b5b2250b07f59a1a8dff1c85238aace5a/LadybirdBrowser/ladybird/releases/tag/2026.52.0
  alt: Ladybird 2026.52.0 brings extension sidebars, sign-in prompts for password-protected sites, and suggestions while you type in form fields. Ladybird updates itself on macOS and through the package m...
---

Ladybird 2026.52.0 brings extension sidebars, sign-in prompts for password-protected sites, and suggestions while you type in form fields.

Ladybird updates itself on macOS and through the package manager on Linux, or you can download it from [https://ladybird.org/download/](https://ladybird.org/download/).

## Extensions

- [#18670](https://github.com/LadybirdBrowser/ladybird/pull/18670): Extensions can show a sidebar next to the page. You can resize it, and it stays open when you switch tabs.
- [#18949](https://github.com/LadybirdBrowser/ladybird/pull/18949): You can allow an extension to run in private windows. This is off by default for every extension.
- [#19127](https://github.com/LadybirdBrowser/ladybird/pull/19127): Extensions can exchange messages with applications on your computer through native messaging.
- [#19060](https://github.com/LadybirdBrowser/ladybird/pull/19060): Extensions can have keyboard shortcuts for their commands.
- [#18952](https://github.com/LadybirdBrowser/ladybird/pull/18952), [#18843](https://github.com/LadybirdBrowser/ladybird/pull/18843): Extensions can replace the new tab page and sign you in to online accounts.
- [#19062](https://github.com/LadybirdBrowser/ladybird/pull/19062): Older extensions from addons.mozilla.org that were refused because of their signature can now be installed.
- [#19053](https://github.com/LadybirdBrowser/ladybird/pull/19053): Bitwarden's autofill suggestions below login fields show up as a list.

## User interface

- [#18036](https://github.com/LadybirdBrowser/ladybird/pull/18036): Ladybird asks for a username and password when a site uses HTTP authentication.
- [#18112](https://github.com/LadybirdBrowser/ladybird/pull/18112): Text fields with a `<datalist>` offer their suggestions as you type.
- [#19486](https://github.com/LadybirdBrowser/ladybird/pull/19486): You can select several bookmarks at once in `about:bookmarks` to move, open or delete them, and drag folders around in the folder list.
- [#19088](https://github.com/LadybirdBrowser/ladybird/pull/19088), [#19076](https://github.com/LadybirdBrowser/ladybird/pull/19076): The address bar completes a site after a single visit, and offers to open a device on your local network when you type its name.
- [#17678](https://github.com/LadybirdBrowser/ladybird/pull/17678): Internationalized domain names appear in their own script, unless they could be mistaken for another name.
- [#19050](https://github.com/LadybirdBrowser/ladybird/pull/19050): Clicking a large image that is open in its own tab switches between fitting the window and full size.
- [#18608](https://github.com/LadybirdBrowser/ladybird/pull/18608): The app icon has new artwork.
- Several smaller fixes improve triple-click selection, undo in text fields, drop-down menus and the names of downloaded files.

## Web compatibility

- [#19144](https://github.com/LadybirdBrowser/ladybird/pull/19144): Microsoft Teams calls can be joined.
- [#16396](https://github.com/LadybirdBrowser/ladybird/pull/16396), [#18476](https://github.com/LadybirdBrowser/ladybird/pull/18476): SVG images show markers such as arrowheads on lines, and `<animateTransform>` animations play.
- [#19227](https://github.com/LadybirdBrowser/ladybird/pull/19227), [#19398](https://github.com/LadybirdBrowser/ladybird/pull/19398): Text wraps around the shape that `shape-outside` gives a float, and `text-autospace` adds space between ideographs and other letters or numbers.
- [#18915](https://github.com/LadybirdBrowser/ladybird/pull/18915), [#18415](https://github.com/LadybirdBrowser/ladybird/pull/18415): CSS gains the `ident()` and `random-item()` functions and the `revert-rule` keyword.
- [#18689](https://github.com/LadybirdBrowser/ladybird/pull/18689), [#18540](https://github.com/LadybirdBrowser/ladybird/pull/18540): Product carousels on the Google Store are laid out correctly, and GitLab lists all files of a merge request.
- [#18694](https://github.com/LadybirdBrowser/ladybird/pull/18694), [#19047](https://github.com/LadybirdBrowser/ladybird/pull/19047): Links in the submenus of espn.com work, and the search bar of Yahoo stays on the page.
- [#18698](https://github.com/LadybirdBrowser/ladybird/pull/18698): Sites that try to detect developer tools no longer block you by mistake.
- Many smaller fixes improve multi-column layout, MathML formulas, list markers and CSS masks.

## Performance

- [#19270](https://github.com/LadybirdBrowser/ladybird/pull/19270), [#19419](https://github.com/LadybirdBrowser/ladybird/pull/19419): JavaScript memory is cleaned up in smaller steps and while a page is idle. The cleanup in idle moments raises the Speedometer 3 score by about 3%.
- [#18792](https://github.com/LadybirdBrowser/ladybird/pull/18792), [#19299](https://github.com/LadybirdBrowser/ladybird/pull/19299): Following links within a site reuses its open connections, and so do the frames of a page.
- [#19154](https://github.com/LadybirdBrowser/ladybird/pull/19154): Tabs use less memory on Linux.
- [#19202](https://github.com/LadybirdBrowser/ladybird/pull/19202): View Page Source is much faster for pages with very long lines, such as minified scripts.
- [#18450](https://github.com/LadybirdBrowser/ladybird/pull/18450): Ladybird no longer keeps a spare process ready for the next tab, which saves about 15 MB of memory. You can turn it back on in the settings.
- Many smaller changes speed up JavaScript, styling and layout.

## Stability

- [#19200](https://github.com/LadybirdBrowser/ladybird/pull/19200): Video from people who use Chrome no longer freezes in calls, such as on Google Meet.
- [#19414](https://github.com/LadybirdBrowser/ladybird/pull/19414): Ladybird no longer crashes at launch on Linux when the name of a font file is not valid UTF-8.
- [#19450](https://github.com/LadybirdBrowser/ladybird/pull/19450): Pages no longer crash right after launch on some ARM phones and boards that run Linux.
- [#19455](https://github.com/LadybirdBrowser/ladybird/pull/19455), [#19089](https://github.com/LadybirdBrowser/ladybird/pull/19089): A crash of the graphics process on macOS after many hours of use should be gone, and occasional graphics crashes no longer add up until the whole browser stops.
- [#19090](https://github.com/LadybirdBrowser/ladybird/pull/19090): Extensions that open their own window no longer crash the browser on Macs with more than one display.
- [#18567](https://github.com/LadybirdBrowser/ladybird/pull/18567): WebGL no longer crashes the graphics process repeatedly on some Linux laptops with two GPUs.
- [#19380](https://github.com/LadybirdBrowser/ladybird/pull/19380), [#18491](https://github.com/LadybirdBrowser/ladybird/pull/18491): Pages no longer crash when they use logical `corner-shape` properties or style a `<legend>` as a table with a caption.

## Linux and macOS

- [#18350](https://github.com/LadybirdBrowser/ladybird/pull/18350): The arm64 Linux builds run on older processors, such as those of the Raspberry Pi 3 and 4.
- [#19287](https://github.com/LadybirdBrowser/ladybird/pull/19287): The Linux packages follow the dark mode, font and accent color of your desktop.
- [#18488](https://github.com/LadybirdBrowser/ladybird/pull/18488): Emoji appear in color on Linux, even without an emoji font installed.
- [#19192](https://github.com/LadybirdBrowser/ladybird/pull/19192): A new installation of the Flatpak is about 115 MB smaller.
- [#18929](https://github.com/LadybirdBrowser/ladybird/pull/18929): Assistive apps on macOS can edit and select text in form fields.

## Security and privacy

- [#18666](https://github.com/LadybirdBrowser/ladybird/pull/18666): Session cookies are deleted when you start Ladybird again, unless you restore your previous windows and tabs.
- [#19496](https://github.com/LadybirdBrowser/ladybird/pull/19496): The process of a web page can no longer create `blob:` URLs that claim to belong to another site.
- [#19493](https://github.com/LadybirdBrowser/ladybird/pull/19493): Sandboxed pages no longer receive cookie changes that they are not allowed to read.
- [#19485](https://github.com/LadybirdBrowser/ladybird/pull/19485): A Content Security Policy now also applies to prefetches.

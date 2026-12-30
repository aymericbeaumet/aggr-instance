---
title: niri v26.12 released
link: https://mastodon.online/@YaLTeR/117870110467920545
source: lobste-rs
published: 2026-12-29T17:00:23Z
updated: 2026-12-29T17:00:23Z
first_seen: 2026-12-30T15:01:36.017075428Z
authors:
- mastodon.online via abhinav
labels:
- linux
- niri
- release
- smithay
- wayland
summary: Comments
content: extracted
html: 2026-12-29-niri-v26-12-released.html
remote_preview:
  url: https://files.mastodon.online/media_attachments/files/117/870/102/194/246/355/small/99e01399f46649a9.png
---

I have received a minibatch of niri charms and I intend to hand them out to anyone within a 2 meter radius from me :)

[#niri](https://mastodon.online/tags/niri)

![12 niri logo acrylic charms](https://files.mastodon.online/media_attachments/files/116/664/214/867/287/729/original/d67b2ca04acda4e0.png)

behold, the jpeg shader

[#niri](https://mastodon.online/tags/niri)

shoutout to one of my favorite works of art [https:// youtu.be/kCU1RMDM22c](https://youtu.be/kCU1RMDM22c)

niri just hit 25000 stars on GitHub!!!!

[#niri](https://mastodon.online/tags/niri)

![niri GitHub popup showing 25007 stars](https://files.mastodon.online/media_attachments/files/116/716/009/046/470/230/original/1b84265be73230b3.png)

Today niri became 3 years old! 🎉️ :blobcat:

I merged the Smithay upgrade which brought a bunch of fixes and tablet grabs: [https:// mastodon.online/@YaLTeR/117061 055221948130](https://mastodon.online/@YaLTeR/117061055221948130)

And I also implemented and merged animations for windows moving between workspaces!

This was probably the last \*major\* missing animation. It's been in the backlog for so long because it's tricky with regards to Z ordering (moving windows need to be on top of everything), clipping, and needs sync between three different animations.

[#niri](https://mastodon.online/tags/niri) [#smithay](https://mastodon.online/tags/smithay)

![niri initial commit dated Aug 10, 2023](https://files.mastodon.online/media_attachments/files/117/072/436/332/009/306/original/90821dafeaaa9b0e.png)

I've been reviewing some PRs in the past few days. Two long-awaited things are now merged:

\- PipeWire SHM screencasting support which is inefficient but required to workaround a problem in pipewire-gstreamer \[1\];\
\- ext-image-copy-capture support, which is a modern version of wlr-screencopy, already used by a number of tools.

Also made PW casting work in nested niri (including DMA-BUF), and made niri reacquire its D-Bus interfaces for much smoother testing!

\[1\]: [https:// gitlab.freedesktop.org/pipewir e/pipewire/-/work\_items/5353](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/5353)

[#niri](https://mastodon.online/tags/niri)

Today I fixed portal screenshot handling with fractional scale in niri, and made it work with multiple monitors (which involves rendering all monitors at some single scale and composing the result together on a single image).

Tools like Flameshot will now work. Gradia works with --screenshot=FULL since niri is still missing the interactive screenshot request.

[#niri](https://mastodon.online/tags/niri)

Our keybind tests in niri have always been kinda difficult to read and write and had to juggle around many pieces of internal state. They were about to get even more complex in the press/release keybind PR.

Today I tried implementing keybind tests as snapshot tests using our client-server test infra. I input a string of raw XKB keycode down/ups, and the snapshot test outputs what the Wayland surface received after each + if the niri bind triggered. Simpler to write and gives more info.

[#niri](https://mastodon.online/tags/niri)

![Test for pressing an unbound key in the middle of a key combo. 1. +LWIN +LCTL +LatQ +LatA -LatQ -LatA -LCTL -LWIN 2. +LWIN +LCTL +LatA +LatQ -LatA -LatQ -LCTL -LWIN](https://files.mastodon.online/media_attachments/files/117/326/671/216/901/803/original/f6559cfffd81178a.png)

![Tests for inhibiting and uninhibiting keyboard shortcuts in the middle of pressing/releasing a bound key.](https://files.mastodon.online/media_attachments/files/117/326/671/224/948/131/original/0d1019cd5c07a7a4.png)

These should also be easy to extend to cover multiple keyboard layouts (e.g. we have a few long-standing issues with some binds on some layouts being awkward to define) and other more complex input interactions, which is necessary to start fixing them without introducing regressions.

Massive success. The press/release PR got ported to these new tests and it's 100x clearer what's going on

Merged a gamma-control fallback that uses CTM when GAMMA\_LUT and legacy gamma are unavailable. This is much less accurate (just a 3x3 matrix instead of a LUT) but apparently works ok for night light on Asahi (which only has CTM). Please give it a test on niri-git!

[https:// github.com/niri-wm/niri/pull/4 629](https://github.com/niri-wm/niri/pull/4629)

[#niri](https://mastodon.online/tags/niri)

Now in niri-git: you can trigger niri hotkeys through VNC (or wtype)!

This was a huge endeavor by Patrick Gaskin to rework virtual-keyboard (and -pointer) support in Smithay and niri to behave more like a regular keyboard. Many rounds of review with many edge cases discovered and fixed.

Please give it a good test with VNC servers, IMEs, onscreen keyboards, and so on.

The PR with all its gory details if you're curious: [https:// github.com/niri-wm/niri/pull/4 548](https://github.com/niri-wm/niri/pull/4548)

[#niri](https://mastodon.online/tags/niri) [#smithay](https://mastodon.online/tags/smithay)

Another huge endeavour just landed on niri-git: release binds and modifier-only binds! At long last, you can open the overview with Super on its own in niri.

I decided to join together press and release actions. The rule is: if press runs, release is guaranteed to run too. You can use this for push-to-talk and it will never get stuck pressed.

Modifiers always reach the apps even if bound, so hotkeys keep working.

Huge thanks to Justin Spedding and flowerysong! [https:// github.com/niri-wm/niri/pull/3 621](https://github.com/niri-wm/niri/pull/3621)

[#niri](https://mastodon.online/tags/niri)

Today I worked on keybind resolution in niri. It's a tricky problem as not only the layouts themselves vary wildly across languages, but also in many countries it's customary to have several layouts configured, and binds from one layout must work even when the other is active.

I made niri resolve binds according to the symbol typed first, then fall back to the unshifted symbol, then search another layout. So our default Mod+Shift+/ bind now works on LATAM where / is on the Shift+7 key.

[#niri](https://mastodon.online/tags/niri)

The niri IPC now reports screen positions for scrolling windows just like it already did for floating windows. This is useful for various \<del>hacky\</del> tools like swayimg or hints.

I refused to add this at first because you can open \*many\* scrolling windows (the screen is infinite!), and any sort of scrolling or resizing would affect all of them at once -- lots of IPC spam. So I went with a compromise: report position only for visible windows. Also during animations, send final value.

[#niri](https://mastodon.online/tags/niri)

Press/release key bindings, which were recently merged, enabled another long-awaited feature: Global Shortcuts portal support! It works in apps like Discord and Ghostty.

This niri implementation relies on xdg-desktop-portal-gnome, and Global Shortcuts specifically also need gnome-control-center installed (it provides the GUI panel and settings storage). (Maybe some day we'll have xdp-niri, but now is not that day yet.)

[#niri](https://mastodon.online/tags/niri)

Doing a ton of review work in preparation for the next niri release. Just merged today: block-out-from kind="hide" that hides a window from the screencast entirely instead of replacing it with a black rectangle.

Of course there's a reason I went with a black rectangle by default, so I prepared a screenshot for the wiki illustrating why hiding a window can sometimes be a bad idea.

[#niri](https://mastodon.online/tags/niri)

![Blocked-out password manager covering a terminal where unbeknownst to the user, some sensitive information got shown.](https://files.mastodon.online/media_attachments/files/117/620/438/107/683/165/original/c3796b758cae4dc4.png)

Merged a cool change to process spawning in niri that lets us reliably put children into systemd scopes without sacrificing latency.

We now fork a small "spawnserver" process in advance. It puts itself into a new systemd scope right away, then waits for command, args, and env to exec on stdin. When we need to spawn a process, we send it over to the spawnserver, and fork a new one right away for the next time.

This ends up being both more correct and faster! (admittedly slightly cursed)

[#niri](https://mastodon.online/tags/niri)

Been a long time coming, but I finally made niri signal the suspended xdg\_toplevel state. It lets apps know they are invisible and can pause heavier rendering work.

After some consideration of what frame callbacks and suspended state are supposed to mean (should clarify it in the protocol...), I did it mostly like Mutter: the toplevel gets suspended after 3 seconds of all its surfaces being invisible. That's occluded, on another workspace, monitors off, etc.

[https:// wayland.app/protocols/xdg-shel l#xdg\_toplevel:enum:state:entry:suspended](https://wayland.app/protocols/xdg-shell#xdg_toplevel:enum:state:entry:suspended)

[#niri](https://mastodon.online/tags/niri)

niri now supports the xx-hotkey-v1 Wayland protocol for global hotkeys, in addition to the portal. Contributed by Aurelle, the Vicinae developer (and the protocol author) himself!

We don't have any consent or confirmation for xx-hotkey-v1, so for now it's exposed only to unsandboxed clients. And there are still some limits on which hotkeys can be registered.

I also wrote a bit of documentation at [https:// niri-wm.github.io/niri/Global- Shortcuts.html](https://niri-wm.github.io/niri/Global-Shortcuts.html) about both ways of setting global shortcuts.

[#niri](https://mastodon.online/tags/niri)

Added one of the missing pieces to niri's keyboard navigation: actions to switch focus between layer-shell panels. In the updated default config it'll be bound to Ctrl-Alt-Tab (like in GNOME).

In this demo I'm focusing lxqt-panel and navigating around it with Tab. I have the Orca screen reader running which lxqt-panel works with, so you can hear all the announcements.

[#niri](https://mastodon.online/tags/niri) [#lxqt](https://mastodon.online/tags/lxqt)

Amidst the December holidays, I've got a new niri release for y'all :)

It's got release bindings, global shortcuts, binds working over VNC, fixed VRAM leaks, some neat things for ultrawide monitors, and a lot more. I've prepared 59 kB of release notes to cover it all! More than twice as much as the release number :ablobcatbongo:

[https:// github.com/niri-wm/niri/releas es/tag/v26.12](https://github.com/niri-wm/niri/releases/tag/v26.12)

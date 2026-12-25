---
title: Gram 3.8.0 released
link: https://gram-editor.com/posts/release-3.8.0/
source: lobste-rs
published: 2026-12-24T13:23:53Z
updated: 2026-12-24T13:23:53Z
first_seen: 2026-12-25T10:13:51.674372325Z
authors:
- gram-editor.com via FedericoSchonborn
labels:
- editors
summary: Comments
content: extracted
html: 2026-12-24-gram-3-8-0-released.html
remote_preview:
  url: https://gram-editor.com/rss.svg
  alt: rss
---

## Gram release 3.8.0

Hi everyone,

First of all, God Jul! I will follow the lead of the GotoSocial project and take time off during the holidays. In fact, my plan is to hop on a ferry to Gotland and leave my computer at home for at least a whole week. If this release is broken, just use the old one for now. Unlike the very sensible GotoSocial developers, I am releasing *before* my break, not after. It works on my machine. What could possibly go wrong.

This is a big one just in terms of commits, over 400 changes since 3.7.0. I made a spreadsheet of changes from Zed that I hadn't backported (more than 8000 of them). Then I filtered out the ones I definitely don't want to backport which left about 4000. Then I started going through them to find ones that seemed to fix real issues or be easy enough to backport. Somehow that just became a nice routine during December. Sit down and pick out a few patches here and there, see if I could get it to work. So a lot of the changes this time are fixes or small features from Zed over the last year since the fork.

Technically, there are some changes that could be considered breaking:

- I removed mermaid diagram support. Main reason is really my sneaking suspicion that this is mostly something that people who generate markdown documents full of nonsensical mermaid diagrams want, and the actual crate was vibe-coded, I had to fork it to fix some problems and just did not feel like maintaining it anymore

- Changed the 'g i' and 'g a' keybindings in Vim mode.

- Swapped the 'q' and 'Q' keybindings in Helix mode (to match Helix).

- The Windows download is now two `.msi` installers instead of just an executable:

  - `System` for system-wide installation,
  - `User` for user installation.

  Big thanks to @andrewchon, @ognevny and @koru for all your work on improving the Windows build.

Some other changes worth highlighting:

- Improved render performance in general.
- Support for viewing JPEG XL and AVIF images.
- Basic support for dev containers.
- Thermal throttling to cause fewer fires.
- Locale-aware date and time formatting.
- Fixed Zig language support.

As usual, thank you to everyone who supports this project! Both contributors and users, everyone who has so generously donated, all the people I see posting about how they use it in various places online. I am eternally grateful.

Get your holiday downloads at [Codeberg](https://codeberg.org/GramEditor/gram/releases/tag/3.8.1).

> **Update:** Pushed out a quick fix for the Language Server configuration screen, as 3.8.1.

Cheers,

*@krig*

## \[3.8.0\] - 2026-12-21

### Added

- Add Helix `z c` keymap to `ScrollCursorCenter` (zed#58660)
- Add Helix keybindings for search and pane switching (zed#51434)
- Add `ctrl+wheel` accessibility zoom support (#802) (#825) by @atheni
- Add `pane::GoToOlderTag` (bound to `ctrl-t`) to vim mode (zed#46002)
- Add actions to open terminal in vertical/horizontal split
- Add debugger session history feature (zed#44298)
- Add documentation note about secureblue Linux by @koru
- Add git blame toggle to gutter context menu (zed#59460)
- Add run and test tasks for Zig
- Add support for JPEG XL (jxl) images (#816) by @Emilinya
- Add support for avif using rav1d, and respect exif orientation (#832) by @xmort and @Emilinya
- Add tree-sitter grammar for INI file support (#647) (#823) by @cpforbes
- Allow to open the keymap.json with a keybinding (zed#45987)
- Cache resolved fonts (zed#65852)
- Detect thermal state and reduce frame rate if critical (zed#45638)
- Initial support for Dev Containers (zed#44442)
- Make title bar pickers render nearby the trigger when mouse-triggered (zed#45361)
- Prewarm cosmic text font match caches (zed#63158)
- Support BGR subpixel layout (zed#55174)
- Support creating Pull Requests on Codeberg (zed#66182)
- Throttle framerate for unfocused windows (zed#52970)
- Zoom images with pinch to zoom on MacOS (#862) by @Emilinya

### Removed

- Remove vendor-specific driver version queries (zed#67404) (#837) by @ognevny
- Removed mermaid diagram support
- Revert use of font cache (#827)

### Changed

- Capitalize "OK" consistently (#861) by @kramo
- Display scope in the Settings UI breadcrumbs (zed#57437)
- Hide docks when workspace is empty (launchpad / welcome screen)
- Improve rendering of pixel art (#847) by @Emilinya
- Make `g i` and `g a` match Helix semantics in Helix mode (zed#57621)
- Swap q/Q in Helix mode to match Helix macro semantics (zed#57622)
- Switch to using zip instead of gzip for minidump
- Unfold folded sections when jumping to location (zed#65217)
- Use WiX 3 to build .msi installers for Windows (#822) by @andrewchon
- Use system-locale-aware formatting for dates and times (#799) (#851) by @zdivelbiss and @liftyrskinnyfists

### Fixed

- Add keepalive to reqwest connections (#857)
- Allow Prettier to read the .editorconfig files of the project when formatting (zed#59149)
- Avoid blocking main thread during git stage/unstage (zed#47806)
- Detect color glyphs from font tables (zed#67539)
- Do not run `git stash list` on every file save (zed#59042)
- Fix "Add Folder to Project" menu hidden on remote projects (zed#47283)
- Fix "cannot seek backward" crash in summaries\_for\_anchors (zed#49047)
- Fix Settings UI minimum window width (zed#60786)
- Fix Vim visual-block hang at wrapped EOF (zed#66118)
- Fix a panic when git askpass triggers during commit (zed#50057)
- Fix a panic when opening the settings UI (zed#50488)
- Fix autoindent in Zig (#719)
- Fix background window freezes on wayland (zed#53597)
- Fix closed pane items not reopening due to stale preview state (zed#45286)
- Fix cmd.exe quoting when capturing Windows environment (#800) by @DaZhi-the-Revelator
- Fix commands in `development/debugging-crashes.md` by @koru
- Fix crash in Editor::rotate\_selections using cursors on nonconsecutive lines (zed#63937)
- Fix crash when closing active item mid-update (zed#61336)
- Fix crash: vim paste panics on editor-copied entire-line selections (zed#49134)
- Fix eslint failing with ERROR\_INVALID\_NAME on Windows (#831) by @andrewchon
- Fix go to line in multibuffers (zed#57700)
- Fix hover state getting stuck when rapidly hovering over elements (zed#45437)
- Fix hover styles not being applied during layout (zed#43324)
- Fix incorrect json\_path for hover\_popover\_delay
- Fix incorrect transparency blending when using transparent windows (zed#65571)
- Fix infinite loop when inferring outline body range (zed#58536)
- Fix inverted char boundary check causing invalid offsets (zed#47112)
- Fix memory leak when restarting a language server (zed#58866)
- Fix missing LSP metadata after restart (zed#55162)
- Fix missing `doas` for Chimera Linux in `linux.md` by @koru
- Fix more VSCode keybinds on Windows (zed#44684)
- Fix outline filtering always selecting last match (zed#50594)
- Fix pane re-entrancy panic when splitting terminal tabs (zed#45231)
- Fix panic due to stale outline hover selection (zed#55674)
- Fix panic in `text_layout_details` pre layout (zed#55816)
- Fix panic in minimap selection rendering (zed#49692)
- Fix preview pane navigation bug (zed#52871)
- Fix reversed HLSL linear/sRGB transfer functions (zed#57543)
- Fix streamed request bodies being truncated (zed#60314)
- Fix terminal freeze after non zero exit (zed#52520) (#819) by @stickerfield
- Fix the merging of adjacent selection edits (zed#45363)
- Fix title bar spacing when building on the macOS Tahoe SDK (zed#45351)
- Fix typo in `docs/languages/ini.md` and add missing entries in `docs/SUMMARY.md` by @koru
- Fix utf8 slicing panic in `truncate_line` (zed#46914)
- Fix vim/helix's replace action to use grapheme count, not bytes (zed#51776)
- Fix weird UI scaling while resizing the window on Mac OS (#812)
- Fix window background blur for macos27 (#826) by @ognevny
- Fix wsl interop detection failing on some setups (zed#49708)
- Improve error messages when trying to connect to a Windows remote (zed#45084)
- Limit number of saved hang traces to 3 (zed#47674)
- Prevent overwriting window bounds when window is not active (zed#60950)
- Prevent panic when attempting to resolve a breakpoint anchor against the wrong buffer (zed#49893)
- Redirect users to `docs/troubleshooting.md` instead of `docs/development/` page by @koru
- Reset mouse scroll state on FocusOut to prevent large jumps (zed#43841)
- Respect RevealStrategy::NoFocus and Never focus settings (zed#45180)
- Set override\_redirect for PopUps (zed#42224)
- Set sqlite pragmas for better performance
- Small tab group performance improvements (zed#41885)
- Snap recomputed padding to the device pixel grid before clamping scroll (zed#62296)
- Stop reading the clipboard on every frame (zed#56075)
- docs: Updated nixd configuration example (#814) by @Yo3-Y
- git\_ui: Fix tree view next selection out of bounds (zed#49283)

## Checksums

```
29ce97c9e61f8b77fae15e3b37994cb2445ede5dcbf86bbaf0af08aeb59a43a1  app.liten.Gram-aarch64-3.8.0.flatpak
db4d33af452d35919b8185174d753a92074ac31c50f5fe13b1f44959ba8ae6c4  app.liten.Gram-x86_64-3.8.0.flatpak
2925cff3607179fdb9d28fa175d7c5c84099a0e94477352c52d5efe465f98f93  Gram-aarch64-3.8.0.dmg
8c1b15b85373e33810c94af600b3799c9ec8e1dfe1a1a65ab3825daf0cefd591  gram-linux-aarch64-3.8.0.tar.gz
dd0e8113cf7516556f982ed6a011cadb9487b442e5c1e82eedba08ee497ab69a  gram-linux-x86_64-3.8.0.tar.gz
3e86c45d8f9450e7dbf3e3dfb479399e4ca03d570366f1eb96eefb34c1395880  gram-remote-server-linux-aarch64-3.8.0.gz
9b3a059f55897bfeede6d06e30443cb2b431099ee42376114b7cdeb882589d5b  gram-remote-server-linux-x86_64-3.8.0.gz
e4be52fd0e5db1eacf7c535939e73e003121530f6825dec98d4e23f5cbdc9f26  gram-remote-server-macos-aarch64-3.8.0.gz
dec14c60715b98c6b46e8baf67dd56b6129bea3a896f3a55440748d47e34012f  gram-remote-server-macos-x86_64-3.8.0.gz
6f14144505184caf3c06fc14d66eca6f893daf9e1a21f7177ab8d392040f89ae  Gram-windows-x64-System.msi.zip
50689b85b85211d3e2b71fa5e6967f3b08ea6ad8e0f355f2796fb18d93a016ed  Gram-windows-x64-User.msi.zip
599e87ccc98bee2baba460a8288c3b9d95b14358858aafd71c7623539b1b4e22  Gram-x86_64-3.8.0.dmg
```

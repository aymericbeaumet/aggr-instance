---
title: 'OpenCode ditches Electron for native Rust: up to 100x faster, 40 MB RAM'
link: https://opencode.ai/changelog/v2.6.0
source: hnrss-org
published: 2026-12-17T15:01:06Z
updated: 2026-12-17T15:01:06Z
first_seen: 2026-12-17T19:15:14.371200452Z
authors:
- wondersky
content: extracted
html: 2026-12-17-opencode-ditches-electron-for-native-rust-up-to-100x-faster.html
remote_preview:
  url: https://opencode.ai/og/changelog-release-f93d336273.png
  alt: 'OpenCode link card: “Release notes” and “What changed in each OpenCode release, with notes and videos.” beside a changelog release page with its notes and video, at an angle.'
---

Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, and up to 40% smaller installers. We ditched Electron for Rust on Rune with fluid motion, zero Chromium at launch, automatic v2.5.1 migration, and the same app in your browser.[#70567](https://github.com/anomalyco/opencode/pull/70567)\
[#70593](https://github.com/anomalyco/opencode/pull/70593)

## [Experimental Psychoscript GUI Plugins](https://opencode.ai/changelog/v2.6.0#v2.6.0-experimental-psychoscript-gui-plugins)

Extend OpenCode Desktop with zero-build plain JavaScript (`.js`) plugins and a `plugin.toml` manifest, using the same contract our built-in browser, terminal, and review plugins run on. Install with `opencode plugin add`, approve permissions, and live-reload with `--plugin-hot`.[#70596](https://github.com/anomalyco/opencode/pull/70596)\
[#70624](https://github.com/anomalyco/opencode/pull/70624)

## [Automations Workbench and Live Edits](https://opencode.ai/changelog/v2.6.0#v2.6.0-automations-workbench-and-live-edits)

Manage automations in a full-width workbench showing full scripts and arguments inline, and inspect a session's automations inside the **Details** side panel. Edit automations in place without losing history or state, and set an optional `timeout` now that the 30-second code cap is gone.[#70829](https://github.com/anomalyco/opencode/pull/70829)\
[#69833](https://github.com/anomalyco/opencode/pull/69833)\
[#69595](https://github.com/anomalyco/opencode/pull/69595)

## [Auto-Compaction Matches Official Providers](https://opencode.ai/changelog/v2.6.0#v2.6.0-auto-compaction-matches-official-providers)

Long sessions now compact before they grow slow and expensive. 1M-context Claude models auto-compact near 367k tokens (matching Anthropic's default instead of 850k), and direct OpenAI API keys cap GPT-6.1+ Sol and Terra at Codex's 500k window. Opt out anytime in config.[#69198](https://github.com/anomalyco/opencode/pull/69198)\
[#70839](https://github.com/anomalyco/opencode/pull/70839)

## [Two Levels of Subagents by Default](https://opencode.ai/changelog/v2.6.0#v2.6.0-two-levels-of-subagents-by-default)

Subagents can now delegate to their own subagents out of the box, with default nesting raised from 1 to 2 and `general` allowed to spawn child subagents. Local sessions can also create and message other sessions directly without enabling a flag.[#70264](https://github.com/anomalyco/opencode/pull/70264)\
[#71503](https://github.com/anomalyco/opencode/pull/71503)

Top tabs remain the default, and a streamlined **Navigation** layout now replaces the legacy sidebar and Inbox view. Switch between **Tabs** (Top or Side) and the new **Sidebar** list (**Pinned** and **Recent**) under **Settings → Preferences** (**Layout** and **Tab position**).[#71934](https://github.com/anomalyco/opencode/pull/71934)\
[#71992](https://github.com/anomalyco/opencode/pull/71992)

## [Tab Tear-Out and Reopen Closed Windows](https://opencode.ai/changelog/v2.6.0#v2.6.0-tab-tear-out-and-reopen-closed-windows)

In **Tabs** mode, pull any tab off the strip into its own window or drop it into another window. Restore closed windows from the Undo toast, and reopen closed draft tabs (with attachments) for up to 7 days with `Cmd/Ctrl+Shift+T`.[#70567](https://github.com/anomalyco/opencode/pull/70567)

## [Richer Image Generation and Live Video Progress](https://opencode.ai/changelog/v2.6.0#v2.6.0-richer-image-generation-and-live-video-progress)

Pass up to 16 reference images (up from 8) plus `aspect` and `resolution` (`1K`, `2K`, `4K`) to `generate_image`, and keep every returned image instead of only the first. Active renders stream live progress in the TUI composer (`ctrl+d` to cancel) and Desktop's activity capsule.[#71061](https://github.com/anomalyco/opencode/pull/71061)\
[#69772](https://github.com/anomalyco/opencode/pull/69772)\
[#71648](https://github.com/anomalyco/opencode/pull/71648)\
[#71654](https://github.com/anomalyco/opencode/pull/71654)

## [GPT-6.3 Astra Prompt, Persistent Mode, and Cache Stats](https://opencode.ai/changelog/v2.6.0#v2.6.0-gpt-6-3-astra-prompt-persistent-mode-and-cache-stats)

Use a dedicated system prompt for GPT-6.3 Astra everywhere, plus a `persistent` variant with deadline reminders on OpenAI API keys and ChatGPT or Codex sign-ins. Supported Chat Completions models keep prompt caches intact on updates, and the TUI shows live cache-hit rates and subagent spend.[#70836](https://github.com/anomalyco/opencode/pull/70836)\
[#70824](https://github.com/anomalyco/opencode/pull/70824)\
[#71264](https://github.com/anomalyco/opencode/pull/71264)

## [Browser Tab Mute Controls and Video Playback](https://opencode.ai/changelog/v2.6.0#v2.6.0-browser-tab-mute-controls-and-video-playback)

The built-in browser now runs in an isolated sandbox with H.264, AAC, and HEVC playback on macOS, Windows, and Linux, importing your Electron cookies on first start. Audible tabs show a speaker badge with one-click mute, and agent-opened pages start muted by default.[#70734](https://github.com/anomalyco/opencode/pull/70734)\
[#71091](https://github.com/anomalyco/opencode/pull/71091)

## [Smaller Delta Updates and AppImage Auto-Updates](https://opencode.ai/changelog/v2.6.0#v2.6.0-smaller-delta-updates-and-appimage-auto-updates)

Desktop updates now apply verified binary deltas instead of re-downloading the full app each release. Writable Linux AppImages and unpacked `.tar.zst` installs update in place, Linux builds target `glibc 2.31`, and Nix gains a native desktop package.[#70702](https://github.com/anomalyco/opencode/pull/70702)\
[#70588](https://github.com/anomalyco/opencode/pull/70588)

## [MCP Server Skills, Gateways, and Company Sign-In](https://opencode.ai/changelog/v2.6.0#v2.6.0-mcp-server-skills-gateways-and-company-sign-in)

Connected MCP servers now expose their own skills (`<server>:<skill>`) without a flag. LiteLLM, Kong AI Gateway, and company sign-in (`identities`) also ship on by default, alongside automatic model discovery for custom providers via `providers.<id>.discovery`.[#69563](https://github.com/anomalyco/opencode/pull/69563)\
[#70003](https://github.com/anomalyco/opencode/pull/70003)\
[#70099](https://github.com/anomalyco/opencode/pull/70099)\
[#71655](https://github.com/anomalyco/opencode/pull/71655)

## Breaking changes

### [Desktop: GUI plugins move to Psychoscript ahead of stable](https://opencode.ai/changelog/v2.6.0#v2.6.0-desktop-gui-plugins-move-to-psychoscript-ahead-of-stable)

OpenCode Desktop and the embedded Web UI now run on Rune instead of Electron and SolidJS. The `beta` desktop channel is retired; only **OpenCode** (`latest`) and **OpenCode Dev** (`dev`) publish.

- **GUI plugins moving to Psychoscript.** As GUI plugins approach their stable release, old Electron and legacy GUI plugins now run on Psychoscript instead of the Electron/SolidJS runtime, so existing GUI plugins will need an update (`server` and `tui` entrypoints keep working). We have no further plans to change the plugin runtime and plan to move GUI plugins to stable soon. Update imports from `@opencode/plugin/gui*` to `@opencode/plugin/gui-experimental/*` (note: `GET /api/plugin/gui` now returns local paths instead of `code`, so GUI plugins load from your local sidecar only).
- **Navigation layout and legacy views.** Top tabs remain the default, while the legacy sidebar, Inbox layout, old tab groups, and old organize/tab-grouping settings are removed. Switch between **Tabs** (Top or Side) and the new **Sidebar** list in **Settings → Preferences** (**Layout** and **Tab position**).
- **Web links open in your default browser.** Clicking a web link now opens your OS default browser instead of OpenCode's built-in browser, and **Settings → Browser → Open links in** is removed. Hold `Shift` while clicking—or right-click and choose **Open in OpenCode's browser**—to open a link inside OpenCode (plugin and agent opens still use the built-in browser).
- **Platforms and browser download.** Desktop requires macOS 13.0+, Windows 10 1803+, or Linux `glibc 2.31+`. When `browser` is enabled, Desktop downloads a ~134–186 MB browser engine in the background shortly after launch (paused on metered or Low Power connections on Windows and macOS, not Linux); disable `browser` to skip it.
- **Desktop environment variables.** `OPENCODE_DESKTOP_DISABLE_PROTOCOL_REGISTRATION`, `OPENCODE_DESKTOP_REMOTE_DEBUGGING_PORT`, `OPENCODE_DESKTOP_TEST_ROOT`, `OPENCODE_DESKTOP_USER_DATA`, `OPENCODE_DISABLE_EMBEDDED_WEB_UI`, and `OPENCODE_TEST_ONBOARDING` are removed. Use `OPENCODE_DISABLE_AUTOUPDATE` to opt out of updates and `OPENCODE_NO_LOCAL_SERVER` for remote-only mode.

[#70567](https://github.com/anomalyco/opencode/pull/70567)\
[#71136](https://github.com/anomalyco/opencode/pull/71136)\
[#70590](https://github.com/anomalyco/opencode/pull/70590)\
[#70591](https://github.com/anomalyco/opencode/pull/70591)\
[#71934](https://github.com/anomalyco/opencode/pull/71934)\
[#71992](https://github.com/anomalyco/opencode/pull/71992)\
[#71939](https://github.com/anomalyco/opencode/pull/71939)\
[#71700](https://github.com/anomalyco/opencode/pull/71700)

### [Web UI: newer browsers and cookie-free pairing are required](https://opencode.ai/changelog/v2.6.0#v2.6.0-web-ui-newer-browsers-and-cookie-free-pairing-are-required)

- **Newer browsers required.** The embedded `opencode serve` Web UI requires WebAssembly JSPI: Chrome or Edge 137+, Firefox 153+, Safari 27+, or iOS/iPadOS 27+ (all iPhone and iPad browsers). WebGPU is optional.
- **Re-pair browser sessions.** `opencode_session` cookies are no longer issued or accepted. `GET /auth/connect/:code` redirects browsers to `/#pair=<code>` without setting a cookie; API clients redeem with `Accept: application/json` and pass the token via `Authorization: Basic` (now enforcing `config.username`).
- **Custom reverse-proxy cache rules.** Reverse proxies work out of the box. Just keep the server's `Cache-Control` (`no-cache`) and `ETag` headers intact instead of forcing `immutable` caching on `app.js` and `app_bg.wasm`.
- **Desktop-only file previews.** In the embedded Web UI, Office and inline PDF previews are desktop-only for now (Desktop retains full support).

### [Nix: CLI flake package temporarily omits the embedded Web UI](https://opencode.ai/changelog/v2.6.0#v2.6.0-nix-cli-flake-package-temporarily-omits-the-embedded-web-ui)

Standard CLI builds (npm, Homebrew, AUR, the install script, and Desktop) still embed the Web UI. Only the Nix flake `opencode` package temporarily builds with `--skip-web-ui` until a dedicated Nix derivation compiles the Rust WebAssembly bundle (`packages/desktop/apps/web`). A native `packages.<system>.desktop` package (auto-updates disabled) replaces `nix/electron.nix`.

[#70588](https://github.com/anomalyco/opencode/pull/70588)

### [Core: default behavior and config changes](https://opencode.ai/changelog/v2.6.0#v2.6.0-core-default-behavior-and-config-changes)

- **Claude and GPT context limits.** Claude models above 432k now cap at `432,000` tokens across all providers, including Claude Agent subscriptions, auto-compacting near `367,200` to match Anthropic's default for 1M models. On direct OpenAI API keys, GPT-6.1+ Sol and Terra cap at `500,000` input tokens (matching Codex's default; long-context API rates still apply above 272k), older Sol and Terra cap at `272,000`, and other metered GPT models cap at their first catalog price-tier increase. Opt out with `"-opencode.provider.claude-context-caps"` or `"-opencode.provider.openai-context-caps"` in `plugins`, or set `limit.context`.
- **Console workspace config.** `model`, `default_agent`, `compaction`, `tool_output`, `media`, `warming`, and `agents` sent by OpenCode Console now apply automatically (user and project config still override them).
- **Timeouts.** Code automations no longer stop at 30 seconds by default; set an explicit `timeout` (for example `"30 seconds"`) where needed. Foreground `shell` tool calls cap their wait at 10 minutes before moving to the background.
- **Desktop settings, shortcuts, and TUI tabs.** **Default worktree destination** splits into **New sessions start in** and **Worktree**. On Windows and Linux, `Ctrl+G` is Find next (`Esc` stops a session) and `Alt+Home` opens Search sessions. TUI stores tabs and terminal selections per remote `--server` URL, so existing remote sessions start with fresh tabs.
- **Upgrades and CPU floor.** The updated Code Mode catalog causes a one-time prompt-cache miss on active sessions, and `tools.shell()` omits `shellID` and `pid`. SQLite migrations are forward-only, and the installer rejects Linux x64 CPUs missing `SSE4.2`+`POPCNT` and Intel Macs missing `AVX`.

[#69198](https://github.com/anomalyco/opencode/pull/69198)\
[#70839](https://github.com/anomalyco/opencode/pull/70839)\
[#71019](https://github.com/anomalyco/opencode/pull/71019)\
[#69595](https://github.com/anomalyco/opencode/pull/69595)\
[#70287](https://github.com/anomalyco/opencode/pull/70287)\
[#70779](https://github.com/anomalyco/opencode/pull/70779)\
[#70890](https://github.com/anomalyco/opencode/pull/70890)\
[#70027](https://github.com/anomalyco/opencode/pull/70027)

### [SDK: `@opencode/ai`, plugin host, and OpenTUI changes](https://opencode.ai/changelog/v2.6.0#v2.6.0-sdk-opencode-ai-plugin-host-and-opentui-changes)

- **\`@opencode/ai\` (library consumers only).** Consolidated errors under `AIError.*`, removed `ai.object` structured output, renamed Effect layers, removed `@opencode/ai/internal` and `@opencode/ai/providers/openai-compatible-responses`, made `LanguageModel` type-only (moving `Provider` to `@opencode/ai`), restricted `ai.text` to plain input, defaulted string tool results to text, and changed `TextPart.make` to take an object. See `packages/ai/CHANGELOG.md`.
- **Plugin host and OpenTUI.** `Host.Entrypoints.gui` is now `{ format: "psychoscript", manifest } | { format: "legacy-cjs", file }`. `@opentui/solid` removes unused `TextareaProps.onKeyPress` (use `onKeyDown`).

[#69774](https://github.com/anomalyco/opencode/pull/69774)\
[#71349](https://github.com/anomalyco/opencode/pull/71349)

## Improvements

- Core Add experimental Portkey (`experimental.portkey`) and Bifrost (`experimental.bifrost`) gateway providers, off by default.[#69096](https://github.com/anomalyco/opencode/pull/69096)
- Core Read Windows managed config from Group Policy at `HKLM\SOFTWARE\Policies\opencode`, outranking `ProgramData` and user or project config.[#69529](https://github.com/anomalyco/opencode/pull/69529)
- Core Expand OpenCode Console workspace config to set `model`, `default_agent`, `compaction`, `tool_output`, `media`, `warming`, and `agents` (stripping remote `allow` and `request` rules), and revoke the Console refresh token on logout.[#71019](https://github.com/anomalyco/opencode/pull/71019)
- Core Upgrade Code Mode: default `execute` strips erasable TypeScript annotations automatically, preserves `ArrayBuffer` values and all standard typed arrays, exposes `sessionID`, and can call offered direct tools via `tools.<name>(...)`. When `codemode_repl` or `full_codemode` is enabled (off by default in releases), add a real `globalThis` and resume suspended scripts across future updates.[#70955](https://github.com/anomalyco/opencode/pull/70955)\
  [#71308](https://github.com/anomalyco/opencode/pull/71308)
- Core Add experimental `POST /api/experimental/generate/speech` (xAI and OpenCode speech) and `POST /api/experimental/generate/transcription` (optional word or segment timestamps), plus custom and Console realtime voice providers.[#70112](https://github.com/anomalyco/opencode/pull/70112)\
  [#68726](https://github.com/anomalyco/opencode/pull/68726)
- Core Add Meta Muse Video 2 (`muse-video-2.0`) video generation, Google Interactions and DeepInfra image generation, and inline audio and video input across OpenAI, Chat Completions, Mistral, Meta, Amazon Bedrock, and Cohere.[#71956](https://github.com/anomalyco/opencode/pull/71956)\
  [#69944](https://github.com/anomalyco/opencode/pull/69944)\
  [#70188](https://github.com/anomalyco/opencode/pull/70188)
- Core Add Perplexity (`perplexity`) as a web search provider when a Perplexity API key is connected via `/connect` or `PERPLEXITY_API_KEY` (not Perplexity Agent keys; searches bill to your connected key).[#71435](https://github.com/anomalyco/opencode/pull/71435)\
  [@andrewmadson-pplx](https://github.com/andrewmadson-pplx)
- Core Improve project icon discovery (including `.icns` and Icon Composer SVGs) and show Google's Unpaid Services Terms during Google AI Ultra sign-in.[#69569](https://github.com/anomalyco/opencode/pull/69569)\
  [#69536](https://github.com/anomalyco/opencode/pull/69536)
- Core Add opt-in experimental flags (off by default in releases): `idle_compaction`, `subagent_join`, `codemode_wait`, `codemode_shell_timeout`, `session_asset`, `media_blob`, and `identity_status`.[#71266](https://github.com/anomalyco/opencode/pull/71266)
- Core Update bundled `@opencode/pty` to `0.6.1`, freeing pipes and threads from exited commands.[#70256](https://github.com/anomalyco/opencode/pull/70256)
- Terminal Enable OpenCode Go limit, access-refusal, and balance notices by default, showing reset times, plan names, and next-step actions.[#69619](https://github.com/anomalyco/opencode/pull/69619)
- Terminal List Claude Agent ahead of API key under Anthropic in `/connect`, show full wrapped plan notices during OAuth sign-in, and wrap clipped skill descriptions below the Skills list.[#70136](https://github.com/anomalyco/opencode/pull/70136)\
  [#71404](https://github.com/anomalyco/opencode/pull/71404)
- Terminal Upgrade OpenTUI to `0.9.18`, preventing WSLg clipboard crashes, improving focus reporting in Konsole, Zellij, and mosh, fixing Sixel images, reading terminal size when stdout is piped, and supporting `#` in project paths.[#71349](https://github.com/anomalyco/opencode/pull/71349)
- Terminal Add opt-in **Fold compactions** and **Terminal result badges** toggles under **Experiments**.[#70462](https://github.com/anomalyco/opencode/pull/70462)
- Desktop Upgrade Automations with a full-width workbench, full inline scripts and arguments, a session automations list in the **Details** side panel, and cleaner wake notices.[#70829](https://github.com/anomalyco/opencode/pull/70829)\
  [#71941](https://github.com/anomalyco/opencode/pull/71941)
- Desktop Open clicked web links in your OS default browser by default, with `Shift`+click or a right-click menu (**Open link**, **Open in OpenCode's browser**, **Copy link**) to use the built-in browser.[#71939](https://github.com/anomalyco/opencode/pull/71939)
- Desktop Make permission prompts more compact with action buttons below scrollable commands and scripts, **Allow always** as primary when a saved rule applies (with **Allow once** in the menu), and name, schedule, and script rows for automations.[#71526](https://github.com/anomalyco/opencode/pull/71526)
- Desktop In **Tabs** mode, drag any tab off the strip into a new window or into another window. Restore closed windows (up to the last 10, including tabs, panes, and unsent drafts) from the 8-second Undo toast or **Reopen closed window**, and reopen closed draft tabs (with attachments) for up to 7 days with `Cmd/Ctrl+Shift+T`.
- Desktop Open Desktop and Web straight into a restored tab or new draft, and open a new draft when closing the last tab (`Cmd+B` or `Alt+Home` opens Search sessions). Cache the last 30 viewed sessions for instant offline reading, including after a restart.[#71475](https://github.com/anomalyco/opencode/pull/71475)
- Desktop Add integrated local Hex voice dictation (`⇧⌘M` / `Ctrl+Shift+M`, toggle or hold-to-talk) with live text streaming above the composer and timeout recovery. The mic button stays hidden and the shortcut does nothing when Hex is missing; on Windows, an installed Hex auto-launches when clicked.[#71204](https://github.com/anomalyco/opencode/pull/71204)\
  [#71994](https://github.com/anomalyco/opencode/pull/71994)
- Desktop Move Word, Excel, and PowerPoint previews to a lazy-downloaded native GPU renderer, add safe zero-script HTML previews, and replace the terminal emulator with native Ghostty-VT (configurable leader key, Side or Bottom placement, Option-as-Meta, and opt-in Windows shell command marks).
- Desktop Add the `packages.<system>.desktop` Nix flake package and fix Nix build and runtime packaging.[#70588](https://github.com/anomalyco/opencode/pull/70588)\
  [#70251](https://github.com/anomalyco/opencode/pull/70251)\
  [@jerome-benoit](https://github.com/jerome-benoit)
- Desktop Add **Settings → Notifications → Message previews** (on by default) to show single-line reply and error previews; turn it off to hide details and quick-allow buttons while screen-sharing.[#70818](https://github.com/anomalyco/opencode/pull/70818)
- Desktop Add **Settings → General → Close to system tray** on Windows (off by default).[#71692](https://github.com/anomalyco/opencode/pull/71692)
- Desktop Overhaul the **Context** panel with a proportional usage map, growth strip, source breakdown, raw-context viewer, and JSON export.
- Desktop Render fenced `ui` code blocks in replies as themed, read-only layout mockups; disable the `rune-ui` plugin for raw code blocks.
- Desktop Add **Settings → Appearance → Renderer** (`Automatic`, `GPU`, `CPU`), **Text rendering** modes (Windfoil default on Windows and Linux; CoreText antialiased default on macOS), and a **Cycle text rendering** command.
- Desktop Open or reveal files from inline diffs, quote selected text from Markdown previews, click anywhere on images or Mermaid diagrams to open the lightbox, and adjust Files-panel video playback speed (`0.25×–2×`).[#71845](https://github.com/anomalyco/opencode/pull/71845)\
  [#71808](https://github.com/anomalyco/opencode/pull/71808)
- Desktop Hover prompts for send time and **Copy** / **Fork** / **Undo**, follow "Forked from" links, spot unsent drafts in the sidebar, see what a session is waiting for, track running image and video jobs in the activity capsule, see results and errors first in Execute cards, and start Find at the first visible match (`⌘G` / `⌘⇧G`).[#71514](https://github.com/anomalyco/opencode/pull/71514)\
  [#71654](https://github.com/anomalyco/opencode/pull/71654)
- Desktop Add `/cd`, `/pair`, and `/feedback` slash commands, inline audio paste, Markdown in user messages, mark as read/unread, back/forward history buttons, drag-to-reorder favorite models, send-without-scrolling (`Ctrl+Enter` on macOS, `Alt+Shift+Enter` elsewhere), `--no-local-server`, and `--read-only`.[#71601](https://github.com/anomalyco/opencode/pull/71601)
- Desktop Add **Smooth timeline** (on by default on hardware GPUs) and opt-in toggles under **Settings → Experimental**: **Styled menus** (on by default on macOS), **Snooze tabs**, **High-readability timeline**, **Timeline icon tiles**, **Find previews**, **Sources**, **Model favorites**, **Media in the timeline** (with `/media` and inline chat-video fullscreen when `session_asset` is also enabled), and project-less sessions (`no_project`).[#71507](https://github.com/anomalyco/opencode/pull/71507)\
  [#71430](https://github.com/anomalyco/opencode/pull/71430)
- Desktop Note on experimental desktop items: the experimental MCP Apps plugin is not yet ported to Rune and will return soon, and **New Code Mode timeline** now defaults to on (still toggleable under **Settings → Experimental**).
- SDK Add generated client methods for `experimental.generate.speech`, `experimental.generate.transcription`, `experimental.automation.update`, `experimental.session.asset`, and `experimental.location.scratch`, plus optional `files` and `skills` on `session.generate`.[#70112](https://github.com/anomalyco/opencode/pull/70112)\
  [#71141](https://github.com/anomalyco/opencode/pull/71141)
- SDK Add `Api.make`, `await using` (`Symbol.asyncDispose`) on Promise clients, Effect `Duration.Input`, opt-in `async` tool calling, OpenAI `videoRead()`, and pooled WebSockets in `@opencode/ai`.[#69747](https://github.com/anomalyco/opencode/pull/69747)\
  [#69239](https://github.com/anomalyco/opencode/pull/69239)
- Extensions Replace `@opencode/plugin/gui*` with Psychoscript authoring types under `@opencode/plugin/gui-experimental/*` and `plugin.toml` manifest support with GUI-only reloads; legacy GUI bundles log a warning while `server` and `tui` keep loading.[#70590](https://github.com/anomalyco/opencode/pull/70590)
- Extensions Add the `experimental.step` session hook, expose `experimental.generate.transcription` to Promise plugins, and add optional `notice` support to OAuth authorization results.[#70824](https://github.com/anomalyco/opencode/pull/70824)\
  [#68726](https://github.com/anomalyco/opencode/pull/68726)
- Extensions Group the VS Code extension's commands under the `OpenCode` category in the Command Palette.[#71396](https://github.com/anomalyco/opencode/pull/71396)

## Fixes

- Core **Security:** Strip custom headers when credentialed media downloads redirect to a different origin.[#70088](https://github.com/anomalyco/opencode/pull/70088)
- Core Drop provider-specific state (item IDs, encrypted reasoning, signatures) when continuing a session under a different account.[#69851](https://github.com/anomalyco/opencode/pull/69851)
- Core Skip automatic Git snapshotting when the workspace is `$HOME`, the filesystem root, or contains OpenCode's data directory, preventing hangs on dotfiles repos.[#69455](https://github.com/anomalyco/opencode/pull/69455)
- Core Pass company identity tokens to Azure and Vertex, keep Azure listed after sign-in, drop LiteLLM models on sign-out, update MCP sign-in on identity changes, and wait for plugins before CLI logout so revoke hooks run.[#70208](https://github.com/anomalyco/opencode/pull/70208)\
  [#70935](https://github.com/anomalyco/opencode/pull/70935)
- Core Enable prompt caching for Claude on Microsoft Foundry (Azure), preserve caches on the final max-steps call, and fix cache pricing, markers on tool-call and media parts, and MCP schema ordering.[#70548](https://github.com/anomalyco/opencode/pull/70548)\
  [#70023](https://github.com/anomalyco/opencode/pull/70023)
- Core Stream raw Open Responses reasoning deltas live, fixing delayed reasoning on vLLM, Alibaba, MiniMax, and Bedrock Mantle.[#70344](https://github.com/anomalyco/opencode/pull/70344)\
  [@xpc123](https://github.com/xpc123)
- Core Keep Git diff context below Windows' 32-bit overflow so nearby hunk merges stop printing the entire file.[#70516](https://github.com/anomalyco/opencode/pull/70516)\
  [@Dexaroz](https://github.com/Dexaroz)
- Core Stop claiming the automation leader lease when `automations: false` so disabled processes do not block due runs.[#68839](https://github.com/anomalyco/opencode/pull/68839)\
  [@S1lence13](https://github.com/S1lence13)
- Core Send OpenCode's `User-Agent` header on all AI HTTP requests.[#69058](https://github.com/anomalyco/opencode/pull/69058)\
  [#69584](https://github.com/anomalyco/opencode/pull/69584)\
  [@markmcd](https://github.com/markmcd)
- Core Stop cancelling one `agent()` call in Code Mode from cancelling its siblings, list completed tool calls on script failure, and prefer structured MCP errors.[#71173](https://github.com/anomalyco/opencode/pull/71173)
- Core Stop retrying queued image and transcription jobs once polling starts (preventing double-billing), cancel queued jobs on abort, resume video jobs after restarts, match saved image extensions to MIME types, and improve Gemini, xAI, and MiniMax failure reporting.[#70299](https://github.com/anomalyco/opencode/pull/70299)\
  [#71647](https://github.com/anomalyco/opencode/pull/71647)
- Core Stop truncating MCP tool descriptions at 2,048 characters, reconnect remote MCP servers returning `404` during restarts, keep text parts alongside media in `read_mcp_resource`, and prefix Claude Agent model labels with `Claude`.[#71009](https://github.com/anomalyco/opencode/pull/71009)\
  [#70207](https://github.com/anomalyco/opencode/pull/70207)
- Core Fix provider edge cases: OpenRouter reasoning replay across tool calls, corrupt cached model catalog recovery, OpenAI subscription modalities, Google and Vertex error arrays, Cohere error and timeout streams, empty `tool_choice` on Responses routes, blank Bedrock text blocks, and speech `language` forwarding.[#71261](https://github.com/anomalyco/opencode/pull/71261)\
  [#70271](https://github.com/anomalyco/opencode/pull/70271)
- Core Improve automation reliability: isolate stuck runs, notify owning sessions on auto-pause, move automations with their directory across projects, and skip reauthorization when trigger and action are unchanged.[#68471](https://github.com/anomalyco/opencode/pull/68471)
- Core Stop retrying permanent TLS certificate errors (hinting at `NODE_EXTRA_CA_CERTS`), fix `opencode run --session` waiting on unrelated child sessions, preserve V1 session history on upgrade, match equivalent Unicode in patch context, replace existing plugin versions on `plugin add`, and prefer local plugins in nested Git worktrees.[#70010](https://github.com/anomalyco/opencode/pull/70010)\
  [#70892](https://github.com/anomalyco/opencode/pull/70892)
- Terminal Keep pinned sessions and `<leader>1–9` slots beyond the first 50 sessions visible after restart.[#71012](https://github.com/anomalyco/opencode/pull/71012)\
  [@OpeOginni](https://github.com/OpeOginni)
- Terminal Preserve stashed prompts across concurrent terminals and isolate tabs and terminal selections per remote `--server` URL.[#70886](https://github.com/anomalyco/opencode/pull/70886)
- Terminal Wait for the target session before mounting with `--continue`, page older prompts in the timeline dialog, and fall back to raw source instead of closing when Mermaid layout fails.[#71300](https://github.com/anomalyco/opencode/pull/71300)\
  [#71250](https://github.com/anomalyco/opencode/pull/71250)
- Terminal Enter shell mode only when `!` is typed into an empty prompt, complete nested files in `@alias/` references, and preserve URL hostnames in collapsed `execute` calls.[#71150](https://github.com/anomalyco/opencode/pull/71150)
- Terminal Keep the `system` theme paste chip readable, keep the last valid `cli.json` on reload errors, show a loading state during gateway discovery, cancel OAuth when status polling fails, make the `ctrl+b` background hint appear and respond to clicks on running scripts, stop showing reset times on free-tier limits, auto-select region-allowed Go models after subscribing, and republish the theme JSON schemas on `opencode.ai`.[#70223](https://github.com/anomalyco/opencode/pull/70223)\
  [#69714](https://github.com/anomalyco/opencode/pull/69714)\
  [#70967](https://github.com/anomalyco/opencode/pull/70967)\
  [#70524](https://github.com/anomalyco/opencode/pull/70524)
- Desktop Isolate multi-server state (tabs, drafts, terminals, MCP servers, browser tabs, review diffs, and composer secrets) per server, fix `*.localhost` and dual-stack routing, and redact credentials from server labels.[#71910](https://github.com/anomalyco/opencode/pull/71910)
- Desktop Disable desktop auto-updates on Nix installs and when `OPENCODE_DISABLE_AUTOUPDATE` is set, and add Nushell login-shell environment probing.[#71700](https://github.com/anomalyco/opencode/pull/71700)
- Desktop Keep sessions with running background scripts or non-persistent shells marked as active instead of idle.[#67536](https://github.com/anomalyco/opencode/pull/67536)
- Desktop Stop showing misleading reset times on free-tier limit messages.[#70967](https://github.com/anomalyco/opencode/pull/70967)
- SDK Wait the full 11.5-second shutdown deadline before forcing a stop in `@opencode/client`, and add a troubleshooting link on unsupported-CPU crashes.[#69720](https://github.com/anomalyco/opencode/pull/69720)
- SDK Send 20-second keepalive frames on idle persistent terminal WebSockets so reverse proxies do not drop quiet terminals, resolve voice discovery in the request's workspace location, and return `409 Conflict` from experimental `DELETE /api/experimental/blob/:blobID` while a blob is still referenced by a session.[#70302](https://github.com/anomalyco/opencode/pull/70302)\
  [#67909](https://github.com/anomalyco/opencode/pull/67909)
- Extensions Translate `Session.NotFoundError` to the public error matching `isSessionNotFoundError` for Promise plugins, and forward `context.signal` to Promise tools.[#70874](https://github.com/anomalyco/opencode/pull/70874)

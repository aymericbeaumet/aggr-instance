---
title: 'ChromaType: Syntax Highlighting Baked into the Font'
link: https://paulirish.github.io/chromatype/
source: hnrss-org
published: 2026-12-23T00:25:44Z
updated: 2026-12-23T00:25:44Z
first_seen: 2026-12-24T17:38:59.493566517Z
authors:
- paulirish
content: extracted
html: 2026-12-23-chromatype-syntax-highlighting-baked-into-the-font.html
remote_preview:
  url: https://paulirish.github.io/chromatype/og-image.png?v=2
  alt: ChromaType preview showing TypeScript syntax highlighted natively in a dark code block via OpenType COLR and GSUB
---

Completely dynamic, too! How? The OpenType spec is ***amazing***. (More on the [how below](https://paulirish.github.io/chromatype/#how-it-works)). We patch monospace fonts with OpenType color and shaping rules so your `<pre>`, `<code>`, and `<textarea>` elements highlight on their own. (No JS or `<span>`s needed).

Font

Drop .ttf/.woff2

Theme

Custom color themes

Use the `@paulirish/chromatype` package to bake any palette into `CPAL` v1, or override colors directly in CSS with `@font-palette-values`.

```
patchFont(bytes, {
  darkColors: { kw: "#ff7b72", str: "#7ee787" },
  lightColors: { kw: "#cf222e", str: "#116329" },
});
```

```css
@font-palette-values --custom {
  font-family: "Inconsolata Chroma";
  base-palette: 0; /* 0 dark, 1 light */
  override-colors: 2 #c792ea, 4 #82aaff;
}
```

Palette indices: `0` comment · `1` string · `2` keyword · `3` number · `4` fn · `5` type · `6` operator · `7` decorator.

Languages

Click to switch · + to bake in

 Psst.. type in this editable `<textarea>`!

 Patching… 100% clientside. Both Light & Dark palettes are baked in.

## Using it

Above, pick a font, theme, and languages, or drop in your own .ttf or .woff2. Then, add the patched .woff2 next to your stylesheet and wire `font-palette` to `prefers-color-scheme`. This is our recommended CSS setup, but feel free to adapt. Any extra languages you added turn on per block with `ss01`..`ss06`.

Want to re-theme a font in 0ms without rebuilding it? Can do. (CSS is so rad these days.) Check the [override guide in the README ↗](https://github.com/paulirish/chromatype#instant-re-theming-with-font-palette-values).

FYI: if your CSS reset sets `font-variant-ligatures: none`, keep `font-feature-settings: "calt" 1` on code blocks (and `"calt" 0` inside `@media (forced-colors: active)`). On editable `<textarea>`s, add `spellcheck="false"` so spellcheck squiggles don't split shaping runs.

(yeah, this snippet is highlighted via ChromaType)

## Should you use this?

**Good fit:** you're already shipping a monospace webfont (1 language is ~0 to +8 KB WOFF2; all 7 is +14 to +24 KB), you want zero runtime JS and zero DOM spans, or you want live highlighting inside a native `<textarea>`.

**Skip it if:** you stick with system monospace and watch every KB ([MicroLighter](https://github.com/davatron5000/microlighter) is ~4 KB brotli), or you need dozens of languages and exact multi-line parsing ([@pierre/highlights](https://diffs.com/docs#highlights) or [Prism](https://prismjs.com/)).

| Approach                           | Wire (compressed)                  | Main thread (200L) | Textarea |
| ---------------------------------- | ---------------------------------- | ------------------ | -------- |
| \~0–8 KB +14–24 KB (7 langs)       | \~15ms shaping, 0 spans            | Yes                |          |
| \~45–155 KB +14–24 KB (7 langs)    | \~15ms shaping, 0 spans            | Yes                |          |
| 0 B JS +<1 KB HTML                 | ~10ms parse + layout (~1.2k spans) | No                 |          |
| \~4 KB \~6–8 KB (7 langs)          | \~11ms \~3ms JS + layout/paint     | No                 |          |
| \~5 KB \~11–12 KB (7 langs)        | \~15ms \~4ms JS + layout/paint     | No                 |          |
| \~27 KB \~45 KB (7 langs)          | \~10ms +~3–11ms init               | No                 |          |
| ~150–200 KB \~190–245 KB (7 langs) | \~27ms Wasm + layout/paint         | No                 |          |
| \~840 KB WOFF2 (all langs)         | \~330ms shaping (+~50ms decode)    | Yes                |          |

### The main-thread tradeoff

OpenType shaping runs synchronously on the main thread during Layout (HarfBuzz in Chrome/Firefox, CoreText in Safari). You skip keeping ~1,200+ extra DOM nodes around for later style recalcs, though on slower phones a 200-line block is still a ~50ms+ task. Pair long `<pre>` pages with `content-visibility: auto` + `contain-intrinsic-size` and you're good.

### What about Geist Mono Highlight?

Funny timing: while I was building this, Shu Ding at Vercel Labs shipped [Geist Mono Highlight](https://geist-mono-highlight.vercel.app/) on Dec 21, 2026 (literally the day before). Wildly different bet in the same OpenType space: instead of per-language grammars, they trained a tiny neural word-classifier (`gpu-lexer`) and compiled it straight into ~3,600 GSUB lookups and ~48k glyphs inside Geist Mono (plus a slick `THME` variable axis for themes). It guesses colors for almost any language without a picker, which is genuinely fascinating.

## How it works

Just OpenType color and substitution tables running inside the browser's text shaper (no runtime tokenizer, no `<span>` tree). Nerdy [compiler deep-dive ↗](https://github.com/paulirish/chromatype/blob/main/docs/how-it-works.md).

If this all feels familiar, you probably saw Heikki Lotvonen's [Font with Built-In Syntax Highlighting](https://blog.glyphdrawing.club/font-with-built-in-syntax-highlighting/) from Aug 2024 ([GitHub](https://github.com/hlotvonen/FontWithASyntaxHighlighter)). This turns that idea into a clientside compiler for any monospace font. Also worth checking out: [MicroLighter](https://github.com/davatron5000/microlighter).

### Color without duplicating glyphs

[Empty COLR glyphs](https://github.com/paulirish/chromatype/blob/main/src/colr-cpal.ts) point right back at your font's existing outlines, with Dark (palette 0) and Light (palette 1) in one CPAL table. Since `cmap` and the backing text stay untouched, copy-paste, Ctrl+F, and screen readers work just like plain text.

### A tiny lexer inside GSUB

Each language compiles from an [OpenType grammar IR](https://github.com/paulirish/chromatype/blob/main/src/grammar/ir.ts) into [contextual substitution lookups](https://github.com/paulirish/chromatype/blob/main/src/gsub-compiler.ts) that run inside the text shaper during layout, scanning comments, strings, numbers, keywords, types, and calls (`calt` for the default language, `ss01`..`ss06` for any extra languages you bake in). Everything is purely declarative OpenType tables (no HarfBuzz Wasm or executable code), and every output passes browser OTS (OpenType Sanitizer).

### Where it works

COLR and `font-palette` work across Chrome/Edge 101+, Firefox 107+, and Safari 15.4+ (the CSS snippet above uses modern `light-dark()`) in `<pre>`, `<code>`, and live `<textarea>`. Grab the `.ttf` (via `▾`) for local desktop apps (Word, Notepad, Firefox `userContent.css`); skip it for terminals or IDEs though (they mostly ignore COLR or want ANSI).

### Rough edges

OpenType shapes one visual line at a time, so multi-line `/* ... */` comments and multi-line strings/templates reset at line breaks (including soft-wrapped lines), and missing glyphs that trigger OS font fallback (like emoji/CJK) can split the rest of that line's run. Only .ttf / .woff2 for now (no .otf yet), source coding ligatures get replaced while highlighting is on, and check Reserved Font Names (OFL) or commercial EULAs before redistributing patched fonts.

## How accurate is it?

Most font-based highlighters hand-tune rules for a small demo. Here, each language is a [single-pass OpenType state machine](https://github.com/paulirish/chromatype/tree/main/src/grammar/languages) [hill-climbed in HarfBuzz](https://github.com/paulirish/chromatype/blob/main/scripts/benchmark.ts) against a real tokenizer: TypeScript's `ts.createScanner` for TS/JS, and [@pierre/highlights](https://diffs.com/docs#highlights) (mapping its 75 grammar token types into our 8 color slots) for the other six.

Single-line accuracy hits **99.2% to 100%** on real-world test files with 0 monospace width errors. Beyond OpenType's newline reset, here's what each grammar skips.

| Language                  | Token acc                                                     | Unsupported syntax |
| ------------------------- | ------------------------------------------------------------- | ------------------ |
| 99.7% ts.createScanner    | Regex literals (`/…/g`), nested `{}` in `${…}`, JSX tags      |                    |
| 100.0% @pierre/highlights | JSONC / JSON5 comments, distinct colors for keys vs values    |                    |
| 99.9% @pierre/highlights  | Embedded `<script>`/`<style>` languages, standalone `>` lines |                    |
| 99.9% @pierre/highlights  | Nested `{}` in f-strings, 1-letter type vars (`T`)            |                    |
| 100.0% @pierre/highlights | Deeply nested selectors without `&`                           |                    |
| 99.4% @pierre/highlights  | Dialect extensions (PL/pgSQL, `$$` dollar-quotes)             |                    |
| 99.2% @pierre/highlights  | Heredocs (`<<EOF`), nested `"$(…)"` command substitution      |                    |

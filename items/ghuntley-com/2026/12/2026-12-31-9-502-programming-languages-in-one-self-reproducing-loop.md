---
title: 9,502 programming languages in one self-reproducing loop
link: https://ghuntley.com/quine/
source: ghuntley-com
published: 2026-12-31T13:54:38Z
updated: 2026-12-31T13:54:38Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- Geoffrey Huntley
labels:
- ai
summary: 'I built a 9,502-language quine relay running offline inside Wasmer Wasm sandboxes. More than a world record, it proves something bigger: LLMs can program in every programming language that exists right now.'
content: extracted
html: 2026-12-31-9-502-programming-languages-in-one-self-reproducing-loop.html
remote_preview:
  url: https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2026/12/og-preview.png
---

Pull up a chair, because I've done something a little delulu over New Year's.

If you don't know what a quine relay is, here's how it works. You write a program in language `A`. When you run it, it prints a valid program in language `B`. Run that, and it prints a valid program in language `C`. Keep going down the chain until you hit the very last language, and when you run that one, it prints the exact byte-for-byte original language `A` program you started with. Round and round forever.

The previous world record was Yusuke Endoh's legendary [`mame/quine-relay`](https://github.com/mame/quine-relay?ref=ghuntley.com), which chained together 128 languages.

Today I'm releasing Blood Ouroboros. It chains 9,502 programming languages into a single 13.29 MiB `Blood` file, roughly 74x larger than the old record, running strictly via `stdout` to `stdin` inside offline Wasmer 7.6.0 WebAssembly sandboxes.

Here's the 30-second announcement video, rendered in pure Blood.

0:00

/0:30

30s trailer rendered in pure blood

![](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2026/12/og-preview.png)

If you want to skip straight to watching your browser sweat, the live interactive visualiser is up at [labs.ghuntley.com/art/quine](https://labs.ghuntley.com/art/quine/?ref=ghuntley.com) and the full source code is on GitHub at [github.com/ghuntley/blood-ouroboros](https://github.com/ghuntley/blood-ouroboros?ref=ghuntley.com).

When you open the labs site, it immediately starts pulling down and compiling real WebAssembly runtimes right inside your browser, wrapped in a C64 demoscene visualiser with global mouse parallax, fullscreen mode (`F`), an `htop`/`btop` telemetry panel, and a click-to-inspect syntax explorer for all 9,502 languages.

![click any language to inspect the stage source](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2026/12/final_step_60.png)\
Click any language in the directory or sidebar and you get the real stage syntax, expected stdout, and a live in-browser Wasm compile probe.

## what this actually proves

Right, unburying the lede. This is a bit of fun art for the new year, sure, and I wanted to do a proper world-record demo. But a much bigger point is hiding inside it.

Every week someone pops up saying "yeah, sure, coding agents can write Python and TypeScript and maybe Rust, but they fall apart the moment you throw an obscure language at them." Yeah, no. That isn't true anymore.

To build this ring, I swept more than 52,910 candidate languages from Esolangs, PLDB, Rosetta Code, GitHub, and language catalogues under strict eligibility rules:

> real, distinct, publicly documented programming languages, with no aliases, no markup or data formats, and no invented toy names.

I pushed until an agent swarm hit empirical saturation, meaning we've essentially exhausted the pool of publicly documented programming languages ever created.

And the LLM swarm wrote, adapted, debugged, optimised, and wired working code in all 9,502 of them. Everything from `Blood`, `Rust`, `COBOL`, and `Lua` down to `Brainfuck`, `Piet`, esoteric stack machines, obscure Lisp dialects, retro BASICs, assembly targets, and languages whose entire footprint on the internet is a single archived README.

![live wasm downloads and btop telemetry on labs.ghuntley.com/art/quine](https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2026/12/final_step_82.png)\
live wasm downloads and btop telemetry on labs.ghuntley.com/art/quine

So let's call it plainly:

> LLMs can now program in all programming languages that exist in the world right now.

I've been banging this drum in talks all year about developer identity. Are you a .NET developer? A Golang developer? A Python developer? It doesn't matter anymore. Syntax was never the moat people thought it was, and it definitely isn't the bottleneck now.

The bottleneck is the loop and the back-pressure. Give an agent a real offline sandbox, real byte-exact feedback, and let it chew on the problem until the output matches to the last byte, and it will write working software in languages almost no living human has ever touched.

## run it yourself

Everything is open on GitHub at [github.com/ghuntley/blood-ouroboros](https://github.com/ghuntley/blood-ouroboros?ref=ghuntley.com): `full.blood`, `core.blood`, all 5,010 Python stage and builder scripts, all 89 anchors, the pure `Blood 0.0.24` trailer sources, the WebGL2 frontend, and a self-contained `Dockerfile` bundling Python 3.12, Wasmer 7.6.0, all 1,277 Wasm runtimes, and the tools.

```bash
docker build -t blood-ouroboros .
docker run --rm -p 8764:8764 blood-ouroboros
```

Or if you just want the frontend without Docker:

```bash
python3 web/tools/serve.py 8764
```

Give the live site a spin at [labs.ghuntley.com/art/quine](https://labs.ghuntley.com/art/quine/?ref=ghuntley.com) (hit `F` for fullscreen) and watch your CPU earn its keep. Happy New Year 2027 🍻

ps. socials

> 🐍 HAPPY NEW YEAR 🐍
>
> This is the largest quine relay known to man, a world record, and it runs in your browser. [https://t.co/V5UmnumANP](https://t.co/V5UmnumANP?ref=ghuntley.com)
>
> I built a single file in 🩸 that writes a program in Language 2, which writes a program in Language 3, which writes Language 4… chaining… [pic.twitter.com/eA6DIIxLJf](https://t.co/eA6DIIxLJf?ref=ghuntley.com)
>
> — geoff (@GeoffreyHuntley) [December 31, 2026](https://x.com/GeoffreyHuntley/status/2138617417710588031?ref_src=twsrc%5Etfw&ref=ghuntley.com)

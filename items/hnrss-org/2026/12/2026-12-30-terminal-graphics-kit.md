---
title: Terminal Graphics Kit
link: https://www.tgk.dev/
source: hnrss-org
published: 2026-12-30T19:51:05Z
updated: 2026-12-30T19:51:05Z
first_seen: 2026-12-31T01:54:08.833700093Z
authors:
- Rezo
content: extracted
html: 2026-12-30-terminal-graphics-kit.html
remote_preview:
  url: https://www.tgk.dev/og.png
  alt: The tgk logo and the words Terminal Graphics Kit
---

Interactive graphics in your terminal. Pushing pixels into deep monospace.

Don’t tell me.\
 Claude, show me.
---

`/plugin install tgk --marketplace terminal-graphics/tgk-claude`

View source on GitHub

Requires Claude Code 2.1.339 or later.

Just ask.

- Benchmark the three parsers and chart the results.
- Show me a few layout options for the settings page on the local dev server.
- Trace the request flow and show it as a diagram.
- Plot the training loss from runs/latest/metrics.jsonl and keep it updating live.

- ### Every chart type

  Line charts, candlesticks, Sankey diagrams, heatmaps, word clouds, and more.

- ### Live web previews

  Local dev servers, public URLs, and pages Claude writes on the fly. Hot reload shows up as you work.

- ### Diagrams and images

  SVG diagrams, images, and animations render crisply at Retina resolution.

- ### Live data

  Claude updates charts in place or streams metrics from a JSON Lines file as they arrive.

## Every chart in Apache ECharts.

Built in for the shell, coding agents, and your own apps.

## Make something nice for the terminal.

tgk is a Rust library for developers who love the terminal and want to build graphical apps and utilities of their own. Mix native text with web UI or wgpu graphics, and bring charts, soft panels, and smooth motion right into the shell.

This legally mandated TODO app is a hybrid: the terminal draws the text, tgk the graphics using the wgpu backend.

src/main.rs

```rust
use tgk::ladybird::{LadybirdOptions, LadybirdRenderer};
use tgk::{App, DisplayMode, Options, Step, SurfaceOptions};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Load a page in tgk's out-of-process Ladybird renderer.
    let renderer = LadybirdRenderer::new(&LadybirdOptions::new())?;
    renderer.page().navigate("http://localhost:5173")?;

    // Show it full screen and send mouse and keyboard input to the page.
    let mut app = App::open(Options::default())?;
    app.add_surface(
        DisplayMode::Fullscreen { chrome_rows: 1 },
        SurfaceOptions::default().interactive(true),
        Some(Box::new(renderer)),
    )?;

    while !matches!(app.next(None)?, Step::Exit(_)) {}
    app.close()?;
    Ok(())
}
```

```rust
use tgk::{App, DisplayMode, Event, Options, Step, SurfaceOptions, TextStyle};
use tgk_wgpu::{Gpu, GpuCanvas};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Render into a full-screen wgpu texture behind the terminal text.
    let gpu = Gpu::new()?;
    let mut app = App::open(Options::default())?;
    let mut canvas = GpuCanvas::new(
        &mut app,
        &gpu.device,
        &gpu.queue,
        DisplayMode::Fullscreen { chrome_rows: 0 },
        SurfaceOptions::default(),
    )?;
    app.request_redraw(canvas.surface())?;

    while let Step::Event(event) = app.next(None)? {
        if let Event::Redraw(_) = event {
            // Record your render passes, then print text over them.
            let frame = canvas.frame(&app)?;
            let commands = draw(&gpu, &frame.view);
            let title = TextStyle::new().bold();
            app.text().print(2, 1, "Hello from wgpu", title);
            canvas.present(&mut app, frame, [commands])?;
        }
    }
    app.close()?;
    Ok(())
}
```

- ### Draw over, under, and around your terminal text

  Place graphics behind text, float them on top, or give them a region beside your UI.

- ### Render with web tech or wgpu

  Show web pages, charts, and WebGL with Ladybird, render on the GPU with wgpu, or push your own RGBA pixels.

- ### Redraw only when needed

  tgk paces frames to the terminal and sends only changed pixels, so an idle app uses no CPU.

- ### Leave the terminal to tgk

  tgk handles capability probing, raw mode, and all input. It restores the terminal on exit, even after a panic.

[Building with the tgk library](https://github.com/terminal-graphics/tgk#building-with-the-tgk-library)\
[Rendering with wgpu](https://github.com/terminal-graphics/tgk/blob/main/docs/wgpu.md)

![](https://www.tgk.dev/_astro/logo-navy.BVfWC7H9.svg)

## Bring graphics to your terminal.

Free for macOS and Linux.

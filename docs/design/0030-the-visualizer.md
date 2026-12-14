# 0030 The visualizer

Status: accepted

## Context

devlato asked for visualizations of the class that Windows Media Player and Winamp had in the 2000s, the best of their
time. The picture is one that the music drives, in a window, full screen, and in Infinite Radio's player. A first
attempt drew three kinds of oscilloscope, and devlato turned it down. Winamp's best visualizer was MilkDrop 2 (Ryan
Geiss, Nullsoft). A MilkDrop picture feeds each frame back into the next one through a warp mesh that zooms, rotates and
bends it. Expressions that the bass, the middle and the treble drive move the mesh, waves and shapes draw into it, and
shaders compose it. A preset is a small text file of those expressions and shaders, and thousands of them exist.

Lactea (Gianluca Boiano, MIT OR Apache-2.0) is MilkDrop 2's engine in Rust on wgpu. It has the expressions, the warp,
the waves, the shapes, the shaders (HLSL translated to WGSL) and the soft cut between presets. A test on a Mac before
this record loaded 44 of 44 presets. 40 looked as MilkDrop draws them, and the median frame took 2.65 ms at 960 × 540.
But Lactea also re-expresses two parts of projectM, whose code is LGPL-2.1: its six transition shaders and its main
waveform. ludwie may become a closed product, so neither can ship.

## Decision

- **The engine**: ludwie vendors Lactea 0.2.2 as `crates/lactea`, without the parts derived from projectM.
  `crates/lactea/NOTICE` lists every change. The projectM compatibility mode goes, so MilkDrop 2 is the default and the
  only mode besides MilkDrop 3's detection. A soft cut is MilkDrop 2's own per-vertex blend. The main waveform is the
  port of MilkDrop 2's `DrawWave`.
- **ludwie's side**: `crates/ludwie-viz` wraps the engine. It shows a preset, hears the song's samples, draws a
  frame into a texture of its own and reads the frame back. The studio's window is OpenGL (eframe's glow), so the studio
  draws on a wgpu device of its own, on a thread of the visualizer's own, which hands each frame back a frame late. The
  studio copies it into an egui texture, about 1.8 ms a frame at 720p. A later switch of eframe to wgpu would drop the
  copy. The device's errors that nothing catches go to the visualizer (`ludwie_viz::Watch`), not to wgpu's own handler,
  which would end the whole app; a lost device is made again.
- **In a browser**: the visualizer is a Web Worker of its own (`crates/ludwie-viz-web`), as the demo's engine and its
  voice are. A page loads it the first time the visualizer opens, so the web studio's download does not grow. It draws
  with WebGPU off the page's thread. A browser's GPU answers a readback in its own time, so the worker copies each frame
  into one of two buffers and takes the newest one that has come back (`ludwie_viz::Readback`), a frame or two late.
  Every frame passes the flash limiter (`ludwie_viz::flash`: WCAG 2.3.1's general and red flash thresholds, no more
  than three flashes in any second over more than a quarter of a 10° field of view, the field measured from the
  screen's height) before it shows, and the limiter needs the frame's pixels: so Infinite Radio's page puts each frame
  into a 2D canvas that it hands the worker, not a WebGPU canvas. A browser without WebGPU is told so in words.
- **Presets**: the classic presets carry no licence, so ludwie ships presets of its own, written with the classics'
  techniques. Adding a person's own `.milk` presets is a later step. Ryan Geiss has allowed ludwie his own presets;
  they come in a later step, each with his name.
- **Cost**: loading a preset (up to 0.6 s of shader translation) never holds up the studio: the app draws on a thread
  of the visualizer's own, and a browser in its worker. The app times each frame, drawn and read back. A preset that
  will not load, or that the GPU will not take, is left out on that computer, and the next one shows instead.
- **The warp grid**: a picture starts on a grid of 96 by 72 cells, twice MilkDrop's own each way. Where a preset's
  equations jump (at the centre, along a mirror), MilkDrop's 48 by 36 grid stretches one cell over the jump: a band a
  36th of the picture high, the "blank lines" of the first test video. The finer grid halves it. On an M1 Max at 1280 by
  720 it costs about 1.4 ms more a frame (the median of 32 presets; the classic presets' per-vertex equations cost most).
  In the app, when the median frame over two seconds takes more than 8 ms, the picture steps down to MilkDrop's grid.
  A browser's GPU answers in its own time, so the worker cannot time a frame the same way, and stays on the finer
  grid.
- **Clippy**: the vendored crates are workspace members and pass ludwie's clippy. Where a lint's suggested fix would
  change what the code computes for a NaN, the code says the same thing another way, with a comment.

## Consequences

- The visualizer runs on the device, in Rust, on any wgpu backend: Metal, Vulkan, DirectX 12, and WebGPU in a browser.
- Its tests draw where a GPU adapter exists, on this Mac's Metal or on a software Vulkan. A machine without one skips
  the drawing and says so.
- Upstream fixes come in by hand, through the NOTICE's list of changes. If upstream puts its projectM parts behind a
  cargo feature, ludwie can go back to the published crates.

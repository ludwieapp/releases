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

## Amended: calm instead of specks (20 December 2026)

The first flash limiter counted the turns of each cell of a tenth of a degree on its own. It held the cells that
turned too often where they were. Under that reading, the small details that move in a picture count as flashes. A
moving edge makes each cell that it crosses brighter and darker, several times a second. So the limiter held cells
back in almost every frame of most presets, and they showed as square specks. devlato: "seeing lots of noise in the
visuals in any preset".

There were two ways out.

- **Count less.** Only the turns that a quarter of a field makes together would count. W3C's Understanding 2.3.1
  ("actually flashing at the same time") and ITU-R BT.1702 (patterns that "obviously flow smoothly") can be read that
  way. The pictures stay as crisp as they are drawn. But flicker that the first limiter held back gets through, and
  the people whom the limiter is for would be the ones to find out.
- **Count the same, and show it another way.** The limiter does this.

**What counts** is what the first limiter counted, and more:

- A second holds at most six turns, where the first limiter allowed seven. The seventh turn makes a fourth flash
  possible, and EA's IRIS, which counts turns, fails a picture there.
- A red counts by how much of it there is (WCAG 2.1, IRIS) as well as by its colour (WCAG 2.2). So a red that pulses
  counts, which the first limiter missed. A red that comes over several frames counts too. The first limiter measured a
  change of colour from the frame before it alone, so it never counted a red that faded in.
- The light of each 10° field, and of the whole picture, also counts as one light, the way IRIS counts a picture's.
  Parts that flash by turns can make a whole that flashes, where none of them does so too often itself. A field can
  start at any pixel, and there are too many of them to count each one. So the limiter counts together all the fields
  that start in the same place of half a degree. In each frame it works out the least and the most that the light of
  any of them did. Then it counts each turn that one of them can have made. A change that is so close to a limit of
  IRIS's rule that IRIS may count it or may not counts too. So the count is made to be a little high rather than low.
  In 4,401 random pictures of many sizes, 2,000 of them with red, the limiter never counted fewer turns than IRIS, in
  any field and frame. Thin lines close together are the exception, below.
- The limiter counts each cell's turns as a plain count of the same rules does: a cell's colour is its pixels' light
  added up the plain way, and each limit is the rule's own. It does not take a limit a hair lower to be safe. A change
  that counts a frame early also drops out of the count a frame early, and the plain count can then find a seventh turn
  in a later second.
- A red counts in two ways, each on its own: with a change of colour measured from the colour just before it, and from
  the furthest colour since the change before. The second way finds a red that fades in. Each way finds turns that the
  other does not, or finds them at other frames, so neither may hold too many.
- A flash counts from when it shows. The studio asks for a frame, draws it while the screen goes on, and shows it when
  it asks for the next one. The first limiter counted from when the frame was asked for. So when one frame took longer
  than the others, as on a busy computer, the flashes showed closer together than the limiter thought.

**What shows** where the picture as drawn flashes too often is a calmer picture, not one that stands still in spots:

- The light there follows what is drawn slowly, as a lamp does when it goes on and off too fast to follow. What is
  drawn shows on it, sharp and fainter. So a strobe eases into a steady light, and what moves goes on moving.
- That part also grows darker, to 42% of its level at the darkest. The same detail changes a darker light less, so
  more of the detail can stay.
- There are eight manners, from the lightest touch to the calmest. Each place of half a degree takes the first one in
  which its own light does not flash. The manners change smoothly from place to place and from moment to moment, so
  that no edge shows.
- Where a frame would still flash too often, as at the start of a strobe, the limiter holds that part of it back. The
  count of what shows is the guarantee, as it was before.
- A flash that has no room in some field stays out as a whole. If only a part of it stayed out, the straight edges of
  the field would show in it. And no flash starts that would have no room to end. If one did, the picture would stay
  bright for the rest of the second, as the lightning in Thunderhead did.

Two cases stay where IRIS's rule can count more than six turns in a second:

- **A light that only rises or falls slowly**, by about 0.1 in a second. IRIS adds up the change of the last second.
  When that sum lies at the limit, it goes over the limit and back several times, and IRIS counts the same rise each
  time. Nothing flashes there, so the limiter lets it be. The benchmark counts IRIS's turns both ways: as IRIS does, and
  with each change counted once, from where the light turns back to where it turns again.
- **A picture that the limiter passed and that never shows.** The limiter counts on the pictures that it passed. The
  studio shows each of them, in the app and in the browser: it asks for the next one when it shows the last. On the
  radio page, the worker draws straight into the page's canvas, so a browser can now and then leave one out, when two
  come within one refresh of the screen. Then a seventh or an eighth turn can show. The limiter's own count, which is
  WCAG's three flashes a second, still held in each of the 721 pictures of those tests, below.

The cost is light. A lit background darkens together with the lines that flicker over it. We also tried to keep the
background as it is drawn, for each block and then for each pixel. That kept more light, but it smeared the pictures
that are full of moving lines, so the limiter does not do it. A preset that has to stay bright must flicker less where
it is drawn.

**Measured** against the first limiter:

- **On music it was not tuned on.** Each of the 98 presets played 10 seconds of each of four songs, at 1280 by 720 and
  60 frames a second. No choice in the limiter used these songs. In the worst 10° field, IRIS's rule failed 6,010 of the
  235,200 frames as drawn, 3,760 with the first limiter and none with this one. The limiter's own rule, counted plainly,
  failed 86,185, 2,774 and none. The specks that a limiter adds fell from 0.257 to 0.014 of the edges in the picture as
  drawn (paired Wilcoxon test, p = 1.4 × 10⁻⁸). They fell in each group of presets: ludwie's own 19 (p = 7.6 × 10⁻⁶),
  CaYaDev's 57 (p = 0.0047) and 22 by others (p = 0.0097). Apple's flash detector read 0.55 of 100 on average, where it
  read 0.71 with the first limiter and 0.79 as drawn. No preset read more than 1 above the first limiter. The picture
  keeps 83% of the light that is drawn. The first limiter kept 106%, because its specks add light. ludwie's own presets
  keep 61%, and 32 presets keep less than three quarters. The picture loses 26% of the edges as drawn, where the first
  limiter lost 5%. In 3 presets the picture stood still for longer than with the first limiter.
- **On pictures made to get past it.** A search on AWS ran 31,860 random pictures in 58 groups. They had many sizes, 20
  to 240 frames a second, uneven and missed frames, red and thin lines. The benchmark's own random pictures were among
  them. Each group that the search held to its bar passed. In those groups, no picture went past IRIS's rule with each
  change counted once, or past the limiter's own rule. No count fell short of IRIS's, as above. Counted as IRIS counts,
  3 pictures went past. The search only reported some groups. Two kinds of them show the cases that stay open, below.
- **Beside the first limiter.** 721 hard pictures ran through both limiters, with the screen leaving out a frame now and
  then. They were the 221 of that search and 500 new ones. The 500 new ones ran again with every frame shown. With every
  frame shown, the first limiter let 362 of the 500 past IRIS's rule, with up to 60 turns in a second. This one let none
  past. Either way, no picture went past this limiter that the first one held. Exact sign tests give p = 1.79 × 10⁻⁴³
  and 2.4 × 10⁻⁹⁴ with frames left out, and 2.13 × 10⁻¹⁰⁹ without.
- **Speed.** On an M4 MacBook, the limiter takes 6.0 ms for a frame of 1280 by 720, the median of the 98 presets. The
  first one takes 4.1 ms. No preset's median is above 11.4 ms, where one is at 19.6 ms with the first limiter. Its speed
  in a browser is not measured.

What the tests leave open:

- **The picture that never shows**, above. With frames left out, 4 of 221 hard pictures and 12 of 500 went past IRIS's
  rule. They had seven or eight turns in a second at most. The limiter's own count held in all of them. The first
  limiter let 147 and 324 of the same pictures past, with up to 38 and 44 turns.
- **Thin lines close together.** Where edges lie a few pixels apart, a field between two that the limiter adds up can go
  back by a hair. At the same time, its group seems to go on. Then the limiter does not count its next turn, for up to a
  second. In 2,000 random pictures of thin lines, the limiter counted fewer turns than IRIS in 3. That was in 3 fields
  and frames of one picture, and in 1,054 of two pictures at 120 frames a second. It did so too in 3 such pictures from
  earlier searches, for red as well. What the screen showed of 2,000 other pictures of thin lines never went past IRIS's
  rule or the limiter's own rule.

## Consequences

- The visualizer runs on the device, in Rust, on any wgpu backend: Metal, Vulkan, DirectX 12, and WebGPU in a browser.
- Its tests draw where a GPU adapter exists, on this Mac's Metal or on a software Vulkan. A machine without one skips
  the drawing and says so.
- Upstream fixes come in by hand, through the NOTICE's list of changes. If upstream puts its projectM parts behind a
  cargo feature, ludwie can go back to the published crates.

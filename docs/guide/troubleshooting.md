# Troubleshooting

Start with `ludwie doctor`: it checks the web studio, the packs, the models, Apple Loops, ffmpeg and the port, and
says what to do about each. The sections below are the problems it cannot see, by the message you get.

## macOS will not open ludwie

```text
“ludwie” Not Opened
Apple could not verify “ludwie” is free of malware that may harm your Mac or compromise your privacy.
```

macOS says this about an app downloaded in a browser that Apple has not notarized: a release older than 0.8.0, or a
build of your own. The releases since are notarized and open straight away, so downloading the
[latest](https://github.com/ludwieapp/releases/releases/latest) is the simplest answer. The app itself is fine; it is
the check. Otherwise, either:

- install it from Terminal instead, which gives an app macOS opens straight away, because it checks only what a
  browser downloads:

  ```sh
  curl -fsSL https://github.com/ludwieapp/releases/releases/latest/download/install.sh | sh
  ```

- or click **Done**, open **System Settings**, **Privacy & Security**, scroll down to the line about ludwie, click
  **Open Anyway**, and confirm. macOS remembers it after that.

The same message about a `ludwie` program from a downloaded `.tar.gz` has the same two answers.

## The verdict has no ears

```text
earshot is unavailable (download failed: https://huggingface.co/Xenova/larger_clap_general/resolve/...); judging with meters and theory only
```

The verdict then has `mix`, `arc` and `theory` scores but no `genre` or `production`. The models download on first
use, 785 MB, from the Hugging Face Hub. The usual causes:

- **No network on the first run.** Run `ludwie setup --no-packs` once while online.
- **`EARSHOT_OFFLINE=1` is set.** Then a model that is not cached fails with
  `onnx/audio_model.onnx is not in the cache (...) and offline mode is on (EARSHOT_OFFLINE=1 / EarsOptions::offline): run once online to download it`.
- **The connection keeps dropping.** A download that stops part way, or a Hub that is busy, is tried again by itself
  after a wait, and the download goes on from where it stopped. After 8 tries in a row that get no further (3 when
  no try gets an answer at all), it gives up: `download failed: ...; it stopped 8 times in a row without getting
  further, and ... MB of it are kept for the next try (...)`. Run it again later: it goes on from there.
- **A download was altered.** Every model file is checked against a pinned SHA-256 hash, and a file that does not
  match is thrown away: `... does not match its pinned SHA-256 (got ..., expected ...); not using it`. Run it again;
  if it keeps failing, something between you and the Hub changes the files.
- **`EARSHOT_HOME` points somewhere unwritable**: `cannot create <folder>`.

The first load after the download spends about 30 s embedding earshot's vocabulary; later loads take 4 to 8 s. In the
studio, verdicts include the ears from the moment the log says `ears ready (...)`. `--no-ears` skips the models
altogether, which also saves about half a gigabyte of memory.

## The port is in use

```text
$ ludwie serve --port 7933
Error: port 7933 is taken, by another ludwie or another program (--port picks another)
```

`ludwie studio` stops with the same message when the program on the port is not ludwie; when it is a ludwie,
the studio opens on it instead. `ludwie doctor` tells the cases apart:

```text
  --  port 7933       used by another program: pass --port to studio, serve and mcp
  ok  port 7922       ludwie is running here
```

Pick another port with `--port` or `LUDWIE_PORT`, for every command that should meet there: `ludwie studio
--port 7900` and an assistant configured with `ludwie mcp --port 7900`. `ludwie mcp` does not stop: it runs a
session of its own without a web studio and says so on stderr:

```text
ludwie mcp: a session of its own (no web UI: port 7933 is taken, by another ludwie or another program (--port picks another))
```

## The assistant edits a different song from the studio

`ludwie mcp` works on the studio's song only if it finds the studio. It looks at `http://127.0.0.1:7878` (or
`--port`, `--url`) when the assistant starts it, so:

- **The studio was started after the assistant.** Restart the assistant's MCP server (in Claude Desktop, quit and
  reopen it) once the studio is up. stderr says which way it went: `driving the ludwie app at ...` or
  `a session of its own`.
- **The studio runs on another port.** Use the same `--port` in both.
- **An older ludwie holds the port.** See below.

## The assistant does not know what this ludwie can do

An assistant that knows fewer genres, tools or commands than this version has is talking to an older ludwie. The
usual cause is a copy installed before, with the install script (`~/.local/bin/ludwie`), next to the app: an
assistant set up with that copy, or with a bare `ludwie` that a terminal finds there, starts it, and it serves the
port the studio uses.

The studio and `ludwie mcp` run beside an older ludwie on the port instead of driving it; `ludwie doctor` names it
(`an older ludwie (0.2.0) is running here`). What the assistant changes then goes to the older one's song, not the
studio's. The studio sets that right by itself as it opens: it asks the older ludwie to save its song (into
`~/Music/ludwie/from ludwie 0.8.0`, which **Open it here** then opens), waits for it to finish rendering it, stops
it, and serves its own engine on the port too, where the assistant's ludwie finds it once the assistant is restarted.
A bar under the toolbar says what it did, and names each assistant connected to another ludwie, which reaches the
studio only once it is connected again. It stops nothing that is not ludwie, and nothing whose song it could not save
first: the bar then says why, with **Try again**. To set it right for good:

1. Connect the assistant again from this version: the studio's **?** menu, **Connect an assistant**, or
   `ludwie connect <assistant>`. It writes the full path of this ludwie, and names any older copy a terminal
   finds first (`An older ludwie (0.2.0) is at /Users/you/.local/bin/ludwie`).
2. Remove the older copy if this one is all you use (`rm ~/.local/bin/ludwie`), or install it again the way you did
   to update it.
3. Quit and reopen the assistant, then the studio.
- **The ludwie runs with a token** (`ludwie serve --token`, or `--public`), **or asks for a key other than
  yours.** `ludwie mcp` then stops instead of starting a session of its own, and the client shows a server that
  failed to start: `the ludwie at http://127.0.0.1:7878 asks for a token, or for a key other than yours: pass
  --token or set LUDWIE_TOKEN (a wrong one is refused too)`. Give it the token: `LUDWIE_TOKEN` in the client's
  environment, or `ludwie mcp --token <token>`. A ludwie of yours that was running when `ludwie key --new` made a
  new key asks for the key it started with: quit it (or the studio) and start it again. One another account on
  this computer started asks for that account's key, which yours cannot read: start yours on another port.

## An MCP client shows no ludwie tools

- **The client was not restarted** after `ludwie connect` (or the studio's Connect an assistant). Claude Desktop
  reads its configuration at start.
- **The Mac app was not in Applications.** Opened from its disk image or from Downloads, it runs from a copy macOS
  takes away again, and connecting says so: `ludwie is running from <path>, <why>, which goes away: move
  ludwie into Applications, open it from there, and connect again`.
- **The configured program is not there.** `connect` writes the absolute path of the `ludwie` that ran it. If you
  moved or reinstalled it elsewhere (say from `~/.cargo/bin` to `~/.local/bin`), run `ludwie connect` again. A
  hand-written entry with plain `"command": "ludwie"` fails in apps that do not see your shell's `PATH`.
- **The configuration file is not valid JSON.** `connect` refuses to touch it:
  `<file> is not valid JSON; fix it or move it aside, then run this again`.
- **An HTTP entry with nothing listening.** `--http` entries (`"url": "http://127.0.0.1:7878/mcp"`) need
  `ludwie studio` or `ludwie serve` running.
- **An HTTP entry that sends no key.** A ludwie on this computer answers only programs that send [your
  key](cli.md#ludwie-key), and refuses the rest with `this ludwie needs its token`. Claude Code's `--http` entry
  asks `ludwie key --header` for it at each connection; one written by an earlier version sends none: run
  `ludwie connect claude-code --http` again. Cursor's configuration has no way to ask for the key, so `ludwie
  connect cursor` writes the entry that starts `ludwie mcp`, which sends it: run it again in place of an HTTP
  entry.

To see what the client sees, run the server by hand and give it an `initialize` request:

```sh
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"t","version":"1"}}}' | ludwie mcp --no-ears
```

It should answer with a line starting `{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":...` and ludwie's
instructions. The protocol is on stdout and everything else on stderr, which Claude Desktop writes to
`~/Library/Logs/Claude/mcp-server-ludwie.log`.

## Sample packs are missing

A script that asks for a drum machine or an instrument without packs fails with what to do:

```text
Error: Runtime error: track 'd': no sample packs are installed for bank 'tr909' (install them with: ludwie-packs install --defaults) (line 1, position 17)
```

and an unknown sound ends its list with `sampled instruments need packs: ludwie-packs install --defaults`. In a
session started with `--synth-only` the packs are installed but switched off, and the same mistakes say so:
`sampled instruments are off in this session (--synth-only)` and `bank '808' plays sample packs, which are off in
this session (--synth-only)`.

A song made where packs were installed does not render where they are not, because its blueprint names the
instruments it plays:

```text
Error: no installed instrument "tr808:sh" (no packs installed: ludwie-packs install --defaults)
```

Install the packs (`ludwie setup`), or only the pack named before the colon
(`ludwie-packs install tr808`). Under `--synth-only` the hint reads `the sample packs are off in this session`
instead. A file deleted from inside a pack fails with
`sample missing: <path> (reinstall the pack)`; installing the pack again downloads only what is missing.

Installs that fail say so per pack and resume when run again:

```text
ludwie-packs: vsco2: ...
Error: could not install: vsco2 (run again to resume)
```

`ludwie setup` downloads the listening models even when a pack fails, so the critic has its ears either way; it
ends with the error, and with how to retry.

Two causes need more than a retry. `set GITHUB_TOKEN if the API rate limit was hit` means GitHub's 60 requests an
hour without an account ran out: set `GITHUB_TOKEN` to any token. `cannot extract <archive>: ...` means the
system's `tar` could not unpack the `tr909` zip or the organ's `.tar.xz`; install bsdtar or GNU tar with xz support
(and `unzip`).

## ffmpeg is missing

ludwie does not need ffmpeg to work. Without it:

- on Windows and Linux, exporting AAC or Apple Lossless fails with `AAC needs Core Audio (macOS) or ffmpeg, and this
  machine has neither: install ffmpeg, or export MP3 or Opus`;
- files in formats ludwie cannot decode itself fail with
  `cannot decode <file>: <reason> (installing ffmpeg adds more formats)`. It reads WAV, AIFF, FLAC, MP3, AAC and ALAC,
  CAF, Ogg Vorbis and Opus on its own.

`ludwie doctor` shows `..  ffmpeg  not installed (optional: reads the formats ludwie cannot)`. ludwie looks for it on
`PATH` and then in `/opt/homebrew/bin`, `/usr/local/bin` and `/usr/bin`, since apps started from the Dock do not
get your shell's `PATH`. `LUDWIE_FFMPEG=/path/to/ffmpeg` names one, `LUDWIE_FFMPEG=none` turns it off.

Two files do not decode even with ffmpeg:

- **A file longer than 30 minutes** (of stereo at 48 kHz): `<file> is too long: ludwie decodes up to 30 minutes of
  stereo at 48 kHz`. Cut the part you want with any audio editor, or with ffmpeg:
  `ffmpeg -i mix.flac -t 600 first-ten-minutes.flac`.
- **A playlist or a list of files** (`.m3u8`, an ffconcat list): ffmpeg is allowed to open only the file it is given,
  so it says `Format not on whitelist`. Point ludwie at the audio file itself.

## The studio in a browser does not start

While the studio arrives, the page shows its outline and how much of it has arrived; then the studio takes its place.
When the page says `The studio could not start:`, what follows says why:

- **The browser cannot draw it.** The studio needs WebAssembly and WebGL, which every current browser has. A browser
  with WebGL turned off, or with a graphics driver it does not trust, cannot draw the studio: `chrome://gpu` in Chrome
  and Edge, and `about:support` (Graphics) in Firefox, say whether WebGL works.
- **Something stopped the studio's program loading** (`... did not load`, `its program did not arrive`). An
  extension that blocks scripts can do this: let the page run its scripts, or open it in a private window, where most
  extensions do not run. A connection that drops while the program arrives leaves it unfinished: reload the page.

If the page never gets past `Starting the studio`, or says something else, the message is worth an issue (see
[Something else](#something-else)).

## Part of the page did not load

The studio's demo in a browser, Infinite Radio and the visualizer each download a part of their own once the page has
opened. A slow connection only makes that take longer. When the part does not arrive, or stops arriving for 30 seconds,
the page stops waiting and says so:

- The demo says **The demo did not start**, with **Reload the page**. A reload loses nothing: the demo has no song yet.
- Infinite Radio says `The radio could not start: part of the page did not load`, or `The list of genres could not be
  had: ...` once the list of genres was opened. Reload the page.
- The visualizer says `The visualizer did not start`. Close its window and open it again, or in the radio turn it off
  and on: the song stays as it is.

A connection that dropped is the usual cause, and an extension that blocks scripts can do it too (see above). If a
reload does not help, the message is worth an issue (see [Something else](#something-else)).

## ludwie has a new version

A page of the demo or of Infinite Radio that stays open while the site is updated goes on with the version it opened
with for three days after the update. After that, the parts it has not downloaded yet can be gone. When one of them
does not start, the page asks the site, and if its version is gone, it says that ludwie has a new version:

- The demo says **ludwie has a new version**, with **Reload the page**, when it could not start. A reload loses
  nothing: the demo has no song yet.
- With a song open, a bar at the top of the studio says it, with **Download the project**, **Reload the page** and
  **Later**. A browser does not keep the song between visits, so a reload loses it: download the project first to
  keep it ([Carrying on in ludwie](../getting-started/studio.md#carrying-on-in-ludwie)).
- Infinite Radio reloads itself to get the new version while nothing plays, and keeps the genres you chose. A browser
  lets a page start sound only after you press something on it, so while a song plays, the radio plays on and says
  that the page reloads when you pause.
- The visualizer says `The visualizer did not start: ludwie has a new version`.

## The studio in a browser has no room left

The studio in a browser keeps the audio of each tab's songs (your takes, the cuts of recordings, a project's files) in
the browser's own files for the site, while the tab is open. A browser that gives the site no files, as Firefox does
in a private window, keeps the audio in its database for the site instead. A browser lets each site use a share of
the disk ([how much, browser by browser](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)).
When that share is used up, or the disk is full, the studio says `Your browser has no room left for this tab's audio`:

- **Your songs still play.** New audio waits in the studio's memory instead, so a long session can slow the page down.
- **Close other ludwie tabs.** While it has no room, the studio deletes the audio that closed tabs left, so closing a
  tab makes room within a few seconds.
- **Free up disk space**, when the disk itself is full.
- **Download the project** keeps the song in a file of your own, with the recordings it plays: open it in ludwie
  anywhere to carry on with it.

Once there is room again, the browser keeps the audio that waited too, and the message goes. **Close** hides
the message in that tab.

## The studio window has no sound

The status bar at the bottom of the window shows audio problems after `audio:`:

- `no audio output: ...`: the window could not open the system's default output device when it started. It opens
  the device once, so after you plug in headphones or change the output, restart the window.
- `could not fetch http://127.0.0.1:7878/api/audio/<n>.wav: ...` or `... answered 404 Not Found`: the render is not
  there. A session keeps only its last ten renders.

If there is no error, there may be nothing to play yet. The first render of a new song takes a few seconds (the
toolbar shows the job in progress), and with `--no-auto-render` nothing renders until you press Render. Check the
volume beside the play button too: a crossed-out speaker means the song is muted.

In the browser, the first playback has to start from a click (browsers block sound a page starts on its own), and
the page plays the MP3.

If the window shows `Cannot reach ludwie at http://127.0.0.1:7878`, the ludwie it was opened for is gone; start
`ludwie studio` again. `Use the demo` switches to the built-in demo, which needs nothing else.

## A take records nothing

When the Record window says `nothing is coming in`, or a take arrives silent (the window says it as soon as the meter
has heard nothing at all for a few seconds, and on macOS and Windows offers **Open the system's microphone settings**):

- **macOS has not allowed the microphone.** Open System Settings → Privacy & Security → Microphone and turn on
  ludwie, or the terminal you started `ludwie studio` from. macOS asks the first time; a take recorded after a
  "Don't Allow" is silent.
- **Windows has not allowed the microphone.** Windows never asks a desktop app: open Settings → Privacy & security →
  Microphone and turn on **Microphone access** and **Let desktop apps access your microphone**.
- **The wrong input or channel.** An interface's guitar socket is often input 2. The meter in the Record window
  moves with whatever the chosen input hears, before and during a take.
- **The input is turned down.** Check the gain knob on the interface, or the input level in the system's sound
  settings.
- **The browser has not allowed the microphone.** The window says `the browser was not allowed to use the
  microphone`: allow it in the site settings behind the icon at the left of the address bar, then open the Record
  window again. The system has to allow the browser too, as above for ludwie.
- **The page is not secure.** A browser records on `localhost` or over https only, so a ludwie opened by its LAN
  address over http cannot record: the window says `this browser cannot record here` or that it needs a secure page.

## A take goes silent in places

When the window says `the input went silent in places`, something muted the input or gated it to silence in places,
as the processing a system or a browser does to a microphone for calls does. A microphone always hears some noise,
so silence to the bit means the input was gated. On a Mac, open Control Center while the Record window is open, choose
**Mic Mode** and pick **Standard**: Voice Isolation keeps a voice and takes out music, a guitar and ludwie's clicks,
and leaves silence between words. Measure cannot get through it either. In a browser, an audio interface usually goes
around it.

## A MIDI keyboard is not in the Record window

The Record window lists the MIDI inputs there are when it opens: plug the keyboard in first, then open the window
again. A keyboard that needs a driver, or one that only connects over Bluetooth MIDI, has to show up in the system
first: on a Mac, in Audio MIDI Setup's MIDI Studio window. In a browser:

- **The page may not use MIDI keyboards yet.** Choose **MIDI keyboards: let the page use them** in the input list,
  and allow it when the browser asks.
- **`MIDI keyboards are blocked for this page`.** Allow MIDI devices in the site settings behind the icon at the left of
  the address bar, then reload the page.
- **`this browser has none`.** Safari has no Web MIDI: use Chrome, Edge or Firefox, or the app.

When the notes arrive but sound late, set the window's
**Latency** for MIDI, which it shows while the keyboard is the input: positive when the notes land late. Only the way
out counts there (a key is timed as it is pressed), so it is not what **Measure** finds for an audio input.

## A take lands early or late

ludwie lines a take up with what you heard from the times the audio devices report. Some delays are not reported,
such as the processing in a laptop's speakers and microphone, Bluetooth headphones, a video call app routing the
audio, or a USB microphone and an output on different clocks, and those make a take land late. Press **Measure** next
to the Record window's **Latency**: ludwie plays eight clicks and sets the latency from how late they come back.

- **`ludwie did not hear its clicks`.** The input has to hear the output while it measures: turn the speakers up a
  little, or hold the headphones to the microphone, and measure again.
- **`the clicks came back at different times`.** Echoes or noise got in the way: measure again somewhere quieter,
  with the microphone nearer the speakers.
- **Measure again for each setup.** The latency is the output's and the input's together: other headphones, speakers
  or another input have their own.
- **In a browser.** Browsers report less of their latency than the app does: Chromium on a MacBook Pro reports
  about 8 ms of its 68, so takes there land about 60 ms late until you measure.

You can also set **Latency** by hand: positive when the take lands late. Recording and listening through one audio
interface keeps the timing tightest.

## The studio window cannot open a ludwie with a token

```text
$ ludwie studio --port 7922
Error: the ludwie on port 7922 asks for a token, or for a key other than yours, which the studio window cannot send: open http://127.0.0.1:7922/?token=<token> in a browser, or start another studio with --port. A ludwie of yours started before `ludwie key --new` asks for the key it started with: quit it and open the studio again
```

`ludwie studio` opens on a ludwie it finds on the port, and starts its own session when there is none. The native
window sends [your key](cli.md#ludwie-key) but no token, so a ludwie started with `--token` or `--public` is for
the browser: open the address in the message with your token in place of `<token>`. A ludwie that another account
on this computer started asks for that account's key. `ludwie studio --port 7900` starts a separate session
instead, with a song of its own.

## A page or a program gets `this ludwie needs its token`

A ludwie on this computer answers only programs that send [your key](cli.md#ludwie-key), so that a web page, or a
program of another account on the same computer, cannot drive it. The studio, `ludwie mcp` and the assistants set
up with `ludwie connect` send it by themselves. What gets the message instead:

- **A browser tab opened on the bare address**, such as `http://127.0.0.1:7878/`, or left open while ludwie
  started again. The studio says `ludwie at http://127.0.0.1:7878 did not let the studio in`. Open the address
  `ludwie serve` prints (`open http://127.0.0.1:7878/#key=... in a browser on this computer`): the page takes the
  key out of the address and keeps a value of that run of ludwie in its place, never the key itself, so that a
  reload and other tabs of it open too. After ludwie starts again, or after `ludwie key --new`, open the address
  that it prints then.
- **A program of your own**, such as a script that calls the [HTTP API](http-api.md). Send the key as
  `Authorization: Bearer <key>`; `ludwie key --header` prints it as that header.
- **An assistant connected over HTTP** by an earlier version: see [An MCP client shows no ludwie
  tools](#an-mcp-client-shows-no-ludwie-tools).

## A program on the port does not show your key

```text
$ ludwie studio --port 7922
Error: the program at port 7922 answers as ludwie 0.21.0 but does not show that it holds your key, as every ludwie of yours on this computer does, so it is sent nothing: stop that program, or start ludwie on another port with --port
```

Before the studio, `ludwie mcp` or an assistant over HTTP sends [your key](cli.md#ludwie-key), the ludwie on the
port shows that it holds the key, as every ludwie of yours on this computer does
([how](../engineering/security.md#your-key)). A program that answers as ludwie without doing so is not one of yours:
it may be another account's program, there to learn the key. Nothing is sent to it. Find the program on the port
(`lsof -i :7922` on macOS and Linux, `netstat -ano | findstr :7922` on Windows), stop it if it is yours, or start
ludwie on another port with `--port`. An assistant over HTTP gets no key there and says the server refused it.

## A song opens but does not render

Songs name some audio files by their paths: the files of sample packs and Apple Loops, and every file of a song that
the CLI wrote (`make`, `render`, `script`) or that an earlier ludwie saved, until the studio or the MCP tools open it
([The audio a song plays](files.md#the-audio-a-song-plays)). Such a song fails on another computer, or after the files
moved:

```text
render failed: no such file: /Users/me/Samples/vox.wav
```

On a shared ludwie, opening such a song fails earlier, with `cannot open <folder>/blueprint.json: the song plays
<path>, which is outside the folders this ludwie may read`, whether the file is missing or outside the shared
folders.

## ludwie cannot open a file in Downloads, Desktop or Documents

macOS keeps every program out of the folders it protects (Desktop, Documents, Downloads, drives you plug in and
network drives) until you let it in. The app ludwie runs in asks the first time: ludwie when the studio's engine
opens the file. ludwie then says so, instead of a bare error:

```text
cannot open /Users/you/Downloads/song.wav: macOS keeps ludwie out of your Downloads folder until you let it in. In
System Settings, Privacy & Security, Files and Folders, turn it on for ludwie; or move the file into
/Users/you/Music/ludwie
```

When ludwie was started by an assistant or a terminal rather than the app, macOS asks on behalf of that app, and it
is the one to turn on. Moving the file into `~/Music/ludwie`, which no one has to let ludwie into, works too. A
file that is simply not there says which files in its folder are named like it (`there is no file at ...: its folder
holds Night Drive’s Hook.wav`): an assistant often writes a name almost right, a straight quote for a curly one.

## A shared ludwie refuses to save

```text
/Users/<you>/Samples/mix is outside the folders this ludwie may write
```

A ludwie started with `--public`, `--files`, or `--host` with an address other than loopback saves only inside its
folders: `~/Music/ludwie` (the default), its
caches and the sound libraries, plus each `--files` folder. Save there, or start it with `--files` for the folder you
want.

## A script or a song hits a limit

Scripts run under limits so that a mistake cannot hang ludwie; [Errors and limits](../language/limits.md) lists
them all. The ones people meet:

| message | what to change |
|---|---|
| `the script ran for more than 10 seconds` | a loop that does too much; scripts are meant to describe a song, not compute one |
| `Too many operations` | the same, counted in operations (5 million) |
| `'*' takes a number above 0 and up to 256, not 100000` | a smaller factor; the same limit holds for `/`, `fast`, `slow` and `ply` |
| `track 'x': this pattern is too dense to play: it makes more than 262144 events` | fewer speed-ups inside speed-ups: `s("[bd*256]*256")` is 65,536 hits a bar |
| `track 'x': this pattern is too dense to play: it needs more than 4000000 steps of work` | a long sequence sped up a lot, such as a thousand rests and a `bd` played `*256` |
| `track 'x' plays 2048 notes per bar; the limit is 1024` | fewer events per bar |
| `the song is 640 bars long; the limit is 512` | shorter sections, or fewer of them |
| `the song is 25 minutes long; the limit is 20` | the same at a slow tempo |
| `the song has 70 tracks; the limit is 64` | fewer tracks; a pattern with several sounds plays as a track for each |
| `24 tracks of 10.0 minutes are more than ludwie renders at once (200 track-minutes, ...)` | fewer tracks, or a shorter form |
| `mini-notation is limited to 4096 characters (this one has 6000)` | split the pattern into tracks |

The HTTP API refuses commands over 1 MiB with `413 Payload Too Large`. `mutate` tries at most 32 variations and
`evolve` runs at most 20 generations of at most 32 children; larger numbers are lowered to those.

## The session is busy

```text
busy (rendering); try again when it is done, or cancel it
```

One job runs at a time: a render, a mutation, an evolution or a save. Edits still work while a job runs, and a render
asked for during a job runs after it. A save asked for during a job waits for it too, and says so:
`saving to <folder>: blueprint.json and song.rhai now, the audio once the current job (rendering) is done`.
`cancel` (`stop` for assistants) ends a mutation or an evolution after the candidate or generation in progress, and a
download of packs from the studio after the pack in progress; a render always finishes.

## The analysis of a song is wrong

`ludwie analyze` and `remake` read tempo, key and chords from the mixed audio, and get some songs wrong:

- **Half or double tempo.** Pass `--genre`, whose tempo range guides the beat tracker.
- **The relative key.** A minor song can read as its relative major (D minor as F major or B♭ major when the chords
  favour them); the chords are usually right, and named in the other key.
- **The progression starts on the wrong chord.** The downbeat was placed a beat or a bar off, so the progression is
  rotated.

Analysis is best on steady electronic music with a clear kick. [Evolution and
analysis](../engineering/evolution-and-analysis.md#reading-a-song) explains how it reads a song.

## The disk is filling up

The cache folder (`~/Library/Caches/ludwie`, `~/.cache/ludwie` on Linux) grows: decoded audio (about 23 MB per
minute of every file ludwie reads), warped loops, and each running session's last ten renders (about 70 MB each for
a four-minute song). Delete it while ludwie is not running; [Files and settings](files.md#caches) says what each
folder holds. Sample packs and models are elsewhere and are not affected.

## Something else

Run the command again with `LUDWIE_DEBUG=1` for render timings, and write to
[support@ludwie.com](mailto:support@ludwie.com) with the command, its output and `ludwie doctor`. Security problems
go to [security@ludwie.com](mailto:security@ludwie.com).

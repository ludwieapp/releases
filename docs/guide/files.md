# Files and settings

ludwie keeps songs, sounds, models and caches in separate places, so that each can be backed up, moved or deleted
on its own. The paths below are for macOS and Linux; where an environment variable moves a folder, it is named.

## Where everything is

| what | macOS | Linux | moved by |
|---|---|---|---|
| songs saved from the studio and the MCP tools | `~/Music/ludwie` | `$XDG_MUSIC_DIR/ludwie`, else `./out` | the `path` of `save` |
| songs written by the command line | `./out` (where you run it) | `./out` | `-o` |
| caches | `~/Library/Caches/ludwie` | `$XDG_CACHE_HOME/ludwie` or `~/.cache/ludwie` | `LUDWIE_HOME` |
| sample packs | `~/Library/Application Support/ludwie/packs` | `~/.local/share/ludwie/packs` | `LUDWIE_PACKS` |
| [samples from online libraries](online-samples.md), each with its credit | `~/Library/Application Support/ludwie/samples` | `~/.local/share/ludwie/samples` | `LUDWIE_SAMPLES` |
| scratch space while a pack installs | `~/Library/Caches/ludwie/packs` | `~/.cache/ludwie/packs` | |
| listening models | `~/.cache/earshot-rs` | `~/.cache/earshot-rs` | `EARSHOT_HOME` |
| your genres | `~/Library/Application Support/ludwie/genres` | `~/.config/ludwie/genres` | |
| the [themes](themes.md) you added, a file each | `~/Library/Application Support/ludwie/themes` | `~/.config/ludwie/themes` | `LUDWIE_HOME` |
| your voice, as a [pitch check](voice.md#checking-your-pitch) heard it | `~/Library/Application Support/ludwie/voice.json` | `~/.config/ludwie/voice.json` | `LUDWIE_HOME` |
| [your key](cli.md#ludwie-key), which a ludwie on this computer asks your programs for, readable by your account alone | `~/Library/Application Support/ludwie/local-key` | `~/.config/ludwie/local-key` | `LUDWIE_HOME` |
| the answer about [usage statistics](privacy.md) | `~/Library/Application Support/ludwie/telemetry.json` | `~/.config/ludwie/telemetry.json` | |
| whether to [update](updates.md) automatically, and the day it last looked | `~/Library/Application Support/ludwie/updates.json` | `~/.config/ludwie/updates.json` | |
| studio window preferences, under `settings` | `~/Library/Application Support/ludwie-studio/app.ron` | `~/.local/share/ludwie-studio/app.ron` | |
| Apple Loops (read only) | `/Library/Audio/Apple Loops`, `~/Library/Audio/Apple Loops` | | |
| programs and web studio (install script) | `~/.local/bin`, `~/.local/share/ludwie/web` | the same | `LUDWIE_INSTALL_DIR` |

On Linux, `$XDG_MUSIC_DIR` comes from `~/.config/user-dirs.dirs`; without it, the studio saves under `out` in the
folder it was started from. The web studio keeps its preferences in the browser's local storage, and the audio of
each tab's songs (your takes, the cuts of recordings, a project's files) in the browser's own files for the site
while the tab is open. A browser that gives the site no files, as Firefox does in a private window, keeps the audio in
its database for the site instead. No other site can see either. When the browser has no room left there, the audio
waits in memory and the studio says so ([The studio in a browser has no room
left](troubleshooting.md#the-studio-in-a-browser-has-no-room-left)).

Every settings file says which version of it ludwie wrote, and any later ludwie reads it, a setting at a time:
one it cannot read is its default alone, and one a later ludwie added is kept when an earlier one writes the file
([0016](../design/0016-settings-any-later-ludwie-reads.md)). Updating from any version keeps what you set.

## Song folders

A song folder holds a song in every form ludwie has for it. One function, `song::write_folder`, writes every
folder, whether the CLI (`make`, `script`, `render`, `remake`, `evolve`, `mutate`) or a `save` in the studio or over
MCP made it, so they hold the same files:

| file | what it is |
|---|---|
| `song.wav` | the master, 48 kHz, 24-bit |
| `song.mp3` | a 256 kbps copy ([Exporting](export.md) writes other formats) |
| `blueprint.json` | the song's genome |
| `song.rhai` | the song as a script |
| `project.json` | the arranged session |
| `report.json` | tempo, key, form, loudness, and every track's level and gain |
| `verdict.json` | the critic's verdict |
| `credits.txt` | attributions, when sample packs play |
| `stems/<track>.flac` | every track, 24-bit FLAC: from a `save` with stems, and from `make` and `render` with `--stems`; as `stems/<track>.wav`, 32-bit float, when asked for WAV (`--stems=wav`, `"stems_format": "wav"`). When a track would go past full scale, all the FLAC stems are turned down by the same whole dB. A save without stems takes out the stems an earlier save wrote, in either format, and one with them those of tracks the song no longer has, so that the folder never holds stems of another version of its song (other files in `stems/` stay) |
| `stems/README.txt` | with the stems: their format, and by how many dB they are turned down, if they are |
| `release.json` | what you gave `ludwie publish`: the artist, the songwriters, the artwork, how the song was made |
| `release/` | the release kit `ludwie publish` writes ([Publishing](publish.md)) |
| `takes/` | the song's [takes](samples.md#takes), 24-bit FLAC, in a folder that `make`, `remake` or `script` wrote, or that an earlier ludwie saved: the studio and the MCP tools keep a song's takes in the [store](#the-audio-a-song-plays) |
| `history.jsonl` | every change made to the song since it began, one a line, from a `save` in the studio or over MCP: what it changed, when, and what undo calls it; opening the folder again brings undo and redo back as they were |

Stems are floating point because a track can peak above full scale before the master's limiter brings the mix down.
`ludwie judge` runs its arrangement and theory checks when `project.json` sits next to the audio, so any song
folder gets the full verdict.

`blueprint.json` is the song: `ludwie render`, `ludwie script --on`, `ludwie evolve --from`, `ludwie
mutate`, and `open` in the studio and the MCP tools all start from it. [The song model](../engineering/song-model.md)
describes its fields. Every later ludwie opens it; a newer ludwie's song, in a format this one does not read
yet, says so and asks for an update.

### The audio a song plays

A song made or opened in the studio or over MCP names each audio file of yours that it plays (your own file, a
recording from an online library, a take, a chop of one of them) by what the file holds: `asset:<id>.<ext>`, where the
id is a hash of the file's bytes ([0034](../design/0034-audio-kept-by-what-it-holds.md)). ludwie keeps a copy of the
file in its store, `assets/` in the songs folder (`~/Music/ludwie/assets` on a Mac), one copy for all the songs that
play it, with a record of where it came from, its licence and who brought it in. The file itself stays where it was,
and the song plays the copy: a file that moved, changed or went from a cache does not change the song. The sounds of
sample packs and Apple's loops go into the store too, each with the pack and the file, or the loop, it came from, and
so do the drum hits ludwie cut from Apple's loops, each with its loop and how it was cut. A file the store cannot keep
stays named by its path.

A song folder that the studio or the MCP tools saved holds no copy of that audio. A backup of your songs needs `assets/`
too, and a song goes to another computer as a [project file](../getting-started/studio.md#carrying-on-in-ludwie), which
carries its audio, except the files of packs and Apple's loops: each computer installs those. The project file says
where each of them came from, and the other computer finds it in its own packs and Apple loops. A hit cut from an Apple
loop is cut again there, from that computer's copy of the loop. Where that computer has another version of a pack's file
or of a loop, the song plays that version, and ludwie says so; where it lacks one, ludwie says which sound and what to
install. A blueprint that the CLI wrote (`make`, `render`, `script`), or that an earlier ludwie saved, names its files
by their paths, so it plays on another computer only where those files exist; a folder's `takes/` goes with it. Opened
in the studio or over MCP, its files go into the store, and its folder stays as it was until you save the song again.

## Caches

Everything in the cache folder can be deleted while ludwie is not running; it is rebuilt on demand.

| folder | what | grows by |
|---|---|---|
| `decoded/` | the sounds of 30 seconds or less ludwie has read (samples, loops, one-shots), decoded to raw 48 kHz stereo `.f32`, keyed by path, size and modification time, or for audio in the [store](#the-audio-a-song-plays) by what it holds | up to 2 GB |
| `stretched/` | Apple Loops and samples warped to a tempo and key | up to 1 GB |
| `samples/` | drum one-shots cut from Apple Loops | a few hundred KB each |
| `user/library.json` | the user library: chops and found sounds from `ludwie chop` | |
| `models/` | the command palette's models: `potion-base-8M.clde`, which finds what your words mean, `needle3.cact`, which reads requests the palette cannot make out otherwise, and `whistle.cact`, which hears what you say to it | 8 MB, 35 MB and 17 MB, once each |
| `renders/<process id>-<session>/` | a running session's renders: `<version>.wav`, `.mp3`, and `<version>/` with stems | about 70 MB per four-minute render, and a FLAC per track more for the latest render with stems (Export, Each track on its own), with a 32-bit float WAV beside each track saved as WAV |

A session keeps its last ten renders and deletes older ones as it goes. It holds a lock on `.in-use` in its folder
while it runs, which the system lets go of when the process ends, however it ends. When a session starts, it deletes
the folders of sessions that have ended: a free lock, and nothing written for a minute. Folders without a lock file,
from ludwie before 0.3, go once nothing has been written to them for 12 hours. `decoded/` and `stretched/` keep
what was used lately: past their size, the files used least lately go until each holds three quarters of it. A
longer recording is decoded each time it is read, which takes a fraction of a second, rather than kept: its decoded
file would be about ten times the size of its MP3.

The pack installer's scratch space holds downloaded archives and their unpacked files only while a pack installs,
and is removed afterwards.

## Sample packs and models

A pack is a folder under the packs folder with an `index.json` and a `files/` folder;
[Sample packs](packs.md) covers installing and removing them. `ludwie-packs list` prints the folder in use.

The models live under `models/<repository>/<revision>/` in the models folder, one revision folder per pinned model,
with CLAP's text embeddings of earshot's vocabulary cached in `text/clap-d78c3994912c.bin`. Deleting the folder makes
the next verdict download 785 MB again (1.13 GB with the AudioSet tagger).

## Your genres

A genre is a JSON file. ludwie loads its built-in genres, then every `.json` file in your genres folder; a file
whose `name` matches a built-in genre replaces it. The fields are those of
`crates/ludwie/data/genres/house.json`; copy it, rename the `name`, change what you like, and
`ludwie genres` lists it: under its `family` ("house", "hip hop") if it names one, else under "your own", and a
search finds it by its `aliases` too, the other names it goes by. A file that does not parse makes every genre lookup fail, the built-in genres included,
so `make` and `song()` fail with `Error: genre file <path>` and the JSON error under `Caused by:`, and the studio's
list of genres comes up empty. Fix or move the file and try again.

## The web studio

`ludwie studio`, `serve` and `mcp` serve the web studio at `/` from the first of these folders that has an
`index.html`:

1. `--web <dir>`, or `LUDWIE_WEB`;
2. `share/ludwie/web` next to the program's folder (`~/.local/share/ludwie/web` for `~/.local/bin/ludwie`);
3. `web` inside the program's folder;
4. `crates/ludwie-ui/dist` of the checkout the program was built from (`cargo xtask web` builds it there).

Without one, `/` shows a page that says how to build it, and the API and MCP work as usual.

## Assistant configuration

`ludwie connect` edits these files, keeping a copy of the previous version as `<file>.bak`:

| client | file |
|---|---|
| Claude Desktop | `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS), `%APPDATA%\Claude\claude_desktop_config.json` (Windows), `~/.config/Claude/claude_desktop_config.json` (Linux) |
| Cursor | `~/.cursor/mcp.json` |
| Claude Code | its own configuration, through `claude mcp add --scope user` (`claude mcp add-json --scope user` with `--http`) |

## Environment variables

| variable | default | what it changes |
|---|---|---|
| `LUDWIE_HOME` | the cache folder above | where caches and session renders go, and where your voice, your themes and your key are kept |
| `LUDWIE_PACKS` | the packs folder above | where packs are installed and read |
| `LUDWIE_SAMPLES` | the samples folder above | where samples from online libraries are downloaded and read |
| `LUDWIE_CACHE_MB` | an eighth of the computer's memory, from 512 to 4096 | memory, in MB, for the audio ludwie keeps to use again: decoded samples, stretched loops, one-shots and stems ([Memory](packs.md#memory)); `LUDWIE_PACKS_CACHE_MB`, its older name, is read when it is not set |
| `LUDWIE_PORT` | `7878` | `--port` of `studio`, `serve`, `mcp`, `doctor` and `connect` |
| `LUDWIE_TOKEN` | none | `--token` of `serve` and `mcp` |
| `LUDWIE_WEB` | found as above | the web studio folder |
| `LUDWIE_FFMPEG` | `ffmpeg` on `PATH`, then `/opt/homebrew/bin`, `/usr/local/bin`, `/usr/bin` | the ffmpeg ludwie uses for formats it cannot decode, and to export AAC and Apple Lossless off macOS; `none` turns it off |
| `LUDWIE_DEBUG` | unset | when set, renders print their timings and the beat tracker its cues to stderr |
| `DO_NOT_TRACK`, `LUDWIE_TELEMETRY` | unset | `DO_NOT_TRACK=1` or `LUDWIE_TELEMETRY=0` keeps [usage statistics](privacy.md) off whatever the answer |
| `LUDWIE_TELEMETRY_URL` | the Worker in `telemetry/` | where usage statistics go, to test an endpoint (the only place a debug build sends them) |
| `LUDWIE_UPDATES` | on | `off` stops the studio's daily look for [updates](updates.md) |
| `LUDWIE_UPDATE_SINCE` | unset | a version for the updater to act as, to try an update against the latest release |
| `EARSHOT_HOME` | `~/.cache/earshot-rs` | where the listening models and text embeddings go |
| `EARSHOT_OFFLINE` | unset | `1` never downloads models; a verdict without them uses meters and theory |
| `EARSHOT_THREADS` | half the cores, at most 4 | threads per model |
| `EARSHOT_FFMPEG`, `EARSHOT_FFPROBE` | found like `LUDWIE_FFMPEG` | the ffmpeg and ffprobe earshot decodes reference tracks with |
| `GITHUB_TOKEN`, `GH_TOKEN` | unset | sent to GitHub's API while installing packs, for its higher rate limit |
| `LUDWIE_SERVER` | `http://127.0.0.1:7878` | the server the standalone `ludwie-ui` program connects to |
| `LUDWIE_MOCK` | unset | `1` makes `ludwie-ui` run against its built-in demo song |
| `LUDWIE_DEMO_SAMPLES` | unset | the address the native demo asks for the samples a genre built on them plays, such as `http://127.0.0.1:4321/studio/samples` ([The studio UI](../engineering/ui.md#the-demos-samples)); without it, those genres play what stands in for their samples |
| `LUDWIE_UI_PLAN` | unset | a scripted run of the studio window, for testing ([The studio UI](../engineering/ui.md#scripted-runs)) |

The install script reads `LUDWIE_VERSION`, `LUDWIE_INSTALL_DIR` and `LUDWIE_DOWNLOAD_URL`; see
[Install](../getting-started/install.md).

# Security model

The ludwie app opens audio files, runs scripts written by people and assistants, downloads models and samples, and
answers HTTP. To report a vulnerability, write to [security@ludwie.com](mailto:security@ludwie.com), and do not
report it in public. This page is the full model: who ludwie trusts, what it defends against, how, and where the
defences end.

## What is worth protecting

- **Your files.** ludwie can read audio and write song folders; it must not become a way for someone else to read
  or write anything else.
- **Your computer's resources.** Rendering is heavy by nature; nothing outside should be able to make ludwie use
  unbounded memory, disk or time.
- **Control of the session.** Whoever can send commands can run scripts, start jobs, open and save files.
- **The integrity of what runs.** The models and samples ludwie downloads, and the releases you install.
- **The licences of what you publish.** A song should not quietly contain samples you may not publish.

## Who is who

| actor | trusted? | can reach ludwie by |
|---|---|---|
| you, at your computer | yes | the studio, the CLI, `curl` |
| assistants you connect | acting for you; their scripts are untrusted code | MCP over stdio or HTTP |
| programs of your own account | not defended against | 127.0.0.1 and your key, like you |
| other accounts on the same computer | no | nothing: 127.0.0.1 asks for your key, which they cannot read |
| web pages in your browser | no | requests your browser sends to 127.0.0.1, which carry no key |
| machines on your network | no | nothing, unless you listen beyond loopback |
| whoever holds your token | treated as you | a tunnel or the network, with `--public` |
| hosts ludwie downloads from | partly: content is checked where it can be | |
| files and blueprints you open | no | their contents |

Three of these deserve a sentence each. A process of your own account is outside the model: it can already read
your files and your key, and ludwie gives it nothing it lacks. Another account on the same computer is inside it:
it reaches 127.0.0.1 as you do, so without [your key](#your-key) it could drive your ludwie and read and write your
files through it. A token holder is inside the model on purpose: the token is how you reach your own ludwie from a
phone or a cloud assistant, so whoever has it is you.

## The network

### Loopback by default

`ludwie serve` and `studio` listen on `127.0.0.1` unless `--host` says otherwise. Listening on another address
without a token prints `warning: listening on <host> without --token: anyone who can reach this port controls
ludwie`. The server prints its address only once the port is bound; a taken port is an error, `port <port> is
taken, by another ludwie or another program (--port picks another)`.

### Host names: no DNS rebinding

A web page cannot read `http://127.0.0.1:7878` directly, but it can point a domain it controls at 127.0.0.1 and talk
to ludwie as a same-origin page. That attack (DNS rebinding) is stopped by the `Host` header: unless the server is
`--public`, every request must name `localhost`, `127.0.0.1` or `[::1]`, and anything else gets 403. The MCP endpoint
has rmcp's own allowed-hosts check as a second layer, turned off for `--public` servers. The Host check is not
authentication: a program can send `Host: localhost` to a ludwie listening on the network, which is why listening
beyond loopback takes a token.

### Cross-site requests: no forms, no `no-cors`

Without CORS, a page on another site can still *send* simple requests (a form post, a `fetch` in `no-cors` mode), even
if it cannot read the answer. ludwie makes every state-changing request impossible to send that way:

- `POST /api/command` requires `Content-Type: application/json`, which no simple request can carry (415 otherwise);
- the MCP endpoint requires `Content-Type: application/json` and `Accept: application/json, text/event-stream`, and
  every request after `initialize` needs the `mcp-session-id` from a response the page cannot read;
- `GET` routes change nothing (the one side effect is encoding an MP3 of a render that exists).

CORS then allows reading answers only from pages served by `http://localhost`, `http://127.0.0.1` or `http://[::1]` on
any port, so a local web app can use the API and a remote site cannot. The allowlist includes every local port, which
means any local web server's pages, consistent with not defending against local processes.

### Your key

A ludwie that only this computer reaches (`studio`, `mcp`, and `serve` on loopback without `--public` or `--token`)
answers only requests that carry your key as `Authorization: Bearer`, compared in constant time, or in its place the
value of that run of ludwie that a page of the studio keeps (below). It takes neither as `?token=` or as a cookie. The
studio's page and its files load without either: they hold nothing of yours. Without it the answer is `401` with
`this ludwie needs its token: the key ludwie's own programs send, which other accounts on this computer cannot read`,
and what to do; an older `ludwie mcp`, `studio` or `doctor` reads that as a ludwie that wants a token.

- **Where it is.** `local-key` in ludwie's settings folder (`ludwie key` names it): 32 hexadecimal digits, 128 random
  bits from the operating system. It is made the first time ludwie needs it, under a hidden name with mode `0600`
  on Linux and macOS, and then linked to its name, so the file is never readable by another account, not even for
  a moment, and two ludwies that start at once agree on one key. On Windows the file takes the access list of the
  account's own `AppData` folder, which other accounts cannot open. A file that holds no key, or on Linux and
  macOS one another account could read, is never used: ludwie makes a new key in its place.
- **Who sends it.** The studio window, `ludwie mcp` (to the ludwie it drives, and to the one it starts) and the
  assistants that start `ludwie mcp`. They send it only to an address on this computer (`http://localhost` or a
  loopback address), never to a `--url` elsewhere, and only to a ludwie there that shows it holds the key (next).
  Claude Code connected over HTTP asks `ludwie key --header` for it at each connection, so it is written in no
  configuration file; Cursor's configuration could only hold it as plain text, in a file that is often readable by
  other accounts or kept in a dotfiles repository, so `ludwie connect cursor --http` is refused.
- **How a program knows the ludwie is yours.** A program of another account can listen on a port of this computer
  before ludwie starts there, or after it stops, and wait for the key. So a program of yours first asks the ludwie
  there a random question: `X-Ludwie-Challenge`, 32 hexadecimal digits, with no key. A ludwie that asks for the key
  answers `401` with `X-Ludwie-Proof`, the HMAC-SHA256, under the key, of the question and the port it listens on.
  A program without the key cannot make that answer, and an answer passed on from a ludwie on another port names that
  other port. The studio, `ludwie mcp` and `ludwie key --header` (for the address Claude Code names in
  `CLAUDE_CODE_MCP_SERVER_URL`) send the key only after a right answer. A program that answers as a ludwie of this
  version or later without the key is sent nothing and driven by no one. A ludwie older than this one asks for no key
  and is sent none.
- **In a browser.** `ludwie serve` prints an address with the key after `#key=`, which a browser never sends. The
  studio's page reads the key there and takes it out of the address at once, so the address bar and the back button
  do not show it. It sends the key as `Authorization: Bearer` to its own ludwie only, never to a server named with
  `?server=`. It then asks that ludwie (`POST /api/session`) for a random value of the run, never the key, and keeps
  it in the browser's `localStorage`, which the browser keeps apart for each port: a reload and the run's other tabs
  send that value instead. It opens nothing once that ludwie stops, and a ludwie started again asks for its address
  again. Downloads go the same way: the page fetches the file with the header and hands it to the browser, since a
  link alone would go without it. A page that is refused shows the ludwie's own words, not the demo.
- **What it does not change.** A ludwie with only your key counts as one nobody else reaches: the chat's agents
  start, and commands read and write wherever you can. A token replaces the key: a ludwie with `--token` or
  `--public` asks for its token alone.

What the key does not do:

- It does not keep out programs of your own account, or an administrator: they can read the file.
- It does not rotate by itself. `ludwie key --new` makes a new one; a ludwie that runs keeps asking for the key it
  started with until it starts again.
- It goes as a bearer once the ludwie has answered. A program that stays connected (the studio window, `ludwie mcp`,
  an assistant over HTTP) asks its question when it connects. When that ludwie stops while the program goes on, and
  a program of another account takes the port before the next request, that request takes the key there. A question
  with each request, or a proof that never sends the key, would close this; until then it is a known gap (below).
- The address `ludwie serve` prints carries the key. On a terminal it shows the key; when its output goes to a file
  or another program, it shows `<your key>` in its place. The browser may keep the address it opened in its history.
  Opened while another program holds its port (that ludwie stopped, and the program took the port), it gives that
  program the key: the page that reads it is the program's. Open the address that the ludwie running now printed.

### Tokens

With a token (`--token`, `LUDWIE_TOKEN`, or the one `--public` makes when it is given none), every request must
carry it as `Authorization: Bearer`, as the `ludwie_token` cookie, or as `?token=`. A request with `?token=` also
sets the cookie, `HttpOnly; SameSite=Strict; Path=/`, and `Secure` when the request came through https, which tunnels
report with `X-Forwarded-Proto: https`; over plain HTTP on a LAN a `Secure` cookie would be dropped, so it is left
off there. The comparison takes the same time wherever the strings first differ. CORS preflights are answered without
the token so a browser can learn what is allowed; the request itself then needs it. A request without the right
token gets `401` with `this ludwie needs its token (Authorization: Bearer <token>, or ?token=<token>)`, which is
how `ludwie mcp`, `studio` and `doctor` tell a ludwie that wants a token from nothing at all.

What the token does not do:

- It does not expire or rotate. Restart with a new token to revoke the old one.
- A `?token=` URL lands in browser history and in the logs of the tunnel and any proxy in between. The bearer header
  avoids that where the client supports it.
- Anyone with the token can do everything you can through the API, including reading and writing files inside the
  shared folders below. Treat it like a password: `openssl rand -hex 16` makes one of the same strength as the
  tokens ludwie makes.

### The phone's page

[Playing from a phone](../guide/phone.md) opens a second port to the network, but only while the studio asks for it
(`POST /api/phone`, which a page on another site cannot send: the main API's guard and CORS stand in front of it) and
only for the page and its few routes, which play the song's sounds and take `add_hits`, `add_notes` and `add_scratch`,
and nothing else. A scratch's `recording` is the one audio a phone sends: a WAV file of at most 10 seconds, in a body of
at most 4 MB, decoded as any recording is and kept as the take. Every request needs the key the QR code carries: 16
random bytes, new each time the page is served, checked in constant time, and kept by the phone as an `HttpOnly;
SameSite=Strict` cookie. Without it the answer is 403. The page's answers carry `Referrer-Policy: no-referrer` (its
address holds the key), `Content-Security-Policy: default-src 'self'` with no inline script, `X-Frame-Options: DENY` and
`no-store`. The traffic is plain HTTP, like the rest of a LAN ludwie: someone who can watch the network can see the
key and play into the song until the page stops, which `DELETE /api/phone`, the window's **Stop sharing** or
quitting does.

### The chat's agents

Starting an agent from the [chat](../getting-started/studio.md#talking-to-your-assistant-from-the-studio)
(`POST /api/chat/agent`) runs a program on the computer ludwie runs on, so a ludwie others reach (`--public`, a
token, or `--files`; not the key of one on this computer alone) refuses it, and a page on another site cannot send it (the API's guard and CORS). The programs
are ludwie's own, fixed: `npx -y @agentclientprotocol/claude-agent-acp@0.120.1`,
`npx -y @google/gemini-cli@0.74.1 --acp` and `npx -y @agentclientprotocol/codex-acp@2.18.0`, the packages that the
[ACP registry](https://github.com/agentclientprotocol/registry) runs, each at the exact version whose options
ludwie's limits were checked against, never one a request names. An exact version keeps an older copy installed on
the computer from answering (`npx` runs one installed for a package named without a version), and a newer release,
whose options can differ, from reaching every ludwie at once: a newer version comes with a ludwie release, once its
limits are checked on it. `npx` is the one the person's own terminal would run: an app opened from a Mac's
Dock or a Linux desktop's menu does not have the folders that the person's shell adds as it starts, so on a Mac and
on Linux ludwie reads the folders that the person's login shell searches when it first starts an agent, and again
when `npx` is not in them, and gives the agent those folders. Reading them runs the shell's start-up files, as
opening a terminal does. The
agent works in the songs folder with ludwie's MCP
tools (`ludwie mcp --url` of this ludwie), and a permission it asks for anything else is refused, and the chat
says so: for a tool not named for ludwie, or one that edits, deletes or moves a file, runs a command, fetches from
the web or names a file it works on, whatever it is called. ludwie's own tools that only read, or only show and play
what the person sees and hears, it may use without asking (`FREE` in `crates/ludwie-server/src/mcp.rs`); the others,
which change the song, write files, change the person's settings or reach beyond the computer (`ASKS`), wait for the
person, who allows or refuses each in the chat. Only the person answers: the MCP `command` tool refuses `chat_permit`,
so an agent cannot allow its own asks. What the person allows for the rest of the run (its changes to the song, or its
saving and exporting) ludwie keeps itself, in memory, and it answers the agent's ask with the agent's "allow once"
option each time, so that no rule the agent keeps outlasts the run. An ask left unanswered when the person stops the
answer, opens a new chat or clears it, or the agent goes is answered `cancelled`, as ACP asks of a client after
`session/cancel`, and an ask the agent takes back (`$/cancel_request`) leaves the chat. Each conversation of the chat
has a session of its own: what a session says, and what it asks, reaches only the conversation it was opened for,
and only while that conversation is open; an ask from a session ludwie did not open is answered `cancelled`. A new
chat closes the session it leaves (`session/close`) where the agent offers that. An earlier conversation opened again
gets back the session it had where the agent offers to load one (`session/load`), else a new one. Deleting a
conversation deletes ludwie's copy of it (its messages and its sessions' ids, in `chats/` in ludwie's settings folder).
ludwie does not yet ask the agent to delete its own copy of the session (`session/delete`, which Claude Code and Codex
offer and Gemini CLI does not), so the agent keeps it where it keeps its sessions, and the chat says so before it
deletes; Claude Code and Gemini CLI delete their sessions after 30 days by default. An agent ludwie started asks the
person's leave before it opens or deletes a conversation, as for any `command`. When it stops, or ludwie quits, its
whole process group goes with it.

That answer only works when the agent asks, so ludwie also limits what it can do without asking, as far as each
adapter lets a client say so (`limits` in `crates/ludwie-server/src/app/acp.rs`):

- Each session starts with instructions that say where it works and that it may use ludwie's tools alone (ACP's
  `systemPrompt`, sent to an agent that advertises it: Claude Code and Codex do; Gemini CLI, which does not, gets
  them in place of its own instructions, below).
- Claude Code gets the Claude Agent SDK's options in the session's `_meta.claudeCode.options`: no setting sources
  (none of the person's settings, hooks, `CLAUDE.md` or plugins), a strict MCP configuration (ludwie's server alone),
  no built-in tool but `ToolSearch` (which loads the descriptions of ludwie's tools when there are many), and
  `allowDangerouslySkipPermissions: false`, on `session/new` and again on `session/load`. Its environment has
  `ENABLE_CLAUDEAI_MCP_SERVERS=false`, so the person's claude.ai connectors do not load.
- Codex gets ludwie's options over the person's own config as it starts (codex-acp's `CODEX_CONFIG`): no shell, no
  image viewing or making, no web search, sub-agents or memories, none of the person's plugins, ChatGPT apps, hooks,
  skills or notifications, and no instructions of its own (`developer_instructions`) or from an `AGENTS.md` in the
  songs folder or above it (`project_doc_max_bytes: 0`). Codex has no switch for all of the person's MCP servers, so
  ludwie first asks Codex for them (`codex mcp list --json`, through the same package, with plugins off, in the songs
  folder) and turns each off by its name (`mcp_servers.<name>.enabled: false`). A server of the person's named
  `ludwie` stays on: codex-acp leaves ludwie's own out when the person has one of that name, and theirs is what
  reaches ludwie. When the list cannot be read, Codex does not start, and the chat says why. Its patch tool, which no
  option turns off, asks first in its read-only mode, and ludwie refuses it.
- Gemini CLI starts with `--approval-mode default --extensions none --allowed-mcp-server-names ludwie --policy
  <settings folder>/agents/gemini-policy.toml`, each option an argument of its own. The policy takes the place of the
  person's own rules: it allows ludwie's tools and `update_topic` (the line in which Gemini says what it is doing),
  and refuses every other tool, which also takes those tools out of what Gemini is offered; its rules rank above
  every rule the person's settings make, and below an administrator's. Allowing ludwie's server alone also lets
  ludwie's tools run without Gemini asking, as ludwie would allow them anyway. `GEMINI_SYSTEM_MD` names
  `agents/gemini.md` in the settings folder, ludwie's instructions in place of Gemini's own. `GEMINI_CLI_TRUST_WORKSPACE`
  trusts the songs folder, without which Gemini starts no MCP server there, ludwie's included; it also lets Gemini
  read a `.gemini` folder in the songs folder, which is ludwie's own. ludwie writes both files before Gemini starts,
  and Gemini does not start when they cannot be written.
- Each session is put in the mode in which the agent asks before it acts, with `session/set_mode` once the session is
  there and before the first prompt: Claude Code's `default` (the adapter otherwise takes the mode from the person's
  settings or from the session picked up again, and that can be `auto`), Codex's `read-only` (also as its
  `INITIAL_AGENT_MODE`), Gemini CLI's `default`. An agent that does not offer that mode does not start, and the chat
  says why. An agent that then switches itself to another mode is switched back, and one that cannot be switched back
  stops, with the reason in the chat.

What is not limited yet, all of it read in the agents' source and not yet confirmed on a run of them: Codex still
reads the person's own instructions in its home folder (`~/.codex/AGENTS.md`, which no option turns off), and a
`.codex/config.toml` in the songs folder may be missing from the list ludwie reads first. Gemini CLI still reads the
person's settings file (`~/.gemini/settings.json`: its hooks run, and so does its tool discovery command, though the
tools it finds are refused), their `GEMINI.md` and saved memories, and `.env` files; and a server the person turned
off under the name `ludwie` keeps ludwie's own from starting. Only a home of ludwie's own for each agent
(`CODEX_HOME`, `GEMINI_CLI_HOME`) would leave out all of the person's setup, and the person would sign in to each
again in ludwie. Codex itself comes as the adapter's dependency (`@openai/codex` `^0.180.0`), so a 0.180 patch
release of it reaches ludwie without a ludwie release.

The demo pairs with a phone through a room of the site's relay instead (`site/worker/room.js`, a Durable Object). A
room is named with 128 random bits that only the demo's QR code carries, takes one tab as its host (the same tab again
after a reload, which keeps the name) and four phones, and only pages of the site's own origin may join it. It passes a
phone's requests to the host, tagged with an id it gives the phone, and the host's answers to that phone alone; it keeps
nothing. The demo, like the server, makes nothing of a phone's requests but its sounds and `add_hits`, `add_notes` and
`add_scratch`.

### `--public`

`--public` lifts the Host check so a tunnel's or a LAN's host name is accepted, and switches on the file policy below.
A public ludwie always has a token: without `--token` it makes one from 16 random bytes from the operating system
and prints it once the port is bound:

```text
ludwie at http://127.0.0.1:7920: web UI at /, API at /api, MCP at /mcp (token required)
shared with a new token: open http://127.0.0.1:7920/?token=<token> (through your tunnel, its address with ?token=<token>), or send Authorization: Bearer <token>. --token sets your own.
```

Each start makes a new one, so a restart revokes the last. `--host` with any address but loopback makes one the same
way, with or without `--public`: the Host check refuses browsers, but a program on the network can send
`Host: localhost`, so only the token keeps it out.

## Files

### The policy

A ludwie only you can reach reads and writes wherever your user can, because that is what a local app does. A
shared ludwie (`serve --public`, `serve --host` with an address other than loopback, or `serve --files <dir>`)
checks every path it is given against a list of roots,
`config::shared_roots()` plus the `--files` folders:

- **Reading** (`config::path_allowed`): the path must exist and, canonicalised (symbolic links and `..` resolved),
  start with one of the canonicalised roots. `config::read_error` turns a refusal into a message. Used for scripts'
  `.s(path)`, `load` / `open` (and every audio file a loaded blueprint plays), the release's artwork, and every
  command that reads a recording: `analyze`, `remake`, `add_take`, `sample_song`, `sample_pieces`, `extract_groove`,
  `transcribe_drums` and `assess_voice`.
- **History** (`History::keep_steps_while`): a song's `history.jsonl`, in its folder or in a project file, is text
  its sender wrote, and undo or redo would bring back the songs it holds without the reading check. A shared ludwie
  keeps the undo and redo steps only as far as their songs play files that pass it, and says so when it cuts them;
  the log itself stays whole. A copy of a song recovered after a crash must pass the check too, or it stays on offer
  for a ludwie that is not shared.
- **Writing** (`config::write_allowed`): the nearest existing ancestor of the path must pass the reading check, and
  every remaining component must be a plain name, so `allowed/../outside` and `allowed/missing/../../outside` are
  refused. Used for `save`, `export`, the release kit, a project unpacked into the songs folder, and where a take is
  kept.

`config::shared_roots()` is the song folder (`~/Music/ludwie`), ludwie's cache folder, the sample packs folder and
the two Apple Loops folders. Sample-pack instruments and Apple Loops one-shots are found by name, not path, and stay
available. The command line is not subject to the policy: you are running it.

### Its limits

- **Check, then use.** The check and the use are separate system calls. A local process that can swap a path for a
  symbolic link between them can redirect a read or write; local processes are outside the model, and a remote token
  holder has no command that creates links.
- **Links already inside a root.** Writing `song.wav` into a folder follows a symbolic link already there. If you keep
  links inside `~/Music/ludwie` to places you do not want written, a token holder can write through them.
- **Existence.** `config::read_error` says `<path> does not exist` only for a path that would be inside the roots;
  any other path gets `<path> is outside the folders this ludwie may read`, whether it exists or not. A token
  holder learns which files exist only inside the folders it may read anyway.
- **Roots that do not exist yet.** Roots are canonicalised, and one that does not exist is left out. Until
  `~/Music/ludwie` exists, a shared ludwie refuses to save there (`<path> is outside the folders this ludwie may
  write`), including the default `save` without a path. This is listed as a known gap below.
- **Unshared mode is open.** An assistant connected to an unshared ludwie can open and save files anywhere your user
  can, through `open`, `save` and `.s()`. That is the trust you give it by connecting it; `serve --files <dir>` fences
  it in.

### Scratch folders

A song on its way to the system's AAC or Apple Lossless encoder (`afconvert` on a Mac, `ffmpeg` elsewhere) is
written into a scratch folder in the system's temporary folder, and the encoder writes its file there. The folder is
new each time, has a name that no other program can guess, is for your account alone (mode `0700` on Linux and
macOS), and is removed when the encoder is done (`ludwie_os::files::private_scratch_dir`). Where all accounts share
the temporary folder (Linux's `/tmp`), another account could otherwise make the folder first, read the song, or put
a link where the encoder writes. A Mac gives each account a temporary folder of its own, and Windows keeps it in the
account's profile.

## Scripts

Scripts come from you, from assistants, from files you open and from printed songs, so they run in a sandbox
(`script::limits`):

- no file, network or process functions exist; the only file access is resolving `.s(path)`, under the file policy;
- `import` finds no modules (`DummyModuleResolver`) and `eval` is disabled;
- 5 million operations, 10 seconds, call depth 64, expression depth 128 (64 in functions), strings of 200,000
  characters, arrays of 10,000 items, maps of 1,000 entries;
- a pattern query may do 4 million steps of work and make 262,144 events; `*`, `/`, `fast`, `slow` and `ply` take
  factors above 0 and up to 256; a track may play 1,024 notes per bar; mini-notation is limited in length (4,096
  characters), nesting (64), repeats and euclidean steps (256);
- a song is at most 512 bars and 20 minutes, with at most 64 tracks and 12,000 track-seconds (20 tracks of 10
  minutes), because a render holds every track in memory; this is checked after every script and edit and again
  before rendering, where a pattern with several sounds counts as a track for each.

The fuzz targets run arbitrary text through the parser and the script engine every week. The event budget is what
bounds a query's memory. `track("x", s("bd*100000000"))` is refused while parsing, and the whole `ludwie script`
process peaks at 33 MB; the densest pattern the speed limit allows, `track("x", s("[bd*256]*256"))`, stops at the
event budget with the process at 134 MB.

Pattern tracks in a blueprint are code: arranging a song evaluates them, with the same sandbox and only the pattern
functions.

## Files and blueprints you open

- **A project double-clicked**, or handed to `ludwie studio FILE`, opens as one chosen with **Open** does, with the
  same limits: the file is read whole only up to 300 MB, and it unpacks into a song folder of its own, refused when a
  file in it would land outside that folder or it would unpack to more than 2 GB or 10,000 files. On a Mac the system
  hands the app its files as an Apple Event, taken by `ludwie-os`'s `mac` module. With the call that asks Windows for
  the computer's memory, it is ludwie's only `unsafe` code in a build that ships, for its calls into the Objective-C
  runtime, each block saying why it holds (`clippy::undocumented_unsafe_blocks` is denied in that crate). The one other
  is the counting allocator of `ludwie-caches` (its feature `count-heap`), which only tests and the studio's build for
  tests have, with the same lint.
- **Audio** is decoded by symphonia, a Rust decoder, in `ludwie-decode`, which forbids `unsafe` code itself; the Opus
  symphonia finds by opus-pure, a Rust decoder too, with no C. When neither can read a file and ffmpeg is installed, ffmpeg decodes it, and earshot decodes with ffmpeg whenever
  it is installed, to match the Python reference: C code, run as a separate process with the file name as an
  argument (never through a shell) and `-nostdin`. `LUDWIE_FFMPEG=none` turns that off. Every ffmpeg and ffprobe
  input goes through `ludwie_decode::ffmpeg_input`, which allows only the `file` protocol and the demuxers of
  files that hold their own audio. A playlist (`.m3u8`) or a list of files is refused, because it would make ffmpeg
  open files the path check never saw, outside the folders of a shared ludwie.
- **Decoding is bounded**: a file gives at most 30 minutes of stereo at 48 kHz (`MAX_SAMPLES`, as many samples in
  other layouts), and a longer one is refused (`TooLong`) before it fills the memory. ffmpeg is asked for no more
  than that (`-t`), and its output is read as it comes.
- **Blueprints** are data, with three things in them that act: pattern code (sandboxed, above), file paths (checked by
  the policy on a shared ludwie), and numbers. Lengths are bounded, but not every effect parameter is, so a
  hand-crafted blueprint can make a render slow or large within the song-length limit. Open blueprints from people you
  trust as you would open their project files in a DAW.
- **Text that reaches an assistant**: song titles, sound names and file names from a blueprint or a file appear in the
  MCP tools' answers, where they could carry instructions aimed at the assistant (prompt injection). ludwie passes
  them through as data; the assistant's host decides what to trust.

## Downloads

| what | from | checked |
|---|---|---|
| CLAP and AudioSet models | huggingface.co, at pinned revisions | SHA-256 of every file, pinned in `earshot/src/models.rs`; a mismatch is deleted and never used |
| the command palette's models (potion-base-8M, Needle 3, Whistle) | huggingface.co, at pinned revisions | the size and SHA-256 of every file, pinned in `ludwie-intent`'s `model.rs` and `needle.rs` and `ludwie-session`'s `hearing.rs`; a mismatch is deleted and never used. Needle's adapters are built into ludwie, and are refused if they were taught with other tools than ludwie gives the model |
| curated packs from GitHub | raw.githubusercontent.com at pinned commits | the commit pins the content; sizes against GitHub's listing when there is one |
| curated Strudel maps | the map and every file it names on raw.githubusercontent.com at pinned commits | the commit; a map whose `_base` names a branch is pinned to the map's commit, or by the registry's `map_base`, and an install refuses a file that is not at a commit |
| `tr909`, the FreePats organ | audiorealism.se, freepats.zenvoid.org (archives) | the size and SHA-256 in the registry; a mismatch, in a download or in the cache, is deleted |
| Strudel maps you add | any URL you give, HTTPS or HTTP | nothing beyond the length, and at most 1 GiB a file |

Archives are unpacked into a scratch folder with the system's `tar` (or `unzip`, `7z`); bsdtar and GNU tar strip
absolute paths and refuse `..` members by default. Every symbolic link in the unpacked tree is then deleted, and the
walk over it follows none, because a member named like a sample but linking to `~/.ssh/id_rsa` would otherwise be
copied into the pack. The members are copied into the pack under sanitised relative paths (`..` cannot survive
`sanitize`), so what lands in the pack's folder stays inside it. A download whose size is not known in advance stops
at 1 GiB, and one that sends more than its known size is cut off. A `GITHUB_TOKEN` in the environment is sent only to `api.github.com`. Every sample is audio and goes through the
decoder above. The packs on an unclear licence are opt-in and refuse to install without `--accept-licence`.

## Releases and the build

- Release archives are built by the release workflow from `main` after a reviewed release pull request, with a
  `SHA256SUMS` file and a build provenance attestation. The install scripts come with each release and are in its
  sums, and they check the archive they download against them. `gh attestation verify <archive> --repo
  ludwieapp/ludwie --signer-workflow ludwieapp/ludwie/.github/workflows/release.yml --source-ref refs/heads/main`
  checks where an archive was built, for people with read access to `ludwieapp/ludwie`. [0009 Releases through pull requests](../design/0009-releases.md) explains the
  process.
- The release workflow runs only on `main` (and on the hotfix branches, which only admins can push), and on a push
  only for the merge of a release PR. None of its jobs restores a cache: a cache is written by whatever ran in an
  earlier job on `main`, so restoring one would let that code into the archives. The jobs that hold tokens run no
  cargo, and the tokens are secrets of environments that only `main` may use. The site is built without secrets and
  deployed by a job that only uploads it.
- Third-party GitHub Actions are pinned by commit SHA, checkouts do not keep credentials, and workflow permissions are
  the minimum each job needs. Tools downloaded in CI (lychee, actionlint, zizmor, gitleaks, OSV-Scanner, Opengrep and
  its rules) are checked against SHA-256 sums.
- zizmor checks every workflow and action on each pull request for the known security mistakes of GitHub Actions:
  injections into scripts, tokens wider than the job needs, dangerous triggers, caches a pull request could poison. A
  finding it leaves out has its reason beside its line, or in `.github/zizmor.yml`.
- Opengrep checks the code each change adds against Semgrep's community rules for Rust, JavaScript, Python and shell:
  scratch files in the shared temporary folder, certificate checks turned off, weak hashes, commands built from input
  and the like. A finding fails CI's *security patterns* job when the commit the change started from does not have it
  too, so the findings of the code as it was, each read once, do not stop every change. A finding that is not a real
  problem is marked on the line before it, `// nosemgrep: rust.lang.security.temp-dir` (the rule's name, without the
  folder of the rules), with the reason beside it. The rules are licensed for internal use only (Semgrep Rules License
  v1.0), so CI downloads them at one commit for each run, and they never go into the repository or a release.
- No commit carries a secret or a person's details. gitleaks scans each commit for secrets and for personal data (a
  phone number, a private email address, a card number, a date of birth) before it is made, again before it is pushed,
  and once more in CI; `scripts/pii-check.sh` checks the same changes against a list of the maintainers' own details,
  kept on their computers and in a CI secret, never in the repository.
- `cargo deny` checks every dependency's licence, advisories and source on every pull request; dependabot proposes
  updates.
- Building `earshot` downloads a prebuilt ONNX Runtime through the `ort` crate (its `download-binaries` feature), which
  is linked statically. That download is a build-time dependency on the `ort` project's hosting.

## Known gaps

These are open, and listed so that nobody has to rediscover them:

1. Sample pack archives (`tr909`, the FreePats organ) and user maps are not pinned by hash; a compromised host could
   serve different audio. GitHub-hosted packs are pinned by commit.
2. The token and your key never expire. A `?token=` URL stays in browser history and in proxy and tunnel logs, and
   the address with your key may stay in browser history.
3. Caches do not shrink by themselves: decoded audio and Apple Loops cuts on disk, a session's last ten renders (other
   sessions' are deleted after 12 hours), and the one-shot and warp caches in memory. A token holder who keeps
   rendering and saving can fill the disk.
4. `cancel` stops a mutation or an evolution after the current step but never a render, which runs to its end.
5. A program that stays connected to a ludwie on this computer checks that the ludwie holds your key when it
   connects, not before each request ([Your key](#your-key)). If the ludwie stops while the program goes on, a
   program of another account that takes the port first gets the key with the next request.
6. The address with your key, opened while a program of another account holds its port, gives that program the key
   ([Your key](#your-key)): the page that reads it is that program's. It needs the person to open an address of a
   ludwie that has stopped.

Report anything else privately, as SECURITY.md describes.

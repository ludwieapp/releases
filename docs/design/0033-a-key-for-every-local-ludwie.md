# 0033 A key for every ludwie on this computer

Status: accepted

## Context

A ludwie that nobody else reaches (`ludwie studio`, `ludwie mcp` with a session of its own, `ludwie serve` without
`--public`) listens on 127.0.0.1 and asked for no key. Web pages were kept out already: the `Host` check stops DNS
rebinding, CORS lets only pages of this computer read an answer, and every request that changes something needs a
content type that a page on another site cannot send without the browser asking first.

Every program on the computer could connect to 127.0.0.1 and send commands, though, the programs of every other account
included. `load` opens any path, `save` and `export` write where they are told, and the audio routes read files. On a
computer one person uses, that gives their programs nothing they lack. On a computer that several people share, it is a
way from one account into another's files.

A shared ludwie (`--public`, or an address others reach) asks for a token already.

## Decision

- **One key a person, in a file only their account can read.** `local-key` in ludwie's settings folder, 128 random
  bits as 32 hexadecimal digits, made the first time a ludwie needs it, kept from one start to the next. It is made
  under a hidden name, with mode `0600` on Linux and macOS, and then linked to its name, so that no other account can
  read it at any moment and two ludwies that start at once share one key. On Windows it takes the access list of the
  account's `AppData` folder. A file that is not a key, or on Linux and macOS one that others may read, is replaced by
  a new key.
- **A ludwie on loopback asks for it as a shared one asks for its token**: as `Authorization: Bearer`, or as
  `?token=`, which leaves the browser a cookie. Without it the answer is 401, with a message that tells an earlier
  `ludwie mcp` or `studio` that the ludwie wants a token.
- **The cookie holds a value of one run, never the key.** A browser sends a cookie to every port of the computer's
  name, where a program of another account may listen. So `?token=` with the key sets `ludwie_key_<port>` (`HttpOnly`,
  `SameSite=Strict`) to a random value of that run of ludwie, which opens nothing once that ludwie stops, and a cookie
  per port lets two ludwies of the person share a browser.
- **A ludwie shows that it holds the key before a client sends it.** A program of another account can listen on the
  port before ludwie starts, or after it stops. A client first asks with a random question (`X-Ludwie-Challenge`) and
  no key; the ludwie answers on its 401 with `X-Ludwie-Proof`, the HMAC-SHA256, under the key, of the question and the
  port it listens on. The port keeps a program on another port from passing a real answer on as its own, and a new
  question each time makes an answer seen before worth nothing. A program that answers as a ludwie of this version
  or later without the proof is sent nothing and driven by no client; an older ludwie asks for no key and is sent none.
- **The clients send it by themselves.** The studio window and `ludwie mcp` read the file and send the key, only to an
  address on this computer and only after the proof; the window sends it to the one ludwie it opened on.
  `ludwie key --header` checks the address Claude Code names (`CLAUDE_CODE_MCP_SERVER_URL`) the same way and gives no
  header for a program that fails. `ludwie serve` prints a link with the key in it, on a terminal only.
- **The key does not make a ludwie shared.** The chat's agents still start, and commands read and write wherever the
  person can. A token, where there is one, takes the key's place.
- **Assistants over HTTP ask for it at each connection.** `ludwie connect claude-code --http` sets Claude Code's
  `headersHelper` to `ludwie key --header`, so that the key is written in no configuration file. Cursor's
  configuration can hold a header only as plain text, in a file that is often readable by other accounts or kept in a
  dotfiles repository, so `--http` is refused for Cursor, whose `ludwie mcp` sends the key.
- `ludwie key` names the file and never shows the key; `ludwie key --new` makes a new one.

Rejected: a new key at each start, which would make the settings of an assistant connected over HTTP go stale at every
start; a Unix socket or a Windows named pipe with the account's permissions, which browsers and MCP clients over HTTP
cannot open; asking the system which account holds the other end of each connection, which differs on each system
and is racy; and the key itself in the browser's cookie, which a browser would send to a program on any other port.

## Consequences

- Another account on the same computer, and a web page, cannot drive the person's ludwie or reach their files through
  it. The person's own programs and an administrator can still read the key, as they can read the person's files.
- A browser tab opened on the bare address shows `this ludwie needs its token`; the address `ludwie serve` prints opens
  the studio. A script that calls the HTTP API sends the key (`ludwie key --header` prints the header).
- An assistant connected over HTTP before this change, and one set up with an older copy of ludwie, are refused until
  they are connected again from this version, as the changelog's upgrade note says.
- The key does not rotate by itself. After `ludwie key --new`, a ludwie that runs asks for the key it started with
  until it starts again.
- Two ludwies that find a bad key file at the same moment can each put a key of their own in its place; the one whose
  key is not kept refuses every program until it starts again.
- A browser tab asks for the link again after its ludwie starts again: the cookie it kept was of the run before.
- The cookie still opens its run of the ludwie to a program on another port: a browser sends it to every port of the
  computer's name, so a page of another program that the person opens in the same browser gets it. Storage that the
  browser keeps apart for each port, with the key sent as a header, would close this; it is a known gap in the
  security model.
- A client checks the proof when it connects, not with each request. When its ludwie stops while the client goes on,
  a program of another account that takes the port before the client's next request gets the key with that request.
  A proof with each request, or a challenge and response that never sends the key, would close this; it is a known gap
  in the security model.

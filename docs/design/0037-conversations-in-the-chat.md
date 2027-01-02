# 0037 Conversations in the chat

Status: accepted. Phases 1 (a new chat, and a session for each conversation) and 2 (the list of earlier
conversations) are built; phases 3 and 4 follow.

## Context

Until 0.23, the studio's chat was one conversation. It went on from one assistant to the next, so an assistant
started for a new task read the talk of the task before, and the only way to start afresh was **Clear the chat**,
which deleted everything. An assistant that ludwie started (Claude Code, Codex, Gemini CLI) kept one session for the
whole chat, and the end of an answer that was stopped could still arrive after the person had moved on.

The Claude Code and Codex extensions for code editors set the standard the chat is measured against: a new
conversation in one click, the earlier ones in a list to open again, and each conversation with a session of its own.

## Decision

- **ludwie keeps the conversations itself.** Each conversation is a file in `chats/` in ludwie's settings folder, one
  message a line, in the form `chat.jsonl` had. An index, `chats/index.json`, holds each conversation's head: its
  id, its title, the assistant ludwie started for it, when it began and last changed, and the session each assistant
  has in it. The index is written whole beside the old one and renamed over it, so a crash never leaves half of one.
  The chat keeps the lines that no assistant keeps (an ask and its answer, a refusal, a failure), and the messages of
  assistants that listen over MCP, which exist only in ludwie.
- **Message ids are one count across all conversations,** so an assistant over MCP, which waits for the message after
  the last id it saw, never misses a message or reads one twice when the person changes conversation, after a
  restart too.
- **One list for the install,** newest first, not a list for each song: a chat often makes or opens another song, and
  a new song has no file until it is saved.
- **The running assistant changes session on the connection it has.** **New chat** stops an answer under way, closes
  the session it leaves where the assistant offers that (ACP's `session/close`, waited for at most 5 seconds), and
  starts a new session. An assistant started again picks up the open conversation's session where it can (ACP's
  `session/load`). ludwie maps each session to its conversation, and writes what a session says only while its
  conversation is open: what an earlier session still says goes nowhere, and its asks are answered `cancelled`.
- **Another assistant starts a new conversation**, unless nothing is said yet in the one open; the conversation of the
  assistant before stays.
- **A new chat on an empty conversation changes nothing.** A conversation with only the chat's own notes in it counts
  as empty.
- **Moving over.** The first start with conversations makes the 0.23 chat conversation 1, with its sessions, and its
  ids go on. The old files stay as they were, so an earlier ludwie still opens its chat; it does not see the
  conversations.

Rejected: the assistants' own sessions as the list (Gemini CLI lists none, a list would start an assistant to show
itself, the chat's own lines and the assistants over MCP would be lost, and Claude Code and Gemini CLI delete their
sessions after 30 days); one SQLite database, a new dependency for a list of some hundred heads; one file for every
conversation, which a delete would rewrite whole; and starting the assistant again for each change of conversation,
a new process and its start each time.

## Phases

1. The store, moving over, **New chat** (its button, Shift+C, the palette, the `chat_new` command), a session for each
   conversation, and another assistant opening a new conversation.
2. The list of earlier conversations, with search: `GET /api/chats`, an MCP tool, opening and deleting a
   conversation, and the panel's list. Measured before it ships: the list of 1,000 conversations in under 50 ms, a
   search in under 200 ms. As built, its test (1,000 conversations, 1.15 million words) lists them in 23 µs and
   searches in 55 ms the first time, when it reads the conversations' words, and in 33 ms after. A search reads each
   conversation's words, with no index: an index of every word took longer to build than a search without one takes.
3. Titles from the assistants, renaming, and a delete that also deletes the assistant's own copy of the
   conversation (ACP's `session/delete`, where the assistant offers it). Until then the delete says that the
   assistant keeps its copy.
4. An answer that goes on in its own conversation while the person reads another.

From phase 2 the list's delete, which asks first, takes the place of **Clear the chat**; the button stays only where
ludwie keeps no conversations, and the `clear_chat` command keeps its meaning (the open conversation goes, and a new
one opens).

# 0034 Audio kept by what it holds

Status: accepted

## Context

A song names each sound by a path. The path can name a file of the installed packs, a file in the person's own
folders or a take in the song's folder. In the browser, it can also name audio that the page fetched, which the engine
keeps in its memory until the page closes. A path tells where a file is, not what the file holds. This causes three
problems:

- A new version of a pack, a pack that the person removes or a file that the person moves changes the audio that a
  song plays, or stops it.
- A project that goes to another computer must collect its files and give them new names.
- In the browser, the engine's memory grows with each recording that a song plays, because nothing releases that
  audio. Undo also reaches earlier songs, and their audio must stay in memory too. In a measurement of December 2026,
  the engine kept each new song two times, about 0.7 MB for each second of the song.

Later, a song becomes a document that the person and their agents edit at the same time. That document names its audio
and does not hold it.

## Decision

- **An asset is a file that does not change after a store keeps it**: a recording, a sample, a take, a part that ludwie
  makes from other assets, or a song's cover. Its id is the BLAKE3 hash of its bytes. Thus the same bytes are one
  asset, which a store keeps one time, from all sources. A song names an asset as `asset:<id>.<ext>`, in the places
  where it names a file now. The extension stays, because code reads the kind of a file from it.
- **Each asset has a row.** The row tells what the asset is and what its file is. It also tells each time that the
  asset came in:
  - From where: a record of an online library, a file of a pack, a file of the person's own (by its name only, because
    a folder can show the person's name), a take, audio that ludwie makes from other assets (with the method), or an
    Apple loop.
  - Under which licence: its name and terms, the credit that it asks for, and whether it lets the person give the file
    to another person or device, or sell music that uses it. A licence that asks for a credit must give the words of
    the credit. A file of a pack and an Apple loop always stay on their computer, because each computer installs them.
    Audio that ludwie makes from other assets has the strictest licence of those assets.
  - By whom and when. An actor brings in each asset. An actor's id is random: one for each install of the app, one for
    each browser profile and one for each agent. The id does not show who the person is.

  ludwie makes the credits from the rows. The rows also tell which files a project file can carry.
- **Stores keep the assets and their rows behind one interface.** The interface is asynchronous, because a browser's
  storage is asynchronous. One store keeps assets in memory. One store keeps them in a folder of the computer, one
  folder for each device, so that ten songs that play one sample keep one copy. One store reads several stores in
  sequence, as one store. One store keeps them in the browser's own files, which only ludwie's pages can see, with a
  folder for the engine of each tab. Where a browser gives the pages no files (Firefox's private windows), one store
  keeps them in the browser's database for ludwie's pages, with a database for the engine of each tab. A server comes
  later. All stores pass the same tests, the browser's stores in a browser.
- **A store compares bytes with their id** when the bytes come in, and before it gives them out. If a file changed
  after the store kept it, the store gives an error and ludwie does not play the file. When ludwie puts the same bytes
  in again, the store repairs the file.
- **The browser's store writes each file in place**, because the browsers have no standard way to rename a file. It
  writes the bytes before their row, so a row never names bytes that are not there, and it compares the bytes with
  their id when it reads them, as every store does. The database store writes the bytes and their row in one
  transaction, which the browser writes completely or not at all. When the engine of a tab ends, its folder or its
  database stays until the next engine starts: a lock that the browser releases when the engine ends shows which
  folders and databases are no longer in use.
- **Many programs can share the folder store.** The store writes each file under a temporary name, then gives it its
  name. Thus a crash leaves no file that is only partly written. A program changes a row only while it holds a lock,
  and all programs on the computer use the same lock. Thus when two programs, or two versions of ludwie, add to one
  row at the same time, the row keeps the two additions. When a version of ludwie reads a row that a later version
  wrote, it keeps the parts that it does not know as they are. It does not open a folder that a later version made in
  a format that it does not know.
- **The collector moves the assets that it removes to a separate folder**, and they stay there until the collector
  purges them. Thus a mistake of the collector does not lose a person's audio.
- **A render never waits for a store.** The session fetches and decodes all the audio that a song plays before the
  render starts.
- **A project file carries the rows of the files that it leaves out.** The store keeps a file of a pack and an Apple
  loop as it keeps all audio. The row tells which pack, which version of the pack and which file, or which Apple loop.
  A project file does not carry these files, but it carries their rows, as `assets/<id>.json`. When another computer
  opens the project, ludwie finds each file by its row: in the installed pack that has the same name, or in the Apple
  loops of that computer. ludwie keeps the file with the licence that it has on that computer, because a row in a
  project file tells only what another computer said. When ludwie cannot find a file, it tells the person which sound
  it is and why it is not there.
- **A hit that ludwie cut from an Apple loop is audio that ludwie made.** Its row names the loop by its id, and tells
  the method: the drum, the seed and the version of the code that cut it. The store keeps the loop with the hit, and a
  project file carries the rows of both. Another computer cuts the hit again from its own copy of the loop. If the hit
  that it cuts is not the same, the song plays the new hit. ludwie tells the person that the hit can sound a little
  different. ludwie does not cut a hit by the method of a later version of its code.
- **A search for files does not stop an edit for a long time.** Some packs get a file from the internet when it plays
  for the first time. A search gets each such file one time, for not more than 30 seconds in all, and stops after the
  first failure. ludwie tries a file that failed again after 10 minutes.

Rejected:

- Paths with a check of each file. A path still does not tell what a file holds, and a project must still collect and
  rename its files.
- A copy of the audio in each song's folder. Ten songs that play one sample then keep ten copies, and the browser has
  no folders.
- Packing the audio in the engine's memory. Packed audio keeps 53% to 80% of its size, so the memory still grows.
- A shorter undo, which takes the person's history away.
- A hash of 32 bits, which can give two files the same id, and SHA-1, because people can make two files with the same
  SHA-1 hash.

## Steps

1. The crate `ludwie-assets`: the ids, the rows, the store in memory, the store in a folder, the store that reads
   several stores, and the tests that all stores pass. Nothing uses it yet.
2. ludwie reads a song's audio through a store. When a song plays a sample for the first time, ludwie copies the
   sample into the store with its row. ludwie makes the credits from the rows. When ludwie opens a song or a project
   file of an earlier version, it puts their audio into the store and does not change their folders. The files of packs
   and Apple loops go into the store last, when a project file can tell another computer where it finds them. A hit
   that ludwie cuts from an Apple loop goes in after them, as audio that ludwie makes, with the method, so that another
   computer can make it again.
3. The caches of decoded and stretched audio count their bytes and stay in one budget.
4. The browser gets a store of its own. Then the engine's memory holds only the audio that it plays.

## Consequences

- A computer keeps one copy of each sample, for all the songs that play it.
- A song plays the audio that it played when the person made it, also after changes to the pack or to the person's
  file.
- The project file carries a song's audio to another computer, but not the files of packs or Apple loops. It carries
  their rows, and the other computer finds the files in its own packs and Apple loops. The other computer must have the
  same packs. If its pack has a different version of a file, the song plays that version, and ludwie tells the person
  that the song can sound different.
- Another computer cuts each hit that ludwie cut from an Apple loop again, from its own copy of the loop. Where the
  loop or the computer is different, the hit can sound a little different, and ludwie tells the person.
- The disk keeps more. The store keeps a copy of each sample that a song plays, also when a pack has the same file.
  It keeps each recording while a version that the person can go back to plays it. The space comes back only when the
  collector purges.
- A store reads all of a file to compare it with its id. It does this when it keeps the file and each time that it
  gives out the full file. Before it gives out parts of a file, it reads the file one time.
- A song's folder does not hold its audio. The audio is in the store's folder next to the songs
  (`~/Music/ludwie/assets` on a Mac). Thus a backup of the songs must also get that folder, and a copy of only the
  song's folder on another computer has no audio. The project file carries it.
- A folder store has a format number. An earlier version of ludwie does not open a folder that a later version wrote
  in a new format. After such an update, a person who goes back to the earlier version cannot use the audio.

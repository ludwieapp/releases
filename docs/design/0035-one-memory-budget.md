# 0035 One memory budget for the audio kept to use again

Status: accepted

## Context

The engine keeps audio in memory, so that it does not make the same audio again for each render:

- the samples that it decodes from the files of the packs;
- the loops that it stretches to the tempo of a song;
- the one-shots of the drums and the samplers;
- the stems that it separates from a recording.

Each of these had a store of its own. Only the decoded samples had a budget (3072 MB). The other stores grew with each
song that a session made. In a measurement of December 2026, the stretched loops grew by about 70 MB for each new song:
they were 373 MB after five songs. The engine in a browser has at most 4 GB of memory, and it stopped at 2.6 GB.

## Decision

- **One budget.** Each kind of audio that the engine can make again is a shelf of the crate `ludwie-caches`. All the
  shelves share one budget, in bytes. When they keep more than the budget, the audio that was used least recently goes
  first, until they keep four fifths of the budget.
- **Audio in use stays.** A shelf does not drop audio that a render holds at that time. Thus the engine never keeps the
  same audio in memory two times. When the render has made its tracks, it releases that audio, and the shelves make
  room.
- **The size of the budget.** `LUDWIE_CACHE_MB` sets it. If it is not set, the budget is one eighth of the memory of
  the computer, from 512 MB to 4 GB, and 512 MB in a browser. `ludwie-os` reads the memory of the computer. On Linux,
  it reads the limit of the control group of the process too, and uses the smaller value. `LUDWIE_PACKS_CACHE_MB`, the
  variable of the earlier budget, sets the budget if `LUDWIE_CACHE_MB` is not set.
- **Audio that ludwie cannot make again is on no shelf.** A page gives some files as their bytes. No disk has those
  files, so the engine cannot decode them again, and it keeps them. In a browser, the engine then puts the recordings
  and takes among them into the store of its tab ([0034](0034-audio-kept-by-what-it-holds.md), step 4). From then on,
  their decoded audio is on a shelf like the rest, and the engine reads them from the store again when they went. The
  files of packs that a page gives stayed outside the budget at first (the amendment below changes this). The tracks
  of the last render of a session are on no shelf
  either: the next render uses them again, and the live mix plays from them. They are the tracks of one song, and each
  render replaces them, so they do not grow with the session.

## Consequences

- The audio that the shelves keep stays under the budget, for any number of songs in a session. When a song needs
  audio that went, the engine makes it again. On a computer, it reads it from the cache on the disk if it can.
- Measured in December 2026 on a computer with 8 cores and 15 GB of memory: 20 remakes of real songs in one session,
  each program run two times, in an order that cancels a slow drift of the computer.
  - With the default budget (about 1.9 GB there), the shelves kept 1703 MB after the 20th remake. Nothing went, and
    the memory in use was the same as before the change.
  - With a budget of 256 MB, the shelves kept at most 252 MB after each remake. The stretched loops kept fell from
    928 MB to 171 MB on average, and the memory in use fell by 29%.
  - A remake took 0.65% longer with the default budget (95% interval: 0.31% to 0.98%), and 0.55% longer with 256 MB
    (0.41% to 0.69%). The bar, set before the measurement, was 1%.
- The tracks of a long song are not under the budget, and the memory of a render grows with the length of the song.
  A later change makes the tracks in pieces.

## Amended: the files of packs in a browser (22 December 2026)

The engine in a browser fetches the files of the packs that a song plays from the site, which can give them again.
Each file that it fetched stayed in memory until the tab closed, so the memory grew with each song that played other
instruments. This amendment puts those files under the budget:

- **They are on the shelf of the decoded samples**, as the files that ludwie decodes from a disk are.
- **The engine holds the files of the song that it renders.** At the start of each render, it holds the files of the
  song that are in memory, in place of the files of the song before, and it holds each file that it fetches for the
  song as it comes. Thus the files that come do not push out the files of the same song.
- **A file that went is fetched again** before a song plays it. The site lets the browser keep the files of the packs
  for a day (`/studio/packs/*` and `/studio/packs-more/*` in `site/_headers`), so the browser's cache usually gives
  it.

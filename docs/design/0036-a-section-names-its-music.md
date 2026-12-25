# 0036 A section names its music

Status: accepted for the song's format and the arranger. The choice of each section's music is a later change, and
it ships only if its benchmark passes (see below).

## Context

The arranger writes one cycle of each part that the theory engine writes (bass, chords, pads, keys, leads and
arpeggios) for each progression. Every section on that progression plays the cycle again. In the genre templates, every
form that has a verse and a hook or a drop puts them on one progression. The composer gives the hook chords of its own
in at most about a third of the songs that have a verse and a hook. In the other songs, the verse and the hook play the
same notes in every part, and the song does not develop from section to section.

A measurement of December 2026 compared ludwie's songs with real songs of the same genres, phrase by phrase, in 20
genres, with 10 songs by ludwie in each. In hip hop, the median song by ludwie brought new music in 25% of its phrases
after the first, and the median real song without a voice in 60%. In alt rock, the medians were 26% and 87%. In 11 of
the 20 genres, the gap was a quarter of the phrases or more. In genres built on a loop, such as deep house and tech
house, ludwie's songs were near the real ones.

## Decision

- **A section names its music.** `SectionSpec::music` is a number. Music 0 is the progression's own music, which every
  section played before this change. Any other number is a variation of it. Sections with the same progression and the
  same music play the same notes. A song without the field reads every section as music 0, and music 0 is not written.
- **One stream for each music.** `compose::stream(prog, music)` is the one place that turns a section's progression
  and music into the stream that the part writers take. For music 0 it is `hash_str(prog)`, the stream that the
  arranger used before, so every earlier song arranges note for note as before.
- **What a variation changes.** Each part draws again what its style leaves to chance. A part in one of the genres'
  idioms (bass, comping or lead) draws its figure from the high half of its seed and its details from the low half with
  the stream. Thus a variation keeps the figure and draws the details again: the ghost notes, octave leaps, slides,
  approach notes, pushes and dropped notes, each as often as the idiom allows. A lead in the style `motif` writes a
  new phrase. The other styles change as much as they leave to chance: some bass styles much (`syncopated`, `acid`),
  held chords only a voicing, and plain arpeggios and some bass styles (`sustain`, `pulse`) not at all.
- **What a variation does not change.** Notes written out for a part play in every music, and so does a part that
  doubles them. Drums, loops, patterns and recordings play the same in every music.
- **The script, the song's state and the studio.** The script sets a section's music with `.music(n)` and with
  `section(..., #{ music: n })`, and prints `.music(n)` only when n is not 0. The song's state (`SectionView::music`)
  shows it to the studio, the HTTP API and the MCP. The studio's views of a part's cycles (`compose::cycles`) still
  show each progression's own music.
- **Choosing the music.** A later change gives each generated section its music, by an optimization toward the spread
  of the genre's real songs. It ships only if a benchmark of real songs shows that ludwie's songs come significantly
  nearer to them, genre by genre, and no genre moves away. Until then, every generated section is at music 0.

## Consequences

- Every song arranges as before. Snapshots of the notes that each genre's song and each example song arrange,
  recorded on the code before this change, hold this.
- A song file keeps format 2: the field has a default, so an older ludwie opens a song with variations and plays each
  section's own music.
- A variation's reach is uneven. Leads, idioms and the bass styles that draw by chance change. Held chords, plain
  arpeggios and some bass styles change little or not at all. The change that chooses each section's music has to
  measure how far variations alone bring the songs, and give a section other means where they do not (another of the
  song's progressions, or another of the genre's styles for a part).

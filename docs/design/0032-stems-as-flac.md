# 0032 Stems as FLAC

Status: accepted

## Context

A song saved with its stems keeps each track on its own in `stems/`, for mixing the song in another studio. Each stem
is a 32-bit float WAV: four bytes a sample, and silence kept at full size. A song of six and a half minutes with 29
tracks keeps 4.4 GB of stems, beside about 200 MB for everything else in its folder. devlato, 18 December 2026, asked
whether the stems have to be WAV files, as they make a simple project take about 4 GB.

The float format was chosen because a track can peak above full scale before the master's limiter. Of the 29 stems of
that song, three do, the loudest by 6.8 dB.

The same stems, measured in other formats:

| Format | Size |
|---|---|
| 32-bit float WAV | 4.40 GB |
| WavPack, 32-bit float | 0.40 GB |
| FLAC, 24-bit | 0.22 GB |

Most tracks are silent for most of a song, and a lossless format keeps silence in almost no space: the crash's stem
takes 152 MB as a WAV and 0.2 MB as FLAC.

Ableton Live, Logic Pro, Cubase, FL Studio, Bitwig Studio, Studio One and REAPER open FLAC; Pro Tools does not. WavPack,
which keeps float samples exactly, opens only in REAPER and FL Studio.

## Decision

- **A song folder's stems are 24-bit FLAC files**, `stems/<track>.flac`, from a save with stems, `ludwie make --stems`
  and `ludwie render --stems`.
- **One gain for all of them when one would pass full scale.** The loudest peak of the song's stems, rounded up to a
  whole dB, is taken off every stem alike (a peak of +6.8 dB takes 7 dB off each), so that no sample clips and each
  stem keeps its level against the others. `stems/README.txt` says the gain, and that raising every stem by it brings
  back the level each track has in the mix. With no stem above full scale there is no gain.
- **WAV on request**, for Pro Tools and anything else that does not open FLAC: `stems_format: "wav"` on a save,
  `--stems=wav` on the command line, as 32-bit float WAV as before.
- The stems are encoded before anything is written, so the check for room on the disk counts them at their real size.
- The studio's own downloads of each track change the same way in a second step, so that none clips.

Folders saved before keep their WAV stems until the next save with stems, which writes FLAC files and takes the WAV
files out.

Rejected: WavPack, which few studios open; 32-bit integer FLAC, which no studio documents reading; and 24-bit WAV, which
keeps three quarters of the size.

## Consequences

- A song's stems take about a twentieth of the space they took, and its folder with them about a tenth.
- When the gain is there, every stem is quieter than its track in the mix by it. Someone who mixes the stems without
  reading the README mixes a quieter song, until they raise every stem by the gain or the master by as much.
- The stems are no longer the render's exact samples: each sample keeps 24 bits, so it lies within one step of 24 bits
  of the render (about 144 dB below full scale), as the 24-bit master's samples do.
- Pro Tools needs the WAV stems, which take the space they took before.
- Encoding FLAC takes time that writing a WAV does not; the change measures it on a long song.

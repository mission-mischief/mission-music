# mission-music

30 iconic songs with synchronized lyrics for the Mission Mischief karaoke mission engine.

---

## Contents

| Path | What it is |
|---|---|
| `data/music.json` | Song catalog — title, artist, album, year, duration, YouTube URL, LRC filename |
| `lrc/{slug}.lrc` | Timestamped lyrics, one file per song |

---

## GitHub Pages endpoints

```
https://mission-mischief.github.io/mission-music/data/music.json
https://mission-mischief.github.io/mission-music/lrc/{lrc_file}
```

Fetch the catalog first, then lazy-load individual LRC files by `lrc_file` slug when a song is assigned.

---

## How it's used

1. A karaoke mission is assigned — song and clip window are chosen from the catalog
2. Player accepts → camera starts recording (captures their reaction)
3. YouTube clip plays at the chosen timestamp so they hear the song
4. 3-2-1 grayscale countdown
5. Lyrics display in sync, driven by the LRC timestamps
6. Scene ends → recording stops → video saved to phone, no redo

---

## LRC format

Standard LRC with millisecond precision:

```
[ar: Artist]
[al: Album]
[ti: Title]
[length: MM:SS]

[MM:SS.ms]Lyric line
[MM:SS.ms]Next line
```

Empty timestamp lines `[MM:SS.ms]` mark pauses/instrumental breaks.

---

## Song catalog

| ID | Title | Artist | Year | Duration |
|---|---|---|---|---|
| M001 | We Will Rock You | Queen | 1977 | 2:01 |
| M002 | Bohemian Rhapsody | Queen | 1975 | 5:59 |
| M003 | Killer Queen | Queen | 1974 | 3:11 |
| M004 | Another One Bites the Dust | Queen | 1980 | 3:38 |
| M005 | We Are The Champions | Queen | 1977 | 3:04 |
| M006 | Hold On | Wilson Phillips | 1990 | 3:40 |
| M007 | In The Air Tonight | Phil Collins | 1981 | 4:43 |
| M008 | I Will Always Love You | Whitney Houston | 1992 | 4:34 |
| M009 | Let It Go | Idina Menzel | 2013 | 3:45 |
| M010 | Summer Nights | John Travolta & Olivia Newton-John | 1978 | 3:28 |
| M011 | Supercalifragilisticexpialidocious | Julie Andrews | 1964 | 2:08 |
| M012 | Tomorrow | Original Broadway Cast | 1982 | 2:50 |
| M013 | Time Warp | Original Cast | 1975 | 4:15 |
| M014 | Lose Yourself | Eminem | 2002 | 5:27 |
| M015 | Baby Got Back | Sir Mix-a-Lot | 1992 | 4:13 |
| M016 | Ice Ice Baby | Vanilla Ice | 1989 | 3:57 |
| M017 | Jump Around | House of Pain | 1992 | 4:01 |
| M018 | Rap God | Eminem | 2013 | 6:09 |
| M019 | It's the End of the World as We Know It | R.E.M. | 1987 | 4:05 |
| M020 | Tubthumping | Chumbawamba | 1997 | 4:38 |
| M021 | Total Eclipse of the Heart | Bonnie Tyler | 1983 | 5:33 |
| M022 | Don't Stop Believin | Journey | 1981 | 4:10 |
| M023 | Mr. Brightside | The Killers | 2004 | 3:47 |
| M024 | Livin' on a Prayer | Bon Jovi | 1986 | 4:08 |
| M025 | I Want It That Way | Backstreet Boys | 1999 | 3:39 |
| M026 | Single Ladies (Put a Ring on It) | Beyoncé | 2008 | 3:20 |
| M027 | Boyz In The Hood | Dynamite Hack | 2000 | 3:14 |
| M028 | Sweet Caroline | Neil Diamond | 1969 | 3:23 |
| M029 | Wonderwall | Oasis | 1995 | 4:39 |
| M030 | My Heart Will Go On | Celine Dion | 1997 | 4:43 |

---

## License

[MIT](LICENSE) © 2026 Loyal9 LLC

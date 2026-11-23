**File ▸ Export…** (Ctrl+E) opens a wizard that exports the whole game. **File ▸ Export room background…** and **Export costume cels…** export just the room or costume being viewed.

## The wizard

1. **Content:** choose what to export. The page shows how many rooms, objects, costumes, scripts, cutscenes, audio bundles and fonts the game has.
   - **Room backgrounds**, optionally in every palette (`background_pal0.png`, `pal1`, …)
   - **Room objects**, every frame
   - **Costumes**, every cel
   - **Scripts**, as decompiled SCUMM source, optionally with byte offsets in the left margin
   - **Room data**: objects, walkboxes and costumes as JSON, for `tools/mroom`
   - **Cutscenes**: every distinct frame of each `.san` video, its sound and its subtitles
   - **Music and speech**: every sound in the `.bun` bundles, as WAV
   - **Fonts**: every glyph of the game's NUT fonts, the folder to edit for a font mod (see [Media Player](Media-Player#font-mods))

   Cutscenes, audio and fonts are read from the game's `resource` folder, so they're greyed out if MMUCS can't find it.
2. **Costume shading:** set Alpha, Shadow and Linear on a live preview of any costume. Skipped when costumes aren't exported.
3. **Destination:** choose the output folder. Files with the same names are overwritten.
4. **Export:** progress, with **Cancel**.
5. **Done:** how many files were written, and how many items failed. Failures are logged and don't stop the export.

Your choices are remembered for next time.

## What it writes

```
rooms/009_cannon/background.png
rooms/009_cannon/objects/003_cannon-grate_f0.png
rooms/009_cannon/costumes/akos_00BE5A10/cel_000.png
scripts/global/script_0006.scumm
scripts/rooms/009_cannon/entry.scumm
scripts/rooms/009_cannon/exit.scumm
scripts/rooms/009_cannon/local_2006.scumm
scripts/rooms/009_cannon/objects/0277_cannon-wally-object.scumm
scripts/variables.index.json
data/game.json
data/rooms/009_cannon.json
video/opening/frame/0000.png
video/opening/video.json
video/opening/audio.wav
video/opening/subtitles.json
music/1098.wav
music/1098.meta.json
voice/bccb301.wav
voice/bccb301.meta.json
font/0000/font.json
font/0000/glyph/0065.png
```

Rooms that appear in more than one file, such as copies on both discs, get the file's name added to their image folder.

## Room data

`data/game.json` lists every object in the game's object table (name, room, state, classes). `data/rooms/<room>.json` gives each room's size, objects (hover name, verbs, image box, walk-to points), walkboxes, and the costumes and actors its scripts place. Each room is written once, from its first copy.

## Cutscenes

Each cutscene gets a folder under `video/`, named after its `.san` file.

- **`frame/NNNN.png`**: an 8-bit indexed PNG for each frame whose picture differs from the one before. The palette indices are kept, so palette effects can still be applied. A palette change (a fade) counts as a new picture.
- **`video.json`**: size, frame rate and sample rate, and `frames`, which gives for every frame the number of the PNG it shows.
- **`audio.wav`**: the cutscene's sound (16-bit stereo, 22,050 Hz), starting with frame 0.
- **`subtitles.json`**: every line of text with the frames it's on screen (`from` and `to`, both shown), its position, flags, font and colour, the English text, and its `text/` ID. The ID is the line's code, which is also the name of its speech file. Credits and captions are included; flag 8 marks the lines that are subtitles.

## Music and speech

Music goes to `music/NNNN.wav`, numbered by the track's file name (`1098-C~1.IMX` becomes `1098`), and speech to `voice/<code>.wav` (`BCCB301.IMX` becomes `bccb301`). Each WAV has a `.meta.json` beside it with the sound's regions, loops, jumps and markers in sample frames; music also gets its title, and speech its lip-sync data. Speech files on both discs are written once.

## Fonts

Each NUT font goes to `font/NNNN/` (`font0.nut` becomes `font/0000`): `font.json` with the line height and each glyph's size, and `glyph/NNNN.png`, one PNG per character number (65 is `A`). See [Font mods](Media-Player#font-mods) for editing them.

## Scripts

The script export is laid out like a codebase, so it can be searched, kept in git and diffed between exports.

- **Global scripts** go in `scripts/global/`, because they belong to the whole game rather than the room whose file holds them.
- **Room scripts** go in `scripts/rooms/<room>/`, with object scripts in `objects/`.
- **Each script is written once.** Copies on both discs are compared, and only a copy whose code differs is kept.
- **Each file starts with its source:**

  ```
  // Room 9 cannon - Local script 2006
  // LSCR @0x00C395AF in COMI.LA1, 1,017 bytes
  ```

- **Variable names** come from the variable map. `variables.index.json` lists every name used, so tools can turn names back into numbers.
- Line endings are LF, and offsets are off unless you tick them.

COMI's full export is about 2,960 scripts and 12 MB, and takes a couple of seconds. To search it and help name variables, see [Naming Variables](Naming-Variables).

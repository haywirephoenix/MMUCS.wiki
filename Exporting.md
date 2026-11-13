**File ▸ Export…** (Ctrl+E) opens a wizard that exports the whole game. **File ▸ Export room background…** and **Export costume cels…** export just the room or costume being viewed.

## The wizard

1. **Content:** choose what to export. The page shows how many rooms, objects, costumes and scripts the game has.
   - **Room backgrounds**, optionally in every palette (`background_pal0.png`, `pal1`, …)
   - **Room objects**, every frame
   - **Costumes**, every cel
   - **Scripts**, as decompiled SCUMM source, optionally with byte offsets in the left margin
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
```

Rooms that appear in more than one file, such as copies on both discs, get the file's name added to their image folder.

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

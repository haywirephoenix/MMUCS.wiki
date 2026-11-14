SCUMM compiles variable names away, so the [Script Viewer](Script-Viewer) shows most of the game's global variables as `var600`, `var630` and so on. Scripts have no names either, only numbers: `Global script 88`, `Local script 2013`. Both can only be worked out by reading the code, and anyone can help.


## The variable map

Names are collected in [`variables.json`](https://github.com/haywirephoenix/MMUCS/blob/avalonia/src/MMUCS.Core/Names/variables.json), which MMUCS builds in:

```json
"261": {
  "Name": "cutscene-depth",
  "Note": "global script 1 sets cutscene-start-script = 6 and cutscene-end-script = 7; the engine runs 6 at each cut-scene (var261 + 1) and 7 at its end (var261 - 1)."
}
```

- **`Globals`** holds `varN` variables, and **`Bits`** holds `bitN` ones.
- **`Note`** says how you know: where the variable is written, what it's compared with and which commands use it. Someone should be able to check the name from the note alone.
- **An empty `Name`** tracks a variable that's still being worked out. Start its note with "Unconfirmed:" when it records a guess.
- **Names** are lower-case kebab-case, each part starting with a letter (`item-icon`, `timer2`), and unique. They can't look like `varN`, `localN` or `bitN`. Entries that break these rules are skipped and reported in the log.
- **The engine's own variables** (`ego`, `current-room`, `have-msg`, …) have fixed names from ScummVM and aren't in the map.

To try names without changing the repository, put entries in the same format in `%LocalAppData%/MMUCS/variables.json` (`~/.local/share/MMUCS` on Linux). MMUCS reads it on top of the built-in map when it starts.

## The script map

Script names are collected in [`scripts.json`](https://github.com/haywirephoenix/MMUCS/blob/avalonia/src/MMUCS.Core/Names/scripts.json), which MMUCS also builds in:

```json
"Globals": {
  "88": {
    "Name": "dress-chicken",
    "Note": "start-script bak rec 88(actor, scale, kind): dresses the actor as a chicken facing 90 or 270 at random, at the scale given; then pecks and clucks in a loop (global/script_0088.scumm)."
  }
},
"Locals": {
  "14:2013": {
    "Name": "place-chicken-flock",
    "Note": "Grows fortbase-chicken-flock-size by 2 and puts that many chickens at random spots out of 16 (rooms/014_fortbase/local_2013.scumm)."
  }
}
```

- **`Globals`** holds global scripts by number. **`Locals`** holds local scripts as `ROOM:NUMBER`, because local scripts are numbered per room.
- **`Note`** says what the script does, with the lines that show it, as for variables.
- **Names** are lower-case kebab-case (`dress-chicken`, `setup-barbers`). A global script's name is unique; a local script's only within its room, so several rooms can each have a `setup-actors`.
- **Files keep their numbers.** The export still writes `local_2013.scumm`, so citations in notes stay valid. MMUCS shows the name beside the number: `Local script 2013 · place-chicken-flock` in the Script Viewer's list and in each exported script's header line.

To try names without changing the repository, put entries in `%LocalAppData%/MMUCS/scripts.json` (`~/.local/share/MMUCS` on Linux).

## mscripts

[mscripts](https://github.com/haywirephoenix/MMUCS/tree/avalonia/tools/mscripts) is a command-line tool for reading a [script export](Exporting) and gathering the evidence for a name. It needs Python 3.9 or newer and nothing else.

```bash
mscripts use D:/exports/comi          # the folder holding scripts/
mscripts vars --unnamed               # the most widely used variables without a name
mscripts var 630                      # the evidence for one
mscripts search "var630" -C 3         # its uses in context
mscripts name 630 some-name --note "how you know"
mscripts scripts --in fortbase --unnamed     # scripts without a name in one room
mscripts name-script 14 2013 place-chicken-flock --note "what it does (rooms/014_fortbase/local_2013.scumm:4)"
```

| Command | What it does |
|---|---|
| `use [DIR]` | Remembers the export to read |
| `rooms` | Lists rooms and their script counts |
| `script WHERE` | Prints a script: `global 6`, `9 local_2006`, `9 entry`, or a script's name (`dress-chicken`) |
| `search REGEX` | Finds lines, with `--in ROOM`, `--global`, `-C N` and `--count` |
| `calls N` | Lists who starts, calls or chains to script `N` (and gives a global script's name) |
| `vars` | Ranks variables by how many scripts use them, with their status |
| `var V` | One variable's evidence: its writes, comparisons, truth tests, the commands and calls it's passed to, what it's copied into, and its rooms |
| `name V NAME --note TEXT` | Checks the name and writes it to `variables.json` |
| `note V TEXT` | Tracks a variable without naming it |
| `scripts` | Lists scripts with their names, with `--in ROOM`, `--global`, `--unnamed` and `--named` |
| `name-script WHERE NAME --note TEXT` | Checks the name and writes it to `scripts.json`: `global 88`, `14 local_2013` or `14 2013` |
| `review [REF]` | Checks the names changed since a git ref: every `path:line` in their notes, and the evidence beside each claim |

The [mscripts README](https://github.com/haywirephoenix/MMUCS/blob/avalonia/tools/mscripts/README.md) has every option.

## Tips for reading scripts

- **Engine-started scripts:** some scripts are never started by `start-script`. The engine runs whatever an engine variable points to, such as `cutscene-start-script` or `verb-script`, so search for `= N` on those. That's how `cutscene-depth` was found.
- **Local script numbers:** local scripts are numbered per room, so `local_2005` in one room is unrelated to `local_2005` in another.
- **Object ids:** a variable set to numbers around 100 to 1000 often holds an object id. Object scripts are exported as `objects/<id>_<name>.scumm`, so `= 122` can be looked up.
- **Speech:** `say-line` text often explains what a counter or flag around it is for.
- **Scripts and variables together:** naming a script often names the flag it sets, and the other way round. The eruption cutscene, global 338 (`volcano-erupts`), ends by setting `bit145` (`volcano-erupted`).
- **Starting values:** every global starts at 0 and is kept in savegames, so a counter that's only ever incremented needs no starting value.

Before opening a pull request, run `mscripts review`. It checks that every line a note cites exists and mentions the variable, and shows the evidence next to each note. Then open a pull request with your changes to `variables.json` and `scripts.json`. The project's tests check every entry in both.

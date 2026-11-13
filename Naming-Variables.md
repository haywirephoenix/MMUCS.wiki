SCUMM compiles variable names away, so the [Script Viewer](Script-Viewer) shows most of the game's global variables as `var600`, `var630` and so on. Their names can only be worked out by reading how they're used, and anyone can help.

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
- **Names** are lower-case kebab-case, each part starting with a letter (`cursor-object`, `timer2`), and unique. They can't look like `varN`, `localN` or `bitN`. Entries that break these rules are skipped and reported in the log.
- **The engine's own variables** (`ego`, `current-room`, `have-msg`, …) have fixed names from ScummVM and aren't in the map.

To try names without changing the repository, put entries in the same format in `%LocalAppData%/MMUCS/variables.json` (`~/.local/share/MMUCS` on Linux). MMUCS reads it on top of the built-in map when it starts.

## mscripts

[mscripts](https://github.com/haywirephoenix/MMUCS/tree/avalonia/tools/mscripts) is a command-line tool for reading a [script export](Exporting) and gathering the evidence for a name. It needs Python 3.9 or newer and nothing else.

```bash
mscripts use D:/exports/comi          # the folder holding scripts/
mscripts vars --unnamed               # the most widely used variables without a name
mscripts var 630                      # the evidence for one
mscripts search "var630" -C 3         # its uses in context
mscripts name 630 some-name --note "how you know"
```

| Command | What it does |
|---|---|
| `use [DIR]` | Remembers the export to read |
| `rooms` | Lists rooms and their script counts |
| `script WHERE` | Prints a script: `global 6`, `9 local_2006`, `9 entry` |
| `search REGEX` | Finds lines, with `--in ROOM`, `--global`, `-C N` and `--count` |
| `calls N` | Lists who starts, calls or chains to script `N` |
| `vars` | Ranks variables by how many scripts use them, with their status |
| `var V` | One variable's evidence: its writes, comparisons, truth tests, the commands and calls it's passed to, what it's copied into, and its rooms |
| `name V NAME --note TEXT` | Checks the name and writes it to `variables.json` |
| `note V TEXT` | Tracks a variable without naming it |
| `review [REF]` | Checks the names changed since a git ref: every `path:line` in their notes, and the evidence beside each claim |

The [mscripts README](https://github.com/haywirephoenix/MMUCS/blob/avalonia/tools/mscripts/README.md) has every option.

## Tips for reading scripts

- **Engine-started scripts:** some scripts are never started by `start-script`. The engine runs whatever an engine variable points to, such as `cutscene-start-script` or `verb-script`, so search for `= N` on those. That's how `cutscene-depth` was found.
- **Local script numbers:** local scripts are numbered per room, so `local_2005` in one room is unrelated to `local_2005` in another.
- **Object ids:** a variable set to numbers around 100 to 1000 often holds an object id. Object scripts are exported as `objects/<id>_<name>.scumm`, so `= 122` can be looked up.
- **Speech:** `say-line` text often explains what a counter or flag around it is for.
- **Starting values:** every global starts at 0 and is kept in savegames, so a counter that's only ever incremented needs no starting value.

Before opening a pull request, run `mscripts review`. It checks that every line a note cites exists and mentions the variable, and shows the evidence next to each note. Then open a pull request with your changes to `variables.json`. The project's tests check every entry.

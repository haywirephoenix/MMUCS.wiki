The Script viewer lists the selected room's scripts and shows the one you pick, decompiled to readable SCUMM source.

## Script list

The list on the left holds the room's scripts in order: the entry and exit scripts, local scripts (numbered 2000 and up, separate for each room), global scripts stored in the room's file, and object scripts (one per object, with a section for each verb). **Scripts** in the toolbar shows or hides the list.

Picking a script selects its block in the Blocks tree; selecting a script block in the tree picks it here.

## Toolbar

| Control | What it does |
|---|---|
| **SCUMM** | Decompiled source, with `if`, `while` and `do` blocks rebuilt |
| **Instructions** | The bytecode, one instruction per line, with its first bytes in hex |
| **Offsets** | Shows each line's byte offset in a grey column on the left |

The text after the toolbar gives the script's size, its line count and how long it took to decompile.

## Reading the code

```
004E  do {
004E      if (cutscene-depth) {
0058          do {
0058              break-here
0059          } while (cutscene-depth)
          }
          ...
02E0                  if (var498 != 9) goto L0332
02ED                  say-line 2 "/CNWY043/Somehow, I find all this violence desensitizing."
032D                  goto L0333
                  }
0332  L0332:
0333  L0333:
0333              if (var498 < 10) {
0343                  var498 = var498 + 1
```

This is from room 9 (cannon), Local script 2006, where Wally waits out any cutscene, then says one of ten lines in turn.

- **Offsets** are hexadecimal positions in the script block's data, counted from just after its 8-byte header. A line built from several instructions shows where the first one starts, so offsets jump. Closing braces have none.
- **`goto L01A3`** is a jump the decompiler couldn't turn into a loop or `if`. Its target appears as an `L01A3:` label line at that offset.
- **`override  // skip to L01A3`** marks where a cutscene continues if the player skips it.
- In **Instructions**, `→ 01A3` is a jump's target.

SCUMM and Instructions use the same offsets, so a line can be matched to its instructions by its number. To find a line's bytes in the Inspector's Hex section, add 8 to its offset.

## Colours

| Colour | Marks |
|---|---|
| Purple | Control flow: `if`, `else`, `while`, `do`, `goto`, `break`, `end-script`, `override` |
| Blue | The command a line starts with: `start-script`, `say-line`, `actor` |
| Yellow | Calls: `random-between(…)`, `actor-box(…)` |
| Light blue | Variables: `var498`, `local0`, `bit3`, and named ones such as `ego` |
| Green | Numbers |
| Orange | Strings |
| Teal | Labels and jump targets |
| Dull green | Comments |
| Grey | Offsets, and instruction bytes |

## Variable names

SCUMM compiles variable names away, so most of the game's variables appear as `var` and a number. MMUCS names:

- **the engine's own variables**, such as `ego`, `current-room`, `have-msg` and `verb-script`, from ScummVM
- **variables people have worked out**, such as `cutscene-depth` and `item-icon`, from the project's variable map

`localN` variables are the script's own parameters and temporaries. To help name more, see [Naming Variables](Naming-Variables).

## Text size, selecting and copying

- Ctrl+wheel or Ctrl + / − changes the text size, and Ctrl+0 resets it. The size is remembered.
- Drag to select, Shift-click to extend, double-click for a word (such as `start-script` or `var15`), and triple-click for a line.
- Ctrl+C or right-click ▸ **Copy** copies the selection, or the whole script when nothing is selected. Ctrl+A selects everything. Hidden offsets aren't copied.

Only the lines in view are drawn, so even the largest scripts (over 10,000 lines) scroll smoothly.

## Exporting scripts

To write every script to files, use **Scripts** in the [export wizard](Exporting).

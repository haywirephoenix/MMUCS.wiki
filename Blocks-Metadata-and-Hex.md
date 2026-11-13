SCUMM v8 resource files are made of nested blocks, each with a four-letter tag such as `LFLF` (a room's file), `ROOM`, `OBIM` (an object image), `AKOS` (a costume) or `SCRP` (a global script).

## Blocks

The **Blocks** panel shows every block in the open files as a tree. Browse it with the mouse or the keyboard; selecting a block shows it in Metadata and Hex, and in a viewer if it has one.

- **Filter** (Ctrl+F): type a tag (`AKOS`) or part of a name (`cannon`) to show only matching blocks and their parents. Enter moves to the tree, and Esc clears the filter.
- **Options ▾**:
  - **Room names** labels rooms with their names, such as `9 cannon`.
  - **Object names** labels objects with their names.
  - **Colour by tag** colours each kind of block, so rooms, costumes and scripts stand out.

## Metadata

The fields MMUCS reads from the selected block. Descriptions for each tag are in [`ScummTag.cs`](https://github.com/haywirephoenix/MMUCS/blob/avalonia/src/MMUCS.Core/Scumm/ScummTag.cs). Some are best guesses, and corrections are welcome (see [Contributing](Contributing)).

## Hex

The selected block's bytes, as hex and ASCII. Click or drag to select. Ctrl+C copies hex, or text when you selected in the ASCII column. The right-click menu also copies hex without spaces, a hex dump, a C array, or the offset.

The [Script Viewer](Script-Viewer) shows byte offsets for each line. To find a line's bytes here, select the script's block and add 8 to the offset, which skips the block's header.

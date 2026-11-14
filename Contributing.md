Contributions are welcome, whether you know old formats well or design interfaces.

## Where help is most useful

- **Naming variables and scripts:** most of the game's script variables, and nearly all of its scripts, have no name yet. Reading the scripts and recording what they do is open to anyone, and needs no C#. See [Naming Variables and Scripts](Naming-Variables).
- **Block descriptions:** [`ScummTag.cs`](https://github.com/haywirephoenix/MMUCS/blob/avalonia/src/MMUCS.Core/Scumm/ScummTag.cs) describes each block tag, and some descriptions are best guesses. SCUMM veterans, please check them. [`ScummMeta.cs`](https://github.com/haywirephoenix/MMUCS/blob/avalonia/src/MMUCS.Core/Scumm/ScummMeta.cs) is the newer type-safe format and may need expanding.
- **Decoders:** if MMUCS misses a SCUMM v8 decoding format, please say so, or add a decoder.
- **Other games:** MMUCS is tested only with The Curse of Monkey Island. Reports and fixes for other SCUMM v8 data are welcome.

## Reporting a problem

Open an [issue](https://github.com/haywirephoenix/MMUCS/issues) with the room, costume or script involved and what you expected to see. If MMUCS crashed, attach `crash.log` from `%LocalAppData%/MMUCS` (`~/.local/share/MMUCS` on Linux).

## License

MMUCS is licensed under the [PolyForm Noncommercial License 1.0.0](https://github.com/haywirephoenix/MMUCS/blob/avalonia/LICENSE.md).

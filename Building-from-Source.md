## Build and run

You need the **.NET 10 SDK or newer**. The app targets .NET 8, but Avalonia 12's source generators need Roslyn 4.14, which ships with the .NET 10 SDK.

The repo pins SDK `10.0.100` in `global.json` (`rollForward: latestMajor`), so an older SDK stops with a clear "compatible SDK not found" error. If you don't have .NET 10 yet:

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash -s -- --channel 10.0
```

Then build and run:

```bash
dotnet run --project src/MMUCS.Desktop -c Release -- "path/to/COMI.LA1"
```

The file argument is optional.

## Projects

| Project | Role |
|---|---|
| `src/MMUCS.Core` | Reads the game: SCUMM v8 parsing, decoding (rooms, objects, costumes, SMUSH cutscenes, iMUSE audio, NUT fonts), the script decompiler, caches, export, and the names in `Names/*.json`. No UI and no packages. |
| `src/MMUCS.Media.OpenAL` | Sound output: plays Core's mixer through OpenAL Soft. |
| `src/MMUCS.Runtime` | Runs the game: its state, input, time in jiffies (1/60 s, as the engine counts) and the rules read from its scripts (the cursor, the verb coin, the inventory so far). Built on Core, no UI types. |
| `src/MMUCS.Player` | Shows the game: draws Runtime's state, cutscene frames and the game's text onto any Skia canvas at any size. Built on Runtime and SkiaSharp, no UI framework, so any window can host it. |
| `src/MMUCS.Desktop` | The editor, an Avalonia 12 app: the viewers, the hex inspector, the script viewer, the exporter and the media player. It hosts the player for cutscenes. |
| `tests/MMUCS.Desktop.Tests` | xUnit tests for the editor and for Core: layouts, viewers, media, subtitles, names, exports |
| `tests/MMUCS.Runtime.Tests` | Drives the game headless, input then jiffies, and checks what the scripts say should happen |
| `tests/MMUCS.Player.Tests` | Draws game and cutscene frames headless onto off-screen surfaces and checks the pixels |
| `tests/MMUCS.Benchmarks` | Timing and memory checks against the game (see `notes/performance.md`) |
| `tools/mprobe` | Core from the command line: exports, room renders (masked, z-planes), audio and cutscenes, without the app. Not in `MMUCS.sln`, so rebuild it after Core changes |
| `tools/mscripts` | Python tool for reading script exports and naming variables and scripts (see [Naming Variables](Naming-Variables)) |
| `tools/mroom` | Python tool for reading room data exports: objects, exits, costumes, dialogue |

How they depend on each other:

```
MMUCS.Core ──► MMUCS.Runtime ──► MMUCS.Player ──► MMUCS.Desktop
     └──────► MMUCS.Media.OpenAL ─────────────────────┘
```

### Where new code goes

- **How the game behaves** (what a click, a key or a tick does, what the scripts decide): `MMUCS.Runtime`. It must not reference a UI framework, so it can be tested headless and run by any host.
- **How the game looks** (drawing rooms, actors, text, cutscenes, effects): `MMUCS.Player`. It draws with SkiaSharp onto whatever canvas a host gives it.
- **Editor tools** (viewers, inspectors, exporters, the media player's library and controls): `MMUCS.Desktop`. A host there only passes input and time to the runtime and gives the player a canvas.
- **Reading or decoding game data**: `MMUCS.Core`.

The editor's Game window, the testing ground for the runtime, is on the [`game-window`](https://github.com/haywirephoenix/MMUCS/tree/game-window) branch until it's merged. A standalone player is planned: a window, input, a 60 Hz clock and the player library, with no editor code.

## Tests

```bash
dotnet test MMUCS.sln
```

Tests that need the game look for it in `MMUCS_GAME` (path to `COMI.LA0`) and pass without doing anything when it isn't set:

```bash
MMUCS_GAME=path/to/COMI.LA0 dotnet test MMUCS.sln
```

`MMUCS_FRAMES=folder` also saves the frames the player tests draw as PNGs, for comparing with ScummVM screenshots.

The benchmarks run in Release:

```bash
dotnet run -c Release --project tests/MMUCS.Benchmarks -- all path/to/COMI.LA0
```

mscripts and mroom have their own tests:

```bash
cd tools/mscripts
python -m unittest test_mscripts
```

```bash
cd tools/mroom
python -m unittest test_mroom
```

## Making a release

1. Bump `<Version>` in `Directory.Build.props` and push.
2. On GitHub, run **Actions ▸ Release ▸ Run workflow**. Choose the branch, and leave *pre-release* ticked or untick it.

The workflow builds self-contained packages for Windows, Linux and macOS (arm64 and x64) with the .NET 10 SDK (`10.0.x`), tags the commit with the version, and publishes a release. The release notes list every commit since the previous tag.

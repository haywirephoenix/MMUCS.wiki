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

The file argument is optional. To run just the game window, as MMUCS Player does:

```bash
dotnet run --project src/MMUCS.PlayerApp -c Release -- "path/to/COMI.LA0"
```

It takes the options listed in [Game Window](Game-Window#command-line-options), and so does `MMUCS --game`.

## Projects

| Project | Role |
|---|---|
| `src/MMUCS.Core` | Reads the game: SCUMM v8 parsing, decoding (rooms, objects, costumes, SMUSH cutscenes, iMUSE audio, NUT fonts, FLAC), the script decompiler, caches, export, and the names in `Names/*.json`. Also reads and writes mods: their loaders, packs, sprite sheets, the upscalers and the mods repository. No UI; its one package is LZ4, for mod packs. |
| `src/MMUCS.Media.OpenAL` | Sound output: plays Core's mixer through OpenAL Soft. |
| `src/MMUCS.Runtime` | Runs the game: the script interpreter, its state, input, time in jiffies (1/60 s, as the engine counts), Digital iMUSE music, speech and sound effects, saves, input recordings and the debug console. Built on Core, no UI types. |
| `src/MMUCS.Player` | Shows the game: draws Runtime's state, hi-res mods, cutscene frames and the game's text onto any Skia canvas at any size. Built on Runtime and SkiaSharp, no UI framework, so any window can host it. |
| `src/MMUCS.Desktop` | The editor, an Avalonia 12 app: the viewers, the Inspector, the script viewer, the exporter, the media player, the game window with its Mods view, and the modding tools |
| `src/MMUCS.PlayerApp` | MMUCS Player: the game window on its own, without the editor. A few lines that start Desktop's game window. |
| `tests/MMUCS.Desktop.Tests` | xUnit tests for the editor and for Core: layouts, viewers, media, subtitles, names, exports, the modding tools |
| `tests/MMUCS.Runtime.Tests` | Drives the game headless, input then jiffies, and checks what the scripts say should happen |
| `tests/MMUCS.Player.Tests` | Draws game and cutscene frames headless onto off-screen surfaces and checks the pixels, hi-res mods and mod packs included |
| `tests/MMUCS.Benchmarks` | Timing and memory checks against the game (see `notes/mmucs-performance.md`) |
| `tools/mprobe` | Core and Runtime from the command line: exports, room renders, audio and cutscenes, the game's scripts run headless (`boot`), recordings replayed, and every mod command (`mods`). Not in `MMUCS.sln`, so rebuild it after Core changes. Its [README](https://github.com/haywirephoenix/MMUCS/blob/avalonia/tools/mprobe/README.md) lists every command. |
| `tools/mscripts` | Python tool for reading script exports and naming variables and scripts (see [Naming Variables](Naming-Variables)) |
| `tools/mroom` | Python tool for reading room data exports: objects, exits, costumes, dialogue, and the review marks set in the Room viewer |
| `tools/tidy.sh` | Applies the IDE suggestions `.editorconfig` lists to changed C# files. `--check` reports instead. |

How they depend on each other:

```
MMUCS.Core ──► MMUCS.Runtime ──► MMUCS.Player ──► MMUCS.Desktop ──► MMUCS.PlayerApp
     └──────► MMUCS.Media.OpenAL ─────────────────────┘
```

### Where new code goes

- **How the game behaves** (what a click, a key or a tick does, what the scripts decide): `MMUCS.Runtime`. It must not reference a UI framework, so it can be tested headless and run by any host.
- **How the game looks** (drawing rooms, actors, text, cutscenes, effects): `MMUCS.Player`. It draws with SkiaSharp onto whatever canvas a host gives it.
- **Editor tools** (viewers, inspectors, exporters, the media player's library and controls, the modding tools): `MMUCS.Desktop`. The game window there only passes input and time to the runtime and gives the player a canvas.
- **Reading or decoding game data, and reading or writing mods**: `MMUCS.Core`.
- **Fixes to the game's own scripts**, such as those ScummVM makes: `MMUCS.Runtime/Scripts/ScriptVm.Workarounds.cs`, which keeps them in one place.

## Tests

```bash
dotnet test MMUCS.sln
```

Tests that need the game look for it in `MMUCS_GAME` (path to `COMI.LA0`) and pass without doing anything when it isn't set:

```bash
MMUCS_GAME=path/to/COMI.LA0 dotnet test MMUCS.sln
```

`MMUCS_FRAMES=folder` also saves the frames the player tests draw as PNGs, for comparing with ScummVM screenshots.

The benchmarks run in Release, one by name or `all`:

```bash
dotnet run -c Release --project tests/MMUCS.Benchmarks -- all path/to/COMI.LA0
```

Run without a name to list them. `all` runs the room, memory, cutscene and hierarchy ones. These run only by name:

| Benchmark | What it times |
|---|---|
| `replay` | A game window recording, drawn as the window draws it: frame costs and memory per room. `--trace` times each room's first frame, slow ticks and first draws, and `--gpu` draws on the graphics card without a window. |
| `mods`, `modplay` | Reading the image mods, and a room played in real time with them |
| `modindex`, `modpack`, `modcodecs` | Reading costumes' mod cels, packs against PNGs, and image codecs compared |
| `actortint` | A hi-res actor's tint: the tint shader against even tint's flat filter |
| `audio` | The sound device's clock. It plays sound. |

Recordings for `replay` are made with the game window's `--record` (see [Game Window](Game-Window#command-line-options)).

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

The workflow builds self-contained packages for Windows, Linux and macOS (arm64 and x64) with the .NET 10 SDK (`10.0.x`): one of MMUCS and one of MMUCS Player for each. It tags the commit with the version and publishes a release.

The release notes start with `docs/release-notes/<version>.md` if there is one, a summary written by hand. Then they list every commit since the previous release, grouped by category.

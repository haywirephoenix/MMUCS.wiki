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

| Project | Purpose |
|---|---|
| `src/MMUCS.Core` | SCUMM v8 parsing, decoding, decompiling, caches and export, with no UI dependencies |
| `src/MMUCS.Desktop` | The Avalonia 12 desktop app: Skia viewports for rooms and costumes, an SkSL palette shader, the hex inspector and the script viewer |
| `tests/MMUCS.Desktop.Tests` | xUnit tests: the default layout, costume panels and the variable map |
| `tools/mscripts` | The Python tool for reading script exports (see [Naming Variables](Naming-Variables)) |

## Tests

```bash
dotnet test tests/MMUCS.Desktop.Tests
```

mscripts has its own tests:

```bash
cd tools/mscripts
python -m unittest test_mscripts
```

## Making a release

1. Bump `<Version>` in `Directory.Build.props` and push.
2. On GitHub, run **Actions ▸ Release ▸ Run workflow**. Choose the branch, and leave *pre-release* ticked or untick it.

The workflow builds self-contained packages for Windows, Linux and macOS (arm64 and x64) with the .NET 10 SDK (`10.0.x`), tags the commit with the version, and publishes a release. The release notes list every commit since the previous tag.

## Build and run

You need the .NET 8 SDK or newer.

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

The workflow builds self-contained packages for Windows, Linux and macOS (arm64 and x64), tags the commit with the version, and publishes a release. The release notes list every commit since the previous tag.

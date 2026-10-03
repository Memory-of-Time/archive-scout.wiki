# Installation

Archive Scout is distributed as packaged builds for Windows, macOS, and Linux. Source installations require **Python 3.11+**.

## Windows 11 / Windows 10

1. Open the [Archive Scout Releases page](https://github.com/DearStrike4940/archive-scout/releases).
2. Download the current **Windows x64** package.
3. Extract the ZIP completely to a normal writable folder.
4. Launch Archive Scout from the extracted application.
5. Keep the packaged files together; do not move only the executable out of its runtime directory.

The release workflow also produces the separate `ArchiveScoutCLI` executable for automation.

## macOS

1. Download the current **macOS Universal** ZIP.
2. Extract it completely.
3. Move **Archive Scout.app** to Applications if desired.
4. Open the application. The package supports Intel and Apple Silicon.

The ZIP also contains the universal `ArchiveScoutCLI` executable.

## Linux

1. Download the current **Linux x64** tarball.
2. Extract it.
3. Run the included GUI or use the provided user-local installer.
4. The installer exposes the packaged CLI as `archive-scout` and keeps the GUI in the desktop application menu.

## Run from source

```bash
python -m pip install -r requirements-runtime.txt
python -m archive_scout
```

Development/test setup uses the repository's standard Python workflow. Useful verification commands are:

```bash
python -m compileall -q archive_scout tests scripts
python -m unittest discover -s tests -p "test_*.py" -v
```

## After installation

Continue with [[Quick Start]]. For automation/server use, see [[Automation CLI]].
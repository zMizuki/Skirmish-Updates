# Skirmish updates

This repository is the **live update feed** for Skirmish. The game's source stays private; only release packages are published here.

## Install

1. Open the [latest release](https://github.com/zMizuki/Skirmish-Updates/releases/latest).
2. Download the newest `SkirmishLauncher-vX.Y.Z.exe` and run it.
3. The launcher installs the game to `%LOCALAPPDATA%\Skirmish\Game` and keeps it up to date automatically.

You only ever need to share the launcher exe with friends — it downloads the current build on first run.

## What is in a release

- `Skirmish-Windows-vX.Y.Z.zip` — the game build.
- `Skirmish-Windows-vX.Y.Z.zip.sha256` — its checksum, verified by the launcher before installing.
- `SkirmishLauncher-vX.Y.Z.exe` (when the launcher itself changes) and its checksum.

The launcher reads this repository's latest release on every start. Please keep old releases: installed launchers rely on them.

# CodeStale

CodeStale is a small local-first macOS menu bar and Windows tray app that shows how long it has been since your code last changed.

It watches the folders you choose and turns recent source-code activity into a simple status signal:

- Green when code changed recently
- Yellow when your warning time has passed
- Red when your stale time has passed
- Optional paused and no-editor states

Built by **Usman Malik / Developmint**.

## Download

Download the latest release for your platform:

```text
https://github.com/Usmanmalikweb/CodeStale/releases/latest
```

Direct downloads:

```text
macOS:   https://github.com/Usmanmalikweb/CodeStale/releases/latest/download/CodeStale.zip
Windows: https://github.com/Usmanmalikweb/CodeStale/releases/latest/download/CodeStale-Windows-win-x64.zip
```

## Opening CodeStale on macOS

CodeStale is currently an early preview build and is not notarized by Apple yet.

macOS may show a warning like:

```text
Apple could not verify "CodeStale" is free of malware.
```

If macOS only shows `Move to Trash` or `Done`:

1. Click `Done`.
2. Open `System Settings`.
3. Go to `Privacy & Security`.
4. Scroll down to the CodeStale warning.
5. Click `Open Anyway`.

Chrome may also warn that the download is suspicious because this is a new, uncommon macOS app download. Safari may be smoother for preview builds.

## Opening CodeStale on Windows

Download `CodeStale-Windows-win-x64.zip`, unzip it, and run:

```text
CodeStale-Windows-win-x64.exe
```

The Windows preview build is not code-signed yet. Microsoft Defender SmartScreen may warn because this is a new, uncommon app download.

## Features

- Watches selected project folders for source-code changes
- Lets you set custom warning and stale thresholds
- Shows last changed file and editor when available
- Supports folder-only tracking and selected-editor tracking
- Includes pause and reset controls
- Stores activity locally on your computer
- No account required

## Privacy

CodeStale is local-first. It watches filesystem events in folders you choose and stores lightweight activity metadata locally. It does not upload your source code, require an account, or use a remote tracking service.

## Source Code

CodeStale is currently distributed as downloadable macOS and Windows apps. The source code is not published in this repository.

## Website

Product page:

```text
https://developmint.xyz/codestale.html
```

## License

Copyright (C) 2026 Developmint. All rights reserved.

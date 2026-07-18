# CodeStale 1.0

Initial public preview build of CodeStale for macOS and Windows.

## Download

Download the build for your platform from the release assets:

- macOS: `CodeStale.zip`
- Windows: `CodeStale-Windows-win-x64.zip`

On macOS, unzip `CodeStale.zip` and open `CodeStale.app`.

On Windows, unzip `CodeStale-Windows-win-x64.zip` and run `CodeStale-Windows-win-x64.exe`.

## macOS Security Note

This preview build is not notarized by Apple yet. macOS may show:

> Apple could not verify "CodeStale" is free of malware.

If macOS only shows `Move to Trash` or `Done`:

1. Click `Done`.
2. Open `System Settings`.
3. Go to `Privacy & Security`.
4. Scroll down to the CodeStale warning.
5. Click `Open Anyway`.

Chrome may also warn that the download is suspicious because this is a new, uncommon macOS app download. Safari may be smoother for preview builds.

## Windows Security Note

The Windows preview build is not code-signed yet. Microsoft Defender SmartScreen may warn because this is a new, uncommon app download.

## Highlights

- Menu bar/tray status for active, warning, stale, paused, and no-editor states
- Custom warning and stale thresholds
- Folder watching for source-code changes
- Last changed file and editor metadata when available
- Local-first, no account required

Built by Usman Malik / Developmint.

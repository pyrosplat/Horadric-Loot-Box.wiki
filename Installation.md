# Installation

## Requirements

- Diablo II: Resurrected with **Reign of the Warlock** saves (D2R save versions v97 to v105).
- Windows, or Linux (also works through a Proton/Wine prefix save folder).
- Original 1.14 saves and modded games aren't supported.

## Download

Get the latest installer from the [Releases page](https://github.com/pyrosplat/Horadric-Loot-Box/releases/latest).

| System | File |
| --- | --- |
| Windows | `…-setup.exe` (installer) or `….msi` |
| Linux | `.AppImage` (run it) or `.deb` (install it) |

## Install

**Windows:** run the setup `.exe` (or `.msi`) and follow the steps.

**Linux AppImage:** make it executable and run it.

```bash
chmod +x Horadric.Loot.Box_*.AppImage
./Horadric.Loot.Box_*.AppImage
```

**Linux .deb:** `sudo apt install ./Horadric.Loot.Box_*.deb`

## Updating

The app checks GitHub releases when it starts and shows what's new. Nothing installs until you click **Update**. You can turn the check off or run it yourself in **Settings → Updates**.

## No install

The [[Web Version]] runs in Chrome or Edge with nothing to install.

## Build from source

```bash
npm install
npm test
npm run dev            # browser version
npm run desktop:dev    # desktop app (Tauri)
npm run desktop:build  # installers
```

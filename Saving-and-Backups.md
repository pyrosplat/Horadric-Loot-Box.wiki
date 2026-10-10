# Saving and Backups

## Saving

- Changes are made in memory. Click **Save** (or **Ctrl + S**) to write them to your files.
- Each save is checked before it's written.
- The app won't save while Diablo II: Resurrected is running. Close the game first.
- **Ctrl + Z** undoes changes until you save.

## Backups

A copy of each file is made before every save. The last **10 copies** of each file are kept.

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\com.horadriclootbox.app\backups` |
| Linux | `~/.local/share/com.horadriclootbox.app/backups` |

**Settings → About → Open backups folder** opens it. To restore, close the game and copy a backup over the save file.

## Vaults

Vaults live in a `HoradricLootBox-Vaults` folder inside your save folder, so backing up your saves backs up your vaults too. Vaults from older versions are copied there on first launch.

## Softcore and Hardcore

Softcore and Hardcore never mix. Items only move between saves of the same edition.

## Keep your own backups

Back up your whole save folder before you start. This is a hobby tool that edits your save files.

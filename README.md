# Sort

Select files or folders in Finder, press **⌃⇧Z**, and pick a folder. Sort lives in the Mac menu bar. It can also capture selected text, links and screenshots.

**[Download Sort for macOS](https://github.com/il-figlio/sort/releases/latest)** · macOS 15 or later · Apple silicon and Intel

## Install and update

Quit any running copy of Sort. Open the downloaded DMG, drag Sort into Applications and launch it there. Allow Accessibility during setup. When macOS asks, allow Automation for Finder so Sort can read your selection.

Updates are manual. Check [Releases](https://github.com/il-figlio/sort/releases) for a newer version and replace the app in Applications. Keep only one installed copy.

## Use the dial

| Shortcut | Action |
| --- | --- |
| ⌃⇧Z | Open Place. Click a destination or press its number. |
| Tab | Switch to Convert for actions that work on the whole selection. |
| ⌃⇧X | Open Recent to undo eligible placements. Scripts cannot be undone. |
| Esc | Close the dial. |

Choose up to eight destinations in Settings → Dial. In General, choose a surface and motion independently. Preview the dial with a sample item before moving files.

| Titanium | Porcelain |
| --- | --- |
| ![Titanium dial](media/titanium.png) | ![Porcelain dial](media/porcelain.png) |
| **Graphite** | **Vellum** |
| ![Graphite dial](media/graphite.png) | ![Vellum dial](media/vellum.png) |

Folders and archives move whole. An optional Trash destination uses the system Trash. Sort never replaces an existing file, and checks every byte before it removes an original from another disk.

These previews use sample data. Plain and Classic are also available.

## Privacy and limitations

Sort is experimental. Try new rules on copies first. Folder suggestions and the bundled organizers work without AI or an account. The library lives in `~/Library/Application Support/Sort`. Web conversions fetch pages. Optional external summaries, scripts and integrations can share content with other services.

This repository hosts downloads and documentation. The [Apache 2.0 license](LICENSE) does not grant trademark rights.

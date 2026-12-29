# GTA VI Interactive Map · Vingrad

An offline Windows map of Leonida for tracking collectibles, planning routes and keeping a personal completion checklist. The interface is in Russian.

**This is an unofficial, non-commercial fan project based on the map from Grand Theft Auto VI.** It has no commercial purpose and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. All trademarks and game assets belong to their respective owners.

![Leonida overview with collectible clusters and the goals panel](overview.png)

## Getting started

1. Open [Releases](https://github.com/Kris-Daniel/gta6-interactive-map/releases) and download **GTA6-Interactive-Map.exe** under **Assets**.
2. Launch the EXE on 64-bit Windows. Both day and night maps are included. No installer, game installation or internet connection is needed to use the map.
3. Choose a goal in **Цели**. Click a numbered cluster to zoom in, then select a marker. Press **Space** to mark it complete or undo the mark.
4. Press **N** to find the nearest matching location. Use **Фильтры** to narrow the map to the categories you need.

![Category filters and completion counts for collectible sets](filters.png)

## Controls

| Input | Action |
| --- | --- |
| Drag with the left mouse button or use arrow keys | Pan |
| Scroll wheel | Zoom at the pointer |
| 1 / 2 / 3 / 4 | Goals / Filters / Locations / Guide |
| Tab | Collapse or expand the sidebar |
| Space | Toggle completion for the selected marker |
| N | Find the nearest matching marker |
| Home | Reset the view |
| F11 | Toggle fullscreen |
| Moon or sun on the right toolbar | Switch between day and night |

Progress is saved locally in `%LOCALAPPDATA%\Vingrad\Leonida\progress.sqlite3`. Close the app before copying this file to back up your checklist. Replacing the EXE keeps your progress.

## Verify the Windows download

The v0.1.0 executable is unsigned. To check the downloaded file in PowerShell, run `Get-FileHash .\GTA6-Interactive-Map.exe -Algorithm SHA256` from its folder and compare the result with the following value.

```text
9466B9303BA5945BAFD3EC1474701C01C5E4F2875219E693EF08DB6571C0BF85
```

## Credits

- Rockstar Games for the original game and map.
- [Jean Ropke's GTAVIMap](https://jeanropke.github.io/GTAVIMap/) for map data, locations and categories.
- [PowerPyx](https://www.powerpyx.com/gta-6-100-completion-checklist-guide/) for completion and collectible guides.
- Roboto Condensed under the [SIL Open Font License](OFL.txt).

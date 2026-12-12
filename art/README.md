# Art slots — Shutter of the Dead

The game's art is built in code (procedural pixel art, original to this project, no third-party assets). As of Dec 12, 2026 the bots make the final art; Dajori may replace any of it later. To swap something in, drop a PNG here and point the matching slot at it. Until a file is added, the code-built art is used.

**How to add a sprite:** save the PNG in this `art/` folder, then open `index.html`, find `ART_FILES` near the top of the script, and put the path in the matching slot (for example `zed:"art/zed-sheet.png"`). Draw at 1x pixel size with a transparent background. The game scales it up with nearest-neighbor, so pixels stay crisp.

The game renders at about 200 px across the short side of the screen (1 game pixel = 2–4 screen pixels), so draw to that scale.

| Slot | File | Size / layout | Used for |
|---|---|---|---|
| `zed` | `art/zed-sheet.png` | 192x192: 4 columns x 3 rows of **48x64** frames. Row 1: walk (4 frames). Row 2: attack (4). Row 3: clawing up out of the floor (4). Feet at the bottom of each frame, facing the player. | In-game zombies (billboard sprites; replaces the code-built 3D Zed) |
| `boss` | `art/boss-sheet.png` | Same layout as `zed` | Boss zombie (optional; otherwise the zed sheet is tinted green and scaled up) |
| `heart` | `art/heart.png` | 9x8 | HUD health (the empty heart is drawn dimmed) |
| `shell` | `art/shell.png` | 4x8 | HUD ammo |
| `logo` | `art/logo.png` | Any size, small (e.g. 96x32) | Zed Head Games logo on the share photo (otherwise a text wordmark) |
| `tomb` | `art/tombstone.png` | 256x320 | Intro tombstone face |
| `ground` | `art/ground.png` | 64x64, tiling | Intro graveyard dirt |

Other code-built stand-ins you can restyle without art files: the 5x7 pixel font (`FD` in `index.html`), the crosshair and muzzle flash (`drawCross()`), and the color grade and palette (`lv` levels and the grade in the `comp` shader).

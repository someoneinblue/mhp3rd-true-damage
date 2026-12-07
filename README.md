# True Damage - MHP3rd (PPSSPP)

A CWCheat mod for Monster Hunter Portable 3rd (PSP `ULJM05800` and HD Ver. `NPJB40001`) that shows the damage of every direct hit as floating numbers at the hit point.

Made by blue with the help of Muse Spark (AI). Built from scratch for PPSSPP.

## What it does

- Every direct hit shows its damage as a number floating up from where it landed.
- The numbers are always the same size, white digits with a thin black outline, so they stay readable at any distance.
- Each number pops in, rises, and fades out over 45 frames (about 1.5 seconds).
- It shows all direct damage in the area, including hits from your Palico. It does not say who dealt the damage, only how much it was.

## Install

1. Download the `.ini` for your version (PSP or HD Ver.).
2. Copy it into PPSSPP's Cheats folder, replacing the old file if there is one. Keep the exact filename (`ULJM05800.ini` or `NPJB40001.ini`) - do not rename it.
3. Enable "True Damage" in PPSSPP's cheat menu.
4. Start the game fresh. Do not load an old savestate.

Please do not toggle cheats in the middle of a quest. Toggle them at the title screen or after saving.

## Notes

- The numbers are plain white only, with no weakspot or critical coloring. The game does not pass hitzone information to the point where damage is added, so the mod cannot tell a weak hit from a normal one.
- Status damage (poison, blast, and similar) is not shown, only direct hits.
- On PSP, do not use together with other damage-number mods.
- Includes built-in FOV 21:9, same as the other mods by blue.
- This is a CWCheat file for PPSSPP. It is not an mhp3reload mod.

## Credits

Made by blue with the help of Muse Spark (AI).

## Source & license

Source code is included in this repo. Licensed under the GNU General Public License v3.0 (see `LICENSE`).

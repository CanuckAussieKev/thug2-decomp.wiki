# THUGPRO parts

If you have THUGPRO installed, the game reads its extra Create-a-Skater parts and boards from your THUGPRO install, by
reference - nothing is copied out of it and nothing in it is changed. By default they are loaded but hidden in CAS, so
skaters made with them (yours, or other players' online) look right; set them to shown to pick them yourself.

## Turning it on

| Where | Setting |
|---|---|
| Options > Online | THUGPRO parts: Hidden / Shown / off |
| `thug2-decomp.ini` | `[features] thugpro_parts=1` (default: loaded, hidden), `2` (shown in CAS), `0` (off) |

| Key | Default | What it does |
|---|---|---|
| `[features] thugpro_folder` | (the usual install) | Another THUGPRO install to read from |

The usual install is `%LOCALAPPDATA%\THUG Pro`.

## See also

[Online play](Online-Play) - joining THUGPRO's lobbies and speaking its chat.

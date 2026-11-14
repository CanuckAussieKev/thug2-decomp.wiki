# New front end

The game's own menus, restyled: the art full-bleed behind every screen, a list column on a darkened scrim, numbered
items in big type, the highlighted item's name large on the right. What each menu holds still comes from the game's
scripts and does what the game's menu does; only the drawing is new. It adds a level select with every level's
picture, a **Continue** on the main menu (the last level played), and an **Options** screen for every setting.

![The main menu](images/fe-main.jpg)

![Free Skate's skater select](images/fe-skaters.jpg)

## Turning it on

| Where | Setting |
|---|---|
| Options > Interface > New front end | (once it is on) |
| `thug2-decomp.ini` | `[features] new_frontend=1` (default 0: the classic menus) |

It needs the data overlay made by `make_menu_level.ts` (the level select's data and the main menu's scripts).

## The Options screen

![The Options screen](images/fe-options.jpg)

From the main menu or the pause menu, **Options** has every setting of this wiki, in tabs: Graphics, Lighting,
Surfaces, Sky, Colour, Camera, Style, Upscaling, Interface, Gameplay, Online, Mods and Sound. Each change is written to
`thug2-decomp.ini` at once; on Vulkan most graphics changes show at once too (behind the pause menu in a level, with
[live pause](Live-Pause)). Rows that only matter with another setting on are shown only then. The Graphics tab's
**Graphics preset** sets every effect at once ([Graphics options](Graphics-Options)). Its **Game options** row runs the
game's own GAME OPTIONS.

## The level select

Free Skate's level select lists every level - THUG2's and the [ported ones](Ported-Levels), a section per game - with
its picture. Free skate shows every level; `[frontend] respect_locks=1` (Options > Gameplay > Free Skate levels:
Unlocked) keeps the game's own unlock rules. Career always keeps them.

## Tips

- `hd_ui=1` uses the menus' 4x-upscaled images and fonts when the overlay was made with `make_menu_level.ts --hd-ui 4`.
- The mouse works in every menu (`mouse_menus=1`, the default).

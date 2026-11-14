# Anteara Mod

Anteara Mod is a THUG2 script mod: its 2010 and 2011 versions merged, with 2011 as the base and the 2010 features 2011
dropped brought back (in a **2010** submenu of its pause menu). It is part of the data overlay and is off by default.

## Setting it up

The mod is stored as edits to the game's own scripts (no game script text is in the repository). `make_menu_level.ts`
builds it into the overlay's `anteara` folder from your game's loose `Data\scripts` on every run:

```
node tools\pipeline\menu_level\make_menu_level.ts --game C:\Games\THUG2
```

## Turning it on

| Where | Setting |
|---|---|
| Options > Mods | Anteara Mod |
| `thug2-decomp.ini` | `[features] anteara_mod=1` |

With it on, the pause menu has **ANTEARA MENU** (with the **2010** submenu), and the mod's gameplay changes apply.
With it off the game is exactly as before.

The overlay's own additions keep working with the mod: the ported levels in the level select, the skate shop and test
level, DEBUG OPTIONS, the new front end's main menu and CREATE 100% CAS.

## More

The mod's README (`tools/anteara/README.md`, the
[anteara-mod](https://github.com/CanuckAussieKev/anteara-mod) repository) lists every feature, the 2010 features
brought back, the conflicts between the two versions and how they were resolved, and the bugs fixed.

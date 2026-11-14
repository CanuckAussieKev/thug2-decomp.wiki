# THAW's BMX

The BMX bike from Tony Hawk's American Wasteland, rideable in any level: THAW's own bike model, animations and bike
scripts, converted from your copy of THAW, with the bike's own physics.

![Riding THAW's BMX in Boston](images/bmx.jpg)

## Setting it up

Convert the bike from your THAW install (version 1.01), then rebuild the data overlay:

```
node tools\pipeline\thaw_bmx\convert.ts convert --thug2 C:\Games\THUG2 --ns out\neverscript\ns.exe
node tools\pipeline\menu_level\make_menu_level.ts --game C:\Games\THUG2
```

## Turning it on

| Where | Setting |
|---|---|
| Options > Mods | THAW BMX |
| `thug2-decomp.ini` | `[features] thaw_bmx=1` |

In a level, **F7** gets on and off the bike (`[Keybinds] ThawBmx=` another key), or the pause menu's **RIDE BMX** /
**GET OFF BMX**.

| Key | Default | What it does |
|---|---|---|
| `[features] thaw_bmx_wheels` | 1 | The bike finds the ground under both wheels, as THAW does (0: the skater's own ground check) |
| `[features] thaw_bmx_shadow` | 1 | The bike is drawn into the rider's shadow |

## Limits

- THUG2's controller has fewer buttons than THAW's bike used; the missing ones are made from the d-pad and shoulder
  buttons.

# Live pause

In single-player free skate the pause menu doesn't freeze the world: pedestrians, cars, particles, the sky and the
level's scripts keep going and every frame is drawn. The skater is held where he was, his score and combo untouched.
Graphics changes made in Options show behind the menu as you make them.

![The pause menu over a running level](images/pause.jpg)

## Turning it on

On by default.

| Where | Setting |
|---|---|
| Options > Gameplay > Pause | Keep going / Freeze |
| `thug2-decomp.ini` | `[features] live_pause=1` (default); `0` freezes everywhere, as the original |

## Where it applies

Only single-player free skate. Career and story, classic, timed and 2-player modes, network games, the park editor and
demos pause as they always did.

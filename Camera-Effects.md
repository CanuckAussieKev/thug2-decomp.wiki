# Camera effects

Effects a film camera would add, over the finished picture:

- **Motion blur** (`rt_motion_blur`) - whatever moves across the screen streaks: the world past a fast camera, a
  spinning skater.
- **Depth of field** (`rt_dof`) - the skater stays sharp, while what is far behind (and anything close in front of the
  camera) goes soft, like a lens focused on him.
- **Colour grades** (`rt_grade`) - a look laid over the picture, with optional vignette and film grain.

![Depth of field: off on the left, on on the right](images/dof.jpg)

*Boston, the same view twice. Right: `rt_dof=1` at `rt_dof_strength=1` (the default 0.4 is gentler) - the buildings
down the street go soft, the skater stays sharp.*

![Colour grade: off on the left, skate_video on the right](images/grade.jpg)

*The same view twice. Right: `rt_grade=skate_video` with `rt_grade_vignette=1` and `rt_grade_grain=0.5` - punchier
colour, deeper blacks, dark corners.*

## Turning it on

All three run on any Vulkan GPU; no ray tracing needed.

| Where | Setting |
|---|---|
| Options > Camera | Motion blur, Shutter, Depth of field, Focus blur, Colour grade, Grade mix, Lens vignette, Film grain |
| `thug2-decomp.ini` `[Graphics]` | `rt_motion_blur=1`, `rt_dof=1`, `rt_grade=<look>` |

| Key | Default | What it does |
|---|---|---|
| `rt_motion_blur_strength` | 0.5 | The shutter: how much of each frame it is open (0.5 is a film camera's 180 degrees) |
| `rt_dof_strength` | 0.4 | How soft things away from the focus get (0-1) |
| `rt_grade` | off | `neutral` (vignette and grain only), `warm`, `cool`, `filmic`, `bleach` (bleach bypass), `skate_video` (punchy colour, deep blacks), or `level` (a look per level) |
| `rt_grade_strength` | 1 | How much of the look is used (0-1) |
| `rt_grade_vignette` | 0 | How dark the corners get (0-1) |
| `rt_grade_grain` | 0 | Film grain (0-1) |
| `rt_grade_levels` | (none) | With `rt_grade=level`: `scene:look` pairs, e.g. `BO:warm,BA:filmic,SC:skate_video`; other levels are `neutral` |

## Limits

- Nothing is blurred across a cut (a respawn, a teleport, a camera jump), under a menu, or while a level's own screen
  blur is on (`DisableBlur=0`).
- With `max_fps` above 60 each frame blurs over its own, shorter time.
- Depth of field is off in menus, in the level editor and wherever the camera isn't following a skater.
- The grade comes after the [art style](Art-Styles); a style with its own vignette or grain (noir, thermal, comic,
  sketch) keeps its own.

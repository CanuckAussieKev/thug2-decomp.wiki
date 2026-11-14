# Ray-traced reflections

Surfaces the game gives a shine (an environment map) - glass, polished metal, wet-looking floors - reflect what is
really around them instead of the game's painted reflection.

![Reflections: off on top, on below](images/rt-reflections.jpg)

*Australia, the same view twice, along a glass wall. Top: the game's painted reflection. Bottom: `rt_reflections=1`
(`rt_reflection_strength=1`, `rt_glass_reflectance=0.35`) - the skater, the railing and the buildings across the
street show in the glass.*

## Turning it on

Needs the Vulkan renderer, `ray_tracing=1`, a GPU with ray queries and the 64-bit build.

| Where | Setting |
|---|---|
| Options > Surfaces | Reflections, Reflection strength, Angle reflections, Glass shine, Glass blur |
| `thug2-decomp.ini` `[Graphics]` | `ray_tracing=1`, `rt_reflections=1` |

| Key | Default | What it does |
|---|---|---|
| `rt_reflection_strength` | 0.5 | How much a fully shiny surface shows its reflection (0-1) |
| `rt_reflection_fresnel` | 1 | 1: the reflection depends on the angle - glass shows its own colour looking straight at it and turns into a mirror toward grazing angles; 0: the same at every angle |
| `rt_glass_reflectance` | 0.2 | How much glass reflects looking straight at it (0.04 is real glass) |
| `rt_glass_roughness` | 0.05 | How blurry glass reflections are (0: a perfect mirror) |

## Limits

- Only surfaces the game already made shiny reflect. Water has its own effect: [Water](Water).
- A level with nothing shiny looks the same with it on. Most of what the game made shiny is glass, which reflects
  little looking straight at it: the reflections show best along a window at a low angle. Polished floors, metal and
  stone that the game left without a shine don't reflect yet, even with [surface maps](Per-Pixel-Lighting).
- Windows painted into a building's wall texture (much of Boston) are small and reflect only faintly.

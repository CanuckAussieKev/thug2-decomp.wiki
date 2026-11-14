# Ray-traced reflections

Surfaces the game gives a shine (an environment map) - glass, polished metal, wet-looking floors - reflect what is
really around them instead of the game's painted reflection. With [surface maps](Per-Pixel-Lighting) on, the surfaces
the game left without a shine reflect too where their maps say they are glossy: metal, glazed tiles and polished
floors - sharp where they are smooth, blurred where they are rougher, more at grazing angles.

![Reflections: the shiny surfaces alone on top, the glossy surfaces too below](images/rt-reflections.jpg)

*The Airport's moving walkway, both with `rt_reflections=1`. Top: only the surfaces the game made shiny reflect - the
walkway's metal is flat. Bottom: the default `rt_reflection_surfaces=1` - the metal tread and the screens pick up the
skylights and the hall around them, blurred by their roughness.*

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
| `rt_reflection_surfaces` | 1 | How much the glossy surfaces without a shine of their own reflect (0-2; 0: only the shiny ones). Needs `rt_pbr=1` |

## Limits

- Water has its own effect: [Water](Water).
- Most of what the game made shiny is glass, which reflects little looking straight at it: the reflections show best
  along a window at a low angle.
- The surface maps make only some surfaces glossy - metal (rails, poles, the Airport's moving walkways) and glazed
  tiles. Stone, brick, concrete, plaster and painted walls stay matte.
- Windows painted into a building's wall texture (much of Boston) are small and reflect only faintly.

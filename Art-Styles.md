# Art styles

`rt_style` changes the whole look of the world. The HUD and menus are left as they are. Every style and its settings
change at once from the Options screen's Style tab, which lists each style's own settings while it is picked.

![The original look](images/style-off.jpg)

*Boston as the game draws it (with ray-traced shadows), for comparison with the styles below.*

| Style | Picture |
|---|---|
| **Toon** (`toon`) - flat paint, a few soft-edged shades, dark ink lines round objects and along their edges | ![Toon](images/style-toon.jpg) |
| **Cel** (`cel`) - cel shading: the light itself in flat bands with crisp edges, cool shadows, a rim of light round skaters, ink outlines | ![Cel](images/style-cel.jpg) |
| **Comic** (`comic`) - an early-2000s skate-zine comic: bold black ink, halftone dots in the shadows, flat bright colour | ![Comic](images/style-comic.jpg) |
| **Sketch** (`sketch`) - pencil on paper: cross-hatching that thickens in the dark, graphite outlines | ![Sketch](images/style-sketch.jpg) |
| **Noir** (`noir`) - high-contrast black and white (or two colours of your own), film grain and a vignette | ![Noir](images/style-noir.jpg) |
| **Thermal** (`thermal`) - a heat camera: skaters, peds, cars and rails glow, the sky is cold | ![Thermal](images/style-thermal.jpg) |
| **VHS** (`vhs`) - a 90s camcorder skate video: colour bleed, tape wobble, noise, scanlines, a blinking REC | ![VHS](images/style-vhs.jpg) |
| **Retro** (`retro`) - a 32-bit console: low resolution, few colours with dithering, wobbling polygons, warped textures | ![Retro](images/style-retro.jpg) |
| **Watercolour** (`watercolour`) - a wash painting on paper: running paint, granulation, wet edges, light pencil | ![Watercolour](images/style-watercolour.jpg) |
| **Fish Eye** (`fisheye`) - filmed through a 90s fisheye adapter: the view widened and bent round the edges, the skater the same size in the middle, dark lens corners | ![Fish Eye](images/style-fisheye.jpg) |
| **Fish Eye + VHS** (`fisheye_vhs`) - that lens with the VHS tape over it | ![Fish Eye + VHS](images/style-fisheye-vhs.jpg) |

## Turning it on

Runs on any Vulkan GPU; no ray tracing or HDR needed.

| Where | Setting |
|---|---|
| Options > Style | Art style, Style mix, and the picked style's own rows |
| `thug2-decomp.ini` `[Graphics]` | `rt_style=toon` (or `cel`, `comic`, `sketch`, `noir`, `thermal`, `vhs`, `retro`, `watercolour`, `fisheye`, `fisheye_vhs`; `off` the default) |

`rt_style_strength` (Style mix, default 1) sets how much of the look is laid over the game's picture.

## Each style's settings

**Toon, comic, sketch**

| Key | Default | What it does |
|---|---|---|
| `rt_style_smooth` | 4 | How far the paint smooths texture detail away (0 keeps the textures) |
| `rt_style_bands` | 5 | Shades of light and dark per colour (toon, comic; 0 smooth) |
| `rt_style_outlines` | 1 | How dark the ink lines are (0 none) |
| `rt_style_outline_width` | 1 | How thick the ink lines are |
| `rt_style_saturation` | 1.15 | Colour strength (toon, comic) |
| `rt_style_comic_halftone` | 5 | Distance between halftone dots (0 none) |
| `rt_style_sketch_hatch` | 5 | Distance between pencil strokes (2-16) |
| `rt_style_sketch_wash` | 0.35 | How much colour shows under the pencil (0 grey, 1 full) |
| `rt_style_paper` | 0.5 | How warm and aged the paper is (comic, sketch) |

**Cel**

| Key | Default | What it does |
|---|---|---|
| `rt_cel_bands` | 3 | Steps of sunlight (2-4) |
| `rt_cel_shadow_colour` | 0.62,0.66,0.86 | The shadows' tint (`r,g,b` or `#rrggbb`) |
| `rt_cel_rim` | 0.5 | Rim light round skaters and objects (0 none) |
| `rt_cel_outline_width` | 1 | Ink outline thickness (0 none) |
| `rt_cel_flatten` | 0.5 | How far texture detail is flattened into colour |

Cel is at its best with `ray_tracing=1` and `rt_relit=1`: the level's own light is banded and the shadows are hard
ray-traced ones.

**Noir, thermal**

| Key | Default | What it does |
|---|---|---|
| `rt_style_grain` | 0.5 | Film grain (noir), sensor noise (thermal), paper fibre (comic, sketch) |
| `rt_style_vignette` | 0.5 | Dark corners |
| `rt_style_noir_contrast` | 1.8 | How hard the contrast is (0.5-4) |
| `rt_style_noir_dark` / `rt_style_noir_light` | black / warm paper | The two colours; teal `0.04,0.16,0.2` with orange `1,0.62,0.3` gives the orange and teal look |
| `rt_style_thermal_focus` | 0.6 | How much hotter things in front glow (skaters, peds, cars, rails) |

**VHS** (also used by Fish Eye + VHS)

| Key | Default | What it does |
|---|---|---|
| `rt_style_vhs_fisheye` | 0.35 | The tape's own bend (not with Fish Eye + VHS: the real lens replaces it) |
| `rt_style_vhs_bleed` | 1 | Colour smear to the right of edges (0-2) |
| `rt_style_vhs_wobble` | 1 | Line jitter and the rolling tracking band (0-2) |
| `rt_style_vhs_noise` | 1 | Tape grain (0-2) |
| `rt_style_vhs_scanlines` | 0.5 | Dark lines between the tape's lines |
| `rt_style_vhs_saturation` | 0.7 | Tape colour |
| `rt_style_vhs_overlay` | 1 | The camcorder's REC and tape counter (0 none) |

**Retro**

| Key | Default | What it does |
|---|---|---|
| `rt_style_retro_lines` | 240 | Rows of the low-resolution picture (60-720) |
| `rt_style_retro_bits` | 5 | Bits a colour channel (2-8; 5 is 15-bit colour) |
| `rt_style_retro_dither` | 1 | Ordered dither |
| `rt_style_retro_snap` | 1 | Vertices jumping to the low-resolution grid |
| `rt_style_retro_affine` | 1 | Texture warp without perspective correction |

**Watercolour**

| Key | Default | What it does |
|---|---|---|
| `rt_style_watercolour_bleed` | 1 | How far the paint runs (0-2) |
| `rt_style_watercolour_flow` | 1 | How far the paint strays from the shapes (0-2) |
| `rt_style_watercolour_granulation` | 1 | Pigment settling in the paper (0-2) |
| `rt_style_watercolour_edges` | 1 | Dark rims where colours meet (0-2) |
| `rt_style_watercolour_paper` | 0.6 | Bright parts washed out to the paper |
| `rt_style_watercolour_outlines` | 0.35 | A light pencil line |

**Fish Eye, Fish Eye + VHS**

| Key | Default | What it does |
|---|---|---|
| `rt_fisheye_strength` | 0.75 | How strong the lens is (0.5 equidistant, 0.75 equisolid, 1 the strongest) |
| `rt_fisheye_vignette` | 0.5 | How dark the adapter's corners get |
| `rt_fisheye_circle` | 0.5 | The lens frame: 0 fills the screen, 0.5 rounded black corners, 1 a round porthole |

## Tips

- Fish Eye works with [motion blur, depth of field and colour grades](Camera-Effects) - try `rt_grade=skate_video`.
- Menus, the HUD, the level editor and split screen are never bent by the lens.
- An older ini's `rt_cel` or `rt_fisheye` line does nothing now: those are `rt_style=cel` and `rt_style=fisheye`.

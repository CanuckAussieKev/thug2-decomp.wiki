# HDR and bloom

- **HDR** (`rt_hdr=1`) draws the world in high dynamic range - light brighter than white is kept - and maps it back to
  the screen before the HUD. Left at its defaults it looks like the original (the brightest whites a touch softer);
  the settings below change exposure, the tone curve and colour, and can apply a colour-grading table.
- **Bloom** (`rt_bloom=1`) lets bright light glow softly into what is round it: the sun, a lit sky, bright windows.
  It only moves light, never adds it.

## Turning it on

Both run on any Vulkan GPU; no ray tracing needed. `rt_hdr` waits for a restart.

| Where | Setting |
|---|---|
| Options > Colour | HDR, Exposure, Tone curve, White point, Saturation, Contrast, Bloom, Bloom strength |
| `thug2-decomp.ini` `[Graphics]` | `rt_hdr=1`, `rt_bloom=1` |

| Key | Default | What it does |
|---|---|---|
| `rt_exposure` | 0 | Stops of light (+1 twice as bright, -1 half) |
| `rt_tonemap` | 0 | 0 keeps the game's colours, rolling off only the brightest; 1 a filmic curve (ACES) - deeper shadows, brighter mid-tones |
| `rt_white_point` | 1.25 | The brightness shown as pure white (1-8) |
| `rt_saturation` / `rt_contrast` | 1 | Colour and contrast |
| `rt_grade_lut` | (none) | A `.cube` 3D colour-grading table in the game folder (or a full path), applied last |
| `rt_bloom_strength` | 0.05 | How much of each pixel's light spreads (0-0.5) |
| `rt_lens_dirt` | 0 | Faint dirt on the lens where bright light blooms |

## Tips

- The ray-traced effects keep more of their light on HDR targets; [lamp lights](Lamp-Lights) especially look better
  with `rt_hdr=1`.
- A level that turns on the game's own bloom keeps it; `rt_bloom` leaves it alone there.
- For whole looks (warm, filmic, a 2000s skate video) see the colour grades in [Camera effects](Camera-Effects).

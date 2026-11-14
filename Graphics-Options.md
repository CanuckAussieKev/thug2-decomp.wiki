# Graphics options

The everyday picture settings: window, anti-aliasing, filtering and how far the game draws.

## Presets

With the new front end, **Options > Graphics > Graphics preset** sets every effect at once:

| Preset | What it turns on |
|---|---|
| Original | Nothing: the game as it was |
| High | `ray_tracing`, `rt_shadows`, `rt_ao`, `rt_reflections`, `rt_sky`, `rt_sky_model`, `rt_sun`, `rt_shafts`, `rt_hdr`, `rt_bloom`, `rt_tessellation` |
| Ultra | All of High, plus `rt_gi`, `rt_relit`, `rt_pbr`, `rt_fog` and `rt_clouds` |

Upscaling is left as it is by every preset. On Vulkan most effects change at once; `renderer`, `ray_tracing`, `rt_hdr`,
`rt_tessellation`, the upscaling keys, `anisotropy`, `msaa` and the distance scales wait for a restart.

## Settings

All in `[Graphics]` of `thug2-decomp.ini`:

| Key | Default | What it does |
|---|---|---|
| `ResolutionX` / `ResolutionY` | 0 | The resolution in pixels; 0 = the desktop's |
| `Windowed` / `Borderless` | 0 | A window / a borderless window |
| `dpi_aware` | 1 | On a scaled display the window uses real pixels; 0 lets Windows scale it (blurry) |
| `msaa` | 0 | 2 / 4 / 8 samples of multisample anti-aliasing (the best the GPU has) |
| `AntiAliasing` | 0 | PartyMod's anti-aliasing switch (2 samples) |
| `anisotropy` | 0 | 2-16: anisotropic filtering on every texture |
| `draw_distance_scale` | 1 | Multiplies how far the game draws |
| `lod_distance_scale` | 1 | Multiplies the distances at which objects switch to simpler models |
| `DistanceClipping` / `ClippingDistance` | 0 / 100 | Stops drawing beyond a distance (1-100) |
| `Fog` | 0 | Distance fog with the clipping |
| `HQShadows` | 0 | The game's own high-quality shadows |
| `OcclusionCulling` | 1 | The original's occlusion culling; 0 draws everything in view |

## Tips

- `draw_distance_scale=2` and `lod_distance_scale=2` remove most pop-in in the big levels at little cost on a modern
  GPU.
- `msaa` is off while [upscaling](Upscaling) is on.

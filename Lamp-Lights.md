# Lamp lights at night

Night and indoor levels look flat in the original: lamps, neon and lit windows are bright textures that light
nothing (their light is baked into the vertices round them, with no shadows and nothing on the skater). `rt_lights=1`
makes them real lights:

- the level's own light nodes;
- its glows - lamp halos, neon tubes, light cones;
- in a dark level, its self-lit surfaces - lamp heads, lit windows, signs.

They light the ground, the walls and the skater round them, and the brightest cast ray-traced shadows. Each one
lights a pool round itself that fades with distance, so a lamp-lit street gets bright patches and dark gaps, not an
even wash of light.

![Lamp lights: off on the left, on on the right](images/lamps.jpg)

*New Orleans at night, the same view twice. Right: `rt_lights=1` at the default strength - the lamps light the
pavements and the walls round them in warm pools, and the middle of the street stays dark.*

## Turning it on

Needs the Vulkan renderer, `ray_tracing=1`, a GPU with ray queries and the 64-bit build.

| Where | Setting |
|---|---|
| Options > Lighting | Lamp light, Lamp brightness, Lamp shadows |
| `thug2-decomp.ini` `[Graphics]` | `ray_tracing=1`, `rt_lights=1` |

| Key | Default | What it does |
|---|---|---|
| `rt_lights_strength` | 1 | How much of the lamps' light is added (0-8; Options: 0.35, 0.6, 1, 2) |
| `rt_lights_shadowed` | 4 | The brightest lamps at each pixel traced for shadows (1-8) |
| `rt_lights_max` | 64 | Lamps a view is lit by at most (1-256): the nearest and brightest |
| `rt_lights_emissive` | 1 | Times the glows' and self-lit surfaces' brightness (0: only the level's light nodes) |
| `rt_lights_level` | 1 | Times the level's own light nodes' brightness (0: only the glows and self-lit surfaces) |

## Tips and limits

- Where many lamps overlap, their light stops adding up once a surface is fully lit: at the default strength a busy
  street doesn't burn out to white, with or without [HDR](HDR-and-Bloom).
- The light already baked into the level stays, and the traced light adds to it.
- The lamps don't light the bounce light or the reflections yet.

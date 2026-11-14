# Grass

`grass=1` grows real blades of grass wherever a level's ground is grass (its collision says so): Skatopia, Boston's
common, the parks. The blades take the colour and light of the lawn under them, sway in the wind, part round the
skater and peds, fade into the lawn in the distance, and never grow through ramps, rails, paths or anything standing
on the lawn.

![Grass: off on the left, on on the right](images/grass.jpg)

*Skatopia, the same view twice. Right: `grass=1` at its default density and height - blades standing out of the lawn.*

## Turning it on

Runs on any Vulkan GPU; no ray tracing needed.

| Where | Setting |
|---|---|
| Options > Surfaces | Grass, Grass density, Grass height, Grass distance |
| `thug2-decomp.ini` `[Graphics]` | `grass=1` |

| Key | Default | What it does |
|---|---|---|
| `grass_density` | 1 | How many blades (1: about 240 a square metre; 0.25-4) |
| `grass_height` | 1 | How tall (1: about 3-9 inches; 0.25-3) |
| `grass_distance` | 50 | Metres out to where the blades have sunk into the lawn (10-200) |

## Limits

- Only the picture changes: the lawn rides as before.
- Levels with no grass terrain (New Orleans, for one) get none. The log says how much grass a level has
  (`grass: ... square metres`).

# Texture sets

The game's textures can be swapped for upscaled versions made on your own machine. Several sets can be installed side
by side and switched while you play:

| Set | What it is |
|---|---|
| `original` | The game's own textures |
| `pbrify` | Upscaled with the PBRify model |
| `seedvr2` | Upscaled with the SeedVR2 model |

![Original textures on the left, PBRify on the right](images/textures-pbrify.jpg)

*Boston, the same view with the set switched in place (`textures pbrify`), a part of it enlarged twice. Left: the
original textures. Right: the PBRify set.*

![Original textures on the left, SeedVR2 on the right](images/textures-seedvr2.jpg)

*The same, with the SeedVR2 set: the bricks and the mortar a little crisper. At 1280 x 720 the sets change little; the
gain shows at higher resolutions and up close.*

## Making a set

The sets are made from your installed game by the content pipeline's HD texture tool, which runs the model locally and
installs the result in `thug2-decomp-textures\<set>` next to the exe:

```
node tools/pipeline/hd_textures/base.ts --game C:\Games\THUG2 --model pbrify [--levels BO,AU,foun]
node tools/pipeline/hd_textures/base.ts --game C:\Games\THUG2 --model seedvr2
node tools/pipeline/hd_textures/base.ts --game C:\Games\THUG2 --status
node tools/pipeline/hd_textures/base.ts --game C:\Games\THUG2 --remove pbrify
```

The tool's README (`tools/pipeline/hd_textures/README.md`) has the models, what they need, and the options. A set that
isn't installed falls back to the original.

## Switching

| Where | Setting |
|---|---|
| Options > Graphics | Textures (the sets installed) |
| `thug2-decomp.ini` `[Graphics]` | `texture_set=original`, `pbrify` or `seedvr2` |
| [Console](Console) | `textures <set>` |

A switch while playing reads the level's textures again at once; other textures (skaters, peds) change at their next
load.

## Tips

- [Surface maps](Per-Pixel-Lighting) are matched to a texture's content: make them again after installing a set.
- The upscaled sets are large (the PBRify set of every base level is about 1.6 GB).

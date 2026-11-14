# Upscaling: DLSS and FSR

The world is drawn at a lower resolution and rebuilt at the window's size by NVIDIA DLSS or AMD FSR: faster, with
smooth edges. The HUD and menus are drawn at full resolution and stay sharp.

## Turning it on

Needs the Vulkan renderer and the 64-bit build. Takes effect after a restart.

| Where | Setting |
|---|---|
| Options > Upscaling | Upscaler, Upscale quality, Ray Reconstruction |
| `thug2-decomp.ini` `[Graphics]` | `upscaler=dlss`, `fsr` or `auto` |

| Key | Default | What it does |
|---|---|---|
| `upscaler` | off | `dlss` (NVIDIA RTX), `fsr` (any GPU), `auto` (DLSS on NVIDIA, else FSR) |
| `upscale_quality` | quality | `dlaa` (full resolution: anti-aliasing only), `quality` (67%), `balanced` (58%), `performance` (50%), `ultra` (33%) |
| `ray_reconstruction` | 0 | With DLSS on an RTX GPU: DLSS Ray Reconstruction cleans the ray-traced effects' noise (ambient occlusion, bounce light) instead of their own filters |
| `upscale_sharpness` | 0 | With FSR: 0-1 sharpening after the upscale |
| `fsr_version` | 0 | With FSR: 0 the newest the GPU runs (FSR 4 where it can), 3 FSR 3.1 |

## Limits

- Multisampling (`msaa`, `AntiAliasing`) is off while an upscaler is on.
- The upscaler is off in the [split comparison](Demos#the-split-comparison): both sides are drawn at full resolution.
- The DLSS and FSR libraries ship next to the exe in the 64-bit build.

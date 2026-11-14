# thug2-decomp

Readable C++ source for Tony Hawk's Underground 2 (PC), reconstructed by decompiling the game. You build it and play
it with the data files from your own copy of the game. This wiki describes what the project adds on top of the
original game and how to turn each feature on.

Building and running the game: the [README](https://github.com/CanuckAussieKev/thug2-decomp#readme) ("What you need",
"Build", "Running"). Every setting is a key in `thug2-decomp.ini` next to the exe; with the
[new front end](New-Front-End) most are also on its Options screen. The graphics features are off by default, so the
game starts looking as the original did; a few conveniences (live pause, the screenshot key, the restart tester, mouse
menus) are on, and each page gives the defaults.

![Australia with ray-traced shadows, the real sky, clouds and sun](images/home.jpg)

## Rendering

| Feature | |
|---|---|
| [Vulkan renderer](Vulkan-Renderer) | The default renderer; Direct3D 9 is still there |
| [Graphics options](Graphics-Options) | Presets, MSAA, anisotropic filtering, draw and detail distance |
| [Ray-traced lighting](Ray-Traced-Lighting) | Sun shadows, ambient occlusion, one bounce of sunlight |
| [Reflections](Reflections) | Shiny surfaces and glass reflect what is really around them |
| [Relit levels](Relit-Levels) | Baked lighting taken apart and lit again; a sun you can move |
| [Per-pixel lighting](Per-Pixel-Lighting) | Surface maps from your textures, detail materials, de-lighting |
| [Sky and fog](Sky-and-Fog) | A real sky, volumetric clouds, the sun and its shafts, volumetric fog |
| [Water](Water) | Moving waves, reflections, depth and foam |
| [Grass](Grass) | Real blades on grass ground |
| [Lamp lights](Lamp-Lights) | Lamps, neon and lit windows light the night levels |
| [HDR and bloom](HDR-and-Bloom) | High dynamic range, tone mapping, grading tables, bloom |
| [Upscaling](Upscaling) | DLSS and FSR |
| [Tessellation](Tessellation) | Rounded quarter pipes, rails and pipes |

## Looks

| Feature | |
|---|---|
| [Art styles](Art-Styles) | Toon, cel, comic, sketch, VHS, retro, watercolour, noir, thermal, Fish Eye, Fish Eye + VHS |
| [Camera effects](Camera-Effects) | Motion blur, depth of field, colour grades |
| [Texture sets](Texture-Sets) | The original textures or upscaled ones, switched while you play |
| [Frame rate](Frame-Rate) | More frames than the game's 60 ticks, a faster tick (experimental), the FPS counter |

## Gameplay and content

| Feature | |
|---|---|
| [Ported levels](Ported-Levels) | 87 levels from THPS2, THPS3, THPS4, THUG, THAW, Project 8 and Proving Ground |
| [THAW's BMX](THAW-BMX) | The bike, rideable in any level |
| [Live pause](Live-Pause) | The world keeps moving behind the pause menu in free skate |
| [Anteara Mod](Anteara-Mod) | A script mod, played from the data overlay |
| [THUGPRO parts](THUGPRO-Parts) | THUGPRO's extra CAS parts and boards |
| [Online play](Online-Play) | OpenSpy, THUG2's or THUGPRO's lobbies |
| [Quality of life](Quality-of-Life) | Skip intros, keep the music, mouse menus, the loading console, start in a level |

## Tools

| Feature | |
|---|---|
| [Level editor](Level-Editor) | Edit any level, import other games' levels |
| [New front end](New-Front-End) | The menus restyled, an Options screen for every setting |
| [Demos, replays and videos](Demos) | Record, replay, the viewer, video export, the split comparison |
| [Console](Console) | Commands over the game |
| [Screenshots](Screenshots) | A PNG and the game's state beside it |
| [Restart tester](Restart-Tester) | F8 visits a level's restarts |
| [Collision events](Collision-Events) | Finds broken collision in converted levels |
| [Automation](Automation) | A command channel for test runs |

## About the pictures

The pictures on this wiki were taken in the game at 1280x720 with the [automation channel](Automation) holding the
camera still, so a before / after pair shows the same moment. A picture split down the middle shows the setting off
on the left and on on the right.

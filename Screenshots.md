# Screenshots

**Print Screen** saves what is on screen - in the menus, in a level, paused or in the level editor (its panels
included) - as a PNG in `Screenshots\` next to the exe, named `thug2_YYYY-MM-DD_HH-MM-SS.png`. Beside it goes a `.txt`
of the same name with the game's state:

- when, the build, the screen size;
- where the game is: front end or level (its load script and scene), the game mode, paused, loading;
- the skater's position and heading, and the camera;
- the level editor's state, when it is open;
- the log's last 20 lines.

"Screenshot saved" shows for 2 seconds. When Windows' Snipping Tool takes Print Screen, the key is **F12** instead
(the log says so at start-up).

## Why the text file

It makes a screenshot a bug report: whoever reads it knows exactly where you were. The skater's position and heading
go straight into `-level <name> -at x,y,z,heading` (or `node tools/game/try_spot.ts`) to stand at the same spot.

## Settings

| Key | Default | What it does |
|---|---|---|
| `[features] screenshots` | 1 | 0 turns the key off (Options > Gameplay > Screenshots) |
| `[features] screenshot_dir` | Screenshots | Another folder (relative: to the game folder) |
| `[Keybinds] Screenshot=` | Print Screen | Another key: an SDL scan code (70 Print Screen, 69 F12) or a key's name |

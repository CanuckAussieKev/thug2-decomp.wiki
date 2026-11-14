# Quality of life

Small additions, each a switch in `thug2-decomp.ini` (most also in the Options screen's Interface, Gameplay and Sound
tabs).

| What | Setting | Default |
|---|---|---|
| Skip the logo and intro movies at start-up | `[features] skip_intro_movies=1` (Options > Gameplay > Skip intro movies) | 0 |
| The song playing carries on through level loads and run starts; the playlist goes on when it ends | `[features] continue_music=1` (Options > Sound > Keep music playing) | 0 |
| Mouse control of the menus | `[features] mouse_menus=1` (Options > Interface > Mouse in menus) | 1 |
| A controller button hides the mouse cursor; a key or mouse move shows it again; no rumble while you play on the keyboard | `[features] cursor_by_device=1` | 1 |
| Outside split screen every connected controller plays as player 1 (the last one used) | `[features] single_player_any_pad=1` | 1 |
| A widescreen front end; 0 brings back PartyMod's pillarboxed 4:3 menus | `[features] widescreen_menus=1` | 1 |
| The menus' upscaled images and fonts (when the overlay was made with `make_menu_level.ts --hd-ui 4`) | `[features] hd_ui=1` (Options > Interface > HD menus) | 0 |
| A level loads with its level-select picture and a clean bar; 0 the original loading pictures | `[features] level_select_loading_screens=1` | 1 |
| GAME OPTIONS > CREATE 100% CAS | `[features] create_100_cas=1` | 1 |
| Silence all sound from the first frame | `[features] mute_audio=1` | 0 |
| Let a second copy of the game run (its log is `thug2-decomp-2.log`) | `[features] allow_multiple_instances=1` | 0 |
| Neversoft's DEBUG OPTIONS in the pause menu, devkit-only levels, a free camera on F9 | `[features] debug_mode=1` (Options > Mods > Debug mode) | 0 |

## The loading console

![The loading screen with its console](images/loading.jpg)

While a level loads, a panel shows what is being read - files, scripts, log lines - with the time since the load began
and "last activity N s ago", orange after 10 seconds with nothing new: that is a hang, not slow loading.
`[features] loading_console=0` (Options > Interface > Loading console) brings back the plain loading screen.

## Starting straight in a level

| How | What it does |
|---|---|
| `thug2-decomp.exe -level <name>` or `[features] start_level=<name>` | Skips the menus and starts that level in free skate (`<name>` is the level's folder name: `TR`, `BO`, `foun`, `z_ma`...) |
| `-level <name> -at x,y,z[,heading]` or `[features] start_at=` | The skater stands at that spot once the level is up |
| `node tools/game/edit_level.ts` | Lists every installed level by game |
| `node tools/game/try_spot.ts <level> <x,y,z,h>` | Starts the game at that spot |

The skater's position and heading for `-at` are in a [screenshot](Screenshots)'s text file.

## Controls

PartyMod's keyboard and controller bindings are in `[Keybinds]` and `[Gamepad]` (README, "Settings"). Our own keys:
`[Keybinds] Screenshot=`, `ThawBmx=`, `DemoRecord=`, `FpsCounter=`, `Console=` - an SDL key name or scan code each.

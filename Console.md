# Console

A developer console over the game. **`** (the key left of 1) opens and closes it; while it is open the game reads no
key or controller. Type a command and press Enter; Esc closes it.

![The console](images/console.jpg)

## Commands

| Command | What it does |
|---|---|
| `help` | Lists the commands |
| `scripts [text]` | The scripts running now (those whose names contain `text`), every level of each call stack |
| `textures <set>` | Switches the [texture set](Texture-Sets) |
| `demo record [name]`, `demo stop`, `demo play <name>`, `demo view <name>` | [Demos](Demos) |
| `compare on / off / status / divider <0..1> / set <key> <value> / unset <key> / clear / labels <0/1>` | The [split comparison](Demos#the-split-comparison) |
| `rt sun <x y z>` / `rt sun off` | Moves the sun for every effect (toward that direction) / puts it back; `rt sun` alone shows the sun each effect used |
| `rt sun source <game / level / x,y,z / h,e>` | `rt_sun_source` for this run |
| `rt summary`, `rt dump [file]` | Ray tracing's self-check (`[debug] rt_contract_check=1`): its counts / the last frame's record as JSON |
| `clear` | Clears the console |

## Settings

| Key | Default | What it does |
|---|---|---|
| `[features] console` | 1 | 0 turns the console off |
| `[Keybinds] Console=` | ` | Another key (an SDL key name or scan code) |

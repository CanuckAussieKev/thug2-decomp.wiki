# Levels from the other games

Converters turn the levels of the other Tony Hawk games into THUG2 levels, from your own copies of those games. Once
converted they are in the level select (a section per game) and play like THUG2's own: free skate with their scripts,
pedestrians, vehicles and moving objects, gaps and goals where the conversion has them.

![Foundry from THPS3](images/level-foun.jpg)

## The levels (87)

| Game | Levels |
|---|---|
| THPS2 (10) | Hangar, School II, Marseille, NY City, Venice Beach, Skatestreet, Philadelphia, The Bullring, Chopper Drop, Skate Heaven |
| THPS3 (14) | Foundry, Canada, Rio, Suburbia, Airport, Skater Island, Los Angeles, Tokyo, Cruise Ship, Warehouse, Burnside, Roswell, Tutorials, Skate Shop |
| THPS4 (11) | Alcatraz, Carnival, Hoffman, Shipyard, Kona, London, San Francisco, College, Zoo, Skate Shop, Motox |
| THUG (16) | New Jersey, Manhattan, Florida, San Diego, Hawaii, Vancouver, Slam City Jam, Moscow, Hotter Than Hell, Old School, Old Downhill Jam, Old Philly, Old Venice, Old Hangar, School II, Boardshop |
| THAW (15) | Chicago, The Mall, Minneapolis, Kyoto, Santa Cruz, The Ruins, Vans Park, Hollywood, Beverly Hills, Downtown, East Los Angeles, Santa Monica, Skate Ranch, Casino, Oil Rig |
| Project 8 (15) | Training, Skate Shop, Bedroom, Beaver Valley, Fun Park, School, Industrial Zone, Capitol Building, Skate & Fun Parks, Skate Central, Skate Park, Factory, Slums, Suburbia, Main Street |
| Proving Ground (6) | The World, DC, Baltimore, Philly, Skate Lounge, Bedroom |

| | |
|---|---|
| ![Alcatraz from THPS4](images/level-alc.jpg) | ![New Jersey from THUG](images/level-nj.jpg) |
| *Alcatraz (THPS4)* | *New Jersey (THUG)* |
| ![Downtown from THAW](images/level-z_dt.jpg) | ![Venice Beach from THPS2](images/level-thps2_venice.jpg) |
| *Downtown (THAW)* | *Venice Beach (THPS2)* |
| ![School from Project 8](images/level-thp8_net_school.jpg) | ![Philly from Proving Ground](images/level-thpg_net_philly.jpg) |
| *School (Project 8)* | *Philly (Proving Ground)* |

## What you need

Your own copies of the games (PC versions, except Project 8 and Proving Ground: their Xbox 360 data), with THUG2.
Default folders and what each converter reads are in the README's "What you need".

## Converting

```
node tools\pipeline\run.ts thps2_levels\thps2_levels.ts convert --thug2 C:\Games\THUG2 --thps2 C:\Games\THPS2
node tools\pipeline\run.ts thps3_levels\thps3_levels.ts convert --thug2 C:\Games\THUG2 --thps3 C:\Games\THPS3
node tools\pipeline\run.ts thps4_levels\thps4_levels.ts convert --thug2 C:\Games\THUG2 --thps4 C:\Games\THPS4
node tools\pipeline\run.ts thug1_levels\thug1_levels.ts --thug2 C:\Games\THUG2 --thug1 C:\Games\THUG1 convert
node tools\pipeline\run.ts thaw_levels\thaw_levels.ts   convert --thug2 C:\Games\THUG2 --thaw  C:\Games\THAW
node tools\pipeline\run.ts thp8_levels\thp8_levels.ts   convert --thug2 C:\Games\THUG2 --thp8  C:\Games\THP8
node tools\pipeline\menu_level\make_menu_level.ts --game C:\Games\THUG2
```

Each converter writes a staging folder next to THUG2 (`thug2-decomp-<game>`); `make_menu_level.ts` then installs
everything into the data overlay (`Game\thug2-decomp-data`) and the level select. It empties and rebuilds the overlay
each run. Convert THPS4 before `make_menu_level.ts` for the playable skate shop.

Or, without the command line: the [level editor](Level-Editor)'s **File > Import Level...** runs the same converters
from a window.

## Playing them

- Free skate: the level select's sections, one per game.
- Straight in: `thug2-decomp.exe -level foun` (the level's folder name: `foun`, `alc`, `nj`, `z_dt`,
  `thps2_venice`, `thp8_net_school`, `thpg_net_philly`...).
- Online: the ports agree with THUGPRO's where both players must (spawns, crowns, flags, gaps, collision) - see
  [Online play](Online-Play).

## Limits

- The biggest levels need more than the original game's limits; thug2-decomp.exe has them raised. For the original
  THUG2.exe, `src/retail_limits` builds a DLL that raises them (`docs/retail-limits.md`).
- What the ports do differently from the originals is listed in `docs/level-port-compromises.md`.
- A level that crashes on load in only one ported game is usually a converter problem: report it to that game's
  converter repository (`thug2-<game>-level-converter`).

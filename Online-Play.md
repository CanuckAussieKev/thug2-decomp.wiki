# Online play

Online play goes through OpenSpy, the community replacement for the closed GameSpy service. The game links IGN's
open-source GameSpy SDK and talks the same protocols as the original.

## The online identity

The game's GameSpy identity decides which lobbies you see:

| Identity | Setting | Lobbies |
|---|---|---|
| THUG2's own (default) | `OnlineGameName=` left empty | THUG2's lobby |
| THUGPRO's | `OnlineGameName=thugpro` (key left empty) | THUGPRO's "General" and "Newbies" |

| Where | Setting |
|---|---|
| Options > Online | Lobbies, THUGPRO chat, THUGPRO parts |
| `thug2-decomp.ini` `[Miscellaneous]` | `OnlineGameName=` / `OnlineGameKey=` |
| `thug2-decomp.ini` `[online]` | `thugpro_peer=1` - chat and server info with THUGPRO players (on by itself with `OnlineGameName=thugpro`) |
| `thug2-decomp.ini` `[Miscellaneous]` | `OnlineDomain=openspy.net` - the service's domain |

## Playing with THUGPRO players

- The ported levels agree with THUGPRO's ports where both players must: spawns, crowns, flags, gaps and the geometry
  they collide with. The compatibility register in
  [thug2-thugpro-compat](https://github.com/CanuckAussieKev/thug2-thugpro-compat) records this edit by edit.
- Joining THUGPRO players' sessions may not work: their scripts and DLL differ.
- [THUGPRO parts](THUGPRO-Parts) make their custom skaters look right.

## Limits

- Level editor edits and edited levels are never used online.
- Play online at the original 60 ticks a second (`tick_rate=60`, the default).
- Demos can't be recorded or played back online.

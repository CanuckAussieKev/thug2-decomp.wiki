# Restart tester

For checking a level's restart points one by one - the ported levels' especially. In a level (not paused, not in the
level editor), **F8** puts the skater at the level's next restart not visited yet, in node-array order, and shows
"Restart n / N: <name>" (also logged, with the restart's position and types). When every one has been visited it shows
"All restarts visited"; the next press starts over. Loading another level forgets the visited ones.

## Settings

| Key | Default | What it does |
|---|---|---|
| `[features] restart_tester` | 1 | 0 turns F8 off (Options > Gameplay > Restart tester) |

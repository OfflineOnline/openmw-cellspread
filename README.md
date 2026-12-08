# OpenMW 0.51.0 + cell spreading (test build)

Builds unmodified OpenMW 0.51.0 for Windows with the patches in `patches/`, applied in name order:

1. `01-cell-grid-spread.patch` (from SergeShack/OpenMW-DS, an Android fork): when walking across an
   exterior cell border, the new cells are loaded one per frame and the old ones unloaded one per frame
   afterwards, instead of all in one frame behind a short loading screen.
2. `02-lua-activation-spread.patch`: the Lua start of the objects in those cells (local scripts,
   onInit, onActive, global onObjectActive) is also spread over the following frames, a few objects
   per frame.

Teleports, loading a save, interiors and objects placed by scripts are unchanged.

Switches (environment variables, for testing):
- `OPENMW_CELL_SPREAD=0` turns all spreading off (plain 0.51 behaviour)
- `OPENMW_CELL_SPREAD_GAP=N` frames between two cell steps (default 1)
- `OPENMW_LUA_SPREAD_UNITS=N` Lua activation budget per frame (default 24, 0 = off)
- `OPENMW_LUA_SPREAD_ACTOR_COST=N` units an actor costs (default 8)

Build: Actions > "OpenMW 0.51.0 + cell-grid-spread (Windows)" > Run workflow. The artifact is the
game folder (openmw.exe and DLLs). For testing only.

# OpenMW 0.51.0 + cell-grid-spread (test build)

Builds unmodified OpenMW 0.51.0 for Windows with one engine patch: `patches/cell-grid-spread.patch`,
taken from SergeShack/OpenMW-DS (an Android fork). While walking across an exterior cell border, the
new cells are loaded one per frame and the old ones unloaded one per frame afterwards, instead of all
in one frame behind a short loading screen. Teleports, loading a save and interiors are unchanged.

Build: Actions > "OpenMW 0.51.0 + cell-grid-spread (Windows)" > Run workflow. The artifact is the
game folder (openmw.exe and DLLs). For testing only.

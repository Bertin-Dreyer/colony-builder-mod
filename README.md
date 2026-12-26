# Colony Builder Mod

Colony sim expansion on the CDDA camp/basecamp system.

This mod is developed alongside the CDDA experimental build cloned at `cdda-base/`. The mod source lives at `mods/colony_builder/` at the project root; copy or symlink it into `cdda-base/data/mods/` to load and test against the cloned CDDA source.

## How to load for testing
1. Build CDDA (see `cdda-base/README.md` and `cdda-base/doc/...` build instructions).
2. Copy/symlink `mods/colony_builder/` into `cdda-base/data/mods/colony_builder/`.
3. Enable the `colony_builder` mod in the mod selection menu when starting a world.
4. The mod is JSON + EOC only; no source rebuild is required to iterate on mod content.

## Project references
- `COLONY_BUILDER_NPC_JOB_ASSIGNMENT_DESIGN.md` - NPC role/job assignment design.
- `council_reviews/` - minimalist / expansionist / pragmatist position papers.
- `cdda-base/doc/MODDING.md` - CDDA modding guide.

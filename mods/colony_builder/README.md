# Colony Builder Mod

Colony sim expansion on the CDDA camp/basecamp system.

## Status
Research + scaffolding phase. No engine changes; JSON + EOC only.

## Engine constraints (confirmed)
- No custom NPC activities via JSON; roles map onto existing `activity_id`s.
- No custom UI panels; role assignment happens via existing NPC dialogue tree or camp UI.
- `task_priorities` / `NPC_MISSION_CAMP_RESIDENT` role can only be set via the C++ camp UI ("Assign job priority").
- Dialogue/EOC can record role intent (`npc_set_flag`, `npc_class_change`) but not write priorities directly.

## Design references
- `COLONY_BUILDER_NPC_JOB_ASSIGNMENT_DESIGN.md` (project root) - NPC role/job assignment design.
- `council_reviews/` (project root) - three position papers (minimalist / expansionist / pragmatist).

## Folder layout
- `json/npcs/` - colony dialogue topics (talk_topic)
- `json/effects_on_condition/` - role persistence & gating EOCs
- `json/items/` - colony furniture & items
- `json/recipes/` - colony construction recipes
- `json/mapgen/` - camp structures / outposts

## Testing

**To load in CDDA:** copy or symlink this `colony_builder/` folder into your CDDA installation's `data/mods/` directory (e.g. `cdda-base/data/mods/colony_builder/`), then enable the `colony_builder` mod when starting a world.

**For development:** the mod lives at the project root (`mods/colony_builder/`) following the standard CDDA mod layout — `modinfo.json` at top level, content under `json/`.

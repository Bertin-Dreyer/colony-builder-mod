Colony Builder Council Position Paper — Technical Pragmatist / Engine Realist

## 1. WILL NOT WORK (engine-impossible or unreliable JSON-only)
- Custom NPC activities — no JSON mechanism to define new activity_id
- Custom UI panels — no bulletin board GUI, management screen, or role-assignment interface in JSON
- Dynamic horde spawning targeting colony — EOC cannot spawn horde at specific overmap coordinate
- Real-time off-bubble upkeep ticks — no JSON scheduler runs while player away
- NPC construction AI — unreliable (CDDA #64799); do not design around autonomous building
- NPC farming AI pathing — known pathing/reachability issues; not dependable
- Out-of-bubble NPC behavior persistence — off-bubble NPCs are frozen/simplified
- Radio contact with non-follower NPCs — talk_radio limited to follower/faction-representative NPCs
- Computer furniture custom EOC actions — mapgen computer terminals have hardcoded action lists

## 2. FRAGILE / RISKY
- global_val mirroring blueprint_provides — no direct EOC condition reads provides; manual sync desyncs
- u_run_npc_eocs on out-of-bubble NPCs — may silently no-op or behave inconsistently
- npc_set_flag persistence — no reliable JSON condition to verify flag survived reload
- Dialogue-driven role assignment — can set flags, cannot set task_priorities (C++ UI only)
- Base defense EOCs — depend on player presence; off-bubble sieges cannot be simulated
- Furniture-based colony storage — item spawning/despawning EOCs break if furniture moved/destroyed

## 3. ENGINE-REALISTIC REDESIGN
| Original fantasy | JSON-realistic replacement |
|---|---|
| Autonomous NPC workers | Drop simulation; item-giving: colony produces output items player collects |
| Remote role assignment via terminal/phone/radio | Limit to dialogue with in-range NPCs or existing camp UI |
| Continuous off-bubble upkeep ticks | Check-on-entry EOC: consume upkeep, apply penalties if insufficient |
| Custom horde attacks | Abstract global_val threat level; entry-check EOC with random roll |
| Custom activity roles | Map to existing activity IDs only; role = flag + dialogue flavor |
| Bulletin board UI | Use existing NPC dialogue tree or terminal with hardcoded actions |
| blueprint_provides conditions | Track colony tier in global_val; condition on global |

Core principle: **The player is the colony's only reliable actor.** NPCs are flavor and flag-holders.

## 4. IMPLEMENTATION ORDER (safest → riskiest)
Phase 1 — Verified foundation:
1. Colony basecamp with tiers in global_val; build/demolish EOCs increment tier
2. Single NPC Quartermaster with dialogue status check + upkeep check-on-entry
3. Storage via existing container items (player deposits/withdraws manually)
4. Verify each EOC effect works; confirm global_val persists across bubbles

Phase 2 — Low-risk:
5. Guard role via existing follower/guard activity ID, assigned via dialogue flag
6. Role assignment dialogue tree (cosmetic flags only)

Phase 3 — Risky, verify heavily:
7. u_run_npc_eocs for remote NPC effects — test out-of-bubble explicitly
8. global_val mirroring of build state — audit every build path for desync
9. Abstracted horde/defense event via entry-check threat roll

Do NOT implement: custom activities, custom UI, off-bubble upkeep ticks, autonomous NPC labor, radio remote assignment, computer-terminal custom actions.

## 5. TECHNICAL DEBT (revisit if CDDA updates)
- task_priorities via dialogue/EOC
- Custom activities (JSON activity definitions)
- Off-bubble scheduling system
- blueprint_provides conditions in EOC
- Reality-bubble NPC persistence improvements
- New EOC conditions (faction standing, overmap terrain checks, vehicle part counts)

Bottom line: Design for single-player logistics loop with NPCs as static flags.
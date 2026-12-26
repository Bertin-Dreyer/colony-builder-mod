# CDDA "Colony Builder" — NPC Role / Job Assignment System Design

**Status:** Research-only design document. No mod JSON files are written here.  
**Modding model:** JSON + EOC only (Lua removed). All activity types are hardcoded in C++; new custom activities cannot be added via JSON.

---

## 0. Source of truth (engine constraints)

Confirmed from CDDA docs and source:

| Area | Fact | Relevance |
|---|---|---|
| Dialogue | `talk_topic` state machine; responses switch topics; `condition` gates responses; `effect` runs on response / `speaker_effect` | Basis of the assign-via-dialogue flow |
| Special topics | `TALK_DONE` ends dialogue; `TALK_NONE` returns to previous topic | Exit / back navigation |
| NPC missions | Hardcoded per mission ID; new custom activity types cannot be added via JSON (`activity_actor` must be C++) | Colonist "jobs" must map onto existing activities |
| NPC job data | `job_data::task_priorities` = `std::map<activity_id, int>`, defaults all 0; `serialize`/`deserialize` exist | Priorities persist across reloads; set only via C++ faction camp UI ("Assign job priority (0 to disable)") |
| Camp-resident mission | `NPC_MISSION_CAMP_RESIDENT` — "Attached to camp, works jobs + has free time" | Target mission state for assigned colonists |
| Dialogue effects (NPC behavior) | `assign_guard`, `stop_guard`, `start_camp`, `distribute_food_auto`, `follow`/`leave`/`follow_only`/`stop_following`, `npc_class_change`, `npc_faction_change`, `set`/`toggle`/`clear_npc_rule`, `set_npc_engagement_rule`, `set_npc_aim_rule`, `npc_set_flag`, `u_set_goal`/`npc_set_goal`, `u_set_guard_pos`/`npc_set_guard_pos`, `companion_mission`, `basecamp_mission` | No effect exists to set an NPC's `task_priority` or to assign `NPC_MISSION_CAMP_RESIDENT` with a role |
| Conditions | `npc_has_trait`, `npc_has_strength/dex/int/per`, `npc_has_item`, `npc_has_flag`, `u_at_om_location FACTION_CAMP_ANY`, `u_has_camp`, `has_assigned_mission`, `u_has_mission`, `mission_complete/failed` | Gates for prerequisite/suitability display |
| EOC | `type: effect_on_condition`, `recurrence` (auto-invoke every N seconds), `condition` + `effect` (dialogue syntax), `global`/`run_for_npcs` | Used to persist/apply role state outside dialogue |
| Job tick | NPC state advances in 30-minute chunks (`npc::on_load` loops `update_body` in `30_minutes` granularity) | The "30-minute job tick" is the load/reality-bubble update, not a separate timer |
| Zones | `zone_type_CAMP_STORAGE` — basecamp inventory for workers; `CAMP_FOOD` — larder; `LOOT_UNSORTED` | Tool/item feeding for worker activities |
| Personality | `aggression`, `bravery`, `collector`, `altruism` (clamped -10..10); stats `str/dex/int/per` | Suitability modifiers |
| Existing activity IDs (hardcoded) | `ACT_MULTIPLE_BUTCHER`, `ACT_MULTIPLE_DISSECT`, `ACT_MULTIPLE_CONSTRUCTION`, `ACT_VEHICLE_REPAIR`, `ACT_VEHICLE_DECONSTRUCTION`, `ACT_MULTIPLE_FARM`, `ACT_MULTIPLE_CHOP_TREES`, `ACT_MULTIPLE_CHOP_PLANKS`, `ACT_MULTIPLE_FISH`, `ACT_MOVE_LOOT`, `ACT_MULTIPLE_DIS`, `ACT_MULTIPLE_READ`, `ACT_MULTIPLE_STUDY`, `ACT_MULTIPLE_CRAFT`, `ACT_MULTIPLE_MINE`, `ACT_MULTIPLE_MOP` | Only these may be assigned as job priorities |

**Core design consequence:** The dialogue can *record* a role choice (via `npc_set_flag` / `npc_class_change` / a global variable) and *display* suitability, but it cannot directly write `task_priorities`. Applying actual job priorities requires the player to use the existing faction-camp "Assign job priority" UI, OR the mod treats dialogue assignment as "role intent" that the player then activates in the camp UI. This is documented in §5 and §6.

---

## 1. Dialogue flow for job assignment

### 1.1 Topic ID registry (mod-namespaced `COLONY_*`)

All new topics are additive `talk_topic` definitions; existing topics are extended by appending responses (the last JSON definition with a given `id` overrides `dynamic_line`/`replace_built_in_responses`, but appends responses — use `replace_built_in_responses: true` only when intentionally replacing).

| Topic ID | Purpose |
|---|---|
| `TALK_COLONY_ROOT` | Entry from `talk_friend` / bulletin board; colonist greets player, offers colony management |
| `TALK_COLONY_BOARD` | Bulletin-board view: colony roster + each colonist's current role |
| `TALK_COLONY_NPC_PICK` | Choose which colonist to assign (one response per colonist) |
| `TALK_COLONY_JOB_ASSIGN` | Job menu for the selected NPC; lists roles gated by prerequisites |
| `TALK_COLONY_JOB_REQ` | Shows why a role is blocked (missing structure / skill / item) |
| `TALK_COLONY_SUITABILITY` | Shows the selected NPC's skills/traits/personality fit for each role |
| `TALK_COLONY_JOB_CONFIRM` | Confirmation: "Assign <npcname> as <role>?" |
| `TALK_COLONY_ROLE_DESC` | What each role actually does autonomously |
| `TALK_COLONY_DONE` | Returns to `TALK_COLONY_ROOT` or ends |

### 1.2 Step-by-step flow

1. **Player talks to a colonist** → NPC's `talk_friend` topic. Add a response: "Colony duties…" → `TALK_COLONY_ROOT`.
2. **`TALK_COLONY_ROOT`** dynamic line: "What shall I have you do, boss?" Responses:
   - "Open the colony board" → `TALK_COLONY_BOARD`
   - "Tell me about your skills" → `TALK_COLONY_SUITABILITY` (for this NPC)
   - "Never mind" → `TALK_NONE`
3. **`TALK_COLONY_BOARD`** — bulletin board anchor. Dynamic line lists stationed colonists and their current role markers (role shown via `npc_has_flag` conditions or static roster text; see §2.3 on roster-limitation). Responses:
   - One per colonist: "<name> — <current role>" → effect sets context var `colony_target = <npcname>`, then → `TALK_COLONY_NPC_PICK`
   - "Back" → `TALK_COLONY_ROOT`
4. **`TALK_COLONY_NPC_PICK`** — confirmation of target; responses:
   - "Assign a job to <name>" → `TALK_COLONY_JOB_ASSIGN`
   - "View <name>'s suitability" → `TALK_COLONY_SUITABILITY`
   - "Back" → `TALK_COLONY_BOARD`
5. **`TALK_COLONY_JOB_ASSIGN`** — job menu. Dynamic line shows "<name> is currently: <role or Unassigned>". Responses = one per role (Quartermaster, Medic, Engineer, Guard, Farmer, Scavenger, Researcher), plus "Leave unassigned":
   - Each role response gated by `condition` (prerequisites met) — visible only when assignable
   - Blocked roles shown with `show_always: true` + `failure_explanation` ("Greenhouse not built") so the player understands why they can't pick them
   - Selection → `TALK_COLONY_JOB_CONFIRM` (context var `colony_job = <role_id>`)
6. **`TALK_COLONY_JOB_CONFIRM`** — "Assign <npcname> as <role>?" Responses:
   - "Yes" → EOC effect: assign role (see §5) → `TALK_COLONY_DONE`
   - "No" → `TALK_COLONY_JOB_ASSIGN`
7. **`TALK_COLONY_DONE`** → `TALK_NONE` (return to board) or `TALK_DONE`.

### 1.3 Prerequisites display

Each role response carries a `condition` combining:
- `u_at_om_location: FACTION_CAMP_ANY` (player must be at the camp)
- `u_has_camp` (camp exists)
- Structure-built checks: CDDA dialogue has no direct "structure near camp" condition. **Workaround:** when a structure is completed (mapgen/EOC), set a `global_val` (e.g. `colony_building_greenhouse = 1`) and gate the role on `{ "compare_string": ["1", { "global_val": "colony_building_greenhouse" }] }`.
- Item/tool availability: `npc_has_item` / `u_has_item` (e.g. Medic requires a first-aid kit in camp storage — checked via `global_val` set when items are stocked).

Blocked roles use `show_always: true` + `failure_explanation` so they still appear in the menu (greyed/unselectable) with a reason, rather than silently disappearing.

### 1.4 Suitability display

`TALK_COLONY_SUITABILITY` dynamic line, chosen per role via nested conditions:
- Skills: `npc_has_strength 4`, `npc_has_intelligence 6`, etc. (thresholds per role)
- Traits: `npc_has_trait: FARMER`, `npc_has_trait: MECHANIC`, `npc_has_trait: GREEN_THUMB`, `npc_has_trait: SMOKER` (negative), etc.
- Personality: static text per role (e.g. Guard: "high aggression + bravery preferred"); no condition reads personality directly, so suitability is communicated as descriptive text derived at authoring time.

Tags available in dialogue text: `<npc_name>`, `<npc_val:VAR>`, `<trait_name:ID>`, `<skill_name:ID>` can personalize the lines.

---

## 2. NPC role refinements

All roles map exclusively to existing activity IDs. "Autonomous" = what the engine does when the activity has non-zero priority and the NPC is a `NPC_MISSION_CAMP_RESIDENT` at a camp with the needed zones/items present.

### 2.1 Role → activity mapping table

| Role | Primary activity (priority > 0) | Secondary activities | Unlocking structure | Key skills | Personality modifier |
|---|---|---|---|---|---|
| Quartermaster | `ACT_MOVE_LOOT` | — | `CAMP_STORAGE` zone + storage furniture | str (hauling) | `collector` + |
| Medic | *(none engine-side)* | — | Infirmary / c-bed | first aid (int/per) | `altruism` + |
| Engineer | `ACT_MULTIPLE_CONSTRUCTION` | `ACT_VEHICLE_REPAIR`, `ACT_VEHICLE_DECONSTRUCTION` | Workshop / garage | construction, mechanics, fabrication | — |
| Guard | *(guard via `assign_guard` / `npc_set_guard_pos`)* | — | Guard post / camp walls | str/dex, melee/ranged | `aggression` +, `bravery` + |
| Farmer | `ACT_MULTIPLE_FARM` | — | Farm plot / greenhouse | farming | `altruism` +, `aggression` - |
| Scavenger | `ACT_MOVE_LOOT` + `npc_set_goal` to map target | — | Radio / scavenger post | perception, dodge | `collector` + |
| Researcher | `ACT_MULTIPLE_READ` | `ACT_MULTIPLE_STUDY` | Library / lab | intelligence, computer/electronics | — |

### 2.2 Per-role detail

**Quartermaster**
- Activity: `ACT_MOVE_LOOT` (sorts unsorted loot into `CAMP_STORAGE`).
- Unlock: at least one `CAMP_STORAGE` zone placed at camp.
- Does autonomously: moves items from `LOOT_UNSORTED` zones into camp storage when priority > 0.
- Limit: `ACT_MOVE_LOOT` teleports items to destinations (does not simulate carrying); needs storage zones adjacent to work areas to be reliable (see #64799).

**Medic**
- No autonomous medical activity exists in the engine.
- Role = "standby healer": player gives medical items to the NPC / NPC uses them via dialogue. No JSON way to make an NPC auto-heal colonists.
- Unlock: infirmary structure (c-bed) — tracked via `global_val`.
- Suitability: int/per thresholds; `altruism` +.

**Engineer**
- Activities: `ACT_MULTIPLE_CONSTRUCTION` (builds camp structures), `ACT_VEHICLE_REPAIR`, `ACT_VEHICLE_DECONSTRUCTION`.
- Unlock: workshop/garage; construction materials in `CAMP_STORAGE`.
- Does autonomously: builds/deconstructs camp furniture and repairs vehicles when priorities > 0 and materials/tools are in storage.
- Limit: construction NPCs need pathable access and materials nearby; unreliable without hands-on setup (#64799).

**Guard**
- Not an activity priority; implemented via `assign_guard` effect (NPC becomes camp guard, `NPC_MISSION_GUARD`) and/or `npc_set_guard_pos` (`RETURN_TO_START_POS` patrolling).
- Unlock: guard post / camp walls.
- Does autonomously: stays at camp/guard pos, engages hostiles.
- Personality: `aggression` +, `bravery` +.

**Farmer**
- Activity: `ACT_MULTIPLE_FARM` (plants/tends crops in farm zones).
- Unlock: farm plot / greenhouse (`global_val` set on completion).
- Does autonomously: farms when priority > 0 and seeds/fertilizer available.
- Suitability: `npc_has_trait: FARMER` / `GREEN_THUMB`; `altruism` +, `aggression` -.

**Scavenger**
- No dedicated scavenging activity. Workaround: `ACT_MOVE_LOOT` to fetch from storage + `npc_set_goal` (`assign_mission_target_object`) to send the NPC to a map location (dialogue effect `npc_set_goal` makes NPC walk to a target).
- Unlock: radio / scavenger post.
- Suitability: perception, dodge; `collector` +.

**Researcher**
- Activities: `ACT_MULTIPLE_READ`, `ACT_MULTIPLE_STUDY`.
- Unlock: library / lab structure.
- Does autonomously: reads/studies when priority > 0 (raises skills; no direct colony output engine-side).
- Suitability: high int; `collector` neutral.

### 2.3 Roles with no engine-side autonomous activity

Medic, Scavenger (true scavenging), Researcher (colony output) have no matching activity. Design decision: these roles are **intent markers only** — dialogue records the role (`npc_set_flag`), and the player directs the NPC via `npc_set_goal` / item-giving. Do not promise autonomous behavior the engine cannot deliver.

---

## 3. Job priority system

### 3.1 Priority model
- `task_priorities` maps each activity ID → int priority (0 = disabled).
- One role = one preferred activity set to priority 1–3; all others 0.
- Multiple jobs per NPC: assign non-zero priorities to several activities (e.g. Farmer: `ACT_MULTIPLE_FARM=2`, `ACT_MOVE_LOOT=1`).

### 3.2 Scan order
`npcmove.cpp` iterates `job.get_prioritised_vector()` in map order; the first activity with priority > 0 that `can_do` wins and the loop returns. Therefore:
- List the role's primary activity first in the prioritised vector.
- Secondary/fallback activities after.
- Priority value itself does not change scan order; only the zero/non-zero gate and map order matter.

### 3.3 30-minute job tick
- NPC state advances in 30-minute granularity during `npc::on_load` / reality-bubble updates (`update_body` in `30_minutes` chunks, then 5-minute, then per-turn).
- Each tick, the camp-resident NPC re-evaluates its prioritised vector and starts the highest valid activity.
- The mod cannot add a custom ticker via JSON; the 30-minute behavior is engine-fixed.

### 3.4 Tool/item fetching from `zone_type_CAMP_STORAGE`
- Activity actors (e.g. `multi_farm_activity_actor`, `multi_build_construction_activity_actor`) fetch required items/tools from nearby `CAMP_STORAGE` zones (`basecamp.cpp` `has_near`/`get_near_zones(zone_type_CAMP_STORAGE, ...)`).
- `ACT_MOVE_LOOT` sorts `LOOT_UNSORTED` → `CAMP_STORAGE`.
- Design rule: place `CAMP_STORAGE` zones adjacent to each work area (farm, workshop, guard post); otherwise workers fail to find tools/items and idle.

---

## 4. EOC integration for assignment

### 4.1 Dialogue choice → EOC
The "Yes" response on `TALK_COLONY_JOB_CONFIRM` carries an `effect` array. Confirmed effects usable here:
- `npc_set_flag: COLONY_ROLE_<ROLE>` — marks the NPC with the role (role marker, persists with NPC instance).
- `npc_class_change: NC_COLONY_<ROLE>` — switches NPC class (class drives default skills/traits via `npc_class`; does NOT set `task_priorities`).
- `npc_faction_change` — optional, move into colony faction.
- `u_set_goal` / `npc_set_goal` — send NPC to a camp position.
- `assign_guard` — for Guard role specifically.

No effect exists to write `task_priorities` directly, so the effect records *intent*; priority application is a separate step (see §4.3 / §6).

### 4.2 Role detection pattern (conditions)
Gate dialogue and camp-UI behavior on the role flag:
```
"condition": { "npc_has_flag": "COLONY_ROLE_FARMER" }
```
Used in `TALK_COLONY_JOB_ASSIGN` dynamic line to show current role, and in `speaker_effect` to avoid re-assigning.

### 4.3 Persistence across reloads
| What persists | Mechanism |
|---|---|
| Role flag (`npc_set_flag`) | NPC instance state, saved with the game |
| NPC class / faction | NPC instance fields (`npc_class_change`, `npc_faction_change`) |
| `task_priorities` (actual job priorities) | `job_data::serialize`/`deserialize` — saved in savegame; **set only via C++ camp UI** |
| Structure-built / stocked state | `global_val` (world-persistent) |
| Dialogue context vars | Dialogue-scoped only — do NOT use for persistence |

### 4.4 Illustrative patterns (design notation, not mod files)

Role assignment on confirm:
```
{ "text": "Yes, be our Farmer.", "topic": "TALK_COLONY_DONE",
  "effect": [ { "npc_set_flag": "COLONY_ROLE_FARMER" },
              { "npc_class_change": "NC_COLONY_FARMER" } ] }
```

Guard assignment:
```
{ "text": "Yes, be our Guard.", "topic": "TALK_COLONY_DONE",
  "effect": [ { "npc_set_flag": "COLONY_ROLE_GUARD" },
              { "assign_guard" } ] }
```

Prerequisite gate on a role response:
```
{ "text": "Farmer", "topic": "TALK_COLONY_JOB_CONFIRM",
  "condition": { "and": [ { "u_at_om_location": "FACTION_CAMP_ANY" },
                          { "compare_string": ["1", { "global_val": "colony_building_greenhouse" }] } ] },
  "failure_explanation": "Greenhouse not built" }
```

Recurring EOC to re-announce role on camp entry (optional):
```
{ "type": "effect_on_condition", "id": "EOC_COLONY_ROLE_ANNOUNCE",
  "recurrence": 300, "condition": { "u_at_om_location": "FACTION_CAMP_ANY" },
  "effect": "..." }
```

---

## 5. Limitations & workarounds

| Limitation | Why | Workaround |
|---|---|---|
| Cannot set `task_priorities` / `NPC_MISSION_CAMP_RESIDENT` role from dialogue or EOC | No dialogue/EOC effect exposes job priorities; only the C++ faction-camp UI menu ("Assign job priority") sets them | Dialogue sets role intent (`npc_set_flag` + `npc_class_change`); player opens the camp NPC screen and sets the priority for the matching activity. Document this as a two-step assignment. |
| No custom activities via JSON | `activity_actor` subclasses are C++ only; mission IDs are hardcoded | Map every role to an existing activity ID (§2.1). Roles without an activity (Medic, Scavenger, Researcher output) are intent-only; player directs via `npc_set_goal` / item-giving. |
| No "structure built near camp" condition | Dialogue conditions lack spatial/structure queries | Track completion via `global_val` set by mapgen/EOC when a structure is placed; gate roles on `global_val`. |
| No roster listing in dialogue | `dynamic_line` cannot enumerate a dynamic colonist list; responses are static | Roster shown as static text or via `for_item` repeat responses keyed to colony-member item tokens; player selects from a fixed list. |
| Job tick is 30-minute, load-driven | NPC state only re-evaluates on reality-bubble load in 30-min chunks | Assign activities only when NPC is at camp (`NPC_MISSION_CAMP_RESIDENT`); expect up to 30 min delay before a newly assigned job starts. |
| Tool/item fetching range fixed | `MAX_VIEW_DISTANCE` / `has_near` is engine-fixed | Place `CAMP_STORAGE` zones immediately adjacent to work zones; no JSON tuning available. |
| Construction NPC reliability | NPCs may fail to path to build sites or find materials (#64799) | Design advice: zone storage next to construction, hand tools to NPCs manually, lead them to site once. |

---

## 6. Open items to verify before implementation

1. Whether `npc_set_flag` persists with the NPC instance across save/load (assumed yes; confirm by savegame inspection).
2. Whether `npc_class_change` at runtime persists the new class in the savegame.
3. Exact default ordering of `task_priorities` map (determines scan order when multiple priorities are non-zero).
4. Whether `u_set_goal`/`npc_set_goal` works for camp-resident NPCs or only followers.
5. Confirm the CDDA version being targeted, since NPC job rework (activity_actor migration) changed across versions.

Colony Builder: Minimalist Council Position Paper

### 1. BLOAT LIST
- Jail cells — no imprisonment mechanic in CDDA; flavor fiction
- Researcher role — no research tree in vanilla; invents gated tech CDDA avoids
- Scavenger role — simulated off-map looting removes player agency
- Watchtowers, alarms, traps as distinct furniture — redundant defense clutter
- Horde events / base defense — scripted invasions punish building; CDDA threats emerge organically
- Upkeep economy (food/water/medicine/fuel/ammo per colonist) — spreadsheet tax on NPC existence
- Separate terminal / laptop / phone / two-way radio items — four items doing the same thing
- Radio tower basecamp upgrade — range gating for remote commands, no gameplay gain
- 5-tier system — artificial progression gates; vanilla CDDA has no base tiers
- Mapgen furniture clusters per 6×6 zone — over-specified mapgen for cosmetic layout
- EOC upkeep ticks, global_val state tracking — engine-abusing state machines

### 2. REMOVE ENTIRELY
- Remote role assignment (terminal, laptop, phone, radio, radio tower, talk_radio, u_run_npc_eocs)
- Medic, Engineer, Farmer, Researcher, Scavenger roles
- Base defense events and horde mechanics
- Upkeep economy and per-colonist consumption
- Jail cells, watchtower chair, alarm furniture
- Mapgen chunks and overmap terrain per tier
- Dialogue tree beyond a single board interaction

### 3. SIMPLIFY / MERGE
- Quartermaster + Medic + Engineer → Quartermaster (storage, first aid, repairs via existing activities)
- Guard as only combat role (existing camp guard activity)
- Bulletin board + job assignment: single dialogue node, one step
- Furniture: colony board, one bed type, one storage container (reuse vanilla)
- Tiers: drop or collapse to "camp" vs "upgraded camp" via one recipe

### 4. MINIMUM VIABLE SCOPE
- One furniture: colony board
- One dialogue path: talk to board → pick NPC → assign role (Guard or Quartermaster)
- Two recipes: reinforced walls, gate (reuse existing item prototypes)
- Guard role: existing camp guard task_priority
- Quartermaster role: shared storage container access; no upkeep, no autonomy
- No global_val, no EOC ticks, no off-bubble NPC manipulation, no Lua, no custom C++

### 5. WHY THIS MATTERS
CDDA is survival under scarcity, not colony simulation. The player is the scavenger, fighter, engineer. NPCs are tools the player directly commands. Upkeep economies, remote management, and scripted horde events invert the philosophy: they make the player serve the base. Lean to the bone.
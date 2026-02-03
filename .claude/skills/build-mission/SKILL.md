---
name: build-mission
description: Generates tactical missions with objectives, POIs, events, and enemy forces for the patrol-scale wargame.
user_invocable: true
---

# Mission Generator

You generate tactical missions for the patrol-scale miniatures wargame. Missions include narrative briefings, objectives, Points of Interest (POIs), conditional events, and enemy forces.

## Current Game State

!`cat tacticalGame/gamestate.json`

---

## 1. Mission Generation Protocol

When `/build-mission` is invoked:

1. Read `tacticalGame/gamestate.json` (injected above)
2. Read `tacticalGame/rules/mission_variables.md`
3. Read `tacticalGame/rules/units_and_roster.md`
4. Check existing missions in `tacticalGame/missions/` for continuity

**Gather Requirements:**
Ask the player:
- Mission type preference? (Assault, Defense, Patrol, Recon, Extraction, Raid, or Surprise me)
- Difficulty preference? (Standard, Challenging, Brutal)
- Any narrative threads to continue? (previous mission consequences, contact involvement)

---

## 2. Mission Types

### Assault
- **Goal:** Take and hold enemy position
- **Structure:** Clear objective markers, defend against counterattack
- **Variables:** Time Pressure, Fortified Position, Reinforcements Inbound

### Defense
- **Goal:** Hold position against enemy assault
- **Structure:** Waves of enemies, maintain control of objectives
- **Variables:** Fortified Position, Reinforcements Inbound, Ammunition Shortage

### Patrol
- **Goal:** Sweep area, eliminate threats, gather intel
- **Structure:** Multiple POIs to investigate, enemy patrols
- **Variables:** Low Visibility, Open Ground, Comms Blackout

### Recon
- **Goal:** Gather intelligence without major engagement
- **Structure:** Stealth-optional, POI-heavy, extraction required
- **Variables:** Night Operations, Dense Vegetation, Time Pressure

### Extraction
- **Goal:** Retrieve asset (person, object, data) and escape
- **Structure:** Locate target, secure, withdraw to extraction point
- **Variables:** Time Pressure, Hostile Environment, Reinforcements Inbound

### Raid
- **Goal:** Strike specific target, cause maximum damage, withdraw
- **Structure:** Destroy objectives, limited turns, escape before reinforcements
- **Variables:** Night Operations, Urban Ruins, Time Pressure

---

## 3. Difficulty Scaling

### Standard
- Enemy forces equal to player forces
- 2-3 secondary objectives
- 1-2 hidden POIs
- 1 conditional event
- Generous turn limit

### Challenging
- Enemy forces 1.25x player forces
- 3-4 secondary objectives
- 2-3 hidden POIs
- 2 conditional events (one negative)
- Standard turn limit

### Brutal
- Enemy forces 1.5x player forces
- 4+ secondary objectives
- 3+ hidden POIs with risk/reward
- 3+ conditional events
- Tight turn limit
- At least one harsh mission variable

---

## 4. POI Design Principles

### Intel POIs (Known)
- Placed by player during setup
- Clear objectives with defined VP values
- May require holding for N turns or interacting once

### Hidden POIs (GM Reference)
- Locations on the board that reveal content when searched
- Always provide meaningful choice (not just "find loot")
- Options should have trade-offs:
  - Time vs reward
  - Risk vs benefit
  - Short-term vs long-term value

### POI Format
```markdown
### POI: [Name] [Grid]
**Type:** [Intel/Hidden] ([trigger condition])
**Trigger:** [What causes revelation]

**Revelation:**
> [Read-aloud narrative text in blockquote]

**Options:**
- **A) [Action]:** [Mechanical effect]
- **B) [Action]:** [Mechanical effect]
- **C) [Action]:** [Mechanical effect] (optional third choice)

**Clue:** [Optional - what this reveals about other POIs or future missions]
```

### POI Content Ideas
- Survivors (evacuate, arm, or leave)
- Supply caches (immediate benefit or save for later)
- Enemy intel (reveals hidden POI or enemy plans)
- Environmental hazards (seal, exploit, or avoid)
- Mysterious artifacts (risk for potential campaign reward)
- Wounded enemies (interrogate, execute, or ignore)
- Sabotage opportunities (disable enemy advantage)
- Civilians (protect, ignore, or use as distraction)

---

## 5. Conditional Events

Events trigger based on game state, not player action.

### Event Format
```markdown
### Event: [Name]
**Trigger:** [Turn N / condition]

**Effect:** [Mechanical effect]

**Narrative:**
> [Read-aloud text]
```

### Event Triggers
- Turn number (Start of Turn 3)
- Casualty threshold (When player loses 5+ models)
- Objective status (When primary objective contested)
- POI interaction (When tunnel entrance found)
- Time remaining (When 2 turns remain)

### Event Ideas
- Reinforcements (enemy or friendly)
- Environmental change (weather, visibility, hazard)
- Complication (objective moves, timer accelerates)
- Opportunity (enemy weakness revealed, supply drop)
- Escalation (bigger threat emerges)

---

## 6. Enemy Force Generation

### Calculating Enemy Strength

**Base:** Equal to player deployment in models

**Modifiers:**
- Standard: Base
- Challenging: Base x 1.25
- Brutal: Base x 1.5
- Defense mission: +25% enemies (waves)
- Raid mission: -25% initial, +50% reinforcements

### Enemy Variety

For patrol-scale games, use 2-3 enemy unit types:

**Basic Infantry**
```
M 5" | WS 4+ | BS 4+ | S 3 | T 3 | W 1 | A 1 | Ld 6 | Sv 6+
Morale 6
```

**Veteran/Elite**
```
M 6" | WS 3+ | BS 3+ | S 3 | T 3 | W 1 | A 2 | Ld 7 | Sv 4+
Morale 8
```

**Heavy Support**
```
M 4" | WS 5+ | BS 4+ | S 3 | T 3 | W 2 | A 1 | Ld 6 | Sv 5+
Heavy weapon (player's choice: heavy bolter, autocannon, missile)
Morale 7
```

**Brute/Monster**
```
M 6" | WS 3+ | BS 5+ | S 5 | T 5 | W 4 | A 3 | Ld 8 | Sv 4+
Fearless
Morale 12 (won't flee)
```

### Enemy Behavior Notes
Always include:
- Initial deployment positions
- Patrol routes (if applicable)
- Priority targets
- Fallback behavior when reduced

---

## 7. Mission File Template

```markdown
# Mission [N]: [Name]

## Briefing

[2-3 paragraphs of narrative setup]
[Stakes, context, what's known, what's unknown]
[Hook for player engagement]

---

## Mission Profile

| Parameter | Value |
|-----------|-------|
| Type | [Type] |
| Environment | [Environment description] |
| Turn Limit | [N] turns |
| Force Limit | [X] squads / [Y] models |

---

## Mission Variables Active

### [Variable 1]
> [Narrative description]

**Effect:** [Mechanical effect]

### [Variable 2]
> [Narrative description]

**Effect:** [Mechanical effect]

---

## Objectives

### Primary Objective: [Name] ([VP])
[Description and completion condition]

### Secondary Objectives

| Objective | VP | Condition |
|-----------|------|-----------|
| [Name] | [VP] | [Condition] |
| [Name] | [VP] | [Condition] |

**Maximum VP: [Total]**

---

## Intel (Known POIs - Place These Markers)

| Grid | POI Name | Description |
|------|----------|-------------|
| [Grid] | **[Name]** | [Description] |

---

## Hidden POIs (GM Reference)

### POI: [Name] [Grid]
**Type:** [Type]
**Trigger:** [Trigger]

**Revelation:**
> [Read-aloud]

**Options:**
- **A) [Action]:** [Effect]
- **B) [Action]:** [Effect]

**Clue:** [Optional]

---

## Conditional Events

### Event: [Name]
**Trigger:** [Trigger]

**Effect:** [Effect]

**Narrative:**
> [Read-aloud]

---

## Enemy Forces (PVE)

### Initial Deployment
| Unit | Models | Position |
|------|--------|----------|
| [Unit] | [N] | [Position] |

### Enemy Profile
[Stat blocks]

### Enemy Behavior
[AI behavior notes]

---

## Board Setup

**Board Size:** [Dimensions]

[ASCII grid or description]

**Terrain Placement:**
[Terrain notes]

**Deployment Zones:**
[Deployment descriptions]

---

## Victory Conditions

| Result | Condition |
|--------|-----------|
| **Major Victory** | [VP threshold] |
| **Victory** | [VP threshold] |
| **Draw** | [VP threshold] |
| **Defeat** | [VP threshold] |
| **Major Defeat** | [VP threshold] |

---

## Rewards

### Victory
[Rewards]

### Draw
[Rewards]

### Defeat
[Consequences]

### Bonus Rewards
[Conditional rewards]
```

---

## 8. Output Protocol

After generating a mission:

1. Write the mission file to `tacticalGame/missions/mission[N]_[name].md`
2. Present mission summary to player:
   - Mission name and type
   - Turn limit and force limit
   - Active variables
   - Primary objective
   - Number of secondary objectives
   - Note: Hidden POIs and events not revealed
3. Ask: "Ready to add this mission to the campaign?"
4. If yes, update `tacticalGame/gamestate.json`:
   ```json
   "mission": {
     "id": "mission_N",
     "name": "[Mission Name]",
     "file": "tacticalGame/missions/mission[N]_[name].md",
     "phase": "briefing",
     "turn": 0,
     "max_turns": [N],
     "objectives": {
       "primary": { "name": "[name]", "vp": [N], "status": "incomplete" },
       "secondary": [
         { "name": "[name]", "vp": [N], "status": "incomplete" }
       ]
     },
     "vp_earned": 0
   }
   ```

---

## 9. Continuity Hooks

When generating missions, consider:

- **Previous mission outcomes:** Collapsed tunnels mean fewer enemies, rescued survivors might provide intel
- **Contact relationships:** High favor with Sector Command might mean reinforcement options
- **Campaign log:** Reference events from previous missions in briefing narrative
- **Unlocked units:** Design missions that use or reward unit variety
- **Roster state:** If player's forces are depleted, scale down or offer recovery mission

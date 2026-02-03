# Mission Variables

Environmental modifiers and special conditions that affect tactical operations.

---

## Environmental Variables

### Visibility Conditions

| Variable | Effect |
|----------|--------|
| **Clear** | No visibility modifiers |
| **Low Visibility** | -1 to hit beyond 12" |
| **Dense Fog** | -1 to hit beyond 6", no shooting beyond 18" |
| **Night Operations** | -1 to hit beyond 12", Scouts ignore this penalty |
| **Dust Storm** | -1 to hit beyond 12", vehicles -2 to hit |

### Terrain Conditions

| Variable | Effect |
|----------|--------|
| **Open Ground** | Standard movement, light cover rare |
| **Urban Ruins** | Heavy cover abundant, +1 to charges |
| **Tight Quarters** | Vehicles cannot deploy, +1 to charge rolls |
| **Dense Vegetation** | -1 to shooting beyond 12", +1 to saves in area terrain |
| **Hazardous Terrain** | Models moving through marked areas take mortal wound on 1 |
| **Fortified Position** | Defenders in buildings gain +1 save |

### Operational Conditions

| Variable | Effect |
|----------|--------|
| **Time Pressure** | Fixed turn limit, no extensions |
| **Reinforcements Inbound** | Enemy reinforcements arrive on Turn X |
| **Ammunition Shortage** | Re-roll successful wound rolls of 6 (limited ammo) |
| **Comms Blackout** | Commander can only issue 1 order per turn |
| **Hostile Environment** | At end of each turn, each unit takes 1 mortal wound on roll of 6 |

---

## Combining Variables

Missions typically have 1-3 active variables. Stack effects as follows:

**Example: Night Raid in Urban Ruins**
- Night Operations: -1 to hit beyond 12"
- Urban Ruins: Heavy cover abundant, +1 to charges
- Combined: Close-quarters combat favored, shooting diminished

**Example: Desert Patrol**
- Dust Storm: -1 to hit beyond 12", vehicles -2
- Open Ground: Light cover rare
- Time Pressure: 6 turn limit
- Combined: Fast, brutal engagement with limited shooting

---

## Variable Descriptions for Briefings

Use these narrative descriptions when briefing missions:

### Clear
> Standard atmospheric conditions. All weapons and equipment function normally.

### Low Visibility
> Smoke, haze, or atmospheric interference reduces visibility. Targets beyond 12" are harder to acquire.

### Dense Fog
> Thick fog blankets the area. Engagements will be close-range only.

### Night Operations
> Operating under cover of darkness. Limited visibility favors close assault. Scouts trained for night ops are unaffected.

### Dust Storm
> A wall of abrasive particulate sweeps the battlefield. Visual acquisition severely impaired. Vehicle sensors especially affected.

### Open Ground
> Sparse cover across the operational area. Maneuvering units will be exposed.

### Urban Ruins
> Collapsed structures and debris fields dominate the landscape. Expect close-quarters fighting. Abundant hard cover available.

### Tight Quarters
> Confined operational space. Vehicles cannot be deployed. Expect hand-to-hand combat.

### Dense Vegetation
> Thick foliage limits sight lines. Units in vegetation difficult to target but also struggle to engage at range.

### Hazardous Terrain
> Areas marked as hazardous contain environmental dangers—radiation, chemical spills, or unstable ground. Move through at your own risk.

### Fortified Position
> Enemy has prepared defensive positions. Expect reinforced cover and prepared kill zones.

### Time Pressure
> Operational window is limited. Complete objectives within the turn limit—no extensions possible.

### Reinforcements Inbound
> Intelligence indicates enemy reinforcements en route. Expect additional hostiles mid-engagement.

### Ammunition Shortage
> Supply lines are strained. Conserve ammunition—resupply is not available.

### Comms Blackout
> Electronic interference disrupting communications. Command coordination severely limited.

### Hostile Environment
> Ambient environmental hazards present—radiation, toxic atmosphere, or extreme temperatures. Sustained exposure is dangerous.

---

## Variable Selection by Mission Type

### Assault Missions
Recommended: Time Pressure, Fortified Position, Reinforcements Inbound

### Defense Missions
Recommended: Fortified Position, Reinforcements Inbound, Ammunition Shortage

### Patrol Missions
Recommended: Low Visibility, Open Ground or Dense Vegetation, Comms Blackout

### Recon Missions
Recommended: Night Operations, Dense Vegetation, Time Pressure

### Extraction Missions
Recommended: Time Pressure, Hostile Environment, Reinforcements Inbound

### Raid Missions
Recommended: Night Operations, Urban Ruins, Time Pressure

---

## Custom Variables

Create mission-specific variables for unique scenarios:

```
### [Variable Name]
**Trigger:** [When it activates - start of game, specific turn, condition]
**Effect:** [Mechanical effect]
**Narrative:** [Brief description for briefing]
```

**Example:**
```
### Orbital Bombardment Imminent
**Trigger:** Start of Turn 5
**Effect:** All units in the open take d3 mortal wounds. Cover provides protection.
**Narrative:** Orbital strike incoming. Get to cover or be caught in the blast.
```

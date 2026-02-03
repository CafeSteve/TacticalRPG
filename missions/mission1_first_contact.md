# Mission 1: First Contact

## Briefing

Command has received fragmented distress signals from Outpost Theta-7, a forward observation post in the Kaelis Expanse. The outpost went silent 72 hours ago during a routine survey mission. Your patrol is the closest unit capable of response.

Intelligence is sparse. The last transmission mentioned "contacts emerging from the structure" before cutting to static. Expect hostiles. Your primary objective is to secure the outpost's data core—it contains critical survey data that cannot fall into enemy hands.

This is your first deployment. Stay sharp, stay together, and bring everyone home.

---

## Mission Profile

| Parameter | Value |
|-----------|-------|
| Type | Search and Secure |
| Environment | Frontier Outpost (Urban Ruins) |
| Turn Limit | 6 turns |
| Force Limit | 2 squads (20 models max) |

---

## Mission Variables Active

### Urban Ruins
> Collapsed structures and debris fields dominate the landscape. Expect close-quarters fighting. Abundant hard cover available.

**Effect:** Heavy cover abundant, +1 to charge rolls

### Low Visibility
> Smoke from damaged equipment and dust from collapsed structures reduces visibility.

**Effect:** -1 to hit beyond 12"

---

## Objectives

### Primary Objective: Secure the Data Core (15 VP)
The outpost's data core is located in the Command Bunker at the center of the complex. A unit must hold the Command Bunker (Objective 1) at the end of the game with no enemy units contesting.

### Secondary Objectives

| Objective | VP | Condition |
|-----------|------|-----------|
| Survey the Perimeter | 5 VP | Have a unit within 6" of each board edge at any point during the game |
| No One Left Behind | 5 VP | End the game with no units destroyed |
| Clear the Complex | 5 VP | Eliminate all enemy units |

**Maximum VP: 30**

---

## Intel (Known POIs - Place These Markers)

| Grid | POI Name | Description |
|------|----------|-------------|
| Center | **Objective 1: Command Bunker** | Reinforced structure containing the data core. Primary objective. |
| B4 | **Intel Marker: Supply Cache** | Pre-positioned emergency supplies. Search to claim. |
| E6 | **Intel Marker: Comm Relay** | Secondary communications array. May provide tactical advantage. |

---

## Hidden POIs (GM Reference)

### POI: Survivor Hideout [C2]
**Type:** Hidden (building search)
**Trigger:** Unit enters the ruined barracks at C2 and spends a Move action to search

**Revelation:**
> Behind a collapsed wall, you find two survivors from the outpost garrison—wounded but alive. They've been hiding here since the attack. One of them, Corporal Vance, can still hold a weapon.

**Options:**
- **A) Evacuate Immediately:** Escort survivors to your deployment zone. +3 VP. Escorting unit moves at half speed and cannot Run.
- **B) Arm the Corporal:** Vance joins the searching unit as an additional model (Lasgun, same statline as trooper). Survivors wait here for extraction after the mission.
- **C) Leave Them:** "We'll be back for you." No immediate effect.

**Clue:** Corporal Vance reports: "They came from underground—there's some kind of tunnel entrance in the storage building."
→ Reveals existence of POI at D5

---

### POI: Tunnel Entrance [D5]
**Type:** Hidden (building search)
**Trigger:** Unit enters storage building at D5 and searches, OR receives clue from Survivors

**Revelation:**
> A section of floor has collapsed, revealing a rough-hewn tunnel descending into darkness. This is how they got in. The tunnel is too unstable for your forces to explore, but you could collapse it.

**Options:**
- **A) Collapse the Tunnel:** Spend one turn (unit cannot move or shoot). Enemy reinforcements that would arrive this mission do not appear. The tunnel is sealed.
- **B) Set a Trap:** Unit with grenades can booby-trap the entrance. Next enemy unit to emerge takes d6 mortal wounds.
- **C) Leave It:** The tunnel remains open. (No immediate effect, but see Conditional Event below.)

---

### POI: Officer's Quarters [B6]
**Type:** Hidden (building search)
**Trigger:** Unit enters and searches the officer's quarters

**Revelation:**
> The quarters have been ransacked, but you find the outpost commander's personal log slate beneath an overturned desk. The final entry reads: "Survey team found something in the ruins. Something old. They brought it back. That was a mistake."

**Options:**
- **A) Take the Log:** +2 VP, adds narrative clue for future missions.
- **B) Leave It:** No effect.

---

## Conditional Events

### Event: Underground Reinforcements
**Trigger:** Start of Turn 4 (if Tunnel Entrance not collapsed)

**Effect:** d6 additional enemy models emerge from the Tunnel Entrance (D5) and may act this turn.

**Narrative:**
> A scraping sound echoes from the storage building. More hostiles are emerging from the tunnel below.

---

### Event: Smoke Clears
**Trigger:** Start of Turn 5

**Effect:** Low Visibility modifier ends. Normal shooting ranges apply for remainder of mission.

**Narrative:**
> The wind picks up, dispersing the smoke and dust. Visibility improves across the complex.

---

## Enemy Forces (PVE)

### Initial Deployment
Deploy the following enemy forces before the game begins:

| Unit | Models | Position |
|------|--------|----------|
| Hostile Squad Alpha | 5 | Within 6" of Command Bunker |
| Hostile Squad Beta | 5 | B3 (near supply cache) |

### Enemy Profile
```
UNIT: Hostile Infantry
M   WS  BS  S   T   W   A   Ld  Sv
5"  4+  4+  3   3   1   1   6   6+

Weapons: Autogun (24" Rapid Fire 1, S3, AP0, D1)
Keywords: INFANTRY
Morale: 6 (flee on roll over 6)
```

### Enemy Behavior
- Squad Alpha holds the Command Bunker, taking cover inside
- Squad Beta patrols between B3 and B5
- Enemies prioritize the closest visible target
- If reduced to 2 or fewer models, enemy squads fall back toward Command Bunker

---

## Board Setup

**Board Size:** 4' x 4' (or 3' x 3' for smaller games)

```
      1    2    3    4    5    6
   +----+----+----+----+----+----+
 A |    |    |    |    |    |    |   ← Your Deployment Zone
   +----+----+----+----+----+----+
 B |    | [C2]   | [B4]|    | [B6]|   C2=Barracks, B4=Supply, B6=Officer
   +----+----+----+----+----+----+
 C |    |    |    |    |    |    |
   +----+----+----+----+----+----+
 D |    |    |    | [OBJ] | [D5]|    |   OBJ=Command Bunker, D5=Storage
   +----+----+----+----+----+----+
 E |    |    |    |    |    | [E6]|   E6=Comm Relay
   +----+----+----+----+----+----+
 F |    |    |    |    |    |    |   ← Enemy Deployment Zone
   +----+----+----+----+----+----+
```

**Terrain Placement:**
- Command Bunker (center): Large ruin, heavy cover
- At least 4-6 additional ruined building pieces scattered across the board
- Debris/crater markers for light cover between buildings
- No clear fire lanes longer than 18"

**Your Deployment Zone:** Row A (6" from your board edge)
**Enemy Deployment Zone:** As specified per unit

---

## Victory Conditions

| Result | Condition |
|--------|-----------|
| **Major Victory** | 25+ VP |
| **Victory** | 20-24 VP |
| **Draw** | 15-19 VP |
| **Defeat** | 10-14 VP |
| **Major Defeat** | <10 VP |

---

## Rewards

### Victory (20+ VP)
- +5 Infantry Reinforcement Points
- +1 Favor with Sector Command
- Unlock: Scout Squad available for requisition

### Draw (15-19 VP)
- +3 Infantry Reinforcement Points
- Sector Command disposition unchanged

### Defeat (<15 VP)
- +1 Infantry Reinforcement Point (combat experience)
- -1 Favor with Sector Command

### Bonus Rewards
- If Officer's Log recovered: Narrative clue for Mission 2
- If Survivors evacuated: +1 Favor with Sector Command
- If Tunnel collapsed: Mission 2 starts with fewer enemies

# Core Rules

Essential mechanics for the tactical miniatures wargame: movement, shooting, melee, and morale.

---

## Game Scale

**Patrol Scale:** 2-5 squads, 20-50 models total
**Measurement:** Use inches (") for all distances
**Dice:** Six-sided dice (d6) for all rolls

---

## Turn Sequence

Each game turn follows this sequence:

### 1. Command Phase
- Issue orders
- Activate abilities
- Resolve start-of-turn effects

### 2. Movement Phase
- Move units up to their Movement (M) characteristic
- Declare charges (but resolve in Charge Phase)
- Advance: Add d6" to movement, but cannot shoot or charge this turn

### 3. Shooting Phase
- Select shooting unit
- Choose targets (must be visible, in range)
- Resolve attacks (see Shooting Resolution)
- Remove casualties

### 4. Charge Phase
- Declare charge targets (must be within 12")
- Roll 2d6 for charge distance
- If distance reached, move into base contact
- Failed charges: unit doesn't move

### 5. Fight Phase
- Units in melee fight in initiative order
- Resolve melee attacks (see Melee Resolution)
- Pile in / consolidate moves (3" toward nearest enemy)

### 6. Morale Phase
- Units that lost models this turn test morale
- Roll d6 + casualties this phase
- Compare to Leadership (Ld)
- Excess over Ld = additional models flee

---

## Unit Characteristics

| Stat | Name | Description |
|------|------|-------------|
| M | Movement | Distance in inches unit can move |
| WS | Weapon Skill | Roll needed to hit in melee (e.g., 4+ means 4 or higher) |
| BS | Ballistic Skill | Roll needed to hit when shooting |
| S | Strength | Used to determine wounds in combat |
| T | Toughness | Resistance to being wounded |
| W | Wounds | Damage a single model can take |
| A | Attacks | Number of melee attacks per model |
| Ld | Leadership | Resistance to morale effects |
| Sv | Save | Armor save roll (e.g., 5+ means 5 or higher saves) |

---

## Shooting Resolution

1. **Select Shooting Unit**
   - Unit must not have Advanced this turn
   - Unit must not be in melee

2. **Choose Targets**
   - Target must be visible to at least one model
   - Target must be within weapon range
   - All attacks from a unit must target the same enemy unit

3. **Roll to Hit**
   - Roll d6 pool (one per shot from weapon profile)
   - Compare to Ballistic Skill (BS)
   - BS 4+ means rolls of 4, 5, or 6 hit

4. **Roll to Wound**
   - Compare Strength (S) vs Toughness (T)
   - Use the Wound Chart below

5. **Allocate Wounds & Roll Saves**
   - Defender allocates wounds to models
   - Roll Save (Sv) for each wound
   - Apply Armor Penetration (AP) modifier to save
   - Failed saves = damage applied

6. **Remove Casualties**
   - Models reduced to 0 wounds are removed

### Wound Chart

| S vs T | Roll Needed |
|--------|-------------|
| S is double T or more | 2+ |
| S is greater than T | 3+ |
| S equals T | 4+ |
| S is less than T | 5+ |
| S is half T or less | 6+ |

---

## Melee Resolution

1. **Charge Move**
   - Roll 2d6" for charge distance
   - Must reach base contact with target
   - Failed charge = no movement

2. **Fight in Initiative Order**
   - Charging units fight first
   - Then alternate: defender, attacker, etc.
   - Within a unit, all models attack together

3. **Roll to Hit**
   - Roll d6 pool (one per Attack characteristic)
   - Compare to Weapon Skill (WS)
   - WS 3+ means rolls of 3, 4, 5, or 6 hit

4. **Roll to Wound**
   - Compare Strength (S) vs Toughness (T)
   - Use the Wound Chart above

5. **Allocate Wounds & Roll Saves**
   - Same as shooting

6. **Pile In / Consolidate**
   - After fighting, models can move 3" toward nearest enemy

---

## Morale

When a unit loses models during a phase:

1. Roll d6
2. Add number of models lost this phase
3. Compare to Leadership (Ld)
4. If total exceeds Ld, additional models flee equal to the difference

**Example:** Unit with Ld 7 loses 3 models. Roll d6 = 5. Total = 8. Exceeds Ld by 1, so 1 additional model flees.

### Morale Modifiers

| Condition | Effect |
|-----------|--------|
| FEARLESS keyword | Auto-pass morale |
| Near CHARACTER | May use Character's Ld |
| Half strength or below | -1 to Ld |

---

## Weapon Types

| Type | Description |
|------|-------------|
| Rapid Fire X | Fire X shots at half range, or X shots if stationary at full range |
| Assault X | Fire X shots, can shoot after Advancing (at -1 to hit) |
| Heavy X | Fire X shots, -1 to hit if moved this turn |
| Pistol X | Fire X shots, can shoot in melee at engaged enemy |
| Melee | Used in Fight phase only |
| Grenade X | One model per unit can throw, X shots |

---

## Weapon Profile Format

```
[Name] | Range | Type | S | AP | D
```

| Field | Description |
|-------|-------------|
| Range | Maximum distance in inches |
| Type | Weapon type and number of shots |
| S | Strength of the weapon |
| AP | Armor Penetration (modifier to save roll) |
| D | Damage per successful wound |

**Example:**
```
Lasgun | 24" | Rapid Fire 1 | 3 | 0 | 1
```

---

## Cover

Models in cover gain bonuses to their save:

| Cover Type | Bonus |
|------------|-------|
| Light cover (craters, debris) | +1 to Sv |
| Heavy cover (ruins, barricades) | +2 to Sv |
| Fortified (bunkers) | +3 to Sv |

---

## Keywords

Keywords define unit capabilities and interactions:

| Keyword | Effect |
|---------|--------|
| INFANTRY | Can use cover normally, climb terrain |
| VEHICLE | Cannot gain cover from light terrain |
| CHARACTER | Can issue orders, targeted last if near units |
| FLY | Ignore terrain when moving, can fall back and shoot |
| FEARLESS | Auto-pass morale tests |
| CORE | Can benefit from commander abilities |

---

## Orders

During the Command Phase, the Commander may issue orders to CORE units:

| Order | Effect |
|-------|--------|
| Take Aim | +1 to hit when shooting this turn |
| Move, Move, Move | +d6" to movement, cannot shoot |
| Fix Bayonets | +1 to charge rolls |
| Hold the Line | Re-roll morale tests this turn |

**Limit:** Commander can issue orders equal to their Leadership characteristic per turn.

---

## Reference: Common Rolls

| Situation | Roll |
|-----------|------|
| Hit (shooting) | d6 >= BS |
| Hit (melee) | d6 >= WS |
| Wound (S = T) | d6 >= 4 |
| Save | d6 >= Sv (minus AP) |
| Morale | d6 + casualties <= Ld |
| Charge distance | 2d6 inches |

# Quick Reference

Player cheat sheet for the tactical miniatures wargame.

---

## Turn Sequence

1. **Command Phase** - Orders and abilities
2. **Movement Phase** - Move units (Advance: +d6", no shooting)
3. **Shooting Phase** - Ranged attacks
4. **Charge Phase** - Roll 2d6 for charge distance
5. **Fight Phase** - Melee combat
6. **Morale Phase** - Test units that took casualties

---

## Core Rolls

| Roll | Formula |
|------|---------|
| **Hit (Shooting)** | d6 >= BS (e.g., BS 4+ needs 4, 5, or 6) |
| **Hit (Melee)** | d6 >= WS |
| **Wound** | d6 >= target from Wound Chart |
| **Save** | d6 >= Sv (modified by AP) |
| **Morale** | d6 + casualties <= Ld |
| **Charge** | 2d6" (must reach target) |

---

## Wound Chart

| Strength vs Toughness | Roll Needed |
|-----------------------|-------------|
| S >= 2x T | 2+ |
| S > T | 3+ |
| S = T | 4+ |
| S < T | 5+ |
| S <= T/2 | 6+ |

---

## Weapon Types

| Type | Effect |
|------|--------|
| **Rapid Fire X** | X shots at half range, X if stationary at full range |
| **Assault X** | X shots, can shoot after Advancing (-1 hit) |
| **Heavy X** | X shots, -1 hit if moved |
| **Pistol X** | X shots, can shoot in melee |
| **Melee** | Fight phase only |
| **Grenade X** | One model per unit, X shots |

---

## Cover

| Type | Save Bonus |
|------|------------|
| Light (craters, debris) | +1 |
| Heavy (ruins, barricades) | +2 |
| Fortified (bunkers) | +3 |

---

## Commander Orders

Issue up to [Leadership] orders per Command Phase to CORE units:

| Order | Effect |
|-------|--------|
| **Take Aim** | +1 to hit (shooting) |
| **Move, Move, Move** | +d6" movement, no shooting |
| **Fix Bayonets** | +1 to charge rolls |
| **Hold the Line** | Re-roll morale tests |

---

## Morale

When unit takes casualties:
1. Roll d6
2. Add casualties taken this phase
3. Compare to Leadership (Ld)
4. Excess = additional models flee

**Auto-pass:** FEARLESS keyword

---

## Unit Status

| Status | Strength | Can Deploy? |
|--------|----------|-------------|
| Operational | 50%+ | Yes |
| Damaged | 25-49% | Yes (reduced) |
| Recovering | 1-24% | No (1 mission) |
| Destroyed | 0% | Removed |

---

## Mission Results

| Result | VP Threshold |
|--------|--------------|
| Major Victory | 75%+ |
| Victory | 60-74% |
| Draw | 40-59% |
| Defeat | 25-39% |
| Major Defeat | <25% |

---

## Reinforcement Costs

### Restore Casualties
| Type | Cost |
|------|------|
| Infantry | 1 Infantry/model |
| Veteran/Scout | 2 Specialist/model |
| Heavy Weapon | 2 Specialist/wound |
| Vehicle | 3 Heavy/wound |

### New Units
| Unit | Cost |
|------|------|
| Infantry Squad (10) | 10 Infantry |
| Veteran Squad (5) | 10 Specialist |
| Scout Squad (5) | 10 Specialist |
| Heavy Weapons Team | 4 Specialist |
| Armored Sentinel | 12 Heavy |

---

## Starting Unit Stats

### Infantry Squad
```
M:6" WS:4+ BS:4+ S:3 T:3 W:1 A:1 Ld:7 Sv:5+
Lasgun: 24" Rapid Fire 1, S3, AP0, D1
```

---

## Report Triggers (When to Call GM)

During Standby Mode, report when:
- Unit takes casualties
- Objective claimed/contested
- Unit enters/searches a POI
- Morale check needed
- Turn advances (for conditional events)
- Mission ends

---

## Keywords Reference

| Keyword | Effect |
|---------|--------|
| INFANTRY | Normal cover, can climb |
| VEHICLE | No cover from light terrain |
| CHARACTER | Orders, targeted last |
| FLY | Ignore terrain, fall back and shoot |
| FEARLESS | Auto-pass morale |
| CORE | Benefits from Commander abilities |

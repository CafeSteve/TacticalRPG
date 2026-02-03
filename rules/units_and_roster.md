# Units and Roster

Unit types, stat blocks, and army roster management.

---

## Unit Stat Block Format

```
UNIT: [Name]
M   WS  BS  S   T   W   A   Ld  Sv
[values across]

Models: [current]/[max]
Weapons: [weapon profiles]
Abilities: [special rules]
Keywords: [INFANTRY, CORE, etc.]
```

---

## Weapon Profile Format

```
[Name] | Range | Type | S | AP | D
```

---

## Starting Units

### Infantry Squad

Standard line infantry. Versatile, numerous, expendable.

```
UNIT: Infantry Squad
M   WS  BS  S   T   W   A   Ld  Sv
6"  4+  4+  3   3   1   1   7   5+

Models: 10/10
Weapons:
  Lasgun        | 24" | Rapid Fire 1 | 3 | 0  | 1
  Chainsword    | -   | Melee        | +1| -1 | 1
  (Sergeant only: swap Lasgun for Chainsword + Laspistol)
  Laspistol     | 12" | Pistol 1     | 3 | 0  | 1

Abilities:
  - Voice of Command: Can receive orders from Commander

Keywords: INFANTRY, CORE
```

---

## Unlockable Units

Units become available through campaign progression, mission rewards, or contact favor.

### Veteran Squad

Hardened survivors with improved accuracy and leadership.

```
UNIT: Veteran Squad
M   WS  BS  S   T   W   A   Ld  Sv
6"  4+  3+  3   3   1   2   8   4+

Models: 5/5
Weapons:
  Lasgun        | 24" | Rapid Fire 1 | 3 | 0  | 1
  Chainsword    | -   | Melee        | +1| -1 | 1

Abilities:
  - Veterans of the Long War: Re-roll 1s to hit
  - Voice of Command: Can receive orders

Keywords: INFANTRY, CORE, VETERAN
```

**Unlock:** Complete 3 missions with same Infantry Squad at 50%+ strength

---

### Heavy Weapons Team

Two-model teams operating crew-served weapons.

```
UNIT: Heavy Weapons Team
M   WS  BS  S   T   W   A   Ld  Sv
4"  5+  4+  3   3   2   1   6   5+

Models: 2/2 (operates as single unit)
Weapons (choose one):
  Heavy Bolter  | 36" | Heavy 3      | 5 | -1 | 2
  Autocannon    | 48" | Heavy 2      | 7 | -2 | 2
  Missile Launcher | 48" | Heavy 1   | 8 | -3 | d6 (or Frag: 24" Heavy d6, S4, AP0, D1)

Abilities:
  - Brace: Does not suffer Heavy penalty if stationary

Keywords: INFANTRY, HEAVY
```

**Unlock:** Secure heavy weapons cache objective OR purchase from Sector Command (requires Favor 3+)

---

### Scout Squad

Fast-moving reconnaissance specialists.

```
UNIT: Scout Squad
M   WS  BS  S   T   W   A   Ld  Sv
7"  4+  3+  3   3   1   1   7   4+

Models: 5/5
Weapons:
  Sniper Rifle  | 36" | Heavy 1      | 4 | -1 | d3 (6+ to wound = mortal wound)
  Combat Knife  | -   | Melee        | +0| 0  | 1

Abilities:
  - Infiltrate: May deploy anywhere on board more than 9" from enemy
  - Camo Cloaks: +1 to Sv in cover

Keywords: INFANTRY, SCOUT
```

**Unlock:** Complete a reconnaissance-type mission with Major Victory

---

### Armored Sentinel

Light walker providing mobile fire support.

```
UNIT: Armored Sentinel
M   WS  BS  S   T   W   A   Ld  Sv
8"  5+  4+  5   6   6   2   7   3+

Models: 1/1
Weapons (choose one):
  Multilaser    | 36" | Heavy 3      | 6 | 0  | 1
  Lascannon     | 48" | Heavy 1      | 9 | -3 | d6
  Plasma Cannon | 36" | Heavy d3     | 7 | -3 | 2

Abilities:
  - Walker: Does not suffer Heavy penalty when moving
  - Explodes: On destruction, roll d6. On 6, models within 3" take d3 mortal wounds.

Keywords: VEHICLE, WALKER
```

**Unlock:** Complete 5 missions OR purchase from Sector Command (requires Favor 5+)

---

## Specialist Upgrades

Infantry Squads may take one specialist upgrade:

| Upgrade | Effect | Cost |
|---------|--------|------|
| Vox Caster | +6" range for receiving orders | 1 Specialist Point |
| Medi-pack | One model can heal d3 wounds/turn to friendly unit | 1 Specialist Point |
| Regimental Standard | +1 Ld to friendly units within 6" | 1 Specialist Point |
| Special Weapon: Plasma Gun | 24" Rapid Fire 1, S7, AP-3, D2 | 1 Specialist Point |
| Special Weapon: Meltagun | 12" Assault 1, S8, AP-4, Dd6 (d6+2 at half range) | 1 Specialist Point |
| Special Weapon: Flamer | 12" Assault d6, S4, AP0, D1, auto-hits | 1 Specialist Point |

---

## Roster Management

### Unit Status

| Status | Meaning |
|--------|---------|
| operational | Ready for deployment |
| damaged | Has casualties, can deploy at reduced strength |
| recovering | Cannot deploy this mission, healing |
| destroyed | Removed from roster, must rebuild |

### Casualty Tracking

After each mission:
1. Record models lost per unit
2. Units at 0 models become "destroyed"
3. Units at 1-49% strength become "recovering" (one mission)
4. Units at 50%+ can deploy immediately

### Rebuilding Units

- Spend Reinforcement Points to restore models
- Infantry: 1 point per model
- Specialists: 2 points per model
- Vehicles: 3 points per wound

---

## Adding New Units

When a new unit type is unlocked:
1. Add to `available_unit_types` in gamestate
2. Unit starts at 0 models
3. Spend Reinforcement Points to build

**New Unit Costs:**
- Infantry Squad: 10 Infantry Points
- Veteran Squad: 10 Specialist Points
- Heavy Weapons Team: 4 Specialist Points
- Scout Squad: 10 Specialist Points
- Armored Sentinel: 12 Heavy Points

# Campaign Rules

Reinforcement mechanics, unit progression, and long-term campaign management.

---

## Campaign Structure

The campaign consists of linked missions. Each mission's outcome affects:
- Available reinforcements
- Contact relationships
- Unit experience and unlocks
- Narrative developments

---

## Reinforcement System

### Reinforcement Points

Earned after each mission based on performance:

| Mission Result | Infantry | Specialist | Heavy |
|----------------|----------|------------|-------|
| Major Victory | 8 | 4 | 2 |
| Victory | 5 | 2 | 1 |
| Draw | 3 | 1 | 0 |
| Defeat | 1 | 0 | 0 |
| Major Defeat | 0 | 0 | 0 |

### Spending Reinforcement Points

**Restoring Casualties:**
| Unit Type | Cost per Model |
|-----------|----------------|
| Infantry | 1 Infantry Point |
| Veteran | 2 Specialist Points |
| Scout | 2 Specialist Points |
| Heavy Weapons Team | 2 Specialist Points per wound |
| Vehicle | 3 Heavy Points per wound |

**Recruiting New Units:**
| Unit | Cost | Requires |
|------|------|----------|
| Infantry Squad (10) | 10 Infantry | Always available |
| Veteran Squad (5) | 10 Specialist | Unit type unlocked |
| Scout Squad (5) | 10 Specialist | Unit type unlocked |
| Heavy Weapons Team (2) | 4 Specialist | Unit type unlocked |
| Armored Sentinel (1) | 12 Heavy | Unit type unlocked |

### Reinforcement Phase Timing

Reinforcement spending occurs:
1. After mission end protocol completes
2. Before next mission briefing
3. Player chooses how to allocate points

Unspent points carry over between missions.

---

## Unit Progression

### Experience Tracking

Units gain experience through battle:

| Achievement | XP Gained |
|-------------|-----------|
| Participated in mission | +1 XP |
| Destroyed enemy unit | +1 XP |
| Completed primary objective | +1 XP |
| Completed secondary objective | +1 XP (each) |
| Survived at 50%+ strength | +1 XP |

### Veteran Promotion

When an Infantry Squad reaches **10 XP**, it may be promoted:

**Option A: Become Veterans**
- Convert to Veteran Squad (5 models)
- Improved stats (BS 3+, A 2, Sv 4+)
- Gains "Veterans of the Long War" ability
- Costs 5 Specialist Points to complete conversion

**Option B: Elite Training**
- Remains Infantry Squad
- Gains one specialist upgrade for free
- +1 Ld permanently

### Named Characters

Units that achieve exceptional feats may gain named characters:

**Promotion Triggers:**
- Last survivor of a destroyed unit (becomes Sole Survivor)
- Holds objective alone against 3+ enemies (becomes Stalwart)
- Destroys 5+ enemy models in one mission (becomes Ace)

**Named Character Bonus:**
- +1 to one characteristic (player's choice: WS, BS, W, A, or Ld)
- Model is tracked individually
- If killed, character is lost permanently

---

## Contact System

### Contacts

Contacts provide benefits based on favor level:

**Sector Command** (Starting Contact)
- Provides: Infantry reinforcements
- Favor 0: Standard reinforcement rates
- Favor 3+: +1 Infantry Point per mission
- Favor 5+: Access to Heavy Weapons Teams
- Favor 8+: Priority extraction available (escape defeat consequences once)

### Earning Favor

| Action | Favor Change |
|--------|--------------|
| Victory | +1 |
| Major Victory | +2 |
| Complete special request | +1 to +3 |
| Defeat | -1 |
| Major Defeat | -2 |
| Abandon mission | -3 |

### Losing Favor

Favor can go negative. At -3 or below with any contact:
- Contact becomes unavailable
- Associated benefits lost
- May become hostile in future missions

### New Contacts

Contacts may be discovered through:
- Mission rewards
- POI discoveries
- Campaign events

**Contact Template:**
```
[Contact Name]
- Provides: [Available benefits]
- Favor 0: [Base benefit]
- Favor 3+: [Improved benefit]
- Favor 5+: [Advanced benefit]
```

---

## Unit Status and Recovery

### Status Definitions

| Status | Meaning | Deployment |
|--------|---------|------------|
| Operational | 50%+ models remaining | Can deploy |
| Damaged | 25-49% models remaining | Can deploy at reduced strength |
| Recovering | 1-24% models remaining | Cannot deploy (1 mission) |
| Destroyed | 0 models remaining | Removed from roster |

### Recovery Timeline

- **Recovering → Operational:** Automatic after 1 mission skipped
- **Destroyed → Rebuilt:** Spend full recruitment cost to re-add unit

### Rebuilding Destroyed Units

When a unit is destroyed:
1. Unit is removed from roster
2. Any named characters are lost permanently
3. Experience is reset to 0
4. Unit type remains available if unlocked
5. May recruit new unit of same type at full cost

---

## Unlocking New Unit Types

### Standard Unlocks

| Unit Type | Unlock Condition |
|-----------|------------------|
| Infantry Squad | Always available |
| Veteran Squad | Promote Infantry Squad OR complete 3 missions |
| Scout Squad | Major Victory on Recon mission |
| Heavy Weapons Team | Capture heavy weapons objective OR Sector Command Favor 5+ |
| Armored Sentinel | Complete 5 missions OR Sector Command Favor 5+ |

### Special Unlocks

Some units unlock through specific narrative events:
- Unique characters from POI rescues
- Captured enemy equipment
- Contact-specific units

---

## Campaign Events

Between missions, campaign events may occur:

### Supply Shortage
**Trigger:** 2+ defeats in a row
**Effect:** Reinforcement point costs doubled for one mission

### Reinforcement Wave
**Trigger:** Major Victory
**Effect:** Receive bonus reinforcement drop (+3 Infantry, +1 Specialist)

### Enemy Buildup
**Trigger:** 2+ player victories in a row
**Effect:** Next mission enemy forces +25%

### R&R
**Trigger:** 3+ missions completed
**Effect:** May spend 1 mission on rest. All recovering units become operational. All units heal to full.

---

## Defeat and Campaign Continuation

### Total Party Kill

If all deployed units are destroyed in a single mission:
1. Mission is Major Defeat
2. Reinforcement pool gains +5 Infantry (emergency conscripts)
3. Next mission is a "Recovery" mission (reduced difficulty)

### Campaign Loss Condition

The campaign ends in defeat if:
- All units destroyed AND reinforcement pool empty
- Favor with all contacts at -3 or below
- Player chooses to end campaign

### Campaign Victory

The campaign concludes victoriously when:
- Player completes the campaign arc (mission sequence)
- OR player achieves 10+ Major Victories
- OR player reaches Favor 10 with any contact

---

## Tracking Campaign State

### Gamestate Updates

After each mission, update:
```json
{
  "meta": {
    "mission_count": [increment],
    "last_session": "[date]"
  },
  "army_roster": [
    {
      "models": { "current": [post-mission], "max": [unchanged] },
      "status": "[updated]",
      "xp": [+mission gains]
    }
  ],
  "reinforcement_pool": {
    "infantry": [+earned],
    "specialist": [+earned],
    "heavy": [+earned]
  },
  "contacts": {
    "[contact]": { "favor": [+/-changes] }
  },
  "campaign_log": [
    { "mission": "[name]", "result": "[outcome]", "notes": "[key events]" }
  ]
}
```

### Campaign Log Format

Each entry should record:
- Mission name and number
- Result (Victory/Draw/Defeat level)
- Casualties sustained
- Key events (POI discoveries, unlocks, contact changes)
- Narrative notes for continuity

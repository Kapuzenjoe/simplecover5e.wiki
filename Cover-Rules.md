This page documents how Simple Cover 5e determines *effective cover* after the geometric cover evaluation, including optional rule switches and integration hooks.

## Overview

Simple Cover 5e evaluates cover in two stages:

1. **Geometric cover result** (engine): returns a cover level (`none`, `half`, `threeQuarters`) and its associated bonus (+0 / +2 / +5).
2. **Rule adjustments** (rules layer): can override or skip cover based on item properties, actor flags, feats, and optional settings.

## Fixed Rules

These rules are always applied when relevant.

### Cover levels and bonuses

| Cover | Bonus |
|------:|:-----:|
| `none` | `0` |
| `half` | `2` |
| `threeQuarters` | `5` |
| `total` | `null` |

### Item Property: Ignore Cover

If an activity’s item has the `ignoreCover` property, cover is ignored for that roll:

- Effective cover becomes `none`
- Bonus becomes `0`

This is primarily intended for spells/features that should not be penalized by cover.

### Feat: Sharpshooter (ranged weapon attacks)

For `actionType === "rwak"` and cover is **not** `total`:

- If the attacker has **Sharpshooter**, cover is ignored (`none`, bonus `0`)

Detection:
- By item name `"Sharpshooter"` **or**
- By `system.identifier === "sharpshooter"`

### Feat: Spell Sniper (ranged spell attacks)

For `actionType === "rsak"` and cover is **not** `total`:

- If the attacker has **Spell Sniper**, cover is ignored (`none`, bonus `0`)

Detection:
- By item name `"Spell Sniper"` **or**
- By `system.identifier === "spell-sniper"`

### Item: Wand of the War Mage

For `actionType === "rsak" || "msak"` and cover is exactly `half`:

- If the attacker has an equipped **and attuned** *Wand of the War Mage*, half cover is ignored (`none`, bonus `0`)

Detection:
- Item name matches `wand of the war mage` **or**
- By `system.identifier === "1-wand-of-the-war-mage" || "wand-of-the-war-mage"`

### Spell: Sacred Flame 
If the computed cover is **not** total, cover is automatically ignored for saving throws.

Detection:
- By item name `"Sacred Flame"` **or**
- By `system.identifier === "sacred-flame"`


## Optional Rules (Module Settings)

These rules can be enabled/disabled via module settings (see the Settings page).

### Wall Line of Sight Check

**Setting:** `losCheck`  
**UI Name:** *Wall Line of Sight Check*  
**Purpose:** Detect cases where the target is fully blocked by sight-blocking walls.

When enabled, the module performs an additional wall-only LoS test. If the LoS test fails, the target is treated as having **Total Cover** (i.e. fully blocked).

### Limit Cover from Creatures to 1/2 Cover

**Setting:** `CreaturesHalfOnly`  
**UI Name:** *Limit Cover from Creatures to 1/2 Cover*  
**Purpose:** Prevent creatures from granting Three-Quarters Cover on their own.

When enabled:
- Creatures can grant **at most Half Cover**
- As soon as at least one line is blocked by creatures, the target gains Half Cover
- Walls continue to follow the standard DMG-style cover thresholds

### Ignore cover for all area effects

**Setting:** `IgnoreAllAOE`  
**UI Name:** *Ignore cover for all area effects*  

If an activity defines any area template, cover checks are skipped and effective cover becomes `none`.

Rule:
- If `activity.target.template.type !== ""` → `none` / `0`

### Ignore cover for ranged AoE templates

**Setting:** `IgnoreDistanceAOE`  
**UI Name:** *Ignore cover for ranged AoE templates*  

Skips cover checks for activities that create an area **at range** (e.g. Fireball).

Rule:
- Applies when:
  - `activity.range.value > 1`
  - range units are not `self`, `touch`, `special`
  - template type is not in the excluded list (empty or radius-only)
- If matched → `none` / `0`

Excluded range units:
- `self`, `touch`, `special`

Excluded template types:
- `""` (none)
- `"radius"`

### Ignore cover for ranged space targeting

**Setting:** `IgnoreDistanceSpace`  
**UI Name:** *Ignore cover for ranged space targeting*  

Skips cover checks when an activity targets a space at range. This is useful for summon features/spells where the *actual* effect originates from the summoned creature.

Rule:
- If `activity.range.value > 1` and `activity.target.affects.type === "space"` → `none` / `0`

## Optional Rules (Actor Flags)

Simple Cover 5e also supports actor-scoped overrides via flags:

- `flags.simplecover5e.ignoreAllCover`  
  Always ignore cover (`none` / `0`)

- `flags.simplecover5e.ignoreThreeQuartersCover`  
  If computed cover is `half` or `threeQuarters`, ignore it (`none` / `0`)

- `flags.simplecover5e.ignoreHalfCover`  
  If computed cover is `half`, ignore it (`none` / `0`)

- `flags.simplecover5e.upgradeCover.all`
  Upgrade the computed cover level for this actor by 1 or 2 steps (numeric value: 1 or 2). Applies to both attack rolls and saving throws.

- `flags.simplecover5e.upgradeCover.attack`
  Upgrade the computed cover level for this actor by 1 or 2 steps (numeric value: 1 or 2) for attack rolls only.

- `flags.simplecover5e.upgradeCover.save`
  Upgrade the computed cover level for this actor by 1 or 2 steps (numeric value: 1 or 2) for saving throws only.

### Adding flags via Active Effects

You can set these flags via Active Effects by adding a change with the appropriate key, for example:

```flags.simplecover5e.ignoreAllCover ADD true```

```flags.simplecover5e.upgradeCover.all ADD 2```
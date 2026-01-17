This page explains the available settings in Simple Cover 5e, what they do, and which options you can choose from.

## Configure Cover Automation
Configure cover automation and what information is shown in roll dialogs. If **Library Mode** is enabled, all automation is disabled and this menu is locked.

### Cover Hints

When enabled, the module shows the current cover status in attack and saving throw roll dialogs.

### Cover Removal Scope

Choose which tokens are affected when cover effects are cleared:

- **All Tokens on Scene**  
  Clears cover from every token on the current scene.
- **Combatants Only** (default)  
  Clears cover only from tokens currently in the combat tracker.
- **Player-Owned Tokens Only**  
  Clears cover only from tokens that are player-owned.

### Apply Cover Only In Combat

When enabled, Simple Cover 5e only performs automatic cover calculation while a combat encounter is active.

### Clear Cover on Combat Updates

When enabled, cover effects are automatically cleared whenever the combat state changes (for example: turn changes, round changes, or initiative updates). The affected tokens depend on **Cover Removal Scope**.

### Clear Cover on Token Movement

When enabled, cover effects are automatically cleared when a token moves during an active combat encounter. The affected tokens depend on **Cover Removal Scope**.

### Scene Control: Remove Cover Effects (GM)

A GM-only button is added to the Token controls to remove cover effects using your configured **Cover Removal Scope**.

## Configure Cover & Measurement Rules

Simple Cover 5e provides a dedicated configuration menu for rules that influence cover evaluation and distance measurement.

### Cover Rules

#### Wall Line of Sight Check

When enabled, the module performs an additional *wall-only* line-of-sight check against sight-blocking walls. This helps detect situations where the target is fully blocked by walls.

#### Limit Cover from Creatures to Half Cover

When enabled, creatures can grant **at most Half Cover**.  
If any cover line is blocked purely by creatures, the target gains Half Cover, but **never** Three-Quarters Cover from creatures alone. Walls still follow the normal cover thresholds.

#### Prone Creature Height Adjustment

Controls how prone creatures are treated for 3D cover evaluation:

- **None** (default)  
  Prone creatures keep their normal height for cover.
- **Treat as one size smaller**  
  Prone creatures are treated as one size category smaller for their blocking height.
- **Treat as half as tall**  
  Prone creatures are treated as half their normal height.

When the *Wall Height* module is active, “Treat as one size smaller” falls back to “half as tall”.

#### Ignore Cover for All Area Effects

When enabled, cover is skipped for any activity that uses an area template (AoE). If a template is present, no cover is calculated for that roll.

#### Ignore Cover for Ranged AoE Templates

When enabled, cover is skipped for activities that create an area effect at range (for example: Fireball). This is intended for effects that are placed at a distant point rather than traveling directly to a target.

#### Ignore Cover for Ranged Space Targeting

When enabled, cover is skipped when an activity targets a space at range. This is commonly useful for summon features/spells, where the actual effect should be resolved from the summoned creature rather than from the source feature/spell.

### Measurement Rules

#### Gridless Distance Mode

Choose how distance is measured on gridless scenes:

- **Center to center**  
  Measures from token center to token center.
- **Edge to edge** (default)  
  Measures the minimal distance between token edges.
- **Source edge to target center**  
  Measures from the source token edge to the target token center.

#### Gridless Token Shape

Controls how tokens are approximated on gridless scenes for distance and cover:

- **Square** (default)  
  Tokens are treated as square footprints.
- **Circular**  
  Tokens are treated as circular footprints for cover sampling and distance logic.

### Engine Rules

These settings fine-tune the engine’s **pixel-based geometry** used for cover and los checks. They help avoid “corner grazing” artifacts by moving sampling points inward and by slightly shrinking creature occluder bounds.

All values are **integer pixels only** and **cannot be set below 0**. Additionally, each value is capped at **max 30% of the current grid size**.

- **Attacker Inset (px)** 
  Moves the attacker’s sampling points from the raw token corners toward the token center.
  **Default:** 1

- **Target Inset (px)** 
  Moves the target’s sampling points from the raw token corners toward the token center.
  **Default:** 3

- **Occluder Inset (px)**
  Shrinks the creature occluder bounding box slightly, making creature blocking less overly strict at edges.
  **Default:** 3 

## Creature Heights (3D Cover)

Creature heights are used to treat tokens as 3D blockers during cover evaluation. You can configure default heights per creature size category.

When the **Wall Height** module is active, Simple Cover 5e uses Wall Height’s per-token LOS height instead of these defaults.

## Hover (Client UI)

### Hover Cover Display

Controls whether and how cover information and distance are shown when hovering a token:

- **Disabled**  
  No hover label is shown.
- **Cover icons only**  
  Shows a cover icon if cover applies.
- **Cover icons and distance** (default)  
  Shows a cover icon (if any) and a distance label.

### Hover Label Position

Choose where the hover label is anchored relative to the hovered token:

- **Above the token**
- **Centered on the token**
- **Below the token** (default)

### Hover Label X/Y Offset

Additional pixel offsets applied to the hover label position:

- **Y Offset** moves the label up/down (positive = down, negative = up).
- **X Offset** moves the label left/right (positive = right, negative = left).

## Debug

### Show Cover Debug Lines

When enabled, Simple Cover 5e draws helper visuals on the canvas while computing cover:

- Lines between the evaluated sample points (green for clear, red for blocked)
- Outlines of the token shapes used internally (attacker, target, and creature occluders)
- Markers for line-of-sight sample points (when LoS checks are enabled)

This is intended for troubleshooting and verifying how cover is being calculated.


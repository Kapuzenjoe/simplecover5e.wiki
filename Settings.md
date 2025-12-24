## Settings

- **Cover Removal Scope** — Choose which tokens are affected when cover is cleared: *All Tokens on Scene*, *Combatants Only*, or *Player-Owned Tokens Only*.
- **Clear Cover on Combat Updates** — When rounds/turns/initiative change, remove cover according to the selected scope.
- **Clear Cover on Token Movement (Combat Only)** — When a token moves during active combat, remove cover according to the selected scope.
- **Limit Cover from Creatures to Half Cover** — When enabled, creature occlusion alone can grant at most Half Cover; creatures never upgrade a target to Three-Quarters Cover by themselves. Walls and other occluders still follow the normal DMG thresholds.
- **Apply Cover Only In Combat** — Only run automatic cover evaluation while a combat encounter is active on the scene (no cover checks outside of combat).

- **Hover Display (Cover & Distance)** — Controls the hover helper:
  - *Disabled* — no hover display.
  - *Cover icons only* — show only the cover icon for the hovered target (if any).
  - *Cover icons and distance* — show both cover icon and distance.
- **Hover Label Position** — Choose where the hover label is anchored relative to the target token (*Above*, *On*, or *Below* the token).
- **Hover Label X/Y Offset** — Additional horizontal and vertical offsets (in pixels) applied to the hover label position, allowing fine-tuning to avoid overlap with other UI elements.
- **Gridless Distance Mode** — Controls how distance is measured on gridless scenes for the hover display: *Center to center*, *Source edge to target center*, or *Edge to edge*.

- **Gridless Token Shape** — Controls how tokens in gridless scenes are approximated for distance and cover:
  - *Square* — treats tokens as square footprints, using virtual sub-cells for larger creatures.
  - *Circular* — treats tokens as circular footprints with octagon sampling for attacker/target and multi-circle layouts for Large and bigger creatures.
- **Prone Creature Height Adjustment** — Controls how prone creatures are treated when building their 3D prism for cover calculations. You can keep their full height, treat them as one size smaller, or halve their height. When the **Wall Height** module is active, “Treat as one size smaller” falls back to half height.
- **Ignore cover for all area effects** — Skips cover checks whenever the activity defines any area template. If a template is present, no cover is calculated for that roll.
- **Ignore cover for ranged AoE templates** — Skips cover checks for activities that create an area at range (e.g., Fireball). This applies when the activity has a range value greater than 1 and uses an AoE template with range units other than self/touch/special.
- **Ignore cover for ranged space targeting** — Skips cover checks when the activity targets a space at range (range > 1 and affects type is "space"). This is commonly used by summon features/spells, where the actual attack/effect is resolved from the summoned creature. Cover should be evaluated from the summon instead of the source feature/spell.
- **Show Cover Debug Lines** — Renders helper segments used during cover evaluation (GM only).
- **Creature Heights** — Configure the default 3D heights (in feet / grid units) for each size category used when treating tokens as prisms for cover.

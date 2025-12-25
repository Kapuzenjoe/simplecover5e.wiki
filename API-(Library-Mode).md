Simple Cover 5e exposes a small API that other modules can use to query cover without relying on Active Effects or automatic roll mutation. The API is available via the module entry:


```js
const sc = game.modules.get("simplecover5e")?.api;
```

### API Surface

```js
api.getCover({ attacker, target, scene?, debug? })
```

Compute cover between a single attacker and target. Returns an object like:

```js
const { cover } = sc.getCover({ attacker, target });
// cover is "none", "half", or "threeQuarters"
```

```js
api.getCoverForTargets({ attacker, targets?, scene?, debug? })
```

Convenience helper to compute cover for an attacker against multiple targets (or the current user’s selected targets if `targets` is omitted). Returns an array of `{ target, result }` pairs.

```js
api.getLibraryMode() / api.setLibraryMode(enabled)
```

Query or toggle a "library mode" flag. When library mode is enabled, Simple Cover 5e will still provide cover calculations via the API, but will not automatically apply Active Effects or mutate roll configuration on its own. The setting is stored as a world setting and is intentionally not shown in the UI; it is meant to be controlled by integrating modules (or GMs via console).

```js
api.getIgnoreCover(activity, coverId) 
// @returns {{ coverId: ("none"|"half"|"threeQuarters"|"total"), bonus: (number|null) }}
```

Returns the effective cover id (e.g. `half`) plus its associated AC/DEX bonus for the given `activity` based on Simple Cover 5e’s ignore rules.

In "Library Mode", the *Ignore Cover* item properties are not automatically taken into account. Integrations should call this helper to evaluate ignore-cover logic (including the Ignore Cover item property and feat-based checks such as Sharpshooter / Spell Sniper) before applying any cover modifiers.

### Ready Hook

Consumers can also subscribe to a dedicated hook to safely attach to the API regardless of module load order:

```js
Hooks.on("simplecover5eReady", (api) => {
  // e.g. enable library mode and use the API
  api.setLibraryMode(true);
});
```

This pattern allows other modules (such as automation/conditions modules) to reuse Simple Cover 5e’s cover engine while retaining full control over how bonuses are applied, how workflows are modified, and how any UI indicators are displayed.

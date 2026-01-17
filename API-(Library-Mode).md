Simple Cover 5e exposes a small API that other modules can use to query cover without relying on Active Effects or automatic roll mutation. The API is available via the module entry:

```js
const sc = game.modules.get("simplecover5e")?.api;
```

## API Surface
### Get Cover

```js
api.getCover({ attacker, target, scene?, debug?, losCheck?, activity? })
```

Compute cover between a single attacker (Token|TokenDocument) or a position object (`{ x, y, elevation? }`) and a single target (Token|TokenDocument). This returns `null` if inputs are invalid; otherwise it returns a result object.
 - `debug`: `null` uses the module Debug setting; `true` forces debug on; `false` forces it off.
 - `losCheck`: when `true`, an additional wall LoS check is performed; if LoS fails, the result is forced to **Total Cover**.
 - `activity`: when provided, Simple Cover 5e applies ignore-cover rules to the computed cover before returning.

**Return Shape:**

```js
{
  cover: "none" | "half" | "threeQuarters" | "total",
  bonus: 0 | 2 | 5 | null,
  debugSegments?: any[],
  debugTokenShapes?: any[]
}
```

**Example:**

```js
const result = sc.getCover({ attacker, target, losCheck: true });
if (result) {
  // result.cover is "none", "half", "threeQuarters", or "total"
  // result.bonus is 0|2|5|null (null for total cover)
  console.log(result.cover, result.bonus);
}
```

```js
const result = sc.getCover({attacker: {x: 4160, y: 3040}, target: tarDoc, losCheck:true});
if (result) {
  // result.cover is "none", "half", "threeQuarters", or "total"
  // result.bonus is 0|2|5|null (null for total cover)
  console.log(result.cover, result.bonus);
}
```

### Get Cover for multiple Targets

```js
api.getCoverForTargets({ attacker, targets?, scene?, debug?, losCheck?, activity? })
```

Compute cover for a single attacker (Token|TokenDocument) or a position object (`{ x, y, elevation? }`) against multiple targets (Token[]|TokenDocument[]|null}). If `targets` is omitted, the function defaults to the current user’s targeted tokens. Returns an array of entries:

**Return Shape:**

```js
{
  target: Token | TokenDocument,
  result: { cover, bonus, debugSegments?, debugTokenShapes? },
  los: { hasLOS: boolean, targetLosPoints: Array<{ x: number, y: number, blocked: boolean }> }
}
```

**Example:**

```js
const entries = sc.getCoverForTargets({ attacker, losCheck: true });

for (const { target, result, los } of entries) {
  console.log(target.name, result.cover, los.hasLOS);
}
```

### Set/Get Library Mode

```js
api.getLibraryMode() 
api.setLibraryMode(enabled)
```

Query or toggle a *library mode* flag. When library mode is enabled, Simple Cover 5e will still provide cover calculations via the API, but will not automatically apply Active Effects or mutate roll configuration on its own. The setting is stored as a world setting and is intentionally not shown in the UI; it is meant to be controlled by integrating modules (or GMs via console).

### Eval Ignore Cover Rules

```js
api.getIgnoreCover(activity, cover)
// returns: { cover: ("none"|"half"|"threeQuarters"|"total"), bonus: (number|null) }
```

Resolve the effective cover level for an activity, including Simple Cover 5e’s ignore-cover rules (e.g. item properties and feat-based checks such as Sharpshooter / Spell Sniper).

In *Library Mode*, ignore-cover item properties are not automatically taken into account by Simple Cover 5e’s automation. Integrations can either:
- pass `activity` to `getCover(...)` / `getCoverForTargets(...)`, or
- call `getIgnoreCover(activity, cover)` manually and apply the returned `{ cover, bonus }` as desired.

### Get LOS

```js
api.getLOS(attackerDoc, targetDoc, ctx = null)
// returns: { hasLOS: boolean, targetLosPoints: Array<{ x: number, y: number, blocked: boolean }> }
```

Check whether the target is in **line of sight (LoS)**. The LoS test mirrors Foundry’s vision check: a single origin at the attacker’s vision-source position and a 3×3 sampling grid around the target’s center. If `hasLos` is `false`, then the target is not visible and is blocked. The `ctx` value is optional. 

The array `targetLosPoints` is used only for debugging purposes.

### Get Token to Token Distance

```js
  api.getTokenTokenDistance(sourceToken, targetToken)
  //returns: {number}
```

Measure the minimal 3D distance between two tokens in scene grid units.

### Set Dialog Note 

Add a note (icon + label + hint) to the next Roll Configuration Dialog for current roll workflow.

```js
api.setDialogNote(dialogConfig, { icon = "", label = "", hint = "" } = {}) 
```

- dialogConfig: `object` - The dialog configuration object provided by DnD5e pre-roll V2 hooks.
- icon: `string` - A Font Awesome class string, e.g. `"fa-solid fa-circle-info"`.
- label: `string` - The note label text, e.g. `"Half Cover"`.
- hint: `string` - The hint HTML/text, e.g. `"+2 to save rolls."`.

## Ready Hook

Consumers can also subscribe to a dedicated hook to safely attach to the API regardless of module load order:

```js
Hooks.on("simplecover5eReady", (api) => {
  // e.g. enable library mode and use the API
  api.setLibraryMode(true);
});
```

This pattern allows other modules (such as automation/conditions modules) to reuse Simple Cover 5e’s cover engine while retaining full control over how bonuses are applied, how workflows are modified, and how any UI indicators are displayed.

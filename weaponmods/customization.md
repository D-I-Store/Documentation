---
order: 2
---

# Customization

`client/open.lua` and `server/open.lua` stay editable when the resource is escrowed. They hold the hooks below; change them to fit your server. Every hook runs protected: an error in a hook is named in the console and the script goes on (a failed check counts as "no").

## Client hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `OpenClient.CanOpen(locationId)` | `true` | An extra rule before the editor opens, e.g. not while handcuffed. `locationId` is an id of `Config.Locations`, or `'command'`. The server checks the distance and the access rules itself. |
| `OpenClient.IsDead()` | ped health, Qbox's `isdead` / `inlaststand`, the `isDead` / `dead` state bags | Whether the player counts as dead or downed: the editor does not open then, and an open editor closes. |
| `OpenClient.OnOpen(locationId, weapon)` | nothing | The editor opened, e.g. to hide your HUD meanwhile. The game's own HUD and radar are hidden by the script. |
| `OpenClient.OnClose()` | nothing | The editor closed. |
| `OpenClient.Notify(message, kind)` | the notification of di_core | The editor's messages: a refusal, "Changes applied for $ 500.". `kind` is `'inform'`, `'success'` or `'error'`. |
| `OpenClient.ShowPrompt(text, entity)` / `OpenClient.HidePrompt()` | the text UI of di_core | The "[E] Customize weapon" prompt in key mode. `entity` is what it belongs to (outlined by di_interact) or `nil`. |

### Not while handcuffed

```lua
function OpenClient.CanOpen(locationId)
    return not LocalPlayer.state.isCuffed
end
```

## Server hooks

`location` is a place of `Config.Locations` as the script keeps it (`{ id, label, coords, jobs, gangs, ace }`), or `{ id = 'command' }` when the command opened the editor. A `set` is what a weapon wears: `{ components = { 'COMPONENT_...', ... }, tint = 0..31 }`.

| Hook | Default | What it is for |
| --- | --- | --- |
| `Open.CanUse(src, location)` | `true` | An extra rule before a player may use the editor, after the built-in checks (distance, `Config.Access` and the location's filters). It runs when the editor opens and on every change. Return `false` to refuse; a second value may name a locale key. |
| `Open.IsDead(src)` | ped health, Qbox's `isdead` / `inlaststand`, the `isDead` / `dead` state bags | Whether the player counts as dead or downed (no editing then). An error in here counts as dead. Change `OpenClient.IsDead` the same way. |
| `Open.Price(src, weapon, old, new, price)` | `price` | What a change costs. `old` and `new` are the sets before and after, `price` the sum of `Config.Prices`. Return another number to change it (`0`: free). |
| `Open.OnApplied(src, weapon, set, paid)` | nothing | A player's weapon got new parts, paid and saved. |
| `Open.Log(src, action, data)` | a console line while `Config.Debug` is on | For your logs or a Discord webhook. `action` is `'apply'`, `data` is `{ weapon, set, paid }`. |

### Only with a toolkit

```lua
function Open.CanUse(src, location)
    if not DI.HasItem(src, 'weapon_toolkit', 1) then return false, 'not_now' end
    return true
end
```

### Free for the police

```lua
function Open.Price(src, weapon, old, new, price)
    if DI.HasJob(src, 'police') then return 0 end
    return price
end
```

## Exports

### Client

| Export | What it does |
| --- | --- |
| `exports.di_weaponmods:Open(locationId)` | Opens the editor for the weapon in hand. Without `locationId` it opens as the command does (needs `Config.Command.enabled`); with an id of `Config.Locations` it opens there, with the checks of that place. |
| `exports.di_weaponmods:Close()` | Closes the editor. |
| `exports.di_weaponmods:IsOpen()` | Whether the editor is open. |

```lua
-- A workbench of your own opens the editor of its place.
exports.di_weaponmods:Open('pillbox')
```

### Server

| Export | What it does |
| --- | --- |
| `exports.di_weaponmods:GetMods(src, weapon)` | What a player's weapon wears: `{ components, tint }`, or `nil` for a stock weapon. |
| `exports.di_weaponmods:GetAllMods(src)` | Every weapon of a player that wears something: `weapon -> { components, tint }`. |
| `exports.di_weaponmods:SetMods(src, weapon, components, tint)` | Puts parts on a player's weapon without a price or a check of the place, e.g. for a reward or a shop of your own. Parts the weapon does not take are left out. Returns whether it worked. |
| `exports.di_weaponmods:ClearMods(src, weapon)` | Takes every part off a player's weapon. Returns whether it worked. |

```lua
-- A crate gives a suppressed Carbine Rifle with a scope.
exports.di_weaponmods:SetMods(source, 'WEAPON_CARBINERIFLE', { 'COMPONENT_AT_AR_SUPP', 'COMPONENT_AT_SCOPE_MEDIUM' }, 0)
```

The sets belong to the player's character: with Qbox or ESX a new character starts with stock weapons. `SetMods` and `ClearMods` reach the player's game at once, and the weapon in hand changes right away.

## Database

The script makes one table at its first start:

| Column | What it holds |
| --- | --- |
| `owner` | The character's identifier of di_core. |
| `weapon` | The weapon's game name, e.g. `WEAPON_CARBINERIFLE`. |
| `components` | The parts as a JSON list. |
| `tint` | The tint, `0` to `31`. |
| `updated_at` | The time of the last change (Unix seconds). |

A weapon back at stock has no row.

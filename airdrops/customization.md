---
order: 6
---

# Customization

Change the texts, add a language and hook your own code into Airdrops. Everything on this page stays editable when the resource is escrowed.

## What stays editable

These files are excluded from escrow:

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language. |
| `server/open.lua` | Server hooks: extra loot rules, spawn and loot callbacks, death check. |
| `client/open.lua` | Client hooks: notifications, announcement, progress bar, prompt, landing callback. |

Everything else is escrowed.

## Languages

English and German ship with the script. `Config.Locale` in `config.lua` picks the language:

```lua
Config.Locale = 'auto'  -- the language set in di_core (Config.Locale there)
Config.Locale = 'de'    -- German for the airdrop only
```

`'auto'` follows di_core, so one setting there covers every D.I-Store script. A fixed code applies to the airdrop only. If there is no file for the code, the script uses English and prints a warning in the console.

### Add a language

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts on the right.
3. Set `Config.Locale = 'fr'` in `config.lua`, or in di_core's `config.lua` for all scripts.
4. Restart `di_airdrop`.

```lua
Locales = Locales or {}

Locales.fr = {
    prompt = 'Piller le largage',
    progress = 'Pillage de %s ...',
    -- ...
}
```

Keep every `%s`: it is replaced with a name, an amount, a number of seconds or a street. The new file is loaded automatically.

A text you leave out is shown in English. The console names each missing text once.

### Texts

| Key | English text |
|-----|--------------|
| `prompt` | `Loot airdrop` |
| `progress` | `Looting %s ...` |
| `progress_cancel` | `Looting %s ... [%s] cancel` |
| `dropping` | `%s is coming down. Get to it before the others do!` |
| `dropping_street` | `%s is coming down at %s. Get to it before the others do!` |
| `collected` | `You looted %s.` |
| `collected_by_other` | `%s has been looted.` |
| `denied` | `Looting failed: stay at the crate and try again.` |
| `inventory_full` | `Inventory full: make room and loot again.` |
| `partial` | `Inventory full: the rest stays in the crate.` |
| `in_vehicle` | `You can't loot from a vehicle.` |
| `no_access` | `You are not allowed to loot this crate.` |
| `missing_item` | `You need: %s` |
| `not_landed` | `The crate has not landed yet.` |
| `reward_money` | `$%s (%s)` |
| `reward_item` | `%sx %s` |
| `max_active` | `Too many airdrops are active already.` |
| `unknown_crate` | `Unknown crate type: %s` |
| `spawned` | `Airdrop "%s" started.` |
| `cleared` | `Removed %s airdrop(s).` |
| `no_permission` | `You are not allowed to do that.` |
| `call_cooldown` | `You can call another airdrop in %s seconds.` |
| `call_success` | `Airdrop requested. It arrives in %s seconds.` |
| `call_global_cooldown` | `Someone just called an airdrop. Try again in %s seconds.` |
| `call_no_access` | `You are not allowed to call an airdrop.` |
| `call_need_jobs` | `Not enough officers on duty to call an airdrop.` |
| `call_too_close` | `Too close to another airdrop.` |
| `call_in_vehicle` | `You can't call an airdrop from a vehicle.` |
| `call_indoors` | `You need open sky to call an airdrop.` |
| `call_progress` | `Placing the signal ...` |
| `account_cash` | `cash` |
| `account_bank` | `bank` |
| `account_black` | `dirty money` |

> [!TIP]
> `call_need_jobs` talks about officers. If your call items require other jobs online, change the text to match.

## Server hooks

`server/open.lua` holds functions the script calls on the server. Change their bodies, keep their names.

The `drop` passed to the hooks holds `id`, `crate` (the type name), `label`, `position` (the target), `heading` (the compass direction the helicopter comes from) and `boxes`, a list with one entry per box (`position`, `rewards`, `looted`).

### Open.CanCollect

```lua
function Open.CanCollect(src, drop)
    return true
end
```

An extra rule before a player may loot. It runs after every built-in check, both when the loot starts and when it ends. Return `false` and a message to refuse. The message can be a locale key or a ready text.

Example: every player may loot only one box per drop.

```lua
local looters = {} -- drop id -> { [src] = true }

function Open.CanCollect(src, drop)
    if looters[drop.id] and looters[drop.id][src] then
        return false, 'You already looted a box of this drop.'
    end
    return true
end

function Open.OnCollected(src, drop, paid)
    looters[drop.id] = looters[drop.id] or {}
    looters[drop.id][src] = true
end
```

### Open.OnSpawned

```lua
function Open.OnSpawned(drop)
end
```

Called when a drop is on its way, after any delay: when its helicopter takes off, or without a helicopter when the crate starts to fall.

Example: log every drop in the server console.

```lua
function Open.OnSpawned(drop)
    print(('Airdrop %s (%s) with %d box(es) at %.1f %.1f %.1f'):format(
        drop.id, drop.crate, #drop.boxes, drop.position.x, drop.position.y, drop.position.z))
end
```

### Open.OnCollected

```lua
function Open.OnCollected(src, drop, paid)
end
```

Called when a box was looted completely, once per box when a drop has several. `paid` is the list of what the player got, each entry with `type` (`'money'` or `'item'`), `amount`, and `account` (money) or `name` (item).

Example: log who looted what.

```lua
function Open.OnCollected(src, drop, paid)
    for _, reward in ipairs(paid) do
        print(('%s looted %sx %s from %s'):format(GetPlayerName(src), reward.amount,
            reward.name or reward.account, drop.label))
    end
end
```

### Open.IsDead

```lua
function Open.IsDead(src)
    -- ped health, Qbox death metadata (isdead / inlaststand), isDead / dead state bags
end
```

Decides whether a player counts as dead or downed. Dead players cannot loot when `Config.Security.blockWhenDead` is `true`. The default checks the ped health, the `isdead` and `inlaststand` metadata of Qbox, and the `isDead` and `dead` state bags many death scripts set.

Example: your death script sets the state bag `isKnockedOut`. Add it before the final `return false`:

```lua
    if Player(src).state.isKnockedOut == true then return true end
    return false
end
```

## Client hooks

`client/open.lua` holds the functions that show things to the player. By default they use di_core, so notifications, the progress bar and the prompt look like every other D.I-Store script (di_core's `Config.UI`). Change them only if the airdrop should look different.

| Hook | When it runs |
|------|--------------|
| `OpenClient.Notify(message, kind)` | Every airdrop message to this player: loot results and refusals. |
| `OpenClient.Announce(label, message, street, position)` | A drop is on its way (the helicopter takes off). `street` can be `nil`. |
| `OpenClient.Progress(options)` | The loot and call item progress bar. Must wait and return `true` when completed, `false` when cancelled. |
| `OpenClient.CancelProgress()` | A loot in progress is stopped. |
| `OpenClient.ShowPrompt(text, entity)` | The `[E] Loot airdrop` prompt in key mode. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.HidePrompt()` | The prompt is hidden. |
| `OpenClient.OnLanded(id, crateName, coords)` | A box landed on this client. `coords` is where it settled. |

Example: a longer announcement in the ox_lib style, whatever di_core uses:

```lua
function OpenClient.Announce(label, message, street, position)
    lib.notify({ title = label, description = message, type = 'inform', duration = 20000 })
end
```

Example: a sound when a box lands near the player.

```lua
function OpenClient.OnLanded(id, crateName, coords)
    if #(GetEntityCoords(cache.ped) - coords) < 150.0 then
        PlaySoundFrontend(-1, 'CHECKPOINT_PERFECT', 'HUD_MINI_GAME_SOUNDSET', true)
    end
end
```

## Exports

Other server scripts can control drops through exports.

```lua
local id, reason = exports.di_airdrop:Spawn({
    crate = 'military',          -- crate type, default 'default'
    position = vec3(x, y, z),    -- target position
    delay = 0,                   -- seconds before the helicopter takes off
    heading = nil,               -- compass direction the helicopter comes from, random by default
    rewards = nil,               -- optional loot table that replaces the crate's rewards
})

exports.di_airdrop:Remove(id)    -- true when the drop existed
exports.di_airdrop:Clear()       -- removes every drop, returns how many
exports.di_airdrop:GetDrops()    -- list of active drops
```

`Spawn` returns the drop id, or `nil` and a reason: `'unknown_crate'`, `'max_active'` or `'denied'` (no valid position). `rewards` uses the format from [Rewards](./rewards.md#the-loot-table).

`GetDrops` returns one entry per drop that is on its way, with `id`, `crate`, `position`, `boxes` (`x`, `y`, `z`, `looted`), `heading`, `flightTotal` (milliseconds of the helicopter's flight in), `flightMs` (milliseconds until the crate comes loose), `elapsedMs` (milliseconds since the helicopter took off) and `fallMs` (milliseconds until it has landed, flight and fall together).

## Events

The script triggers these server events. Listen to them with `AddEventHandler` in another server script.

| Event | Arguments | When |
|-------|-----------|------|
| `di_airdrop:server:spawned` | `id, data` | A drop is on its way (the helicopter takes off). `data` has the same fields as a `GetDrops` entry. |
| `di_airdrop:server:collected` | `id, src, paid, box` | A box was looted completely. `box` is its number. |
| `di_airdrop:server:removed` | `id, looterName` | A drop is gone. `looterName` is set when the last box was looted, `nil` when it expired or was cleared. |
| `di_airdrop:server:called` | `id, src, itemName` | A player called a drop with a call item. |

```lua
AddEventHandler('di_airdrop:server:collected', function(id, src, paid, box)
    print(('%s emptied box %d of %s'):format(GetPlayerName(src), box, id))
end)
```

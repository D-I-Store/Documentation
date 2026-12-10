---
order: 3
---

# Customization

Change the texts, add a language, hook your own code into Crafting, use it from other scripts and change the screen. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting: items, benches, recipes, orders, vehicles. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screen. |
| `server/open.lua` | Server hooks: your own rule at a bench, the death check, own vehicles and trunks, callbacks for start, claim and cancel, the log. |
| `client/open.lua` | Client hooks: an extra rule before a bench opens, the death check, notifications, the prompt, vehicle names. |
| `html/`, `web/` | The screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D-I Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales['en']` to `Locales['fr']` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

A text missing in your file comes from English, with a note in the console.

The locale file holds these texts:

| Keys | Where they show |
|------|-----------------|
| The first block (`msg_slow_down`, `msg_not_ready`, ...) | The refusals: a short notice on the screen, or a notification when a bench does not open. |
| `msg_ready`, `msg_waiting`, `msg_claimed`, `msg_claimed_trunk`, `msg_output_gone` | The messages outside the screen. |
| `msg_prompt`, `msg_blip` | The prompt (`Use the %s`) and the name of a blip without a `label`. |
| `title` to `time_hours_minutes` | The texts of the screen: titles, buttons, labels and the time formats. |

The screen gets its texts from the same file. When a server's locale file lacks a text of the screen, the screen uses its own copy from `web/src/texts.json`. Item names come from your inventory. The names of benches and the descriptions of recipes are the `label` and `description` fields in `config.lua`.

## Server hooks

`server/open.lua`. `station` is a bench as the script keeps it: `{ id, label, coords, recipes, jobs, gangs, item }`. `order` is an order as it is saved:

| Field | Meaning |
|-------|---------|
| `id` | The order's number. |
| `identifier` | The character's identifier. |
| `station`, `recipe` | The ids of the bench and the recipe. |
| `amount` | The batch size. |
| `item`, `count` | The product and how many of it. |
| `ingredients` | What was taken: `{ { item, amount }, ... }`. |
| `plate` | The plate of the vehicle picked for the delivery, or `nil`. |
| `startedAt`, `finishesAt` | Unix seconds. |
| `to` | In `Open.OnClaim` only: `'inventory'` or `'trunk'`. |

| Hook | When it runs |
|------|--------------|
| `Open.CanUseStation(src, station)` | Your own rule, after the built-in checks (distance, jobs, gangs, the bench's item). It runs when the screen opens and on every request. Return `false` to refuse. A second value may name a locale key that starts with `msg_`; without one, the player sees `msg_no_access`. Default: `true`. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No crafting then, and the screen closes. Default: ped health, the death metadata of Qbox and QBCore (`isdead`, `inlaststand`) and the `isDead` / `dead` state bags. Change `OpenClient.IsDead` the same way. |
| `Open.TrunkSupported()` | Whether products can go into a trunk at all. Default: `true` with di_inventory, ox_inventory and qb-inventory on QBCore (the inventories whose trunks di_core can fill), `false` with qs-inventory and the ESX default inventory. `Config.Vehicles.enabled = false` turns delivery off whatever this answers. |
| `Open.OwnedVehicles(src)` | The vehicles the player owns: a list of `{ plate = 'ABC 123', id = 519 }`. `id` is the number on the tile, `nil` for none. An entry may also carry a `label`, the name shown on the tile (without one, the game names the model). The script finds which of them are parked at the bench itself. Default: `player_vehicles` of Qbox and QBCore, ESX's `owned_vehicles` (no `id` there), and on standalone `di_garage_vehicles` while di_garage runs. |
| `Open.CanCarryTrunk(plate, netId, item, count)` | Whether `count` of `item` fit into the trunk. Return exactly `true` when they fit. Default: di_core's `DI.Trunk(netId)` and `DI.TrunkCanCarry`, on every inventory. No trunk (`DI.Trunk` answers `nil`) counts as no room. |
| `Open.AddToTrunk(plate, netId, item, count)` | Puts the product into the trunk. Check the room yourself right before adding: the trunk may have filled up since the check of the claim. Return exactly `true` when all of it went in. Default: `DI.Trunk(netId)`, then `DI.TrunkCanCarry` again and `DI.TrunkAdd`. The second check is there because some inventories answer `true` for items that do not stack even when not every unit found a slot. |
| `Open.OnStart(src, order)` | An order started, the ingredients are taken. |
| `Open.OnClaim(src, order)` | An order was claimed. `order.to` says where the product went. `src` is `nil` when a late trunk answer arrives after the player went offline. |
| `Open.OnCancel(src, order)` | An order was cancelled, the ingredients are back. |
| `Open.Log(src, action, data)` | Something happened at a bench, for your logs or a Discord webhook. See below. |

What `OnStart`, `OnClaim` and `OnCancel` return is ignored.

A hook runs protected. An error in it is named in the server console and the script goes on: a failed check counts as "no" (an error in `Open.IsDead` counts as dead), a failed delivery as "not delivered".

> [!IMPORTANT]
> `Open.AddToTrunk` runs after the order was deleted. Any answer other than `true` writes the order back. A hook that adds the items and returns nothing would hand them out twice.

A trunk that takes longer than 3 seconds to answer leaves the claim waiting: the player sees `No answer from the server.`, and `Open.Log` gets a `'pending'` line with the full order. Until the answer comes, the order stays at its bench and counts toward `Config.Orders.max`. Claiming or cancelling it is refused with `msg_delivery_pending`. When the items arrive, the claim counts (`Open.OnClaim`, the `'claim'` log line and the event `di_crafting:server:claimed`); if not, the order is written back. If the player is offline by then, `src` is `nil` in all three.

### The log

`Open.Log(src, action, data)` gets every event at a bench:

| `action` | `data` |
|----------|--------|
| `'start'` | The order. |
| `'claim'` | The order, with `to`. |
| `'cancel'` | The order. |
| `'refund'` | The order. A claim whose product no longer exists in your inventory gave the ingredients back. |
| `'expired'` | The order, deleted by `Config.Orders.expireDays`. `src` is `nil`. |
| `'pending'` | The order, with `to = 'trunk'`. A trunk did not answer a claim in time. The order waits for the answer and is claimed or written back then. The full order is in `data`, so you can give it by hand if the server stops first. |
| `'lost'` | The order, `{ reason, items }` or `{ reason, order }`. Items could not be given back, an order could not be written back after a failed delivery, or the resource stopped while a trunk delivery was pending (`src` is `nil` then): give them by hand. |

`src` is `nil` for `'expired'`, and for `'claim'` and `'lost'` when the player is offline by then. Default: a line in the server console while `Config.Debug` is on, and always for `'pending'` and `'lost'`.

Example: a Discord webhook for every claim.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'claim' and action ~= 'lost' then return end
    local name = '-'
    if src then name = GetPlayerName(src) or '-' end
    local text = ('%s: %s (%s) %sx %s at %s'):format(action, name, data.identifier or '-',
        data.count or 0, data.item or '-', data.station or '-')
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({ content = text }),
        { ['Content-Type'] = 'application/json' })
end
```

Example: the mechanic bench works only on duty.

```lua
function Open.CanUseStation(src, station)
    if station.id == 'mechanic' and not DI.IsOnDuty(src) then return false, 'msg_not_now' end
    return true
end
```

The second value is a locale key, not a text. For a message of your own, add a key starting with `msg_` to every locale file (`msg_off_duty = 'Go on duty first.'`) and return that key.

## Client hooks

`client/open.lua`.

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen(stationId)` | Before a bench opens. Return `false` to block it, for example while handcuffed: `return not LocalPlayer.state.isCuffed`. The server checks the distance, the jobs, the gangs and the bench's item itself. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed: no bench opens then, and an open screen closes. The server checks the same in `Open.IsDead`. |
| `OpenClient.OnOpen(stationId)`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD meanwhile. |
| `OpenClient.Notify(message, kind)` | Every message outside the screen: "Your 2x Lockpick is ready", a refusal when a bench does not open, "2x Lockpick collected". `kind` is `'inform'`, `'success'` or `'error'`. Default: di_core's notification. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | The `[E] Use the Workbench` prompt in key mode. Default: di_core's text UI. |
| `OpenClient.VehicleName(model)` | The name a vehicle tile shows when the server gave none. `model` is the model hash. Default: the game's maker and model name, for example `Bravado Buffalo S`. Return `''` when the game does not know the model. |

A client hook that raises an error is named in the client console (F8). An error in `CanOpen` or `IsDead` keeps the bench closed.

## Exports

Server:

```lua
-- Opens the screen of a bench for a player, as the prompt does. The player must stand at the bench
-- and may use it. Returns false when the player may not use it right now.
exports.di_crafting:OpenStation(source, 'workbench')

-- The orders of a character over all benches: a list of orders (see the table above, without `to`)
-- with `finished` (true when it can be claimed) and `pending` (true while a trunk delivery of it is
-- on its way).
local orders = exports.di_crafting:GetOrders(identifier)

-- Every bench: a list of { id, label, coords, recipes, jobs, gangs, item, runtime }.
-- `runtime` is true for a bench another script added.
local stations = exports.di_crafting:GetStations()

-- Adds a bench while the server runs, in the form of a line of Config.Stations.
-- Returns true, or false and the reason.
local ok, why = exports.di_crafting:AddStation({
    id = 'house_12',
    label = 'Workbench',
    coords = vec4(-14.3, -1441.2, 31.1, 180.0),
    recipes = { 'my_product' },
    blip = false,
})

-- Removes a bench until the next restart. Returns true when the bench existed.
exports.di_crafting:RemoveStation('house_12')
```

Client:

```lua
-- Whether the crafting screen is open.
exports.di_crafting:IsOpen()

-- Closes the crafting screen.
exports.di_crafting:CloseStation()
```

### Benches from other scripts

`AddStation` checks a bench as strictly as `config.lua`: the `id` (letters, digits, `_` and `-`), `coords`, the prop's model, `blip` (a table or `false`), the list of `recipes`, the job and gang filters and the `item`. A recipe id that `Config.Recipes` does not have is left out with a line in the console. An `id` that is taken is refused. The reasons it returns are short English lines, for example `needs coords = vec4(x, y, z, heading)` or `the id is taken`.

An added bench works like a bench of `config.lua`: every player who may see it gets it at once, with its prop, blip and prompt. It is kept in memory only: after a restart of `di_crafting`, add it again, for example when your script hears `onResourceStart` for `di_crafting`.

`RemoveStation` works for benches of `config.lua` and added ones, until the next restart. Open screens of the bench close. Its orders stay saved and can be claimed again once a bench with the same `id` is back. Until then they do not count toward `Config.Orders.max`. When the bench comes back, they count again, so a player can hold more orders than the limit for a while: they cannot start a new one until they are under it again.

## Events

Server event for other scripts. Listen with `AddEventHandler`; clients cannot trigger it.

| Event | Arguments |
|-------|-----------|
| `di_crafting:server:claimed` | `src` (`nil` when a late trunk answer arrives after the player went offline), `order` (the order, with `to`) |

```lua
AddEventHandler('di_crafting:server:claimed', function(src, order)
    local who = order.identifier
    if src then who = GetPlayerName(src) or who end
    print(('%s claimed %sx %s'):format(who, order.count, order.item))
end)
```

To send a player a message the way Crafting does, trigger the client event `di_crafting:client:notify` from the server with `message, kind`. It goes through `OpenClient.Notify`.

## The table

Crafting creates its table on the first start.

| Table | One line per | Columns |
|-------|--------------|---------|
| `di_crafting_orders` | order | `id`, `identifier` (the character's identifier), `station`, `recipe`, `amount` (the batch size), `output_item`, `output_amount`, `ingredients` (what was taken, as JSON), `plate`, `vehicle_label`, `vehicle_model`, `started_at`, `finishes_at`, `notified` (`1` once the owner got the done message) |

Times are `os.time()` values. One character has at most one line per bench and recipe. A claimed or cancelled order is deleted.

### Deleted characters

`di_crafting_orders.identifier` holds the character's identifier: the citizenid on Qbox and QBCore, the ESX identifier, the license on standalone.

**Qbox:** every new character gets a new citizenid, so nothing is inherited. To delete the orders of a deleted character, add a line to `characterDataTables` in `qbx_core/config/server.lua`:

```lua
{'di_crafting_orders', 'identifier'},
```

**QBCore:** every new character gets a new citizenid too, so nothing is inherited. qb-core deletes a character only from its own list of tables (`playertables` in `qb-core/server/player.lua`), and only by a `citizenid` column, so it does not reach this table. The orders of a deleted character stay there without harm. To remove them too, delete the rows whose `identifier` is that citizenid, for example in the script that deletes your characters.

**ESX:** esx_multicharacter clears the tables with an `identifier` column when it deletes a character, so it finds this table itself.

## The screen

The screen is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The benches, the recipes and the texts come from `config.lua` and `locales/`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

The build writes `html/` again. `pnpm dev` opens the screen in a normal browser with sample data. The top of `web/src/dev.ts` lists the addresses for each state, for example `?state=progress&lang=de`. The font is Barlow (SIL Open Font License), bundled with the screen.

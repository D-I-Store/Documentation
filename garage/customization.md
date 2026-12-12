---
order: 4
---

# Customization

Change the texts, add a language, connect your key, fuel and mileage scripts, add your own rules and change the screen itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `garages.lua` | The own garage list. |
| `locales/*.lua` | The texts, one file per language, in the game and on the garage screen. |
| `server/open.lua` | Server hooks: an extra rule per action, keys, fuel, the impound fee and how it is paid, mileage, the vehicle note, a log, the dead check. |
| `client/open.lua` | Client hooks: an extra rule before the screen opens, reading and applying the vehicle state, fuel, the name on a card, a callback per vehicle that came out, the prompt. |
| `html/`, `web/` | The garage screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The garage screen gets its texts from the same file. The vehicle categories on the cards are the texts `class_0` to `class_22`.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanUse(src, action, garage, vehicle)` | Before each action, after every built-in check. `action` is `'open'` (the screen, `vehicle` is `nil`), `'park_in'` or `'park_out'`. Return `false` and a message to refuse. |
| `Open.GiveKeys(src, entity, netId, vehicle)` | A vehicle came out: hand out its keys. Default: qbx_vehiclekeys, qb-vehiclekeys (its `GiveKeys` export), and on ESX the server event `esx_garage:giveKeys`. |
| `Open.GetFuel(entity, reported)` | Returns the fuel level (0 to 100) that is stored when a vehicle is parked in. `reported` is what the player's game read (`OpenClient.GetFuel`). Default: ox_fuel's level from the server, otherwise `reported`. |
| `Open.SetFuel(entity, level, vehicle)` | Puts the stored level back when a vehicle comes out. Default: ox_fuel on the server. Every other fuel script is written by the player's game (`OpenClient.SetFuel`). |
| `Open.GetImpoundFee(src, vehicle, garage, fee)` | Returns what the impound charges. `fee` is what `Config.Impound` made of it. Return `0` for free. |
| `Open.Charge(src, method, amount, reason)` | Takes the impound fee. `method` is an entry of `Config.Impound.payment`. Return `true` when paid. |
| `Open.Refund(src, method, amount, reason)` | Gives the fee back when the vehicle could not be brought out. |
| `Open.GetMileage(vehicle)` | Returns the kilometres of a vehicle. The **Kilometres** tile only shows when this returns a number. Default: `nil`. |
| `Open.GetNote(vehicle)` | Returns the text of the **Vehicle note** tile (at most 60 characters). Default: the name the player gave the vehicle in esx_garage, or the note of the own table. |
| `Open.Log(src, action, data)` | After `'park_in'` and `'park_out'`, and for `'owed'`: an impound fee that could not be given back on its own. For your logs or a Discord webhook. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. The garage stays closed then. Add your death script's check here if it uses its own. |

### The garage and vehicle tables

The hooks get the garage and the vehicle as tables:

| Field | Content |
|-------|---------|
| `garage.id`, `garage.label` | The garage's id and name. |
| `garage.kind` | `'public'`, `'job'`, `'gang'` or `'impound'`. |
| `garage.vehicles` | `'car'`, `'boat'`, `'air'` or `nil` (everything). |
| `garage.groups`, `garage.shared`, `garage.fee` | Who opens it, whether it is a shared fleet, its impound fee. |
| `vehicle.key` | What the table knows the vehicle by: its id on Qbox, QBCore and in the own table, its plate on ESX. |
| `vehicle.id` | The vehicle ID on the screen. `nil` on ESX. |
| `vehicle.plate`, `vehicle.owner` | The plate and the owner's identifier. |
| `vehicle.model`, `vehicle.modelName` | The model hash, and the model name where the table has it (Qbox and QBCore). |
| `vehicle.class` | `'car'`, `'boat'`, `'air'` or `nil` (unknown). |
| `vehicle.state`, `vehicle.garage` | `'in'`, `'out'` or `'impound'`, and the garage it is in. |
| `vehicle.fuel` | The stored fuel level, 0 to 100. |
| `vehicle.props` | The stored state (mods, colours, damage) in your framework's format. |
| `vehicle.row` | The line of the vehicle table as it was read, with every column. |

### Mileage

The frameworks do not count the distance a vehicle drove, so the tile is off until a script of yours does. Return its value in kilometres:

```lua
function Open.GetMileage(vehicle)
    return exports.my_mileage:Get(vehicle.plate)
end
```

Or read a column that a script fills. `vehicle.row` holds the whole line of the table:

```lua
function Open.GetMileage(vehicle)
    return tonumber(vehicle.row.mileage)
end
```

### Keys

Put your own key script into `Open.GiveKeys` if it is none of the defaults:

```lua
function Open.GiveKeys(src, entity, netId, vehicle)
    exports.my_keys:GiveKey(src, vehicle.plate)
end
```

### An extra rule

No parking out while wanted, and half the impound fee for the police:

```lua
function Open.CanUse(src, action, garage, vehicle)
    if action == 'park_out' and Player(src).state.wanted then
        return false, 'Not while wanted.'
    end
    return true
end

function Open.GetImpoundFee(src, vehicle, garage, fee)
    if DI.HasJob(src, 'police') then return math.floor(fee / 2) end
    return fee
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen(garage)` | Before the player asks for the screen. Return `false` to block it, for example while handcuffed. |
| `OpenClient.GetProperties(vehicle)` | Reads the state of a vehicle when it is parked in. Default: ESX's own format on ESX, QBCore's own (`QBCore.Functions.GetVehicleProperties`) on QBCore, ox_lib's everywhere else. |
| `OpenClient.SetProperties(vehicle, props)` | Puts the stored state back, where Garage created the vehicle itself: on standalone, on QBCore (always, as qb-garages does it, with `QBCore.Functions.SetVehicleProperties`), and on Qbox or ESX when the framework could not bring the vehicle out. Otherwise Qbox and ESX apply it on their own. |
| `OpenClient.GetFuel(vehicle)` | Returns the fuel level (0 to 100) of a vehicle that is parked in, from your fuel script. Without one, the game's litres converted to percent (through Gas Station when it runs). The park-in list shows this live level too. |
| `OpenClient.SetFuel(vehicle, level)` | Puts the stored level into a vehicle that came out. |
| `OpenClient.DescribeVehicle(model, vehicle)` | Returns the name and the category on a card. Default: the game's own name and vehicle class. |
| `OpenClient.OnSpawned(vehicle, data)` | A vehicle came out and exists in the player's game. `data` is `{ plate, fuel, engineOn, warp }`. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | The `[E]` prompt. Default: di_core's text UI. |
| `OpenClient.Notify(message, kind)` | A refusal while the screen is closed. Default: di_core's notification. |
| `OpenClient.OnOpen(garage)`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD meanwhile. |

Example: names and categories from your Qbox vehicle list instead of the game's.

```lua
function OpenClient.DescribeVehicle(model, vehicle)
    local info = exports.qbx_core:GetVehiclesByHash(model)
    if info then return info.brand .. ' ' .. info.name, info.category end
    return vehicle.modelName or 'Vehicle', ''
end
```

On QBCore the vehicle list is `QBCore.Shared.Vehicles`, by model name:

```lua
function OpenClient.DescribeVehicle(model, vehicle)
    local info = vehicle.modelName and exports['qb-core']:GetShared('Vehicles', vehicle.modelName)
    if info then return info.brand .. ' ' .. info.name, info.category end
    return vehicle.modelName or 'Vehicle', ''
end
```

## Exports

```lua
-- Server: the vehicles of a player with where they are, for a phone's garage app.
-- target = a server id or an identifier (citizenid on Qbox and QBCore, the ESX identifier).
local vehicles = exports.di_garage:GetVehicles(source)
-- { { plate, id, model, modelName, class, state, garage, garageLabel, fuel, note }, ... }
-- state = 'in' | 'out' | 'impound'. garage and garageLabel are nil for a vehicle that is out.

-- Server: every garage, { [id] = { id, label, kind, vehicles, shared, groups, fee, points } }.
local garages = exports.di_garage:GetGarages()

-- Server: where Garage keeps the vehicles: 'qbox' or 'qbcore' (player_vehicles), 'esx' (owned_vehicles)
-- or 'own' (its own table). For scripts that register a vehicle, like a vehicle shop.
local storage = exports.di_garage:GetStorage()

-- Server: whether a player has the garage screen open.
exports.di_garage:IsGarageOpen(source)

-- Client: the same for the own player, close the screen, open a garage the player stands at.
exports.di_garage:IsGarageOpen()
exports.di_garage:CloseGarage()
exports.di_garage:OpenGarage('pillbox')      -- or ('pillbox', 2) for the garage's second point
```

`OpenGarage` is for your own interaction, for example a radial menu. The server still checks the distance and the access.

With the own table (standalone, or `Config.Storage = 'own'`) these manage the vehicles. On Qbox, QBCore and ESX vehicles come from your vehicle shop, and these return `false`:

```lua
-- Adds a vehicle. Returns its id, or false and 'exists', 'invalid' or 'backend'.
local id = exports.di_garage:AddVehicle(identifier, {
    plate = 'DI 2026',
    model = 'sultan',          -- a name or a hash
    type = 'automobile',       -- 'automobile', 'bike', 'boat', 'heli', 'plane', ...
    state = 'in',              -- 'out' (default), 'in' or 'impound'
    garage = 'pillbox',        -- for state = 'in'
    fuel = 100,
    props = {},                -- ox_lib vehicle properties, optional
})

exports.di_garage:RemoveVehicle('DI 2026')
exports.di_garage:SetVehicleNote('DI 2026', 'Company car')   -- nil clears the note
exports.di_garage:ImpoundVehicle('DI 2026', 750)             -- fee optional; removes it from the world
exports.di_garage:ImpoundVehicle('DI 2026', 750, 'boat_impound')  -- only this impound gives it back
exports.di_garage:SetVehicleProperties('DI 2026', props)     -- for a tuning shop: the whole state, ox_lib's format
```

Without an impound id every impound gives the vehicle back. `SetVehicleProperties` is the way a tuning shop saves with `Config.Park.tuning = 'stored'`.

A hook in `client/open.lua` that raises an error is named in the client console (F8) and counts as no answer, so it never blocks the garages.

## The screen

The garage screen is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The colour, the currency and the header come from `config.lua`, the texts from `locales/`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the screen in a normal browser with sample data. The address steers it, for example `?tab=out&open=1&lang=de`, `?impound=1` or `?many=1`. The font is Barlow (SIL Open Font License), bundled with the screen.

---
order: 3
---

# Customization

Change the texts, add a language, connect your key and fuel scripts, set prices per player, add your own rules and change the screen itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `shops.lua` | The dealers. |
| `vehicles.lua` | The own vehicle list. |
| `locales/*.lua` | The texts, one file per language, in the game and on the dealer screen. |
| `server/open.lua` | Server hooks: an extra rule per action, the price per player, how it is paid, keys, fuel, your own vehicle table, a log, the dead check. |
| `client/open.lua` | Client hooks: an extra rule before the screen opens, the name of a model, the shown vehicle, applying plate and colour, fuel, a callback per delivered vehicle, the prompt, the notifications. |
| `html/`, `web/` | The dealer screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The dealer screen gets its texts from the same file: `title`, `subtitle`, `color`, `buy` and `empty`.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanUse(src, action, shop, offer)` | Before each action, after every built-in check. `action` is `'open'` (the screen, `offer` is `nil`) or `'buy'`. Return `false` and a message to refuse. |
| `Open.GetPrice(src, shop, offer, price)` | Returns what a vehicle costs this player. `price` is the price of the list. The screen shows the returned price, and that price is charged. |
| `Open.Charge(src, method, amount, reason)` | Takes the price. `method` is an entry of `Config.Payment`. Return `true` when paid. |
| `Open.Refund(src, method, amount, reason)` | Gives the price back when the vehicle could not be registered. |
| `Open.GiveKeys(src, entity, netId, vehicle)` | A vehicle was handed over: hand out its keys. Default: qbx_vehiclekeys, and on ESX the server event `esx_garage:giveKeys`. |
| `Open.SetFuel(entity, level, vehicle)` | Fills the tank of a vehicle that was handed over. Default: ox_fuel on the server. Every other fuel script is written by the buyer's game (`OpenClient.SetFuel`). |
| `Open.StoreVehicle(src, vehicle)`, `Open.MoveToGarage(vehicle, garage)`, `Open.PlateTaken(plate)` | Only with `Config.Storage = 'custom'`, see [Your own vehicle table](#your-own-vehicle-table). |
| `Open.Log(src, action, data)` | After `'buy'`, and for `'owed'`: a price that could not be given back on its own. For your logs or a Discord webhook. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. The dealer stays closed then. Add your death script's check here if it uses its own. |

### The dealer, offer and vehicle tables

The hooks get the dealer, the offer and the bought vehicle as tables:

| Field | Content |
|-------|---------|
| `shop.id`, `shop.label` | The dealer's id and name. |
| `shop.position`, `shop.heading` | Where the dealer stands. |
| `shop.groups`, `shop.payment`, `shop.garage` | Who buys there, the accounts it takes, its garage. |
| `offer.model`, `offer.label` | The spawn name and the name in the list. |
| `offer.name`, `offer.brand`, `offer.category` | What the vehicle list says about it. |
| `offer.price` | The price of the list, before `Open.GetPrice`. |
| `vehicle.owner` | The buyer's identifier: the citizenid on Qbox, the ESX identifier. |
| `vehicle.plate`, `vehicle.model` | The new plate and the spawn name. |
| `vehicle.type`, `vehicle.class` | The game's vehicle type, and `'car'`, `'boat'` or `'air'`. |
| `vehicle.state`, `vehicle.garage` | `'out'` when it is handed over at the dealer, `'in'` when it waits in `vehicle.garage`. |
| `vehicle.props` | `{ plate, color1, color2, fuelLevel, dirtLevel }`. |

### A driving licence

```lua
function Open.CanUse(src, action, shop, offer)
    if action == 'buy' then
        local meta = DI.GetMetadata(src)
        if not (meta and meta.licences and meta.licences.driver) then
            return false, 'You need a driving licence.'
        end
    end
    return true
end
```

### A discount

```lua
function Open.GetPrice(src, shop, offer, price)
    if DI.HasJob(src, 'cardealer') then return math.floor(price * 0.9) end
    return price
end
```

### Keys

```lua
function Open.GiveKeys(src, entity, netId, vehicle)
    exports.my_keys:GiveKey(src, vehicle.plate)
end
```

### A purchase log

```lua
function Open.Log(src, action, data)
    if action == 'buy' then
        print(('%s bought %s (%s) for %s'):format(GetPlayerName(src), data.offer.model, data.vehicle.plate, data.price))
    end
end
```

`data` for `'buy'` is `{ shop, offer, vehicle, price, method, netId }`. `netId` is `nil` when the vehicle went into the garage. `data` for `'owed'` is `{ shop, offer, amount, method, reason }`.

### Your own vehicle table

With `Config.Storage = 'custom'` Vehicle Shop writes no table itself. Three hooks do it:

```lua
function Open.StoreVehicle(src, vehicle)
    local id = MySQL.insert.await(
        'INSERT INTO my_vehicles (owner, plate, model, props, garage, stored) VALUES (?, ?, ?, ?, ?, ?)',
        { vehicle.owner, vehicle.plate, vehicle.model, json.encode(vehicle.props), vehicle.garage, vehicle.state == 'in' })
    return id ~= nil
end

function Open.MoveToGarage(vehicle, garage)
    MySQL.update.await('UPDATE my_vehicles SET stored = 1, garage = ? WHERE plate = ?', { garage, vehicle.plate })
end

function Open.PlateTaken(plate)
    return MySQL.scalar.await('SELECT 1 FROM my_vehicles WHERE plate = ?', { plate }) ~= nil
end
```

`Open.StoreVehicle` returns `true` (or the id of the new line) when the vehicle is stored. `false` gives the money back. `Open.MoveToGarage` runs when a vehicle that was stored as `'out'` could not be handed over.

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen(shop)` | Before the screen opens. Return `false` to keep it closed, for example while handcuffed. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed. An open screen closes then. |
| `OpenClient.DescribeModel(model, hash)` | Returns the name of a vehicle your list gives no name. Default: the game's own name of the model. |
| `OpenClient.OnPreview(vehicle, model, colorIndex)` | The shown vehicle was created or repainted, for example to set a livery. |
| `OpenClient.SetProperties(vehicle, props)` | Writes the plate and the colour on a bought vehicle, in your framework's format. |
| `OpenClient.SetFuel(vehicle, level)` | Fills the tank of a bought vehicle. Looks for di_fuel, LegacyFuel, cdn-fuel, ps-fuel, lj-fuel and qs-fuelstations. Without a fuel script the game's own level is set. |
| `OpenClient.OnDelivered(vehicle, data)` | A bought vehicle stands in the world. `data` is `{ plate, fuel, engineOn, warp }`. For example to set a waypoint to it. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The "[E] Vehicle dealer" prompt in key mode. Default: di_core's text UI. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | The messages of the dealer. Default: di_core's notification. |
| `OpenClient.OnOpen(shop)`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD meanwhile. |

## Exports

```lua
-- Server: every dealer, { [id] = { id, label, position, heading, preview, delivery, garage, groups } }.
local shops = exports.di_vehicleshop:GetShops()

-- Server: what a dealer sells at list price, sorted as on the screen.
-- { { model, label, brand, name, category, price, type }, ... }. Without an id the whole list.
local offers = exports.di_vehicleshop:GetOffers('showroom')

-- Server: the list price of a model, nil when it is not on sale.
local price = exports.di_vehicleshop:GetPrice('sultan')

-- Server: reads the vehicle list again, after you changed prices. Returns how many vehicles it holds.
exports.di_vehicleshop:Reload()

-- Server: whether a player has the dealer screen open.
exports.di_vehicleshop:IsShopOpen(source)

-- Client: the same for the own player, close the screen, open the screen of a dealer.
exports.di_vehicleshop:IsShopOpen()
exports.di_vehicleshop:CloseShop()
exports.di_vehicleshop:OpenShop('showroom')   -- without an id: the dealer the player stands at
```

`OpenShop` is for your own interaction, for example a radial menu. The server still checks the distance and the access.

`GiveVehicle` makes a vehicle the property of a player without a dealer and without a price, for a reward, a starter vehicle or an admin tool. The vehicle waits in a garage:

```lua
-- target = a server id or an identifier (citizenid on Qbox, the ESX identifier).
-- Returns the plate, or false and a reason ('invalid', 'exists', 'no_plate' or what the table said).
local plate = exports.di_vehicleshop:GiveVehicle(source, 'sultan', {
    color = 27,              -- the game's colour number
    plate = 'DI 2026',       -- default: a new plate after Config.Plate
    garage = 'pillboxgarage',
    type = 'automobile',     -- default: the type of the vehicle list, else 'automobile'
    fuel = 100,
})
```

## The screen

The dealer screen is a Vue 3 page with Tailwind CSS. Its source is in `web/`, the built page in `html/`:

```bash
cd web
pnpm install
pnpm dev      # the screen in your browser, with sample vehicles
pnpm build    # writes html/
```

`pnpm dev` reads the texts from `locales/`, so the browser shows what the game will. The states are in the address: `?lang=de`, `?few=1`, `?empty=1`, `?accent=%230a84ff`, `?scale=1.3`, `?side=right`, `?still=1`. The whole list is in `web/src/dev.ts`.

The panel is in `web/src/components/VehicleShop.vue`. The accent colour comes from `Config.Look.accent`, so most changes of the look need no build.

---
order: 3
---

# Customization

Change the texts, add a language, hook your own code into Gas Station and change the pump screen. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and in the pump screen. |
| `server/open.lua` | Server hooks: an extra rule before a fill, how the money is taken and given back, a callback per fill and one for money owed. |
| `client/open.lua` | Client hooks: an extra rule at the pump, which vehicle is filled, the prompt, notifications, open and close callbacks. |
| `html/`, `web/` | The pump screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The pump screen gets its texts from the same file.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanRefuel(src, vehicle, netId)` | When the screen opens and before a fill is paid, after every built-in check. Return `false` and a message to refuse, for example to let only the owner fill a car. |
| `Open.Charge(src, method, price, reason)` | Takes the money. `method` is `'cash'` or `'bank'`. Change it to pay another way, such as a company card. |
| `Open.Refund(src, method, price, reason)` | Gives the money back when the paid fuel, or part of it, could not go in. Return `true` when it was given back; otherwise the money is logged as owed. |
| `Open.OnRefuel(src, data)` | After a fill, for your logs. `data` holds `fuel`, `litres`, `price`, `method`, `netId` and `plate`: the litres that went in and the price paid after any refund. |
| `Open.OnOwed(data)` | Money a player is owed that was not given back on its own (see [Refunds](./configuration.md#refunds)), for example for a Discord webhook. `data` holds `identifier`, `src`, `method`, `amount`, `fuel`, `litres`, `plate` and `reason`. |

Example: only the owner fills a car on Qbox.

```lua
function Open.CanRefuel(src, vehicle, netId)
    local plate = GetVehicleNumberPlateText(vehicle)
    local owner = MySQL.scalar.await('SELECT citizenid FROM player_vehicles WHERE plate = ?', { plate })
    if owner and owner ~= DI.GetIdentifier(src) then
        return false, 'This is not your vehicle.'
    end
    return true
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanUsePump()` | Before the pump does anything. Return `false` to block it, for example while handcuffed. |
| `OpenClient.FindVehicle(coords, range)` | Picks the vehicle to fill: the nearest one by default. Return `0` for none. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The `[E] Refuel` prompt in key mode. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | Messages such as "Park your vehicle next to the pump." |
| `OpenClient.ConsumptionFactor(vehicle)` | An extra factor on the own consumption of the vehicle the player drives, for example less for a job. `1.0` = as configured, `0` = uses nothing. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD meanwhile. `OnClose` also runs when di_fuel stops while the screen is open. |

## Exports

```lua
-- Server: what a vehicle takes and its tank size.
local fuel, tank = exports.di_fuel:GetVehicleFuel(vehicle)

-- Server: what a fill costs.
local price = exports.di_fuel:GetPrice('petrol', 40)

-- Client: whether the pump screen is open.
exports.di_fuel:IsPumpOpen()

-- Client: the fuel level in percent of the tank (0 to 100), through the fuel system in use.
-- Without a fuel script this converts the game's litres, for a HUD or a garage.
local level = exports.di_fuel:GetFuel(vehicle)
exports.di_fuel:SetFuel(vehicle, 50)
```

With ox_fuel only the server can raise a level. Set the state there, then `SetFuel` in the player's game makes the gauge follow at once:

```lua
-- Server
Entity(vehicle).state:set('fuel', 100, true)
```

## The pump screen

The screen is a small Vue app: `html/` holds the built files the game loads, `web/` the source. Prices, payment methods, the accent colour, the size, the motion, the pump speed and the quick buttons come from `config.lua`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the screen in a normal browser with sample data; the top of `web/src/dev.ts` lists the addresses for every state (pump running, paying, full tank). The font is Barlow (SIL Open Font License), bundled with the screen.

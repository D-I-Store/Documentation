---
order: 1
---

# Your fuel system

Gas Station only replaces what happens at the pump. Your fuel system keeps the rest: every vehicle's fuel level, the consumption, the fuel gauge and its blips. A paid fill goes into it.

## Which one is used

`Config.FuelSystem = 'auto'` finds the running fuel system, in this order:

| Fuel system | How the fill goes in |
|-------------|----------------------|
| `ox_fuel` | The server sets the vehicle's `fuel` state, as ox_fuel does. A vehicle nobody has driven yet has no state: the server creates it with the level the game reports plus the paid amount. |
| `qb-fuel` | its `SetFuel` export (the fuel script of the QBCore recipe) |
| `LegacyFuel` | its `SetFuel` export |
| `cdn-fuel` | its `SetFuel` export |
| `ps-fuel` | its `SetFuel` export |
| `lj-fuel` | its `SetFuel` export |
| `qs-fuelstations` | its `SetFuel` export |
| `native` | The game's own fuel level, when no fuel script runs. The game keeps it in litres, up to the vehicle's handling `fPetrolTankVolume`. Gas Station converts it to and from a percentage. |

The server console names the one in use on start. To force one, set its name, for example `Config.FuelSystem = 'LegacyFuel'`. If that resource is not started, the console warns in red on start:

```bash
[di_fuel] Config.FuelSystem is "LegacyFuel", but that resource is stopped. Fills cannot go into it until it runs: start it before di_fuel, or set Config.FuelSystem = 'auto'.
```

When a fuel script's `SetFuel` export fails, the fill counts as not gone in and the player gets the money back (see [Refunds](./configuration.md#refunds)). The player's F8 console shows the error.

## Turn off the old pump interaction

Both scripts react to the same pumps. Turn off the old one's pump interaction, or players get two prompts at every pump. The fuel system itself keeps running.

### ox_fuel

In `ox_fuel/config.lua`, set:

```lua
ox_target = true,
pumpModels = {},
```

ox_fuel then offers nothing at the pumps, in key mode or with a target. Its blips (`showBlips`) and the fuel consumption stay.

> [!NOTE]
> ox_fuel sells and refills its petrol can at the pumps. With its pump interaction off, that goes too.

### qb-fuel

qb-fuel offers its nozzle, its fill menu and its petrol can at every pump through qb-target. Until you turn that off, its options show next to Gas Station's. In `qb-fuel/Config.lua`, empty the pump list:

```lua
Config.PumpModels = {}
```

qb-fuel then offers nothing at the pumps. Its blips (`Config.GasStations`), the fuel consumption and the refill of a vehicle from a petrol can in the hand stay.

> [!NOTE]
> qb-fuel sells and refills its petrol can at the pumps. With its pump list empty, that goes too.

### LegacyFuel

In `LegacyFuel/config.lua`, empty the pump list:

```lua
Config.PumpModels = {}
```

### cdn-fuel, ps-fuel, lj-fuel, qs-fuelstations

These open their pumps through their own zones or menus. Turn their pump interaction off as their documentation describes. Their fuel level and their `GetFuel` / `SetFuel` exports keep working. Gas Station needs nothing else.

## Without a fuel script

On a server without a fuel script (a plain ESX Legacy install has none), Gas Station uses the game's own fuel level (`native`) and shows its own blips at the gas stations in `Config.Stations`. The game keeps that level in litres, up to the tank volume of the vehicle's handling (65 for most cars). A new vehicle starts full. GTA burns no fuel by itself, so Gas Station then runs its own consumption (see [Configuration](./configuration.md#consumption)).

### Taking your fuel script out

Gas Station can replace your fuel script completely. Remove its `ensure` line (or move its folder out of `resources`) and restart the server. Gas Station then keeps the level, runs its own consumption and shows the blips.

Other scripts often ask a fuel script by its name, for example `exports['LegacyFuel']:GetFuel(vehicle)` in a HUD or `SetFuel` in a job that hands out a vehicle. Gas Station answers the `GetFuel` and `SetFuel` exports of the scripts in `Config.StandIn` (LegacyFuel, qb-fuel, cdn-fuel, ps-fuel, lj-fuel) when they do not run, so these scripts work without a change. A fuel script that runs always answers for itself.

ox_fuel has no such exports: its level is a state on the vehicle. A script that reads the game's level directly needs one line instead, as the two HUDs below.

### HUDs that read the game's level

qbx_hud reads the game's level directly, so a full car with a 65 litre tank shows 65. In `getFuelLevel` in `qbx_hud/client/main.lua`, replace the line with `GetVehicleFuelLevel` by:

```lua
lastFuelCheck = math.floor(exports.di_fuel:GetFuel(vehicle))
```

esx_hud shows this level as if it were a percentage, so a full car with a 65 litre tank shows 65 % and Gas Station says the tank is full. To show the real percentage, change `HUD:FuelExport` in `esx_hud/client/vehicle/fuel.lua` (the part without LegacyFuel) to:

```lua
function HUD:FuelExport()
    local vehicle = HUD.Data.Vehicle
    local level = GetVehicleFuelLevel(vehicle)
    local volume = GetVehicleHandlingFloat(vehicle, "CHandlingData", "fPetrolTankVolume")
    if volume and volume > 0 then level = level / volume * 100 end
    return ESX.Math.Round(level, 2)
end
```

## What carries over

- **Fuel levels:** yes, they stay in your fuel system.
- **Consumption and gauge:** yes, your fuel system keeps them.
- **Blips:** yes, your fuel system keeps its own.
- **Prices:** no. Gas Station uses its own `Config.Prices`. Set them to what your players are used to.

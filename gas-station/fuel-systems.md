---
order: 1
---

# Your fuel system

Gas Station only replaces what happens at the pump. Your fuel system keeps everything else: the fuel level of every vehicle, how fast it burns, the fuel gauge and its blips. A paid fill goes into it.

## Which one is used

`Config.FuelSystem = 'auto'` finds the fuel system that runs, in this order:

| Fuel system | How the fill goes in |
|-------------|----------------------|
| `ox_fuel` | the server sets the vehicle's `fuel` state, as ox_fuel itself does. A vehicle nobody has driven yet has no state: the server creates it with the level the game reports plus the paid amount, as ox_fuel would. |
| `LegacyFuel` | its `SetFuel` export |
| `cdn-fuel` | its `SetFuel` export |
| `ps-fuel` | its `SetFuel` export |
| `lj-fuel` | its `SetFuel` export |
| `qs-fuelstations` | its `SetFuel` export |
| `native` | the game's own fuel level, when no fuel script runs. The game keeps it in litres, up to the vehicle's handling `fPetrolTankVolume`; Gas Station converts it to and from a percentage. |

The server console names the one in use on start. To force one, set its name, for example `Config.FuelSystem = 'LegacyFuel'`. If the forced resource is not started, the console warns in red on start:

```bash
[di_fuel] Config.FuelSystem is "LegacyFuel", but that resource is stopped. Fills cannot go into it until it runs: start it before di_fuel, or set Config.FuelSystem = 'auto'.
```

When a fuel script's `SetFuel` export fails, the fill counts as not gone in and the player gets the money back (see [Refunds](./configuration.md#refunds)). The player's F8 console shows the error.

## Turn off the old pump interaction

Both scripts react to the same pumps, so the old one's pump interaction has to go. Otherwise players get two prompts at every pump. The fuel system itself keeps running.

### ox_fuel

In `ox_fuel/config.lua`, set:

```lua
ox_target = true,
pumpModels = {},
```

With these two values ox_fuel offers nothing at the pumps any more, in key mode or with a target. Its blips (`showBlips`) and the fuel consumption stay.

> [!NOTE]
> ox_fuel sells and refills its petrol can at the pumps. With its pump interaction off, that goes too.

### LegacyFuel

In `LegacyFuel/config.lua`, empty the pump list:

```lua
Config.PumpModels = {}
```

### cdn-fuel, ps-fuel, lj-fuel, qs-fuelstations

These open their pumps through their own zones or menus. Turn their pump interaction off as their documentation describes. Their fuel level and their `GetFuel` / `SetFuel` exports keep working, and that is all Gas Station needs.

## Without a fuel script

On a server without any fuel script (a plain ESX Legacy install has none), Gas Station uses the game's own fuel level (`native`) and shows its own blips at the gas stations in `Config.Stations`. The game keeps that level in litres up to the tank volume of the vehicle's handling, 65 for most cars, and a new vehicle starts full. GTA burns no fuel by itself: install a fuel script if vehicles should run dry.

## What carries over

- **Fuel levels:** yes, they stay in your fuel system.
- **Consumption and gauge:** yes, your fuel system keeps them.
- **Blips:** yes, your fuel system keeps its own.
- **Prices:** no. Gas Station prices from its own `Config.Prices`; set them to what your players are used to.

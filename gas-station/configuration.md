---
order: 2
---

# Configuration

All Gas Station settings are in `config.lua`. For the fuel system the fills go into, see [Your fuel system](./fuel-systems.md).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and in the pump screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every fill and every malformed request to the server console. Refunds and money owed are always printed. |
| `Config.FuelSystem` | `'auto'` | The fuel system the fills go into. |
| `Config.StandIn` | `{ 'LegacyFuel', 'qb-fuel', 'cdn-fuel', 'ps-fuel', 'lj-fuel' }` | Fuel scripts whose `GetFuel` and `SetFuel` exports Gas Station answers when they do not run, see [Taking your fuel script out](./fuel-systems.md#taking-your-fuel-script-out). `{}` turns it off. |

## The pump screen

```lua
Config.Look = {
    accent = '#09A4FC',
    currency = '$',
    numberLocale = 'en-US',
    scale = 1.0,
    animate = true,
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the **Refuel**, **Stop** and **Pay** buttons. |
| `currency` | Shown with every price. |
| `numberLocale` | Number format: `'en-US'` shows `1.63`, `'de-DE'` shows `1,63`. |
| `scale` | Size of the screen. `1.0` is the design at 1080p; the screen grows with the resolution by itself. |
| `animate` | `false` shows and changes the screen at once, without motion. |

## Prices and payment

```lua
Config.Prices = {
    petrol = 1.63,
    diesel = 1.53,
    electric = 0.23,
    kerosene = 1.73,
}

Config.Payment = { cash = true, bank = true }
```

Prices are per litre, for electricity per kWh. A fill is rounded up to whole dollars. In `Config.Payment`, `false` hides a payment method. If only one is left, it is preselected.

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.CloseAfterPay` | `true` | The screen closes after paying. The notification still shows what was paid. |
| `Config.PumpSpeed` | `5.0` | Litres per second the pump runs on the screen. |
| `Config.OnlyRightFuel` | `true` | `true`: only the fuel the vehicle takes can be chosen, the other tiles are greyed out. `false`: every fuel can be chosen, and the wrong one is refused when the player pays. |
| `Config.Shortcuts` | `{ 25, 50, 100 }` | The quick buttons, in percent of what still fits. |

## Vehicles

### What a vehicle takes

```lua
Config.Fuel = {
    diesel = { 'benson', 'biff', 'mule', 'pounder', 'phantom', ... },
    electric = { 'voltic', 'raiden', 'neon', 'tezeract', 'cyclone', ... },
}
```

Planes and helicopters take kerosene. The models in `diesel` and `electric` take that fuel, every other vehicle petrol. Add your own models to the lists, add-on cars included. A player who picks another fuel gets "Your vehicle does not take this fuel."

```lua
Config.NoFuel = { 'bmx', 'cruiser', 'fixter', 'scorcher', 'tribike', 'tribike2', 'tribike3' }
```

Bicycles take no fuel. Neither do trailers and trains.

### Tank sizes

```lua
Config.Tanks = {
    automobile = 60,
    bike = 15,
    truck = 150,
    boat = 120,
    heli = 400,
    plane = 600,
    electric = 75,
}

Config.TankSizes = {
    ['adder'] = 70,
}
```

Litres (kWh) per vehicle type: `truck` applies to the diesel models, `electric` to the electric ones. A model in `Config.TankSizes` uses its own size. That list is empty by default; the entry above is an example.

Gas Station handles the fuel level as a percentage of the tank, as the fuel scripts do. The game's own level (`native`) is in litres, up to the `fPetrolTankVolume` of the vehicle's handling (65 for most cars), and Gas Station converts it. The tank size above turns the percentage into litres for the screen and the price.

## Consumption

Without a fuel script, Gas Station uses fuel itself while a vehicle is driven. A fuel script (ox_fuel, LegacyFuel and the others) keeps its own consumption, so with `enabled = 'auto'` this only runs on the game's own level (`native`).

| Key | Default | What it does |
|-----|---------|--------------|
| `enabled` | `'auto'` | `'auto'`: only without a fuel script. `true`: always, also through your fuel script (see below). `false`: never. |
| `perMinute` | `5.0` | Percent of the tank per minute at full revs. `5.0` empties a full tank in 20 minutes of full throttle. |
| `idle` | `0.1` | The share of that while the engine idles, from `0` (idling uses nothing) to `1`. In between it rises with the revs. |
| `interval` | `1000` | Milliseconds between two steps. |
| `engineOffWhenEmpty` | `true` | An empty tank stops the engine until the vehicle is filled. |
| `classes` | see `config.lua` | A factor per vehicle class (`GetVehicleClass`, 0 to 22), for example `1.5` for super cars and `0.6` for motorcycles. `0` = the class uses nothing. |
| `models` | `{}` | A factor per model, which replaces the class factor, for example `['adder'] = 2.0`. `0` = the model uses nothing. |

```lua
Config.Consumption = {
    enabled = 'auto',
    perMinute = 5.0,
    idle = 0.1,
    models = {
        ['adder'] = 2.0,   -- uses twice as much as its class
        ['police'] = 0.0,  -- police cars never run dry
    },
}
```

It works the same on Qbox, QBCore, ESX and standalone. To use it with a fuel script as well, so the classes and models above apply on your server too, set `enabled = true` and turn the fuel script's own consumption off, or vehicles use fuel twice. With ox_fuel that is `globalFuelConsumptionRate = 0.0` in its `config.lua`. The level then goes through the fuel script, so its HUD and other scripts keep reading it.

Only the driver's game counts, and only while the engine runs. The level travels with the vehicle, so the next driver starts from the same level. For rules of your own, such as less consumption for a job, use `OpenClient.ConsumptionFactor` (see [Customization](./customization.md#client-hooks)).

## Pumps

```lua
Config.Pumps = {
    models = { 'prop_gas_pump_1a', 'prop_gas_pump_1b', ... },
    range = 2.5,
    vehicleRange = 5.0,
}
```

A pump with one of these models works only at a station in [`Config.Stations`](#stations). `range` is how close the player must stand to the pump, `vehicleRange` how close the vehicle must stand to the player. The nearest vehicle in that range is filled.

## Rules

```lua
Config.Rules = {
    engineOff = true,
    driverSeatEmpty = true,
    unlocked = false,
}
```

The engine must be off and the driver's seat empty. `unlocked = true` also requires the vehicle to be unlocked. The server checks this when the screen opens and again before it takes the money.

## Stations

```lua
Config.Stations = {
    vec3(-70.21, -1761.79, 29.53),
    vec3(176.63, -1562.03, 29.26),
    -- the 27 gas stations of the map
}
```

Only a pump within `Config.Security.stationRadius` (40 metres) of one of these points shows the prompt, and the server accepts no others. A pump the server refuses answers "This pump is out of service." (`not_station`). For gas stations of your own, for example from an MLO, add their middle here. Otherwise their pumps show no prompt.

### Airfields and marinas

None of the map's 27 stations is at an airfield or a harbour, so planes, helicopters and boats cannot be filled out of the box. To add a station for them:

1. Put a pump there: a prop from `Config.Pumps.models` in your map (a YMAP or an MLO), or add the model of your own pump prop to that list.
2. Add the middle of the station to `Config.Stations`, within 40 metres of its pumps. Take the coordinates in your game, for example with your framework's coordinate command.
3. Check the distances. The player stands outside the vehicle, within `range` (2.5 metres) of the pump. The vehicle stands within `vehicleRange` (5 metres) of the player, measured to the middle of the vehicle. On a plane or a big boat the middle is far from where the player can stand. Place the pump so the player stands close to that middle (under a plane's wing, for example), or raise `vehicleRange`, which then applies at every pump.

```lua
Config.Stations = {
    -- the 27 gas stations of the map, then your own:
    vec3(x, y, z), -- your airfield: the middle of its pumps
}
```

Planes and helicopters take kerosene, boats petrol (see [What a vehicle takes](#what-a-vehicle-takes)). A big tank takes a while: 600 litres take 2 minutes at `Config.PumpSpeed = 5.0`, and the server waits that long (see [Security](#security)). With `Config.Blips.enabled = 'auto'` and no fuel script, your new station gets a blip too.

## Blips

```lua
Config.Blips = {
    enabled = 'auto',
    sprite = 361, color = 47, scale = 0.7,
}
```

`'auto'` shows a blip at every entry of `Config.Stations` only when no fuel script runs, because your fuel system keeps its own. `true` always shows them, `false` never.

## Interaction

The options of `Config.Interaction`:

| Option | Default | Meaning |
|--------|---------|---------|
| `method` | `'key'` | `'key'` (press a key at the pump) or `'target'` (ox_target or qb-target through di_core). |
| `key` | `38` | Control id of the key, `38` is `E`. |
| `keyLabel` | `'E'` | Key name shown in the prompt. |
| `targetIcon` | `'fa-solid fa-gas-pump'` | Icon of the target option. |

In both modes, only pumps of a station in `Config.Stations` offer the interaction. A restart of di_core removes every target option it added. Gas Station adds its pump option again on its own.

## Security

```lua
Config.Security = {
    rangeTolerance = 2.0,
    stationRadius = 40.0,
    maxLitres = 1000,
    refundLimit = 0,
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

The client only names the pump, the vehicle, the litres and the fuel. The server does the rest:

- It works out the vehicle's fuel and tank size from the model, and refuses another fuel.
- It prices the fill from `Config.Prices`, not from the screen, and takes the money before the fuel goes in.
- It checks again that the player stands at the pump with the vehicle beside them (`range` and `vehicleRange`, each plus `rangeTolerance`), the engine off and nobody at the wheel. The pump itself must be within `stationRadius` of a station in `Config.Stations`.
- The paid amount goes on top of what is in the tank at that moment. With ox_fuel the server sets it itself. With every other system the player's game puts it in and reports how much went in.
- What did not go in is refunded: "Not all of it fit into your tank. You got $3 back." when the tank was fuller than the screen showed, "The fuel could not go in. You got $66 back." when the fuel system failed or the game gave no answer within 8 seconds. See [Refunds](#refunds).
- The level on the screen rises only by what went in. Until the game has answered, the screen takes no new fill ("Please wait a moment.").
- A fill must fit into the tank and be a whole number of litres up to `maxLitres`.
- One request at a time. `burst` requests at once, refilled by `perSecond` per second. Malformed requests past `invalidLimit` within `invalidWindow` seconds are ignored for that long.
- An open pump screen expires after 2 minutes plus the time the vehicle's whole tank takes at `Config.PumpSpeed` (12 seconds for a 60 litre car, 2 minutes for a 600 litre plane at `5.0`). Every payment starts that time again. A payment after it ran out is refused with "The pump waited too long. Please start again." (`expired`): press `E` at the pump again.

The server does not know the props of the map, so a pump's position comes from the player's game. The server holds the player to it and to the stations. With a fuel system other than ox_fuel, the current level also comes from the game. It only decides how much still fits, never how much goes in.

### Refunds

With every fuel system but ox_fuel, the player's game reports whether a fill went in. A modified game can put the fuel in, report that it did not and get the money back. The server cannot detect that, so it keeps a record:

- Every automatic refund is printed to the server console with the character's identifier, the litres and the amount, and counted per character since di_fuel started:

```bash
[di_fuel] refund: Alex (12, ABC12345) gets 66 back on "bank" for 40 l petrol (the game says it did not go in, refund 1 of this character)
```

- `refundLimit` caps these refunds per character until di_fuel restarts. Past it, a refund is not paid but logged as owed, and the player reads "A staff member will check your refund of $66." (`refund_owed`). The default `0` means no limit.

With ox_fuel the server puts the fuel in itself, so its refunds are not counted.

Money is also owed, and never paid on its own, when the character that paid is gone by the time the answer comes (switched character or left the server), when di_fuel stops before the game answered, or when `Open.Refund` fails:

```bash
[di_fuel] OWED: Alex (12, ABC12345) is owed 66 on "bank" for 40 l petrol (not confirmed before the character left). Check it and give it back by hand.
```

Such a fill may still have gone in. Check the vehicle, then give the money back by hand. The `Open.OnOwed` hook gets each of these, for example for a Discord webhook (see [Customization](./customization.md#server-hooks)).

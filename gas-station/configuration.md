---
order: 2
---

# Configuration

All settings of Gas Station live in `config.lua`. Which fuel system the fills go into is on [Your fuel system](./fuel-systems.md).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and in the pump screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every fill and every malformed request to the server console. Refunds and money owed are always printed. |
| `Config.FuelSystem` | `'auto'` | The fuel system the fills go into. |

## The pump screen

```lua
Config.Look = {
    accent = '#09A4FC',
    currency = '$',
    numberLocale = 'en-US',
}
```

| Option | Meaning |
|--------|---------|
| `accent` | The colour of the **Refuel**, **Stop** and **Pay** buttons. |
| `currency` | Shown with every price. |
| `numberLocale` | How numbers are written: `'en-US'` shows `1.63`, `'de-DE'` shows `1,63`. |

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

Prices are per litre, for electricity per kWh. A fill is rounded up to whole dollars. `Config.Payment` hides a payment method with `false`; with only one left, it is picked already.

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.CloseAfterPay` | `true` | The screen closes after paying. The notification still shows what was paid. |
| `Config.PumpSpeed` | `5.0` | Litres per second the pump runs on the screen. |
| `Config.Shortcuts` | `{ 25, 50, 100 }` | The quick buttons, in percent of what still fits. |

## Vehicles

### What a vehicle takes

```lua
Config.Fuel = {
    diesel = { 'benson', 'biff', 'mule', 'pounder', 'phantom', ... },
    electric = { 'voltic', 'raiden', 'neon', 'tezeract', 'cyclone', ... },
}
```

Planes and helicopters take kerosene, the models in `diesel` and `electric` their fuel, every other vehicle petrol. Add your own models to the lists, add-on cars included. A player who picks another fuel gets "Your vehicle does not take this fuel."

```lua
Config.NoFuel = { 'bmx', 'cruiser', 'fixter', 'scorcher', 'tribike', 'tribike2', 'tribike3' }
```

Bicycles take no fuel at all, and neither do trailers and trains.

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

Litres (kWh) per vehicle type: `truck` is used for the diesel models, `electric` for the electric ones. A model in `Config.TankSizes` uses its own size.

Gas Station works with the fuel level as a percentage of the tank. The fuel scripts keep it that way. The game's own level (`native`) is in litres, up to the `fPetrolTankVolume` of the vehicle's handling (65 for most cars), and Gas Station converts it. The tank size above then turns the percentage into litres for the screen and the price.

## Pumps

```lua
Config.Pumps = {
    models = { 'prop_gas_pump_1a', 'prop_gas_pump_1b', ... },
    range = 2.5,
    vehicleRange = 5.0,
}
```

A pump with one of these models works when it stands within `Config.Security.stationRadius` (40 metres) of an entry in [`Config.Stations`](#stations). Pumps anywhere else show no prompt. `range` is how close the player stands to the pump, `vehicleRange` how close the vehicle stands to the player. The nearest vehicle in that range is filled.

## Rules

```lua
Config.Rules = {
    engineOff = true,
    driverSeatEmpty = true,
    unlocked = false,
}
```

The vehicle must have its engine off and nobody in the driver's seat; `unlocked = true` also requires it to be unlocked. The server checks these on opening and again before it takes the money.

## Stations

```lua
Config.Stations = {
    vec3(-70.21, -1761.79, 29.53),
    vec3(176.63, -1562.03, 29.26),
    -- the 27 gas stations of the map
}
```

Only a pump within `Config.Security.stationRadius` (40 metres) of one of these points shows the prompt, and the server only accepts those. A pump the server refuses gets "This pump is out of service." (`not_station`). If your server has gas stations of its own, for example from an MLO, add their middle here, or their pumps show no prompt.

### Airfields and marinas

None of the 27 stations of the map is at an airfield or a harbour, so planes, helicopters and boats cannot be filled out of the box. To add a station for them:

1. Put a pump there: a prop from `Config.Pumps.models` in your map (a YMAP or an MLO), or add the model of your own pump prop to that list.
2. Add the middle of the station to `Config.Stations`, within 40 metres of its pumps. Take the coordinates in your game, for example with your framework's coordinate command.
3. Check the distances. The player stands within `range` (2.5 metres) of the pump, out of the vehicle, and the vehicle within `vehicleRange` (5 metres) of the player, measured to the middle of the vehicle. On a plane or a big boat the middle is far from where the player can stand: place the pump so the player stands close to it (under a plane's wing, for example), or raise `vehicleRange`, which then counts at every pump.

```lua
Config.Stations = {
    -- the 27 gas stations of the map, then your own:
    vec3(x, y, z), -- your airfield: the middle of its pumps
}
```

Planes and helicopters take kerosene, boats petrol (see [What a vehicle takes](#what-a-vehicle-takes)). A big tank pumps for a while: 600 litres take 2 minutes at `Config.PumpSpeed = 5.0`, and the server waits that long (see [Security](#security)). With `Config.Blips.enabled = 'auto'` and no fuel script, your new station gets a blip too.

## Blips

```lua
Config.Blips = {
    enabled = 'auto',
    sprite = 361, color = 47, scale = 0.7,
}
```

With `'auto'`, Gas Station shows a blip at every entry of `Config.Stations` only when no fuel script runs: your fuel system keeps its own. `true` always shows them, `false` never.

## Interaction

| Option | Default | Meaning |
|--------|---------|---------|
| `method` | `'key'` | `'key'` (press a key at the pump) or `'target'` (ox_target or qb-target through di_core). |
| `key` | `38` | Control id of the key, `38` is `E`. |
| `keyLabel` | `'E'` | Key name shown in the prompt. |
| `targetIcon` | `'fa-solid fa-gas-pump'` | Icon of the target option. |

In both modes only pumps of a station in `Config.Stations` offer the interaction. When di_core restarts, it removes every target option it added; Gas Station adds its pump option again on its own.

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

The client only names the pump, the vehicle and how many litres in which fuel; the server does the rest:

- It works out the fuel the vehicle takes and its tank size from the model, and refuses another fuel.
- It prices the fill from `Config.Prices`, not from the screen, and takes the money before the fuel goes in.
- It checks again that the player stands at the pump, the vehicle beside them, with the engine off and nobody at the wheel. The pump itself must be within `stationRadius` of a station in `Config.Stations`.
- The paid amount goes on top of what is in the tank at that moment. With ox_fuel the server sets it itself. With every other system the player's game puts it in and answers how much went in.
- What did not go in is refunded: "Not all of it fit into your tank. You got $3 back." when the tank was fuller than the screen showed, "The fuel could not go in. You got $66 back." when the fuel system failed or the game gave no answer within 8 seconds. See [Refunds](#refunds).
- The level on the screen rises only by what really went in. Until the game has answered, the screen takes no new fill ("Please wait a moment.").
- A fill must fit into the tank and be a whole number of litres up to `maxLitres`.
- One request at a time; `burst` requests at once, refilled by `perSecond`. Malformed requests past `invalidLimit` within `invalidWindow` seconds are ignored for that long.
- An open pump screen expires. It gets 2 minutes plus the time the vehicle's whole tank takes at `Config.PumpSpeed` (12 seconds for a 60 litre car, 2 minutes for a 600 litre plane at `5.0`), and every payment starts that time again. Paying after it ran out is refused with "The pump waited too long. Please start again." (`expired`): press `E` at the pump again.

A pump's position comes from the player's game, because the server does not know the props of the map; the server holds the player to it and to the stations. With a fuel system other than ox_fuel, the current level also comes from the game; it only decides how much still fits, never how much goes in.

### Refunds

With every fuel system but ox_fuel, whether a fill went in is the word of the player's game. A modified game can put the fuel in, answer that it did not and get the money back. The server cannot see through that, so it keeps a record instead:

- Every automatic refund is printed to the server console with the character's identifier, the litres and the amount, and counted per character since di_fuel started:

```bash
[di_fuel] refund: Alex (12, ABC12345) gets 66 back on "bank" for 40 l petrol (the game says it did not go in, refund 1 of this character)
```

- `refundLimit` caps these refunds per character until di_fuel restarts. Past it, a refund is not paid but logged as owed, and the player reads "A staff member will check your refund of $66." (`refund_owed`). `0`, the default, means no limit.

With ox_fuel the server puts the fuel in itself, so its refunds are not counted.

Money is also owed, and never paid on its own, when the character that paid is gone by the time the answer comes (switched character or left the server), when di_fuel stops before the game answered, or when `Open.Refund` fails:

```bash
[di_fuel] OWED: Alex (12, ABC12345) is owed 66 on "bank" for 40 l petrol (not confirmed before the character left). Check it and give it back by hand.
```

Such a fill may still have gone in. Check the vehicle, then give the money back by hand. The `Open.OnOwed` hook gets each of these, for example for a Discord webhook (see [Customization](./customization.md#server-hooks)).

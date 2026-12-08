---
order: 3
---

# Configuration

All Garage settings are in `config.lua`. For where the garages and the vehicles come from, see [Your garages](./your-garages.md).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the garage screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every park in, park out and malformed request to the server console. |
| `Config.Source` | `'auto'` | Where the garages come from: `'auto'`, `'qbx_garages'`, `'qb-garages'`, `'esx_garage'` or `'config'`. |
| `Config.Storage` | `'auto'` | Where the vehicles are kept: `'auto'` (your framework's table, or the own table without a framework) or `'own'` (always the own table). |
| `Config.Database.table` | `'di_garage_vehicles'` | Name of the own table. Letters, digits and `_` only. |
| `Config.CloseAfterParkOut` | `true` | The screen closes after a vehicle came out. |

## The garage screen

```lua
Config.Look = {
    accent = '#09A4FC',
    currency = '$',
    numberLocale = 'en-US',
    header = true,
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the switch and of the button of a vehicle. |
| `currency` | Shown with the impound fee. |
| `numberLocale` | Number format: `'en-US'` shows `1,250`, `'de-DE'` shows `1.250`. |
| `header` | The garage's name and the close button above the switch. Without it, `Esc` closes the screen. |

A card shows what the server knows about the vehicle:

| Tile | Shown when |
|------|------------|
| Litres (or Charge) | the vehicle has a tank: the stored fuel level as litres of the tank (see [Fuel](#fuel)) |
| Kilometres | `Open.GetMileage` returns a number (see [Customization](./customization.md#server-hooks)) |
| Vehicle ID | the vehicle table has a number per vehicle (Qbox, QBCore and the own table, not ESX) |
| Plate | always |
| Vehicle note | `Open.GetNote` returns a text |

## Parking in

```lua
Config.Park = {
    range = 30.0,
    sameGarage = 'auto',
    maxListed = 60,
    tuning = 'vehicle',
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres around a garage (its point, its drop-off point and its parking spots) in which a vehicle counts as standing at the garage. Those vehicles show up under **Park in**. |
| `sameGarage` | Whether a vehicle only comes out of the garage it was parked in. `'auto'` follows your garage script: qbx_garages yes, qb-garages unless its `Config.SharedGarages` is `true`, esx_garage its `Config.Settings.restrictToGarage`, `garages.lua` no. `true` or `false` forces it. Shared garages and impounds always list what belongs to them. |
| `maxListed` | The most vehicles one list shows. |
| `tuning` | Where the mods, colours and wheels of a parked vehicle come from. `'vehicle'`: as the vehicle stands there, which is what qbx_garages, qb-garages and esx_garage do. `'stored'`: as the vehicle table has them, see below. |

With `'vehicle'` Garage works with every tuning shop, also one that does not save on its own. The price: mods are applied by the player's game, so a cheater who tunes a vehicle in their game keeps that tuning by parking it in. No garage can tell such a vehicle from one that came out of a shop.

With `'stored'` parking in only stores the condition of the vehicle (fuel, health, dirt, broken doors, windows and tyres). Mods, colours and wheels only change when your tuning shop writes the vehicle table itself (`mods` in `player_vehicles`, `vehicle` in `owned_vehicles`, or `exports.di_garage:SetVehicleProperties` with the own table). Test it with your shop before you switch: with a shop that does not save, tuning is gone after the next park in.

## Parking out

```lua
Config.Spawn = {
    clearance = 2.5,
    engineOn = false,
    warp = false,
    locked = false,
}
```

| Option | Meaning |
|--------|---------|
| `clearance` | Metres around a parking spot that must be free of vehicles. With every spot taken, the player is asked to wait. |
| `engineOn` | The engine runs when the vehicle comes out. |
| `warp` | The player sits in the driver's seat right away. |
| `locked` | The doors are locked when the vehicle comes out. |

## The impound

```lua
Config.Impound = {
    fee = 'auto',
    default = 500,
    percent = 2,
    payment = { 'cash', 'bank' },
    returnOnStart = 'auto',
}
```

| Option | Meaning |
|--------|---------|
| `fee` | `'auto'` takes the price your server already has (see below). A number sets one fee for every vehicle at every impound. |
| `default` | The fee where `'auto'` finds no price. |
| `percent` | Qbox and QBCore: percent of the vehicle's list price, for a vehicle that was left outside and has no depot price. |
| `payment` | The accounts the fee is taken from, tried in this order. The first one with enough money pays. |
| `returnOnStart` | Qbox and QBCore: vehicles left outside go back to the garage they were last parked in, for free, when the server starts. `'auto'` follows qb-garages' `Config.AutoRespawn` when the garages come from qb-garages, otherwise it is off. `true` or `false` force it. See below. |

With `'auto'` the fee is the first of these that exists: the depot price of the vehicle (Qbox and QBCore `depotprice`, or the fee set with `exports.di_garage:ImpoundVehicle`), the fee of the impound itself (`cost` in esx_garage's config, `fee` in `garages.lua`), `percent` of the list price (Qbox and QBCore), and `default`. `Open.GetImpoundFee` in `server/open.lua` can change the result per player and vehicle.

`returnOnStart` works on `player_vehicles` only (Qbox and QBCore). It only runs while no player is online, so on a server start. A restart of `di_garage` on a running server does nothing and says why in the console, so a vehicle someone still drives is never put back. Vehicles that still stand in the world, vehicles at the impound (a depot price above 0), seized vehicles (`state = 2`) and vehicles without a garage stay where they are. The console shows how many went back:

```bash
[di_garage] 4 vehicle(s) left outside went back to their garage
```

## Fuel

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.FuelSystem` | `'auto'` | The fuel script the level is read from when a vehicle is parked in and written to when it comes out: `'ox_fuel'`, `'qb-fuel'`, `'LegacyFuel'`, `'cdn-fuel'`, `'ps-fuel'`, `'lj-fuel'`, `'qs-fuelstations'` or `'native'` (the game's own level). `'auto'` takes the first that runs. |
| `Config.Tanks` | see below | Tank size in litres per kind of vehicle. |
| `Config.TankSizes` | `{}` | Tank size of single models, for example `['adder'] = 70`. |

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
```

The fuel level is stored as a percentage. The tile shows it as litres of the tank: 50 percent of a 60 litre tank reads `30 / 60 l`. Bicycles have no tile.

With [Gas Station](../gas-station/README.md) (`di_fuel`) installed, Garage reads the tank sizes, the electric models and the models without fuel from its config instead, so the garage shows the same litres as the pump. Electric vehicles then show their charge in kWh.

For another fuel script, see `Open.GetFuel`, `Open.SetFuel` and the client hooks of the same name in [Customization](./customization.md).

## At the garage

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    range = 2.0,
    vehicleRange = 5.0,
    inVehicle = true,
    targetIcon = 'fa-solid fa-warehouse',
}
```

| Option | Meaning |
|--------|---------|
| `method` | On foot: `'auto'` uses a target where the garage has an attendant and ox_target or qb-target runs, and the key everywhere else. `'key'` or `'target'` forces one. In a vehicle it is always the key. |
| `key`, `keyLabel` | The control id of the key (38 = E) and the letter in the prompt. |
| `range` | Metres from the garage's point in which it opens on foot. |
| `vehicleRange` | Metres from the point or the drop-off point in which it opens from the driver's seat. |
| `inVehicle` | `false`: the garage only opens on foot. Vehicles are then parked in by standing next to them. |
| `targetIcon` | The icon of the target option. |

```lua
Config.Marker = {
    enabled = true,
    type = 27,
    color = { 9, 164, 252, 140 },
    dropColor = { 244, 39, 40, 140 },
    size = 1.0,
    drawDistance = 25.0,
}
```

The marker is drawn at every garage point without an attendant, and at the drop-off points while the player drives (in `dropColor`).

```lua
Config.Ped = {
    default = false,
    scenario = 'WORLD_HUMAN_CLIPBOARD',
    spawnDistance = 60.0,
}
```

| Option | Meaning |
|--------|---------|
| `default` | A ped model for every garage point that names none, for example `'s_m_y_valet_01'`. `false` leaves those points with a marker. Garages that name an attendant (esx_garage, `garages.lua`) always get theirs. |
| `scenario` | What the attendants do while they wait. |
| `spawnDistance` | Metres from which an attendant exists. |

## Blips

```lua
Config.Blips = {
    enabled = true,
    scale = 0.7,
    fallback = false,
    car = { sprite = 357, color = 3 },
    boat = { sprite = 356, color = 3 },
    air = { sprite = 360, color = 3 },
    impound = { sprite = 68, color = 3 },
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false` shows no blips at all. |
| `scale` | Size of the blips that bring none of their own. |
| `fallback` | `true` gives public garages and impounds without a blip the one for their kind. Job and gang garages only show a blip they define themselves. |
| `car`, `boat`, `air`, `impound` | The blip per kind of garage, used by `fallback` and by `blip = true` in `garages.lua`. |

A garage that brings its own blip (qbx_garages, qb-garages, esx_garage, `garages.lua`) keeps it. A player only sees the blips of garages they may open.

## The own garage list

`garages.lua` is used when the server has none of qbx_garages, qb-garages and esx_garage, or with `Config.Source = 'config'`.

```lua
Garages = {
    pillbox = {
        label = 'Pillbox Garage',
        kind = 'public',
        vehicles = 'car',
        points = {
            {
                coords = vec4(218.66, -804.08, 30.75, 65.69),
                spawns = { vec4(229.33, -805.01, 30.54, 156.79) },
                ped = 's_m_y_valet_01',
                blip = true,
            },
        },
    },
    police = {
        label = 'Police Garage',
        kind = 'job',
        vehicles = 'car',
        groups = { police = 0 },
        shared = true,
        points = {
            { coords = vec4(454.6, -1017.4, 28.4, 0.0), spawns = { vec4(438.4, -1018.3, 27.7, 90.0) } },
        },
    },
    impound = {
        label = 'Impound Lot',
        kind = 'impound',
        vehicles = 'car',
        fee = 500,
        points = {
            { coords = vec4(400.45, -1630.87, 29.29, 228.88), spawns = { vec4(407.2, -1645.58, 29.31, 228.28) }, blip = true },
        },
    },
}
```

| Field | Meaning |
|-------|---------|
| key (`pillbox`) | The garage's id. Vehicles remember it, so do not rename a garage that is in use. |
| `label` | The name on the screen, the prompt and the blip. |
| `kind` | `'public'`, `'job'`, `'gang'` or `'impound'`. |
| `vehicles` | `'car'` (everything on wheels), `'boat'` or `'air'`. Leave it out to take everything. |
| `groups` | Who opens a job or gang garage: a name (`'police'`), a list of names (`{ 'police', 'sheriff' }`, any grade) or names with a minimum grade (`{ police = 0, ambulance = 2 }`). Gangs exist on Qbox and QBCore only. |
| `shared` | `true`: everyone who opens the garage takes out every vehicle parked in it (a fleet). Without it everyone only sees their own vehicles. |
| `fee` | An impound's price per vehicle. |
| `points` | One or more places of the garage. |

A point:

| Field | Meaning |
|-------|---------|
| `coords` | `vec4`: where the screen opens. The attendant stands here and faces `w`. |
| `spawns` | A list of `vec4`: the parking spots. A vehicle comes out on the first free one. |
| `drop` | `vec3`: where the garage opens from the driver's seat. Default: the first parking spot. |
| `ped` | A ped model for the attendant, or `false` for a marker. Default: `Config.Ped.default`. |
| `blip` | `true` (the blip of `Config.Blips` for this kind), `false`, or `{ sprite, color, scale, name }`. |

Boats need a parking spot on the water and aircraft one with room around it. The impounds of the list each take one kind of vehicle, so a boat that was left outside comes back at the boat impound.

## Standalone

```lua
Config.Admin = {
    addCommand = 'addvehicle',
}
```

With the own table, an admin (di_core's `Config.AdminAce`) sits in the driver's seat of a vehicle and types `/addvehicle [server id]`. The vehicle then belongs to that player, or to the admin without an id. `addCommand = false` removes the command. On Qbox, QBCore and ESX the command does not exist: vehicles come from your vehicle shop.

Impound fees need a money system: on standalone, connect yours in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md)), or set `Config.Impound.fee = 0`.

## Security

```lua
Config.Security = {
    rangeTolerance = 3.0,
    maxProps = 65536,
    lockQbxGarages = true,
    burst = 4,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `rangeTolerance` | Metres the server allows over the ranges above, for lag. |
| `maxProps` | Bytes: the most the stored state of one vehicle may take. |
| `lockQbxGarages` | Qbox: while Garage uses the list of qbx_garages, qbx_garages refuses its own park in and park out, so no vehicle comes out twice through both scripts. Needs a qbx_garages with hooks (`exports.qbx_garages:registerHook`); the console says so when yours has none. |
| `burst`, `perSecond` | How many requests a player may send at once, and how many are refilled per second. |
| `invalidLimit`, `invalidWindow` | More malformed requests than `invalidLimit` within `invalidWindow` seconds, and the player's requests are ignored for that long. The console names the player. |

Only change these if you know why.

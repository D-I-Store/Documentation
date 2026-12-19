---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_hud`).

## General

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Locale` | `'auto'` | The language of the compass letters and the speed unit. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Writes to the server console when an odometer report was too fast. |
| `Config.ToggleCommand` | `'hud'` | The command that hides and shows the whole HUD. `false` for none. |
| `Config.Scale` | `1.0` | The size of the whole HUD. `1.2` is a fifth larger. The game's own minimap keeps its size. |

## Colours

```lua
Config.Colors = {
    accent = '#09A4FC',   -- the compass letter, the weapon name
    money = '#8ED336',    -- the currency sign and a gain of cash
    loss = '#FD4264',     -- a loss of cash
    food = '#F7C329',
    drink = '#09A4FC',
    stress = '#B580E9',
    fuel = '#FCC73D',
    warning = '#FCC73D',  -- an engine that is damaged
    danger = '#FD4264',   -- an engine that is about to die, little fuel
}
```

## Top right

```lua
Config.Info = {
    enabled = true,
    clock = 'real',
    dateFormat = 'YYYY.MM.DD',
    showId = true,
    showPlayers = true,
    logo = 'icons/logo.svg',
    playersInterval = 10,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `clock` | `'real'` | `'real'` shows the time of the player's computer, `'game'` the time and date in the game. |
| `dateFormat` | `'YYYY.MM.DD'` | `YYYY`, `MM` and `DD` are filled in, so `'DD.MM.YYYY'` works too. `false` hides the date. |
| `showId` | `true` | The server ID of the player. |
| `showPlayers` | `true` | Players online and the slots of the server (`sv_maxclients`). |
| `logo` | `'icons/logo.svg'` | Your server logo, 39 x 25 pixels on a 1080p screen. A file in `html/` or an address the game can load, such as `'https://...'` or `'nui://my_resource/logo.png'`. `false` hides it. |
| `playersInterval` | `10` | Seconds between two updates of the player count. |

> [!TIP]
> Put your own logo into `html/` and set `logo = 'my-logo.png'`. Add the file to `files` in the `fxmanifest.lua` when it is not an SVG in `html/icons/`.

## Voice

```lua
Config.Voice = {
    enabled = true,
    ranges = { '#09A4FC', '#82DB59', '#FD4264' },
}
```

The microphone is white while the player talks and grey otherwise. Under it, bars show the voice range, drawn like the signal bars of the phone: one bar per entry in `ranges`, as many lit as the range has (1 for pma-voice's first range, whisper, 2 for the second and so on). The lit bars take the colour of the range, the others stay grey. For pma-voice's three ranges keep three colours; with more ranges add a colour for each.

## Weapon

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Weapon.enabled` | `true` | The name of the weapon in the hands. |
| `Config.Weapon.showAmmo` | `true` | The rounds in the magazine and the rounds left, as `0032 / 160`. |

The names come from `shared/weapons.lua`, see [Customization](./customization.md#weapon-names).

## Minimap

```lua
Config.Map = {
    enabled = true,
    show = 'always',
    items = { 'phone', 'gps' },
    vehicleWithItem = true,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `show` | `'always'` | `'always'`: the map always shows. `'vehicle'`: only in a vehicle, like a navigation system. `'item'`: only with one of `items` in the inventory. |
| `items` | `{ 'phone', 'gps' }` | With `'item'`: the items that show the map. One is enough. |
| `vehicleWithItem` | `true` | With `'item'`: a vehicle shows the map too, as if it had a navigation system. |

The HUD only shows and hides the game's own minimap. Its place, its size and the health and armour bars under it stay the game's.

## Hunger and thirst

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Status.enabled` | `true` | The two hexagons. Each one empties from the top. |
| `Config.Status.low` | `20` | Below this many percent the hexagon blinks. |

On Qbox the values come from the player's metadata, on ESX from esx_status. A server without them shows full hexagons. Another system goes into `OpenClient.GetStatus`, see [Customization](./customization.md#hunger-and-thirst).

## Stress

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Stress.enabled` | `true` | A third hexagon beside hunger and thirst. It fills up from the bottom with the stress. |
| `Config.Stress.hideWhenCalm` | `true` | The hexagon only shows while the player has some stress. |
| `Config.Stress.high` | `80` | From this many percent on the hexagon blinks. |

The HUD only shows the stress, it does not raise or lower it. The value comes from esx_status (a status named `stress`) or from the player's metadata `stress`, where Qbox keeps it. What raises it (shooting, fast driving) and what lowers it (items) stays with your framework and your other resources. A server without stress never shows the hexagon. Another system goes into `OpenClient.GetStress`, see [Customization](./customization.md#stress).

## Cash

```lua
Config.Money = {
    enabled = true,
    account = 'cash',
    currency = '$',
    thousands = '.',
    change = true,
    changeTime = 4000,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `account` | `'cash'` | The di_core account that shows. Cash that is an inventory item counts too (see di_core's `Config.Accounts`). |
| `currency` | `'$'` | The sign before the amount, `'€'` for euros. |
| `thousands` | `'.'` | The separator of thousands: `25.548.421`. `','` or `' '` work too. |
| `change` | `true` | Shows `+ 250` in green or `- 250` in red after the amount when the cash changes. Changes in quick succession add up. |
| `changeTime` | `4000` | How long it shows, in milliseconds. |

## Location

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Location.enabled` | `true` | The street, the area and the compass letter. |
| `Config.Location.directions` | `8` | `8` shows NE, SE, SW and NW too, `4` only N, E, S and W. |
| `Config.Location.compass` | `'camera'` | `'camera'`: where the player looks. `'ped'`: where the player's body or vehicle points. |

## Speedometer

```lua
Config.Speedometer = {
    enabled = true,
    unit = 'kmh',
    max = 'auto',
    digits = 3,
    odometer = true,
    lowFuel = 15,
    engineWarning = 600,
    engineDanger = 300,
    noFuel = { [13] = true },
    seatbelt = true,
    cruise = true,
    nitro = true,
    noSeatbelt = { [8] = true, [13] = true, [14] = true, [15] = true, [16] = true, [21] = true },
    altitude = true,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `unit` | `'kmh'` | `'kmh'` or `'mph'`. The odometer follows (kilometres or miles). |
| `max` | `'auto'` | The speed of a full ring. `'auto'` takes the top speed of the vehicle, rounded up to the next 20, so every car fills its own ring. A number fixes it for every vehicle. |
| `digits` | `3` | `058`: the leading zeros show in grey. |
| `odometer` | `true` | The distance the vehicle has driven, see below. |
| `lowFuel` | `15` | Below this many percent the fuel icon turns red and blinks. |
| `engineWarning` | `600` | Engine health (0 to 1000) below which the engine icon turns yellow. |
| `engineDanger` | `300` | Below this it turns red and blinks. |
| `noFuel` | `{ [13] = true }` | Vehicle classes (the number of `GetVehicleClass`) without fuel. Their fuel ring and icon stay hidden. 13 is bicycles. |
| `seatbelt` | `true` | The seatbelt light over the speed: grey while the player is buckled up, white with a racing harness, red while not (blinking while the vehicle moves). |
| `cruise` | `true` | The cruise control light. It only shows while the cruise control holds the speed. |
| `nitro` | `true` | The nitro light. It shows while the vehicle has nitro and turns blue while the nitro burns. |
| `noSeatbelt` | motorcycles, bicycles, boats, helicopters, planes, trains | Vehicle classes without a seatbelt light. |
| `altitude` | `true` | In a helicopter or a plane the field of the odometer shows the height above the sea, in metres (feet with `mph`). |

The doors icon turns white while a door, the bonnet or the boot is open. The engine icon is dim while the engine is off.

### Dashboard lights

The lights over the speed only show what your server has. The seatbelt comes from the player's state bags `seatbelt` and `harness` (qbx_seatbelt and many others set them), the cruise control from qbx_cruise or a state bag `cruise`, and the nitro from the vehicle's state bags `nitro` and `nitroFlames` or the event `hud:client:UpdateNitrous`. A server without one of them never shows its light. Other systems go into the hooks, see [Customization](./customization.md#dashboard-lights).

### The odometer

Each vehicle counts the distance it drives. The server keeps it per number plate in the resource's own storage (KVP), so it works on every framework and needs no database. The driver reports the distance every 30 seconds and when leaving the vehicle; the server believes at most about 500 km/h. Passengers see the same value. Other resources read and set it with the exports `GetOdometer` and `SetOdometer`, see [Customization](./customization.md#odometer).

## Scoreboard

```lua
Config.Score = {
    left = '#B580E9',
    right = '#82DB59',
}
```

The colours of the two teams when the resource that shows the board names none. How to show it: [Customization](./customization.md#scoreboard).

## The game's own HUD

```lua
Config.HideGameHud = {
    areaName = true,
    streetName = true,
    vehicleName = true,
    vehicleClass = true,
    cash = true,
    weaponIcon = true,
}
```

The parts the game draws itself and the HUD replaces. Set one to `false` to keep the game's part.

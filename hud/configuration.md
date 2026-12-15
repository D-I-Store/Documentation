---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_hud`).

## General

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Locale` | `'auto'` | The language of the compass letters and the speed unit. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Writes to the console where the minimap was placed (F8) and when an odometer report was too fast (server console). |
| `Config.ToggleCommand` | `'hud'` | The command that hides and shows the whole HUD. `false` for none. |
| `Config.Scale` | `1.0` | The size of the whole HUD. `1.2` is a fifth larger. The minimap follows. |

## Colours

```lua
Config.Colors = {
    accent = '#09A4FC',   -- the compass letter, the weapon name
    health = '#81C514',
    armour = '#09A4FC',
    money = '#8ED336',    -- the currency sign and a gain of cash
    loss = '#FD4264',     -- a loss of cash
    food = '#F7C329',
    drink = '#09A4FC',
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

## Voice and radio

```lua
Config.Voice = {
    enabled = true,
    ranges = { '#09A4FC', '#82DB59', '#FD4264' },
    radio = '#FCC73D',
    radioTalking = '#82DB59',
}
```

The microphone is white while the player talks and grey otherwise. Its dot takes the colour of the voice range: the first colour for pma-voice's first range (whisper), the second for the second and so on. The radio is white with its waves while the player is in a radio channel, and its dot turns from `radio` to `radioTalking` while the player talks on the radio.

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
    place = true,
}
```

| Key | Default | Meaning |
|-----|---------|---------|
| `show` | `'always'` | `'always'`: the map always shows. `'vehicle'`: only in a vehicle, like a navigation system. `'item'`: only with one of `items` in the inventory. |
| `items` | `{ 'phone', 'gps' }` | With `'item'`: the items that show the map. One is enough. |
| `vehicleWithItem` | `true` | With `'item'`: a vehicle shows the map too, as if it had a navigation system. |
| `place` | `true` | Moves the game's minimap into the frame above the bars. Turn it off when another resource places the minimap. |

The map follows `Config.Scale`, the game's safe zone and wide screens by itself.

## Health and armour

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Bars.enabled` | `true` | The two bars under the map. Health blinks below 20 percent. |
| `Config.Bars.hideArmourWhenEmpty` | `false` | Hides the armour bar while the player wears none. |

## Hunger and thirst

| Key | Default | Meaning |
|-----|---------|---------|
| `Config.Status.enabled` | `true` | The two hexagons. Each one empties from the top. |
| `Config.Status.low` | `20` | Below this many percent the hexagon blinks. |

On Qbox the values come from the player's metadata, on ESX from esx_status. A server without them shows full hexagons. Another system goes into `OpenClient.GetStatus`, see [Customization](./customization.md#hunger-and-thirst).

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

The doors icon turns white while a door, the bonnet or the boot is open. The engine icon is dim while the engine is off.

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

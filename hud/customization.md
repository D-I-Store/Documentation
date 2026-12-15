---
order: 2
---

# Customization

`client/open.lua` holds one hook per value the HUD reads from your server, and `shared/weapons.lua` the weapon names. Both stay editable when the resource is escrowed. Change a hook when your server uses another system than the ones it reads by itself.

## Hooks

| Hook | Returns | Default |
|------|---------|---------|
| `OpenClient.GetStatus()` | `hunger, thirst` from 0 to 100, or `nil` for a value your server does not have | esx_status, then the player's metadata (Qbox) |
| `OpenClient.GetVoice()` | `{ talking, range, radio, radioTalking }` | pma-voice |
| `OpenClient.GetFuel(vehicle)` | the fuel from 0 to 100 | the state bag `fuel` (ox_fuel and others), then LegacyFuel, cdn-fuel, ps-fuel or lj-fuel, then the game's value |
| `OpenClient.WeaponLabel(hash)` | the name to show, or `nil` | `shared/weapons.lua`, then the label of ox_inventory |
| `OpenClient.HasMapItem()` | `true` when the player carries an item of `Config.Map.items` | di_core's `HasItem` |
| `OpenClient.IsHidden()` | `true` hides the whole HUD for now | pause menu, faded screen, player switch, cutscene |

### Hunger and thirst

For a status resource with its own export:

```lua
function OpenClient.GetStatus()
    local status = exports.my_status:GetStatus()
    return status.food, status.water
end
```

Return `nil` for a value you do not have: its hexagon stays full.

### Voice

For another voice system, return the same table:

```lua
function OpenClient.GetVoice()
    return {
        talking = NetworkIsPlayerTalking(PlayerId()),
        range = exports.my_voice:GetRange(),       -- 1, 2, 3: the colour from Config.Voice.ranges
        radio = exports.my_voice:IsOnRadio(),
        radioTalking = exports.my_voice:IsRadioTalking(),
    }
end
```

### Fuel

```lua
function OpenClient.GetFuel(vehicle)
    return exports.my_fuel:GetFuel(vehicle)
end
```

### Weapon names

`shared/weapons.lua` maps the spawn name of each weapon of the game to the name the HUD shows. Add your own weapons the same way:

```lua
Weapons = {
    WEAPON_PISTOL = 'Pistol',
    WEAPON_MY_RIFLE = 'My Rifle',
}
```

A weapon that is missing there shows the label ox_inventory gives it. A weapon without any name shows nothing.

## Exports

All exports of the HUD are client exports, except the odometer.

### Scoreboard

A board of two teams with their scores and a timer at the top centre, for gang wars, paintball and other rounds.

| Export | Returns |
|--------|---------|
| `ShowScore(data)` | Nothing. Shows the board, or replaces the one on screen. |
| `UpdateScore(data)` | Nothing. Changes the scores and the time of the board on screen. Only the fields you pass change. |
| `HideScore()` | Nothing. Hides the board. |

```lua
exports.di_hud:ShowScore({
    left = { name = 'The Ballas', score = 0 },
    right = { name = 'The Families', score = 0, color = '#82DB59' },   -- color is optional
    time = 900,                                                          -- seconds, counts down; leave it out for no timer
})

exports.di_hud:UpdateScore({ left = { score = 272 } })
exports.di_hud:HideScore()
```

The timer turns red in the last ten seconds. From a server script, send the same data to one player or to everybody:

```lua
TriggerClientEvent('di_hud:client:score', -1, data)          -- shows the board
TriggerClientEvent('di_hud:client:score', -1, data, true)    -- updates it
TriggerClientEvent('di_hud:client:score', -1, false)         -- hides it
```

### Hiding the HUD

| Export | Returns |
|--------|---------|
| `SetHidden(hidden)` | Nothing. `true` hides the HUD while your resource needs the screen, `false` shows it again. |
| `IsVisible()` | `true` while the HUD shows. |

Each resource hides only for itself: the HUD comes back when every resource that hid it has called `SetHidden(false)` or has stopped.

```lua
exports.di_hud:SetHidden(true)    -- your menu opens
exports.di_hud:SetHidden(false)   -- your menu closes
```

### Odometer

Server exports, in kilometres:

| Export | Returns |
|--------|---------|
| `GetOdometer(plate)` | The distance the vehicle with this plate has driven. |
| `SetOdometer(plate, km)` | `true` when it was set. For a dealer that sells used cars or a garage that resets it. |

```lua
local km = exports.di_hud:GetOdometer('ABC 123')
exports.di_hud:SetOdometer('ABC 123', 48250)
```

## Texts

`locales/en.lua` and `locales/de.lua` hold the compass letters, the speed units and the line `/hud` writes. For your own language, copy `locales/en.lua`, name it after your code and change `Locales.en` to that code.

## The page

The HUD is plain HTML, CSS and JavaScript in `html/`, without a build step. Every size in `html/style.css` is a pixel value of a 1080p screen times `--u`, so a change keeps working at any resolution.

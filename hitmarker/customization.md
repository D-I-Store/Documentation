---
order: 2
---

# Customization

`client/open.lua` and `server/open.lua` stay editable when the resource is escrowed. They hold the hooks below; change them to fit your server.

## Client hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `OpenClient.CanShow(hit)` | `true` | Whether a hit shows: its sound and its number. Return `false` to hide it, e.g. in a safe zone, on a team mate or while your HUD is hidden. |
| `OpenClient.OnHit(hit)` | nothing | Called once for every hit that showed, when its damage is final. E.g. for your own statistics. |
| `OpenClient.Notify(message, kind)` | the notification of di_core | Messages of the script (the reset in the menu). |

`hit` holds:

| Field | What it holds |
| --- | --- |
| `victim` | The ped, as an entity handle on this client. |
| `player` | `true` when the victim is another player's ped. |
| `damage` | The damage the number shows, whole. |
| `headshot` | `true` for a hit on the head. |
| `killed` | `true` when the hit killed the victim. |
| `armour` | `true` when the victim still wears armour after the hit. |
| `confirmed` | `true` when the server named the damage (a ped another client owns). |

For a hit on a ped another client owns, `CanShow` is asked when the game reports the hit (before the sound). When the server's answer comes first, it is asked once more for the number. `OnHit` gets the final damage: the server's when it confirmed the hit.

### Hide hits on team mates

```lua
function OpenClient.CanShow(hit)
    if hit.player and LocalPlayer.state.team then
        local index = NetworkGetPlayerIndexFromPed(hit.victim)
        local serverId = index ~= -1 and GetPlayerServerId(index)
        if serverId and Player(serverId).state.team == LocalPlayer.state.team then
            return false
        end
    end
    return true
end
```

## Server hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `Open.CanConfirm(src, hit)` | `true` | Whether the server tells the shooter (`src`) what a hit on a ped another client owns dealt. Return `false` to keep it quiet, e.g. in a safe zone. |

`hit` holds `victim` (the ped on the server), `player`, `damage` (whole, `0` when the shooter's game named none), `headshot`, `killed` and `weapon` (the weapon's hash). Only the shooter's number is concerned: their sound plays anyway, and with `Config.Confirm.timeout` above `0` a hit without an answer still shows the shooter's own reading after the timeout.

A hit another resource cancelled before di_hitmarker saw it is never confirmed. Start di_hitmarker after your anticheat.

## The settings menu

`/hitmarker` (rename it in `Config.Command`) opens the menu. Every player sets their own:

| Row | What it does |
| --- | --- |
| Damage numbers | On or off. |
| Hit sound | On or off. Also switches the armour crack sound. |
| Hit sound effect | Picks one of `Config.Sounds`. It plays once as a preview. |
| Headshot sound | On or off. Off: a headshot plays the hit sound. |
| Headshot sound effect | Picks one of `Config.Sounds`, with a preview. |
| Font | Picks one of `Config.Fonts`. |
| Colour: Health, Armour, Headshot | Picks one of `Config.Colors`. |
| Show a test | Three numbers in front of the player, each with its sound: a hit on health, one that breaks the armour and a headshot. |
| Reset to default | Brings back `Config.Defaults`. |
| Close | Closes the menu. |

Arrow keys up and down pick a row, left and right change its value, Enter switches or picks it, Esc or Backspace close the menu. The mouse works too: click a row, or the arrows next to a value. Every change is saved at once on the player's PC. Without sounds in `Config.Sounds` the sound rows are left out.

## Exports

### Client

```lua
exports.di_hitmarker:OpenMenu()                      -- opens the settings menu
exports.di_hitmarker:CloseMenu()                     -- closes it
exports.di_hitmarker:IsEnabled()                     -- false while a script switched the hitmarker off
exports.di_hitmarker:SetEnabled(state)               -- false: no sounds and no numbers; true: back on
exports.di_hitmarker:GetSettings()                   -- a copy of the player's settings
exports.di_hitmarker:SetSettings(patch)              -- changes and saves fields, returns the settings
exports.di_hitmarker:ShowDamage(coords, damage, kind) -- a number of your own, returns whether it shows
```

- `SetEnabled` is not saved: every start begins switched on, and the player's own settings stay as they are. Use it for a minigame, a cutscene or a menu of your own.
- `GetSettings` and `SetSettings` use the fields of `Config.Defaults`: `numbers`, `hitSound`, `hitSoundId`, `headshotSound`, `headshotSoundId`, `font` and `colors = { health, armor, headshot }`. A field that is missing or wrong in `patch` keeps its value. A colour may be any `#rrggbb` here, also one the palette lacks.
- `ShowDamage` draws a number that rises from `coords` (a `vector3`), in the player's font and the colour of `kind` (`'health'`, `'armor'` or `'headshot'`, `'health'` when left out). It plays no sound and shows nothing while the player has the numbers off or the hitmarker is switched off.

```lua
-- A number over a ped for damage your own script dealt.
local coords = GetEntityCoords(ped) + vector3(0.0, 0.0, 1.0)
exports.di_hitmarker:ShowDamage(coords, 25, 'armor')
```

### Server

```lua
exports.di_hitmarker:SetEnabled(source, state) -- switches a player's hitmarker off (false) or on (true)
```

It returns `false` when the player is not online. Like the client export it is not saved.

## Your own sounds

1. Put the file into `html/sounds/`, e.g. `html/sounds/bell.ogg`. Use a plain file name without spaces.
2. Add it to `Config.Sounds`:

```lua
{ id = 'bell', label = 'Bell', file = 'bell.ogg' },
```

3. Restart the resource. The sound is in the menu for the hit and for the headshot. Short sounds work best: every hit plays one.

To replace the armour crack sound, put your file into `html/sounds/` and name it in `Config.ArmourCrackSound`.

## Texts

The menu's texts and the colour names are in `locales/en.lua` and `locales/de.lua`. A colour of `Config.Colors` with `label = 'color_pink'` takes its name from a key `color_pink` you add to both files.

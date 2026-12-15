---
order: 2
---

# Customization

`client/open.lua` and `server/open.lua` stay editable when the resource is escrowed. They hold the hooks below; change them to fit your server.

## Client hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `OpenClient.Notify(message, kind)` | the notification of di_core | Messages of the client, e.g. "You cannot use tracers.". |
| `OpenClient.CanOpenMenu()` | `true` | An extra rule before the settings menu opens, e.g. not while dead or handcuffed. Return `false` to keep it closed. |
| `OpenClient.CanTrace(weapon, followed)` | `true` | Asked for every round that would draw a line. Return `false` to draw none. `weapon` is the weapon hash, `followed` the server id the export `Follow` set, `nil` for the player's own rounds. Keep it light: it runs for every round. |
| `OpenClient.OnSettingsChanged(settings)` | nothing | The player changed a setting, in the menu or through an export. `settings = { enabled, color }`, the colour as hex. |

### No tracers in a safe zone

```lua
function OpenClient.CanTrace(weapon, followed)
    return LocalPlayer.state.inSafeZone ~= true
end
```

### No menu while dead

```lua
function OpenClient.CanOpenMenu()
    return not IsEntityDead(cache.ped)
end
```

## Server hooks

| Hook | Default | What it is for |
| --- | --- | --- |
| `Open.CanUse(src, allowed)` | `allowed` | Whether a player may use tracers. Asked only with `Config.Access.enabled = true`. `allowed` is the answer of `Config.Access`; return `true` or `false` to decide yourself, e.g. from a VIP system of your own. |

### Tracers for VIPs of your own system

```lua
function Open.CanUse(src, allowed)
    if allowed then return true end
    return exports.my_vip:IsVip(src) == true
end
```

The server asks this hook when the player loads, when their job or gang changes and every time they open the menu.

## Commands

| Command | What it does |
| --- | --- |
| `/tracer` | Opens the settings menu: tracers on or off and the colour. Rename it in `Config.Command`. |

With `Config.Key` the menu also has a key, which every player can change in the game's key bindings.

## Exports

All exports are on the client.

```lua
exports.di_tracer:Follow(serverId)    -- draw this player's tracers instead of the own ones
exports.di_tracer:Follow(nil)         -- back to the own tracers
exports.di_tracer:GetFollowed()       -- the server id Follow set, or nil
exports.di_tracer:OpenMenu()          -- opens the settings menu, as /tracer does
exports.di_tracer:IsEnabled()         -- true when the player's own tracers draw (setting on and access)
exports.di_tracer:SetEnabled(enabled) -- switches the own tracers on or off and saves it
exports.di_tracer:GetColor()          -- the player's colour as hex, e.g. '#ffe14d'
exports.di_tracer:SetColor(hex)       -- sets a colour of Config.Colors and saves it; false for any other
```

`SetEnabled` and `SetColor` save the setting like the menu does and call `OpenClient.OnSettingsChanged`. Use them to put the tracer settings into a settings screen of your own, and set `Config.Command = false` when players should only use yours.

## Spectate

A player sees only their own tracers. A spectate tool for admins can switch them to the watched player's shots, so the admin sees where that player fires. The [Admin Menu](../admin-menu/README.md) (`di_admin`) does this by itself. For a spectate tool of your own:

```lua
-- In the client part of your spectate tool:
local function startSpectate(targetServerId)
    -- ... your spectate code ...
    exports.di_tracer:Follow(targetServerId)
end

local function stopSpectate()
    -- ... your spectate code ...
    exports.di_tracer:Follow(nil)
end
```

While it follows a player:

- The lines show that player's rounds, from their muzzle to their impacts, in the admin's own colour.
- They show no matter whether the admin's own tracers are on or off, and whatever `Config.Access` says.
- The admin's own rounds draw nothing.
- Lines on screen are cleared on every switch, so no line of the last player stays behind.
- While the watched player is not near enough for the game to know them, nothing is drawn; their lines come back once they are in range again.

`Follow` with the admin's own server id works too and draws the own tracers even when they are switched off.

> [!NOTE]
> The end point of a round without an impact (into the sky) comes from the camera on the admin's screen. A spectate tool that shows the watched player's view gets their aim; one with a free camera may end such a line in another direction. Rounds that hit something always end at the hit.

## Locales

`locales/en.lua` and `locales/de.lua` hold every text. `Config.Locale = 'auto'` takes the language of di_core. To add a colour to the palette with a name in both languages, add `color_<id>` to both files.

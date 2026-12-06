---
order: 1
---

# Configuration

All settings of Compass & Ping live in `config.lua`. This page covers the compass, the ping rules, the ping kinds, the look and the security settings. Who sees a ping has a page of its own: [Who sees a ping](./sharing.md).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts. `'auto'` uses di_core's `Config.Locale`. A fixed code sets it for the compass only. See [Customization](./customization.md#languages). |
| `Config.Debug` | `false` | Prints what the script does to the F8 and server console, for example why a ping was refused. |

## Compass

```lua
Config.Compass = {
    enabled = true,
    top = 16,
    scale = 1.0,
    showPings = true,
    pingEdge = 85,
    edgeAlpha = 153,
    hideWhen = {
        nuiFocus = true,
        hudHidden = false,
        radarHidden = false,
        onFoot = false,
        inVehicle = false,
        dead = false,
    },
    requiredItem = nil,
    toggleCommand = 'compass',
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false` turns the compass off. Pings still work. |
| `top` | Distance from the top edge of the screen, in pixels. |
| `scale` | `1.0` draws the compass at its design size (642 x 72 pixels) on every resolution. Use `1.5` or `2.0` on 4K screens. |
| `showPings` | Shows each ping on the compass at its direction, with its distance. |
| `pingEdge` | A ping further round than this many degrees waits at the nearer edge of the compass, so its direction always shows. |
| `edgeAlpha` | Opacity of a ping that waits at the edge, from `0` to `255`. |
| `hideWhen` | When the compass hides, `true` = hidden then. See below. |
| `requiredItem` | An item the player must carry to see the compass, for example `'compass'`. `nil` = always. Per framework: `{ esx = 'compass', qbox = 'compass', default = 'compass' }`. See below. |
| `toggleCommand` | The command players use to hide and show their own compass. Their choice is saved on their PC. `false` = no command. |

The compass never shows over the game's pause menu and only while the player's character is loaded.

| `hideWhen` | Hides the compass while |
|------------|-------------------------|
| `nuiFocus` | a UI has the mouse cursor: phone, inventory, menus. |
| `hudHidden` | the game's HUD is hidden with `DisplayHud(false)`. |
| `radarHidden` | the minimap is hidden. |
| `onFoot` | the player is on foot. |
| `inVehicle` | the player sits in a vehicle. |
| `dead` | the player is dead or downed. |

> [!WARNING]
> Some HUD scripts hide the game's HUD for good. With `hudHidden = true` the compass would then never show. That is why it is off by default.

### The required item

With a per-framework table, a framework that is not in it (for example standalone) uses the `default` key. Without `default`, players on that framework need no item.

```lua
requiredItem = { esx = 'compass', qbox = 'compass', default = 'compass' },
```

The item check needs an inventory that di_core supports. If di_core found no inventory, the compass shows without the item and the F8 console prints one warning.

## Pings

```lua
Config.Ping = {
    enabled = true,
    command = 'di_ping',
    defaultMapper = 'MOUSE_BUTTON',
    defaultKey = 'MOUSE_MIDDLE',
    maxRange = 500.0,
    rangeMargin = 25.0,
    maxLive = 3,
    cooldown = 300,
    rateLimit = 6,
    rateWindow = 10,
    removeScreenRadius = 0.015,
    removeRadius = 4.0,
    mateRadius = 2.5,
    enemyPings = true,
    allowInVehicle = true,
    allowWhileDead = false,
    ownerName = 'character',
    maxDrawn = 12,
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false` turns pings off. The compass still works. |
| `command` | Internal name of the key mapping. Change it only if another resource uses the same name. |
| `defaultMapper`, `defaultKey` | The default key, in FiveM's [input mapper names](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/). For the `G` key: `'keyboard'` and `'G'`. |
| `maxRange` | How far from the player a ping may be placed, in metres. |
| `rangeMargin` | Extra metres the server accepts, because the player may have moved while the ping travelled. |
| `maxLive` | Pings per player at the same time. A new one past this replaces the oldest. |
| `cooldown` | Milliseconds between two pings of one player. |
| `rateLimit`, `rateWindow` | At most `rateLimit` pings of one player within `rateWindow` seconds, on top of the cooldown. Every ping plays a sound for everyone who sees it, so this stops sound spam. A player who hits the limit gets a short notice. `0` = no limit. |
| `removeScreenRadius` | Pressing the key with one of your own diamonds this close to the crosshair takes that ping down, through walls and at any distance. A share of the screen width, like the diamond's size in `Config.Look.icon`. `0` = off. |
| `removeRadius` | Otherwise, pressing the key this many metres from one of your own pings of the same kind takes it down instead of placing a new one. |
| `mateRadius` | An enemy ping this close to a teammate who sees it becomes a location ping. Players who see the ping only through `radius` or `everyone` and stand this close do not get it. See [Who sees a ping](./sharing.md#teammates-and-strangers). |
| `enemyPings` | `false` makes every ping a location ping. |
| `allowInVehicle` | Players may ping from a vehicle. The ping passes through their own vehicle. |
| `allowWhileDead` | Players may ping while dead or downed. |
| `ownerName` | The name under someone else's ping: `'character'` (the character's name in your framework) or `'player'` (the FiveM name). Only teammates see it, see [Who sees a ping](./sharing.md#teammates-and-strangers). |
| `maxDrawn` | How many pings are drawn in the world at most, the nearest ones. The compass and the map show all of them. The game allows 32 points per frame for drawings pinned to the world, shared with every other script that draws text in the world, so keep this well below 32. A ping off screen takes none. |

> [!NOTE]
> The key in `config.lua` is only the default. Once a player has joined, FiveM keeps their own key from **Settings > Key Bindings > FiveM**.

A ping on another player who stands on foot is an enemy ping. A player in a vehicle, a ped that is no player, the ground, a wall or a vehicle give a location ping. That way an enemy ping never gives away who sits behind tinted windows.

## Ping kinds

Every ping is of one kind from `Config.Kinds`: its colour, how long it stays, its sound and its blip.

```lua
Config.Kinds = {
    location = {
        color = { 52, 97, 255 },
        duration = 20,
        sound = { name = 'WAYPOINT_SET', set = 'HUD_FRONTEND_DEFAULT_SOUNDSET' },
        blip = { sprite = 1, color = 3, scale = 0.85 },
    },
    enemy = {
        color = { 229, 57, 53 },
        duration = 10,
        sound = { name = '5_SEC_WARNING', set = 'HUD_MINI_GAME_SOUNDSET' },
        blip = { sprite = 1, color = 1, scale = 0.85 },
    },
}
```

| Option | Meaning |
|--------|---------|
| `color` | Red, green and blue of the diamond in the world and on the compass. |
| `duration` | Seconds the ping stays. |
| `sound` | One of the game's sounds, name and set ([list](https://github.com/DurtyFree/gta-v-data-dumps/blob/master/soundNames.json)). `false` = silent. |
| `blip` | Sprite, colour and scale of the map blip ([blips](https://docs.fivem.net/docs/game-references/blips/)). `false` = no blip. |

An enemy ping stays shorter because it marks where the enemy stood: it never follows them.

## Look

`Config.Look` sets how a ping looks. The defaults match the design; change them only if you want a different style.

| Option | Meaning |
|--------|---------|
| `icon.size`, `icon.border`, `icon.rim` | Size of the diamond, its white border and its dark rim, as a share of the screen width. |
| `icon.borderAlpha`, `icon.rimAlpha`, `icon.pulseAlpha` | Opacity of the border, the rim and the arrival pulse. |
| `label.size`, `label.font`, `label.ownerColor` | Size and font of the distance under the diamond, and the colour of the pinger's name. |
| `timing` | How a ping arrives and leaves: `popMs` and `popScale` (the diamond pops in from a larger size), `pulseMs` and `pulseScale` (an outline sweeps out of it), `fadeMs` (it fades out over its last moments). |
| `light` | The soft light at the spot: `enabled`, `maxDistance` from the player, `range` and `intensity`. |
| `compassDiamond`, `compassRimAlpha` | Size of a ping on the compass in pixels, and the opacity of its dark rim. |
| `blipFlashMs` | How long the blip flashes when the ping appears. |

## Security

```lua
Config.Security = {
    burst = 4,
    perSecond = 4,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

Every player has a request budget for placing pings and one for removing them: `burst` requests at once, refilled by `perSecond`. A player who sends more than `invalidLimit` malformed requests within `invalidWindow` seconds is ignored for that long, and the server console names them. An unmodified client never sends a malformed request.

Besides that, the server refuses a ping while `Config.Ping.enabled` is `false`, and from a player who is dead (unless `allowWhileDead`), has no character loaded, is too far from the spot, pings again within the cooldown or is past `rateLimit`.

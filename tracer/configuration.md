---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_tracer`).

## General

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` takes the language of di_core, or `'en'` / `'de'`. |

## Player settings

Every player has two settings: the tracers on or off, and their colour. A player changes them in the menu; they are saved on the player's own PC (the resource's client storage) and stay across restarts. A new player starts with `Config.Defaults`.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Defaults.enabled` | `true` | Whether a new player's tracers are on. |
| `Config.Defaults.color` | `'#ffe14d'` | The colour a new player starts with (yellow). It has to be one of `Config.Colors`; otherwise the first colour of the list is used, and the server console says so. |

A player whose saved colour you remove from `Config.Colors` gets the default colour back.

## Colours

`Config.Colors` is the palette a player picks from, in this order. There is no free colour input, so every tracer on your server stays in colours you chose.

```lua
Config.Colors = {
    { id = 'white', color = '#ffffff' },
    { id = 'red', color = '#ff3232' },
    { id = 'orange', color = '#ff8c1a' },
    { id = 'yellow', color = '#ffe14d' },
    { id = 'green', color = '#42ff48' },
    { id = 'cyan', color = '#00e5ff' },
    { id = 'blue', color = '#3461ff' },
    { id = 'purple', color = '#c04dff' },
    { id = 'pink', color = '#ff4dc4', label = 'Pink' },
}
```

| Field | What it does |
| --- | --- |
| `id` | A short unique name. The menu shows the locale text `color_<id>` (`color_yellow` is "Yellow" / "Gelb"). |
| `color` | The hex colour of the line, `#rrggbb`. |
| `label` | Optional: a fixed name instead of the locale text, handy for a colour you add. For both languages, add `color_<id>` to `locales/en.lua` and `locales/de.lua` instead. |

A colour without a valid hex is left out, and the server console names it.

## Command and key

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Command` | `'tracer'` | The command that opens the settings menu. `false`: no command, e.g. when only your own menu opens it with the export `OpenMenu`. |
| `Config.Key` | `nil` | A key for the same menu, e.g. `'F7'`. Every player can change it in the game's key bindings (Settings, Key Bindings, FiveM). `nil`: no key. |

> [!NOTE]
> FiveM saves a key binding for each player the first time it is registered. Changing `Config.Key` later only reaches players who have not bound it yet.

## The lines

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Tracer.fadeTime` | `500` | Milliseconds a line takes to fade out. |
| `Config.Tracer.maxLines` | `64` | Lines on screen at once at most. A new line beyond it pushes out the oldest. |
| `Config.Tracer.alpha` | `255` | Opacity of a fresh line, `0` to `255`. It fades from here to nothing. |
| `Config.Tracer.width` | `0.008` | Width of the band in metres: a few pixels near the muzzle, thinner far away. `0`: no band, only the one-pixel line. |
| `Config.Tracer.line` | `true` | A one-pixel line under the band, so a line far away, where the band is thinner than a pixel, never vanishes. |
| `Config.Tracer.impactFrames` | `3` | Frames a round waits for its impact before the line takes the aim point instead. |
| `Config.Tracer.aimRange` | `300.0` | Metres the aim reaches when a round reports no impact and the aim meets nothing. |

### How a line finds its end

1. On the frame a round leaves, the script reads the muzzle of the gun (the right hand for a gun without a muzzle bone), the last impact the game knows and the camera's aim.
2. In the next frames it waits for the game to report a new impact. A new one is this round's: the line goes from the muzzle to it.
3. With no new impact after `impactFrames` frames (a round into the sky, or one the game does not report), the line goes to the first thing the aim met: the map, a car, a person, an object or a tree. With nothing in the way, it ends `aimRange` metres out.
4. A round still waiting when the next one fires (automatic weapons) takes its aim point at once, so every round gets its line.

A shotgun shell draws one line, to the impact the game reports for it.

## Weapons

`Config.Weapons` decides which weapons draw tracers: the weapons of the listed groups, minus the excluded ones, plus the added ones. Melee weapons, throwables, the jerry can and the fire extinguisher belong to none of the groups and never draw a line.

```lua
Config.Weapons = {
    groups = { 'GROUP_PISTOL', 'GROUP_SMG', 'GROUP_RIFLE', 'GROUP_MG', 'GROUP_SHOTGUN', 'GROUP_SNIPER', 'GROUP_HEAVY' },
    exclude = { 'WEAPON_STUNGUN', 'WEAPON_STUNGUN_MP', 'WEAPON_FLAREGUN', 'WEAPON_RPG', ... },
    include = { 'WEAPON_MYADDONGUN' },
}
```

| Field | What it does |
| --- | --- |
| `groups` | The weapon groups that draw tracers: `GROUP_PISTOL`, `GROUP_SMG`, `GROUP_RIFLE`, `GROUP_MG`, `GROUP_SHOTGUN`, `GROUP_SNIPER`, `GROUP_HEAVY`. Remove a group to leave all its weapons out. |
| `exclude` | Single weapons of these groups that draw no line. By default the stun guns, the flare gun and the launchers (RPG, homing launcher, grenade launchers, compact launcher, firework launcher, EMP launcher), which fly a visible projectile anyway. |
| `include` | Weapons outside these groups that draw lines too, e.g. an add-on gun with a group of its own. |

Weapons of vehicles (a tank's cannon, a jet's guns) draw no line.

## Access

`Config.Access` decides who may use tracers. With `enabled = false` (the default) everybody may.

```lua
Config.Access = {
    enabled = true,
    jobs = { police = 0, sheriff = 2 },
    gangs = nil,
    ace = 'tracer.use',
    admins = true,
}
```

| Field | What it does |
| --- | --- |
| `enabled` | `true`: only players who match one of the rules below may use tracers. |
| `jobs` | A job name, a list of names or `{ name = lowest grade }`, as everywhere in di_core. |
| `gangs` | The same for gangs. Qbox has gangs; ESX has none. |
| `ace` | An ace, e.g. `add_ace group.vip tracer.use allow` in your `server.cfg`. |
| `admins` | `true`: everybody di_core counts as admin (`Config.AdminAce` and `Config.AdminGroups` of di_core). |

A player needs any one of the rules; leave out what you do not use. The server checks them when the player loads, when their job or gang changes and every time they open the menu. A player without access draws no tracers, and `/tracer` tells them they cannot use tracers. `Open.CanUse` can change the answer (see [Customization](./customization.md#server-hooks)).

A spectate tool that follows another player with the export `Follow` shows that player's tracers whatever the access says.

## Texts

The texts are in `locales/en.lua` and `locales/de.lua`: the menu (`ui_*`), the colour names (`color_<id>`), the help of the command, the name of the key binding and the message for a player without access.

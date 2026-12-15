---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_paintball`).

## General

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` takes the language of di_core, or `'en'` / `'de'`. |
| `Config.Debug` | `false` | Prints lobbies, joins and rounds in the server console. |
| `Config.LeaveCommand` | `'leavepaintball'` | The command that leaves the arena. |

## Points

`Config.Points` lists where players open the lobby list. Each point gets a host, a blip and the key prompt.

```lua
Config.Points = {
    { coords = vec4(-263.63, -2014.17, 30.15, 205.24), radius = 2.0, ped = 'g_m_y_mexgoon_01', blip = { sprite = 432, color = 46, scale = 0.8 } },
}
```

| Field | What it does |
| --- | --- |
| `coords` | Where the host stands: x, y, z and heading. |
| `radius` | Metres around it where the prompt shows. |
| `ped` | The host's model, or `false` for none. |
| `blip` | `{ sprite, color, scale }` or `false` for none. |
| `groups` | Who may play here: `nil` for everybody, `'police'`, `{ 'police', 'sheriff' }` (any grade) or `{ police = 2 }` (job or gang, lowest grade). |

`Config.Interaction` sets the key (`key = 38` is E, see the [list of controls](https://docs.fivem.net/docs/game-references/controls/)) and the letter the prompt shows.

## Lobbies

| Option | Default | What it does |
| --- | --- | --- |
| `nameLength` | `24` | Characters of a lobby name. |
| `passwordLength` | `16` | Characters of a password. A password is optional. |
| `minPlayers` | `2` | The smallest "Max. players" a host can pick. |
| `maxPlayers` | `20` | The largest. |
| `defaultPlayers` | `10` | What the field shows first. |
| `maxLobbies` | `10` | Lobbies open at the same time on the server. |
| `bucketStart` | `7300` | Every lobby plays in a routing bucket of its own: this number plus its slot (7301 to 7310). Pick a range no other resource uses. |
| `createGroups` | `nil` | Who may create a lobby, in the same form as `groups` of a point. Everybody who may play may join. |

## Rounds

| Option | Default | What it does |
| --- | --- | --- |
| `time` | `600` | Seconds a round lasts. |
| `hits` | `1` | Hits until a player is out. Real paintball: one hit and you are out. |
| `respawn` | `5` | Seconds a player who is out waits before they are back at their spawn. |
| `protection` | `3` | Seconds after a spawn in which hits do not count. |
| `pause` | `10` | Seconds between two rounds. |
| `minPerTeam` | `1` | A round runs once each team has this many players. When a team runs empty, the round waits. |

A hit counts while a round runs, with one of the lobby's weapons, on a player of the other team. Every other damage between players in the arena is stopped on the server.

## Teams

`Config.Teams` holds the colour of each team on the scoreboard. The names come from the texts `team_1` and `team_2` of the locales (Purple and Green).

## Weapons

`Config.Ammo` sets the rounds per weapon (`amount`) and whether the magazine never runs dry (`infinite`).

`Config.Weapons` lists the weapons a host can choose from, by category. A category's name comes from the text `category_<id>` of the locales, or from its own `label`.

```lua
Config.Weapons = {
    {
        id = 'pistols',
        weapons = {
            { name = 'WEAPON_PISTOL', label = 'Pistol' },
            { name = 'WEAPON_COMBATPISTOL', label = 'Combat Pistol' },
        },
    },
}
```

`Config.WeaponImages` is the picture of a weapon in the list: `'auto'` takes the pictures of ox_inventory when it runs, a full address with `%s` for the weapon name takes your own, `false` shows none.

## Maps

`Config.Maps` holds the fields a lobby can be played on. The script ships without maps: build your own. A map needs a label and a list of spawns for each team; a map with a mistake is named in the server console and left out.

```lua
Config.Maps = {
    {
        label = 'Construction Site',
        area = 'Pillbox Hill',
        image = 'construction.jpg',
        center = vec3(-161.0, -990.0, 29.29),
        radius = 70.0,
        spawns = {
            { vec4(-152.10, -956.80, 29.29, 160.0), vec4(-141.70, -979.40, 29.29, 200.0) },
            { vec4(-170.40, -1007.30, 29.29, 340.0), vec4(-132.60, -1017.20, 27.28, 70.0) },
        },
    },
}
```

| Field | What it does |
| --- | --- |
| `label` | The map's name on the lobby cards. |
| `area` | The small line under it, e.g. the district. |
| `image` | The picture of the lobby cards: a file in `html/images/` (`'construction.jpg'`), a full address (`https://...` or `nui://resource/file.png`), or `nil` for none. PNG, JPG and WebP files in `html/images/` are loaded by themselves. |
| `spawns` | Two lists of spawns (x, y, z, heading): the first for team 1, the second for team 2. A player spawns at a random one of their team. |
| `center`, `radius` | The field's circle. A player who leaves it is put back at a spawn of their team. Leave `radius` out for no border. |

> [!TIP]
> Stand where a spawn should be and read your position with your admin menu or a coordinates resource. Put the spawns of the two teams at opposite ends of the field, with cover between them.

## The arena

| Option | Default | What it does |
| --- | --- | --- |
| `noDamage` | `true` | Damage from falls, fire or explosions is healed at once: in paintball only hits count. |
| `noVehicles` | `true` | No getting into vehicles in the arena. |

## Texts

The texts are in `locales/en.lua` and `locales/de.lua`. The keys starting with `ui_` are the texts of the screen.

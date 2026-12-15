---
order: 1
---

# Configuration

Everything is set in `config.lua`. The file stays editable when the resource is escrowed. A change needs a restart of the resource (`ensure di_gangwar`).

## General

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Locale` | `'auto'` | `'auto'` takes the language of di_core, or `'en'` / `'de'`. |
| `Config.Debug` | `false` | Prints attacks, fighters, kills and flags in the server console. |

## Gangs

`Config.Gangs` lists the gangs that fight over territories. The key is the gang's id: the script saves it in the database and the admin commands use it. The script ships without gangs.

```lua
Config.Gangs = {
    vipers = {
        label = 'Vipers',
        color = '#3FBF6A',
        blipColor = 2,
        gang = 'vipers',               -- Qbox
        job = 'vipers',                -- ESX
        ace = 'gangwar.vipers',        -- standalone
        attackAce = 'gangwar.vipers.attack',
    },
}
```

| Field | What it does |
| --- | --- |
| `label` | The name everybody reads in the announcements, the menu and on the scoreboard. |
| `color` | The gang's hex colour on the scoreboard and on the flag rings. |
| `blipColor` | The [blip colour](https://docs.fivem.net/docs/game-references/blips/#blip-colors) of its territories. |
| `gang` | The framework gang's name. Qbox has gangs. |
| `job` | A job name. ESX has no gangs: a gang there is a job. |
| `ace` | An ace for standalone, e.g. `add_ace group.vipers gangwar.vipers allow`. |
| `attackAce` | Only with `ace`: the ace a member needs to start an attack. Without it every member may. |

A player belongs to the first gang whose `gang`, `job` or `ace` matches. Leave out what you do not use. `Config.AttackGrade` (default `2`) is the lowest grade of the gang or job that may start an attack.

## Starting an attack

| Option | Default | What it does |
| --- | --- | --- |
| `Config.MinDefendersOnline` | `3` | Members of the holding gang that have to be online. Nobody attacks an empty gang. |
| `Config.MinAttackers` | `3` | Members of the attacking gang that have to stand near the NPC. |
| `Config.AttackRadius` | `30.0` | Metres around the NPC in which they count. |
| `Config.UnownedMinPoints` | `30` | Points the attackers need to take an unowned territory. With fewer it stays unowned. |

A member starts an attack at the territory's NPC with **Attack**. The checks run in this order, and each refusal has its own message: a member of a gang, the rank, no war on this territory, not on cooldown, not the own territory, the own gang in no other war, the holders in no other war, enough holders online, enough attackers at the NPC. `Open.CanAttack` can add a rule of your own after them.

## The war

| Option | Default | What it does |
| --- | --- | --- |
| `Config.PrepareTime` | `120` | Seconds between the announcement and the fight. |
| `Config.Duration` | `1500` | Seconds the fight lasts (25 minutes). |
| `Config.Cooldown` | `43200` | Seconds after a war before the territory may be attacked again (12 hours). |
| `Config.FlagTick` | `3` | Every this many seconds each flag goes to the side with more fighters on it. Equal numbers: nobody. |
| `Config.Points.kill` | `3` | Points for a kill by the other side inside the zone. A kill outside the zone or on the own gang gives nothing. |
| `Config.Points.flag` | `1` | Points per flag and tick for the side that holds it. |
| `Config.Respawn.inside` | `120` | Seconds until a fighter killed inside the zone is back at their side's spawn. |
| `Config.Respawn.outside` | `60` | The same for a fighter killed outside the zone. |
| `Config.KillMemory` | `10` | Seconds a hit counts for a kill when the game does not name the killer itself. |
| `Config.Armour` | `100` | Armour of a fighter when they join the fight and after every respawn. Health is always full. |

At the end the side with more points wins. A tie stays with the holders. The holder and the cooldown are saved in the database and survive a restart. A restart of the resource in the middle of a war ends it without a winner.

### Who fights

While the fight runs, every member of the two gangs who comes into the zone joins it. A fighter stays one until the war ends, also outside the zone, so a chase does not end it. Members only join while they are alive, and `Open.CanFight` can keep someone out.

### Weapons

`Config.Weapons` lists the weapons every fighter gets on loan, as weapon names. A territory can set its own with `weapons`. `Config.Ammo` sets the rounds per weapon (`amount`) and whether the magazine never runs dry (`infinite`).

```lua
Config.Weapons = { 'WEAPON_PISTOL50', 'WEAPON_SMG', 'WEAPON_CARBINERIFLE' }
```

## Screens

| Option | Default | What it does |
| --- | --- | --- |
| `Config.NeutralBlipColor` | `39` | The blip colour of a territory nobody holds (grey). |
| `Config.Flags.blip` | `{ sprite = 38, scale = 0.7 }` | The flag blips while the fight runs. |
| `Config.Flags.marker` | `{ type = 1, alpha = 90, distance = 120.0 }` | The ring on the ground at a flag: its [marker type](https://docs.fivem.net/docs/game-references/markers/), its alpha and how far it shows. |

The flag blips and rings take the colour of the side that holds the flag, white while nobody does. The scoreboard of [HUD](../hud/README.md) shows the attackers on the left and the holders on the right.

## The NPC

`Config.Interaction` sets the key (`key = 38` is E, see the [list of controls](https://docs.fivem.net/docs/game-references/controls/)), the letter the prompt shows and the `radius` around the NPC where the prompt shows.

The NPC's menu has **Attack**, **Take out a car** and **Close**. Arrow keys move, Enter picks, Esc or Backspace go back; the mouse works as well.

## War cars

| Option | Default | What it does |
| --- | --- | --- |
| `Config.VehicleCooldown` | `15` | Seconds before the same player may take out the next car. |
| `Config.VehiclePlate` | `'GANGWAR'` | The plate of every war car (8 characters at most). |

Members of both gangs take out cars at the NPC from the announcement on. The server creates the car at a free spot of their side and puts the player in it. Every car of a war is removed when the war ends.

## Admin commands

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Commands.start` | `'gwstart'` | `/gwstart <territory> <gang>` announces an attack by that gang. |
| `Config.Commands.stop` | `'gwstop'` | `/gwstop <territory>` ends the war without a winner. |
| `Config.Commands.owner` | `'gwowner'` | `/gwowner <territory> <gang or none>` sets the holder. |
| `Config.Commands.cooldown` | `'gwcooldown'` | `/gwcooldown <territory>` lets the territory be attacked again at once. |

The commands are for admins of di_core (`IsAdmin`) and the server console. See [Customization](./customization.md#admin-commands).

## Territories

`Config.Territories` holds the territories. The script ships without territories: build your own. A territory with a mistake is named in the server console and left out.

```lua
Config.Territories = {
    {
        id = 'docks',
        label = 'Docks',
        blip = { sprite = 543, scale = 0.9 },
        zone = {
            center = vec3(1000.0, -3000.0, 5.9),
            radius = 90.0,
        },
        spawns = {
            attacker = vec4(940.0, -2960.0, 5.9, 225.0),
            defender = vec4(1060.0, -3040.0, 5.9, 45.0),
        },
        flags = {
            { coords = vec3(1000.0, -3000.0, 5.9), radius = 6.0 },
            { coords = vec3(970.0, -3030.0, 5.9), radius = 5.0 },
            { coords = vec3(1030.0, -2970.0, 5.9), radius = 5.0 },
        },
        npc = { model = 'g_m_y_lost_01', coords = vec4(880.0, -2950.0, 5.9, 90.0) },
        vehicles = {
            max = 4,
            models = {
                { model = 'baller', label = 'Baller' },
                { model = 'sanchez', label = 'Sanchez', type = 'bike' },
            },
            spawns = {
                attacker = { vec4(875.0, -2940.0, 5.9, 90.0), vec4(875.0, -2934.0, 5.9, 90.0) },
                defender = { vec4(875.0, -2965.0, 5.9, 90.0), vec4(875.0, -2971.0, 5.9, 90.0) },
            },
        },
        owner = nil,
    },
}
```

| Field | What it does |
| --- | --- |
| `id` | A short unique name of letters, digits, `_` or `-`. It is saved in the database and used by the admin commands. |
| `label` | The name everybody reads. |
| `blip` | `{ sprite, scale }` at the zone's centre, in the holder gang's `blipColor`. |
| `zone` | `center` and `radius` for a circle. For any other shape add `poly`, a list of at least three `vec2` corners; `center` then places the blip. |
| `spawns` | `attacker` and `defender`: where each side comes back after a death. A `vec4` or a list of them. |
| `flags` | Up to three flags, each `{ coords, radius }`. A fighter stands on a flag within its radius. |
| `npc` | `{ model, coords }`: where members start an attack and take out cars. Put it outside the zone. |
| `weapons` | The war's weapons here. Leave it out for `Config.Weapons`. |
| `vehicles` | `max` cars per side at the same time, `models` (`{ model, label, type }`, `type` is `'automobile'` when left out, or `'bike'`, `'heli'`, `'boat'` ...) and `spawns` per side. |
| `owner` | The gang that holds it at the very first start. Later the database decides. |

> [!TIP]
> Stand where a spawn or flag should be and read your position with your admin menu or a coordinates resource. Put the two spawns at opposite ends of the zone and the NPC a little outside it, where both gangs can reach it.

## Texts

The texts are in `locales/en.lua` and `locales/de.lua`. The keys starting with `ui_` are the texts of the menu.

---
order: 45
icon: i-lucide-laptop
---

# Elite Crate

Elite Crate (`di_elite_crate`) is a locked crate with a laptop on top. A player hacks the laptop and a green countdown runs on its screen, the same for every player. At zero the screen shows OPEN. Players then loot the crate from your loot table (built in, through di_core), or the server fires an event for your own loot script. Helicopter drops bring crates to spots you list: a Cargobob lowers the crate on a rope, by command or on a random timer.

## Model

| Model | Size | Triangles (high / medium / low / very low) | Visible up to |
| --- | --- | --- | --- |
| `di_elite_crate` | 1.05 x 1.01 x 1.25 m | 2385 / 949 / 371 / 219 | 25 / 60 / 120 / 250 m |

- The textures are inside the model: one set for the crate and one for the laptop, each with diffuse 2048, normal and specular 1024.
- The laptop screen is the texture `script_rt_di_elite_crate_screen`. GTA links a texture to a named render target only when its name starts with `script_rt_`. The script draws on the render target `di_elite_crate_screen`. The screen is 1024 x 512.

## Requirements

None. The resource runs standalone. [ox_target](https://overextended.dev/ox_target) is used when it runs, otherwise an E prompt. With [di_core](../di_core/README.md) running, the E prompt and the messages show in your server's UI (the Progress & Prompt look of [di_interact](../interact/README.md), ox_lib or what you set in di_core), otherwise in GTA's own help text and feed. The built-in loot needs di_core, which knows your inventory and your money.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_elite_crate`.
2. Start it in your `server.cfg`:

```bash
ensure di_elite_crate
```

3. Place crates with your map editor, or spawn `di_elite_crate` from a script.
4. Test: `/elitecrate` spawns a crate in front of you. It needs the ace `command.elitecrate`. Turn it off on a live server with `Config.TestCommand = false`. `/elitedrop` brings a crate to your position by helicopter (ace `command.elitedrop`), see [Helicopter drops](#helicopter-drops).

## How it works

- Interaction: ox_target when it runs, otherwise an E prompt within `Config.InteractDistance` (2 m). Set `Config.Interaction` to force one of them. With di_core the prompt outlines the crate and the messages carry the heading `Config.Text.title`.
- The server keeps every running hack, so a player who joins late sees the right time.
- A locked crate shows a padlock and the time the hack takes.
- While a hack runs the laptop shows an animated terminal: the timer on top, below it typed commands, progress bars, memory dumps and key cracking in six steps from CONNECT to OVERRIDE. When the crate opens it shows ACCESS GRANTED. Every player sees the same lines. All commands are made up.
- While a hack runs the laptop beeps every 3 seconds, in step with the countdown. Every player within 25 m hears it from the crate.
- With rewards in `Config.Loot` the crate is filled once when it opens (see [Built-in loot](#built-in-loot)).
- After `Config.OpenTime` (5 minutes) the crate can be hacked again. With `0` it stays open until a restart.
- Every crate shows its own screen: the three crates closest to you each get their own picture, drawn over the laptop screen. GTA has one render target per name, so the model's own screen texture would show the same picture on every crate. It still shows the plain timer of the closest crate: you see it for a moment while a screen loads, at a fourth crate nearby, and with `Config.HackScreen = false`.

## Configuration

Everything is in `config.lua`.

| Option | Default | What it does |
| --- | --- | --- |
| `Config.Duration` | `15 * 60` | Seconds the hack takes. |
| `Config.OpenTime` | `5 * 60` | Seconds the crate shows OPEN before it can be hacked again. `0` keeps it open until a restart. |
| `Config.InteractDistance` | `2.0` | Metres from the crate to start the hack. |
| `Config.DrawDistance` | `20.0` | The screen is drawn while you are this close to a crate. |
| `Config.StartCooldown` | `60` | Seconds a player waits after starting a hack before they can start another. `0` = no wait. It is kept over a rejoin. |
| `Config.Spots` | empty | Optional: the coords of your crates (`vector3`, as your map places them, to 0.5 m). When set, players can only hack these crates. The `StartHack` export is not bound to it. |
| `Config.Interaction` | `'auto'` | `'auto'`: ox_target when it runs, else the E prompt. `'target'` or `'key'` force one of them. |
| `Config.Beep` | | The beep while a hack runs: `interval` (3 seconds), `distance` (25 m), and the GTA sound as `name` and `set`. `false` turns it off. |
| `Config.HackScreen` | `true` | The animated screen: padlock and terminal, a separate one on every crate. `false` shows only the plain timer, which is the same on all crates near you. |
| `Config.Screen` | | The look of the screen: `background`, `green` and `dim` colours (three numbers 0 to 255), and for the plain timer `font`, the size and line start of the timer (`timerScale`, `timerY`) and of the label below it (`labelScale`, `labelY`). A line start is `0` at the top of the screen and `1` at the bottom. |
| `Config.Loot` | no rewards | The built-in loot: `mode` (`'panel'` or `'direct'`), `duration` of the progress bar (5 seconds), the `animation`, the panel's `slots`, the `moneyItems` and the `rewards` list. With no rewards the crate only opens. See [Built-in loot](#built-in-loot). |
| `Config.Text` | | The heading of the messages (`title`, used with di_core), the prompts, the target labels, the messages and the three screen labels `LOCKED`, `HACKING` and `OPEN`. A long label is written smaller so it stays on the screen. `started` takes the minutes as `%d` (rounded up, at least 1), `looted` and `partial` take what the player got as `%s`, `money` an amount as `%d`. `notHere` is the message at a crate that is not in `Config.Spots`, `wait` the one during `Config.StartCooldown`, with the seconds as `%d`. `dropping` and `droppingStreet` announce a drop (the label, and the street, as `%s`); `notLanded`, `dropStarted`, `dropsCleared`, `unknownType`, `maxActive` and `noPermission` are the messages of the drops and their commands. |
| `Config.Drops` | | The helicopter drops: the helicopter, the drop types, blip, announcement, automatic drops and commands. See [Helicopter drops](#helicopter-drops). |
| `Config.TestCommand` | `true` | `/elitecrate` spawns a crate in front of you. Set `false` on a live server. |

Leave `Config.Model` and `Config.RenderTarget` as they are: they name the model and its screen.

## Built-in loot

Fill `Config.Loot.rewards` and the crate holds loot when the hack ends. While it shows OPEN, players open it with E (or the ox_target option) and a progress bar. As shipped the list is empty: the crate only opens and your own script takes over through the events below.

```lua
Config.Loot = {
    mode = 'panel',
    duration = 5,
    animation = { dict = 'mini@repair', clip = 'fixing_a_player', flag = 1 },
    slots = 10,
    moneyItems = { cash = 'money', black = 'black_money' },
    rewards = {
        { type = 'item', name = 'weapon_pistol', min = 1, max = 1, chance = 0.5 },
        { type = 'money', account = 'cash', min = 5000, max = 10000, chance = 1.0 },
    },
}
```

- `type = 'item'` with its `name`, or `type = 'money'` with the `account` (`'cash'`, `'bank'` or `'black'`, as named in di_core).
- `min` to `max` is how many. `chance` (0 to 1) decides whether the entry is in the crate at all; without it the entry is always there.
- A name can differ per framework: `name = { esx = 'weapon_pistol', qbox = 'WEAPON_PISTOL', default = 'weapon_pistol' }`.
- The crate is rolled once, when it opens. Every player can loot it while something is left. When the crate locks again after `Config.OpenTime`, the rest is gone.
- A crate looted empty disappears for every player until it locks again (after `Config.OpenTime`, the `Reset` export or a restart). Then it stands there again.
- `mode = 'panel'`: with [ox_inventory](https://overextended.dev/ox_inventory) or [di_inventory](../inventory/README.md) the crate opens as a panel next to the player's inventory, where the ground usually is, and players take what they want. The loot lies in a stash of the inventory, one per crate. Money is an item there: `moneyItems` names the item per account, and an account without one uses the cash item. `slots` is the size of the panel, at least one slot per reward.
- With other inventories, or with `mode = 'direct'`, the loot goes straight into the player's inventory. What does not fit stays in the crate for the next one.
- An item your inventory does not know is skipped with a warning in the server console.
- The server keeps its own clock: the crate only opens after a full progress bar, with the player at the crate and not in a vehicle. The panel's stash opens only from the server, and the inventory closes it when the player walks away.
- Without di_core the crate opens without loot and the server console says so once.

## Helicopter drops

A Cargobob flies to a spot and sinks until the crate on its rope hangs a few metres above the ground. Then it lets go: the crate falls onto the ground, and the helicopter flies off. Every player sees the same flight at the same place. The helicopter is not networked, so it cannot be shot down or entered. Once the crate is down it is an elite crate like any other: players hack it, and when it opens they loot it. When it is looted empty, its open time is over, or nobody hacked it within its lifetime, the crate and the drop are gone.

Drops come with `/elitedrop`, the `SpawnDrop` export, or automatically at the spots in `Config.Drops.auto`. With the shipped settings the helicopter reaches the spot after 40 seconds, lets go after 57 seconds, and is gone after 110 seconds. A blip marks the spot from the takeoff, and every player gets a message with the street.

### Settings

Everything is in `Config.Drops` in `config.lua`.

| Option | Default | What it does |
| --- | --- | --- |
| `maxActive` | `2` | Drops at the same time. Another one is refused. |
| `helicopter.model` | `'cargobob4'` | The helicopter. `false` = no helicopter: the crate stands at the spot at once. |
| `helicopter.pilot` | `'s_m_m_pilot_02'` | The pilot. `false` = none. |
| `helicopter.speed` | `30.0` | Metres per second. |
| `helicopter.distance` | `1200.0` | Metres it flies in from, and away again. |
| `helicopter.height` | `120.0` | Cruise height above the spot. It flies a straight line and does not avoid terrain. |
| `helicopter.rope` | `8.0` | Metres of rope between the helicopter and the crate. |
| `helicopter.dropHeight` | `4.0` | Metres between the ground and the bottom of the crate when the helicopter lets go. The crate falls this far onto the ground. |
| `blip` | on | A blip at the spot with an area circle: `sprite` (`94`), `color` (`5`), `scale`, `shortRange`, `radius` (`75.0`, `0` = no circle), `radiusColor` and `radiusAlpha`. `enabled = false` turns it off. |
| `announce` | on | A message to every player when the helicopter takes off. `showStreet` adds the street of the spot, `duration` is in milliseconds. `enabled = false` turns it off. |
| `commands` | | The names of the commands (`spawn = 'elitedrop'`, `clear = 'clearelitedrops'`) and the `ace` (`command.elitedrop`). A name set to `false` is not registered, `commands = false` turns both off. |

### Drop types

Every drop has a type. A type starts from `Config.Drops.defaults` and lists only what differs.

```lua
defaults = {
    label = 'Elite Crate',
    model = nil,
    hack = true,
    duration = nil,
    lifetime = 30 * 60,
    openTime = nil,
    rewards = nil,
},

types = {
    elite = {},
    -- supply = { label = 'Supply Crate', model = 'your_crate_prop', rewards = { ... } },
},
```

| Field | Default | What it does |
| --- | --- | --- |
| `label` | `'Elite Crate'` | The name in the announcement, the blip and the messages of `/elitedrop`. |
| `model` | `nil` | `nil` = `di_elite_crate` with its laptop. The name of another prop gives your own type a prop you own and stream yourself. |
| `hack` | `true` | `false` = the crate opens when it lands, and players loot it at once. |
| `duration` | `nil` | Seconds the hack takes. `nil` = `Config.Duration`. |
| `lifetime` | `30 * 60` | Seconds a landed crate waits to be hacked before it is gone. A running hack or an open crate is never cut off. `false` = it waits forever. |
| `openTime` | `nil` | Seconds the open crate stays before it is gone. `nil` = `Config.OpenTime`. |
| `rewards` | `nil` | The loot, in the format of `Config.Loot.rewards`. `nil` = `Config.Loot.rewards`. |

The shipped type `elite` uses every default. `/elitedrop` without a type drops it.

**Your own prop.** A prop of your own has no laptop, so it cannot be hacked: a type with its own `model` opens when it lands, even with `hack = true` (the server console says so once). Players loot it with E or the ox_target option, from the type's rewards. With no rewards in the type or in `Config.Loot` it only opens, and your loot script gets `di_elite_crate:unlocked` as for any crate. If the game cannot load the prop, it drops `di_elite_crate` instead and prints a warning in the F8 console.

Example: a supply crate with a prop you bought, and a crate with a shorter hack.

```lua
types = {
    elite = {},
    supply = {
        label = 'Supply Crate',
        model = 'my_supply_crate',
        lifetime = 15 * 60,
        rewards = {
            { type = 'item', name = 'bandage', min = 2, max = 5, chance = 1.0 },
            { type = 'money', account = 'cash', min = 1000, max = 2500 },
        },
    },
    quick = { label = 'Quick Crate', duration = 5 * 60, openTime = 2 * 60 },
},
```

### Automatic drops

```lua
auto = {
    enabled = false,
    interval = { min = 180, max = 300 },
    hours = nil,
    minPlayers = 1,
    types = { elite = 100 },
    locations = {
        -- vec3(1691.1, 3271.6, 41.0),
    },
},
```

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `false` | Turn automatic drops on. |
| `interval` | `{ min = 180, max = 300 }` | Minutes between drops: a random whole number between `min` and `max` for each wait. Every 4 hours: `{ min = 240, max = 240 }`. |
| `hours` | `nil` | A time window of the server clock, for example `{ from = 16, to = 24 }`. Drops come only inside it. `nil` = any time. |
| `minPlayers` | `1` | Players that must be online. |
| `types` | `{ elite = 100 }` | Types with a weight. A higher weight is picked more often. |
| `locations` | empty | The spots: `vec3(x, y, z)` of open ground a helicopter can reach, or a table `{ coords = vec3(x, y, z), heading = 90.0, type = 'supply' }`. |

- `heading` is the compass direction the helicopter comes from: `0` north, `90` east, `180` south, `270` west. `nil` = random. Give one where the way in crosses hills or tall buildings.
- `type` always drops this type at this spot. `nil` = picked by the weights.
- Set z to the ground height or a little above, for example your own position. The game puts the crate on the ground.
- A spot with an active drop within 100 m is skipped, so two drops never land on the same spot.

How the timer works:

1. The script picks a random time one interval ahead. The first automatic drop comes one interval after the resource starts, not at once.
2. At that time it checks `minPlayers` and that one spot is free. If so, it picks a type by weight and a random free spot, and the helicopter takes off.
3. If not, or `maxActive` is reached, it tries again 5 minutes later. With no spots in `locations` no drop ever comes.
4. With `hours`, a due drop outside the window waits for the window: it comes at a random minute within the first hour of it. `{ from = 22, to = 4 }` runs across midnight, from 22:00 to 04:00. `from` equal to `to` means any time.
5. The time of the next drop is saved, so a server restart does not start the interval again. If that time passed while the server was off, the drop comes 5 to 15 minutes after the start.

### Commands

```bash
/elitedrop [type] [x y z]
/clearelitedrops
```

`/elitedrop` brings a crate of the type (default `elite`) by helicopter to your position, or to the coordinates. From the server console give all of it: `elitedrop elite 1691.1 3271.6 41.0`. `/clearelitedrops` removes every drop with its crate, also a crate with a running hack. Both work for players with the ace `command.elitedrop`, for di_core admins when di_core runs, and in the server console.

```bash
add_ace group.admin command.elitedrop allow
```

The server refuses a hack while the crate still hangs on the helicopter. Drops work with `Config.Spots` set: their crates do not need to be listed.

### Exports and events of the drops (server)

```lua
local id, reason = exports.di_elite_crate:SpawnDrop({
    type = 'elite',              -- a type from Config.Drops.types, default 'elite'
    coords = vec3(x, y, z),      -- the spot on the ground
    heading = nil,               -- compass direction the helicopter comes from, random by default
})
exports.di_elite_crate:RemoveDrop(id)              -- true when the drop existed
local drops = exports.di_elite_crate:GetDrops()    -- per drop: id, type, coords, heading, elapsedMs, landed, heli

AddEventHandler('di_elite_crate:dropSpawned', function(id, coords, type) end)  -- the helicopter took off
AddEventHandler('di_elite_crate:dropLanded', function(id, coords) end)         -- the crate is down
AddEventHandler('di_elite_crate:dropRemoved', function(id) end)                -- the drop is gone
```

`SpawnDrop` returns the drop id, or `nil` and a reason: `'unknown_type'`, `'bad_coords'` or `'max_active'`. The crate of a drop fires the same events as every crate (`started`, `unlocked`, `opened`, `looted`), at the coordinates of the drop.

## Events and exports (server)

```lua
AddEventHandler('di_elite_crate:unlocked', function(coords, startedBy)
    -- give loot, spawn guards, ... startedBy is the player id (nil when started by export)
end)

AddEventHandler('di_elite_crate:opened', function(coords, source)
    -- built-in loot as a panel: a player opened the crate
end)

AddEventHandler('di_elite_crate:looted', function(coords, source, paid, empty)
    -- built-in loot straight into the inventory: paid is a list of { type, name or account, amount }, empty is true when nothing is left
end)

AddEventHandler('di_elite_crate:started', function(coords, startedBy) end)
AddEventHandler('di_elite_crate:reset', function(coords) end)

exports.di_elite_crate:StartHack(coords)            -- start a hack from your own script
local state, secondsLeft = exports.di_elite_crate:GetState(coords)  -- 'locked' | 'hacking' | 'open'
exports.di_elite_crate:Reset(coords)                -- lock the crate again
local loot = exports.di_elite_crate:GetLoot(coords)  -- what is left with built-in loot, or nil
```

Two coordinates less than 0.5 m apart count as the same crate. Without `Config.Spots`, a start within 2 m of a running or open crate counts as that crate: no second hack starts.

> [!WARNING]
> The server checks that the player stands near the coordinates they send. It cannot see map-placed props, so if a cheater could gain from a fake hack, list your crates in `Config.Spots`, or check in your loot script that a crate really stands at `coords`.

## Built-in tests

With [di_core](../di_core/README.md) installed, `/ditest di_elite_crate` checks the config, the drop settings, the helicopter and prop models of the drops, the exports and events, the loot table, the stash for the panel, and a hack, a loot and the panel on a crate in front of you. The loot test pays $1 cash and takes it back. Without di_core the resource runs the same, only without the tests. See [Built-in tests](../di_core/ditest.md).

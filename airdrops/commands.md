---
order: 5
---

# Commands

Airdrops has two admin commands: one spawns a drop, one removes every drop. This page also covers automatic drops on a timer.

## Permissions

Both commands work for:

- players with the ace set in `Config.Commands.ace` (default `command.airdrop`),
- di_core admins (`Config.AdminAce` and `Config.AdminGroups` in di_core),
- the server console.

To give a group the commands without making it a di_core admin, add the ace in your `server.cfg`:

```bash
add_ace group.mod command.airdrop allow
```

Anyone else sees `You are not allowed to do that.`

## /airdrop

Spawns a drop.

```bash
/airdrop [crate type] [delay] [x y z]
```

| Argument | Default | Meaning |
|----------|---------|---------|
| `crate type` | `default` | A crate type from `Config.Crates`. |
| `delay` | `0` | Seconds before the helicopter takes off, from `0` to `600`. |
| `x y z` | your position | Target coordinates. Without them, the crate drops at your feet. |

The helicopter comes from a random direction, flies over the target and drops the crate there.

Examples:

```bash
/airdrop
/airdrop military
/airdrop military 60
/airdrop default 0 1691.1 3271.6 41.0
```

On success you see `Airdrop "military" started.` An unknown crate type gives `Unknown crate type: <type>`. When `Config.MaxActive` drops already exist, you see `Too many airdrops are active already.`

### From the server console

The console has no position, so it always needs the full form with type, delay and coordinates:

```bash
airdrop default 0 1691.1 3271.6 41.0
```

## /clearairdrops

Removes every drop, whether its helicopter is still on the way, it is falling, landed or still waiting for its delay. Loots in progress are cancelled.

```bash
/clearairdrops
```

You see `Removed 2 airdrop(s).` with the number of drops removed.

## Command names

`Config.Commands` sets the names:

```lua
Config.Commands = {
    spawn = 'airdrop',        -- /airdrop
    clear = 'clearairdrops',  -- /clearairdrops
    ace = 'command.airdrop',
}
```

Set `spawn` or `clear` to `false` to not register that command.

## Automatic drops

`Config.AutoSpawn` drops crates at random times at the spots you list.

```lua
Config.AutoSpawn = {
    enabled = false,
    interval = { min = 30, max = 45 },
    hours = nil,
    minPlayers = 1,
    requireJobs = nil,
    delay = 0,
    crates = { default = 80, military = 20 },
    locations = {
        vec3(1691.1, 3271.6, 41.0),     -- Sandy Shores airfield
        vec3(-1083.3, 4925.3, 215.0),   -- North Chumash hills
        vec3(2349.7, 4882.9, 42.0),     -- Grapeseed fields
        vec3(-118.8, 6376.4, 31.4),     -- Paleto Bay
        vec3(1384.3, -2071.0, 52.0),    -- El Burro Heights
    },
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `enabled` | `false` | Turn automatic drops on. |
| `interval` | `{ min = 30, max = 45 }` | Minutes between drops: a random whole number between `min` and `max` for each wait. Every 4 hours: `{ min = 240, max = 240 }`. |
| `hours` | `nil` | A time window of the server clock, for example `{ from = 16, to = 24 }`. Drops come only inside it. `nil` = any time. |
| `minPlayers` | `1` | Players that must be online. |
| `requireJobs` | `nil` | Players with certain jobs that must be online, for example `{ jobs = { 'police' }, count = 2, onDutyOnly = true }`. |
| `delay` | `0` | Extra seconds before the helicopter takes off. The announcement comes with the takeoff. |
| `crates` | `{ default = 80, military = 20 }` | Crate types with a weight. A higher weight is picked more often. |
| `locations` | five spots | Target positions. Each drop picks one at random. See [Spots](#spots). |

### How the timer works

1. The script picks a random time one interval ahead. The first automatic drop comes one interval after the resource starts, not at once.
2. At that time it checks the requirements: `minPlayers`, `requireJobs`, and at least one free spot.
3. If they are met, it picks a crate type by weight and a random free spot, and spawns the drop.
4. It picks the next time, one interval ahead.

When the requirements are not met, every spot has an active drop, or `Config.MaxActive` is reached, it tries again 5 minutes later. With `Config.Debug = true` the console logs a refused spawn, for example at `Config.MaxActive`.

**Time window.** With `hours`, a due drop outside the window waits for the window: it comes at a random minute within the first hour of it. `{ from = 22, to = 4 }` runs across midnight, from 22:00 to 04:00. `from` and `to` are whole hours from `0` to `24` on the server clock, and `from` equal to `to` means any time.

**Server restarts.** The time of the next drop is saved, so a restart does not start the interval again. If that time passed while the server was off, the drop comes 5 to 15 minutes after the start.

### Crate weights

The weights are relative. With `{ default = 80, military = 20 }`, about four out of five automatic drops are `default`. Names that are not in `Config.Crates` are ignored. If no listed name exists, the drop uses `default`.

### Spots

A spot in `locations` is either a position or a table with more:

```lua
locations = {
    vec3(1691.1, 3271.6, 41.0),
    { coords = vec3(-1083.3, 4925.3, 215.0), heading = 90.0 },
    { coords = vec3(2349.7, 4882.9, 42.0), crate = 'military' },
}
```

| Field | Meaning |
|-------|---------|
| `coords` | The target position. |
| `heading` | The compass direction the helicopter comes from: `0` north, `90` east, `180` south, `270` west. `nil` = random. Give one where the way in crosses hills or tall buildings. |
| `crate` | Always this crate type at this spot. `nil` = picked by the weights. |

A spot with an active drop within 100 metres is skipped, so two drops never land on the same spot.

### Example

A drop every 20 to 30 minutes, only with at least 10 players and 3 police officers on duty, and one minute of delay before the helicopter takes off:

```lua
Config.AutoSpawn = {
    enabled = true,
    interval = { min = 20, max = 30 },
    minPlayers = 10,
    requireJobs = { jobs = { 'police' }, count = 3, onDutyOnly = true },
    delay = 60,
    crates = { default = 70, military = 30 },
    locations = {
        vec3(1691.1, 3271.6, 41.0),
        vec3(2349.7, 4882.9, 42.0),
    },
}
```

A drop every 4 hours, only in the evening:

```lua
Config.AutoSpawn = {
    enabled = true,
    interval = { min = 240, max = 240 },
    hours = { from = 18, to = 24 },
    locations = {
        { coords = vec3(1691.1, 3271.6, 41.0), heading = 270.0 },
    },
}
```

> [!TIP]
> Set the z coordinate of a location to the ground height. The helicopter flies `fall.height` metres above it, and the crate falls from there.

---
order: 5
---

# Commands

Airdrops has two admin commands: one to spawn a drop and one to remove every drop. This page also covers automatic drops on a timer.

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
| `delay` | `0` | Seconds before the crate starts to fall, from `0` to `600`. |
| `x y z` | your position | Target coordinates. Without them, the crate drops at your feet. |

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

Removes every drop, whether it is falling, landed or still waiting for its delay. Loots in progress are cancelled.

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

`Config.AutoSpawn` drops crates on a timer at random locations.

```lua
Config.AutoSpawn = {
    enabled = false,
    interval = { min = 30, max = 45 },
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
| `interval` | `{ min = 30, max = 45 }` | Minutes between drops. Each wait is a random whole number of minutes between `min` and `max`. |
| `minPlayers` | `1` | Players that must be online. |
| `requireJobs` | `nil` | Players with certain jobs that must be online, for example `{ jobs = { 'police' }, count = 2, onDutyOnly = true }`. |
| `delay` | `0` | Extra seconds before the fall starts. The announcement comes with the fall. |
| `crates` | `{ default = 80, military = 20 }` | Crate types with a weight. A higher weight means the type is picked more often. |
| `locations` | five spots | Target positions. Each drop picks one at random. |

### How the timer works

1. The script waits one interval. The first automatic drop comes one interval after the resource starts, not at once.
2. It checks the requirements: `minPlayers`, `requireJobs`, and at least one location.
3. If they are met, it picks a crate type by weight and a random location, and spawns the drop.
4. It waits the next interval.

When the requirements are not met, or `Config.MaxActive` is reached, that drop is skipped and the timer goes on. With `Config.Debug = true` the console logs why.

### Crate weights

The weights are relative. With `{ default = 80, military = 20 }`, about four out of five automatic drops are `default`. Names that are not in `Config.Crates` are ignored. If no listed name exists, the drop uses `default`.

### Example

A drop every 20 to 30 minutes, only with at least 10 players and 3 police officers on duty, and one minute of delay before the fall:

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

> [!TIP]
> Set the z coordinate of a location to the ground height. The crate falls from `fall.height` metres above it.

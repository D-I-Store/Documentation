---
order: 4
---

# Access and interaction

Who may loot a crate, how players start looting (key or target) and what happens during a loot. Access rules are set per crate type, the interaction for all crates.

## Who may loot

A crate's `access` block decides who may loot it. Set it in `Config.CrateDefaults` for every crate, or in a single crate.

```lua
Config.CrateDefaults = {
    access = {
        jobs = nil,                                -- allowed jobs, nil = no job rule
        onDutyOnly = false,                        -- with jobs: only on duty
        blacklistJobs = { 'police', 'ambulance' }, -- these jobs can never loot
        gangs = nil,                               -- Qbox only
        requiredItem = nil,                        -- an item the player must carry
    },
}
```

- `access = false` lets everyone loot.
- A field left at `nil` is not used as a rule.
- A crate's own `access` replaces the whole default block. Nothing is mixed in from the default, not even `blacklistJobs`.

### Jobs and grades

`jobs` accepts three formats:

```lua
access = { jobs = 'police' }                    -- one job
access = { jobs = { 'police', 'sheriff' } }     -- any of these jobs
access = { jobs = { police = 2, sheriff = 1 } } -- these jobs from this grade up
```

With `onDutyOnly = true`, a player with an allowed job must also be on duty.

### Blacklisted jobs

```lua
access = { blacklistJobs = { 'police', 'ambulance' } }
```

Players with one of these jobs can never loot, whatever the other rules say. By default these are police and ambulance.

### Gangs

```lua
access = { gangs = { 'ballas', 'vagos' } }
access = { gangs = { ballas = 2 } }  -- from gang grade 2 up
```

`gangs` uses the same formats as `jobs`. Gangs exist on Qbox only. ESX has no gang system, so a crate with a gang rule cannot be looted on ESX.

### Required item

```lua
access = {
    blacklistJobs = { 'police', 'ambulance' },
    requiredItem = { name = 'lockpick', remove = true },
}
```

| Field | Meaning |
|-------|---------|
| `name` | Item the player must carry. May be one name per framework, see [Rewards](./rewards.md#item-names-per-framework). |
| `count` | How many the player needs. Default `1`. |
| `remove` | `true` removes the item (`count` of them) once per box, by its first loot that pays something. The player who gave it up collects the rest of that box without a second one; everyone else still has to carry it, but it is not taken again. `false` or left out keeps it. |

Without the item, the player sees `You need: Lockpick` with the item label from your inventory.

### Jobs online

Crates have no rule for players online. To require police or other jobs online before a drop, use `requireJobsOnline` on a [call item](./call-items.md#call-item-options) or `requireJobs` for [automatic drops](./commands.md#automatic-drops).

### Your own rules

For anything the options above cannot express, add a check to `Open.CanCollect` in `server/open.lua`. It runs after every built-in check. See [Customization](./customization.md#server-hooks).

## Key or target

`Config.Interaction.method` sets how players start looting.

### Key

```lua
Config.Interaction = {
    method = 'key',
    key = 38,         -- control id, 38 = E
    keyLabel = 'E',   -- shown in the prompt and the progress bar
    cancelWithKey = true,
    radius = 2.5,
}
```

Within `radius` metres of a landed box, the player sees the prompt `[E] Loot airdrop` and presses the key to loot. The prompt does not show in a vehicle. When several boxes are close, the nearest one is used.

Pressing the key again while the progress bar runs cancels the loot, and the bar shows `[E] cancel`. Right after a loot ends, the key waits half a second, so the press that cancelled does not start the next loot. `cancelWithKey = false` turns this off. A crate with `collect.canCancel = false` cannot be cancelled with the key either. Cancelling works the same with `method = 'target'`.

`key` is a FiveM control id, see the [controls list](https://docs.fivem.net/docs/game-references/controls/). If you change it, set `keyLabel` to match.

### Target

```lua
Config.Interaction = {
    method = 'target',
    radius = 2.5,
    targetIcon = 'fa-solid fa-parachute-box',
}
```

Every landed box gets a target option `Loot airdrop` with the icon `targetIcon`, usable within `radius` metres. di_core picks the target resource (`Config.Target` there: ox_target).

> [!NOTE]
> The look of the prompt, the progress bar and the notifications comes from di_core's `Config.UI`, the same for every D.I-Store script. To change them for the airdrop only, edit `client/open.lua` (see [Customization](./customization.md#client-hooks)).

## Looting

### Loot time and animation

The `collect` block of a crate sets the loot:

```lua
Config.CrateDefaults = {
    collect = {
        duration = 20,
        animation = { dict = 'mini@repair', clip = 'fixing_a_player', flag = 1 },
        canCancel = true,
        disable = { move = true, car = true, combat = true },
    },
}
```

| Option | Meaning |
|--------|---------|
| `duration` | Seconds of looting, per box. |
| `animation` | `{ dict, clip, flag }`, or `{ scenario = 'WORLD_HUMAN_...' }` for a scenario. `false` = no animation. |
| `canCancel` | The player can cancel with the interaction key (see [Key](#key)) or the progress bar's cancel key. |
| `disable` | Controls blocked while looting. |

A crate's own `animation` replaces the default animation as a whole. To use a scenario for one crate:

```lua
Config.Crates = {
    military = {
        collect = { duration = 30, animation = { scenario = 'PROP_HUMAN_BUM_BIN' } },
    },
}
```

### What happens during a loot

1. The box must have landed. Before that, the server refuses with `The crate has not landed yet.`
2. The server checks the player: alive, not in a vehicle, at the box, and allowed by `access`, `requiredItem` and `Open.CanCollect`.
3. The progress bar `Looting <label> ...` runs for `collect.duration` seconds. The server starts its own clock.
4. Every second (`Config.Security.checkInterval`), the server checks that the player is still within range of the box, and (with the `Config.Security` defaults) alive and on foot. If not, the loot is cancelled.
5. When the progress bar ends, the server checks that the loot took as long as it should, checks the player again and pays the rewards.

The loot also stops when the player dies, gets into a vehicle, or the box disappears.

### Several players at one box

Several players can loot the same box at the same time. The first to finish gets the loot. The others are stopped and see `<label> has been looted.` Players within 30 metres of the box get the same message.

### Death and vehicles

With `Config.Security.blockWhenDead = true`, dead or downed players cannot loot. The check uses the ped health, the death metadata of Qbox and the `isDead` or `dead` state bags many death scripts set. If your death script uses something else, add it to `Open.IsDead` in `server/open.lua`.

With `Config.Security.blockInVehicle = true`, players cannot loot from a vehicle.

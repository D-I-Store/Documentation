---
order: 3
---

# Standalone

When no Qbox, QBCore or ESX runs, `di_core` works standalone with FiveM natives only. This page shows what works on its own and how you connect your own money, job and item systems in `custom/server.lua`.

## When standalone is used

`di_core` runs standalone when:

- `Config.Framework = 'auto'` and none of `qbx_core`, `qb-core` and `es_extended` runs, or
- `Config.Framework = 'standalone'`.

The console says so on start:

```bash
[di_core] running standalone: no framework found (Qbox / QBCore / ESX). See custom/server.lua for money and jobs.
[di_core] v0.4.0 ready | framework: standalone | inventory: none
```

## What works without a framework

| Feature | Standalone behavior |
|---------|---------------------|
| Identifier | The player's FiveM `license` identifier. |
| Name | The player's FiveM name. |
| Character info | Empty table. There are no first names, last names or birthdates. |
| Metadata | Stored per player in FiveM's key-value storage (KVP) of `di_core`. It survives restarts. |
| Admins | Through aces only (`Config.AdminAce`). There are no groups. |
| Gangs | Not supported. `SupportsGangs()` is `false`. |
| Items | Work when an inventory resource runs (for example `ox_inventory`). Without one, item functions return nothing. |
| Money, jobs, usable items | Do not exist without a framework. Connect your own system with `DI.Standalone`, see below. |
| Offline players | `GetOfflinePlayer` returns an offline player only when `di_core` has stored metadata for that identifier. Its money is always `0`. |

Anything you do not connect reports nothing: no money, no job. The first time a script asks for it, the console logs one note, for example:

```bash
[di_core] standalone: getMoney needs your own system in custom/server.lua (DI.Standalone.getMoney)
```

## Connecting your own systems

Open `custom/server.lua`. It stays editable when `di_core` is escrowed and is only used when `di_core` runs standalone. It defines the table `DI.Standalone`. Every function is optional.

```lua
DI.Standalone = {
    getMoney = function(src, account)
        return exports.my_money:GetBalance(src, account)          -- a number
    end,

    addMoney = function(src, account, amount, reason)
        return exports.my_money:Add(src, account, amount)         -- true when it worked
    end,

    removeMoney = function(src, account, amount, reason)
        return exports.my_money:Remove(src, account, amount)
    end,

    setMoney = function(src, account, amount, reason)
        return exports.my_money:Set(src, account, amount)
    end,

    -- Job of a player, or nil: { name, label, grade, gradeName, gradeLabel, isBoss, onDuty }
    getJob = function(src)
        return { name = 'police', label = 'Police', grade = 0, isBoss = false, onDuty = true }
    end,

    setJob = function(src, name, grade, onDuty) return false end,
    setDuty = function(src, onDuty) return false end,
    getJobs = function() return {} end,

    -- Usable items: call cb(src, { name = item }) when a player uses the item.
    registerUsableItem = function(item, cb)
        exports.my_inventory:OnUse(item, function(src) cb(src, { name = item }) end)
    end,
}
```

`exports.my_money` and `exports.my_inventory` are placeholders. Replace them with the exports of the resources you run. Restart `di_core` after you edit the file.

## Hook reference

### Money

Accounts arrive with the `di_core` names (`'cash'`, `'bank'`, `'black'`, and any other name a script uses). `amount` is always a whole number above `0` (`setMoney`: `0` or more).

| Hook | Return | Used by |
|------|--------|---------|
| `getMoney(src, account)` | The balance as a number. | `GetMoney`, `GetAccounts`, `player.money`, `RemoveMoney` |
| `addMoney(src, account, amount, reason)` | `true` when it worked. | `AddMoney` |
| `removeMoney(src, account, amount, reason)` | `true` when it worked. | `RemoveMoney` |
| `setMoney(src, account, amount, reason)` | `true` when it worked. | `SetMoney` |

> [!IMPORTANT]
> `RemoveMoney` first checks the balance through `getMoney` and refuses when the player has too little. Without `getMoney`, every balance is `0`, so `RemoveMoney` always fails. Implement `getMoney` together with `removeMoney`.

Only the exact value `true` counts as success. Any other return value is a failure.

To keep an account as an inventory item on a standalone server, map it in `Config.Accounts` with the key `standalone`, for example `black = { qbox = { item = 'black_money' }, qbcore = { item = 'markedbills', worth = true }, esx = 'black_money', standalone = { item = 'black_money' } }`. `di_core` then uses the inventory for that account instead of your money hooks. See [Accounts](./configuration.md#accounts).

### Jobs

| Hook | Return | Used by |
|------|--------|---------|
| `getJob(src)` | The player's job, or `nil`. | `GetJob`, `HasJob`, `IsOnDuty`, `GetPlayers`, `GetPlayersByJob`, `CountJob`, `player.job` |
| `setJob(src, name, grade, onDuty)` | `true` when it worked. `onDuty` may be `nil`. | `SetJob` |
| `setDuty(src, onDuty)` | `true` when it worked. | `SetDuty` |
| `getJobs()` | All jobs. | `GetJobs`, `GetJobInfo`, `DoesJobExist` |

`getJob` returns a table in the `di_core` job format:

```lua
{ name = 'police', label = 'Police', grade = 0, gradeName = 'recruit', gradeLabel = 'Recruit', isBoss = false, onDuty = true }
```

`IsOnDuty` is `true` only when `onDuty` is exactly `true`.

`getJobs` returns a table keyed by job name, in the same shape as `GetJobs()` on the other frameworks. `DoesJobExist(name, grade)` reads the `grades` table, so give every job one:

```lua
getJobs = function()
    return {
        police = {
            name = 'police',
            label = 'Police',
            grades = {
                [0] = { grade = 0, name = 'recruit', label = 'Recruit', salary = 50, isBoss = false },
                [1] = { grade = 1, name = 'chief', label = 'Chief', salary = 150, isBoss = true },
            },
        },
    }
end,
```

### Usable items

| Hook | Used by |
|------|---------|
| `registerUsableItem(item, cb)` | `RegisterUsableItem` |

When a script calls `RegisterUsableItem(item, cb)`, `di_core` passes the item name and the script's callback to your hook. Call `cb(src, { name = item })` when a player uses the item. You can add `metadata` and `slot` to that table if your inventory knows them.

## Limits of standalone

- **Client data:** on the client, standalone player data has the identifier and the name only. `GetJob()` and `GetGang()` return `nil`, `GetMoney()` returns `0` for framework accounts (item accounts are read from the inventory), and `GetMetadata()` returns an empty table. Your hooks run on the server only, so read money and jobs on the server.
- **Events:** standalone fires `playerLoaded` (when a player joins) and `playerUnloaded` (when a player leaves). Changes made through your hooks or through `SetMetadata` fire no `jobUpdated`, `dutyChanged`, `moneyChanged` or `metadataChanged` events.
- **Gangs:** not available. `GetGang` returns `nil` and `SetGang` returns `false`.

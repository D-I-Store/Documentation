---
order: 4
---

# API

Every function and event `di_core` offers to scripts. You need this page when you write a script on top of `di_core` or connect another resource to it. Functions behave the same on Qbox, QBCore, ESX and standalone unless a note says otherwise.

## Using di_core in a script

Add `di_core` to your script's `fxmanifest.lua`:

```lua
dependencies { 'ox_lib', 'di_core' }
shared_scripts { '@ox_lib/init.lua', '@di_core/import.lua' }
```

`import.lua` creates a global `DI` table in your script. Every `DI.<Name>(...)` call goes to the `di_core` export of the same name, on the side (server or client) where you call it. If no resource named `di_core` exists, your script stops with an error.

```lua
-- server
local player = DI.GetPlayer(source)
if DI.RemoveMoney(source, 'bank', 500, 'bought a fishing rod') then
    DI.AddItem(source, 'fishingrod', 1)
    DI.Notify(source, 'You bought a fishing rod', 'success')
end

local cops = DI.CountJob('police', true) -- police on duty

-- client
if DI.HasJob({ police = 2 }) and DI.IsOnDuty() then
    DI.AddBoxZone({
        coords = vec3(441.8, -982.1, 30.7),
        size = vec3(1.5, 1.5, 2.0),
        options = {
            { label = 'Open armory', icon = 'fa-solid fa-gun', job = 'police', onSelect = function(ctx) end },
        },
    })
end

DI.OnPlayerLoaded(function(data) print('Hello ' .. data.name) end)
```

Without the import, call the exports directly:

```lua
local player = exports.di_core:GetPlayer(source)
```

For anything `di_core` does not cover, `GetRawPlayer` (server) and `GetRawPlayerData` (client) return the framework's own object.

## Data shapes

### Player

```lua
Player = {
    source,                    -- server id, nil for offline players
    identifier,                -- Qbox and QBCore citizenid, ESX identifier, standalone license
    license,
    name, firstname, lastname,
    charinfo = { firstname, lastname, birthdate, gender, nationality, phone, height },
    job = Job,                 -- or nil
    gang = Gang,               -- or nil (Qbox and QBCore)
    group,                     -- ESX group, nil on Qbox, QBCore and standalone
    metadata = {},             -- the framework's metadata table
    money = { cash = 0, bank = 0, black = 0 },   -- one entry per account in Config.Accounts
}
```

- `gender` is `'male'`, `'female'` or `nil`.
- `name` is the character name, usually `firstname lastname`. On standalone it is the FiveM name.
- Not every framework fills every `charinfo` field. Qbox and QBCore have no `height`, ESX has no `nationality`, standalone has an empty `charinfo`.

### Job and gang

```lua
Job  = { name, label, type, grade, gradeName, gradeLabel, isBoss, onDuty, salary }
Gang = { name, label, grade, gradeName, gradeLabel, isBoss }
```

- `grade` is a number.
- On ESX, `isBoss` is `true` when the grade name is `boss`.
- On Qbox and QBCore, `gradeLabel` is the grade name.
- On QBCore, a job without a type (`type = 'none'`) has `type = nil`, as on Qbox.

### Job info

`GetJobs()` and `GetGangs()` return definitions in this shape:

```lua
JobInfo = {
    name, label, type, defaultDuty,
    grades = { [grade] = { grade, name, label, salary, isBoss } },
}
```

`defaultDuty` comes from Qbox and QBCore and is `nil` on ESX.

### Item

```lua
Item = { name, label, count, weight, slot, metadata }
```

The ESX default inventory has no slots, so `slot` is `nil` there and `metadata` is an empty table.

### Job and gang filters

Every `jobs` or `gangs` argument accepts three forms:

```lua
'police'                          -- one name
{ 'police', 'sheriff' }           -- any of these names
{ police = 0, ambulance = 2 }     -- name to minimum grade
```

With the first two forms, the optional `minGrade` argument sets the minimum grade (default `0`).

## Server functions

All server functions take the player's server id as `src`. A string id is converted to a number.

### Info

| Function | Returns |
|----------|---------|
| `GetActive()` | `{ framework, inventory, gangs, version }`: the active adapter names, whether gangs are supported and the `di_core` version. |
| `GetFramework()` | `'qbox'`, `'qbcore'`, `'esx'`, `'standalone'` or `nil`. |
| `SupportsGangs()` | `true` on Qbox and QBCore, `false` otherwise. |
| `GetLocale()` | The language code from `Config.Locale`, `'en'` when it is not set. |

### Players

| Function | Returns |
|----------|---------|
| `GetPlayer(src)` | `Player` or `nil`. |
| `GetRawPlayer(src)` | The Qbox or QBCore player object, the ESX `xPlayer`, or on standalone `{ source, identifier, name }`. |
| `GetPlayerByIdentifier(identifier)` | The online `Player` with that identifier, or `nil`. |
| `GetOfflinePlayer(identifier)` | `Player` for an online or offline player, or `nil`. `source` is `nil` when the player is offline. |
| `GetPlayers(filter?)` | List of `Player`. `filter` is optional: `{ job = jobs, gang = gangs, onDuty = true }`. |
| `GetPlayerSources()` | List of server ids of players with a loaded character (on standalone: every connected player). |
| `GetIdentifier(src)` | The identifier, or `nil`. |
| `GetName(src)` | The name, or `nil`. |
| `GetCharInfo(src)` | The `charinfo` table, or `nil`. |
| `IsLoaded(src)` | `true` between `playerLoaded` and `playerUnloaded`. Players who were online when `di_core` started count as loaded. |

`GetOfflinePlayer` notes:

- On ESX it reads the `users` table through oxmysql and waits for the result.
- `money` of an offline player only contains framework accounts. Item accounts (for example `black` on Qbox and QBCore) are left out.
- On standalone, see [Standalone](./standalone.md#what-works-without-a-framework).

### Jobs

| Function | Returns |
|----------|---------|
| `GetJob(src)` | `Job` or `nil`. |
| `HasJob(src, jobs, minGrade?)` | `true` when the player has one of the jobs at the required grade. |
| `SetJob(src, name, grade, onDuty?)` | `true` when the job was set. Without `onDuty`, the framework's default duty applies. On QBCore and ESX, a job or grade that does not exist returns `false`. |
| `IsOnDuty(src)` | `true` when the player's job is on duty. |
| `SetDuty(src, onDuty)` | `true` when the duty was set. |
| `GetJobs()` | All jobs: `{ [name] = JobInfo }`. |
| `GetJobInfo(name)` | `JobInfo` or `nil`. |
| `DoesJobExist(name, grade?)` | `true` when the job exists, and, if `grade` is given, has that grade. |
| `GetPlayersByJob(jobs, onDutyOnly?)` | List of server ids of online players with one of the jobs. |
| `CountJob(jobs, onDutyOnly?)` | Number of online players with one of the jobs. |

### Gangs

Gangs exist on Qbox and QBCore. On ESX and standalone, `GetGang` returns `nil`, `SetGang` returns `false` (with a warning in the console) and `GetGangs` returns an empty table.

| Function | Returns |
|----------|---------|
| `GetGang(src)` | `Gang` or `nil`. |
| `HasGang(src, gangs, minGrade?)` | `true` when the player is in one of the gangs at the required grade. |
| `SetGang(src, name, grade)` | `true` when the gang was set. |
| `GetGangs()` | All gangs: `{ [name] = JobInfo }`. |
| `GetGangInfo(name)` | The gang definition, or `nil`. |

### Money

`account` is a `di_core` account name such as `'cash'`, `'bank'` or `'black'` (see [Accounts](./configuration.md#accounts)). The default is `'cash'`. Amounts are rounded down to whole numbers.

| Function | Returns |
|----------|---------|
| `GetMoney(src, account?)` | The balance as a number, `0` when unknown. |
| `GetAccounts(src)` | `{ cash = 0, bank = 0, black = 0, ... }` for every account in `Config.Accounts`. |
| `AddMoney(src, account, amount, reason?)` | `true` when it worked. `amount` must be above `0`. |
| `RemoveMoney(src, account, amount, reason?)` | `true` when it worked. `false` when the player has too little: nothing is removed then. |
| `SetMoney(src, account, amount, reason?)` | `true` when it worked. `amount` must be `0` or more. |

For an item account, these functions read, add and remove the item in the inventory. `SetMoney` adds or removes the difference. For a worth item (black money on QBCore, see [Black money on QBCore](./configuration.md#black-money-on-qbcore)), the balance is the sum of the bags' `worth`, `AddMoney` adds one bag, `RemoveMoney` takes bags and gives the change back as one bag, and `SetMoney` replaces every bag with one bag of the new amount.

### Metadata

| Function | Returns |
|----------|---------|
| `GetMetadata(src, key?)` | The value for `key`, or the whole metadata table without `key`. |
| `SetMetadata(src, key, value)` | `true` when it worked. `key` must be a string. |

- ESX accepts numbers, strings and tables, not booleans. A `nil` value clears the key.
- Standalone stores metadata in the KVP storage of `di_core`. See [Standalone](./standalone.md).

### Items

Item functions need an inventory. Without one, they return `0`, `false` or an empty table, and the console logs one note.

| Function | Returns |
|----------|---------|
| `GetItemCount(src, item, metadata?)` | The count, as a number. |
| `HasItem(src, item, count?, metadata?)` | `true` when the player has at least `count` (default `1`). |
| `CanCarryItem(src, item, count?, metadata?)` | `true` when the player can carry `count` (default `1`) more. |
| `AddItem(src, item, count, metadata?)` | `true` when it worked. `count` must be above `0`. |
| `RemoveItem(src, item, count, metadata?)` | `true` when it worked. `false` when the player has fewer: nothing is removed then. |
| `GetInventory(src)` | List of `Item`. |
| `GetItems()` | All registered items: `{ [name] = { name, label, weight } }`. |
| `GetItemData(item)` | `{ name, label, weight }` or `nil`. |
| `GetItemLabel(item)` | The item's label, or the item name when it has none. |
| `RegisterUsableItem(item, cb)` | `true` when registered. `cb(src, { name, metadata, slot })` runs when a player uses the item. |

How `metadata` is matched depends on the inventory:

- **ox_inventory:** items match when they contain the given metadata (a subset match).
- **qs-inventory:** only `AddItem` passes metadata on. Counting, removing and `CanCarryItem` ignore it.
- **qb-inventory (QBCore):** counting and removing match items that contain the given metadata (a subset match on the item's `info`). `CanCarryItem` ignores it.
- **ESX default inventory:** metadata is ignored. `AddItem` returns `false` for an item ESX does not know or the player cannot carry.

`RegisterUsableItem` registers the item with the framework (Qbox `CreateUseableItem`, QBCore `QBCore.Functions.CreateUseableItem`, `ESX.RegisterUsableItem`). On standalone it calls your `registerUsableItem` hook, see [Standalone](./standalone.md#usable-items).

### Permissions

| Function | Returns |
|----------|---------|
| `IsAdmin(src)` | `true` when the player has `Config.AdminAce`, or on ESX a group from `Config.AdminGroups`. See [Admins](./configuration.md#admins). |
| `HasPermission(src, ace)` | `true` when the ace is allowed for the player. |
| `GetGroup(src)` | The ESX group (`'user'`, `'admin'`, ...). `nil` on Qbox, QBCore and standalone. |

### Notify

| Function | Returns |
|----------|---------|
| `Notify(src, message, kind?, duration?, title?)` | Nothing. Shows a notification to the player through `Config.UI.notify`. |

`kind` is `'inform'` (default), `'success'`, `'error'` or `'warning'`. `'info'` and `'warn'` are accepted as well. Any other value becomes `'inform'`. `duration` is in milliseconds.

`Notify` sends the client event `di_core:client:notify` with the arguments `(message, kind, duration, title)`. You can trigger it from any server script:

```lua
TriggerClientEvent('di_core:client:notify', source, 'Saved', 'success', 5000, 'Garage')
```

## Client functions

### Info

| Function | Returns |
|----------|---------|
| `GetActive()` | `{ framework, inventory, target, gangs, version }`. |
| `GetFramework()` | `'qbox'`, `'qbcore'`, `'esx'`, `'standalone'` or `nil`. |
| `SupportsGangs()` | `true` on Qbox and QBCore, `false` otherwise. |
| `GetLocale()` | The language code from `Config.Locale`, `'en'` when it is not set. |

### Player

| Function | Returns |
|----------|---------|
| `IsLoaded()` | `true` when the player's character is loaded. |
| `GetPlayerData()` | `Player` of the local player, or `nil` before the character is loaded. `money` contains the framework accounts from `Config.Accounts`. |
| `GetRawPlayerData()` | The framework's own `PlayerData`. |
| `GetIdentifier()` | The identifier, or `nil`. |
| `GetName()` | The name, or `nil`. |
| `GetCharInfo()` | The `charinfo` table, or `nil`. |

### Jobs and gangs

| Function | Returns |
|----------|---------|
| `GetJob()` | `Job` or `nil`. |
| `HasJob(jobs, minGrade?)` | `true` when the player has one of the jobs at the required grade. |
| `IsOnDuty()` | `true` when the player's job is on duty. |
| `GetGang()` | `Gang` or `nil`. |
| `HasGang(gangs, minGrade?)` | `true` when the player is in one of the gangs at the required grade. |

### Money and metadata

| Function | Returns |
|----------|---------|
| `GetMoney(account?)` | The balance as a number. Default account `'cash'`. Item accounts are read from the inventory. |
| `GetMetadata(key?)` | The value for `key`, or the whole metadata table without `key`. |

On the client, `GetMoney` knows the accounts listed in `Config.Accounts` only. Other names return `0`.

### Items

These functions need an inventory. Without one, they log an error and return `0`, `false`, an empty table or the item name.

| Function | Returns |
|----------|---------|
| `GetItemCount(item, metadata?)` | The count, as a number. |
| `HasItem(item, count?, metadata?)` | `true` when the player has at least `count` (default `1`). |
| `GetInventory()` | List of `Item`. |
| `GetItemLabel(item)` | The item's label, or the item name when it has none. |

### UI

All UI functions go through the provider set in `Config.UI`, see [UI providers](./ui-providers.md).

| Function | Returns |
|----------|---------|
| `Notify(message, kind?, duration?, title?)` | Nothing. Same `kind` values as the server `Notify`. |
| `Progress(options)` | Waits until the bar ends. `true` when completed, `false` when cancelled. `options` use the ox_lib progressBar format. |
| `CancelProgress()` | Nothing. Cancels the running progress bar. |
| `IsProgressActive()` | `true` while a progress bar runs. |
| `ShowTextUI(text, options?)` | Nothing. Shows a prompt such as `[E] Open`. `options` are ox_lib textUI options. |
| `HideTextUI()` | Nothing. Hides the prompt. Call it when the player walks away. |

```lua
local done = DI.Progress({
    duration = 5000,
    label = 'Opening crate',
    canCancel = true,
    disable = { move = true, car = true, combat = true },
})
if done then
    -- completed
end
```

### Target

Target functions need `ox_target` or `qb-target`. Without one, they log an error and return `nil`. Everything a script adds is removed when that script stops.

| Function | Returns |
|----------|---------|
| `AddBoxZone(data)` | The zone id. `data`: `{ coords, size?, rotation?, debug?, options }`. |
| `AddSphereZone(data)` | The zone id. `data`: `{ coords, radius?, debug?, options }`. |
| `RemoveZone(id)` | Nothing. |
| `AddLocalEntity(entity, options)` | The list of option names. |
| `RemoveLocalEntity(entity, names?)` | Nothing. Without `names`, all options on the entity are removed. |
| `AddModel(models, options)` | The list of option names. |
| `RemoveModel(models, names?)` | Nothing. Without `names`, all options on the models are removed. |

Zone fields:

| Field | Default | Meaning |
|-------|---------|---------|
| `coords` | | `vector3`, `vector4` or `{ x, y, z }`. |
| `size` | `vec3(2.0, 2.0, 2.0)` | Box size (box zone only). |
| `rotation` | `0.0` | Box heading (box zone only). |
| `radius` | `1.5` | Sphere radius (sphere zone only). |
| `debug` | | `true` draws the zone. |
| `options` | | List of target options. |

A target option:

```lua
{
    name = 'my_option',          -- optional, generated when missing
    label = 'Open armory',
    icon = 'fa-solid fa-gun',    -- optional
    distance = 2.0,              -- optional
    job = 'police',              -- optional, any job filter form
    item = 'lockpick',           -- optional, required item
    onSelect = function(ctx) end,                          -- ctx = { entity, coords, distance }
    canInteract = function(entity, distance, coords) return true end,   -- optional
}
```

Options without a `name` get one (`di_core_option_<n>`). Pass the returned names to `RemoveLocalEntity` or `RemoveModel` to remove single options.

> [!NOTE]
> qb-target uses one interaction distance per zone, entity or model. `di_core` takes the largest `distance` of the options, at least `2.0`. In `canInteract`, `coords` is `nil` on qb-target when there is no entity.

## Events

`di_core` fires its events as local events. Listen with `AddEventHandler` on the same side, or use the helpers from `import.lua`.

### Server events

| Event | Arguments |
|-------|-----------|
| `di_core:server:playerLoaded` | `src` |
| `di_core:server:playerUnloaded` | `src` |
| `di_core:server:jobUpdated` | `src, job` |
| `di_core:server:dutyChanged` | `src, onDuty` |
| `di_core:server:gangUpdated` | `src, gang` (Qbox and QBCore) |
| `di_core:server:moneyChanged` | `src, account, amount, action, reason` |
| `di_core:server:metadataChanged` | `src, key, value` |

`playerLoaded` fires once until the player unloads. `playerUnloaded` also fires when a player leaves the server.

### Client events

| Event | Arguments |
|-------|-----------|
| `di_core:client:playerLoaded` | `data` (the local `Player`) |
| `di_core:client:playerUnloaded` | none |
| `di_core:client:jobUpdated` | `job` |
| `di_core:client:dutyChanged` | `onDuty` |
| `di_core:client:gangUpdated` | `gang` (Qbox and QBCore) |
| `di_core:client:moneyChanged` | `account, amount, action` |
| `di_core:client:metadataChanged` | `key, value` |

On the client, `playerLoaded` waits up to 5 seconds for the framework to fill its player data. `data` is `nil` if it is still missing then. It fires once per character until the next `playerUnloaded`, on every framework, even when the framework sends its own loaded event several times (QBCore does). A character switch fires it again.

In `moneyChanged`, `account` is the `di_core` name (`'cash'`, not ESX's `'money'`) and `action` is `'add'`, `'remove'` or `'set'`. For `add` and `remove`, `amount` is the change. For `set`, `amount` is the new balance.

### Event helpers

With `@di_core/import.lua`, you register handlers without event names. Each helper picks the server or client event for the side you call it on.

| Helper | Server callback | Client callback |
|--------|-----------------|-----------------|
| `DI.OnPlayerLoaded(cb)` | `cb(src)` | `cb(data)` |
| `DI.OnPlayerUnloaded(cb)` | `cb(src)` | `cb()` |
| `DI.OnJobUpdated(cb)` | `cb(src, job)` | `cb(job)` |
| `DI.OnDutyChanged(cb)` | `cb(src, onDuty)` | `cb(onDuty)` |
| `DI.OnGangUpdated(cb)` | `cb(src, gang)` | `cb(gang)` |
| `DI.OnMoneyChanged(cb)` | `cb(src, account, amount, action, reason)` | `cb(account, amount, action)` |
| `DI.OnMetadataChanged(cb)` | `cb(src, key, value)` | `cb(key, value)` |

```lua
DI.OnJobUpdated(function(src, job)
    print(('%s is now %s (grade %d)'):format(GetPlayerName(src), job.name, job.grade))
end)
```

## Framework differences

`di_core` makes the frameworks look the same where it can. These differences come from the frameworks:

- **moneyChanged:** on Qbox and QBCore, `di_core` passes the framework's own money events on, including `set`. Item accounts (black money on Qbox and QBCore) fire it only for changes made through `di_core`. On the ESX server, `set` is passed on only when no `add` or `remove` for the same account follows in the same tick. On the ESX client, `di_core` compares the balance before and after, so the event is always `add` or `remove`.
- **metadataChanged:** on the ESX server, only changes made through `SetMetadata` are reported, because ESX fires no server event for metadata. On the ESX client, every change ESX sends is reported.
- **metadataChanged on QBCore:** qb-core sends the metadata as a whole table. `di_core` compares it with the last one and reports every key that changed.
- **Duty on QBCore:** a duty-only change fires `dutyChanged` and no `jobUpdated`. `SetDuty` also fires QBCore's own duty events, which qb-policejob and qb-ambulancejob listen to.
- **Duty on ESX:** a duty-only change fires `dutyChanged` and, on the server, no `jobUpdated`. On the client, ESX's job update also fires `jobUpdated`. ESX versions without a duty system count every player as on duty.
- **Gangs:** Qbox and QBCore.
- **Standalone:** fires only `playerLoaded` and `playerUnloaded`. See [Standalone](./standalone.md#limits-of-standalone).

## Add your own system

Every supported framework, inventory, target and UI system is one adapter folder under `bridge/<category>/<name>/`, for example `bridge/inventory/ox_inventory/`. The folder stays editable when `di_core` is escrowed, so you can add a system `di_core` does not support yet:

1. Copy the folder of an existing adapter in the same category and rename it.
2. In the copy, call `DI.RegisterAdapter(category, name, { priority, detect, ... })` with the same functions as the adapter you copied. `detect` returns whether the system runs on this server. Among the detected adapters, the one with the highest `priority` wins. A UI adapter fills `DI.UI.<name>` instead, as the copied file shows.
3. List the new files in `di_core`'s `fxmanifest.lua` next to the other adapters.

Nothing else changes. To force your adapter over the detected one, set its name in [config.lua](./configuration.md#systems).

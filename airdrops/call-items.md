---
order: 3
---

# Call items

A call item is a usable item that calls a crate down where the player stands, like a signal flare. Any item can be one, each with its own crate type, cooldowns and rules.

## How a call works

1. The player uses the item from the inventory.
2. The server checks cooldowns, the item, access, required jobs online and the place.
3. The client checks that the player is not inside an interior and plays the use animation with a progress bar.
4. The server checks again that the player has not moved more than 5 metres and that the place is still valid, then takes the item.
5. Red smoke marks the spot. After `delay` seconds the crate starts to fall, and the announcement goes out to every player.

The use comes from your framework's usable item system on the server, so a client cannot fake it. If a check fails or the player cancels the progress bar, the player keeps the item and no cooldown starts.

## Set up a call item

### 1. Create the item in your inventory

Use any name, label and image you like.

ox_inventory, in `ox_inventory/data/items.lua`:

```lua
['airdrop_flare'] = {
    label = 'Airdrop Flare',
    weight = 500,
    stack = true,
    close = true,
    description = 'Calls a supply drop to your position',
},
```

> [!IMPORTANT]
> Do not give the item a `client` or `server` block in ox_inventory. The use must reach the framework, where Airdrops registers it.

QBCore, in `qb-core/shared/items.lua` (the picture goes into `qb-inventory/html/images/`):

```lua
airdrop_flare = { name = 'airdrop_flare', label = 'Airdrop Flare', weight = 500, type = 'item', image = 'airdrop_flare.png', unique = false, useable = true, shouldClose = true, description = 'Calls a supply drop to your position' },
```

ESX default inventory, in your database:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES ('airdrop_flare', 'Airdrop Flare', 1, 0, 1);
```

Other inventories: add the item the way your inventory documents it, without a use action of its own.

### 2. List it in Config.CallItems

```lua
Config.CallItems = {
    { item = 'airdrop_flare' },
}
```

Use the same item name, then restart `di_airdrop`. About 15 seconds after the start, the server console warns if the item does not exist in your inventory yet: then step 1 is missing.

The item name may differ per framework:

```lua
Config.CallItems = {
    { item = { esx = 'airdrop_flare', qbox = 'signal_flare', qbcore = 'airdrop_flare' } },
}
```

> [!TIP]
> Leave `Config.CallItems` empty to turn call items off.

## Defaults and overrides

`Config.CallItemDefaults` holds the settings every call item starts from. Each entry in `Config.CallItems` lists only what differs, with the same rules as crates (see [Configuration](./configuration.md#defaults-and-overrides)):

- A value you leave out uses the default.
- `false` switches a feature off, for example `use = false` or `signal = false`.
- Tables merge key by key: `use = { duration = 5 }` keeps the default animation.
- `access` and `requireJobsOnline` replace the default as a whole.

## Call item options

| Option | Default | Meaning |
|--------|---------|---------|
| `item` | (required) | Item name, or one name per framework. |
| `crate` | `'default'` | Crate type from `Config.Crates`. An unknown type logs a warning and the item is not registered. |
| `delay` | `30` | Seconds from use until the crate starts to fall. |
| `consume` | `true` | Remove one item on use. `false` = the player keeps it. |
| `cooldown` | `10 * 60` | Seconds before the same player can call again with this item. `0` = none. |
| `globalCooldown` | `0` | Seconds before anyone can call again with this item. `0` = none. |
| `access` | see below | Who may use the item. `false` = everyone. |
| `requireJobsOnline` | `false` | Players with certain jobs that must be online, for example `{ jobs = { 'police' }, count = 2, onDutyOnly = true }`. |
| `outdoorsOnly` | `true` | Refuse the call inside buildings and interiors. |
| `minDistance` | `150.0` | Metres to any other drop. `0` = no limit. |
| `use` | see below | What the player does when using the item. `false` = instant, no animation. |
| `signal` | `true` | Red smoke at the spot until the crate lands. |

### access

| Option | Default | Meaning |
|--------|---------|---------|
| `access.jobs` | `nil` | Allowed jobs. `nil` = no job rule. |
| `access.onDutyOnly` | `false` | With `jobs`: only players on duty. |
| `access.blacklistJobs` | `{ 'police', 'ambulance' }` | Jobs that can never use the item. |
| `access.gangs` | `nil` | Allowed gangs (Qbox and QBCore only). |

The formats are the same as for crates, see [Access and interaction](./access-and-interaction.md#who-may-loot). `requiredItem` does not apply to call items.

### use

| Option | Default | Meaning |
|--------|---------|---------|
| `use.duration` | `3` | Seconds of the progress bar. `0` = instant. |
| `use.animation` | `{ dict = 'anim@mp_fireworks', clip = 'place_firework_3_box', flag = 0 }` | Animation during the progress bar. `false` = none. |
| `use.canCancel` | `true` | The player can cancel the use. |

While the progress bar runs, movement, vehicle and combat controls are blocked.

### signal

The signal uses the smoke effect from `Config.Flare` and burns until the crate lands (the delay plus the crate's fall time). There is no signal when `delay` is `0` or when `Config.Flare.enabled` is `false`.

## Cooldowns

- **`cooldown`** applies per player. It follows the player's identifier, not the server id, so reconnecting does not reset it.
- **`globalCooldown`** applies to everyone. After one call, nobody can use this item again until it runs out.
- Both count per call item. Two different call items have separate cooldowns.
- Both are kept in memory. A restart of `di_airdrop` or the server resets them.

The player sees the remaining seconds, for example `You can call another airdrop in 420 seconds.`

## Reservation

The moment a player starts using a call item, the server reserves the cooldowns and the spot:

- The personal and the global cooldown count from that moment, so a second player cannot call at the same time.
- The spot counts as an occupied drop position for `minDistance`, so two players cannot call side by side.

If the call fails or is cancelled, the reservation is released and the cooldowns go back to what they were. The item is given back if the drop cannot be spawned (for example because `Config.MaxActive` is reached).

## Requirements and refusals

| Check | When it fails |
|-------|---------------|
| Global cooldown | `Someone just called an airdrop. Try again in %s seconds.` |
| Personal cooldown | `You can call another airdrop in %s seconds.` |
| `access` | `You are not allowed to call an airdrop.` |
| `requireJobsOnline` | `Not enough officers on duty to call an airdrop.` |
| In a vehicle | `You can't call an airdrop from a vehicle.` |
| `minDistance` | `Too close to another airdrop.` |
| `outdoorsOnly` | `You need open sky to call an airdrop.` |
| Moved during the use | `Looting failed: stay at the crate and try again.` |
| `Config.MaxActive` reached | `Too many airdrops are active already.` |

`%s` is replaced with the remaining seconds. On success the player sees `Airdrop requested. It arrives in %s seconds.`, where the number is the `delay`.

## Examples

A flare that uses every default:

```lua
Config.CallItems = {
    { item = 'airdrop_flare' },
}
```

A rarer item for the military crate with stricter rules:

```lua
Config.CallItems = {
    { item = 'airdrop_flare' },
    {
        item = 'military_signal',
        crate = 'military',
        delay = 60,
        cooldown = 30 * 60,
        globalCooldown = 15 * 60,
        requireJobsOnline = { jobs = { 'police' }, count = 2, onDutyOnly = true },
        minDistance = 300.0,
        use = { duration = 5 },
    },
}
```

A reusable radio only police officers on duty may use, instant and without smoke:

```lua
Config.CallItems = {
    {
        item = 'supply_radio',
        consume = false,
        cooldown = 60 * 60,
        access = { jobs = { 'police' }, onDutyOnly = true },
        use = false,
        signal = false,
    },
}
```

Because `access` replaces the default block as a whole, the default `blacklistJobs` (which lists `police`) does not apply to the radio.

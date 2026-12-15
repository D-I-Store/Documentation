---
order: 1
---

# Configuration

Every option in `di_core`'s `config.lua`, with its default and what it does. Restart `di_core` when you change the file, then the scripts that use it (or the whole server). If di_farming, di_crafting, di_drugplants and di_methlab are still running, they also register their items again and rebuild their targets on their own; their config and the `di_core` version are read only at their own start.

## Overview

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Debug` | `false` | Prints extra debug lines to the console. |
| `Config.Locale` | `'en'` | Language of every D.I-Store script whose own locale is `'auto'`. |
| `Config.Framework` | `'auto'` | Which framework `di_core` talks to. |
| `Config.Inventory` | `'auto'` | Which inventory `di_core` talks to. |
| `Config.Target` | `'auto'` | Which target `di_core` talks to. |
| `Config.Interaction` | `'auto'` | Whether the scripts are used with the E key or the target. |
| `Config.UI` | `'auto'` | Which system shows notifications, progress bars and prompts. |
| `Config.AdminAce` | `'command'` | Ace that makes a player an admin. |
| `Config.AdminGroups` | `{ admin = true, superadmin = true }` | ESX groups that count as admin. |
| `Config.Accounts` | `cash`, `bank`, `black` | Account names scripts use, mapped to each framework. |
| `Config.Items.writeEsx` | `true` | On ESX, writes the items scripts register into the SQL table `items`. |
| `Config.Items.slots` | `{ qs = 40 }` | Player slots of qs-inventory. |
| `Config.SelfTest.item` | `'water'` | Item used by `/dicore_selftest`. |

## Debug

```lua
Config.Debug = false
```

`true` prints debug lines, for example which adapter `di_core` picked for each category (`using framework adapter "qbox"`). Leave it off on a live server.

## Locale

```lua
Config.Locale = 'en'
```

The language of every D.I-Store script whose own `Config.Locale` is `'auto'`. Every script ships German (`'de'`) and English (`'en'`). Any other language code works once a script has a file for it in its `locales/` folder. Texts missing from that file fall back to English.

Scripts read this value with `GetLocale()`, see [API](./api.md#info).

## Systems

```lua
Config.Framework = 'auto'
Config.Inventory = 'auto'
Config.Target = 'auto'
```

`'auto'` detects the running resource. Set a fixed value only when detection picks the wrong one.

| Option | Values |
|--------|--------|
| `Config.Framework` | `'auto'`, `'qbox'`, `'esx'`, `'standalone'` |
| `Config.Inventory` | `'auto'`, `'di_inventory'`, `'ox_inventory'`, `'qs_inventory'`, `'framework'` (ESX default inventory) |
| `Config.Target` | `'auto'`, `'ox_target'`, `'qb_target'` |

How `'auto'` decides:

- **Framework:** `qbox` when `qbx_core` runs, `esx` when `es_extended` runs, otherwise `standalone`.
- **Inventory:** `di_inventory` first (also while it is still starting; when it starts after `di_core`, `di_core` switches to it and prints one line), then `ox_inventory`, then `qs_inventory`, then the framework's own inventory (the ESX default inventory). On a standalone server, a missing inventory is not an error.
- **Target:** `ox_target` first, then `qb_target`. The target is optional on every framework.

> [!WARNING]
> A fixed value is used as it is, without checking that the resource runs. A name `di_core` does not know leaves that category inactive. For the framework, and for the inventory on Qbox or ESX, the console then prints `unknown <category> "<name>" in config.lua`.

## Interaction

```lua
Config.Interaction = 'auto'
```

How players use every D.I-Store script whose own interaction setting is `'auto'`: with the E key (a prompt when they stand at the thing) or with the target (`Alt`, ox_target).

| Value | What happens |
|-------|--------------|
| `'auto'` | The E key while [di_interact](../interact/README.md) is in your resources: its prompt, and the outline of the thing the player uses. Without di_interact: the target where one runs, else the E key. |
| `'key'` | Always the E key, even when a target runs. |
| `'target'` | Always the target while one runs, else the E key. |

A script set to `'key'` or `'target'` in its own config keeps that. di_interact counts as soon as it is in your resources, also while it still starts after the scripts. Restart the scripts after a change. Scripts read this value with `UseTarget()`, see [API](./api.md#info-1).

## UI

```lua
Config.UI = {
    notify = 'auto',
    progress = 'auto',
    progressStyle = 'bar',
    textUI = 'auto',
    events = { ... },
}
```

| Key | Default | Values |
|-----|---------|--------|
| `notify` | `'auto'` | `'auto'`, `'di_interact'`, `'ox_lib'`, `'esx'`, `'qbox'`, `'event'`, `'custom'` |
| `progress` | `'auto'` | `'auto'`, `'di_interact'`, `'ox_lib'`, `'esx'`, `'custom'` |
| `progressStyle` | `'bar'` | `'bar'`, `'circle'` (ox_lib only) |
| `textUI` | `'auto'` | `'auto'`, `'di_interact'`, `'ox_lib'`, `'esx'`, `'event'`, `'custom'` |
| `events` | okokNotify and cd_drawtextui examples | Event definitions for the `'event'` provider |

`'auto'` uses [Progress & Prompt](../interact/README.md) (`di_interact`) while that resource runs and ox_lib otherwise. Anything a provider does not offer falls back to ox_lib. [UI providers](./ui-providers.md) explains the providers, the `events` table and your own functions.

## Admins

```lua
Config.AdminAce = 'command'
Config.AdminGroups = { admin = true, superadmin = true }
```

These two options drive `IsAdmin()`. A player counts as admin when:

- the ace in `Config.AdminAce` is allowed for the player, or
- on ESX, the player's group is listed in `Config.AdminGroups` with `true`.

The default ace `command` works out of the box, because the default Qbox and ESX `server.cfg` files grant `command` to `group.admin`. Set `Config.AdminAce` to `false` to rely on ESX groups only. Qbox and standalone have no groups, so they use the ace only.

## Accounts

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, esx = 'black_money' },
}
```

Scripts always use the names on the left (`cash`, `bank`, `black`). Each entry says what that account is called in each framework:

- A **string** is a framework account, for example `'money'` on ESX.
- **`{ item = 'name' }`** means the money is an inventory item. `di_core` reads, adds and removes that item instead of a framework account. One item is worth 1. By default, black money on Qbox is the `black_money` item.
- **`{ item = 'name', worth = true }`** means the money is bags of an item that each hold their value in the metadata field `worth`. No default entry uses it, see [Worth items](#worth-items).

The keys inside each entry are framework names: `qbox`, `esx` and, if you need it, `standalone`. A framework without a key gets the account name unchanged. Account names that are not in `Config.Accounts` are passed to the framework unchanged too.

You can add accounts. Every account listed here appears in `GetAccounts()` and in `player.money`.

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, esx = 'black_money' },
    crypto = { qbox = 'crypto' },
}
```

> [!NOTE]
> An item account needs an inventory. Without one, its balance is `0` and adding or removing fails. Item accounts of offline players are not available: an offline player's money only holds framework accounts.

### Worth items

With `worth = true`, an account is paid in bags of one item, the way marked bills work:

- The balance is the sum of `worth` over every bag of the item the player carries.
- A payout adds one new bag with the amount as its `worth`.
- A payment takes bags until the amount is covered and gives the change back as one new bag. It is all or nothing: when one step fails, the bags taken so far go back and the payment fails.
- A bag without a `worth` counts `0`.

Example: black money on Qbox as marked bills.

```lua
black = { qbox = { item = 'marked_bills', worth = true }, esx = 'black_money' },
```

## Items

```lua
Config.Items = {
    writeEsx = true,
    slots = { qs = 40 },
}
```

Scripts register the items they need with `RegisterItems`, see [API: Item hub](./api.md#item-hub). On ESX the items come from the SQL table `items` when the server starts: ESX reads it for its own inventory, and ox_inventory reads it when it runs on ESX. With `writeEsx = true`, `di_core` adds each missing item to that table (`INSERT IGNORE`: a row that exists is never changed), and the item is usable after the next server restart. The weight is written in the unit of the reader: whole kg (rounded up, at least 1) for the ESX default inventory, grams for ox_inventory. With `false`, nothing is written: the console prints the SQL lines and you add them yourself. Without a running oxmysql nothing is written either.

`slots` is the number of player slots of qs-inventory (`qs`). On qs-inventory `di_core` picks the slot for an item itself, so that items with different metadata keep their own stacks, and it uses only slots 1 to this number. Set it to the inventory's own slot setting: a smaller inventory would otherwise get items in slots the player cannot see. Without the key, it is 40.

## Selftest

```lua
Config.SelfTest = {
    item = 'water',
}
```

The item `/dicore_selftest` adds and removes once for the item round trip. It must exist in your inventory. See [Selftest](./selftest.md).

---
order: 1
---

# Configuration

Every option in `di_core`'s `config.lua`, with its default and what it does. Restart `di_core` (and the D-I Store scripts after it) when you change the file.

## Overview

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Debug` | `false` | Prints extra debug lines to the console. |
| `Config.Locale` | `'en'` | Language of every D-I Store script whose own locale is `'auto'`. |
| `Config.Framework` | `'auto'` | Which framework `di_core` talks to. |
| `Config.Inventory` | `'auto'` | Which inventory `di_core` talks to. |
| `Config.Target` | `'auto'` | Which target `di_core` talks to. |
| `Config.UI` | ox_lib for everything | Which system shows notifications, progress bars and prompts. |
| `Config.AdminAce` | `'command'` | Ace that makes a player an admin. |
| `Config.AdminGroups` | `{ admin = true, superadmin = true }` | ESX groups that count as admin. |
| `Config.Accounts` | `cash`, `bank`, `black` | Account names scripts use, mapped to each framework. |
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

The language of every D-I Store script whose own `Config.Locale` is `'auto'`. Every script ships German (`'de'`) and English (`'en'`). Any other language code works once a script has a file for it in its `locales/` folder. Texts missing from that file fall back to English.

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
| `Config.Framework` | `'auto'`, `'qbox'`, `'qbcore'`, `'esx'`, `'standalone'` |
| `Config.Inventory` | `'auto'`, `'ox_inventory'`, `'qs_inventory'`, `'framework'` (ESX default inventory, qb-inventory on QBCore) |
| `Config.Target` | `'auto'`, `'ox_target'`, `'qb_target'` |

How `'auto'` decides:

- **Framework:** `qbox` when `qbx_core` runs, `qbcore` when `qb-core` runs, `esx` when `es_extended` runs, otherwise `standalone`. Qbox also answers to the name `qb-core`, so a Qbox server is always `qbox`.
- **Inventory:** `ox_inventory` first, then `qs_inventory`, then the framework's own inventory (the ESX default inventory, or qb-inventory on QBCore). On a standalone server, a missing inventory is not an error.
- **Target:** `ox_target` first, then `qb_target`. The target is optional on every framework.

> [!WARNING]
> A fixed value is used as it is, without checking that the resource runs. A name `di_core` does not know leaves that category inactive. For the framework, and for the inventory on Qbox, QBCore or ESX, the console then prints `unknown <category> "<name>" in config.lua`.

## UI

```lua
Config.UI = {
    notify = 'ox_lib',
    progress = 'ox_lib',
    progressStyle = 'bar',
    textUI = 'ox_lib',
    events = { ... },
}
```

| Key | Default | Values |
|-----|---------|--------|
| `notify` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'qbox'`, `'qbcore'`, `'event'`, `'custom'` |
| `progress` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'custom'` |
| `progressStyle` | `'bar'` | `'bar'`, `'circle'` (ox_lib only) |
| `textUI` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'event'`, `'custom'` |
| `events` | okokNotify and cd_drawtextui examples | Event definitions for the `'event'` provider |

Anything a provider does not offer falls back to ox_lib. [UI providers](./ui-providers.md) explains the providers, the `events` table and your own functions.

## Admins

```lua
Config.AdminAce = 'command'
Config.AdminGroups = { admin = true, superadmin = true }
```

These two options drive `IsAdmin()`. A player counts as admin when:

- the ace in `Config.AdminAce` is allowed for the player, or
- on ESX, the player's group is listed in `Config.AdminGroups` with `true`.

The default ace `command` works out of the box, because the default Qbox, QBCore and ESX `server.cfg` files grant `command` to `group.admin`. Set `Config.AdminAce` to `false` to rely on ESX groups only. Qbox, QBCore and standalone have no groups, so they use the ace only. The default QBCore `server.cfg` also grants `command` to `qbcore.god`.

## Accounts

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', qbcore = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', qbcore = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, qbcore = { item = 'markedbills', worth = true }, esx = 'black_money' },
}
```

Scripts always use the names on the left (`cash`, `bank`, `black`). Each entry says what that account is called in each framework:

- A **string** is a framework account, for example `'money'` on ESX.
- **`{ item = 'name' }`** means the money is an inventory item. `di_core` reads, adds and removes that item instead of a framework account. One item is worth 1. By default, black money on Qbox is the `black_money` item.
- **`{ item = 'name', worth = true }`** means the money is bags of an item that each hold their value in the metadata field `worth`. By default, black money on QBCore is QBCore's own marked bills (`markedbills`, the value in `info.worth`).

The keys inside each entry are framework names: `qbox`, `qbcore`, `esx` and, if you need it, `standalone`. A framework without a key gets the account name unchanged. Account names that are not in `Config.Accounts` are passed to the framework unchanged too.

You can add accounts. Every account listed here appears in `GetAccounts()` and in `player.money`.

```lua
Config.Accounts = {
    cash  = { qbox = 'cash', qbcore = 'cash', esx = 'money' },
    bank  = { qbox = 'bank', qbcore = 'bank', esx = 'bank' },
    black = { qbox = { item = 'black_money' }, qbcore = { item = 'markedbills', worth = true }, esx = 'black_money' },
    crypto = { qbox = 'crypto', qbcore = 'crypto' },
}
```

> [!NOTE]
> An item account needs an inventory. Without one, its balance is `0` and adding or removing fails. Item accounts of offline players are not available: an offline player's money only holds framework accounts.

### Black money on QBCore

With the default entry, black money on QBCore is marked bills, the way QBCore's own scripts pay it:

- The balance is the sum of `worth` over every bag of `markedbills` the player carries.
- A payout adds one new bag with the amount as its `worth`.
- A payment takes bags until the amount is covered and gives the change back as one new bag. It is all or nothing: when one step fails, the bags taken so far go back and the payment fails.
- A bag without a `worth` counts `0`.

If your server keeps black money as an account instead, add it to `QBCore.Config.Money.MoneyTypes` in `qb-core/config.lua` (for example `blackmoney = 0`) and map it:

```lua
black = { qbox = { item = 'black_money' }, qbcore = 'blackmoney', esx = 'black_money' },
```

QBCore allows the bank account to go below zero (down to `QBCore.Config.Money.MinusLimit`). `di_core` does not: `RemoveMoney` refuses any amount above the balance, as on Qbox and ESX.

## Selftest

```lua
Config.SelfTest = {
    item = 'water',
}
```

The item `/dicore_selftest` adds and removes once for the item round trip. It must exist in your inventory. When it does not and the item `water_bottle` exists (the name in QBCore's default items), the selftest uses `water_bottle`. See [Selftest](./selftest.md).

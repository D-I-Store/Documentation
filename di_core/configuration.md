---
order: 1
---

# Configuration

All settings of `di_core` live in `config.lua`. This page lists every option with its default and what it does. Restart `di_core` (and the D-I Store scripts after it) when you change the file.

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

Set it to `true` to print debug lines, for example which adapter `di_core` picked for each category (`using framework adapter "qbox"`). Leave it off on a live server.

## Locale

```lua
Config.Locale = 'en'
```

The language of every D-I Store script whose own `Config.Locale` is `'auto'`. German (`'de'`) and English (`'en'`) ship with every script. Any other language code works once a script has a file for it in its `locales/` folder. Texts missing from that file fall back to English.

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
| `Config.Inventory` | `'auto'`, `'ox_inventory'`, `'qs_inventory'`, `'framework'` (ESX default inventory) |
| `Config.Target` | `'auto'`, `'ox_target'`, `'qb_target'` |

How `'auto'` decides:

- **Framework:** `qbox` when `qbx_core` runs, `esx` when `es_extended` runs, otherwise `standalone`.
- **Inventory:** `ox_inventory` first, then `qs_inventory`, then the framework's own inventory (only ESX has one). On a standalone server, a missing inventory is not an error.
- **Target:** `ox_target` first, then `qb_target`. The target is optional on every framework.

> [!WARNING]
> A fixed value is used as it is, without checking that the resource runs. A name `di_core` does not know leaves that category inactive. For the framework, and for the inventory on Qbox or ESX, the console then prints `unknown <category> "<name>" in config.lua`.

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
| `notify` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'qbox'`, `'event'`, `'custom'` |
| `progress` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'custom'` |
| `progressStyle` | `'bar'` | `'bar'`, `'circle'` (ox_lib only) |
| `textUI` | `'ox_lib'` | `'ox_lib'`, `'esx'`, `'event'`, `'custom'` |
| `events` | okokNotify and cd_drawtextui examples | Event definitions for the `'event'` provider |

Anything a provider does not offer falls back to ox_lib. The providers, the `events` table and your own functions are explained on [UI providers](./ui-providers.md).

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

Scripts always use the names on the left (`cash`, `bank`, `black`). Each entry tells `di_core` what that account is called in each framework:

- A **string** is a framework account, for example `'money'` on ESX.
- **`{ item = 'name' }`** means the money is an inventory item. `di_core` then reads, adds and removes that item instead of a framework account. By default, black money on Qbox is the `black_money` item.

The keys inside each entry are framework names: `qbox`, `esx` and, if you need it, `standalone`. A framework without a key gets the account name unchanged. Account names that are not in `Config.Accounts` at all are passed to the framework unchanged too.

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
> An item account needs an inventory. Without one, its balance is `0` and adding or removing fails.

## Selftest

```lua
Config.SelfTest = {
    item = 'water',
}
```

The item that `/dicore_selftest` adds and removes once for the item round trip. It must exist in your inventory. See [Selftest](./selftest.md).

---
order: 2
icon: i-lucide-cpu
---

# di_core

`di_core` is the free bridge every D-I Store script needs. It detects your framework, inventory and target and gives scripts one API for all of them, so the same script runs on your server without edits. It is also the hub between scripts and inventories: it registers the items a script needs, wears tools, reaches vehicle trunks and finds item pictures.

## What di_core detects

On start, `di_core` picks one system per category from the running resources. You can fix the choice in [config.lua](./configuration.md#systems).

| Category | Supported | Resource |
|----------|-----------|----------|
| Framework | Qbox | `qbx_core` |
| | QBCore | `qb-core` |
| | ESX Legacy | `es_extended` |
| | Standalone (no framework) | none, used when no Qbox, QBCore or ESX runs |
| Inventory | di_inventory | `di_inventory` |
| | ox_inventory | `ox_inventory` |
| | qs-inventory | `qs-inventory` |
| | Framework inventory (ESX default inventory, qb-inventory on QBCore) | `es_extended`, `qb-inventory` |
| Target (optional) | ox_target | `ox_target` |
| | qb-target | `qb-target` |

The framework is checked in this order: `qbx_core`, `qb-core`, `es_extended`, then standalone. Qbox also answers to the name `qb-core`, so a Qbox server is always detected as Qbox.

When several inventories run, `di_inventory` wins (also while it is still starting), then `ox_inventory` over `qs-inventory`, and all of them win over the framework inventory (the ESX default inventory, or qb-inventory on QBCore). `ox_target` wins over `qb-target`.

`di_core` is checked against qbx_core 1.24.1, qb-core 1.3.0, es_extended 1.16.4, ox_inventory 2.48.1, qb-inventory 2.2.3, ox_target 1.18.1 and qb-target 5.5.0. It uses only functions the framework documentation does not mark as deprecated. qs-inventory is supported but not yet tested. di_inventory is supported from its first version.

## What you get

- **One setup for all scripts.** Configure framework, accounts, admin check and UI once in `di_core`. Every D-I Store script follows.
- **Your own UI.** Notifications, progress bars and prompts go through one place: ox_lib, ESX, Qbox, QBCore, a client event or your own functions. See [UI providers](./ui-providers.md).
- **An item hub.** Scripts register the items they need, wear tools, use vehicle trunks and show item pictures through `di_core`, on every inventory. See [API: Item hub](./api.md#item-hub).
- **Account mapping.** Scripts use the names `cash`, `bank` and `black`. `di_core` translates them for your framework, including money that is an inventory item.
- **Standalone support.** Without a framework, `di_core` works with FiveM natives and lets you connect your own money and job systems. See [Standalone](./standalone.md).
- **A language setting.** `Config.Locale` sets the language of every D-I Store script whose own locale is `'auto'`.
- **A selftest.** `/dicore_selftest` checks every function against your server. See [Selftest](./selftest.md).

## Changes in 0.5.0

- The ox_inventory adapter now counts an item name in another spelling as `0` (before: ox_inventory's own answer, a table), and `GetInventory` lists the slots in slot order.

## Editable files

D-I Store resources can be protected with Cfx asset escrow. These `di_core` files always stay editable:

- `config.lua`
- `import.lua`
- `custom/client.lua` and `custom/server.lua`
- every file under `bridge/`

## Pages

- [Configuration](./configuration.md): every option in `config.lua`.
- [UI providers](./ui-providers.md): notifications, progress bars and prompts, and how to plug in your own.
- [Standalone](./standalone.md): running without a framework and connecting your own money and jobs.
- [API](./api.md): the functions and events scripts use.
- [Selftest](./selftest.md): checking your installation in-game.

New to D-I Store? Start with [Getting started](../getting-started/README.md).

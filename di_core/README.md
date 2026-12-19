---
order: 2
icon: i-lucide-cpu
---

# di_core

`di_core` is the free bridge every D.I-Store script needs. It detects your framework, inventory and target and gives scripts one API for all of them, so the same script runs on your server without edits. It is also the hub between scripts and inventories: it registers the items a script needs, wears tools, reaches vehicle trunks and finds item pictures.

## What di_core detects

On start, `di_core` picks one system per category from the running resources. You can fix the choice in [config.lua](./configuration.md#systems).

| Category | Supported | Resource |
|----------|-----------|----------|
| Framework | Qbox | `qbx_core` |
| | ESX Legacy | `es_extended` |
| | Standalone (no framework) | none, used when no Qbox or ESX runs |
| Inventory | di_inventory | `di_inventory` |
| | ox_inventory | `ox_inventory` |
| | qs-inventory | `qs-inventory` |
| | ESX default inventory | `es_extended` |
| Target (optional) | ox_target | `ox_target` |

The framework is checked in this order: `qbx_core`, `es_extended`, then standalone.

When several inventories run, `di_inventory` wins (also while it is still starting), then `ox_inventory` over `qs-inventory`, and all of them win over the ESX default inventory.

`di_core` is checked against qbx_core 1.24.1, es_extended 1.16.4, ox_inventory 2.48.1 and ox_target 1.18.1. It uses only functions the framework documentation does not mark as deprecated. qs-inventory is supported but not yet tested. di_inventory is supported from its first version.

## What you get

- **One setup for all scripts.** Configure framework, accounts, admin check and UI once in `di_core`. Every D.I-Store script follows.
- **Your own UI.** Notifications, progress bars and prompts go through one place: ox_lib, ESX, Qbox, a client event or your own functions. See [UI providers](./ui-providers.md).
- **An item hub.** Scripts register the items they need, wear tools, use vehicle trunks and show item pictures through `di_core`, on every inventory. See [API: Item hub](./api.md#item-hub).
- **Account mapping.** Scripts use the names `cash`, `bank` and `black`. `di_core` translates them for your framework, including money that is an inventory item.
- **Standalone support.** Without a framework, `di_core` works with FiveM natives and lets you connect your own money and job systems. See [Standalone](./standalone.md).
- **A language setting.** `Config.Locale` sets the language of every D.I-Store script whose own locale is `'auto'`.
- **A selftest.** `/dicore_selftest` checks every function against your server. See [Selftest](./selftest.md).
- **Built-in tests for every script.** `/ditest` runs the checks every D.I-Store script brings, on the server and in your game. See [Built-in tests](./ditest.md).

## Changes in 0.7.0

- A new UI provider: [Progress & Prompt](../interact/README.md) (`di_interact`). `Config.UI.notify`, `Config.UI.progress` and `Config.UI.textUI` are `'auto'` by default now: di_interact while it runs, ox_lib otherwise. Without di_interact nothing changes.
- `ShowProgress(info)` and `HideProgress()` on the client: a progress bar that only shows, for scripts that keep the time themselves.

## Changes in 0.6.0

- QBCore is no longer supported. The `qbcore` framework adapter, the `qbcore` UI provider and the adapters for qb-inventory and qb-target are gone. `di_core` runs on Qbox, ESX and standalone.
- `Config.Vehicles` and `Config.Items.slots.fallback` are gone, and the selftest no longer falls back to `water_bottle`.

## Changes in 0.5.0

- The ox_inventory adapter now counts an item name in another spelling as `0` (before: ox_inventory's own answer, a table), and `GetInventory` lists the slots in slot order.

## Editable files

D.I-Store resources can be protected with Cfx asset escrow. These `di_core` files always stay editable:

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
- [Built-in tests](./ditest.md): `/ditest`, the checks of every D.I-Store script, and how to write your own.

New to D.I-Store? Start with [Getting started](../getting-started/README.md).

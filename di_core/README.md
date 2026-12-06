---
order: 2
icon: i-lucide-cpu
---

# di_core

`di_core` is the free bridge that every D-I Store script needs. It detects your framework, inventory and target, and gives every script one API for all of them, so the same script runs on your server without edits.

## What di_core detects

On start, `di_core` looks at the running resources and picks one system per category. You can also fix the choice in [config.lua](./configuration.md#systems).

| Category | Supported | Resource |
|----------|-----------|----------|
| Framework | Qbox | `qbx_core` |
| | ESX Legacy | `es_extended` |
| | Standalone (no framework) | none, used when neither Qbox nor ESX runs |
| Inventory | ox_inventory | `ox_inventory` |
| | qs-inventory | `qs-inventory` |
| | Framework inventory (ESX default inventory) | `es_extended` |
| Target (optional) | ox_target | `ox_target` |
| | qb-target | `qb-target` |

When more than one inventory runs, `ox_inventory` wins over `qs-inventory`, and both win over the ESX default inventory. When `ox_target` runs, `di_core` uses it, even if `qb-target` is also started.

`di_core` is checked against qbx_core 1.24.1, es_extended 1.16.4, ox_inventory 2.48.1 and ox_target 1.18.1, and uses only functions the framework documentation does not mark as deprecated. qs-inventory is supported but not yet tested.

## What you get

- **One setup for all scripts.** You configure your framework, accounts, admin check and UI once in `di_core`, and every D-I Store script follows.
- **Your own UI.** Notifications, progress bars and prompts go through one place. Use ox_lib, ESX, Qbox, a client event or your own functions. See [UI providers](./ui-providers.md).
- **Account mapping.** Scripts use the names `cash`, `bank` and `black`. `di_core` translates them for your framework, including money that is an inventory item.
- **Standalone support.** Without a framework, `di_core` works with FiveM natives and lets you connect your own money and job systems. See [Standalone](./standalone.md).
- **A language setting.** `Config.Locale` sets the language of every D-I Store script whose own locale is `'auto'`.
- **A selftest.** `/dicore_selftest` checks every function against your server. See [Selftest](./selftest.md).

## Editable files

D-I Store resources can be protected with Cfx asset escrow. These files of `di_core` always stay editable:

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

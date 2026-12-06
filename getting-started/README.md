---
order: 1
icon: i-lucide-rocket
---

# Getting started

This page takes you from an empty resources folder to a running D-I Store script. Every D-I Store script needs `di_core`, the free bridge that connects it to your framework, inventory and target.

## Requirements

| What | Required | Supported |
|------|----------|-----------|
| FiveM server | yes | |
| [ox_lib](https://github.com/overextended/ox_lib) | yes | |
| Framework | no | Qbox (`qbx_core`), ESX Legacy (`es_extended`), or none (standalone) |
| Inventory | on Qbox: yes | `ox_inventory`, `qs-inventory`, the ESX default inventory |
| Target | no | `ox_target`, `qb-target` |

- **Framework:** without Qbox or ESX, `di_core` runs standalone with FiveM natives only. See [Standalone](../di_core/standalone.md).
- **Inventory:** Qbox has no built-in inventory, so a Qbox server needs `ox_inventory` or `qs-inventory`. ESX servers can use the ESX default inventory. Standalone servers can run without any inventory.
- **Target:** optional. Without a target resource, scripts fall back to their non-target mode.
- **oxmysql:** `di_core` does not depend on it. It only calls it on ESX, to read offline players from the `users` table, and ESX requires oxmysql anyway.

> [!NOTE]
> The `qs-inventory` adapter follows the public qs-inventory documentation and has not been tested on a live server yet.

## Install di_core

1. Download `di_core` and put it into your `resources` folder.
2. Keep the folder name exactly `di_core`. Scripts find the bridge by that name, and a script stops with an error when no resource named `di_core` exists.
3. Optional: open `di_core/config.lua` and adjust it. The defaults work on most servers. See [Configuration](../di_core/configuration.md).

## Install a D-I Store script

1. Put the script folder (for example `di_airdrop`) into your `resources` folder.
2. Configure it as described on the script's own documentation page.
3. Add it to `server.cfg` after `di_core`, as shown below.

## Start order in server.cfg

`di_core` detects which resources are running when it starts. Start it after everything it talks to, and before every D-I Store script:

1. The framework and its dependencies (for example `oxmysql`)
2. `ox_lib`
3. The inventory and the target
4. `di_core`
5. Your D-I Store scripts

Qbox example:

```bash
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure ox_inventory
ensure ox_target

ensure di_core
ensure di_airdrop
```

ESX example:

```bash
ensure oxmysql
ensure ox_lib
ensure es_extended
ensure ox_inventory
ensure ox_target

ensure di_core
ensure di_airdrop
```

Standalone example (no framework):

```bash
ensure ox_lib
ensure ox_inventory
ensure ox_target

ensure di_core
ensure di_airdrop
```

> [!IMPORTANT]
> Use the start order your framework itself requires for its own dependencies. The only rule `di_core` adds is: framework, `ox_lib`, inventory and target first, then `di_core`, then the D-I Store scripts.

## First start

Start the server and watch the console. When `di_core` is ready, it prints the version and what it detected:

```bash
[di_core] v0.4.0 ready | framework: qbox | inventory: ox_inventory
```

The version number matches the version you downloaded. Other lines you may see:

| Console line | Meaning |
|--------------|---------|
| `running standalone: no framework found (Qbox / ESX). See custom/server.lua for money and jobs.` | No framework runs, `di_core` works standalone. |
| `no inventory resource found; scripts fall back to their non-inventory mode` | Standalone server without an inventory resource. Item functions return nothing. |
| `no supported inventory found (supported: ...). Start it before di_core in server.cfg.` | On Qbox, no inventory resource runs. Check that `ox_inventory` or `qs-inventory` starts before `di_core`. |
| `unknown framework "..." in config.lua` | `Config.Framework` (or `Config.Inventory`, `Config.Target`) holds a name `di_core` does not know. |

On the client (F8 console), a server without a target resource shows `no target resource found; scripts fall back to their non-target mode`. That is expected when you run no target.

## Run the selftest

Join the server with an admin account and run:

```bash
/dicore_selftest
```

The test checks every `di_core` function against your running framework, inventory and target, and prints `PASS` or `FAIL` per check to the server console. You also get an in-game notification that shows how many checks passed. See [Selftest](../di_core/selftest.md) for what it checks and what it changes on your character.

## Next steps

- [di_core](../di_core/README.md): what the bridge does, its configuration, UI providers and API.
- [Airdrops](../airdrops/README.md): set up your first D-I Store script.
- [Compass & Ping](../compass/README.md): a compass HUD and pings for your players.
- [Banking](../banking/README.md): the FLEECA bank in place of your framework's bank.
- [Gas Station](../gas-station/README.md): a pump screen on top of your fuel system.
- [Item Shop](../item-shop/README.md): a shop window for the shops you already have.

---
order: 1
icon: i-lucide-rocket
---

# Getting started

From an empty resources folder to a running D-I Store script. Every script needs `di_core`, the free bridge to your framework, inventory and target.

## Requirements

| What | Required | Supported |
|------|----------|-----------|
| FiveM server | yes | |
| [ox_lib](https://github.com/overextended/ox_lib) | yes | The QBCore server recipe does not ship it: add it on QBCore. |
| Framework | no | Qbox (`qbx_core`), QBCore (`qb-core`), ESX Legacy (`es_extended`), or none (standalone) |
| Inventory | on Qbox: yes | `ox_inventory`, `qs-inventory`, `qb-inventory` (QBCore), the ESX default inventory |
| Target | no | `ox_target`, `qb-target` |

- **Framework:** without Qbox, QBCore or ESX, `di_core` runs standalone with FiveM natives only. See [Standalone](../di_core/standalone.md).
- **Inventory:** Qbox has no built-in inventory, so it needs `ox_inventory` or `qs-inventory`. QBCore uses `qb-inventory`, its default inventory, unless `ox_inventory` or `qs-inventory` runs. ESX can use its default inventory. Standalone runs without an inventory.
- **Target:** without one, scripts fall back to their non-target mode.
- **oxmysql:** not a dependency. `di_core` calls it only on ESX, to read offline players from the `users` table, and ESX requires oxmysql anyway.

> [!NOTE]
> The `qs-inventory` adapter follows the public qs-inventory documentation and has not been tested on a live server yet.

## Install di_core

1. Download `di_core` and put it into your `resources` folder.
2. Keep the folder name exactly `di_core`. Scripts find the bridge by that name and stop with an error when no resource named `di_core` exists.
3. Optional: adjust `di_core/config.lua`. The defaults work on most servers. See [Configuration](../di_core/configuration.md).

## Install a D-I Store script

1. Put the script folder (for example `di_airdrop`) into your `resources` folder.
2. Configure it as described on the script's documentation page.
3. Add it to `server.cfg` after `di_core`, as shown below.

## Start order in server.cfg

`di_core` detects the running resources when it starts. Start it after everything it talks to and before every D-I Store script:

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

QBCore example:

```bash
ensure oxmysql
ensure ox_lib
ensure qb-core
ensure qb-inventory
ensure qb-target

ensure di_core
ensure di_airdrop
```

The QBCore server recipe starts its resources with `ensure [qb]` and `ensure [standalone]`. Add `ensure ox_lib` before them and start `di_core` and your D-I Store scripts after them.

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
> Keep the start order your framework requires for its own dependencies. `di_core` adds one rule: framework, `ox_lib`, inventory and target first, then `di_core`, then the D-I Store scripts. `di_inventory` is the one exception: it needs `di_core`, so it starts right after it (see [Inventory](../inventory/README.md)).

## First start

Start the server and watch the console. When `di_core` is ready, it prints its version and what it detected:

```bash
[di_core] v0.4.0 ready | framework: qbox | inventory: ox_inventory
```

On QBCore with its default inventory the line reads `framework: qbcore | inventory: framework`: `framework` is the adapter that uses `qb-inventory`.

The version number matches the version you downloaded. Other lines you may see:

| Console line | Meaning |
|--------------|---------|
| `running standalone: no framework found (Qbox / QBCore / ESX). See custom/server.lua for money and jobs.` | No framework runs, `di_core` works standalone. |
| `no inventory resource found; scripts fall back to their non-inventory mode` | Standalone server without an inventory resource. Item functions return nothing. |
| `no supported inventory found (supported: ...). Start it before di_core in server.cfg.` | On Qbox, no inventory resource runs and `di_inventory` is not installed. Check that `ox_inventory` or `qs-inventory` starts before `di_core`. |
| `di_inventory is not started yet; it starts after di_core and becomes the inventory adapter then.` | `di_inventory` is installed and starts after `di_core`, as it must. Nothing to do. The ready line shows `inventory: none` until it starts. |
| `di_inventory started: the inventory adapter switches from none to di_inventory.` | `di_inventory` has started, and `di_core` uses it from now on. If you see the line before it, but not this one, check that `ensure di_inventory` is in your `server.cfg`. |
| `unknown framework "..." in config.lua` | `Config.Framework` holds a name `di_core` does not know. On Qbox, QBCore and ESX, an unknown `Config.Inventory` prints the same line with `inventory`. |

Without a target resource, the client console (F8) shows `no target resource found; scripts fall back to their non-target mode`. That is expected when you run no target.

## Run the selftest

Join the server with an admin account and run:

```bash
/dicore_selftest
```

The test checks every `di_core` function against your framework, inventory and target. It prints `PASS` or `FAIL` per check to the server console and shows an in-game notification with the number of passed checks. See [Selftest](../di_core/selftest.md) for what it checks and what it changes on your character.

## Next steps

- [di_core](../di_core/README.md): what the bridge does, its configuration, UI providers and API.
- [Airdrops](../airdrops/README.md): set up your first D-I Store script.
- [Compass & Ping](../compass/README.md): a compass HUD and pings for your players.
- [Banking](../banking/README.md): the FLEECA bank in place of your framework's bank.
- [Gas Station](../gas-station/README.md): a pump screen on top of your fuel system.
- [Item Shop](../item-shop/README.md): a shop window for the shops you already have.
- [ID Card](../id-card/README.md): an ID card your players show each other.
- [Lifeinvader](../lifeinvader/README.md): paid ads every player sees.
- [Garage](../garage/README.md): a garage screen for the garages you already have.
- [Character Creator](../char-creator/README.md): the screen your players build their character on.
- [Farming](../farming/README.md): farming routes with gathering, processing and selling.
- [Drug Plants](../drug-plants/README.md): plants your players grow anywhere on the map, with packing and buyers.
- [Meth Cooking](../meth-cooking/README.md): a lab in a camper and a cook your players steer, with packing and buyers.
- [Radial Menu](../radial-menu/README.md): the actions of your server on one key.
- [Phone](../phone/README.md): a phone with calls, messages, a bank, dispatch, a radio, a camera and social apps.
- [Police Tablet](../police-tablet/README.md): a tablet for police, FIB, army, medics, mechanics and the DMV.
- [Crafting](../crafting/README.md): crafting benches with recipes, batches and timers.
- [Prop Placer](../prop-placer/README.md): place props live and export them as a ymap.
- [Vehicle Shop](../vehicle-shop/README.md): vehicle dealers with a live preview for the vehicles you already have.

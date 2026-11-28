---
order: 10
icon: i-lucide-package-open
---

# Airdrops

Airdrops (`di_airdrop`) drops supply crates from the sky. A crate falls on a parachute, lands, and the first player to finish looting it gets the rewards. You spawn drops with an admin command, on a timer, or with items your players use to call a crate to their position.

![A supply drop on approach](./images/airdrop-cover.webp)

## Features

- Any number of crate types, each with its own models, fall height and time, lifetime, loot time, animation, access rules and rewards.
- Optional several boxes per drop (`multipleLootboxes`), each looted on its own.
- Money and item rewards with a chance and an amount range. Item names can differ per framework. What does not fit into the inventory stays in the box.
- Call items: turn any item into a drop caller, with cooldowns, job requirements and placement rules.
- Admin commands and automatic drops at random locations.
- Access rules: allowed jobs (with minimum grade and duty), blacklisted jobs, gangs and a required item.
- Looting by key or by target (ox_target or qb-target).
- Map blip with an area circle, red smoke on the landed crate and a server-wide announcement with the street name.
- The server times every loot and checks every second that the looter is still alive, on foot and at the box.
- Players who join late see a falling crate where it is now, and landed crates at once.
- English and German texts included, and you can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox or ESX.
- [ox_lib](https://github.com/overextended/ox_lib).
- For target interaction only: ox_target or qb-target.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_airdrop`: the exports and events use that name.
2. Start it after `ox_lib` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_airdrop
```

3. Restart your server.

Notifications, the progress bar and the prompt follow the settings in di_core (`Config.UI`), the same as every other D-I Store script. The language follows di_core's `Config.Locale` unless you set one for the airdrop (see [Customization](./customization.md#languages)).

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`.

## Quick start

Join your server as an admin and run:

```bash
/airdrop
```

A crate of the type `default` starts to fall at your position. After 30 seconds it lands, red smoke rises from it and a blip marks it on the map. Walk up to it and press `E` to loot it.

To try the second crate type that ships with the script, with a delay of 10 seconds before the fall:

```bash
/airdrop military 10
```

To remove every crate again:

```bash
/clearairdrops
```

> [!TIP]
> The commands work for players with the ace `command.airdrop` and for di_core admins. See [Commands](./commands.md) for permissions and for spawning from the server console.

## Pages

- [Configuration](./configuration.md): general options, crate defaults and every crate option.
- [Rewards](./rewards.md): loot tables, money and items, chances and several boxes per drop.
- [Call items](./call-items.md): items that call a crate to the player.
- [Access and interaction](./access-and-interaction.md): who may loot, key or target, animation and loot time.
- [Commands](./commands.md): admin commands and automatic drops.
- [Customization](./customization.md): languages, the open hook files, exports and events.

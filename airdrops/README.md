---
order: 10
icon: i-lucide-package-open
---

# Airdrops

Airdrops (`di_airdrop`) brings supply crates by helicopter: it flies in, drops them, and they come down on parachutes. The first player to finish looting one gets its rewards. Spawn drops with an admin command, at random times at spots you list, or with items your players use to call a crate.

![A supply drop on approach](./images/airdrop-cover.webp)

## Features

- Any number of crate types, each with its own models, fall height and time, lifetime, loot time, animation, access rules and rewards.
- Optionally several boxes per drop (`multipleLootboxes`), each looted on its own.
- Money and item rewards with a chance and an amount range. Item names can differ per framework. What does not fit into the inventory stays in the box.
- Call items: any item can call a drop, with cooldowns, job requirements and placement rules.
- A helicopter flies in and drops the crate, the same for every player, with its model, pilot, speed and approach in the config.
- Admin commands and automatic drops at random times within an interval, optionally only in a time window of the day, at the spots you list. The timer is kept over server restarts.
- Access rules: allowed jobs (with minimum grade and duty), blacklisted jobs, gangs and a required item.
- Looting by key or by target (ox_target).
- Map blip with an area circle, red smoke on the landed crate and a server-wide announcement with the street name.
- The server times every loot and checks every second that the looter is alive, on foot and at the box.
- Players who join late see the helicopter and a falling crate where they are now, and landed crates at once.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- For target interaction only: ox_target.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_airdrop`: the exports and events use it.
2. Start it after `ox_lib` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_airdrop
```

3. Restart your server.

Notifications, the progress bar and the prompt follow di_core's `Config.UI`, like every D.I-Store script. The language follows di_core's `Config.Locale`, unless you set one for the airdrop (see [Customization](./customization.md#languages)).

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`.

## Quick start

Join your server as an admin and run:

```bash
/airdrop
```

A helicopter flies in with a crate of the type `default`, and a blip marks your position on the map. After 40 seconds it is above you and drops the crate. After 30 more seconds the crate lands and red smoke rises from it. Walk up and press `E` to loot it.

The second crate type that ships with the script, with 10 seconds of delay before the helicopter takes off:

```bash
/airdrop military 10
```

Remove every crate again:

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

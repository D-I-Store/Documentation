---
order: 11
icon: i-lucide-compass
---

# Compass & Ping

Compass & Ping (`di_compass`) puts a compass at the top of the screen and gives your players a ping key. A ping marks the spot they look at in the world, on the map and on the compass, for them and their team.

## Features

- A compass strip at the top centre. The game draws it every frame, so it turns with the camera without delay: on foot, in a vehicle and in first person. It keeps its size at any resolution.
- One key to ping (default: the mouse wheel button, players can rebind it). On another player on foot it is an enemy ping, anywhere else a location ping. The same key on your own ping takes it down, even through a wall.
- In the world, a ping is a diamond over the spot. It shows through walls, at one size at any distance, with the distance under it and, for teammates, the pinger's name. It pops in with a pulse, fades out at the end and lights the spot softly.
- Every ping shows on the compass at its direction with its distance, and as a flashing blip on the minimap and the pause map.
- You decide who sees a player's pings: the same job, the same gang, everyone nearby, everyone, or your own party script.
- The server checks every ping: the player must be alive and close enough. A cooldown, a limit of pings per few seconds, a limit of live pings per player and a request budget stop spam.
- Players hide their own compass with `/compass`.
- English and German included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_compass`: the exports and events use it.
2. Start it after `ox_lib` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_compass
```

3. Restart your server.

Notifications follow di_core's `Config.UI`, like every D-I Store script. The language follows di_core's `Config.Locale` unless you set one for the compass (see [Customization](./customization.md#languages)).

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua`, `client/open.lua`, `client/textures.lua` and `client/atlas.lua`.

## Quick start

Join your server and load a character. The compass appears at the top of the screen.

1. Look at the ground a few metres away and press the mouse wheel button. A blue diamond marks the spot, with its distance under it, a blip on the map and a marker on the compass.
2. Put the crosshair on the diamond and press the button again. The ping is gone.
3. Ask a second player with the same job to ping. You see their ping with their name under it.

> [!TIP]
> Players change the key in **Settings > Key Bindings > FiveM**. The key in `config.lua` is only the default for players who have not chosen their own.

## Pages

- [Configuration](./configuration.md): the compass, the ping rules, the ping kinds and the look.
- [Who sees a ping](./sharing.md): jobs, gangs, radius, routing buckets and party scripts.
- [Customization](./customization.md): languages, the open hook files, exports and events.

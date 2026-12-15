---
order: 36
icon: i-lucide-gauge
---

# HUD

HUD (`di_hud`) is the whole on-screen display of your server in the Cloud Roleplay look. It shows what a player needs while playing, reads it from your framework, your voice system and your fuel resource, and keeps the game's own HUD parts out of the way.

## Features

- **Top right:** the time and date, the player's server ID, the players online and your server logo.
- **Voice and radio:** a microphone that lights up while the player talks, with a dot in the colour of the voice range, and a radio that lights up in a channel, with a dot that turns green while the player talks on the radio. Read from pma-voice.
- **Weapon:** the name of the weapon in the hands, the rounds in the magazine and the rounds left. Melee weapons show the name only.
- **Minimap:** the game's minimap is moved into the frame at the bottom left. It shows always, only in a vehicle (like a navigation system) or only with a phone or GPS in the inventory.
- **Health and armour:** two bars under the map. Low health blinks.
- **Hunger and thirst:** two hexagons that empty from the top. Below 20 percent they blink. Read from Qbox and esx_status.
- **Cash:** the cash of the player, with "+ 250" or "- 250" for a few seconds when it changes.
- **Location:** the street, the area and a compass letter (N, NE, E ...) of where the player looks.
- **Speedometer:** the speed with leading zeros, a ring that fills up to the top speed of the vehicle, a fuel ring, the odometer and icons for the engine (yellow when damaged, red when it is about to die, dim when it is off), open doors and low fuel.
- **Odometer:** every vehicle counts the distance it drives, kept per number plate on the server. The next driver of the same car sees it, without a database.
- **Scoreboard:** two teams with their scores and a timer at the top centre, for gang wars, paintball and other rounds. Other resources show it with one export.
- The game's own area name, street name, vehicle name, cash and weapon icon are hidden.
- `/hud` hides the whole HUD for screenshots and videos. The pause menu and loading screens hide it by themselves.
- Every size follows the height of the game window and the game's safe zone, so it fits any resolution.
- English and German included.

## Requirements

- [di_core](../di_core/README.md)
- Qbox, ESX or standalone
- Optional: pma-voice for voice and radio, ox_fuel, LegacyFuel or any fuel resource with the state bag `fuel` or a `GetFuel` export, esx_status on ESX

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_hud`.
2. Start it after di_core in your `server.cfg`:

```bash
ensure di_core
ensure di_hud
```

3. Stop any other HUD resource (qbx_hud, esx_hud and the like). Two HUDs draw over each other and both move the minimap.
4. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `shared/weapons.lua` and `client/open.lua`.

> [!TIP]
> [Compass & Ping](../compass/README.md) puts its compass strip at the top centre, where the scoreboard of the HUD shows during a round. Both work together; the scoreboard only shows while a resource asks for it.

## Quick start

1. Join your server. The HUD shows once your character is loaded.
2. Get into a vehicle: the speedometer shows at the bottom right, the odometer starts counting.
3. Type `/hud` to hide it and again to show it.

## Pages

- [Configuration](./configuration.md): every part of the HUD, the map modes, the speedometer and the colours.
- [Customization](./customization.md): your own voice, fuel and hunger systems, weapon names, the scoreboard and the other exports.

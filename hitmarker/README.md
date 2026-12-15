---
order: 40
icon: i-lucide-crosshair
---

# Hitmarker

Hitmarker (`di_hitmarker`) shows every hit a player lands: a damage number pops up over the victim, rises and fades, in a colour for health, armour or a headshot, and a short sound plays. Breaking the victim's armour has its own crack sound. Every player sets it up the way they like in a menu (`/hitmarker`): numbers and sounds on or off, the sound effects, the font and the colours. The settings are saved on the player's PC.

## Features

- **Damage numbers:** whole numbers in 3D over the victim's head. Each pops up larger, shrinks to its size, drifts a little to a random side, rises and fades. Up to 12 at once; a new one replaces the oldest.
- **Colours:** one for a hit on health, one for a hit on a victim that still wears armour, one for a headshot.
- **Sounds:** a hit sound, an own headshot sound and an armour crack sound for the hit that breaks the armour. Three sound effects ship with the script; add your own.
- **Right numbers on every victim:** a ped another client owns (every other player, many NPCs) only shows the shooter its synced health, where several hits arrive as one and a kill as the whole health bar. The server reads what each hit really dealt and tells the shooter, so the number is right. A hit your anticheat cancelled is never confirmed.
- **Settings menu:** in the Native UI look. Switches, the sound effects with a preview, the font and the colours from a palette you set, a test that shows all three kinds of hits, and a reset.
- **Targets:** other players, and other peds (NPCs and animals) when you want.
- **For other scripts:** switch the hitmarker off for a player (a minigame, a cutscene), read and change the settings, show numbers of your own.
- Standalone, Qbox or ESX through di_core. No database. English and German included.

## Requirements

- [di_core](../di_core/README.md) and ox_lib
- Qbox, ESX or standalone
- OneSync for the server confirmation of hits on peds other clients own

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_hitmarker`.
2. Start it after ox_lib and di_core in your `server.cfg`. If you run an anticheat that cancels hits, start di_hitmarker after it:

```bash
ensure ox_lib
ensure di_core
ensure di_hitmarker
```

3. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `client/open.lua` and `server/open.lua`.

## Quick start

1. Shoot an NPC or a friend: a number rises over them and the hit sound plays.
2. Type `/hitmarker` to open the menu. Arrow keys up and down pick a row, left and right change its value, Enter switches or picks it, Esc or Backspace close the menu. The mouse works too.
3. Pick **Show a test** to see a hit on health, one that breaks the armour and a headshot in front of you, with your current font, colours and sounds.

## How a hit is counted

The client listens to the game's damage event. A hit counts when the player's own ped dealt it to another ped that was alive until this hit, and the config lets that kind of target count (players, other peds). A ram with a car, a hit on the player's own ped, a car or a body does not count.

- **A ped the player's own client owns** (most NPCs near them): the number shows at once, with the damage the game read.
- **A ped another client owns** (every other player, NPCs near other players): the sound plays at once, the number waits for the server. The server reads the damage from the shooter's hit and sends it to the shooter. Without an answer within `Config.Confirm.timeout`, the number shows what the shooter's game saw.
- **Armour crack:** the client remembers the armour each hit left. The hit that takes it to zero plays the crack sound.

## Pages

- [Configuration](./configuration.md): targets, the numbers, the server confirmation, sounds, fonts, colours and the settings of a new player.
- [Customization](./customization.md): the open hooks, the exports, the menu and your own sounds.

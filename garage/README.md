---
order: 17
icon: i-lucide-warehouse
---

# Garage

Garage (`di_garage`) gives your garages a garage screen: a switch for **Park in** and **Park out**, one card per vehicle and a button. Your garages keep their places, blips, job and gang rules and impounds, and your vehicles stay in your framework's table. Only the screen changes.

## Features

- The garage screen: a column of panels on the left, the game stays visible next to it. A switch with a sliding marker, a scrolling list with one card per vehicle, and on the open card the fuel in litres of the tank, the vehicle ID, the plate, a note and the button.
- Keeps your garages: reads the garages of qbx_garages (Qbox), qb-garages (QBCore) or esx_garage (ESX) on its own, with their places, blips, parking spots and access rules. Without either, it uses its own `garages.lua`.
- Works on your vehicle table: `player_vehicles` on Qbox and QBCore, `owned_vehicles` on ESX. Without a framework it keeps its own table.
- Public garages, job and gang garages, shared fleets, impounds with a fee, and garages for boats and aircraft.
- Park in stores the fuel, the engine and body health, the damage and the mods in your framework's format. Park out brings the vehicle out on a free parking spot the way your framework does it, puts everything back and hands out the keys.
- Blips, an attendant or a marker, a key prompt or ox_target / qb-target. In a vehicle the garage opens from the driver's seat.
- Hooks for your key script, your fuel script, the impound fee, a mileage script and your own rules. An export gives other scripts the vehicles of a player with where they are, for example for a phone app.
- The server checks every action: the access to the garage, the distance, the owner, that the vehicle really is inside (or really stands at the garage), one copy of a vehicle in the world, and the impound fee before the vehicle comes out.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql).

## Installation

1. Turn off the menu of your old garage script, as described in [Your garages](./your-garages.md). Its garages and your vehicles stay where they are.
2. Put the resource into your `resources` folder. Keep the folder name `di_garage`.
3. Start it after `oxmysql`, `ox_lib`, `di_core` and your framework in your `server.cfg`:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure qbx_garages   # Qbox only: it keeps running
ensure di_garage
```

On QBCore, qb-garages must not start, but its folder stays: see [qb-garages (QBCore)](./your-garages.md#qb-garages-qbcore).

4. Restart your server. The console shows where the garages come from:

```bash
[di_garage] 31 garages from qbx_garages
```

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `garages.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The garage screen (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Drive to a garage and stop at it. Press `E` in the driver's seat.
2. The screen opens on **Park in** and lists the vehicle. Open its card and press **Park in**: you get out and the vehicle is stored.
3. Press `E` at the garage again (or use your target on the attendant), switch to **Park out** and open a card.
4. Press **Park out**. The vehicle stands on a free parking spot, with its fuel and damage as you left it, and you hold the keys.

## Pages

- [Your garages](./your-garages.md): where the garages and the vehicles come from and what to turn off.
- [Configuration](./configuration.md): the screen, parking, the impound, fuel, interaction, blips and the own garage list.
- [Customization](./customization.md): languages, hooks, exports and the garage screen.

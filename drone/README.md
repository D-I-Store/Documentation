---
order: 42
icon: i-lucide-drone
---

# Drone

Drone (`di_drone`) gives your players a small recon drone. A player uses the drone item (or a command), the drone lifts off above their head and they fly it with the mouse and the keys while their character stands still, holding a tablet. Everyone sees the drone in the sky and can shoot it down. The flight ends when the battery is flat, the pilot lands, dies or gets into a vehicle, or the drone is shot down.

## Features

- **Smooth flight:** the mouse looks around, W/S fly forward and back along the view, A/D sideways, Space climbs, Ctrl sinks, Shift flies faster. The drone eases into its speed, brakes to a stop without keys, dips its nose and wings into the move and bobs gently while it hovers.
- **Two cameras:** a chase view behind the drone that eases after it and stays in front of walls, and a gimbal view under the drone (V switches). The mouse wheel zooms.
- **Night and thermal vision:** H switches the camera from the plain view to night vision, where the dark turns bright and green, and to thermal vision, where people, animals and running engines glow white. Each mode can be left out.
- **Walls and ground:** the drone stops short of walls, vehicles, people and objects and slides along them. It never sinks into the ground and cannot fly through buildings.
- **Range and battery:** it cannot leave a sphere around the take-off point (120 m by default), and one battery lasts 2:30 minutes by default. The readout warns of a weak signal and a low battery.
- **Seen by everyone:** the drone is a networked prop. Every player sees it fly and can shoot it down (5 hits by default). A shot-down drone falls out of the sky.
- **A pilot at risk:** the pilot stays where they launched, frozen and open to attack, with a tablet in their hands so others see who is flying.
- **Item or command:** take off with an item that di_core registers in your inventory, or with a command. The item can be kept (a reusable drone), lost when the drone is shot down, or used up by every flight.
- **Access:** open to everybody, or only to certain jobs (with a lowest grade), gangs, an ace or the admins.
- **Readout:** battery, altitude, range, hull, the vision mode and the controls on the pilot's screen, in the game's own text.
- **Safe by design:** the server allows every take-off, checks the drone the pilot's game reports, ends flights of pilots who died, got into a vehicle or handed the drone away, and clears every drone a pilot leaves behind.
- Qbox, ESX and standalone. English and German included.

## Requirements

- [di_core](../di_core/README.md) and ox_lib
- Qbox, ESX or standalone
- OneSync
- Game build 2699 or newer for the default drone model (`sv_enforceGameBuild 2699` or higher). On an older build pick another model in `Config.Model`.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_drone`.
2. Start it after ox_lib and di_core in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_drone
```

3. Restart your server. di_core adds the `drone` item to di_inventory and to the ESX items table by itself. For ox_inventory, qs-inventory and others it prints a ready entry in the server console: paste it into your item list and restart.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `client/open.lua` and `server/open.lua`.

## Quick start

1. Give yourself the item, e.g. with ox_inventory: `/giveitem me drone 1`.
2. Use the drone from your inventory. The drone lifts off above your head and the view moves behind it.
3. Fly around with the mouse and WASD, climb with Space, sink with Ctrl, switch the camera with V and the vision with H.
4. Press Backspace (or Escape) to land. The camera goes back to your character.

## Controls

| Key | What it does |
| --- | --- |
| Mouse | Looks around |
| W / S | Fly forward / back along the view |
| A / D | Fly left / right |
| Space / Ctrl | Climb / sink |
| Shift | Fly faster |
| Mouse wheel | Zoom in and out |
| V | Chase view or gimbal view |
| H | Normal, night or thermal vision |
| Backspace / Escape | Land |
| N | Push to talk keeps working |

Every other game key rests while the drone flies. The keys can be changed in `Config.Controls` (see [Configuration](./configuration.md#controls)).

## How a flight ends

| What happens | Result |
| --- | --- |
| The pilot lands | The drone disappears, the camera goes back to the pilot. |
| The battery is flat | The drone lands by itself and the pilot is told. |
| The drone is shot down | It falls out of the sky and is cleared after a few seconds. With `Config.Item.lostWhenShotDown` the item is gone too. |
| The pilot dies or is downed | The drone lands at once. |
| The pilot gets into a vehicle or no longer has the drone item | The server recalls the drone. |
| The pilot leaves the server or logs out | The drone is cleared at once. |

## Pages

- [Configuration](./configuration.md): the item, who may fly, the battery, range and hits, the flight, the camera, the tablet, the readout and the controls.
- [Customization](./customization.md): the open hooks and the exports.

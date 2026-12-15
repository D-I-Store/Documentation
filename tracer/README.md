---
order: 41
icon: i-lucide-zap
---

# Tracer

Tracer (`di_tracer`) draws bullet tracers: every round a player fires leaves a thin line from the muzzle of the gun to where the round hit, in a colour the player picks, and the line fades out within half a second. Only the shooter sees their own tracers; nothing is sent to other players. Each player switches the tracers on or off and picks the colour in a small menu.

## Features

- **A line for every round:** from the muzzle to the impact. When the game reports no impact (a round into the sky), the line ends where the aim met the first wall, car, person or tree, or far out along the aim.
- **Only the shooter sees them:** everything is drawn on the player's own screen. Other players see nothing of it.
- **Fading out:** each line fades from full to nothing in a set time.
- **Automatic weapons:** every round gets its own line, also at a high rate of fire. A cap on the lines on screen keeps a minigun from piling them up.
- **Readable at any distance:** a thin band turned towards the camera over a one-pixel line, so a line stays visible far away and never gets thick up close.
- **Player settings:** on or off and the colour from a palette, in a menu in the Native UI look (`/tracer`). Saved on the player's own PC, no database.
- **Guns only:** melee weapons and throwables never draw a line. Whole weapon groups and single weapons can be left out or added.
- **Access:** open to everybody, or only to certain jobs, gangs, an ace or the admins.
- **Spectate:** a spectate tool switches the tracers to the watched player's shots with one export and back with another call.
- Qbox, ESX and standalone. English and German included.

## Requirements

- [di_core](../di_core/README.md) and ox_lib
- Qbox, ESX or standalone

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_tracer`.
2. Start it after ox_lib and di_core in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_tracer
```

3. Restart your server. No database and no items are needed.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `client/open.lua` and `server/open.lua`.

## Quick start

1. Join your server and take a gun.
2. Fire a few rounds at a wall: a yellow line goes from the muzzle to each hole and fades out.
3. Type `/tracer` to open the settings. Switch the tracers off and on, or pick another colour with the arrow keys or the mouse.
4. Change what new players start with in `Config.Defaults` (see [Configuration](./configuration.md#player-settings)).

## The menu

`/tracer` opens the settings on the left of the screen:

| Row | What it does |
| --- | --- |
| **Tracers** | Switches the own tracers on or off. |
| **Colour** | The colour of the lines, with a swatch. The arrows step through the colours of `Config.Colors`. |
| **Close** | Closes the menu. |

Arrow keys up and down move, left and right change the row, Enter changes it too, Esc or Backspace close the menu. The mouse works as well: a click on a row changes it, a click on an arrow steps the colour back or forward. Every change counts at once and is saved.

## Pages

- [Configuration](./configuration.md): defaults for new players, the colours, the command, the look of the lines, the weapons and who may use tracers.
- [Customization](./customization.md): the open hooks, the exports and how a spectate tool shows the watched player's tracers.

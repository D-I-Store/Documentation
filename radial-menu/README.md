---
order: 22
icon: i-lucide-circle-dot
---

# Radial Menu

Radial Menu (`di_radialmenu`) puts the actions of your server on one key. The player holds the key, points at an action and lets go. The items come from your config and from your other scripts.

## Features

- The ring: one equal piece per action, the piece under the mouse lights up, the centre names it.
- Hold the key, point, let go: the action runs. A short tap leaves the menu open for a click.
- The player keeps walking and driving while the menu is open.
- Mouse, mouse wheel, or the arrow keys with Enter. Escape, Backspace, a right click or a click on the centre go back or close.
- Sub menus, as deep as you like. More items than one ring holds move into a "More" piece.
- An item runs a client event, a server event, a command, an export or your own function.
- An item shows only when it fits: a job, a gang, on duty, inside a vehicle, as the driver, on foot, while another resource runs, or while the player looks at a player or a vehicle close by.
- Ready to use: the vehicle (engine, doors, seats) and the ID card when [ID Card](../id-card/README.md) runs.
- No menu for dead, downed or handcuffed players, and it closes when a player becomes one.
- Other scripts add and remove their own items with exports.
- Any free Font Awesome icon by its name, or your own pictures. Accent colour and size in the config.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_radialmenu`.
2. Start it after `ox_lib` and `di_core` in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure di_radialmenu
```

3. Restart your server.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua` and `client/open.lua`. The pictures in `images/` and the menu (`html/`, its source in `web/`) are never escrowed.

> [!WARNING]
> The menu key is `F1` by default, the key qb-radialmenu uses as well. If your server runs another radial menu, stop it or give one of the two another key.

## Quick start

1. Sit in a vehicle and hold `F1`. The menu opens with the cursor on its centre.
2. Move the mouse towards **Vehicle** and let go of `F1`. The sub menu opens: engine, doors and seats.
3. Click **Engine on / off**. The menu closes and the engine stops.
4. Tap `F1` shortly instead of holding it: the menu stays open and waits for a click. `F1` again closes it.
5. Every player sets their own key under **Settings > Key Bindings > FiveM**.

On foot the menu shows the ID card when ID Card runs. With no item to show, the key does nothing. Add your own items next: [Menu items](./menu-items.md).

## How a player uses it

| Input | What it does |
|-------|--------------|
| Hold the menu key, point, let go | Runs the item the mouse points at. Let go on the centre and the menu closes. |
| Tap the menu key | Opens the menu and leaves it open. |
| Left click on a piece | Runs the item or opens its sub menu. |
| Left click on the centre, right click, Backspace | One level back. At the top: closes the menu. |
| Mouse wheel, arrow keys | Move the highlight. Enter runs the item. |
| Escape, the menu key again | Close the menu. |

The menu closes by itself when the player dies, is downed or handcuffed, or opens the pause menu.

## Pages

- [Menu items](./menu-items.md): your own items, what they do, when they show, items from other scripts.
- [Configuration](./configuration.md): the key, hold or click, the look, the player and the vehicle in view.
- [Customization](./customization.md): languages, your own icons, hooks, exports and the menu itself.

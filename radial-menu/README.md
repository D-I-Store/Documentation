---
order: 22
icon: i-lucide-circle-dot
---

# Radial Menu

Radial Menu (`di_radialmenu`) puts the actions of your server on one key. The player holds the key, points at an action and lets go. The items come from your config and from your other scripts.

## Features

- The ring: one equal piece per action, the piece under the mouse lights up, the centre names it. With nothing in focus, the centre names the player or the vehicle in view.
- Hold the key, point, let go: the action runs. A short tap leaves the menu open for a click.
- The player keeps walking and driving while the menu is open.
- Mouse, mouse wheel, or the arrow keys with Enter. Escape, Backspace, a right click or a click on the centre go back or close.
- Sub menus, as deep as you like. More items than one ring holds move into a "More" piece.
- An item runs a client event, a server event, a command, an export or your own function.
- An item shows only when it fits: a job, a gang, on duty, inside a vehicle, as the driver, on foot, while another resource runs, or while the player looks at a player or a vehicle close by.
- Ready to use, with the state of each part on the second line:
  - the vehicle: engine, doors, windows, seats and extras (only what the vehicle has)
  - clothing: take off a hat, glasses, a mask, the top, trousers, shoes or an accessory, and put it back on
  - the ID card when [ID Card](../id-card/README.md) runs
  - the police and medic menus of qbx_police, qbx_ambulancejob, qb-policejob, qb-ambulancejob, esx_policejob and esx_ambulancejob, while that script runs and the player is on duty
- No menu for dead, downed or handcuffed players, and it closes when a player becomes one.
- Other scripts add and remove their own items with exports.
- Any free Font Awesome icon by its name, brand icons too, or your own pictures. An icon that does not load shows the label instead. Accent colour and size in the config.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.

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
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `client/open.lua` and `client/actions.lua`. The pictures in `images/` and the menu (`html/`, its source in `web/`) are never escrowed.

> [!WARNING]
> The menu key is `F1` by default, the key qb-radialmenu and qbx_radialmenu use as well. Qbox ships qbx_radialmenu, the QBCore recipe ships qb-radialmenu (it starts with the whole `[qb]` folder: move it into a folder that is not started). If your server runs another radial menu, stop it or give one of the two another key.

## Quick start

1. Sit in a vehicle and hold `F1`. The menu opens with the cursor on its centre.
2. Move the mouse towards **Vehicle** and let go of `F1`. The sub menu opens: engine, doors, windows, seats and extras.
3. Point at **Engine on / off**: the second line in the centre says **On** or **Off**. Click it. The menu closes and the engine stops or starts.
4. Tap `F1` shortly instead of holding it: the menu stays open and waits for a click. `F1` again closes it.
5. Every player sets their own key under **Settings > Key Bindings > FiveM**.

On foot the menu shows the clothing, and the ID card when ID Card runs. Police officers and medics on duty get their job menu. With no item to show, the key does nothing. Add your own items next: [Menu items](./menu-items.md).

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
- [Configuration](./configuration.md): the key, hold or click, the look, the player and the vehicle in view, seats and clothing.
- [Customization](./customization.md): languages, your own icons, hooks, exports and the menu itself.

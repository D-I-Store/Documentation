---
order: 22
icon: i-lucide-circle-dot
---

# Radial Menu

Radial Menu (`di_radialmenu`) puts the actions of your server on one key. The player holds the key, points at an action and lets go. The items come from your config and from your other scripts.

## Features

- The ring: one equal piece per action, the piece under the mouse lights up, the centre names it. With nothing in focus, the centre names the player or the vehicle in view.
- Hold the key, point, let go: the action runs. Let go on a sub menu and it opens for a click.
- In a vehicle the menu shows only the vehicle's items: engine, cruise control, lock, doors and more.
- The player keeps walking and driving while the menu is open.
- Mouse, mouse wheel, or the arrow keys with Enter. Escape, Backspace, a right click or a click on the centre go back or close.
- Sub menus, as deep as you like. More items than one ring holds move into a "More" piece.
- An item runs a client event, a server event, a command, an export or your own function.
- An item shows only when it fits: a job, a gang, on duty, inside a vehicle, as the driver, on foot, while another resource runs, or while the player looks at a player or a vehicle close by.
- Ready to use, with the state of each part on the second line:
  - the vehicle: engine, cruise control, lock and unlock, hazard lights, doors, windows, seats and extras (only what the vehicle has)
  - on foot at a vehicle: lock and unlock, open the trunk or the hood, hide in the trunk
  - the voice range of pma-voice, the emote menu, and the interactions of qbx_police on the player in view (rob, kidnap, escort, cuff)
  - clothing: take off a hat, glasses, a mask, the top, trousers, shoes or an accessory, and put it back on
  - the ID card when [ID Card](../id-card/README.md) runs
  - the police and medic menus of qbx_police, qbx_ambulancejob, esx_policejob and esx_ambulancejob, while that script runs and the player is on duty
- No menu for dead, downed or handcuffed players, and it closes when a player becomes one.
- Other scripts add and remove their own items with exports.
- Any free Font Awesome icon by its name, brand icons too, or your own pictures. An icon that does not load shows the label instead. Accent colour and size in the config.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, ESX or standalone.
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
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `client/open.lua` and `client/actions.lua`. The pictures in `images/` and the menu (`html/`, its source in `web/`) are never escrowed.

> [!WARNING]
> The menu key is `X` by default. ox_lib has a radial menu of its own (key `Z`, which is `Y` on a German keyboard), and Qbox fills it through qbx_radialmenu. Radial Menu switches it off while it runs (`Config.Menu.replaceOxRadial`), so stop qbx_radialmenu in your `server.cfg` (`stop qbx_radialmenu`).
>
> Two common scripts use `X` as well: scully_emotemenu cancels an emote with it (`setr scully_emotemenu:emoteCancelKey ""` frees it), and ox_lib cancels a progress bar with it. The menu stays shut while a progress bar runs, so that one does no harm.

## Quick start

1. Sit in a vehicle and hold `X`. The menu opens with the cursor on its centre and shows the vehicle's items: engine, cruise control, lock, hazard lights, doors, windows, seats and extras.
2. Keep `X` down and point at **Engine on / off**: the second line in the centre says **On** or **Off**. Let go of `X`. The menu closes and the engine stops or starts.
3. Hold `X` again, point at **Doors** and let go: its sub menu opens and stays. Click a door.
4. Let go of `X` on the centre: the menu closes and nothing runs.
5. Every player sets their own key under **Settings > Key Bindings > FiveM**.

On foot the menu shows the clothing, and the ID card when ID Card runs. Look at a vehicle close by and **Vehicle** locks it, opens its trunk or hood, or hides the player in its trunk. Police officers and medics on duty get their job menu. With no item to show, the key does nothing. Add your own items next: [Menu items](./menu-items.md).

## How a player uses it

| Input | What it does |
|-------|--------------|
| Hold the menu key, point, let go | Runs the action the mouse points at. On an item with a sub menu: opens it, the menu stays for a click. On the centre: the menu closes. |
| Left click on a piece | Runs the item or opens its sub menu. |
| Left click on the centre, right click, Backspace | One level back. At the top: closes the menu. |
| Mouse wheel, arrow keys | Move the highlight. Enter runs the item. |
| Escape, the menu key again | Close the menu. |

The menu closes by itself when the player dies, is downed or handcuffed, or opens the pause menu.

## Pages

- [Menu items](./menu-items.md): your own items, what they do, when they show, items from other scripts.
- [Configuration](./configuration.md): the key, hold or click, the look, the player and the vehicle in view, the trunk, seats and clothing.
- [Customization](./customization.md): languages, your own icons, hooks, exports and the menu itself.

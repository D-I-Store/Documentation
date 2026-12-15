---
order: 44
icon: i-lucide-sliders-horizontal
---

# Weapon Mods

Weapon Mods (`di_weaponmods`) is a full-screen editor for the weapon in a player's hand. The weapon turns as a 3D model in front of a dark backdrop, cards around it name each slot, and lines lead from the cards to the parts. Players put on attachments, pick a variant or a skin and a tint, see what each change does to the weapon's stats, and pay for what they add. The weapon keeps its parts per character and wears them wherever it is drawn.

## Features

- **The weapon in 3D:** the editor shows the held weapon as a model of its own, lit in front of a backdrop. The camera moves to the part of the open card, and a drag with the mouse turns the weapon.
- **Two tabs:** *Attachments* has seven cards (muzzle, barrel, flashlight, scope, underbarrel, magazine and ammo), each with a list of what the weapon takes, with pictures. *Customize* has the skins, the variants and the tints in a grid with a search and a sort.
- **Live stats:** accuracy, damage, range, fire rate, capacity and control, read from the game and changed by each part, next to the count of equipped slots.
- **The game's parts:** 47 weapons with every attachment the game has for them, the camos and luxury finishes of the game, and all 8 tints (32 for Mk II weapons). Special rounds (tracer, incendiary, armour piercing, full metal jacket, hollow point, explosive) and the magazines exclude each other, as in the game.
- **Prices:** only what a player adds pays: an attachment, a variant, a skin or a tint, each with its own price, or a price per part. Taking a part off is free.
- **Saved per character:** the server keeps what every weapon wears in the database, and the parts go on every time the weapon comes into the player's hand.
- **Skins of your own:** addon components (liveries or weapon models of their own) show under *Skin*, open to everyone or only to some jobs, gangs or ace permissions. Others see them locked.
- **Addon weapons:** add weapons of your own and their attachments in the config.
- **Where it opens:** with a command, at locations of your own (a gunsmith with a ped or a workbench prop, a blip, the target or a key prompt), or from your own scripts through an export.
- **Safe by design:** the server checks every request: the weapon in hand, the distance, the access rules, dead or in a vehicle, the parts the weapon takes and the money. A cooldown stops floods.
- **Keyboard and mouse:** ESC goes back, ENTER opens a card or equips, R puts the tab back to stock, the mouse turns the weapon.
- Qbox, ESX and standalone. English and German included.

## Requirements

- [di_core](../di_core/README.md), ox_lib and oxmysql
- Qbox, ESX or standalone
- For the pictures of the parts: an inventory with attachment items (di_inventory, ox_inventory, qs-inventory) or pictures of your own. Without them, each part shows the icon of its slot.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_weaponmods`.
2. Start it after ox_lib, oxmysql and di_core in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure di_weaponmods
```

3. Restart your server. The table `di_weaponmods` is made at the first start.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `shared/weapons.lua`, `client/open.lua` and `server/open.lua`.

## Quick start

1. Take a weapon that takes attachments, for example a Carbine Rifle, into your hand.
2. Type `/weaponmods`. The editor opens on the *Attachments* tab.
3. Click the *Scope* card (or press ENTER on it), pick a scope and press *Equip*.
4. Press *Apply changes*. The price is taken from the bank account, and the weapon wears the scope from now on.

To open the editor only at a gunsmith, turn the command off and add a location (see [Configuration](./configuration.md#locations)).

## How a change is checked

| Check | What it means |
| --- | --- |
| The weapon in hand | The player holds the weapon the editor shows. Changing weapons closes the editor. |
| The place | With a location: the player stands within `Config.Distance.use` of it. With the command: the command is on. |
| Alive and on foot | Nobody edits while dead, downed or in a vehicle. |
| Access | `Config.Access` and the location's own `jobs`, `gangs` and `ace`. |
| Your own rule | `Open.CanUse` (see [Customization](./customization.md)). |
| The parts | Only parts the weapon takes, one per slot, and no locked skin. |
| The money | The price of the change is in the account (`Config.Prices.account`). |

## Pages

- [Configuration](./configuration.md): the command, access, locations, prices, pictures, addon weapons and skins.
- [Customization](./customization.md): the open hooks and the exports.

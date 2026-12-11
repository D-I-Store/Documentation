---
order: 27
icon: i-lucide-backpack
---

# Inventory

Inventory (`di_inventory`) is a slot inventory for Qbox, QBCore, ESX and standalone servers. Players drag items between their pockets, a backpack, three equipment slots, the ground, trunks, gloveboxes, stashes and shops. It keeps your saved inventories where your old inventory kept them, and it stands in for ox_inventory and qb-inventory: two small open resources with those names pass every call of your other scripts on to `di_inventory`, so those scripts keep working unchanged.

## The screen

| Part | What it shows |
|------|---------------|
| Pockets | The player's own slots with their weight. The first 5 slots are the hotbar. |
| Backpack | The slots of the equipped backpack. |
| Equipment | Three slots: backpack, long weapon and vest. They do not weigh on the pockets. |
| Clothing | The pieces the player wears. A click takes one off or puts it back on. |
| Right pane | Whatever the player opened next to the pockets: the ground, a drop, a trunk, a glovebox, a stash, a shop, a crafting bench or another player. |
| Item notes | When items are added, removed or used, a small block at the bottom right shows the item's picture, its name and the count. |

## Gestures

| Gesture | What it does |
|---------|--------------|
| Left drag | Moves an item or a stack. Dropped on the same item, it stacks; on another item, the two swap. |
| Right or middle drag | Splits the stack. A prompt asks for the amount; an empty field means half the stack. |
| Right click | Opens the context menu: use, give, drop, the item's own buttons and, for weapons, unload. |
| Double click | Uses the item. |
| Shift + click | Quick move to the other side. |
| Keys `1` to `5` | Use the hotbar slots. |
| `Escape` | Cancels a drag or a prompt, else closes the screen. |

A drag released outside every slot does nothing. The open key toggles the screen: one press opens it, the next press closes it.

The tooltip of an item shows only its name. Set `Config.Tooltip.details` to `true` to show the details (description, weight, condition, serial number, ammunition, attachments, owner, price) after a short hover. A crafting bench always lists the ingredients of its recipes.

## Features

- Pockets plus a backpack slot, a long weapon slot and a vest slot. The backpack's slots appear as soon as it is equipped.
- The backpack and the long weapon show on the player's back, for every player nearby.
- The vest gives armour from its own value. Armour only goes down, and at 0 the vest is removed (or kept broken, as you choose).
- A clothing pane to take clothes off and put them back on.
- Giving with a player list and a marker over the player it points at. Drops on the ground with a prop and a marker, at most 50 per player at once (`Config.Drops.perPlayer`).
- Trunks and gloveboxes with the sizes of your old inventory, stashes (shared or one per player), shops with stock, licences and job grades.
- Weapons with ammunition, attachments, tints, durability and serial numbers. Reloading takes the ammunition items.
- Item pictures from your old inventory's folder. Items your server does not know yet are kept, never deleted.
- Exports and hooks of ox_inventory and qb-inventory, plus own exports for new scripts.
- Saving in the background every 30 seconds and whenever a player leaves or the server stops.
- A way back: console commands write everything back into the format of your old inventory.
- English and German included.

## Requirements

- [di_core](../di_core/README.md) 0.5.0 or newer, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql).

Optional:

| Resource | What it adds |
|----------|--------------|
| esx_status (ESX) | Food and drink change hunger and thirst, see [Items](./items.md#status). Without it, item status does nothing on ESX. |
| qb-weapons (QBCore) | While it runs, it handles weapons on QBCore as before. Without it, di_inventory handles them. |

## Installation

The download has `di_inventory` and a folder `[compat]` with two open resources: `ox_inventory` (for Qbox and ESX) and `qb-inventory` (for QBCore). Use the one of your framework.

1. Stop your old inventory first, see [Switching inventories](./switching.md). Keep its item files and pictures.
2. Put `di_inventory` into your `resources` folder. Keep the folder name.
3. Put the compat resource of your framework into `resources`. Keep its folder name (`ox_inventory` or `qb-inventory`).
4. Copy your item files and pictures into the compat resource:
   - Qbox and ESX: the old `data/*.lua` files into `ox_inventory/data`, the old pictures into `ox_inventory/web/images`.
   - QBCore: the old pictures into `qb-inventory/html/images`. The items stay in qb-core's `shared/items.lua`.
5. Start the framework core first, then `di_inventory`, then the compat resource.

**Qbox**

```bash
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure di_core
ensure di_inventory
ensure ox_inventory
```

**ESX**

```bash
ensure oxmysql
ensure ox_lib
ensure es_extended
ensure di_core
ensure di_inventory
ensure ox_inventory
```

On ESX, stop `esx_inventory`, and leave `Config.CustomInventory` of es_extended at `'ox'` or unset. With any other value `di_inventory` does not start: it prints one console line and answers every request with `not_ready`.

**QBCore**

```bash
ensure oxmysql
ensure ox_lib
ensure qb-core
ensure di_core
ensure di_inventory
ensure qb-inventory
```

**Standalone**

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_inventory
```

Standalone needs no compat resource. Each player's inventory is saved under their identifier (`Config.Identifier`, `license` by default). A player without that identifier plays with an inventory that is never saved.

6. Restart your server. `di_inventory` creates the tables it needs on the first start.

> [!IMPORTANT]
> The framework core must start before `di_inventory`, and the compat resource after it. The compat resource declares `di_inventory` as its dependency.

> [!IMPORTANT]
> Set `sv_stateBagStrictMode true` in your `server.cfg`. Without it, a client can write its own statebags, for example clear the dead, cuffed or busy state and open the inventory anyway. On Qbox and QBCore, dead and cuffed also come from the framework's metadata, which a client cannot clear this way. On ESX they come from the statebags only.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `data/*.lua`, `server/open.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## Keys

| Key | Default | What it does |
|-----|---------|--------------|
| Open | Qbox and ESX: the first key of the `inventory:keys` convar (`F2`). QBCore: `TAB`. | Opens and closes the inventory. |
| Second | Qbox and ESX: the second key of `inventory:keys` (`K`). | Opens the trunk or glovebox, or a stash. |
| Hotbar | Qbox and ESX: the third key of `inventory:keys` (`TAB`). QBCore: `Z`. | Shows the hotbar. |
| `1` to `5` | | Use the hotbar slots. |
| Reload | `R` | Reloads the drawn weapon from the ammunition items. |
| Main weapon | `6` | Draws or holsters the weapon in the long weapon slot. |

Set your own in [Configuration](./configuration.md#keys). Every player can change the keys under **Settings > Key Bindings > FiveM**.

## Admin commands

| Command | What it does |
|---------|--------------|
| `additem <player id> <item> <count> [metadata type]` | Adds items to a player. |
| `removeitem <player id> <item> <count> [metadata type]` | Removes items from a player. |
| `setitem <player id> <item> <count>` | Sets the count of an item. |
| `clearinv <player id or inventory id>` | Empties an inventory. |
| `viewinv <player id or inventory id>` | Opens any inventory for you. A plate may contain spaces. |
| `saveinv` | Saves every changed inventory now. |
| `di_inventory export` | Console only. Writes everything back for your old inventory, see [Switching back](./switching.md#switching-back). |
| `di_inventory esxexport` | Console only, ESX only. Writes everything back into ESX's own format. |

The commands need the ace in `Config.Admin.ace` (`group.admin`) or di_core admin rights. The console may always use them. The ox_inventory and qb-inventory commands work as well, see [Compatibility](./compatibility.md#commands).

## Saving

Changed inventories are written every `Config.Save.interval` seconds (30, at least 5), and when a player leaves or logs out, when the resource stops, and when txAdmin shuts the server down or runs a scheduled restart. A hard crash loses at most the changes of one interval, and never only one side of a move. Closing a stash does not save it at once: the next save writes it.

> [!WARNING]
> Restart or shut down the server through txAdmin (including its scheduled restarts). Those paths wait for the save. When the resource stops in any other way (for example `stop di_inventory` or `restart di_inventory`), the save is sent but not confirmed, because the resource is gone before the database answers. Do not restart `di_inventory` alone while players are online.

## Pages

- [Switching inventories](./switching.md): installing over ox_inventory, qb-inventory or ESX's own inventory, what is converted, and the way back.
- [Items](./items.md): the item format, pictures, backpacks, vests, long weapons, status and durability.
- [Configuration](./configuration.md): every option in `config.lua` with its default.
- [Customization](./customization.md): languages, the open files, exports, hooks and events.
- [Compatibility](./compatibility.md): every ox_inventory and qb-inventory export and event, and where `di_inventory` differs.

---
order: 1
---

# Switching inventories

`di_inventory` reads and writes your inventories in the same tables and the same format as the inventory it replaces. On Qbox and QBCore nothing has to be converted. On ESX with its own inventory, each player's row is converted once. When you want to go back, two console commands prepare the database for your old inventory.

> [!IMPORTANT]
> Make a backup of your database before you switch, and before you switch back.

## Where the data stays

| Framework | Players | Stashes | Trunks and gloveboxes |
|-----------|---------|---------|-----------------------|
| Qbox | `players.inventory` (ox_inventory's format) | table `ox_inventory` (`owner`, `name`, `data`) | `player_vehicles.trunk` and `.glovebox` |
| ESX | `users.inventory` (ox_inventory's format) | table `ox_inventory` | `owned_vehicles.trunk` and `.glovebox`, by plate |
| QBCore | `players.inventory` (qb-inventory's format) | table `inventories` | `inventories` rows `trunk-<plate>` and `glovebox-<plate>` |
| Standalone | table `di_inventory_players` | table `di_inventory_stashes` | table `di_inventory_stashes` |

The three equipment slots are saved as the three slots after the pockets. An equipped backpack's contents are saved like a stash, under the id in the backpack's `metadata.container`. An empty inventory is written as the old inventory writes it: `NULL` on Qbox and standalone, `'[]'` on ESX and QBCore.

When a player loads, an item outside the pocket slots, or in an equipment slot it does not fit, moves into a free pocket slot. What finds no room goes into the stash `returned_<identifier>`. This happens, for example, when you lower the number of pocket slots.

Items whose name your server does not know (yet) are kept as they are: they are loaded and saved unchanged, weigh nothing, cannot be used or moved and show as unknown. As soon as a definition for the name arrives, they are normal items again.

## From ox_inventory (Qbox and ESX)

1. Stop the server and move the old `ox_inventory` folder out of `resources`. Keep its `data` folder and its `web/images` pictures.
2. Put `di_inventory` and the compat resource `ox_inventory` into `resources`.
3. Copy the old `data/*.lua` files into `ox_inventory/data` and the old pictures into `ox_inventory/web/images`. `di_inventory` reads `items.lua`, `weapons.lua`, `shops.lua`, `stashes.lua`, `crafting.lua`, `vehicles.lua`, `licenses.lua` and `evidence.lua` from there.
4. Start the framework core, then `di_core`, then `di_inventory`, then `ox_inventory`, see [Installation](./README.md#installation).

Without `ox_inventory/data/items.lua`, `di_inventory` uses its own starter list from `di_inventory/data` and prints a warning.

Your convars (`inventory:slots`, `inventory:weight`, `inventory:keys`, `inventory:imagepath` and the others) keep working. A value you set in `config.lua` wins over the convar. They also count for `di_inventory export` and `convertinventory esx`: with `Config.Pockets.slots = 'auto'`, both use the pocket count of `inventory:slots`.

## From qb-inventory (QBCore)

1. Stop the server and move the old `qb-inventory` folder out of `resources`. Keep its `html/images` pictures.
2. Put `di_inventory` and the compat resource `qb-inventory` into `resources`.
3. Copy the old pictures into `qb-inventory/html/images`. Your items stay in qb-core's `shared/items.lua`.
4. Start `qb-core`, then `di_core`, then `di_inventory`, then `qb-inventory`.

If your database still has the tables of qb-inventory 1.x (`stashitems`, `trunkitems`, `gloveboxitems`), their rows are copied into `inventories` once, on the first start.

## From ESX's own inventory

1. Stop `esx_inventory` and take it out of your `server.cfg`.
2. Put `di_inventory` and the compat resource `ox_inventory` into `resources`. es_extended switches to its ox_inventory mode as soon as a resource with that name exists.
3. Leave `Config.CustomInventory` of es_extended at `'ox'` or unset. With any other value `di_inventory` does not start.
4. Start `es_extended`, then `di_core`, then `di_inventory`, then `ox_inventory`.

Two console lines at the start are expected on ESX:

- `ox_inventory/data/items.lua is missing, the own item list is used`: ESX has no ox data files. The items come from the `items` table of your database and from `di_inventory`'s own list.
- `[es_extended] ox_inventory: using direct export proxy`: es_extended then calls the exports of `ox_inventory` one by one. Everything works the same; es_extended prints this line with the original ox_inventory too, because functions passed between two resources never pass its check.

ESX's own format keeps counts per item in `users.inventory`, weapons in `users.loadout` and money in `users.accounts`. A row in that format is converted when the player loads for the first time:

- Cash becomes the item `money`, black money the item `black_money`. The bank stays an account.
- Each loadout weapon becomes a weapon item with its ammunition and tint.
- ESX names its attachments differently from the component items. An attachment goes on the weapon when it is already a component item, or when `Config.Convert.esxComponents` maps its name to one (see [Configuration](./configuration.md#converting-from-esx)). Every other attachment is kept with the weapon in `metadata.esxComponents`, does nothing in the game, and is written back by `esxexport`. The console names each such attachment once.
- A throwable weapon becomes as many items as its ammunition count. This is our choice: ESX does not define how throwables are counted.
- Everything goes into the pockets. What does not fit goes into the stash `returned_<identifier>`, which the player opens with the title "Returned items".
- The old row is copied into the table `di_inventory_esx_backup` first, and `users.loadout` is emptied.

To convert every row at once instead of at each player's first load, run `convertinventory esx` in the server console. A character who is online, loading or waiting to be saved is skipped with a console line and converted at their next load. To restore the old columns from the backup:

```sql
UPDATE users u JOIN di_inventory_esx_backup b ON b.identifier = u.identifier
SET u.inventory = b.inventory, u.loadout = b.loadout, u.accounts = b.accounts
```

## Switching back

Run these commands in the server console with no player online. They are refused while players are online or while inventories are still waiting to be saved. While one runs, joining is refused, and only one runs at a time. Both run a save of every changed inventory first. They also work when `di_inventory` refused to start (for example because of `Config.CustomInventory`).

### `di_inventory export`

Prepares the database for ox_inventory or qb-inventory:

- Items in the three equipment slots, and the contents of every backpack a player carries, are moved into free pocket slots. The backpack stashes are emptied.
- A backpack lying in a stash, a trunk, a glovebox or a `returned_` stash is unpacked as well: its contents go into the lowest free slots of that same stash or vehicle, and the backpack stays there empty.
- What does not fit goes into the stash `returned_<identifier>`, stored in the old stash table: on Qbox and ESX in `ox_inventory` with an empty owner and the name `returned_<identifier>`, on QBCore as the `inventories` row `returned_<citizenid>`.
- ox_inventory's `container` items (paperbag, pizzabox and your own) stay as they are.

Limits of the export:

- The export does not know the slot count of a stash or trunk. In a full stash, unpacked items can land in slots above the count your old inventory gives it. They are saved, but the old inventory may not show them until you make that stash bigger.
- A backpack inside another backpack is not unpacked.
- Drops on the ground are not kept: they end with the restart anyway.
- Rows of the `ox_inventory` table with no owner (`NULL`) are skipped. `di_inventory` writes an empty owner, so such rows hold none of its backpacks.

The console prints how many items were moved into pockets and how many went into `returned_` stashes. Then stop the server, remove `di_inventory` and the compat resource, and put your old inventory back.

To give a player their `returned_` stash in the old inventory, open it with that inventory's own exports. On qb-inventory, for example:

```lua
exports['qb-inventory']:OpenInventory(source, 'returned_' .. citizenid, { label = 'Returned items', maxweight = 1000000, slots = 50 })
```

On ox_inventory, register a stash with the name `returned_<identifier>` and no owner with `RegisterStash`, then open it for the player.

### `di_inventory esxexport`

ESX only. Writes every player back into ESX's own format, for a server that returns to `esx_inventory`:

- Items become counts per name in `users.inventory`. Slot positions and all metadata are lost, except the weapon data below.
- Weapons go into `users.loadout` with ammunition, attachments and tint. Attachments set aside at the conversion go back under their ESX name. A component item goes back under the ESX name `Config.Convert.esxComponents` gives it, else under its item name, which ESX does not know: attachments added in `di_inventory` go back only when the map names them. A throwable is written back with its item count as ammunition.
- The items `money` and `black_money` become the `money` and `black_money` accounts.
- The contents of backpacks and containers are written back with the player and the container stashes emptied.
- ESX keeps one weapon per name. A second weapon of the same name goes into the stash `returned_<identifier>`, with a console line.

Then remove the compat resource `ox_inventory` as well, so es_extended uses its own inventory again.

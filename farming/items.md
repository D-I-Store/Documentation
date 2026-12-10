---
order: 4
---

# Items

No routes and no items are preset. Every item your routes name in `routes.lua` (the tools, what a spot gives, what a worker needs and makes, what a buyer buys, what a shop sells) must exist in your inventory. The easiest way: list them in `items` of their route, and di_farming hands them to your inventory at the start.

```lua
items = {
    my_tool = { label = 'My tool', weight = 1500, description = 'Wears a little every round' },
    my_item = { label = 'My item', weight = 1000 },
},
```

[Items of a route](./configuration.md#items-of-a-route) explains every field. Items your server already has need no entry: use their names.

> [!IMPORTANT]
> Do not give these items a use action. Farming only counts, takes, gives and wears them.

## What happens at the start

di_farming hands the `items` of every route to your inventory through di_core. An item your inventory already has is never changed. For the others:

| Inventory | What happens | Usable |
|-----------|--------------|--------|
| di_inventory | Added. | At once. |
| qb-inventory (QBCore) | Added to `QBCore.Shared.Items`. | At once. |
| ESX default inventory, ox_inventory on ESX | Written into the `items` table of your database (`INSERT IGNORE`, never an update). | After the next server restart. |
| ox_inventory on Qbox or standalone, qs-inventory | The console prints a block to paste, once per start. | Once you pasted it and restarted. |

One console line names what happened, for example:

```bash
[di_core] di_farming: items written to the ESX items table, usable after the next server restart: my_item, my_tool
```

For ox_inventory and qs-inventory the block names its file (`ox_inventory/data/items.lua` or `qs-inventory/shared/items.lua`). Paste it there and restart your server. The script keeps working meanwhile: only the places that need an item the inventory does not know yet cannot hand it out or take it.

## When an item is missing

Items a route uses but does not list in `items` must exist in your inventory already. About 15 seconds after the start, the server console names those it does not know yet:

```bash
[di_farming] these items of routes.lua do not exist in your inventory yet: my_item. Add them to `items` of their route, or to your inventory (farming/items.md).
```

Add them to `items` of their route, or by hand as below, then restart your server. The line only appears when di_core can read your inventory's item list.

Until an item exists (pasted and restarted, or after the restart on ESX), players read "This item does not exist on the server yet", never "You have no more room": at a spot that gives only such items, at a worker whose product is one, and at a buyer who pays with one. A spot that also gives known items hands those out. di_farming asks di_core again about such an item at most once a minute, and at once when di_core or your inventory starts again: an item that exists later works without restarting di_farming.

## Tools and wear

A tool is an item like any other. A route can sell it in a [shop](./configuration.md#shops) of its own, or players buy it in a shop of your server. A spot with `toolWear = 2` takes 2 durability points from the tool for every round that gave something: a new tool lasts 50 rounds. At 0 it is broken, the work stops and the player needs another one. A tool a spot wears gets `durability = true` in `items` by itself, and with it its own slot.

| Inventory | Durability |
|-----------|------------|
| di_inventory, ox_inventory | `metadata.durability`, shown on the item. |
| qb-inventory, qs-inventory | `info.quality`. |
| ESX default inventory | None: tools never wear and never break. |

## Adding items by hand

Instead of `items` in `routes.lua`, you can add the items to your inventory yourself. `my_item` and `My item` are placeholders: copy the entry once for every item and change the name, the label, the weight and the description.

### ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['my_item'] = {
    label = 'My item',
    weight = 1000,
    stack = true,
    description = 'What it is',
},
```

For a tool, set `stack = false`. If your `items.lua` already holds an item of that name, keep your entry and leave the new one out.

### qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
my_item = { name = 'my_item', label = 'My item', weight = 1000, type = 'item', image = 'my_item.png', unique = false, useable = false, shouldClose = false, description = 'What it is' },
```

For a tool, set `unique = true`.

### QBCore

QBCore keeps its items in `qb-core/shared/items.lua`. Add your entries to the table `QBCore.Shared.Items` and keep the entries it already has (it ships `iron` and `steel`, for example):

```lua
my_item = { name = 'my_item', label = 'My item', weight = 1000, type = 'item', image = 'my_item.png', unique = false, useable = false, shouldClose = false, description = 'What it is' },
```

For a tool, set `unique = true`. Restart the server afterwards: QBCore reads its items at the start.

QBCore with ox_inventory uses the ox_inventory entry above instead.

### ESX

The ESX default inventory keeps its items in the database. Its weights are small whole numbers (a player carries 24 by default):

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('my_item', 'My item', 1, 0, 1);
```

Add one row per item, separated by commas.

ESX with ox_inventory uses the ox_inventory entry above instead.

### Other inventories

Add the items of your routes the way your inventory documents it, without a use action.

## Weights and recipes

Keep every product of a recipe no heavier than the goods it is made of. Otherwise a player with full pockets cannot process: the product does not fit, the goods come back and the work stops.

## Pictures

No item pictures ship with the script. `Config.ImagePath = 'auto'` (in `config.lua`) asks di_core for your inventory's own picture of every item: di_inventory's, ox_inventory's (`web/images/`), qs-inventory's (`html/images/`) or, with qb-inventory, the file named in the item's `image` field (in `qb-inventory/html/images/`). Put a picture there, named after the item (`my_item.png`) or as `image` in `items` says.

Where the inventory has no pictures (the ESX default inventory), the screens look in the `images/` folder of di_farming (`images/my_item.png`). You can also set a path of your own with `%s` for the item name, for example `Config.ImagePath = 'nui://my_images/items/%s.webp'`. An item without a picture shows a box icon. See [Pictures](./configuration.md#pictures).

## Marked money

A buyer who should pay in black money uses `pay = 'black'` in `routes.lua`. That is di_core's black money account: the `black_money` item on Qbox, marked bills on QBCore (the `markedbills` item, every bag carries its worth), the black money account on ESX. No extra item is needed for it.

A buyer can also pay with any other item (`pay = { item = 'marked_bills' }`), one item per unit of money. That item must exist in your inventory. Do not use QBCore's `markedbills` that way: the buyer would hand out one bag per dollar, and none of them would carry a worth. On QBCore, pay black money with `pay = 'black'`.

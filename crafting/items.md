---
order: 4
---

# Items

Crafting ships without items. Every item your recipes name (the ingredients, the tools, the blueprints, the products and the key items of benches) must exist in your inventory. There are two ways:

- Use items your inventory already has: name them in your recipes, nothing else to do.
- Put new items into `Config.Items`. At every start they go to di_core, which adds them to your inventory where the inventory allows it. Where it does not, the server console prints a ready entry to paste.

You can mix both. A name your inventory already knows is never changed: your own entry always wins.

## Config.Items

```lua
Config.Items = {
    my_material = { label = 'My Material', weight = 100 },
    my_tool = { label = 'My Tool', weight = 500, durability = true, description = 'Wears a little with every use.' },
    my_product = { label = 'My Product', weight = 250, description = 'Made at a workbench.' },
}
```

These are the three items of the example in `config.lua`. The key is the item's name: lower case, at most 50 characters.

| Field | Default | Meaning |
|-------|---------|---------|
| `label` | the name | The name in the inventory. |
| `weight` | `0` | Grams. |
| `description` | none | A line under the name. |
| `stack` | `true` (`false` with `durability = true`) | `false`: every unit gets a slot of its own. |
| `close` | `true` | `false`: the inventory stays open when the item is used. |
| `image` | `'<name>.png'` | The picture's file name, see [Pictures](#pictures). |
| `durability` | `false` | `true`: a tool that wears, from 0 to 100, new ones at 100. Use it for the tools of recipes with `wear`, see [Tools that wear](./configuration.md#tools-that-wear). |
| `usable` | `false` | `true` only when another script of your server gives the item a use. Crafting gives none. |

An entry that breaks these rules (a name with capital letters, `usable` that is neither `true` nor `false`) is skipped with a line in the server console.

## What your inventory does with them

| Inventory | What happens | Usable |
|-----------|--------------|--------|
| di_inventory | The items are added. | at once |
| qb-inventory (QBCore) | qb-core adds them to its item list while the server runs. | at once |
| ESX default inventory, ox_inventory on ESX | One row per item is written into the SQL table `items` (`INSERT IGNORE`, so a row that exists stays as it is). | after the next server restart |
| ox_inventory on Qbox, QBCore and standalone, qs-inventory | Nothing is written. The console prints the entries to paste and the file they go into. | once you pasted them and restarted |

Each case is one line in the server console, for example:

```bash
[di_core] di_crafting: items written to the ESX items table, usable after the next server restart: my_material, my_product, my_tool
```

For ox_inventory and qs-inventory, the console prints the block to paste, once per start:

```bash
[di_core] di_crafting: these items are missing in ox_inventory: my_material, my_product, my_tool. Add this block to ox_inventory/data/items.lua and restart the server:
['my_material'] = {
    label = 'My Material',
    weight = 100,
    stack = true,
    close = true,
},
...
```

Paste it, restart the server, and the next start finds the items in place.

On ESX's own inventory the weight goes into the table as whole kilograms, rounded up, at least 1 (a player carries 24 by default). ox_inventory on ESX takes the grams as they are. di_core's `Config.Items.writeEsx = false` turns the writing off: the console then prints the SQL lines instead, see [di_core: Items](../di_core/configuration.md#items).

Items of your recipes that your inventory does not know and that are not in `Config.Items` are named about 15 seconds after the start:

```bash
[di_crafting] your inventory does not know these items of the recipes: my_blueprint
```

Add them to `Config.Items` or to your inventory, or fix the name in the recipe.

> [!IMPORTANT]
> Leave `usable` off. Crafting only counts, takes and gives items. Items that already have a use action on your server keep it.

The script does not hand out ingredients, tools or blueprints. Sell them in a shop of your server, or let players find them. With [D.I-Store Farming](../farming/README.md) you can build a route of your own that makes your materials, so the two scripts work as one chain.

> [!NOTE]
> To claim an order, the player needs room for the whole product of the batch. An order that does not fit stays at the bench and waits until the player has made room.

## Entries by hand

Without `Config.Items`, add the items the way your inventory documents it. One template per inventory; `my_item` and `My Item` are placeholders.

ox_inventory, in `ox_inventory/data/items.lua`:

```lua
['my_item'] = {
    label = 'My Item',
    weight = 100,
    description = 'What it is',
},
```

qs-inventory, in `qs-inventory/shared/items.lua`, and QBCore with qb-inventory, in the table `QBCore.Shared.Items` of `qb-core/shared/items.lua`:

```lua
my_item = { name = 'my_item', label = 'My Item', weight = 100, type = 'item', image = 'my_item.png', unique = false, useable = false, shouldClose = true, description = 'What it is' },
```

ESX default inventory, in the database:

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('my_item', 'My Item', 1, 0, 1);
```

For a tool, give it a slot of its own: `stack = false` on ox_inventory, `unique = true` on qs-inventory and QBCore. Restart the server after a change: these inventories read their items at the start. QBCore and ESX with ox_inventory use the ox_inventory entry.

## Pictures

The screen shows your inventory's pictures (`Config.ImagePath = 'auto'`), as di_core finds them: di_inventory's, ox_inventory's, qs-inventory's, or with qb-inventory the file named in the item's `image` field. Put a picture there for each new item, named after the item (`my_product.png`) or as its `image` says.

The ESX default inventory has no pictures: the screen then uses the `images/` folder of di_crafting. Put a picture there for every item, named after it (`my_product.png`). The folder ships empty, with a short README. Set your own path with `%s` for the item name, see [Configuration](./configuration.md#pictures). An item without a picture shows a box icon.

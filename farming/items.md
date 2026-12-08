---
order: 4
---

# Items

The ready routes use twelve items. Add them to your inventory before the first start, or change the names in `routes.lua` to items you already have. About 15 seconds after the start, the server console names every item of the routes your inventory does not know.

| Item | Name | Used for |
|------|------|----------|
| `axe` | Axe | Tool of the lumber yard. Not used up. |
| `pickaxe` | Pickaxe | Tool of the quarry and the ore mine. Not used up. |
| `log` | Log | Gathered at the lumber yard. Becomes charcoal. Sold to the export trader. |
| `stone` | Stone | Gathered at the quarry. Sold to the export trader. |
| `iron_ore` | Iron ore | Gathered at the ore mine. Becomes iron. |
| `sulfur_ore` | Sulfur ore | Found at the ore mine in one round out of four. Becomes sulfur. |
| `charcoal` | Charcoal | Made at the charcoal kiln. Needed for steel. Sold to the export trader. |
| `iron` | Iron | Made at the foundry. Needed for steel. Sold to the export trader. |
| `steel` | Steel | Made at the foundry. Sold to the export trader. |
| `sulfur` | Sulfur | Made at the sulfur refinery. Sold to the export trader. |
| `orange` | Orange | Picked at the orange grove. Becomes orange juice. Sold to the fruit wholesaler. |
| `orange_juice` | Orange juice | Made at the juice press. Sold to the fruit wholesaler. |

The script does not hand out tools. Sell `axe` and `pickaxe` in a shop of your server, for example a hardware store.

> [!IMPORTANT]
> Do not give these items a use action. Farming only counts, takes and gives them.

No item pictures ship with the script. Put your own into your inventory's picture folder, named after the item (`log.png`). Without a picture, the screens show a box icon.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['axe'] = {
    label = 'Axe',
    weight = 2500,
    stack = false,
    description = 'For chopping wood',
},
['pickaxe'] = {
    label = 'Pickaxe',
    weight = 3000,
    stack = false,
    description = 'For mining stone and ore',
},
['log'] = {
    label = 'Log',
    weight = 2000,
    stack = true,
},
['stone'] = {
    label = 'Stone',
    weight = 1500,
    stack = true,
},
['iron_ore'] = {
    label = 'Iron ore',
    weight = 1500,
    stack = true,
},
['sulfur_ore'] = {
    label = 'Sulfur ore',
    weight = 1000,
    stack = true,
},
['charcoal'] = {
    label = 'Charcoal',
    weight = 300,
    stack = true,
},
['iron'] = {
    label = 'Iron',
    weight = 1000,
    stack = true,
},
['steel'] = {
    label = 'Steel',
    weight = 1000,
    stack = true,
},
['sulfur'] = {
    label = 'Sulfur',
    weight = 500,
    stack = true,
},
['orange'] = {
    label = 'Orange',
    weight = 150,
    stack = true,
},
['orange_juice'] = {
    label = 'Orange juice',
    weight = 400,
    stack = true,
},
```

Your `items.lua` may already hold some of these names (`iron` and `steel` are common). Keep your entry then and leave ours out.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
axe          = { name = 'axe', label = 'Axe', weight = 2500, type = 'item', image = 'axe.png', unique = true, useable = false, shouldClose = false, description = 'For chopping wood' },
pickaxe      = { name = 'pickaxe', label = 'Pickaxe', weight = 3000, type = 'item', image = 'pickaxe.png', unique = true, useable = false, shouldClose = false, description = 'For mining stone and ore' },
log          = { name = 'log', label = 'Log', weight = 2000, type = 'item', image = 'log.png', unique = false, useable = false, shouldClose = false, description = 'A log of wood' },
stone        = { name = 'stone', label = 'Stone', weight = 1500, type = 'item', image = 'stone.png', unique = false, useable = false, shouldClose = false, description = 'A block of stone' },
iron_ore     = { name = 'iron_ore', label = 'Iron ore', weight = 1500, type = 'item', image = 'iron_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to smelt into iron' },
sulfur_ore   = { name = 'sulfur_ore', label = 'Sulfur ore', weight = 1000, type = 'item', image = 'sulfur_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to refine into sulfur' },
charcoal     = { name = 'charcoal', label = 'Charcoal', weight = 300, type = 'item', image = 'charcoal.png', unique = false, useable = false, shouldClose = false, description = 'Burnt from logs' },
iron         = { name = 'iron', label = 'Iron', weight = 1000, type = 'item', image = 'iron.png', unique = false, useable = false, shouldClose = false, description = 'A bar of iron' },
steel        = { name = 'steel', label = 'Steel', weight = 1000, type = 'item', image = 'steel.png', unique = false, useable = false, shouldClose = false, description = 'A bar of steel' },
sulfur       = { name = 'sulfur', label = 'Sulfur', weight = 500, type = 'item', image = 'sulfur.png', unique = false, useable = false, shouldClose = false, description = 'Refined sulfur' },
orange       = { name = 'orange', label = 'Orange', weight = 150, type = 'item', image = 'orange.png', unique = false, useable = false, shouldClose = false, description = 'Fresh from the tree' },
orange_juice = { name = 'orange_juice', label = 'Orange juice', weight = 400, type = 'item', image = 'orange_juice.png', unique = false, useable = false, shouldClose = false, description = 'Pressed from oranges' },
```

## QBCore

QBCore keeps its items in `qb-core/shared/items.lua`. It ships `iron` and `steel` already: keep those. Add the other ten to the table `QBCore.Shared.Items`:

```lua
axe          = { name = 'axe', label = 'Axe', weight = 2500, type = 'item', image = 'axe.png', unique = true, useable = false, shouldClose = false, description = 'For chopping wood' },
pickaxe      = { name = 'pickaxe', label = 'Pickaxe', weight = 3000, type = 'item', image = 'pickaxe.png', unique = true, useable = false, shouldClose = false, description = 'For mining stone and ore' },
log          = { name = 'log', label = 'Log', weight = 2000, type = 'item', image = 'log.png', unique = false, useable = false, shouldClose = false, description = 'A log of wood' },
stone        = { name = 'stone', label = 'Stone', weight = 1500, type = 'item', image = 'stone.png', unique = false, useable = false, shouldClose = false, description = 'A block of stone' },
iron_ore     = { name = 'iron_ore', label = 'Iron ore', weight = 1500, type = 'item', image = 'iron_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to smelt into iron' },
sulfur_ore   = { name = 'sulfur_ore', label = 'Sulfur ore', weight = 1000, type = 'item', image = 'sulfur_ore.png', unique = false, useable = false, shouldClose = false, description = 'Ore to refine into sulfur' },
charcoal     = { name = 'charcoal', label = 'Charcoal', weight = 300, type = 'item', image = 'charcoal.png', unique = false, useable = false, shouldClose = false, description = 'Burnt from logs' },
sulfur       = { name = 'sulfur', label = 'Sulfur', weight = 500, type = 'item', image = 'sulfur.png', unique = false, useable = false, shouldClose = false, description = 'Refined sulfur' },
orange       = { name = 'orange', label = 'Orange', weight = 150, type = 'item', image = 'orange.png', unique = false, useable = false, shouldClose = false, description = 'Fresh from the tree' },
orange_juice = { name = 'orange_juice', label = 'Orange juice', weight = 400, type = 'item', image = 'orange_juice.png', unique = false, useable = false, shouldClose = false, description = 'Pressed from oranges' },
```

Put the pictures into `qb-inventory/html/images/`, named as in `image` (`log.png`). Farming's screens show them from there too. Restart the server afterwards: QBCore reads its items at the start.

QBCore with ox_inventory uses the ox_inventory entries above instead.

## ESX

The ESX default inventory keeps its items in the database. Its weights are small whole numbers (a player carries 24 by default):

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('axe', 'Axe', 2, 0, 1),
    ('pickaxe', 'Pickaxe', 3, 0, 1),
    ('log', 'Log', 2, 0, 1),
    ('stone', 'Stone', 1, 0, 1),
    ('iron_ore', 'Iron ore', 1, 0, 1),
    ('sulfur_ore', 'Sulfur ore', 1, 0, 1),
    ('charcoal', 'Charcoal', 1, 0, 1),
    ('iron', 'Iron', 1, 0, 1),
    ('steel', 'Steel', 1, 0, 1),
    ('sulfur', 'Sulfur', 1, 0, 1),
    ('orange', 'Orange', 1, 0, 1),
    ('orange_juice', 'Orange juice', 1, 0, 1);
```

With these weights, 2 logs (weight 4) become 3 charcoal (weight 3), so a round always fits. If you change the weights, keep every product of a recipe no heavier than the goods it is made of. Otherwise a player with full pockets cannot process: the product does not fit, the goods come back and the work stops.

ESX with ox_inventory uses the ox_inventory entries above instead.

## Other inventories

Add the twelve items the way your inventory documents it, without a use action.

## Marked money

A buyer who should pay in black money uses `pay = 'black'` in `routes.lua`. That is di_core's black money account: the `black_money` item on Qbox, marked bills on QBCore (the `markedbills` item, every bag carries its worth), the black money account on ESX. No extra item is needed for it.

A buyer can also pay with any other item (`pay = { item = 'marked_bills' }`), one item per unit of money. That item must exist in your inventory. Do not use QBCore's `markedbills` that way: the buyer would hand out one bag per dollar, and none of them would carry a worth. On QBCore, pay black money with `pay = 'black'`.

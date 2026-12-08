---
order: 4
---

# Items

The ready recipes use twelve items. Add the ones your inventory does not have before the first start, or change the names in `config.lua` to items you already have. About 15 seconds after the start, the server console names every item of the recipes your inventory does not know.

| Item | Name | Used for |
|------|------|----------|
| `steel` | Steel | Ingredient of every recipe but the bandage. |
| `iron` | Iron | Ingredient of the lockpick and the repair kit. |
| `plastic` | Plastic | Ingredient of the screwdriver set and the advanced lockpick. |
| `rubber` | Rubber | Ingredient of both repair kits. |
| `cloth` | Cloth | Ingredient of the bandage. |
| `lockpick` | Lockpick | Made at the workbench. Ingredient of the advanced lockpick. |
| `screwdriverset` | Screwdriver Set | Made at the workbench. Tool of the advanced lockpick and both repair kits. Not used up. |
| `bandage` | Bandage | Made at the workbench. |
| `advancedlockpick` | Advanced Lockpick | Made at the workbench. |
| `lockpick_blueprint` | Lockpick Blueprint | Blueprint of the advanced lockpick. Not used up. |
| `repairkit` | Repair Kit | Made at the mechanic bench. Ingredient of the advanced repair kit. |
| `advancedrepairkit` | Advanced Repair Kit | Made at the mechanic bench. |

The commented gang bench in `config.lua` adds three more: `workshop_key` (its key item), `pistol_blueprint` and `weapon_pistol`, see [Configuration](./configuration.md#the-example-gang-bench).

The script does not hand out ingredients, tools or blueprints. Sell them in a shop of your server, or let players find them. `steel` and `iron` are made in [D-I Farming](../farming/README.md) at the foundry, so the two scripts work as one chain.

Crafting only counts, takes and gives these items. Items that already have a use action on your server (`bandage`, `lockpick`, `repairkit`) keep it.

> [!NOTE]
> To claim an order, the player needs room for the whole product of the batch. An order that does not fit stays at the bench and waits until the player has made room.

## Pictures

The screen shows the pictures of your inventory (`Config.ImagePath = 'auto'`): those of ox_inventory, qs-inventory or qb-inventory, named after the item (`lockpick.png`). When none of them runs, it uses the `images/` folder of di_crafting: put a picture there for every item, named after it (`lockpick.png`). The folder ships empty, with a short README. Set your own path with `%s` for the item name, see [Configuration](./configuration.md#pictures). An item without a picture shows a box icon.

## ox_inventory

Qbox's ox_inventory already has ten of the twelve items. Only `cloth` and `lockpick_blueprint` are missing. In `ox_inventory/data/items.lua`:

```lua
['cloth'] = {
    label = 'Cloth',
    weight = 100,
},
['lockpick_blueprint'] = {
    label = 'Lockpick Blueprint',
    weight = 50,
    description = 'Unlocks the advanced lockpick at a workbench',
},
```

If your `items.lua` lacks others too, add them:

```lua
['steel'] = {
    label = 'Steel',
    weight = 100,
},
['iron'] = {
    label = 'Iron',
    weight = 100,
},
['plastic'] = {
    label = 'Plastic',
    weight = 100,
},
['rubber'] = {
    label = 'Rubber',
    weight = 100,
},
['lockpick'] = {
    label = 'Lockpick',
    weight = 160,
},
['screwdriverset'] = {
    label = 'Screwdriver Set',
    weight = 500,
},
['bandage'] = {
    label = 'Bandage',
    weight = 115,
},
['advancedlockpick'] = {
    label = 'Advanced Lockpick',
    weight = 500,
},
['repairkit'] = {
    label = 'Repair Kit',
    weight = 2500,
},
['advancedrepairkit'] = {
    label = 'Advanced Repair Kit',
    weight = 4000,
},
```

D-I Farming's entries for `steel` and `iron` are heavier (1000 each). Keep one entry per name: the one you already have.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
steel              = { name = 'steel', label = 'Steel', weight = 100, type = 'item', image = 'steel.png', unique = false, useable = false, shouldClose = false, description = 'A bar of steel' },
iron               = { name = 'iron', label = 'Iron', weight = 100, type = 'item', image = 'iron.png', unique = false, useable = false, shouldClose = false, description = 'A bar of iron' },
plastic            = { name = 'plastic', label = 'Plastic', weight = 100, type = 'item', image = 'plastic.png', unique = false, useable = false, shouldClose = false, description = 'Plastic for crafting' },
rubber             = { name = 'rubber', label = 'Rubber', weight = 100, type = 'item', image = 'rubber.png', unique = false, useable = false, shouldClose = false, description = 'Rubber for crafting' },
cloth              = { name = 'cloth', label = 'Cloth', weight = 100, type = 'item', image = 'cloth.png', unique = false, useable = false, shouldClose = false, description = 'A piece of cloth' },
lockpick           = { name = 'lockpick', label = 'Lockpick', weight = 160, type = 'item', image = 'lockpick.png', unique = false, useable = false, shouldClose = false, description = 'Opens simple locks' },
screwdriverset     = { name = 'screwdriverset', label = 'Screwdriver Set', weight = 500, type = 'item', image = 'screwdriverset.png', unique = false, useable = false, shouldClose = false, description = 'The tool for finer work' },
bandage            = { name = 'bandage', label = 'Bandage', weight = 115, type = 'item', image = 'bandage.png', unique = false, useable = false, shouldClose = false, description = 'Stops the bleeding' },
advancedlockpick   = { name = 'advancedlockpick', label = 'Advanced Lockpick', weight = 500, type = 'item', image = 'advancedlockpick.png', unique = false, useable = false, shouldClose = false, description = 'For the harder locks' },
lockpick_blueprint = { name = 'lockpick_blueprint', label = 'Lockpick Blueprint', weight = 50, type = 'item', image = 'lockpick_blueprint.png', unique = false, useable = false, shouldClose = false, description = 'Unlocks the advanced lockpick at a workbench' },
repairkit          = { name = 'repairkit', label = 'Repair Kit', weight = 2500, type = 'item', image = 'repairkit.png', unique = false, useable = false, shouldClose = false, description = 'Gets a damaged vehicle going again' },
advancedrepairkit  = { name = 'advancedrepairkit', label = 'Advanced Repair Kit', weight = 4000, type = 'item', image = 'advancedrepairkit.png', unique = false, useable = false, shouldClose = false, description = 'Repairs the engine and the body' },
```

Your `items.lua` may already hold some of these names. Keep your entry then and leave ours out, above all for items another script uses (a lockpick for your vehicle keys, a bandage for your medical script).

## QBCore

QBCore's `qb-core/shared/items.lua` already has ten of the twelve items. Only `cloth` and `lockpick_blueprint` are missing. Add them to the table `QBCore.Shared.Items`:

```lua
cloth              = { name = 'cloth', label = 'Cloth', weight = 100, type = 'item', image = 'cloth.png', unique = false, useable = false, shouldClose = false, description = 'A piece of cloth' },
lockpick_blueprint = { name = 'lockpick_blueprint', label = 'Lockpick Blueprint', weight = 50, type = 'item', image = 'lockpick_blueprint.png', unique = false, useable = false, shouldClose = false, description = 'Unlocks the advanced lockpick at a workbench' },
```

Put their pictures into `qb-inventory/html/images/` (`cloth.png`, `lockpick_blueprint.png`). The other ten come with pictures. The screen takes each picture from the item's `image` field. Restart the server afterwards: QBCore reads its items at the start.

QBCore with ox_inventory uses the ox_inventory entries above instead.

## ESX

The ESX default inventory keeps its items in the database. Its weights are small whole numbers (a player carries 24 by default). `INSERT IGNORE` skips every name your table already has:

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('steel', 'Steel', 1, 0, 1),
    ('iron', 'Iron', 1, 0, 1),
    ('plastic', 'Plastic', 1, 0, 1),
    ('rubber', 'Rubber', 1, 0, 1),
    ('cloth', 'Cloth', 1, 0, 1),
    ('lockpick', 'Lockpick', 1, 0, 1),
    ('screwdriverset', 'Screwdriver Set', 1, 0, 1),
    ('bandage', 'Bandage', 1, 0, 1),
    ('advancedlockpick', 'Advanced Lockpick', 1, 0, 1),
    ('lockpick_blueprint', 'Lockpick Blueprint', 1, 0, 1),
    ('repairkit', 'Repair Kit', 3, 0, 1),
    ('advancedrepairkit', 'Advanced Repair Kit', 4, 0, 1);
```

Restart the server afterwards: ESX reads its items at the start. ESX with ox_inventory uses the ox_inventory entries above instead.

## Other inventories

Add the twelve items the way your inventory documents it.

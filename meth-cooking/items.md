---
order: 2
---

# Items

Meth Cooking works with items of your inventory: the lab kit, the ingredients, the gas, a gas mask, the tray a batch gives and the bags it is packed into. Create them once, with the names below or with your own. All of them are made-up names of a game.

## The items

| Item | Label | Used for | Usable |
|------|-------|----------|--------|
| `lab_kit` | Lab Kit | Set up once in a vehicle, makes it a lab | yes |
| `lab_base` | Ashroot Base | Ingredient: 2 per batch, goes in at the first step | no |
| `lab_solvent` | Greywater Solvent | Ingredient: 1 per batch | no |
| `lab_reagent` | Ember Reagent | Ingredient: 1 per batch | no |
| `lab_salt` | Tarn Salt | Ingredient: 1 per batch, goes in at the last step | no |
| `lab_gas` | Gas Bottle | The burner's gas: 1 per batch | no |
| `gas_mask` | Gas Mask | Protects from the fumes while it is carried, not used up | no |
| `meth_tray_low` | Crystal Tray (low grade) | A batch below 50 % purity | yes |
| `meth_tray_mid` | Crystal Tray (mid grade) | A batch from 50 % purity | yes |
| `meth_tray_high` | Crystal Tray (high grade) | A batch from 80 % purity | yes |
| `plastic_bag` | Plastic Bag | Packing: 1 tray and 10 bags make 10 packed bags | no |
| `meth_bag_low` | Crystal Bag (low grade) | Packed, sold to the buyers | no |
| `meth_bag_mid` | Crystal Bag (mid grade) | Packed, sold to the buyers | no |
| `meth_bag_high` | Crystal Bag (high grade) | Packed, sold to the buyers | no |

"Usable" means the player uses it from the inventory: the kit to set a lab up, a tray to pack it. The script registers those with your framework on its own: you only create the items.

Every name is set in `config.lua`. If your server already has a plastic bag, a gas bottle or a gas mask, put that item's name into the config and leave the one above out. See [Configuration](./configuration.md).

Two more items exist only with certain settings:

| Item | Label | When |
|------|-------|------|
| `meth_tray`, `meth_bag` | Crystal Tray, Crystal Bag | With `Config.Purity.metadata = true` (ox_inventory): one tray item and one bag item carry the purity, and the six graded items above are not needed. See [Purity on the item](#purity-on-the-item). |
| `marked_bills` | Marked Bills | Only when the buyers pay with an item (`Config.Buyers.item`). Not on QBCore, see [QBCore](#qbcore). |

About 15 seconds after the start, the server console names every item the config uses that your inventory does not know.

> [!NOTE]
> The script ships no item pictures. Add your own images under the item names, the way your inventory documents it.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['lab_kit'] = {
    label = 'Lab Kit',
    weight = 8000,
    stack = false,
    close = true,
    description = 'Burner, glassware and hoses. Fits into the back of a camper.',
},
['lab_base'] = {
    label = 'Ashroot Base',
    weight = 500,
    stack = true,
    close = true,
    description = 'A grey powder. The start of every batch.',
},
['lab_solvent'] = {
    label = 'Greywater Solvent',
    weight = 800,
    stack = true,
    close = true,
    description = 'A canister of cloudy liquid.',
},
['lab_reagent'] = {
    label = 'Ember Reagent',
    weight = 300,
    stack = true,
    close = true,
    description = 'Glows faintly. Keep it away from heat until it is time.',
},
['lab_salt'] = {
    label = 'Tarn Salt',
    weight = 300,
    stack = true,
    close = true,
    description = 'Makes the crystals form.',
},
['lab_gas'] = {
    label = 'Gas Bottle',
    weight = 2000,
    stack = true,
    close = true,
    description = 'Enough gas for one batch.',
},
['gas_mask'] = {
    label = 'Gas Mask',
    weight = 600,
    stack = false,
    close = true,
    description = 'Keeps the fumes of a lab out.',
},
['meth_tray_low'] = {
    label = 'Crystal Tray (low grade)',
    weight = 1000,
    stack = true,
    close = true,
    description = 'A cloudy batch. Break it up and pack it.',
},
['meth_tray_mid'] = {
    label = 'Crystal Tray (mid grade)',
    weight = 1000,
    stack = true,
    close = true,
    description = 'A decent batch. Break it up and pack it.',
},
['meth_tray_high'] = {
    label = 'Crystal Tray (high grade)',
    weight = 1000,
    stack = true,
    close = true,
    description = 'A clear batch. Break it up and pack it.',
},
['plastic_bag'] = {
    label = 'Plastic Bag',
    weight = 5,
    stack = true,
    close = true,
    description = 'An empty bag.',
},
['meth_bag_low'] = {
    label = 'Crystal Bag (low grade)',
    weight = 100,
    stack = true,
    close = true,
    description = 'Packed and ready to sell.',
},
['meth_bag_mid'] = {
    label = 'Crystal Bag (mid grade)',
    weight = 100,
    stack = true,
    close = true,
    description = 'Packed and ready to sell.',
},
['meth_bag_high'] = {
    label = 'Crystal Bag (high grade)',
    weight = 100,
    stack = true,
    close = true,
    description = 'Packed and ready to sell.',
},
```

> [!IMPORTANT]
> Do not give these items a `client` or `server` block in ox_inventory. The use must reach the framework, where Meth Cooking registers it.

### Purity on the item

With ox_inventory, the purity of a batch can be written on the tray and on the bags:

```lua
Config.Purity.metadata = true
```

A batch then gives the plain item `meth_tray` with `purity` (rounded to `Config.Purity.step`) and a `description` such as `Purity: 85 %`, which ox_inventory shows on the item. Packing hands the purity on to `meth_bag`, and the buyers pay by it. Items of different purity do not stack. Add these two items instead of the six graded ones:

```lua
['meth_tray'] = {
    label = 'Crystal Tray',
    weight = 1000,
    stack = true,
    close = true,
    description = 'Break it up and pack it.',
},
['meth_bag'] = {
    label = 'Crystal Bag',
    weight = 100,
    stack = true,
    close = true,
    description = 'Packed and ready to sell.',
},
```

With any other inventory the setting is ignored, the three grades are used, and the console says so at the start.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
lab_kit = { name = 'lab_kit', label = 'Lab Kit', weight = 8000, type = 'item', image = 'lab_kit.png', unique = true, useable = true, shouldClose = true, description = 'Burner, glassware and hoses. Fits into the back of a camper.' },
lab_base = { name = 'lab_base', label = 'Ashroot Base', weight = 500, type = 'item', image = 'lab_base.png', unique = false, useable = false, shouldClose = true, description = 'A grey powder. The start of every batch.' },
lab_solvent = { name = 'lab_solvent', label = 'Greywater Solvent', weight = 800, type = 'item', image = 'lab_solvent.png', unique = false, useable = false, shouldClose = true, description = 'A canister of cloudy liquid.' },
lab_reagent = { name = 'lab_reagent', label = 'Ember Reagent', weight = 300, type = 'item', image = 'lab_reagent.png', unique = false, useable = false, shouldClose = true, description = 'Glows faintly. Keep it away from heat until it is time.' },
lab_salt = { name = 'lab_salt', label = 'Tarn Salt', weight = 300, type = 'item', image = 'lab_salt.png', unique = false, useable = false, shouldClose = true, description = 'Makes the crystals form.' },
lab_gas = { name = 'lab_gas', label = 'Gas Bottle', weight = 2000, type = 'item', image = 'lab_gas.png', unique = false, useable = false, shouldClose = true, description = 'Enough gas for one batch.' },
gas_mask = { name = 'gas_mask', label = 'Gas Mask', weight = 600, type = 'item', image = 'gas_mask.png', unique = true, useable = false, shouldClose = true, description = 'Keeps the fumes of a lab out.' },
meth_tray_low = { name = 'meth_tray_low', label = 'Crystal Tray (low grade)', weight = 1000, type = 'item', image = 'meth_tray_low.png', unique = false, useable = true, shouldClose = true, description = 'A cloudy batch. Break it up and pack it.' },
meth_tray_mid = { name = 'meth_tray_mid', label = 'Crystal Tray (mid grade)', weight = 1000, type = 'item', image = 'meth_tray_mid.png', unique = false, useable = true, shouldClose = true, description = 'A decent batch. Break it up and pack it.' },
meth_tray_high = { name = 'meth_tray_high', label = 'Crystal Tray (high grade)', weight = 1000, type = 'item', image = 'meth_tray_high.png', unique = false, useable = true, shouldClose = true, description = 'A clear batch. Break it up and pack it.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastic Bag', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'An empty bag.' },
meth_bag_low = { name = 'meth_bag_low', label = 'Crystal Bag (low grade)', weight = 100, type = 'item', image = 'meth_bag_low.png', unique = false, useable = false, shouldClose = true, description = 'Packed and ready to sell.' },
meth_bag_mid = { name = 'meth_bag_mid', label = 'Crystal Bag (mid grade)', weight = 100, type = 'item', image = 'meth_bag_mid.png', unique = false, useable = false, shouldClose = true, description = 'Packed and ready to sell.' },
meth_bag_high = { name = 'meth_bag_high', label = 'Crystal Bag (high grade)', weight = 100, type = 'item', image = 'meth_bag_high.png', unique = false, useable = false, shouldClose = true, description = 'Packed and ready to sell.' },
```

## QBCore

QBCore ships none of these items. Add them to the table `QBCore.Shared.Items` in `qb-core/shared/items.lua`:

```lua
lab_kit = { name = 'lab_kit', label = 'Lab Kit', weight = 8000, type = 'item', image = 'lab_kit.png', unique = true, useable = true, shouldClose = true, description = 'Burner, glassware and hoses. Fits into the back of a camper.' },
lab_base = { name = 'lab_base', label = 'Ashroot Base', weight = 500, type = 'item', image = 'lab_base.png', unique = false, useable = false, shouldClose = true, description = 'A grey powder. The start of every batch.' },
lab_solvent = { name = 'lab_solvent', label = 'Greywater Solvent', weight = 800, type = 'item', image = 'lab_solvent.png', unique = false, useable = false, shouldClose = true, description = 'A canister of cloudy liquid.' },
lab_reagent = { name = 'lab_reagent', label = 'Ember Reagent', weight = 300, type = 'item', image = 'lab_reagent.png', unique = false, useable = false, shouldClose = true, description = 'Glows faintly. Keep it away from heat until it is time.' },
lab_salt = { name = 'lab_salt', label = 'Tarn Salt', weight = 300, type = 'item', image = 'lab_salt.png', unique = false, useable = false, shouldClose = true, description = 'Makes the crystals form.' },
lab_gas = { name = 'lab_gas', label = 'Gas Bottle', weight = 2000, type = 'item', image = 'lab_gas.png', unique = false, useable = false, shouldClose = true, description = 'Enough gas for one batch.' },
gas_mask = { name = 'gas_mask', label = 'Gas Mask', weight = 600, type = 'item', image = 'gas_mask.png', unique = true, useable = false, shouldClose = true, description = 'Keeps the fumes of a lab out.' },
meth_tray_low = { name = 'meth_tray_low', label = 'Crystal Tray (low grade)', weight = 1000, type = 'item', image = 'meth_tray_low.png', unique = false, useable = true, shouldClose = true, description = 'A cloudy batch. Break it up and pack it.' },
meth_tray_mid = { name = 'meth_tray_mid', label = 'Crystal Tray (mid grade)', weight = 1000, type = 'item', image = 'meth_tray_mid.png', unique = false, useable = true, shouldClose = true, description = 'A decent batch. Break it up and pack it.' },
meth_tray_high = { name = 'meth_tray_high', label = 'Crystal Tray (high grade)', weight = 1000, type = 'item', image = 'meth_tray_high.png', unique = false, useable = true, shouldClose = true, description = 'A clear batch. Break it up and pack it.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastic Bag', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'An empty bag.' },
meth_bag_low = { name = 'meth_bag_low', label = 'Crystal Bag (low grade)', weight = 100, type = 'item', image = 'meth_bag_low.png', unique = false, useable = false, shouldClose = true, description = 'Packed and ready to sell.' },
meth_bag_mid = { name = 'meth_bag_mid', label = 'Crystal Bag (mid grade)', weight = 100, type = 'item', image = 'meth_bag_mid.png', unique = false, useable = false, shouldClose = true, description = 'Packed and ready to sell.' },
meth_bag_high = { name = 'meth_bag_high', label = 'Crystal Bag (high grade)', weight = 100, type = 'item', image = 'meth_bag_high.png', unique = false, useable = false, shouldClose = true, description = 'Packed and ready to sell.' },
```

Put the pictures into `qb-inventory/html/images/`, named as in `image` (`lab_kit.png`). Restart the server afterwards: QBCore reads its items at the start. QBCore with ox_inventory uses the ox_inventory entries above instead.

Buyers who pay in black money on QBCore: keep `Config.Buyers.item = false` and set `account = 'black'`. di_core pays that account in QBCore's marked bills (`markedbills`). Do not set `item = 'markedbills'`: the buyer would hand out one bag per dollar, and none of them would carry a worth.

## ESX default inventory

In your database:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('lab_kit', 'Lab Kit', 8, 0, 1),
    ('lab_base', 'Ashroot Base', 1, 0, 1),
    ('lab_solvent', 'Greywater Solvent', 1, 0, 1),
    ('lab_reagent', 'Ember Reagent', 1, 0, 1),
    ('lab_salt', 'Tarn Salt', 1, 0, 1),
    ('lab_gas', 'Gas Bottle', 2, 0, 1),
    ('gas_mask', 'Gas Mask', 1, 0, 1),
    ('meth_tray_low', 'Crystal Tray (low grade)', 1, 0, 1),
    ('meth_tray_mid', 'Crystal Tray (mid grade)', 1, 0, 1),
    ('meth_tray_high', 'Crystal Tray (high grade)', 1, 0, 1),
    ('plastic_bag', 'Plastic Bag', 1, 0, 1),
    ('meth_bag_low', 'Crystal Bag (low grade)', 1, 0, 1),
    ('meth_bag_mid', 'Crystal Bag (mid grade)', 1, 0, 1),
    ('meth_bag_high', 'Crystal Bag (high grade)', 1, 0, 1);
```

Restart the server afterwards: ESX reads its items at the start.

## Other inventories and standalone

Add the items the way your inventory documents it, without a use action of their own.

On standalone, di_core has no framework that registers usable items. Either fill the `registerUsableItem` hook in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md#usable-items)), or call the export from your inventory's own use action:

```lua
-- Server: uses an item of the script for a player. True when the item is one of the script's.
exports.di_methlab:UseItem(source, 'lab_kit')
exports.di_methlab:UseItem(source, 'meth_tray_high')
```

## Where the ingredients come from

The script only uses the items. Where players get the kit, the ingredients, the gas and the bags is up to your server, and it decides how hard a batch is to come by. Three common ways, which can be mixed:

### A shop

A shop that sells the parts nobody would ask about. With [Item Shop](../item-shop/README.md) (`di_shops`), one more entry in `shops.lua`:

```lua
FarmSupply = {
    name = 'Farm Supply',
    blip = false,
    inventory = {
        { name = 'lab_solvent', price = 180 },
        { name = 'lab_gas', price = 250 },
        { name = 'plastic_bag', price = 2 },
        { name = 'gas_mask', price = 900 },
    },
    locations = {
        vec3(2748.0, 3473.0, 55.67),
    },
},
```

The format is the one of ox_inventory's `data/shops.lua`, so the same entry works there.

### A route

Ingredients that have to be gathered and processed first. With [Farming](../farming/README.md) (`di_farming`), one more route in `routes.lua`: a field where the base is picked and a worker who boils salt out of stone.

```lua
ashroot = {
    label = 'Ashroot field',
    spots = {
        {
            label = 'Ashroot',
            tool = false,
            style = 'pick',
            gives = { { item = 'lab_base', min = 1, max = 2 } },
            stock = 12,
            seconds = 5,
            respawn = { 10, 15 },
            model = false,
            points = {
                vec3(2220.0, 5577.0, 53.8),
                vec3(2226.5, 5581.2, 53.9),
            },
        },
    },
    workers = {
        {
            label = 'Salt boiler',
            ped = 'a_m_m_hillbilly_01',
            coords = vec4(1392.5, 3606.7, 38.94, 200.0),
            recipes = {
                { needs = { { item = 'stone', amount = 3 } }, gives = { item = 'lab_salt', amount = 1 }, seconds = 8 },
            },
        },
    },
},
```

The coordinates are examples: put the points where your map has a fitting place.

### Loot, jobs and other scripts

The reagent and the kit are good candidates for something rare: loot from a robbery, a reward of a gang mission, a dealer of your own. Any script that hands out items can do it, for example on the server:

```lua
DI.AddItem(source, 'lab_reagent', 1)
```

## Giving out the items for a test

Give them to yourself with your inventory's give command, for example on ox_inventory:

```bash
/giveitem 1 lab_kit 1
/giveitem 1 lab_base 2
/giveitem 1 lab_solvent 1
/giveitem 1 lab_reagent 1
/giveitem 1 lab_salt 1
/giveitem 1 lab_gas 1
/giveitem 1 plastic_bag 10
```

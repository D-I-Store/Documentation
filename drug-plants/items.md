---
order: 2
---

# Items

Drug Plants works with items of your inventory: seeds, water, fertiliser, a harvest tool, the harvest itself and what it is packed into. Create them once, with the names below or with your own.

## The items

| Item | Label | Used for | Usable |
|------|-------|----------|--------|
| `seed_meadow_green` | Meadow Green Seed | Plants a Meadow Green plant | yes |
| `seed_harbour_blue` | Harbour Blue Seed | Plants a Harbour Blue plant | yes |
| `seed_amber_field` | Amber Field Seed | Plants an Amber Field plant | yes |
| `seed_citrus_hill` | Citrus Hill Seed | Plants a Citrus Hill plant | yes |
| `seed_dusk_violet` | Dusk Violet Seed | Plants a Dusk Violet plant | yes |
| `plant_water` | Watering Can | One watering, used up | yes |
| `plant_fertilizer` | Fertiliser | One dose, used up | yes |
| `plant_pot` | Plant Pot | Only with `Config.Planting.pot.required = true` | no |
| `garden_shears` | Garden Shears | The harvest tool, not used up | no |
| `weed_bud` | Bud | What the five strains give | no |
| `plastic_bag` | Plastic Bag | Packing: 5 buds and 1 bag make 1 packed bag | no |
| `weed_bag` | Packed Bag | The packed harvest, sold to the buyers | no |
| `packing_table` | Packing Table | Packs wherever the player stands, not used up | yes |

"Usable" means the player uses it from the inventory. The script registers those with your framework on its own: you only create the items.

Every name is set in `config.lua`. If your server already has a water bottle, a plastic bag or a pair of scissors, put that item's name into the config and leave the one above out. See [Configuration](./configuration.md).

About 15 seconds after the start, the server console names every item the config uses that your inventory does not know.

> [!NOTE]
> The script ships no item pictures. Add your own images under the item names, the way your inventory documents it.

## ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['seed_meadow_green'] = {
    label = 'Meadow Green Seed',
    weight = 10,
    stack = true,
    close = true,
    description = 'Plant it on soil and keep it watered.',
},
['seed_harbour_blue'] = {
    label = 'Harbour Blue Seed',
    weight = 10,
    stack = true,
    close = true,
    description = 'Plant it on soil and keep it watered.',
},
['seed_amber_field'] = {
    label = 'Amber Field Seed',
    weight = 10,
    stack = true,
    close = true,
    description = 'Plant it on soil and keep it watered.',
},
['seed_citrus_hill'] = {
    label = 'Citrus Hill Seed',
    weight = 10,
    stack = true,
    close = true,
    description = 'Plant it on soil and keep it watered.',
},
['seed_dusk_violet'] = {
    label = 'Dusk Violet Seed',
    weight = 10,
    stack = true,
    close = true,
    description = 'Plant it on soil and keep it watered.',
},
['plant_water'] = {
    label = 'Watering Can',
    weight = 500,
    stack = true,
    close = true,
    description = 'Enough water for one plant.',
},
['plant_fertilizer'] = {
    label = 'Fertiliser',
    weight = 500,
    stack = true,
    close = true,
    description = 'Makes a plant grow faster for a while.',
},
['plant_pot'] = {
    label = 'Plant Pot',
    weight = 800,
    stack = true,
    close = true,
    description = 'A pot for one plant.',
},
['garden_shears'] = {
    label = 'Garden Shears',
    weight = 300,
    stack = true,
    close = true,
    description = 'For harvesting plants.',
},
['weed_bud'] = {
    label = 'Bud',
    weight = 10,
    stack = true,
    close = true,
    description = 'Freshly harvested.',
},
['plastic_bag'] = {
    label = 'Plastic Bag',
    weight = 5,
    stack = true,
    close = true,
    description = 'An empty bag.',
},
['weed_bag'] = {
    label = 'Packed Bag',
    weight = 60,
    stack = true,
    close = true,
    description = 'Five buds, packed and ready to sell.',
},
['packing_table'] = {
    label = 'Packing Table',
    weight = 5000,
    stack = false,
    close = true,
    description = 'Set it up anywhere to pack your harvest.',
},
```

> [!IMPORTANT]
> Do not give these items a `client` or `server` block in ox_inventory. The use must reach the framework, where Drug Plants registers it.

### Quality on the item

With ox_inventory, the quality of a plant can be written on the harvested item:

```lua
Config.Quality.metadata = true
```

A harvested bud then carries `quality` (rounded to `Config.Quality.step`), `strain` and a `description` such as `Meadow Green, quality 80 %`, which ox_inventory shows on the item. Items of different quality or strain do not stack. The packing recipes and the buyers count items by name, so they take every quality.

## qs-inventory

In `qs-inventory/shared/items.lua`:

```lua
seed_meadow_green = { name = 'seed_meadow_green', label = 'Meadow Green Seed', weight = 10, type = 'item', image = 'seed_meadow_green.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_harbour_blue = { name = 'seed_harbour_blue', label = 'Harbour Blue Seed', weight = 10, type = 'item', image = 'seed_harbour_blue.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_amber_field = { name = 'seed_amber_field', label = 'Amber Field Seed', weight = 10, type = 'item', image = 'seed_amber_field.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_citrus_hill = { name = 'seed_citrus_hill', label = 'Citrus Hill Seed', weight = 10, type = 'item', image = 'seed_citrus_hill.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_dusk_violet = { name = 'seed_dusk_violet', label = 'Dusk Violet Seed', weight = 10, type = 'item', image = 'seed_dusk_violet.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
plant_water = { name = 'plant_water', label = 'Watering Can', weight = 500, type = 'item', image = 'plant_water.png', unique = false, useable = true, shouldClose = true, description = 'Enough water for one plant.' },
plant_fertilizer = { name = 'plant_fertilizer', label = 'Fertiliser', weight = 500, type = 'item', image = 'plant_fertilizer.png', unique = false, useable = true, shouldClose = true, description = 'Makes a plant grow faster for a while.' },
plant_pot = { name = 'plant_pot', label = 'Plant Pot', weight = 800, type = 'item', image = 'plant_pot.png', unique = false, useable = false, shouldClose = true, description = 'A pot for one plant.' },
garden_shears = { name = 'garden_shears', label = 'Garden Shears', weight = 300, type = 'item', image = 'garden_shears.png', unique = false, useable = false, shouldClose = true, description = 'For harvesting plants.' },
weed_bud = { name = 'weed_bud', label = 'Bud', weight = 10, type = 'item', image = 'weed_bud.png', unique = false, useable = false, shouldClose = true, description = 'Freshly harvested.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastic Bag', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'An empty bag.' },
weed_bag = { name = 'weed_bag', label = 'Packed Bag', weight = 60, type = 'item', image = 'weed_bag.png', unique = false, useable = false, shouldClose = true, description = 'Five buds, packed and ready to sell.' },
packing_table = { name = 'packing_table', label = 'Packing Table', weight = 5000, type = 'item', image = 'packing_table.png', unique = true, useable = true, shouldClose = true, description = 'Set it up anywhere to pack your harvest.' },
```

## QBCore

QBCore ships none of these items. Add them to the table `QBCore.Shared.Items` in `qb-core/shared/items.lua`:

```lua
seed_meadow_green = { name = 'seed_meadow_green', label = 'Meadow Green Seed', weight = 10, type = 'item', image = 'seed_meadow_green.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_harbour_blue = { name = 'seed_harbour_blue', label = 'Harbour Blue Seed', weight = 10, type = 'item', image = 'seed_harbour_blue.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_amber_field = { name = 'seed_amber_field', label = 'Amber Field Seed', weight = 10, type = 'item', image = 'seed_amber_field.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_citrus_hill = { name = 'seed_citrus_hill', label = 'Citrus Hill Seed', weight = 10, type = 'item', image = 'seed_citrus_hill.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
seed_dusk_violet = { name = 'seed_dusk_violet', label = 'Dusk Violet Seed', weight = 10, type = 'item', image = 'seed_dusk_violet.png', unique = false, useable = true, shouldClose = true, description = 'Plant it on soil and keep it watered.' },
plant_water = { name = 'plant_water', label = 'Watering Can', weight = 500, type = 'item', image = 'plant_water.png', unique = false, useable = true, shouldClose = true, description = 'Enough water for one plant.' },
plant_fertilizer = { name = 'plant_fertilizer', label = 'Fertiliser', weight = 500, type = 'item', image = 'plant_fertilizer.png', unique = false, useable = true, shouldClose = true, description = 'Makes a plant grow faster for a while.' },
plant_pot = { name = 'plant_pot', label = 'Plant Pot', weight = 800, type = 'item', image = 'plant_pot.png', unique = false, useable = false, shouldClose = true, description = 'A pot for one plant.' },
garden_shears = { name = 'garden_shears', label = 'Garden Shears', weight = 300, type = 'item', image = 'garden_shears.png', unique = false, useable = false, shouldClose = true, description = 'For harvesting plants.' },
weed_bud = { name = 'weed_bud', label = 'Bud', weight = 10, type = 'item', image = 'weed_bud.png', unique = false, useable = false, shouldClose = true, description = 'Freshly harvested.' },
plastic_bag = { name = 'plastic_bag', label = 'Plastic Bag', weight = 5, type = 'item', image = 'plastic_bag.png', unique = false, useable = false, shouldClose = true, description = 'An empty bag.' },
weed_bag = { name = 'weed_bag', label = 'Packed Bag', weight = 60, type = 'item', image = 'weed_bag.png', unique = false, useable = false, shouldClose = true, description = 'Five buds, packed and ready to sell.' },
packing_table = { name = 'packing_table', label = 'Packing Table', weight = 5000, type = 'item', image = 'packing_table.png', unique = true, useable = true, shouldClose = true, description = 'Set it up anywhere to pack your harvest.' },
```

Put the pictures into `qb-inventory/html/images/`, named as in `image` (`weed_bud.png`). Restart the server afterwards: QBCore reads its items at the start.

Leave `Config.Quality.metadata` off with qb-inventory. It stacks items of the same name and keeps the data of the first one, so a bud would show the quality of an older harvest. With it on, the console warns once at the start:

```bash
[di_drugplants] Config.Quality.metadata is on, but qb-inventory keeps one quality per stack: buds of another quality join the first stack and take its quality, so the quality is not kept per bag. See the documentation (Drug plants, Configuration).
```

QBCore with ox_inventory uses the ox_inventory entries above instead.

## ESX default inventory

In your database:

```sql
INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('seed_meadow_green', 'Meadow Green Seed', 1, 0, 1),
    ('seed_harbour_blue', 'Harbour Blue Seed', 1, 0, 1),
    ('seed_amber_field', 'Amber Field Seed', 1, 0, 1),
    ('seed_citrus_hill', 'Citrus Hill Seed', 1, 0, 1),
    ('seed_dusk_violet', 'Dusk Violet Seed', 1, 0, 1),
    ('plant_water', 'Watering Can', 1, 0, 1),
    ('plant_fertilizer', 'Fertiliser', 1, 0, 1),
    ('plant_pot', 'Plant Pot', 1, 0, 1),
    ('garden_shears', 'Garden Shears', 1, 0, 1),
    ('weed_bud', 'Bud', 1, 0, 1),
    ('plastic_bag', 'Plastic Bag', 1, 0, 1),
    ('weed_bag', 'Packed Bag', 1, 0, 1),
    ('packing_table', 'Packing Table', 5, 0, 1);
```

Restart the server afterwards: ESX reads its items at the start.

## Other inventories and standalone

Add the items the way your inventory documents it, without a use action of their own.

On standalone, di_core has no framework that registers usable items. Either fill the `registerUsableItem` hook in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md#usable-items)), or call the export from your inventory's own use action:

```lua
-- Server: uses an item of the script for a player. True when the item is one of the script's.
exports.di_drugplants:UseItem(source, 'seed_meadow_green')
```

## Giving out the items

Where players get seeds, water and bags is up to your server: a shop, a job, loot. The script only uses the items. For a first test, give them to yourself with your inventory's give command, for example on ox_inventory:

```bash
/giveitem 1 seed_meadow_green 5
/giveitem 1 plant_water 5
/giveitem 1 garden_shears 1
```

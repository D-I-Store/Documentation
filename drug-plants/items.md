---
order: 2
---

# Items

Drug Plants works with items of your inventory: seeds, water, fertiliser, a harvest tool, the harvest itself and what it is packed into. You list them once in `Config.Items` in `config.lua`, and di_core registers them in your inventory when the script starts.

## Config.Items

Every entry is an item name with its data:

```lua
Config.Items = {
    plant_water = { label = 'Watering Can', weight = 500, description = 'Enough water for one plant.' },
    plant_fertilizer = { label = 'Fertiliser', weight = 500, description = 'Makes a plant grow faster for a while.' },
    plant_pot = { label = 'Plant Pot', weight = 800, description = 'A pot for one plant.' },
    garden_shears = { label = 'Garden Shears', weight = 300, description = 'For harvesting plants.' },
    packing_table = { label = 'Packing Table', weight = 5000, stack = false, description = 'Set it up anywhere to pack your harvest.' },
    -- seed_green_leaf = { label = 'Green Leaf Seed', weight = 10, usable = true, description = 'Plant it on soil and keep it watered.' },
    -- green_leaf = { label = 'Green Leaf', weight = 10, description = 'Freshly harvested.' },
    -- plastic_bag = { label = 'Plastic Bag', weight = 5, description = 'An empty bag.' },
    -- green_leaf_pack = { label = 'Green Leaf Pack', weight = 60, description = 'Five pieces, packed and ready to sell.' },
}
```

| Field | Meaning |
|-------|---------|
| `label` | The name in the inventory. |
| `weight` | Grams. |
| `description` | Optional: the text under the name. |
| `stack` | Optional, `true` by default: many in one slot. |
| `close` | Optional, `true` by default: using it closes the inventory. |
| `image` | Optional: the file name of the picture, by default the item name and `.png`. |
| `usable` | Optional. The script sets it on its own for the seeds, the water, the fertiliser and the packing table, so they get "Use" in the inventory. |
| `separate` | Optional. The script sets `{ 'potency', 'strain' }` on its own for the harvest of every strain and the output of every recipe, so players cannot drag stacks of another potency or strain together. On qs-inventory this is not enforced: it has no hook to refuse it. |

The five supplies are ready: the settings name them (`Config.Water.item`, `Config.Fertilizer.item`, `Config.Planting.pot.item`, `Config.Harvest.tool`, `Config.Packing.table.item`). The items of your content are yours to add: the seed and the harvest of every strain, the inputs and outputs of your packing recipes and what your buyers take. The commented lines are the items of the example strain in [Configuration](./configuration.md#strains).

An item your server already has needs no entry: put its name into the config instead (for example a water bottle as `Config.Water.item`). A name your inventory already knows is never changed.

## How the items get into your inventory

| Inventory | What di_core does | Usable |
|-----------|-------------------|--------|
| di_inventory | Adds them. | at once |
| qb-inventory (QBCore) | Adds them to `QBCore.Shared.Items`. | at once |
| ESX default inventory, ox_inventory on ESX | Writes one row per item into the SQL table `items` (never changes a row). | after the next server restart |
| ox_inventory on Qbox, QBCore or standalone, qs-inventory | Prints the entries to paste, with the file they belong in. | once you add them and restart |

di_core names the case in the console. On ESX, for example:

```bash
[di_core] di_drugplants: items written to the ESX items table, usable after the next server restart: garden_shears, packing_table, plant_fertilizer, plant_pot, plant_water
```

With ox_inventory on Qbox, the console prints a block for `ox_inventory/data/items.lua`. Paste it there and restart the server. Each item is printed once per start.

About 15 seconds after the start, the console also names every item the config uses that is neither in your inventory nor in `Config.Items`:

```bash
[di_drugplants] these items are used in config.lua, but are neither in your inventory nor in Config.Items: plastic_bag. Add them to Config.Items (Drug Plants, Items).
```

> [!IMPORTANT]
> With ox_inventory, do not give these items a `server` block, or a `client` block with an `event` or `export`. The use must reach the framework, where Drug Plants registers it. A `client = { image = ... }` that di_core prints for an entry with its own `image` is fine.

## Quality on the item

With `Config.Quality.metadata = true` (the default), a harvested item carries the plant's quality as its potency:

| Data | Example |
|------|---------|
| `potency` | `80`, the quality rounded to `Config.Quality.step` |
| `strain` | `green_leaf`, the strain's key |
| `description` | `Green Leaf, quality 80 %`, the text with the strain's name |

The potency has its own key because `quality` is the durability of qb-inventory and qs-inventory: a bud of 0 % would show as broken there. The strain is stored by its key, so renaming a strain or changing the language keeps its items in one stack.

Packing passes it on: the packed item takes the potency and the strain of what it is made of. Items of the same potency and strain are taken together, the best ones first, and the packed item gets their average potency. A harvest item without a potency (one made before 1.1, or by a hook that writes none) counts at `Config.Quality.unknown` (50 by default). If no input carries a potency, the packed item is plain. If the packed item does not fit, the inputs come back with all the data they had.

Items made before 1.1 carry `quality` and the strain's name. On ox_inventory and di_inventory, packing reads them as potency and strain. On qb-inventory and qs-inventory, `quality` is the durability, so those items count as plain.

This works through di_core on every inventory that keeps item data:

| Inventory | Potency on the item |
|-----------|---------------------|
| di_inventory, ox_inventory | Yes. Items of another potency or strain get a slot of their own. |
| qs-inventory | Yes, in `info`. Items of another potency or strain get a slot of their own, and packing takes exactly the items it counted. Players can still drag stacks of another potency or strain together by hand: qs-inventory has no hook to refuse it. |
| qb-inventory (QBCore) | Yes, in `info`. Items of another potency or strain get a slot of their own, packing takes exactly the items it counted, and di_core refuses dragging a stack onto one of another potency or strain. qb-inventory shows the description of the item in `QBCore.Shared.Items`, not the one with the potency. |
| ESX default inventory | No: it keeps no item data. The items are plain, and everything else works the same. |

A larger `Config.Quality.step` means fewer stacks: at `10` a strain makes up to 11, at `25` up to 5.

The buyers count items by name, so they take every potency at the same price. To write other data on the harvest, use the hook `Open.GetHarvestMetadata`, see [Customization](./customization.md#server-hooks).

## Pictures

The plant card shows the picture of the harvest tool next to the hint "Harvesting needs". It comes from your inventory through di_core: di_inventory's own path, ox_inventory's `web/images/`, the `image` of the qb-core item in `qb-inventory/html/images/` or qs-inventory's `html/images/`. The ESX default inventory has no pictures: the card then shows the text alone.

> [!NOTE]
> The script ships no item pictures. Add your own images under the item names (or the `image` of the entry), the way your inventory documents it.

## Other inventories and standalone

Add the items the way your inventory documents it, without a use action of their own.

On standalone, di_core has no framework that registers usable items. Either fill the `registerUsableItem` hook in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md#usable-items)), or call the export from your inventory's own use action:

```lua
-- Server: uses an item of the script for a player. True when the item is one of the script's.
exports.di_drugplants:UseItem(source, 'seed_green_leaf')
```

## Giving out the items

Where players get seeds, water and bags is up to your server: a shop, a job, loot. The script only uses the items. For a first test, give them to yourself with your inventory's give command, for example on ox_inventory:

```bash
/giveitem 1 seed_green_leaf 5
/giveitem 1 plant_water 5
/giveitem 1 garden_shears 1
```

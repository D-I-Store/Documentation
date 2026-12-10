---
order: 2
---

# Items

Meth Cooking works with items of your inventory: the lab kit, the ingredients, the gas, a gas mask, the tray a batch gives and the bags it is packed into. You list them once in `Config.Items` in `config.lua`, and di_core registers them in your inventory at every start. All of them are made-up names of a game.

## Config.Items

As shipped, `Config.Items` holds the two items the settings name: the lab kit (`Config.Lab.kit`) and the gas mask (`Config.Fumes.mask`). The items of the example recipe are there as well, commented out: remove the `-- ` in front of them together with the recipe.

```lua
Config.Items = {
    lab_kit  = { label = 'Lab Kit',  weight = 8000, stack = false, usable = true, description = 'Burner, glassware and hoses. Fits into the back of a camper.' },
    gas_mask = { label = 'Gas Mask', weight = 600,  stack = false, description = 'Keeps the fumes of a lab out.' },
    -- lab_base    = { label = 'Ashroot Base',      weight = 500,  description = 'A grey powder. The start of every batch.' },
    -- lab_solvent = { label = 'Greywater Solvent', weight = 800,  description = 'A canister of cloudy liquid.' },
    -- lab_reagent = { label = 'Ember Reagent',     weight = 300,  description = 'Glows faintly. Keep it away from heat until it is time.' },
    -- lab_salt    = { label = 'Tarn Salt',         weight = 300,  description = 'Makes the crystals form.' },
    -- lab_gas     = { label = 'Gas Bottle',        weight = 2000, description = 'Enough gas for one batch.' },
    -- meth_tray   = { label = 'Crystal Tray',      weight = 1000, usable = true, description = 'A finished batch. Use it with plastic bags to pack it.' },
    -- plastic_bag = { label = 'Plastic Bag',       weight = 5,    description = 'An empty bag.' },
    -- meth_bag    = { label = 'Crystal Bag',       weight = 100,  description = 'Packed and ready to sell.' },
}
```

| Field | Meaning |
|-------|---------|
| `label` | The name in the inventory. |
| `weight` | Grams. |
| `description` | Optional. |
| `stack` | Optional, default `true`. |
| `image` | Optional: the picture's file name. Default: the item name plus `.png`. |
| `usable` | `true` for an item the player uses from the inventory: the kit, and every tray of a packing recipe. The script sets it on its own where you leave it out. On QBCore it shows the "Use" button. |

Every item a recipe, a packing recipe or a buyer uses belongs into this list. If your server already has a plastic bag, a gas bottle or a gas mask, put that item's name into the config instead and leave the entry out: an item your inventory has already is never changed.

## How your inventory gets them

At the start the script hands `Config.Items` to di_core (`DI.RegisterItems`). What happens depends on the inventory:

| Inventory | What happens | Usable |
|-----------|--------------|--------|
| di_inventory | The items are added. | at once |
| qb-inventory (QBCore) | qb-core adds them to `QBCore.Shared.Items`. | at once |
| ESX default inventory, ox_inventory on ESX | di_core writes them into the SQL table `items`. | after the next server restart |
| ox_inventory on Qbox, QBCore or standalone | The console prints a block for `ox_inventory/data/items.lua`. Paste it there. | after the next server restart |
| qs-inventory | The console prints a block for `qs-inventory/shared/items.lua`. Paste it there. | after the next server restart |

di_core prints one line per case, for example:

```bash
[di_core] di_methlab: items written to the ESX items table, usable after the next server restart: gas_mask, lab_kit
```

An item the config uses (an ingredient, a tray, a bag) that is neither in your inventory nor in `Config.Items` is named once, about 15 seconds after the start. With the grades, a missing tray or bag is named by its plain item, followed by its grades in brackets: one entry of the plain item in `Config.Items` makes all of them.

```bash
[di_methlab] these items are not in your inventory yet and not in Config.Items: plastic_bag. Add them to Config.Items in config.lua (the documentation has ready entries).
```

The script works with the items that exist meanwhile: the kit can be set up as soon as your inventory knows it.

> [!IMPORTANT]
> In ox_inventory, do not give these items a `client` or `server` block. The use must reach the framework, where Meth Cooking registers it.

## The items of the example

| Item | Label | Used for | Usable |
|------|-------|----------|--------|
| `lab_kit` | Lab Kit | Set up once in a vehicle, makes it a lab | yes |
| `gas_mask` | Gas Mask | Protects from the fumes while it is carried, not used up | no |
| `lab_base` | Ashroot Base | Ingredient: 2 per batch, goes in at the first step | no |
| `lab_solvent` | Greywater Solvent | Ingredient: 1 per batch | no |
| `lab_reagent` | Ember Reagent | Ingredient: 1 per batch | no |
| `lab_salt` | Tarn Salt | Ingredient: 1 per batch, goes in at the last step | no |
| `lab_gas` | Gas Bottle | The burner's gas: 1 per batch | no |
| `meth_tray` | Crystal Tray | A finished batch | yes |
| `plastic_bag` | Plastic Bag | Packing: 1 tray and 10 bags make 10 packed bags | no |
| `meth_bag` | Crystal Bag | Packed, sold to the buyers | no |
| `marked_bills` | Marked Bills | Only when the buyers pay with an item (`Config.Buyers.item`). Not on QBCore, see [QBCore](#qbcore). | no |

### Purity on the item

With `Config.Purity.metadata = 'auto'` (the default), the purity of a batch is written on the tray and on the bags as item metadata, through di_core, on every inventory that keeps metadata and keeps two purities apart: di_inventory, ox_inventory and qb-inventory. A batch gives the plain item `meth_tray` with `purity` (rounded to `Config.Purity.step`) and a `description` such as `Purity: 85 %`. Packing hands the purity on to `meth_bag`, and the buyers pay by it. Items of different purity do not stack. The script registers the plain `meth_tray` and `meth_bag` with `separate = { 'purity' }`, so that di_core also refuses a player who drags a stack onto one of another purity (where the inventory lets di_core check that; an older di_core ignores the field).

The ESX default inventory keeps no metadata, and qs-inventory would let players merge two purities by hand. There a batch becomes one item per grade instead (`Config.Purity.grades`): `meth_tray_low`, `meth_tray_mid`, `meth_tray_high`, and the same for the bags. You do not list them: the script makes them from the entry of the plain item, with its weight and picture and a label such as `Crystal Tray (high)`, and, on the ESX default inventory, leaves the plain item itself out, because it is never handed out there. The grade word comes from the locale files (`grade_low`, `grade_mid`, `grade_high`) of the language at that start. ESX keeps the label it wrote first: a later change of the language does not rename the items in the table. To give a graded item an entry of its own, list it in `Config.Items` yourself. Nothing fails there: the script never sends metadata to these inventories.

`Config.Purity.metadata = false` uses the grades on every inventory. Outside the ESX default inventory the plain `meth_tray` and `meth_bag` stay registered then, so the plain items your players made with metadata are kept.

### Updating from an earlier version

Earlier versions wrote the purity on the item only with ox_inventory and used the graded items (`meth_tray_high`, `meth_bag_mid` and so on) everywhere else. Now the default is `'auto'`, so on di_inventory, ox_inventory and qb-inventory a new batch gives the plain `meth_tray` and `meth_bag` with the purity on them.

- The graded items your players already hold keep working, as long as their entries stay in your inventory's item list: a graded tray can still be used and packed (its bags carry the purity of its grade), and graded bags still sell at the price of their grade. Nothing is lost.
- To keep making graded items, set `Config.Purity.metadata = false`.
- Otherwise add `meth_tray` and `meth_bag` to `Config.Items`. On ox_inventory under Qbox, QBCore or standalone, paste the block the console prints and restart the server: until then a finished tray cannot be collected.
- An own selling script that reads the graded names (`meth_bag_high`) has to read `purity` from the item's data for the new bags, see [Customization](./customization.md).
- qs-inventory keeps the grades as before.
- The database holds only the labs, so nothing there changes.

### Pictures

The script ships no item pictures. Add your own images under the item names, the way your inventory documents it (or set `image` in `Config.Items`). The cook screen shows the ingredients with the picture your inventory has for them, which di_core finds (`DI.GetItemImage`). An ingredient without a picture is shown by its name alone.

## QBCore

Buyers who pay in black money on QBCore: keep `Config.Buyers.item = false` and set `account = 'black'`. di_core pays that account in QBCore's marked bills (`markedbills`). Do not set `item = 'markedbills'`: the buyer would hand out one bag per dollar, and none of them would carry a worth.

## Standalone

On standalone, di_core has no framework that registers usable items. Either fill the `registerUsableItem` hook in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md#usable-items)), or call the export from your inventory's own use action:

```lua
-- Server: uses an item of the script for a player. True when the item is one of the script's.
exports.di_methlab:UseItem(source, 'lab_kit')
exports.di_methlab:UseItem(source, 'meth_tray')
```

## Where the ingredients come from

The script only uses the items. Where players get the kit, the ingredients, the gas and the bags is up to your server, and it decides how hard a batch is to come by. Three common ways, which can be mixed:

- **A shop** that sells the parts nobody would ask about, for example with [Item Shop](../item-shop/README.md) (`di_shops`): the solvent, the gas, the plastic bags and the gas mask.
- **A route** with [Farming](../farming/README.md) (`di_farming`): a field where the base is picked, a worker who boils salt out of stone.
- **Loot, jobs and other scripts**: the reagent and the kit are good candidates for something rare, from a robbery, a gang mission or a dealer of your own. Any script that hands out items can do it, for example on the server:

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

---
order: 20
icon: i-lucide-sprout
---

# Drug Plants

Drug Plants (`di_drugplants`) lets your players grow plants anywhere on the map. A seed from the inventory is planted with a preview that turns green where a plant may stand. The plant grows by the clock, needs water, takes fertiliser, and a small card at the plant shows how it is doing. After the harvest there are packing recipes and buyers. The strains are a list in the config: the script is not tied to one kind of plant.

## Features

- Strains as a list: each with its seed, its harvest item and amount, one model per stage (as many stages as you like), its growing time, how long its water lasts and whether it grows again. Five strains on the game's own models are set up.
- Planting with a preview that follows the view: green where the plant may stand, red where not, with the reason. Rules for the ground (only soil, or anywhere), allowed and forbidden areas, the distance between plants, plants per player and an optional pot.
- Growth counted from the clock: nothing ticks on the server. A restart costs nothing, and hundreds of plants cost nothing. A plant without water pauses, and can die of it if you turn that on.
- Quality from 0 to 100 %: how well the plant was watered. It changes the harvest, and with ox_inventory it can be written on the item.
- The plant card: strain, stage, growth, water, quality, fertiliser, time left and the buttons to water, fertilise, harvest and dig out. Opens with a key prompt or ox_target / qb-target.
- Who may harvest: the owner, the owner's job or gang, or anyone. Police jobs destroy plants, with a hook for evidence and one for a dispatch alert.
- Plants exist only in the games near them, as local objects. The server holds the list and tells each game about the plants around it, nothing more.
- After the harvest: packing recipes at places you set or with a table item, and a small list of buyers with a price range per item. Both can be turned off, with hooks for your own selling script.
- The server decides every amount, price and time, and checks every request: the distance, the items, the rights and one piece of work per plant at a time.
- A staff command lists the plants around you and removes them. Hooks, exports, English and German texts included.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql).
- An inventory di_core supports: ox_inventory, qs-inventory, qb-inventory (QBCore) or the ESX default inventory.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_drugplants`.
2. Add the items to your inventory, as listed in [Items](./items.md).
3. Start it after `oxmysql`, `ox_lib`, `di_core` and your framework in your `server.cfg`:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_drugplants
```

4. Restart your server. The table `di_drugplants` is created on the first start, and the console shows how many plants were loaded:

```bash
[di_drugplants] 0 plants loaded
```

About 15 seconds after the start, the console names every item of the script that your inventory does not have yet.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The plant card (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Give yourself a seed, water and the harvest tool: `seed_meadow_green`, `plant_water` and `garden_shears`.
2. Stand on a meadow and use the seed from your inventory. A see-through plant follows your view. Where it is green, press `E`.
3. Press `E` at the plant (or use your target on it). The card opens: the plant is dry and does not grow yet. Press **Water**.
4. With the default settings a Meadow Green plant is ready after 60 minutes of growing. One watering lasts 50 of them, so it needs water twice.
5. When the card says **Ready to harvest**, press **Harvest**. You get 3 to 5 buds, fewer if the plant stood dry for long.
6. Pack 5 buds and 1 plastic bag into a bag at the packing place, or sell to one of the buyers.

For testing, set `growTime` of a strain to `2` in `config.lua`.

## Pages

- [Items](./items.md): the items the script uses, ready for ox_inventory, qs-inventory, QBCore and ESX.
- [Configuration](./configuration.md): strains and your own plant models, planting rules, growing, the plant, police, packing and buyers.
- [Customization](./customization.md): languages, hooks, exports and the plant card.

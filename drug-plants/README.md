---
order: 20
icon: i-lucide-sprout
---

# Drug Plants

Drug Plants (`di_drugplants`) lets your players grow plants anywhere on the map. A seed from the inventory is planted with a preview that turns green where a plant may stand. The plant grows by the clock, needs water, takes fertiliser, and a small card at the plant shows how it is doing. After the harvest there are packing recipes and buyers. The strains are a list in the config: the script is not tied to one kind of plant.

No strains, recipes or buyers are preset: every server builds its own. `config.lua` ships these lists empty, each with one complete commented example, and every setting with a working default.

## Features

- Strains as a list: each with its seed, its harvest item and amount, one model per stage (as many stages as you like), its growing time, how long its water lasts and whether it grows again. The list ships empty with an example on the game's own models.
- Planting with a preview that follows the view: green where the plant may stand, red where not, with the reason. Rules for the ground (only soil, or anywhere), allowed and forbidden areas, the distance between plants, plants per player and an optional pot.
- Growth counted from the clock: nothing ticks on the server. A restart costs nothing, and hundreds of plants cost nothing. A plant without water pauses, and can die of it if you turn that on.
- Quality from 0 to 100 %: how well the plant was watered. It changes the harvest and is written on the item as its potency, with the strain, on every inventory that keeps item data. Packing passes it on to the packed item.
- Items in one list, `Config.Items`: di_core registers them in your inventory on Qbox, QBCore, ESX and standalone, or prints the entries to paste.
- The plant card: strain, stage, growth, water, quality, fertiliser, time left and the buttons to water, fertilise, harvest and dig out. Opens with a key prompt or ox_target / qb-target.
- Who may harvest: the owner, the owner's job or gang, or anyone. Police jobs destroy plants, with a hook for evidence and one for a dispatch alert.
- Plants exist only in the games near them, as local objects. The server holds the list and tells each game about the plants around it, nothing more.
- After the harvest: packing recipes at places you set or with a table item, and a small list of buyers with a price range per item. Both can be turned off, with hooks for your own selling script.
- The server decides every amount, price and time, and checks every request: the distance, the items, the rights and one piece of work per plant at a time.
- A staff command lists the plants around you and removes them. Hooks, exports, English and German texts included.

## Requirements

- [di_core](../di_core/README.md) 0.5.0 or newer, the free D-I Store bridge, on Qbox, QBCore, ESX or standalone. With an older di_core the console says so once at the start: the script then runs with plain items, adds nothing to your inventory and shows no pictures.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql).
- An inventory di_core supports: di_inventory, ox_inventory, qs-inventory, qb-inventory (QBCore) or the ESX default inventory.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_drugplants`.
2. Start it after `oxmysql`, `ox_lib`, `di_core` and your framework in your `server.cfg`:

```bash
ensure oxmysql
ensure ox_lib
ensure di_core
ensure di_drugplants
```

3. Restart your server. The table `di_drugplants` is created on the first start. The console says that the content lists are still empty, and shows how many plants were loaded:

```bash
[di_drugplants] Config.Strains, Config.Packing.recipes, Config.Buyers.goods, Config.Buyers.places are empty: config.lua has one commented example each, the documentation explains every field (Drug Plants, Configuration).
[di_drugplants] 0 plants loaded
```

4. Build your first strain, see below. di_core registers the items of `Config.Items` in your inventory, or tells you in the console what to paste where (see [Items](./items.md)).

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The plant card (`html/`, its source in `web/`) is never escrowed.

## Your first strain

1. In `config.lua`, find `Config.Strains`. Copy the commented example `green_leaf`, take away the `-- ` in front of its lines and give it your own key, name, seed and harvest item.
2. In `Config.Items` at the top, add the seed and the harvest item (the commented lines of the example show how). The water, the fertiliser, the pot, the shears and the packing table are there already.
3. To pack and sell the harvest, add a recipe and a place to `Config.Packing` and goods and a place to `Config.Buyers` the same way. For the coordinates, stand at the spot in the game and take them with a coordinate command of your server.
4. Restart the server. On ESX and with ox_inventory or qs-inventory, follow the console line of di_core (restart once more, or paste the printed entries), see [Items](./items.md).
5. Give yourself the seed, `plant_water` and `garden_shears`. Stand on a meadow and use the seed. A see-through plant follows your view. Where it is green, press `E`.
6. Press `E` at the plant (or use your target on it). The card opens: the plant is dry and does not grow yet. Press **Water**.
7. With the example's `growTime = 60`, the plant is ready after 60 minutes of growing. One watering lasts 50 of them, so it needs water twice. When the card says **Ready to harvest**, press **Harvest**.

For testing, set `growTime` of your strain to `2`.

## Updating from 1.0

Version 1.1 ships `config.lua` without strains, recipes and buyers, and adds `Config.Items`. Nothing in the database changes.

- **Keep your own `config.lua`.** It works as it is: without `Config.Items` nothing is registered, and `Config.Quality.metadata = false` keeps the items plain. Add `Config.Items`, `Config.Quality.unknown` and the new comments from the new file whenever you like.
- **Or take the new `config.lua`.** Copy your `Config.Strains`, `Config.Packing.recipes`, `Config.Packing.places`, `Config.Buyers.goods` and `Config.Buyers.places` over, with the same strain keys, and add your seeds, harvest items, bags and packed items to `Config.Items`. A strain key that is missing hides its plants (kept in the database, one console line per strain) until it is back.
- **Strain names.** 1.0 had the names in `locales/*.lua` (`strain_<key>`). The new files have none: copy your lines over, or let the `label` of the strain show.
- **Items from 1.0.** Items with quality from 1.0 (ox_inventory only) carry `quality` and the strain's name. Packing still reads them; new items carry `potency` and the strain's key. Plain items count at `Config.Quality.unknown`.
- **di_core.** Update di_core to 0.5.0 or newer.

## Pages

- [Items](./items.md): `Config.Items`, how di_core registers the items on each inventory, potency on the items and pictures.
- [Configuration](./configuration.md): strains and your own plant models, planting rules, growing, the plant, police, packing and buyers.
- [Customization](./customization.md): languages, hooks, exports and the plant card.

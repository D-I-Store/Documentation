---
order: 25
icon: i-lucide-hammer
---

# Crafting

Crafting (`di_crafting`) puts workbenches on your server where players turn materials into items. A player picks a recipe and a batch size and starts an order. The order runs on the server's clock, and the items wait at the bench until the player claims them.

## Features

- Benches from a list in `config.lua`, each with its own recipes, a prop, a blip, and a key prompt or ox_target / qb-target. Two benches and six recipes are ready to use.
- Batches: one unit takes the recipe's time, a batch of 4 takes four times as long. The ingredients of the whole batch are taken when the order starts.
- Orders run on the server's clock: also with the screen closed, with the player offline and across a restart. A message tells the player when an order is done.
- Finished items wait at the bench until the player claims them: into the inventory or, with ox_inventory, into the trunk of an own vehicle parked at the bench.
- A running order can be cancelled. The player gets every ingredient back.
- Tools that are needed but kept, and blueprints that unlock a recipe.
- Public benches, or benches kept for jobs, gangs (with grades) or the holder of a key item. A single recipe can be limited to jobs or gangs too.
- One order per recipe and bench, and a limit of open orders per player.
- The server checks every request: the distance, the access, the ingredients, the order limit, and that an order is claimed or cancelled only once.
- Hooks for your own rules and logs. Exports to open a bench and to add benches from other scripts.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- [oxmysql](https://github.com/overextended/oxmysql). Crafting keeps the orders in a table of its own, created on the first start.
- An inventory di_core supports: the ingredients and the products are items.

Optional:

| Resource | What it adds |
|----------|--------------|
| `ox_target` or `qb-target` | Benches open with the target instead of the key prompt. |
| [ox_inventory](https://github.com/overextended/ox_inventory) | Delivery into the trunk of an own vehicle. With every other inventory the products go into the pockets. |

## Installation

1. Add the items of the recipes to your inventory. [Items](./items.md) lists them, with ready entries for ox_inventory, qs-inventory, QBCore and ESX. You can also change the item names in `config.lua` to items you already have.
2. Put the resource into your `resources` folder. Keep the folder name `di_crafting`.
3. Start it after `ox_lib`, `oxmysql`, `di_core` and your inventory in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure ox_inventory   # or your inventory
ensure di_crafting
```

4. Restart your server. The table is created on the first start.

A mistake in a bench or a recipe of `config.lua` is named in the server console. That bench or recipe is left out and the rest still works. About 15 seconds after the start, the console also names every item of the recipes your inventory does not know yet.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## The ready benches

| Bench | Where | Who | Recipes |
|-------|-------|-----|---------|
| Workbench | The workshops of Cypress Flats, with a blip | everyone | Lockpick, Screwdriver Set, Bandage, Advanced Lockpick |
| Mechanic Bench | Los Santos Customs in Burton, no blip | job `mechanic` | Repair Kit, Advanced Repair Kit |

| Recipe | Ingredients per unit | Tool | Gives per unit | Time per unit | Largest batch |
|--------|----------------------|------|----------------|---------------|---------------|
| `lockpick` | 1 `steel`, 1 `iron` | - | 2 `lockpick` | 20 s | 10 |
| `screwdriverset` | 2 `steel`, 1 `plastic` | - | 1 `screwdriverset` | 30 s | 3 |
| `bandage` | 2 `cloth` | - | 3 `bandage` | 10 s | 10 |
| `advancedlockpick` | 1 `lockpick`, 2 `steel`, 1 `plastic` | 1 `screwdriverset` | 1 `advancedlockpick` | 45 s | 5 |
| `repairkit` | 3 `steel`, 2 `iron`, 1 `rubber` | 1 `screwdriverset` | 1 `repairkit` | 60 s | 5 |
| `advancedrepairkit` | 1 `repairkit`, 3 `steel`, 2 `rubber` | 1 `screwdriverset` | 1 `advancedrepairkit` | 120 s | 3 |

The advanced lockpick also needs the blueprint `lockpick_blueprint`. `config.lua` holds one more bench as a comment: a hidden gang bench with a pistol recipe, see [Configuration](./configuration.md#the-example-gang-bench).

> [!IMPORTANT]
> The places of the ready benches are a starting point. Visit each bench once on your server and move it in `config.lua` where the prop does not stand well on your map.

## Using a bench

1. Walk up to the bench and press `E` (or use your target on it). The screen opens.
2. The left panel lists the recipes of the bench. Each row shows the product, a short description and the time of one unit. Type into the search to find a recipe by its name or by an ingredient or tool.
3. Click a recipe. The card **Items needed for crafting** shows every ingredient and tool with what you have and what the batch needs (`3 / 4`). A tool has a small tool mark: it stays with you.
4. Set the batch size with `-` and `+`. The time of the whole batch is shown next to it.
5. Optional, with ox_inventory: when one of your own vehicles is parked at the bench, its tile shows under the card. Click it to have the product put into its trunk. Click it again for your inventory.
6. Press **Craft an Item**. The ingredients are taken at once and the order starts.

While the order runs, the recipe shows **Crafting...**, the ring around the picture fills, and the time left counts down. You can close the screen and walk away. When the order is done, a message tells you, also when you were offline (then at your next login).

7. Come back to the bench and open it. The recipe shows **Crafted**. Press **Claim the product**: the items go into your inventory, or into the trunk of the vehicle you picked. If the vehicle is gone or its trunk is full, the button **Claim into inventory** appears. If the trunk does not answer in time, you see `No answer from the server.`: the order waits at the bench until the answer comes, and then it is in the trunk or back at the bench to claim again.

To cancel a running order, select its recipe and press **Cancel**, then **Sure?** within 3 seconds. Every ingredient comes back. A finished order cannot be cancelled: claim it.

`Escape` closes the screen. It also closes when you walk away from the bench or die.

> [!NOTE]
> An order belongs to its bench. Claim it at the bench where you started it.

## When something is refused

A refusal shows as a short notice on the screen, or as a notification when the bench does not open. The most common ones:

| Message | Why |
|---------|-----|
| You cannot use this. | The bench or the recipe is kept for a job or gang, or needs a key item the player does not carry. |
| Stand at the bench to craft. | The player is too far from the bench. |
| You don't have the materials for that. | Not enough of an ingredient for the batch. |
| You don't have the tools for that. | A tool is missing. |
| You need the blueprint for that. | The recipe needs a blueprint the player does not carry. The card shows it in yellow before the start. |
| This recipe already has an order. Claim or cancel it first. | One order per recipe and bench. |
| You have too many orders. Claim one first. | The player has `Config.Orders.max` orders, running and finished, over all benches that exist right now. |
| Not enough room in your inventory. Make room to claim it. | The product of the whole order does not fit. The order stays and waits. |
| Make room in your inventory to get the materials back. | A cancel needs room for every ingredient. |
| The vehicle is no longer parked at the bench. | The picked vehicle drove off. **Claim into inventory** is offered. |
| Not enough room in the trunk. | The product does not fit into the trunk. **Claim into inventory** is offered. |
| Your last delivery is still on its way. Try again in a moment. | A claim into a trunk got no answer in time. Until the trunk answers, the order can be neither claimed nor cancelled. Then it is in the trunk or back at the bench. |
| That recipe is no longer offered here. | The recipe was removed from the bench. An order of it can still be claimed or cancelled. |

Every text is in `locales/en.lua` and `locales/de.lua`, see [Customization](./customization.md#languages).

## Pages

- [Configuration](./configuration.md): benches, recipes, access, orders, vehicles and every setting.
- [Customization](./customization.md): languages, hooks, exports, events, the table and the screen.
- [Items](./items.md): every item of the ready recipes, with entries for your inventory.

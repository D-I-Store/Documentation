---
order: 19
icon: i-lucide-pickaxe
---

# Farming

Farming (`di_farming`) brings farming routes to your server: players gather with a tool at a spot, have the goods processed at a worker and sell them to a buyer whose prices change. No routes are preset: every server builds its own as a list in `routes.lua`, without writing code.

## Features

- One block per route holds everything: its items, the shop that sells its tool, the spots, the workers with their peds, the buyers, every amount, time, place and price. No routes ship with the script: `routes.lua` comes empty, with a commented example that shows every field.
- The items of a route are handed to your inventory at the start through di_core: added at once on di_inventory and QBCore, written for the next restart on ESX, printed as a block to paste for ox_inventory and qs-inventory.
- A shop in the route sells its tools through di_shops, with a shopkeeper ped and a blip.
- Gathering: a tool item that wears a little every round and breaks at 0, a way of working (chop, mine, pick) or an own animation and prop per spot, and a progress bar per round. Every point of a spot has its own stock. A used-up point disappears for everyone and comes back after a random time.
- Processing: a worker's screen with his recipes, what a round needs and gives, how many rounds your goods are enough for, and a start button. With di_inventory, ox_inventory and qb-inventory the goods can come straight from the trunk of a vehicle nearby.
- Selling: a buyer's screen with the price of every good. Prices are drawn again every hour, or on each buyer's own time, the same for every player. Paid in cash, to the bank, into any di_core account or with an item such as marked money. A buyer can have an hourly limit.
- Every spot, worker, buyer and shop can be limited to jobs or gangs and can have a blip or none.
- A key prompt or ox_target / qb-target, as your server uses it.
- The server runs every round as a timer of its own and decides every amount, price and time. A round only pays out when its time has really passed and the player still stands there.
- Hooks for your own rule before work (a level, a license), for what happens after a round (skill points, logs), for your own way to pay and your own shop script. Exports and events for other scripts.
- English and German texts included. You can add your own language.

Not part of this version: planted crops that grow, animals, and levels or skills of its own (the hooks connect your skill script).

## Requirements

- [di_core](../di_core/README.md) 0.5.0 or newer, the free D-I Store bridge, on Qbox, QBCore, ESX or standalone. With an older di_core the console says so at the start; tools then never wear and trunks are off.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- An inventory di_core supports, on a standalone server too: without one there are no items to gather. Processing from a trunk needs di_inventory, ox_inventory or qb-inventory; with qs-inventory and the ESX default inventory the goods come from the pockets. Tools wear on every inventory that keeps item metadata (not the ESX default inventory).
- [di_shops](../item-shop/README.md) for the shops of your routes (optional: without it the routes work, only their shops are not put up).

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_farming`.
2. Start it after `ox_lib`, `di_core` and your inventory in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure ox_inventory   # or your inventory
ensure di_shops       # optional, for the shops of your routes
ensure di_farming
```

3. Restart your server. `routes.lua` ships empty, so the console says there is nothing to read yet:

```bash
[di_farming] routes.lua has no routes yet. The documentation explains how to build one (farming/configuration.md).
[di_farming] 0 routes: 0 items, 0 shops, 0 spots (0 points), 0 workers, 0 buyers
```

4. Build your first route, as shown [below](#your-first-route).

Once `routes.lua` holds routes, the console shows what was read. A mistake in `routes.lua` is named in the console with its route and place. That place is left out and the rest still works. di_core names the items of the routes it added, wrote or misses, and about 15 seconds after the start the console names every other item of the routes your inventory does not know yet.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `routes.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The screens (`html/`, their source in `web/`) are never escrowed.

> [!IMPORTANT]
> Walk every new route once on your server. Move a point in `routes.lua` where a prop or a ped does not stand well on your map.

## Your first route

1. Open `routes.lua`. At the bottom is a commented example route (`example`) with its items, a tool seller, a spot, a worker with one recipe and a buyer, showing every field. Copy it between the braces of `Routes = {}` and remove the comment marks (`--`).
2. Set your coordinates. Stand where a point of the spot, the worker, the buyer or the shop should be and take your position: a `vec3` for each point, a `vec4` with your heading for the worker, the buyer and the shop. Change the labels, the peds, the items and the prices too. [Configuration](./configuration.md) explains every field.
3. Restart your server. The console now shows your route, for example `[di_farming] 1 routes: 3 items, 1 shops, 1 spots (2 points), 1 workers, 1 buyers`, and names every mistake. di_core hands the route's items to your inventory: on ESX they work after one more restart, for ox_inventory and qs-inventory the console prints a block to paste, as [Items](./items.md) shows.
4. Walk the route. Buy the tool at the shop. Go to the spot (it has a blip on the map) and press `E` (or use your target on it). You gather one round after the other until you stop with `X`, your pockets are full, the point is used up or the tool breaks. Bring the goods to the worker, press `E`, pick the rounds and press **Start processing**. Stay with him until he is done. Then go to the buyer, press `E`, click what you want to sell and press **Sell**.

## Pages

- [Configuration](./configuration.md): routes, spots, workers, buyers, prices and every setting.
- [Customization](./customization.md): languages, hooks, exports, events and the screens.
- [Items](./items.md): the items of your routes in your inventory, tool wear, the pictures, and what happens when an item is missing.

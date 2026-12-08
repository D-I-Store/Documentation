---
order: 19
icon: i-lucide-pickaxe
---

# Farming

Farming (`di_farming`) brings farming routes to your server: players gather with a tool at a spot, have the goods processed at a worker and sell them to a buyer whose prices change. Every route is a list in `routes.lua`, so you add your own without writing code.

## Features

- Routes from a list: spots, workers and buyers with their items, amounts, times, places and prices. Four routes are ready to use: wood, stone, ore and fruit, plus an export trader.
- Gathering: a tool item, a way of working (chop, mine, pick) with its animation and the tool in the hand, and a progress bar per round. Every point of a spot has its own stock. A used-up point disappears for everyone and comes back after a random time.
- Processing: a worker's screen with his recipes, what a round needs and gives, how many rounds your goods are enough for, and a start button. With ox_inventory the goods can come straight from the trunk of a vehicle nearby.
- Selling: a buyer's screen with the price of every good. Prices are drawn again every hour (or the interval you set), the same for every player. Paid in cash, to the bank, into any di_core account or with an item such as marked money. A buyer can have an hourly limit.
- Every spot, worker and buyer can be limited to jobs or gangs and can have a blip or none.
- A key prompt or ox_target / qb-target, as your server uses it.
- The server runs every round as a timer of its own and decides every amount, price and time. A round only pays out when its time has really passed and the player still stands there.
- Hooks for your own rule before work (a level, a license), for what happens after a round (skill points, tool wear) and for your own way to pay. Exports and events for other scripts.
- English and German texts included. You can add your own language.

Not part of this version: planted crops that grow, animals, and levels or skills of its own (the hooks connect your skill script).

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- An inventory di_core supports, on a standalone server too: without one there are no items to gather. Processing from a trunk needs ox_inventory; with every other inventory the goods come from the pockets.

## Installation

1. Add the items of the routes to your inventory. [Items](./items.md) has ready entries for ox_inventory, qs-inventory, QBCore and ESX. You can also change the item names in `routes.lua` to items you already have.
2. Put the resource into your `resources` folder. Keep the folder name `di_farming`.
3. Start it after `ox_lib`, `di_core` and your inventory in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure ox_inventory   # or your inventory
ensure di_farming
```

4. Restart your server. The console shows what was read:

```bash
[di_farming] 5 routes: 4 spots (13 points), 4 workers, 2 buyers
```

A mistake in `routes.lua` is named in the console with its route and place. That place is left out and the rest still works. About 15 seconds after the start, the console also names every item of the routes your inventory does not know yet.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `routes.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The screens (`html/`, their source in `web/`) are never escrowed.

> [!IMPORTANT]
> The places of the ready routes are a starting point. Walk every route once on your server and move a point in `routes.lua` where a prop or a ped does not stand well on your map.

## Quick start

1. Give yourself an axe (`axe`) and go to the lumber yard in Paleto Forest (it has a blip on the map).
2. Walk up to the logs and press `E` (or use your target on them). You chop one round after the other until you stop with `X`, your pockets are full or the logs are used up.
3. Bring the logs to the charcoal kiln, press `E` at the worker, pick the rounds and press **Start processing**. Stay with him until he is done.
4. Drive to the export trader at the docks, press `E`, click what you want to sell, pick **Cash** or **Bank account** and press **Sell**.

## Pages

- [Configuration](./configuration.md): routes, spots, workers, buyers, prices and every setting.
- [Customization](./customization.md): languages, hooks, exports, events and the screens.
- [Items](./items.md): every item of the ready routes, with entries for your inventory.

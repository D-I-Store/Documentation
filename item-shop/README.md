---
order: 14
icon: i-lucide-shopping-basket
---

# Item Shop

Item Shop (`di_shops`) gives your shops a real shop window: products as tiles, a basket with plus and minus, the total, cash or bank card. It keeps the shops your server already has: their places, shopkeepers, blips, items and prices stay where they are, only the window changes.

## Features

- The shop window: every product as a tile with its picture and price, categories, a basket with plus and minus, the total, pay by cash or bank card.
- Keeps your shops: reads ox_inventory's `data/shops.lua` or the config of esx_shops, found on its own. Without either, it uses its own `shops.lua`.
- Everything of ox_inventory's shops carries over: job groups, minimum grades, licenses, stock, black money and items as a currency, weapon metadata, vending machines.
- Shopkeepers, blips, vending machines, a key prompt or ox_target / qb-target, as the shop had them.
- Optional buy-back: a shop buys its own goods back for a share of the price.
- The server prices every basket from the shop's own list and checks the counter, the job, the license, the stock and the space in the pockets before it takes the money. It then counts every item that arrives: what does not fit is refunded, and the player is told what.
- English and German texts included, and you can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D-I Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- An inventory di_core supports: ox_inventory, qs-inventory or the ESX inventory.

## Installation

1. Turn off the shops of your old system, as described in [Your shops](./your-shops.md). Their data stays where it is.
2. Put the resource into your `resources` folder. Keep the folder name `di_shops`.
3. Start it after `ox_lib`, `di_core` and your inventory in your `server.cfg`:

```bash
ensure ox_lib
ensure di_core
ensure ox_inventory   # or your inventory
ensure di_shops
```

4. Restart your server. The console shows where the shops come from:

```bash
[di_shops] 8 shops from ox_inventory
```

The count holds every shop of the source: those at counters, shopkeepers and vending machines, and any shop without a place, which only `exports.di_shops:OpenShop` opens.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `shops.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The shop window (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Walk into a 24/7 and up to the counter.
2. Press `E` (or use your target on the counter).
3. Click a product to put it into the basket, change the amount with plus and minus.
4. Pick **Cash** or **Bank card** and press **Pay**. The items are in your pockets, the window closes.

## Pages

- [Your shops](./your-shops.md): where the shops come from and what to turn off.
- [Configuration](./configuration.md): the window, payment, buy-back, interaction and the own shop list.
- [Customization](./customization.md): languages, hooks, exports, pictures and the shop window.

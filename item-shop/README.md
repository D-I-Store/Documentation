---
order: 14
icon: i-lucide-shopping-basket
---

# Item Shop

Item Shop (`di_shops`) gives your shops a shop window: product tiles, a basket, cash or bank card. Your shops keep their places, shopkeepers, blips, items and prices. Only the window changes.

## Features

- The shop window: every product as a tile with its picture and price, optional categories, a basket with plus and minus, the total, pay by cash or bank card.
- Keeps your shops: finds and reads ox_inventory's `data/shops.lua`, the config of esx_shops or the config of qb-shops on its own. Without either, it uses its own `shops.lua`.
- Everything of ox_inventory's shops carries over: job groups, minimum grades, licenses, stock, black money and items as a currency, weapon metadata, vending machines.
- Shopkeepers, blips, vending machines, a key prompt or ox_target / qb-target, as the shop had them.
- Optional buy-back: a shop buys its own goods back for a share of the price.
- The server prices every basket from the shop's own list and checks the counter, the job, the license, the stock and the space in the pockets before it takes the money. It then counts every item that arrives. What does not fit is refunded, and the player is told what.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md), the free D.I-Store bridge, on Qbox, QBCore, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib). The QBCore server recipe does not ship it: add it on QBCore.
- An inventory di_core supports: ox_inventory, qs-inventory, the ESX inventory or qb-inventory on QBCore.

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

The count covers every shop of the source: those at counters, shopkeepers and vending machines, and any shop without a place, which only `exports.di_shops:OpenShop` opens.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `shops.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The shop window (`html/`, its source in `web/`) is never escrowed.

## Quick start

1. Walk into a 24/7 and up to the counter.
2. Press `E` (or use your target on the counter).
3. Click a product to put it into the basket. The basket appears next to the products. Change the amount with plus and minus.
4. Pick **Cash** or **Bank card** next to the **Pay** button and press **Pay**. The items are in your pockets and the window closes.

## Pages

- [Your shops](./your-shops.md): where the shops come from and what to turn off.
- [Configuration](./configuration.md): the window, payment, pictures, buy-back, interaction and the own shop list.
- [Customization](./customization.md): languages, hooks, exports and the shop window.

---
order: 1
---

# Your shops

Item Shop only replaces the shop window. The shops stay in the system you already have: their places, shopkeepers, blips, items and prices.

## Where they come from

`Config.Source = 'auto'` looks in this order and takes the first source that has shops:

| Source | Where the shops are read from |
|--------|-------------------------------|
| `ox_inventory` | `ox_inventory/data/shops.lua` |
| `esx_shops` | the config of esx_shops (`shared/config/shops.lua`, older versions `config.lua`) |
| `qb-shops` | the `config.lua` of qb-shops (QBCore) |
| `config` | `shops.lua` of di_shops, in ox_inventory's format |

The server console names the source on start. To force one, set it, for example `Config.Source = 'config'`. Item Shop only reads these files and never changes them.

## ox_inventory

ox_inventory would still open its own shop window at its counters, so it must leave its shops to Item Shop. Add this line at the very top of `ox_inventory/data/shops.lua`:

```lua
if GetResourceState('di_shops') ~= 'missing' then return {} end -- di_shops runs these shops
```

ox_inventory then loads no shops while di_shops is installed, and Item Shop still reads the whole list below the line. Remove di_shops and ox_inventory's shops come back by themselves.

Without the line, both windows open at every shop. The server console then warns on every start:

```bash
[di_shops] ox_inventory/data/shops.lua has no di_shops line: ox_inventory still opens its own shop window at every shop. Add the line from the documentation (Item Shop, Your shops) at the top of that file.
```

Everything of a shop carries over:

| ox_inventory | In Item Shop |
|--------------|--------------|
| `name`, `blip`, `locations`, `targets` | title, blip, key points, target zones |
| `targets` with `ped` and `scenario` | the shopkeeper, with the target on him |
| `model` | vending machines: every prop of these models on the map (see [Vending machines](#vending-machines)) |
| `groups` (or `jobs`) | only these jobs or gangs see and open the shop: a name (`'police'`), a list of names (`{ 'police', 'sheriff' }`, any grade) or names with a minimum grade (`{ police = 0, ambulance = 2 }`). Gangs exist on Qbox and QBCore only. |
| `inventory`: `price`, `count` | price, stock (see [Stock](#stock)) |
| `inventory`: `currency` | paid in black money or with the item instead of cash |
| `inventory`: `license`, `grade`, `metadata` | needs the license and the job grade, gets the metadata (serial numbers of weapons) |

> [!NOTE]
> ox_inventory's `buyItem` hook does not run for purchases in Item Shop. Use `Open.OnBuy` in `server/open.lua` instead (see [Customization](./customization.md)). Shops another script registers with `exports.ox_inventory:RegisterShop` still open ox_inventory's window. To put such a shop into Item Shop, register it with `exports.di_shops:RegisterShop` instead (see [Customization](./customization.md#shops-from-your-own-scripts)).

### Vending machines

A shop with `model` (ox_inventory's `VendingMachineDrinks`) opens at every prop of those models on the map. With ox_target or qb-target running, the machines get the target option (unless `Config.Interaction.method` is `'key'`). Otherwise the player walks up to one and gets the same `[E]` prompt as at a counter. `Config.Interaction.range` is the reach in both cases.

The server does not know the props of the map. When a player opens a machine, the server takes the machine's position from the player's game, checks that the model belongs to the shop and holds the player to that position on every purchase. That position is the one thing the server takes on the client's word, as with the ATMs of [Banking](../banking/configuration.md#security).

## esx_shops

esx_shops must not run, or every shop is there twice. It must stay in your `resources` folder, because Item Shop reads its config from there.

- Remove `ensure esx_shops` from your `server.cfg`.
- If it starts with a whole folder (`ensure [esx_addons]`), move `esx_shops` into a folder that is not started, for example `resources/[disabled]/esx_shops`.

What carries over: the zones (one shop each), their positions, items, prices, item labels, categories and blips (`Type`, `Color`, `Size`, `ShowBlip`), and `ShowMarker`. The tax of esx_shops is not added to the prices.

With the ESX inventory, Item Shop registers the items of esx_shops as esx_shops does, with the `weight` of each item (or esx_shops' `Config.DefaultItemWeight`).

> [!NOTE]
> Very old esx_shops versions keep their items in the database table `shops`, not in the config. Item Shop skips such zones and says so in the console. Put those shops into `shops.lua` and set `Config.Source = 'config'`.

## qb-shops

qb-shops must not run, or every shop is there twice. It must stay in your `resources` folder, because Item Shop reads its `config.lua` from there.

- The default QBCore `server.cfg` starts the whole `[qb]` folder (`ensure [qb]`). Move `qb-shops` into a folder that is not started, for example `resources/[disabled]/qb-shops`.
- If you start it with its own line, remove `ensure qb-shops`.

If it still runs, the console warns:

```bash
[di_shops] qb-shops is running too: players see every shop twice. Stop qb-shops (see the documentation: Item Shop, Your shops).
```

In qb-shops every location is a shop of its own. Item Shop puts locations together that have the same product list, label, job or gang rule, blip and stock setting: they become one shop with several points. QBCore's default config gives 18 shops. The shop's name in Item Shop is the first of their keys in alphabetical order (for example `247supermarket`). `Config.BuyBack` uses that name.

What carries over from `Config.Locations`:

| qb-shops | In Item Shop |
|----------|--------------|
| `label` | the title of the window |
| `coords` | the key point, and with a shopkeeper his place and heading |
| `ped`, `scenario`, `radius` | the shopkeeper, with the target on him, `radius` as the target's reach |
| `showblip`, `blipsprite`, `blipcolor`, `blipscale` | the blip |
| `requiredJob`, `requiredGang` | only these jobs or gangs see and open the shop, in the same forms as `groups` |
| `products`: `name`, `price` | the items and prices |
| `products`: `requiredLicense` | needs the license (the `licences` metadata). With a list of licenses, only the first one counts. The console says so. |
| `products`: `requiredGrade` | needs the job grade, in a shop with `requiredJob` |
| `products`: `info` | the item's metadata |
| `products`: `amount` with `useStock = true` | stock (see [Stock](#stock)) |

What is not carried over:

- **A product with its own `requiredJob` or `requiredGang`** that is stricter than the shop's own rule is left out, so it is not sold to everyone. The console names it. In QBCore's default config that is `repairkit` and `advancedrepairkit` at the hardware stores.
- **A product with `requiredGrade` in a shop without `requiredJob`** is left out.
- **Shops with `requiredItem`, and shops that need a job and a gang at once,** are skipped. The console names them.
- **The saved stock and the delivery job.** qb-shops writes its stock to a file and refills it with deliveries. Item Shop counts the stock from `amount` again after every restart.
- **`targetIcon`, `targetLabel` and `Config.UseTarget`.** The target option uses Item Shop's own text, and `Config.Interaction` decides between key and target.

## Without either

On a server without ox_inventory, esx_shops and qb-shops, Item Shop uses its own `shops.lua`: a 24/7, a liquor store and a hardware store at the usual places of the map. The drinks and food carry one name per framework, QBCore's names included (`water_bottle`, `tosti`, `kurkakola`). Change the items to the ones your inventory knows. See [Configuration](./configuration.md#the-own-shop-list).

## Stock

An item with `count` (ox_inventory or `shops.lua`) or `amount` (qb-shops with `useStock = true`) runs out. Item Shop counts the stock down from `count` until the server restarts:

- every shop point (counter or shopkeeper) has its own stock,
- all vending machines of a shop share one stock,
- every window `exports.di_shops:OpenShop` opens without a point shares one more stock of that shop.

## What carries over

- **Places, shopkeepers, blips:** yes.
- **Vending machines:** yes, from ox_inventory's `model`.
- **Items and prices:** yes, from the source.
- **Job groups, grades, licenses, currencies:** yes, from ox_inventory. Job and gang rules, grades and licenses from qb-shops, with the limits above.
- **Stock:** yes, counted by Item Shop from the source's `count` (qb-shops: `amount`), per shop point (see [Stock](#stock)).
- **The shop window:** no, that is Item Shop's.

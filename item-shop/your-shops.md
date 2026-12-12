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
| `groups` (or `jobs`) | only these jobs or gangs see and open the shop: a name (`'police'`), a list of names (`{ 'police', 'sheriff' }`, any grade) or names with a minimum grade (`{ police = 0, ambulance = 2 }`). Gangs exist on Qbox only. |
| `inventory`: `price`, `count` | price, stock (see [Stock](#stock)) |
| `inventory`: `currency` | paid in black money or with the item instead of cash |
| `inventory`: `license`, `grade`, `metadata` | needs the license and the job grade, gets the metadata (serial numbers of weapons) |

> [!NOTE]
> ox_inventory's `buyItem` hook does not run for purchases in Item Shop. Use `Open.OnBuy` in `server/open.lua` instead (see [Customization](./customization.md)). Shops another script registers with `exports.ox_inventory:RegisterShop` still open ox_inventory's window. To put such a shop into Item Shop, register it with `exports.di_shops:RegisterShop` instead (see [Customization](./customization.md#shops-from-your-own-scripts)).

### Vending machines

A shop with `model` (ox_inventory's `VendingMachineDrinks`) opens at every prop of those models on the map. With ox_target running, the machines get the target option (unless `Config.Interaction.method` is `'key'`). Otherwise the player walks up to one and gets the same `[E]` prompt as at a counter. `Config.Interaction.range` is the reach in both cases.

The server does not know the props of the map. When a player opens a machine, the server takes the machine's position from the player's game, checks that the model belongs to the shop and holds the player to that position on every purchase. That position is the one thing the server takes on the client's word, as with the ATMs of [Banking](../banking/configuration.md#security).

## esx_shops

esx_shops must not run, or every shop is there twice. It must stay in your `resources` folder, because Item Shop reads its config from there.

- Remove `ensure esx_shops` from your `server.cfg`.
- If it starts with a whole folder (`ensure [esx_addons]`), move `esx_shops` into a folder that is not started, for example `resources/[disabled]/esx_shops`.

What carries over: the zones (one shop each), their positions, items, prices, item labels, categories and blips (`Type`, `Color`, `Size`, `ShowBlip`), and `ShowMarker`. The tax of esx_shops is not added to the prices.

With the ESX inventory, Item Shop registers the items of esx_shops as esx_shops does, with the `weight` of each item (or esx_shops' `Config.DefaultItemWeight`).

> [!NOTE]
> Very old esx_shops versions keep their items in the database table `shops`, not in the config. Item Shop skips such zones and says so in the console. Put those shops into `shops.lua` and set `Config.Source = 'config'`.

## Without either

On a server without ox_inventory and esx_shops, Item Shop uses its own `shops.lua`: a 24/7, a liquor store and a hardware store at the usual places of the map. The drinks and food carry one name per framework. Change the items to the ones your inventory knows. See [Configuration](./configuration.md#the-own-shop-list).

## Stock

An item with `count` (ox_inventory or `shops.lua`) runs out. Item Shop counts the stock down from `count` until the server restarts:

- every shop point (counter or shopkeeper) has its own stock,
- all vending machines of a shop share one stock,
- every window `exports.di_shops:OpenShop` opens without a point shares one more stock of that shop.

## What carries over

- **Places, shopkeepers, blips:** yes.
- **Vending machines:** yes, from ox_inventory's `model`.
- **Items and prices:** yes, from the source.
- **Job groups, grades, licenses, currencies:** yes, from ox_inventory.
- **Stock:** yes, counted by Item Shop from the source's `count`, per shop point (see [Stock](#stock)).
- **The shop window:** no, that is Item Shop's.

---
order: 39
icon: i-lucide-store
---

# Marketplace

Marketplace (`di_marketplace`) lets players sell items to each other. A seller puts items from the inventory on the market with a price per unit. Other players buy all of it or a part, and the seller gets the money, also when offline. A chart shows what an item sold for over the last days.

## Features

- Listings straight from the inventory: pick a stack, set the price per unit and the quantity, done. The items leave the inventory with their metadata (durability, serial numbers, ...) and come back exactly like that.
- Partial purchases: a buyer takes 3 of a listing of 25, and the rest stays on sale.
- The seller is paid even when offline. The money waits in the database and is paid at the next login, with a message.
- A cancel from the listing's menu gives the items back.
- **Item value in the market**: the lowest and highest price on sale now, and a chart of the last days: the highest price of each day's sales as a blue line, the lowest as a green one, plus a dashed line at the cheapest offer. Hover a day for its prices.
- A **History** tab with every sale and purchase, and a chart of each day's money: earned grows up from the middle line, spent grows down.
- Price limits for every item or per item, a fee on every sale, an optional fee per listing, a limit of listings per player and a blacklist of items that can never be sold.
- Places from a list in `config.lua`, each with a trader (a ped or a prop), a blip, and a key prompt or ox_target. Optionally a command that opens the marketplace anywhere.
- Access for everyone, or only for jobs, gangs or an ace, for all places or per place.
- The server decides everything: the distance, the access, the price the buyer saw, the room in the inventory, the money. A purchase goes through completely or not at all.
- Hooks for your own rules and logs. Exports to open the marketplace and to read listings, market values and waiting payouts.
- English and German texts included. You can add your own language.

## Requirements

- [di_core](../di_core/README.md) 0.7.0 or newer, the free D.I-Store bridge, on Qbox, ESX or standalone.
- [ox_lib](https://github.com/overextended/ox_lib).
- [oxmysql](https://github.com/overextended/oxmysql). Marketplace keeps listings, sales and waiting payouts in three tables of its own, created on the first start.
- An inventory di_core supports: di_inventory, ox_inventory, qs-inventory or the ESX default inventory.

Optional:

| Resource | What it adds |
|----------|--------------|
| `ox_target` | The marketplace opens with the target on the trader instead of the key prompt. |

Metadata (durability, serial numbers) travels with the items on every inventory that has it. The ESX default inventory has no metadata: there an item is only its name and count.

## Installation

1. Put the resource into your `resources` folder. Keep the folder name `di_marketplace`.
2. Start it after `ox_lib`, `oxmysql`, `di_core` and your inventory in your `server.cfg`:

```bash
ensure ox_lib
ensure oxmysql
ensure di_core
ensure ox_inventory   # or your inventory
ensure di_marketplace
```

3. Restart your server. The tables are created on the first start.

The script ships with one place: a trader at Legion Square. Stand at the place you want in the game, take the coordinates of your character there and put them into `Config.Locations`, see [Places](./configuration.md#places).

A mistake in a place of `config.lua` is named in the server console. That place is left out and the rest still works.

> [!NOTE]
> These files stay editable when the resource is escrowed: `config.lua`, `locales/*.lua`, `server/open.lua` and `client/open.lua`. The screen (`html/`, its source in `web/`) is never escrowed.

## Using the marketplace

Walk up to the trader and press `E` (or use your target on him). The screen opens on **My listings**. `Escape` closes it. It also closes when you walk away or die.

### Selling

1. The upper left panel, **Inventory**, shows every stack you can sell. The badge is the count, the ring the durability. Type into the search or pick a type in the list to find an item.
2. Click a stack. The card **Add listing** shows it, and **Item value in the market** shows what it sells for right now and what it sold for on the last days.
3. Type the **Price per unit**. The empty field shows the lowest price allowed for the item, and it takes no more than the highest.
4. Type the **Quantity**, or press **Max** for the whole stack (at most `Config.Listings.maxQuantity`).
5. Press **Create listing**. The items leave your inventory and the listing shows under **Your listings**.

The three dots of a listing open its menu: it shows the price per unit, and **Cancel listing** gives the items back into your inventory.

When a listing sells, you get a message, and the money goes to your bank (`Config.Money.payout`). When you are offline, the money waits and is paid at your next login.

### Buying

1. Open the tab **Marketplace**. The left panel lists every item other players sell, with the units on sale.
2. Click an item. **Offers** lists its listings, the cheapest first. Change the order in the list next to the search.
3. Click an offer. The card **Buy item** shows it with its price per unit.
4. Type the **Quantity**, or press **Max** for all of it.
5. Press **Buy for ...**. The money is taken from your bank (`Config.Money.account`) and the items go into your inventory.

The purchase is refused when the seller changed the listing since you looked at it, when you do not have the money, or when the items do not fit. Nothing is taken then.

### History

The tab **History** lists your sales and purchases, the newest first. Click an entry for its price per unit and total. **Your trade** shows what you earned and spent on each of the last days.

## When something is refused

A refusal shows as a short notice in the top bar of the screen, or as a notification when the marketplace does not open. The most common ones:

| Message | Why |
|---------|-----|
| You cannot use this. | The place or the marketplace is kept for a job, gang or ace the player does not have. |
| You are too far away. | The player walked away from the trader. |
| This price is not allowed for this item. | The price is outside the limits of `Config.Prices`. |
| Not that many. | More than the listing holds, or more than `Config.Listings.maxQuantity`. |
| You have too many listings. Cancel one first. | The player has `Config.Listings.max` listings. |
| This item cannot be sold here. | The item is on `Config.Blacklist`, or `Open.CanList` said no. |
| You cannot pay the listing fee. | `Config.Fee.listing` is set and the player does not have it. |
| Your inventory changed. Try again. | The stack is no longer where it was, or holds fewer items now. |
| This listing no longer exists. | Somebody bought the rest, or the seller cancelled it. |
| This listing has changed. Look again. | The price or the quantity changed since the player looked. |
| You do not have enough money. | The buyer does not have the total. |
| Not enough room in your inventory. | The items of a purchase or a cancel do not fit. Nothing is taken. |
| You cannot buy your own listing. | Own listings are not on the market of their seller. |

Every text is in `locales/en.lua` and `locales/de.lua`, see [Customization](./customization.md#languages).

## Pages

- [Configuration](./configuration.md): places, access, money, fees, price limits, the blacklist and every setting.
- [Customization](./customization.md): languages, hooks, exports, events, the tables and the screen.

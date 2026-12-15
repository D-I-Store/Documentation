---
order: 3
---

# Customization

Change the texts, add a language, hook your own code into Marketplace, use it from other scripts and change the screen. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting: places, access, money, fees, prices, the blacklist. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screen. |
| `server/open.lua` | Server hooks: your own rule for using and for listing, the death check, durability, the seller's name, callbacks for list, cancel, sale and payout, the log. |
| `client/open.lua` | Client hooks: an extra rule before the marketplace opens, the death check, notifications, the prompt. |
| `images/` | Item pictures for inventories without their own. |
| `html/`, `web/` | The screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales['en']` to `Locales['fr']` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

A text missing in your file comes from English, with a note in the console.

| Keys | Where they show |
|------|-----------------|
| The first block (`msg_slow_down` to `msg_own`) | The refusals: a short notice on the screen, or a notification when the marketplace does not open. |
| `msg_listed`, `msg_cancelled`, `msg_bought` | The notice on the screen after an action. |
| `msg_sold`, `msg_payout` | The messages outside the screen: a listing sold, money of sales arrived. |
| `msg_prompt`, `msg_blip` | The prompt (`Open the %s`) and the name of a place without a `label`. |
| `category_<id>` | The names of the categories of `Config.Categories`. |
| `tab_market` to `nothing_found` | The texts of the screen: tabs, titles, columns, buttons and empty lists. |

The screen gets its texts from the same file. When a server's locale file lacks a text of the screen, the screen uses its own copy from `web/src/texts.json`. Item names come from your inventory.

## Server hooks

`server/open.lua`. `location` is a place as the script keeps it: `{ id, label, coords, jobs, gangs, ace }`, or `{ id = 'command' }` when the command opened the marketplace.

`listing` is a listing as it is saved:

| Field | Meaning |
|-------|---------|
| `id` | The listing's number. |
| `seller`, `sellerName` | The seller's identifier and the name other players see. |
| `item`, `label` | The item and its name. |
| `metadata` | The item's metadata, or `nil` without any. |
| `durability` | 0 to 100, or `nil`. |
| `quantity` | Units left on sale. |
| `price` | Price per unit. |
| `createdAt` | Unix seconds. |

`sale` is a sale as it is saved:

| Field | Meaning |
|-------|---------|
| `ref` | The sale's own key. |
| `listing` | The number of the listing it came from. |
| `item`, `label`, `quantity` | What was sold. |
| `price`, `total` | Price per unit, and what the buyer paid. |
| `fee`, `payout` | What the marketplace kept, and what the seller gets. |
| `seller`, `sellerName`, `buyer`, `buyerName` | Both sides: identifier and name. |
| `soldAt` | Unix seconds. |

| Hook | When it runs |
|------|--------------|
| `Open.CanUse(src, location)` | Your own rule, after the built-in checks (distance, `Config.Access` and the place's rules). It runs when the screen opens and on every request. Return `false` to refuse. A second value may name a locale key that starts with `msg_`; without one, the player sees `msg_no_access`. Default: `true`. |
| `Open.CanList(src, item, count, price, metadata)` | Your own rule before an item is listed, after the built-in checks (blacklist, price limits, listing limit). `metadata` is `{}` for an item without any. Return `false` to refuse, with an optional `msg_` key; without one, `msg_blocked`. Default: `true`. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No trading then, and the screen closes. Default: ped health, the death metadata of Qbox (`isdead`, `inlaststand`) and the `isDead` / `dead` state bags. Change `OpenClient.IsDead` the same way. |
| `Open.Durability(item, metadata)` | The durability from 0 to 100, or `nil` for an item without one (no ring and no bar on the screen). Default: `metadata.durability` (di_inventory, ox_inventory) or `metadata.quality` (qs-inventory). |
| `Open.PlayerName(src)` | The name other players see as the seller and in the history. Default: the character's name, else the FiveM name. |
| `Open.OnListed(src, listing)` | A listing was created. The items and a listing fee are taken. |
| `Open.OnCancelled(src, listing)` | A listing was cancelled. The items are back. |
| `Open.OnSold(buyerSrc, sale)` | A sale went through. The buyer has the items and paid; the seller's money is saved. |
| `Open.OnPayout(src, amount, count)` | Money of sales reached a seller: `amount` is the sum, `count` the number of sales it pays. |
| `Open.Log(src, action, data)` | Something happened on the marketplace, for your logs or a Discord webhook. See below. |

What `OnListed`, `OnCancelled`, `OnSold` and `OnPayout` return is ignored.

A hook runs protected. An error in it is named in the server console and the script goes on: a failed check counts as "no" (an error in `Open.IsDead` counts as dead).

Example: stolen items cannot be sold.

```lua
function Open.CanList(src, item, count, price, metadata)
    if metadata.stolen then return false, 'msg_blocked' end
    return true
end
```

The second value is a locale key, not a text. For a message of your own, add a key starting with `msg_` to every locale file (`msg_stolen = 'Nobody buys stolen goods here.'`) and return that key.

### The log

`Open.Log(src, action, data)` gets every event on the marketplace:

| `action` | `data` |
|----------|--------|
| `'list'` | The listing. |
| `'cancel'` | The listing. |
| `'buy'` | The sale. `src` is the buyer. |
| `'payout'` | `{ identifier, amount, count }`. |
| `'lost'` | `{ what, ... }`. Something could not be put back after a failure, for example the items of a listing whose saving failed while the inventory refused them back. `data` says what and how much: give it by hand. |

Default: a line in the server console while `Config.Debug` is on, and always for `'lost'`.

Example: a Discord webhook for every sale.

```lua
local WEBHOOK = 'https://discord.com/api/webhooks/...'

function Open.Log(src, action, data)
    if action ~= 'buy' and action ~= 'lost' then return end
    local text
    if action == 'buy' then
        text = ('%s bought %sx %s from %s for %s'):format(data.buyerName, data.quantity, data.label, data.sellerName, data.total)
    else
        text = 'lost: ' .. json.encode(data)
    end
    PerformHttpRequest(WEBHOOK, function() end, 'POST', json.encode({ content = text }),
        { ['Content-Type'] = 'application/json' })
end
```

## Client hooks

`client/open.lua`.

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen(locationId)` | Before the marketplace opens. Return `false` to block it, for example while handcuffed: `return not LocalPlayer.state.isCuffed`. The server checks the distance and the access itself. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed: the marketplace does not open then, and an open screen closes. The server checks the same in `Open.IsDead`. |
| `OpenClient.OnOpen(locationId)`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD meanwhile. |
| `OpenClient.Notify(message, kind)` | Every message outside the screen: a sale, a payout, a refusal when the marketplace does not open. `kind` is `'inform'`, `'success'` or `'error'`. Default: di_core's notification. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The `[E] Open the Marketplace` prompt in key mode. Default: di_core's text UI. `entity` is what it belongs to (outlined by di_interact) or `nil`. |

A client hook that raises an error is named in the client console (F8). An error in `CanOpen` or `IsDead` keeps the marketplace closed.

## Exports

Server:

```lua
-- Opens the marketplace for a player, as the prompt does. The player must stand at the place
-- ('command' works anywhere while Config.Command is on). Returns false when the player may not
-- use it right now.
exports.di_marketplace:OpenMarketplace(source, 'legion')

-- The listings of a character: a list of listings (see the table above).
local listings = exports.di_marketplace:GetListings(identifier)

-- The market value of an item: { item, lowest, highest, days = { { day, low, high }, ... } }.
-- lowest and highest are the prices per unit on sale now (nil without listings).
local value = exports.di_marketplace:GetMarketValue('water')

-- The money of sales that waits for a character who was offline when their items sold.
local waiting = exports.di_marketplace:GetPendingPayout(identifier)
```

Client:

```lua
-- Whether the marketplace screen is open.
exports.di_marketplace:IsOpen()

-- Closes the marketplace screen.
exports.di_marketplace:Close()
```

## Events

Server event for other scripts. Listen with `AddEventHandler`; clients cannot trigger it.

| Event | Arguments |
|-------|-----------|
| `di_marketplace:server:sold` | `buyerSrc`, `sale` (see the table above) |

```lua
AddEventHandler('di_marketplace:server:sold', function(buyerSrc, sale)
    print(('%s bought %sx %s for %s'):format(sale.buyerName, sale.quantity, sale.item, sale.total))
end)
```

## How a sale is paid

The buyer pays first, and the units leave the listing only if they are still there at the price the buyer saw. Then the sale and the seller's money are saved together, and the items go to the buyer. Should a step fail, the steps before it are undone: the buyer gets the money back, the units return to the listing.

The seller's money is saved as a payout in `di_marketplace_payouts` and paid right away when the seller is online, else at the next login (also after a restart of the resource). Each payout line is deleted before the money is given, so it is paid exactly once; if the money cannot be given, the line is written back and paid later.

## The tables

Marketplace creates three tables on the first start.

| Table | One line per | Columns |
|-------|--------------|---------|
| `di_marketplace_listings` | listing | `id`, `seller`, `seller_name`, `item`, `label`, `metadata` (JSON), `durability`, `quantity`, `price` (per unit), `created_at` |
| `di_marketplace_sales` | sale | `id`, `ref`, `listing_id`, `item`, `label`, `quantity`, `price`, `total`, `fee`, `payout`, `seller`, `seller_name`, `buyer`, `buyer_name`, `sold_at` |
| `di_marketplace_payouts` | money waiting for a seller | `id`, `identifier`, `amount`, `ref` (the sale), `created_at` |

Times are `os.time()` values. A sold-out or cancelled listing is deleted. Sales older than `Config.Market.keepDays` are deleted at every start.

### Deleted characters

`seller`, `buyer` and `identifier` hold the character's identifier: the citizenid on Qbox, the ESX identifier, the license on standalone.

**Qbox:** every new character gets a new citizenid, so nothing is inherited. To delete the listings and waiting payouts of a deleted character, add these lines to `characterDataTables` in `qbx_core/config/server.lua`:

```lua
{'di_marketplace_listings', 'seller'},
{'di_marketplace_payouts', 'identifier'},
```

The items of a deleted listing are gone with it. The sales stay as the history of the other side.

**ESX:** esx_multicharacter clears the tables with an `identifier` column when it deletes a character, so it finds `di_marketplace_payouts` itself. Listings of the character stay on sale; delete them by hand if you want them gone.

## The screen

The screen is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The texts and the currency come from `config.lua` and `locales/`, so most changes need no rebuild.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

The build writes `html/` again. `pnpm dev` opens the screen in a normal browser with sample data. The top of `web/src/dev.ts` lists the addresses for each state, for example `?tab=market&select=c4&offer=101&lang=de`. The font is Inter (SIL Open Font License), bundled with the screen.

---
order: 3
---

# Customization

Change the texts, add a language, hook your own code into Item Shop and change the shop window. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `shops.lua` | The own shop list (`Config.Source = 'config'`). |
| `locales/*.lua` | The texts, one file per language, in the game and in the shop window. |
| `server/open.lua` | Server hooks: an extra rule per shop, licenses, how money is taken, given back and paid out, a callback per purchase and sale. |
| `client/open.lua` | Client hooks: an extra rule before a shop opens, the prompt, notifications, open and close callbacks. |
| `html/`, `web/` | The shop window and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D-I Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The shop window gets its texts from the same file. Item names come from your inventory, shop names from the source.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanShop(src, shopType)` | When a shop opens and before every purchase, after every built-in check. Return `false` and a message to refuse. |
| `Open.HasLicense(src, license)` | Whether the player holds an item's license. Qbox and QBCore: the `licences` metadata; ESX: esx_license (or the `user_licenses` table). Change it for your own license system. |
| `Open.Charge(src, currency, method, amount, reason)` | Takes the money. `currency` is `'money'` (then `method` is `'cash'` or `'bank'`), `'black_money'` or an item name. |
| `Open.Refund(src, currency, method, amount, reason)` | Gives money back: the price of paid items that did not fit into the pockets, or the part already taken when a payment in several currencies fails. Return `true` when it is given back. `false` or an error is printed in the server console as a failed refund. |
| `Open.Balance(src, currency, method)` | What the player has of a currency, checked before charging. |
| `Open.Payout(src, amount, reason)` | Pays for goods sold back (cash by default). |
| `Open.OnBuy(src, data)` | After a purchase, for your logs. `data` holds `shop`, `lines` (`name`, `quantity`, `price`, `currency`) with what the player got, `totals` with what they paid in the end (refunds taken off) and `method`. |
| `Open.OnSell(src, data)` | After a sale: `shop`, `name`, `quantity`, `price`. |

Example: a Discord log for big purchases.

```lua
function Open.OnBuy(src, data)
    if (data.totals.money or 0) >= 5000 then
        PerformHttpRequest('https://discord.com/api/webhooks/...', function() end, 'POST',
            json.encode({ content = ('%s spent $%s at %s'):format(GetPlayerName(src), data.totals.money, data.shop) }),
            { ['Content-Type'] = 'application/json' })
    end
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpenShop(shopType)` | Before a shop opens. Return `false` to block it, for example while handcuffed. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | The `[E] 24/7 Supermarket` prompt in key mode. |
| `OpenClient.Notify(message, kind)` | Messages outside the window. |
| `OpenClient.OnOpen(shopType)`, `OpenClient.OnClose()` | The window opened or closed, for example to hide your HUD meanwhile. `shopType` is the shop's key. When a script switches the open window to another shop, `OnClose` runs, then `OnOpen` with the new shop. |

## Exports

```lua
-- Server: open a shop for a player from your own script (job group and Open.CanShop still apply).
-- Without a point, the shop has a stock of its own (see Your shops, Stock).
exports.di_shops:OpenShop(source, 'General')

-- Server: the same at its second point, with the range check and that point's stock.
exports.di_shops:OpenShop(source, 'General', 2)

-- A window that is already open switches to the new shop.

-- Server: every shop as Item Shop reads it.
local shops = exports.di_shops:GetShops()

-- Whether a shop window is open.
exports.di_shops:IsShopOpen(source)   -- server
exports.di_shops:IsShopOpen()         -- client

-- Client: close the window.
exports.di_shops:CloseShop()
```

## The shop window

The window is a small Vue app: `html/` holds the built files the game loads, `web/` the source. Colours, payment methods and the number format come from `config.lua`, so most changes need no rebuild.

To change the window itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the window in a normal browser with sample data. The font is Barlow (SIL Open Font License), bundled with the window.

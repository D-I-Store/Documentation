---
order: 3
---

# Customization

Change the texts, add a language, hook your own code into Item Shop, add shops from your own scripts and change the shop window. Everything here stays editable when the resource is escrowed.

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

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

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
| `Open.HasLicense(src, license)` | Whether the player holds an item's license. Qbox: the `licences` metadata; ESX: esx_license (or the `user_licenses` table). Change it for your own license system. |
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
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The `[E] 24/7 Supermarket` prompt in key mode. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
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

-- Server: every shop as Item Shop reads it, with the shops of other scripts.
local shops = exports.di_shops:GetShops()

-- Whether a shop window is open.
exports.di_shops:IsShopOpen(source)   -- server
exports.di_shops:IsShopOpen()         -- client

-- Client: close the window.
exports.di_shops:CloseShop()
```

## Shops from your own scripts

A script of yours can add a shop of its own, for example a tool shop next to a farm. It looks and works like every other shop: blip, shopkeeper, target or key prompt, the same window, the same checks and hooks. The definition is one entry of `shops.lua` (see [Configuration](./configuration.md)).

```lua
-- Server, in your own resource.
local function addShop()
    local ok, reason = exports.di_shops:RegisterShop('my_farm:tools', {
        name = 'Tool Shed',
        blip = { id = 566, colour = 25, scale = 0.7 },
        inventory = {
            { name = 'axe', price = 150 },
            { name = 'pickaxe', price = 200, count = 20 },
        },
        locations = { vec3(2030.5, 4980.2, 41.1) },
        targets = {
            { loc = vec4(2030.5, 4980.2, 41.1, 225.0), ped = 's_m_m_gardener_01', scenario = 'WORLD_HUMAN_CLIPBOARD' },
        },
        groups = nil, -- everyone
    })
    if not ok then print('tool shop not added: ' .. reason) end
end

CreateThread(function()
    if GetResourceState('di_shops') == 'started' then addShop() end
end)

-- di_shops restarted: its shops from other scripts are gone, so add yours again.
AddEventHandler('onResourceStart', function(resource)
    if resource == 'di_shops' then addShop() end
end)

-- Take it away yourself (it also goes on its own when your resource stops).
exports.di_shops:RemoveShop('my_farm:tools')
```

| Export | What it does |
|--------|--------------|
| `RegisterShop(id, def)` | Adds the shop under `id` and answers `true`. A wrong definition is refused: the answer is `false` and the reason, for example `inventory[2] needs a name and a price from 0 to 1000000000` or `locations[1] is not a position on the map`. The server console prints it too. The same `id` again replaces the shop: its stock starts anew and a window open at it closes with the message that the shop has changed. |
| `RemoveShop(id)` | Takes the shop away. Answers `true` when there was one. |

- Pick an `id` your resource owns, for example `my_farm:tools`. An `id` that is already a shop of your source (`General`, `TwentyFourSeven`, ...) is refused. In the first half second after di_shops starts, its source is not read yet: a shop registered then whose `id` the source also has answers `true`, but the source's shop wins and the console says so. An `id` with your resource's name in it never collides.
- Any resource may replace or remove any registered shop. A shop belongs to the resource that registered it last and goes when that resource stops.
- Positions are `vec3`, `vec4` or plain tables `{ x = ..., y = ..., z = ... }`. A `vec4` or a `w` in a target's `loc` turns the shopkeeper. `ped = false` in a target means no shopkeeper, only the target zone. A shop without `locations`, `targets` and `model` opens only with `OpenShop`.
- When your resource stops, its shops go with it. Every player sees a shop appear and disappear at once, without a reconnect. A shop with `groups` is only sent to the members of those jobs or gangs, and comes or goes when a player's job or gang changes. A player with that window open gets it closed and the message that the shop has closed.
- `GetShops()` lists these shops too, each with `resource`: the resource that registered it. `OpenShop`, `Config.BuyBack` (with the `id` as key), `Open.CanShop` and `Open.OnBuy` work with them as with every other shop.

## The shop window

The window is a small Vue app: `html/` holds the built files the game loads, `web/` the source. Colours, payment methods and the number format come from `config.lua`, so most changes need no rebuild.

To change the window itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the window in a normal browser with sample data. The font is Barlow (SIL Open Font License), bundled with the window.

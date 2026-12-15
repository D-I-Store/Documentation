---
order: 3
---

# Customization

Change the texts, add a language, hook your own code into Farming and change the screens. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `routes.lua` | The routes: items, shops, spots, workers, buyers, places and prices. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screens. |
| `server/open.lua` | Server hooks: your own rule before work, what happens after a round, how a sale is paid, which vehicles a player may use, trunks, the shop script, the death check. |
| `client/open.lua` | Client hooks: an extra rule before an interaction, the prompt, notifications, the progress bar, callbacks for work and screens. |
| `html/`, `web/` | The screens and their source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The screens get their texts from the same file. Item names come from your inventory. The names of routes, spots, workers, buyers and shops are the `label` fields in `routes.lua`, the names of a route's own items the `label` in its `items`.

A way of working you add to `Config.Styles` gets its texts here too: for a style named `fish`, add `prompt_fish = 'Fish'` and `progress_fish = 'Fishing'`.

## Server hooks

`server/open.lua`. `place` is a spot, a worker or a buyer as `routes.lua` describes it, with `kind` (`'spot'`, `'worker'` or `'buyer'`), `id`, `route`, `label` and its own fields.

| Hook | When it runs |
|------|--------------|
| `Open.CanWork(src, action, place)` | Your own rule, after every built-in check. `action` is `'gather'`, `'process'` or `'sell'`. It runs when the work or the screen starts and again before every round and every sale. Return `false` and a message to refuse. |
| `Open.OnRound(src, action, data)` | A round ended and paid out. For `'gather'`, `data` holds `place`, `point`, `items` (a list of `item` and `amount`) and `tool`: what is left of the tool's durability after the spot's `toolWear` (`nil` without wear, or where the inventory keeps none). For `'process'` it holds `place`, `recipe`, `items`, `round`, `rounds` and `trunk` (`true` when the goods came from a trunk). |
| `Open.Pay(src, place, pay, amount, reason)` | Pays for a sale. `pay` is `{ kind = 'account', account = 'cash' }` or `{ kind = 'item', item = 'black_money' }`. Return exactly `true` when paid. The goods are already taken and come back with every other answer. |
| `Open.CanTakePay(src, place, pay, amount)` | Whether the player has room for a payment made with an item. Not asked for accounts, also not when the account is an item on your server (black money on Qbox). |
| `Open.OnSold(src, data)` | After a sale, for your logs. `data` holds `place`, `lines` (`item`, `quantity`, `price`), `total` and `pay`. |
| `Open.CanUseVehicle(src, entity, plate)` | Whether the player may process from the trunk of this vehicle. Default: the keys of qbx_vehiclekeys when it runs, otherwise the player was the last one in the driver's seat. |
| `Open.Trunk.available`, `.open`, `.count`, `.canCarry`, `.add`, `.remove` | The trunk of a vehicle as an inventory, through di_core's `DI.Trunk` functions: di_inventory and ox_inventory. Change them if your inventory gives other scripts another way into its trunks. `available` says whether trunks are offered at all. A trunk that takes longer than 3 seconds to open is left out for a minute. |
| `Open.RegisterShop(id, def)` | Puts up a shop of `routes.lua`. `id` is `di_farming:<route>:<number>`, `def` a shop as di_shops' `shops.lua` describes one (`name`, `blip`, `groups`, `inventory`, `locations`, `targets` with the ped). Default: `exports.di_shops:RegisterShop`. Return exactly `true` when the shop stands, or `false, 'waiting'` while your shop script is installed but not started, stopped or still starting (farming tries once more after 5 seconds and puts the shops up when it starts, without a console line); anything else is named once in the console. Put another shop script here if you use one. When di_shops restarts, the shops are put up again. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. Default: ped health, the death metadata of Qbox and the `isDead` / `dead` state bags. |

A hook that raises an error is named in the server console. The request it belonged to is then refused, and a sale it was meant to pay gives the goods back.

Example: mining in a route of yours with the key `ore` needs a level from your skill script, and every round gives skill points.

```lua
function Open.CanWork(src, action, place)
    if action == 'gather' and place.route == 'ore' and exports.my_skills:Get(src, 'mining') < 5 then
        return false, 'You need mining level 5.'
    end
    return true
end

function Open.OnRound(src, action, data)
    if action == 'gather' and data.place.route == 'ore' then
        exports.my_skills:Add(src, 'mining', 1)
    end
end
```

Tools wear on their own with `toolWear` in `routes.lua`, see [Tool wear](./configuration.md#tool-wear). Example: a message when the tool is nearly worn out.

```lua
function Open.OnRound(src, action, data)
    if action == 'gather' and data.tool and data.tool > 0 and data.tool <= 10 then
        TriggerClientEvent('di_farming:client:notify', src, 'Your tool will not last much longer.', 'inform')
    end
end
```

Example: a route of yours with the key `wood` pays into a company account instead of the player's pocket.

```lua
function Open.Pay(src, place, pay, amount, reason)
    if place.route == 'wood' then
        exports.my_banking:AddToSociety('lumber', amount)
        return true
    end
    if pay.kind == 'item' then return DI.AddItem(src, pay.item, amount) end
    return DI.AddMoney(src, pay.account, amount, reason)
end
```

Return exactly `true` when the money is booked. Every other answer counts as not paid and the goods go back to the player, so a way to pay that returns nothing would pay and still hand the goods back.

## Client hooks

`client/open.lua`. `place` holds `kind`, `id`, `label` and, for a spot, `style` and `tool`.

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanInteract(place)` | Before the player starts to gather or opens a worker or a buyer. Return `false` to block it, for example while handcuffed. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The prompt in key mode, for example `[E] Chop (Lumber yard)` at a spot with that label. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | Every message outside the screens. |
| `OpenClient.ShowProgress(info)`, `OpenClient.HideProgress()` | The progress bar of a round. Return `true` from `ShowProgress` when you showed your own bar; then the built-in one stays hidden. Without your own bar, Farming uses [Progress & Prompt](../interact/README.md) (`di_interact`) when it runs, and its built-in bar otherwise. `info` holds `kind`, `label`, `detail`, `duration` (milliseconds), `round`, `rounds`, `left`, `total` and `hint`. |
| `OpenClient.OnWorkStart(place)`, `OpenClient.OnWorkEnd(place)` | The work started or ended, for example to lock your own menus meanwhile. |
| `OpenClient.OnOpen(place)`, `OpenClient.OnClose()` | A screen opened or closed, for example to hide your HUD meanwhile. |

Example: the progress bar of ox_lib instead of the built-in one. The server keeps the time of the round, so the bar only shows it and cannot be cancelled; the cancel key of Farming still works.

```lua
function OpenClient.ShowProgress(info)
    CreateThread(function()
        lib.progressBar({ duration = info.duration, label = info.label, canCancel = false })
    end)
    return true
end

function OpenClient.HideProgress()
    if lib.progressActive() then lib.cancelProgress() end
    return true
end
```

## Exports

The ids below (`wood_spot_1`, `export_buyer_1`) are examples: use the ids of your own places (see [Ids](./configuration.md#ids)).

```lua
-- Server: the routes as Farming reads them: spots, workers, buyers and shops by id, and the
-- items of the routes by name.
local routes = exports.di_farming:GetRoutes()

-- Server: whether a player gathers or processes right now.
-- false, or 'gather' | 'process' and the id of the place.
local kind, placeId = exports.di_farming:IsWorking(source)

-- Server: stop a player's work from your own script (handcuffs, a jail).
exports.di_farming:StopWork(source)

-- Server: what a point of a spot has left, and its full stock.
local left, full = exports.di_farming:GetStock('wood_spot_1', 1)

-- Server: fill a spot up again right away (every point, or one).
exports.di_farming:Restock('wood_spot_1')
exports.di_farming:Restock('wood_spot_1', 2)

-- Server: the current prices of a buyer by item, and the seconds until his next draw.
local prices, seconds = exports.di_farming:GetPrices('export_buyer_1')

-- Server: draw new prices for every buyer right now.
exports.di_farming:RollPrices()

-- Client: whether the player works, and whether a screen is open.
exports.di_farming:IsWorking()
exports.di_farming:IsScreenOpen()

-- Client: stop the work (as the cancel key does), close the open screen.
exports.di_farming:StopWork()
exports.di_farming:CloseScreen()
```

## Events

Server events for other scripts. Listen with `AddEventHandler`; clients cannot trigger them.

| Event | Arguments |
|-------|-----------|
| `di_farming:server:gathered` | `src`, `spotId`, `point`, `items` (a list of `item` and `amount`) |
| `di_farming:server:processed` | `src`, `workerId`, `recipe`, `round` |
| `di_farming:server:sold` | `src`, `buyerId`, `lines` (`item`, `quantity`, `price`), `total`, `pay` |
| `di_farming:server:pricesChanged` | `draw` (the number of the draw), `buyers` (the ids of the buyers with new prices) |

```lua
AddEventHandler('di_farming:server:sold', function(src, buyerId, lines, total)
    print(('%s sold goods worth %s at %s'):format(GetPlayerName(src), total, buyerId))
end)
```

## The screens

The worker's screen, the buyer's screen and the progress bar are one small Vue app: `html/` holds the built files the game loads, `web/` the source. Colours, the currency and the number format come from `config.lua`, the texts from the locale files, so most changes need no rebuild.

To change the screens themselves:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the screens in a normal browser with sample data; the buttons at the top left switch between the worker, the buyer and the progress bar. The font is Barlow (SIL Open Font License), bundled with the screens. The icons are Font Awesome Free.

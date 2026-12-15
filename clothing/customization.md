---
order: 3
---

# Customization

Change the texts, add a language, set prices per player, send the money to a shop's account, add your own rules and change the screen itself. Everything here stays editable when the resource is escrowed.

## Texts and languages

The texts are in `locales/en.lua` and `locales/de.lua`, for the game and the screen alike. To add a language, copy `locales/en.lua` to `locales/<code>.lua`, change `Locales.en` to `Locales.<code>` and translate the values. Set `Config.Locale = '<code>'`, or keep `'auto'` and set the code in di_core. A text that is missing in your file comes from English, and the console names it once.

A few texts take values:

| Text | Value |
|------|-------|
| `style`, `color` | The number of the style or the colour ("Style 3"). |
| `cart_count_clothing`, `cart_count_tattoo` | The number of lines in the cart. The `_one` texts are used for one. |
| `cart_line` | The category and the line ("Jackets · Luxury"), the name in the cart. |
| `tattoo_name` | The pack and the number ("Beach 3"). |
| `removal` | The name of a tattoo, for its removal in the cart. |
| `prompt_clothing`, `prompt_tattoo` | The key. |
| `paid`, `not_enough` | The amount, with the currency. |
| `tattoo_limit` | `Config.Tattoos.max`. |

## Server hooks

`server/open.lua`:

| Hook | When | Return |
|------|------|--------|
| `Open.CanUse(src, action, shop)` | Before a shop opens (`action = 'open'`) and before each purchase (`'buy'`), after every built-in check. | `false, 'message'` refuses. |
| `Open.GetPrice(src, shop, item, price)` | For every price the screen shows and the server charges. `item` is `{ kind = 'clothing', category, collection, line }`, `{ kind = 'tattoo', zone }` or `{ kind = 'removal', zone }`. | The price for this player. |
| `Open.Charge(src, method, amount, reason)` | Takes the money of a cart. | `true` when paid. |
| `Open.Refund(src, method, amount, reason)` | Gives money back when a paid look could not be stored. | `true` when given back. |
| `Open.Deposit(src, shop, amount)` | After a purchase: where the money goes. Default: nowhere. | Nothing. |
| `Open.Log(src, action, data)` | `'buy'`, `'refund'` and `'owed'`, for your logs or a Discord webhook. | Nothing. |
| `Open.IsDead(src)` | Whether the player is dead or downed. | `true` blocks shopping. |
| `Open.LoadTattoos`, `Open.SaveClothing`, `Open.SaveTattoos` | Only with `Config.Appearance = 'custom'`: your own storage. The comments in the file name the format. | See the file. |

20 percent off for the police:

```lua
function Open.GetPrice(src, shop, item, price)
    if DI.HasJob(src, 'police') then return math.floor(price * 0.8) end
    return price
end
```

## Client hooks

`client/open.lua`:

| Hook | When |
|------|------|
| `OpenClient.CanOpen(shop)` | Before the request to open a shop. `false` stops it, e.g. while handcuffed. |
| `OpenClient.IsDead()` | Whether the player is dead or downed. An open screen closes. |
| `OpenClient.Sync(system, stored)` | When the screen closes after a purchase: hands the stored look to illenium-appearance or skinchanger, so what they remember matches the player again. |
| `OpenClient.ShowPrompt(text)`, `OpenClient.HidePrompt()` | The "[E] Clothing Store" prompt. Default: di_core's text UI. |
| `OpenClient.Notify(message, kind)` | Every message of the shop. Default: di_core's notification. |
| `OpenClient.OnOpen(shop)`, `OpenClient.OnClose(shop, bought)` | The screen opened or closed, e.g. to hide your HUD. Default: the minimap goes away (`Config.Camera.hideRadar`). |

## Exports

Server:

| Export | Returns |
|--------|---------|
| `exports.di_clothing:IsShopOpen(src)` | Whether the player has a shop open. |
| `exports.di_clothing:GetShops()` | Every shop: `{ [id] = { id, kind, label, position, radius, groups } }`. |
| `exports.di_clothing:GetStorage()` | Where looks are stored: `'di_charcreator'`, `'illenium'`, `'esx_skin'`, `'own'` or `'custom'`. |

Client:

| Export | What it does |
|--------|--------------|
| `exports.di_clothing:OpenShop(shopId)` | Opens a shop, e.g. from your own menu. The player still has to stand in it: the server checks it. Without an id the shop the player stands in. |
| `exports.di_clothing:CloseShop()` | Closes the screen. |
| `exports.di_clothing:IsShopOpen()` | Whether the screen is open. |

## The screen

The screen is a Vue page in `web/`, built into `html/`. To change it, run in `web/`:

```bash
pnpm install
pnpm dev     # the screen in your browser with sample data
pnpm build   # writes html/
```

The browser page takes `?kind=tattoo` for the parlor, `?lang=de` for German and `?accent=` for another colour. Restart the resource after `pnpm build`.

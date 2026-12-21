---
order: 5
---

# Customization

Change the texts, add a language, set prices per player, send the money to the workshop's account, add your own rules and change the screen itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `shops.lua` | The shops. |
| `parts.lua` | The parts and their prices. |
| `locales/*.lua` | The texts, one file per language, in the game and on the screen. |
| `server/open.lua` | Server hooks: an extra rule per action, the price per player, how it is paid and where the money goes, your own vehicle table, a log, the dead check. |
| `client/open.lua` | Client hooks: an extra rule before the screen opens, the prompt, the notifications, the progress bar of a step, the marks, callbacks for the screen and the work. |
| `html/`, `web/` | The screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The screen gets its texts from the same file. The names of the rows are the texts `part_<id>`, the paints `color_<index>`, the wheel families `wheels_<id>`.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanUse(src, action, shop, vehicle)` | Before each action, after every built-in check. `action` is `'open'` (the screen), `'buy'` or `'mount'` (one step of the work by hand). Return `false` and a message to refuse. |
| `Open.GetPrice(src, shop, part, value, price)` | Returns what a part costs this player. `price` is the price of `parts.lua`. The screen shows the returned price, and that price is charged. |
| `Open.Charge(src, method, amount, reason)` | Takes the price of a cart from an account. Return `true` when paid. |
| `Open.Refund(src, method, amount, reason)` | Gives money back for parts that were paid and not mounted, and for a purchase that could not be saved in the vehicle table. |
| `Open.Deposit(src, shop, amount)` | Runs after a cart was paid (not for a purchase that is booked back because it could not be saved): send the money to the account of the workshop's job here. Default: nowhere. |
| `Open.FindVehicle(plate)` | With `Config.Storage = 'custom'`: return `{ owner = <identifier> }` for a vehicle of your table, or `nil`. |
| `Open.SaveVehicle(plate, changes, removed, props)` | With `Config.Storage = 'custom'`: write the tuning. `changes` is what was bought in the names ox_lib and ESX use (`{ modEngine = 2, color1 = 27 }`), `removed` the names to take out of the stored state, `props` the whole state of the vehicle. Return `true` when stored. |
| `Open.Log(src, action, data)` | For your logs or a Discord webhook. `action` is `'buy'`, `'mount'`, `'refund'` or `'owed'`. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. |

A discount for mechanics:

```lua
function Open.GetPrice(src, shop, part, value, price)
    if DI.HasJob(src, 'mechanic') then return math.floor(price * 0.8) end
    return price
end
```

Only while a mechanic is on duty:

```lua
function Open.CanUse(src, action, shop, vehicle)
    if action == 'buy' and DI.CountJob('mechanic', true) == 0 then
        return false, 'No mechanic is on duty.'
    end
    return true
end
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanOpen(shop, vehicle)` | Before the screen opens. Return `false` to refuse, for example while handcuffed. |
| `OpenClient.IsDead()` | Whether the player counts as dead or downed. An open screen closes then. |
| `OpenClient.GetProperties(vehicle)` | The whole state of a vehicle in the format your vehicle table stores. Only asked for where the table takes nothing but a whole state. |
| `OpenClient.OnApplied(vehicle, lines)` | Parts were put on a vehicle for good. `lines` is a list of `{ slot, value }`. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The prompt in a shop and at a mark. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | The messages of the shop. |
| `OpenClient.Progress(options, part, vehicle)` | One step of the work by hand. Return `true` when it ran to its end. |
| `OpenClient.DrawMark(coords, color)` | The mark at a spot with work left, drawn every frame while the mechanic is near. |
| `OpenClient.OnOpen(shop, vehicle)`, `OpenClient.OnClose()` | The screen opened or closed, for example to hide your HUD. |
| `OpenClient.OnWorkStart(vehicle, lines)`, `OpenClient.OnWorkEnd(vehicle, finished)` | The work by hand started or ended. |

## Exports

Client:

| Export | What it does |
|--------|--------------|
| `exports.di_tuning:OpenTuning(shopId)` | Opens the screen of a shop for the vehicle the player drives, for example from your own menu. Without an id, the shop the vehicle stands in. The vehicle still has to stand in the shop. |
| `exports.di_tuning:CloseTuning()` | Closes the screen. |
| `exports.di_tuning:IsTuningOpen()` | Whether the screen is open. |
| `exports.di_tuning:HasWork()` | Whether parts wait to be mounted by this player. |

Server:

| Export | What it does |
|--------|--------------|
| `exports.di_tuning:IsTuningOpen(src)` | Whether the player has the screen open. |
| `exports.di_tuning:HasWork(src)` | Whether the player has parts left to mount. |
| `exports.di_tuning:GetShops()` | Every shop: `{ [id] = { id, label, position, radius, groups } }`. |
| `exports.di_tuning:GetListPrice(partId, value)` | The price of `parts.lua` for a value of a part. |

## The screen

The screen is a Vue page. Its build is in `html/`, its source in `web/`:

```bash
cd web
pnpm install
pnpm dev      # the screen in the browser, with sample data
pnpm build    # writes html/
```

In the browser, the address takes switches for the sample data: `?tab=wheels`, `?cart=1`, `?lang=de`, `?accent=%23E11D48`.

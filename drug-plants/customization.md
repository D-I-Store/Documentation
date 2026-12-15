---
order: 4
---

# Customization

Change the texts, add a language, connect your dispatch, evidence and selling scripts, add your own rules and change the plant card itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and on the plant card. |
| `server/open.lua` | Server hooks: extra rules for planting, for each action at a plant and for packing and selling, the harvest amount, the data on the harvested item, evidence, dispatch, the sell price and how it is paid, a log, the dead check. |
| `client/open.lua` | Client hooks: extra rules for the prompt and the planting preview, the prompt, notifications, the work bar, and callbacks when the card opens and closes. |
| `html/`, `web/` | The plant card and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`.
3. Set `Config.Locale = 'fr'`.

The plant card gets its texts from the same file. The name of a strain is the text `strain_<key>`, for example `strain_green_leaf` for a strain with the key `green_leaf`. A strain without such a text shows the `label` of its config entry. The locale files ship no strain names, only a commented example.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanPlant(src, strain, coords)` | Before a seed is planted, after every built-in check. `strain` is the key in `Config.Strains`, `coords` is `{ x, y, z }`. Return `false` and a message to refuse. |
| `Open.CanUse(src, action, plant)` | Before each action at a plant, after every built-in check. `action` is `'open'` (the card), `'water'`, `'fertilize'`, `'harvest'`, `'dig'` or `'destroy'`. Return `false` and a message to refuse. |
| `Open.GetHarvest(src, plant, amount)` | Returns how many items a harvest gives. `amount` is what the strain's range, the quality and the fertiliser made of it. |
| `Open.GetHarvestMetadata(src, plant, metadata)` | Returns the data written on the harvested item, or `nil` for a plain item. `metadata` is what `Config.Quality.metadata` wrote (`potency`, `strain` = the strain's key, `description`), or `nil`. It reaches every inventory that keeps item data, through di_core. Packing reads `potency` and `strain`. Do not use an inventory's own keys: `quality` is the durability of qs-inventory. |
| `Open.OnDestroyed(src, plant)` | A police officer destroyed a plant: the place for your evidence script. |
| `Open.Dispatch(src, action, coords, plant)` | With the chance of `Config.Police.alert`, after `action` = `'plant'` or `'harvest'`. Empty by default: call your dispatch script here. |
| `Open.CanProcess(src, action, place)` | Before packing (`action` = `'pack'`) and selling (`'sell'`). `place` is the entry of the config, or `nil` for the packing table. Return `false` and a message to refuse. |
| `Open.GetSellPrice(src, buyer, item, price)` | Returns what a buyer pays for one piece. `price` is what the buyer rolled. |
| `Open.Payout(src, account, amount, reason)` | Pays for sold goods. Return `true` when paid. Default: di_core's `AddMoney`. |
| `Open.Log(src, action, data)` | After `'plant'`, `'water'`, `'fertilize'`, `'harvest'`, `'dig'`, `'destroy'`, `'remove'` (staff), `'pack'` and `'sell'`, and for `'owed'`: items that could not be given back on their own. For your logs or a Discord webhook. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No gardening then. Add your death script's check here if it uses its own. |

A hook that raises an error is named in the server console. A hook that decides something (a rule, the dead check, the payout) then refuses the action, and what was taken comes back. A hook that only changes a value or reports something is skipped. Neither leaves a plant locked or a player stuck.

### The plant table

The hooks, the exports and the events get a plant as a table:

| Field | Content |
|-------|---------|
| `plant.id` | The plant's number. |
| `plant.owner` | The identifier of the player who planted it (citizenid on Qbox, the ESX identifier). |
| `plant.strain`, `plant.label` | The key in `Config.Strains` and the strain's name. |
| `plant.coords`, `plant.heading`, `plant.bucket` | Where it stands: `{ x, y, z }`, its heading and its routing bucket. |
| `plant.status` | `'growing'`, `'dry'`, `'ripe'` or `'dead'`. `'unknown'` for a plant whose strain left the config. |
| `plant.stage`, `plant.stages` | The stage it shows and how many its strain has. |
| `plant.growth`, `plant.water`, `plant.quality` | 0 to 100 each. |
| `plant.fertilized` | `true` while a dose works. |
| `plant.secondsLeft` | Seconds until it is ready, if it never runs dry. |
| `plant.harvests` | How often it was harvested (regrowing strains). |
| `plant.plantedAt` | When it was planted, as unix time. |

### Extra rules

Only gang members plant, and nobody harvests while handcuffed:

```lua
function Open.CanPlant(src, strain, coords)
    local gang = DI.GetGang(src)
    if not gang or gang.name == 'none' then return false, 'Only gangs grow here.' end
    return true
end

function Open.CanUse(src, action, plant)
    if action == 'harvest' and Player(src).state.isCuffed then
        return false, 'Not while handcuffed.'
    end
    return true
end
```

One more item per harvest for a skill:

```lua
function Open.GetHarvest(src, plant, amount)
    if exports.my_skills:GetLevel(src, 'farming') >= 5 then return amount + 1 end
    return amount
end
```

### Dispatch and evidence

`Config.Police.alert` sets how often `Open.Dispatch` runs. Put your dispatch script's call into it:

```lua
function Open.Dispatch(src, action, coords, plant)
    exports['my_dispatch']:CustomAlert({
        coords = vec3(coords.x, coords.y, coords.z),
        message = action == 'harvest' and 'Suspicious harvest' or 'Suspicious gardening',
        jobs = Config.Police.jobs,
    })
end
```

`Config.Police.evidence` hands an item to the officer who destroys a plant. For anything more, use the hook:

```lua
function Open.OnDestroyed(src, plant)
    exports.my_evidence:Add(src, 'plant', { strain = plant.label, owner = plant.owner, coords = plant.coords })
end
```

### Your own selling script

The harvest and the packed bags are normal items, so any script that buys items can sell them. Turn the built-in buyers off:

```lua
Config.Buyers.enabled = false
```

To keep the buyers and change what they pay or how:

```lua
-- 10 % more for one gang.
function Open.GetSellPrice(src, buyer, item, price)
    if DI.HasGang(src, 'ballas') then return math.floor(price * 1.1) end
    return price
end

-- Pay in marked bills instead of money.
function Open.Payout(src, account, amount, reason)
    return DI.AddItem(src, 'marked_bills', 1, { worth = amount })
end
```

### Server events

For other scripts on the server (local events, not sent by players):

```lua
AddEventHandler('di_drugplants:server:planted', function(src, plant) end)
AddEventHandler('di_drugplants:server:harvested', function(src, plant, item, amount, quality) end)
-- reason = 'dig', 'destroy', 'admin' or 'export'. src is nil for the console and the export.
AddEventHandler('di_drugplants:server:removed', function(plant, reason, src) end)
AddEventHandler('di_drugplants:server:packed', function(src, item, amount) end)
-- lines = { { item, amount, price }, ... }
AddEventHandler('di_drugplants:server:sold', function(src, buyerId, lines, total) end)
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanInteract(plant)` | Before a plant shows its prompt and before the card is asked for. Return `false` to block it, for example while handcuffed. |
| `OpenClient.CanPlace(strain, coords)` | Before the planting preview turns green at a spot. Return `false` and a short text to keep it red. It only colours the preview: the rule itself belongs into `Open.CanPlant` on the server. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The `[E]` prompt at a plant, a packing place or a buyer, and the keys of the planting preview. Default: di_core's text UI. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | A refusal while the card is closed. Default: di_core's notification. |
| `OpenClient.Work(kind, options)` | A piece of work with a bar. `kind` is `'plant'`, `'water'`, `'fertilize'`, `'harvest'`, `'dig'`, `'destroy'`, `'pack'` or `'sell'`, `options` is ox_lib's progress format. Return `true` when the player went through with it. Default: di_core's progress bar. |
| `OpenClient.OnOpen(plant)`, `OpenClient.OnClose()` | The plant card opened or closed, for example to hide your HUD meanwhile. |

On the client, `plant` is `{ id, strain, label, coords, stage, stages, status }`.

Example: a minigame before every harvest. The server measures the time of the work itself, so a minigame may take longer than the bar, but not shorter:

```lua
function OpenClient.Work(kind, options)
    if kind == 'harvest' and not exports.my_minigame:Play() then return false end
    return DI.Progress(options)
end
```

A hook in `client/open.lua` that raises an error is named in the client console (F8) and counts as no answer, so it never blocks the plants.

## Exports

```lua
-- Server: one plant, or nil.
local plant = exports.di_drugplants:GetPlant(12)

-- Server: every plant, or the plants of one player.
-- target = a server id or an identifier (citizenid on Qbox, the ESX identifier).
local all = exports.di_drugplants:GetPlants()
local mine = exports.di_drugplants:GetPlants(source)

-- Server: the plants around a place, nearest first.
local near = exports.di_drugplants:GetPlantsNear(vec3(2220.0, 5577.0, 53.8), 50.0)

-- Server: removes a plant for good. True when it was there.
exports.di_drugplants:RemovePlant(12)

-- Server: plants without a seed and without the planting rules, for your own scripts.
-- Returns the plant's id, or false and 'invalid' or 'database'.
local id = exports.di_drugplants:CreatePlant(source, 'green_leaf', vec3(2220.0, 5577.0, 53.8), {
    heading = 90.0,
    bucket = 0,
    water = 100,      -- 0 to 100
    growth = 0,       -- 0 to 100
})

-- Server: sets the water level of a plant, for rain or a sprinkler script. True when written.
exports.di_drugplants:SetWater(12, 100)

-- Server: the strains as the script runs them, and the buyers of this start with their prices.
local strains = exports.di_drugplants:GetStrains()
local buyers = exports.di_drugplants:GetBuyers()   -- { { id, label, coords, prices = { item = price } }, ... }

-- Server: uses an item of the script for a player, for an inventory with its own use action.
exports.di_drugplants:UseItem(source, 'seed_green_leaf')

-- Client: the card, the planting preview and the nearest plant.
exports.di_drugplants:IsCardOpen()
exports.di_drugplants:CloseCard()
exports.di_drugplants:IsPlacing()
exports.di_drugplants:OpenPlant(12)                 -- false when this game does not know the plant
local nearest = exports.di_drugplants:GetNearestPlant()   -- or GetNearestPlant(5.0); nil when there is none
```

`OpenPlant` is for your own interaction, for example a radial menu. The server still checks the distance. `CreatePlant` puts the height where you say: use the height of the ground, not of the player.

Rain that waters every plant outdoors, as an example:

```lua
for _, plant in ipairs(exports.di_drugplants:GetPlants()) do
    if plant.status ~= 'dead' and plant.water < 60 then
        exports.di_drugplants:SetWater(plant.id, 60)
    end
end
```

## The card

The plant card is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The colours and the side come from `config.lua`, the texts from `locales/`, so most changes need no rebuild. The picture of the harvest tool comes from your inventory through di_core (see [Items](./items.md#pictures)). The growth on the card is counted in Lua, with the same code the server decides with: the page only draws what it is sent.

To change the card itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the card in a normal browser with sample data. The address steers it, for example `?state=dry`, `?state=ripe&lang=de`, `?state=dead`, `?police=1`, `?other=1` (not the player's plant), `?side=left` or `?error=1`. The font is Barlow (SIL Open Font License), bundled with the card.

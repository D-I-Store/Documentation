---
order: 4
---

# Customization

Change the texts, add a language, connect your dispatch, evidence and selling scripts, add your own rules and change the cook screen itself. Everything here stays editable when the resource is escrowed.

## What stays editable

| File | What it holds |
|------|---------------|
| `config.lua` | Every setting. |
| `locales/*.lua` | The texts, one file per language, in the game and on the cook screen. |
| `server/open.lua` | Server hooks: extra rules for setting a lab up, cooking, helping, packing and selling, the purity and the data on the item, the gas mask check, dispatch, the fire, the sell price and how it is paid, a log, the dead check. |
| `client/open.lua` | Client hooks: an extra rule for the prompt, the prompt, notifications, the work bar, callbacks when the screen opens and closes, and what fumes, fire and a burned lab do in the game. |
| `html/`, `web/` | The cook screen and its source. |

## Languages

English and German ship with the script. `Config.Locale = 'auto'` follows di_core, so one setting there covers every D.I-Store script.

To add a language:

1. Copy `locales/en.lua` and name the copy after the language code, for example `locales/fr.lua`.
2. In the copy, change `Locales.en` to `Locales.fr` and translate the texts. Keep every `%s`, and keep `%%` where a percent sign is meant.
3. Set `Config.Locale = 'fr'`.

The cook screen gets its texts from the same file. Names that come from the config have a text of their own, which wins over the `label` of the config entry:

| Text | Names |
|------|-------|
| `recipe_<key>` | A recipe, for example `recipe_crystal`. |
| `step_<key>` | A step, for example `step_heat`. |
| `event_<key>` | An event, for example `event_foam`. |
| `grade_<key>` | A grade of `Config.Purity.grades`, for example `grade_high`. It is also the word in the label of a graded item (`item_graded`, `Crystal Tray (high)`). |

A recipe, step or event you add yourself needs either such a text in every language file or a `label` in the config.

## Server hooks

`server/open.lua`:

| Hook | When it runs |
|------|--------------|
| `Open.CanInstall(src, plate, model)` | Before a lab kit is set up in a vehicle, after every built-in check. Return `false` and a message to refuse. |
| `Open.CanCook(src, lab, recipe)` | Before a cook starts, after every built-in check and before the items are taken. `recipe` is the key in `Config.Recipes`. Return `false` and a message to refuse. |
| `Open.CanHelp(src, cook, lab)` | Before a second player joins a cook as the helper. `cook` is the server id of the cook. Return `false` and a message to refuse. As shipped anybody at the lab can join, and the cook can send them away. |
| `Open.GetPurity(src, cook, purity, outcome)` | Returns the purity of a batch that is handed out, 0 to 100. `outcome` is `'done'` or `'salvaged'`. |
| `Open.GetMetadata(src, item, purity, metadata)` | Returns the data written on the tray and the bags, on every inventory that keeps metadata. `metadata` is what `Config.Purity.metadata` wrote (`{ purity, description }`), or `nil`. Keep `purity` in it: packing and the buyers read it. |
| `Open.SupportsMetadata()` | Whether the purity can be written on items at all. Default: the inventory di_core uses keeps metadata and keeps two purities apart, also when a player drags one stack onto another (di_inventory and ox_inventory). The ESX default inventory and qs-inventory answer false. |
| `Open.HasMask(src)` | Whether a player is protected from the fumes. Default: the mask item of `Config.Fumes` is carried. |
| `Open.Dispatch(src, reason, coords, lab)` | With the chance of `Config.Alert`. `reason` is `'vent'`, `'smoke'` or `'fire'`. Empty by default: call your dispatch script here. |
| `Open.OnFire(src, lab, coords, outcome, destroyed)` | The lab burned or blew up. `outcome` is `'fire'` or `'explosion'`, `destroyed` says whether the kit is lost. The script has already ended the cook and started the effect. |
| `Open.CanProcess(src, action, place)` | Before packing (`action` = `'pack'`) and selling (`'sell'`). `place` is the buyer's entry of the config, `nil` for packing. Return `false` and a message to refuse. |
| `Open.GetSellPrice(src, buyer, item, purity, grade, price)` | Returns what a buyer pays for one bag. `price` is what the buyer pays for this purity. |
| `Open.Payout(src, pay, amount, reason)` | Pays for sold bags. `pay` is `{ kind = 'account', account }` or `{ kind = 'item', item }`. Return exactly `true` when paid. |
| `Open.CanTakePay(src, pay, amount)` | Whether the player has room for a payment made with an item. |
| `Open.Log(src, action, data)` | After `'install'`, `'remove'`, `'start'`, `'finish'`, `'fail'`, `'collect'`, `'pack'` and `'sell'`, and for `'owed'`: items that could not be given back on their own. For your logs or a Discord webhook. |
| `Open.IsDead(src)` | Whether the player counts as dead or downed. No cooking then, and a running cook ends. Add your death script's check here if it uses its own. |

A hook that raises an error is named in the server console. A hook that decides something (a rule, the dead check, the payout) then refuses the action, and what was taken comes back. A hook that only changes a value or reports something is skipped. Neither leaves a lab locked or a player stuck.

> [!IMPORTANT]
> `Open.Payout` has to return exactly `true`. The bags are already taken when it runs and come back with every other answer, so an own way to pay that returns nothing would pay and hand the bags back.

### The lab and the cook

The hooks, the exports and the events get a lab as a table:

| Field | Content |
|-------|---------|
| `lab.key` | `v:<plate>` for a vehicle, `p:<id>` for a fixed lab. |
| `lab.kind` | `'vehicle'` or `'place'`. |
| `lab.plate`, `lab.model` | Vehicles: the plate and the model name from `Config.Lab.models`. |
| `lab.id` | Fixed labs: the id from the config. |
| `lab.label` | The title of its screen. |
| `lab.owner` | The identifier of the player who set the kit up (citizenid on Qbox, the ESX identifier). `nil` for a fixed lab. |
| `lab.coords` | `{ x, y, z }`, where it stands right now. `nil` for a vehicle that is not on the map. |
| `lab.cooking` | `true` while a cook runs in it. |

And a cook:

| Field | Content |
|-------|---------|
| `cook.lab` | The lab, as above. |
| `cook.recipe` | The key in `Config.Recipes`. |
| `cook.cook`, `cook.helper` | The server ids. `helper` is `nil` without one. |
| `cook.step`, `cook.steps` | The step it is in and how many the recipe has. |
| `cook.purity`, `cook.danger` | 0 to 100 each. |
| `cook.seconds` | Seconds since the start. |

### Extra rules

Only gang members build labs, and no cook starts without police in town:

```lua
function Open.CanInstall(src, plate, model)
    local gang = DI.GetGang(src)
    if not gang or gang.name == 'none' then return false, 'Only gangs build labs.' end
    return true
end

function Open.CanCook(src, lab, recipe)
    if DI.CountJob(Config.Police.jobs, true) < 2 then return false, 'Not enough police in town.' end
    return true
end
```

A purity bonus for a skill, and a helper only from the same gang:

```lua
function Open.GetPurity(src, cook, purity, outcome)
    if exports.my_skills:GetLevel(src, 'chemistry') >= 5 then return purity + 5 end
    return purity
end

function Open.CanHelp(src, cook, lab)
    local mine, theirs = DI.GetGang(src), DI.GetGang(cook)
    if not mine or not theirs or mine.name ~= theirs.name then return false, 'Not your crew.' end
    return true
end
```

The result of `Open.GetPurity` is kept between 0 and 100. An answer that is no number changes nothing.

### Dispatch

`Config.Alert` sets how often `Open.Dispatch` runs. Put your dispatch script's call into it:

```lua
function Open.Dispatch(src, reason, coords, lab)
    local messages = { vent = 'Chemical smell reported', smoke = 'Smoke from a parked camper', fire = 'Vehicle fire' }
    exports['my_dispatch']:CustomAlert({
        coords = vec3(coords.x, coords.y, coords.z),
        message = messages[reason],
        jobs = Config.Police.jobs,
    })
end
```

For a fire department or an evidence script, use the fire hook:

```lua
function Open.OnFire(src, lab, coords, outcome, destroyed)
    exports.my_evidence:Add('lab_fire', coords, { plate = lab.plate, owner = lab.owner })
end
```

### A mask that has to be worn

By default the gas mask protects while it is in the pockets. To ask your clothing script instead:

```lua
function Open.HasMask(src)
    return exports.my_clothing:IsWearingMask(src) == true
end
```

### Your own selling script

The trays and the bags are normal items, so any script that buys items can sell them. Turn the built-in buyers off:

```lua
Config.Buyers.enabled = false
```

On the ESX default inventory, or with `Config.Purity.metadata = false`, your script tells the purity by the item name (`meth_bag_high`). With metadata it reads `purity` from the item's data.

To keep the buyers and change what they pay or how:

```lua
-- 10 % more for one gang.
function Open.GetSellPrice(src, buyer, item, purity, grade, price)
    if DI.HasGang(src, 'lost') then return math.floor(price * 1.1) end
    return price
end

-- Into a gang fund instead of the pockets.
function Open.Payout(src, pay, amount, reason)
    local gang = DI.GetGang(src)
    if not gang or gang.name == 'none' then return false end
    exports.my_gangs:AddMoney(gang.name, amount)
    return true
end
```

### Server events

For other scripts on the server (local events, not sent by players):

```lua
-- src is nil when a script created the lab for an identifier.
AddEventHandler('di_methlab:server:installed', function(src, lab) end)
-- reason = 'player', 'admin', 'fire' or 'export'. src is nil for the console and the export.
AddEventHandler('di_methlab:server:removed', function(lab, reason, src) end)

AddEventHandler('di_methlab:server:started', function(src, cook) end)
-- outcome = 'done' or 'salvaged'. The tray waits in the lab from here on.
AddEventHandler('di_methlab:server:finished', function(src, cook, purity, outcome) end)
-- reason = 'burned', 'left', 'died', 'drove_off', 'vehicle_gone', 'disconnect', 'idle' or 'removed'.
-- A batch that was left with the danger at Config.Danger.abandonAt or above reports 'burned'.
AddEventHandler('di_methlab:server:failed', function(src, cook, reason) end)

AddEventHandler('di_methlab:server:collected', function(src, lab, item, amount, purity) end)
AddEventHandler('di_methlab:server:packed', function(src, item, amount, purity) end)
-- lines = { { item, amount, price, purity }, ... }
AddEventHandler('di_methlab:server:sold', function(src, buyerId, lines, total) end)
```

## Client hooks

`client/open.lua`:

| Hook | When it runs |
|------|--------------|
| `OpenClient.CanInteract(kind, data)` | Before a lab or a buyer offers its prompt or its target. `kind` is `'lab'` (`data` = `{ vehicle }` or `{ place }`) or `'buyer'` (`data` = `{ id, label }`). Return `false` to block it, for example while handcuffed. |
| `OpenClient.ShowPrompt(text, entity)`, `OpenClient.HidePrompt()` | The `[E]` prompt at a lab and at a buyer. Default: di_core's text UI. `entity` is what it belongs to (outlined by di_interact) or `nil`. |
| `OpenClient.Notify(message, kind)` | A message of the script while the screen is closed. Default: di_core's notification. |
| `OpenClient.Work(kind, options)` | A piece of work with a bar. `kind` is `'install'`, `'remove'`, `'pack'` or `'sell'`, `options` is ox_lib's progress format. Return `true` when the player went through with it. Default: di_core's progress bar. |
| `OpenClient.OnOpen()`, `OpenClient.OnClose()` | The cook screen opened or closed, for example to hide your HUD meanwhile. |
| `OpenClient.Fumes(damage)` | The player stands in the fumes without a mask. Default: a short haze, a cough and the damage. |
| `OpenClient.Fire(damage)` | The player stands at a burning lab. Default: the damage. |
| `OpenClient.Burned(outcome, vehicle, coords)` | The player's own lab burned or blew up. Runs once, only in the cook's game. Default: a fire hurts the engine (`Config.Danger.fire.engine`), an explosion is a real one. |

Example: a minigame before a lab is set up. The server measures the time of the work itself, so a minigame may take longer than the bar, but not shorter:

```lua
function OpenClient.Work(kind, options)
    if kind == 'install' and not exports.my_minigame:Play() then return false end
    return DI.Progress(options)
end
```

Example: the damage of the fumes goes through your medical script instead of the health bar:

```lua
function OpenClient.Fumes(damage)
    exports.my_medical:AddPoison(damage)
end
```

A hook in `client/open.lua` that raises an error is named in the client console (F8) and counts as no answer, so it never blocks the lab.

## Exports

```lua
-- Server: every lab, as the hooks get it.
local labs = exports.di_methlab:GetLabs()

-- Server: whether the vehicle with this plate holds a lab kit.
local isLab = exports.di_methlab:HasLab('ABC 123')

-- Server: puts a kit into a vehicle without the item and without the checks.
-- owner = a server id or an identifier. model is optional.
-- Returns true, or false and 'invalid', 'exists' or 'database'.
local ok, why = exports.di_methlab:CreateLab('ABC 123', source, 'journey')

-- Server: takes a kit out for good, without giving the item back. A cook that runs in it ends.
-- True when it was there. False and 'tray_waiting' while a finished tray waits in it:
-- its cook has to take the tray out first.
exports.di_methlab:RemoveLab('ABC 123')

-- Server: the cook a player runs or helps in, or nil. And every cook that runs right now.
local cook = exports.di_methlab:GetCook(source)
local cooks = exports.di_methlab:GetCooks()

-- Server: ends the cook a player runs, for example when your police script arrests them.
-- The batch is treated as left (Config.Cook.onLeave and Config.Danger.abandonAt). True when a cook ended.
exports.di_methlab:StopCook(source)

-- Server: the recipes as the script runs them, and the buyers of this start with what they pay.
local recipes = exports.di_methlab:GetRecipes()
local buyers = exports.di_methlab:GetBuyers()   -- { { id, label, coords, prices = { item = { low, mid, high, pure } } }, ... }

-- Server: uses an item of the script for a player, for an inventory with its own use action.
-- data is optional: what the inventory knows about the used item ({ slot, metadata }).
exports.di_methlab:UseItem(source, 'lab_kit')

-- Client: the screen.
exports.di_methlab:IsScreenOpen()
exports.di_methlab:IsCooking()                -- the screen shows a running cook, as cook or helper
exports.di_methlab:CloseScreen()              -- as Esc does
exports.di_methlab:OpenLab(vehicle)           -- false when the entity is no networked vehicle
```

`OpenLab` is for your own interaction, for example a radial menu. The server still checks that the vehicle holds a kit and that the player stands at its back.

A police script that seizes a lab, as an example:

```lua
RegisterNetEvent('my_police:seizeLab', function(plate)
    local src = source
    if not DI.HasJob(src, Config.Police.jobs) then return end
    if exports.di_methlab:RemoveLab(plate) then
        DI.AddItem(src, 'evidence_lab_kit', 1, { plate = plate })
    end
end)
```

## The screen

The cook screen is a small Vue app: `html/` holds the built files the game loads, `web/` the source. The colours, the side and the keys come from `config.lua`, the texts from `locales/`, so most changes need no rebuild. The page only draws what the server sends: the gauges, the step, the purity and the danger about once a second and after every press. It counts nothing itself.

To change the screen itself:

```bash
cd web
pnpm install
pnpm build
```

`pnpm dev` opens the screen in a normal browser with sample data. The address steers it:

| Address | What it shows |
|---------|---------------|
| `?state=ready` | The start: recipe, ingredients, **Start the cook**. |
| `?state=missing` | An ingredient is missing. |
| `?state=cooldown` | The lab has to air out. |
| `?state=running` | A cook with both gauges in the green. |
| `?state=out` | A gauge outside its range, the danger rising. |
| `?state=event` | An event with its countdown. |
| `?state=waiting` | A step that waits for its ingredient. |
| `?state=helper` | The helper's screen. |
| `?state=helped` | The cook's screen while a helper is in, with the button that sends the helper away. |
| `?state=done`, `?state=salvaged` | A finished batch with its purity. |
| `?state=failed`, `?state=lost` | A burned lab and a lost batch. |

Add `&lang=de` for German, `&side=left` for the other side, `&error=1` for a refusal. The font is Barlow (SIL Open Font License), bundled with the screen.

## What a modified game could still do

The server runs the whole cook. The gauges, the events, the purity, the danger, every item, every price and every time are counted on the server, and a game only sends which control was pressed, which lab it wants to open and which recipe to start. No number a game sends is ever used. Requests are limited per player, malformed ones are counted, and every action checks the distance, the items and the state of the lab again.

Some things are left to the game, because only a game can do them, and a player with a modified game could change them:

| What | Why the server cannot stop it | What limits it |
|------|-------------------------------|----------------|
| Pressing the right control at the right moment with a script | The screen has to show the gauges and the event, so a script can read them as well. A script that cooks is the same to the server as a very attentive player. | It still takes the full time of the recipe, one cook per player, the cooldowns and the limit. The time of the next event is never sent. |
| Skipping the animation of a work bar | The animation plays in the game. | The server measures the time itself: an answer that comes early is refused. |
| Ignoring the damage of fumes and fire, not showing smoke | Health and particles belong to the game. | The server decides who is hit and tells the game. Run an anticheat against god mode. |
| Not creating the explosion or the engine damage of the own lab | Explosions and vehicle damage are created by a game. | The cook, the batch and the kit are gone on the server either way. |
| Standing somewhere else than the server believes | The server reads positions from OneSync, which gets them from the games. | An anticheat against teleporting. Every action is checked against that position. |
| Claiming a running engine is off, as the driver of the vehicle | Engine state and speed come from the game that controls the vehicle. | The cook has to be on foot, and the vehicle may not move from its place. |
| Learning whether a vehicle nearby holds a lab without walking up to it | The prompt needs that answer. | Only for vehicles within 30 metres, a few times per second at most. A lab that is set up or taken out is told to the games within the same 30 metres only. There is no list of labs for a game. |
| Seeing where every buyer of this start stands, also without a blip | The games place the buyers' peds. | The prices are never sent. Selling still needs the player to stand at the buyer. |
| Seeing smoke from further away | Every game within `Config.Smoke.range` is told where a lab smokes. | Nothing outside that range is told. |

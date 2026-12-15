---
order: 2
---

# Configuration

The routes are in `routes.lua`: what is gathered, processed and sold, where, for how much. Every other setting is in `config.lua`.

No routes are preset: every route on your server is one you build. `routes.lua` ships empty (`Routes = {}`), with one complete example route below it as a comment. The code on this page shows fields and places as examples; none of them ship as a route.

## Routes

One block per route holds everything: its items, the shop that sells its tool, the spots (gather), the workers (process) and the buyers (sell). Each list may be missing: a route can be a single buyer.

```lua
Routes = {
    wood = {
        label = 'Lumber yard',
        items = { ... },
        shops = { ... },
        spots = { ... },
        workers = { ... },
        buyers = { ... },
    },
}
```

| Field | Meaning |
|-------|---------|
| `label` | The name of the route. A place without a `label` of its own uses it. A label that is not a text is named in the console, and the route's key is used. |
| `groups` | Only these jobs or gangs, for everything in the route. See [Jobs and gangs](#jobs-and-gangs). |
| `items` | The items of the route, handed to your inventory at the start. See [Items of a route](#items-of-a-route). |
| `shops` | Shops that sell to the players, for example the route's tool. See [Shops](#shops). |
| `spots`, `workers`, `buyers` | The places of the route. |

To add a route, copy the commented example at the bottom of `routes.lua` (`example`: its items, a tool seller, a spot, a worker with one recipe and a buyer, with every field) between the braces of `Routes = {}` and remove the comment marks (`--`). Give it a key of its own and change the coordinates, labels, peds, items and prices. Copy it again for every further route. Restart `di_farming` after a change.

While `Routes` is empty, the console says so at the start:

```bash
[di_farming] routes.lua has no routes yet. The documentation explains how to build one (farming/configuration.md).
```

Take the coordinates where you stand in the game: a `vec3` for each point of a spot, a `vec4` with your heading for a worker, a buyer or a shop. Use your position at standing height; peds and props are put on the ground.

A mistake in a route (a missing field, a wrong value) is named in the console at the start with its route and place. The place with the mistake is left out, or the field falls back to its default where the line says so; the rest keeps working.

### Ids

Every place gets an id from its route key and its position in the list. In a route with the key `wood`, for example, the first spot is `wood_spot_1`, the second worker `wood_worker_2` and the first buyer `wood_buyer_1`. Hooks, exports and events name places by this id. Give a spot, worker or buyer an `id` of its own in `routes.lua` if you want a name that stays when you reorder the list. A shop is `di_farming:<route>:<number>`, for example `di_farming:wood:1`.

## Items of a route

```lua
items = {
    log = { label = 'Log', weight = 2000 },
    axe = { label = 'Axe', weight = 1500, description = 'Sharp' },
},
```

| Field | Default | Meaning |
|-------|---------|---------|
| `label` | (required) | The name players see. |
| `weight` | `0` | Grams. Left out: 0, and the console names it. |
| `description` | none | A line in the inventory. |
| `stack` | `true` | `false`: every unit gets its own slot. A tool with durability does not stack unless you set `true`. |
| `close` | `true` | `false`: the inventory stays open when the item is used. |
| `image` | `<name>.png` | The file name of its picture in the inventory. |
| `durability` | none | `true`: the item carries a durability from 0 to 100, new ones start at 100. A tool that a spot wears (`toolWear`) gets it by itself. |
| `usable` | `false` | `true` marks the item as usable in the inventory. di_farming registers no use of its own. |

At the start, di_farming hands these items to your inventory through di_core. Item names are lower case. An item your inventory already has stays exactly as it is. The rest depends on the inventory:

| Inventory | What happens |
|-----------|--------------|
| di_inventory | Added at the start, usable at once. |
| ESX default inventory, ox_inventory on ESX | Written into the `items` table of your database: usable after the next server restart. |
| ox_inventory on Qbox or standalone, qs-inventory | The console prints a block to paste into `ox_inventory/data/items.lua` or `qs-inventory/shared/items.lua`, once per start. |

The script keeps running when an item is missing: only the places that hand out or take an item the inventory does not know yet cannot do so until it does. The same item in two routes is read from the first route (by key, in alphabetical order); a second spec that differs is named in the console once. An item a route uses but does not list in `items` must exist in your inventory: the console names those a moment after the start. More in [Items](./items.md).

## Shops

```lua
shops = {
    {
        label = 'Tools',
        ped = 's_m_m_gardener_01',
        coords = vec4(-570.00, 5300.00, 70.20, 90.0),
        scenario = 'WORLD_HUMAN_CLIPBOARD',
        sells = {
            { item = 'axe', price = 150 },
        },
        blip = true,
    },
},
```

| Field | Default | Meaning |
|-------|---------|---------|
| `label` | the route's | The title of the shop and of its blip (a `label` inside `blip` is not used for a shop). |
| `ped` | none | The shopkeeper. Without one, the shop has a ground marker. |
| `scenario` | none | A scenario the shopkeeper plays. Needs a `ped`; without one it is named in the console and left out. |
| `coords` | (required) | Position and heading, as `vec4`. |
| `sells` | (required) | What the shop sells: `item`, a whole `price` (0 or more) and an optional `currency`: `'money'` (default) or an item such as `'black_money'`. A line without an item name or with a wrong price is named in the console and left out. |
| `range` | di_shops' | Metres from which the shopkeeper can be used. |
| `blip`, `groups` | none | See [Blips](#blips) and [Jobs and gangs](#jobs-and-gangs). `blip = true` uses `Config.Blips.shop`. |

The shops are put up through [di_shops](../item-shop/README.md) when it runs: they look and pay like every other shop of your server and go when di_farming stops. When di_shops starts after di_farming, or restarts, the shops are put up again then. While di_shops is stopped or still starting, the shops wait without a console line: they are tried once more after 5 seconds, and put up when di_shops starts. Without di_shops installed, the console says once that they are not put up; everything else of the route works. `Open.RegisterShop` in `server/open.lua` is the place to use another shop script.

## Spots

```lua
{
    label = 'Ore mine',
    tool = 'pickaxe',
    toolWear = 2,
    style = 'mine',
    gives = {
        { item = 'iron_ore', min = 1, max = 2 },
        { item = 'sulfur_ore', min = 1, max = 1, chance = 0.25 },
    },
    stock = 25,
    seconds = 8,
    respawn = { 6, 10 },
    model = 'prop_rock_4_big2',
    range = 4.0,
    points = {
        vec3(2963.90, 2778.60, 40.90),
        vec3(2925.50, 2771.00, 43.70),
    },
    blip = true,
}
```

| Field | Default | Meaning |
|-------|---------|---------|
| `label` | the route's | Shown in the prompt and on the blip. |
| `tool` | `false` | The item the player must carry. It is not used up. `false` means bare hands. |
| `toolWear` | `0` | Durability (0 to 100) the tool loses per round that gave something. At 0 the tool is broken and the work stops. `0` means the tool never wears. Another value is named in the console and wears nothing. Without a `tool` it is named too and has no effect. |
| `style` | `'pick'` | The way of working, a name from `Config.Styles`: `'chop'`, `'mine'` or `'pick'`. |
| `anim` | the style's | An own animation for this spot: `{ dict = '...', clip = '...', flag = 1 }`. |
| `prop` | the style's | An own tool in the hand: a model name, `{ model, bone, pos, rot }` as in `Config.Styles`, or `false` for empty hands. |
| `gives` | (required) | What a round gives: `item`, `min`, `max` and an optional `chance`. Without a `chance` the item comes every round; `0.25` means one round in four. |
| `stock` | `20` | Units a point gives before it is used up. |
| `seconds` | `6` | How long a round takes. |
| `respawn` | `{ 5, 8 }` | Minutes until a used-up point is back, drawn between the two numbers. |
| `model` | none | The prop that stands at every point while it has stock: a model name, a list of names (one per point, in turn), or `false` when the place is part of the map, like a tree. One of GTA's own plants shows the outline of di_interact only once its model is named there, see [A model without an outline](../interact/configuration.md#a-model-without-an-outline). |
| `points` | (required) | The places, as `vec3`. A spot is one place or an area with several. |
| `range` | `Config.Gather.range` | Metres from a point where the work starts and where the player has to stay. Raise it for a big prop. |
| `id` | `<route>_spot_<n>` | An own id, see [Ids](#ids). |
| `blip`, `groups` | none | See [Blips](#blips) and [Jobs and gangs](#jobs-and-gangs). |

### How gathering works

1. The player walks up to a point and presses the key (or uses the target). The server checks the place, the job, the stock and the tool (carried and not broken), then starts the first round.
2. The animation of the spot (or of its style) plays, the tool is in the hand and the progress bar runs. The server keeps the time of the round itself.
3. When the time is over, the server checks again that the player is still there, and hands out the round. A round that gave something wears the tool by `toolWear`. The next round starts on its own.
4. The work ends when the player presses the cancel key (`X`), walks away, gets into a vehicle or dies, when the pockets are full, when the point is used up, or when the tool is gone or broken. The round that was running then does not pay out.

### Tool wear

The wear goes through di_core, so it works on every inventory that keeps item metadata: `metadata.durability` on di_inventory and ox_inventory, `info.quality` on qs-inventory. A tool without a value counts as new (100). With several tools of the same kind, the one with the most durability is used first. A broken tool stays in the inventory; the player needs another one. The ESX default inventory keeps no metadata: there tools never wear and never break. With di_core older than 0.5.0 the console says so at the start; a held tool then counts as usable and never wears.

### Stock

Every point has its own stock, and every unit handed out comes out of it. What does not fit into the pockets goes back into the stock. Two players at the same point share it: together they never get more than it holds.

A point with no stock left disappears for everyone, with its prop, its prompt and its target, and comes back after its respawn time. While working, the built-in progress bar of Farming shows what the point has left (`14 left`); turn that off with `Config.Gather.showStock = false`. The bar of di_interact shows only the label. The stock is kept in memory: a restart of `di_farming` fills every point up.

## Workers

```lua
{
    label = 'Foundry',
    ped = 's_m_m_dockwork_01',
    coords = vec4(1109.40, -2008.30, 31.00, 55.0),
    recipes = {
        { needs = { { item = 'iron_ore', amount = 5 } }, gives = { item = 'iron', amount = 1 }, seconds = 12 },
        {
            needs = { { item = 'iron', amount = 3 }, { item = 'charcoal', amount = 1 } },
            gives = { item = 'steel', amount = 1 },
            seconds = 15,
        },
    },
    blip = true,
}
```

| Field | Default | Meaning |
|-------|---------|---------|
| `label` | the route's | The title of the screen, the prompt and the blip. |
| `ped` | none | The model of the worker. Without one, a ground marker (key) or a target zone marks the place. |
| `scenario` | none | A scenario the ped plays, for example `'WORLD_HUMAN_CLIPBOARD'`. |
| `coords` | (required) | Position and heading, as `vec4`. |
| `recipes` | (required) | What he makes. Each recipe has `needs` (a list of `item` and `amount`), `gives` (`item` and `amount`), `seconds` per round (default `10`) and an optional `label`. Without a `label` the recipe shows the name of its product. |
| `trunk` | `true` | `false`: this worker never works from a trunk. |
| `range` | `Config.Processing.range` | Metres from the worker where the screen opens and where the player waits. |
| `blip`, `groups` | none | See below. |

### How processing works

1. The player opens the worker's screen. It lists the recipes, what a round needs and gives, what the player has of every good, and how many rounds that is enough for.
2. The player picks a recipe and the rounds and presses **Start processing**. The screen closes and a progress bar shows the round.
3. At the end of every round, the server takes the goods and hands over the product. A round is all or nothing: if the product does not fit, the goods come back and the work stops.
4. The player waits at the worker. Whoever is not there when a round ends gets nothing for it and loses nothing: the work stops. The cancel key (`X`) stops it at once.

The server cuts the rounds to what the goods are really enough for, and to `Config.Processing.maxRounds`.

### Goods from a trunk

With di_inventory and ox_inventory, the screen also lists the vehicles that stand within `Config.Processing.vehicleRange` metres of the worker and that the player may use. A click on one works from its trunk: the goods leave the trunk and the products go into it. The trunks are reached through di_core.

- Which vehicles the player may use is decided in `Open.CanUseVehicle` (`server/open.lua`): the keys of qbx_vehiclekeys when it runs, otherwise the player was the last one in the driver's seat. Put your own key script there.
- A trunk that does not open within 3 seconds (the inventory may first ask the game of the vehicle's owner) is left out of the list for a minute.
- If the vehicle drives off, the work stops at the end of the running round.
- qs-inventory and the ESX default inventory give no way into trunks: the screen shows the pockets only. `Open.Trunk` in `server/open.lua` holds the functions to change if your inventory can do it.

## Buyers

```lua
{
    label = 'Export trader',
    ped = 's_m_m_dockwork_01',
    coords = vec4(1181.64, -3113.75, 6.03, 89.3),
    buys = {
        { item = 'log', min = 18, max = 26 },
        { item = 'steel', min = 380, max = 460 },
    },
    pay = { 'cash', 'bank' },
    blip = true,
}
```

| Field | Default | Meaning |
|-------|---------|---------|
| `label`, `ped`, `scenario`, `coords` | | As for a worker. |
| `description` | a standard line | The line under the title of the screen. |
| `buys` | (required) | What he buys: `item`, `min` and `max`. The price of one unit is drawn between the two, both included. `price = 20` sets a fixed price. |
| `pay` | `'cash'` | How he pays. An account: `'cash'`, `'bank'`, `'black'` or any account of di_core's `Config.Accounts`. A list of accounts (`{ 'cash', 'bank' }`): the player picks. An item: `{ item = 'black_money' }`, one item per unit of money. See [Marked money](./items.md#marked-money). |
| `prices` | `Config.Prices.interval` | Minutes between two draws of his prices, for example `30`, at least 1. A value below 1 becomes 1; a value that is no number above 0 uses the default. Both are named in the console. |
| `limit` | none | The most units he buys per hour: `200` (per player) or `{ amount = 200, per = 'everyone' }` (all players together). |
| `range` | `Config.Selling.range` | Metres from the buyer where the screen opens. |
| `blip`, `groups` | none | See below. |

### Prices

```lua
Config.Prices = {
    interval = 60,
    announce = false,
}
```

| Option | Meaning |
|--------|---------|
| `interval` | Minutes after which a buyer draws new prices within his ranges. The first draw happens when the resource starts. A buyer with `prices` in `routes.lua` draws on his own time. |
| `announce` | A notification to every player when prices change. |

The prices are the same for every player. The screen shows an arrow up or down on a good that got dearer or cheaper with the last draw, and the time until the next one. A screen that is open during a draw gets the new prices at once. A sale always pays the prices the screen showed: a sale sent with the prices of the draw before is refused, and the player sees the new ones first.

### The hourly limit

A buyer with a `limit` takes that many units per hour, all his goods counted together. The hour starts with the first sale. With `per = 'player'` every character has its own limit (it follows the character, not the server id); with `per = 'everyone'` all players share one. The screen shows what he still takes. The limits are kept in memory: a restart of `di_farming` resets them.

## Jobs and gangs

`groups` on a route, a spot, a worker, a buyer or a shop limits it to jobs or gangs. Left out, `false` or `{}` means everyone (on a place: the route's groups):

```lua
groups = 'lumber'                     -- one job or gang
groups = { 'lumber', 'miner' }        -- any of them, any grade
groups = { lumber = 0, ballas = 2 }   -- name = minimum grade
```

Jobs and gangs both count (gangs exist on Qbox). A player without access sees neither the blip nor the prop, the ped or the prompt, and the server refuses the work. Access follows a job change at once.

## Blips

`blip = true` on a place shows the blip of its kind from `Config.Blips` (a shop's blip is drawn by di_shops). A place can bring its own: `blip = { sprite = 1, color = 2, scale = 0.8, label = 'Name' }`. Without `blip` the place has none, and a `blip` that is not `true`, `false` or a table is named in the console. A spot gets one blip, at its first point. A shop's blip always shows the shop's `label`.

```lua
Config.Blips = {
    enabled = true,
    spot = { sprite = 285, color = 25, scale = 0.6 },
    worker = { sprite = 480, color = 4, scale = 0.7 },
    buyer = { sprite = 478, color = 69, scale = 0.8 },
    shop = { sprite = 52, color = 2, scale = 0.7 },
}
```

`enabled = false` turns every farming blip off, also the ones of the shops.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the screens. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every round, sale and malformed request to the server console. |
| `Config.ImagePath` | `'auto'` | Where the item pictures come from, see [Pictures](#pictures). |

## The screens

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    currency = '$',
    numberLocale = 'en-US',
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the buttons, the progress bar and the ring of the worker's screen. |
| `highlight` | Colour of the prices and the total of the buyer's screen. |
| `currency` | Shown with every price. |
| `numberLocale` | Number format: `'en-US'` shows `1,250`, `'de-DE'` shows `1.250`. Notifications write a comma for the English formats and a dot for every other one. |

### Pictures

`Config.ImagePath = 'auto'` asks di_core for the inventory's own picture of every item: di_inventory's, ox_inventory's or qs-inventory's. Where the inventory has none, it looks in `images/` of di_farming. Set your own path with `%s` for the item name, for example `'nui://my_images/items/%s.webp'`. No pictures ship with the script: an item without one shows a box icon.

## Gathering

```lua
Config.Gather = {
    range = 2.5,
    turnMs = 200,
    showStock = true,
    notifyRounds = true,
    toolHint = true,
    toolProp = true,
    propDistance = 80.0,
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres from a point where the work starts and where the player has to stay. A spot can set its own. |
| `turnMs` | Milliseconds the player takes to turn to the point when the work starts, less for a small angle. The animation starts at once, beside the turn. `0`: the player faces the point at once. |
| `showStock` | The progress bar shows what the point has left. |
| `notifyRounds` | A notification with what every round gave. |
| `toolHint` | At a spot whose tool the player does not carry, a line on the screen names it: "You need this here: Axe". With `false` the player only hears it after starting the work. |
| `toolProp` | The tool in the hand while working. |
| `propDistance` | Metres from which the prop of a point exists in a player's game. |

### Ways of working

```lua
Config.Styles = {
    chop = {
        anim = { dict = 'melee@hatchet@streamed_core', clip = 'plyr_rear_takedown_b', flag = 1 },
        fallback = { dict = 'amb@world_human_hammering@male@base', clip = 'base' },
        prop = { model = 'prop_w_me_hatchet', bone = 57005, pos = vec3(0.09, 0.03, -0.02), rot = vec3(-78.0, 13.0, 28.0) },
    },
}
```

| Field | Meaning |
|-------|---------|
| `anim` | The animation played in a loop while a round runs. |
| `fallback` | The animation used when the first one does not load. |
| `prop` | The tool in the hand: `model`, `bone`, `pos` and `rot`. `false` for empty hands. |

`chop`, `mine` and `pick` are ready. Add your own with any name and use it as the `style` of a spot. A single spot can also bring its own `anim` and `prop` in `routes.lua`, without a new style. The prompt and the progress bar read the texts `prompt_<style>` and `progress_<style>` from the locale files; a style without them shows the texts of `gather`.

## Processing

```lua
Config.Processing = {
    range = 3.0,
    maxRounds = 50,
    trunks = true,
    vehicleRange = 15.0,
    maxVehicles = 6,
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres from the worker where the screen opens and where the player waits. |
| `maxRounds` | The most rounds one start can run. |
| `trunks` | Goods from the trunk of a vehicle near the worker (di_inventory, ox_inventory). `false` turns it off for every worker. |
| `vehicleRange` | Metres from the worker to the vehicle. |
| `maxVehicles` | The most vehicles the screen lists. |

## Selling

```lua
Config.Selling = {
    range = 3.0,
    maxQuantity = 5000,
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres from the buyer where the screen opens. |
| `maxQuantity` | The most of one item in one sale. |

## Interaction

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    cancelKey = 73,
    cancelLabel = 'X',
    spotIcon = 'fa-solid fa-hammer',
    workerIcon = 'fa-solid fa-industry',
    buyerIcon = 'fa-solid fa-sack-dollar',
}
```

| Option | Meaning |
|--------|---------|
| `method` | `'auto'` follows [`Config.Interaction` of di_core](../di_core/configuration.md#interaction): by default the key while di_interact is installed, else ox_target where one runs. `'key'` or `'target'` forces one. Without a target script, `'target'` falls back to the key. |
| `key`, `keyLabel` | Control id of the key (`38` is `E`) and its name in the prompt. |
| `cancelKey`, `cancelLabel` | The key that stops the work (`73` is `X`) and its name under the progress bar. |
| `spotIcon`, `workerIcon`, `buyerIcon` | Icons of the target options. |

In target mode, the target sits on the prop of a point and on the ped of a worker or buyer. A place without a prop or ped gets a target zone.

```lua
Config.Marker = {
    enabled = true,
    type = 27, color = { 9, 164, 252, 140 }, size = 0.8, drawDistance = 15.0,
}
```

The ground marker in key mode, at points without a prop and at workers and buyers without a ped.

```lua
Config.Ped = {
    spawnDistance = 60.0,
    snapToGround = true,
}
```

Workers and buyers with a `ped`: the distance from which the ped exists in a player's game, and whether it is put on the ground under its coordinates.

## Security

```lua
Config.Security = {
    rangeTolerance = 2.0,
    burst = 4,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

The client only says what the player wants: which point, which recipe and how many rounds, which goods and how many. The server does the rest:

- A round is a timer on the server. The client cannot shorten it, and a round that was not waited for is never paid.
- Before the work starts and again at the end of every round, the server checks that the player stands at the place (its range plus `rangeTolerance`), is not in a vehicle and not dead, belongs to the place's jobs or gangs, carries the tool unbroken and passes your own rule (`Open.CanWork`).
- What a round gives is rolled on the server and taken out of the point's stock in the same step, so two players never get the same units.
- Every item handed over is counted before and after. What does not arrive goes back into the stock or, at a worker, the goods come back.
- A player does one thing at a time: one work, and no screen while working.
- A sale is priced from the buyer's own prices, never from the screen. The server checks the goods, the limit and the draw of the prices, takes the goods, and only then pays. If the payment fails, the goods come back.
- Something that cannot be given back is always printed in red in the server console, with the player's name, server id, identifier and the items, so you can give it back by hand.
- A screen nobody uses for 5 minutes is forgotten. The next click closes it with a message to open it again.
- One request at a time. `burst` requests at once, refilled by `perSecond` per second. Malformed requests past `invalidLimit` within `invalidWindow` seconds are ignored for that long.

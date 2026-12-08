---
order: 2
---

# Configuration

The routes are in `routes.lua`: what is gathered, processed and sold, where, for how much. Every other setting is in `config.lua`.

## Routes

A route is a set of spots (gather), workers (process) and buyers (sell). Each of the three lists may be missing: a route can be a single buyer.

```lua
Routes = {
    wood = {
        label = 'Lumber yard',
        spots = { ... },
        workers = { ... },
        buyers = { ... },
    },
}
```

| Field | Meaning |
|-------|---------|
| `label` | The name of the route. A spot, worker or buyer without a `label` of its own uses it. |
| `groups` | Only these jobs or gangs, for everything in the route. See [Jobs and gangs](#jobs-and-gangs). |
| `spots`, `workers`, `buyers` | The places of the route. |

To add a route, copy one of the blocks in `routes.lua`, give it a new key and change the items and places. Restart `di_farming` after a change.

The ready routes:

| Route | Gather | Process | Sell |
|-------|--------|---------|------|
| `wood` | Logs with an axe, 1 to 2 per round | Charcoal kiln: 2 logs become 3 charcoal | Export trader |
| `stone` | Stone with a pickaxe, 1 to 3 per round | - | Export trader |
| `ore` | Iron ore with a pickaxe, 1 to 2 per round, and sulfur ore in one round out of four | Foundry: 5 iron ore become 1 iron; 3 iron and 1 charcoal become 1 steel. Sulfur refinery: 4 sulfur ore become 1 sulfur | Export trader |
| `fruit` | Oranges by hand, 1 to 3 per round | Juice press: 4 oranges become 1 orange juice | Fruit wholesaler |
| `export` | - | - | Export trader: logs, stone, charcoal, iron, sulfur, steel |

`routes.lua` also holds a `fence` route as a comment: a buyer without a blip, for two gangs only, who pays with an item and has an hourly limit.

### Ids

Every place gets an id from its route and its position in the list: `wood_spot_1`, `ore_worker_2`, `export_buyer_1`. Hooks, exports and events name places by this id. Give a place an `id` of its own in `routes.lua` if you want a name that stays when you reorder the list.

## Spots

```lua
{
    label = 'Ore mine',
    tool = 'pickaxe',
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
| `style` | `'pick'` | The way of working, a name from `Config.Styles`: `'chop'`, `'mine'` or `'pick'`. |
| `gives` | (required) | What a round gives: `item`, `min`, `max` and an optional `chance`. Without a `chance` the item comes every round; `0.25` means one round in four. |
| `stock` | `20` | Units a point gives before it is used up. |
| `seconds` | `6` | How long a round takes. |
| `respawn` | `{ 5, 8 }` | Minutes until a used-up point is back, drawn between the two numbers. |
| `model` | none | The prop that stands at every point while it has stock: a model name, a list of names (one per point, in turn), or `false` when the place is part of the map, like a tree. |
| `points` | (required) | The places, as `vec3`. A spot is one place or an area with several. |
| `range` | `Config.Gather.range` | Metres from a point where the work starts and where the player has to stay. Raise it for a big prop. |
| `blip`, `groups` | none | See [Blips](#blips) and [Jobs and gangs](#jobs-and-gangs). |

### How gathering works

1. The player walks up to a point and presses the key (or uses the target). The server checks the place, the job, the stock and the tool, then starts the first round.
2. The animation of the style plays, the tool is in the hand and the progress bar runs. The server keeps the time of the round itself.
3. When the time is over, the server checks again that the player is still there, and hands out the round. The next round starts on its own.
4. The work ends when the player presses the cancel key (`X`), walks away, gets into a vehicle or dies, when the pockets are full, or when the point is used up. The round that was running then does not pay out.

### Stock

Every point has its own stock, and every unit handed out comes out of it. What does not fit into the pockets goes back into the stock. Two players at the same point share it: together they never get more than it holds.

A point with no stock left disappears for everyone, with its prop, its prompt and its target, and comes back after its respawn time. While working, the progress bar shows what the point has left (`14 left`); turn that off with `Config.Gather.showStock = false`. The stock is kept in memory: a restart of `di_farming` fills every point up.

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

With ox_inventory, the screen also lists the vehicles that stand within `Config.Processing.vehicleRange` metres of the worker and that the player may use. A click on one works from its trunk: the goods leave the trunk and the products go into it.

- Which vehicles the player may use is decided in `Open.CanUseVehicle` (`server/open.lua`): the keys of qbx_vehiclekeys or qb-vehiclekeys (QBCore) when one of them runs, otherwise the player was the last one in the driver's seat. Put your own key script there.
- If the vehicle drives off, the work stops at the end of the running round.
- With every other inventory the screen shows the pockets only. `Open.Trunk` in `server/open.lua` holds the functions to change if your inventory can do it.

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
| `pay` | `'cash'` | How he pays. An account: `'cash'`, `'bank'`, `'black'` or any account of di_core's `Config.Accounts`. A list of accounts (`{ 'cash', 'bank' }`): the player picks. An item: `{ item = 'black_money' }`, one item per unit of money. Not QBCore's `markedbills`, see [Marked money](./items.md#marked-money). |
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
| `interval` | Minutes after which every buyer draws new prices within his ranges. The first draw happens when the resource starts. |
| `announce` | A notification to every player when the prices change. |

The prices are the same for every player. The screen shows an arrow up or down on a good that got dearer or cheaper with the last draw, and the time until the next one. A screen that is open during a draw gets the new prices at once. A sale always pays the prices the screen showed: a sale sent with the prices of the draw before is refused, and the player sees the new ones first.

### The hourly limit

A buyer with a `limit` takes that many units per hour, all his goods counted together. The hour starts with the first sale. With `per = 'player'` every character has its own limit (it follows the character, not the server id); with `per = 'everyone'` all players share one. The screen shows what he still takes. The limits are kept in memory: a restart of `di_farming` resets them.

## Jobs and gangs

`groups` on a route, a spot, a worker or a buyer limits it to jobs or gangs:

```lua
groups = 'lumber'                     -- one job or gang
groups = { 'lumber', 'miner' }        -- any of them, any grade
groups = { lumber = 0, ballas = 2 }   -- name = minimum grade
```

Jobs and gangs both count (gangs exist on Qbox and QBCore). A player without access sees neither the blip nor the prop, the ped or the prompt, and the server refuses the work. Access follows a job change at once.

## Blips

`blip = true` on a place shows the blip of its kind from `Config.Blips`. A place can bring its own: `blip = { sprite = 1, color = 2, scale = 0.8, label = 'Name' }`. Without `blip` the place has none. A spot gets one blip, at its first point.

```lua
Config.Blips = {
    enabled = true,
    spot = { sprite = 285, color = 25, scale = 0.6 },
    worker = { sprite = 480, color = 4, scale = 0.7 },
    buyer = { sprite = 478, color = 69, scale = 0.8 },
}
```

`enabled = false` turns every farming blip off.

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

`Config.ImagePath = 'auto'` shows the inventory's own pictures: `nui://ox_inventory/web/images/<item>.png`, `nui://qs-inventory/html/images/<item>.png` or, with qb-inventory, the file named in the item's `image` field in qb-core's shared items (in `nui://qb-inventory/html/images/`). Without any of them, it looks in `images/` of di_farming. Set your own path with `%s` for the item name, for example `'nui://my_images/items/%s.webp'`. No pictures ship with the script: an item without one shows a box icon.

## Gathering

```lua
Config.Gather = {
    range = 2.5,
    showStock = true,
    notifyRounds = true,
    toolProp = true,
    propDistance = 80.0,
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres from a point where the work starts and where the player has to stay. A spot can set its own. |
| `showStock` | The progress bar shows what the point has left. |
| `notifyRounds` | A notification with what every round gave. |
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

`chop`, `mine` and `pick` are ready. Add your own with any name and use it as the `style` of a spot. The prompt and the progress bar read the texts `prompt_<style>` and `progress_<style>` from the locale files; a style without them shows the texts of `gather`.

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
| `trunks` | Goods from the trunk of a vehicle near the worker (ox_inventory only). `false` turns it off for every worker. |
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
| `method` | `'auto'` uses ox_target or qb-target where one runs, and the key everywhere else. `'key'` or `'target'` forces one. Without a target script, `'target'` falls back to the key. |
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
- Before the work starts and again at the end of every round, the server checks that the player stands at the place (its range plus `rangeTolerance`), is not in a vehicle and not dead, belongs to the place's jobs or gangs and passes your own rule (`Open.CanWork`).
- What a round gives is rolled on the server and taken out of the point's stock in the same step, so two players never get the same units.
- Every item handed over is counted before and after. What does not arrive goes back into the stock or, at a worker, the goods come back.
- A player does one thing at a time: one work, and no screen while working.
- A sale is priced from the buyer's own prices, never from the screen. The server checks the goods, the limit and the draw of the prices, takes the goods, and only then pays. If the payment fails, the goods come back.
- Something that cannot be given back is always printed in red in the server console, with the player's name, server id, identifier and the items, so you can give it back by hand.
- A screen nobody uses for 5 minutes is forgotten. The next click closes it with a message to open it again.
- One request at a time. `burst` requests at once, refilled by `perSecond` per second. Malformed requests past `invalidLimit` within `invalidWindow` seconds are ignored for that long.

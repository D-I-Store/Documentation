---
order: 2
---

# Configuration

Every setting is in `config.lua`: the benches, the recipes, the order limit, the vehicles and how a bench opens. Restart `di_crafting` after a change.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the screen. `'auto'` uses di_core's `Config.Locale`. Or name a file of `locales/`: `'en'`, `'de'`. |
| `Config.Debug` | `false` | Prints what the script does to the server console, and the default lines of `Open.Log`. Leave it off on a live server. |
| `Config.ImagePath` | `'auto'` | Where the screen finds item pictures, see [Pictures](#pictures). |

## Interaction

```lua
Config.Interaction = 'auto'
Config.Key = { control = 38, label = 'E' }
Config.TargetIcon = 'fa-solid fa-screwdriver-wrench'
```

| Option | Meaning |
|--------|---------|
| `Config.Interaction` | `'auto'`: di_core's target (ox_target or qb-target) when one runs, else the key prompt. `'target'`: the target only (the key prompt when no target runs). `'key'`: always the key prompt. |
| `Config.Key` | The key prompt: the control id (`38` is `E`) and the letter shown in the prompt. |
| `Config.TargetIcon` | The icon of the target option (Font Awesome). |

The prompt reads `[E] Use the Workbench`. It hides while the player sits in a vehicle.

## Distances

```lua
Config.Distance = {
    interact = 2.0,
    use = 5.0,
    prop = 60.0,
}
```

| Option | Meaning |
|--------|---------|
| `interact` | Metres from the bench where the key prompt and the target appear. |
| `use` | Metres from the bench where the screen stays open. The server checks it on every request. A player who walks further away has the screen closed. |
| `prop` | Metres from the bench where its prop is placed in the player's game. |

## Pictures

`Config.ImagePath = 'auto'` shows the inventory's own pictures: `nui://ox_inventory/web/images/<item>.png`, `nui://qs-inventory/html/images/<item>.png` or, with qb-inventory, the file named in the item's `image` field in qb-core's shared items (in `nui://qb-inventory/html/images/`). When none of them runs, it uses the `images/` folder of di_crafting: put your pictures there as `<item>.png` (`lockpick.png`). The folder ships empty, with a short README. Set your own path with `%s` for the item name, for example `'nui://my_inventory/html/images/%s.png'`. An item without a picture shows a box icon.

## Orders

```lua
Config.Orders = {
    max = 3,
    expireDays = false,
}
```

| Option | Meaning |
|--------|---------|
| `max` | How many orders a player may have at once, over all benches together, running and finished. From `1` to `100`. Orders at a bench that does not exist right now do not count. |
| `expireDays` | Finished orders nobody claimed are deleted after this many days, with their items. `false`: they are kept for ever. |

> [!CAUTION]
> An order deleted by `expireDays` is gone with its product and its ingredients. Nothing comes back to the player. The server looks for old orders every 10 minutes.

How orders work:

- An order is one recipe at one bench, with a batch size. One player has at most one order per recipe and bench.
- The ingredients of the whole batch are taken when the order starts. The order keeps a copy of what was taken and of what it gives: changing a recipe later never changes a running order.
- An order runs on the server's clock (`os.time()`): with the screen closed, with the player offline and across a restart.
- When an order is done, its owner gets a message (`Your 2x Lockpick is ready. Claim it at the Workbench.`). A player who was offline gets one message at the next login: `Crafted items are waiting for you at the bench.`
- Finished items wait at the bench until the player claims them. The player must stand at that bench.
- A running order can be cancelled for every ingredient back. A finished order can only be claimed.
- If the product of an order no longer exists in your inventory when it is claimed (you removed the item), the player gets the ingredients back instead.
- Orders at a bench that does not exist right now (removed with `RemoveStation`, or taken out of `config.lua`) wait in the table. They do not count toward `max`, count again when the bench is back, or expire with `expireDays`. When the bench comes back, a player can hold more orders than `max` for a while: they cannot start a new one until they are under it again.

## Vehicles

```lua
Config.Vehicles = {
    enabled = true,
    radius = 25.0,
    max = 6,
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | Delivery into a trunk. `false` turns it off. |
| `radius` | How close to the bench the vehicle must stand (metres, at most `200`). |
| `max` | At most this many vehicles are offered, the nearest first. From `0` to `20`; `0` turns delivery off. |

Delivery into a trunk needs an inventory with trunks that other scripts can fill: ox_inventory. With every other inventory no vehicles are offered (see `Open.TrunkSupported` in [Customization](./customization.md#server-hooks)).

When delivery is on, the screen shows a tile for every own vehicle that is spawned and stands within `radius` of the bench: the vehicle's name, its plate and, on Qbox, QBCore and with di_garage, its number (`# 519`). The player picks one before the start. When the order is claimed, the product goes into its trunk. If the vehicle has driven off or its trunk is full, the claim is refused and **Claim into inventory** is offered.

A trunk has 3 seconds to answer. When it answers late, the player sees `No answer from the server.` The order then waits at its bench until the answer comes: it still counts toward `Config.Orders.max`, and claiming or cancelling it is refused with `Your last delivery is still on its way. Try again in a moment.` Once the trunk has answered, the product is in the trunk, or the order is back at the bench and can be claimed again.

Which vehicles count as own is decided in `Open.OwnedVehicles` (`server/open.lua`): `player_vehicles` of Qbox and QBCore, ESX's `owned_vehicles`, and on standalone di_garage's table while di_garage runs.

## Security

```lua
Config.Security = {
    burst = 20,
    perSecond = 5,
    invalidLimit = 20,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `burst` | Requests a player may send at once. |
| `perSecond` | Requests a player may send per second after that. |
| `invalidLimit` | Malformed requests (no normal game sends them) before the player is ignored. |
| `invalidWindow` | Seconds the malformed requests are counted, and the seconds the player is then ignored for. |

The defaults suit every normal player. The page only says what the player wants ("this recipe, a batch of 4"). The server does the rest:

- Every request checks again that the player stands at the bench (`Config.Distance.use`), is not dead, belongs to its jobs or gangs, carries its key item and passes your own rule (`Open.CanUseStation`).
- The server counts the ingredients, the tools and the blueprint itself and takes the ingredients all at once or not at all.
- A player's requests run one after the other, never side by side. An order is deleted before its items are handed out, so it is claimed or cancelled only once.
- Every item handed out is counted before and after. When an inventory takes only part of it, that part is taken back and the order is written again.
- Something that cannot be given back is always printed in red in the server console, and `Open.Log` gets a `'lost'` line, so you can give it back by hand.

## Benches

```lua
Config.Stations = {
    {
        id = 'workbench',
        label = 'Workbench',
        coords = vec4(896.10, -2121.40, 30.46, 85.0),
        prop = { model = 'prop_tool_bench02' },
        blip = { sprite = 446, color = 5, scale = 0.7 },
        recipes = { 'lockpick', 'screwdriverset', 'bandage', 'advancedlockpick' },
    },
}
```

| Field | Default | Meaning |
|-------|---------|---------|
| `id` | (required) | A name of its own: letters, digits, `_` and `-`. Orders are kept under it, so do not rename a bench while orders wait there. |
| `label` | the `id` | The name on the screen, in the prompt and in the messages. |
| `coords` | (required) | `vec4(x, y, z, heading)` of the bench. |
| `prop` | `{ model = 'prop_tool_bench02' }` | The object placed at the bench while a player is near (frozen, not networked). `false`: no object, for a bench that already stands in the map. |
| `blip` | none | `{ sprite = 446, color = 5, scale = 0.7, label = nil }`, a map marker. Without `label`, the blip shows the locale text `msg_blip` ("Workbench"). `false` or no `blip`: none. |
| `recipes` | (required) | The ids of `Config.Recipes` offered here, in this order. |
| `jobs` | none | Only for these jobs, see [Jobs and gangs](#jobs-and-gangs). |
| `gangs` | none | Only for these gangs (Qbox, QBCore). |
| `item` | none | An item the player must carry to use the bench: a key, a card. It is not used up. |

A player outside the bench's jobs and gangs sees neither its blip nor its prop nor its prompt. A bench with an `item` stays visible: the player without the item gets `You cannot use this.` when trying to open it.

### Adding a bench

1. Copy a block of `Config.Stations` and give it a new `id`.
2. Set `label`, `coords` (stand at the place in the game and read your position) and the `recipes`.
3. Add `jobs`, `gangs` or `item` if it is not a public bench.
4. Restart `di_crafting`.

A bench whose recipe id is not in `Config.Recipes` (or has a mistake) leaves that recipe out with a line in the console. A bench with a mistake of its own is left out completely. Two benches with the same `id`: the first one stays.

## Recipes

The key of an entry is the recipe's id: letters, digits, `_` and `-`. Orders are kept under it.

```lua
Config.Recipes = {
    advancedlockpick = {
        item = 'advancedlockpick',
        description = 'For the harder locks. Needs the blueprint.',
        time = 45,
        max = 5,
        ingredients = { { 'lockpick', 1 }, { 'steel', 2 }, { 'plastic', 1 } },
        tools = { { 'screwdriverset', 1 } },
        blueprint = 'lockpick_blueprint',
    },
}
```

| Field | Default | Meaning |
|-------|---------|---------|
| `item` | (required) | The item that is made. |
| `amount` | `1` | How many of it one unit gives. A batch of n gives `amount` times n. |
| `label` | the item's label | The name on the screen. Without one, the label of the item in your inventory. |
| `description` | `''` | A short line under the name. `''` for none. |
| `time` | (required) | Seconds one unit takes. A batch of n takes `time` times n. |
| `max` | `1` | The largest batch, from `1` to `1000`. |
| `ingredients` | (required) | `{ { 'item', amount }, ... }`: used up, per unit. At least one. |
| `tools` | none | `{ { 'item', amount }, ... }`: needed but kept, for the whole batch. |
| `blueprint` | none | An item the player must carry to start the recipe. It is not used up. |
| `jobs`, `gangs` | none | Only for these jobs or gangs at the bench. Same forms as on a bench. |

The amounts are whole numbers. A line can also be written as `{ item = 'steel', amount = 2 }`, and the same item twice in one list is added up. One order may take at most 30 days at its largest batch (`time` times `max`); a recipe that takes longer is left out.

An example: `lockpick` has `amount = 2`, `time = 20` and the ingredients 1 `steel` and 1 `iron`. A batch of 5 takes 5 `steel` and 5 `iron`, runs 100 seconds and gives 10 lockpicks.

Tools count for the whole batch: a batch of 5 advanced lockpicks needs one `screwdriverset`, not five. When the same item is an ingredient and a tool (or the blueprint), the player needs both amounts together.

A recipe with `jobs` or `gangs` is hidden from other players at the bench. A recipe with a `blueprint` shows to everyone, but the card says `You need the blueprint for that.` and the start is refused until the player carries it.

### Adding a recipe

1. Add an entry to `Config.Recipes` with a new id: the `item`, the `time`, the `max` and the `ingredients`.
2. Put the id into the `recipes` of one or more benches.
3. Add the items to your inventory if they are new (see [Items](./items.md)).
4. Restart `di_crafting`.

### Changing or removing a recipe

A running order keeps what it was started with. When you remove a recipe from a bench (or from `Config.Recipes`), a player with an order of it still sees it at that bench with `That recipe is no longer offered here.`, and can claim or cancel the order. No new order of it can start.

## Jobs and gangs

`jobs` and `gangs` on a bench or a recipe use di_core's filter (see [Job and gang filters](../di_core/api.md#job-and-gang-filters)):

```lua
jobs = 'mechanic'                    -- one job, any grade
jobs = { 'mechanic', 'police' }      -- any of them, any grade
jobs = { mechanic = 2 }              -- name = lowest grade
gangs = { ballas = 2, vagos = 0 }    -- the same for gangs (Qbox, QBCore)
```

Without `jobs` and `gangs`, everyone may use it. With both, either one will do. Access follows a change of job or gang at once: the bench appears or disappears, and an open screen of a bench the player may no longer use closes.

## The example gang bench

`config.lua` holds a bench and a recipe as comments: a hidden bench in a barn in Grapeseed, with a pistol recipe.

```lua
{
    id = 'ballas_bench',
    label = 'Hidden Bench',
    coords = vec4(2196.90, 5602.80, 53.70, 350.0),
    prop = { model = 'prop_tool_bench02' },
    blip = false,
    recipes = { 'pistol' },
    gangs = { ballas = 2 },
    item = 'workshop_key',
},
```

```lua
pistol = {
    item = 'weapon_pistol',
    description = 'Made by hand.',
    time = 300,
    max = 2,
    ingredients = { { 'steel', 6 }, { 'iron', 4 }, { 'plastic', 2 } },
    tools = { { 'screwdriverset', 1 } },
    blueprint = 'pistol_blueprint',
    gangs = { ballas = 2 },
},
```

Only members of the Ballas from grade 2 see the bench, and they can open it only while they carry the item `workshop_key`. The pistol needs the blueprint `pistol_blueprint`. To use it, remove the `--` in front of both blocks and add `workshop_key` and `pistol_blueprint` to your inventory. Check that `weapon_pistol` is the name your inventory gives the pistol.

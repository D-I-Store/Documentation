---
order: 3
---

# Configuration

All Drug Plants settings are in `config.lua`. For the items, see [Items](./items.md).

No content is preset. `Config.Strains`, `Config.Packing.recipes`, `Config.Packing.places`, `Config.Buyers.goods` and `Config.Buyers.places` ship empty, each with one complete commented example in `config.lua`: copy it, take away the `-- ` in front of its lines and change it. The settings (water, fertiliser, quality, access, police, work, security and the rest) keep their defaults. While a content table is empty, the console says so once at the start:

```bash
[di_drugplants] Config.Strains, Config.Packing.recipes, Config.Buyers.goods, Config.Buyers.places are empty: config.lua has one commented example each, the documentation explains every field (Drug Plants, Configuration).
```

The code on this page shows examples, not what ships.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the plant card. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every planting, harvest and malformed request to the server console. While it is on, the planting preview also shows the name of the ground under it. |
| `Config.Database.table` | `'di_drugplants'` | Name of the table, created on the first start. Letters, digits and `_` only. |

## The plant card

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    side = 'right',
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the water bar and the buttons. |
| `highlight` | Colour of the quality bar, of **Ready to harvest** and of the harvest button. |
| `side` | Where the card stands: `'right'` or `'left'`. |

## Strains

A strain is any plant. Each entry of `Config.Strains` has a key, which is stored with every plant of that strain. The list ships empty; this is the commented example of `config.lua`:

```lua
Config.Strains = {
    green_leaf = {
        label = 'Green Leaf',
        seed = 'seed_green_leaf',
        harvest = { item = 'green_leaf', min = 3, max = 5 },
        stages = { 'bkr_prop_weed_01_small_01c', 'bkr_prop_weed_med_01a', 'bkr_prop_weed_lrg_01a' },
        growTime = 60,
        waterLasts = 100,
        regrow = false,
    },
}
```

| Option | Meaning |
|--------|---------|
| `label` | The name on the card. A text `strain_<key>` in the locale files wins over it, so the name can differ per language. |
| `seed` | The item that plants it. Each strain needs a seed of its own. |
| `harvest.item` | What a harvest gives. Strains may share an item. |
| `harvest.min`, `harvest.max` | How many, both included. The server draws a number in between, then the quality and the fertiliser change it (see [Quality](#quality)). |
| `stages` | One model per stage, as many as you like. The last one shows when the plant is ready, the others share the growing time evenly. |
| `growTime` | Minutes from seed to harvest, counted only while the plant has water. |
| `waterLasts` | Minutes a full water level (100 %) lasts while the plant grows. `0` = the strain needs no water. |
| `regrow` | `false` = one harvest, then the plant is gone. `true` = it grows again after every harvest. A number = it grows again that many times. |

Add the seed and the harvest item of every strain to `Config.Items`, see [Items](./items.md). The example names `seed_green_leaf` and `green_leaf`, and its commented entries are in `Config.Items` too.

> [!IMPORTANT]
> Do not rename the key of a strain that is planted somewhere. Plants of a key that is gone from the config are kept in the database, but not shown, and the console says so at the start. They come back when the key does.

A strain that is not complete (no seed, no model, a seed another strain uses already) is left out and named in the console.

### Your own plant models

> [!TIP]
> [Drug Plants Props](../drug-plants-props/README.md) is a ready pack for this: six colours, each in three stages.

The script ships no models: the example stands on three plant models of the game. If your server owns a plant pack, start the pack as its own resource and put its model names into `stages`. A pack with five growth stages per plant, as an example (use the model names from your pack):

```lua
Config.Strains.green_leaf.stages = {
    'yourpack_plant_green_stage1',
    'yourpack_plant_green_stage2',
    'yourpack_plant_green_stage3',
    'yourpack_plant_green_stage4',
    'yourpack_plant_green_stage5',
}
```

The number of stages is free and may differ per strain. A model that sits too high or too low gets its own height:

```lua
stages = {
    'yourpack_plant_green_stage1',
    { model = 'yourpack_plant_green_stage2', z = -0.15 },   -- 15 cm lower
    { model = 'yourpack_plant_green_stage3', z = 0.05 },
},
```

A model name that is not in the game files is named in the client console (F8) the first time a plant would show it.

### Other plants

Nothing in the script is tied to one kind of plant. A second crop with its own seed, its own harvest item and three harvests per plant:

```lua
Config.Strains.tobacco = {
    label = 'Tobacco',
    seed = 'seed_tobacco',
    harvest = { item = 'tobacco_leaf', min = 6, max = 10 },
    stages = { 'yourpack_tobacco_small', 'yourpack_tobacco_large' },
    growTime = 45,
    waterLasts = 60,
    regrow = 2,           -- grows again twice: three harvests in all
}
```

Add the items `seed_tobacco` and `tobacco_leaf` to `Config.Items`, and packing recipes and prices for the new harvest if you want them (see [Packing](#packing) and [Buyers](#buyers)).

## Planting

```lua
Config.Planting = {
    max = 5,
    ground = 'soil',
    soil = { 'Grass', 'GrassLong', 'GrassShort', 'Soil', 'DirtTrack', 'MudHard', 'MudSoft', 'MudDeep',
             'MudPothole', 'ClayHard', 'ClaySoft', 'SandCompact', 'Marsh', 'Hay', 'Leaves', 'Woodchips' },
    outdoorsOnly = true,
    world = 'main',
    spacing = 1.2,
    reach = 3.0,
    maxSlope = 35,
    allowed = {},
    forbidden = { ... },
    pot = { required = false, item = 'plant_pot', giveBack = true },
}
```

| Option | Meaning |
|--------|---------|
| `max` | Plants one player may have at once. `0` = no limit. |
| `ground` | `'soil'` = only on the ground materials of `soil`. `'any'` = on every ground. |
| `soil` | The ground materials that count as soil, by the game's names (see below). |
| `outdoorsOnly` | No planting inside buildings (interiors). |
| `world` | `'main'` = only in the normal world (routing bucket 0). `'any'` = also inside instances. A plant is only shown to players in the bucket it was planted in. |
| `spacing` | Metres two plants stand apart at least. |
| `reach` | Metres from the player the preview may stand. |
| `maxSlope` | Degrees: no planting on ground steeper than this. `90` = no limit. |
| `allowed` | Circles on the map. With at least one, planting only works inside one of them. |
| `forbidden` | Circles on the map where nothing is planted, wherever else it is allowed. |
| `pot` | A pot per plant, see below. |

### How planting works

1. The player uses a seed from the inventory. The server checks that the player is loaded, alive and on foot, has the seed (and the pot), and is under the limit. Nothing is taken yet.
2. A see-through plant follows the player's view: green where it may stand, red where not, with the reason under the keys. `E` plants, the arrow keys turn it, Backspace cancels.
3. The server checks the spot again, runs the planting work, checks everything once more and only then takes the seed and writes the plant. If a later step fails, what was taken comes back.

### Ground materials

The names the script knows:

| Kind | Names |
|------|-------|
| Grass and plants | `Grass`, `GrassLong`, `GrassShort`, `Hay`, `Bushes`, `Twigs`, `Leaves`, `Woodchips` |
| Earth | `Soil`, `DirtTrack`, `MudHard`, `MudSoft`, `MudDeep`, `MudPothole`, `ClayHard`, `ClaySoft`, `Marsh`, `MarshDeep` |
| Sand | `SandLoose`, `SandCompact`, `SandWet`, `SandTrack`, `SandDryDeep`, `SandWetDeep` |
| Gravel | `GravelSmall`, `GravelLarge`, `GravelDeep` |

A ground the script has no name for can be entered as its number (the material hash). To find out what a spot is made of, set `Config.Debug = true` and use a seed: the preview shows the name or the number of the ground under it.

> [!NOTE]
> The ground, its slope and the "outdoors" check are read by the player's game, because the server has no map. The server checks everything it can know itself: that the reported ground is in your list, the distance to the player, that the spot lies at a height the player can reach, the areas, the spacing, the limit and the items. A modified game could claim grass where there is concrete, or a flat spot on a steep one. It cannot plant far from the player, right under their feet deep in the ground, in a forbidden area, more plants than allowed or without the items. `/plants` lists every plant with its place for your staff.

### Areas

An area is a circle: `{ coords = vec3(x, y, z), radius = metres }`. The height is ignored.

```lua
Config.Planting.allowed = {
    { coords = vec3(2220.0, 5577.0, 53.8), radius = 120.0 },   -- a field in Grapeseed
}
Config.Planting.forbidden = {
    { coords = vec3(441.8, -982.0, 30.7), radius = 90.0 },     -- police station, Mission Row
    { coords = vec3(298.0, -584.5, 43.3), radius = 90.0 },     -- hospital, Pillbox Hill
    { coords = vec3(195.2, -933.8, 30.7), radius = 100.0 },    -- Legion Square
}
```

With an empty `allowed` list, planting works everywhere outside the forbidden circles. The three forbidden circles above are the defaults.

### Pots

```lua
Config.Planting.pot = {
    required = true,
    item = 'plant_pot',
    giveBack = true,
}
```

With `required = true`, a planting takes a seed and a pot. The pot is checked before anything is taken. `giveBack` returns the pot when the plant is dug out or harvested for the last time.

## Growing

Growth is counted from the clock. The script stores how a plant was at one moment, and works out how it is now whenever somebody looks at it or works on it. Nothing runs on a timer, so plants also grow while the server is off, as long as they have water.

### Water

```lua
Config.Water = {
    item = 'plant_water',
    start = 0,
    perUse = 50,
    refuseAbove = 75,
    usable = true,
}
```

| Option | Meaning |
|--------|---------|
| `item` | Used up per watering. |
| `start` | Water level of a new plant, in percent. `0` = the plant does not grow until it is watered. |
| `perUse` | Percent one watering adds. The level never goes over 100. |
| `refuseAbove` | No watering while the level is above this, so nothing is wasted. |
| `usable` | Using the item from the inventory waters the plant the player stands at. |

A plant only drinks while it grows. How fast is the strain's `waterLasts`: with `waterLasts = 100`, a full level lasts 100 minutes of growing, so one watering of 50 % lasts 50 minutes. A plant with no water left pauses where it is and goes on when it is watered. A plant that is ready keeps the water it has.

### Fertiliser

```lua
Config.Fertilizer = {
    enabled = true,
    item = 'plant_fertilizer',
    lasts = 30,
    speed = 1.5,
    yield = 1.25,
    usable = true,
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false` removes fertiliser from the script and from the card. |
| `item` | Used up per dose. |
| `lasts` | Minutes of growing one dose works. After that the plant takes the next dose. |
| `speed` | How much faster the plant grows while a dose works. `1.5` = 50 % faster. |
| `yield` | Harvest of a plant that was fertilised for its whole growth. `1.25` = 25 % more. A plant fertilised for half of it gets half of the bonus. |
| `usable` | Using the item from the inventory fertilises the plant the player stands at. |

### Quality

```lua
Config.Quality = {
    enabled = true,
    grace = 10,
    minYield = 0.5,
    metadata = true,
    step = 10,
    unknown = 50,
}
```

The quality is the share of its life a plant had water: a plant that never stood dry has 100 %, one that stood dry as long as it grew has 50 %.

| Option | Meaning |
|--------|---------|
| `enabled` | `false` = every plant counts as 100 % and the card shows no quality. |
| `grace` | Minutes without water that never count, so there is time to fetch water. |
| `minYield` | Share of the harvest a plant with 0 % quality still gives. `0.5` = half. |
| `metadata` | Writes the quality on the harvested item as its potency (key `potency`), with the strain's key, and packing passes them on to the packed item. Works on every inventory that keeps item data: di_inventory, ox_inventory and qs-inventory. The ESX default inventory keeps none: there the items carry nothing and everything else works the same. See [Items](./items.md#quality-on-the-item). `false` = plain items. |
| `step` | The potency on the item is rounded to this, so items stack in a few groups. A larger step, fewer stacks. |
| `unknown` | The potency packing counts for a harvest item that carries none (made before 1.1, or by a hook that writes none). `0` to `100`. |

How many items a harvest gives:

1. The server draws a number between the strain's `harvest.min` and `harvest.max`.
2. The quality scales it: 100 % keeps it, 0 % leaves `minYield` of it, everything between in a straight line.
3. The fertiliser adds its bonus for the share of the growth that was fertilised.
4. The result is rounded. A strain whose range starts above 0 always gives at least 1.

### Death

```lua
Config.Death = {
    enabled = false,
    after = 180,
}
```

With `enabled = true`, a plant that stays without water for `after` minutes in one go dies. A dead plant can only be dug out. Off by default: a dry plant then waits for water for as long as it takes, and only loses quality.

## At the plant

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    range = 1.7,
    targetIcon = 'fa-solid fa-seedling',
}
```

| Option | Meaning |
|--------|---------|
| `method` | `'auto'` = a target on every plant where ox_target runs, the key everywhere else. `'key'` or `'target'` forces one. |
| `key`, `keyLabel` | The control id and the letter shown in the prompt. `38` = E. |
| `range` | Metres from the plant. The server checks the same distance. |
| `targetIcon` | The icon of the target option. |

The card opens for everyone who stands at a plant. What they may do there is set by `Config.Access`.

### Who may do what

```lua
Config.Access = {
    care = 'owner',
    harvest = 'owner',
    dig = 'owner',
    ignoreGroups = { 'unemployed', 'none' },
}
```

| Value | Meaning |
|-------|---------|
| `'owner'` | Only the player who planted it. |
| `'group'` | The owner, and everyone with the owner's job or gang. |
| `'anyone'` | Everybody who stands at the plant. |

`care` covers watering and fertilising, `dig` digging the plant out. `ignoreGroups` lists the jobs and gangs that never count as a group: without it, every player without a job would share one. Gangs exist on Qbox.

### Harvest tool

```lua
Config.Harvest = {
    tool = 'garden_shears',
    consumeTool = false,
}
```

`tool = false` harvests with bare hands. `consumeTool = true` uses the tool up with every harvest.

A harvest is refused while the player cannot carry it. The plant then stays ready and nothing is lost.

### Police

```lua
Config.Police = {
    jobs = { 'police', 'sheriff' },
    onDuty = true,
    evidence = { item = false, amount = 1 },
    alert = { plant = 0, harvest = 15 },
}
```

| Option | Meaning |
|--------|---------|
| `jobs` | Jobs that get the **Destroy** button on every plant. |
| `onDuty` | Only on duty. |
| `evidence` | An item the officer gets per destroyed plant, for example `{ item = 'evidence_bag', amount = 1 }`. The hook `Open.OnDestroyed` runs either way. |
| `alert` | Chance in percent that `Open.Dispatch` runs after a planting or a harvest. The hook does nothing until you connect your dispatch script, see [Customization](./customization.md#dispatch-and-evidence). |

## Work

How long each piece of work takes, in seconds, and what the player does meanwhile:

```lua
Config.Work = {
    plant     = { time = 3, anim = { scenario = 'WORLD_HUMAN_GARDENER_PLANT' } },
    water     = { time = 2, anim = { dict = 'weapon@w_sp_jerrycan', clip = 'fire', flag = 1 } },
    fertilize = { time = 2, anim = { ... } },
    harvest   = { time = 5, anim = { ... } },
    dig       = { time = 4, anim = { ... } },
    destroy   = { time = 4, anim = { ... } },
    pack      = { anim = { ... } },
    sell      = { time = 2, anim = { ... } },
}
```

The animation is in ox_lib's progress format: `{ dict, clip, flag }` or `{ scenario }`. Packing takes the time of its recipe. The player can cancel every bar, and nothing is taken then. The server measures the time itself, so a bar that ends early changes nothing.

## Seeing the plants

```lua
Config.Stream = {
    range = 80.0,
    buffer = 170.0,
    collision = true,
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres around the player in which plants are built in their game. |
| `buffer` | Metres past that range the server already tells the game about, so plants are there before the player arrives. |
| `collision` | Plants are solid. |

Plants are not networked objects: each game builds the plants near it on its own and swaps the model when a plant reaches its next stage. A game only ever learns of the plants around its player.

## Packing

```lua
Config.Packing = {
    enabled = true,
    maxPerRun = 20,
    recipes = {
        {
            inputs = { { item = 'green_leaf', amount = 5 }, { item = 'plastic_bag', amount = 1 } },
            output = { item = 'green_leaf_pack', amount = 1 },
            time = 8,
        },
    },
    places = {
        { label = 'Backyard', coords = vec4(-1171.4, -1572.0, 4.66, 125.0), radius = 2.0, ped = 'g_m_y_mexgoon_01', blip = false },
    },
    table = { item = 'packing_table', prop = 'bkr_prop_weed_table_01a' },
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false` removes packing: no places, no table. |
| `maxPerRun` | One press packs batch after batch until the inputs run out, at most this many. `1` = one batch per press. |
| `recipes` | Ships empty. Tried from the top: the first recipe the player carries everything for is packed. `time` is seconds per batch. |
| `places` | Ships empty. Where to pack: `{ label, coords = vec4(...), radius }`. `ped` (a ped model) and `blip` (`{ sprite, color, scale }`) are optional. |
| `table.item` | An item that packs wherever the player stands. It is not used up. `false` turns it off. |
| `table.prop` | The table that stands in front of the player while they pack with the item. `false` = no prop. |

Each batch takes the inputs first and gives the output second. If the output does not fit, the inputs come back, with all the data they had.

The packed item takes over the potency and the strain of what it is made of. Items of the same potency and strain are taken together, the best ones first. A batch of 3 items at 90 % and 2 at 60 % makes an item of 78 %, rounded to `Config.Quality.step`. A harvest item without a potency counts at `Config.Quality.unknown`. See [Items](./items.md#quality-on-the-item).

A second recipe, for example a larger pack:

```lua
{
    inputs = { { item = 'green_leaf_pack', amount = 10 }, { item = 'cardboard_box', amount = 1 } },
    output = { item = 'green_leaf_box', amount = 1 },
    time = 15,
},
```

Put it above the first one if it shall win when both are possible.

## Buyers

```lua
Config.Buyers = {
    enabled = true,
    active = 4,
    account = 'cash',
    reroll = 60,
    maxPerSale = 0,
    noPolice = true,
    groups = nil,
    goods = {
        { item = 'green_leaf_pack', min = 220, max = 300 },
    },
    places = {
        { id = 'stab_city', label = 'Earl', ped = 'a_m_m_hillbilly_02', coords = vec4(78.4, 3705.2, 41.08, 90.0) },
    },
    range = 2.0,
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false` removes the buyers, for a server whose own script sells the harvest. |
| `active` | How many of the places are drawn at every start. `0` = all of them. |
| `account` | What the buyer pays in: `'cash'`, `'bank'` or `'black'`. |
| `reroll` | Minutes after which a buyer rolls new prices. `0` = only at the start. |
| `maxPerSale` | The most of one item a buyer takes at once. `0` = everything. |
| `noPolice` | The jobs of `Config.Police` cannot sell. |
| `groups` | Who may sell. `nil` = everyone. Jobs or gangs: `'ballas'`, `{ 'ballas', 'vagos' }` or `{ ballas = 1 }` (name = minimum grade). |
| `goods` | Ships empty. The price range per piece, in whole money. |
| `places` | Ships empty. The buyers: `{ id, label, ped, coords = vec4(...), blip }`. `id` is a name of its own, `blip` is optional. |
| `range` | Metres from the buyer. |

A buyer takes everything of `goods` the player carries, at a price the buyer rolled inside the range. Each buyer rolls its own prices, so it can be worth the drive. A player with nothing to sell is told what the buyer pays.

With more places than `active`, every start draws others, so the buyers move around. To take the coordinates of a place, stand there and use a coordinate command of your server (most frameworks and admin menus have one). The heading is the fourth number of `vec4`.

The goods are taken first and the money is paid second. If the money cannot be paid, the goods come back.

## Places

How the packing places and the buyers open:

```lua
Config.Places = {
    method = 'auto',
    pedDistance = 60.0,
    scenario = 'WORLD_HUMAN_SMOKING',
    packIcon = 'fa-solid fa-box',
    sellIcon = 'fa-solid fa-hand-holding-dollar',
}
```

| Option | Meaning |
|--------|---------|
| `method` | `'auto'` = a target where the place has a ped and ox_target runs, the key everywhere else. `'key'` or `'target'` forces one. |
| `pedDistance` | Metres from which a ped exists. |
| `scenario` | What the peds do. `false` = they stand still. |
| `packIcon`, `sellIcon` | The icons of the target options. |

## Staff

```lua
Config.Admin = {
    list = 'plants',
    remove = 'plantremove',
    radius = 50,
}
```

| Command | What it does |
|---------|--------------|
| `/plants [metres]` | Lists the plants around you (the nearest 60) with strain, owner, state and distance. Without a number it looks `radius` metres around. Each entry sets a waypoint or removes the plant. In the server console it prints how many plants stand, by strain and by owner. |
| `/plantremove <id>` | Removes a plant by its number. Works in the server console too. |

Both are for admins (di_core's `Config.AdminAce`). Set a name to `false` to remove the command.

## Security

```lua
Config.Security = {
    rangeTolerance = 1.5,
    workTolerance = 750,
    burst = 5,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `rangeTolerance` | Metres the server allows over the ranges above (lag). |
| `workTolerance` | Milliseconds a piece of work may end early (lag). |
| `burst`, `perSecond` | Requests a player may send at once, and how many are refilled per second. |
| `invalidLimit`, `invalidWindow` | Malformed requests within that many seconds. Past the limit, the player's requests are ignored for that long and the console names them. |

Only change these if you know why. What the server checks on every request: that a character is loaded, alive and on foot, the distance to the plant or the place, the rights, the items, that nobody else works on the plant, and that every value has the right type and range. Amounts, prices and times are never taken from the player's game.

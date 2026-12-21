---
order: 3
---

# Configuration

All Meth Cooking settings are in `config.lua`. For the items the config names, and `Config.Items`, see [Items](./items.md).

The script ships without content: `Config.Recipes`, the packing recipes, the buyers' goods and the buyer places are empty, each with one complete commented example in `config.lua`. The settings (the lab kit, the vehicle models, the gauges, the danger, the cooldowns and the rest) have their defaults. Without a recipe the labs can be set up and opened, but nothing is cooked, and the console prints one hint at the start:

```bash
[di_methlab] no recipe to cook yet: the labs can be set up and opened, but nothing is cooked until Config.Recipes in config.lua has a recipe. config.lua holds a complete example, the documentation explains it.
```

To use the example, remove the `-- ` in front of its lines in `Config.Recipes`, `Config.Packing.recipes`, `Config.Buyers.goods`, `Config.Buyers.places` and the commented items in `Config.Items`.

An entry the script cannot use (a recipe without steps, a range upside down, a buyer without coordinates) is left out and named in the server console with its place in the config. The rest still works.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the cook screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every lab, cook, sale and malformed request to the server console. |
| `Config.Database.table` | `'di_methlab'` | Name of the table, created on the first start. Letters, digits and `_` only. |

## The cook screen

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    side = 'right',
}

Config.Keys = {
    up   = { code = 'KeyW', label = 'W' },
    down = { code = 'KeyS', label = 'S' },
    vent = { code = 'KeyV', label = 'V' },
    stir = { code = 'KeyF', label = 'F' },
    add  = { code = 'KeyE', label = 'E' },
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the buttons and of the needle of a gauge. |
| `highlight` | Colour of the green range of a gauge and of the purity bar. |
| `side` | Where the screen stands: `'right'` or `'left'`. The game stays visible next to it. |
| `Config.Keys` | The key of each control while the screen is open. `code` is the key as a browser names it (`KeyW`, `Space`, `ArrowUp`), `label` is what the button shows. `Esc` always leaves the screen. |

## The lab

```lua
Config.Lab = {
    models = { 'journey', 'camper' },
    kit = 'lab_kit',
    kitBack = true,
    remove = 'owner',
    reach = 6.0,
    side = 3.0,
    rearOnly = true,
    leave = 2.5,
    maxSpeed = 0.5,
    moved = 2.0,
    max = 0,
    places = {},
}
```

| Option | Meaning |
|--------|---------|
| `models` | The vehicle models a kit can be set up in. Add any model name, also of an add-on vehicle. |
| `kit` | The item that is set up. It is taken when the lab is set up. |
| `kitBack` | `true` = taking the lab out gives the kit back. |
| `remove` | Who may take the kit out again: `'owner'` (the player who set it up) or `'anyone'` at the lab. |
| `reach` | Metres from the middle of the vehicle the cook may stand. |
| `side` | Metres to the left and right of the vehicle's middle line the cook may stand. |
| `rearOnly` | `true` = only behind the middle of the vehicle. `false` = anywhere around it within `reach`. |
| `leave` | Extra metres a cook may step away during a cook before it counts as left. |
| `maxSpeed` | Metres per second. A vehicle faster than this is not parked: no kit is set up and no cook starts. |
| `moved` | Metres a vehicle may shift during a cook before it counts as driven off. |
| `max` | Labs one player may have set up at once. `0` = no limit. |
| `places` | Fixed labs, see below. |

Which vehicles hold a kit is stored by plate. A vehicle that gets another plate is no lab any more, and its entry stays until staff remove it (see [Staff](#staff)).

The plate text is all a lab is known by. Two vehicles of a lab model with the same plate text are the same lab, so lab vehicles need plates of their own. A kit set up in a vehicle that later disappears for good, such as a parked camper of the game world, keeps its entry and counts towards `max` until staff remove it. To allow kits only in vehicles a player owns, check the plate in `Open.CanInstall` (see [Customization](./customization.md)).

The cook stands on foot at the back of the vehicle. The Journey and the Camper have no inside a player can walk into, so the script does not depend on seats or doors, and every model you add works the same way. The engine has to be off, during the set-up and during the whole cook.

### Fixed labs

A fixed lab is a place that works as a lab without a vehicle and without a kit, for example a room in an interior:

```lua
places = {
    { id = 'warehouse', label = 'Warehouse lab', coords = vec3(1005.8, -3200.4, -38.5), radius = 2.5 },
},
```

| Field | Meaning |
|-------|---------|
| `id` | Letters, digits and `_`. Each place needs its own, and it should never change later. |
| `label` | The title of the screen. |
| `coords` | Where the cook stands. |
| `radius` | Metres around it in which the lab opens and the cook has to stay (plus `Config.Lab.leave`). |
| `bucket` | Optional. The routing bucket (instance) the lab is in: only players in it can use it. Default `0`, the normal world. |

A fixed lab cannot be taken out and is never lost in a fire. It has its own cooldown, like every lab.

## Recipes

`Config.Recipes` is empty as shipped. This is the example of `config.lua` without the `-- ` in front of it: five steps, about four and a half minutes.

A recipe is one product. The key (`crystal`) is not shown anywhere: the name on the screen is the text `recipe_<key>` of the locale files, or `label`.

```lua
Config.Recipes = {
    crystal = {
        label = 'Crystal',
        ingredients = {
            { item = 'lab_base', amount = 2 },
            { item = 'lab_solvent', amount = 1 },
            { item = 'lab_reagent', amount = 1 },
            { item = 'lab_salt', amount = 1 },
        },
        gas = { item = 'lab_gas', amount = 1 },
        output = { item = 'meth_tray', amount = 1 },
        steps = {
            { key = 'mix',         time = 40, temp = { 14, 34 }, pressure = { 0, 30 },  add = 'lab_base',    events = { 'foam' } },
            { key = 'heat',        time = 50, temp = { 52, 72 }, pressure = { 10, 50 }, add = 'lab_solvent', events = { 'pressure', 'flameout' } },
            { key = 'cook',        time = 80, temp = { 82, 96 }, pressure = { 40, 75 }, add = 'lab_reagent', events = { 'pressure', 'flameout', 'hotspot', 'foam' } },
            { key = 'cool',        time = 45, temp = { 30, 48 }, pressure = { 5, 40 },  events = { 'pressure', 'hotspot' } },
            { key = 'crystallise', time = 55, temp = { 6, 24 },  pressure = { 0, 20 },  add = 'lab_salt',    events = { 'clump', 'foam' } },
        },
    },
}
```

| Option | Meaning |
|--------|---------|
| `ingredients` | Taken when the cook starts, all at once. |
| `gas` | The burner's gas, taken at the start as well. `false` = this recipe needs none. |
| `output.item`, `output.amount` | What a finished batch gives. With grades the item is `item` plus `_low`, `_mid` or `_high`. To use your own names: `graded = { low = 'my_low', mid = 'my_mid', high = 'my_high' }` inside `output`. |
| `steps` | Run from the top. |

Each step:

| Field | Meaning |
|-------|---------|
| `key` | Names the step: the text `step_<key>` of the locale files, or `label` in the step. |
| `time` | Seconds the step runs. |
| `temp` | `{ from, to }`: the green range of the temperature gauge, 0 to 100. |
| `pressure` | `{ from, to }`: the green range of the pressure gauge, 0 to 100. |
| `add` | An ingredient of the recipe that goes in when the step begins. The step waits until the cook presses **Add**. Leave it out for a step that starts on its own. |
| `events` | The events (keys of `Config.Events.list`) that may come up in this step. Leave it out for none. |

All ingredients are taken at the start, whichever step shows them. `add` only decides at which step the cook has to press the button, and gives the cook time to bring the gauges into the new range first.

A second recipe is a second entry. The screen then shows a picker. Its tray needs a packing recipe and its bags an entry in the buyers' goods, see [Packing](#packing) and [Buyers](#buyers). Every item a recipe uses belongs into `Config.Items` as well, see [Items](./items.md).

## How the gauges work

Both gauges run from 0 to 100. The model is small on purpose, so a cook can be learned and a recipe can be balanced by reading four numbers.

```lua
Config.Gauges = {
    burner = { levels = 5, start = 0 },
    temp = { start = 12, up = 5.0, down = 4.0 },
    pressure = { start = 0, rise = 3.0, leak = 0.6 },
    vent = { drop = 20, danger = 4, cooldown = 3, smoke = 6 },
    stir = { pull = 5, cooldown = 3 },
}
```

**Temperature** follows the burner. Each burner level stands for a temperature: level x 100 / `levels`. With 5 levels these are 0, 20, 40, 60, 80 and 100. The temperature moves towards that value by `up` points per second when it has to rise and by `down` points per second when it has to fall.

**Pressure** follows the temperature. Every second it changes by `rise` x temperature / 100, minus `leak`. With the defaults it holds still at a temperature of 20, falls below that, and rises by 1.2 points per second at 60 and by 2.1 at 90. It never rises above 100 or falls below 0.

**Vent** lets `drop` points of pressure out with one press and lowers the danger by `danger` points. It makes smoke for `smoke` seconds, which everybody nearby sees. After a press it rests for `cooldown` seconds.

**Stir** pulls the temperature up to `pull` points towards the middle of the step's green range, at once. It rests for `cooldown` seconds as well.

What this means for the example recipe:

| Step | Temperature range | What holds it |
|------|-------------------|---------------|
| Mixing | 14 to 34 | Burner level 1 (20). The pressure stays where it is. |
| Heating | 52 to 72 | Level 3 (60). The pressure climbs slowly: vent now and then. |
| Cooking | 82 to 96 | No level lies in the range: level 4 is 80, level 5 is 100. The cook switches between the two or stirs, and vents about every ten seconds. |
| Cooling | 30 to 48 | Level 2 (40). The temperature falls by 4 points per second, so the range is reached late: this is where the settle time helps. |
| Crystallising | 6 to 24 | Level 1 (20), close to the upper end. The pressure has to come down below 20. |

A step that asks for a temperature no burner level reaches is the hard one of a recipe. To make a recipe easier, widen its ranges or put them around a burner level. To make it harder, narrow them, move them between two levels, or raise `Config.Gauges.pressure.rise`.

The gauges also move while a step waits for its ingredient. A cook can use that to prepare the next range before pressing **Add**.

## Purity

```lua
Config.Purity = {
    settle = 8,
    loss = 0.6,
    idleAfter = 10,
    idleLoss = 0.5,
    metadata = 'auto',
    step = 5,
    grades = {
        { key = 'high', from = 80 },
        { key = 'mid',  from = 50 },
        { key = 'low',  from = 0 },
    },
}
```

Purity runs from 0 to 100 %. Every second in which both gauges are in the green raises it, by so much that a perfect cook ends at exactly 100. Every second with a gauge outside lowers it.

| Option | Meaning |
|--------|---------|
| `settle` | Seconds at the start of every step that do not count, neither for nor against: the time to get into the new range. |
| `loss` | Percent lost per second, for each gauge outside the green. Both outside cost twice. |
| `idleAfter` | Seconds the cook may wait with **Add** before the wait costs purity. |
| `idleLoss` | Percent lost per second after that. |
| `metadata` | `'auto'`: writes the purity on the tray and the bags as item metadata, through di_core, wherever the inventory keeps metadata and keeps two purities apart, also when a player drags one stack onto another: di_inventory and ox_inventory. The ESX default inventory keeps no metadata, and qs-inventory would let players merge two purities by hand: there the grades are used, and nothing fails. `false` = always the grades. `true` = as `'auto'`, and the console says so when the grades are used. See [Items](./items.md#purity-on-the-item). |
| `step` | With metadata: the purity is rounded to this, so that items stack. |
| `grades` | Without metadata: a batch becomes one of these grades. From the top, the first grade whose `from` the purity reaches. The keys are part of the item names (`meth_tray_high`). |

With the example recipe, 230 of its 270 seconds count (5 steps, 8 seconds of settling each). One second in the green is worth 0.43 %, one second with a gauge outside costs 0.6 %.

In our simulated runs of the example recipe, a cook who watches the gauges all the time ends at 99 to 100 %. One who looks at the screen every second and a half and needs three seconds for an event ends at roughly 80 to 95 %, depending on how well the gauges are corrected. One who never touches the burner loses the lab within a minute.

## Danger

```lua
Config.Danger = {
    perSecond = 1.5,
    far = 20,
    farPerSecond = 3.0,
    smokeAt = 60,
    abandonAt = 60,
    outcome = 'fire',
    destroyLab = true,
    fire = { seconds = 40, radius = 5.0, damage = 8, interval = 2, engine = 50.0 },
    explosion = { type = 9, damage = 1.0 },
}
```

Danger runs from 0 to 100 and only goes up on its own: time outside the ranges and missed events raise it. Only venting lowers it.

| Option | Meaning |
|--------|---------|
| `perSecond` | Danger per second, for each gauge outside the green. |
| `far`, `farPerSecond` | A gauge more than `far` points outside its range raises the danger by `farPerSecond` instead. |
| `smokeAt` | From this danger on the lab smokes all the time. |
| `abandonAt` | A batch that is left alone (walking off, driving off, dying, disconnecting, never adding the next ingredient) with the danger at or above this burns as if it had reached 100, so stepping back is no way around the fire. `false` = a batch that is left only goes out. |
| `outcome` | What happens at 100: `'fire'` or `'explosion'`. The batch and the ingredients are gone either way. |
| `destroyLab` | `true` = the lab kit is lost with it. A fixed lab is never lost. |
| `fire.seconds` | How long the lab burns. |
| `fire.radius`, `fire.damage`, `fire.interval` | Everybody within `radius` metres loses `damage` health every `interval` seconds. A gas mask does not help against fire. |
| `fire.engine` | The engine health the vehicle is left with (1000 = new, 0 = dead). `false` = the vehicle is not touched. |
| `explosion.type`, `explosion.damage` | The game's explosion type (9 = a gas canister) and its damage scale. |

> [!NOTE]
> An explosion is created by the cook's own game, after the server decided it. An anticheat that blocks explosions from games needs this resource on its allow list. With `outcome = 'fire'` no explosion is created.

## Events

```lua
Config.Events = {
    enabled = true,
    gap = { min = 14, max = 26 },
    quiet = 6,
    window = 5,
    miss = { purity = 6, danger = 14 },
    list = {
        pressure = { control = 'vent', effect = { pressure = 18 } },
        foam     = { control = 'stir' },
        flameout = { control = 'up',   effect = { burner = 0 } },
        hotspot  = { control = 'down', effect = { temp = 10 } },
        clump    = { control = 'stir' },
    },
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `false` = no events at all. |
| `gap` | Seconds between two events, drawn anew each time. |
| `quiet` | Seconds at the start of a step without an event. |
| `window` | Seconds to react. No event comes up so late in a step that its window would run past the step's end. |
| `miss` | What a missed event costs: percent of purity and points of danger. |
| `list` | The events. A step names the ones that may come up in it. |

Each event:

| Field | Meaning |
|-------|---------|
| `control` | The control that settles it: `'up'`, `'down'`, `'vent'` or `'stir'`. |
| `effect.temp`, `effect.pressure` | Added to the gauge when the event comes up. |
| `effect.burner` | `0` puts the burner out. Pressing **Burner up** in time lights it again at the level it had. |
| `label` | The text of the event. A text `event_<key>` of the locale files wins over it. |

The press that settles an event also does what the control always does: venting for a pressure spike lets pressure out. A control that is resting still settles its event, by key and by button, and does nothing else.

## The cook

```lua
Config.Cook = {
    grace = 20,
    onLeave = 'lost',
    salvage = { factor = 0.5, max = 40 },
    idleEnd = 180,
    collectTime = 10,
    anim = { dict = 'anim@amb@clubhouse@tutorial@bkr_tut_ig3@', clip = 'machinic_loop_mechandplayer', flag = 1 },
}
```

| Option | Meaning |
|--------|---------|
| `grace` | `Esc` leaves the screen. The cook goes on for this many seconds and can be picked up again at the lab. After that it counts as left. |
| `onLeave` | What leaving, driving off, dying or disconnecting does to the batch: `'lost'` = it is gone. `'salvage'` = it is finished at low purity. |
| `salvage` | With `'salvage'`: the purity so far times `factor`, `max` at most. A batch of 0 % saves nothing. |
| `idleEnd` | Seconds a step may wait for its ingredient ("Add") before the batch counts as left, so nobody holds a lab by waiting. `0` = no limit. |
| `collectTime` | Minutes a finished tray waits in the lab for the cook. After that it is gone. |
| `anim` | What the cook and the helper do while the screen is open: `{ dict, clip, flag }` or `false`. |

A cook ends when the cook walks away (further than the lab's range plus `Config.Lab.leave`), gets into a vehicle, dies, changes the character or disconnects, and when the engine is started, the vehicle is moved or the vehicle disappears. The ingredients are gone in every case. A batch that is left with the danger at `Config.Danger.abandonAt` or above burns.

A hitch of the server is not counted against the cook: after a standstill a batch is counted on by three seconds at most, and an event that was up stays up for the time it had left.

## The helper

```lua
Config.Helper = {
    enabled = true,
    controls = { 'vent', 'stir' },
    purityBonus = 1.2,
}
```

A second player who opens a lab with a running cook joins as the helper. The helper can press the controls of `controls`. The cook keeps every control, so a helper who does nothing costs the cook nothing. While a helper is in, the purity rises faster by `purityBonus` (1.2 = 20 % faster, 1.0 = no bonus). The tray belongs to the cook: how the two share it is up to them.

Anybody who stands at the lab can join. The cook's screen has a button that sends the helper away, and whoever was sent away stays out of that batch. To limit who may help at all, for example to the cook's own gang, use `Open.CanHelp` (see [Customization](./customization.md)).

A helper who closes the screen, walks away, dies or disconnects is out. The cook goes on.

## Cooldowns

```lua
Config.Cooldown = {
    player = 15,
    lab = 10,
    limit = 0,
}
```

| Option | Meaning |
|--------|---------|
| `player` | Minutes before the same player may start the next cook, in any lab. `0` = none. |
| `lab` | Minutes before the next cook may start in the same lab, by anyone. `0` = none. |
| `limit` | Cooks one player may start per server restart. `0` = no limit. |

Both cooldowns start when a cook ends, whether it finished or failed. They and the limit are kept in memory: a restart of the server or of the resource clears them.

## Smoke, alerts and fumes

```lua
Config.Smoke = {
    enabled = true,
    range = 250.0,
    asset = 'core',
    effect = 'exp_grd_bzgas_smoke',
    scale = 1.4,
    offset = vec3(0.0, -1.5, 1.6),
    fire = { asset = 'core', effect = 'ent_ray_heli_aprtmnt_l_fire', scale = 1.2, offset = vec3(0.0, -1.0, 0.6) },
}
```

Smoke is a particle effect of the game at the lab. The server starts and stops it, and every game within `range` metres shows it. `asset` and `effect` name the particle, `offset` is right, forward and up from the middle of the vehicle. `fire` is the effect of a burning lab. `enabled = false` turns the smoke off, and the fumes with it. A fire still burns.

A lab smokes for a few seconds after every vent, and all the time from `Config.Danger.smokeAt` on.

```lua
Config.Alert = {
    vent = 4,
    smoke = 20,
    fire = 100,
    cooldown = 120,
}
```

The chance in percent that `Open.Dispatch` runs: per press of **Vent**, when the lab starts to smoke all the time, and when it burns or blows up. `cooldown` is the least time in seconds between two alerts of the same lab. The hook does nothing until you connect your dispatch script, see [Customization](./customization.md#dispatch).

```lua
Config.Fumes = {
    enabled = true,
    radius = 6.0,
    interval = 4,
    damage = 3,
    mask = 'gas_mask',
    cough = true,
    blur = true,
}
```

While a lab smokes, everybody within `radius` metres who has no gas mask is hit every `interval` seconds: `damage` health, a coughing animation and a short haze over the screen. `mask` is an item that protects while it is carried, `false` = nothing protects. `damage = 0` keeps only the effect. The cook breathes the fumes too.

To ask your clothing script whether a mask is worn instead, see `Open.HasMask` in [Customization](./customization.md#server-hooks).

## Police

```lua
Config.Police = {
    jobs = { 'police', 'sheriff' },
}
```

These jobs cannot sell to the buyers (`Config.Buyers.noPolice`).

## Packing

The packing recipes are empty as shipped. This is the example of `config.lua`, which packs the tray of the example recipe:

```lua
Config.Packing = {
    enabled = true,
    recipes = {
        {
            tray = 'meth_tray',
            needs = { { item = 'plastic_bag', amount = 10 } },
            output = { item = 'meth_bag', amount = 10 },
            time = 8,
        },
    },
}
```

Using a tray from the inventory packs it wherever the player stands. The purity of the tray goes on to the bags: a tray of the high grade gives bags of the high grade, and with metadata the bags carry the same number.

| Option | Meaning |
|--------|---------|
| `tray` | The output item of a recipe in `Config.Recipes`. With grades, `meth_tray` stands for all three graded trays. |
| `needs` | What is used up next to the tray. |
| `output` | The bags. With grades the item is `item` plus `_low`, `_mid` or `_high`, or the names you list in `graded`. |
| `time` | Seconds. |

`enabled = false` turns packing off: the trays are then plain items for your own script. The script makes every tray of a packing recipe usable on its own, and marks it `usable` in `Config.Items` where you leave that out.

## Buyers

The goods and the places are empty as shipped: no buyer stands anywhere until you add places. This is the example of `config.lua` with its one buyer:

```lua
Config.Buyers = {
    enabled = true,
    active = 3,
    account = 'cash',
    item = false,
    reroll = 60,
    maxPerSale = 0,
    noPolice = true,
    groups = nil,
    goods = {
        {
            item = 'meth_bag',
            low = { min = 60, max = 90 },
            mid = { min = 110, max = 150 },
            high = { min = 170, max = 220 },
            pure = { min = 190, max = 240 },
            atZero = 0.25,
        },
    },
    places = {
        { id = 'sandy_motel', label = 'Hank', ped = 'a_m_m_hillbilly_01', coords = vec4(1142.4, 2664.0, 38.16, 90.0) },
    },
    range = 2.0,
}
```

A buyer takes every bag of `goods` the player carries, the best first, at a price that follows the purity.

| Option | Meaning |
|--------|---------|
| `enabled` | `false` = no buyers, for a server whose own script sells the bags. |
| `active` | How many of the places are drawn at every start. `0` = all of them. |
| `account` | What the buyer pays in: `'cash'`, `'bank'` or `'black'`. |
| `item` | An item to pay in instead, one piece per dollar: `'marked_bills'`. `false` = the account. |
| `reroll` | Minutes after which a buyer rolls new prices. `0` = only at the start. |
| `maxPerSale` | The most bags a buyer takes at once. `0` = everything. |
| `noPolice` | The jobs of `Config.Police` cannot sell. |
| `groups` | Who may sell: `nil` = everyone. Jobs or gangs: `'ballas'`, `{ 'ballas', 'vagos' }` or `{ ballas = 1 }` (name = minimum grade). |
| `range` | Metres from the buyer. |

Each entry of `goods`:

| Field | Meaning |
|-------|---------|
| `item` | The bag of a packing recipe. With grades it stands for all three graded bags. |
| `low`, `mid`, `high` | The price range per bag for each grade. Every buyer rolls a price inside it. |
| `pure` | With metadata: the range for a bag of 100 %. |
| `atZero` | With metadata: a bag of less pays less, down to this share of the price at 0 % (0.25 = a quarter). In between the price follows the purity evenly. |

Each entry of `places`: an `id` of its own, a `label` (the buyer's name), a `ped` model, `coords` as `vec4` (position and heading) and optionally a `blip` as `{ sprite, color, scale }`. Without a blip the buyers are found by word of mouth.

A player with nothing to sell is told what the buyer pays today.

## Interaction

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    labIcon = 'fa-solid fa-flask',
    sellIcon = 'fa-solid fa-hand-holding-dollar',
    pedDistance = 60.0,
    scenario = 'WORLD_HUMAN_SMOKING',
}
```

| Option | Meaning |
|--------|---------|
| `method` | `'auto'` follows [`Config.Interaction` of di_core](../di_core/configuration.md#interaction): by default the key while di_interact is installed, else a target on the lab vehicles and the buyers where ox_target runs. `'key'` or `'target'` to force one. |
| `key`, `keyLabel` | The control id of the key (38 = E) and what the prompt shows. |
| `labIcon`, `sellIcon` | The icons of the target options. |
| `pedDistance` | Metres from which a buyer's ped exists. |
| `scenario` | What the buyers do while they wait. |

The prompt and the target option only show at a vehicle that holds a kit, and only at its back.

## Work

```lua
Config.Work = {
    install = { time = 8, anim = { dict = 'mini@repair', clip = 'fixing_a_ped', flag = 1 } },
    remove  = { time = 6, anim = { dict = 'mini@repair', clip = 'fixing_a_ped', flag = 1 } },
    pack    = { anim = { dict = 'anim@amb@clubhouse@tutorial@bkr_tut_ig3@', clip = 'machinic_loop_mechandplayer', flag = 1 } },
    sell    = { time = 2, anim = { dict = 'mp_common', clip = 'givetake1_a', flag = 49 } },
}
```

How long each piece of work takes in seconds, and what the player does meanwhile. The animation is in ox_lib's progress format: `{ dict, clip, flag }` or `{ scenario }`. The time of packing is the one of its recipe.

## Staff

```lua
Config.Admin = {
    list = 'methlabs',
    remove = 'methlabremove',
}
```

For admins (di_core's `Config.AdminAce`). `false` in place of a name turns that command off.

| Command | What it does |
|---------|--------------|
| `/methlabs` | Lists the vehicle labs with their plate, owner and whether a cook runs in them, with a waypoint and a button to remove each (the first 60, sorted by plate). In the server console it prints the whole list. |
| `/methlabremove <plate>` | Removes the lab of that plate, without giving a kit back. A cook that runs in it ends. Works in the server console too. While a finished tray waits in the lab, the command and the button of `/methlabs` refuse with a message: its cook has to take the tray out first. |

## Security

```lua
Config.Security = {
    rangeTolerance = 1.5,
    workTolerance = 750,
    burst = 5,
    perSecond = 1,
    inputsPerSecond = 8,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `rangeTolerance` | Metres the server allows over the ranges above, for lag. |
| `workTolerance` | Milliseconds a piece of work may end early. |
| `burst`, `perSecond` | Requests a player may send at once, and how many are refilled per second. |
| `inputsPerSecond` | Presses of the cook's controls per second and player. More are dropped. |
| `invalidLimit`, `invalidWindow` | Malformed requests within `invalidWindow` seconds. Past the limit the player's requests are ignored for that long, and the console names the player. |

Only change these if you know why. What the server checks and what it cannot check is listed in [Customization](./customization.md#what-a-modified-game-could-still-do).

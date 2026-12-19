---
order: 4
---

# Configuration

The settings are in `config.lua`, the categories of props are in `categories.lua`. Both stay editable when the resource is escrowed. Restart `di_propplacer` after a change. Categories made in the game need no restart.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts. `'auto'` follows di_core's `Config.Locale`. Or name a file of `locales/`: `'en'` or `'de'`. A language without a file uses English, with a note in the console. A text missing in `de.lua` comes from English. The old name `Config.Language` still counts when `Config.Locale` is not set. |
| `Config.Debug` | `false` | Prints every log line and more detail to the server console, and turns on the debug commands. Leave it off on a live server. |

The debug commands, only with `Config.Debug = true`:

| Command | Where | What it does |
|---------|-------|--------------|
| `/ppdoortest [model]` | game | Builds a door model in front of you and registers it with the game's door system, locked. Checks whether a model works as a door. |
| `/ppdoortoggle` | game | Locks or unlocks every test door. |
| `/ppdoorclear` | game | Removes the test doors. |
| `/ppcatalogcheck` | game | Names every category model the game does not have: the categories of `categories.lua` and, while the editor is open, the ones made in the game that you see. |
| `ppymaptest` | server console or game (ace) | Writes one chair next to you as the test ymap `di_pp_test` into the maps resource. Run `ensure di_propplacer_maps` to load it. |
| `ppselftest` | server console or game (ace) | Checks the math, the database and the maps resource. |

## Filters

Access rules use one format, a filter. Staff access, every staff right, the zones and the doors use it.

```lua
{
    jobs = { police = 2 },                         -- job police from grade 2
    gangs = { ballas = 0 },                        -- gang ballas, every grade
    identifiers = { 'license:abc...', 'ABC12345' }, -- FiveM identifiers or character ids
    items = { 'key_lab' },                         -- whoever carries this item
    ace = 'propplacer.mapper',                     -- an ace permission
    admin = true,                                  -- di_core's admin check
    public = true,                                 -- everyone
}
```

Every part is optional. A filter passes when **any one** part passes.

| Part | Passes when |
|------|-------------|
| `jobs` | The player has one of these jobs, at the named grade or higher (grade 0–100). |
| `gangs` | The same for gangs. |
| `identifiers` | The player's character id (the citizenid on Qbox, the ESX identifier) or one of the player's FiveM identifiers (`license:...`, `discord:...`) is on the list. |
| `items` | The player carries at least one of these items. |
| `ace` | `IsPlayerAceAllowed` grants this ace. |
| `admin` | di_core counts the player as an admin. |
| `public` | Always. |

An empty filter `{}` lets nobody pass. A list holds at most 50 entries. Names are 1–64 characters.

Examples:

```lua
{ admin = true }                                   -- admins only (the default everywhere)
{ admin = true, ace = 'propplacer.mapper' }        -- admins and your mapping team
{ jobs = { realestate = 0 } }                      -- every agent of the job realestate
{ jobs = { police = 3 }, items = { 'master_key' } } -- police from grade 3, or whoever carries the master key
{}                                                 -- nobody
```

For the ace example, give your team the ace in `server.cfg`:

```bash
add_ace group.mapper propplacer.mapper allow
add_principal identifier.license:abc... group.mapper
```

## Staff access and rights

```lua
Config.Staff = {
    command = 'propplacer',
    key = '',
    access = { admin = true },
    rights = {
        place = { admin = true },
        editOthers = { admin = true },
        delete = { admin = true },
        publish = { admin = true },
        doors = { admin = true },
        worldDoors = { admin = true },
        zones = { admin = true },
        hide = { admin = true },
        history = { admin = true },
        export = { admin = true },
        import = { admin = true },
        categories = { admin = true },
        reloadMaps = { admin = true },
    },
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `command` | `'propplacer'` | Opens and closes staff mode. `''` registers no command. |
| `key` | `''` | Default key of the key mapping, for example `'F7'`. `''` is none: players bind it in **Settings > Key Bindings > FiveM**. |
| `access` | `{ admin = true }` | Who may open staff mode at all. |
| `rights` | all `{ admin = true }` | One filter per tool, see below. A right that is missing from the table is `{ admin = true }`. |

A right counts only while `access` passes too. The server checks access again on every request and when a player's job or gang changes. A staff member who loses access is sent out of the editor.

| Right | What it allows |
|-------|----------------|
| `place` | Place props, open, make, rename and duplicate projects, groups, move props between projects. |
| `editOthers` | Move, change and delete props other staff placed. Grouping them, or dissolving a group that holds them, needs it too. |
| `delete` | Delete props and projects. |
| `publish` | Publish projects, make them visible or hidden, lock and unlock them. |
| `doors` | Make placed props doors and change doors. |
| `worldDoors` | Make doors of the map lockable. |
| `zones` | Make and change decorating zones. |
| `hide` | Hide objects of the map. |
| `history` | The history, undo of a single change, snapshots. |
| `export` | Write `.ymap` files, bring props back, remove files. |
| `import` | Import CodeWalker `.ymap.xml` files. |
| `categories` | Make, change and delete categories in the game (**Place > Manage categories**), and add props to them with `K`. See [Categories made in the game](#categories-made-in-the-game). |
| `reloadMaps` | Restart the maps resource. Every player gets a short hitch. |

The **YMAP** menu shows with any one of `export`, `import` or `reloadMaps`, and holds only the rows of the rights the staff member has.

The search over every prop of the game and placing a model by its name are not rights of this table. They are set in [`Config.Props`](#props), for staff and players alike. Give your mapping team `Config.Props.search` too, or they see only the categories.

## Player mode

```lua
Config.Player = {
    command = 'decorate',
    freecam = false,
    reach = 10.0,
    account = 'bank',
    refund = 0.5,
    ownerChange = 'transfer',
    zoneRemoved = 'refund',
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `command` | `'decorate'` | Opens and closes player mode. The key mapping has no default key. |
| `freecam` | `false` | Players may use the freecam inside their zone. |
| `reach` | `10.0` | Metres from the ped to a prop a player places or moves. |
| `account` | `'bank'` | The di_core account prices are paid from. |
| `refund` | `0.5` | Share of the price given back when a prop is removed. A zone can set its own. |
| `ownerChange` | `'transfer'` | A zone gets a new owner: `'transfer'` (the props stay and belong to the new owner), `'refund'` (they go, each owner gets the refund share) or `'delete'` (they go, no refund). When the new owner is `nil` (the house goes back to nobody), the old owner's props are always handled as `'refund'`. |
| `zoneRemoved` | `'refund'` | A zone is removed with its props: `'refund'` (each owner gets the refund share) or `'delete'`. |

See [Decorating](./decorating.md) for how these play together.

## Editor

```lua
Config.Editor = {
    undo = 50,
    batch = 200,
    reach = 60.0,
    grid = { 0, 0.05, 0.1, 0.25, 0.5, 1.0 },
    angles = { 0, 1, 5, 15, 45, 90 },
    defaultGrid = 0.1,
    defaultAngle = 15,
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `undo` | `50` | Steps of undo and redo per player. |
| `batch` | `200` | Props in one request: rows, grids, circles and paste. |
| `reach` | `60.0` | Staff: metres from the camera to a prop. |
| `grid` | `0` to `1.0` | The grid steps in metres the settings cycle through. `0` is off. |
| `angles` | `0` to `90` | The angle steps in degrees. `0` is off. |
| `defaultGrid` | `0.1` | The grid step of a player who never changed it. |
| `defaultAngle` | `15` | The angle step of a player who never changed it. |

## Freecam

```lua
Config.Freecam = {
    maxDistance = 300.0,
    playerMargin = 5.0,
    speed = 8.0,
    fast = 4.0,
    slow = 0.25,
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `maxDistance` | `300.0` | Staff: metres the camera may leave the ped. |
| `playerMargin` | `5.0` | Players: metres the camera may leave the zone. |
| `speed` | `8.0` | Metres per second at the start. |
| `fast` | `4.0` | Times the speed while `Shift` is held. |
| `slow` | `0.25` | Times the speed while `Ctrl` is held. |

The server allows staff to work up to `maxDistance + Editor.reach + 5` metres from the ped.

## Streaming

Placed props are local objects. Each game builds the props around itself.

```lua
Config.Stream = {
    cell = 64.0,
    radius = 200.0,
    buffer = 50.0,
    perFrame = 10,
    maxObjects = 800,
    lod = 150,
    interval = 500,
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `cell` | `64.0` | Metres of one cell of the server's index. |
| `radius` | `200.0` | Metres around the player in which props are built. |
| `buffer` | `50.0` | Metres past the radius before a prop is removed again. |
| `perFrame` | `10` | Props built per frame. |
| `maxObjects` | `800` | Props at once per player. |
| `lod` | `150` | Default view distance of a prop in metres, at most `radius`. Each prop can have its own. |
| `interval` | `500` | Milliseconds between two checks of the player's position. |

## Lights

```lua
Config.Lights = { max = 32, distance = 60.0 }
```

Each game draws the `max` nearest lights within `distance` metres.

## Doors

```lua
Config.Doors = {
    system = 'auto',
    interaction = 'auto',
    saveState = true,
    distance = 2.0,
    locked = true,
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `system` | `'auto'` | `'auto'`: new doors go to ox_doorlock while it runs, else built in. `'builtin'`: always built in. `'ox_doorlock'`: ox_doorlock (built in, with a console warning, when it does not run). |
| `interaction` | `'auto'` | `'auto'`: asks `OpenClient.UseTarget`, which follows [`Config.Interaction` of di_core](../di_core/configuration.md#interaction): by default the `E` prompt while di_interact is installed, else the target when di_core has one. `'target'`: always the target, never the prompt (doors cannot be used when no target runs). `'key'`: always the prompt. |
| `saveState` | `true` | Keep locked and open over a restart. `false`: every door starts as it was set in the menu. |
| `distance` | `2.0` | Default metres to use a new door. |
| `locked` | `true` | Default state of a new door. |

See [Doors](./mapping.md#doors).

## Ymap

```lua
Config.Ymap = {
    resource = 'di_propplacer_maps',
    maxImport = 5000,
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `resource` | `'di_propplacer_maps'` | The resource that streams the exported files. If you rename it, change the `ensure` line and the name at the end of the `add_filesystem_permission` line, and keep the `add_ace` line for `di_propplacer`. |
| `maxImport` | `5000` | Entities of one imported file at most. |

When the resource is missing, the console says so and export and import are off.

## History

```lua
Config.History = { days = 30 }
```

Days the history of changes is kept (1–3650). Snapshots are not affected.

## Limits

```lua
Config.Limits = {
    props = 20000,
    perProject = 5000,
    perPlayer = 0,
    requests = 15,
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `props` | `20000` | Props of all projects and zones together. |
| `perProject` | `5000` | Props of one staff project. |
| `perPlayer` | `0` | Props one staff member placed in staff projects. `0` is no limit. |
| `requests` | `15` | Requests per second per player. More are refused with `Not so fast.` |

Zones have their own limits, see [Zones](./decorating.md#zones).

## Props

What the **Place** menu offers and who may place what, in staff mode and in player mode alike.

```lua
Config.Props = {
    search = { admin = true },
    searchPrice = 100,
    custom = { admin = true },
    parts = {
        search = true,
        categories = true,
        favourites = true,
        recent = true,
    },
    results = 50,
}
```

A prop comes from one of three places:

| Source | What it is | Who may place it |
|--------|------------|------------------|
| A category | A category of `categories.lua` or one made in the game, see [Categories](#categories). | Whoever passes the category's `access` filter. In a zone, only when the zone allows the category. |
| The search | Every placeable object of the game: the list `data/models.txt`, 16,541 names of the base game and the DLCs. | Whoever passes `search`. In a zone, only when the zone allows the search. |
| A name | A model that is not in the game list, typed by its exact name. For example a prop another resource streams. | Whoever passes `custom`. In a zone, only when the zone allows the search. |

| Option | Default | Meaning |
|--------|---------|---------|
| `search` | `{ admin = true }` | A [filter](#filters): who may search and place every prop of the game. `{ public = true }` lets every player search, in the zones that allow it. |
| `searchPrice` | `100` | Player mode: the price of a searched or named prop that is in no category, and of a category prop without a price of its own or of its category. `0` is free. The zone's factor counts. |
| `custom` | `{ admin = true }` | A filter: who may place a model that is not in the game list by its exact name. |
| `parts` | all `true` | The parts of the **Place** menu. `false` hides one for everyone. `search = false` hides the search field and with it the typed names: only the categories stay. |
| `results` | `50` | Rows per page of search results. A row **More results** shows the next page. |

The block list and `allowOnly` of [Models](#models) count for all three. A searched model that is also in a category the player may use here counts as that category's prop, with its price. Staff mode never pays.

`parts` only change what the menu shows. Who may place what is set by `search`, `custom` and the categories.

## Models

```lua
Config.Models = {
    allowOnly = false,
    block = {
        'prop_crashed_heli',
        'prop_shamal_crash',
        'prop_flagpole_2b',
    },
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `allowOnly` | `false` | `false`, or a list of model names. With a list, only these models and the models of the categories may be placed: the search offers only these names, and a typed name must be on the list. `CreateProp` and the import follow the list too. |
| `block` | three models | Models nobody may place, not even from a category, through the exports or an import. The search does not offer them. The start list comes from Badger-Anticheat's object blacklist. Add what your anticheat blocks. |

## Zones

`Config.Zones` holds fixed decorating zones, by key. It is empty by default. `config.lua` holds this example as a comment:

```lua
Config.Zones = {
    nightclub = {
        label = 'Nightclub',
        origin = { x = -1590.0, y = -3012.0, z = -78.0, h = 0.0 },
        shape = { type = 'box', size = { x = 40.0, y = 30.0, z = 10.0 } },
        bucket = 0,
        build = { jobs = { nightclub = 3 } },
        doors = { jobs = { nightclub = 0 } },
        limits = { props = 150, perCategory = { lights = 20 } },     -- 0 = no limit (props and each category)
        categories = { 'furniture', 'lights', 'decoration', 'plants' },
        search = false,
        prices = 1.0,
        refund = 0.5,
    },
}
```

Members of the job `nightclub` from grade 3 decorate the club, with up to 150 props of which at most 20 lights, from four categories at full price, without the search. Every member of the job may use the doors placed there.

`categories` and `search` work together:

| Setting | What the zone offers |
|---------|----------------------|
| `categories` left out | Every category the player may see, plus the search when the player passes `Config.Props.search`. |
| `categories = { 'furniture', ... }` | Only these categories. The search only with `search = true`. |
| `search = false` | No search in this zone, whatever `categories` says. |

To add a zone:

1. Stand at the place in the game and note the position and heading (for example with your admin menu's coordinate tool).
2. Add an entry to `Config.Zones`. The key (`nightclub`) uses letters, digits, `_` and `-`.
3. Set the shape around that origin. Every field is explained in [Zones](./decorating.md#zones).
4. Restart `di_propplacer`. Check the zone in staff mode with **Zones > Show zones**.

A zone with a mistake is named in the console (`Config.Zones.<key> is not valid and stays off`) and the rest still works.

A zone of `Config.Zones` is also saved to the database. The staff menu cannot change or remove it.

> [!IMPORTANT]
> A zone you take out of `Config.Zones` is not loaded at the next start, but its props stay in the database. The console names it. Put it back into `config.lua` to load it again with its props, or remove it for good with `exports.di_propplacer:RemoveZone('<key>')`. Its props are then refunded or deleted as `Config.Player.zoneRemoved` says. `RemoveZone('<key>', true)` keeps them as a staff project instead, see [Customization](./customization.md#server-exports). While the zone is not loaded, no other zone can take its key.

An owner set by a housing script stays over a restart, also for a config zone.

## Categories

`categories.lua` holds the categories of your server: what the **Place** menu lists, and what players may buy in their zones. Staff with the right `categories` can make more in the game, see [Categories made in the game](#categories-made-in-the-game). Both are one list. An id is unique across both, and the categories of the file come first, in the file's order.

```lua
Categories = {
    {
        id = 'furniture', label = { en = 'Furniture', de = 'Möbel' },
        props = {
            { model = 'prop_bench_01a', label = { en = 'Park bench', de = 'Parkbank' }, price = 120, tags = 'bench seat park outdoor' },
            'prop_bench_02',
            ...
        },
    },
}
```

| Field | Meaning |
|-------|---------|
| `id` | `a-z`, `0-9` and `_`, at most 32 characters. Zones and their limits name the category by it. |
| `label` | A plain text, or `{ en = '...', de = '...' }`. |
| `access` | Optional: a [filter](#filters), who sees the category and may place its props. Left out: everyone who may place. |
| `price` | Optional: the player price of every prop in it that has no price of its own. |
| `props` | The props, see below. |

The order in the file is the order of the menu. The ready categories, with about 310 props:

| `id` | Shown as |
|------|----------|
| `furniture` | Furniture |
| `office` | Office |
| `kitchen` | Kitchen |
| `bathroom` | Bathroom |
| `lights` | Lights |
| `decoration` | Decoration |
| `plants` | Plants |
| `signs` | Signs |
| `construction` | Barriers and construction |
| `garage` | Garage and tools |
| `service` | Police and medic |
| `doors` | Doors and gates |
| `blockers` | Blockers |
| `misc` | Misc |

For a new category, add a block to `Categories`. A mistake (an invalid id, an id used twice, an invalid prop) is named in the console, and the rest still loads.

### Props of a category

A prop is a bare model name, or a table:

```lua
'prop_bench_02',                                    -- the label is the model name, the price the category's
{ model = 'prop_bench_01a', label = { en = 'Park bench', de = 'Parkbank' }, price = 120, tags = 'bench seat park outdoor' },
```

| Field | Meaning |
|-------|---------|
| `model` | The game's model name. |
| `label` | A plain text or `{ en, de }`. Shown in the menu and found by the search. |
| `price` | Whole dollars in player mode. `0` is free. A zone can scale it. Left out: the category's `price`, else `Config.Props.searchPrice`. |
| `item` | Optional: placing takes one of this item instead of money. |
| `door = true` | The model works as a door: players may lock and open it. |
| `tags` | More words for the search. |

A bare light has no model, only a light:

```lua
{ light = { kind = 'point', r = 255, g = 214, b = 170, range = 6.0, intensity = 4.0 }, label = { en = 'Warm light', de = 'Warmes Licht' }, price = 120, tags = 'light lamp warm' },
```

Every model of the ready categories is part of the base game. `/ppcatalogcheck` (with `Config.Debug`) names every category model your game does not have. The doors are the game's own door props: hinged doors, garage doors, rolling doors and sliding gates. The blockers are boxes and walls with a simple collision, meant to be set invisible. They cost nothing.

### Prices

A prop's price is its own `price`, else its category's `price`, else `Config.Props.searchPrice`. A searched or named prop that is in no category costs `Config.Props.searchPrice` too. A prop is free only where a price of `0` says so.

| Prop | In a zone with `prices = 1.5` | In a zone with `prices = 'free'` |
|------|-------------------------------|----------------------------------|
| `price = 120` | $ 180 | Free |
| `price = 0` | Free | Free |
| `item = 'furniture_voucher'` | 1x Furniture Voucher | Free |
| From the search, `searchPrice = 100` | $ 150 | Free |

An item price ignores the factor. Staff never pay. See [Prices and payment](./decorating.md#prices-and-payment).

### Categories made in the game

Staff with the right `categories` open **Place > Manage categories**:

- **New category**: a name, then an id (fixed, `a-z`, `0-9` and `_`). The id starts as the name in these letters.
- Each category made in the game: **Name**, **Access** (who sees it and may place its props, a [filter](#filters)), **Show it to everyone again**, **Price**, the list of its props and **Delete the category**. Each prop has its own **Price** (empty: the category's) and **Take out of the category**.
- A category of `categories.lua` shows as **From the file**. It is changed only in the file: the game refuses with `That category comes from categories.lua and is changed there.`

To fill a category, select a row of the **Place** menu (a search result, a prop of a category, a favourite, a row **Place model**) and press `K` (**Add to a category**). Pick a category made in the game, or **New category**. The prop keeps the label, the price, the item, the door flag and the search words of the row it came from. A prop of the search has no price of its own, so it costs the category's price, or `searchPrice` when the category has none. To make props free, set the price to `0`.

Every change reaches every open editor at once, without a restart. The categories are kept in the table `di_propplacer_categories`. Deleting a category leaves the props placed from it where they are. A category of the database whose id a category of `categories.lua` uses is left out, with a note in the console.

### Adding your own prop

1. Find the model name. Most props are already in the search. A prop of a streamed pack is not in the game list: staff with `Config.Props.custom` place it by its exact name, and every player must have the pack.
2. Add it to a category: in the game, find it in the **Place** menu (or type its exact name) and press `K`. Or in `categories.lua`:

```lua
{ model = 'my_couch_01', label = { en = 'Leather couch', de = 'Ledercouch' }, price = 900, tags = 'couch sofa leather seat' },
```

3. For a door model add `door = true`. Check it first with `/ppdoortest my_door_01` (with `Config.Debug`): if the game's door system does not take it, it cannot be a door.
4. Restart `di_propplacer` after a change of `categories.lua`.

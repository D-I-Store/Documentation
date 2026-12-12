---
order: 2
---

# Configuration

The settings of Vehicle Shop are in `config.lua`, the dealers in `shops.lua` and the own vehicle list in `vehicles.lua`.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the dealer screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every purchase and every malformed request to the server console. |
| `Config.Source` | `'auto'` | Where the vehicles and prices come from, see [The vehicle list](#the-vehicle-list). |
| `Config.Storage` | `'auto'` | Where a bought vehicle is written, see [Where a vehicle is registered](#where-a-vehicle-is-registered). |
| `Config.Payment` | `{ 'bank', 'cash' }` | The accounts a vehicle is paid from, tried in this order. |
| `Config.Plate` | `'AAA 111'` | The pattern of a new plate. |
| `Config.CloseAfterBuy` | `true` | The screen closes after a purchase. It always closes when the buyer is put into the vehicle (`Config.Delivery.warp`). |

## The vehicle list

`Config.Source` says which list the dealers sell from:

| Value | The list |
|-------|----------|
| `'auto'` | The list of your framework: `'qbox'`, `'qbcore'` or `'esx'`. Without a framework `'config'`. |
| `'qbox'` | The vehicles of qbx_core (its `shared/vehicles.lua`): name, brand, price, category and type. |
| `'qbcore'` | The vehicles of qb-core (its `shared/vehicles.lua`): name, brand, price, category and the `shop` they belong to. |
| `'esx'` | The table `vehicles`, as esx_vehicleshop fills it: name, model, price and category. |
| `'config'` | The list in `vehicles.lua` of this resource. |

A vehicle without a price is left out. When the list of your framework cannot be read, the console says so and `vehicles.lua` is used.

After you changed a price in your framework's list, restart Vehicle Shop, or call `exports.di_vehicleshop:Reload()`.

### The own vehicle list

`vehicles.lua` ships empty. It is used without a framework, or with `Config.Source = 'config'`:

```lua
Vehicles = {
    { model = 'sultan', label = 'Sultan', brand = 'Karin', price = 25000, category = 'sedans' },
    { model = 'bati', label = 'Bati 801', brand = 'Pegassi', price = 24000, category = 'motorcycles' },
    { model = 'dinghy', label = 'Dinghy', brand = 'Nagasaki', price = 125000, category = 'boats', type = 'boat' },
}
```

| Field | Meaning |
|-------|---------|
| `model` | The spawn name of the vehicle. |
| `label` | The name in the list. Without it the game's own name of the model. |
| `brand` | Optional. Shown before the name when `Config.Look.brand` is on. |
| `price` | What it costs. |
| `category` | Any name of your own. Dealers pick their vehicles by it. |
| `type` | Optional: `'automobile'`, `'bike'`, `'boat'`, `'heli'`, `'plane'`, `'submarine'` or `'trailer'`. Without it the buyer's game says what the model is. |

A model that is not installed on the server is not shown in the list.

## The dealers

`shops.lua` holds the dealers. The key is the dealer's id:

```lua
Shops = {
    showroom = {
        coords = vec4(-33.7, -1102.0, 26.42, 70.0),
        preview = vec4(-47.5, -1097.2, 25.9, 340.0),
        delivery = {
            vec4(-28.6, -1085.6, 26.0, 330.0),
            vec4(-56.79, -1109.85, 26.43, 71.5),
        },
        blip = true,
        vehicles = {
            models = { 'blista', 'futo', 'sultan', 'buffalo', 'dominator', 'elegy2', 'comet2', 'granger', 'bati', 'zentorno' },
            except = { 'boats', 'helicopters', 'planes', 'cycles' },
        },
    },
}
```

The showroom starts with ten models. Take the `models` line out and it sells every vehicle of your framework but the categories in `except`.

| Field | Meaning |
|-------|---------|
| `label` | The name in the head of the screen, in the prompt and on the blip. Without it the text `title` of the language file ("Vehicle dealer"). |
| `coords` | `vec4`: where the screen opens and the salesperson stands. `w` is the way they face. |
| `preview` | `vec4`: where the picked vehicle is shown while the screen is open. Without it, four metres in front of the salesperson. |
| `camera` | Optional, the view on the shown vehicle. `vec3(x, y, z)` is a fixed place in the world the camera looks from. `{ offset = vec3(...), fov = 40.0 }` is seen from the vehicle, like `Config.Preview.offset`. |
| `delivery` | A list of `vec4`: the spots a bought vehicle is handed over on. The first free one is used. Without it every vehicle of this dealer goes into the garage. |
| `garage` | Optional: the garage a vehicle waits in when no spot is free. Default: `Config.Delivery.garage`. |
| `ped` | The salesperson's model, or `false` for nobody. Default: `Config.Ped.default`. |
| `blip` | `true` (the style of `Config.Blip`), `false`, or `{ sprite, color, scale, name }`. |
| `groups` | Optional: only these jobs or gangs buy here. `'police'`, `{ 'police', 'sheriff' }` (any grade) or `{ police = 2, ambulance = 0 }` (name = minimum grade). |
| `payment` | Optional: the accounts this dealer takes. Default: `Config.Payment`. |
| `vehicles` | What this dealer sells out of the vehicle list. Leave it out to sell everything. |

The filter `vehicles` takes these fields. A vehicle must pass every one that is set:

| Field | Meaning |
|-------|---------|
| `categories` | Only these categories: `{ 'compacts', 'sedans' }`. |
| `except` | Every category but these: `{ 'boats', 'helicopters', 'planes' }`. |
| `models` | Only these models, whatever their category: `{ 'sultan', 'adder' }`. |
| `shop` | QBCore: only the vehicles whose `shop` in `shared/vehicles.lua` names this, for example `'pdm'` or `'luxury'`. |
| `minPrice`, `maxPrice` | Nothing cheaper, nothing more expensive. |

A second dealer, here for boats and only for one job:

```lua
marina = {
    label = 'Boat dealer',
    coords = vec4(-738.25, -1334.38, 1.6, 48.0),
    preview = vec4(-727.05, -1326.59, 0.5, 229.5),
    camera = { offset = vec3(4.5, 9.0, 2.2), fov = 45.0 },
    delivery = { vec4(-714.34, -1343.31, 0.5, 138.0) },
    ped = 's_m_y_dockwork_01',
    blip = { sprite = 410, color = 46, scale = 0.75 },
    groups = { 'fisher' },
    vehicles = { categories = { 'boats' } },
},
```

> [!TIP]
> Stand where the vehicle should be shown, facing the way its front should point, and take the position with your framework's coordinates command. That is the `preview` point.

## The dealer screen

```lua
Config.Look = {
    accent = '#D8AD5A',
    currency = '$',
    numberLocale = 'en-US',
    side = 'left',
    scale = 1.0,
    animate = true,
    brand = true,
    sort = 'price',
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the stripe in the head, the prices, the picked vehicle and the button. |
| `currency` | Shown before every price. |
| `numberLocale` | Number format: `'en-US'` shows `1,250`, `'de-DE'` shows `1.250`. |
| `side` | The side of the screen the panel stands on: `'left'` or `'right'`. The dark veil behind it is mirrored with it. |
| `scale` | Size of the panel. `1.0` is 282 pixels wide on a 1080p screen. The panel grows with the resolution on its own. |
| `animate` | The panel glides in when the screen opens, and the marker glides to the picked vehicle. `false` shows everything at once. |
| `brand` | The list shows the brand before the name ("Karin Sultan"). |
| `sort` | Order of the list: `'price'` (cheapest first), `'priceDesc'` (most expensive first) or `'name'`. |

### Colours

```lua
Config.Colors = {
    { hex = '#FFFFFF', index = 111 },  -- white
    { hex = '#000000', index = 0 },    -- black
    { hex = '#FFC701', index = 88 },   -- yellow
    -- ...
}
```

`hex` is the dot on the screen, `index` the game's colour number the vehicle is painted with (see the [colour list](https://wiki.rage.mp/wiki/Vehicle_Colors)). The first colour is chosen when the screen opens. Up to 9 dots fit into the row.

## The preview

```lua
Config.Preview = {
    offset = vec3(2.9, 5.4, 0.9),
    fov = 42.0,
    ease = 600,
    rotate = true,
    fade = 250,
    plate = 'DEALER',
    hideRadar = true,
}
```

| Option | Meaning |
|--------|---------|
| `offset` | Where the camera is, seen from the preview point: metres to the right, to the front and up. Large models move the camera further away on their own. |
| `fov` | Field of view of the camera. |
| `ease` | Milliseconds the view takes to move from the player to the vehicle. |
| `rotate` | The vehicle turns when the mouse is dragged over the free part of the screen. |
| `fade` | Milliseconds a vehicle takes to appear when it is picked. `0` shows it at once. |
| `plate` | The plate of the shown vehicle. |
| `hideRadar` | The minimap is hidden while the screen is open. |

The shown vehicle exists only in the game of the player who looks at it. It cannot be entered, pushed or damaged.

## Payment and plates

`Config.Payment` lists the accounts a vehicle is paid from. The first one with enough money pays, the player does not choose:

```lua
Config.Payment = { 'bank', 'cash' }   -- { 'cash' } = only in cash
```

`Config.Plate` is the pattern of a new plate: `A` is a letter, `1` a digit, everything else stays as it is. Up to 8 characters. Every plate is checked against the vehicles that exist.

```lua
Config.Plate = 'AAA 111'    -- 'DI 1111', '11AAA111'
```

## Delivery

```lua
Config.Delivery = {
    mode = 'spawn',
    garage = 'auto',
    clearance = 2.5,
    fuel = 100,
    secondary = true,
    locked = false,
    warp = true,
    engineOn = false,
}
```

| Option | Meaning |
|--------|---------|
| `mode` | `'spawn'`: the vehicle stands on the first free `delivery` spot of the dealer. When no spot is free, or the dealer has none, it waits in the garage. `'garage'`: every vehicle goes straight into the garage. |
| `garage` | The garage a vehicle waits in. `'auto'`: with [Garage](../garage/README.md) the public garage closest to the dealer that takes this kind of vehicle, otherwise `'pillboxgarage'` on Qbox and QBCore and no fixed garage on ESX. Or the id of a garage of your garage script. |
| `clearance` | Metres around a delivery spot that must be free of vehicles. |
| `fuel` | Percent in the tank of a new vehicle. |
| `secondary` | The chosen colour also paints the second colour of the vehicle. |
| `locked` | The doors are locked when the vehicle is handed over. |
| `warp` | The buyer sits in the driver's seat right away, and the screen closes. With `false` the vehicle waits on its spot. |
| `engineOn` | The engine runs when the vehicle is handed over. |

### Where a vehicle is registered

`Config.Storage` says where a bought vehicle is written:

| Value | Where |
|-------|-------|
| `'auto'` | Where your server keeps its vehicles: your framework's table, or the own table of Garage (without a framework, or when Garage runs with its `Config.Storage = 'own'`). |
| `'qbox'` | `player_vehicles`, through qbx_vehicles. |
| `'qbcore'` | `player_vehicles`. |
| `'esx'` | `owned_vehicles`. |
| `'di_garage'` | The own table of Garage. |
| `'custom'` | `Open.StoreVehicle` in `server/open.lua`: your own table or export, see [Your own vehicle table](./customization.md#your-own-vehicle-table). |

Without a framework and without Garage there is no place to write a vehicle to: the console names it, and purchases go through `Open.StoreVehicle`.

## At the dealer

```lua
Config.Interaction = {
    method = 'key',
    key = 38,
    keyLabel = 'E',
    range = 2.5,
    targetRadius = 1.0,
    icon = 'fa-solid fa-car',
}
```

| Option | Meaning |
|--------|---------|
| `method` | `'key'`: press a key at the dealer. `'target'`: ox_target or qb-target. When neither runs, the key is used. |
| `key`, `keyLabel` | The [control id](https://docs.fivem.net/docs/game-references/controls/) and what the prompt shows. `38` is `E`. |
| `range` | Metres from the dealer's point where the screen opens. Walking further away closes it. |
| `targetRadius`, `icon` | Target mode: the size of the zone you aim at, and the icon of the option. |

The screen does not open in a vehicle, and it closes when the player dies.

```lua
Config.Ped = {
    default = 's_m_m_autoshop_01',
    scenario = 'WORLD_HUMAN_CLIPBOARD',
    spawnDistance = 60.0,
}

Config.Blip = {
    enabled = true,
    sprite = 326,
    color = 46,
    scale = 0.75,
    shortRange = true,
}
```

`Config.Ped` is the salesperson: the model, what they do and from how many metres they exist. `Config.Blip` is the blip of every dealer with `blip = true`.

## Server checks

```lua
Config.Security = {
    rangeTolerance = 2.0,
    burst = 4,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `rangeTolerance` | Metres the server allows over `Config.Interaction.range`, because the synced position lags. |
| `burst`, `perSecond` | How many requests a player may send at once, and how many are refilled per second. |
| `invalidLimit`, `invalidWindow` | Malformed requests within this many seconds. Past the limit the player's requests are ignored for that long, and the console names them. |

Only change these if you know why.

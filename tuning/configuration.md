---
order: 2
---

# Configuration

The settings of Tuning are in `config.lua`, the shops in `shops.lua` and the parts in `parts.lua` (see [Parts and prices](./parts.md)).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every purchase and every malformed request to the server console. |
| `Config.Storage` | `'auto'` | Where the tuning of a vehicle is written, see [Where the tuning is stored](#where-the-tuning-is-stored). |
| `Config.Payment` | `{ 'bank', 'cash' }` | The accounts a cart is paid from, tried in this order. The first one with enough money pays. |
| `Config.RemovePrice` | `0` | What taking a part off costs (the "None" of a row and the X on the fifth tab). |
| `Config.CloseAfterBuy` | `false` | Without the work by hand: the screen closes after a purchase. `false` keeps it open and shows the vehicle with its new parts. |

## The screen

`Config.Look`:

| Option | Default | Meaning |
|--------|---------|---------|
| `accent` | `'#5022D3'` | The open tab, the picked row and the buttons. |
| `highlight` | `'#8ED336'` | The price of a part and the part the vehicle already has. |
| `currency` | `'$'` | Shown before every price. |
| `thousands` | `' '` | Between the thousands: `' '` gives 3 565, `','` gives 3,565, `'.'` gives 3.565. |
| `scale` | `1.0` | `1.0` is the size of the design on a 1080p screen. It grows with the resolution. |
| `animate` | `true` | The cart and the part box glide in. `false` turns the motion off. |
| `veil` | `true` | The dark sides over the game. `false` shows only the panels. |
| `cartRows` | `8` | Parts the cart shows before it scrolls. |
| `modNames` | `false` | `true` shows the game's own names of the styles where a model has them ("Carbon Spoiler"). `false` writes "Style 1", "Style 2" on every vehicle. |

## The shops

`shops.lua` holds the shops. The script ships with the four Los Santos Customs and Beeker's Garage in Paleto Bay:

```lua
Shops = {
    burton = {
        label = 'Los Santos Customs',
        coords = vec3(-337.39, -136.92, 38.57),
        radius = 6.0,
        logo = 'customs.png',
    },
}
```

| Field | Meaning |
|-------|---------|
| `coords` | The middle of the bay. |
| `radius` | Metres around it where the screen opens. Default `6.0`. |
| `label` | The name on the map. Without one the text "Tuning". |
| `title` | The big line of the screen. Default: the text `title` of the language file. |
| `subtitle` | The small line under it. Default: the text `subtitle`. |
| `logo` | The picture next to the title: a file of `html/logos/`, a full address (`https://...` or `nui://resource/file.png`), or `false` for none. |
| `groups` | Who may tune here: leave it out for everybody, `'mechanic'`, `{ 'mechanic', 'bennys' }` (any grade) or `{ mechanic = 2 }` (job or gang with its lowest grade). |
| `payment` | The accounts this shop takes, in this order. Default: `Config.Payment`. |
| `blip` | `false` for no blip, or `{ sprite, color, scale, name }` to change `Config.Blip`. |

Add a shop by copying a block and giving it its own id (letters, digits and `_`). A shop with a mistake is left out, and the server console says why.

A workshop only its mechanics use, paid in cash:

```lua
bennys = {
    label = "Benny's Original Motor Works",
    coords = vec3(-211.55, -1324.55, 30.89),
    radius = 6.0,
    logo = false,
    groups = { mechanic = 0 },
    payment = { 'cash' },
},
```

> [!NOTE]
> `html/logos/customs.png` is the logo of the four Los Santos Customs. Put your own picture into `html/logos/` and name it in `logo`, or set `logo = false`.

### Blips and the prompt

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Blip.enabled` | `true` | Shows a blip per shop. |
| `Config.Blip.sprite`, `color`, `scale` | `72`, `27`, `0.75` | The look of the blip. |
| `Config.Blip.shortRange` | `true` | The blip only shows when the shop is near on the map. |
| `Config.Interaction.key` | `38` | Control id of the key, `38` is E. |
| `Config.Interaction.keyLabel` | `'E'` | The key name shown in the prompt. |
| `Config.Interaction.maxSpeed` | `2.0` | km/h. The vehicle has to stand for the prompt to show. |

## The vehicles

`Config.Vehicles`:

| Option | Default | Meaning |
|--------|---------|---------|
| `allowed` | `'any'` | `'any'` takes every vehicle, `'registered'` only vehicles of your vehicle table, `'own'` only vehicles that belong to the driver. |
| `blockedClasses` | `{ 13, 14, 15, 16, 21 }` | Vehicle classes no shop takes: cycles, boats, helicopters, planes and trains. |
| `blockedModels` | `{}` | Spawn names no shop takes, for example `{ 'police', 'ambulance' }`. |

## Where the tuning is stored

`Config.Storage` says where a paid part is written, so it is still on the vehicle after it was parked:

| Value | Where |
|-------|-------|
| `'auto'` | The own table of Garage when di_garage uses it, else the table of your framework, else nothing. |
| `'qbox'` | `player_vehicles`, the column `mods`. |
| `'esx'` | `owned_vehicles`, the column `vehicle`. |
| `'di_garage'` | The own table of [Garage](../garage/README.md) (di_garage without a framework, or with its `Config.Storage = 'own'`). |
| `'custom'` | Your own table, through `Open.FindVehicle` and `Open.SaveVehicle` in `server/open.lua`. |
| `'none'` | Nothing is written. The parts are on the vehicle until it is removed. |

A vehicle that is in no table (a rental, a job vehicle) is tuned all the same when `allowed` lets it in. Its parts are on it until it is removed. The same goes for a vehicle that wears the plate of another model: the stored vehicle with that plate is not changed.

Only what was bought is changed in the stored state of a vehicle. Everything else in it (fuel, damage, extras) stays as your garage script wrote it.

Without the work by hand, the parts are written to the Qbox or ESX table right after the payment. When that write fails, the purchase is booked back through `Open.Refund`, and the player reads that the tuning could not be saved. The server console names it, and money that cannot be given back as well.

## The view

`Config.Camera`:

| Option | Default | Meaning |
|--------|---------|---------|
| `fov` | `45.0` | The field of view. |
| `ease` | `700` | Milliseconds the view takes to move from the driver to the vehicle and back. |
| `rotate` | `true` | Dragging over the free part of the screen turns the view. |
| `zoom` | `true` | The mouse wheel moves the view closer and away. |
| `follow` | `true` | Picking a row turns the view to that part. |
| `hideRadar` | `true` | The minimap is hidden while the screen is open. |
| `horn` | `true` | A picked horn sounds once. |

## Server checks

`Config.Security` holds the limits of the server's checks: the tolerance on a shop's radius, the request budget per player, how many malformed requests are taken before a player is ignored for a while, and the share of a step's time that has to pass before the server counts it. Change them only if you know why.

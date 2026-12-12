---
order: 2
---

# Configuration

All Item Shop settings are in `config.lua`. For where the shops come from, see [Your shops](./your-shops.md).

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and in the shop window. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every purchase to the server console. |
| `Config.Source` | `'auto'` | Where the shops come from: `'auto'`, `'ox_inventory'`, `'esx_shops'`, `'qb-shops'` or `'config'`. |

## The shop window

```lua
Config.Look = {
    accent = '#09A4FC',
    highlight = '#8ED336',
    currency = '$',
    numberLocale = 'en-US',
    scale = 1.0,
    animate = true,
    categories = false,
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the **Pay** button and the pressed plus and minus. |
| `highlight` | Colour of the prices and the total. |
| `currency` | Shown with every price in money. |
| `numberLocale` | Number format: `'en-US'` shows `1,250`, `'de-DE'` shows `1.250`. |
| `scale` | Size of the window. `1.0` is the size it was designed in for 1080p. It grows with the resolution by itself. |
| `animate` | `false`: the window appears and changes at once, without motion. |
| `categories` | `true` shows a button per category next to **Products**, for shops whose source has categories. `false` shows all products in one list. |

The window stays in the middle of the screen: the products alone, or the products together with the basket once the first item lies in it.

## Payment and basket

```lua
Config.Payment = { cash = true, bank = true }
Config.MaxQuantity = 100
Config.MaxLines = 20
Config.CloseAfterBuy = true
```

| Option | Meaning |
|--------|---------|
| `Config.Payment` | How items priced in money are paid. `false` hides a method. With both, the player picks one to the left of the **Pay** button and cash is preselected. With one, the button stands alone. Items priced in black money or an item are paid with that. |
| `Config.MaxQuantity` | The most of one item in one purchase. |
| `Config.MaxLines` | The most different items in one purchase. |
| `Config.CloseAfterBuy` | The window closes after paying. The notification still shows what was paid. |

## Pictures

```lua
Config.ImagePath = 'auto'
```

`'auto'` shows the inventory's own picture of every item, as di_core finds it: ox_inventory's (its `inventory:imagepath`, or an item's own `client.image`), qs-inventory's (`nui://qs-inventory/html/images/<item>.png`), with qb-inventory the file named in the item's `image` field in qb-core's shared items (in `nui://qb-inventory/html/images/`), or di_inventory's. An item the inventory has no picture for (the ESX inventory has none) comes from `images/` of di_shops. Set your own path with `%s` for the item name, for example `'nui://my_images/items/%s.webp'`. An item without a picture shows a basket icon.

## Buy-back

```lua
Config.BuyBack = {
    Ammunation = 0.5,
}
```

A shop in this list buys its own goods back, here for half of its price, paid in cash. The list is empty by default; the entry above is an example. The key is the shop's name in its source: the key in `shops.lua` for ox_inventory and `config`, the zone for esx_shops (`TwentyFourSeven`), the first key of the locations that make one shop for qb-shops (`247supermarket`, see [Your shops](./your-shops.md#qb-shops)). The window then shows a **Buy-back** list with what the player carries. **Sell** sells all of one item. Selling leaves the basket as it is.

## Interaction

```lua
Config.Interaction = {
    method = 'auto',
    key = 38,
    keyLabel = 'E',
    range = 2.0,
    targetIcon = 'fa-solid fa-basket-shopping',
}
```

| Option | Meaning |
|--------|---------|
| `method` | `'auto'` uses ox_target or qb-target where the shop has target zones, a shopkeeper or vending machines, and the key everywhere else. `'key'` or `'target'` forces one. |
| `key`, `keyLabel` | Control id of the key (`38` is `E`) and its name in the prompt. |
| `range` | How close the player must stand to a key point or a vending machine. Also the reach of the target on a vending machine. |
| `targetIcon` | Icon of the target option. |

```lua
Config.Marker = {
    enabled = true,
    type = 27, color = { 9, 164, 252, 140 }, size = 0.8, drawDistance = 12.0,
}
```

The ground marker at every key point. esx_shops zones with `ShowMarker = false` have none.

## The own shop list

`shops.lua` holds the shops for `Config.Source = 'config'`. It uses ox_inventory's format, so you can paste in a shop from ox_inventory:

```lua
Shops = {
    General = {
        name = '24/7 Supermarket',
        blip = { id = 59, colour = 69, scale = 0.8 },
        inventory = {
            { name = 'water', price = 10 },
            { name = 'lockpick', price = 150, currency = 'black_money' },
            { name = 'WEAPON_PISTOL', price = 1000, license = 'weapon' },
        },
        locations = {
            vec3(25.7, -1347.3, 29.49),
        },
    },
}
```

| Field | Meaning |
|-------|---------|
| `name` | The title of the window and the blip. |
| `blip` | `id` (sprite), `colour`, `scale`; leave it out for no blip. |
| `inventory` | The items: `name`, `price`, and optional `currency` (`'black_money'`, which is di_core's black money and on QBCore the marked bills, or an item), `license`, `grade` (minimum job grade), `metadata`, `count` (stock), `category`. Where the frameworks name an item differently, `name` takes one name per framework and a `default` for the rest: `{ qbcore = 'water_bottle', default = 'water' }` (keys `qbox`, `qbcore`, `esx`, `standalone`). |
| `locations` | Where the shop opens with the key. |
| `targets` | Optional target zones, as in ox_inventory: `loc`, `length`, `width`, `heading`, `minZ`, `maxZ`, `distance`, and `ped` and `scenario` for a shopkeeper. |
| `model` | Optional vending machines: every prop of these models is the shop, for example ``{ `prop_vend_soda_01`, `prop_vend_water_01` }``. See [Vending machines](./your-shops.md#vending-machines). |
| `groups` | Only these jobs or gangs: a name (`'police'`), a list of names (`{ 'police', 'sheriff' }`, any grade) or names with a minimum grade (`{ police = 0, ambulance = 2 }`). Gangs exist on Qbox and QBCore only. |

## Security

```lua
Config.Security = {
    rangeTolerance = 3.0,
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

The client only names the shop, the items by their place in it, how many and how to pay. The server does the rest:

- It prices the basket from the shop's own list, never from the window.
- It checks again that the player stands at that shop's counter (`range` plus `rangeTolerance`), belongs to its job group and has the grade and license an item needs.
- It checks the stock, the money and the space in the pockets before anything moves. Right before it takes the money, it sets the stock aside, so two players cannot both buy the last one.
- It hands the items over one line at a time and counts what arrived. Items that arrived are never taken back. What did not fit (the pockets filled up halfway, or the inventory took only part of a line) is refunded with the same payment method and goes back into stock. The player gets a message with what did not fit and what came back. When nothing fit, the window stays open with the basket.
- A refund that fails is always printed in red in the server console, with the player's name, server id, identifier and the amount, so you can give it back by hand. The player is told to contact your staff.
- At a vending machine, the machine's position comes from the player's game (see [Vending machines](./your-shops.md#vending-machines)). The server checks the model and holds the player to that position.
- A window nobody uses for 5 minutes is forgotten. Every purchase or sale counts as use. After that, the next click closes the window with a message to open it again.
- At most `Config.MaxLines` items and `Config.MaxQuantity` of each in one purchase.
- One request at a time. `burst` requests at once, refilled by `perSecond` per second. Malformed requests past `invalidLimit` within `invalidWindow` seconds are ignored for that long.

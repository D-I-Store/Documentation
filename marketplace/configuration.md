---
order: 2
---

# Configuration

Every setting is in `config.lua`: the places, who may use them, the money, the fees, the price limits and the blacklist. Restart `di_marketplace` after a change.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the screen. `'auto'` uses di_core's `Config.Locale`. Or name a file of `locales/`: `'en'`, `'de'`. |
| `Config.Debug` | `false` | Prints what the script does to the server console, and the default lines of `Open.Log`. Leave it off on a live server. |
| `Config.ImagePath` | `'auto'` | Where the screen finds item pictures, see [Pictures](#pictures). |

## The look

```lua
Config.Look = {
    currency = '$',
}
```

| Option | Meaning |
|--------|---------|
| `currency` | The symbol in front of every price, on the screen and in the messages: `'$'`, `'€'`, ... `''` shows none. |

## Interaction

```lua
Config.Interaction = 'auto'
Config.Key = { control = 38, label = 'E' }
Config.TargetIcon = 'fa-solid fa-store'
```

| Option | Meaning |
|--------|---------|
| `Config.Interaction` | `'auto'`: as [`Config.Interaction` of di_core](../di_core/configuration.md#interaction) says. By default the key prompt while di_interact is installed, else di_core's target (ox_target) when one runs. `'target'`: the target only (the key prompt when no target runs). `'key'`: always the key prompt. |
| `Config.Key` | The key prompt: the control id (`38` is `E`) and the letter shown in the prompt. |
| `Config.TargetIcon` | The icon of the target option (Font Awesome). |

The prompt reads `[E] Open the Marketplace`. It hides while the player sits in a vehicle. With a target, the option sits on the trader; a place without a trader gets a small zone instead.

## Distances

```lua
Config.Distance = {
    interact = 2.0,
    use = 5.0,
    spawn = 60.0,
}
```

| Option | Meaning |
|--------|---------|
| `interact` | Metres from the place where the key prompt and the target appear. |
| `use` | Metres from the place where the screen stays open. The server checks it on every request. A player who walks further away has the screen closed. |
| `spawn` | Metres from the place where its trader (ped or prop) is placed in the player's game. |

## The command

```lua
Config.Command = {
    enabled = false,
    name = 'marketplace',
}
```

With `enabled = true`, `/marketplace` opens the marketplace wherever the player stands. `Config.Access` still decides who may use it. Off by default: the marketplace opens at its places.

## Access

```lua
Config.Access = {
    jobs = nil,
    gangs = nil,
    ace = nil,
}
```

Who may use the marketplace at all, at every place and with the command. `nil` everywhere: everyone.

| Option | Meaning |
|--------|---------|
| `jobs` | A job filter of di_core: `'police'`, `{ 'police', 'ambulance' }` or `{ police = 2 }` (name = lowest grade). |
| `gangs` | A gang filter in the same forms (Qbox). With `jobs` and `gangs`, either one will do. |
| `ace` | An ace permission, for example `'marketplace.use'`. With `jobs` or `gangs`, the ace is needed too. |

A filter with a mistake never opens the marketplace for everyone: nobody passes it until it is fixed, and the console says so.

## Places

```lua
Config.Locations = {
    {
        id = 'legion',
        label = 'Marketplace',
        coords = vec4(195.17, -933.77, 30.69, 144.5),
        ped = { model = 'a_m_y_business_03' },
        prop = false,
        blip = { sprite = 605, color = 2, scale = 0.7 },
    },
}
```

| Field | Meaning |
|-------|---------|
| `id` | A name of its own: letters, digits, `_` and `-`. Not `command`. |
| `label` | The name in the prompt and on the blip. |
| `coords` | `vec4(x, y, z, heading)` of the place. A ped stands there facing `heading`. |
| `ped` | `{ model = '...' }`: a person who stands there, frozen and unharmed, only while a player is near. `false`: none. |
| `prop` | `{ model = '...' }`: an object instead of a person. `false`: none. A place has a ped or a prop, not both. |
| `blip` | `{ sprite, color, scale, label }`: a map marker. Without `label`, the place's `label`. `false`: none. |
| `jobs`, `gangs`, `ace` | Optional: the same filters as `Config.Access`, for this place only. A player who does not pass them does not see the place at all. |

Every place shares the same market: a listing made at one place is on sale at all of them.

> [!IMPORTANT]
> Stand at the place in the game and take the coordinates of your character for `coords`. The example's place is a starting point: check that the trader stands well on your map.

## Money

```lua
Config.Money = {
    account = 'bank',
    payout = 'bank',
}
```

| Option | Meaning |
|--------|---------|
| `account` | What a buyer pays with, and what the listing fee is taken from. A name of di_core's `Config.Accounts`: `'cash'`, `'bank'`, `'black'`. |
| `payout` | Where the seller's money goes. |

## Fees

```lua
Config.Fee = {
    percent = 5,
    listing = 0,
}
```

| Option | Meaning |
|--------|---------|
| `percent` | The part of every sale the marketplace keeps, taken from the seller's money. Decimals work (`2.5`). The fee is rounded down to a whole number: a sale of 19 at 5 % pays the seller 19. `0`: none. |
| `listing` | A fixed amount the seller pays when a listing is created. It is not paid back when the listing is cancelled. `0`: none. |

The buyer always pays the price on the listing. The seller gets that price minus the fee.

## Prices

```lua
Config.Prices = {
    min = 1,
    max = 1000000,
    items = {},
}
```

The price per unit a seller may ask: whole numbers from `min` to `max` (at most 1,000,000,000). Under `items`, an item can have limits of its own:

```lua
items = {
    water = { min = 5, max = 50 },
},
```

The example is in `config.lua` as a comment. Copy it between the braces of `items` and remove the `-- `.

## Listings

```lua
Config.Listings = {
    max = 20,
    maxQuantity = 1000,
}
```

| Option | Meaning |
|--------|---------|
| `max` | Listings a player may have at once (1 to 1000). |
| `maxQuantity` | Units one listing may hold, and one purchase may take (1 to 10000). |

## The market data

```lua
Config.Market = {
    historyDays = 7,
    keepDays = 90,
    historyRows = 50,
    maxOffers = 100,
}
```

| Option | Meaning |
|--------|---------|
| `historyDays` | How many days the charts cover: **Item value in the market** and **Your trade** (1 to 90). |
| `keepDays` | Sales older than this are deleted at every start. The History tab and the charts read them. `false`: kept for ever. Never less than `historyDays`. |
| `historyRows` | How many sales and purchases the History tab lists. |
| `maxOffers` | How many offers of one item the Marketplace tab lists, the cheapest first. |

A day is a day on the server's clock.

## Blacklist

```lua
Config.Blacklist = {}
```

Items that can never be listed: `{ [name] = true }`. They do not show in the Inventory panel of the screen. Empty by default: every item can be listed. The example below the table in `config.lua`:

```lua
Config.Blacklist = {
    id_card = true,
}
```

For a rule that depends on more than the name (stolen items, a metadata field), use `Open.CanList`, see [Customization](./customization.md#server-hooks).

## Categories

```lua
Config.Categories = {
    { id = 'weapons', prefixes = { 'weapon_' } },
    { id = 'ammo', prefixes = { 'ammo' } },
    { id = 'items' },
}
```

The types of the **All items** list and of the **Type** column, in this order. An item gets the first category it matches.

| Field | Meaning |
|-------|---------|
| `id` | A name of its own. The name on the screen is the text `category_<id>` of the locale files. |
| `label` | Optional: a name on the screen that replaces the text of the locale files, in every language. |
| `items` | A list of item names. |
| `prefixes` | A list of name beginnings, for example `'weapon_'` for every weapon. |

A category without `items` and `prefixes` takes every item no category before it took. An item that matches none gets the last category.

## Pictures

`Config.ImagePath = 'auto'` shows your inventory's own pictures, as di_core finds them: di_inventory's, ox_inventory's or qs-inventory's. The ESX default inventory has no pictures: then the screen uses the `images/` folder of di_marketplace. Put your pictures there as `<item>.png`. Set your own path with `%s` for the item name, for example `'nui://my_inventory/html/images/%s.png'`: it is used for every item. An item without a picture shows a box icon.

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
| `invalidLimit` | Malformed requests (no unmodified game sends them) before the player is ignored. |
| `invalidWindow` | Seconds the malformed requests are counted, and the player is ignored for. |

The defaults suit every normal player.

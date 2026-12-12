---
order: 2
---

# Configuration

All ID Card settings are in `config.lua`.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the card. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints what the script does to the F8 and the server console. |

## The look of the card

```lua
Config.Look = {
    accent = '#5597D0',
    seal = 'default',
    position = 'center',
    margin = 48,
    scale = 1.0,
    signature = true,
    barcode = true,
}
```

| Option | Meaning |
|--------|---------|
| `accent` | Colour of the card's head and of the licenses the player holds. |
| `seal` | The emblem in the top right corner, shown at 83 x 83 pixels: `'default'` (the star seal), `false` (none) or your own picture, for example `'images/my_seal.png'`. See [Your own seal](./customization.md#your-own-seal). |
| `position` | Where the card appears: `'center'`, `'top'`, `'bottom'`, `'left'`, `'right'`, `'top-left'`, `'top-right'`, `'bottom-left'` or `'bottom-right'`. |
| `margin` | Pixels between the card and the edge of the screen. Not used with `'center'`. |
| `scale` | Size of the card. `1.0` is 420 x 264 pixels. Values from `0.5` to `3.0`. |
| `signature` | The handwritten name at the bottom. `false` hides it. |
| `barcode` | The barcode next to the signature. `false` hides it. |

The two lines in the card's head ("Government of Los Santos" and "Identity card") are texts. Change them in `locales/`, see [Languages](./customization.md#languages).

## The lines of the card

```lua
Config.Card = {
    fields = {
        nationality = true,
        birthdate = true,
        gender = true,
        job = true,
        licenses = true,
    },
    extra = 'auto',
    nationality = false,
    dateFormat = 'auto',
    hiddenJobs = {},
}
```

| Option | Meaning |
|--------|---------|
| `fields` | `false` hides a line. First and last name are always printed. |
| `extra` | The line in the top right. `'auto'` shows the citizen ID on Qbox and QBCore, the height on ESX and nothing on standalone. `'id'` (the ID number), `'height'` (ESX) or `'phone'` (Qbox and QBCore) force one of them. `false` hides the line. |
| `nationality` | Text printed as origin when the character has none, for example `'San Andreas'`. `false` prints `-`. Qbox and QBCore keep the origin in the character. On ESX and standalone the card takes the origin the Character Creator (`di_charcreator`) stored, when that script runs. |
| `dateFormat` | How the date of birth is written. `'auto'` prints it as the framework stores it. A pattern from `DD`, `MM` and `YYYY`, for example `'DD.MM.YYYY'`, rewrites dates stored as `YYYY-MM-DD` (Qbox and QBCore). |
| `hiddenJobs` | Jobs that are not printed. The line shows `-` for them, for example `{ 'unemployed' }`. |

With `extra = 'id'` on ESX or standalone, the card prints an 8-digit number made from the player's identifier. The same character always gets the same number, and the identifier cannot be read back from it.

> [!TIP]
> For a line of your own, such as a visa level or a rank, use the `Open.BuildCard` hook. See [Customization](./customization.md#server-hooks).

## Licenses

```lua
Config.Licenses = {
    { icon = 'motorcycle', names = { 'drive_bike', 'motorcycle', 'bike' } },
    { icon = 'car',        names = { 'drive', 'driver', 'car' } },
    { icon = 'taxi',       names = { 'taxi' } },
    { icon = 'truck',      names = { 'drive_truck', 'truck', 'cdl' } },
    { icon = 'boat',       names = { 'boat', 'drive_boat' } },
    { icon = 'weapon',     names = { 'weapon' } },
    { icon = 'helicopter', names = { 'helicopter', 'heli', 'aircraft' } },
    { icon = 'plane',      names = { 'plane', 'pilot', 'aircraft' } },
}
```

Every line is one square on the card, in this order, at most eight. A square lights up in the accent colour when the player holds one of `names`.

| Field | Meaning |
|-------|---------|
| `icon` | The picture in the square: `'motorcycle'`, `'car'`, `'taxi'`, `'truck'`, `'boat'`, `'weapon'`, `'helicopter'` or `'plane'`. |
| `names` | The license names of your server that light the square up. |

Where the names come from:

- **Qbox and QBCore:** the `licences` metadata of the player, for example `driver` and `weapon`. QBCore's `business` license has no square.
- **ESX:** esx_license, for example `drive`, `drive_bike`, `drive_truck` and `weapon`. Without esx_license, the script reads the `user_licenses` table through oxmysql.
- **Standalone:** no licenses. Return your own in the `Open.GetLicenses` hook.

Remove a line to drop its square. `Config.Card.fields.licenses = false` hides all of them.

## The photo

```lua
Config.Photo = {
    mode = 'headshot',
    hires = true,
    timeout = 2000,
}
```

| Option | Meaning |
|--------|---------|
| `mode` | `'headshot'` shows the game's portrait of the character. `'none'` shows a grey silhouette. |
| `hires` | `true` asks the game for its sharp portrait first (128 x 128 px, the most the game gives) and takes the small one when that is not ready in time. `false` always takes the small one. |
| `timeout` | Milliseconds to wait for the portrait. The silhouette stays when it takes longer. |

The portrait is made on the screen of the player who looks at the card, from the character standing next to them. For photos from a mugshot script, see the `OpenClient.GetPhoto` hook in [Customization](./customization.md#client-hooks).

## Commands and keys

```lua
Config.Commands = {
    show = 'showid',
    view = 'idcard',
}

Config.Keys = {
    show = '',
    view = '',
}
```

| Option | Meaning |
|--------|---------|
| `Config.Commands.show` | Chat command that shows the card to the people next to the player. `false` turns the command and its key off. |
| `Config.Commands.view` | Chat command that shows the card only to the player. `false` turns the command and its key off. |
| `Config.Keys` | Default key per command, for example `'F6'`. `''` sets none. A key needs its command. Every player can set their own under **Settings > Key Bindings > FiveM**. |

> [!NOTE]
> FiveM remembers a key binding per player. A changed default only reaches players who have not used the command's key binding before.

## Who sees the card

```lua
Config.Show = {
    range = 3.0,
    who = 'nearby',
    maxViewers = 6,
    self = true,
    duration = 8000,
    closeKey = 194,
    cooldown = 3000,
    perViewer = 12000,
    notify = true,
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres. Players this close see the card. The server measures the distance. |
| `who` | `'nearby'` shows the card to everyone within range. `'nearest'` shows it only to the closest player. |
| `maxViewers` | With `'nearby'`: the closest players up to this number. |
| `self` | The player sees their own card while showing it. |
| `duration` | Milliseconds the card stays on the screen. |
| `closeKey` | Control id of the key that puts the card away earlier. `194` is Backspace. `false` sets none. See the [control list](https://docs.fivem.net/docs/game-references/controls/). |
| `cooldown` | Milliseconds between two cards of the same player. |
| `perViewer` | Milliseconds before the same person sees the same player's card again. Nobody can hold their card in someone's face without a break. Keep it above `duration`. `0` turns it off. |
| `notify` | Tells the player how many people see the card, or that nobody is close enough. |

Only players in the same routing bucket (the same instance) see the card.

## The animation

```lua
Config.Animation = {
    enabled = true,
    dict = 'mp_common',
    clip = 'givetake1_a',
    duration = 1500,
}
```

The player holds the card out for a moment while showing it. The animation only moves the upper body, so the player can keep walking. It is skipped in vehicles. `enabled = false` plays nothing.

## The card as an item

```lua
Config.Item = {
    name = false,
    action = 'show',
    required = false,
}
```

| Option | Meaning |
|--------|---------|
| `name` | The item's name, for example `'id_card'`. Using the item does what `action` says. `false` uses no item. |
| `action` | `'show'` shows the card to the people next to the player. `'view'` shows it only to the player. |
| `required` | `true` refuses every card while the player does not carry the item. This also applies to the commands, keys and exports. |

The item must exist in your inventory. An entry for ox_inventory's `data/items.lua`:

```lua
['id_card'] = {
    label = 'ID card',
    weight = 10,
    stack = false,
    close = true,
    description = 'Your identity card.',
},
```

On QBCore the item `id_card` exists already, and qb-core's starter items give one to every new character. When it is used, qb-inventory also prints its own card into the chat of the players nearby. To show only this card, give `name` an item of your own, or remove the `id_card` branch of the event `qb-inventory:server:useItem` in `qb-inventory/server/main.lua`.

The card always shows the player who uses it. An item taken from another player shows the new holder's own card.

## Security

```lua
Config.Security = {
    burst = 3,
    perSecond = 0.5,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `burst` | Requests a player may send at once. |
| `perSecond` | Requests refilled per second. |
| `invalidLimit` | Malformed requests within `invalidWindow` before the player's requests are ignored. |
| `invalidWindow` | Seconds. The length of that window and of the block. |

The defaults fit normal play. Change them only if you know why.

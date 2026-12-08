---
order: 2
---

# Configuration

All Lifeinvader settings are in `config.lua`.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints what the script does to the F8 and the server console. |

## The look of the screen

```lua
Config.Look = {
    name = 'Life',
    nameSuffix = 'invader',
    accent = '#F42728',
    highlight = '#8ED336',
    logo = 'default',
    currency = '$',
    numberLocale = 'en-US',
    scale = 1.0,
}
```

| Option | Meaning |
|--------|---------|
| `name` | The bold part of the name in the head of the screen. |
| `nameSuffix` | The light part next to it. Both together name the ads in notifications and on the blip. |
| `accent` | Colour of the logo and of the active switch. |
| `highlight` | Colour of the currency sign and of the word "Offer" in the list. |
| `logo` | The logo in the head, shown at 40 x 40 pixels: `'default'` (the megaphone), `false` (none) or your own picture, for example `'images/my_logo.png'`. See [Your own name and logo](./customization.md#your-own-name-and-logo). |
| `currency` | Shown before every amount. |
| `numberLocale` | Thousands separator, one of two values: `'en-US'` writes 1,000 and `'de-DE'` writes 1.000. |
| `scale` | Size of the screen. `1.0` is 284 pixels wide on a 1080p screen, and the screen grows with the resolution. Values from `0.5` to `3.0`. |

The line under the name ("Place any ad you like!") is a text. Change it in `locales/`, see [Languages](./customization.md#languages).

## Ads, prices and cooldowns

```lua
Config.Ads = {
    minLength = 10,
    maxLength = 150,
    pricePerChar = 5,
    minPrice = 50,
    cooldown = 300,
    globalCooldown = 5,
    lifetime = 60,
    maxActive = 30,
    ownerCanRemove = true,
    closeAfterPost = false,
}
```

| Option | Meaning |
|--------|---------|
| `minLength` | Characters an ad needs at least. |
| `maxLength` | Characters an ad may have at most, up to `500`. |
| `pricePerChar` | Price of one character. |
| `minPrice` | An ad never costs less than this. |
| `cooldown` | Seconds before the same player may place their next ad. All characters of a player share it, and it survives a reconnect. |
| `globalCooldown` | Seconds between two ads of the whole server, so notifications never pile up. `0` turns it off. |
| `lifetime` | Minutes an ad stays in the list, up to `10080` (one week). |
| `maxActive` | Ads in the list at once, up to `500`. A new ad pushes the oldest one out, also when its time has not run out yet. Set it high enough for your `lifetime` and `globalCooldown`. |
| `ownerCanRemove` | Players may take their own ads off the list. They get no money back. |
| `closeAfterPost` | `true` closes the screen after an ad was placed. `false` shows the list. |

The price is the number of characters times `pricePerChar`, rounded down, and at least `minPrice`. An ad of 40 characters costs $200 with the defaults. With `pricePerChar = 0` and `minPrice = 0`, ads are free.

The server counts the characters after it cleaned the text. The screen counts the same way, so the price a player sees is the price they pay. Every player reads an ad, so only plain text stays:

- Line breaks become a space, several spaces become one.
- Invisible characters are removed, and a letter keeps at most two marks stacked on it.
- `<`, `>`, `~`, `^`, `[`, `]`, `\` and the backtick are removed, and `#` at the start of the text. These are the markup of notification scripts, of the game's text and of the chat. Without this, an ad could load a picture from any server on every player's screen.

> [!NOTE]
> The ads live in the server's memory. A restart of the resource or the server clears the list and the cooldowns.

## Payment

```lua
Config.Payment = { 'cash', 'bank' }
```

The accounts an ad is paid from, tried in this order. The first one with enough money pays, and the player does not choose. `{ 'bank' }` allows only the bank account, `{ 'cash' }` only cash.

The account names are di_core's, see [Configuration of di_core](../di_core/configuration.md). To pay another way, for example from a company account, change the `Open.Charge` and `Open.Refund` hooks. See [Customization](./customization.md#server-hooks).

## The contact of an ad

```lua
Config.Contact = {
    mode = 'auto',
}
```

| `mode` | What an ad shows |
|--------|------------------|
| `'auto'` | The character's phone number when there is one, else the character's name. |
| `'phone'` | Only the phone number. Ads of players without one show no contact. |
| `'name'` | The character's name. |
| `false` | No contact. |

The server sets the contact. A player cannot type another number, and the screen shows the contact as a locked field.

The phone number comes from the `Open.GetPhoneNumber` hook in `server/open.lua`. By default it reads the number from the framework's character data. Qbox and QBCore store one for every character (`charinfo.phone`). ESX stores none: the default finds a number only when a phone script in the style of esx_phone sets `phoneNumber` on the player. For every other phone script, change the hook, for example:

```lua
function Open.GetPhoneNumber(src, player)
    return exports['lb-phone']:GetEquippedPhoneNumber(src)
end
```

## The word filter

```lua
Config.Filter = {
    words = {},
    action = 'refuse',
}
```

| Option | Meaning |
|--------|---------|
| `words` | Words no ad may contain, for example `{ 'discord', 'teamspeak' }`. Upper and lower case do not matter for a to z. A word is also found inside a longer one: `'bad'` matches `'badly'`. The filter does not find a word written with look-alike letters or with dots between its letters. |
| `action` | `'refuse'` does not take the ad and tells the player why. `'censor'` replaces the word with stars and takes the ad. |

For your own check of the text, use the `Open.CanPost` hook.

## The announcement

```lua
Config.Broadcast = {
    enabled = true,
    duration = 10000,
    toAuthor = false,
    muteCommand = 'adsmute',
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | Every player with a loaded character is told about a new ad. `false` announces nothing: ads are only in the list. |
| `duration` | Milliseconds the notification stays. |
| `toAuthor` | `true` sends the announcement to the player who placed the ad too. They always get a notification that says what they paid. |
| `muteCommand` | A command with which a player turns the announcements off and on again for themselves. The choice is kept on their computer. `false` adds no command. |

The notification has the name from `Config.Look` and the kind as its title ("Lifeinvader: Offer") and the text with the contact as its message. For a chat message or a phone notification instead, change the `OpenClient.Announce` hook. See [Customization](./customization.md#client-hooks).

## The ad offices

```lua
Config.Offices = {
    { coords = vec4(-1047.9, -233.0, 39.0, 318.0), ped = 'a_f_y_business_02', scenario = 'WORLD_HUMAN_CLIPBOARD' },
}
```

Every line is one office. Add as many as you like.

| Field | Meaning |
|-------|---------|
| `coords` | Where the employee stands: x, y, z and heading, as your coordinates tool shows it for a standing player. |
| `ped` | The employee's model. `false` puts nobody there. |
| `scenario` | What the employee does, see the [scenario list](https://github.com/DioneB/gtav-scenarios). `false` lets them stand still. |
| `blip` | `false` hides this office on the map. |
| `name` | The blip's name. Without it, the name from `Config.Look`. |

The default office is the lobby of the Lifeinvader building in Rockford Hills. The lobby is a map part that [bob74_ipl](https://github.com/Bob74/bob74_ipl) loads. Without it, set `coords` to a place in front of the building.

```lua
Config.Office = {
    range = 3.0,
    targetRadius = 1.0,
    blip = { enabled = true, sprite = 475, color = 1, scale = 0.8, shortRange = true },
    spawnDistance = 60.0,
}
```

| Option | Meaning |
|--------|---------|
| `range` | Metres from the office point within which the screen opens. Walking away closes it. The server measures the same distance for every ad. |
| `targetRadius` | Target mode: metres around the point the player aims at. The reach is still `range`. |
| `blip` | The blip of every office. `enabled = false` shows none. See the [blip list](https://docs.fivem.net/docs/game-references/blips/). |
| `spawnDistance` | Metres. An employee appears when a player comes this close and is removed again further away. |

## Interaction

```lua
Config.Interaction = {
    method = 'key',
    key = 38,
    keyLabel = 'E',
    icon = 'fa-solid fa-bullhorn',
}
```

| Option | Meaning |
|--------|---------|
| `method` | `'key'` shows a prompt at the office and opens the screen with a key. `'target'` uses ox_target or qb-target. When neither runs, the script uses the key. |
| `key` | Control id of the key. `38` is E. See the [control list](https://docs.fivem.net/docs/game-references/controls/). |
| `keyLabel` | The key as the prompt shows it. |
| `icon` | Target mode: the icon of the option. |

The screen does not open in a vehicle, at an office or with the command, and it closes when the player gets into one. It does not open while the player is dead or downed. Only the staff list opens in a vehicle.

## The command of the players

```lua
Config.Command = {
    name = 'ads',
    anywhere = 'list',
    key = '',
}
```

| Option | Meaning |
|--------|---------|
| `name` | The chat command. At an office it does what the key does. `false` registers no command. |
| `anywhere` | What opens away from an office: `'list'` shows only the list of running ads, `'post'` opens the whole screen so ads can be placed from anywhere, `false` opens nothing. The `OpenAds` export follows this setting too. |
| `key` | Default key of the command, for example `'F7'`. `''` sets none. Every player can set their own under **Settings > Key Bindings > FiveM**. |

> [!NOTE]
> FiveM remembers a key binding per player. A changed default only reaches players who have not used the command's key binding before.

## Staff

```lua
Config.Staff = {
    command = 'adsadmin',
    ace = 'command.adsadmin',
}
```

| Option | Meaning |
|--------|---------|
| `command` | The staff command. `false` registers none. |
| `ace` | Players with this ace may use it. di_core's admins may use it as well (`Config.AdminAce` and `Config.AdminGroups` of di_core). |

| Command | What it does |
|---------|--------------|
| `/adsadmin` | In the game: opens the list with the author and server id of every ad and a remove button on each. In the server console: prints the list with the identifiers. |
| `/adsadmin remove <id>` | Takes one ad off the list. The console list shows the ids. |
| `/adsadmin clear` | Takes every ad off the list. |

To give a group the right in your `server.cfg`:

```bash
add_ace group.moderator command.adsadmin allow
```

## Security

```lua
Config.Security = {
    rangeTolerance = 1.5,
    burst = 3,
    perSecond = 0.5,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `rangeTolerance` | Metres the server allows over `Config.Office.range`, because the synced position lags a little. |
| `burst` | Requests a player may send at once. |
| `perSecond` | Requests refilled per second. |
| `invalidLimit` | Malformed requests within `invalidWindow` before the player's requests are ignored. |
| `invalidWindow` | Seconds. The length of that window and of the block. |

The defaults fit normal play. Change them only if you know why.

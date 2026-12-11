---
order: 2
---

# Configuration

All settings of the phone are in `config.lua`: how a player takes it out, how it looks, the numbers, the apps on the home screen, the sounds and the settings of every app. Every option has a comment there too.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the phone. `'auto'` follows di_core's `Config.Locale`, or name a file of `locales/` (`'en'`, `'de'`). |
| `Config.Debug` | `false` | Prints what the script does to the console. Leave it off on a live server. |

## Taking the phone out

```lua
Config.Open = {
    item = 'phone',
    key = 'F1',
    command = 'phone',
    walk = true,
    animation = true,
}
```

| Option | Meaning |
|--------|---------|
| `item` | The item a player needs. `false`: every player has a phone, no item needed. Using the item takes the phone out and puts it away. See [The phone item](./replacing.md#the-phone-item). |
| `key` | The key that takes the phone out and puts it away. Players can change it under **Settings > Key Bindings > FiveM**. `false`: no key. |
| `command` | The command that does the same. `false`: no command. |
| `walk` | Players can walk and drive while the phone is out. The mouse belongs to the phone: no looking around, no shooting. While they type into a field, the keys go to the text. `false`: the player stands still while the phone is out. |
| `animation` | The character holds a phone in the hand while it is out, and at the ear during a call. |

The phone does not come out while the player is dead or downed, and an open phone is put away then. See `Open.IsDead` and `OpenClient.IsDead` in [Customization](./customization.md).

> [!NOTE]
> FiveM remembers a key binding per player. A changed default key only reaches players who have not used the phone's key binding before.

## The look

```lua
Config.Look = {
    frame = true,
    scale = 1.0,
    offset = { x = 1.5, y = 1.5 },
    lockScreen = true,
    clock = 'game',
    currency = '$',
    numberLocale = 'en-US',
}
```

| Option | Meaning |
|--------|---------|
| `frame` | Draws the body of the phone around the screen. `false`: the screen alone with round corners. |
| `scale` | Size of the phone, from `0.5` to `1.5`. `1.0` takes a bit more than half of the height of the screen. |
| `offset` | Where the phone sits: its distance from the bottom right corner of the screen, in percent of the screen's width (`x`) and height (`y`), from `0` to `40`. Raise it when your HUD sits in that corner. |
| `lockScreen` | The phone opens on the lock screen. `false`: straight to the home screen. A call that rings or runs always skips the lock screen. |
| `clock` | `'game'` shows the time of the game world, `'real'` the player's own clock. |
| `currency` | Shown before every amount. |
| `numberLocale` | How numbers are written: `'en-US'` gives `1,250`, `'de-DE'` gives `1.250`. |

## Numbers

```lua
Config.Number = {
    prefix = '555',
    digits = 4,
    format = '###-####',
    fromFramework = false,
}
```

| Option | Meaning |
|--------|---------|
| `prefix` | The digits every number starts with. |
| `digits` | How many random digits follow (1 to 12). With the defaults there are 10,000 numbers. When none is left, the console says so: raise `digits`. |
| `format` | How a number is shown: every `#` takes one digit, the prefix first. A number with another count of digits is shown as its digits. |
| `fromFramework` | Qbox and QBCore only: the phone uses the number the framework gave the character (`charinfo.phone`) instead of making one. |

Every character keeps their number. A player can type a number in any form: `555-0142`, `555 0142` and `5550142` are the same number. How numbers are made and how to keep the numbers of your old phone: [Numbers](./replacing.md#numbers).

## The apps on the home screen

```lua
Config.Apps = {
    'notes', 'messages', 'settings', 'phone',
    'contacts', 'bank', 'lifeinvader', 'dispatch',
    'faction', 'radio', 'overview', 'export',
    'camera', 'gallery', 'picta', 'squawk',
    'amora', 'shade',
}

Config.Dock = { 'phone', 'contacts', 'messages', 'settings' }
```

`Config.Apps` is the home screen in its order, four in a row. Take a line out to remove an app. `Config.Dock` holds the four apps of the bar at the bottom.

An app of your own is a line with an `id`, a `label` (up to 20 characters) and the address of its icon:

```lua
Config.Apps = {
    'notes', 'messages', 'settings', 'phone',
    { id = 'taxi', label = 'Taxi', icon = 'https://your.site/taxi.png' },
}
```

What it does when tapped is yours to write in `OpenClient.OpenCustomApp`, see [Your own apps](./customization.md#your-own-apps).

## Wallpapers and sounds

```lua
Config.Wallpapers = { 'lock-default', 'home-default' }

Config.Ringtones = {
    { id = 'cosmic', label = 'Cosmic' },
    { id = 'pulse', label = 'Pulse' },
    { id = 'retro', label = 'Retro' },
    { id = 'bells', label = 'Bells' },
}

Config.NotificationSounds = {
    { id = 'cosmic', label = 'Cosmic' },
    { id = 'drop', label = 'Drop' },
    { id = 'ping', label = 'Ping' },
    { id = 'note', label = 'Note' },
}
```

The pictures and sounds a player can pick in Settings. `'lock-default'` and `'home-default'` are built in, and so are the sounds above: the page plays them as notes, no sound files needed. The first ringtone and the first notification sound are what a new phone starts with.

Your own picture or sound is a line with an address:

```lua
Config.Wallpapers = {
    'lock-default', 'home-default',
    { id = 'beach', src = 'https://your.site/beach.webp' },
}

Config.Ringtones = {
    { id = 'cosmic', label = 'Cosmic' },
    { id = 'siren', label = 'Siren', src = 'https://your.site/siren.ogg' },
}
```

## Calls

```lua
Config.Calls = {
    ringSeconds = 30,
    firstChannel = 20000,
    history = 50,
}
```

| Option | Meaning |
|--------|---------|
| `ringSeconds` | Seconds a call rings before it counts as missed (5 to 120). |
| `firstChannel` | The voice channel of the first call. Every call takes the next one. Pick a range no other script of your server uses. |
| `history` | Calls a character keeps in the list of recent calls (1 to 500). Older ones are deleted. |

The voice of a call goes through pma-voice. For another voice script, change `OpenClient.SetCallChannel`, see [Client hooks](./customization.md#client-hooks).

## Contacts

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Contacts.max` | `200` | Contacts a character can save (1 to 1000). |
| `Config.Contacts.firstName`, `lastName`, `faction`, `email` | `24`, `24`, `32`, `48` | The longest value of each field in characters. The fields of the phone take no more: you can lower these, a higher value counts as that maximum. |

## Messages

```lua
Config.Messages = {
    maxLength = 500,
    cooldown = 1000,
    chats = 100,
    history = 200,
    keepDays = 30,
    refuseUnknown = false,
}
```

| Option | Meaning |
|--------|---------|
| `maxLength` | The longest message in characters (1 to 500). |
| `cooldown` | Milliseconds a player waits between two messages, against spam. `0`: no wait. |
| `chats` | Chats the list shows, newest first. |
| `history` | Messages a chat shows, the newest ones. |
| `keepDays` | Days a message is kept before it is deleted. `0`: kept forever. |
| `refuseUnknown` | A message to a number no character has. `false`: it is stored and shows as sent, but nobody gets it. `true`: it is refused with "This number does not exist." |

For numbers of services (a taxi number that answers), see `Open.OnMessage` in [Customization](./customization.md#messages).

## Notes

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Notes.titleMax` | `60` | The longest title in characters. The app lets a player type at most 60. |
| `Config.Notes.textMax` | `2000` | The longest text in characters. The app lets a player type at most 2000. |
| `Config.Notes.maxNotes` | `100` | Notes one character may keep (1 to 500). |

Higher values than the app takes change nothing. Lower ones refuse longer notes when they are saved.

## Bank

```lua
Config.Bank = {
    minTransfer = 1,
    maxTransfer = 1000000,
    transfers = 5,
    window = 60,
    offline = true,
    history = 50,
}
```

The account is the character's bank money of the framework.

| Option | Meaning |
|--------|---------|
| `minTransfer`, `maxTransfer` | The smallest and the largest amount of one transfer. |
| `transfers`, `window` | How many transfers a player may try within `window` seconds. Every try counts, also one to a name nobody has. |
| `offline` | Money can be sent to characters who are not online. It goes onto their account in the database. `false`: only to online players. |
| `history` | How many transactions the app lists (1 to 200), newest first. The phone keeps this many of its own per character and deletes older ones. |

> [!NOTE]
> Standalone has no money of its own. Connect your money system in di_core's `custom/server.lua` (see [Standalone](../di_core/standalone.md)). Transfers to offline characters need a framework: on standalone only online players get money.

## LifeInvader

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.LifeInvader.refresh` | `10` | Seconds between two readings of the ads (2 to 300). An open app gets new ads and loses ended ones within this time. |
| `Config.LifeInvader.shown` | `100` | How many ads the app lists at most (1 to 500), newest first. |

The app shows the ads of di_lifeinvader. Placing an ad happens there. For another ad script, change `Open.GetLifeInvaderAds`, see [Customization](./customization.md#lifeinvader).

## Export

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Export.items` | `{}` | The goods the app lists, in this order. Each line: `item` (the item's name), `price` (a whole number), and optionally `label` (the inventory's label otherwise), `description` (the second line) and `image` (an `https://` or `nui://` address, the inventory's picture otherwise). |
| `Config.Export.imagePath` | `'auto'` | Item pictures: `'%s'` is the item name, for example `'nui://my_inventory/html/images/%s.png'`. `'auto'` uses the inventory's own pictures through di_core. The ESX default inventory has none: the app then shows a box. |

```lua
Config.Export = {
    items = {
        { item = 'goldbar', price = 500, description = 'Port of Los Santos' },
    },
    imagePath = 'auto',
}
```

The list ships empty. An export script with prices that change hands them to the app through `Open.GetExportPrices`, see [Customization](./customization.md#export).

## Dispatch

```lua
Config.Dispatch = {
    services = {
        { id = 'police', name = 'Los Santos\nPolice Department', image = 'police', jobs = { 'police' }, duty = true },
        { id = 'fib', name = 'Federal Investigation\nBureau', image = 'fib', jobs = { 'fib' }, duty = true },
        { id = 'medical', name = 'Central Los Santos\nMedical Center', image = 'medical', jobs = { 'ambulance' }, duty = true },
        { id = 'dmv', name = 'Department of Motor Vehicles', image = 'dmv', jobs = { 'dmv' }, duty = false },
        { id = 'mechanic', name = 'Los Santos\nCustoms', image = '', jobs = { 'mechanic' }, duty = true },
        { id = 'army', name = 'San Andreas\nArmy', image = '', jobs = { 'army' }, duty = true },
    },
    textLimit = 500,
    cooldown = 30,
    maxOpen = 3,
    keepMinutes = 180,
    maxCalls = 100,
    notifyMembers = true,
    notifySender = true,
}
```

Every line of `services` is one service a call can go to, in the order the app lists them:

| Field | Meaning |
|-------|---------|
| `id` | A key of your own (letters, digits, `_`), used in requests and in the `SendDispatch` export. |
| `name` | The name the app shows. One `\n` decides where it wraps. |
| `image` | A built-in seal (`'police'`, `'fib'`, `'medical'`, `'dmv'`), the address of your own picture (`'https://your.site/sheriff.png'`), or `''` for the first letters of the name. |
| `jobs` | The jobs whose players are members: `'police'`, `{ 'police', 'sheriff' }`, or `{ police = 0, sheriff = 2 }` for a minimum grade per job. A line without `jobs` has no members: players can only send calls to it. |
| `duty` | `true`: members must be on duty to see and work on calls. |

| Option | Meaning |
|--------|---------|
| `textLimit` | The longest text of a call in characters (20 to 1000). |
| `cooldown` | Seconds a player waits between two calls they send (0 to 3600). |
| `maxOpen` | How many of their own calls a player may have open or in progress at once (1 to 20). |
| `keepMinutes` | Minutes a call stays in the lists, whatever its status (10 to 1440). |
| `maxCalls` | The most calls one service keeps (10 to 500). Beyond it the oldest done calls go first, then the oldest of the others. |
| `notifyMembers` | Members of a service get a banner when a call comes in. |
| `notifySender` | The player who sent a call gets a banner when it is accepted and when it is done. |

> [!NOTE]
> The calls are kept in the server's memory only. A restart of the resource clears them. For a record, forward them to your MDT or a log with `Open.OnDispatchCall`, see [Customization](./customization.md#dispatch).

Who counts as a member can be changed in `Open.IsDispatchMember`, for gangs or your own duty system.

## Faction

```lua
Config.Faction = {
    source = 'job',
    none = { 'unemployed', 'none' },
    dismissJob = 'unemployed',
    dismissJobGrade = 0,
    dismissGang = 'none',
    maxPayday = 5000,
    maxMembers = 200,
    images = {},
}
```

| Option | Meaning |
|--------|---------|
| `source` | What the app shows: `'job'`, or `'gang'` for the gang. Gangs exist on Qbox and QBCore: ESX and standalone show the job. |
| `none` | Jobs and gangs that count as no faction: the app says "No faction" for them. |
| `dismissJob`, `dismissJobGrade` | Where a dismissed member goes: this job at this grade. |
| `dismissGang` | For gangs: the gang a dismissed member goes to. |
| `maxPayday` | The highest payday a manager may set for a member (0 to 999,999,999). |
| `maxMembers` | How many members the list shows at most (1 to 1000): online members first, then by rank. |
| `images` | A picture for the head of the app per job or gang, as an address: `images = { police = 'https://your.site/police.webp' }`. A job without a line shows the built-in picture. |

> [!IMPORTANT]
> The phone stores the payday and pays nothing itself. Your salary script reads it with `exports.di_phone:GetFactionPayday(source)`, see [Exports](./customization.md#server-exports).

## Radio

```lua
Config.Radio = {
    min = 1.0,
    max = 999.9,
    decimals = 1,
    restricted = {
        { from = 1.0, to = 10.9, jobs = { 'police', 'ambulance' } },
    },
    favourites = 10,
    item = false,
    leaveOnDeath = true,
    leaveWithoutPhone = true,
    checkSeconds = 2,
    voiceActivation = false,
}
```

| Option | Meaning |
|--------|---------|
| `min`, `max` | The lowest and the highest frequency in MHz. The field of the app holds 8 characters, so `9999.999` is the most. |
| `decimals` | How many digits a frequency may have after the point (0 to 3). |
| `restricted` | Frequencies kept for some jobs (or, on Qbox and QBCore, gangs). See below. |
| `favourites` | How many favourite frequencies a player may keep (1 to 50). |
| `item` | An item a player needs besides the phone to use the radio, for example `'radio'`. `false`: the phone is the radio. |
| `leaveOnDeath` | Takes the player off their frequency when they die or are downed. |
| `leaveWithoutPhone` | Takes the player off their frequency when they no longer hold a phone. |
| `checkSeconds` | How often (1 to 30 seconds) the server checks the players on a frequency for the rules above, the item and the reserved ranges. |
| `voiceActivation` | pma-voice only knows push to talk on the radio, so the app refuses voice activation. `true` allows it, when your voice script can do it (`OpenClient.SetRadioMode`). |

A line of `restricted` keeps every frequency from `from` to `to` for the members of that line. `jobs` and `gangs` take a name, a list of names, or names with a minimum grade (`{ police = 2 }`). `duty = true`: members of the jobs only while on duty. A frequency in several lines is open to the members of any of them. The server checks it when a player joins and takes them off when they lose the job.

```lua
Config.Radio.restricted = {
    { from = 1.0, to = 10.9, jobs = { 'police', 'ambulance' }, duty = true },
    { from = 11.0, to = 11.9, gangs = { ballas = 0 } },
}
```

The reserved frequencies are also guarded inside pma-voice, so a modified game cannot join them past the phone (`Open.GuardRadioChannels`).

## Overview

```lua
Config.Overview = {
    maxEntries = 100,
    maxHolders = 50,
    tenantSlots = 5,
    garageSlots = 2,
    pictures = {},
}
```

| Option | Meaning |
|--------|---------|
| `maxEntries` | The most entries each list shows (1 to 250). |
| `maxHolders` | The most people the keys page shows for one vehicle, house or warehouse (1 to 100). |
| `tenantSlots`, `garageSlots` | qbx_properties, qb-houses and esx_property know no limit of tenants or garage places. A house shows these numbers as the room ("2/5" tenants, "1/2" vehicles). A house with more shows its own count. A house without a garage shows 0/0. |
| `pictures` | An own picture per list, shown on its card and at the top of its page, as an address (`https://` or `nui://`): `pictures = { vehicles = 'https://your.site/car.webp' }`. |

Where the lists come from is in [The apps](./apps.md#overview) and [Customization](./customization.md#overview).

## Photos

The camera, the upload service and the picture addresses: see [Photos](./photos.md).

## Picta

| Option | Default | Meaning |
|--------|---------|---------|
| `nameMax` | `30` | The longest display name (3 to 40 characters). |
| `bioMax` | `150` | The longest bio (0 to 300). |
| `captionMax` | `300` | The longest caption of a post (0 to 1000). |
| `commentMax` | `200` | The longest comment (1 to 500). |
| `postsPerMinute`, `commentsPerMinute` | `2`, `6` | How many posts and comments one character may write within a minute. |
| `pageSize` | `10` | Posts the feed loads at once (3 to 30). It loads the next ones when the player scrolls. Lists of people and the activity load twice as many. |
| `commentsPage` | `30` | Comments loaded at once under a post (5 to 100). |
| `keepPosts` | `300` | How many posts one profile keeps (10 to 5000). A new post beyond this removes the oldest. |
| `keepActivity` | `100` | How many activity entries (likes, comments, new followers) one profile keeps (10 to 1000). |
| `maxComments` | `500` | How many comments one post takes at most (10 to 5000). |

All options are in `Config.Picta`. The app stops typing at the same lengths, and a longer text is refused.

## Squawk

| Option | Default | Meaning |
|--------|---------|---------|
| `textMax` | `280` | The longest post in characters (1 to 1000). |
| `lines` | `10` | How many line breaks a post may have. |
| `nameMax` | `30` | The longest display name (1 to 40). |
| `bioMax` | `160` | The longest bio (0 to 300). |
| `postsPerMinute` | `3` | Posts and replies one profile may send per minute (1 to 60). |
| `pageSize` | `20` | Posts a list loads at once (5 to 50). |
| `keepDays` | `30` | Days a post is kept. `0` keeps them for ever. Older posts go with their likes and notices. |
| `mentionsMax` | `5` | How many @handles of one post are told about it (0 to 20). |
| `banners` | `{ 'reply', 'mention', 'follow' }` | The notices that also show a banner on the phone: `'reply'`, `'mention'`, `'follow'`, `'like'`, `'repost'`. Every notice shows in the app's notifications tab either way. |
| `reserved` | `{ 'admin', 'staff', 'support', 'squawk', 'police', 'government' }` | Handles only staff may take. |

All options are in `Config.Squawk`.

## Amora

| Option | Default | Meaning |
|--------|---------|---------|
| `minAge`, `maxAge` | `18`, `99` | The youngest and oldest age a profile may have. |
| `maxPhotos` | `6` | Photos of a profile, from the player's gallery (1 to 6). |
| `bioLength` | `300` | The longest "About me" text in characters (0 to 500). |
| `batch` | `20` | Profiles the stack loads at once (5 to 50). The most recently active come first. |
| `likesPerDay` | `100` | Likes a player may give within 24 hours. `0`: no limit. |
| `passDays` | `7` | Days after which a profile the player passed shows up again. `0`: never again. |
| `swipeCooldown` | `250` | Milliseconds a player waits between two swipes, against scripted swiping. `0`: no wait. |
| `messageLength`, `messageCooldown` | `500`, `1000` | The longest chat message in characters (1 to 500), and the milliseconds between two of them. |
| `history`, `matches` | `200`, `100` | Messages a chat shows (the newest ones), and matches the list shows (newest first). |
| `keepDays` | `60` | Days a chat message is kept. `0`: kept until the match ends. |
| `reportsPerDay` | `10` | Reports a player may send within 24 hours. |
| `reportsToHide` | `5` | Reports by different players that hide a profile until staff dismiss them. `0`: never hidden by reports. |

All options are in `Config.Amora`.

## Shade

| Option | Default | Meaning |
|--------|---------|---------|
| `item` | `false` | The item a player needs to use Shade (a burner phone, a special SIM). `false`: no item. |
| `hours` | `24` | Hours a message stays before it is deleted for good (1 to 720). |
| `maxRooms` | `10` | Rooms a player can be in at once (1 to 30). |
| `maxMembers` | `50` | Members a room takes (2 to 500). |
| `messageLength`, `cooldown` | `300`, `1500` | The longest message in characters (1 to 500), and the milliseconds between two of them. |
| `history` | `100` | Messages a room shows, the newest ones. |
| `joinAttempts` | `8` | Wrong codes a player may type within ten minutes before joining has to wait. |
| `banners` | `true` | A banner for new messages, at most one per room and minute. The banner never shows the text. |
| `words` | 30 words | The words aliases are made of, one word each, at least five. A number from 10 to 99 follows ("Raven 47"). |

All options are in `Config.Shade`. For other rules than an item (jobs, places, times), change `Open.CanUseShade`, see [Customization](./customization.md#social-apps).

## Security

```lua
Config.Security = {
    perSecond = 8,
    burst = 30,
    invalidLimit = 20,
    invalidWindow = 60,
}
```

The page sends one request per action, and the server answers every one of them. A player may send `burst` requests at once, refilled by `perSecond`. Above that, the phone answers "Not so fast."

A player who sends more than `invalidLimit` malformed requests within `invalidWindow` seconds is ignored for that long, and the server console names them. Malformed means a request the phone's page never sends: an unknown request, a wrong kind of value, an id of something that is not the player's. Refusals in normal use do not count (a full gallery, a name nobody has, a cooldown).

The server also checks on every request that the player has a loaded character, holds a phone (`Open.HasPhone`), is not dead or downed (`Open.IsDead`) and passes `Open.CanUse`.

## Database

The phone creates its tables on the first start. All of them start with `di_phone_`: `di_phone_phones` holds the number and the settings of every character, the other tables belong to one app each (`di_phone_messages`, `di_phone_contacts`, `di_phone_picta_posts`, ...). There is no SQL file to import.

When a table cannot be created, the console says so and the phone stays off.

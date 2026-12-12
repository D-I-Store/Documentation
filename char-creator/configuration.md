---
order: 3
---

# Configuration

All Character Creator settings are in `config.lua`.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and in the creator. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints what the script does to the F8 and the server console. |
| `Config.Look.accent` | `'#09a4fc'` | Colour of the buttons, the sliders and the selected options. |

## Where the look is stored

```lua
Config.Appearance = 'auto'
```

| Value | Meaning |
|-------|---------|
| `'auto'` | `'illenium'` when illenium-appearance runs, `'esx_skin'` when esx_skin runs, `'qb-clothing'` when qb-clothing runs, otherwise `'own'`. |
| `'illenium'` | illenium-appearance's format: the `playerskins` table on Qbox and QBCore, `users.skin` on ESX. Tattoos are written the way illenium-appearance's tattoo shop knows them. |
| `'esx_skin'` | esx_skin and skinchanger's format in `users.skin`, saved through esx_skin's export. Tattoos and the hair fade are kept in the script's own storage. |
| `'qb-clothing'` | qb-clothing's format in the `playerskins` table (QBCore). Tattoos, the hair fade, the strength of an overlay, the second hair tone, five overlays and freckles of style 0 are kept in the script's own storage. |
| `'own'` | The script stores the whole look itself (in the resource's key-value storage, no database table) and puts it on the player when they join and respawn. |

How a look is read and written is in `Open.LoadLook` and `Open.SaveLook`, see [Customization](./customization.md#server-hooks). The conversion between the formats is in `shared/formats.lua`.

## One character per player

Character Creator can take over your framework's character selection. Every player then has one character: it loads by itself on join, at the place where they logged out. A new player fills in the data page, builds their look and starts playing. Nobody sees a selection screen.

```lua
Config.Characters = {
    enabled = 'auto',
    newSpawn = false,
    lastLocation = true,
    starterItems = true,
    esxPrefix = 'char',
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `'auto'`: on when your framework's own selection is off, see [One character per player](./replacing-your-creator.md#one-character-per-player). `true`: always (the console warns while the old selection still runs). `false`: never. Standalone has no selection, so nothing changes there. |
| `newSpawn` | Where a new character appears. `false`: your framework's default spawn (`defaultSpawn` in qbx_core's `config/shared.lua`, `QBCore.Config.DefaultSpawn`, the ESX default spawn). Or a place of your own, such as `vec4(-1037.7, -2737.9, 20.2, 330.0)`. |
| `lastLocation` | A returning character appears where they logged out. A character who logged out in a qbx_properties property (Qbox), a qb-apartments apartment or a qb-houses house (QBCore) goes back in there, with the way out. |
| `starterItems` | A new character gets your framework's starter items once the creator is finished, so the ID card carries the real name: `starterItems` in qbx_core's `config/shared.lua` on Qbox, `QBCore.Shared.StarterItems` on QBCore. ESX has none. Change them in `Open.StarterItems`, see [Customization](./customization.md#server-hooks). |
| `esxPrefix` | ESX gives each character an id like `char1:license`. This is the part before the number. The player always plays the character with the lowest number. |

A new character on ESX gets the id `char1:` again after the old one was deleted. The creator then forgets what it stored for the old character, so the new one starts empty.

## New characters

```lua
Config.NewCharacter = {
    events = { 'qb-clothes:client:CreateFirstCharacter' },
    openOnLoad = 'auto',
    lockGender = false,
    cancel = false,
    privateBucket = true,
    bucketBase = 41000,
}
```

| Option | Meaning |
|--------|---------|
| `events` | Client events that ask for the creator of a new character. Qbox and QBCore (qb-multicharacter, or qb-interior in the first apartment) fire the one on the list. See [Replacing your creator](./replacing-your-creator.md). |
| `openOnLoad` | Open the creator when a character loads without any stored look. That also catches the player who lost the connection in their first creator. `'auto'`: on Qbox and QBCore, on ESX without esx_identity (esx_identity announces a character without a skin itself, on every join) and with `Config.Appearance` `'own'`. `true`: always. `false`: never. A character whose look the creator cannot edit, such as a ped model, is left alone either way. |
| `lockGender` | `true`: the gender comes from the character (or from the data page) and cannot be changed in the creator. |
| `cancel` | `true`: Escape leaves the creator of a new character without a look. With `false` there is no Cancel button. |
| `privateBucket` | The player builds their look in a routing bucket of their own, so nobody walks through the picture. They are put back when the creator closes, or when they move more than 50 m away from where it opened. The creator holds the player in place, so only a cheat moves. |
| `bucketBase` | The bucket is this number plus the player's server id. |

## The data page

The data page asks for the first name, the last name, the origin and the date of birth before the creator of a new character opens. The gender is picked in the creator itself.

```lua
Config.Identity = {
    enabled = 'auto',
    background = true,
    name = {
        min = 2,
        max = 20,
        esxMax = 16,
        accents = true,
        extra = " -'",
        capitalize = true,
    },
    age = { min = 18, max = 90 },
    nationality = {
        enabled = true,
        countries = {},
    },
    blockedWords = { 'admin', 'moderator', 'support', 'server' },
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | `'auto'`: shown where nothing asked before, which is standalone, ESX without esx_identity, and every framework where [`Config.Characters`](#one-character-per-player) took over the selection. qbx_core's and qb-multicharacter's own selection and esx_identity ask themselves. `true`: always. `false`: never. |
| `background` | The picture behind the data page. With `false` the game world shows behind it, darkened. |
| `name.min`, `name.max` | Letters per name, at least and at most. |
| `name.esxMax` | ESX keeps the first and the last name in columns of 16 letters, so on ESX a name is never longer than this. Raise it only after you widened `users.firstname` and `users.lastname`. |
| `name.accents` | Letters like ä, é, ñ and ø are allowed. With `false` only A to Z. |
| `name.extra` | Other characters a name may contain: by default a space, a hyphen and an apostrophe. Never as the first character. |
| `name.capitalize` | "anna" becomes "Anna". |
| `age.min`, `age.max` | The age in years, counted from the date of birth. |
| `nationality.enabled` | The origin field: a list of countries with their flags and a search. The names show in the player's language. With `false` there is no field, and Qbox and QBCore store `Unknown`. |
| `nationality.countries` | Empty: every country. Or the ISO codes of the countries to offer, such as `{ 'US', 'MX', 'DE' }`. All codes are in `shared/countries.lua`. |
| `blockedWords` | A name that contains one of these is refused. Upper and lower case do not matter. |

The server checks every field and answers with what is wrong, so the rules cannot be skipped by a changed client. What happens with the answers is in `Open.SaveIdentity`: Qbox through qbx_core, QBCore in the character's `charinfo`, ESX the way esx_identity stores them, standalone in the script's own storage. The origin is stored as the English name of the country, such as `Germany`: in `charinfo.nationality` on Qbox and QBCore, in the script's own storage on ESX and standalone. See [Customization](./customization.md#server-hooks).

## Existing characters and the staff command

`exports.di_charcreator:Open(source, options)` opens the creator for a character that has a look, with Save and Cancel. For a character without a look the creator can edit (none at all, or a ped model) it returns `false, 'no_look'`. The staff command opens for such a character too and starts from a standard face. These are the defaults when `options` leaves them out:

```lua
Config.Edit = {
    lockGender = true,
    tattoos = true,
}
```

| Option | Meaning |
|--------|---------|
| `lockGender` | An existing character keeps their gender: the gender buttons are not shown. |
| `tattoos` | The tattoo page. With `false` the character keeps the tattoos they have. |

```lua
Config.Staff = {
    command = 'charcreator',
    ace = 'di_charcreator.staff',
    lockGender = false,
}
```

| Option | Meaning |
|--------|---------|
| `command` | `/charcreator` opens the creator for yourself, `/charcreator 12` for the player with the server id 12. `false`: no command. The server console can run it with an id. |
| `ace` | The permission the command needs: `add_ace group.admin di_charcreator.staff allow`. |
| `lockGender` | `false`: staff may change the gender of a character. |

The creator does not open for a dead or downed player, and not while `Open.CanOpen` refuses.

## The tattoo page

```lua
Config.Tattoos = {
    enabled = true,
    max = 50,
}
```

| Option | Meaning |
|--------|---------|
| `enabled` | The tattoo page. With `false` a character keeps the tattoos they have. |
| `max` | Tattoos one character can wear, at most 100. A character that already wears more keeps them, but gets no more. |

Below the tattoo browser the page lists every tattoo the character wears, by body part. A click on a row jumps to that tattoo, the cross takes it off.

Which fades and tattoos exist is in `data/decorations.json`, see [Fades and tattoos](./customization.md#fades-and-tattoos).

Tattoos from another tattoo script stay on. The creator only clears a character's tattoos and fades when the look has tattoos or a fade from the creator, or when the player changed them in the creator. Taking off every tattoo in the creator still clears them for that session.

## The starting outfit

The creator has no clothing page: clothes come from the clothing shops of your server. This is what a new character wears when the creator opens, and what the other gender starts with after a switch. An existing character keeps what they wear.

```lua
Config.StartingOutfit = {
    enabled = true,
    male = {
        components = { [3] = { 1, 0 }, [4] = { 28, 3 }, [6] = { 70, 2 }, [7] = { 22, 2 }, [8] = { 4, 2 }, [11] = { 23, 2 } },
        props = {},
    },
    female = {
        components = { [3] = { 3, 0 }, [4] = { 12, 2 }, [6] = { 20, 10 }, [7] = { 85, 0 }, [8] = { 111, 5 }, [11] = { 25, 2 } },
        props = {},
    },
}
```

Each entry is `[slot] = { drawable, texture }`. A slot that is not listed shows the model's default. With `enabled = false` every slot shows the default.

| Components | | Props | |
|------------|---|-------|---|
| 1 | Mask | 0 | Hat |
| 3 | Arms | 1 | Glasses |
| 4 | Legs | 2 | Ears |
| 5 | Bag | 6 | Watch |
| 6 | Shoes | 7 | Bracelet |
| 7 | Accessory | | |
| 8 | Undershirt | | |
| 9 | Vest | | |
| 10 | Decal | | |
| 11 | Top | | |

## The scene and the camera

```lua
Config.Scene = {
    location = { new = false, edit = false },
    returnAfter = true,
    hideRadar = true,
}
```

| Option | Meaning |
|--------|---------|
| `location.new`, `location.edit` | Where the player stands while the creator is open, for new and for existing characters. `false`: where they are. Or a place of your own: `vec4(402.9, -996.6, -100.0, 180.0)`. |
| `returnAfter` | Back to where they stood when the creator closes. Only used with a `location`. |
| `hideRadar` | No minimap while the creator is open. |

While the creator is open the player is held in place and cannot be hurt.

```lua
Config.Camera = {
    head = { distance = 1.2, height = 0.65, target = 0.62, fov = 30.0 },
    body = { distance = 2.6, height = 0.3, target = 0.1, fov = 40.0 },
    legs = { distance = 1.8, height = -0.3, target = -0.45, fov = 35.0 },
}
```

The camera stands in front of the player and moves to the part being edited: the head for the face pages, and the body or the legs for tattoos.

| Value | Meaning |
|-------|---------|
| `distance` | How far the camera stands from the player. |
| `height` | How high the camera stands, counted from the middle of the body. |
| `target` | The height it aims at, counted from the middle of the body. |
| `fov` | The field of view. A smaller number zooms in. |

## Weapons after a gender switch

A gender switch gives the player another model, which takes every weapon out of their hands. Health and armour are always kept.

```lua
Config.KeepWeapons = 'auto'
Config.ExtraWeapons = {}
Config.ExtraAttachments = {}
```

| Option | Meaning |
|--------|---------|
| `Config.KeepWeapons` | `true`: the weapons the player holds are given back, with ammunition, tint and attachments. `false`: nothing is given back. `'auto'`: `true`, except with ox_inventory, whose weapons are items: the player takes theirs out of the inventory again. |
| `Config.ExtraWeapons` | The game's own weapons are known. Addon weapons that should be given back as well go here by name, for example `{ 'WEAPON_MYRIFLE' }`. |
| `Config.ExtraAttachments` | The same for addon attachments, for example `{ 'COMPONENT_MYRIFLE_CLIP_02' }`. |

> [!NOTE]
> An anticheat that punishes a changed player model needs an exception for the two freemode models while the creator is open.

## Security

```lua
Config.Security = {
    burst = 3,
    perSecond = 1,
    invalidLimit = 5,
    invalidWindow = 60,
}
```

| Option | Meaning |
|--------|---------|
| `burst`, `perSecond` | How many requests a player can send at once, and how many are refilled per second. |
| `invalidLimit`, `invalidWindow` | More malformed requests than `invalidLimit` within `invalidWindow` seconds, and the player's requests are ignored for that long. |

Only change these if you know why. The server checks every value of a look against the game's limits, takes fades and tattoos only from `data/decorations.json`, and stores a look only for the player it came from and only while it has the creator open for them.

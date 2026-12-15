---
order: 2
---

# Configuration

The settings of Clothing & Tattoos are in `config.lua`, the shops in `shops.lua`.

## General options

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Locale` | `'auto'` | Language of the texts, in the game and on the screen. `'auto'` uses di_core's `Config.Locale`. |
| `Config.Debug` | `false` | Prints every purchase, every malformed request and the storage in use to the server console. |
| `Config.Appearance` | `'auto'` | Where a bought look is stored, see [Where a look is stored](#where-a-look-is-stored). |
| `Config.Payment` | `{ 'cash', 'bank' }` | The accounts a cart is paid from, tried in this order. The first one with enough money pays. |
| `Config.CloseAfterBuy` | `false` | The screen closes after a purchase. `false` keeps it open. |

## The screen

`Config.Look`:

| Option | Default | Meaning |
|--------|---------|---------|
| `clothing` | `'#F8B304'` | The colour of the clothing store: the open category, the picked row and the buttons. |
| `tattoo` | `'#A55FFF'` | The colour of the tattoo parlor. |
| `currency` | `'$'` | Shown before every price. |
| `thousands` | `' '` | Between the thousands: `' '` gives 3 565, `','` gives 3,565, `'.'` gives 3.565. |
| `scale` | `1.0` | `1.0` is the size of the design on a 1080p screen. It grows with the resolution. |
| `animate` | `true` | The cart and the box glide in. `false` turns the motion off. |
| `veil` | `true` | The dark sides over the game. `false` shows only the panels. |
| `cartRows` | `5` | Lines the cart shows before it scrolls. |

## The shops

`shops.lua` holds the shops. The script ships with 14 clothing stores and 6 tattoo parlors at the spots of the game:

```lua
Shops = {
    textile_city = { kind = 'clothing', coords = vec3(425.59, -806.29, 29.49), logo = 'binco.png' },
    tattoo_vinewood = { kind = 'tattoo', coords = vec3(324.12, 180.06, 103.59), logo = 'tattoo' },
}
```

| Field | Meaning |
|-------|---------|
| `kind` | `'clothing'` for a clothing store, `'tattoo'` for a tattoo parlor. |
| `coords` | Where the player stands to shop. |
| `radius` | Metres around it where the prompt shows. Default `2.0`. |
| `label` | The name on the map. Default: the text `blip_clothing` or `blip_tattoo`. |
| `title` | The big line of the screen. Default: the text `title_clothing` or `title_tattoo`. |
| `subtitle` | The small line under it. |
| `logo` | The picture next to the title: a file of `html/logos/`, a full address (`https://...` or `nui://resource/file.png`), `'tattoo'` for the drawn logo of the tattoo parlor, or `false` for none. |
| `groups` | Who may shop here: leave it out for everybody, `'police'`, `{ 'police', 'sheriff' }` (any grade) or `{ police = 2 }` (job or gang with its lowest grade). |
| `payment` | The accounts this shop takes, in this order. Default: `Config.Payment`. |
| `blip` | `false` for no blip, or `{ sprite, color, scale, name }` to change `Config.Blip`. |

Add a shop by copying a block and giving it its own id (letters, digits and `_`). A shop with a mistake is left out, and the server console says why.

A locker room only the police uses, without a blip:

```lua
mrpd_locker = {
    kind = 'clothing',
    coords = vec3(461.45, -998.05, 30.69),
    title = 'Locker room',
    logo = false,
    groups = { police = 0 },
    blip = false,
},
```

> [!NOTE]
> Check the spots of the shops on your map before you go live: interiors of mapping packs move them. `html/logos/binco.png` is the logo of the clothing stores. Put your own picture into `html/logos/` and name it in `logo`, or set `logo = false`.

### Blips and the prompt

| Option | Default | Meaning |
|--------|---------|---------|
| `Config.Blip.enabled` | `true` | Shows a blip per shop. |
| `Config.Blip.clothing` | `{ sprite = 73, color = 47, scale = 0.7 }` | The blip of a clothing store. |
| `Config.Blip.tattoo` | `{ sprite = 75, color = 27, scale = 0.7 }` | The blip of a tattoo parlor. |
| `Config.Blip.shortRange` | `true` | The blip only shows when the shop is near on the map. |
| `Config.Interaction.key` | `38` | Control id of the key, `38` is E. |
| `Config.Interaction.keyLabel` | `'E'` | The key name shown in the prompt. |

## Prices of clothing

Every piece of a category costs the price of `Config.Categories`:

```lua
Config.Categories = {
    hat = { price = 120 },
    jacket = { price = 320 },
    shoes = { price = 160 },
}
```

The categories are `hat`, `glasses`, `mask`, `earrings`, `jacket`, `shirt`, `vest`, `bag`, `necktie`, `bracelet`, `gloves`, `watch`, `pants` and `shoes`. Taking off a hat, glasses, earrings, a watch or a bracelet (the row "None") costs nothing.

### Clothing lines

A category lists the clothing lines the game has for the model: the base game, every DLC and every pack your server streams. `Config.Lines` names a line, changes its price or hides it. The key is the name of the line without the model's part: `mp_m_freemode_01_mp_m_luxe_01` and `mp_f_freemode_01_mp_f_luxe_01` are both `luxe_01`. The base game is `base`.

```lua
Config.Lines = {
    base = { factor = 0.8 },                       -- the game's first clothes, 20 % cheaper
    luxe_01 = { label = 'Luxury', factor = 2.5 },  -- its own name, two and a half times the price
    my_police_pack = { hidden = true },            -- not sold in any shop
}
```

| Field | Meaning |
|-------|---------|
| `label` | The name in the list. Default: the name of the line, made readable ("Luxe 01"). The base game is the text `line_base`. |
| `factor` | The prices of its category times this. Default `1.0`. |
| `hidden` | `true` and the line is not sold. |

> [!TIP]
> Set `Config.Debug = true` and open a clothing store: the server console lists the key of every line the model has, once per server start.

## Tattoos

`Config.Tattoos`:

| Option | Default | Meaning |
|--------|---------|---------|
| `max` | `50` | Tattoos one character can have, at most `100`. |
| `prices` | head `600`, torso `450`, arms `350`, legs `300` | What a tattoo costs, by part of the body: `head`, `torso`, `leftArm`, `rightArm`, `leftLeg`, `rightLeg`. |
| `removePrice` | `250` | What taking a tattoo off costs. |
| `packs` | the packs of the game | The names of the tattoo packs. A tattoo is called "pack number" ("Beach 3"). A pack without a name gets its collection's name, made readable. |
| `undress` | top, shirt, arms, pants and shoes | What the character wears while the parlor is open, so the skin shows: `[component] = { drawable, texture }` per `male` and `female`. `false` keeps the clothes on. |

The tattoos come from `data/tattoos.json`, the same list Char Creator uses. Tattoos a character has from somewhere else (another script, a custom pack) stay on and cannot be taken off here.

## Where a look is stored

`Config.Appearance` says where bought clothes and tattoos are written, so they are still on after the next login:

| Value | Where |
|-------|-------|
| `'auto'` | The first of the list below that runs on your server. |
| `'di_charcreator'` | Through [Char Creator](../char-creator/README.md) 1.1.0 or newer (its exports `GetLook` and `SaveLook`). Char Creator stores the look where its own `Config.Appearance` says. |
| `'illenium'` | illenium-appearance's record: `playerskins` on Qbox, `users.skin` on ESX. A hair fade and its tattoo darkness stay as they are. |
| `'esx_skin'` | The ESX skin, through esx_skin. Tattoos have no place in an ESX skin: this script keeps them itself and puts them on after login. |
| `'own'` | This script keeps clothes and tattoos itself (per character) and puts them on after login. |
| `'custom'` | Your own storage, through `Open.LoadTattoos`, `Open.SaveClothing` and `Open.SaveTattoos` in `server/open.lua`. |

The money is taken first. When the look cannot be stored, the player gets it back and a message says so. When even that fails (the player left), the server console names the player and the amount.

## The view

`Config.Camera`:

| Option | Default | Meaning |
|--------|---------|---------|
| `fov` | `40.0` | The field of view. |
| `ease` | `500` | Milliseconds the view takes to move from one part of the body to the next. |
| `hideRadar` | `true` | The minimap is hidden while the screen is open. |

## Server checks

`Config.Security` holds the limits of the server's checks: the tolerance on a shop's radius, the request budget per player, how many malformed requests are taken before a player is ignored for a while, and how many clothing lines and styles the server takes from a game. Change them only if you know why.
